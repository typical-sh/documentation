# Startup Functions

Write the `startup` function at the root, outside all spaces and classes. Across the source files compiled together, you can declare one runtime `startup` and one compile-time `! startup`. Both are optional. Runtime startup runs when the program starts. Compile-time startup runs during compilation.

A startup function is function-like, but it is not a normal callable function. It has a body, can use the same statements as a function body, and follows the same lexical scope rules. It does not have a name, parameters, or a return type.

```typical
startup (
	console.log("Starting")
)
```

Typical uses startup functions instead of requiring a special `main()` function.

## No Parameters

Startup functions cannot take parameters.

Command-line arguments are accessed through the runtime API instead of being passed into the startup function.

```typical
startup (
	console.log(process.argv)
)
```

This is invalid:

```typical
startup(args is string[]) (
)
```

## No Return Type

Startup functions do not declare a return type.

```typical
startup (
	setup()
)
```

Any value produced inside a startup-function body is ignored unless the program uses it explicitly.

This is invalid:

```typical
startup is int (
	return 1
)
```

## Not Callable

The runtime invokes runtime startup, and the compiler invokes compile-time startup. User code cannot call either directly.

This is invalid:

```typical
startup()
```

If code needs to be shared between a startup function and another part of the program, put that code in a normal function and call the function from both places.

```typical
setupLogging() (
)

startup (
	setupLogging()
)
```

## Initialization

Keep setup code beside its space in an ordinary function and call it from startup in the desired order.

Put per-instance initialization in constructors. Use compile-time startup for setup that can be completed during compilation.

## Wrapper Startup

Imported wrapper packages may provide generated startup functions. These functions are distinct from project startup functions: they are wrapper metadata used to make an imported module ready before its API is used.

Every valid imported wrapper participates in startup, including wrappers imported inside unused spaces or classes and wrappers imported by test targets. Each package version starts at most once.

Wrapper startup functions must be synchronous. They cannot use `await`, return bombs, or require caller-managed failure handling. A module requiring asynchronous or fallible initialization must expose an ordinary function that project startup-function code calls explicitly.

Startup functions should be independent. If static analysis finds that one startup function accesses another imported module, the compiler records that dependency and topologically orders the generated calls. Independent functions have no semantic order. A dependency cycle produces notices and short-circuits every startup function in the cycle through `unknowable` recovery.

The compiler injects the generated wrapper startup dispatcher into Rust `main`. It completes before the runtime startup runs.

If a wrapper startup function attempts to return a bomb, the compiler produces a notice. If a bomb occurs at runtime, execution of that startup function stops.

## Tests

The runtime startup does not run when the entry point is a test.

Tests should set up the program state they need directly.

Imported wrapper startup functions still run for tests. They are part of making imported modules valid, not application-specific project startup.
