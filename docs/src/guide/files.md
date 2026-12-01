# Files and Includes

## Reading Files

[`read`](../reference/builtins.md#read) returns the contents of a file as a string. It is often followed by `split`, to get the lines of the file. If `input.txt` contains a number on each line, this prints their sum:

```zote
include!("stdlib");

read("input.txt")
  >> split("\n")
  >> map(int)
  >> sum
  >> print;
```

Relative paths start from **the directory of the script**, and not the directory you run `zote` from. You can therefore run a script from anywhere, and it will still find its files.

The file must be valid UTF-8 text. You cannot write to files, or read what the user types while the script is running. To save the output of a script, you can redirect it when you run the script:

```sh
zote main.zote > output.txt
```

### JSON

Use [`parse_json`](../reference/builtins.md#parse_json) to convert JSON text, such as the contents of a JSON file, to Zote values. Objects become dictionaries, and arrays become lists:

```zote
config := parse_json('{"name": "Zote", "tags": ["fun", "small"]}');
print(config["name"]);     // => Zote
print(config["tags"][0]);  // => fun
```

## Including Code

`include!` includes all the code from another file, as if you had written it in your own script. There are two ways to use it:

- `include!("stdlib");` includes the [standard library](../reference/stdlib.md), which is part of Zote.
- `include!("path/to/file.zote");` includes one of your own files.

For example, if `helpers.zote` contains

```text
fn double(x) -> x * 2;
```

then you can use `double` in a script in the same directory:

```zote
include!("helpers.zote");

print(double(4));  // => 8
```

Keep in mind that:

- The path must be a string written directly in the code, as files are included before the script runs.
- Paths always start from the directory of the script you run. This is also true for includes inside of included files.
- An included file must end with a semicolon or a declaration, and not with the value of an expression.
- All code in the included file runs, and not only the declarations.
- There are no modules or namespaces. All globals are shared between the files, so if two files declare the same name, the last one to run replaces the other.
- If several files need the standard library, it is enough to include it at the start of your main script. Including it many times wastes some of your [limited space](pitfalls.md#size-limits).

`include!` is the only macro in Zote, and you cannot create your own.
