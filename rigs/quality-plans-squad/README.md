# quality-plans-squad

The OpenRig team that works on [cybnity/quality-control-plans](https://github.com/cybnity/quality-control-plans),
CYBNITY's automated quality-control dimensions and acceptance plans. It is OpenRig's built-in `starter` team
(a Claude Code builder and a Codex reviewer) with a lead seat added. The agent specs are vendored under `agents/`
so the folder is self-contained (see `agents/VENDORED.txt`).

| Seat | Runtime | Model | Role |
| --- | --- | --- | --- |
| `orch.lead` | Claude Code | `claude-opus-5-5` | Scopes Olivier's intent into missions and slices, routes work and reviews |
| `dev.build` | Claude Code | `claude-opus-5-5` | Makes the change, runs the checks, opens the PR after review |
| `dev.review` | Codex | `gpt-6-luna` | Reviews each candidate independently before any PR |

Changes from the built-in `starter`: the rig name, an `orch` pod with a lead seat (orchestrator agent, first-move
guidance in `guidance/lead-first-move.md`) delegating to both workshop seats, every seat's `cwd`, pinned models,
`permission_policy: builtin:auto`, agent specs vendored from `@openrig/cli` instead of referenced from the
install, and a team `CULTURE.md`.

Launch: `rig specs add <this folder>/quality-plans-squad.yaml`, then `rig up quality-plans-squad`. Each seat's
`cwd` is `~/github_repo/quality-control-plans`; edit it if your clone is elsewhere.

Keep OpenRig's per-seat files out of commits by adding these to `.git/info/exclude` in your clone:
`/.claude/`, `/.mcp.json`, `/.openrig/`, `/AGENTS.md`, `/CLAUDE.md`. OpenRig also writes its own block of
`/.codex/plugins/...` entries there between `# BEGIN/END OpenRig generated files` markers; leave that block alone.

## Keeping in sync

OpenRig launches this team from `~/.openrig/specs/quality-plans/`, not from this folder. That copy is the one
that runs; this folder is its versioned backup, and the two must stay identical. After changing either side,
copy the change to the other and check that the only differences are this README and any local backup files:

```sh
diff -r ~/.openrig/specs/quality-plans rigs/quality-plans-squad
```

`rig specs add rigs/quality-plans-squad/quality-plans-squad.yaml` would make the repo copy the one that
launches, but the team would then change with whatever branch is checked out. Keep the separate copy unless
that is what you want.
