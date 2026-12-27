---
name: contract-integrity
description: Detects and prevents drift between backend routes, schemas, serializers, clients, fixtures, migrations, and test harnesses.
---

# Contract Integrity

Verify both directions:

1. Every backend route and response schema is consumed by the intended clients.
2. Every client call resolves to a real route with the expected method, URL,
   headers, payload, and response shape.

Compare OpenAPI or equivalent schemas, serializers, frontend/mobile types,
fixtures, migrations, and worker/event payloads. Add a regression or contract
test that fails before the fix. A status-code-only test is insufficient when
content, persistence, identity, or reachability matters.

Maintain a versioned baseline of accepted pre-existing failures. New failures
must fail CI. Do not delete tests, weaken assertions, or replace real
integration behavior with broad mocks merely to make the suite pass.

Apply the same bidirectional check to any boundary with two independently
maintained implementations, not only HTTP client/server: a frontend and
backend validation pair for the same field, a write path and a read path for
the same record, or a proxy that reshapes a payload in transit. Exercise both
sides against the same fixture and assert they agree.

Treat an error response coerced into a success-shaped empty state — `[]`,
`undefined`, or a generic message swallowing the real error detail — as a
contract violation. Add a negative-path test per consumer asserting the error
renders as a visibly distinct state.

A check counts only after it has been seen to fail: break the subject, run the
check, confirm it goes red, then restore the subject. Passing is the default
result of a check that looks at nothing, so also require that:

- the number of files, routes, or cases covered is asserted to be non-zero;
- a test collection or import error fails the build;
- a CI job exists and ran for every service the change touches;
- CI installs the same locked versions that ship;
- in a stacked series, each part passes alone.

After resolving a merge conflict, review the result against both parents, not
only the conflicted lines, and confirm that every edit was staged.
