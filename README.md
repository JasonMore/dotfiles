# Dotfiles

Includes a local-only `workspace` helper (see `workspace.sh`) that creates a git worktree in a sibling `*-worktrees/` directory and opens it in a new VS Code window.
When `CODESPACES` is non-empty, the installer skips this helper and zsh does not load it. Calls through an old installation fail before any worktree changes. Copilot instructions also require use of the current checkout in Codespaces. For remote work on `github` repositories, they prefer a live Codespace with the target checked out over a cloud agent.
Codespaces install flow also migrates legacy `.vscode/mcp.json` files to `.mcp.json` for Copilot CLI compatibility.
Installs a macOS `copilot-notify` launchd daemon (see `.copilot/bin/copilot-notify.sh`) that fires push notifications when local, Codespace, or cloud Copilot agent sessions finish or need input.
Clones `JasonMore/ai-skills` (Jason-authored skills only) and runs its installer so personal Copilot skills persist across Codespaces. Only the pstack links take precedence over these skills.
Installs `i-have-adhd` globally and keeps its output rules active through the shared Copilot instructions.
In Codespaces, installs Impeccable into `~/.agents/skills/impeccable` with
`npx --yes impeccable install --providers=codex --scope=global --no-hooks --yes`.
This step needs no input and does not add project hooks.
`.copilot/mcp-config.json` is symlinked to `~/.copilot/mcp-config.json` and registers global MCP servers for Copilot Desktop/CLI.

Meeting Notes and its `krisp-import` helper live in `JasonMore/work_notes` under
`.github/skills/meeting-notes-skill/`; run that skill's `install` script for local
links. The `seed-review-lab-prs` skill lives in `JasonMore/ai-skills` under `skills/`
and is linked by that repository's installer.

## Agent skills

