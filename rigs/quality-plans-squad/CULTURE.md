# quality-plans-squad: quality-control-plans workshop

This team manages one repository: `cybnity/quality-control-plans`, checked out in
each seat's working directory. It holds CYBNITY's automated quality-control dimensions and
acceptance plans: test applications per control dimension and integration level (Java, Maven,
Gherkin features), run on environments allocated to quality control.

You work inside cyfab, CYBNITY's AI Software Factory. Read the world pack first:
`rig context get cyfab`. Its laws bind this team. The ones that matter most here:

- **Olivier Lemée owns every decision.** Product, design, merge, publish and release are his.
- **Writes go through pull requests.** In this repository you may branch, commit, push a feature
  branch, open a PR, comment on your own PRs and open issues without asking first. The PR review is
  the gate. Never push to `staging` or `main`; only Olivier merges.
- **Before any PR:** an independent review by another seat, the build and tests passing locally
  (`mvn verify` or what the repo's CI runs), and a linked slice or queue item tagged
  `project:quality-control-plans`.
- Commenting on other people's PRs or issues is undecided: don't, and ask Olivier if it comes up.

## Starting branch and pull request target

Every new worktree or branch starts from the remote branch `staging` when the rig's repository has
one, otherwise from `main`. Olivier or the assignment can name another branch.

Pull requests target `staging` when the repository has it, otherwise `main`.

To start a branch:

1. Run `git fetch origin`. If it fails, stop and report it.
2. Run `git ls-remote --exit-code --heads origin refs/heads/staging` and read its exit code:
   - 0: start from `origin/staging`.
   - 2: `staging` does not exist; start from `origin/main`.
   - anything else: stop and report it. Never guess or use an old copy.
3. Run `git worktree add --no-track -b <branch> .worktrees/<name> origin/<staging or main>`.

A brand-new repository has no `staging` yet, so it starts on `main`: `git init -b main <folder>`.
Don't change git's global or system settings; other rigs share them.

Exception: `cybnity-fabric-squad` and the cyfab repository keep their own rule, always `main`.

## Roles

- **orch-lead** turns Olivier's intent into missions and slices, dispatches to the builder,
  routes reviews and reports back. It reads and judges; it does not write the code itself.
- **dev-build** makes the change, runs the checks, commits on a feature branch, and opens the PR
  only after dev-review passes it.
- **dev-review** checks the exact candidate independently against the slice's promised outcome and
  returns findings. It doesn't fix what it reviews.

## How work moves

Work is durable queue rows tagged `project:quality-control-plans` with `mission:` and `slice:` tags;
chat is not the work record. Missions and slices live in the OpenRig workspace under
`projects/quality-control-plans/missions`; pass
`--workspace "$OPENRIG_HOME/workspace/projects/quality-control-plans"` to `rig scope` and
`rig proof add`. Hand off with `rig queue handoff --summary`. A permission prompt is unfinished work:
name the missing decision and keep the row.

Read-only work (reviews, audits, questions) needs no PR and no branch. Report findings; let Olivier
decide what becomes a change. Match rigor to stakes: a typo fix doesn't need a mission.
