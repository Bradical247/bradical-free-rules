---
trigger: model_decision
description: Review a REST or GraphQL API design for versioning, pagination, status codes, idempotency, error envelopes, and breaking changes. Use when asked to review an API surface, an OpenAPI/GraphQL schema, a new endpoint, or a diff before clients integrate - "review this API", "is this endpoint safe to ship", "did I break the contract", "is this RESTful". Returns a severity-ranked findings list with the fix per line.
---

# api-design-review - REST / GraphQL contract review

Review the API surface for the problems that break clients, corrupt data on
retry, and trap you in a contract you can't change. One finding per line:
`method path / type.field - SEVERITY: problem. Fix.` No praise, no restating the
endpoint.

## When this applies

- "Review this API / endpoint / OpenAPI spec / GraphQL schema"
- A PR that adds or changes a public endpoint, request/response shape, or enum
- "Did I break the contract" - diffing a new spec against the deployed one
- "Is this RESTful / idiomatic" pre-integration gut-check

## What to check - in priority order

**1. Breaking changes (highest - these page client teams)**
Compare against the currently-deployed contract. Breaking unless proven additive:
- Removing/renaming a field, endpoint, or enum value; tightening a type (`string`→`int`); making an optional request field required.
- Changing a default that alters response shape or pagination size.
- Changing status codes a client branches on, or error codes/`type` URIs.
- Adding a new enum value the client must handle is breaking *for responses* (clients don't expect it) but safe for requests - flag the direction.
- New required scopes/permissions on an existing endpoint.
- Fix: version it (`/v2`, media-type, or schema version), or make it additive and deprecate the old shape with a sunset header + date.

**2. Idempotency & mutation safety**
- `POST` that creates/charges with no `Idempotency-Key` support → a client retry or proxy replay double-creates/double-charges. Require the key, dedupe server-side, return the original result on replay.
- `PUT`/`DELETE` not actually idempotent (second `DELETE` 500s instead of 404/204; `PUT` appends instead of replacing).
- `GET` with side effects → never. Make it a `POST`.
- Mutating verb that isn't safe to retry and says nothing about it → document retry-safety per endpoint.

**3. Pagination correctness**
- Offset/`page` pagination over data that's being inserted/deleted → rows skip and duplicate across pages as the offset shifts. Use keyset/cursor pagination (`?after=<opaque-cursor>`) ordered by a stable, unique, immutable key.
- Cursor that encodes a mutable sort key (e.g. `updated_at` with no tiebreaker) → same skip/dupe bug. Tiebreak with the primary key.
- No upper bound on `limit` / `page_size` → one client can pull the table and OOM you. Cap it; document the cap.
- No defined ordering → pagination is undefined behavior. Specify the sort.
- Returning a raw total count on a large table every page → expensive `COUNT(*)`; make it optional or estimated.

**4. Status codes & error envelope**
- `200 OK` wrapping `{"error": ...}` → clients can't trust HTTP status; use the real code (4xx client, 5xx server).
- `200` for an async accept (should be `202`), `200` for a create (should be `201` + `Location`), `400` for "not found" (should be `404`), `403` vs `401` confusion (401 = unauthenticated, 403 = authenticated-but-forbidden).
- `500` for validation/business errors that are the client's fault → should be `4xx`; don't page yourself for user typos.
- Inconsistent error shape across endpoints. Pick one envelope and keep it. RFC 9457 `application/problem+json` (`type`, `title`, `status`, `detail`, `instance`) is a good default; include a stable machine-readable code clients can switch on, not just a human string.
- Leaking stack traces / SQL / internal hostnames in error bodies.

**5. Consistency & contract hygiene**
- Mixed naming (`camelCase` and `snake_case` in one payload); inconsistent date formats - standardize on RFC 3339 UTC.
- Money as float → use minor units (integer cents) or a decimal string; never IEEE-754.
- No content negotiation / unversioned media type where it'll matter.
- Unbounded collection responses (no pagination at all) on a growing resource.
- PII or secrets in URLs/query strings (they hit logs and `Referer`); put them in the body/headers.

**6. GraphQL-specific**
- No query depth/complexity limit → a nested query is a DoS. Add depth + cost limits and a timeout.
- Unbounded list fields with no pagination args → same. Use connections/cursors.
- Lists that resolve per-item without batching → N+1 at the resolver layer. Use a dataloader/batch.
- Mutations returning bare scalars instead of a payload type → no room to add fields later without breaking. Return a payload object.
- One global error array masking partial failures clients must detect.

## How to run it

1. Read the spec/schema (OpenAPI, GraphQL SDL, route definitions) and, for
   breaking-change detection, the previously-deployed version - ask for it or
   diff the git history; don't guess what shipped.
2. If tooling is available, recommend the standard checkers rather than
   reimplementing: `oasdiff` / `openapi-diff` (breaking changes), `spectral lint`
   (style/consistency), `graphql-inspector diff` and a depth/cost limiter for
   GraphQL. Cite which finding each would have caught.
3. Emit findings Critical → High → Medium → Low, one line each:
   `METHOD /path or Type.field - SEVERITY: <problem>. <fix>.`
4. End with a one-line verdict: ship / additive-only / needs a version bump.

## Don't

- Don't bikeshed REST purity (PATCH vs PUT semantics) when the real issue is a
  breaking change or a double-charge.
- Don't invent field names or paths - cite what's in the spec or omit it.
- Don't demand `/v2` for a genuinely additive change; deprecate-and-add beats a
  version bump no one migrates off.
- Don't flag a missing field as breaking without checking it was actually in the
  deployed contract first.

---

*`api-design-review` is 1 of **84 tested Claude Code skills** from Bradical Software — each a method like this, many with a tested helper script. Get the full set (every domain, free updates) in the bundle: **https://bradicalsoftware.com**.*
