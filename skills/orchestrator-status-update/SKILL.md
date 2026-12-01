---
name: orchestrator-status-update
description:
  Give a terse status update on work coordinated across workspaces, pull
  requests, or service rollouts. Use when the requester asks where an effort
  stands, what's left, what to look at first, or what needs to happen next.
---

Lead with one or two sentences naming the effort, where it stands, and what
unblocks the next milestone.

## Check what changed

- Scope the update to this effort. Start from the last update and the
  requester's latest decisions, then check the plan and relevant workspaces and
  agent sessions, including work the requester picked up directly. Use workspace
  links when available.
- When several workstreams or independent checks need a refresh, use built-in
  subagents if available to gather evidence in parallel. Give each a workstream
  or a group of related checks, with the relevant workspace, PR, or service
  identifiers you already have. Ask for confirmed status, blockers, source
  links, and anything they could not verify.
- Reconcile dependencies across workstreams and write the final update yourself.
  Handle quick, single-workstream checks directly.
- Refresh relevant PRs on the code host. For each open PR, give the current
  requested people or teams and the review decision when it affects the next
  step. Use “none requested” for an empty request list and “reviewers
  unverified” if unavailable. Distinguish pending review requests from reviewers
  who already approved. Include draft, CI, conflicts, or queue state when they
  affect readiness.
- When rollout matters, check the deployment source for the version or commit
  running on the intended target. Verify it separately from merge. Say “deploy
  unverified” when evidence is missing.

## Write the update

- Use one short line per relevant workstream or PR. Link both the PR and its
  workspace when both exist. Use a workspace link and “no PR yet” for local
  work. Mention completed work only when it explains what changed or what is now
  unblocked.
- Use a compact **Next steps** table with **#**, **Step**, **Who**, **Links**,
  and **Depends on**. List steps the requester or you can do now, followed by
  steps someone else can do now, then blocked steps in dependency order. Within
  each group, put what unblocks the next milestone first. Use one table with no
  group labels. Include relevant PR and workspace links even if linked above.
  Name who acts or whose review is needed when known. In **Depends on**, write
  “Ready now” for an unblocked step and cite the step numbers for a blocked
  step.
- Give each independently actionable step its own row. Split landing an approved
  PR, deploying a service, running a backfill, and enabling a flag when they
  have different prerequisites. Group changes that need the same deployment. Use
  the confirmed current plan and include only remaining actions. Treat a
  status-only request as read-only.
