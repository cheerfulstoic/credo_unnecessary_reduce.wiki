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

### algorithm: map

![visualization](https://github.com/user-attachments/assets/6270b0e7-eac0-4619-904e-cf4ceb6fe2b8) ![visualization-2](https://github.com/user-attachments/assets/b32522a9-7bea-41f9-bc34-e7fd6df3422b)

The integers shows `reduce` / `map` as the best options and then gradually switching with `stream` being a better option

The maps situation is less clear, with a lot of switching back and forth.  This is probably due to memory / garbage collection of the larger amount of data being worked with.

### algorithm: any?

![visualization-3](https://github.com/user-attachments/assets/55c2f03d-eb29-4889-bdb1-1e1cf0ea0268) ![visualization-4](https://github.com/user-attachments/assets/872de116-fe78-4666-b298-a92f11cb6fa7)

Here the story seems clear that `Enum.any?` holds up quite well for all input sizes.  The `reduce_while` implementation is often better for maps, but not significantly.

`<TODO: CONTINUED SUMMARY OF BENCHMARKS SHOULD GO HERE>`