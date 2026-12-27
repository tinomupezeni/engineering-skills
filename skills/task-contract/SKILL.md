---
name: task-contract
description: Turns an ambiguous engineering request into a bounded, testable task contract for humans or coding agents.
---

# Task Contract

Write a compact contract before implementation:

1. Objective and observed problem.
2. Environment and affected components.
3. In scope and out of scope paths.
4. Dependencies and task order.
5. Functional and non-functional acceptance criteria.
6. Security, performance, documentation, and rollback constraints.
7. Exact validation commands and required evidence.
8. Definition of Done and target environment.

Use observable Given/When/Then criteria. Name the strongest proof required:
unit, integration/contract, migration rehearsal, staging smoke test,
real-device test, or external-provider verification. Each validation command must
be able to fail and must report how much it covered.

Split work when it changes independently deployable database, API, client,
worker, external integration, or deployment contracts. Do not hide a
cross-boundary initiative inside a vague single task.

When a task introduces a primitive meant to replace an existing one (a
role/capability model, a clock helper, a state machine, a UI action), the
contract must require either migrating every existing call site in the same
task or adding a CI-enforced ban on the superseded pattern with a dated
exception list — "introduce the new thing" is not complete until the old one
is gone or explicitly fenced. Acceptance criteria for any bounded/defaulted
value must include the boundary case itself (zero, empty, min/max), not just
the typical case, and a function with more than one distinct failure mode
must return a tagged result rather than overload a single sentinel.
