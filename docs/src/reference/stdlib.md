# Standard Library

The standard library is written in Zote, and comes with every installation. To use it, start your script with:

```zote
include!("stdlib");
```

**The examples on this page leave out this line.** The functions are listed in alphabetical order, except for the [operator functions](#operator-functions) at the end. To find a function by what it does, see [All Functions](functions.md).

In the descriptions, a _sequence_ is anything you can use in a `for` loop: a list, a string, or a dictionary. When you go through a string you get its characters, and for a dictionary you get `[key, value]` lists. A _predicate_ is a function that takes one value, and returns something [truthy](../guide/basic_types.md#truthiness) if the value meets a condition.

### `abs`

`abs(number)` returns the absolute value of a number.

```zote
print(abs(-5));  // => 5
```

### `all`

`all(sequence, predicate)` returns `true` if **all** values meet the condition, or if there are no values. Otherwise, it returns `false`. It stops at the first value that does not meet the condition.

```zote
print([1, 2, 3] >> all(\x -> x > 0));  // => true
print([1, 2, 3] >> all(\x -> x > 1));  // => false
```

### `any`

`any(sequence, predicate)` returns `true` if **at least one** value meets the condition. Otherwise, or if there are no values, it returns `false`. It stops at the first value that meets the condition.

```zote
print([1, 2, 3] >> any(\x -> x > 2));  // => true
print([1, 2, 3] >> any(\x -> x > 3));  // => false
```

### `bool`

`bool(value)` converts a value to `true` or `false`, based on its [truthiness](../guide/basic_types.md#truthiness). Gives an error for functions.

```zote
print(bool("text"));  // => true
print(bool(0));       // => false
```

### `const`

`const(ignored, value)` returns its second argument. This is useful in a pipe, such as to create a list where all items have the same value:

```zote
[0:3] >> map(\>> const(7)) >> print;  // => [7, 7, 7]
```

If the value is a collection, be careful about where it is created. With `map(\>> const([]))`, each item gets its own list, as `[]` is evaluated each time. But if you store the list in a variable first, all items [share the same list](../guide/collections.md#collections-are-shared).

### `enumerate`

`enumerate(sequence)` returns a list of `[index, value]` lists, where the first index is 0.

```zote
print(enumerate("ab"));  // => [[0, a], [1, b]]

for (i, name) in enumerate(["Ada", "Alan"]) print(i, ": ", name);
```

```text
[[0, a], [1, b]]
0: Ada
1: Alan
```

### `filter`

`filter(collection, predicate)` creates a new list or string, with only the values that meet the condition. If the collection is a string, the result is also a string.

It does not work directly on dictionaries, so convert them with [`list`](builtins.md#list) first. See [Removing Keys](../guide/collections/dictionaries.md#removing-keys) for an example.

```zote
print([1:7] >> filter(\x -> x % 2 == 0));    // => [2, 4, 6]
print([1:7] >> filter(\>> gt(4)));           // => [5, 6]
print("banana" >> filter(\>> neq("a")));     // => bnn
```

### `insert`

`insert(item, set)` adds an item to a set, and returns the item. This changes the set. The item must be a valid [dictionary key](../guide/collections/dictionaries.md#keys).

If you use it on a normal dictionary, it sets the value of the key to `nil`.

```zote
seen := set();
insert(1, seen);
2 >> insert(seen);
print(len(seen));  // => 2
```

### `join`

`join(sequence, separator)` joins strings into a single string, with the separator between them. Use an empty string as the separator to join them directly. Gives an error if any value is not a string, so use `map(str)` first for other values. See also [`split`](builtins.md#split).

```zote
print(["a", "b", "c"] >> join(", "));        // => a, b, c
print([1, 2, 3] >> map(str) >> join(""));    // => 123
```

### `keys`

`keys(dict)` returns a list of all the keys in a dictionary, or the items in a set, in no specific order. See also [`values`](builtins.md#values).

```zote
ages := dict([["Ada", 36], ["Alan", 41]]);
print(keys(ages) >> sort);  // => [Ada, Alan]
```

### `map`

`map(sequence, f)` calls the function `f` on each value, and returns a **list** of the results. This is also the case for strings and dictionaries.

```zote
print([1, 2, 3] >> map(\x -> x * x));                // => [1, 4, 9]
print("123" >> map(int));                            // => [1, 2, 3]
print(dict([["a", 1]]) >> map(\(k, v) -> v + 1));    // => [2]
```

### `max`

`max(x, y)` returns the larger of **two** values. Use [`maximum`](#maximum) for a collection.

```zote
print(max(3, 7));  // => 7
```

### `maximum`

`maximum(sequence)` returns the largest value, or `nil` if there are no values. Gives an error if the values cannot be [compared](../guide/operators.md#comparison). Use [`max`](#max) to compare two values.

```zote
print(maximum([3, 7, 5]));  // => 7
print(maximum([]));         // => Nil
```

### `min`

`min(x, y)` returns the smaller of **two** values. Use [`minimum`](#minimum) for a collection.

```zote
print(min(3, 7));  // => 3
```

### `minimum`

`minimum(sequence)` returns the smallest value, or `nil` if there are no values. Gives an error if the values cannot be [compared](../guide/operators.md#comparison). Use [`min`](#min) to compare two values.

```zote
print(minimum([3, 7, 5]));  // => 3
```

### `prod`

`prod(list)` multiplies all the numbers in a list. Unlike [`sum`](#sum), it gives an error if the list is empty.

```zote
print(prod([2, 3, 4]));  // => 24
```

### `rev`

`rev(collection)` returns a new list or string in the opposite order. It does not work on dictionaries. `rev(xs)` is the same as `xs[::-1]`.

```zote
print(rev([1, 2, 3]));  // => [3, 2, 1]
print(rev("abc"));      // => cba
```

### `sum`

`sum(sequence)` adds all the numbers, and returns `0` if there are none. Use [`join`](#join) to combine strings.

```zote
print(sum([1, 2, 3.5]));  // => 6.5
print(sum([]));           // => 0
```

### `trim`

`trim(string)` returns a new string, without any spaces and line breaks (`\n` and `\r`) at the start and end. It does not remove tabs.

```zote
print("[", trim("  hello \n"), "]");  // => [hello]
```

## Operator Functions

These functions do the same thing as the [operators](../guide/operators.md). They are useful in pipes, especially together with [pipe lambdas](../guide/pipes.md#pipe-lambdas).

| Function | Same as |
|---|---|
| `add(x, y)` | `x + y` |
| `sub(x, y)` | `x - y` |
| `mul(x, y)` | `x * y` |
| `div(x, y)` | `x / y` |
| `mod(x, y)` | `x % y` |
| `neg(x)` | `-x` |
| `eq(x, y)` | `x == y` |
| `neq(x, y)` | `x != y` |
| `lt(x, y)` | `x < y` |
| `leq(x, y)` | `x <= y` |
| `gt(x, y)` | `x > y` |
| `geq(x, y)` | `x >= y` |
| `not(x)` | `!x` |
| `append(x, y)` | `x ++ y` |

In a pipe, the piped value is always the first argument. So `x >> sub(1)` means `x - 1`, and `x >> geq(10)` means `x >= 10`.

```zote
[1, 5, 10]
  >> filter(\>> geq(5))
  >> map(\>> sub(1))
  >> print;  // => [4, 9]
```

There are no functions for `^`, `and` and `or`. Use a lambda instead, such as `\x -> x ^ 2`.
