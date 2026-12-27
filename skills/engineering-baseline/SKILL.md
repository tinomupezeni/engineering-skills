---
name: engineering-baseline
description: Default engineering control for agent work. Classifies the task, selects specialist skills, bounds scope, and requires evidence before completion.
---

# Engineering Baseline

Use this skill for every engineering task unless a project explicitly replaces
it with a stricter local standard.

## Before changing files

Classify the work as one or more of: task definition, bug, API contract,
database/data, deployment, configuration, security, observability,
distributed consistency, mobile/device, or AI behavior. Activate the matching
specialist skill from this repository.

State the project, environment, affected components, in-scope paths,
out-of-scope paths, acceptance criteria, validation commands, and required
target environment. If the task crosses database, backend, frontend, worker,
external integration, or deployment boundaries, split it into dependent work
units or document the dependency graph.

## Completion contract

Do not claim completion from compilation, a local unit test, or an agent
summary alone. The evidence must match the failure mode:

- code logic: focused regression test;
- API/client change: bidirectional contract proof;
- migration/data change: isolated rehearsal and target-data preflight;
- deployment: exact artifact identity, migration result, readiness, and smoke journey;
- external integration: real provider or faithful contract proof;
- UI/mobile: real user journey or device proof;
- security: negative authorization and boundary tests.

If a required proof cannot run, report the work as unverified and name the
blocker. Never convert missing evidence into a success-shaped fallback.

A component is not done because it exists and compiles — a button, script, or
config flag with no live caller is the same failure as declared-but-unrun
tooling. Before claiming completion, trace the one path a real user or a real
deploy would exercise and confirm it actually reaches the new code; a UI
element with no attached handler or a route it points to, and a script that
claims an effect it never performs, are defects, not placeholders.

## Before saying "done"

After changing files, end the completion message with a line reading "Done check"
and these six numbered answers, one short line each. A blank answer means the
work is unverified; say so.

1. What command or action proves it, and how many files, tests, or rows did it
   cover? A check that covered nothing also passes.
2. Did that check fail when the change was broken or absent?
3. What real user action was performed end to end?
4. Where else does this pattern exist, and what was searched?
5. What is running now (commit or digest), and is every change committed?
6. What was not verified?

## Routing

Use `pr-review` for any pull request review or merge, `dev-log` whenever a
defect, review, or decision must be recorded,
`task-contract` for underspecified work, `agent-delegation` for handoffs,
`issue-to-production` for defects, `contract-integrity` for producer/consumer
changes, `deployment-truth` for releases, `database-change-safety` for schema
or data changes, `configuration-parity` for environment values,
`distributed-consistency` for replicated state, `observability-correctness`
for runtime visibility, `security-boundaries` for identity or trust, and
`ai-behavioral-correctness` for LLM or agent systems.
