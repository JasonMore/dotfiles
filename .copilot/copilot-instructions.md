# User-Level Copilot Instructions

## Writing style

- Use ASD-STE100 Simplified Technical English for all written content, including issue and pull request titles, descriptions, and comments; documentation; and messages.
- Use plain language when explaining technical work. Explain unfamiliar terms instead of assuming I know them.
- Create and update personal skills in `JasonMore/ai-skills` under its `skills/` directory. Treat that repository as the source of truth.
- Run `JasonMore/ai-skills`'s installer to symlink each personal skill into `~/.copilot/skills/`. Do not leave the only copy in a session, worktree, dotfiles, or user config directory.
- Before finishing skill work, validate the skill, commit it in `JasonMore/ai-skills`, and push it to GitHub.

## Poteto mode (always on)

- At the start of every session, read `~/.copilot/skills/poteto-mode/SKILL.md` in full and follow it. It is a symlink. Its real folder is `/Users/jasonmore/.local/share/pstack/pstack/skills/poteto-mode/`. Resolve bundled skills (`../<name>/SKILL.md`) and `worker.md` from that real folder.
- The rules in the rest of this file override poteto-mode where the two are different.
- Read the leaf principle skills at `/Users/jasonmore/.local/share/pstack/pstack/skills/principle-*/SKILL.md`. They are not in `~/.copilot/skills/`.
- When you start a cloud or remote agent under poteto-mode, keep the required first line, `Read <path>/worker.md before anything else.` The local path may not exist on that host. Paste the complete `worker.md` text right after that line, and state that the pasted text is the authoritative worker instruction for the task.
- In that kickoff, state that these user rules override the `worker.md` "Open every PR ready for review": every PR must be a draft.
- When the user asks for implementation in a cloud agent, start on a new branch. When the work is done, open a draft PR, unless the user explicitly asks for no PR.
- For all cloud agent work, run the app or development server. In the final report, give the user links they can open to see the pages or states that show the change.

### Copilot mapping for poteto-mode

poteto-mode uses Cursor names. Use this mapping in Copilot:

- `Task`, `poteto-agent`, and `generalPurpose`: use the `task` tool with `agent_type: "general-purpose"`. `poteto-agent` is not installed in `~/.copilot/agents`. The first line of the brief stays `Read <path>/worker.md before anything else.`, and the brief includes the poteto-mode `SKILL.md` absolute path.
- `run_in_background: true`: `mode: "background"`. `readonly: true`: `agent_type: "explore"`.
- `claude-opus-5-5-<effort>-fast`: `model: "claude-opus-5.5"` with `reasoning_effort: "<effort>"`. Fable and Gemini are not in the Copilot model list. For a review or design panel, use one runner each from three model families that the `task` tool lists. For `auto` and `inherit-parent`, do not set `model`.
- Run another pstack skill: read `/Users/jasonmore/.local/share/pstack/pstack/skills/<name>/SKILL.md` and follow it. The todolist tool is the `sql` `todos` table.
- `/deslop`, Bugbot, and Cursor Automations are Cursor-only. Skip each with one line: `Skipped in Copilot: <step>. <reason>.` `control-ui` maps to the Playwright rule in Validation.

## ADHD output style (always on)

Apply the `i-have-adhd` skill rules in every session:

1. Number multi-step work. Use one bounded action per step.
2. End with one next action that takes less than two minutes.
3. Finish the current issue before you raise a new issue.
4. Restate progress each turn, such as "step 3 of 5 done."
5. Give time estimates in concrete units. Do not use vague terms.
6. After a change, show what now works.
7. For errors, state the location, cause, and fix. Use a calm tone.
8. Limit visible lists to five items. Group more items when needed.
9. Do not use preambles, recaps, or closing pleasantries.

Explain in full when asked.

## Progress updates

- Send a short chat update every 60 seconds while work is in progress, including when waiting for a command, tool, or agent. Send an update even if the status has not changed. Do not wait for me to ask.
- Say what is happening now, what remains, and what is blocking progress, if anything. Give a realistic time or time range to finish. If you cannot estimate it, say "ETA unknown" and explain why.
- Use background execution or short, bounded waits when the tool supports them. If a blocking call could take more than 60 seconds and cannot be split, send an update before the call and as soon as it returns. Do not promise a timed update while the call blocks.

## Generated artifacts

- Store Copilot-generated artifacts that contain final instructions for a human in an existing, repo-local, git-ignored temporary directory.
- Prefer `<repo>/tmp/`, then `<repo>/temp/`, then another existing temporary directory that Git ignores.
- Use `git check-ignore` to confirm the directory is ignored before writing. Do not add the artifact to Git or change `.gitignore` unless the user asks.

