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

## 2026-12-31 (UTC+8) · 用不变量检验大量操作组合 / Verify many action sequences with invariants

**补充来源 / Supporting sources:** Lauren Tan 与 Matt Palmer 的 2026 年 12 月 10 日[公开对谈](https://www.youtube.com/watch?v=7_kbBlaCQ9k&t=2177s)，约 36:17–37:54 的属性测试讨论。原视频页面无法直接读取完整内容，通过[带时间戳的公开转录](https://youtube2text.diguardia.org/v/software-factories-the-future-of-engineering-and-mindset-with-lauren-tan-7_kbBlaCQ9k)和[另一份公开转录](https://prepublish.ai/youtube-transcript/7_kbBlaCQ9k)核对语义；她提到的 [Bombadil 项目](https://github.com/antithesishq/bombadil)也明确支持界面属性测试。此处补录此前的对谈，不是今天的新演讲。 / This revisits the December 10 conversation, not a new talk today. The full original video was unavailable through direct access; two public transcripts corroborate the discussion, and the Bombadil repository confirms the tool's purpose.

### 中文

Lauren 在对谈中提出：除了让 AI 像用户一样手动走一遍界面，还可以定义必须恒成立的性质，使用自动化测试程序尝试大量不同输入与操作顺序。随机探索可能发现固定场景未覆盖的状态，但不能保证穷尽所有情况。

**Poteto 独立改编：** 先确定可判断对错的业务不变量，保留关键路径的固定测试，再让测试程序探索不同操作组合。记录随机种子、操作轨迹和失败状态，尽量缩减成能重复执行的反例；下一次修改前先重放。仅检查没有崩溃，不等于业务行为正确。

```text
请为[交互功能或程序]设计属性测试。
先用可观察的结果定义 3–5 条必须恒成立的业务性质，并列出不能被随机探索替代的关键场景。
在可控测试环境中生成有边界的输入和操作序列，包含空值、重复操作、切换和恢复等情况。
记录种子、操作轨迹、预期与实际结果；发现失败后尽量缩减并重放。
用故意破坏一条业务性质的版本验证测试确实能发现错误。
明确实际运行的范围与尚未覆盖的行为，不把无报错当成全部正确。
```

**项目实例（独立设计，尚未运行）：** 对离线提示词库，除了检查菜单没有漏项，还可以生成“搜索—切换语言—选择模板—编辑—切换回来—重置”等操作序列。验收性质包括：有匹配项时桌面与移动菜单的模板 ID 集合相同；编辑只影响当前语言和模板；重置恢复该模板原文而不破坏其他草稿。固定测试应包含第 14 个模板的扩展场景。明确记录实际覆盖的操作，不把模拟 DOM 或源代码检查视为真实浏览器测试。无需为了采用方法而安装某个指定工具。

### English

In the conversation, Tan discusses using automated property tests alongside human-like interaction with a product. Define conditions that should hold, then exercise many inputs and action sequences to explore states that fixed examples may miss. Random exploration is not a guarantee of exhaustive coverage.

**Independent Poteto adaptation:** Define observable business invariants, retain deterministic tests for critical journeys, and let a test runner explore varied action sequences. Record seeds, action traces and failing states; reduce failures to replayable counterexamples and replay them before subsequent changes. An absence of crashes is not proof of correct business behavior.

```text
Design property tests for [interactive feature or program].
Define 3–5 observable business invariants and list critical journeys that randomized exploration cannot replace.
In a controlled test environment, generate bounded inputs and action sequences, including empty values, repeated actions, switching and recovery.
Record seeds, action traces, expected and actual outcomes; minimize and replay failures where possible.
Deliberately break one invariant in a test variant to verify that the test detects the error.
Report what actually ran and which behaviors remain untested. Do not equate an error-free run with complete correctness.
```

**Project example (independent design, not yet executed):** For the offline prompt library, explore sequences such as search, switch language, select, edit, switch back and reset. Check that both menus contain the same item IDs when there are matches; editing affects only the current language and template; resetting restores that prompt without changing other drafts. Retain the fixed fourteenth-template expansion test. Record exercised actions, and distinguish a real-browser test from a simulated DOM or source inspection. The method does not require installing a particular tool.

## 2027-01-01 (UTC+8) · 让协调者验收建议，并保留人工抽查 / Verify delegated recommendations and retain human spot checks

**来源 / Sources:** Lauren Tan 在 2026-12-31 发布的 [提示词尝试](https://x.com/poteto/status/2138460115108057535)（02:19 UTC）、[关于项目协调者的补充解释](https://x.com/poteto/status/2138492315534790766)（04:27 UTC）及[代码抽查](https://x.com/poteto/status/2138537400406331705)（07:27 UTC）。X 原帖无法直接读取；通过[公开索引](https://tibopoteto.lol/feed?person=poteto)、[提示词镜像](https://lgtm.news/item/1696)及[公开回复镜像的检索结果](https://www.teapawt.net/poteto/with_replies)交叉核对。 / Direct X access was unavailable; the public index and mirror results corroborate the posts.

### 中文

Lauren 最近尝试用更强烈的措辞追问 AI 对建议的把握。她随后解释，这只是让项目协调者在转呈其他 Agent 的方案之前先做调查的一种简写。另一个回复中，她介绍了自己的代码审查习惯：从 PR 或主分支中抽查文件，具体关注位置取决于项目特点与经验，没有固定比例。两条建议都不意味着自报信心或抽查足以证明质量。

**Poteto 独立改编：** 将协调者设为建议的验收者，而不是结果的转发者。对重要建议，要求协调者核验原始证据、比较备选方案、注明未验证的假设；保留人对关键或高风险改动的检查，并用定期抽查寻找自动化规则遗漏的错误。抽查发现的重复错误再转化为正反例和可执行检查。

```text
你负责汇总其他 Agent 对[项目问题]的建议。
在推荐任何方案之前，自行核对决定性的证据和约束，提出一个可能推翻它的反例，并比较最强的备选方案。
把已核验事实、待验证假设、风险和你的推荐理由分开。
如果证据不足，先提出最小验证步骤，不要用自报置信度替代证据。
标出需要人检查的高风险改动；如果发现重复问题，留下可重放的失败案例。
```

**适用场景：** 多 Agent 代码审查、研究方案选择或自动化维护。抽查发现问题不代表其他未抽查内容正确，也不能代替关键路径的完整测试。上述提示词为独立改编，尚未完成模型行为对照测试。

### English

Tan described trying forceful wording to challenge an agent's commitment to its recommendations. Her follow-up explained that she uses it as shorthand for asking a project coordinator to investigate proposals from other agents before presenting them. In a separate reply she described sampling files in pull requests or on main, with attention guided by knowledge of the codebase rather than a fixed pattern. Neither reported practice establishes that self-reported certainty or sampling alone proves quality.

**Independent Poteto adaptation:** Make the coordinator responsible for accepting recommendations, not merely relaying them. For consequential decisions, check original evidence, compare alternatives and identify unverified assumptions. Retain human review of consequential changes and sample for gaps in automated checks. Convert recurring failures into replayable examples and executable checks.

```text
You are coordinating other agents' recommendations for [project problem].
Before recommending a proposal, independently check the decisive evidence and constraints, look for a counterexample, and compare the strongest alternative.
Separate verified facts, untested assumptions, risks and reasons for your recommendation.
When evidence is insufficient, propose the smallest useful verification step. Do not substitute self-reported confidence for evidence.
Flag high-risk changes for human review; preserve replayable failures when a problem recurs.
```

**When to use it:** Multi-agent code review, research decisions, and automated maintenance. A spot check cannot establish correctness of unsampled work or replace critical-path tests. The adaptation has not yet undergone comparative model-behavior testing.

## 2027-01-02 (UTC+8) · 用硬件性能上界指导优化 / Optimize against a hardware-derived bound

**来源 / Sources:** Lauren Tan 的[性能优化提示词](https://x.com/poteto/status/2139142978375463208)（2027-01-01 23:33 UTC，即北京时间 1 月 2 日 07:33）。X 原帖无法直接读取；通过 [Tech Twitter 的原帖镜像](https://www.techtwitter.com/tweet/aa326df0-de1c-42ca-b716-289c29c9f5bc)和 [ProdClub 公开索引](https://prodclub.ai/radar/news)交叉核对正文及时间。/ Direct X access was unavailable; the two public mirrors corroborate the post, and the original post ID encodes its UTC timestamp.

### 中文

Lauren 刚分享了两条偏性能工程的提示词：定位根因而非停留在绕过问题的手段；对真正的热路径，先根据硬件能力估算可达到的性能，再反复优化，只保留有实际测量收益的改动。非热点的普通修复则保持简单。这是她报告的个人使用偏好，并非证明某一模型或提示词必然带来性能提升。

**Poteto 独立改编：** 将已有的挑战性目标变成有依据的性能目标。先测代表性负载并确定瓶颈，再分别估计计算、访存或其他资源约束下的上界，解释理论峰值与实际可达性能的差距。逐项实验、保留正确性和稳定性验收；缓存可能是合理的算法优化，超时、资源限制也可能是必要的安全与可靠性保障，不能为了跑分随意去掉。

```text
请优化 [已确认的热路径]，保持 [正确性、精度、资源及稳定性约束] 不变。
在相同硬件、输入形状、数据类型与运行条件下测量基线，定位最主要的性能瓶颈。
根据计算峰值、有效内存带宽、数据搬运量或其他适用约束，给出有单位的性能上界或延迟下界，列出假设和不能达到理论值的原因。
优先针对根因做最小的独立实验，先预测收益，再用多次测量和正确性测试验证；只保留有可重复收益的修改。
不要为了跑分削弱必要的超时、资源限制或安全机制。非热点修复保持简单。
报告基线、修改后结果、理论界限、实际测量条件与剩余差距。无法运行时，只提供分析和测试计划，不虚构收益。
```

**示例（计算演示，非实测）：** FP32 向量加法每项读取两个 4 字节元素并写出一个 4 字节元素。假设 100 万项、无额外内存流量、有效带宽 600 GB/s，则仅数据搬运的理想耗时约 20 μs。若假设基线为 40 μs，其时间是该理想下界的两倍；不能据此承诺一定获得 2 倍加速。还要测量实际流量、缓存命中、启动开销和不同输入规模。这个做法可独立于任何指定模型使用，提示词本身尚未完成模型行为对照测试。

### English

Tan shared a performance-oriented prompting approach: address underlying causes rather than settling for superficial fixes, derive a target from hardware capabilities on genuine hot paths, and retain optimizations only when measurements support them. Keep ordinary fixes outside hot paths straightforward. This describes her reported practice, not proof that any particular model or prompt produces speedups.

**Independent Poteto adaptation:** Ground an ambitious target in an observable limit. Profile representative workloads, estimate relevant compute or data-movement bounds, and explain the gap between theoretical and attainable performance. Isolate experiments and preserve correctness and reliability. Caching can be a legitimate algorithmic optimization; timeouts and resource limits can be essential safeguards. Do not remove them simply to improve a benchmark.

```text
Optimize [confirmed hot path] while preserving [correctness, accuracy, resource and reliability constraints].
Measure a baseline under the same hardware, input shapes, data types and run conditions; identify the dominant bottleneck.
Estimate a performance upper bound or latency lower bound with units using peak compute, effective memory bandwidth, traffic or other applicable constraints. State the assumptions and why the theoretical limit may be unattainable.
Run small, independent experiments targeting the root cause. Predict the gain, then verify it with repeated measurements and correctness tests; retain reproducible improvements only.
Do not weaken essential timeouts, resource limits or safety mechanisms for scores. Keep cold-path fixes simple.
Report the baseline, measured result, bound, measurement conditions and remaining gap. If execution is unavailable, provide the analysis and test plan, not fabricated results.
```

**Example (illustrative calculation, not a benchmark):** FP32 vector addition reads two 4-byte elements and writes one 4-byte element per result. Assuming one million elements, no extra traffic and an effective bandwidth of 600 GB/s, ideal data movement alone takes about 20 μs. A hypothetical 40 μs baseline is twice that lower bound, not a guarantee of a 2× speedup. Measure actual traffic, cache behavior, launch overhead and different input sizes. The approach is model-independent; the adapted prompt has not yet undergone comparative model-behavior testing.

