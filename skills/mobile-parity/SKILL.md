---
name: mobile-parity
description: Verifies web/mobile feature and contract parity, and audits the parity tooling itself rather than trusting its "no gaps found" result.
---

# Mobile Parity

Treat cross-client contract drift (mobile vs. backend, or mobile vs. an
existing web implementation of the same feature) as a first-class failure
mode, not an edge case: field names, endpoint paths, and types hand-typed
independently on each side drift apart silently. Generate client types from
the same schema the backend publishes (OpenAPI-derived types, a shared
schema package) rather than hand-typing a parallel model; where that is not
possible, add a contract test that exercises both sides against the same
fixture.

A parity map, screen map, or audit script is itself a component that can be
declared-but-not-wired: a hand-maintained YAML/JSON list of "screens that
should exist" drifts from the real router the moment either side changes, and
a directory-walking parity script that only inspects top-level feature
folders silently misses a screen nested one level deeper, reporting a false
"no gap found." Derive the "what should exist" list from the web app's actual
route table at run time, not a hand-maintained file, and test any
directory/route-walking logic against a fixture with a feature nested more
than one level deep. Treat a parity report's "0 gaps" result as a claim
requiring a sanity check (a known-planted gap in a test fixture) the first
time it is relied on for a release decision, not a reason to trust it by
default — the same discipline required of any declared-but-unexercised
tooling.

Audit placeholder UI the same way: a button or action wired to the nearest
existing real action (e.g. a settings icon wired straight to logout) instead
of its intended destination is a contract violation at the UI layer, not a
cosmetic gap, and should fail review the same way a dead/unwired handler
does.
