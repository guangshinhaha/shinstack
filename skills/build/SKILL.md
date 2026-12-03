---
name: build
description: "The build step, typed as /shinstack:build or reached from go or plan: build the approved scope, then move to check. For other build tasks, call feature, bug-fix or refactoring instead."
---

# build

Pick the playbook and read it in full: a bug `../../playbooks/bug-fix.md`; a restructure `../../playbooks/refactoring.md`; one number over many measured rounds `../../playbooks/hillclimb.md`; anything else `../../playbooks/feature.md`, where a scope the person approved stands in for the issue. Several issues: `../../playbooks/coordinate.md`.

Before the first edit, be on a branch off trunk (`../../playbooks/opening-a-pr.md`, Worktree).

UI work also calls `shinstack:frontend-design` (new UI), `shinstack:interaction-design` (motion, feedback states) or `shinstack:make-interfaces-feel-better` (feels off).

Follow the playbook until the work is committed and proven. Leave its review and PR steps to `check` and `ship`. Check the repo's mode (router rule 2) before any push.

End: write `Next: check`, then call `shinstack:check`. In a factory station, stop instead.
