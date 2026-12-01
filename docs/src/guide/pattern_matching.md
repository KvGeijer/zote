# Pattern Matching

A _pattern_ describes what a value should look like, and can give names to its parts. You can use patterns in declarations, assignments, loops, function parameters, and `match` expressions.

There are three types of patterns, where the last one can contain other patterns:

| Pattern | Matches |
|---|---|
| A variable, such as `x` | Any value, which is stored in the variable |
| A constant, such as `1`, `-2.5`, `"a"`, `true` or `nil` | A value that is equal to the constant |
| A group of at least two patterns, such as `(x, 1)` | A list or string with the same length, where each item matches its pattern |

By convention, use the variable `_` for values you do not care about. You can use it several times in the same pattern.

Groups use parentheses, while lists use square brackets. You cannot use square brackets in a pattern, or use parentheses to create a list. There is no pattern for lists with zero or one item, as `(x)` is the same as `x`, or for "the rest" of a list.

## Unpacking Values

```zote
(a, b) := [1, 2];
(first, (x, y), _) := ["point", [3, 4], "unused"];
print(a, " ", b, " ", first, " ", x, " ", y);  // => 1 2 point 3 4

(a, b) = [b, a];  // Swap a and b
print(a, " ", b);  // => 2 1

for (name, age) in [["Ada", 36], ["Alan", 41]] print(name, ": ", age);

add := \(x, y) -> x + y;
print(add([1, 2]));
```

```text
1 2 point 3 4
2 1
Ada: 36
Alan: 41
3
```

You get an error if the value does not have the same length as the pattern, or if it is not equal to a constant:

```zote
(a, b) := [1, 2, 3];
```

```text
RUNTIME ERROR: Too many values to unpack in tuple assignment
    (0) [line 1] in script
```

This makes it possible to use constants to check that a value is what you expect. For example, `3 = len(xs);` gives an error unless the length of `xs` is 3.

In an assignment with `=`, but not in declarations, a pattern can also contain indexes and slices:

```zote
xs := [1, 2, 3];
(xs[0], xs[2]) = [xs[2], xs[0]];
print(xs);  // => [3, 2, 1]
```

## Match

`match` compares a value with each pattern in order, and evaluates the branch of the first pattern that matches. The whole expression has the value of that branch.

```zote
fn describe(command) -> match command {
  ("move", "up") -> "Going up",
  ("move", direction) -> "Moving " ++ direction,
  ("say", text) -> {
    // Use a block for longer branches
    quoted := "'" ++ text ++ "'";
    "Saying " ++ quoted
  }
  _ -> "Unknown command",
};

print(describe(["move", "up"]));    // => Going up
print(describe(["move", "left"]));  // => Moving left
print(describe(["say", "hi"]));     // => Saying 'hi'
print(describe(["a", "b", "c"]));   // => Unknown command
```

- There must be a comma after each branch, **even the last one**. The only exception is after blocks, where it is optional.
- If no pattern matches, you get an error. Add a last branch with `_` to handle all other values.
- A variable in a pattern is always a _new_ variable, and matches anything. You cannot use it to compare with an existing variable. Use `if` and `==` for that.
- You cannot add conditions to a branch, or match on types directly. However, you can match on the result of `type_of`:

```zote
fn describe(value) -> match type_of(value) {
  "Int" -> "a whole number",
  "String" -> "some text",
  _ -> "something else",
};

print(describe(5));     // => a whole number
print(describe("hi"));  // => some text
print(describe([]));    // => something else
```

> **Warning:** A group pattern checks the length of the value, so it gives an **error** if the value does not have a length, instead of trying the next branch. This happens for numbers, Bools, `nil`, and functions. If you need to handle both these and lists, check the type first. Constants do not have this problem, so you can also put them in earlier branches.
>
> ```zote
> match 5 {
>   (a, b) -> "a pair",
>   _ -> "something else",
> }
> ```
>
> ```text
> RUNTIME ERROR: Cannot get the length of a Int
>     (0) [line 1] in script
> ```
