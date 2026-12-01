# A Tour of Zote

In this tour we write a small program that summarizes temperatures from a file. Along the way, we look at the most important parts of Zote. Each section links to a page with more details.

## Variables and Values

Declare a variable with `:=`, and change it with `=`. Zote is dynamically typed, so you do not write any types.

```zote
city := "Lund";
temp := 12;
temp = temp + 3;
temp += 1;

print(city, ": ", temp);  // => Lund: 16
```

`print` takes any number of values, and prints them without spaces in between.

More: [Variables and Blocks](../guide/variables.md), [Basic Types](../guide/basic_types.md) and [Operators](../guide/operators.md).

## Lists

Lists are written with square brackets, and the first index is 0. Negative indexes count from the end, and `[start:stop]` gives you a part of the list, where `stop` is not included. You can also use `[start:stop]` on its own to create a list of integers.

```zote
temps := [12, 15, 9];

print(temps[0]);    // => 12
print(temps[-1]);   // => 9
print(temps[0:2]);  // => [12, 15]
print([1:5]);       // => [1, 2, 3, 4]
```

More: [Lists](../guide/collections/lists.md). There are also [strings](../guide/collections/strings.md), [dictionaries and sets](../guide/collections/dictionaries.md), and [priority queues](../guide/collections/priority_queues.md).

## Functions

Declare a function with `fn`, and write its body after `->`. If the body needs several steps, put them in a block `{ ... }`. The value of a block is its last expression, if that does not end with a semicolon. Therefore, you rarely need `return`.

```zote
fn double(x) -> x * 2;

fn average(a, b) -> {
  total := a + b;
  total / 2.0
}

print(double(4));      // => 8
print(average(3, 4));  // => 3.5
```

We divide by `2.0` since dividing two integers gives an integer, so `7 / 2` is `3`.

You can also create a function without a name, called a _lambda_, with `\parameters -> body`:

```zote
add := \x, y -> x + y;

print(add(1, 2));  // => 3
```

More: [Functions](../guide/functions.md).

## The Standard Library

Some functions, such as `print` and `split`, are _builtin_ and always available. Others, such as `map` and `sum`, are part of the _standard library_. To use them, start your script with `include!("stdlib");`:

```zote
include!("stdlib");

print(sum([12, 15, 9]));            // => 36
print(map([1, 2, 3], \x -> x * x));  // => [1, 4, 9]
```

If you get an error such as `Var 'map' is not declared`, you have probably forgotten this line. The [list of all functions](../reference/functions.md) shows which functions need it.

## Pipes

The pipe `>>` is the heart of Zote. It takes the value on its left, and passes it as the **first argument** to the function on its right. So `x >> f` means `f(x)`, and `x >> f(y)` means `f(x, y)`. This lets you write a series of steps in the order they happen:

```zote
include!("stdlib");

"12 15 9"
  >> split(" ")    // ["12", "15", "9"]
  >> map(int)      // [12, 15, 9]
  >> sum           // 36
  >> print;        // => 36
```

You often want a function that just pipes its argument through some steps. Instead of `\x -> x >> ...` you can then write `\>> ...`. Here we use it to handle each line of a text:

```zote
include!("stdlib");

"1 2 3\n4 5 6"
  >> split("\n")
  >> map(\>> split(" ") >> map(int) >> sum)
  >> print;  // => [6, 15]
```

More: [Pipes](../guide/pipes.md).

## Conditions and Loops

Conditions and loops do not need parentheses, and their bodies do not need to be blocks. An `if` is also an expression with a value, just like a block.

```zote
fn describe(temp) -> {
  if temp < 5 "cold"
  else if temp < 18 "mild"
  else "warm"
}

for temp in [3, 12, 25] {
  print(temp, " is ", describe(temp));
}
```

```text
3 is cold
12 is mild
25 is warm
```

More: [Control Flow](../guide/control_flow.md).

## Unpacking Values

You can unpack a list into several variables by writing a _pattern_ in parentheses. This works in declarations, loops, and function parameters:

```zote
(city, temp) := ["Lund", 12];
print(city);  // => Lund

for (name, value) in [["a", 1], ["b", 2]] {
  print(name, " = ", value);
}
```

```text
Lund
a = 1
b = 2
```

Patterns are also used by `match`, which picks the first branch that fits a value. Here, `_` is used for values we do not care about:

```zote
fn describe(point) -> match point {
  (0, 0) -> "the origin",
  (0, _) -> "on the y-axis",
  (x, y) -> "somewhere else",
};

print(describe([0, 3]));  // => on the y-axis
```

Note that patterns use parentheses while lists use square brackets. Zote has no tuples, so you always use lists to group values.

More: [Pattern Matching](../guide/pattern_matching.md).

## Putting It All Together

We now know enough to write our program. Create a file called `temperatures.txt`, with a city and some temperatures on each line:

```text
Lund: 12 15 9
Oslo: -3 0 3
Rome: 21 25 23
```

Then create `main.zote` in the same directory. It reads the file, turns each line into a list with a city and its temperatures, and prints a summary of each city:

```zote
include!("stdlib");

fn parse_line(line) -> {
  (city, temps) := line >> split(": ");
  [city, temps >> split(" ") >> map(int)]
}

fn average(values) -> float(sum(values)) / len(values);

fn describe(temp) -> {
  if temp < 5 "cold"
  else if temp < 18 "mild"
  else "warm"
}

cities := read("temperatures.txt")
  >> split("\n")
  >> map(parse_line);

for (city, temps) in cities {
  avg := average(temps);
  print(city, ": ", avg, " (", describe(avg), ")");
}

// Find the highest temperature of all cities
cities
  >> map(\(city, temps) -> maximum(temps))
  >> maximum
  >> print;
```

Running it with `zote main.zote` prints:

```text
Lund: 12 (mild)
Oslo: 0 (cold)
Rome: 23 (warm)
25
```

The averages are floats, but Zote leaves out the decimals when it prints a whole number.

## Where to Go Next

- Continue with the Language Guide, which starts with [Variables and Blocks](../guide/variables.md).
- Browse the [list of all functions](../reference/functions.md).
- Read [Pitfalls and Limitations](../guide/pitfalls.md), to avoid the most common surprises.
- Look at some larger [example programs](../guide/examples.md).
