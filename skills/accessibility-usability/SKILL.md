---
name: accessibility-usability
description: Reviews UI usability, error-state honesty, and WCAG-level accessibility, catching design-token and interaction regressions static review misses.
---

# Accessibility and Usability

A design-token or palette change is not verified by the build succeeding —
every token still resolves to *a* color even when two previously distinct
semantic roles (success vs. warning, adjacent category accents) become
visually indistinguishable, or a foreground/background pair drops below a
readable contrast ratio. Any PR changing existing token color values must run
an automated check that computes WCAG contrast ratio for every documented
foreground/background pairing (4.5:1 normal text, 3:1 large text/UI
components) and a perceptual-distance check between tokens assigned to
visually-adjacent but semantically distinct roles, failing the build if
either regresses.

Preserve in-progress form state across refreshes, tab navigation, and
transient network drops; cache field input locally until confirmed. Give
every modal, drawer, or multi-step flow an explicit, side-effect-free exit
(Esc or Cancel). Constrain inputs to prevent errors (typed pickers, masks,
disabled states) rather than only validating after submission. Never surface
a raw system exception or opaque error code to an end user — state what went
wrong, why, and the path to resolution; an error silently reshaped into a
generic or empty-looking state (an empty list standing in for "failed to
load") is a defect, not a simplification. Prefer reversible, non-modal
actions with visible Undo over blocking confirmation dialogs for routine,
non-destructive actions.

Test every bounded or interactive control against its real degenerate case,
not only the typical one: a multitouch/multi-pointer input against a
single-pointer-ID assumption, a prop that changes at runtime against a
memoized value's dependency list, and state scoped to one attempt or session
against a user running two attempts back-to-back.
