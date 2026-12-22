# Orchestrator Status Update

An agent skill for reporting where a multi-workstream effort stands and who can
move it forward. It checks pull requests, agent workspaces, and rollouts using
the tools available to your agent. When several checks can run independently, it
delegates evidence gathering to subagents.

## Install in Codex

Paste this into Codex.

```text
$skill-installer Install the skill from https://github.com/nipunn1313/orchestrator-status-update/tree/main/skills/orchestrator-status-update
```

You can also copy the `skills/orchestrator-status-update` directory into
`~/.agents/skills/` for personal use or `.agents/skills/` in a project.

## Example

> $orchestrator-status-update Where does the billing rollout stand? Check PRs
> #42 and #47 and the staging deploy. Tell me who can act now and what each
> blocked step depends on.

The update includes source links and a dependency-ordered next steps table.
Each PR has one row for outstanding reviews and landing. Landing waits for
human approval and any applicable automated review.
If rollout evidence is unavailable, it marks the deployment as unverified.

## License

[MIT](LICENSE)
