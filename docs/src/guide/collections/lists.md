# Lists

A list contains any number of values, which can have different types:

```zote
xs := [1, "two", [3, 4]];
print(xs);       // => [1, two, [3, 4]]
print(len(xs));  // => 3
print([]);       // => []
```

You can write at most 255 values between the brackets. You can still create longer lists in other ways, such as with ranges or `push`.

## Ranges

`[start:stop]` creates a list of integers from `start` up to, but not including, `stop`. You can add a step with `[start:stop:step]`, which can be negative. You always have to include both `start` and `stop`.

```zote
print([1:5]);      // => [1, 2, 3, 4]
print([0:10:3]);   // => [0, 3, 6, 9]
print([5:0:-1]);   // => [5, 4, 3, 2, 1]
print([5:0]);      // => []
```

There are no list comprehensions. Instead, use `map` and `filter` on a range or another list:

```zote
include!("stdlib");

[1:6] >> filter(\x -> x % 2 == 1) >> map(\x -> x * x) >> print;  // => [1, 9, 25]
```

## Indexing

The first index is 0, and negative indexes count from the end. An index after the end of the list gives an error.

```zote
xs := [10, 20, 30];
print(xs[0]);   // => 10
print(xs[-1]);  // => 30

xs[1] = 25;
xs[2] += 5;
print(xs);      // => [10, 25, 35]
```

> **Note:** A negative index before the start of the list does _not_ give an error, but is treated as 0. For example, `xs[-100]` is the first value.

Use [`get_or`](../../reference/builtins.md#get_or) to get a default value instead of an error when an index is too large:

```zote
print(get_or(5, [10, 20], "missing"));  // => missing
```

## Slices

A slice `xs[start:stop:step]` creates a new list from a part of another one, where `stop` is not included. You can leave out any of the parts. An end outside of the list does not give an error.

```zote
xs := [0:6];
print(xs[1:3]);    // => [1, 2]
print(xs[:2]);     // => [0, 1]
print(xs[-2:]);    // => [4, 5]
print(xs[::2]);    // => [0, 2, 4]
print(xs[::-1]);   // => [5, 4, 3, 2, 1, 0]
print(xs[4:100]);  // => [4, 5]
```

You can also assign to a slice, to replace several values at once. The number of new values must be the same as the number of values they replace.

```zote
xs := [0:6];
xs[1:3] = [10, 20];
print(xs);  // => [0, 10, 20, 3, 4, 5]

xs[::2] = [7, 7, 7];
print(xs);  // => [7, 10, 7, 3, 7, 5]
```

> **Note:** The indexes work differently when you assign to a slice. They are used as a range, so `xs[a:b:c] = ...` assigns to the indexes in `[a:b:c]`. If you leave out `start` it is 0, and if you leave out `stop` it is the length of the list, even when the step is negative. This means that `xs[-2:] = ...` and `xs[::-1] = ...` do not work as you might expect. It is safest to only use non-negative values for `start` and `stop`, and always include both of them if the step is negative.

## Adding and Removing Values

`push` adds a value to the end of a list, and `pop` removes and returns the last value. Both change the list. Note that the value comes first in `push`, so that you can pipe to it.

```zote
xs := [1, 2];
push(3, xs);
4 >> push(xs);
print(xs);       // => [1, 2, 3, 4]
print(pop(xs));  // => 4
print(xs);       // => [1, 2, 3]
```

`push` returns the pushed value, and not the list. `pop` gives an error if the list is empty.

There are no functions to add or remove values in other places, but you can create a new list with slices and `++`:

```zote
xs := [10, 20, 30];
print([5] ++ xs);            // => [5, 10, 20, 30]
print(xs[:1] ++ xs[2:]);     // => [10, 30]
```

## Sorting

[`sort`](../../reference/builtins.md#sort) returns a new list, sorted from smallest to largest. It does not change the original list. To sort from largest to smallest, reverse the result:

```zote
include!("stdlib");

print(sort([3, 1, 2]));            // => [1, 2, 3]
[3, 1, 2] >> sort >> rev >> print;  // => [3, 2, 1]
```

You cannot give `sort` your own way of comparing values. Instead, you can use that lists are compared by their first value that differs. Create pairs with what you want to sort by and the value, sort them, and then get the values back:

```zote
include!("stdlib");

["banana", "fig", "apple"]
  >> map(\word -> [len(word), word])
  >> sort
  >> map(\>> [1])
  >> print;  // => [fig, apple, banana]
```

Values with the same length are here sorted alphabetically, as the second value in the pair is then compared.

## Useful Functions

| Function | Description |
|---|---|
| [`map`](../../reference/stdlib.md#map) | Call a function on each value |
| [`filter`](../../reference/stdlib.md#filter) | Keep the values that meet a condition |
| [`sum`](../../reference/stdlib.md#sum), [`prod`](../../reference/stdlib.md#prod) | Add or multiply all values |
| [`maximum`](../../reference/stdlib.md#maximum), [`minimum`](../../reference/stdlib.md#minimum) | Find the largest or smallest value |
| [`all`](../../reference/stdlib.md#all), [`any`](../../reference/stdlib.md#any) | Check if all values, or at least one, meet a condition |
| [`in`](../../reference/builtins.md#in) | Check if a list contains a value |
| [`enumerate`](../../reference/stdlib.md#enumerate), [`zip`](../../reference/builtins.md#zip) | Combine values with their indexes, or with other collections |
| [`join`](../../reference/stdlib.md#join) | Join a list of strings into one string |

See the [list of all functions](../../reference/functions.md#lists-and-sequences) for more.
