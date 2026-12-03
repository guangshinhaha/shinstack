---
name: plan
description: "Plan a change that is too big to build in one go: the plan is a GitHub issue, a checklist with evidence per box. Use for /shinstack:plan, 'plan this out', a multi-PR change, or when the person says 'plan a milestone'. Does not implement."
---

# plan

Milestone check, on the person's own words: do they say "plan a milestone" (or "plan the <name> milestone")? Yes: read `../milestone/SKILL.md` and follow it. No: read `../../playbooks/plan.md` in full and follow it, and don't open the milestone skill, even when the task names a milestone, asks you to organise one's work, or you think it deserves one. End with Done and Next.

If the person typed this step or a `go` run reached it, end with `Next: build`, even when the playbook says to skip the plan. On their yes (under `go`, the scope approval), file what it approved, then call `shinstack:build` with the Skill tool before editing any file; never build from here.
