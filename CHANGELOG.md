# Changelog

All notable changes to this project are documented here.

## [Unreleased]

- Improve public documentation, examples, contribution guidance, and issue
  intake.
- Sync skills against the 2026-11-23 canonical guide update (cross-sector
  dev-log audit): `database-change-safety` and `distributed-consistency` gain
  check-then-act/lock-ownership and seed-reconciliation guardrails;
  `security-boundaries` gains a singular-authorization-predicate rule;
  `agent-delegation` gains a prompt-injection-targeting-the-agent rule;
  `deployment-truth` gains stateful-service-migration, stale-proxy-upstream,
  and stale-frontend-asset checks; `contract-integrity` broadens bidirectional
  checks to internal boundaries and adds an error-shape-honesty rule;
  `configuration-parity` gains a build-time-inlining verification rule;
  `task-contract` and `engineering-baseline` gain a generalized
  declared-but-not-wired ("Potemkin component") completion check and
  boundary-value/sentinel-exhaustiveness acceptance criteria.
- Add two new skills sourced from guides previously unmapped to any skill:
  `accessibility-usability` (design-token contrast/distinctness, error-state
  honesty, WCAG-level interaction rules) and `mobile-parity` (web/mobile
  contract drift, and verifying parity tooling itself rather than trusting
  its "no gaps found" result).

## [0.1.0] - 2026-10-17

- Publish the initial portable engineering skills pack.
- Add baseline routing, specialist skills, bundles, validation, and source
  freshness checks.
