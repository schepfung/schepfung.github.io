+++
title = 'Learn Schepfung'
date = 2026-12-28T15:39:49+09:00
draft = false

[menus.main]
weight = 15
+++

A guide for programmers who already know another programming language. You do not need to relearn
what a variable, function, loop, or type is. This guide concentrates on how those familiar ideas are
expressed in Schepfung, and on the few concepts that make Schepfung different.

> Schepfung Core 1.0 is under development. The specification and the implementation are not the
> same thing. The examples in the first part of this guide use features already described in the
> compiler's [changelog](https://github.com/schepfung/schepfung/blob/main/CHANGELOG.md).
> The final section introduces the wider design without implying that the current compiler
> implements every feature. The runnable snippets below were checked using compiler revision
> [69616df](https://github.com/schepfung/schepfung/commit/69616df522de8a3128f854f31a33ba3533163231).

## 1. Getting started

The current bootstrap compiler runs on a 64-bit POSIX environment with Clang. Obtain the source and
build the compiler from the LLVM IR provided in the repository:

```sh
git clone https://github.com/schepfung/schepfung.git
cd schepfung
mkdir -p build
clang -O0 -Wno-override-module bootstrap/schc.ll "$PWD/runtime/compiler_driver.c" -o build/schc
```

Schepfung source files use the `.schepf` extension. Save the following as `hello.schepf` in the
repository directory:

```schepfung
printLine("Hello, world!");
```

Compile and run it:

```sh
build/schc -o hello hello.schepf
./hello
```

```text
Hello, world!
```

`printLine` writes the value followed by a line feed. We will return to the question of
what happens when output fails in section 6.

Consult the [compiler README](https://github.com/schepfung/schepfung#현재-컴파일러-실행) and
[Core 1.0 specification](https://github.com/schepfung/schepfung/blob/main/docs/core/1.0.md) for
the latest build instructions and implementation status.

## 2. Names, values, and types

Use `let` to introduce a name and `hold` to introduce a mutable variable.

```schepfung
let limit: Integer32 = 10;
hold count = 0;
count = count + 1;
printLine(count);
```

The type annotation follows a colon. If the type can be inferred, it can be omitted. Here, the
first binding cannot be reassigned, while the second is inferred as mutable. The mutable type
can also be written explicitly as `*Integer32`:

```schepfung
let total: *Integer32 = 0;
total = 42;
printLine(total);
```

This distinction belongs to the type system, not just the spelling of a declaration.
`let` accepts an explicitly mutable type, and `hold` requires a mutable type when
a type annotation is present. A mutable variable may be declared without an initializer,
provided that every possible path initializes it before reading it.

Types are conventionally named with an uppercase initial; ordinary values and callable names
start lowercase. `Boolean` names a type, while `true` and `false` name its two values.
Similarly, `Null` is a type and `null` is its value.

## 3. Control flow is an expression

If you know expression-oriented languages, much of Schepfung will feel familiar. Even an
`if` or a `scope` can produce a value.

```schepfung
let number: Integer32 = 7;
let description = if number > 0 then "positive" else "non-positive";
printLine(description);
```

The word `then` marks the boundary between the condition and the following expression.
It can be omitted when the body starts with a block. Conditions require Boolean values.

A loop can be used for its effects, just as in other languages:

```schepfung
hold index = 0;
hold total = 0;
while index < 5 {
    total = total + index;
    index = index + 1;
};
printLine(total);
```

This prints `10`. Notice the semicolon after the closing brace of the loop.
Every expression used as a statement is terminated by a semicolon, including a block-shaped
`if` or `while`. A semicolon discards an expression's result when used as a statement; it does not erase its effects.

To evaluate a block and produce a value, use `scope` and `yield`:

```schepfung
let result = scope {
    let intermediate = 6;
    yield intermediate * 7;
};
printLine(result);
```

The result is `42`. `yield` exits the closest value-producing scope; `return` exits a function.
A normally completed scope without a yielded value produces `null`.

## 4. Functions

A function is a value. Use `function` to create it and bind that value to a name.

```schepfung
let add = function(left: Integer32, right: Integer32): Integer32 {
    return left + right;
};
printLine(add(20, 22));
```

The return type is written after the parameter list. A function definition is an expression
too, so its binding ends with a semicolon.

The default for ordinary value arguments is copying, rather than implicit sharing of the
caller's storage. This matters when working with mutable data. When the function genuinely
needs to access existing storage, an address can express that relationship explicitly;
see the [memory and lifetime design](https://github.com/schepfung/schepfung/blob/main/docs/design/memory.md).

## 5. Type unions and the absence of a value

A value may belong to any of several types. Combine those types with the union operator `|`.

```schepfung
let nickname: String | Null = null;
let displayName: String = nickname ?? "anonymous";
printLine(displayName);
```

Here, `String | Null` is a union of two ordinary value types. The `??` operator evaluates
its right operand only if its left operand contains `null`. It does not treat an empty
string, zero, or `false` as absence.

Other expressions can also narrow the possibilities. For example, a successful comparison
of an immutable nullable value against `null` lets the corresponding branch work with the
non-null type.

```schepfung
let name: String | Null = null;
let label = match getType(name) {
    String then name,
    Null then "unknown",
};
print(label);
```

Try changing `null` to a string. A match evaluates its subject once and selects a matching branch. A type match can distinguish
the actual member of a union. Branches must cover the possible cases, either explicitly or
with an `otherwise` branch.

## 6. Faults are not null

This is one of the central ideas of Schepfung. An operation may be valid to attempt even when
success cannot be guaranteed. Failure is not the same thing as a legitimate absence of a value.

Recall the first program in this guide. A write can fail, so `printLine` has the return type
`Null ! WriteError`. You can choose to discard its result, including the possible fault, or
explicitly handle the write failure:

```schepfung
printLine("Hello, world!");
printLine("Hello, world!") handle quit 1;
```

The first statement discards the result of `printLine`, even if it contains a fault. The second
ends the program with exit status 1 if the output operation fails. Use the latter when successful
output matters to the program's contract.

Consider the return contract of a line-reading operation:

```schepfung
String ! ReadError, InvalidUTF8Error
```

The successful value is a string; the contract also permits the specified faults.
The `!` in a type contract introduces faults; it is not another spelling of the union
operator. You can keep a potentially faulty result, pass it to a function that accepts
its contract, or return it to a caller that accepts the faults. You cannot freely use it
as a fault-free string without accounting for the possible faults. For example, this declaration is
rejected by the compiler:

```schepfung
let line: String = inputLine();
```

The declared type does not permit the faults that the input operation can return.

A handler specifies what happens if a particular fault occurs:

```schepfung
let line = inputLine()
    handle (_: InvalidUTF8Error) "[invalid UTF-8]"
    handle (_: ReadError) quit 1;
print(line) handle quit 2;
```

An invalid UTF-8 line produces the replacement string. A read failure ends the program with
status 1. On the ordinary success path, neither handler executes.

If the same fallback applies to every possible fault, use `!!`:

```schepfung
let line = inputLine() !! "[input failed]";
print(line) handle quit 2;
```

The right operand is evaluated only when the left operand carries a fault. Compare:

- `a ?? b`: use `b` if the ordinary value of `a` is `null`.
- `a !! b`: recover from a fault in `a` by evaluating `b`.
- `a handle (error: SomeError) ...`: handle the specified fault type.

These operations answer different questions. They are not interchangeable.

An empty handler can recover from input faults with `null`:

```schepfung
let line = inputLine() handle;
print(line ?? "[input failed]") handle quit 2;
```

Try this program with a normal line, an empty input stream, and invalid UTF-8. Save it as
`input.schepf` and compile it with `build/schc -o input input.schepf`.

```sh
printf 'hello\n' | ./input
./input < /dev/null
printf '\377\n' | ./input
```

 `inputLine()`
preserves the line terminator when present. On end-of-file, it returns a successful empty
string rather than a fault or `null`. Only the fault recovery path in this example produces
the fallback text.

For the full fault model, including results that contain more than one fault, see
[Execution and failures](https://github.com/schepfung/schepfung/blob/main/docs/design/execution.md).

## 7. Designing with contracts

The broader Core 1 design also includes constraints, typed collections, explicit resource
lifetimes, and more. The following is a **design example**, not a claim that every feature
shown is available in the current bootstrap compiler.

```schepfung
let summarize = function(values: List<Integer64>) {
    hold total: *Integer64 = 0;
    for value in values {
        total = total + value;
    };

    let first: Integer64 | Null =
        if values.length > 0 then values[0] else null;

    printLine(total) handle quit 1;
    if first == null {
        printLine("empty") handle quit 1;
    } else {
        printLine(first) handle quit 1;
    };
};
```

This is adapted from the [Core 1.0 reference programs](https://github.com/schepfung/schepfung/blob/main/docs/core/1.0-programs.md).
Notice that the same concepts apply even as the program grows: mutable storage, iteration,
a type union, a conditional expression, and explicit recovery. In the design, indexing an
empty list may produce a fault, but the length check supplies the required guarantee.

A scope can also own resources, such as an open file. Its lifetime determines when those
resources are released. If cleanup itself fails, that failure needs to be represented and
handled; closing a file is not assumed to succeed simply because the program is leaving a scope.
`quit` starts termination of the entire program, including scope cleanup. It is not a
command for exiting one lexical block.

Schepfung places the burden of establishing and checking contracts on the compiler wherever
possible, while leaving decisions about how to recover from faults to the programmer.

## 8. What to read next

If you want to understand how Schepfung expresses a particular feature, follow the authoritative
design documents rather than treating examples in this guide as the standard:

- [Core 1.0 specification and implementation status](https://github.com/schepfung/schepfung/blob/main/docs/core/1.0.md)
- [Types and values](https://github.com/schepfung/schepfung/blob/main/docs/design/types.md)
- [Control flow and syntax](https://github.com/schepfung/schepfung/blob/main/docs/design/syntax.md)
- [Mutability, copying, and lifetimes](https://github.com/schepfung/schepfung/blob/main/docs/design/memory.md)
- [Execution and faults](https://github.com/schepfung/schepfung/blob/main/docs/design/execution.md)
- [Collections and generics](https://github.com/schepfung/schepfung/blob/main/docs/design/collections-and-generics.md)
- [Core 1.0 reference programs](https://github.com/schepfung/schepfung/blob/main/docs/core/1.0-programs.md)

The best way to learn Schepfung is to use familiar concepts first and notice where the
language asks you to make an additional decision. Those decisions should represent real
responsibilities in the program, not a ceremony required by the compiler.
