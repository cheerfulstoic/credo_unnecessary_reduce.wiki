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


`<TODO: SUMMARY OF BENCHMARKS SHOULD GO HERE>`