# Foreign Function Bodies

A foreign function body lets you declare a function in Typical and write its entire implementation in another language. The first supported language is TypeScript.

```typical
isNegative(arg is i8) returns boolean is typescript (
	return arg < 0;
)
```

Typical callers use `isNegative` like any other function. Typical checks calls against the declared signature. A foreign function must declare its return type explicitly because Typical cannot infer it from the body.

## Reading the body

Write `returns` and the Typical return type first, then `is` and the language name. The name `typescript` has special meaning in this position and remains available as an ordinary identifier elsewhere.

The opening parenthesis follows the language name on the same line. Under the proposed closing rule, the first line containing only `)` and optional spaces or tabs ends the body. Indentation is unrestricted. Typical captures the intervening text verbatim, so this rule also applies inside multiline strings and comments. Keep the closing parenthesis of a multiline TypeScript call on a line with another token, such as `);`.

## Package selection

Each package that reaches the function must match its body language. A shared function with a TypeScript body can compile into a TypeScript package. If a Rust package also reaches it, that package reports a missing Rust implementation.

The package syntax puts the language name in the package header, as in `package typescript { ... }`. TypeScript becomes the default output language. To produce JavaScript, transpile the generated TypeScript package.

## Using Typical values from TypeScript

The body sees the function parameters by name and works directly with the TypeScript representation of Typical data. Typical spaces appear as TypeScript namespaces. Use the generated names when referring to declarations in another space.

| Typical operation | Inside a TypeScript body |
| --- | --- |
| Construct an animal | Call `Animal()`. |
| Test membership | Call `is_Animal(value)`. JavaScript’s `instanceof` cannot establish Typical membership. |
| Call `animal.eat().sleep()` | Call `Animal_sleep(Animal_eat(animal))`. Each flattened function takes the receiver first. |
| Use a named `one of` value | Refer to the generated constant, such as `ReplyCode.accepted`. |
| Combine `many of` flags | Use the generated flag operation, such as `Permission_addFlag(flags, Permission.read)`. |
| Construct a `one case of` value | Call the generated case constructor, such as `Message.text(value)`. It supplies the tag. |

## What Typical cannot check

Foreign bodies are **unsafe**. Typical skips static analysis of the body. TypeScript operators follow TypeScript rules, so Typical operator overloads do not apply. Calls written inside the body add no edges to Typical’s reachability graph. A helper referenced only there may be absent from the generated package.

The implementation must return a value with the representation and invariants required by the declared Typical type. For example, a TypeScript `number` returned as `i8` must be an integer from −128 through 127. TypeScript’s `number` type alone cannot enforce that guarantee.
