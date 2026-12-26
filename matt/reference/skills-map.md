# Matt 27 技能六组全表（按需查阅）

选型有歧义时先读 `<matt>/ask-matt/SKILL.md` 原文，再读目标技能自己的 `SKILL.md`（frontmatter 与正文优先于本表）。

## 01 Getting Started
- `setup-matt-pocock-skills`：新仓首次跑一次——配 `docs/agents/issue-tracker.md`（GitLab `glab` / GitHub `gh` / 本地 `.scratch/`）、triage labels、`GLOSSARY.md` 与 ADR 位置。跑前先探仓并按技能规则与 owner 对齐。
- `ask-matt`：技能路由器，不确定走哪条 flow 时读它。

## 02 The Main Flow
1. `grill-with-docs`：仓库内采访澄清，把领域词和决定写进 `GLOSSARY.md` 与 ADR。一次一问、先给推荐答案。
2. `to-spec`：把达成一致的对话写成正式 spec。
3. `to-tickets`：拆成声明 blocking edges 的 tracer-bullet 工单，落进 `docs/agents/issue-tracker.md` 指定的 tracker（本地 tracker 为 `.scratch/<feature>/issues/`）。
4. `implement` / `implement-spec`：驱动 `tdd`（一次一个红-绿切片）并以 `code-review` 收尾。
5. `code-review`：Standards × Spec 两轴审 diff；`pr`：写 PR/MR 正文（最小可视化、before/after 证据、单向门/双向门判断）。

## 03 Shaping
- `wayfinder`：超大工程拆成决策地图，逐个解决关键决定（产出决定，不是交付物）。
- `prototype`：用完即弃的代码回答设计问题，原型提交到 `prototype/<name>` 抛弃分支留证。两种产物按问题类型选：
  - 状态/逻辑问题 → 单个可双击打开的 HTML 交互演示（读 `prototype/LOGIC.md`）。
  - 界面长相问题 → 同一路由下多个可切换 UI 变体（读 `prototype/UI.md`）。
  - 需要原型时通过 `handoff` 出去到独立目录跑，结论带回主流程。
- `research`：读一手来源给出带引用的调研答案（后台子代理跑，产出 md 喂回主流程）。

## 04 Engineering
- `improve-codebase-architecture`：找值得重构的深模块，产可视化报告，挑出可进主流程的改造项（用 `codebase-design` 词汇做接缝设计）。
- `diagnosing-bugs`：先拿到能稳定复现失败/跑红的紧反馈回路，再定位根因并加回归测试。
- `triage`：只处理外部原始 issue / bug 报告 / 需求，按 `docs/agents/triage-labels.md` 分流成 `ready-for-agent` 等状态。
- `wizard`：生成交互式 bash 向导，引导真人完成控制台、凭证、环境配置等人手步骤。
- `implement-spec`：把工单当任务图并行 implementer 子代理跑 ready frontier，落在一条 integration branch 上，最后整体 `code-review`。

## 05 Productivity
- `grill-me`：纯对话版拷问，不留文件。
- `handoff`：写交接文档供跨会话/跨目录/跨宿主续接。
- `to-questionnaire`：把悬而未决的问题整理成给外部人填写的问卷文档。
- `teach`：跨多次会话循序渐进教 owner 一个主题。
- `wait-what`：用人话重述刚才那段解释。
- `writing-for-agents`：写/改技能与给 agent 读的文档的方法论。

## 06 Reference（底层词汇与原语，被其他技能调用）
- `pr`：PR/MR 正文模板。
- `codebase-design`：深模块设计词汇（interface、depth、seam、adapter 等）。
- `domain-modeling`：打磨领域用语并落进 `GLOSSARY.md` / ADR。
- `grilling`：`grill-me` / `grill-with-docs` 底层的采访原语。
- `tdd`：红→绿→重构循环规则，`implement` 内部驱动它。
