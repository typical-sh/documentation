# Package Start Expressions

Application startup is the `start` property of a `package` object. It is
optional; a package without `start` is a library.

```typical
package {
	path = "./src"
	language = "rust"
	start = main()
}
```

`start` is an expression rather than a normal callable function. It has no
parameters or return type, and its resulting value is ignored.

## Multiple Operations

Use a parenthesized scope expression for sequential startup operations:

```typical
package {
	start = (
		setup()
		startServer()
	)
}
```

Keep reusable setup code in ordinary functions and call it from `start`.
Per-instance initialization belongs in constructors. Compile-time startup is
not supported; future entry points will be named package properties.

## Package Dependencies

Imported Typical packages may contain their own package objects and start
expressions. Package start expressions run in depth-first dependency order, and
each package starts at most once. A dependency cycle produces notices and
short-circuits the cyclic starts through `unknowable` recovery.

Package start expressions must be synchronous. A package that requires
asynchronous or fallible initialization should expose an ordinary function for
the importing package to call explicitly.

## Tests

Package `start` does not run when the entry point is a test. Imported package
dependencies still initialize according to package dependency rules when
required by a test.
