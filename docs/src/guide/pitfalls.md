# Pitfalls and Limitations

This page lists things that often surprise people who are new to Zote, and things that Zote cannot do. Most of them are described in more detail on other pages.

## Common Mistakes

| Problem | Explanation |
|---|---|
| `Var 'map' is not declared` | Start your script with [`include!("stdlib");`](../reference/stdlib.md). |
| `Can only call functions, not Int` | You might have [replaced a function](variables.md#global-variables) by using its name for a global variable, such as `sum := 0;`. |
| A value is printed twice | `print` returns its argument. [End the script with a semicolon](../getting_started/hello_world.md#leaving-out-the-semicolon). |
| A function returns `nil` | Its last expression [ends with a semicolon](functions.md#returning-values). |
| `print (x)` gives an error | There cannot be a space before the parenthesis in a call, or before the bracket when indexing. |
| `match` gives an error about a comma | There must be a comma after the [last branch](pattern_matching.md#match) as well, unless it is a block. |
| `match` gives an error about a length | Group patterns [only work on values that have a length](pattern_matching.md#match). |
| `xs >> len + 1` gives an error | You need [parentheses](pipes.md#pipes-and-other-operators) to use an operator after a pipe. |
| `!x >> in(xs)` gives the wrong result | It means `in(!x, xs)`. Write `!in(x, xs)`. |
| `if x -1 else 1` gives an error | It is read as [`if (x - 1)`](control_flow.md#if). |

## Surprising Behaviour

- **Numbers**
  - Dividing two Ints [cuts off the decimals](operators.md#arithmetic), so `7 / 2` is `3`.
  - `1 == 1.0` is [`false`](basic_types.md#mixing-types), and they are different keys in a dictionary.
  - `2.0` is [printed as `2`](basic_types.md#float).
  - Integers that are too large [are not detected](basic_types.md#int), and usually wrap around.
- **Operators**
  - `a or b` [gives `true`](operators.md#logical), and not `a`, if `a` is truthy.
  - `-2 ^ 2` is `4`, and `^` is [applied from left to right](operators.md#precedence).
- **Collections**
  - Assigning a collection or passing it to a function [does not copy it](collections.md#collections-are-shared), and neither does calling `list` on a list.
  - A negative index before the start of a list or string is [treated as 0](collections/lists.md#indexing).
  - Assigning to a slice [works differently](collections/lists.md#slices) from reading one, especially with negative numbers.
  - `split` [leaves out empty parts](collections/strings.md#splitting-and-joining).
  - Strings consist of bytes, so [characters outside of ASCII](collections/strings.md#non-ascii-text) are longer than 1.
  - Dictionaries [have no specific order](collections/dictionaries.md#looping).
  - `pop` on a priority queue [returns `[priority, value]`](collections/priority_queues.md), with the highest priority first.

## Crashes and Infinite Loops

These mistakes [crash Zote](errors.md#crashes), without showing where in your script they happened:

- Dividing an Int by the Int zero, with `/` or `%`.
- Assigning to an index after the end of a string.
- Calling [`log`](../reference/builtins.md#log) on an Int that is not positive, or with a base that is smaller than 2.
- Going over some of the [size limits](#size-limits).
- Using a function before it is declared, when both functions are inside a block or another function and use each other. Declare them as [globals](functions.md#recursion) instead.

`split(s, "")` never finishes. Use `list(s)` to split a string into characters. If your script seems to be stuck, you can stop it with Ctrl+C.

## Size Limits

Zote is made for small scripts, and has some limits that you can run into if your script gets long:

| What | Limit |
|---|---|
| Global variables | 256, including functions. The builtin functions use 39 of these, and the standard library another 33. |
| Constants in each function, or in the code outside of all functions | 255 different ones, such as numbers, strings, and functions. The code outside of all functions also includes the builtin functions, and the standard library if you use it. |
| Local variables in each function, or in the code outside of all functions | Around 255 at the same time. |
| Values written out in a list, such as `[1, 2, 3]` | 255. Lists can be longer if you create them in another way. |
| Nested function calls | Around 12 000. |

> **Warning:** You get **no error** if you have too many global variables. Instead, the new variables replace the builtin functions, so you might get strange errors such as `Can only call functions, not Int`. This leaves you with 217 global variables of your own, or 184 if you include the standard library.

If you run into these limits, move some of your code and variables into functions. If you have a lot of data in your script, you can move it to a file and use `read`.

## What Is Missing

Here are some features you might expect from other languages, and what you can use instead:

| Missing | Alternative |
|---|---|
| Tuples | Lists |
| Classes and structs (`struct` is a reserved word, but is not used) | Lists or dictionaries |
| List comprehensions | `map` and `filter` |
| Default values for parameters, and variable numbers of arguments | Pass all arguments, or pass a list |
| Sorting with your own comparison | [Sort a list of pairs](collections/lists.md#sorting) |
| Removing keys from dictionaries | [Create a new dictionary](collections/dictionaries.md#removing-keys) |
| String formatting | `++` and `str`, or several arguments to `print` |
| Catching errors | Check the values before you use them, for example with `in` or `get_or` |
| Lazy iterators | Lists. Even `[0:1000000]` creates the whole list. |
| Reading user input, and writing to files | Read input from a file with `read`, and redirect the output to a file |
