# Operators

## Arithmetic

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `+` | Addition | `1 + 2` | `3` |
| `-` | Subtraction or negation | `1 - 2` | `-1` |
| `*` | Multiplication | `2 * 3` | `6` |
| `/` | Division | `7 / 2` | `3` |
| `%` | Modulo | `7 % 2` | `1` |
| `^` | Power | `2 ^ 3` | `8` |

Arithmetic only works on numbers and Bools. If the types are different, they are converted as described in [Mixing Types](basic_types.md#mixing-types). To join strings or lists, use [`++`](#append) instead of `+`.

**Division** of two Ints gives an Int, where the decimals are cut off. Use at least one Float to keep them.

```zote
print(7 / 2);         // => 3
print(-7 / 2);        // => -3
print(7 / 2.0);       // => 3.5
print(float(7) / 2);  // => 3.5
```

**Modulo** never gives a negative result, unlike in many other languages. This is handy for things like wrapping around the edges of a grid.

```zote
print(-1 % 5);  // => 4
print(7 % -5);  // => 2
```

**Power** gives an Int if both values are Ints and the exponent is not negative. Otherwise, it gives a Float.

```zote
print(2 ^ 10);   // => 1024
print(2 ^ -1);   // => 0.5
print(2 ^ 0.5);  // => 1.4142135623730951
```

> **Warning:** Dividing an Int by the Int zero, with `/` or `%`, crashes Zote itself. You get a Rust error message that does not say where in your script it happened. If one of the values is a Float, you instead get a normal error.

There are no bitwise operators. Use [functions](../reference/builtins.md#bitwise-functions) such as `bit_and` and `bit_xor` instead.

## Comparison

| Operator | Meaning |
|---|---|
| `==` | Equal |
| `!=` | Not equal |
| `<` | Less than |
| `<=` | Less than or equal |
| `>` | Greater than |
| `>=` | Greater than or equal |

You can use `==` and `!=` between any values. Values of different types are never equal, so `1 == 1.0` is `false`. Lists, strings, and dictionaries are equal if their contents are equal. Priority queues and builtin functions are never equal to anything, not even themselves. Other functions are only equal to themselves.

The other operators work between:

- Two numbers, where you can mix Ints and Floats.
- Two Bools, where `false` is less than `true`.
- Two strings, which are compared byte by byte. Uppercase ASCII letters come before lowercase ones.
- Two lists, where the first pair of different values decides. If there is no such pair, the shorter list is smaller.

Ordering any other combination gives an error.

```zote
print([1, 2] == [1, 2]);  // => true
print("apple" < "pear");  // => true
print("Z" < "a");         // => true
print([1, 9] < [2, 0]);   // => true
print([1] < [1, 0]);      // => true
```

You cannot chain comparisons. Instead of `1 < x < 5`, write `1 < x and x < 5`.

## Logical

| Operator | Meaning |
|---|---|
| `and` | True if both values are [truthy](basic_types.md#truthiness) |
| `or` | True if at least one value is truthy |
| `!` | True if the value is not truthy |

`and` and `or` only evaluate their right side if it is needed. The result is not always a Bool:

- `a and b` is `false` if `a` is not truthy, and otherwise `b`.
- `a or b` is `true` if `a` is truthy, and otherwise `b`.

```zote
print(0 and 5);   // => false
print(3 and 5);   // => 5
print(nil or 5);  // => 5
print(3 or 5);    // => true
print(!0);        // => true
```

This means that you can use `and` to only evaluate something when it is safe, such as `i < len(xs) and xs[i] == 0`. But you **cannot** use `or` to give a default value, as in some other languages, since `3 or 5` is `true` and not `3`.

## Append

`++` joins two lists or two strings into a new one, without changing the originals. Both sides must have the same type, so use [`str`](../reference/builtins.md#str) to convert other values to strings.

```zote
print([1, 2] ++ [3]);       // => [1, 2, 3]
print("Zo" ++ "te");        // => Zote
print("x = " ++ str(1.5));  // => x = 1.5
```

## Combined Assignment

You can combine assignment with the arithmetic operators, `++`, `and` and `or`:

```zote
x := 5;
x += 1;
x *= 2;
print(x);  // => 12

xs := [1];
xs ++= [2, 3];
print(xs);  // => [1, 2, 3]

ok := true;
ok and= x > 100;
print(ok);  // => false
```

`a += b` is just a shorter way of writing `a = a + b`. So if the left side contains a function call, as in `xs[f()] += 1`, the function is called twice.

## Pipes

The pipe `>>` passes a value to a function, so `x >> f(y)` means `f(x, y)`. It is described in [Pipes](pipes.md).

## Precedence

Operators further up in this table are applied first. Operators on the same row are applied from left to right, except for assignments, which are applied from right to left.

| | Operators |
|---|---|
| 1 | Calls `f(x)` and indexing `x[i]` |
| 2 | Unary `-` and `!` |
| 3 | `^` |
| 4 | `*`, `/`, `%` |
| 5 | `+`, `-`, `++` |
| 6 | `<`, `<=`, `>`, `>=` |
| 7 | `==`, `!=` |
| 8 | `and` |
| 9 | `or` |
| 10 | `>>` |
| 11 | `=`, `+=` and the other assignments |

Use parentheses to change the order. Here are some cases to watch out for:

- Unary `-` comes before `^`, so `-2 ^ 2` is `4`.
- `^` is applied from left to right, so `2 ^ 3 ^ 2` is `(2 ^ 3) ^ 2`, which is `64`.
- You cannot use two unary operators in a row, such as `!!x`. Write `!(!x)` instead.
- `>>` comes after the other operators, so `1 + 2 >> print` prints `3`, and `!x >> f` means `f(!x)`. To use the result of a pipe with another operator, you often need [parentheses](pipes.md#pipes-and-other-operators).

## Operators as Functions

The [standard library](../reference/stdlib.md#operator-functions) has functions for most of the operators, such as `add`, `mul` and `eq`. They are useful in pipes:

```zote
include!("stdlib");

[1, 2, 3] >> map(\>> mul(10)) >> print;   // => [10, 20, 30]
[1, 2, 3] >> filter(\>> geq(2)) >> print;  // => [2, 3]
```
