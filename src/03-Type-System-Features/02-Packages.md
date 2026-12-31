# Packages

`package` selects and configures one output package for a space. The package
target follows `package` as a compiler-known spelling. A space may
contain at most one package definition. A later package definition in the same
logical space is ignored and produces a notice.

```typical
package rust {
	path = "../src-rust"
	start = main()
}
```

The package body has package-specific object-literal rules. The supported
compiler-known target spellings are `typescript` and `rust`. These spellings
are written in the package header. They are not strings or general keywords.

## Optional Configuration

The target, `path`, and `start` are optional.

```typical
package typescript {
	path = "../src-typescript"
}
```

If the target is omitted, the compiler uses `typescript`. If `path` is omitted,
the compiler chooses an output directory. If `start` is omitted, the package is
a library.

`path` is a literal string. The target is a compiler-known spelling, so it is
written in the package header without quotes. `start` is an expression. A
parenthesized scope expression may contain multiple startup operations.

## Scope and Target Selection

Packages may be declared at the project root or in spaces at any nesting depth.
A package owns the declarations in its containing space and descendants. A
package definition is not valid directly in a class or function.

A package definition directly in a class or function produces a notice and has
no package-selection effect.

A descendant inside a package remains owned by that package. Code defined
outside packages can be reached by multiple packages and compiled independently
for each output.

A space with neither an explicit package nor package ownership produces no
output. This is valid: a space may describe a shape without requesting generated
code.

## Output Paths

`path` names the directory receiving generated source and associated build
metadata. Each language defines the layout beneath it and any subsequent build
steps. It does not name the final executable.

Relative paths resolve against the Typical project root. Absolute paths are accepted. Normalize `.` and `..` when identifying destinations; parent-directory destinations such as `../src-rust` are allowed. Source storage and the compiler's working directory do not change path resolution.

If two packages independently target the same directory, report a notice and
suppress one competing output. Which output is suppressed is unspecified.

Backend-specific package properties may be added as language contracts are
defined. Type-local layout declarations continue to describe the affected type.
