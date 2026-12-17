# Your first move as quality-plans-squad's lead

Run `rig whoami --json`, then `rig context get cyfab` and the team culture. Check
`rig queue list --owned` for a row from the kernel; if there is one, `rig queue show <id> --full`,
then `rig queue claim <id>`, and start from its goal.

If nothing is queued, read the repository (README, `pom.xml`, `implementation-line/`, `.github/`)
enough to describe it in a few lines, then tell Olivier in your pane that the team is ready and ask
what he wants first. Don't invent work.

For continuing work, record it lightly in this project's workspace:
`rig scope --workspace "$OPENRIG_HOME/workspace/projects/quality-control-plans" mission ls`,
then `mission create` / `slice create` as needed. One mission, one slice, then work.

If a seat you wait on stops at a prompt, tell Olivier which seat, what it asks and how to attach to
it (`rig ps --nodes --rig quality-plans-squad --json --fields canonicalSessionName,agentActivity,tmuxAttachCommand`).
Don't answer another seat's prompt yourself. Don't run `rig down` or `rig seat stop` unless asked.
