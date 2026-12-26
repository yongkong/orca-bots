---
name: matt-host
description: Matt 双宿主（Claude Code / CodeBuddy）下解析 Matt 技能根目录 <matt>、skill 调用方式、subagent 与模型规则的查表。每次执行 Matt 技能任务开工前先读，拿到本会话 <matt> 绝对路径再读目标技能。
---

# matt 宿主解析

每次执行 Matt 技能任务开工先按本文件解析出 `<matt>`（Matt 技能根目录真实绝对路径，确认目录存在），之后所有 Matt 技能与引用文件都以它为前缀。不硬编码版本号。

## 1. 确认宿主

环境变量有 `CODEBUDDY_SESSION_ID` / `CODEBUDDY_PLUGIN_ROOT` 即 CodeBuddy（宿主目录记为 `~/.codebuddy`），否则是 Claude Code（`~/.claude`）。

## 2. 解析 `<matt>`

按顺序找，取第一个确认目录存在的路径：

1. **插件注册表**：读 `<宿主目录>/plugins/installed_plugins.json` 的 `plugins` 中 `mattpocock-skills@` 开头的键，取 `installPath`（多条时优先 `scope == "user"`）。
2. **插件缓存目录兜底**：注册表条目失效时，在 `<宿主目录>/plugins/cache/*/` 下找名为 `mattpocock-skills` 的目录（如 `cache/mattpocock/mattpocock-skills/`）下最新的版本目录。
3. **扁平目录**：`<宿主目录>/skills/`（确认 `<宿主目录>/skills/ask-matt/SKILL.md` 存在；本机 Claude Code 当前走这条）。

三步都找不到 → 告诉 owner 当前宿主未安装 Matt Pocock skills（给插件或 `npx skills` 安装方式），停下等 owner 指示，不凭记忆硬跑技能。

## 3. 拼技能路径与消歧

- **插件版**（含 `skills/engineering/ask-matt` 这类分组子目录）：读 `<matt>/plugin.json` 或 `<matt>/.claude-plugin/plugin.json` 的 `skills` 数组，按目标技能名匹配条目（数组元素末段即技能名），拼 `<matt>/<entry>/SKILL.md`。以该 `skills` 数组为技能全集。
- **扁平版**：`<matt>/<name>/SKILL.md`。注意 `<宿主目录>/skills/` 可能混有非 Matt 技能（如 `orca-cli`、`drawio-skill`），只服务 Matt 27 个技能（名单见本 bot 家目录 `reference/skills-map.md`）。
- **同名消歧**：其他技能包（如 pstack）也有 `prototype`、`handoff`、`teach` 等同名技能；Matt 流程里一律用 `<matt>` 前缀的绝对路径定位 `SKILL.md` 再 Read，不靠裸技能名猜来源。
- 解析后的 `<matt>` 路径与拼出的目标技能路径在开工时用一次 `ls`/Read 确认真实可读，再开始按技能步骤执行。

## 4. 调用方式

以读到的 `SKILL.md` frontmatter 为准：

- 带 `disable-model-invocation: true` → **直接 Read 文件执行，不用 Skill 工具**（两端都会拦截）。
- 未带标记 → Skill 工具或 Read 文件均可；扁平版优先 Read `<matt>/<name>/SKILL.md`，插件版用 Skill 工具时名字带插件前缀。

## 5. subagent 与模型

- 技能里的 `subagent` / `Task` 指宿主 `Agent` 工具；在 Orca 里需要独立 worktree 和长期跟踪的工单实现，也可派 Orca worker（`orca orchestration worker-start`），TDD 与 `code-review` 纪律不变。
- 模型按宿主各读各的、不混用：Claude Code 读 `~/.claude/rules/pstack-models.md`，CodeBuddy 读 `~/.codebuddy/rules/pstack-models.md`。
  - 值为 `inherit-parent` / `auto` → 省略 `Agent` 的 `model`。
  - Orca 模型 ID（`group/...`、`opendesign/...`）→ 派 worker 时传 `worker-start --model <id>`。
  - 具体模型 ID 且工具 `model` 支持 → 传给 `Agent` 的 `model`；文件不存在或工具不支持 `model` → 省略。
