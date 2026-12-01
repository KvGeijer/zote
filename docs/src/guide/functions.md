# Functions

## Declaring Functions

Declare a function with `fn`, followed by its name, parameters, and body. The body can be any expression.

```zote
fn add(x, y) -> x + y;

fn describe(x) -> {
  doubled := x * 2;
  "Twice as much is " ++ str(doubled)
}

print(add(1, 2));   // => 3
print(describe(4));  // => Twice as much is 8
```

If the body is a block, the semicolon after the function is optional.

When you call a function, there cannot be a space before the parenthesis. `print(1)` works, but `print (1)` gives an error. The same goes for indexing, such as `xs[0]`.

## Lambdas

A _lambda_ is a function without a name. Write it as `\`, followed by its parameters without parentheses, `->`, and a body. If it has no parameters, write `\ -> body`.

```zote
add := \x, y -> x + y;
hello := \ -> print("Hello!");

print(add(1, 2));  // => 3
hello();           // => Hello!
```

`fn add(x, y) -> x + y;` and `add := \x, y -> x + y;` are equivalent, and both types of functions can call themselves. Zote calls both of them _closures_.

There is also a shorthand for lambdas that start with a pipe, `\>>`, which is described in [Pipes](pipes.md#pipe-lambdas).

## Returning Values

A function returns the value of its body. If the body is a block, this is its last expression, if it is not followed by a semicolon. Otherwise, the function returns `nil`.

Use `return` to return earlier. `return` without a value returns `nil`.

```zote
fn find(xs, wanted) -> {
  for i in [0:len(xs)] {
    if xs[i] == wanted return i;
  }
  nil
}

print(find([5, 6, 7], 6));  // => 1
print(find([5, 6, 7], 8));  // => Nil
```

## Parameters

You must call a function with the same number of arguments as it has parameters. There are no default values, and you cannot write functions that take a variable number of arguments.

A parameter can also be a [pattern](pattern_matching.md), which unpacks the argument:

```zote
fn distance((x1, y1), (x2, y2)) -> ((x1 - x2)^2 + (y1 - y2)^2) ^ 0.5;

print(distance([0, 0], [3, 4]));  // => 5

swap := \(a, b) -> [b, a];
print(swap([1, 2]));  // => [2, 1]
```

If you pass a collection to a function, the function can change its contents. This is described in [Collections](collections.md#collections-are-shared).

## Functions as Values

Functions are normal values, so you can store them in variables and lists, pass them to other functions, and return them:

```zote
fn twice(f, x) -> f(f(x));
fn adder(n) -> \x -> x + n;

print(twice(\x -> x * 3, 2));  // => 18
print(adder(10)(5));           // => 15

for f in [adder(1), adder(2)] print(f(0));
```

```text
18
15
1
2
```

## Captured Variables

A function can use variables from where it was created, even after that block or function has ended. It captures the variable itself and not just its value. So if the variable changes, all functions that captured it see the new value.

```zote
fn counter() -> {
  count := 0;
  fn increase() -> count += 1;
  fn get() -> count;

  [increase, get]
}

(increase, get) := counter();
increase();
increase();
print(get());  // => 2

// Each call to counter creates a new variable
(_, other_get) := counter();
print(other_get());  // => 0
```

Each iteration of a `for` loop has its own variable, so functions created in different iterations do not affect each other.

## Recursion

Functions can call themselves:

```zote
fn fib(n) -> if n < 2 n else fib(n - 1) + fib(n - 2);

print(fib(20));  // => 6765
```

Global functions can also call each other, no matter in which order they are declared. Inside a block or another function, a function can only use functions that were declared before it.

There is a limit of around 12 000 nested calls, after which you get a `STACK OVERFLOW` error.

## Builtin Functions

[Builtin functions](../reference/builtins.md), such as `print` and `len`, are part of the Zote interpreter. You use them like any other function, with two differences:

- Some of them take a variable number of arguments. For example, `zip` takes any number of collections.
- Their type is `Function`, while the type of all other functions is `Closure`.
