# Comments

Comments are free-form text for human readers. They begin with `//` as the first non-whitespace characters on a code line and continue to the end of the physical line. The text can follow immediately, as in `//comment`. A bare `//` is an empty comment.

```typical
// Explain why this value is fixed.
// > Temporary limit while the service is in preview.
retryLimit = 3
```

Comments occupy their own physical lines and cannot follow code on the same line. The compiler ignores the comment text.

Typical has no block-comment syntax. In particular, JavaScript-style `/* ... */` comments are not supported. Use `//` on each line instead.

```typical
// This explanation spans
// more than one line.
```

Comments are not anchors. Comments are informal notes for people and carry no program intent or instructions for language-model tooling. Use an anchor when text is intended to guide implementation or describe the meaning of nearby code.
