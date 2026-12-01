# Basic Types

Zote has these types of values:

| Type | Example | Described in |
|---|---|---|
| Nil | `nil` | This page |
| Bool | `true` | This page |
| Int | `23` | This page |
| Float | `23.5` | This page |
| List | `[1, 2, 3]` | [Lists](collections/lists.md) |
| String | `"hello"` | [Strings](collections/strings.md) |
| Dictionary | `dict([["a", 1]])` | [Dictionaries and Sets](collections/dictionaries.md) |
| PriorityQueue | `priority_queue()` | [Priority Queues](collections/priority_queues.md) |
| Closure and Function | `\x -> x + 1` | [Functions](functions.md) |

This page describes the first four, which are the _primitive_ types. Use [`type_of`](../reference/builtins.md#type_of) to get the type of a value as a string:

```zote
print(type_of(23));  // => Int
print(type_of(23) == "Int");  // => true
```

## Nil

`nil` represents that something is missing. For example, it is the value of a loop, and of a block that ends with a semicolon. It is printed as `Nil`.

## Bool

A Bool is either `true` or `false`.

## Int

An Int is a 64-bit signed integer. Write it as a whole number without leading zeros, such as `23` or `-4`.

Zote does not check if an integer becomes too large. In a normal (release) installation, it usually wraps around:

```zote
print(9223372036854775807 + 1);  // => -9223372036854775808
```

## Float

A Float is a 64-bit floating point number. It must have digits on both sides of the decimal point, such as `0.5` or `23.0`. There is no scientific notation, such as `1e5`.

Whole floats are printed without decimals, so they look just like integers. If you are unsure, use `type_of`.

```zote
print(2.5);           // => 2.5
print(2.0);           // => 2
print(type_of(2.0));  // => Float
```

## Mixing Types

When you use an arithmetic operator on two different primitive types, one of the values is first converted so that they have the same type. The order is Bool → Int → Float, and the value is converted to the type furthest to the right. `false` becomes `0` and `true` becomes `1`. Two Bools are both converted to Ints. You cannot do arithmetic with `nil`.

```zote
print(1 + 0.5);      // => 1.5
print(true + 1);     // => 2
print(true + true);  // => 2
```

Comparisons do not work in the same way. `==` **does not convert types**, so an Int is never equal to a Float or a Bool. However, you can use `<`, `<=`, `>` and `>=` between an Int and a Float.

```zote
print(1 == 1.0);         // => false
print(1 == float(1));    // => false
print(1.0 == float(1));  // => true
print(1 <= 1.0);         // => true
```

## Converting Between Types

| Function | Converts to |
|---|---|
| [`int`](../reference/builtins.md#int) | An Int, from a number, Bool or String. Decimals are cut off. |
| [`float`](../reference/builtins.md#float) | A Float, from a number, Bool or String. |
| [`floor`](../reference/builtins.md#floor) and [`ceil`](../reference/builtins.md#ceil) | An Int, by rounding down or up. |
| [`str`](../reference/builtins.md#str) | A String, from any value. |
| [`bool`](../reference/stdlib.md#bool) | A Bool, based on the truthiness of the value. Requires the standard library. |
| [`list`](../reference/builtins.md#list) | A List, from a String or Dictionary. |

```zote
print(int("42") + 1);    // => 43
print(int(2.7));         // => 2
print(ceil(2.1));        // => 3
print(str(42) ++ "!");   // => 42!
```

Some places expect an integer but also accept other numbers, such as list indexes, slices, and the `bit_` functions. These round floats to the _nearest_ integer, instead of cutting off the decimals.

## Truthiness

You can use almost any value as a condition, such as in an `if` or with `and`. Zote then checks if the value is _truthy_:

| Type | Not truthy | Truthy |
|---|---|---|
| Nil | `nil` | |
| Bool | `false` | `true` |
| Int and Float | `0` and `0.0` | All other numbers |
| Collections | Empty ones, such as `[]` and `""` | All others |
| Functions | Gives an error | Gives an error |

This is for example useful to loop until a collection is empty:

```zote
stack := [1, 2, 3];
while stack {
  print(pop(stack));
}
```

```text
3
2
1
```
