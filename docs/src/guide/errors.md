# Errors

You cannot catch errors in Zote, so any error stops the script. There are three main types of errors. Each of them is printed with a message, and `zote` exits with the listed code:

| Error | When | Exit code |
|---|---|---|
| Syntax error | Before the script runs | 65 |
| Compiler error | Before the script runs | 65 |
| Runtime error | While the script runs | 70 |

## Syntax Errors

You get a syntax error when Zote does not understand the code. The message shows the line and column where Zote got stuck, and what it found there. Often, the mistake is just **before** this position. The most common one is a missing semicolon:

```text
[line: 2, col: 1] Compilation Error: 2 at 'print' Expect ';' after expression statement. In main.zote
```

Here, the semicolon is missing at the end of the first line. Note that syntax errors are shown as `Compilation Error` or `Scanning Error`.

## Compiler Errors

Other problems that are found before the script runs are shown as `COMPILER ERROR`, together with their position as `[line:column - line:column]`. You often get one when you use a variable that does not exist:

```zote
print([1, 2] >> map(str));
```

```text
COMPILER ERROR: [1:1 - 1:27] Var 'map' is not declared
```

In this case, we have forgotten `include!("stdlib");`.

## Runtime Errors

A runtime error is followed by a list of the functions that were running. The function where the error happened is first, and `script` is the code outside of all functions:

```zote
fn get_item(xs) -> {
  item := xs[10];
  item
}

print("Starting");
x := get_item([1, 2, 3]);
print(x);
```

```text
Starting
RUNTIME ERROR: Index 10 out of bound for list of length 3.
    (0) [line 2] in get_item
    (1) [line 7] in script
```

Some things to know about the line numbers:

- If the error happens in the last expression of a function, you might get the line where the function _starts_ instead. If it happens in the last expression of a script without a semicolon, you might get line 0.
- Line numbers in an included file belong to that file, but the name of the file is not shown. If a function you have not written yourself is at the top, such as `sum` or `join`, the problem is usually the values you passed to it. Look further down in the list for your own code.

## Crashes

Some mistakes crash Zote itself, instead of giving a normal error. You then get a message that starts with `thread 'main' panicked at`, followed by a position in the Zote source code, and the exit code 101. It does not say where in your script the problem is, but the rest of the message often gives a clue. See [Pitfalls and Limitations](pitfalls.md#crashes-and-infinite-loops) for a list of common causes.

## Debugging

The easiest way to find a problem is often to print values. As `print` returns its first argument, you can add it to the middle of a pipe, or put it around any expression, without changing the result:

```zote
include!("stdlib");

total := "1 2 3"
  >> split(" ")
  >> print
  >> map(int)
  >> sum;
```

```text
[1, 2, 3]
```

`print` does not show quotes around strings, so you cannot see the difference between `1` and `"1"`. Use `type_of` if you are unsure, such as with `>> map(type_of) >> print`.
