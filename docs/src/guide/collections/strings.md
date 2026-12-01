# Strings

Write a string with double or single quotes. There is no difference between them, and a single character is just a string of length 1.

```zote
print("Hello" == 'Hello');  // => true
print('She said "hi"');     // => She said "hi"
```

A string cannot continue on another line, but it can contain these escape sequences:

| Escape | Meaning |
|---|---|
| `\n` | New line |
| `\t` | Tab |
| `\r` | Carriage return |

There are no other escape sequences, so you cannot write `\"` or `\\`. To include a quote, use the other type of quotes around the string. A backslash that is not part of an escape sequence is kept as it is.

## Working with Strings

You can use strings much like lists. They support [indexing](lists.md#indexing), [slices](lists.md#slices), and `for` loops, all of which give you strings:

```zote
s := "hello";
print(s[0]);       // => h
print(s[1:3]);     // => el
print(s[::-1]);    // => olleh
print(len(s));     // => 5
```

Use `++` to join strings. To join a string with another type of value, first convert it with `str`. `print` also accepts several values, so you do not have to join them just to print them.

```zote
name := "Zote";
year := 2023;
print(name ++ " " ++ str(year));  // => Zote 2023
print(name, " ", year);           // => Zote 2023
```

Use `in` to check if a string contains another string:

```zote
print("ell" >> in("hello"));  // => true
```

## Splitting and Joining

[`split`](../../reference/builtins.md#split) splits a string into a list, and [`join`](../../reference/stdlib.md#join) does the opposite:

```zote
include!("stdlib");

parts := "a,b,c" >> split(",");
print(parts);                  // => [a, b, c]
print(parts >> join(" - "));   // => a - b - c
```

- `split` leaves out empty parts, so `split("a,,b,", ",")` gives `["a", "b"]`. This means that you don't have to worry about an empty line at the end of a file. However, you cannot use it to find empty lines.
- **Never split on an empty string.** `split(s, "")` never finishes. Use `list(s)` to get a list of the characters instead.
- `join` only works on strings, so use `map(str)` first if you have other values.

```zote
include!("stdlib");

print(list("abc"));                   // => [a, b, c]
[1, 2, 3] >> map(str) >> join("+") >> print;  // => 1+2+3
```

Use [`trim`](../../reference/stdlib.md#trim) to remove spaces and line breaks from both ends of a string.

## Numbers and Characters

Use `int` and `float` to convert a string to a number. The string must only contain the number, without any spaces around it.

`to_ascii` and `from_ascii` convert between a character and its ASCII code, for example to calculate with letters:

```zote
print(int("42") + 1);            // => 43
print(to_ascii("c") - to_ascii("a"));  // => 2
print(from_ascii(to_ascii("a") + 1));  // => b
```

## Changing Strings

Strings can be changed, just like lists. You can assign a character to an index, assign to a slice, and use `push` and `pop` on single characters:

```zote
s := "hello";
s[0] = "J";
s[1:3] = "ip";
"!" >> push(s);
print(s);  // => Jiplo!
```

As with other collections, this is visible through all variables that [share the string](../collections.md#collections-are-shared).

> **Note:** Assigning to an index after the end of a string crashes Zote itself, instead of giving a normal error.

## Non-ASCII Text

A string is stored as a sequence of bytes, using UTF-8. ASCII characters use one byte each, but all others use several, such as `å` and `é`. You can still print, join, split, and compare strings with such characters. But `len`, indexing, slices, loops, and `list` work on single bytes or otherwise split up these characters, so they do not work well on such text.

```zote
print("på");       // => på
print(len("på"));  // => 3
```