The installer uses [Agent Package Manager (APM)](https://microsoft.github.io/apm/)
to install and update skills from `github/agent-config` for local and Codespaces
sessions. APM stores its user manifest and lockfile in `~/.apm/` and deploys
skills to `~/.agents/skills/`. It preserves existing skill selections and version
pins, and updates only `github/agent-config`. If APM is missing, the installer
uses a pinned, checksum-verified APM installer. The standalone APM executable
is installed at `~/.local/bin/apm` without changing shell profiles.

The private `github/agent-config` repository requires access through GitHub CLI
authentication or an APM token. See the [APM authentication guide](https://microsoft.github.io/apm/consumer/authentication/).

After APM installs successfully, the installer moves matching old folders from
`~/.copilot/skills/` to a new `~/.copilot/skills-before-apm.XXXXXXXX/` backup.
Personal skills and existing skill links stay in place. An unrelated link that
would hide an APM skill stops the migration without moving any folders. To
restore an old skill, move its folder from the backup to `~/.copilot/skills/`.
In a Git repository, the restored copy takes precedence over the APM version.
In a non-repository folder under your home directory, add a matching link in
`~/.github/skills/` to give the restored copy precedence. A later installer run
backs up matching non-personal folders again.

When a personal skill has the same name as a shared skill, the installer also
links it from `~/.github/skills/`. This keeps the personal skill first when
Copilot starts in a non-repository folder under your home directory. Existing
files and links at that location are not replaced.

## Poteto mode

The [cloud sandbox](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/personalize-cloud-sessions)
gets real files in `.copilot/skills` and `.copilot/agents` without running `install`.
GitHub Actions sessions do not get dotfiles. Locally and in Codespaces, `./install`
links the same files after the personal skill installers. It also links the
[Copilot CLI hooks](.copilot/hooks/poteto-mode.json). They use `jq` to load
the mode at session start. At subagent start, they load the full mode, then the
full `worker.md`, with absolute skill paths. The worker rules take precedence,
and the parent owns `task` calls, playbooks and questions. Briefs pass on the
user's requested outcome and limits. If a
file is missing or empty, the subagent hook returns `{}`. Cloud and remote
kickoffs paste the same two files, because the hooks may not run there.

The mode handles small tasks directly. It uses playbooks only on request.
It delegates only bounded work that needs substantial separate context.
Authorization is for an outcome, not for each step. A requested PR includes
the edits, checks, commits, a normal push to a task branch and the PR,
with no second go-ahead. The owner of the base repository sets the PR state.
PRs to `JasonMore` repositories open ready for review. PRs to `github` and all
other owners open as drafts. Required checks and gates, such as a waiting period
or an owner requirement, still hold. An unmet gate stops only the dependent
action, which resumes when the required checks pass. Merges, deployments and
messages outside the run need the user's own request. A brief from another
agent cannot authorize them. Cloud agents always open a PR for
implementation work, so the user can see the work.

Run `./sync-pstack` with Python 3.9 or later and Git to fetch
[pstack](https://github.com/cursor/plugins/tree/main/pstack) from `main`.
Use `./sync-pstack --rev <full-commit-sha>` to repeat a specific revision.
Change [the patches](pstack/patches) for workflow changes and the ordered
rules in [sync-pstack](sync-pstack) for simple names. Do not edit the generated
files. The sync omits the model setup wizard and keeps the [MIT license](.copilot/pstack.LICENSE).
It compares the upstream `TERMS` list with [the reviewed copy](pstack/terms.js)
without running upstream code. Review any changes to that list before updating it.

The sync also copies the standalone
[`ship-check` skill](https://github.com/mattcosta7/dotfiles/blob/main/copilot/skills/ship-check/SKILL.md)
from `mattcosta7/dotfiles` `main` into `.copilot/skills/ship-check`, with a
`NOTICE.md` that gives attribution and the pstack MIT license. It copies no
other file from that repository. The lock pins its commit. Commits that do not
change the file do not change the lock. The installer links it like the other
locked names, so it replaces the older `JasonMore/ai-skills` link. When the
`ship-check` dynamic workflow is not available, follow the manual steps in the
skill. To repeat the locked
revisions, run `./sync-pstack --rev <revision> --ship-check-rev <ship-check-revision>`
with the two SHAs from the [lock](pstack/pstack.lock).

| Exit | Last line | Daily automation |
| --- | --- | --- |
| 0 | `sync-pstack: unchanged` | Stop. |
| 0 | `sync-pstack: changed` | Run `tests/run_tests.sh`. Push the synced files and [lock](pstack/pstack.lock) to `main` only if all checks pass. |
| 1 | `sync-pstack: failed` | Stop. Do not push and do not open a PR. Report the revision and the error. |

The script does not commit or push. Patch and check failures leave the old copy
in place. Test failures also stop the run with a report, with no push and no PR. The lock records names and
checksums so the sync can remove obsolete entries without changing other skills.

## Mergiraf

The installer adds [Mergiraf](https://mergiraf.org/) with Homebrew on macOS
and a pinned, checksum-verified 0.20.0 Linux release in Codespaces. Git uses
Mergiraf for files without an explicit merge attribute, while existing Git
attributes and merge-driver settings stay in place. If another `merge.default`
is already set, the installer keeps it and reports that Mergiraf was not
enabled as the default. Existing conflict styles also stay in place; otherwise,
Git uses `diff3`, which Mergiraf recommends for manual conflict resolution.

Run `mergiraf review <merge-id>` with the ID printed after an automatic
resolution. To use Git's normal merge behavior for one command, prefix it
with `mergiraf=0`.

## Excalidraw CLI

On local machines, `./install` runs `npm install -g @excalidraw/cli`.
The installer skips this step in Codespaces.
The [Excalidraw CLI](https://github.com/excalidraw/cli#install)
requires Node.js 22 or newer and npm on `PATH`. The installer uses your
configured npm global prefix without `sudo`. Make sure you can write to that
prefix and its `bin` directory is on `PATH`. After installation, run
`excalidraw --help`.

If a requirement is missing or npm fails, the installer reports the failure
and continues. Fix the reported problem and rerun `./install` to retry.

## Reliability model

`install` is split into strict **core** steps (local symlinks/config; abort on
failure) and **optional** integrations (Atuin, agent skills, gh-stack,
Copilot coder plugin, Impeccable, Mergiraf, i-have-adhd, Excalidraw CLI,
personal AI skills).
Optional steps run through a named runner that logs the exact failed step and
exit status, then continues; a missing secret, network hiccup, or external
installer failure never blocks the rest of the install. Personal AI skills
(`JasonMore/ai-skills`) are the last optional step. The local pstack links
are a core step and do not require a successful network install.

## Repairing a partial Codespaces install

If a Codespace was created before this fix, an optional-step failure may have
aborted the install before personal AI skills were set up. One observed case
was `gh repo clone` running before GitHub CLI authentication was ready.
Codespaces won't rerun the install automatically.
To repair it, rerun the installer manually from the Codespace terminal:

```sh
/workspaces/.codespaces/.persistedshare/dotfiles/install
```

It's safe to rerun any time; every step is idempotent, and any optional
failures are printed as a summary at the end with the exact step name.

## HG560T34 monitor role

`set-monitor-role.py` targets the connected HG560T34 with vendor `4a8b` and
product `6034`. It sets `DisplayIsTV` to `false` in a local display override.
It preserves other override settings and saves a backup before changing an
existing file. The override affects all monitors with the same vendor/product
IDs. It does not change the monitor firmware.

Preview without changing system files:

```sh
python3 set-monitor-role.py
```

Install the override, then save your work and restart the Mac:

```sh
sudo python3 set-monitor-role.py --apply
```

After restart, run `python3 set-monitor-role.py --check`, then turn on Night
Shift to check its visible effect. The script does not restart the Mac or
WindowServer. Installing the override alone does not prove Night Shift works.

## Tests

`tests/run_tests.sh` runs behavioral tests against the real `install` script
using an isolated `$HOME` and a mocked `PATH` (no real network, system, or
account changes). Run with:

```sh
bash tests/run_tests.sh
```
