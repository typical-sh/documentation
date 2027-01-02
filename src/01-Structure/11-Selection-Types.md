# Selection Types

Typical has three selection forms: `one of` (one named value, literal value, or value belonging to a listed type), `many of` (zero or more named flags), and `one case of` (one named case with its payload).

```typical
Day is one of (
	monday
	tuesday
)

Width is one of (16, 32)
Person is one of (User, Admin, null)

Permission is many of (
	read
	write
)

Message is one case of (
	text(value is string)
	closed()
)
```

User and Admin denote class types. Person accepts their instances or null; declaring it does not construct instances. A space is not a type.

Selection declarations may be generic under [[03-Generics]].

## Entry Forms

A standalone runtime-style name declares a named entry. It never captures a same-named local. `name = value` supplies an explicit named value. A literal, qualified value reference, or type reference contributes an unnamed alternative. Named and unnamed entries cannot be mixed in a resulting selection; doing so produces a notice. Type and literal alternatives may be mixed.

```typical
Settings is space (
	small = 16

	Named is one of (
		small
		large
	)

	Values is one of (
		Settings.small
		32
	)
)
```

Named.small is inferred as 1. Values contains 16 and 32 and does not acquire a member named small. Classification examines top-level entries only: a literal inside `name = { code = 1 }` does not make the entry unnamed.

## Composition

Name compatible source selections immediately after the selection form. An optional body follows all sources. A declaration with sources needs no body; a declaration without sources uses a body.

```typical
Base is one of (
	a
	b
)

Extended is one of Base (
	c
)

Combined is one of First Second Third

MorePermission is many of Permission (
	archive
)

MoreMessage is one case of Message (
	image(url is string)
)
```

The form (`one of`, `many of`, or `one case of`) is always stated before the sources. Sources are expanded left to right, followed by the body. A source's entries retain their names, values, and case shapes. Composition never renumbers, revalues, or overrides an inherited entry. Source declarations remain unchanged. Sources must use the same selection form. Unnamed alternatives form a union of their types and values. Selection bodies do not accept spreads.

## Numbering

Each source assigns its inferred values when it is defined. Composition preserves those values. New inferred entries in the body receive values after all inherited entries and all explicit values in that body. For `one of`, start at the smallest integer above the highest numeric value already present, then increment by one. For `many of`, start at the next power of two above the highest occupied bit already present, then double for each inferred flag. With no occupied numeric values, `one of` begins at 1; with no occupied bits, `many of` begins at 1. The special `none` entry remains zero and consumes no inferred position. Explicit nonnumeric values consume no numeric positions. Numeric literals follow [[04-Provisional-Numbers]]; overflow or unrepresentable values produce notices rather than wrapping.

```typical
Base is one of (
	a
	b
	c = 10
)

Extended is one of Base (
	d
)
// Base and Extended both retain a = 11, b = 12, c = 10.
// Extended adds d = 13.
```

## Collisions And Recovery

Conflicts produce notices. Keep the first definition in expanded order and ignore each later conflicting entry. No selection form silently overwrites or revalues an existing entry. A conflict between sources is a modeling error even when the declarations came through a diamond or the entries appear identical.

- Duplicate named entries conflict.
- Explicit aliases within one original named `one of` body may share a value. Numeric collisions introduced by composition conflict.
- Repeated unnamed values conflict after normalization.
- Overlapping bits conflict when entries come from distinct `many of` sources. Only `many of` allows a named composite to combine entries from the same body by listing their names after `=`. See [[14-Many-Of]].
- Duplicate `one case of` names conflict, including identical payloads and shared origins. Cases do not merge or overload.

Ignore `nan`, `bomb`, and `unknown` alternatives with notices. A malformed declaration whose form cannot be established uses enum form for recovery. This does not resolve missing values or suppress their notices; unresolved values still follow [[01-Unknowable-Recovery]].

## Direct Values

Entries accept literals and direct references to immutable literal values. Arithmetic, calls, getters, and other computation cannot supply entries, even if compile-time evaluable. Moving computation into a binding does not bypass the rule. Direct-reference chains must terminate in permitted values and be acyclic. Forward references among direct space declarations are allowed; generated members are resolved after the relevant space seals.

Arrays and anonymous objects are exact deeply immutable values. Array order matters. Objects require exactly the same fields and recursively equal values, independent of field declaration order. Extra fields do not match. Mutable contents, cycles, instance captures, and functions are excluded. Listing a class type differs from capturing an instance as a constant.

Equality uses no string/number coercion or user-defined equality. Resolve provisional numeric representations losslessly before membership and duplicate checking. Positive and negative floating zero compare equal; NaN is excluded.

## Compatibility And Attestations

Selections are structurally typed. A selected value fits a target if all its possible values belong to the target. A larger set does not fit a smaller set without narrowing.

```typical
Small is one of (16, 32)
Large is one of (16, 32, 64)

takeSmall(value is Small) ()
takeLarge(value is Large) ()

check(small is Small, large is Large) (
	// > Accepted.
	takeLarge(small)
	// > Notice: could be 64.
	takeSmall(large)
	if (large is Small) (
		// > Accepted.
		takeSmall(large)
	)
)
```

Named declaration access surfaces also describe entry names and values. Extra members can satisfy a smaller member contract; that does not reverse selected-value compatibility. Equal value sets are compatible across named and unnamed forms. Case alternatives include names and compatible payload shapes.

`value is Selection` tests membership and narrows the successful branch, including exact aggregate membership and listed class types. See [[04-Attestations]].

## Access And Iteration

Named access uses `Day.monday`. Literal access includes `Width.32`, `Name."bob"`, `Offset.-1`, `Maybe.null`, `Reply.{ code = 1 }`, and `Sequence.[1, 2]`. The accessed value must belong to the selection. These are parsed source forms, not decorations.

Named selections iterate name/value pairs in declaration order, retaining aliases. Unnamed selections iterate their listed values or types in declaration order. Type alternatives yield types, not instances, under ordinary compiler-side rules. Ordering affects numbering and iteration, not set compatibility.

An empty `one of ()` is an empty set. It does not implicitly contain zero or null as a selection member. When code asks for a zero value of that invalid empty shape, Typical reports a notice and recovers with numeric zero.

For zero synthesis, a nonempty `one of` uses the first surviving expanded entry, `many of` uses the empty flag set, and `one case of` uses the first surviving case with zeroed payload fields. Ordinary unions choose `null` when it is admitted; otherwise they use the first written alternative's zero.

## Runtime Shape And Members

The declaration access surface need not exist at runtime. Selected values retain the scalar, aggregate, or sum representation they need; cases retain tags and payloads. Numeric values that must survive composition, serialization, or foreign interfaces must be explicit.

`one of` and `many of` cannot contain author-defined functions. No selection supports fields, properties, ordinary constructors, nested spaces, singulars, or ghosts. Case constructors are part of case syntax, not ordinary constructors. Built-in flag operations remain available.

The former `one value of` spelling is retired. Canonical source uses `one of` without legacy metadata. When updating old source, qualify captured space-local values rather than merely deleting the word value.
