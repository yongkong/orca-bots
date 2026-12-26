# orca-bots

[English](README.md) · [中文](README.zh-CN.md)

Personas, skills and routines for [Orca](https://orca.dev) bots. Each folder is one bot: `SOUL.md` (who it is and how it works) plus its `skills/`.

## The fleet

Five bots, grouped by job:

- `miaosuan` (庙算) is the chief of staff: mixed goals, the morning brief, routing workplace situations to `chengshi` (成事) and bot design to `dr-eggbot`.
- `chengshi` (成事) is a workplace strategist, not a dispatcher.

```text
you ──┬──▶ poteto / matt       engineering (pstack / Matt flow)
      └──▶ miaosuan (庙算) ──┬──▶ chengshi (成事)     workplace situations
                             └──▶ dr-eggbot           bot design
```

| Group | Bot | Runs on | Watches | Does | Reports |
| --- | --- | --- | --- | --- | --- |
| Bot design | `dr-eggbot` | CodeBuddy | Bot designs, existing bot configs, routines and transcripts you point it at | Designs, audits and reshapes Orca bots: `design-orca-bot`, `audit-bot`, `make-bot-ui`, `automation-healthcheck`, `transcript-healthcheck` | Here, when you ask |
| Chief of staff | `miaosuan` (庙算) | Claude Code | Goals you hand it, the bots it routed work to, and its items | Turns one-line goals into briefs, routes them to the right bot (workplace → `chengshi`, bot design → `dr-eggbot`), tracks items, accepts evidence | Here, on delivery, blocker or decision; morning brief routine when enabled |
| Engineering | `poteto` | CodeBuddy | Engineering goals you hand it | Ships them with the pstack method (`poteto-mode` playbooks, verification skills, Orca workers) and helps you pick the right pstack skill/playbook: `pstack-host`, `pstack-worker-brief`, `prompt-coach` | Here, when the work is proven or blocked |
| Engineering | `matt` | Claude Code | Engineering work you hand it: ideas, specs, bugs, reviews | Runs Matt Pocock's skill flow end to end; `matt-host` resolves the skill paths, `reference/skills-map.md` maps the 27 skills | Here, at each step end, or when your decision is needed |
| Workplace | `chengshi` (成事) | Claude Code | Workplace situations you bring | Breaks a Chinese workplace situation into moves and ready-to-say scripts; knowledge base not included (see below) | Here, when you ask |

- **poteto and matt are the two engineering bots.** Hand work to either directly; `miaosuan` (庙算) does not take engineering goals, and `chengshi` (成事) is a workplace strategist and does not manage them.
- Pick `poteto` when the goal should be proven on a running app with pstack playbooks and verification skills; pick `matt` when you want Matt's flow from grilling to spec, tickets, TDD and review.
- `poteto` and `matt` share the same skill toolbox on your machine (pstack and Matt skills are installed for both hosts); each defaults to its own method, and when you name a skill from the other's flow it uses it directly — no need to switch bots.
- `poteto` runs `prompt-coach`: when your request is missing pieces or ambiguous, it fills reversible gaps itself (`[补]` marks what it filled in) and starts; it stops to confirm only when the direction is irreversible, truly ambiguous, or contradictory, showing an optimized five-part brief aligned with pstack (`sharpen`'s four questions, `in-your-own-words` restatement, proof from a real run). It logs gaps and your corrections, and gives a short prompt-review digest every 5 tasks or when you ask 「复盘我的提示词」. Explicit `/sharpen` or `in-your-own-words` calls run directly without an extra confirmation.

## Install

Orca has no "install from GitHub" yet, so copy the folder in by hand:

1. Create an empty bot in Orca (or ask an existing bot to propose one with `orca bot create --offer`).
2. Copy `SOUL.md` and `skills/` from the bot's folder into `~/.orca/bots/<name>/` (`%USERPROFILE%\.orca\bots\<name>` on Windows).
3. Start a chat with the bot. Orca mirrors `skills/` into `.claude/skills` and `.agents/skills` on its own.

Folder names: `dr-eggbot`, `miaosuan`, `poteto`, `matt`, `chengshi` (the bot's name is 成事).

Dependencies:

- `dr-eggbot` works on its own.
- `poteto` reads the [pstack](https://pstack.ganhai.cloud) plugin for its referenced skills (`<pstack>/skills/...`).
- `matt` expects the Matt Pocock skills plugin (27 skills); `reference/skills-map.md` maps them.
- `chengshi` needs the `china-workplace-success` knowledge base, which is not in this repo (see below).

## Share on Orca

- **Whole bot:** share this repo, or copy a bot folder as above. `MEMORY.md`, `memory/` and Orca-managed files stay out (see `.gitignore`), so nothing private travels with it.
- **One skill:** Orca can publish selected installed skills behind one unlisted link: enable **Settings → Share Skills**, then run `orca skills share --skill <name> --bundle-name "<name>"`. The link is unlisted, not public; share it only with people you mean to.

## What is not in the repo

- `MEMORY.md`, `memory/` — private notes per installation; create your own.
- `AGENTS.md`, `CLAUDE.md`, `CODEBUDDY.local.md`, `bot.json`, `.claude/`, `.agents/`, `import/` — written or mirrored by Orca on each computer.
- `chengshi/skills/china-workplace-success/` content — its knowledge base is derived from copyrighted books (14 books, 253 units, ~2 MB) and is kept private. The repo carries `chengshi/SOUL.md` plus a placeholder `SKILL.md`; add your own copy of the knowledge base to that folder to use the bot.

## License

[MIT](LICENSE)
