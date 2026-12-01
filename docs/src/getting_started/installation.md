# Installation

The recommended way to install Zote is to download its source code and build it. Zote uses a few experimental Rust features, so you need the _nightly_ Rust toolchain.

1. [Install Rust](https://www.rust-lang.org/tools/install), which includes the tools `rustup` and `cargo`.
2. Install the nightly toolchain:

   ```sh
   rustup toolchain install nightly
   ```

3. Download and install Zote:

   ```sh
   git clone https://github.com/KvGeijer/zote.git
   cd zote
   cargo +nightly install --path .
   ```

If you want to use a specific nightly version, replace `+nightly` with its name. An old version might not work, as Zote uses the 2024 edition of Rust.

You should now be able to run a script:

```sh
zote main.zote
```

If the `zote` command is not found, make sure that cargo's `bin` directory (usually `~/.cargo/bin`) is in your `PATH`.

## The `zote` Command

| Command | What it does |
|---|---|
| `zote main.zote` | Runs a script. |
| `zote` | Starts an interactive prompt (REPL). |
| `zote -f main.zote` | Prints the script the way Zote parsed it, without running it. Comments are lost and some code is rewritten, so do not replace your script with the output. |
| `zote -d` | Lists the builtin functions. |
| `zote -d main.zote` | Lists the builtin functions, and the functions declared at the top level of the script. Some signatures are not shown correctly, so use the [function reference](../reference/functions.md) for the builtins. |
| `zote --help` | Shows the available options. |

The REPL runs each line as a separate program, so it **does not remember variables between lines**. This makes it useful for trying a single line of code, but not much else.

## The `ast-zote` Command

The installation also gives you `ast-zote`, an earlier version of Zote. It interprets the syntax tree directly instead of compiling to bytecode, and is usually slower. However, its REPL remembers variables between lines, which makes it nicer for playing around.

The two versions do not have the same builtin functions. For example, `map` is built into `ast-zote`, but is part of the standard library in `zote`. **This book only describes `zote`**, so some of it does not apply to `ast-zote`.

## Syntax Highlighting

There is a tree-sitter grammar for Zote, which you can use for syntax highlighting. See [its repository](https://github.com/KvGeijer/tree-sitter-zote) for more information, including how to set it up in the Helix editor.
