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

- Scope the update to this effort. Use the last update and the requester's
  latest decisions to find the plan, workspaces, and agent sessions to check,
  including work the requester picked up directly. For each workspace, check
  its linked PRs and look up its branch on the code host for PRs opened since
  the last update.
- When several workstreams or independent checks need a refresh, use built-in
  subagents if available to gather evidence in parallel. Give each a workstream
  or a group of related checks, with the relevant workspace, PR, or service
  identifiers you already have. Ask for confirmed status, blockers, source
  links, and anything they could not verify.
- Reconcile dependencies across workstreams and write the final update yourself.
  Handle quick, single-workstream checks directly.
- Refresh relevant PRs on the code host. For each open PR, check for human
  approval and a posted review from each automated reviewer used by the repo.
  Say which is missing or unverified. Give the requested people or teams and
  the review decision when they affect the next step. Use “none requested”
  for an empty request list and “reviewers unverified” if unavailable.
  Distinguish pending review requests from reviewers who already approved.
  Include draft, CI, conflicts, or queue state when they affect readiness.
- When rollout matters, check the deployment source for the version or commit
  running on the intended target. Verify it separately from merge. Say “deploy
  unverified” when evidence is missing.

## Write the update

- Build each workstream line and next steps row from the evidence you just
  gathered. Use one short line per relevant workstream or PR. Mention completed
  work only when it explains what changed or what is now unblocked.
- Link both the PR and its workspace on every workstream line and in every
  **Links** cell, including for merged work and steps someone else owns. If
  either is absent or unverified, say which so readers know what they can
  open. For example, write “no PR yet” or “no PR or workspace”.
- Use a compact **Next steps** table with **#**, **Step**, **Who**, **Links**,
  and **Depends on**. List steps the requester or you can do now, followed by
  steps someone else can do now, then blocked steps in dependency order. Within
  each group, put what unblocks the next milestone first. Use one table with no
  group labels. Name who acts or whose review is needed when known. In
  **Depends on**, write “Ready now” for an unblocked step and cite the step
  numbers for a blocked step.
- Give each independently actionable step its own row. Split landing a PR,
  deploying a service, running a backfill, and enabling a flag when they have
  different prerequisites. Group changes that need the same deployment. Use
  the confirmed current plan and include only remaining actions. Treat a
  status-only request as read-only.
- Even with green CI, mark the requester's landing step (queue or merge)
  “Ready now” only after a human reviewer approves and each applicable automated
  reviewer posts its review. Put outstanding review in its own “Ready now”
  row in the group for steps someone else can do now. Name the requested human
  reviewer, the automated reviewer, or both in **Who**, according to what's
  missing. Make the landing row depend on the review row.

Before sending, check each line and row against the current evidence and
make sure every PR and workspace is linked or accounted for.
