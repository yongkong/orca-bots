---
name: pstack-worker-brief
description: poteto 派 Orca worker / subagent前组装 kickoff/spec 的模板：最小必填骨架、按任务裁剪、公共段模板化，并把命中 playbook 的必做步骤写进 bar。不改 pstack 标准流程，worker.md 与 poteto-mode 仍是权威。
---

# pstack worker brief

## 何时用

用 `orca orchestration worker-start --spec-file …` 或给 Agent subagent写 kickoff 之前，按本文件组装 spec。本文件只管 poteto 怎么写 kickoff：不改动 `<pstack>` 下任何技能、playbook 或 `worker.md`，也不新增 playbook 之外的 gate。冲突时权威顺序：`<pstack>/skills/poteto-mode/worker.md` > `poteto-mode/SKILL.md` 与命中 playbook > 本模板。

## 为什么 bar 必须进 spec

`worker.md`：**The bar in your kickoff is the whole bar. Add no check, gate, sign-off or review round above it.**

- worker 只保证读 `worker.md` 和你的 kickoff；kickoff 没写进 bar 的，等于没要求。
- bar 写命中 playbook 的既有步骤 + owner 本批明令，逐条落成可勾选的验收；不额外加码，也不写成「use /architect, then /arena」式 skill 调用清单——playbook 已排好步骤，只有要推翻默认选择时才点名 skill。

## 核心规则

1. **第一行固定**：`Read <pstack>/skills/poteto-mode/worker.md before anything else.`（`<pstack>` 为 poteto 按 `skills/pstack-host/SKILL.md` 解析出的真实绝对路径）；随后给 `<pstack>/skills/poteto-mode/SKILL.md` 的绝对路径。
2. **五要素齐**（pstack 指南）：目标、完结检查（能判定通过/失败）、要看见的证据、你已经知道的、真正的约束。缺完结检查就补一个可判定的。
3. **公共段模板化，spec 只写本批 delta**：worktree、gate、迁移号规则、汇报格式、红线填占位符即可；单份尽量 ≤12KB，超了先怀疑把公共段又展开了一遍。
4. **口径写死**：未定口径给默认处置 + 「拿不准就停下、记入汇报，不自行拍板」；未核实的业务假设写「以你核对代码为准，汇报事实」。
5. **红线进 spec**：共享库、单例端口、不能碰的进程/目录、迁移号当前最大号——worker 看不到你脑子里的上下文。
6. **新 worker 默认**：新任务或修复轮默认起新 worker，落在同一 worktree，带原 brief 与上一轮报告；只有需要原 worker 手上的未提交改动、分支状态或仍在跑的进程时才续原 chat（如 `watch-pr` 的修复轮）。
7. **权限走审批、不要绕**：spec 里写死 worker 要跑的 gate/验证命令，减少审批点让自动化一次跑通；Local Windows 上的权限审批由协调者代批（owner 可覆盖），worker 不要用跳过权限的旗标、换命令或绕路硬跑；只有被明确拒绝或审批迟迟不到才停下汇报。
8. **并行要分开 worktree**：只有互不依赖的子任务才并行，且每个并行 worker 一个独立 worktree/分支（同一 worktree 并行会互相踩）；起法按 `orca skills get orchestration --reference parallel-start`：每份 spec 一个 `--spec-file`，一组最多约 4 个从一条 shell 命令同时起；有先后依赖的分阶段任务才共用 worktree 逐个起。

## 骨架（最小必填 + 按需段，按任务裁剪）

必填三项，任何 worker / subagent kickoff 都要有：

1. 第一行 `Read …worker.md…`；
2. `<pstack>/skills/poteto-mode/SKILL.md` 的绝对路径（subagent另加命中 playbook 的路径）；
3. 目标 + 范围 + bar（bar 按命中 playbook 写死）。

```markdown
Read <pstack>/skills/poteto-mode/worker.md before anything else.

Poteto-mode skill: <pstack>/skills/poteto-mode/SKILL.md
本批命中 playbook：<bug-fix | feature | investigation | prototype | perf-issue | …>

## 目标
<大白话复述 owner 目标 + 最小改动（in-your-own-words）：改完什么、对谁有什么用。与 PR 的 ## Why 首句同源。>

## 范围
<逐项任务：项号 / 文件:行号 / 接口 / 要观察到的行为 / 禁止顺手改的东西 / 迁移号（若有，先查 db/migration/ 最大号逐项分配）。>

<写码任务加「worktree与边界」：worktree路径与 Orca 选择器、分支、基线 SHA、开工先确认worktree存在（缺了停下汇报）、禁止动main checkout/改历史迁移/动其他分支/force-push/merge、结束 git status --short 空。>
<只读任务写：只读、不改代码；产出引用/证据与结论。>

## bar（按命中 playbook 写死；做不到在汇报写明原因，不得跳过不提）
<从下节「按 playbook 写 bar」取对应行，写成本批可勾选的验收；有测试gate就写命令、全绿才提交、基线测试数、日志落盘。>
```

按需段（有就写，没有就删）：

- **gate**：有可跑检查才写（命令、每项提交前完整跑、全绿才 commit、日志落盘、基线测试数）；只读/设计任务改写成证据要求。
- **汇报**：节奏按 owner/场景（每项即回或整批一次），写清格式（项号 / commit SHA / 改动文件数 / gate结果 / 证据路径 / 风险）；要落盘 report 才写路径。
- **环境备注**：只写 worker 不知道的项目事实（验证栈/端口/共享库/迁移号最大号/日志目录/常驻进程注意）。

## 按任务类型裁剪（常用四类）

