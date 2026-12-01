# Example Programs

Here are some complete programs, which combine many parts of the language.

## Counting Words

This program counts how many times each word is used, and prints the two most common ones. It sorts `[count, word]` pairs, as in [Sorting](collections/lists.md#sorting).

```zote
include!("stdlib");

text := "the cat and the dog and the bird";

counts := dict();
for word in text >> split(" ") {
  counts[word] = get_or(word, counts, 0) + 1;
}

top := list(counts)
  >> map(\(word, count) -> [count, word])
  >> sort
  >> rev
  >> [:2];

for (count, word) in top print(word, ": ", count);
```

```text
the: 3
and: 2
```

## Remembering Results

A simple recursive function for Fibonacci numbers is very slow for large numbers, as it calculates the same thing many times. This version saves its results in a dictionary:

```zote
cache := dict();

fn fib(n) -> {
  if n < 2 return n;
  if n >> in(cache) return cache[n];

  cache[n] = fib(n - 1) + fib(n - 2)
}

print(fib(80));  // => 23416728348467685
```

The last line of `fib` both saves and returns the result, as an assignment returns the assigned value. If a function has several parameters, you can use a list of them as the key.

## Shortest Path

This program uses Dijkstra's algorithm to find the cheapest path through a grid, from the top left to the bottom right corner. Each digit is the cost of moving to that position. As a priority queue returns the _highest_ priority first, we use negative costs.

```zote
include!("stdlib");

grid := "1163\n1381\n2136\n3694"
  >> split("\n")
  >> map(\>> map(int));

rows := len(grid);
cols := len(grid[0]);

fn neighbors((row, col)) ->
  [[row + 1, col], [row - 1, col], [row, col + 1], [row, col - 1]]
    >> filter(\(r, c) -> r >= 0 and r < rows and c >= 0 and c < cols);

fn shortest_path(start, goal) -> {
  queue := priority_queue();
  visited := set();
  start >> push_pq(0, queue);

  while queue {
    (priority, pos) := pop(queue);
    if pos == goal return -priority;

    if pos >> in(visited) continue;
    pos >> insert(visited);

    for next in neighbors(pos) {
      (row, col) := next;
      next >> push_pq(priority - grid[row][col], queue);
    }
  }
}

print(shortest_path([0, 0], [rows - 1, cols - 1]));  // => 17
```

## More Examples

- The Zote repository has solutions to [Advent of Code 2022](https://github.com/KvGeijer/zote/tree/main/aoc-2022/vm-solutions). Use the ones in the `vm-solutions` directory, as `ast-solutions` is for the older `ast-zote`.
- There are also solutions to [Advent of Code 2023](https://github.com/KvGeijer/advent-of-zote-2023), in their own repository.
