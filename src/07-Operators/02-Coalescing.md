# Coalescing

These operators select an operand and evaluate the right operand only when needed.

| Operator | Evaluates the right operand when the left is |
| --- | --- |
| `and` | Any value other than `false` or `null` |
| `or` | `false` or `null` |
| `catch` | A bomb |

If the right operand is evaluated, it supplies the result. Otherwise the left value is the result. The left operand is evaluated once. The test for `and` and `or` is shared with [[../04-Control-Flow-And-Evaluation/01-Conditionals]]. An empty string and zero both pass.

```typical
canSend = isReady and hasConnection
label = name or "Anonymous"
status = enabled or false
```

Use an explicit null check when `false` must be preserved:

```typical
keepFalse = enabled is null ? true : enabled
```

`catch` handles bomb values. See [[../05-Reliability/01-Bombs]] for propagation and recovery.

```typical
label = getLabel() catch "Unavailable" or "Anonymous"
```

`and` binds more tightly than `or`. `or` and `catch` share precedence and group left to right. Parentheses can make the order explicit.
