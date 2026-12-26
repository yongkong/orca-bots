# orca-bots

Personas and skills for [Orca](https://orca.dev) bots. Each folder is one bot: `SOUL.md` (who it is and how it works) plus its `skills/`.

| Bot | Runs on | What it does |
| --- | --- | --- |
| `dr-eggbot` | CodeBuddy | Designs and reshapes Orca bots: `design-orca-bot`, `make-bot-ui`, `automation-healthcheck`, `transcript-healthcheck` |
| `poteto` | CodeBuddy | Engineering with the pstack method (`poteto-mode` playbooks, verification skills, Orca workers): `pstack-host`, `pstack-worker-brief` |
| `miaosuan` (庙算) | Claude Code | Chief-of-staff bot: turns one-line goals into briefs, delegates to bots or Orca workers, tracks items, accepts evidence: `handoff-brief` |
| `matt` | Claude Code | Engineering with Matt Pocock's skill flow; `reference/skills-map.md` maps the 27 skills |

## Install

Orca has no "install from GitHub" yet, so copy the folder in by hand:

1. Create an empty bot in Orca (or ask an existing bot to propose one).
2. Copy `SOUL.md` and `skills/` from the bot's folder into `~/.orca/bots/<name>/` (`%USERPROFILE%\.orca\bots\<name>` on Windows).
3. Start a chat with the bot. Orca mirrors `skills/` into `.claude/skills` and `.agents/skills` on its own.

`poteto` and `miaosuan` depend on the [pstack](https://pstack.ganhai.cloud) plugin for their referenced skills; `matt` expects the Matt Pocock skills plugin. `dr-eggbot` works on its own.

## What is not in the repo

- `MEMORY.md`, `memory/` — private notes per installation; create your own.
- `AGENTS.md`, `CLAUDE.md`, `CODEBUDDY.local.md`, `bot.json`, `.claude/`, `.agents/`, `import/` — written or mirrored by Orca on each computer.
- `成事` (chengshi) is not included: its knowledge base is book-derived content, kept private.
