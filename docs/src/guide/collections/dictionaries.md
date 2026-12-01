# Dictionaries and Sets

A dictionary stores _values_ that you look up with _keys_. Create an empty one with `dict()`, or pass a list of `[key, value]` pairs. There is no special syntax for dictionaries.

```zote
ages := dict([["Ada", 36], ["Alan", 41]]);
print(ages["Ada"]);  // => 36

ages["Grace"] = 85;  // Add a new key
ages["Ada"] += 1;    // Change the value of an existing key
print(ages["Ada"]);  // => 37
print(len(ages));    // => 3
```

## Missing Keys

Reading a key that does not exist gives an error. Use `in` to check if a key exists, or `get_or` to get a default value:

```zote
ages := dict([["Ada", 36]]);

print("Ada" >> in(ages));            // => true
print("Alan" >> get_or(ages, 0));    // => 0
```

`get_or` is for example useful when counting things:

```zote
counts := dict();
for char in "banana" {
  counts[char] = get_or(char, counts, 0) + 1;
}
print(counts["a"]);  // => 3
```

## Keys

A key can be `nil`, a Bool, Int, Float, String, or a List of other valid keys. Functions, dictionaries, and priority queues cannot be keys.

Lists are very useful as keys, for example for positions in a grid. Keys are copied when they are added, so you can safely change the list afterwards:

```zote
visited := dict();
pos := [0, 1];
visited[pos] = "start";
pos[0] = 5;

print(visited[[0, 1]]);  // => start
```

Two keys are the same if they are equal with `==`. Since `1 == 1.0` is `false`, `1` and `1.0` are different keys.

## Looping

Looping over a dictionary gives you `[key, value]` lists, which you usually unpack directly. You can also use `keys` (from the standard library), `values`, and `list`.

```zote
include!("stdlib");

ages := dict([["Ada", 36]]);

for (name, age) in ages print(name, " is ", age);  // => Ada is 36

print(keys(ages));    // => [Ada]
print(values(ages));  // => [36]
print(list(ages));    // => [[Ada, 36]]
```

> **Note:** Dictionaries do not have any specific order. It can even change between runs of the same script, both when looping over and when printing a dictionary. Sort the result if you need a specific order, for example with `keys(ages) >> sort`.

## Removing Keys

There is no function to remove a key. Instead, you can create a new dictionary without it:

```zote
include!("stdlib");

ages := dict([["Ada", 36], ["Alan", 41]]);

ages = list(ages)
  >> filter(\(name, _) -> name != "Alan")
  >> dict;

print(ages);  // => dict{Ada: 36}
```

## Combining Dictionaries

`union` creates a dictionary with all keys from two dictionaries, and `intersect` one with only the keys that are in both. If a key is in both, the value comes from the first dictionary.

```zote
a := dict([["x", 1]]);
b := dict([["x", 2], ["y", 3]]);

print(len(union(a, b)));   // => 2
print(union(a, b)["x"]);   // => 1
print(intersect(a, b));    // => dict{x: 1}
```

## Sets

Zote does not have a separate type for sets. A set is a dictionary where all the values are `nil`, and only the keys are used. Create one with `set`, from nothing or from the items in a list, string, or dictionary. Add items with `insert` from the standard library, and check if they exist with `in`.

```zote
include!("stdlib");

seen := set();
insert("a", seen);
"b" >> insert(seen);

print("a" >> in(seen));  // => true
print("c" >> in(seen));  // => false

// Count the number of unique values
print([1, 2, 2, 3] >> set >> len);  // => 3
```

As a set is a dictionary, everything on this page also works for sets:

- `keys` gives you a list of the items.
- `union` and `intersect` work as they normally do for sets.
- Looping over a set gives you `[item, nil]` lists. Either loop over `keys(s)`, or unpack them with `for (item, _) in s`.
- A set is printed as a dictionary, such as `dict{a: Nil}`.

```zote
include!("stdlib");

common := intersect(set("hello"), set("world"));
common >> keys >> sort >> print;  // => [l, o]
```
