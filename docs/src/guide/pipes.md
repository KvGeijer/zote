# Pipes

Pipes let you write a series of transformations in the order they happen. Compare a normal call with the same program using pipes:

```zote
include!("stdlib");

print(sum(map(split("1,2,3", ","), int)));  // => 6

"1,2,3" >> split(",") >> map(int) >> sum >> print;  // => 6
```

There is no difference in performance, so use the one that is easiest to read. Pipes work well when you have some data that goes through several steps. Normal calls are often clearer when there is no obvious data to start with.

## Piping to a Function

A pipe passes the value on its left as the **first argument** to the function on its right:

| Pipe | Same as |
|---|---|
| `x >> f` | `f(x)` |
| `x >> f()` | `f(x)` |
| `x >> f(y, z)` | `f(x, y, z)` |
| `x >> f >> g(y)` | `g(f(x), y)` |

Most functions therefore take the data as their first parameter, and it is a good idea to do the same in your own functions. Some functions instead take the _item_ first, and the collection last. This makes it easy to end a pipe by storing the result:

```zote
results := [];
"1,2,3" >> split(",") >> len >> push(results);
print(results);  // => [3]

if 3 >> in(results) print("Found it!");  // => Found it!
```

As `print` returns its first argument, you can put it in the middle of a pipe to see what happens there:

```zote
include!("stdlib");

[1:4] >> map(\x -> x * x) >> print >> sum >> print;
```

```text
[1, 4, 9]
14
```

## Piping to an Index or Slice

You can also pipe a value to an index or a [slice](collections/lists.md#slices):

```zote
include!("stdlib");

[3, 1, 2] >> sort >> [0] >> print;       // => 1
[3, 1, 2] >> sort >> [::-1] >> print;    // => [3, 2, 1]
"a=1,b=2" >> split(",") >> map(\>> split("=") >> [1]) >> print;  // => [1, 2]
```

## Pipe Lambdas

It is common to write lambdas that pipe their only argument through some steps. `\>>` is a shorthand for this, so that `\>> f(y) >> g` means `\x -> x >> f(y) >> g`.

```zote
include!("stdlib");

"1 2\n3 4"
  >> split("\n")
  >> map(\>> split(" ") >> map(int) >> sum)
  >> print;  // => [3, 7]

last := \>> [-1];
print(last([1, 2, 3]));  // => 3
```

This is also useful when you want to set all arguments of a function except for the first one, as in `filter(\>> geq(10))`.

## Piping to a Lambda

You can pipe a value directly to a lambda. The body of a lambda continues as far as possible, so it includes any pipes that follow it. Put the lambda in parentheses if you want to end it earlier:

```zote
5 >> \x -> x * 2 >> print;    // => 10
5 >> (\x -> x * 2) >> print;  // => 10
```

Both lines print `10`, but they work in different ways. In the first line, `print` is called inside of the lambda. In the second line, the lambda returns `10`, which is then piped to `print`.

## Piping to Other Expressions

The right side of a pipe must be a function name, a call, an index, or a lambda. If you want to pipe to a function from some other expression, such as a list, add `()` after it. Without `()`, the expression is not accepted.

If the right side is a call, the piped value is added to its arguments. So if a function _returns_ another function, and you want to pipe to the returned function, you also need an extra `()`:

```zote
fn adder(n) -> \x -> x + n;
adders := [adder(1), adder(2)];

10 >> adders[0]() >> print;  // => 11
10 >> adder(5)() >> print;   // => 15
```

Here, `10 >> adder(5)` would instead try to call `adder(10, 5)`, which gives an error.

## Pipes and Other Operators

Pipes are applied after all other operators, except for assignments. This means that everything to the left is evaluated first:

```zote
1 + 2 >> print;  // => 3

count := [1, 2, 3] >> len;
print(count);  // => 3
```

However, you cannot continue with another operator after a pipe. Code such as `xs >> len + 1` gives an error. Put the pipe in parentheses, or use a normal call:

```zote
xs := [1, 2, 3];

print((xs >> len) + 1);  // => 4
print(len(xs) + 1);      // => 4

if (2 >> in(xs)) and !in(5, xs) print("yes");  // => yes
```

Be extra careful with `!`, as `!x >> in(xs)` means `in(!x, xs)`. Write `!in(x, xs)` or `!(x >> in(xs))` instead.
