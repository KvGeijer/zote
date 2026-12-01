# Syntax

This page is a short summary of the syntax. For explanations and examples, follow the links to the Language Guide.

## Overview

| Syntax | Meaning | More |
|---|---|---|
| `// text` | Comment | [Comments](../getting_started/hello_world.md#comments) |
| `x := value;` | Declare a variable | [Variables](../guide/variables.md) |
| `x = value` | Assign to a variable | [Variables](../guide/variables.md) |
| `x += value` | Combined assignment | [Combined Assignment](../guide/operators.md#combined-assignment) |
| `(x, y) := value;` | Unpack a value | [Pattern Matching](../guide/pattern_matching.md) |
| `{ ... }` | Block | [Blocks](../guide/variables.md#blocks) |
| `fn f(x, y) -> body;` | Declare a function | [Functions](../guide/functions.md) |
| `\x, y -> body` | Lambda | [Lambdas](../guide/functions.md#lambdas) |
| `\ -> body` | Lambda without parameters | [Lambdas](../guide/functions.md#lambdas) |
| `\>> f(y)` | Lambda that starts with a pipe | [Pipe Lambdas](../guide/pipes.md#pipe-lambdas) |
| `f(x, y)` | Call a function | [Functions](../guide/functions.md) |
| `x >> f(y)` | Pipe to a function, same as `f(x, y)` | [Pipes](../guide/pipes.md) |
| `x >> [0]` | Pipe to an index or slice | [Pipes](../guide/pipes.md#piping-to-an-index-or-slice) |
| `return value` | Return from a function or script | [Returning Values](../guide/functions.md#returning-values) |
| `if condition body else body` | Condition, where `else` is optional | [If](../guide/control_flow.md#if) |
| `while condition body` | While loop | [While Loops](../guide/control_flow.md#while-loops) |
| `for pattern in collection body` | For loop | [For Loops](../guide/control_flow.md#for-loops) |
| `break`, `continue` | Stop a loop, or skip to its next iteration | [Break and Continue](../guide/control_flow.md#break-and-continue) |
| `match value { pattern -> body, ... }` | Choose a branch with patterns | [Match](../guide/pattern_matching.md#match) |
| `[1, 2, 3]` | List | [Lists](../guide/collections/lists.md) |
| `[start:stop:step]` | List of integers, where `:step` is optional | [Ranges](../guide/collections/lists.md#ranges) |
| `xs[i]` | Index | [Indexing](../guide/collections/lists.md#indexing) |
| `xs[start:stop:step]` | Slice, where all parts are optional | [Slices](../guide/collections/lists.md#slices) |
| `include!("stdlib");` | Include the standard library | [Including Code](../guide/files.md#including-code) |
| `include!("file.zote");` | Include another file | [Including Code](../guide/files.md#including-code) |

A `body` can be any expression, and does not have to be a block.

The operators and their precedence are listed in [Operators](../guide/operators.md).

## Constants

| Type | Examples |
|---|---|
| Nil | `nil` |
| Bool | `true`, `false` |
| Int | `0`, `42` |
| Float | `0.5`, `42.0` |
| String | `"text"`, `'text'`, with the escapes `\n`, `\t` and `\r` |

Negative numbers are written with the `-` operator. Dictionaries, sets, and priority queues are created with [functions](functions.md).

## Reserved Words

These words cannot be used as names:

```text
and  break  continue  else  false  fn  for  if  match
nil  or  return  struct  true  while
```

`struct` is reserved, but not used. `in` is not reserved, as it is also the name of a [function](builtins.md#in).

## Grammar

This is a simplified grammar of Zote. Here, `?` means that something is optional, `*` that it can be repeated any number of times (including zero), and `|` separates alternatives. Symbols and words in quotes are written exactly as they are.

```text
program     = statement* expression?
statement   = "fn" NAME "(" patterns? ")" "->" expression ";"
            | pattern ":=" expression ";"
            | "include!" "(" STRING ")" ";"
            | expression ";"

expression  = "return" expression? | "break" | "continue" | assignment
assignment  = target ( "=" | OPERATOR "=" ) assignment | pipe
pipe        = lambda ( ">>" stage )*
lambda      = "\" patterns? "->" expression
            | "\>>" stage ( ">>" stage )*
            | operation
stage       = NAME | call | lambda | "[" index "]"

operation   = unary ( OPERATOR unary )*
unary       = ( "-" | "!" )? call
call        = primary ( "(" expressions? ")" | "[" index "]" )*
primary     = NAME | NUMBER | STRING | "true" | "false" | "nil"
            | "(" expression ")" | block | list | if | while | for | match

block       = "{" statement* expression? "}"
list        = "[" expressions? "]"
            | "[" expression ":" expression ( ":" expression )? "]"
if          = "if" expression expression ( "else" expression )?
while       = "while" expression expression
for         = "for" pattern "in" expression expression
match       = "match" expression "{" ( pattern "->" expression "," )* "}"

index       = expression
            | expression? ":" expression? ( ":" expression? )?
expressions = expression ( "," expression )* ","?

patterns    = pattern ( "," pattern )*
pattern     = NAME | CONSTANT | "(" pattern ( "," pattern )* ")"
target      = pattern, which can also contain indexes and slices
```

The grammar does not show that:

- `OPERATOR` in an `operation` is any of the operators in rows 3 to 9 of the [precedence table](../guide/operators.md#precedence). In an `assignment`, it is one of those listed under [Combined Assignment](../guide/operators.md#combined-assignment).
- Some [semicolons are optional](../guide/variables.md#statements-and-semicolons) after blocks, and so is the comma after a block in a `match`.
- There cannot be any space before the `(` of a call, or the `[` of an index. The exception is an index in a pipe, such as `xs >> [0]`.
