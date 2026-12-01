# Hello, World!

As is tradition, our first program prints _Hello, World!_. Create a file called `main.zote` with this line:

```zote
print("Hello, World!");
```

Then run it with `zote`:

```sh
zote main.zote
```

```text
Hello, World!
```

## Leaving Out the Semicolon

A script can also end with a value. If its last expression does not end with a semicolon, Zote prints the value of that expression, unless it is `nil`. This means that we can make the program even shorter:

```zote
"Hello, World!"
```

```text
Hello, World!
```

This can be surprising together with `print`, as `print` also _returns_ its first argument. If you leave out the semicolon, the text is printed twice: first by `print`, and then as the value of the script.

```zote
print("Hello, World!")
```

```text
Hello, World!
Hello, World!
```

So, remember to end your last line with a semicolon if you do not want to print its value.

## Comments

Everything after `//` on a line is a comment, and is ignored by Zote. There are no multi-line comments.

```zote
// This is a comment
print("Hello!");  // So is this, but "Hello!" is still printed
```

Now that you can run scripts, let's continue with [a tour of the language](tour.md).
