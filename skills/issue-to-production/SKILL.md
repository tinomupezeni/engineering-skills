---
name: issue-to-production
description: Runs the closed loop from defect discovery through root cause, regression proof, staging, production verification, and recurrence prevention.
---

# Issue to Verified Production

Follow:

`Discover -> Triage -> Root-cause audit -> Implement -> Regression proof -> Staging -> Promote -> Production verify -> Close -> Prevent`

Inspect source, runtime, history, and sibling patterns. Separate observer
failures from application failures. Never suppress release-critical failures.

Closure has four states: symptom mitigated, root cause fixed, prevention
implemented, and prevention verified. Every confirmed defect needs a guard with
a recorded status:

- **Built:** names the test, check, or constraint, and it has been seen to fail
  with the defect present;
- **Not built:** names an owner and a reason;
- **Not possible:** says why.

Only `Built` or `Not possible` may be closed as `Resolved`. Anything else,
including an owned workaround with an expiry, is `Workaround Applied`.

Before fixing, search the issue history of every related project, not only the
current one, for the symptom and the mechanism. Link the matches, or record what
was searched. Fix every copy of the pattern in the codebase in the same change.

Prefer guards that need no memory, in this order: make the defect impossible
(constraint, type, single source), fail automatically (CI, startup, deploy),
alert, and last, a written rule. If an existing guard failed, correct the
standard that recommended it in the same session.

When a failure class appears twice, stop fixing instances and build the guard. At three
occurrences, make it a CI or release gate. Record artifact identity, migration
result, regression proof, staging result, target-environment result, and
remaining prevention work.
