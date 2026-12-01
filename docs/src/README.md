# The Zote Programming Language

Welcome to this short book about the Zote programming language. Zote was written partly to be a pleasant scripting language, mainly for programming puzzles such as [Advent of Code](https://adventofcode.com), and partly as an experiment to play around with different language features. It is a dynamically typed language with a large focus on ergonomic functional pipes.

One of Zote's core ideas is that you should write your programs in the same direction as you think. In many languages, a series of transformations has to be written inside out, with the last step first. In Zote, you can start with the data and _pipe_ it through one step at a time:

```zote
include!("stdlib");

"3,10,7"
  >> split(",")
  >> map(int)
  >> maximum
  >> print;  // => 10
```

This does exactly the same thing as `print(maximum(map(split("3,10,7", ","), int)));`, which is also valid Zote.

## Who Is Zote For?

Zote is useful when you want to write short scripts, up to a couple of hundred lines, and prefer the Zote way of writing over similar languages like Python. We recommend playing around with its syntax, and hope some of its ideas (not necessarily novel) will become more common in other languages.

However, Zote is a hobby project with some bugs and rough edges, so we recommend more mature languages if you are just looking for a productive language. The most important rough edges are collected in [Pitfalls and Limitations](guide/pitfalls.md). Furthermore, Zote compiles to and runs a custom bytecode format, which is not optimized and is often about 3 times slower than similar Python code.

## How to Use This Book

The book assumes that you have done some programming before, but not that you know anything about Zote. It has three parts:

- **Getting Started** helps you [install Zote](getting_started/installation.md) and [run your first script](getting_started/hello_world.md). [A Tour of Zote](getting_started/tour.md) then introduces the most important parts of the language by building a small program. Start here if you are new.
- **Language Guide** covers one part of the language per page. You can read it from start to end, or jump to what you need.
- **Reference** is for looking things up. It has a [list of all functions](reference/functions.md) and a summary of the [syntax](reference/syntax.md).

In the examples, `// =>` shows what a line prints:

```zote
print(1 + 2);  // => 3
```

We try to cover everything you need to use Zote, but will surely not manage to be complete or correct about everything. The Zote source code therefore remains the ground truth of how the language works.
