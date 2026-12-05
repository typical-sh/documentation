# Return

`return` exits the nearest eligible single-result destination and supplies its value. A destination may be:

- A captured `matches` expression.
- A captured standalone scope expression.
- The current function.

`return` does not target loops. Captured loops construct arrays through `yield` rather than receiving one returned value.

```typical
findItem(items is Item[]) returns Item or null (
	items each item (
		if (isMatch(item)) (
			return item
		)
	)
	
	return null
)
```

Here, the loop is invisible to return-target lookup, so both operations target the function.

# Captured Destinations

A match or standalone scope becomes a return destination only when its resulting value is consumed by an enclosing expression.

```typical
result = value matches (
	"ready" makeReadyResult()
	
	"pending"
		logPending()
		return makePendingResult()
)
```

The multi-expression arm uses `return` to supply `result`. The match arm itself is an incidental scope and does not intercept the operation.

An uncaptured match or standalone scope is invisible to return-target lookup.

```typical
run(value is string) (
	value matches (
		"stop" return null
	)
	
	continueRunning()
)
```

Because the match is uncaptured, `return null` exits `run`.

Adding a capture intentionally makes the construct behave like an immediately evaluated single-result scope.

```typical
result = value matches (
	"stop" return null
)
```

Here, the same unsuffixed spelling targets `result` instead.

Captured loops remain invisible even when they appear between a `return` and its destination.

```typical
result = value matches (
	"search"
		collected = items each item (
			if (accept(item)) (
				return item
			)
			
			yield transform(item)
		)
		
		return fallback()
)
```

Both returns target the captured match. The first abandons the active loop, which performs its ordinary iterator cleanup. `collected` receives no value on that path because control leaves the match.

# Return Values

A valueless `return` supplies frozen `null` to an unannotated ordinary function, captured match, or captured standalone scope. A valueless `return` targeting an explicitly typed ordinary function supplies that function result type's zero value and produces a notice at the return site.

```typical
result = (
	if (cancelled) (
		return
	)
	
	return makeResult()
)
```

For a captured match or standalone scope, the resulting type is the union of operands from all reachable returns targeting that capture. It includes `null` when a targeting return is valueless or when execution can reach the destination's end without supplying a value.

Captured matches additionally include reachable single-expression arm results. A multi-expression match arm that reaches its end without a targeting return supplies frozen `null`. See [[03-Matches]].

When an ordinary function has no return type annotation, infer its result type from reachable explicit returns targeting that function. Returns captured by nested matches or standalone scopes do not contribute. If any reachable path reaches the function's end without returning, include `null` in the inferred result type and return frozen `null` on that path.

When an explicitly typed ordinary function reaches its end without returning, it silently supplies the declared result type's zero value. This also applies to omitted, empty, and anchor-only bodies. The distinction lets architectural declarations execute without implementations while keeping operational inference honest about incomplete return paths. Stable functions and function expressions use the same rule.

```typical
maybeOne(ready is boolean) (
	if (ready) (
		return 1
	)
)
// Inferred int or null: returns 1 when ready, otherwise null.

nullableOne(ready is boolean) (
	if (ready) (
		return 1
	)
	return null
)
// Inferred int or null: null is explicitly returned.
```

A valueless `return` remains an explicit return operation and follows the rules above; it is not fall-through.

`declare noImplicitNullReturns` reports a notice at each unannotated function whose reachable fall-through adds `null` to its inferred result. The declaration does not change inference, insert a zero value, or prevent execution. It is off by default. Explicit `return null` does not trigger the notice because the null result is written intentionally.

```typical
declare noImplicitNullReturns

maybeOne(ready is boolean) (
	if (ready) (
		return 1
	)
// > Notice: fall-through implicitly returns null.
)
```

```typical
label() returns string (
	if condition (
		return "ready"
	)
)
// When condition is false, label returns "".
```

An explicit return operand that is incompatible with the destination type also produces a notice and recovers with that destination's zero value.

```typical
label() returns string (
	// > Notice; returns "".
	return 42
)
```

Fallback follows the actual return destination. A return captured by a nested match or standalone scope still uses that capture's inferred null-producing rules; a targeted return that reaches the function uses the function's declared zero fallback.

# Return Targets

An unqualified `return` targets the nearest eligible destination. Use `return to` followed by the current function's name or the `as` label of a visible enclosing captured match or standalone scope. The return value, when present, follows the target name.

```typical
resolve(value is string) returns Result (
	local = value matches (
		"local" return makeLocalResult()
		"global" return to resolve makeFunctionResult()
	)
	
	return normalize(local)
)
```

Inside the captured match, `return` supplies `local`, while `return to resolve` exits `resolve`.

The current function is the terminal destination. Loops, uncaptured matches, uncaptured standalone scopes, conditional bodies, match arms, calls, conditions, and ordinary grouping parentheses are ineligible.

A nested function, callback, worker, or other function-like body starts its own target lookup. `return` never crosses that boundary into an enclosing function.

Types manages each destination by identity and draws its visual connection.

An operation whose named target is invisible or ineligible produces a prominent notice. The compiler cooks the entire return, skips operand evaluation and control transfer, and continues with the following expression.

# Iterator Cleanup

The operand of a valid `return` is evaluated completely while active iteration bindings and resources remain available. Cleanup begins only after operand evaluation finishes.

When a return abandons active `each` iterations before their iterators report `done`, the compiler invokes each iterator's qualifying cleanup `break()` exactly once. Cleanup runs from the innermost abandoned iterator to the outermost before the value reaches its destination. See [[04-Loops]].

# Ping-Pong Functions

A function-targeting `return` inside a 🏓 ping-pong function completes the generator with plain `done()`. Typical generators do not expose a separate final return value.

When such a return carries an operand, the operand is evaluated, Types draws `🗑️`, the result is discarded, and the generator completes. A low-priority notice for this code smell is reserved for future diagnostic policy.

To emit one final value before completion, use both operations.

```typical
yield value
return
```

A return captured by a nested match or standalone scope does not complete the generator. See [[07-Yield]].
