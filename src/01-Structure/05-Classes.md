# Classes and Inheritance

A bare declaration such as `Animal (...)` defines a **class**. It introduces a nominal type and a set of instance members. A class is abstract until one of its merged fragments declares a constructor.

## Abstract classes

An abstract class can mark a type, supply behavior, or do both. Inheritance alone never supplies a constructor.

```typical
Animal (
	eat() (
		console.log("eating")
	)
)

Dog is Animal ()
GoldenRetriever is Dog ()
```

All three classes are abstract. `Dog` and `GoldenRetriever` inherit `eat`. Each name can be used as a type or parent. Calling any of them produces a notice.

## Merging class fragments

Fragments with the same logical parent and class name merge across files. A second fragment can make `GoldenRetriever` constructible.

```typical
GoldenRetriever (
	constructor
)

example() (
	pet is Animal = GoldenRetriever()
	pet.eat()
)
```

`Animal` and `Dog` remain abstract. A short `constructor` declares an empty constructor. Repeated short markers coalesce. A class can have at most one implemented constructor and one signature. See [[08-Constructors]].

Merging recursively unions distinct nested members. Duplicate fields, functions, property implementations, implemented constructors, or ghosts produce notices. Conflicting parent lists produce a notice. Later fragments are internally reordered to match the first accepted parent order rather than creating a new order.

A same-name [singular](19-Singulars.md) supplies static members. In an instance function, use `this.name` for the instance field and `Animal.prefix` for a field on the singular. A [space](02-Spaces.md) cannot appear inside a class.

## Constructing instances

```typical
User (
	constructor(name is string) (
		this.name = name
	)
	
	name is string
	
	displayName() returns string (
		return this.name
	)
)
```

Calling the class invokes its constructor. Typical has no `new` keyword.

```typical
user = User("Ada")
```

Classes are reference types by default. Primitive classes define value types and belong to a separate type universe.

## Fields

Stored fields are members of classes, singulars or spaces that begin with a runtime member name. A stored field declaration requires a type annotation, an initializer on the declaration, or both.

```typical
Session (
	authentication is unknown
	identifier is int
)
```

When a field has an initializer but no explicit type, its type is inferred from the initializer. Assignments in a constructor use the field's declared or inferred type. A field with neither a type annotation nor an initializer receives a notice at its declaration.

```typical
Status (
	label = "ready"
)
```

Field initializers are intentionally restricted to a literal value or a single named value. Function calls, operators, and formula-like expressions belong in constructors or executable bodies instead of field declarations.

```typical
Counter (
	count is int = 0
	state = InitialState
)
```

Fields may use an anchor-only body after the complete declaration. That body may contain anchors and `//` comments, but it is not executable.

```typical
Counter (
	count is int = 0 (
// > Persistence
	
		/ Starts at zero for newly created counters.
	)
)
```

## Inheritance

Inheritance uses `is`. A child can inherit from an abstract or constructible class.

```typical
Animal (
	constructor
	
	eat() (
		console.log("animal eats")
	)
)

Bunny is Animal (
	constructor
)
```

`Bunny is Animal` means `Bunny` is a nominal subtype of `Animal`.

Inherited members behave like structural embedding: members from the parent classes are copied into the child. The child retains the nominal history of the inheritance graph, so a value can be viewed through any inherited nominal type.

There is no virtual or dynamic dispatch. A value accessed through `Animal` uses the `Animal` member. A value accessed through `Bunny` uses the `Bunny` member.

```typical
example() (
	animal is Animal = Bunny()

	animal.eat()
	(animal is Bunny).eat()
)
```

The expression `(animal is Bunny)` is an implicit short-circuiting cast. If the value is not a `Bunny`, that path does not continue.

## Overrides

When a child declares a member with the same name as an inherited member, it overrides that member for the child type.

```typical
Animal (
	constructor
	
	eat() (
		console.log("animal eats")
	)
)

Bunny is Animal (
	eat() (
		super.eat()
		console.log("bunny eats")
	)
)
```

Overrides are inferred by matching an inherited member. Types renders an override marker before the declaration.

Override signatures may widen or narrow parameter and return types because override dispatch is not polymorphic. The member selected by a call is determined by the nominal type through which the value is accessed.

## Multiple Inheritance

A class can combine behavior from several abstract parents. Each parent can also be reused independently.

```typical
Named (
	name is string = "Juniper"
)

Hungry (
	eat() (
		console.log("eating")
	)
)

Bunny is Named Hungry (
	constructor
)

example() (
	bunny = Bunny()
	console.log(bunny.name)
	bunny.eat()
)
```

Parent order matters. Later inherited members are assigned into the child after earlier inherited members. Duplicate inherited names are permitted because each inherited member retains its nominal origin and may be reached through the corresponding parent view.

