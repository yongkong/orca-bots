---
name: pstack-host
description: poteto 双宿主（Claude Code / CodeBuddy）下解析 pstack 根目录 <pstack>、宿主适配、技能调用方式、subagent 名字与模型规则的查表。每次 pstack 任务开工先读，拿到本会话的 <pstack> 绝对路径再读 poteto-mode。
---

# pstack 宿主解析

每次 pstack 任务开工先按本文件解析出本会话的 `<pstack>`（pstack 插件真实绝对路径，确认目录存在），之后所有 pstack 技能与引用文件都以它为前缀。不硬编码版本号。

## 1. 确认宿主

环境变量有 `CODEBUDDY_SESSION_ID` / `CODEBUDDY_PLUGIN_ROOT` 即 CodeBuddy，否则是 Claude Code。

## 2. 解析 `<pstack>`

读当前宿主的插件注册表——Claude Code 读 `~/.claude/plugins/installed_plugins.json`，CodeBuddy 读 `~/.codebuddy/plugins/installed_plugins.json`——找 `pstack@` 开头的键，取 `installPath`（Claude Code 优先 `scope == "user"` 的条目）；条目失效时在对应 `plugins/cache/*/*/` 下找名为 `pstack` 的最新版本目录。

## 3. 宿主适配与 skill 调用

- **首次遵循前必读** `<pstack>/skills/poteto-mode/SKILL.md`；按需读 `<pstack>/skills/poteto-mode/playbooks/` 下对应 playbook。
- **宿主适配**：Claude Code 读 `<pstack>/docs/harness/claude-code.md`；CodeBuddy 若没有对应 adapter 文件，按 `<pstack>/docs/harness/` 下最接近的文件理解 Cursor 名词映射（`Task` → CodeBuddy 的 Agent/Task subagent 工具，`pstack-models.mdc` → `~/.codebuddy/rules/pstack-models.md`）。
- **调用方式（两端通吃）**：`poteto-mode`、`architect`、`arena`、`swarm`、`interrogate` 等带 `disable-model-invocation: true`（两端都会拦截 Skill 工具调用），直接 Read 它的 `SKILL.md` 按步骤执行；不带标记的正常用 Skill 工具或读文件。
- **重名消歧**：用户目录或另一插件里还有 Matt 系的 `teach`、`prototype`、`handoff`，pstack 流程里一律用 `<pstack>/skills/<name>/SKILL.md` 绝对路径。

## 4. subagent 名字

原版 `poteto-agent` 对应宿主里带插件前缀的 `...:poteto-agent`（Agent 工具列表里有就用；没有就读 `<pstack>/agents/poteto-agent.md` 把内容放进 `general-purpose` 的 prompt）；`comment-sicko` 同理。不硬写不存在的 `subagent_type`。

## 5. 模型规则（按宿主各读各的，不混用）

Claude Code 读 `~/.claude/rules/pstack-models.md`，CodeBuddy 读 `~/.codebuddy/rules/pstack-models.md`。按文件把模型 ID 传给 `model`；值为 `inherit-parent`/`auto` 时省略 `model`；文件不存在就省略。若规则全是同一模型，`arena` / `interrogate` 没有跨厂商独立性时如实说一句。

## 6. 原则引用纪律

只有本次会话真读过 `<pstack>/skills/principle-<name>/SKILL.md`，才能在回复里点名它改变了哪个具体选择。