| 任务类型 | 必写 | 可省 |
| --- | --- | --- |
| 写码：bug-fix / feature / refactor / perf-issue | 第一行、poteto-mode 路径、目标、worktree与边界、逐项任务（含迁移号）、gate、bar（复现/验证/TDD/PR）、汇报 | 环境备注（无特殊红线时）、独立 report 文件 |
| 只读：investigation / 审查 / 调研 | 第一行、poteto-mode 路径、目标、只读范围与「不改代码」、证据要求（引用 文件:行号/日志）、汇报 | worktree与边界、gate、commit / PR / babysit bar、迁移号 |
| prototype / 比稿 | 第一行、poteto-mode 路径、目标、要裁决的选择、候选与对比方式、证据（截图/视频/观察输出）、汇报 | gate（除非有）、commit / PR bar、迁移号 |
| 文档 / 口径类 | 第一行、poteto-mode 路径、目标、范围（只改哪些文档）、验收（写完的内容要点）、汇报 | gate（按需）、worktree与边界（按需） |

段落顺序可调、可合并；必填三项不能删；公共段只填占位符。

## 按 playbook 写 bar

- **bug-fix**（`playbooks/bug-fix.md`）：在匹配 surface 复现 → 二分/机制确认（runtime evidence）→ 规划并修 → 同 surface 验证（「inconclusive / 错 surface」不算过）→ 失败测试先于修复的 commit 顺序（tdd）→ Opening a PR（如授权）。
- **feature**（`playbooks/feature.md`）：trace 子系统 → architect 定形状 → 在匹配 surface 验证 → 拆小步有序 commit → Opening a PR（如授权）。
- **investigation**（`playbooks/investigation.md`）：只读、不改代码；产出带引用的解释或建议（Overview / Key Concepts / How It Works / Where Things Live / Gotchas，或带 tradeoffs 表的推荐）；无 PR、无 babysit。
- **prototype**（`playbooks/prototype.md`）：先定要裁决的选择；隔离 scratch 目录搭一次性原型（不进生产源码、不写测试）；同 surface 观察（视觉截图、行为/时序打印日志）；交候选 + 权衡 + 推荐 + scratch 路径，明确是一次性原型。
- **perf-issue**（`playbooks/perf-issue.md`）：先抓基线 trace 并过 benchmark-checklist → 按 trace 定位 → 修复后抓 post-fix trace 对比（inconclusive / 错 surface 不算过）→ PR 引用测量数字。
- 其它 playbook 照 `<pstack>/skills/poteto-mode/playbooks/<name>.md` 原步骤；不新增 playbook 之外的 gate。

## 相关元技能（可选，按需）

都是 poteto 自己接活/写 spec 时用的元技能（`disable-model-invocation`，直接读 `<pstack>/skills/<name>/SKILL.md` 照做），不是 playbook 步骤，不改标准流程：

- **`in-your-own-words`**（`<pstack>/skills/in-your-own-words/SKILL.md`）：用自己的话复述 owner 的目标和要解决的问题；复述结果直接当 spec 的「目标」段。零成本，每次接活都做。
- **`reframe`**（`<pstack>/skills/reframe/SKILL.md`）：owner 描述含糊、新领域、术语混乱，且要据此定 data shape / 命名 / 架构时，先用专业术语把问题说准（8–12 个术语、相邻领域类比、没提但该关心的、重写描述；每个链接要打开确认）。成本高；bug 修复批和报告已定位行号的任务不用；只用来对齐需求，不改 worker spec。
- **`sharpen`**（`<pstack>/skills/sharpen/SKILL.md`）：大活、新类型、跨边界或方向没底时，发 spec 前用它的四问过一遍整份 spec（见下）。

### sharpen 四问（只查漏不加码）

1. **本领域顶级专业人士会做什么、而 spec 没要求？** 只对照命中 playbook 查漏（TDD 两段式、真实应用验证、Opening a PR / Babysit 等）；漏了补进 bar，不发明新 gate。
2. **他们会从什么最原始的材料起步？** 给一手材料：报告/审查的 `文件:行号`、日志路径、`verify-*` 的 Feature Map、基线 SHA，别只给二手摘要。
3. **他们会用什么具体方法和工具？** gate 命令、verification skill、迁移号规则、`glab`、共享库红线写进 spec。
4. **除了你我之外，什么能证明结果是对的？** 外部证据写进验收：gate全绿、真实应用截图/视频/CLI 输出、失败测试先于修复的 git 历史。

能用实验裁决的实现分叉（数据形状、接口方案）→ 要求 worker 先做最小原型/实验再按观察推荐；实验裁决不了的产品偏好留给 owner。

红线：`worker.md` 的 "The bar in your kickoff is the whole bar" 仍然成立——sharpen 只用来查漏和给证据，不把「专家会多做的」擅自加成新检查、签收或评审轮；跑完只改 spec，不替代 poteto-mode 路由。

## 反模式（LYPT 前几批教训）

- 只写「按需读 poteto-mode / playbook」→ worker 只读 `worker.md`，`bug-fix.md`/`tdd` 一次没读，34 个提交全是「实现+测试」一个 commit，真实应用验证 0 次。
- 6 份 spec 10.7→44.6KB、公共段逐字重复 → 用本骨架，公共段只填占位符。
- 把未核实的业务假设当任务前提 → worker 花大段时间反复验证；写「以你核对代码为准」。
- 长gate/长轮询让 worker 前台 sleep → 长命令后台跑等回调；UI 验证的 dev server 后台跑，但别等它的后台 task 退出（否则 worker 变 idle）。
- 漏写共享库红线 → LYPT 示例：worktree `.claude/skills/verify-teacher/SKILL.md`（先读再动手）；联调栈单例 4070/4092/9370，不起第二份、不 kill 其它项目端口（4043/4090/9220、4053/9360）；与装机共用 `shine_teacher` 库，只读优先，写数据用 `verify-` 前缀并在 Cleanup 清理。
