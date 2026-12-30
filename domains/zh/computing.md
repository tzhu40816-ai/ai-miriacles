<!-- 本文件由 scripts/build-docs.mjs 从 data/events.json 自动生成，请勿手工修改。 / Auto-generated from data/events.json; do not edit by hand. -->

# 算法与软件：AI 解决的问题

共 72 条 · [← 返回 README](../../README.md)

#### 1959｜能不能写出一个与具体领域无关、通用的解题程序？

Newell、Shaw 和 Simon 的通用问题求解器（GPS）把“手段—目的分析”形式化，用同一套方法解决逻辑证明、河内塔等不同类型的问题。

> **边界：** 只对结构清晰、定义明确的问题有效。

*General Problem Solver*　来源：[Wikipedia](https://en.wikipedia.org/wiki/General_Problem_Solver) (资料)

#### 1980｜复杂的计算机订单配置，能不能交给程序自动完成？

DEC 公司的专家系统 XCON 自动配置 VAX 计算机订单，据报道每年为公司节省数千万美元。

*XCON (R1)*　来源：[Wikipedia](https://en.wikipedia.org/wiki/Xcon) (资料)

#### 2006-03-22｜计算机自己“进化”出来的天线，能不能好到真的被送上太空？

NASA 用进化算法设计的 X 波段天线形状怪异但满足任务要求，随 ST5 卫星发射升空，是第一个飞上太空的计算机进化设计硬件。

*Evolutionary algorithm (NASA Ames)*　来源：[Wikipedia](https://en.wikipedia.org/wiki/Evolved_antenna) (资料)

#### 2021-06-09｜芯片布局能不能交给 AI，在几小时内完成工程师几周的工作？

谷歌称其强化学习方法在 6 小时内生成的芯片布局与人类专家相当或更好，并用于 TPU 的设计。

> **边界：** 方法的有效性和可复现性受到学术界的质疑和争论。

*Deep RL (Google)*　来源：[Nature 2021](https://doi.org/10.1038/s41586-021-03544-w) (论文)

#### 2022-10-05｜矩阵乘法还能更快吗？

AlphaTensor 找到了 4×4 矩阵在模 2 运算下只需 47 次乘法的算法，打破了 Strassen 方法 50 多年来的纪录。

> **边界：** 这一改进只在模 2 运算下成立。

*AlphaTensor*　来源：[Nature 2022](https://doi.org/10.1038/s41586-022-05172-4) (论文)

#### 2022-12-08｜AI 能不能解决需要理解题意、设计算法的编程竞赛题？

AlphaCode 在 Codeforces 模拟比赛中排名约在参赛者的前 54%，达到中等人类选手水平。

*AlphaCode*　来源：[Science 2022](https://doi.org/10.1126/science.abq1158) (论文)

#### 2023-06-07｜被优化了几十年的基础排序代码，还能更快吗？

AlphaDev 找到了更快的短序列排序汇编程序，已被合并进 LLVM 的 C++ 标准库。

*AlphaDev*　来源：[Nature 2023](https://doi.org/10.1038/s41586-023-06004-9) (论文)

#### 2024-10-08｜机器学习的基础性发现，算不算诺贝尔奖级别的物理学贡献？

2024 年诺贝尔物理学奖授予 John Hopfield 和 Geoffrey Hinton，以表彰他们“使人工神经网络机器学习成为可能的基础性发现和发明”。

*Hopfield networks / Boltzmann machines*　来源：[Nobel Prize](https://www.nobelprize.org/prizes/physics/2024/press-release/) (官方)

#### 2024-11-01｜AI 能不能自己在真实软件里发现此前未知的安全漏洞？

谷歌的 Big Sleep 智能体在广泛使用的数据库 SQLite 发布前，发现了一个此前未知的可利用漏洞（栈缓冲区下溢），开发者当天修复。

*Big Sleep (Google)*　来源：[Google Project Zero](https://googleprojectzero.blogspot.com/2024/10/from-naptime-to-big-sleep.html) (官方)

#### 2025-03-12｜完全由 AI 写出的研究论文，能不能通过学术会议的同行评审？

Sakana AI 称，其 AI Scientist 生成的 3 篇论文中有 1 篇在 ICLR 2025 的一个研讨会上得到高于接收线的评审分数（平均 6.33）。

> **边界：** 只是研讨会，接收门槛低于主会；人类挑选了提交的论文，论文在评审后按约定撤回，作者自己的评审认为三篇都达不到主会水平。

*The AI Scientist-v2 (Sakana AI)*　来源：[Sakana AI](https://sakana.ai/ai-scientist-first-publication/) (官方)

#### 2025-08-08｜AI 系统能不能自动发现并修复开源软件里的漏洞？

DARPA 的 AI 网络挑战赛决赛中，参赛系统在 63 个人为植入的漏洞里找到 54 个、修复 43 个；还发现了 18 个真实的、此前未被发现的漏洞，其中 11 个给出了补丁。

> **边界：** 来自竞赛评分，不直接等于真实世界表现；真实漏洞仍在负责任披露流程中。

*AIxCC finalists (Team Atlanta et al.)*　来源：[DARPA](https://darpa.mil/news/2025/aixcc-results) (官方)

#### 2025-09｜在世界大学生程序设计竞赛总决赛的题目上，AI 能不能超过人类队伍？

OpenAI 称其系统做对了全部 12 道题，Google DeepMind 的 Gemini 2.5 Deep Think 做对 10 道（包括一道没有任何人类队伍解出的题）；最好的人类队伍解出 11 道。

> **边界：** 成绩由公司发布，且按公司的说法在与学生相同的条件下完成。

*OpenAI models; Gemini 2.5 Deep Think*　来源：[The Decoder](https://the-decoder.com/openai-outperforms-humans-and-google-at-the-worlds-top-collegiate-programming-contest/) (报道) · [TechRepublic](https://www.techrepublic.com/article/openai-deepmind-icpc-2025-results/) (报道)

#### 2026-04｜AI 能不能在所有主流操作系统和浏览器里，找到成千上万个此前未知的高危漏洞？

Anthropic 称 Claude Mythos Preview 发现了数千个高危漏洞，包括一个存在了 27 年的 OpenBSD 远程崩溃漏洞、一个自动化测试一直没发现的 FFmpeg 漏洞，以及把多个 Linux 内核漏洞串联起来取得系统控制的方法；该模型不公开发布，只向 40 多家机构开放，用于修补软件。

> **边界：** 以上均为发布方的说法，尚无独立核验；Anthropic 承诺在 90 天内公布已修复漏洞的情况。

*Claude Mythos Preview (Project Glasswing)*　来源：[Anthropic](https://www.anthropic.com/glasswing) (官方) · [Anthropic red team](https://red.anthropic.com/2026/mythos-preview/) (官方) · [CyberInsider](https://cyberinsider.com/anthropic-launches-project-glasswing-after-its-new-ai-model-finds-thousands-of-zero-day-flaws/) (报道)

#### 2026-05-07｜一年之后，AlphaEvolve 在数学、芯片、软件和科学里实际帮上了什么忙？

DeepMind 称 AlphaEvolve 帮助改进了旅行商问题和 Ramsey 数的下界、参与设计新一代 TPU、把 Spanner 的写放大降低 20%，并把 DeepConsensus 的变异检测错误减少 30%。

> **边界：** 发布方汇总的数字，未逐项核验。

*AlphaEvolve*　来源：[Google DeepMind](https://deepmind.google/blog/alphaevolve-impact/) (官方)

#### 2026-07-22｜可拆分流总能转成不可拆分流，同时让拥塞和成本都有界吗？（Dinitz–Garg–Goemans 猜想）

Dmitry Rybin 在 X 上称，GPT-5.6 Pro 用四条简短的提示给出了反例：一个小图里分数流的成本是 58，而所有满足拥塞要求的不可拆分路由成本至少为 60。

> **边界：** 目前没有论文；介绍这一结果的页面没有找到对该具体图的独立重建，只提到有研究者核对了算术。该页面称，这不会直接改变实际网络路由，主要是理论上的界限。

*GPT-5.6 Pro (with Dmitry Rybin)*　来源：[DataCamp](https://www.datacamp.com/blog/gpt-5-6-dinitz-garg-goemans-conjecture) (报道)

#### 2026-08-01｜格上的最近向量问题，能近似到多好？（与后量子密码有关）

OpenAI 称 Astra 证明了欧氏最近向量问题在多项式因子内近似是 NP 难的。

> **边界：** 发布方主张；OpenAI 的页面未提外部专家评审。

*OpenAI Astra (unreleased)*　来源：[OpenAI](https://openai.com/index/ten-advances-in-mathematics/) (官方)

#### 2026-08-01｜计算矩阵的积和式（permanent），算术电路至少需要多大？

OpenAI 称 Astra 为用算术电路和算术公式计算积和式给出了新的下界，其中算术公式的下界为 n⁴/log n 量级。

> **边界：** 发布方主张；OpenAI 的页面未提外部专家评审。

*OpenAI Astra (unreleased)*　来源：[OpenAI](https://openai.com/index/ten-advances-in-mathematics/) (官方)

#### 2026-08-01｜两人量子博弈重复多次后，获胜概率能不能指数衰减？（量子并行重复）

OpenAI 称 Astra 证明了一般两人量子博弈的指数并行重复定理。

> **边界：** 发布方主张；OpenAI 的页面未提外部专家评审。

*OpenAI Astra (unreleased)*　来源：[OpenAI](https://openai.com/index/ten-advances-in-mathematics/) (官方)

#### 2026-10-06｜两个大矩阵相乘的理论复杂度指数，能压到 2.25 吗？

OpenAI 发布了复数域上矩阵乘法指数不超过 9/4 的理论论证和 Lean 形式化。10 月 20 日，Rafael Pass 提交预印本，给出了达到相同上界的构造性证明。

> **边界：** 上界衡量的是大规模时的精确算术运算量。实际运行速度取决于矩阵规模、常数和实现。 11 月 24 日，OpenAI 进一步宣称在任意域上的形式算术电路模型中，方阵乘法的指数恰好是 9/4，并发布了相应 Lean 材料。该新增下界按发布方主张记录。

*OpenAI research model*　来源：[OpenAI results and proof index](https://github.com/openai/math/blob/main/overview.tex) (官方) · [Rafael Pass’s constructive preprint](https://arxiv.org/abs/2610.28627) (论文) · [November 24 lower bound and formalization scope](https://github.com/openai/math/blob/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/README.md) (论文)

#### 2026-10-16｜NIST 椭圆曲线参数的随机种子，当年究竟是怎样生成的？

Anthropic 报告，Claude 识别出多条 NIST 与 ANSI 曲线种子的生成规律，并公开了可复现这些参数的代码，为长期的参数来源疑问提供了解释。

> **边界：** 这是参数来源的解释，不是破解 ECDSA；部分种子、基点来源及筛选标准仍未解释。

*Claude internal research model*　来源：[Anthropic](https://www.anthropic.com/research/ecdsa-curve-origins) (官方)

#### 2026-10-22｜成熟开源软件的测试入口，能不能进一步得到机器检查的不崩溃证明？

Anthropic 与 Theorem 报告，Claude 为 123 个 OSS-Fuzz 开源库的 239 个入口生成了 Rocq 证明，并在求证过程中发现和修复缺陷。

> **边界：** 证明依赖形式模型与检查器，限指定 RISC-V/Linux、单线程和输入大小等条件，不表示整个软件没有任何漏洞。

*Claude + Theorem + Rocq*　来源：[Anthropic / Theorem](https://www.anthropic.com/research/formal-verification) (官方)

#### 2026-10-26｜关于 3-SAT 难度的指数时间假设，能被推翻吗？

OpenAI 称模型否定了 ETH，公开证明材料，并由外部专家组织审查与解读。

> **边界：** 发布方主张，仍需独立核验；不能由此宣布已解决 P 与 NP 问题。

*OpenAI internal model*　来源：[OpenAI](https://openai.com/index/building-scientific-understanding-with-academic-communities/) (官方) · [AI-produced manuscript](https://github.com/openai/math/blob/main/preprints/The-Exponential-Time-Hypothesis-is-False-October-25-2026/paper.pdf) (论文)

#### 2026-11-06｜量子算法的判断结果，在大多数输入上能由经典算法高效逼近吗？（Aaronson–Ambainis 猜想）

David Turturean 用搭载未公开 Anthropic 模型的研究系统找到了证明，并公布 Lean 形式化。独立研究者随后发表证明解读，猜想提出者 Scott Aaronson 也公开表示相信证明正确。

> **边界：** 结论适用于查询模型和均匀随机输入。对大多数输入，经典算法只需多项式级的查询数来逼近量子算法的接受概率。

*Physical Superintelligence + Anthropic research model*　来源：[David Turturean’s preprint and Lean materials](https://arxiv.org/abs/2611.09773) (论文) · [Independent proof exposition](https://arxiv.org/abs/2611.11626) (论文) · [Scott Aaronson’s response](https://scottaaronson.blog/?p=10295) (资料)

#### 2026-11-23｜多项式族的验证与计算，是否需要不同规模的算术电路？（VP 与 VNP）

Anthropic 与 OpenAI 分别公开了 VP ≠ VNP 的证明主张和 Lean 材料，称在任意域上存在无法用多项式规模算术电路计算的显式 VNP 多项式族。Carlos Toledo 随后公布了对 Anthropic 形式化定理的外部机器复核。

> **边界：** VP 与 VNP 属于代数复杂性理论，通常的 P 与 NP 问题仍开放。外部复核覆盖公开的形式化定理，论文的更广范围仍待专家审读。

*Anthropic research Claude / OpenAI research model*　来源：[Anthropic manuscript and Lean](https://github.com/anthropics/formal-math/blob/main/vp-vnp/README.md) (论文) · [OpenAI manuscript and Lean](https://github.com/openai/math/blob/main/preprints/VP-and-VNP-are-different-November-23-2026/README.md) (论文) · [OpenAI’s expanded November 24 result](https://github.com/openai/math/blob/main/preprints/Paths-trees-and-grids-separate-Valiants-hierarchy-November-24-2026/README.md) (论文) · [Carlos Toledo’s public verification audit](https://carlostoledo.co/vp-vnp/) (资料)

#### 2026-11-24｜是否存在对sunflower结构的指数界？

OpenAI：OpenAI在2026年11月24日证明了固定花瓣的sunflower猜想，即对于每个r≥3，存在一个指数界，使得超过B_r^k个大小不超过k的集合族中，必然包含r个集合，其两两交集相同。该结果给出了一个与基础集合无关的界，且log B_r = O((log r)^4 (log log(2r))^{5/2})，并基于张量渐近谱的几何性质进行证明。

> **边界：** 该结果仅针对固定花瓣数r≥3的sunflower结构，且界是渐近的，未给出具体构造或对所有r的显式常数。

*OpenAI*　来源：[OpenAI (2026-11-24)](https://github.com/openai/math/blob/main/preprints/An-exponential-bound-for-sunflowers-November-24-2026/README.md) (官方)

#### 2026-11-24｜是否存在一个有界简单有理多面体，其图直径对阶数呈超多项式增长？

OpenAI：对于足够大的面数 $n$，存在一个具有恰好 $n$ 个面的有界简单有理多面体，其维度为亚多项式，且图直径的增长速度超过任何固定的 $n^k$（$k$ 为常数）。该结果直接否定了多项式 Hirsch 猜想，并通过形式化证明（Lean）验证了在低维面移动下仍存在超多项式距离分离的顶点。

> **边界：** 该结果基于特定构造的多面体，其维度和面数关系未被进一步优化，且未提供对所有维度下均成立的通用上界。形式化证明在特定设定下成立，但未涵盖所有可能的多面体结构或边界条件。

*OpenAI*　来源：[OpenAI (2026-11-24)](https://github.com/openai/math/blob/main/preprints/Superpolynomial-graph-diameter-of-simple-polytopes-November-24-2026/README.md) (官方)

#### 2026-11-24｜整数乘法在磁带上对数指数是否可以达到 (1+log n)^{1/2+o(1)}？

OpenAI：OpenAI 证明了一个确定性多磁带图灵机在最坏情况下，对两个 n 位整数进行完整乘法运算的时间为 n(1+log n)^{1/2+o(1)}，且仅访问 O(n) 个磁带单元。该结果同时为整数除法和平方根运算提供了匹配的指数界。

> **边界：** 该结果基于特定的计算模型（多磁带图灵机），其时间复杂度是渐近的，未提供具体常数。下界依赖于弱 ETH 假设，且上界通过有限傅里叶变换的短变换构造得出，尚未在所有输入上被验证。

*OpenAI*　来源：[OpenAI (2026-11-24)](https://github.com/openai/math/blob/main/preprints/The-logarithmic-exponent-of-integer-multiplication-on-tapes-November-24-2026/README.md) (官方)

#### 2026-11-24｜线性规划能否用强多项式时间求解？（斯梅尔第九问题）

OpenAI 公开预印本，称给出了线性规划的确定性算法，算术步骤数由变量数和约束数的多项式控制，并公开了有理数输入的 Lean 形式化。

> **边界：** 预印本主张覆盖实数系数，公开 Lean 证明的范围是有理数输入。两个范围应分别核验。

*OpenAI research model*　来源：[OpenAI paper and formalization scope](https://github.com/openai/math/blob/main/preprints/Strongly-polynomial-linear-programming-November-24-2026/README.md) (论文) · [OpenAI November release notes](https://github.com/openai/math/blob/main/history.md) (官方)

#### 2026-11-25｜是否在对数秩猜想中打破了平方根障碍？

Google Research：该研究证明了对数秩猜想中通信复杂度与单调分区数之间的关系，首次在 Lovett 的 $O(\sqrt{r} \log r)$ 上实现了多项式改进，提出新的上界 $D^{\mathrm{cc}}(M) \le C'\ r^{1/2 - \varepsilon}$，其中 $\varepsilon = 5 \times 10^{-6}$，$C' = 750 \cdot 2^{38}$，且该结果在所有实秩 $r \ge 1$ 的布尔矩阵上成立。证明方法基于高斯超平面截断与箱约束偏置，通过构造反例来反驳存在性，从而建立更紧的上界。

> **边界：** 该结果依赖于对特定类型矩阵的构造性反例的排除，且未在所有参数下进行独立验证；其有效性在实数秩 $r \ge 2$ 范围内成立，但对 $r=1$ 的边界情况未明确说明；证明过程完全由 Cogentic 框架在无任何人类干预下生成，其逻辑完整性尚未经过独立同行评审。

*Cogentic with Gemini 4*　来源：[Google Research (2026-11-25)](https://github.com/google-research/google-research/blob/master/cogentic_research_papers/logrank_conjecture/README.md) (官方)

#### 2026-11-30｜Hanner多面体的中心超平面截面是否至少有3^{d-1}个非空面？

Hexagon：该研究证明了，对于任意d维Hanner多面体，其任意一个中心超平面截面至少包含3^{d-1}个非空面（包括截面本身）。这一结果验证了Kalai的3^d猜想在Hanner多面体上的成立，并通过将原多面体的面按循环匹配的极值高度分组，建立了与截面面数之间的关系。该结论在投影方向上也成立，且在自由和与乘积构造下保持不变，提供了等号成立的判据。

> **边界：** 该结果基于对Hanner多面体的特定结构分析，仅适用于中心超平面截面和投影情形，未涵盖所有类型的多面体或截面方向。证明依赖于对高度配置的构造性分析，其形式化验证由Lean完成，但未经过同行评审。

*Anthropic Claude, OpenAI Codex*　来源：[Hexagon (2026-11-30)](https://hexagonmath.org/2611.01416v1) (官方)

#### 2026-12-02｜AI 使用的意图性是否与用户福祉相关？

Anthropic：研究发现，用户在使用 AI 时的意图性（即是否刻意、有意识地使用 AI）与福祉水平显著正相关。具体而言，那些更倾向于有意识、目标明确地使用 AI 的用户，其生活满意度、自我认知、能力感知和人际关系评分均更高。年龄较大的用户更倾向于表现出高意图性，且其福祉水平也更高。相比之下，使用频率（如使用时长、对话次数）与福祉之间几乎无关联，表明使用行为的深度和目的性比使用量更重要。

> **边界：** 本研究为观察性研究，无法确定是 AI 使用影响了福祉，还是福祉影响了使用行为，或存在其他共同因素。此外，研究样本集中于 Claude 用户，且以自我报告为主，可能存在偏差。

*Anthropic Claude*　来源：[Anthropic (2026-12-02)](https://www.anthropic.com/research/wellbeing-ai-use) (官方)

#### 2026-12-03｜在高阶情况下，伯蒙德关于笛卡尔积图的哈密顿圈分解猜想是否成立？

Hexagon：在高阶情况下，即当两个图的哈密顿圈分解的阶数 $r$ 和 $s$ 中至少一个大于某个绝对常数 $s_0$ 时，其笛卡尔积图可以被分解为 $r + s$ 个边不相交的哈密顿圈。该结果对图的阶数和较小阶数的分解阶数均不敏感，且无需额外的图结构假设（如简单性）。此结果解决了斯通（Stong, 1991）定理中关于小阶图的未解情况，覆盖了所有大阶数情形，包括较小阶图具有奇数阶且阶数为1或2的情况。

> **边界：** 该结果仅在高阶（large rank）下成立，且存在一个绝对常数 $s_0$，当 $ ext{max}(r, s) o ext{large}$ 时成立，但未给出 $s_0$ 的具体数值。此外，该证明依赖于AI在数学推理中的辅助，其核心构造过程由AI完成，但由作者Dave Goel在持续批判性对话中指导和验证。

*Claude, ChatGPT, Gemini*　来源：[Hexagon (2026-12-03)](https://hexagonmath.org/2612.00351v1) (官方)

#### 2026-12-05｜是否存在一种构造，使得零和博弈中所有起始标签下的Lemke–Howson路径都呈指数级长度？

Hexagon：该研究提出了一种‘倍增构造’，从任意一个参数化零和博弈出发，若原博弈在参数t≥2时具有ℓ个线性段，则构造出一个两倍规模的零和博弈，使得每个玩家的每个标签缺失路径（包括所有断点选择）至少包含ℓ−2个顶点（即‘pivot’）。当应用于von Stengel（2012）构造的秩-1博弈（具有2^n−1个均衡点）时，得到一个2n×2n规模的整数支付博弈，其每条路径从4n个标签中均至少包含2^n−3个顶点，路径长度在2^{n+1}到3·2^n−1之间，且该博弈仍可在多项式时间内通过线性规划求解。

> **边界：** 该结果依赖于AI辅助的逐步验证，未经过同行评审，且未在形式化证明系统中进行机器验证。尽管路径长度有明确的下界，但其构造的可扩展性和对所有起始标签的普遍性仍需进一步验证。

*Claude (Anthropic)*　来源：[Hexagon (2026-12-05)](https://hexagonmath.org/2612.00487v1) (官方)

#### 2026-12-05｜n ≤ 14 时，康威图论猜想是否成立？

Hexagon：通过完整枚举所有40个最小13顶点自行车图和48个最小14顶点自行车图，研究证明了康威图论猜想在n ≤ 14的所有顶点数情况下成立，即每个n个顶点的可图论图最多有n条边。

> **边界：** 该结果仅针对n ≤ 14的有限情况，未证明对所有n成立；且依赖于对自行车图的系统性枚举和验证，未提供一般性构造性证明。

*Hexagon*　来源：[Hexagon (2026-12-05)](https://hexagonmath.org/2612.00533v1) (官方)

#### 2026-12-06｜在一致性与两党协议条件下，寻找获胜委员会是否为NP难问题？

Hexagon：该研究证明，对于满足两党协议条件的每一种一致的基于批准的委员会规则，寻找获胜委员会问题是NP难的。该结论通过将3-集合精确覆盖问题归约到委员会选择问题，并利用Lean形式化系统验证了任何返回的获胜委员会在存在精确覆盖时恰好对应一个解，从而建立了问题的计算复杂性下界。结果适用于任意数量的选民与席位，且至少需要两个席位，以及两个政党各自提供足够候选人以填补所有席位的情况。

> **边界：** 该结果基于形式化证明，且未经过外部专家同行评审，其完整证明细节可能未被广泛验证。此外，该研究明确指出其证明、计算、形式化和代码由AI模型在作者指导下生成，因此存在AI参与的潜在影响，但未提供独立验证或交叉验证证据。

*Hexagon*　来源：[Hexagon (2026-12-06)](https://hexagonmath.org/2612.00555v1) (官方)

#### 2026-12-06｜固定深度复制引理松弛下秘密共享方案中份额的线性上界是否成立？

Hexagon：在固定深度 $k$ 的复制引理松弛下，对于任意访问结构，研究者构造了一个标准化的多面体，其在最多 $k$ 层副本历史下的扩展是可行的。通过分析，得出根节点处的最大份额为 $2^k b_k n$，其中 $b_0 = 1$，且当 $k \geq 1$ 时，$b_k = (5 \cdot 3^{k-1} + 1)/2$。这表明，即使对所有深度-$k$ 松弛的交集进行取交，其线性上界仍成立，且该上界随 $k$ 指数增长。

> **边界：** 该结果仅针对固定深度的复制引理松弛，且依赖于特定的多面体构造。上界是针对根节点的份额，未涵盖所有可能的访问结构或更复杂的共享方案。此外，该结果未证明对所有深度 $k$ 的通用性，且未排除更高深度下可能存在的非线性行为。

*Codex, Antigravity, Lean 4*　来源：[Hexagon (2026-12-06)](https://hexagonmath.org/2612.00562v1) (官方)

#### 2026-12-08｜是否存在至少 n - O(n^{3/4}) 个在 {-1,1}^n 中正交的向量？

Hexagon：对于每个正的4的倍数n，该研究证明了在{-1,1}^n中存在至少n - O(n^{3/4})个两两正交的向量。这一结果为哈达玛猜想提供了渐近形式的下界，表明部分哈达玛矩阵在列数固定时可以拥有与列数相等的行数，从而在组合设计理论中推进了对正交向量结构的理解。

> **边界：** 该结果是渐近的，未证明哈达玛矩阵对所有4的倍数n都存在，且误差项O(n^{3/4})尚未被进一步缩小，因此不能视为完全解决哈达玛猜想。

*OpenAI ChatGPT and Codex*　来源：[Hexagon (2026-12-08)](https://hexagonmath.org/2612.00752v1) (官方)

#### 2026-12-08｜是否存在对谱Chvátal猜想H的反例？

Hexagon：该研究明确构造了基于92个基础元素的反例，通过一个正半定、迹为1的矩阵，其在不相交对上的条目为零，且目标值超过最大星形值，从而证伪了Ellis、Filmus和Friedgut提出的谱Chvátal猜想H。该反例被验证并用Lean形式化证明，表明优化加权霍夫曼界在所有遗传集合族的不相交图中并非紧致。

> **边界：** 该结果依赖于AI生成的数学推理过程，尽管已通过Lean形式化验证，但其整体数学严谨性仍需独立验证；论文明确指出AI工具（如ChatGPT和Gemini）参与了构造、简化和验证过程，但未提供完整的、可独立复现的证明路径。

*Hexagon*　来源：[Hexagon (2026-12-08)](https://hexagonmath.org/2612.00756v1) (官方)

#### 2026-12-09｜AI生成一个查询实际消耗的水量和电力是多少？

OpenAI：OpenAI发布了一份基于真实请求和数据中心记录的最新研究，首次同时报告了在ChatGPT和Codex系统中回答查询所消耗的水和电力。研究指出，单个查询的能耗和耗水量因查询内容而异，且平均值与中位数存在显著差异，主要由于少数长而复杂的任务（如基于实验室数据筛选药物候选）消耗大量资源。

> **边界：** 该研究仅基于特定时间点（2026年7月）的数据，未涵盖所有查询类型，且未对极端情况或长期运行进行建模；同时，研究未提供对所有查询类型的精确量化公式，仅给出统计分布和趋势。

*OpenAI*　来源：[OpenAI (2026-12-09)](https://openai.com/index/how-much-water-and-electricity-does-ai-use) (官方)

#### 2026-12-10｜510个顶点的单位距离图是否具有五色数？

Hexagon：该研究在Heule的CNP-SAT存档中验证了一个510个顶点的单位距离图，其色数为五。通过Lean系统对2,504条边的五色染色进行检查，并对一个包含10,529个子句的四色公式进行了41,633条添加的反驳，确认了该图无法被四色着色。所有验证均基于Lean的三个标准公理，构成一个有限图定理。

> **边界：** 此验证是对已知基准的重新确认，未对平面染色问题的上界提出任何改进。

*Lean*　来源：[Hexagon (2026-12-10)](https://hexagonmath.org/2612.01004v1) (官方)

#### 2026-12-10｜四步CZ门能否在任意连通图上实现精确无测量三量子比特恢复？

Hexagon：在完整的三量子比特连接图（K₃）上，研究证明了四步CZ门的最优保真度上限为cos²(π/8) ≈ 0.853553，且该值在所有81种有序的四CZ电路中被严格证明。这表明四步CZ门无法实现任意连接图上的精确恢复，而五步CZ门是必要且充分的。该结果基于对SU(2)⊗³层的分析和对局部非幺正通道的敏感性研究。

> **边界：** 该结论仅在无辅助量子比特、无噪声、固定编码和特定连接图（K₃）下成立。在存在局部非幺正通道或辅助量子比特时，保真度可显著突破该上限，因此在更广的噪声或资源条件下，该边界可能不成立。

*Hexagon*　来源：[Hexagon (2026-12-10)](https://hexagonmath.org/2612.01016v1) (官方)

#### 2026-12-10｜小语言模型能否生成经过验证的OpenQASM状态制备程序？

arXiv：在两项独立测试中，三个专精于不同量子态家族的12400万参数语言模型，通过确定性路由和模拟器验证，成功生成了383个正确的初始量子电路，覆盖384个精确格式请求。在公开面板测试中，专精管道和确定性管道均解决了全部24个案例，且指令数量相同，仅持有6个超出合同的请求。所有10个经专家辅助的提示均生成了正确的初始电路。

> **边界：** 仅在特定格式请求和受限输入下验证成功，未涵盖所有可能的量子态或输入类型；系统未对生成电路的完整正确性进行端到端形式化证明，仅通过模拟器进行后验检查。

*small language models*　来源：[arXiv (2026-12-10)](https://arxiv.org/abs/2612.16559v1) (论文)

#### 2026-12-11｜GPT-6 Cyber 是否能在三周内发现 Firefox 浏览器中的 146 个漏洞？

OpenAI：Mozilla 使用基于 GPT-6 Cyber 的代理工作流，在约三周内发现了 146 个 Firefox 漏洞，其中包括 17 个高严重性漏洞。该流程结合了代码审查、模糊测试工具和可复现的测试用例生成，由浏览器工程师验证后进入修复流程。此结果表明 AI 可在实际软件环境中高效发现安全漏洞。

> **边界：** 该结果基于 Mozilla 的内部报告，未经过第三方独立验证；GPT-6 Cyber 作为代理系统，其发现能力依赖于其训练数据和工作流设计，且漏洞验证仍需人工工程师参与，因此不能完全替代人类安全审查。

*GPT-6 Cyber*　来源：[OpenAI (2026-12-11)](https://openai.com/business/customer-stories/mozilla-firefox-security) (官方)

#### 2026-12-11｜所有有限秩五的矩阵是否具有纯O序列的h-向量？

Hexagon：该研究证明了所有有限秩五的矩阵的独立复合体的h-向量是纯O序列。这一结果是通过结合有限枚举、电路分解和影子估计等方法，利用Lean 4形式化系统完成的，且在不依赖分类表的前提下提供了新的证明路径。

> **边界：** 该结果仅针对秩为五的有限矩阵，未推广至更高秩或更一般情况；证明依赖于特定的有限枚举和组合结构，其可扩展性仍需进一步研究。

*Hexagon*　来源：[Hexagon (2026-12-11)](https://hexagonmath.org/2612.01255v1) (官方)

#### 2026-12-12｜是否存在一个最小群阶，使得n元子集的和具有唯一的多重集合表示？

Hexagon：在循环群中，对于任意n≥2，已证明最小可能的群阶为2^n - 2^{⌊log₂ n⌋}，且所有满足条件的集合都是仿射变换后的前n个2的幂次集合的像。该结果通过结合仿射加倍的刚性性质与包含重复标签的多重表示计数方法得到证明，并在Lean 4中形式化验证。

> **边界：** 该证明由GPT-6.3 Astra生成，其数学论证和形式化由Robert Renneson发起并监督，但Renneson本人未亲自验证数学内容；目前尚无独立同行评审，且AI生成内容的可验证性依赖于公开的Lean 4形式化代码和计算检查。

*OpenAI GPT-6.3 Astra*　来源：[Hexagon (2026-12-12)](https://hexagonmath.org/2612.01482v1) (官方)

#### 2026-12-14｜是否存在宽度为 n−2 时的图，其边可被划分为 b 个生成树和 n 个森林色类？

Hexagon：对于所有 n≥4 且 2≤b≤n−2，该研究构造了多图，其边可被划分为 b 个生成树和 n 个森林色类，每个色类的森林大小为 b。这表明在宽度 n−2 时，Chow 的矩形基猜想不成立，提供了具体的反例结构。

> **边界：** 该结果依赖于 AI 辅助的数学构造与形式化验证（Lean），尽管结构已被正式验证，但其数学严谨性仍需独立验证，且未经过同行评审。

*GPT-series and Gemini*　来源：[Hexagon (2026-12-14)](https://hexagonmath.org/2612.01864v1) (官方)

#### 2026-12-14｜在模4余1的阶数下，哈达玛最大行列式问题是否有新的构造性下界？

Hexagon：在n ≡ 1 (mod 4)的阶数下，研究者通过显式构造3-正规哈达玛矩阵并应用Orrick–Solomon的秩-1边界构造，获得了7个新的构造性下界，覆盖n ∈ {81, 89, 93, 97, 105, 109, 117}。其中n=109的下界比Orrick（2003–2005）的记录提高了22.18%，达到0.7920 B₁₀₉，且在n=81、97、109时，有效超额m + ν(Nₘ)严格超过Best的绝对边框哈达玛上限m√m。所有结果均通过Lean 4.36.0 + Mathlib进行端到端形式化验证，且经Python Bareiss和C99 CRT验证器交叉验证。

> **边界：** 这些下界是基于特定构造的，尚未证明哈达玛矩阵在这些阶数上存在，因此问题的最终解仍未知。AI辅助参与了构造搜索与形式化验证，但核心数学构造由作者Ivan Bešević完成，AI仅作为工具支持。

*Google Gemini*　来源：[Hexagon (2026-12-14)](https://hexagonmath.org/2612.02071v1) (官方)

#### 2026-12-14｜Rota's 基础猜想中并行类超额的线性上界是否存在？

Hexagon：在秩为 n 的 matroid 的 n 个基的并集中，若其并集最多包含 (1+10⁻⁶)n 个并行类，则对于足够大的 n，可以通过重新排列每个基的元素，使得每个列构成一个基。该结果给出了 Rota 基础猜想中并行类超额的线性上界，是关于 matroid 基排列问题的一个重要进展。

> **边界：** 该结果依赖于对稠密三角分解定理的显式假设，且证明过程由 AI 辅助完成，未经过独立同行评审；其有效性受限于所采用的假设前提，而非从第一原理出发的完全验证。

*GPT-series, Gemini 4 Neon*　来源：[Hexagon (2026-12-14)](https://hexagonmath.org/2612.01761v1) (官方)

#### 2026-12-17｜EW表的零列数量是否由欧拉数计数？

Hexagon：该研究证明了大小为n、具有k列含零的EW表的数量等于欧拉数A(n,k)，对所有n≥1成立。这一结果基于对Selig、Smith和Steingrímsson提出的猜想的严格证明，使用了组合数学中的结构分析和对称性论证，且在纯内核Lean 4中形式化验证无误。

> **边界：** 该结果仅针对零列数量与欧拉数的计数关系，未提供直接的(X,Y)双射构造，且未经过人类数学家的同行评审。

*Anthropic Claude, Google Gemini, OpenAI GPT*　来源：[Hexagon (2026-12-17)](https://hexagonmath.org/2612.03263v1) (官方)

#### 2026-12-17｜矩阵自由多级预条件化与学习优化在单射表面参数化中的应用是否实现了零样本泛化？

arXiv：NePO模型通过矩阵自由的多级预条件框架和学习优化器，在未见过的真实网格上实现了零样本泛化，其ARAP扭曲和折叠解缠能力在113.7K参数下表现稳定，训练耗时823秒，且在小规模合成网格（14x14至38x38，最多2700个面）上训练后即可部署。

> **边界：** 该结果基于在小规模合成网格上训练的模型，其泛化能力在真实复杂几何体上的鲁棒性仍需进一步验证，且未提供在极端曲率或高噪声情况下的定量性能边界。

*NePO*　来源：[arXiv (2026-12-17)](https://arxiv.org/abs/2612.29053v1) (论文)

#### 2026-12-17｜AI推理结果是否能通过加密证明与预设模型一致？

Anthropic：Anthropic团队在FlashProve原型中实现了对AI推理结果的加密证明，确保响应与预设模型的一致性，同时不泄露模型权重。该系统通过承诺模型规格和安全规范，生成可验证的证明，并在不暴露模型参数的前提下验证响应的正确性。系统支持对Llama 4 Maverick和Nemotron 3 Super等不同模型的隐藏与验证，具备零知识、简洁性和正确性（soundness）等关键属性。

> **边界：** 该证明仅保证整体一致性，而非逐token匹配；且无法单独证明使用了特定模型，需结合其他验证手段。证明的正确性依赖于模型在推理过程中的行为一致性，但不保证所有评估指标（如评分）的完美匹配。

*FlashProve*　来源：[Anthropic (2026-12-17)](https://www.anthropic.com/research/progress-on-flashprove) (官方)

#### 2026-12-18｜GPT-5.6在代码审查中是否比GPT-5.5更快且更节省令牌？

OpenAI：在Qodo的基准测试中，GPT-5.6相比GPT-5.5将每轮审查的令牌使用量减少了约50%，并使审查速度提升了1.5倍，同时提升了精度。

> **边界：** 该结果基于Qodo的内部基准测试，未经过第三方独立验证，且未明确说明测试数据的分布或样本规模。

*GPT-5.6*　来源：[OpenAI (2026-12-18)](https://openai.com/business/customer-stories/qodo) (官方)

#### 2026-12-18｜在对称群上，Ramsey Cayley 图的子集大小是否有明确的上界？

Hexagon：在对称群 $S_n$ 中，当非平凡差值具有相同颜色时，每个颜色类中的子集大小被证明为 $O(\log(n!))$。该结果解决了 Alon 关于 Ramsey Cayley 图的猜想，是组合数学中关于群上随机染色结构的重要进展。

> **边界：** 该结果依赖于对右平移覆盖中心的计数以及 Gupta 的近似群结构定理，且证明过程部分由 AI 辅助生成，未经过完整的人工逐步验证。

*GPT-6.3 Astra Pro*　来源：[Hexagon (2026-12-18)](https://hexagonmath.org/2612.03640v3) (官方)

#### 2026-12-20｜在模3条件下，当边数比总边数少一条时，是否存在一个具有q个分离框架基的符号图的双向结构？

Hexagon：在模3条件下，对于具有q个分离框架基的符号图，当边数比总边数少一条时，研究证明了存在一个双向结构，其边界位于其关联矩阵模3的像中。该结果是针对q=3的特例，且在边数不足一个单位的情况下成立。

> **边界：** 该结果仅在q=3且边数恰好比总边数少一条时成立，未推广到一般奇数q或任意边数情况。

*Hexagon*　来源：[Hexagon (2026-12-20)](https://hexagonmath.org/2612.05082v1) (官方)

#### 2026-12-21｜在任意直线下的路径上，q,t-对称性是否存在？

Hexagon：论文提出了一种在任意正截距直线下的路径标签停车函数上的对合，该对合交换了面积和dinv统计量，并保持逆下降集不变。这是对洗牌定理中q,t-对称性的组合证明，适用于任意直线，为路径组合结构提供了新的对称性视角。

> **边界：** 该结果依赖于AI辅助生成的论证，尽管作者指出其经过编辑以提升可读性，但未明确说明所有关键步骤均经独立人类验证，且对合的构造细节仍需进一步审查。

*GPT Astra 6.2/6.3*　来源：[Hexagon (2026-12-21)](https://hexagonmath.org/2612.05209v1) (官方)

#### 2026-12-21｜在自适应列表中是否存在足够多的平方自由词？

Hexagon：该研究证明，在一个三字母字母表上，通过为根树中深度小于n的每个顶点分配三个不同字母的出边（允许列表依赖于已读的整个词），至少存在T_n条长度为n的根路径是平方自由的，从而表明常数列表在所有n下最小化存活的平方自由词数量。这一结果解决了Rosenfeld在2021年和2026年提出的自适应与固定列表计数问题。

> **边界：** 该结果依赖于对子树与固定字母表扩展的比较分析，当第四字母进入时，长重复可能逃逸短检查，其损失被归因于该重复的两个早期边。最终的有限部分通过计算机辅助验证完成，使用了两个独立的精确检查器和一个Lean 4形式化证明，但独立重建尚未完成，因此存在潜在的验证缺口。

*OpenAI Codex GPT-6.3 Astra; Anthropic Claude Fable 5.2; Lean 4.33.1*　来源：[Hexagon (2026-12-21)](https://hexagonmath.org/2612.05606v1) (官方)

#### 2026-12-22｜对所有二元辛图和帕莱图，是否成立维津支配不等式？

Hexagon：该研究证明了维津支配不等式对所有二元辛图和帕莱图成立，即对于任意有限的配对伙伴，其支配数满足特定不等式。该结果通过构造一个统一的配对调色方案，将图的顶点投影到两个支配集中，且在任意正密度阈值以上，当支配数至少为31时，结论成立。

> **边界：** 该结果仅针对特定类别的图（辛图、帕莱图）和特定条件（如支配数 ≥31、密度阈值以上）成立，未覆盖所有图类或所有参数范围。研究明确指出其结论是基于AI生成文本，且作者已确认部分内容理解，但未经过同行评审。

*Hexagon*　来源：[Hexagon (2026-12-22)](https://hexagonmath.org/2612.05891v1) (官方)

#### 2026-12-23｜在环上非齐次TASEP模型中，Defant的多重性自由猜想是否成立？

Hexagon：该研究证明了在环上非齐次多物种TASEP模型中，当逆排列最多有一个下降时，其展开是多重性自由的；否则，系数为1+q+⋯+q^t（t为正整数，由状态决定）。在q=1时，从2到n-2的所有多重性在具有两个逆下降的状态中已出现。

> **边界：** 该结果依赖于对TASEP模型中特定状态的精确计数和对称性分析，且AI系统在数学探索、证明开发和编程验证中发挥了作用，但未明确说明是否经过独立人类验证或形式化证明。

*Hexagon*　来源：[Hexagon (2026-12-23)](https://hexagonmath.org/2612.06708v1) (官方)

#### 2026-12-23｜是否存在对De Winter、Lazebnik和Verstraëte猜想6的28-环计数反例？

Hexagon：该研究在girth至少为2k的双部图中，针对28-环的计数提出了反例，指出在任意大的阶数的射影平面中，28-环的计数不能由多项式函数描述，而是需要加入一个正倍数的标记Fano子平面数量，从而推翻了猜想6在k=3时的普遍性断言。

> **边界：** 该反例仅针对28-环在射影平面中的计数，不适用于其他环长或图类；其数学结论基于熵方法和对称性分析，且已通过Lean形式化验证，但未经过同行评审。

*OpenAI ChatGPT, Anthropic Claude*　来源：[Hexagon (2026-12-23)](https://hexagonmath.org/2612.06451v1) (官方)

#### 2026-12-23｜在已知边（c=1）和无限制（c=2）边查询下，随机匹配重建的精确主导常数是多少？

Hexagon：该研究证明了在已知边（c=1）情况下，最优重建成本的精确主导常数为 $\frac{1}{4}n^2$；在无限制查询（c=2）情况下，该常数为 $\frac{1}{2}n^2$。这些结果是通过形式化验证在纯内核 Lean 4 中完成的，且所有主要结果均被验证无错误。

> **边界：** 该结果仅针对完美匹配的适应性边查询重建问题，且在特定查询限制下成立。未在实际系统或动态环境中验证，其适用性依赖于查询模型的假设。

*Hexagon*　来源：[Hexagon (2026-12-23)](https://hexagonmath.org/2612.06473v1) (官方)

#### 2026-12-24｜是否存在一个不包含k个凸位置点的平面点集，其点数不超过\binom{k-1}{2}+1？

Hexagon：该研究证明了：对于平面上的向量集合 $u_1,\dots,u_n$，若无两个向量共线于原点，且 $p_i = R^i u_i$ 中 $R$ 足够大，则任何不包含 $k$ 个凸位置点的点集最多包含 $\binom{k-1}{2}+1$ 个点，且该上界对所有 $k\ge3$ 均是紧的。此结果是针对螺旋结构的精确 Erdős–Szekeres 定理，通过构造与反例验证了其最优性。

> **边界：** 该结果仅适用于特定向量配置（如螺旋结构）下的凸位置点问题，且依赖于向量方向的非共线性与尺度放大。其结论未推广到一般点集或任意几何构型，且未涉及动态或连续变化的点集。

*GPT-6.3 Astra, Claude Fable, Claude Opus 5.6*　来源：[Hexagon (2026-12-24)](https://hexagonmath.org/2612.07346v1) (官方)

#### 2026-12-24｜有限集上的有限矩阵族中，Rado-Edmonds贪心算法定理是否成立？

Hexagon：在有限集 Fin n 上，该论文通过 Lean 4.37.1 形式化证明了 Rado-Edmonds 贪心算法定理：对于任意有限矩阵，降序权重贪心算法在构造最优解方面是前缀最优的，并且通过离散阿贝尔求和法建立了其最优性。此外，该定理给出了一个可构造的权重函数，当且仅当矩阵的增广失败时，该权重函数会失效。所有关键声明均在 Lean 4.37.1 中成功编译，无警告、无 'sorry'，仅使用标准公理。

> **边界：** 该结果仅针对有限矩阵族，且基于形式化系统中的特定构造，未扩展至无限矩阵或非标准定义。其有效性依赖于 Lean 4 的机器验证，而非独立数学同行评审。

*Lean 4*　来源：[Hexagon (2026-12-24)](https://hexagonmath.org/2612.07211v1) (官方)

#### 2026-12-24｜残余熵曲线是否在 m 趋于无穷时收敛于 1 减去频率上限 u 下任意联合闭集字母表上归一化熵的上确界？

Hexagon：在规模为 m 的联合闭集族中，选择一个均匀成员并揭示频率不超过 u 的坐标后，残余熵的最小值在归一化后（除以 log m）趋于一个极限，该极限是 1 减去所有频率上限为 u 的联合闭集字母表上归一化熵的上确界。该收敛在 m 趋于无穷时是均匀的。

> **边界：** 该结果依赖于对熵的精确整数倍公式和对长式微分不等式的积分，其收敛性在 m 趋于无穷时是均匀的，但未明确说明是否对所有频率上限 u 成立，且未验证在有限 m 下的数值稳定性。

*Anthropic Claude Fable, Anthropic Claude Opus, Google Gemini, OpenAI Codex*　来源：[Hexagon (2026-12-24)](https://hexagonmath.org/2612.07043v1) (官方)

#### 2026-12-25｜Dexter上理想与现代Tamari区间之间的猜想是否成立？

Hexagon：在Dyck路径的dexter顺序中，Chapoton提出一个关于上理想的大小与Tamari格中以最小κ(w)为起点的现代区间的数量相等的猜想。本文通过形式化验证在Lean 4中证明了该猜想成立，两个数量均被证明等于一个由简单递推定义的多项式在1处的取值，且该结果在数学上是严格成立的。

> **边界：** 该证明依赖于AI生成的数学推导，尽管其形式化验证在Lean 4中通过了严格检查，但原始推导过程由AI主导，未经过独立人类数学验证，因此其逻辑完整性在人类理解层面仍存在争议。

*Anthropic Claude, Google Gemini, Lean 4*　来源：[Hexagon (2026-12-25)](https://hexagonmath.org/2612.07898v1) (官方)

#### 2026-12-25｜65个点是否一定包含一个凸七边形？

Hexagon：该研究证明，平面中任意65个点（无三点共线）必定包含一个凸七边形的顶点，因此Erdős–Szekeres问题中ES(7) ≤ 65。证明基于对投影中六杯（six-cups）结构的分析，结合Rey González的定理和作者团队的先前定理，通过SAT求解器验证了168个、62个及4个新命题逻辑公式均不可满足，从而得出结论。整个证明由AI系统发现、编写和验证，未经过人类理解或同行评审。

> **边界：** 该结果仅适用于无三点共线的平面点集，且依赖于特定的组合几何构造和SAT求解器的计算能力，未经过形式化验证或人类理解，因此其可靠性依赖于AI系统的正确性与计算完整性。

*GPT-6 Codex, Claude Opus 5.6, Claude Opus 5 and 5.5, Claude Fable, Gemini 4 Neon*　来源：[Hexagon (2026-12-25)](https://hexagonmath.org/2612.07931v1) (官方)

#### 2026-12-25｜是否存在长度为6到12的通用部分循环？

Hexagon：该研究证明，对于所有 $ a \geq 2 $，在特定组合 $(n,d)$ 下不存在通用部分循环（upcycle），包括 $(6,2)$、$(7,3)$、$(8,3)$、$(9,4)$、$(10,4)$、$(10,5)$、$(11,5)$、$(12,6)$。这些结果通过围绕恒定词窗口的有限情况分析得出，且证明过程被独立验证程序确认。该结果将 Fillmore 等人提出的上界 $ d \leq D(n)-1 $ 在 $ 6 \leq n \leq 12 $ 范围内降低1，对于 $ n=10 $ 则降低2。

> **边界：** 该结果仅针对特定的 $ (n,d) $ 组合，且基于有限情况分析，未覆盖所有可能的 $ n $ 和 $ d $。此外，结论依赖于对恒定词窗口的结构分析，其通用性仍需进一步验证。

*Claude*　来源：[Hexagon (2026-12-25)](https://hexagonmath.org/2612.07891v1) (官方)

#### 2026-12-26｜在正则双部多重图上，是否存在一个关于同时基复制的二次上界？

Hexagon：在d-正则双部多重图中，每条边携带d个位置，这些位置在两端构成基。研究证明，若p是可行阶数的gcd，则每个至少为20d²的p的倍数都是可行的，且该结果与图的大小无关。该上界是二次的，并在周期为一的情况下被证明是紧的。

> **边界：** 该结果依赖于对有限阿贝尔商群的计算，且仅在特定图连通分量结构下成立；未对所有图结构或边多重性进行验证，其通用性仍需进一步确认。

*Hexagon*　来源：[Hexagon (2026-12-26)](https://hexagonmath.org/2612.08176v2) (官方)

#### 2026-12-26｜Bukh–Conlon猜想中关于非根节点构成线性森林的树的有理指数是否成立？

Hexagon：对于每个介于1和2之间的有理数，Bukh和Conlon构造了一棵根树，并猜想其高次幂的极值数达到该Turán指数。本文通过人类与AI协作完成的证明，首次给出了该有理指数猜想的完整证明，其核心是通过调整随机游走对连续位置根标签的采样方式，解决了路径中无根邻居位置的歧义问题，并利用有限Python脚本对关键步骤进行验证，所有主要证明均经过独立审计并存档于GitHub。

> **边界：** 该证明依赖于对随机游走采样策略的构造性调整，且仅对特定类别的根树结构成立，其有效性受限于非根节点构成线性森林的假设；尽管有形式化验证和脚本检查，但未对渐近论证进行从第一原理的完整验证。

*Hexagon*　来源：[Hexagon (2026-12-26)](https://hexagonmath.org/2612.08671v1) (官方)

#### 2026-12-27｜是否存在一个有限点集，其不含凸k边形，却无法被划分为两个不含凸(k-1)边形的子集？

Hexagon：该研究证明，对于所有 $k \ge 6$，不存在一个可以将任意不含凸 $k$-边形的点集划分为两个不含凸 $(k-1)$-边形子集的通用方法。具体地，对于 $k=6$，构造了一个包含16个点的反例；对于 $k=7$，构造了32个点的反例，其中随机划分导致至少一半的点会缺失，且最优包含概率为 $4765/9542$。此外，计算机证明了16点是 $k=6$ 时的最小反例规模。

> **边界：** 该结论仅针对平面点集且无三点共线的情况，且依赖于AI生成的构造与计算机验证，未经过人类理解或同行评审，其可靠性取决于AI计算的正确性与完整性。

*GPT-6 Codex, GPT-6.3 Astra, Claude Opus 5.6, Claude Fable*　来源：[Hexagon (2026-12-27)](https://hexagonmath.org/2612.08913v1) (官方)

#### 2026-12-28｜图的不规则强度 s(G) 是否满足 s(G) ≤ n/δ + C（其中 C 为绝对常数）？

Hexagon：该研究证明，对于任意无孤立边的简单图 G，其顶点数为 n，最小度为 δ ≥ 1，不规则强度 s(G) 满足上界 s(G) ≤ n/δ + C，其中 C 是一个绝对常数。这一结果确认了广义的 Faudree–Lehel 猜想，特别是对正则图的原始猜想。证明中使用了随机生成子图中累积度数的四阶矩估计，且不依赖于图的最大度的上界。

> **边界：** 该结果基于特定的组合构造和概率方法，其常数 C 的具体值未明确给出，且未经过同行评审。尽管该结果在数学上具有结构性和逻辑一致性，但其完整证明路径依赖于未公开验证的随机子图分析，因此其正确性仍需独立数学验证。

*Hexagon*　来源：[Hexagon (2026-12-28)](https://hexagonmath.org/2612.10126v1) (官方)

#### 2026-12-30｜是否存在r个边不相交的连接路径？

Hexagon：在组合数学中，对于一个由i个元素子集构成的集合族\(\mathcal{S}\)和一个由(i+r)个元素子集构成的集合族\(\mathcal{T}\)（其中r≥1），若存在一个从\(\mathcal{S}\)到\(\mathcal{T}\)的双射，将每个集合映射为其超集，则可以构造出r个边不相交的连接路径。该结果是针对Lehman-Ron猜想的推广，证明了在任意正的层级差下，存在r个边不相交的路径，且该上界是紧的。证明通过将问题转化为维度为r的立方体上的流问题，并在Lean系统中完成形式化验证，确保了逻辑正确性。

> **边界：** 该证明依赖于形式化验证，尚未经过独立同行评审；其数学结构基于AI生成的推理路径，尽管在Lean中被验证，但未提供独立于AI的完整人类推导过程，因此其整体严谨性仍需进一步验证。

*Lean*　来源：[Hexagon (2026-12-30)](https://hexagonmath.org/2612.11962v1) (官方)

#### 2026-12-30｜是否存在一个三元覆盖数的下界，其值严格超过 Schönheim 边界？

Hexagon：对于每个整数 q ≥ 3，研究证明了任意一个由 (q²+q) 个元素的子集构成的家族，若每个三元子集都包含在某个集合中，则该家族至少包含 q³+q²+q+1 个集合。这一结果严格超过了 Schönheim 边界，且在素数幂 q 时由 PG(3,q) 平面的经典构造达到等号。

> **边界：** 该结果依赖于对块对交集的双重计数和平方关联矩阵的分析，且仅在 q ≥ 3 时成立；对于 q = 3 和 q = 4 的具体值已验证，但一般情况下的证明未经过人类同行评审。

*Astra 6.3 (OpenAI)*　来源：[Hexagon (2026-12-30)](https://hexagonmath.org/2612.11971v1) (官方)

