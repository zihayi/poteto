# Poteto · 方法更新 / Method updates

[简体中文首页](../README.md) · [English home](../README.en.md)

这里持续整理 Lauren Tan（[@poteto](https://x.com/poteto)）关于 AI 协作的公开建议。新增内容按发布日期归档，区分本人的观点、Poteto 的独立改编与尚未验证的效果。来这里找新方法，稳定的通用提示词仍在[使用指南](guide.zh-CN.md)。

This log tracks Lauren Tan's public advice on working with AI. Entries distinguish her observations from our independent adaptations and unverified outcomes. The [guide](guide.en.md) remains the stable prompt collection.

## 2026-12-29 (UTC+8) · 用三类长期约束组织 AI 项目 / Three durable inputs for AI projects

**来源 / Sources:** [三项技能 / Three skills](https://x.com/poteto/status/2137630422595231887)（2026-12-28 19:23 UTC）；[提前检查 / Shift left](https://x.com/poteto/status/2137671948754923576)；[项目实践 / Project practice](https://x.com/poteto/status/2137749795133354178)。原帖直连未能读取，内容通过[公开镜像](https://www.teapawt.org/poteto/status/2137630422595231887)及[独立公开索引](https://tibopoteto.lol/feed)交叉核对。后两条补充了她自己的工作方式，不代表普遍适用的效果已验证。 / Direct X access was unavailable; the public post mirror and independent index corroborate the attribution. The follow-ups describe her own workflow, not independently established general effectiveness.

### 中文

Lauren 最近分享了三种正在使用的技能：将设计取舍写成长期原则、为项目及子系统明确成功标准，以及用实际证据评估新想法。她认为这可能让 AI 更自主地决策，但在初期仍需要人参与定义原则和目标，并持续评价结果。她也提到尽早把规则变成机械化检查，而不是不断累积文字指令。

**Poteto 的独立改编（不是 Lauren 的原提示词）：**

1. **设计原则（Design principles）**：明确每次做决定时不能牺牲的东西、发生冲突时的优先级，并记录例外。
2. **项目目标（Project goals）**：说明全局目标与子系统指标，区分基线、目标和已完成的实测结果。
3. **实证研究（Empirical research）**：让新方案接受原则、目标及证据的检验；不满足时找反例或设计最小实验。

可以直接试：

```text
我正在做[项目]。先帮助我建立三份简短的长期项目说明：
1. 设计原则：哪些约束必须保留？冲突时怎么取舍？哪些例外要我决定？
2. 项目目标：项目和子系统分别怎样算做好？基线、目标和验收方式是什么？
3. 实证研究：面对新需求，如何按原则与目标比较方案，并通过原始数据或小实验检验？
先问我一个真正会影响决定的问题。信息足够后给出草案，不擅自执行。
把能自动检查的约束与需要人判断的原则分开；给出一个正常案例和一个会违反原则的反例。
```

**适用场景：** 例如做一个长期维护的资料搜索工具，可以要求每条结果保留原始出处，避免重复记录，先用一组已知正确和错误的来源检验流程，再考虑自动化。关于覆盖率、正确率和节省时间的实际效果必须测量，不能从帖子直接推导。不要为了减少技能数量而删掉仍然有用的工作流。

### English

Lauren describes three skills she has been using: persistent decision criteria, project and subsystem success measures, and evidence-based evaluation of new ideas. She expects these foundations to make agents more autonomous as people refine and evaluate them. Her follow-ups favor moving enforceable constraints into early, mechanical checks instead of accumulating textual instructions.

**Independent Poteto adaptation (not Lauren's original prompt):**

1. **Design principles:** Record non-negotiable constraints, trade-off priorities, and exceptions.
2. **Project goals:** Define observable success for the project and its subsystems; distinguish baselines, targets, and measured outcomes.
3. **Empirical research:** Test proposed changes against the principles, goals, and evidence. Seek counterexamples or a minimal experiment when necessary.

Try this prompt:

```text
I'm working on [project]. Help me draft three short, durable project documents:
1. Design principles: What must remain true? How should trade-offs be decided? Which exceptions need my judgment?
2. Project goals: What counts as success for the project and each subsystem? What are the baseline, targets, and acceptance checks?
3. Empirical research: How should new requests be evaluated against those principles and goals using original evidence or a small experiment?
Ask me one question that would materially change a decision. Draft the documents when you have enough information; don't execute the project yet.
Separate constraints we can check automatically from choices that require human judgment. Include one normal case and one counterexample that violates a principle.
```

**When to use it:** For a long-running source search tool, require original links and deduplication, then test against known good and bad sources before automating. Measure coverage, correctness and time savings instead of assuming the benefits. Keep existing workflows where they remain useful.

## 2026-12-30 (UTC+8) · 把反复纠错变成可执行约束 / Turn repeated corrections into executable checks

**补充来源 / Supporting sources:** Lauren Tan 的 2026 年 11 月演讲 [All Code Is Slop (Except Mine)](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine)，约 2:07、9:28、10:36 和 15:31；她在 [12 月 27 日的 X 帖子](https://x.com/poteto/status/2137233394681676249)重新分享了演讲（X 无法直接读取，[公开镜像](https://www.teapawt.org/poteto/status/2137233394681676249)显示同一视频）。另见 [pstack 的评估流程](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/eval.md) 中的基线与负对照。本条是对 2026-12-29 提前检查方法的补充，而不是新发表的演讲或全新技能。 / This revisits Tan's November 2026 talk, reshared on December 27, and supplements the previous entry's early-check principle; it is not a newly released talk or a new skill. Direct X access was unavailable; the public mirror links the same video.

### 中文

Lauren 的工程实践将常见错误优先交给接口设计、自动检查和实际运行验证，文字规则保留给仍需判断的情况。她建议先建立可反馈、可验证的工作循环，再进一步自动化。团队效果为其自述，并不意味着所有项目都应删除注释或取消人工审查。

**Poteto 独立改编：** 当 AI 重复犯相同错误时，先写出能稳定复现的失败案例。如果能通过结构设计消除错误，就优先修改结构；否则添加最小、可重复的检查。检查既要拦下坏输入，也要允许原有正常用法。

```text
这里有一个重复出现的问题：[真实失败案例]。
先明确必须始终成立的条件，并在当前版本复现失败。
比较从结构上消除错误和增加自动检查两种方式，推荐最小可行改动。
用同一输入比较修改前后；正常案例必须通过，故意破坏条件的反例必须失败。
如果是交互功能，实际运行并验证用户操作，而不只检查源代码。
列出实测结果、验证范围以及仍需人工判断的例外；不要仅凭新增说明声称问题已解决。
```

**项目实例（独立分析）：** 在当前离线提示词库中，搜索和计数随模板总数变化，但导航分组的结束索引固定为 13。新增第 14 个场景可能造成它可被搜索却不出现在桌面或移动导航中。针对这种风险，先让分组与数据保持一致，再测试双语、搜索、导航与故意漏项的反例。当前已通过源代码检查定位这一扩展风险，尚未发布修复或完成真实浏览器验证。

### English

Tan favors preventing common errors through API design, automated checks and runtime evidence, reserving written guidance for decisions that still need judgment. She recommends improving the feedback and verification loop before automating it. Her team's reported experience does not mean every project should delete comments or remove human review.

**Independent Poteto adaptation:** Start with a reproducible failure when an agent makes the same mistake repeatedly. If a structural change can prevent it, prefer that; otherwise add a small repeatable check. The check should reject the bad case without breaking legitimate use.

```text
This problem keeps recurring: [real failure case].
Define the invariant and reproduce the failure on the current version first.
Compare preventing the error by design with adding an automated check. Recommend the smallest viable change.
Compare before and after on the same inputs: a valid case must pass and a deliberately broken case must fail.
For interactive features, run the application and verify the user action, not just the source code.
Report measured results, the scope of verification, and exceptions that still need human judgment. Don't claim success from a new instruction alone.
```

**Project example (independent analysis):** In the current offline library, search and the counter follow the number of items, but the navigation grouping ends at a fixed index of 13. A fourteenth combination could be searchable but absent from desktop and mobile navigation. Make grouping consistent with the data, then check both languages, search, navigation and a deliberately omitted item. Source inspection establishes the expansion risk; no fix has been published and real-browser verification remains outstanding.
