# Ternaries

Ternaries use the same syntax and basic behavior as TypeScript.

```typical
label = enabled ? "Enabled" : "Disabled"
```

The format is:

```typical
<condition> ? <true-expression> : <false-expression>
```

A ternary is an expression. It produces the value of the true arm when the condition passes, and the value of the false arm otherwise.

Use ternaries for simple two-arm expression selection. Use `if` for statement control flow, and use `matches` for multi-arm expression selection.

## Condition Types

A ternary uses the same test and narrowing as [[01-Conditionals]]. Only `false` and `null` select the false arm.

## Arm Types

The result type of a ternary is the shared type of its two arms.

```typical
label = enabled ? "Enabled" : "Disabled"
// label is string
```

When the two arms produce different types, the result is their union or common supertype.

```typical
value = useName ? name : count
// value is string or the type of count
```
