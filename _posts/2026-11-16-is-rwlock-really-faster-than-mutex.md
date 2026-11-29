---
layout: post
title: "Is a Read-Write Lock Really Faster Than a Mutex?"
author: "Harin"
tags: Concurrency ComputerArchitecture Performance Rust
---

<br /><br />
![A padlock and chain securing a metal gate](/assets/is-rwlock-really-faster-than-mutex/cover.png)
<br /><br />

Here's a piece of advice almost every programmer has heard:

If your data is read far more often than it is written, use a read-write lock instead of a mutex.

The reasoning sounds airtight. A mutex lets only one thread in at a time. A read-write lock lets *any number* of readers in at the same time, and only makes writers wait. So with 16 threads all reading, a read-write lock should be up to 16x faster.

I wrote a small benchmark to check. Sixteen threads, zero writers, a critical section that does nothing but read one shared integer.

The read-write lock was **not** 16x faster.

It was about the same speed as the mutex. With one thread it was actually *slower*.

To understand why, we need to stop thinking about locks as an idea and start thinking about what the hardware is doing.

## The experiment

The setup is simple. N threads, each running a tight loop for one second: take the lock, read a shared value, release the lock. That's it. We do this two ways: with Rust's `std::sync::Mutex`, and with `std::sync::RwLock`, taking only read locks so no writer ever runs.

The heart of it is just this loop:

```rust
let counter = Arc::new(Mutex::new(0u64));

loop {
    let guard = counter.lock().unwrap();
    std::hint::black_box(*guard);
}
```

And the read-write lock version is the same loop with `RwLock` and `.read()` instead of `.lock()`.

Here's the whole program:

```rust
// Run: cargo run --release

use std::hint::black_box;
use std::sync::atomic::{AtomicBool, Ordering};
use std::sync::{Arc, Mutex, RwLock};
use std::thread;
use std::time::Duration;

// Each thread's counter is aligned to its own 128-byte block,
// so the counters themselves never share a cache line.
#[repr(align(128))]
struct Padded(u64);

// Runs `body` in a loop on `threads` threads for one second.
// Returns total operations across all threads, in millions.
fn run<F: Fn() + Sync>(threads: usize, body: F) -> f64 {
    let go = AtomicBool::new(false);
    let stop = AtomicBool::new(false);

    let total: u64 = thread::scope(|s| {
        let handles: Vec<_> = (0..threads)
            .map(|_| {
                let (go, stop, body) = (&go, &stop, &body);
                s.spawn(move || {
                    while !go.load(Ordering::Acquire) {} // start all threads together
                    let mut n = Padded(0);
                    while !stop.load(Ordering::Relaxed) {
                        body();
                        n.0 += 1;
                    }
                    n.0
                })
            })
            .collect();

        go.store(true, Ordering::Release);
        thread::sleep(Duration::from_secs(1));
        stop.store(true, Ordering::Relaxed);
        handles.into_iter().map(|h| h.join().unwrap()).sum()
    });

    total as f64 / 1e6
}

fn main() {
    let mutex = Arc::new(Mutex::new(0u64));
    let rwlock = Arc::new(RwLock::new(0u64));

    println!("{:>7} {:>10} {:>10}", "threads", "mutex", "rwlock");
    for t in [1, 2, 4, 8, 16] {
        // Mutex: only one thread inside at a time.
        let m = run(t, || {
            let guard = mutex.lock().unwrap();
            black_box(*guard);
        });
        // Read-write lock: readers only, so all threads can be inside at once.
        let r = run(t, || {
            let guard = rwlock.read().unwrap();
            black_box(*guard);
        });
        println!("{t:>7} {m:>10.1} {r:>10.1}");
    }
}
```

Each run counts the total number of lock-read-unlock cycles across all threads. This ran on a 12th Gen Intel i5-1240P (12 cores, 16 hardware threads), built in release mode. I ran it three times; the table shows the median.

Total throughput, in millions of operations per second:

| Threads | Mutex | RW lock (read only) |
|--------:|------:|--------------------:|
| 1  | 94 | 69 |
| 2  | 26 | 23 |
| 4  | 13 | 16 |
| 8  | 10 | 12 |
| 16 | 9  | 10 |

Look at what happens going from one thread to two.

Both locks don't just stop scaling. They get **about 3x slower in total**: two threads together do far less work than one thread alone. And it keeps getting worse as we add threads. At 16 threads, both locks manage about a tenth of what a single thread did on its own.

The read-write lock column was also noisy. Across the three runs, its 4-thread number ranged from 12 to 18 while the mutex barely moved. Either way, the two locks end up in the same place.

The readers never block each other. Nobody ever waits for a writer. So where did the performance go?

## What a read-write lock actually does

Strip away the API, and a read-write lock is mostly a counter.

When a reader enters, it increments the reader count. When it leaves, it decrements it. A writer waits until that count is zero and then sets a flag so no new readers get in.

So a "read lock" is not a read. It is **two atomic writes** to a shared memory location — one on the way in, one on the way out.

A mutex does exactly the same thing: an atomic write to grab the lock, a write to release it.

Notice what that means. There is one lock, so there is one counter, and it lives at one address in memory. Every thread in our benchmark, whether it takes the mutex or a "shared" read lock, is writing to that *same few bytes*, millions of times a second.

