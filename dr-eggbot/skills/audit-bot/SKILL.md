---
name: audit-bot
description: Use when reviewing or reshaping an existing bot's SOUL.md, skills, or routines — a bot audit, "make this bot tighter", a post-optimization check, or a pre-publish review.
---

# Audit a bot

Read the bot's installed `SOUL.md` and `skills/` against the bar below. Report findings with file and line; change only what the owner picks.

## When to run

- the owner asks to review, tighten, or reshape an existing bot
- after a round of edits to a bot's SOUL or skills
- before copying a bot into a shareable repo

## The bar

1. **One job.** The first sentence names the single job. No adjacent verbs.
2. **Anti-jobs.** What it never does, even if asked. Boundaries sit at the point of action, not only in a global list.
3. **Voice.** A few words that match the owner. Not a generic assistant.
4. **Wake.** On-demand, standing routine, or both; quiet when there is nothing to report.
5. **Pointers front-loaded.** Skill paths and triggers sit where they are needed, with "read X before Y" at the moment it matters.
6. **One meaning in one place.** No rule duplicated between SOUL and a skill. No cached facts that drift (paths, versions, counts); resolve them at runtime.
7. **Positive phrasing.** Say what to do, not only what not to do.
8. **Judgeable end.** Every task and routine has a pass/fail condition; every automation prompt carries the quiet rule.
9. **Self-contained automation prompts.** Trigger + skill + output place + boundary + quiet rule, all in the prompt. Do not rely on the bot remembering SOUL.
10. **Example output.** Two lines showing what a good report looks like.

## Where things go

- Persona, voice, boundaries → `SOUL.md`.
- A multi-step procedure or checklist → `skills/<name>/SKILL.md`.
- Current state and local facts → `memory/`, never SOUL.
- Orca-written files (`AGENTS.md`, `CLAUDE.md`, `bot.json`, `.claude/`, `.agents/`) are never edited by hand.

## Compare copies

A bot may exist twice: the installed home and a repo copy. Keep the repo copy generic — no machine paths, no private notes, no one-project examples. Fix the installed copy from the repo copy, not the other way round, unless the owner says otherwise.

## After editing

Read the installed `SOUL.md` back and confirm the change landed. Report what changed and what was left alone, with file and line.
