---
layout: post
title: "From fork() to execv(): How Pipes Connect Commands in Linux"
author: "Harin"
tags: Linux OperatingSystems Unix Shell
---

<br /><br />
![A terminal running cat test.txt | grep "hello"](/assets/how-pipes-connect-commands-in-linux/cover.png)
<br /><br />

If you've ever run something like `ls | wc` in a Unix-like terminal, you've used one of the most elegant features in Linux — **pipes** (`|`).

They let you chain commands together, sending the output of one command straight into another's input.
But how does that actually work under the hood? Let's dig in.

---

## How Bash Executes a Command

When you type a simple command like `ls` and hit Enter, Bash does a few things behind the scenes:

1. **Forks itself** using the `fork()` system call.
   This creates a *child process* — an almost exact copy of the Bash process.
2. Both parent and child now share the same **file descriptor table**, a key data structure we'll return to soon.
3. The child then calls `execv()` to replace its process image with the `ls` program.
   Essentially, the child *becomes* `ls`.
4. The parent (Bash) waits for it to finish using `wait()`.

---

## File Descriptors 101

Every open file or resource in Linux — files, sockets, devices — is represented by an integer called a **file descriptor**.
These are indexes into the process's *file descriptor table*, which holds references to kernel-level **file description objects** (the real data about the open file).

Since those file descriptions live in the kernel, they can be *shared* between processes.

---

## Standard File Descriptors

Every process starts with three standard descriptors:

| FD | Name   | Purpose                           |
|----|--------|-----------------------------------|
| 0  | stdin  | Input stream (usually keyboard)   |
| 1  | stdout | Output stream (usually terminal)  |
| 2  | stderr | Error stream (usually terminal)   |

A new process inherits *copies* of its parent's file descriptors, each referring to the same underlying open files. Standard descriptors are usually attached to your terminal during interactive sessions.

---

## Bringing It All Together

Now, imagine Bash forks *two* child processes — one for `ls`, another for `wc`.
By default, both children share the same stdin and stdout as the shell.
But we can connect them using a pipe.

When Bash calls `pipe()`, it gets back **two file descriptors**:

- One for reading
- One for writing

Here's the key trick:
Bash creates the pipe **before** forking the two children.
That way, both new processes inherit the pipe's file descriptors.

---

## Wiring Up the Pipe

Bash then rearranges the file descriptors so data flows the right way:

1. In the first child (`ls`), Bash makes **stdout (fd 1)** point to the **pipe's write end**.
2. In the second child (`wc`), Bash makes **stdin (fd 0)** point to the **pipe's read end**.

After that setup, each child calls `execv()` to run its command:

- The first one becomes `ls`
- The second one becomes `wc`

Now, `ls` writes its output to the pipe — which `wc` reads as input.

---

## Putting It All Together: `ls | wc`

Here's what happens in sequence:

1. Bash creates a pipe (two file descriptors).
2. Bash forks two children.
3. Child #1: replaces its `stdout` (fd 1) with the pipe's write end → becomes `ls`.
4. Child #2: replaces its `stdin` (fd 0) with the pipe's read end → becomes `wc`.
5. The pipe connects `ls` → `wc`.
6. `ls` writes filenames into the pipe; `wc` reads and counts them.

And that's how one of the most powerful shell features works — all built on simple system calls: `fork()`, `execv()`, and `pipe()`.

---

## Summary

The magic of `ls | wc` boils down to:

- Shared file descriptors
- Kernel-level pipes
- Clever use of process inheritance

Together, they create a lightweight but powerful communication channel between processes — the foundation of Unix pipelines.

---

[Check out this code snippet to see how the idea discussed above can be implemented!](https://gist.github.com/harin-ramesh/bd98d7975c1ed71dabf856cb9e081568)
