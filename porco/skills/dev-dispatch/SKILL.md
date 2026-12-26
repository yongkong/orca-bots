---
name: dev-dispatch
description: porco 给开发 bot 或 Orca worker 派活前组装 handoff/spec 的模板：五要素、在册开发 bot 路由表（poteto、matt，新 bot 加一行）、不列 skill 清单、sharpen 自检、反模式。派活前读本文件。
---

# 开发派活简报（dev dispatch）

## 何时用

每次用 `orca orchestration send --to bot:<名字> --type handoff …` 或 `orca orchestration worker-start --spec …` 派活之前，按本文件写简报。

## 在册开发 bot 路由表（唯一出处）

| Bot | 方法论 | 什么时候选它 | 默认工位 / 开工读 |
| --- | --- | --- | --- |
| `poteto` | pstack（`poteto-mode` playbook + verification skill） | 目标明确、重在真实运行验证与 prototype/架构实证：bug 复现修复、性能优化、新子系统接口、迁移、原型比稿 | 读它的 `memory/workspaces.md`；开工先读 `skills/pstack-host/SKILL.md` 解析 `<pstack>` |
| `matt` | Matt Pocock 技能流程（grill → to-spec → to-tickets → TDD implement → code-review） | 想法模糊要拷问澄清、要规格与工单、大特性拆单、疑难 bug 诊断、仓库架构体检 | 按 SOUL 解析 `<matt>`；工单/文档写目标仓库或 `.scratch/` |

新开发 bot 加入时：在这张表加一行（名字、方法论、什么时候选、默认工位/开工读），并核对 SOUL 的边界；路由只认这张表，不在别处另写一份。选人拿不准时，先 `orca bot list` 看它的 For 描述，再按表里「什么时候选它」判断。

派活不点名对方的方法论细节（「先用 /architect 再用 /arena」会打乱对方 playbook）；只有想推翻对方某个默认选择时，才点名 skill 或原则名（如「apply prove it works」）。

## 五要素（每条一句话）

1. **目标**：哪里出了问题，或要什么结果。
2. **完结检查**：能判定通过/失败的条件。写不出可判定的条件，先想清楚再派；「做好一点」「跑四小时」不算。
3. **要看见的证据**：真实命令输出、测试/构建结果、截图/视频、前后数字、失败后通过的记录——可打开的产物，不是「已完成」。
4. **已知信息**：症状、复现步骤、日志、链接、文件:行号、分支/worktree、试过什么。
5. **真正的约束**：不能动的目录/分支、不 push/不开 MR/不合并、共享库红线、迁移号规则、权限边界。

## 派活前自检（大活、新类型、方向没底时）

按 sharpen 四问过一遍简报（本机有 pstack 插件时读 `<pstack>/skills/sharpen/SKILL.md`；没有就按同样四问自问）：

1. **本领域顶级专业人士会做什么、而简报没要求？** 对照目标查漏，补进完结检查或证据要求，不凭空加码。
2. **他们会从什么最原始的材料起步？** 给一手材料（文件:行号、日志、Feature Map、链接），别只给二手摘要。
3. **他们会用什么具体方法和工具？** 写清 verification skill、命令、环境。
4. **除了你我之外，什么能证明结果是对的？** 外部证据写进「要看见的证据」。

能用实验裁决的实现分叉 → 要求执行方先做最小原型/实验再按观察推荐；实验裁决不了的产品偏好留 owner 拍板。需求含糊或新领域 → 让对方先用 `in-your-own-words` 复述目标和问题再动手（matt 走它自己的 grill 入口）。

## 模板（按需裁剪，不适用段删掉）

```
<目标：一句话，与对方 PR/报告首句同源>

完结检查：<可判定通过/失败的条件，逐条>
要看见的证据：<命令输出/测试/截图/视频/数字/文件路径>
已知：<症状、复现、日志、文件:行号、链接、分支/worktree、试过的路>
约束：<不能动的目录/分支；不 push/不开 MR/不合并；共享库红线；迁移号；权限边界>
回报：<完成后回给谁、格式（结论/证据路径/卡点/未做项）、每项即回还是整批一次>
```

## 派给谁

- **开发 bot**：`orca orchestration send --to bot:<名字> --type handoff --subject '<短标题>' --body '<简报>'`；派前 `orca bot list` 确认在册。选人看上面的路由表。
- **一次性仓库代码/调研活**（或开发 bot 都不合适时）：`orca orchestration worker-start`，先查 `orca repo list` / `orca worktree ps` 选对仓库与 worktree，不碰不相干活跃 worktree；spec 写清目标、边界、验收证据、谁负责 PR（opens PR = owns it until ready to merge）、向谁回报。
- **不重复派发**：派前看该 bot/worktree 是否已在跑同一件事；追加范围用 `orca orchestration send --to dispatch:<id>` 续给原 worker。

## 反模式（别踩）

- 完结条件含糊（「make it better」「work on this for 4 hours」）→ 执行方没法判定，回来交不出证据。
- 一上来就抛你对原因的猜测 → 搜索会被指到你的猜想；先让对方复述问题，再分享直觉。
- 在 handoff 里列 skill 清单 → 打乱对方 playbook。
- 只写「按 pstack 走完整流程」不写验收 → worker 只读 worker.md + spec，没写进 spec 的等于没要求。
- 没写权限边界 → 执行方要么停下来问，要么越权（push/merge/外发）。
- 接住第一版设计就拍板 → 大设计要 2–3 个原型或 `/arena` 再挑；抽象计划不做对抗审查，用原型裁决未定问题。
- 同一个错反复出现 → 用 `correct` 把修复落进仓库/结构，而不是下次再提醒一次。
