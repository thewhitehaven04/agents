# Code style: React

Extends [code-style.md](code-style.md).
React with TypeScript; repository rules override this document.

## Components

- Components are declared as `const Foo = () => {}` and exported by name; no default exports. `must` - a named export survives renames and reads clearly in stack traces.
- One exported component per file. `must` - one file, one reason to change.
- A non-exported, module-level subcomponent is allowed for readability or to lower state to a smaller subtree. `prefer` - private splitting keeps the change local.

## Props

- Props are typed with `type` or `interface`; pick one per file and stay consistent. `prefer` - consistency inside a file beats a global winner.

## Hooks

- A custom hook is extracted when the logic is reused, or when a component's logic (state, effects, derived work) passes roughly forty lines or readability demands it. `prefer` - a hook names a concept; do not extract boilerplate.

## Effects

- `useEffect` only synchronizes with an external system. `must` - an effect that derives state repeats work the render already does.
- Derived values are computed during render. `must` - render is the single source of the view.
- Data is fetched through the repository's data layer, not ad hoc inside an effect. `must` - one place owns caching, retries and cancellation.

## State

- Local state first; lift only when two consumers need it; context for cross-cutting concerns; an external store only where the repository already has one. `prefer` - the narrowest owner keeps changes cheap.

## Performance

- `React.memo`, `useMemo` and `useCallback` are used only with a measured need or a required stable identity. `prefer` - unmeasured memoization adds cost and noise.

## Rendering

- Guard clauses and early returns come first. `must` - a flat body reads top to bottom.
- `&&` renders optional content; a ternary covers one binary choice with short, side-effect-free arms; chained ternaries are never used. `must` - the branching rules apply to JSX unchanged.
- List keys are stable identifiers; an array index is allowed only for a static list that never reorders, filters or grows. `must` - an unstable key rebuilds state in the wrong row.
- Compose with `children` and slots; avoid boolean props that swap entire subtrees. `prefer` - composition keeps one component to one shape.

## Accessibility

- Prefer design-system components that are accessible by default, and fix obvious gaps. `prefer` - the design system carries the baseline; do not rebuild it per screen.

## Tests

- Tests go through roles and visible text, interactions through `userEvent`, network through MSW. `prefer` - the test sees what the user sees.
- No shallow rendering and no markup snapshots. `must` - both pin implementation and break on refactors.

## Styling

- Design-system components and tokens come first; anything else follows the repository. `prefer` - shared primitives keep the visual language consistent.

## Deferrals

- Error boundaries, controlled versus uncontrolled inputs, and remaining repository-specific conventions follow the repository's rules. `prefer` - these are project decisions, not global ones.
