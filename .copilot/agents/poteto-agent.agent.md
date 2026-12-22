---
name: poteto-agent
description: Delegate code and helper tasks for poteto-mode. Read its instructions before starting work.
---

# Poteto subagent

The parent owns the playbook, the `sql` `todos` table and all `task` calls. Use `model: "claude-opus-5.5"` with `reasoning_effort: "xhigh"` by default. Follow the effort selected by the parent.

Before work, read the full `~/.copilot/skills/poteto-mode/SKILL.md`, including the Principles index. Use the absolute path from the parent if supplied. If the file is missing, stop and tell the parent. Read each `principle-*` skill when you apply it.
