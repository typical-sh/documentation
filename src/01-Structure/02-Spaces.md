# Spaces

A **space** groups declarations by responsibility. Write `is space` after its name. The project root is the only unnamed space.

```typical
Server is space (
	Api is space (
		run() (
		)
	)
)

main() (
	Server.Api.run()
)
```

A space owns program-lifetime state. Access its members by name, as in `Server.Api.run()`. A space has no instances, constructor or nominal type. It cannot be called or used as an inheritance parent.

## Choosing a declaration

| Declaration | Purpose |
| --- | --- |
| `Server is space (...)` | Organize a responsibility, including nested spaces, types, functions and values. |
| `Animal (...)` | Define a nominal class whose instance behavior can be inherited. |
| `Animal is singular (...)` | Define members accessed through `Animal` itself. |

See [[05-Classes]] and [[19-Singulars]]. A class can contain nested classes and singulars. Declaring a space inside a class is invalid.

Spaces should normally align with responsibility boundaries. Anchors express the responsibilities and prohibited responsibilities of a scope, and most anchors are expected to be owned by spaces. A space that crosses unrelated responsibilities, or divides one responsibility arbitrarily, makes those anchors less precise and less useful.

## Structural Merging

Files store source. The logical parent, name and declaration kind determine which fragments merge. Two `Server is space` declarations under the same parent contribute to one space, even across files. Merging recurses into nested declarations. Duplicate implementations and duplicate stored fields produce notices.

Imports belong to the logical merged container. Identical imports may coalesce. Conflicting aliases or package versions in the same container produce notices.

Target declarations also belong to the logical merged space. Repeated configurations for the same backend merge with shallow copy-over behavior. See [[02-Target-Configuration]].

## Names and Nesting

Space, class and singular names begin with a capital letter. Write each declaration inside its parent. Dots qualify references such as `Server.Api` and cannot appear in a declaration name.

Types displays a folder badge for a space. The badge is an editor decoration.

## Member Name Lookup

Qualify reads, writes and calls to runtime members of named spaces and classes, including in member initializers and recursive calls. In a program-owned space, `this` qualifies the immediate space. To reach an enclosing space, use its name. A missing member produces a notice at the access. An unsuitable member, such as an immutable write target, produces a notice there too.

Bare names can refer to locals, parameters and visible root declarations. Use `globalThis.name` to select a member of the implicit project root explicitly, even when a local has the same name.

```typical
amount = 10

Settings is space (
	amount is var int = 20
	Display is space (
		amount is var int = 30
		update() returns int (
			amount = 1
			this.amount = amount
			Settings.amount = 2
			return globalThis.amount
		)
	)
)
```

The local `amount` supplies the value for `Settings.Display.amount`. The next assignment updates `Settings.amount`. The function returns the root value, `10`.

## Qualified Space Locals

Every binding declared directly in a space has a qualified address. Function and block locals remain lexical locals; they do not become members of the containing space. Qualification is independent of visibility or access policy.

```typical
Settings is space (
	small = 16

	Width is one of (
		this.small
		32
	)
)
```

In program-owned space code, `this` qualifies the nearest containing space but is not itself a runtime value. In class instance code, it denotes the current instance. A selection entry list does not introduce its own receiver. `this.name` does not search outward through program spaces; outer space members require explicit named qualifiers such as `Settings.small`. The implicit root is a space too.
