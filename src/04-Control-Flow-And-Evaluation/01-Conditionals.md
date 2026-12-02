
# Conditionals

Conditionals work like TypeScript conditionals, except block bodies use `(` and `)` instead of `{` and `}`.

```typical
if (condition1) (
	// Run code
)
else if (condition2) (
	// Run code
)
else (
	// Run code
)
```

The format is:

```typical
if (<condition>) (
	<statements>
)
else if (<condition>) (
	<statements>
)
else (
	<statements>
)
```

`else if` and `else` branches are optional. An `else` branch, when present, must be the final branch.

Conditional bodies always require parenthesized blocks. The language does not support TypeScript-style braceless single-statement bodies.

```typical
// ❌ Wrong
if (ready)
	start()
```

Use:

```typical
if (ready) (
	start()
)
```

`if` is statement-only. It does not produce a value and cannot be used as an expression.

Use a ternary for two-arm expression selection. Use `matches` for multi-arm expression selection.

## Condition Types

A condition fails only for `false` or `null`. Every other value passes, including an empty string and numeric zero. Use an explicit comparison when those values should fail. The prefix `!!` converts a value to a Boolean using this same rule.

For a nullable string, the positive branch narrows to string and the negative branch narrows to null. A nullable Boolean narrows to true in the positive branch and to false or null in the negative branch.

## Branch Evaluation

Branches are tested from top to bottom. The first branch whose condition passes is executed, and the remaining branches are skipped.

```typical
if (status === "ready") (
	start()
)
else if (status === "waiting") (
	queue()
)
else (
	cancel()
)
```

This has the same control-flow behavior as a TypeScript `if` / `else if` / `else` chain.
