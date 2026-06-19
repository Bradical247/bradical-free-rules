---
trigger: model_decision
description: Diagnose why a SQL query is slow and fix it. Use when handed a slow query, an EXPLAIN / EXPLAIN ANALYZE plan, or asked "why is this query slow", "why isn't my index being used", "this was fast yesterday". Reads the plan, names the specific anti-pattern, and gives the rewrite - not "add an index" hand-waving.
---

# query-optimization - make the slow query fast

Find the line in the plan that costs the time, name the anti-pattern, give the
rewrite. One finding per problem: `problem → why it's slow → fix`. No restating
the query, no "consider adding an index" without saying which one.

## When this applies

- "Why is this query slow / why does it time out"
- A pasted `EXPLAIN` / `EXPLAIN ANALYZE` / `EXPLAIN (ANALYZE, BUFFERS)` plan
- "It was fast yesterday and now it isn't" (stats, data growth, plan flip)
- "My index exists but the query still does a seq scan"

## Read the plan first - then look for these, in priority order

**0. Read the plan bottom-up, find the dominant node.**
- In `EXPLAIN ANALYZE`, compare **estimated rows vs actual rows**. A 1000× gap
  means stale statistics - the planner is choosing badly because it's blind.
  `ANALYZE <table>` before anything else.
- Find the node with the highest *actual time* × *loops*. Optimize that. Don't
  tune a node that's 2% of the runtime.
- Seq scan is not automatically bad (small table, or you're reading most rows).
  A seq scan on a large table returning few rows **is** the bug.

**1. The index exists but can't be used (the #1 real cause).**
- **Function-wrapped column:** `WHERE lower(email) = $1`, `WHERE date(created_at) = $1`,
  `WHERE col + 0 = $1` - the index on the bare column is dead. Fix: store/compare
  the normalized form, or build an **expression index** (`CREATE INDEX ON t (lower(email))`).
- **Implicit cast / type mismatch:** `WHERE varchar_col = 123` or a bigint column
  compared to a string. The planner casts the *column*, not the literal, and the
  index is skipped. Fix: match the literal's type to the column.
- **Leading wildcard:** `LIKE '%foo'` can't use a b-tree. Fix: trigram index, or
  reverse the column, or full-text search.
- **`OR` across columns:** `WHERE a = 1 OR b = 2` often can't use either index.
  Rewrite as `UNION` / `UNION ALL` of two indexable queries.
- **`!=` / `NOT IN` / `IS NOT NULL`:** low selectivity, rarely indexable. Question
  whether the query needs them.

**2. The index is missing.**
- No index on the `WHERE` / `JOIN` / `ORDER BY` column doing the work.
- For composite indexes, **column order matters**: equality columns first, then
  the range/sort column. `WHERE a = ? AND b > ?` wants `(a, b)`, not `(b, a)`.
- A covering index (`INCLUDE` the selected columns) turns an Index Scan +
  heap fetch into an Index-Only Scan. Worth it for hot read paths.

**3. N+1 - the query is fine, it's run 1000 times.**
- One query per row of a previous result. The fix is a `JOIN` or a single
  `WHERE id = ANY($1)`, not a faster single query. This is the most common
  "slow page" cause and EXPLAIN of the single query won't show it - look at the
  app's query log / count.

**4. Reading more than you need.**
- `SELECT *` over a wide / TOAST-ed / blob-bearing table: drags columns you
  never use across the wire and defeats index-only scans. Select the columns.
- No `LIMIT` on a query feeding a paginated UI.
- `OFFSET 100000` deep pagination re-scans every skipped row. Use keyset
  pagination (`WHERE id > $last ORDER BY id LIMIT n`).
- Aggregating / sorting the whole table to return the top 10.

**5. Join problems.**
- Nested Loop with a large outer side and no inner index → quadratic. Wants a
  hash join or an index on the inner join key.
- Join on mismatched types (see implicit cast above) forces a bad join.
- Missing join predicate → accidental cross join (row count explodes).

## How to deliver it

1. State the dominant cost node and its actual time.
2. Name the anti-pattern (one of the above), not a symptom.
3. Give the exact fix: the `CREATE INDEX` statement, or the rewritten query.
4. If it's stats, say so - `ANALYZE` is free and fixes plan flips.
5. Note the trade-off if the fix has one (an index slows writes - see
   `schema-index-review`).

## Don't

- Don't say "add an index" without naming the columns and their order.
- Don't add an index to fix a function-wrapped predicate - fix the predicate or
  index the expression; a plain index won't be used.
- Don't tune a node that's a rounding error in the total runtime.
- Don't trust estimated rows alone; on `ANALYZE` plans the actuals are truth.
- Don't recommend `OPTION (RECOMPILE)` / query hints to paper over stale stats.
- Don't assume one engine - `EXPLAIN` output and index features differ across
  Postgres / MySQL / SQL Server. Detect the dialect from the plan format.

---

*`query-optimization` is 1 of **84 tested Claude Code skills** from Bradical Software — each a method like this, many with a tested helper script. Get the full set (every domain, free updates) in the bundle: **https://bradicalsoftware.com**.*
