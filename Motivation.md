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

It should definitely be noted that sometimes use of `Enum` may not perform as well as `reduce`.  For some benchmarks that I've run to understand the strengths and weaknesses of `reduce`, `Enum`, as well as the `Stream` module, see the [Performance](https://github.com/cheerfulstoic/credo_unneccesary_reduce/wiki/Performance) page