# Pehla

A small first programming language, written in one HTML file, whose error messages teach instead of scolding.

## Why

Most beginners do not quit because the ideas are hard. They quit because the tool says `Unexpected token` and stops. A first language should answer three questions at every failure: what went wrong, where, and what to try instead. Pehla is built around that idea. Every error carries a line, a column, a caret under the exact character, a plain sentence about what happened, and a hint that names the fix.

```
let total = 0
say totl + 1
```

```
Line 2, column 5: There is no name 'totl'
What to try: Pehla does not know this name yet. Make it first with let, for example: let totl = 0

  2 | say totl + 1
    |     ^
```

## The language

- `let x = 5` makes a name, `x = 6` changes it
- `say` prints
- `if` / `else`, `while`
- `fn add(a, b) { give a + b }` defines a function, `give` returns
- numbers, text in double quotes, `true` / `false`
- `+ - * / %`, `< <= > >= == !=`, `and or not`
- `#` starts a comment, blocks use `{ }`

It is deliberately small. There are no lists, no objects, no imports. The point is the first week of programming: names, values, decisions, repetition, functions, and the experience of a machine doing exactly what you said rather than what you meant.

## How it is built

Three parts, each readable on its own:

1. **Lexer** — walks the source character by character, tracks line and column for every token, and raises its own errors for unknown characters, unclosed text and malformed numbers.
2. **Recursive-descent parser** — one function per precedence level, from `or` down to a call. Every parse error says what was expected and what was found, and points at the token that broke it.
3. **Tree-walking interpreter** — evaluates the parsed program with a global scope, function calls with parameter save and restore, `give` as an unwinding return, a step counter that stops runaway loops, and a call-depth limit for recursion.

No dependencies, no build step, no network. The whole language is one file that runs in a browser tab.

## Run it

Open `index.html`, type a program, press Ctrl+Enter.

## Screenshot

`shot.png` shows the teaching error in the output pane.

## Licence

MIT.
