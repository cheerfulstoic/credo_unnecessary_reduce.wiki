## map

```elixir
Enum.reduce(numbers, [], fn number, result -> [number * 2 | result] end)
|> Enum.reverse()
```

⬇️ 

```elixir
Enum.map(numbers, & &1 * 2)
```

## filter / reject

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

