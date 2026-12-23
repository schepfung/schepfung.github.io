+++
title = 'Home'
date = 2023-01-01T08:00:00-07:00
draft = false
+++

You can't write wrong code in [**Schepfung**](https://github.com/schepfung).

## Code Examples

### "Hello, world!" Program

```schepfung
println("Hello, world!");
```

### Times Table

```schepfung
for i in rangeInclusive(2, 9) {
    for j in rangeInclusive(1, 9) do
        println("${i} * ${j} = ${i * j}");

    println();
};
```

### Triangular Star

```schepfung
for i in rangeInclusive(1, 20) {
    for range(i) do
        print("*");

    println();
};
```

### 99 Bottles of Beer

```schepfung
for i in rangeInclusive(99, 0, -1) {
    if i === 0 {
        println("No more bottles of beer on the wall, no more bottles of beer. ");
        println("Go to the store and buy some more, 99 bottles of beer on the wall.");
    } else if i === 1 {
        println("1 bottle of beer on the wall, 1 bottle of beer. ");
        println("Take one down and pass it around, no more bottles of beer on the wall. "):
    } else {
        println(f"{i} bottles of beer on the wall, {i} bottles of beer. ");
        println(f"Take one down and pass it around, {i-1} bottles of beer on the wall. ");
    };
};
```

### Print up to N

```schepfung
let n = inputInteger();

for i in rangeInclusive(1, n) do
    println(i);
```
