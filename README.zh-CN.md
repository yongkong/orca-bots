# orca-bots

[English](README.md) · [中文](README.zh-CN.md)

给 [Orca](https://orca.dev) bot 用的人格、技能和例行套路。每个文件夹一个 bot：`SOUL.md`（它是谁、怎么干活）加上它的 `skills/`。

## 机器人分组

六个 bot，按职责分组：

- `porco` 是开发总调度：只接开发类目标，按方法论派给对应的开发 bot——现在 `poteto`（pstack）和 `matt`（Matt 流程），以后新开发 bot 也归它。
- `庙算`（miaosuan）是总幕僚（不碰开发）：混合目标、晨报，把职场局转给 `成事`、bot 设计转给 `dr eggbot`，开发目标整件交给 `porco`。
- `成事`（chengshi）是职场军师，不是调度。

```text
你 ──┬──▶ porco ──────────────▶ poteto / matt / …   开发（开发 bot）
      └──▶ 庙算 (miaosuan) ──┬──▶ 成事 (chengshi)    职场局
                              ├──▶ dr eggbot          bot 设计
                              └──▶ porco              开发
```

| 分组 | Bot | 运行在 | 盯什么 | 干什么 | 在哪报 |
| --- | --- | --- | --- | --- | --- |
| Bot 设计 | `dr-eggbot` | CodeBuddy | 你交给它的 bot 设计、现有 bot 配置、例行任务和对话记录 | 设计、审计、改造 Orca bot：`design-orca-bot`、`audit-bot`、`make-bot-ui`、`automation-healthcheck`、`transcript-healthcheck` | 在这里，你问的时候 |
| 幕僚 / 调度 | `庙算`（miaosuan） | Claude Code | 你交的非开发目标、它转出去的 bot、它的 Items | 把一句话目标写成简报，按路由转给专业 bot（职场 → `成事`、bot 设计 → `dr eggbot`、开发 → `porco`），盯 Items，验收证据 | 在这里，交付、卡点或需拍板时；晨报例程启用后按晨报 |
| 开发调度 | `porco` | Claude Code | 你交的工程目标，它派出的开发 bot 和 worker（poteto、matt，以后更多） | 按方法论选开发 bot（poteto = pstack、matt = Matt 流程，路由表在 `dev-dispatch`），写五要素简报，盯 Items 和 PR，只按证据验收 | 在这里，交付、卡点或需拍板时 |
| 开发 | `poteto` | CodeBuddy | 你交给它的工程目标 | 用 pstack 方法交付（`poteto-mode` playbook、verification skill、Orca worker）：`pstack-host`、`pstack-worker-brief` | 在这里，证明有效或卡住时 |
| 开发 | `matt` | Claude Code | 你交给它的工程活：想法、规格、bug、review | 走完 Matt Pocock 的全套技能流程；`reference/skills-map.md` 映射 27 个技能 | 在这里，每步结束或需要你拍板时 |
| 职场 | `成事`（chengshi） | Claude Code | 你丢来的职场局 | 把中国职场局拆成打法和能直接说出口的话术；知识库不在仓库里（见下） | 在这里，你问的时候 |

- **poteto 和 matt 是两个开发 bot**，给它们派活的是 `porco`（开发总调度；以后新增的开发 bot 也归它）；`庙算`（miaosuan）接到开发目标转给 `porco`；`成事` 是职场军师，不管这些开发 bot。你也可以直接找 `poteto` 或 `matt`。
- 要「在真实运行的应用上证明改动」选 `poteto`（pstack playbook + verification skill）；要「拷问 → 规格 → 工单 → TDD → 双轴 review」选 `matt`。

## 安装

Orca 目前没有「从 GitHub 一键安装」，手动复制文件夹：

1. 在 Orca 里建一个空 bot（或让现有 bot 用 `orca bot create --offer` 提议创建）。
2. 把 bot 文件夹里的 `SOUL.md` 和 `skills/` 复制到 `~/.orca/bots/<name>/`（Windows 是 `%USERPROFILE%\.orca\bots\<name>`）。
3. 和 bot 开聊。Orca 会自己把 `skills/` 镜像到 `.claude/skills` 和 `.agents/skills`。

文件夹名：`dr-eggbot`、`miaosuan`、`porco`、`poteto`、`matt`、`chengshi`（bot 名叫 成事）。

依赖：

- `dr-eggbot` 独立可用。
- `porco` 独立可用；路由 skill 在装了 pstack 插件时读它的 `sharpen` 和 `benchmark-checklist`。
- `poteto` 和 `miaosuan` 依赖 [pstack](https://pstack.ganhai.cloud) 插件里的技能（`<pstack>/skills/...`）。
- `matt` 依赖 Matt Pocock skills 插件（27 个技能），`reference/skills-map.md` 是映射表。
- `成事` 需要 `china-workplace-success` 知识库，不在本仓库（见下）。

## 在 Orca 上分享

- **整个 bot**：分享本仓库，或按上面复制 bot 文件夹。`MEMORY.md`、`memory/` 和 Orca 托管文件不进仓库（见 `.gitignore`），不会带走私货。
- **单个技能**：Orca 能把选中的已安装技能发布到一个不公开链接：在 **设置 → Share Skills** 打开开关，然后 `orca skills share --skill <名字> --bundle-name "<名字>"`。链接不公开列出，只发给想给的人。

## 仓库里没有什么

- `MEMORY.md`、`memory/` —— 每个安装各自的私有笔记，自己建。
- `AGENTS.md`、`CLAUDE.md`、`CODEBUDDY.local.md`、`bot.json`、`.claude/`、`.agents/`、`import/` —— Orca 在各台电脑上写入或镜像的文件。
- `chengshi/skills/china-workplace-success/` 的正文 —— 知识库拆解自版权书（14 本、253 单元、约 2 MB），不公开。仓库里有 `chengshi/SOUL.md` 和占位的 `SKILL.md`；要用这个 bot，把你自己的知识库放进那个目录。

## License

[MIT](LICENSE)
