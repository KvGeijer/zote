# Collections

Zote has four types of collections:

| Type | Contains | Created with |
|---|---|---|
| [List](collections/lists.md) | Any values, in order | `[1, 2, 3]` |
| [String](collections/strings.md) | Text | `"hello"` |
| [Dictionary](collections/dictionaries.md) | Values that you look up with a key. Also used as a set. | `dict()` or `set()` |
| [PriorityQueue](collections/priority_queues.md) | Values that you get in order of their priority | `priority_queue()` |

A collection can contain values of different types, except for strings. There are no tuples, so use lists to group values.

Use [`len`](../reference/builtins.md#len) to get the number of items in any collection. An empty collection is not [truthy](basic_types.md#truthiness), while all others are.

## What Works with What

| | List | String | Dictionary | PriorityQueue |
|---|---|---|---|---|
| `len(c)` | Yes | Yes | Yes | Yes |
| `for x in c` | Yes | Yes | Yes, over `[key, value]` | No |
| `c[i]` | Yes | Yes | Yes, with a key | No |
| `c[i:j]` | Yes | Yes | No | No |
| `c ++ d` | Yes | Yes | No | No |
| `x >> in(c)` | Yes | Yes | Yes, for keys | No |
| `x >> push(c)` | Yes | Yes | No | No, use `push_pq` |
| `pop(c)` | Yes | Yes | No | Yes |

The standard library functions that go through all values, such as `map`, `sum` and `maximum`, usually work on anything you can use in a `for` loop. However, some have more requirements, which are described in the [reference](../reference/stdlib.md). For example, `filter` and `rev` do not work on dictionaries.

## Collections Are Shared

Assigning a collection to another variable, or passing it to a function, **does not copy it**. Both variables then refer to the same collection, so changing it through one variable is also visible through the other:

```zote
a := [1, 2, 3];
b := a;
b[0] = 100;
print(a);  // => [100, 2, 3]

fn add_item(xs) -> push(4, xs);
add_item(a);
print(a);  // => [100, 2, 3, 4]
```

Assigning a new value to a variable, such as `b = []`, only changes that variable. Numbers, Bools, and `nil` cannot be changed, so they are never affected by this.

Use `clone` to copy a collection. This does not copy any collections inside it, so for nested collections you often want `deepclone`, which copies everything:

```zote
grid := [[1, 2], [3, 4]];
shallow := clone(grid);
deep := deepclone(grid);

grid[0][0] = 100;
print(shallow);  // => [[100, 2], [3, 4]]
print(deep);     // => [[1, 2], [3, 4]]
```

Slicing and `++` also create new collections, without copying any collections inside them. `list` returns the **same** list if you give it a list, so do not use it to make a copy.
