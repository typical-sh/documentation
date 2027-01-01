## Import Tokens

`import` is reserved. `features` and `version` are contextual tokens within `import` and `declare import` forms.

`as` is contextual within import aliases and loop labels.

`abstract` is contextual after `constructor returns`, after a function signature's `returns`, and before an abstract function's return type. `space` and `static` are not language keywords.

## Reserved Token Candidates (via TypeScript)

`as`
`asserts`
`case`
`const`
`constructor`
`do`
`enum`
`extends`
`finally`
`function`
`from`
`for`
`implements`
`instanceof`
`intrinsic`
`let`
`module`
`new`
`of`
`package`
`private`
`protected`
`public`
`require`
`readonly`
`satisfies`
`static`
`symbol`
`try`
`typeof`
`undefined`
`while`
`with`

## Reserved Token Candidates (via Rust)

`dyn`
`extern`
`impl`
`match`
`mod`
`move`
`mut`
`pub`
`ref`
`self`
`struct`
`trait`
`unsafe`
`use`
`where`
`become (?)`
`box`
`final`
`macro`
`override`
`priv`
`unsized`
`virtual`
`union`

## Selection Tokens

`one of`, `many of`, and `one case of` are compound selection keywords. Compatible sources follow these keywords in selection declaration headers. The former `one value of` compound token is removed; no legacy-spelling metadata is retained.

`returns` introduces function result annotations, including async and generator results. `get` and `set` prefix property accessor statements. `value` is contextual inside a property setter.
