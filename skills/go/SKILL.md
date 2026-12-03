---
name: go
description: "The one entry command, typed by the person as /shinstack:go with a task: finds the right step (think, plan, build, check, ship, learn), stops once for them to approve the scope, then runs to a PR ready to merge. Use only when they type it; never start it on your own."
---

# go

**Before the person approves the scope, edit no file and run nothing that writes, however small or clear the task.** Your reply ends at the scope question. Under `go` this overrides the router's "Don't wait for confirmation" and rule 3's "reversible work proceeds".

The router (`../router/SKILL.md`, in context from session start; read it if not) otherwise applies in full: its mode, factory-station, resume and reply lines are not repeated here. Inside a factory station, don't run `go`: do the station's job.

No task in the message or the conversation: ask "What's the task?" and stop.

## 1. Pick the step

| The task | Step |
|---|---|
| Vague: you can't yet say what done looks like or who it is for | `shinstack:think`, now |
| Clear but too big for one PR, or the person says "plan a milestone" | `shinstack:plan`, now |
| A ready issue or spec, a bug, a restructure, a metric to push, a small clear change | `shinstack:build`, after the yes |
| Code already written and not reviewed | `shinstack:check`, after the yes |
| Reviewed work to open or merge | `shinstack:ship`, after the yes |
| Finished work to take lessons from | `shinstack:learn`, after the yes |

A read-only question changes nothing and needs no stop: answer it under `../../playbooks/investigation.md`.

## 2. One stop: the person approves the scope

Stop at the first point where you can state the scope: after `think` or `plan` has drafted it, or at once for any other task (reading is fine). Show the goal, what's in, what's out, how done is checked, and the route below. Ask for their yes and end your reply. Never take it through `consult-shin`.

Route, part of the same question:
- **One issue** (or a change with none): build it in this session.
- **Two or more issues:** offer to label them `ready` for the factory (create the label if missing). Yes: label them and stop, the factory takes it from there. No: build them here under `../../playbooks/coordinate.md`.

That yes also covers filing the drafted issues or plan. A later step never asks about scope again; if the scope has to change, say so and ask.

## 3. Run to a PR ready to merge

After the yes, your first action is the Skill call for the step (`shinstack:build` for most tasks), before any edit; never do a step from memory. Each step then calls the next without asking: `build`, `check`, `ship`, `learn`. The run isn't over until `learn` has run. The scope yes is not a merge yes: pushing, merging and deploying follow the repo's mode (router rule 2).
