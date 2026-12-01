# Builtin Functions

These functions are part of the Zote interpreter, and are always available. They are listed in alphabetical order, except for the [bitwise functions](#bitwise-functions) at the end. To find a function by what it does, see [All Functions](functions.md).

### `ceil`

`ceil(number)` rounds a number up to the closest Int. Also accepts Bools. See also [`floor`](#floor).

```zote
print(ceil(2.1));   // => 3
print(ceil(-2.1));  // => -2
```

### `clone`

`clone(value)` returns a copy of a collection. Collections _inside_ of it are not copied, but shared with the original. Use [`deepclone`](#deepclone) to copy these as well. Other types of values are returned unchanged. See [Collections Are Shared](../guide/collections.md#collections-are-shared).

```zote
a := [1, 2];
b := clone(a);
push(3, b);
print(a);  // => [1, 2]
```

### `deepclone`

`deepclone(value)` returns a copy of a collection, including all collections inside of it. Other types of values are returned unchanged. Variables captured by functions are not copied.

```zote
a := [[1], [2]];
b := deepclone(a);
push(3, b[0]);
print(a);  // => [[1], [2]]
print(b);  // => [[1, 3], [2]]
```

### `dict`

`dict(pairs?)` creates a dictionary from a list of `[key, value]` lists, or an empty dictionary if there is no argument. If a key appears several times, the last value is used. See [Dictionaries and Sets](../guide/collections/dictionaries.md).

```zote
print(dict());              // => dict{}
print(dict([["a", 1]]));    // => dict{a: 1}
```

### `eval`

`eval(code)` runs a string as a separate Zote program. It returns the value of the last expression if that does not end with a semicolon, and otherwise `nil`. You also get the value if the code ends with `return`.

The code cannot use any variables or functions from your script, including the standard library, unless it includes it itself. It is also slow. It can for example be used to parse nested lists. Never use `eval` on text you do not trust.

```zote
xs := eval("[1, [2, 3]]");
print(xs[1]);  // => [2, 3]
```

### `float`

`float(value)` converts an Int, Float, Bool, or String to a Float. A string must only contain a number, without any spaces around it. Gives an error if the value cannot be converted.

```zote
print(float("2.5") * 2);      // => 5
print(float(1) / 2);          // => 0.5
```

### `floor`

`floor(number)` rounds a number down to the closest Int. Also accepts Bools. Unlike [`int`](#int), it also rounds negative numbers down.

```zote
print(floor(2.9));   // => 2
print(floor(-2.1));  // => -3
```

### `from_ascii`

`from_ascii(code)` returns the character for an ASCII code between 0 and 127, as a string. Gives an error for other codes. This is the opposite of [`to_ascii`](#to_ascii).

```zote
print(from_ascii(97));  // => a
```

### `get_or`

`get_or(key, collection, default)` returns the value for a key in a dictionary, or at an index in a list or string. If the key does not exist, or the index is too large, it returns `default`.

Negative indexes work as they do when [indexing a list](../guide/collections/lists.md#indexing), which means that one before the start of a non-empty collection gives the first item.

```zote
ages := dict([["Ada", 36]]);
print(get_or("Ada", ages, 0));    // => 36
print("Alan" >> get_or(ages, 0));  // => 0
print(get_or(5, [1, 2], nil));    // => Nil
```

### `id`

`id(value)` returns its argument unchanged. This can be useful when you need to pass a function that does nothing, such as to check if all values are truthy with `all(values, id)`.

```zote
print(id(5));  // => 5
```

### `in`

`in(value, collection)` checks if a collection contains a value, and returns a Bool. It depends on the type of the collection:

- **List**: checks if any item is equal to the value.
- **Dictionary** or set: checks if the value is one of the keys. This is much faster than searching through a long list.
- **String**: checks if the string contains another string. If the value is an Int between 0 and 127, it checks for the character with that ASCII code.

```zote
print(2 >> in([1, 2, 3]));              // => true
print("a" >> in(dict([["a", 1]])));     // => true
print("ell" >> in("hello"));            // => true
print(!in(5, [1, 2, 3]));               // => true
```

### `int`

`int(value)` converts an Int, Float, Bool, or String to an Int. For a Float, the decimals are cut off. A string must only contain a whole number, without any spaces around it. Gives an error if the value cannot be converted. See also [`floor`](#floor) and [`ceil`](#ceil).

```zote
print(int("-42"));  // => -42
print(int(2.9));    // => 2
print(int(-2.9));   // => -2
print(int(true));   // => 1
```

### `intersect`

`intersect(dict1, dict2)` creates a new dictionary or set with only the keys that are in both. The values come from `dict1`. See also [`union`](#union).

```zote
a := dict([["x", 1], ["y", 2]]);
b := dict([["x", 10]]);
print(intersect(a, b));  // => dict{x: 1}
```

### `len`

`len(collection)` returns the number of items in a list, dictionary, set, or priority queue. For a string, it returns the number of bytes, which is the same as the number of characters for [ASCII text](../guide/collections/strings.md#non-ascii-text).

```zote
print(len([1, 2, 3]));  // => 3
print(len("hello"));    // => 5
```

### `list`

`list(collection)` converts a collection to a list. A string becomes a list of its characters, which only works well for ASCII text. A dictionary becomes a list of `[key, value]` lists, in no specific order.

If the argument is already a list, the **same** list is returned. Use [`clone`](#clone) to copy a list.

```zote
print(list("abc"));                  // => [a, b, c]
print(list(dict([["a", 1]])));       // => [[a, 1]]
```

### `log`

`log(number, base)` calculates the logarithm of a number. If `number` is a Float, the result is also a Float. Otherwise, the result is rounded down to an Int, and `base` is rounded to the closest Int.

If `number` is not a Float, Zote crashes if `number` is less than 1 or if `base` is less than 2.

```zote
print(log(8, 2));       // => 3
print(log(10, 2));      // => 3
print(log(10.0, 2));    // => 3.3219280948873626
```

### `parse_json`

`parse_json(string)` converts JSON text to Zote values:

| JSON | Zote |
|---|---|
| `null` | `nil` |
| Boolean | Bool |
| Number | Int, or Float if it has decimals, an exponent, or is too large for a 64-bit integer |
| String | String |
| Array | List |
| Object | Dictionary |

Gives an error if the text is not valid JSON, or if it contains an integer from 2<sup>63</sup> up to 2<sup>64</sup> - 1.

```zote
data := parse_json('{"name": "Zote", "scores": [1, 2.5, null]}');
print(data["name"]);    // => Zote
print(data["scores"]);  // => [1, 2.5, Nil]
```

### `pop`

`pop(collection)` removes an item from a collection, and returns it. Gives an error if the collection is empty. It depends on the type of the collection:

- **List** or **String**: removes the last item or byte.
- **PriorityQueue**: removes the value with the highest priority, and returns `[priority, value]`.

It does not work on dictionaries or sets. See also [`push`](#push) and [`push_pq`](#push_pq).

```zote
xs := [1, 2, 3];
print(pop(xs));  // => 3
print(xs);       // => [1, 2]
```

### `print`

`print(values...)` prints all its arguments on one line, without anything between them, followed by a line break. Without arguments, it just prints a line break.

It returns its first argument, or `nil` if there are none. This makes it possible to use it in the middle of a pipe.

```zote
print("x = ", 5);       // => x = 5
y := print(1, 2) + 10;  // => 12
print(y);               // => 11
```

### `priority_queue`

`priority_queue()` creates an empty priority queue. Add values to it with [`push_pq`](#push_pq), and remove them with [`pop`](#pop). See [Priority Queues](../guide/collections/priority_queues.md).

```zote
queue := priority_queue();
print(len(queue));  // => 0
```

### `push`

`push(value, collection)` adds a value to the end of a list or string, and returns the value. This changes the collection. For a string, the value must be a single ASCII character, or an Int with its ASCII code.

Use [`insert`](stdlib.md#insert) for sets, and [`push_pq`](#push_pq) for priority queues.

```zote
xs := [1, 2];
push(3, xs);
4 >> push(xs);
print(xs);  // => [1, 2, 3, 4]
```

### `push_pq`

`push_pq(value, priority, queue)` adds a value to a priority queue, and returns the value. It must be possible to compare all priorities in a queue with each other. See [Priority Queues](../guide/collections/priority_queues.md).

```zote
queue := priority_queue();
push_pq("low", 1, queue);
"high" >> push_pq(10, queue);
print(pop(queue));  // => [10, high]
```

### `read`

`read(path)` returns the contents of a text file as a string. A relative path starts from the directory of the script. Gives an error if the file cannot be read, or if it is not valid UTF-8. See [Reading Files](../guide/files.md#reading-files).

```zote
lines := read("input.txt") >> split("\n");
```

### `set`

`set(items?)` creates a set with the items from a list or string, or an empty set if there is no argument. If the argument is a dictionary, the items are its `[key, value]` lists. A set is a dictionary where all values are `nil`. See [Sets](../guide/collections/dictionaries.md#sets).

```zote
unique := set([1, 1, 2]);
print(len(unique));         // => 2
print(1 >> in(unique));     // => true
```

### `shuffle`

`shuffle(list)` returns a new list with the same values in a random order. There are no other functions for random values, but you can for example use it to pick a random item.

```zote
dice_roll := shuffle([1:7]) >> [0];
print(dice_roll >> in([1:7]));  // => true
```

### `sort`

`sort(list)` returns a new list, sorted from smallest to largest. Values that are equal keep their order. Gives an error if the values cannot be [compared](../guide/operators.md#comparison), such as a mix of strings and numbers. It only works on lists, so use [`list`](#list) first to sort the characters of a string.

`sort` also accepts a function as a second argument, but this is **not implemented** and always gives an error. See [Sorting](../guide/collections/lists.md#sorting) for how to sort in other ways.

```zote
print(sort([3, 1.5, 2]));           // => [1.5, 2, 3]
print(sort([[2, "a"], [1, "b"]]));  // => [[1, b], [2, a]]
print(list("cab") >> sort);         // => [a, b, c]
```

### `split`

`split(value, delimiter)` splits a string or list into a list of parts. It depends on the type of the value:

- **String**: splits at each place where the string `delimiter` appears. It can have several characters, but **must not be empty**, as `split` would then never finish. Use [`list`](#list) to get a list of the characters.
- **List**: splits at each item that is equal to `delimiter`.

Empty parts are left out. See also [`join`](stdlib.md#join).

```zote
print(split("a, b, c", ", "));        // => [a, b, c]
print("a,,b," >> split(","));         // => [a, b]
print(split([1, 2, 0, 3], 0));        // => [[1, 2], [3]]
```

### `str`

`str(value)` converts any value to a string, which has the same text as when the value is printed.

```zote
print("Number " ++ str(5));   // => Number 5
print(len(str([1, 2])));      // => 6
```

### `to_ascii`

`to_ascii(char)` returns the ASCII code of a string with a single character. An Int between 0 and 127 is returned unchanged. Gives an error for other values. This is the opposite of [`from_ascii`](#from_ascii).

```zote
print(to_ascii("a"));  // => 97
```

### `type_of`

`type_of(value)` returns the name of the type of a value, as a string. It is one of `Nil`, `Bool`, `Int`, `Float`, `String`, `List`, `Dictionary`, `PriorityQueue`, `Closure` and `Function`. `Function` is only used for builtin functions, and `Closure` for all other functions. A set is a `Dictionary`.

```zote
print(type_of(1.0));      // => Float
print(type_of(print));    // => Function
print(type_of(\x -> x));  // => Closure
```

### `union`

`union(dict1, dict2)` creates a new dictionary or set with all the keys from both. If a key is in both, the value comes from `dict1`. See also [`intersect`](#intersect).

```zote
a := dict([["x", 1]]);
b := dict([["x", 10], ["y", 20]]);
both := union(a, b);
print(both["x"], " ", both["y"]);  // => 1 20
```

### `values`

`values(dict)` returns a list of all the values in a dictionary, in no specific order. See also [`keys`](stdlib.md#keys).

```zote
ages := dict([["Ada", 36], ["Alan", 41]]);
print(values(ages) >> sort);  // => [36, 41]
```

### `zip`

`zip(collections...)` combines the items of any number of lists, strings, or dictionaries. It returns a list where the first item is a list of all the first items, and so on. It stops at the end of the shortest collection. For dictionaries, the items are `[key, value]` lists.

```zote
print(zip([1, 2, 3], "ab"));        // => [[1, a], [2, b]]
print(zip([1, 2], [3, 4], [5, 6]));  // => [[1, 3, 5], [2, 4, 6]]
```

## Bitwise Functions

These functions work on the bits of 64-bit signed integers. Bools are also accepted, and Floats are rounded to the closest integer. The shift should be between 0 and 63.

| Function | Description | Example | Result |
|---|---|---|---|
| `bit_and(x, y)` | Bits that are set in both values | `bit_and(6, 3)` | `2` |
| `bit_or(x, y)` | Bits that are set in at least one value | `bit_or(6, 3)` | `7` |
| `bit_xor(x, y)` | Bits that are set in exactly one value | `bit_xor(6, 3)` | `5` |
| `bit_not(x)` | Flips all bits | `bit_not(6)` | `-7` |
| `bit_lshift(x, shift)` | Moves the bits to the left | `bit_lshift(1, 4)` | `16` |
| `bit_rshift(x, shift)` | Moves the bits to the right, and keeps the sign | `bit_rshift(16, 2)` | `4` |

```zote
print(6 >> bit_and(3) >> bit_lshift(1));  // => 4
```
