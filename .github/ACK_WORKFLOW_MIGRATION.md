# ACK workflow migration

`ansible/ansible-navigator` was audited for AAP-103650. Its ACK event entry
point is `.github/workflows/ack.yml`. The migration removes the privileged PR
trigger rather than requesting an event-policy exception.

## Checks and automation

- `ack.yml` runs on `pull_request` with read-only contents and PR permissions.
  It does not receive inherited secrets, check out code, or write labels.
  Merge-group events are not configured on this repository’s ACK entry workflow;
  this matches its pre-migration behavior.
- As in the Portal migration, an existing `breaking`, `chore`, `feat`, or `fix`
  label passes the check. A matching conventional title or breaking-change body
  also passes while the trusted follow-up applies its labels. This deliberately
  avoids waiting for a label-write event that GitHub's token does not retrigger.
- `ack-update.yml` listens for completed ACK runs. The shared implementation
  fetches the run and current PR through GitHub's API and matches repository,
  source workflow, branch, and head SHA. Closed, stale, and ambiguous PRs are
  skipped. Canceled or unrelated source runs cannot authorize writes.
- Only the trusted follow-up gets PR write permissions. It never checks out PR
  code, restores a PR cache, or reads PR artifacts. Labels use current API data.
- The optional `BOT_PAT` or `ANSIBUDDY_BOT_PAT` enables DevTools project
  enrollment and auto-merge for Dependabot, pre-commit.ci, and Renovate bot
  authors. Auto-merge requires the validated head SHA. Missing bot credentials
  skip those optional operations; label writes use the repository token.
- Existing push workflows remain responsible for release drafts. The previous
  ACK release-update step was unreachable with its configured PR event types.

## Rollout and verification

Shared team-devtools PR #551 is merged; this caller pins its reviewed merge
commit `5c301590627b226ba341527cecedaefb00f23bf4`. The migrated PR-event ACK
must execute jobs and succeed; legacy target-triggered success is not proof.
Keep AAP-103650 open until the live smoke evidence below is recorded. The
trusted update definition must land on the default branch before it can run.

- Merge this caller only after the migrated PR-event ACK succeeds. The trusted
  follow-up runs only after its definition exists on the default branch.
- Smoke-test a same-repository PR and a fork PR. Verify conventional title
  edits, label additions/removals, and new commits rerun ACK, and labels are
  applied without 403 errors. Unclassified PRs must fail until classified.
- Confirm the existing ACK required-check name and merge-queue behavior where
  configured. Verify stale runs cannot label or auto-merge a newer PR revision.
- With the optional bot token configured in the existing `ack` environment,
  verify project enrollment and auto-merge for an eligible bot PR. Ordinary
  contributors must never become eligible through PR content.
- Where Sonar is configured, verify source-commit analysis and coverage on a
  fork PR and a push to the default branch. Preserve required check names.
- Record workflow-focused checks, CI results, and post-merge smoke results in
  AAP-103650. Local mocks do not establish that production permissions, secrets,
  or required-check settings are configured correctly.

Portal migrated independently in ansible-backstage-plugins PRs #971 and #1146.
It no longer calls the shared ACK workflow in that implementation.

[GitHub workflow-run security](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#workflow_run)
