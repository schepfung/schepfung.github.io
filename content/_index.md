+++
title = 'Home'
date = 2023-01-01T08:00:00-07:00
draft = false
+++

You can't write wrong code in [**Schepfung**](https://github.com/schepfung).

```schepfung
let Port: Type = UnsignedInteger16 > 0;

let port = Port.from(process::readEnvironment("PORT"))
    handle (_: KeyError) {
        printLine("Port not provided, using default 8080");
        yield 8080;
    }
    handle (_: ConstraintViolationError | ParseError) {
        printLine(
            "Invalid port value, quitting with 1",
            stream: std::stderr(),
        );
        quit 1;
    };

printLine("Listening on port ${port}");
server.serve(port);
```

## Why _Schepfung_?

Like [Rust](https://rust-lang.org), _Schepfung_ emerged from a desire to make programs both
memory-safe and efficient without relying on garbage collection.

_Schepfung_ is not a rejection of Rust's philosophy, but an exploration of a different path toward
many of the same goals. We believe that there is more than one way to achieve memory safety,
efficiency, and reliability, and that different approaches can offer different advantages.

Our particular interest lies in how the complexity of programming is distributed between the
programmer, the language, and its implementation.

### Conceptual economy

We believe that the simplicity of a programming language should be measured not by how little it can
express, but by how few fundamental concepts a programmer must understand to express what they
intend.

A language can provide an extensive standard library without being conceptually complex. Conversely,
a language with relatively few features can be difficult to understand if those features follow
inconsistent or independent rules.

_Schepfung_ therefore emphasizes orthogonality, consistency, and the reuse of existing concepts.
Whenever a problem can be adequately expressed through existing mechanisms, introducing a new
mechanism should not be necessary.

Learning one part of the language should help programmers understand another.

### A different approach to memory safety

Consider the problem of reference validity.

```rust
use std::rc::{Rc, Weak};
use rand::random;

fn select_randomly(a: Weak<i32>, b: Weak<i32>) -> Weak<i32> {
    if random::<bool>() {
        a
    } else {
        b
    }
}

fn main() {
    let a = Rc::new(1);

    let result = {
        let b = Rc::new(2);

        select_randomly(
            Rc::downgrade(&a),
            Rc::downgrade(&b),
        )
    };

    match result.upgrade() {
        Some(value) => println!("{}", *value),
        None => println!("freed before access!"),
    }
}
```

Rust uses lifetime parameters to express relationships between references and the lifetimes of the
values they refer to. This enables powerful static guarantees without introducing runtime overhead
for lifetime checking.

```schepfung
let selectRandomly = function(&a: &Integer32, &b: &Integer32): Integer32 ! DanglingPointerError
    return if randomCondition() then a else b;

let a: Integer32 = 1;
let result: Integer32 ! DanglingPointerError = scope {
    let b: Integer32 = 2;
    yield selectRandomly(guardedPointerTo(a), guardedPointerTo(b));
};

printLine(result)
    handle (_: DanglingPointerError)
        printLine("freed before access!", stream: io::stderr());
```

_Schepfung_ takes a different approach by distinguishing between `Pointer` and `GuardedPointer`.

An ordinary `Pointer` cannot escape the scope of its originating value, and dereferencing it cannot
produce a fault due to an invalid reference.

A `GuardedPointer` may escape that scope, but dereferencing it may produce a fault. This possibility
is explicitly represented by its type and handled through the language's existing fault-handling
mechanism.

These approaches involve different trade-offs between static guarantees, flexibility, and runtime
cost. Neither is inherently superior in every situation.

What matters to _Schepfung_ is that potential reference invalidity can be expressed through a
concept that programmers already understand: faults.

### Explicitness with purpose

We do not believe that everything should be implicit, nor do we believe that everything should be
explicit.

Explicitness is valuable when it communicates intent or represents a meaningful decision. It becomes
a burden when it merely repeats information that can already be derived from the program.

What the compiler can resolve should be resolved by the compiler. What requires a programmer's
judgment should be made explicit to the programmer.

### Our goal

_Schepfung_ does not aim to eliminate the complexity inherent in programming. Nor does it seek to
replace every existing programming language.

Instead, we aim to minimize the accidental complexity introduced by the language itself, while
preserving the expressive power, safety, and efficiency necessary to solve real problems.

A programming language should be a tool for expressing thought, not an additional problem to solve.

## Code Examples

### "Hello, world!" Program

```schepfung
printLine("Hello, world!");
```

### Times Table

```schepfung
for i in inclusiveRange(2, 9) {
    for j in inclusiveRange(1, 9) do
        printLine("${i} * ${j} = ${i * j}");

    printLine();
};
```

### Triangular Star

```schepfung
for i in inclusiveRange(1, 20) {
    for range(i) do
        print("*");

    printLine();
};
```

### 99 Bottles of Beer

```schepfung
for i in inclusiveRange(99, 0, -1) {
    if i === 0 {
        printLine("No more bottles of beer on the wall, no more bottles of beer. ");
        printLine("Go to the store and buy some more, 99 bottles of beer on the wall.");
    } else if i === 1 {
        printLine("1 bottle of beer on the wall, 1 bottle of beer. ");
        printLine("Take one down and pass it around, no more bottles of beer on the wall. "):
    } else {
        printLine(f"{i} bottles of beer on the wall, {i} bottles of beer. ");
        printLine(f"Take one down and pass it around, {i-1} bottles of beer on the wall. ");
    };
};
```

### Print up to N

```schepfung
let n: Integer = inputInteger() handle quit 1;

for i in inclusiveRange(1, n) do
    printLine(i);
```
