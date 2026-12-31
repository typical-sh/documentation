# Concealments

Concealments organize declarations and implementation within the structure that already contains them. A concealment is an anchor with a parenthesized body. Its body is interpreted as though the concealment marker were absent, subject to the ordinary rules of the enclosing position.

Concealments are useful for hiding implementation details, grouping related declarations, and marking an unfinished implementation area for an agent. They may appear at several structural levels:

- At the root, to hide spaces, classes, fields, functions, and selection types from unrelated root code.
- Inside a space, to hide nested spaces, classes, functions, fields, and selection types.
- Inside a class, to hide private methods, fields, properties, and nested types.
- Inside an executable body, to group the statements that implement one responsibility.

Concealments are not permitted everywhere. A concealment inside a selection type is not currently supported. Alias declarations and other declarations that do not admit a body cannot contain concealments. More generally, a concealment may contain exactly the constructs that would be valid directly at its position.

## Syntax

A bodyless slash line is an ordinary anchor. A slash line followed by a parenthesized body is a concealment:

```typical
/ Internal recovery helpers (
	parseAttempt()
	retryAttempt()
)
```

The wording of the anchor is guidance, not a required access modifier. A concealment is identified by its body, not by whether its prose sounds imperative or declarative.

Concealments may be nested:

```typical
/ Recovery implementation (
	/ Retry policy (
		calculateDelay()
	)
)
```

## Contents Follow Their Position

A concealment does not create a new kind of declaration or executable construct. Remove the concealment marker and body mentally, and ask whether the contents would be valid at that position.

For example, a root concealment may contain declarations but not a bare control-flow statement:

```typical
/ Application internals (
	App (
	)

	startup (
	)
)
```

The same principle applies inside a function. A concealment there may contain ordinary statements and nested concealments:

```typical
sort(values) (
	/ Sort the values (
		ordered = sortAscending(values)
		return ordered
	)
)
```

The concealment is a structural organizer for the statements. It does not introduce a runtime function, lexical variable, control-flow target, or additional execution step.

## Visibility

Concealment visibility is directional. Code inside a concealment may refer to declarations in every enclosing concealment. Code outside a concealment may inspect only the concealment's direct contents when the enclosing position owns that concealment. It may not pass through that contents to reach a deeper concealment.

For nested concealments, visibility follows this rule:

```text
inward  — one direct concealment level
outward — every enclosing concealment level
sideways — no sibling concealments
```

```typical
/ Service implementation (
	audit()

	/ Request helpers (
		normalize()

		/ Secret implementation (
			readKey()
		)
		)
	)
)
```

The service implementation can inspect `normalize`, but cannot reach directly into `Secret implementation` to use `readKey`. Code inside `Secret implementation` can use `normalize` and `audit`, because both are on its enclosing concealment spine. An unrelated sibling concealment cannot use any of these declarations merely because it shares an owner.

This creates multiple levels of private implementation without adding private modifiers to every member. A deeper concealment can depend on its containing implementation, while an outer implementation cannot reach through an inner concealment and accidentally depend on its most private details.

## Structural Ownership

Every concealment has the structural owner of the body in which it appears. A concealment inside a space belongs to that space. A concealment inside a class belongs to that class. A concealment inside a function body belongs to that executable body. A root concealment belongs to the implicit root space for structural organization, but it is not an independently addressable declaration.

Concealments do not create qualified-name segments. A declaration inside:

```typical
/ Hidden helpers (
	Helper (
	)
)
```

is still named `Helper` according to the ordinary structural rules. The concealment controls whether a reference may reach `Helper`; it does not create a `HiddenHelpers.Helper` path.

Concealments also do not create instances, namespaces, inheritance relationships, packages, targets, or separate compilation units.

## Classes And Private Members

A concealment inside a class can group private implementation members:

```typical
Counter (
	constructor
	count is var int = 0

	/ Private implementation (
		increment() (
			this.count += 1
		)
	)

	advance() (
		increment()
	)
)
```

`advance` is outside the concealment and may use its direct member `increment`. Code that is not on the owning class's permitted visibility path cannot reach through the concealment to discover deeper private members.

## Selection Types And Other Boundaries

Selection types do not currently admit concealments. Their bodies contain only the entries allowed by the selection construct. Alias declarations likewise have no body in which a concealment could occur.

These restrictions are construct-specific. They do not imply that concealments are limited to declaration bodies: executable bodies, class bodies, space bodies, and the root structural body each apply their own ordinary contents rules.

## Relationship To Anchors

An ordinary anchor has no concealment body:

```typical
/ Keeps recovery errors understandable.
```

A concealment is the body-bearing form of an anchor:

```typical
/ Recovery implementation (
	loadAttempt()
	validateAttempt()
)
```

Both forms are compiler-aware source context. Ordinary anchors express intent at their position. Concealments additionally organize declarations or statements and establish the visibility boundary described above.
