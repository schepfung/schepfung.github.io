---
title: "Why I Built a Programming Language"
date: 2026-12-28T15:24:54+09:00
draft: false
---

[As I mentioned in my recap for the third week of December](https://me.shtelo.org/2026/12/week-1216/),
I started designing and building a new programming language on December 19. I called it Schepfung,
after the German word _Schöpfung_, which means “creation” and can refer to the creation of the
world. Here’s how I got to the point of thinking I should build a language of my own.

## It started with the garbage collector

Sometime around 2019, if I remember right, I built an eight-bit computer in Minecraft using full
adders. A bit was the smallest unit I had to work with. To represent a larger number, I needed more
bits, each with its own place value. It was the first time I really felt what it meant for digital
information to be discrete rather than continuous.

Not long after that, I started to understand how two’s-complement integers, Unicode and encodings
worked. Then came bitmap files, JPEG compression, and the difference between WAV and MP3. That was
when it hit me: everything in a computer really does come down to zeros and ones.

I started programming in Java, spent a few years with Python, and then moved on to TypeScript. Along
the way, I tried C, C++, Go, Rust, Ruby, and Kotlin, among others.

Rust was probably the one I liked best. I was drawn to how strictly it enforced its memory rules,
and to the fact that it was compiled. Around the time I started studying C seriously at university,
I also got interested in memory management and data structures. That was when I began to appreciate
how much time and space complexity mattered.

C doesn’t come with a garbage collector. To use it well, I had to think not only about the algorithm
but also about where the program put things: in the code or data segments, on the heap, or on the
stack. Of course, I could also use existing data structures and leave some of the harder parts to
them.

In all my years using Python, by contrast, I’d never really had to think about garbage collection. I
hadn’t even understood why an integer type would have a fixed maximum. I wasn’t asking when memory
would be reclaimed, and I sometimes held on to references in ways that kept memory alive longer than
I needed it.

Even precision is a resource. Floating-point formats divide a finite number of bits between
precision and range. Memory and computation really are precious.

## Where I got stuck with Rust

Maybe that’s why Rust seemed so remarkable when I discovered it after learning C. Here was a
language whose rules made it hard to forget about memory management. The compiler helped by
insisting I do certain things, and that felt like a way to make full use of what a computer could
do.

I still found parts of Rust hard to get used to. If I passed a value to a function and moved
ownership into it, I could no longer use the original binding to access the value. I could pass a
reference without transferring ownership, but sometimes I had to write explicit lifetime annotations
to state how the references related to one another. This was something new I had to learn; it didn’t
follow naturally from the way I already thought about programming.

I felt something similar about the `println!` macro. I could put a value inside the parentheses and
see it on standard output. But when I tried to find out what the `!` meant, I found myself staring
at a wall of unfamiliar code.

I wanted to understand the features of a programming language well enough that I could implement
them myself. With Rust, it felt as though some abstractions bundled together ideas I couldn’t yet
explain in terms I knew. Knowing how to program wasn’t enough for me. I had to learn to think in
Rust.

I tried for a while. Eventually, I gave up.

## A new programming language

I wanted to make a language as easy to use as Python, as safe as Rust, and as fast as C. So I
started making one.

I knew what I wanted from the language, and I didn’t want the standard to follow whatever happened
to get implemented. The standard should come first; the implementation should meet it. So I started
with the specification.

At first, I wanted to make errors impossible by construction. To attempt an operation like `a / b`,
you’d have to prove that `b` wasn’t zero. Otherwise, the program wouldn’t compile. I thought
branches and types could do the job: you could divide by `b` only on a branch where `b !== 0` was
already known.

But that didn’t cover things like a file read failing. What type should `input()` have if it’s
supposed to read from standard input but can’t produce a value?

I decided to let an operation’s result carry a fault. The problem wasn’t that a fault could occur.
The problem was letting the program use the result as if nothing had gone wrong.

That’s close in spirit to Rust’s `Result`. But I wanted the language itself to prevent the ordinary
use of a result with an unhandled fault, without making programmers work through separate variants
called `Ok` and `Err`.

So I made the possibility of a fault part of the type. You can attempt an operation that might fail.
To use its result as an ordinary value, you have to account for the fault. That may look a little
like a Java `throws` declaration, but instead of throwing an exception, the operation can return a
result that carries a fault.

That idea led me to design `GuardedMutual`, a type that checks dependent values when you make a
change, and to propose `GuardedPointer`, a type whose dereference may fail. It also led me to close
files when their scope ends rather than by having the programmer call `File.close()` and risk using
the file afterward. Closing can itself fail, so scope exit needed a way to report that: the
`ScopeExit` fault.

These looked like three completely different problems. Yet the same idea, allowing a type to express
the possibility of a fault, gave me a way to talk about all three. Each still needed its own
implementation. But the compiler’s job was to let programmers say how they wanted to handle a
problem without having to think through how the compiler did the work.

## Schepfung’s design philosophy

Four words capture what I wanted from Schepfung:

- **Orthogonality:** Combine independent features to express more complex behavior.
- **Explicitness:** Don’t hide the responsibilities that come with an operation.
- **Consistency:** Apply the same principles rather than making special cases.
- **Predictability:** Let programmers infer behavior from the syntax and naming rules.

If something you already know can help you understand a new operation, the language should let you
use it.

This is the part that matters most to me. Programmers should get to program. They shouldn’t have to
do the compiler’s job for it.

If a user can enter zero, it’s because the program lets them. It’s the programmer’s job to decide
how the program handles that case. Likewise, if a language lets a programmer make certain kinds of
mistakes, the compiler should catch the ones it can. That’s the compiler’s job.

A program was originally an account of what the machine should do so it could carry out repetitive
work quickly. A compiler could focus on translating those instructions. But today we wouldn’t expect
everyone who uses an operating system to know how it’s built, and we shouldn’t expect every
programmer to know a computer’s design inside out. A compiler can do more than take orders. It can
be a bridge between the programmer and the operating system: say when something doesn’t work,
understand what the programmer is asking for, and communicate that intent to the machine.

I built Schepfung to do that job well.
