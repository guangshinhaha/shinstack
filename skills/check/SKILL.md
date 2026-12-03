---
name: check
description: "The check step, typed as /shinstack:check or reached from build: review the change at the depth its risk needs and fix what is proven, then move to ship."
---

# check

Read the "Review depth" section of `../../playbooks/opening-a-pr.md`. Pick the tier for the change and run the review it names (High: `shinstack:blast-radius`, then `shinstack:interrogate`). UI work also calls `shinstack:break-ui` and `shinstack:make-interfaces-feel-better`. Fix proven blockers and re-check.

End: state the tier and the findings, write `Next: ship`, then call `shinstack:ship`. In a factory station, stop instead.
