---
name: go
description: "The one entry command, typed by the person as /shinstack:go with a task: finds the right step (think, plan, build, check, ship, learn), stops once for them to approve the scope, then runs to a PR ready to merge. Use only when they type it; never start it on your own."
---

# go

The router (`../router/SKILL.md`, in context from session start; read it if not) applies in full: its mode, factory-station, resume and reply lines are not repeated here. Inside a factory station, don't run `go`: do the station's job.

No task in the message or the conversation: ask "What's the task?" and stop.

## 1. Pick the step

Start it with the Skill tool; never do a step from memory. A task ready for `build` goes to section 2 first.

| The task | Call |
|---|---|
| Vague: you can't yet say what done looks like or who it is for | `shinstack:think` |
| Clear but too big for one PR, or the person says "plan a milestone" | `shinstack:plan` |
| A ready issue or spec, a bug, a restructure, a metric to push, a small clear change | `shinstack:build` |
| Code already written and not reviewed | `shinstack:check` |
| Reviewed work to open or merge | `shinstack:ship` |
| Finished work to take lessons from | `shinstack:learn` |

A read-only question needs no steps: answer it under `../../playbooks/investigation.md`.

## 2. One stop: the person approves the scope

Stop at the first point where you can state the scope: after `think` or `plan` has drafted it, or at once for a task that is ready to build. Show the goal, what's in, what's out, how done is checked, and the route below. Wait for their yes. This replaces the router's "don't wait for confirmation". Never take it through `consult-shin`.

Route, part of the same question:
- **One issue** (or a change with none): build it in this session.
- **Two or more issues:** offer to label them `ready` for the factory (create the label if missing). Yes: label them and stop, the factory takes it from there. No: build them here under `../../playbooks/coordinate.md`.

That yes also covers filing the drafted issues or plan. A later step never asks about scope again; if the scope has to change, say so and ask.

## 3. Run to a PR ready to merge

After the yes, your first action is the Skill call `shinstack:build`, before any edit. Each step then calls the next without asking: `build`, `check`, `ship`, `learn`. The run isn't over until `learn` has run. The scope yes is not a merge yes: pushing, merging and deploying follow the repo's mode (router rule 2).