An inherited function keeps its original lexical bindings. Each parent contributes its members even when it has no constructor. Bodyless functions retain their ordinary fallback behavior. An abstract class imposes no additional implementation requirement on a child.

## Constructor Parameter Spread

Use `...super` in a bodyless derived constructor to include its direct parents' constructor parameters and forward the supplied values automatically.

```typical
Animal (
	constructor(name is string, weight is int = 10)
)

Bunny is Animal (
	constructor(...super, weight is int = 20)
)
```

`Bunny("Juniper")` forwards the name and a weight of `20` to `Animal`. The first occurrence of a parameter name fixes its position. A local redeclaration can refine the type or replace the default in place. Leave out `= 20` to inherit the default, provided it fits the resulting type.

`...super` can appear anywhere in the runtime parameter list. Parents contribute their parameters in inheritance order, and same-name parameters share one argument that must fit every receiving parent. If parents disagree on whether a parameter is optional, explicitly declaring it required resolves the disagreement. The effective signature puts required parameters first, optional parameters next, and at most one rest parameter last.

## Nested Classes

A nested class has its own nominal type and instance boundary. Declaring it creates no instance. It has no implicit reference to an enclosing instance. Pass an explicit reference when it needs one.

Nested fragments follow the same merge rules as top-level classes.

```typical
Panel (
	constructor
	Item (
		label is string = "Inbox"
	)
)

Panel (
	Item (
		constructor
	)
	createItem() returns Panel.Item (
		return this.Item()
	)
)

panel = Panel()
item = panel.createItem()
```

The second `Item` fragment supplies the constructor for the first. Every `Panel` instance exposes the same `Panel.Item` type. Construction requires an owning instance and protected access. See [[16-Visibility]].

## Nested Class Refinement

An inherited nested class keeps its declaration identity. A local same-name nested class refines it through inheritance, even when the local fragment omits a constructor.

When several outer parents contribute a same-name nested class, the local refinement inherits all of them in outer-parent order. Explicitly named parents follow those implicit parents in written order. Repeating the same parent explicitly does not add it twice. Ordinary later-parent precedence then applies.

```typical
Left (
	constructor
	Item (
		constructor
		left is int = 1
	)
)

Right (
	constructor
	Item (
		constructor
		right is int = 2
	)
)

Extra (
	constructor
	label() returns string (
		return "extra"
	)
)

Combined is Left Right (
	constructor
	Item is Extra (
		constructor
	)
	createItem() returns Combined.Item (
		return this.Item()
	)
)

example() (
	combined = Combined()
	item = combined.createItem()
	// > 1
	console.log(item.left)
	// > 2
	console.log(item.right)
	// > "extra"
	console.log(item.label())
)
```

Declaration-qualified nested class paths such as `Left.Item` are valid in type positions. They name a type and do not construct it. Runtime construction still requires an instance of the class that owns the nested declaration.

A protected nested class may be used as an inheritance parent only where authority over its containing class's protected route is available. Code outside that structural or nominal class family may name the type in annotations and use returned values, but it may not derive a public constructor from that nested class.

```typical
Panel (
	constructor
	Item (
		constructor
		name is string = "subject"
	)
	createItem() returns Panel.Item (
		return this.Item()
	)
)

CustomPanel is Panel (
	Item (
		constructor
	)
)
```

At the root, `Replica is Panel.Item (...)` would produce a notice because the root lacks protected access to `Panel.Item`.

A nested class does not implicitly receive an enclosing class's generic constructor arguments. It declares and receives its own generic arguments under the ordinary generic rules. Nesting alone supplies neither a hidden outer construction nor generic propagation.

## Static Inheritance Cycles

Typical rejects inheritance that would make a class's nested static surface contain itself recursively. After resolving explicit parents and implicit same-name nested parents, the compiler considers class-parent edges together with nested-owner edges. An inheritance edge is invalid when its parent is the class itself or one of its static owners, or when adding it creates any cycle in that combined graph.

```typical
Outer (
	constructor
	Bad is Outer (
		constructor
	)
)
// Bad's parent edge is rejected because Outer owns Bad.
```

The same check catches indirect cycles across several classes and nested declarations. The compiler reports a notice and drops the invalid inheritance edge before expanding inherited nested surfaces. Sibling classes may inherit from one another when the combined graph remains acyclic. Spaces, fields, constructors, and runtime construction through an outer instance do not create static inheritance edges.

## Invalid Instance Operations

A ghost in a space or singular is ignored and produces a notice. A `super` use outside class inheritance is also ignored and produces a notice.

Types may offer to insert an empty constructor when an edit requires a constructible class.
