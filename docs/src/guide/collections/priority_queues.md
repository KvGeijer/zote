# Priority Queues

A priority queue stores values together with priorities, and lets you quickly get the value with the **highest** priority. It is mainly useful for algorithms such as Dijkstra's, as in [this example](../examples.md#shortest-path).

- Create one with `priority_queue()`.
- Add a value with `push_pq(value, priority, queue)`.
- Remove the value with the highest priority with `pop(queue)`, which returns `[priority, value]`.

```zote
tasks := priority_queue();

push_pq("sleep", 1, tasks);
push_pq("eat", 5, tasks);
"code" >> push_pq(3, tasks);

print(pop(tasks));

while tasks {
  (priority, task) := pop(tasks);
  print(task);
}
```

```text
[5, eat]
code
sleep
```

Note that `push_pq` takes the value first, while `pop` returns the priority first.

`pop` gives an error if the queue is empty. Just like for other collections, you can use the queue as a condition or call `len` to check if it has any values left. There is no way to look at the next value without removing it, or to loop over a queue.

## Lowest Priority First

To get the _lowest_ priority first, use negative priorities:

```zote
queue := priority_queue();
push_pq("far", -10, queue);
push_pq("near", -2, queue);

(priority, place) := pop(queue);
print(place, " ", -priority);  // => near 2
```

## Priorities

Priorities can be of any type that can be ordered, such as numbers, strings, or lists of these. With a list, you can use its second value to choose between values where the first one is the same. Otherwise, values with the same priority can be returned in any order.

It must be possible to [compare](../operators.md#comparison) all priorities in a queue with each other, so do not mix types such as numbers and strings. You might get an error from a later `pop`, but it can also just return the values in the wrong order.
