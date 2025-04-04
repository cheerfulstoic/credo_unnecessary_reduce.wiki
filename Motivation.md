## Style

`reduce` is a very general language construct which can be used for any sort of transformation/reduction based on an enumerable.  Because of this it puts the burden on the **reader** to understand what's going on.  In many cases it's simpler to use another `Enum` function.  For example:

```elixir
Enum.reduce(numbers, [], fn number, result -> [number * 2 | result] end)
|> Enum.reverse()
```

This could be replaced by a simple:

```elixir
Enum.map(numbers, & &1 * 2)
```

For more, see the [[Examples]] page

## Composability
 
Not only is using `Enum` often more readable but it makes your code more *composable*.  In other words it puts your code into a place where it's easier to see what parts could be split out if needed.

## Performance

Performance may sometimes be a valid reason for using `Enum.reduce`.  But you should consider two issues:

 * Is there a noticeable enough performance boost to be noticed, given the use-cases which are normally processed?
 * Is the performance benefit noticeable enough to warrant affecting readability?

To understand use-cases better this repo has some benchmarks under the [benchmarks](https://github.com/cheerfulstoic/credo_unneccesary_reduce/tree/main/benchmarks) directory.

The results of the benchmarks are below.

> [!IMPORTANT]
> The benchmarks are run with [benchee](https://github.com/bencheeorg/benchee) and the results are shown based off of the "iterations per second", which is just the inverse of how fast each algorithm ran.  Because it is hard to show the scale changes in a chart as the size of the inputs is ramped up, the charts are **normalized** as a percentage of the fastest test for each input size.  So it's **very important** to remember that while one algorithm might be faster for a size of 10, 100, or 1000 elements, the amount of time spent is often **practically the same** between the different algorithms.

You can check out the code for more details, but to summarize:

Algorithms are run on **integers** (starting with a range of `1..n`) and **maps** (a list of maps of size `n`)

 * `map` - Transform every integer/map
 * `filter` - Reduce the number of elements by half
 * `filter+map` - Combination of the above
 * `any?` - Calling `Enum.any?` which will return `true` half-way through
 * `filter+map+any?` - Combination of the three steps above

If you'd like to run these benchmarks yourself you can run `mix run benchmarks/benchmark.exs` and, if you want to see charts, you can use the `benchmarks/run.livemd` LiveBook file.

### algorithm: map

![visualization](https://github.com/user-attachments/assets/6270b0e7-eac0-4619-904e-cf4ceb6fe2b8) ![visualization-2](https://github.com/user-attachments/assets/b32522a9-7bea-41f9-bc34-e7fd6df3422b)

The integers shows `reduce` / `map` as the best options and then gradually switching with `stream` being a better option

The maps situation is less clear, with a lot of switching back and forth.  This is probably due to memory / garbage collection of the larger amount of data being worked with.

### algorithm: any?

![visualization-3](https://github.com/user-attachments/assets/55c2f03d-eb29-4889-bdb1-1e1cf0ea0268) ![visualization-4](https://github.com/user-attachments/assets/872de116-fe78-4666-b298-a92f11cb6fa7)

Here the story seems clear that `Enum.any?` holds up quite well for all input sizes.  The `reduce_while` implementation is often better for maps, but not significantly.

### algorithm: filter + map

![visualization-5](https://github.com/user-attachments/assets/878c1ec4-9989-4434-a62a-4843f73cb5cc) ![visualization-6](https://github.com/user-attachments/assets/2f1512b4-896c-447b-b344-0c4b42a14d18)

Here we see that when we need to start piping operations, using the `Stream` module is a strong choice.  But still the difference isn't big until you start getting to larger inputs of integers.

### algorithm: filter + map + any?

![visualization-7](https://github.com/user-attachments/assets/3f4a5c09-6802-448f-9b8b-f9466004edcf) ![visualization-8](https://github.com/user-attachments/assets/01c16c34-637b-47d4-8dbf-db4942f13617)

Here we find the clearest distinctions of all.  When doing a pipeline of operations which end in a reduction to a value, `reduce_while` is the fastest with the `Stream` module providing a decent alternative which is still readable.
