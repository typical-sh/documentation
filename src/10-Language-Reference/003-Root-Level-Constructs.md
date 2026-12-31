# Root-Level Constructs

The project root is the language's only unnamed space. It accepts imports, `declare` forms, functions, values, types, a package, spaces, classes and singulars.

Values declared directly in the project root are immutable. A root declaration written with `is var` receives a notice and is treated as immutable across all source files. Named spaces, classes and singulars can own mutable fields. Functions can declare mutable locals. Use `globalThis.name` to access a root member explicitly.

The root may contain one package definition. A package may omit `start` when it describes a library.

## Imports

Canonical module imports have this shape:

```text
import ModuleName [as LocalName] [features Feature...] [version Semver]
```

The quoted Cargo-name escape hatch requires an alias:

```text
import "cargo-name" as LocalName [features Feature...] [version Semver]
```

Inherited wrapper policy has this shape and creates no binding:

```text
declare import ModuleName [features Feature...] [version Semver]
```

Imports and `declare import` forms precede all other semantic root members. Comments and anchors may precede or occur between them.

## Packages

The project root accepts a `package` object. See [[02-Target-Configuration]] for package scope, output paths, languages, and start expressions.

## Selections

```typical
Width is one of (16, 32)
Person is one of (User, Admin, null)
Permission is many of (read, write)
Message is one case of (text(value is string), closed())
Extended is Base or one of (extra)
Combined is Typical or Second or Third
```

Selection composition uses `or`; selection bodies do not support spread. `one of` and `many of` bodies contain no author-defined functions. The old `one value of` form is retired.
