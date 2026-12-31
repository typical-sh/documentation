# Visibility

Ordinary members are public. The receiver determines how to reach them. Use an instance for members declared in a class and the declaration name for members of a singular. Nesting a class inside another class gives it the same access rules as an instance function.

## Instance members

```typical
Animal (
	constructor

	eat() (
		console.log("eating")
	)

	AnimalHelper (
		constructor
	)

	createHelper() returns AnimalHelper (
		return this.AnimalHelper()
	)
)

example() (
	animal = Animal()
	animal.eat()
	first = animal.AnimalHelper()
	second = animal.createHelper()
)
```

Anyone with an `Animal` instance can call both `animal.eat()` and `animal.AnimalHelper()`. The helper needs its own constructor for the second call to succeed. Both `first` and `second` have the same inferred nominal type, shared across all `Animal` instances.

## Type names

Inside `Animal`, the return annotation on `createHelper` can name `AnimalHelper` directly. Outside that scope, callers can use the inferred type of a constructed or returned value.

Type annotations resolve declarations. Runtime bindings such as `animal` are unavailable there, so `animal.AnimalHelper` cannot be a type annotation. The spelling `Animal.AnimalHelper` looks exclusively on the singular side. With only the declarations above, that lookup produces a notice.

Nested aliases and selection types follow the same rule. Their names are available in the enclosing class scope. A qualified type name starting with `Animal.` looks for them on the singular side.

## Singular members

To expose the helper by name without an instance, place it in a singular. This alternative makes the qualified name available for both annotation and construction.

```typical
Animal is singular (
	AnimalHelper (
		constructor
	)
)

example() (
	helper = Animal.AnimalHelper()
)
```

A parameter declared as `helper is Animal.AnimalHelper` can now accept that value. Both the annotation and the call resolve the class declared in the singular.

## Inheritance and scope

An unrelated class cannot inherit from an instance-side nested class. Holding an instance or inferring a helper’s type grants no right to use that type as an external parent. A descendant of the enclosing class can still refine an inherited nested class by declaring a class of the same name. See [[05-Classes]].

All merged fragments of a class share its scope, regardless of file. An extension has its own scope and can use its receiver to access instance members. Imported declarations retain their package identity. A matching name in the consuming package cannot reopen them.
