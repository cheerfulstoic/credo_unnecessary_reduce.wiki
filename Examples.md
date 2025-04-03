## Enum.map

```elixir
Enum.reduce(numbers, [], fn number, result -> [number * 2 | result] end)
|> Enum.reverse()
```

⬇️ 

```elixir
Enum.map(numbers, & &1 * 2)
```

## Enum.flat_map

```elixir
Enum.reduce(numbers, [], fn number, result -> [number * 4, number * 2 | result] end)
|> Enum.reverse()
```

⬇️ 

```elixir
Enum.flat_map(numbers, & [&1 * 2, &1 * 4])
```

## Enum.filter / Enum.reject

```elixir
Enum.reduce(numbers, [], fn number, result ->
  if rem(number, 2) == 0 do
    [number | result]
  else
    result
  end
end)
|> Enum.reverse()
```

⬇️ 

```elixir
Enum.filter(numbers, & rem(&1, 2) == 0)
```

## Enum.sum / Enum.sum_by

```elixir
Enum.reduce(numbers, 0, fn number, result -> number + result end)
```

⬇️ 

```elixir
Enum.sum(numbers)
```

----

```elixir
Enum.reduce(numbers, 0, fn number, result -> (number * 2) + result end)
```

⬇️ 

```elixir
Enum.sum_by(numbers, & &1 * 2)
```

## Enum.product / Enum.product_by

```elixir
Enum.reduce(numbers, 1, fn number, result -> number * result end)
```

⬇️ 

```elixir
Enum.product(numbers)
```

----

```elixir
Enum.reduce(numbers, 1, fn number, result -> (number + 2) * result end)
```

⬇️ 

```elixir
Enum.product_by(numbers, & &1 + 2)
```

## Enum.count

```elixir
Enum.reduce(numbers, 0, fn _, result -> result + 1 end)
```

⬇️ 

```elixir
Enum.count(numbers)
```

----


```elixir
Enum.reduce(numbers, 0, fn number, result ->
  if rem(number, 2) == 0 do
    result + 1
  else
    result
  end
end)
```

⬇️ 

```elixir
Enum.count(numbers, & rem(&1, 2) == 0)
```

## Enum.any?

```elixir
Enum.reduce(numbers, false, fn number, result ->
  result || (rem(number, 2) == 0)
end)
```

⬇️ 

```elixir
Enum.any?(numbers, & rem(&1, 2) == 0)
```

Not only is the code simpler here, but `Enum.any?` ends early when it's found a result that is truthy.

## Enum.all?

```elixir
Enum.reduce(numbers, true, fn number, result ->
  result || (rem(number, 2) == 0)
end)
```

⬇️ 

```elixir
Enum.all?(numbers, & rem(&1, 2) == 0)
```

Not only is the code simpler here, but `Enum.all?` ends early when it's found a result that is falsey.

## Map.new

```elixir
Enum.reduce(numbers, %{}, fn number, acc ->
  Map.put(acc, number, number * 2)
end)

```

⬇️ 

```elixir
Map.new(numbers, & {&1, &1 * 2})
```