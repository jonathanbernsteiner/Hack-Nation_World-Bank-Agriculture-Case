---
name: close-issue
description: Finish or hand off work on one GitHub issue. Verify the change, deliver the PR and record progress on GitHub.
---

# Close issue

Leave enough information for a fresh agent to continue without access to your conversation.

## Verify

Follow the project’s verification workflow and any repository `VERIFY.md`.

Confirm the acceptance criteria are satisfied and provide evidence of the result. Confirm applicable monitoring works. Identify anything that failed or remains unverified.

## Deliver

Review the diff and stage only intended changes.

Commit and push the work to the assigned branch when verification and repository rules permit.

Create or update the pull request targeting the appropriate base branch. Follow the repository's PR template, link the PR to its GitHub issue natively and include verification results.

Use a draft PR for incomplete or blocked work.

## Record the handoff

Post a closing comment on the GitHub issue covering:

- Outcome and current status.
- What changed and why.

## Update related issues

Update the parent issue and project board with the current status, shared decisions and dependency changes.

Notify affected siblings of relevant changes, limitations and prerequisites. Distinguish implemented, verified and merged work.

## Return control

Confirm the workspace state and preserve any uncommitted work.

Return the outcome, PR link, verification evidence and outstanding concerns to the orchestrator.

Do not merge, delete the worktree or start another issue.

If GitHub updates fail, return the unsaved handoff to the orchestrator.
