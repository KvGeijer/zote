# All Functions

This page lists every function in Zote, grouped by what they are used for. Click on a function to read more about it. There are two types of functions:

- **[Builtin](builtins.md)** functions are always available.
- **[Stdlib](stdlib.md)** functions are part of the standard library. To use them, start your script with `include!("stdlib");`.

You can use all of them with [pipes](../guide/pipes.md), so `split(s, ",")` can also be written as `s >> split(",")`. A `?` after a parameter means that you can leave it out, and `...` that you can pass any number of values.

## Input and Output

| Function | Description | Type |
|---|---|---|
| [`print(values...)`](builtins.md#print) | Print values on a line, and return the first one | Builtin |
| [`read(path)`](builtins.md#read) | Read a text file | Builtin |
| [`parse_json(string)`](builtins.md#parse_json) | Convert JSON text to Zote values | Builtin |

## Types and Conversion

| Function | Description | Type |
|---|---|---|
| [`type_of(value)`](builtins.md#type_of) | Get the name of the type of a value | Builtin |
| [`int(value)`](builtins.md#int) | Convert to an Int, cutting off decimals | Builtin |
| [`float(value)`](builtins.md#float) | Convert to a Float | Builtin |
| [`bool(value)`](stdlib.md#bool) | Convert to a Bool, based on truthiness | Stdlib |
| [`str(value)`](builtins.md#str) | Convert to a String | Builtin |
| [`list(collection)`](builtins.md#list) | Convert to a List | Builtin |
| [`to_ascii(char)`](builtins.md#to_ascii) | Get the ASCII code of a character | Builtin |
| [`from_ascii(code)`](builtins.md#from_ascii) | Get the character for an ASCII code | Builtin |

## Math

| Function | Description | Type |
|---|---|---|
| [`abs(number)`](stdlib.md#abs) | Absolute value | Stdlib |
| [`max(x, y)`](stdlib.md#max) | The larger of two values | Stdlib |
| [`min(x, y)`](stdlib.md#min) | The smaller of two values | Stdlib |
| [`floor(number)`](builtins.md#floor) | Round down to an Int | Builtin |
| [`ceil(number)`](builtins.md#ceil) | Round up to an Int | Builtin |
| [`log(number, base)`](builtins.md#log) | Logarithm | Builtin |

To find the largest or smallest value in a collection, use [`maximum`](stdlib.md#maximum) or [`minimum`](stdlib.md#minimum).

## Lists and Sequences

Many of these functions also work on strings and dictionaries. See the description of each function for details.

| Function | Description | Type |
|---|---|---|
| [`len(collection)`](builtins.md#len) | Number of items | Builtin |
| [`in(value, collection)`](builtins.md#in) | Check if a collection contains a value | Builtin |
| [`get_or(key, collection, default)`](builtins.md#get_or) | Get an item, or a default value if it does not exist | Builtin |
| [`push(value, collection)`](builtins.md#push) | Add a value to the end | Builtin |
| [`pop(collection)`](builtins.md#pop) | Remove and return the last value | Builtin |
| [`map(collection, f)`](stdlib.md#map) | Call a function on each value | Stdlib |
| [`filter(collection, predicate)`](stdlib.md#filter) | Keep the values that meet a condition | Stdlib |
| [`all(collection, predicate)`](stdlib.md#all) | Check if all values meet a condition | Stdlib |
| [`any(collection, predicate)`](stdlib.md#any) | Check if at least one value meets a condition | Stdlib |
| [`sum(collection)`](stdlib.md#sum) | Add all values | Stdlib |
| [`prod(collection)`](stdlib.md#prod) | Multiply all values | Stdlib |
| [`maximum(collection)`](stdlib.md#maximum) | Largest value | Stdlib |
| [`minimum(collection)`](stdlib.md#minimum) | Smallest value | Stdlib |
| [`sort(list)`](builtins.md#sort) | Sort from smallest to largest | Builtin |
| [`rev(collection)`](stdlib.md#rev) | Reverse the order | Stdlib |
| [`shuffle(list)`](builtins.md#shuffle) | Put the values in a random order | Builtin |
| [`enumerate(collection)`](stdlib.md#enumerate) | Pair each value with its index | Stdlib |
| [`zip(collections...)`](builtins.md#zip) | Combine the items of several collections | Builtin |
| [`clone(value)`](builtins.md#clone) | Copy a collection, but not the collections inside it | Builtin |
| [`deepclone(value)`](builtins.md#deepclone) | Copy a collection and everything inside it | Builtin |

## Strings

| Function | Description | Type |
|---|---|---|
| [`split(value, delimiter)`](builtins.md#split) | Split a string or list into parts | Builtin |
| [`join(collection, separator)`](stdlib.md#join) | Join strings into a single string | Stdlib |
| [`trim(string)`](stdlib.md#trim) | Remove spaces and line breaks from both ends | Stdlib |

## Dictionaries and Sets

The functions `len`, `in`, `get_or`, `list`, `clone` and `deepclone`, which are listed above, also work on dictionaries and sets.

| Function | Description | Type |
|---|---|---|
| [`dict(pairs?)`](builtins.md#dict) | Create a dictionary | Builtin |
| [`set(items?)`](builtins.md#set) | Create a set | Builtin |
| [`keys(dict)`](stdlib.md#keys) | List of all keys | Stdlib |
| [`values(dict)`](builtins.md#values) | List of all values | Builtin |
| [`insert(item, set)`](stdlib.md#insert) | Add an item to a set | Stdlib |
| [`union(dict1, dict2)`](builtins.md#union) | Combine all keys | Builtin |
| [`intersect(dict1, dict2)`](builtins.md#intersect) | Keep only the keys that are in both | Builtin |

## Priority Queues

The functions `len`, `clone` and `deepclone`, which are listed above, also work on priority queues.

| Function | Description | Type |
|---|---|---|
| [`priority_queue()`](builtins.md#priority_queue) | Create a priority queue | Builtin |
| [`push_pq(value, priority, queue)`](builtins.md#push_pq) | Add a value with a priority | Builtin |
| [`pop(queue)`](builtins.md#pop) | Remove the value with the highest priority, and return `[priority, value]` | Builtin |

## Bitwise Functions

| Function | Description | Type |
|---|---|---|
| [`bit_and(x, y)`](builtins.md#bitwise-functions) | Bitwise and | Builtin |
| [`bit_or(x, y)`](builtins.md#bitwise-functions) | Bitwise or | Builtin |
| [`bit_xor(x, y)`](builtins.md#bitwise-functions) | Bitwise exclusive or | Builtin |
| [`bit_not(x)`](builtins.md#bitwise-functions) | Flip all bits | Builtin |
| [`bit_lshift(x, shift)`](builtins.md#bitwise-functions) | Shift bits to the left | Builtin |
| [`bit_rshift(x, shift)`](builtins.md#bitwise-functions) | Shift bits to the right | Builtin |

## Operator Functions

These do the same thing as the operators, and are useful in pipes.

| Function | Same as | Type |
|---|---|---|
| [`add(x, y)`](stdlib.md#operator-functions) | `x + y` | Stdlib |
| [`sub(x, y)`](stdlib.md#operator-functions) | `x - y` | Stdlib |
| [`mul(x, y)`](stdlib.md#operator-functions) | `x * y` | Stdlib |
| [`div(x, y)`](stdlib.md#operator-functions) | `x / y` | Stdlib |
| [`mod(x, y)`](stdlib.md#operator-functions) | `x % y` | Stdlib |
| [`neg(x)`](stdlib.md#operator-functions) | `-x` | Stdlib |
| [`eq(x, y)`](stdlib.md#operator-functions) | `x == y` | Stdlib |
| [`neq(x, y)`](stdlib.md#operator-functions) | `x != y` | Stdlib |
| [`lt(x, y)`](stdlib.md#operator-functions) | `x < y` | Stdlib |
| [`leq(x, y)`](stdlib.md#operator-functions) | `x <= y` | Stdlib |
| [`gt(x, y)`](stdlib.md#operator-functions) | `x > y` | Stdlib |
| [`geq(x, y)`](stdlib.md#operator-functions) | `x >= y` | Stdlib |
| [`not(x)`](stdlib.md#operator-functions) | `!x` | Stdlib |
| [`append(x, y)`](stdlib.md#operator-functions) | `x ++ y` | Stdlib |

## Other

| Function | Description | Type |
|---|---|---|
| [`id(value)`](builtins.md#id) | Return the value unchanged | Builtin |
| [`const(ignored, value)`](stdlib.md#const) | Return the second argument | Stdlib |
| [`eval(code)`](builtins.md#eval) | Run a string as Zote code | Builtin |
