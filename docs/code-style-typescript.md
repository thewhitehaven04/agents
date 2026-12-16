# Code style: TypeScript

Extends [code-style.md](code-style.md). Plain TypeScript only; React conventions live in
[code-style-react.md](code-style-react.md).

## Type safety

- No `any` in shipped code; narrow from `unknown` at boundaries. `must` - `any` disables the checker exactly where the data is untrusted.
- An escape hatch requires the user's explicit approval. `must` - a cast is a promise the compiler cannot verify.

## Value sets

- Fixed sets are string unions and `as const` objects; no `ts enum`. `must` - unions and const objects erase cleanly and need no runtime lookup.

## Absence

- Absent values are `undefined`; `null` is normalized at the boundary. `must` - one absent value keeps optional chaining and defaults predictable.

## Module boundaries

- A barrel `index.ts` exists only at a feature edge as its public API; no barrels inside feature internals or across the application. `must` - barrels that reach inward create cycles and hide the real dependency graph.

## Deferrals

- Formatting goes to the configured formatter; React, component and styling conventions go to the repository's docs. `prefer` - these topics are repository-specific and owned elsewhere.
