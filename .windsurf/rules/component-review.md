---
trigger: model_decision
description: Review React components for composition, prop, and re-render correctness problems. Use when asked to review a component, a hook, or a JSX tree before merge - "review this component", "why does this list flicker on reorder", "is this prop drilling", "should this be memoized". Returns a severity-ranked findings list with the fix per line.
---

# component-review - React component / composition review

Review components for the structural problems that cause stale UI, wasted
renders, and unmaintainable trees. One finding per line:
`file:line - SEVERITY: problem. Fix.` No praise, no restating the JSX.

## When this applies

- "Review this component / hook / this JSX"
- Pre-merge PR review of a component or feature
- Debugging: list flickers or loses input state on reorder, a `React.memo`
  child re-renders anyway, "why is this re-rendering", a parent re-render storm

## What to check - in priority order

**1. Keys and identity (highest - silent data corruption)**
- `key={index}` on a list that can reorder, insert, or delete → React reuses the
  wrong DOM/state, inputs show the previous row's value, animations jump. Use a
  stable id from the data. Index is only safe for append-only, never-reordered lists.
- `key` derived from array position math (`key={i + offset}`) - same bug.
- Missing `key` on a `.map()` → console warning *and* reconciliation by position.
- Resetting state on prop change via `useEffect` instead of `key={id}` on the
  component → an extra render with stale state visible first. Prefer the `key` reset.

**2. Re-render / memoization correctness**
- A `React.memo` child passed an inline `() => {}` or `{}`/`[]` literal → new
  reference every parent render, memo never hits. Wrap the handler in `useCallback`
  / the object in `useMemo`, or restructure so it isn't passed.
- `useCallback`/`useMemo` with a wrong or missing dependency array → stale closure
  (captures old props/state) or recompute-every-render (defeats the point).
- `useMemo`/`useCallback` on trivially cheap values with no memoized consumer →
  pure overhead. Memoization is only worth it across a `memo` boundary or for
  genuinely expensive compute. Flag premature memoization too.
- Context value object/array created inline in the provider (`value={{ user, setUser }}`)
  → new reference every render, every consumer re-renders. `useMemo` the value.

**3. Composition / prop flow**
- Prop drilling 3+ levels of a value only the leaf uses → lift to context,
  composition (`children`/slots), or colocate state. Don't reach for global state
  for one branch.
- A component taking 8+ props, or boolean-prop soup (`isPrimary isLarge isGhost`)
  → split it, or use composition / a variant prop. Note it; don't force a rewrite.
- Render props / clone-element gymnastics where `children` would do.
- Passing whole objects when the child needs one field → wider re-render surface
  and tighter coupling.

**4. Component bloat / boundaries**
- A component over ~200 lines doing fetch + transform + layout + handlers → extract
  the data logic to a hook, split the subtree. Name the seam, don't dictate the cut.
- Conditional logic that returns wildly different trees from one component → two
  components.
- Derived values recomputed inline in JSX on every render when they're expensive
  and stable - hoist or memo (see §2, don't over-apply).

## How to run it

1. Read the component(s) and the hooks/children in scope. Note which children are
   wrapped in `React.memo` - that's where reference stability actually matters.
2. Trace each prop: is its reference stable across renders, and does a memo
   boundary depend on it? Trace each `key` back to whether the list can reorder.
3. Recommend the standard tooling rather than eyeballing: `eslint-plugin-react`
   + `eslint-plugin-react-hooks` (exhaustive-deps, key warnings), React DevTools
   Profiler ("why did this render" / highlight-updates) to confirm a re-render
   claim before prescribing memo. Cite which finding each catches.
4. Emit findings Critical → High → Medium → Low, one line each:
   `path:line - SEVERITY: <problem>. <fix>.`
5. One-line verdict at the end.

## Don't

- Don't prescribe `useCallback`/`useMemo`/`React.memo` by reflex - they cost
  memory and complexity and do nothing without a memo boundary. Confirm the wasted
  render in the Profiler first, or say "measure before memoizing".
- Don't call `key={index}` a bug on a static, append-only list - it's fine there.
- Don't demand context for two-level prop passing; drilling is fine when shallow.
- Don't flag component length alone - flag mixed responsibilities.
- Don't rewrite a working component to chase a cosmetic structure preference.

---

*`component-review` is 1 of **84 tested Claude Code skills** from Bradical Software — each a method like this, many with a tested helper script. Get the full set (every domain, free updates) in the bundle: **https://bradicalsoftware.com**.*
