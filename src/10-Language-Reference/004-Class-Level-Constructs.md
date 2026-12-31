# Class-Level Constructs

An ordinary class body may contain fields, functions, properties, a constructor, a ghost, imports, nested classes and singulars. Imports precede all other semantic members. A class has at most one constructor and one local ghost.

```typical
Panel (
	import Theme

	constructor(title is string) (
		this.title = title
	)

	title is string

	count is var int = 0

	Item (
		constructor
	)
)
```

A space inside a class is invalid. Use direct fields for per-instance storage. Use a same-name singular for shared members. See [[19-Singulars]].

A nested class introduces a nominal type and its own instance boundary. Any caller with a `Panel` instance can construct its concrete `Item` class. Outside `Panel`, use inference for the result. The type name `Panel.Item` would refer to a declaration inside `Panel is singular`. See [[16-Visibility]].

```typical
panel = Panel("Inbox")
item = panel.Item()
```

Extensions, custom primitives, and selection types have their own member restrictions. Their dedicated reference pages override this ordinary class-body list.

Stored fields may use an anchor-only body after their complete declaration. The body owns anchors for the field and does not create a runtime scope or executable startup location.

A stored field declaration requires `is [type]`, an initializer, or both. When a field has an initializer and no explicit type, the initializer determines the field type. Constructor assignments are checked against that type. Eager field initializers are restricted to literals and single named values; expression evaluation belongs in constructors, lazy field initializers, or other executable bodies.

```typical
Panel (
	identifier
	mode = DefaultMode
	title is string (
// > Navigation
	
		/ Names the panel for visible navigation.
	)
)
```
