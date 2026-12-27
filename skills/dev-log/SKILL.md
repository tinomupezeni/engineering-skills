---
name: dev-log
description: Writes bug entries, engineering reports, and project memory that a later engineer or agent can find, trust, and act on. Use after finding or fixing any defect or misconfiguration, finishing a review, audit, refactor, or decision, or when asked to log work.
---

# Development Log

A log entry earns its place if it helps someone find the same problem faster, or
stops it from happening again. Writing the entry is not the fix, and a lesson in
prose prevents nothing.

## Find the log's own rules first

Use the log repository, template, folders, and file naming that the user's or
project's instructions name. Read the current template every session, because it
changes. If no log exists, ask before creating one.

## Which record

| What happened | Record |
|---|---|
| A defect, misconfiguration, or drift, fixed or not | one bug entry each |
| A finished review, audit, refactor, or decision | one report |
| The architecture, a standing decision, or the current state changed | project memory |

Cross-reference; do not repeat. A review with three bugs is three entries and one
report that links them. A suspicion that was disproved is not a bug entry.

## Before writing

Search the **whole** log, across every project, by symptom, by mechanism, and by
component. Open the matches. Then:

- the same defect: update that entry and mark it as a recurrence;
- the same mechanism elsewhere: link it, and say why its guard did not prevent
  this one;
- nothing: record the terms searched, so the claim can be checked.

A second occurrence means a guard is due now, not another entry.

## A bug entry

- **Title:** the symptom as someone would search for it, not the fix.
- **Summary:** who was affected, what they saw, and since when. Plain words.
- **Symptoms:** the exact error text or the wrong value next to the right one.
- **Root cause:** the mechanism, with file and line, and the commit or decision that
  introduced it. "Missing check" is a symptom; say why it was missing, for example
  that the rule lived in one of two write paths. Mark a cause that was not
  confirmed as a hypothesis.
- **Why nothing caught it:** the test, review, or alert that should have.
- **Guard:** what now fails if it returns, where it lives, and the output from when
  it was seen to fail. If it is not built, give the owner and the reason.
- **Same pattern elsewhere:** what was searched and what was found.
- **Remaining work:** specific items with owners, or "None".

Status follows the evidence. Fixed in code but not deployed, or without a guard, is
not resolved: say exactly how far it got.

## A report

Record what cannot be recovered from the diff: why it was done, what was
considered and rejected, what was found, what was proved and how, and what was
**not** checked. For a review, include the head commit, coverage, each finding with
its outcome, and decisions still waiting on someone.

## Writing it

- Write each entry when the facts are fresh, not in a batch from memory.
- Take commits, counts, paths, and dates from command output, never from memory.
- Separate what was observed from what was concluded.
- Keep it short. Delete template sections that have nothing to say, unless the
  template requires them. Never leave placeholder text or unticked example boxes.
- **No secrets, tokens, personal data, or working exploit details.** Name where a
  secret was exposed, never its value. Treat every log as if it may become public.

## Before finishing

1. Every path, commit, and link exists; check them with a command.
2. Every claim of "fixed", "verified", or "deployed" has its evidence in the entry.
3. The log's own checker passes. Do not bypass it; fix the entry.
4. Older entries and project memory that this makes wrong are corrected.
5. Commit only your own files, by name, and push if the log's rules say to.
