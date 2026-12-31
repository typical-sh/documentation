# Singulars

A **singular** declares a single set of members accessed through its name. Write `is singular` after the name. A singular can stand alone.

```typical
App is singular (
	starts is var int = 0
	run() (
		App.starts += 1
	)
)

main() (
	App.run()
)
```

`App.starts` has program lifetime. Every call to `App.run()` updates the same field. There is no construction step. Calling `App()` requires a separate constructible class named `App`.

## The static side of a class

A singular and a class with the same name and logical parent form a pair. The singular defines the static side. The class defines the instance side.

```typical
Animal (
	constructor
	name is string = "Milo"

	description() returns string (
		return Animal.prefix + this.name
	)
)

Animal is singular (
	prefix = "Pet "
)

example() (
	pet is Animal = Animal()
	// > Pet Milo
	console.log(pet.description())
)
```

| Expression | Meaning |
| --- | --- |
| `Animal` in a type annotation | The nominal class type |
| `Animal()` | Call the class constructor |
| `this.name` in `description` | Read the current instance’s field |
| `Animal.prefix` | Read the shared field on the singular |

Each instance has its own `name`. The singular has no implicit instance from which to read that field. Access to `Animal.prefix` also works when the paired class is abstract.

## Nested types

Declare a class, alias or selection named `Helper` inside `Animal is singular` to expose it as `Animal.Helper`. This lookup uses the singular side even in type annotations. A constructible class at that path can also be called as `Animal.Helper()`. See [[16-Visibility]].

## Merging and placement

Repeated `Animal is singular` fragments under the same parent merge with each other. Bare `Animal` fragments merge separately as a class. Adding a constructor to the class affects construction alone. A singular cannot declare a constructor or an instance ghost.

Use a [space](02-Spaces.md) to group declarations by architectural responsibility. Use a singular for a single shared set of members, including the static side of a [class](05-Classes.md).