You might think that's fine. It's just one integer, and an atomic increment is a single instruction. But the cores don't share one copy of memory. Each core works on its own private copy of that integer, kept in its own cache. When one core writes, every other core's copy goes stale, and the CPU has to sort that out before the next core can write.

That sorting-out is the expensive part. To see why, we need a quick look at how CPU caches work.

## A quick detour: cache coherence

Every core has its own private caches (L1 and L2). Memory is moved between caches in fixed-size chunks called **cache lines**, usually 64 bytes.

If two cores both have a copy of the same cache line, someone has to make sure they agree on what's in it. That's the job of the **cache coherence protocol**. Most modern CPUs use a variant of **MESI**, where each cache line in each core is in one of four states:

- **Modified** — I have the only copy, and I've changed it.
- **Exclusive** — I have the only copy, and it's clean.
- **Shared** — Several cores have a read-only copy.
- **Invalid** — My copy is stale; I can't use it.

The key rule is this:

**Many cores can read a cache line at the same time. Only one core can write to it.**

To write, a core must first get the line in the Modified or Exclusive state. That means sending a message to every other core that holds a copy and telling them to invalidate it. Then the next core that wants to touch the line has to fetch it back — from the other core's cache, not from its own.

This is called **cache line bouncing**. The line ping-pongs from core to core, and each hop costs tens to hundreds of cycles depending on how far apart the cores are. On a multi-socket server, crossing sockets is much worse.

## Putting it together

Now replay what happens when 16 threads take a read lock:

1. Core 0 wants to increment the reader count. It grabs the cache line in Modified state.
2. Core 1 wants to increment the reader count. It has to invalidate core 0's copy and pull the line over.
3. Core 0 wants to decrement the count on the way out. It has to pull the line back.
4. Repeat, for every core, twice per critical section.

The readers are *logically* parallel. Nobody is waiting on anybody. But *physically*, every single read lock acquisition is serialized on one cache line, because every reader writes to it.

The read-write lock promised that readers don't interfere with each other. Cache coherence says: if you write to shared memory, you interfere with everyone.

Compare that with threads that only *read* a shared value and never write to it. The line can sit in the Shared state in all 16 caches at once. No invalidations, no bouncing. That's what the read-write lock was supposed to give us, and what its reader count takes away.

## Why the RW lock is slower with one thread

There's a second, smaller cost. A read-write lock does more bookkeeping than a mutex: it has to check for waiting writers, handle writer preference, and track the reader count. A plain mutex in the uncontended case is about as simple as synchronization gets: one compare-and-swap in, one store out.

With one thread there's no coherence traffic at all, so this extra bookkeeping is all you see: 69M ops/sec vs 94M.

## So when *does* a read-write lock win?

This benchmark is a worst case: the critical section is so short that the lock *is* the whole workload.

If readers do real work while holding the lock, the read-write lock does pull ahead of the mutex. With a mutex, readers truly take turns doing that work. With a read-write lock, the work itself overlaps.

But the reader count still lives on one cache line, and every reader still writes to it twice. The longer the critical section, the smaller a fraction of the time goes to bouncing that line around, but it never goes away. Add enough cores and the bouncing wins again.

So the honest rule is:

**A read-write lock helps when the time spent *inside* the critical section is large compared to the cost of moving one cache line between cores.**

If your critical section is a hash map lookup or reading a few fields, which is the common case, it usually isn't. The lock is the bottleneck, and a read-write lock is still a lock that writes to shared memory.

## What to do instead

If you have a truly read-mostly workload and you need it to scale, the fix is to **stop readers from writing to shared memory**. A few ways people do this:

- **Per-core / distributed reader counts.** Give each core its own reader counter on its own cache line. Readers only touch their own line; the rare writer has to visit all of them. Linux's `percpu_rw_semaphore` and "big reader" locks work this way.
- **Sequence locks (seqlocks).** Readers don't write anything. They read a version number, read the data, and read the version number again. If it changed, they retry. Writers bump the version. Great for small data that's rarely updated. The Linux kernel uses this for the system clock.
- **RCU (Read-Copy-Update).** Readers just read a pointer, with no atomic writes at all. Writers make a new copy, swap the pointer, and free the old version once all readers are done with it. This is how Linux handles many of its hottest read-mostly data structures.
- **Just don't share.** Sometimes the best answer is to give each thread its own copy and sync occasionally.

Each of these makes writes more expensive in exchange for making reads free. That's the trade a read-write lock *claims* to make, but it can't, because its readers still write.

## The takeaway

"Readers don't block each other" is a statement about **logic**. Performance is decided by **hardware**.

And on modern hardware, the important question isn't "how many threads can hold this lock at once?" It's "how many cores are writing to this cache line?"

For a read-write lock, the answer is: every reader.

<br />

*If you want to try this yourself, grab the program above, drop it into a new Cargo project, and run `cargo run --release`. Your numbers will differ by CPU, especially on multi-socket machines, where cache lines have to cross sockets and things get much worse.*

*Inspired by [The Cost of Concurrency Coordination with Jon Gjengset](https://www.youtube.com/watch?v=tND-wBBZ8RY), a Jane Street talk.*
