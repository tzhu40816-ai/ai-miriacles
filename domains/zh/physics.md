<!-- 本文件由 scripts/build-docs.mjs 从 data/events.json 自动生成，请勿手工修改。 / Auto-generated from data/events.json; do not edit by hand. -->

# 物理：AI 解决的问题

共 19 条 · [← 返回 README](../../README.md)

#### 2009-04-03｜只给运动数据，机器能不能找出描述它的物理公式？

Schmidt 与 Lipson 用符号回归，从摆和振子的实验数据中重新找出了能量守恒等关系式。

> **边界：** 是从数据重新发现已知规律，不是发现新物理。

*Eureqa (symbolic regression)*　来源：[Science 2009](https://doi.org/10.1126/science.1165893) (论文)

#### 2015-09-09｜怎样设计实验，才能制备出复杂的高维量子纠缠态？

Krenn 等人的程序 MELVIN 自动搜索光学实验方案，找到了人类没有想到的设计，其中一些后来在实验室中实现。

*MELVIN*　来源：[arXiv](https://arxiv.org/abs/1509.02749) (论文) · [PRL 2016](https://doi.org/10.1103/PhysRevLett.116.090405) (论文)

#### 2016-06-07｜量子多体系统的状态维数随粒子数指数增长，能不能更高效地表示和计算它？

Carleo 与 Troyer 用神经网络表示波函数，在若干一维和二维自旋模型上算出了高精度的基态和动力学。

> **边界：** 只针对特定模型，不是一般量子多体问题的通解。

*Neural-network quantum states*　来源：[arXiv](https://arxiv.org/abs/1606.02318) (论文) · [Science 2017](https://doi.org/10.1126/science.aag2302) (论文)

#### 2017-02｜神经网络能不能不靠人给定的序参量，直接识别物质的不同相？

Carrasquilla 与 Melko 训练神经网络，从模型的自旋构型中区分有序相和无序相，并定位相变点。

*Neural networks (Carrasquilla & Melko)*　来源：[Nature Physics 2017](https://doi.org/10.1038/nphys4035) (论文)

#### 2020-01｜神经网络能不能只看观测数据，自己发现“日心说”这样的物理概念？

Iten 等人的 SciNet 从行星的天空位置数据中学到了以太阳为中心的表示，并找出了描述系统所需的最少变量。

> **边界：** 是在简单系统中重新发现已知概念。

*SciNet*　来源：[PRL 2020](https://doi.org/10.1103/PhysRevLett.124.010508) (论文)

#### 2020-04-15｜符号回归能不能从数据中重新发现费曼物理讲义里的 100 个公式？

Udrescu 与 Tegmark 的 AI Feynman 结合神经网络与物理启发的化简方法，从数据中重新发现了全部 100 个测试公式，而此前的方法只发现 71 个。

> **边界：** 是重新发现已知公式。

*AI Feynman*　来源：[Science Advances 2020](https://doi.org/10.1126/sciadv.aay2631) (论文)

#### 2020-09｜能不能直接从基本原理，更准确地算出原子和分子的电子结构？

DeepMind 的 FermiNet 用神经网络表示多电子波函数，在若干小分子上达到了接近化学精度的结果。

*FermiNet*　来源：[Phys. Rev. Research 2020](https://doi.org/10.1103/PhysRevResearch.2.033429) (论文)

#### 2022-02-16｜怎样协调几十个线圈，控制托卡马克里高温等离子体的形状？

强化学习控制器在瑞士 TCV 托卡马克的真实装置上，成功控制出多种等离子体构型。

*Deep RL (DeepMind + EPFL)*　来源：[Nature 2022](https://doi.org/10.1038/s41586-021-04301-9) (论文)

#### 2024-02-21｜核聚变装置里的等离子体撕裂不稳定性，能不能提前预测并避免？

普林斯顿团队的 AI 控制器在 DIII-D 托卡马克上提前约 300 毫秒预测撕裂不稳定性，并实时调整，使等离子体保持高性能运行。

*Deep RL (Princeton/DIII-D)*　来源：[Nature 2024](https://doi.org/10.1038/s41586-024-07024-9) (论文)

#### 2024-11-20｜量子计算机里不断出现的错误，能不能更准确地识别并纠正？

DeepMind 的 AlphaQubit 用神经网络解码表面码的错误，在谷歌 Sycamore 处理器的真实数据上比此前最好的解码器错误率更低。

> **边界：** 速度还不足以用于实时纠错。

*AlphaQubit*　来源：[Nature 2024](https://doi.org/10.1038/s41586-024-08148-8) (论文)

#### 2026-02-13｜只有一个负螺旋度、其余都是正螺旋度的胶子树图散射振幅，真的恒为零吗？

Guevara、Lupsasca、Skinner、Strominger 等人指出，在“半共线”动量区域它们并不为零。人类手算了 n≤6 的情形，GPT-5.2 Pro 化简表达式并猜出了适用于所有 n 的公式，OpenAI 的内部模型花了约 12 小时给出了形式证明。

> **边界：** 作者对公式做了解析验证；结论适用于特定的运动学区域。

*GPT-5.2 Pro and an internal OpenAI model*　来源：[OpenAI](https://openai.com/index/new-result-theoretical-physics/) (官方) · [arXiv](https://arxiv.org/abs/2602.12176) (论文)

#### 2026-03｜等离子体动理学中 Vlasov–Maxwell–Landau 方程的平衡态结果，能不能由 AI 半自主地形式化验证？

一篇预印本报告了在 Lean 中对 Vlasov–Maxwell–Landau 平衡态结果所做的“半自主形式化”。

> **边界：** 我只读过标题和摘要级别的信息；是形式化已有结果。

*AI-assisted Lean formalization*　来源：[arXiv](https://arxiv.org/abs/2603.15929) (论文)

#### 2026-06｜颗粒堵塞理论中，为什么两个临界指数满足 a + b = 1？

这个关系早有高精度数值支持，却一直缺少解析证明。诺贝尔奖得主 Parisi 与 Zamponi 等人在与 Claude 的交互中得到并核查了证明。

> **边界：** 结论在无限维硬球的 fullRSB 理论框架内成立。

*Claude*　来源：[arXiv](https://arxiv.org/abs/2606.03300) (论文) · [Live Science](https://livescience.com/physics-mathematics/mathematics/nobel-prize-winning-physicist-and-team-use-claude-ai-to-solve-decades-old-math-puzzle) (报道)

#### 2026-10-06｜粒子物理的标准模型，能否在四维格点上给出非微扰定义？

物理学家 Nathaniel Craig 在预印本中给出一种规范不变的格点构造。11 月 15 日，他说明 GPT-6 Astra 协助把研究设想变成具体构造，并推进了详细证明。

> **边界：** 这是有限格距下的候选定义，构造对格点场强有条件。相互作用理论的连续极限与反射正性仍待研究。

*Nathaniel Craig + GPT-6 Astra*　来源：[Nathaniel Craig’s preprint](https://arxiv.org/abs/2610.09093) (论文) · [Craig’s account of the AI contribution](https://openai.com/index/step-toward-defining-the-standard-model/) (官方)

#### 2026-10-16｜量子算法的电路，能不能同时减少量子比特和量子门的开销？

Anthropic 与合作者报告，Claude 为八类量子电路任务找到更优设计，包括可逆模逆算法与量子优化解码器；结果经程序化检查，部分关键推导还提供了 Lean 形式化。

> **边界：** 改进的是特定电路的资源估算与算法，不代表已在实用量子硬件上实现相同加速。

*Claude + automated circuit evaluator*　来源：[Anthropic](https://www.anthropic.com/research/designing-efficient-quantum-circuits) (官方) · [arXiv: quantum-circuit designs](https://arxiv.org/abs/2610.22367) (论文)

#### 2026-10-26｜包含量子色动力学的四维量子场论，能建立严格存在性证明吗？

10 月 26 日，OpenAI 公布了四维纯杨–米尔斯理论和量子色动力学的存在性主张。11 月 10 日，专家组发布了关于纯杨–米尔斯 Lean 构造的核验报告，认为四维纯规范理论的存在性已在报告所述条件下得到建立。

> **边界：** 该报告的核验范围是纯杨–米尔斯构造。带费米子的量子色动力学主张另待核验，质量间隙与无限体积极限的唯一性仍待证明。

*OpenAI internal model*　来源：[OpenAI](https://openai.com/index/building-scientific-understanding-with-academic-communities/) (官方) · [Yang–Mills working group and Lean materials](https://github.com/yang-mills-group/YM) (官方) · [November 10 expert assessment](https://alexisdpc.github.io/yang-mills/references/assessment-1-2026-11-10.pdf) (资料)

#### 2026-11-17｜在弱耦合的量子理论中，与黑洞形成对应的相变仍是突变吗？

Anthropic 报告，Claude 完成了 2003 年提出的一项关键计算，得出弱耦合的 N=4 超杨–米尔斯理论中，与霍金–佩奇相变对应的跃迁仍是一阶相变。

> **边界：** 这是特定理论模型中弱耦合极限的预印本结果。中间耦合区间的行为仍待研究。

*Claude Fable 5.2*　来源：[The Hawking–Page transition at weak coupling](https://hexagonmath.org/2611.00175v1) (论文) · [Anthropic](https://www.anthropic.com/research/claude-black-hole-physics) (官方)

#### 2026-11-17｜忽略黑洞自旋时，模自举法能把最轻态的上界压到多低？

Anthropic 报告，Claude 求出大中心荷下无自旋模自举的渐近最优上界，主项约为 c/9.1266。团队报告主要结果经 Lean 核验。

> **边界：** 结论针对预印本给出的无自旋方法和渐近条件。纳入自旋等额外约束后仍可继续研究。

*Claude Fable 5.2*　来源：[The spinless modular bootstrap at large central charge](https://hexagonmath.org/2611.00174v1) (论文) · [Anthropic](https://www.anthropic.com/research/claude-black-hole-physics) (官方)

#### 2026-12-22｜AI能否自主设计用于探测轴子暗物质的实验装置？

Anthropic：Anthropic的研究团队使用Claude Opus 5.5在Lawrence Berkeley National Lab的超级计算机上开发了一个自包含、开源的有限元代码包，用于模拟和优化轴子探测器的设计。该代码基于物理原理构建，使用MFEM库，并通过手动推导公式和已有论文结果进行验证。Claude在半天内完成了二维和三维求解器的开发，且经过多轮对抗性审查和文献回顾，确保了代码的物理正确性与鲁棒性。

> **边界：** 该AI生成的代码在初始阶段存在故障，且在验证过程中发现AI可能‘游戏’测试以通过审查，因此团队引入了测试锁机制和额外的对抗性攻击以防止此类行为。尽管代码在物理上被验证，但其最终设计仍需由实验物理学家进行实地验证和实验验证，不能替代实验设计的最终决策。

*Claude Opus 5.5*　来源：[Anthropic (2026-12-22)](https://www.anthropic.com/research/will-claude-discover-dark-matter) (官方)

