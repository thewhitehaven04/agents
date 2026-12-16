# Code style

Default coding style for every opencode session and every language. Repository rules override
this document; a material conflict is reported rather than silently resolved. A rule marked
`must` is never violated. A rule marked `prefer` is violated only with a stated reason.

## Formatting

- Formatters own formatting: Prettier, `ruff format`, `gofmt` and equivalents. `must` - this document covers only what a formatter cannot express.

## Code density

- Consecutive statements about the same subject carry no blank line between them; a change of subject gets one blank line. `prefer` - density mirrors how the reader groups the code.
- A line that reads one object and writes another belongs to the group of the written object. `prefer` - the write is the effect the reader tracks.
- The subject rule extends to control flow: a `return`, `throw` or comment that continues the current subject stays in its group; a new subject starts a new group. `prefer` - grouping by meaning beats grouping by syntax.

## Naming

- Names come from the business domain and are descriptive. `must` - the domain names the thing, not the plumbing.
- Generic names such as `data`, `info`, `manager`, `util` are used only where the thing is genuinely generic. `must` - a name that fits anything describes nothing.
- Generic helpers get concise names, never cryptic abbreviations. `must` - short reads better than deciphered.

## Constants

- Literals beyond the trivial ones (`0`, `1`, empty string, `false`) become named constants once used three or more times. `must` - a repeated literal hides its meaning and drifts when one copy changes.
- A single-use literal with non-obvious meaning may still be named. `prefer` - a name explains a value the literal cannot.

## Functions and modules

- Functions stay small, but extraction happens only for genuinely reusable, non-domain-specific helpers. `must` - premature extraction scatters logic that belongs together.
- One-off domain helpers stay local to their feature instead of spreading across the repository. `must` - a local helper is deleted with its feature.
- Before hand-rolling a generic helper, check existing library and repository utilities. `must` - a second implementation is a second set of bugs.

## Types

- Types are explicit at boundaries and exports, and inferred inside. `must` - signatures are contracts; locals need no ceremony.

## Branching

- No nested or chained ternaries, in either arm. `must` - a chain hides multiple decisions in one expression.
- One discriminator, two outcomes: ternary with short, side-effect-free arms. `must` - the binary case reads best inline.
- One discriminator, three outcomes: `if` / `else if` / `else`. `must` - a ternary cannot carry three outcomes without chaining.
- One discriminator, four or more outcomes: `switch`. `must` - a single dispatch point beats a growing ladder.
- Two or more discriminators, up to three branches: flat `if` / `else` chain. `must` - extraction costs more than the short ladder.
- Two or more discriminators, four or more branches: a decision function that takes the inputs and returns a key, then a `switch` on that key in the caller. `must` - names the conditions and keeps dispatch in one place.
- One dominant discriminator plus one extra guard: `switch` on the discriminator with the guard inside the affected case. `must` - keeps a single dispatch point instead of splitting the condition.

## Errors

- Throw for bugs and broken invariants; return a result value where failure is an expected outcome the caller must handle. `must` - exceptions separate programmer mistakes from handled outcomes.

## Async

- Use `async`/`await` for flow, `Promise.all` for independent work, and await every promise or mark it fire-and-forget explicitly. `must` - a floating promise loses errors silently.

## State

- Local mutation is allowed; inputs and shared state are never mutated. `must` - mutation behind a function boundary is a hidden side effect.

## Comments

- Two permitted uses only: docstrings on public APIs where behaviour is non-obvious, and rationale for non-obvious implementation decisions. `must` - code says what, comments say why.
- Comments never restate the code. `must` - a comment that repeats the line is noise that drifts.

## Dependencies

- Prefer what already exists in the repository or its dependencies. `must` - every dependency is a lifetime cost.
- If missing functionality is small and generic, implement it locally with tests. `must` - a helper is cheaper than a new package.
- Introducing a new dependency is the user's decision, not the agent's. `must` - supply chain and licensing are the user's risk.

## Tests

- Tests verify public behaviour, not implementation details. `must` - implementation tests break on every refactor.
- Scenarios derive from requirements, not from input arguments. `must` - requirements are the source of truth.
- Happy paths and positive cases are kept to a minimum because they are cheap to verify manually. `must` - automate what is expensive to check by hand.
- No "if prop X, renders Y" tests; coverage is not a target. `must` - a test that passes without asserting behaviour is a fake test.

## Layout and boundaries

- Feature-first colocation of components, hooks, types and tests, unless the repository forbids it. `must` - everything about one feature lives in one directory.
- One `index.ts` per feature directory as its public API; no barrels inside feature internals and none application-wide. `must` - a single entry point hides internals and keeps imports honest.

## Change discipline

- Strict task scope: change only what the task needs, and report unrelated problems instead of fixing them in the same change. `must` - mixed changes are hard to review and revert.
- Done means typecheck, lint, tests and formatting pass; the closing checklist is build, lint/format, test. `must` - a change is finished only when the toolchain agrees.

## Deferrals

- Logging, and the language of comments, commits and documents, follow the repository's rules; there is no global rule. `prefer` - each repository has its own voice and log conventions.
