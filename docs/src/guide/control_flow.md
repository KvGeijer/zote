# Control Flow

Conditions and loops are expressions, just like almost everything else in Zote. Their bodies can be any expression, and do not have to be blocks. This makes it possible to combine them freely:

```zote
grid := [[1, 0], [0, 1]];

for row in grid for item in row if item == 1 {
  print("Found a one!");
}
```

```text
Found a one!
Found a one!
```

Parentheses around the condition are optional.

## If

`if` evaluates its first branch if the condition is [truthy](basic_types.md#truthiness), and otherwise the `else` branch. Its value is the value of the chosen branch. If there is no `else` branch to choose, its value is `nil`.

```zote
x := 7;

if x > 5 {
  print("large");  // => large
}

size := if x > 100 "huge" else if x > 5 "large" else "small";
print(size);  // => large

print(if x > 100 "huge");  // => Nil
```

As the condition and the body are only separated by a space, a body that starts with `-` becomes part of the condition. For example, `if x -1 else 1` is read as `if (x - 1) ...`, which gives an error. Use a block, `if x { -1 } else 1`, or put parentheses around the body.

## Match

`match` compares a value to several patterns, and evaluates the branch of the first one that fits:

```zote
fn name(digit) -> match digit {
  0 -> "zero",
  1 -> "one",
  _ -> "many",
};

print(name(1));  // => one
print(name(7));  // => many
```

It is described in [Pattern Matching](pattern_matching.md#match).

## While Loops

`while` repeats its body for as long as the condition is truthy:

```zote
x := 1;
while x < 100 {
  x *= 2;
}
print(x);  // => 128
```

## For Loops

`for` evaluates its body once for each value in a list, string, or dictionary. To loop over a range of numbers, use a [range list](collections/lists.md#ranges) such as `[0:3]`, which does not include its end. The whole list is created before the loop starts.

```zote
for i in [0:3] print(i);

for char in "ab" print(char);

ages := dict([["Ada", 36]]);
for (name, age) in ages print(name, ": ", age);
```

```text
0
1
2
a
b
Ada: 36
```

Use [`enumerate`](../reference/stdlib.md#enumerate) to also get the index of each value, and [`zip`](../reference/builtins.md#zip) to loop over several collections at the same time:

```zote
include!("stdlib");

for (i, char) in enumerate("ab") print(i, ": ", char);

for (x, y) in zip([1, 2], [10, 20]) print(x + y);
```

```text
0: a
1: b
11
22
```

If you add values to a list while looping over it, the loop also goes through the new values. For a dictionary, the loop instead uses a copy from when it started.

## Break and Continue

`break` stops the innermost loop, and `continue` skips to its next iteration:

```zote
for i in [0:10] {
  if i == 1 continue;
  if i == 4 break;
  print(i);
}
```

```text
0
2
3
```

## Loops Have No Value

The value of a loop is always `nil`, and `break` cannot return a value. To create a list from a loop, push values to a list, or use [`map`](../reference/stdlib.md#map) or [`filter`](../reference/stdlib.md#filter):

```zote
include!("stdlib");

squares := [];
for x in [1:4] push(x * x, squares);
print(squares);  // => [1, 4, 9]

print([1:4] >> map(\x -> x * x));  // => [1, 4, 9]
```

## Return

`return` ends the current [function](functions.md#returning-values). Outside of functions, it ends the whole script. If you return a value from the script, it is printed (unless it is `nil`).

```zote
print("This is printed");
return;
print("This is not");
```

```text
This is printed
```
