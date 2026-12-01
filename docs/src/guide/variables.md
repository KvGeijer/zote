# Variables and Blocks

## Declaring and Assigning

Use `:=` to declare a new variable, and `=` to give an existing variable a new value. A variable can hold any type of value, and can change type.

```zote
x := 1;      // Declare x
x = 2;       // Assign a new value to x
x = "two";   // It can also be another type
print(x);    // => two
```

You have to declare a variable before you can assign to it. Otherwise, you get an error when Zote compiles the script, before any of it runs.

```zote
x = 1;
```

```text
COMPILER ERROR: [1:1 - 1:7] Global var 'x' is not declared
```

You can combine assignment with most [operators](operators.md), so `x += 1` means `x = x + 1`.

An assignment is an expression that returns the assigned value, so you can use it inside other expressions. A declaration is not an expression, and cannot be used like this.

```zote
x := 0;
y := 0;
x = y = 5;
print(x + y);   // => 10
print(x += 1);  // => 6
```

You can also declare and assign several variables at once, which is described in [Pattern Matching](pattern_matching.md):

```zote
(a, b) := [1, 2];
(a, b) = [b, a];
print(a, " ", b);  // => 2 1
```

## Names

Names consist of letters, digits, and underscores, but cannot start with a digit. Letters outside of ASCII are allowed, so `år` is a valid name. Names cannot be any of the [reserved words](../reference/syntax.md#reserved-words).

`_` is a normal variable, but by convention you use it for values you do not care about.

## Blocks

A block `{ ... }` contains a sequence of statements. It is an expression, and its value is the value of its last expression, **if that expression is not followed by a semicolon**. Otherwise, its value is `nil`.

```zote
x := {
  a := 2;
  a * 3
};
print(x);  // => 6

y := {
  2;
};
print(y);  // => Nil
```

The whole script works in a similar way. If its last expression is not followed by a semicolon, its value is printed when the script ends (unless it is `nil`).

## Scope

A variable declared inside a block only exists within that block. If it has the same name as a variable outside of the block, it hides (_shadows_) the outer variable until the block ends. Assigning with `=` changes the outer variable instead.

```zote
x := 1;
y := 1;
{
  x := x + 10;  // Declares a new x, using the value of the outer one
  y = y + 10;   // Changes the outer y
  print(x);     // => 11
}
print(x);       // => 1
print(y);       // => 11
```

The variables of loops, function parameters, and `match` branches are also only available inside their bodies.

## Global Variables

Variables declared outside of all blocks and functions are _global_, and can be used anywhere in the script. Functions can even use globals that are declared further down, as long as the declaration has run before the function is called. A global that is used too early is `nil`.

```zote
fn show() -> print(message);

show();  // => Nil
message := "hi";
show();  // => hi
```

Declaring a global again does not create a new variable, but just changes the existing one.

> **Warning:** Functions are stored in normal variables, and all builtin and standard library functions are global. If you declare a global with the same name as a function, such as `len`, `sum` or `max`, you _replace_ that function everywhere. This can even break other functions in the standard library:
>
> ```zote
> include!("stdlib");
>
> len := 5;
> print(join(["a", "b"], "-"));  // join uses len, which is now 5
> ```
>
> ```text
> RUNTIME ERROR: Can only call functions, not Int
>     (0) [line 69] in join
>     (1) [line 4] in script
> ```
>
> It is safe to use these names inside blocks and functions, as you then shadow the function instead of replacing it.

## Statements and Semicolons

There are three types of statements:

- _Declarations_, such as `x := 2;` and `fn double(x) -> x * 2;`.
- _Expressions_, such as `print("hi");` and `x = 3;`. Everything except for declarations and includes is an expression, even `if` and loops.
- _Includes_, such as `include!("stdlib");`, which are described in [Files and Includes](files.md).

Statements end with a semicolon, and line breaks have no special meaning. You can leave out the semicolon:

- After the last expression of a block or script, which makes it the value of the block or script.
- After a block, or an `fn`, `if`, `for` or `while` that ends with a block.
- After a `match` expression.

```zote
fn greet(name) -> {
  print("Hi ", name);
}  // No semicolon needed

for name in ["Ada", "Alan"] {
  greet(name);
}  // No semicolon needed

for name in ["Grace"] greet(name);  // Needed, as the body is not a block
```

```text
Hi Ada
Hi Alan
Hi Grace
```

Declarations with `:=` always need a semicolon, even if they end with a block:

```zote
x := if true {
  1
} else {
  2
};  // Needed
print(x);  // => 1
```
