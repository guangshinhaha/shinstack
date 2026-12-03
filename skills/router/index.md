# shinstack index

The catalog behind the router (`SKILL.md`, next to this file): every skill, one line each. It lives here so the router injected each session stays under Claude Code's hook output limit.

## The seven commands (the whole slash menu)
- `go`: the one entry: picks the step, stops once for scope approval, runs to a PR ready to merge
- `think`: a vague ask to a scope (runs `brainstorm`)
- `plan`: the plan is a GitHub issue; "plan a milestone" runs `milestone`
- `build`: build under the playbook that fits (`feature`, `bug-fix`, `refactoring`, `hillclimb`, `coordinate`)
- `check`: review at the depth the risk needs
- `ship`: open the PR and land it under the repo's mode
- `learn`: file the lessons (runs `reflect`)

## Skills agents call (/shinstack:<name>; `user-invocable: false` keeps them out of the menu)
- `brainstorm`: think through an unsettled idea, size it, and end in a draft artifact or draft issues
- `blast-radius`: before shipping a risky change, find what it could break beyond the diff and prove the one safety fact by running code
- `interrogate`: adversarial review where a finding survives only if a run proves it
- `init`: set up shinstack in a repo (mode and check commands in CLAUDE.md)
- `correct`: make a repeated agent mistake impossible (architecture, then types, lint, test, docs last); CI-check lessons
- `writing`: standard for prose a person reads (docs, PR bodies, replies), including cutting AI tells
- `recall`: re-enter cold: rebuild context from chats, git and PRs; catch the user up on a long chat; keep the decision trail
- `consult-shin`: Shin is away and a product call blocks you: take the pick (taste first, else Fable advises), log it in a fixed line, keep going; never an approval
- `uat`: after a milestone merges, walk the user through its live checks one at a time on a fresh build; pass needs their evidence, fails become issues
- `milestone`: through `plan`, only when the person says "plan a milestone": set up a milestone with a goal, ready issues, an approved order, the user's hands-on items and an unattended run text
- `reflect`: file this conversation's lessons as issues in the repos that own them (`friction` label for shinstack)
**UI craft**
- `frontend-design`: pick a design direction before code; UI that avoids generic AI aesthetics
- `interaction-design`: microinteractions, motion, loading and feedback states, timing scale, reduced motion
- `make-interfaces-feel-better`: polish details (radius, optical alignment, shadows, interruptible animation, tabular numbers)
- `break-ui`: stress-test a UI with realistic worst-case data (long and non-Latin names, empty, one, huge lists) and report what broke
**Playbooks (each has a skill of the same name)**
- `feature`, `bug-fix`, `refactoring`, `investigation`, `opening-a-pr`, `ship` (a command), `coordinate`, `plan` (a command), `hillclimb` (improve one metric over measured iterations)
