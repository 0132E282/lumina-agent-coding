---
name: "source-command-init"
description: "Initialize this project for Codex, map its agent architecture, preserve its contract, document its design, and build Graphify"
---

# source-command-init

Use this skill when the user asks to run the migrated source command `init`.

## Command Template

Run the shared [`workflow-init`](../../.agents/skills/workflow-init/SKILL.md) for the current project as Codex. If an optional root is supplied, use it as the target project. Read project structure and existing instructions first; create only missing files, including a verified `AGENT_ARCHITECTURE.md` ASCII tree, preserve existing contracts and guidance, and follow the shared workflow's security and design-location rules. The invocation authorizes the initial Graphify build. Do not commit or push.