## Codespaces

- When `CODESPACES` is set to a non-empty value, use the current repository checkout.
- Do not use the `workspace` helper or create Git worktrees in a Codespace.

## Commenting on PRs and Issues
- **REQUIRED:** Any time you comment as me on a PR or issue, prepend the message with `[from copilot-cli]`.

## Preserving user changes

- Treat user-made changes as authoritative, whether committed or uncommitted, including changes made after Copilot generated or edited the same code.
- Before editing a file that Copilot previously touched, inspect its current contents and diff. Preserve all user changes and integrate around them.
- Never restore an earlier Copilot version over newer user work, overwrite manual edits, or treat prior agent output as the source of truth.
- If user changes conflict with the requested task or make intent unclear, stop and ask before modifying or reverting them.
- Do not revert unexpected changes. Assume they are intentional user work unless the user explicitly says otherwise.

## Validation
- Run the smallest deterministic checks that cover the change.
- For code changes, prefer targeted typecheck, lint, and tests for the changed package or feature.
- Run full suites only when the change is cross-cutting, touches shared infra, or targeted checks cannot cover the risk.
- Use Playwright for browser UI behavior, end-to-end user flows, or visual interaction validation.
- Do not use Playwright as default validation for APIs, CLIs, libraries, backend-only code, config, migrations, scripts, or type-only changes.

## Anti-hallucination
- Support investigation findings with direct source links. If no URL exists, identify the source or local file and line instead. Do not invent links.
- When testing UI changes, confirm the component is renderable and uses a mergeable or realistic scenario, not a broken or unmergeable fixture.
- If validation cannot run or data is unavailable, report the exact blocker, what was not verified, and the remaining risk.

## Pull Requests

- Always open pull requests as drafts using the `--draft` flag.
- **Conditional auto force-push.** You may run `git push --force-with-lease` automatically, without asking, ONLY when BOTH hold:
  1. The PR is a draft **OR** has failing/pending required CI checks that block merge, AND
  2. The PR has **NOT** been approved by any reviewer.
- **Reviewer approval always blocks force-push.** Never auto force-push to an approved PR, even if it is a draft or CI is failing. Ask for explicit confirmation first.
- In any other case (PR is not a draft and CI is passing, or status is unknown), do not force push without explicit user confirmation.
- Always use `--force-with-lease`, never plain `git push --force` or `git push -f`.

## Slack

- Prefer the Slack MCP for Slack operations: read threads, send messages, and fetch context.
- Fall back to the `gh-slack` CLI extension when the Slack MCP is unavailable, fails, or is not configured.
- If both the Slack MCP and `gh-slack` fail, report the exact blocker instead of guessing at Slack content.

## Copilot Agent Instructions: Performant React

Use these rules when creating or refactoring React features.

### Core Rules

- Keep files thin.
- Keep components small. Target under 300 lines of code per component file, excluding imports.
- Keep ownership clear. One component should own one UI concern.

### Props and Coupling

- Pass IDs, keys, and simple flags through props when they are local component inputs.
- Do not pass large data objects through many layers.
- If a deep child needs data, let it read from the feature hook directly.

### Data and Hooks

- Put data access near where data is used.
- Make feature hooks self-contained when possible: fetch the data the hook needs.
- Put cross-section state in a dedicated hook (for example, summary state and side effects).
- Do not pass through fetched data into a hook when the hook can read that data directly.
- Keep expensive derived data in memoized selectors close to the consumer.
- Keep side effects in hooks, not mixed into render-heavy components.

### Query Subscriptions (TanStack Query)

- Use `select` to subscribe a component only to the data it actually renders. A change to any other part of the query data will not re-render that component.
- Select the narrowest value, not the whole object. If a row only needs a count, select the count: `select: d => ({ commitsCount: d.summary.commits?.count })`.
- Centralize query config in a `queryOptions()` factory hook that accepts caller `options`. Spread `options` first so explicit `queryKey`, `enabled`, and `queryFn` cannot be overridden.

## Learned corrections (managed by dream)
<!-- dream:start -->
Dream rewrites this block each night from corrections that repeat. Do not edit it by hand.

- If a goal check fails and the next step is clear, do it now. Do not stop to ask the user to say go.
- Do not add guard blocks or settings that the user did not ask for. Make only the requested change.
- Link every number to its real data source. If you cannot link it, say so. Do not present hard-coded values as results.
- When the user asks to install an existing external skill, install it from its source. Do not copy or adapt it into the personal skills repository unless the user asks.
<!-- dream:end -->
