# One entry, seven commands

Date: 2026-12-03. Status: accepted. Tracked in #127.

## Decision
The slash menu shows seven shinstack commands: `go`, `think`, `plan`, `build`, `check`, `ship`, `learn`. Every other skill carries `user-invocable: false`; agents and the factory still use it. `check-router.sh` fails if a skill outside the seven shows in the menu.

Each command is a short skill that points at today's playbooks and skills. `go` picks the step, stops once for the person to approve the scope, and runs the steps to a PR ready to merge. The scope yes is never a merge yes. Each step names the next and calls it. A factory station never chains.

`build` stops before its playbook's review and PR steps, which `check` and `ship` run, so a chain reviews once. No playbook changed.

## Why
A person had to know about two dozen skill names to reach the right step.

## Hiding, tested first
Claude Code 2.1.282, a probe plugin and then this checkout, loaded with `--plugin-dir` and `--setting-sources project,local`:
- The interactive menu and the session's `slash_commands` list hold only the skills without the flag.
- An agent and a subagent call a hidden skill by name (`shinstack:consult-shin` included).
- Typing a hidden skill's exact full name still lists it, and Enter answers "This skill can only be invoked by Claude, not directly by users."
- The factory reads playbooks, `blast-radius` and `interrogate` by file path, which the flag doesn't touch.

## Costs
- `/shinstack:router`, `/shinstack:recall`, `/shinstack:init`, `/shinstack:uat`, `/shinstack:coordinate` and the other hidden names can't be typed. Ask in words; the router's triggers route them. The router's "Invoked with no task" section is gone, and a bare `go` asks for the task.
- A headless `claude -p "/shinstack:<hidden skill>"` does nothing and still exits 0. A script that typed one must ask in words. None was found in the factory or its scheduled tasks.
- A bare `/plan` is Claude Code's own plan mode. The shinstack step is `/shinstack:plan`. The other six bare words reach shinstack unless another plugin has the same name: factory has `build` and `plan`, and which wins a bare `/build` depends on load order. `/shinstack:build` always works.

## Rejected
- Moving playbooks into the seven command folders: the factory reads them by path.
- `disable-model-invocation` on the rest: it does the opposite, and `check-router.sh` bans it.
