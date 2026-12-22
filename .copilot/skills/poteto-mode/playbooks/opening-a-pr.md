### Opening a PR

Invoked at the end of every other playbook.

Work from a git worktree off trunk, and keep unrelated work out of it. Rebase into small, landable commits.

Title: `type(scope): subject`, naming a real symbol when one carries the change. Body: a one-minute briefing under 40 lines with these `##` headings in order, dropping empty ones: `## Why`, `## What changed`, `## Scope`, `## Tradeoffs` (only rejected alternatives a reviewer would otherwise ask about), `## Blast Radius`, `## Verification`.

Stack follow-ups by base branch. Use the base repository owner, not the PR author or the source fork. Ignore case. For `JasonMore`, open the PR ready for review. Use `create_pull_request` with `draft` set to `false`, or `gh pr create` without `--draft`. For all other owners, including `github`, open the PR as a draft. Use `create_pull_request` with `draft: true`, or `gh pr create --draft`. Opening a PR does not start a babysit.
