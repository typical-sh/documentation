# Tests

Typical has no special test declaration syntax. Tests are ordinary calls into compiler-known standard modules.

```typical
import Test
import Assert

Test.case("addition works", () => (
	Assert.equal(1 + 1, 2)
))
```

Tests can be grouped.

```typical
import Test
import Assert

Test.group("Math", () => (
	Test.case("adds", () => (
		Assert.equal(add(1, 2), 3)
	))
))
```

The `Test` module owns test discovery, grouping, filtering, lifecycle hooks, reporting, coverage, and runner behavior. The `Assert` module owns assertions.

The compiler recognizes calls such as `Test.case` and `Test.group` for test discovery, editor display, release stripping, and test entry-point behavior.

Package `start` expressions do not run for test entry points. Imported package
dependencies still initialize according to package dependency rules when
required by a test.
