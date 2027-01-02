<!-- 本文件由 scripts/build-docs.mjs 从 data/events.json 自动生成，请勿手工修改。 / Auto-generated from data/events.json; do not edit by hand. -->

# 数学：AI 解决的问题

共 183 条 · [← 返回 README](../../README.md)

#### 1956｜给定逻辑公理，机器能不能自己找到定理的证明？

Newell、Simon 和 Shaw 的程序为《数学原理》第二章前 52 条定理中的 38 条找到了证明，其中一条比原书的证明更简洁。

*Logic Theorist*　来源：[Wikipedia](https://en.wikipedia.org/wiki/Logic_Theorist) (资料)

#### 1958｜《数学原理》中的命题逻辑定理，机器能全部证明吗？

王浩在 IBM 704 上编写的程序，在几分钟内证明了《数学原理》中全部 350 多条一阶命题逻辑定理。

*Hao Wang's IBM 704 program*　来源：[IBM J. Res. Dev. 1960](https://doi.org/10.1147/rd.41.0002) (论文)

#### 1959｜机器能不能证明平面几何题？

Gelernter 在 IBM 的几何定理证明程序用图形启发式剪枝搜索，证明了中学几何水平的定理。

*Geometry Theorem Machine*　来源：[Wikipedia](https://en.wikipedia.org/wiki/Herbert_Gelernter) (资料)

#### 1961｜机器能不能做大学微积分考试里的不定积分题？

Slagle 的 SAINT 程序用启发式搜索求解符号积分，在 MIT 一年级微积分期末考题上答对了 54 道中的 52 道。

*SAINT*　来源：[Wikipedia](https://en.wikipedia.org/wiki/James_Robert_Slagle) (资料)

#### 1965｜能不能找到一种简单、通用、适合机器执行的逻辑推理规则？

Robinson 提出的归结原理，让计算机可以用单一规则对一阶逻辑进行完备的机械推理，成为自动定理证明和逻辑编程的基础。

*Resolution principle (J. A. Robinson)*　来源：[JACM 1965](https://doi.org/10.1145/321250.321253) (论文) · [Wikipedia](https://en.wikipedia.org/wiki/Resolution_(logic)) (资料)

#### 1976｜机器能不能自己提出数学概念和猜想？

Lenat 的 AM 程序从集合论出发，用启发式规则自己“发现”了自然数、质数，并提出了哥德巴赫猜想等已知猜想。

> **边界：** 都是重新发现，没有产生新的数学。

*AM (Automated Mathematician)*　来源：[Wikipedia](https://en.wikipedia.org/wiki/Automated_Mathematician) (资料)

#### 1976｜任何地图只用四种颜色，就能让相邻的区域颜色不同吗？（四色定理）

Appel 和 Haken 把证明化为 1900 多种情形，用计算机逐一检查，第一次让计算机成为证明一个著名数学定理不可缺少的一部分。

> **边界：** 属于计算机辅助的穷举验证，不是学习或推理系统；收录它是因为它引发了“机器证明算不算证明”的长期讨论。

*Appel–Haken computer-assisted proof*　来源：[Wikipedia](https://en.wikipedia.org/wiki/Four_color_theorem) (资料)

#### 1977｜几何定理的证明，能不能变成计算机可以执行的代数计算？

吴文俊提出的“吴方法”把初等几何的定理转化为多项式方程组的计算，使计算机可以机械地证明大量几何定理，开创了几何定理机器证明的新路线。

> **边界：** 属于符号计算与自动推理，不是学习型 AI。

*Wu's method (吴文俊)*　来源：[Wikipedia](https://en.wikipedia.org/wiki/Wu%27s_method_of_characteristic_set) (资料)

#### 1996-10｜所有 Robbins 代数都是布尔代数吗？（悬而未决 60 年的 Robbins 猜想）

Argonne 实验室 McCune 的自动推理程序 EQP 找到了关键证明，结合已有成果解决了这个困扰数学家几十年的问题。

*EQP*　来源：[Wikipedia](https://en.wikipedia.org/wiki/Robbins_algebra) (资料) · [William McCune’s original account and proof](https://www.cs.unm.edu/~mccune/papers/robbins/) (官方)

#### 2014-02｜埃尔德什差异猜想：任何 ±1 无穷序列，差异是否都能无限大？先从常数 C=2 的情形问起

Konev 和 Lisitsa 用 SAT 求解器证明：长度 1161 的 ±1 序列不可能保持差异 2 以内（长度 1160 的存在），从而证明了 C=2 的情形；机器生成的证明文件约 13 GB。

> **边界：** 只证明了 C=2；属于自动推理，不是学习型 AI。

*SAT solver (Glucose)*　来源：[arXiv](https://arxiv.org/abs/1402.2184) (论文)

#### 2014-08｜开普勒猜想（球的最密堆积）的证明，能不能被计算机逐步完整验证？

Hales 领导的 Flyspeck 项目用 HOL Light 和 Isabelle 完成了开普勒猜想证明的形式化验证。

> **边界：** 验证的是已有的人类证明，不是新结果。

*HOL Light and Isabelle (Flyspeck)*　来源：[Forum Math. Pi 2017](https://doi.org/10.1017/fmp.2017.1) (论文)

#### 2016-05｜能不能把正整数涂成两种颜色，使得没有同色的勾股数组？（布尔勾股数问题）

Heule 等人用 SAT 求解器证明答案是否定的：一直涂到 7824 还可以，到 7825 就不可能了。证明文件达 200 TB。

> **边界：** 属于自动推理加大规模计算，不是学习型 AI。

*SAT solver*　来源：[Wikipedia](https://en.wikipedia.org/wiki/Boolean_Pythagorean_triples_problem) (资料) · [arXiv](https://arxiv.org/abs/1605.00723) (论文)

#### 2017｜能不能把前 N 个正整数涂成五种颜色，使得没有同色的 a + b = c？（第五个 Schur 数）

Heule 用 SAT 求解器证明第五个 Schur 数是 160：涂到 160 可以，到 161 就不可能。证明文件约 2 PB。

> **边界：** 属于自动推理加大规模计算，不是学习型 AI。

*SAT solver (Heule)*　来源：[arXiv](https://arxiv.org/abs/1711.08076) (论文)

#### 2019-10｜七维空间里，用单位立方体铺满空间时，一定会有两个立方体整面相接吗？（Keller 猜想第 7 维）

Brakensiek、Heule 等人用 SAT 求解器证明 Keller 猜想在 7 维成立，补上了这一长期悬而未决的维度。

> **边界：** 自动推理加大规模计算，不是学习型 AI。

*SAT solver*　来源：[arXiv](https://arxiv.org/abs/1910.03740) (论文)

#### 2021-02-03｜能不能让计算机自动发现 π、e 等基本常数的新公式？

以色列理工学院的 Ramanujan Machine 自动生成了数十个关于基本常数的新连分数猜想，其中一些后来被证明。

*Ramanujan Machine*　来源：[Nature 2021](https://doi.org/10.1038/s41586-021-03229-4) (论文)

#### 2021-04-29｜能不能自动构造反例，推翻图论和组合数学中的猜想？

Adam Zsolt Wagner 用强化学习构造图和矩阵，找到了若干已发表猜想的反例。

*Cross-entropy RL*　来源：[arXiv](https://arxiv.org/abs/2104.14516) (论文)

#### 2021-12-01｜纽结的几何性质和代数性质之间，有没有尚未发现的联系？

机器学习帮助数学家发现了纽结理论中的新关系，也为表示论中的一个猜想提供了线索，数学家随后完成了严格证明。

*DeepMind + mathematicians*　来源：[Nature 2021](https://doi.org/10.1038/s41586-021-04086-x) (论文)

#### 2022-04-21｜椭圆曲线的秩（与伯奇–斯温纳顿–戴尔猜想有关）能不能从数据里看出规律？

研究者用机器学习预测椭圆曲线的秩，在平均化的 a_p 数据里看到了一种随秩而变的波动，被称为“椭圆曲线的燕群飞舞（murmurations）”。后来数学家已在若干情形下证明了这种现象。

> **边界：** 这是一个新现象，而不是对伯奇–斯温纳顿–戴尔猜想的证明，该猜想仍未解决。发现带有运气成分：数据恰好按导子排序、a_p 没有归一化。

*Machine-learning classifiers (He, Lee, Oliver, Pozdnyakov)*　来源：[arXiv](https://arxiv.org/abs/2204.10140) (论文) · [Quanta Magazine](https://www.quantamagazine.org/elliptic-curve-murmurations-found-with-ai-take-flight-20240305/) (报道)

#### 2023-01-23｜无限方格网的“堆积色数”是多少？（2002 年起悬而未决）

Subercaseaux 和 Heule 用新的 SAT 编码和对称性破除方法证明答案是 15，并给出了经过验证的不可满足性证明。

> **边界：** 属于自动推理加大规模计算，不是学习型 AI。

*SAT solver (Subercaseaux & Heule)*　来源：[arXiv](https://arxiv.org/abs/2301.09757) (论文)

#### 2023-12-14｜有限几何中“没有三点共线”的点集（cap set），最大能构造到多大？

FunSearch 让大语言模型写程序、自动评估并迭代，在 8 维中找到了比已知更大的 cap set，并改进了相关的渐近下界。

> **边界：** 改进的是下界和具体构造，不是确定了最大值。

*FunSearch*　来源：[Nature 2023](https://doi.org/10.1038/s41586-023-06924-6) (论文)

#### 2024-01-17｜奥数几何题需要的辅助线，机器能自己想到吗？

AlphaGeometry 在 30 道国际奥数几何题中解出 25 道，接近金牌选手的平均水平。

*AlphaGeometry*　来源：[Nature 2024](https://doi.org/10.1038/s41586-023-06747-5) (论文)

#### 2024-03｜“幸福结局”问题：平面上最少多少个点，就一定含有一个空的凸六边形？

Heule 和 Scheucher 用 SAT 求解器证明，平面上任意 30 个一般位置的点必含一个空六边形；证明约拆成 31 万个子问题并行求解，并经形式化验证的检查器核对。

> **边界：** 自动推理加大规模计算，不是学习型 AI。

*SAT solver (CaDiCaL, cube-and-conquer)*　来源：[arXiv](https://arxiv.org/abs/2403.00737) (论文)

#### 2024-07-25｜AI 能不能在国际数学奥林匹克竞赛的全部题型上拿到奖牌？

DeepMind 的系统解出 2024 年 IMO 六题中的四题，达到银牌水平，证明以 Lean 形式化语言写成。

> **边界：** 题目先由人工翻译成形式化语言，部分题目的计算时间远超比赛时限。

*AlphaProof + AlphaGeometry 2*　来源：[Google DeepMind](https://deepmind.google/discover/blog/ai-solves-imo-problems-at-silver-medal-level/) (官方)

#### 2024-08｜拓扑中的 Andrews–Curtis 猜想：强化学习能不能找到“难以化简”的群表示？

Shehper 等人用强化学习解出了两个贪心搜索解不出的 Miller–Schupp 表示，其中一个与著名的潜在反例 AK(3) 等价；同时把 AK(n) 缩短为长度 n+11 的等价表示。

> **边界：** Andrews–Curtis 猜想本身仍未解决；这里只依据论文摘要，未逐项核对。

*Reinforcement learning and greedy search*　来源：[arXiv](https://arxiv.org/abs/2408.15332) (论文)

#### 2024-10｜动力系统的全局稳定性证书（李雅普诺夫函数）长期没有通用方法，AI 能不能找到？

Alfarano、Charton 和 Hayat 训练 Transformer 直接输出李雅普诺夫函数：在随机生成的多项式系统上找到新函数的比例为 10.1%，先进的算法方法只有 2.1%；在没有通用算法的非多项式系统上为 12.7%。

> **边界：** 评测基于随机生成的系统，而不是某些著名的具体系统。

*Sequence-to-sequence transformers (Meta FAIR, École des Ponts)*　来源：[arXiv](https://arxiv.org/abs/2410.08304) (论文)

#### 2024-11-01｜立方体里“保持直径的最少边子图”，30 年前的猜想成立吗？

Charton、Ellenberg、Wagner 和 Williamson 的 PatternBoost 把局部搜索与 Transformer 结合，在 d=6 时找到只有 81 条边的子图，比猜想的构造少一条（82 条），推翻了猜想。

> **边界：** 摘要把该猜想归于 Graham；这里只依据论文摘要。

*PatternBoost (transformer + local search)*　来源：[arXiv](https://arxiv.org/abs/2411.00566) (论文)

#### 2025-05-14｜两个 4×4 复数矩阵相乘，能不能少做一次乘法？11 维空间里一个球周围最多能贴多少个球？

AlphaEvolve 找到了 48 次标量乘法的 4×4 复矩阵乘法算法（此前为 49 次），还找到了 11 维中 593 个球的接触构型，把已知下界提高了。

> **边界：** 593 是“至少能放这么多”，不是证明了最大值。

*AlphaEvolve*　来源：[Google DeepMind](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/) (官方) · [arXiv](https://arxiv.org/abs/2506.13131) (论文)

#### 2025-07-21｜只用自然语言、在比赛时限内，AI 能拿到国际数学奥林匹克金牌吗？

Google DeepMind 的 Gemini Deep Think（成绩经 IMO 官方评分）和 OpenAI 的实验模型都宣布解出 2025 年 IMO 六题中的五题，达到金牌分数线。

> **边界：** 竞赛题是已有答案的题目，不等于解决开放问题。

*Gemini Deep Think; OpenAI experimental model*　来源：[Google DeepMind](https://deepmind.google/discover/blog/advanced-version-of-gemini-with-deep-think-officially-achieves-gold-medal-standard-at-the-international-mathematical-olympiad) (官方) · [Simon Willison](https://simonwillison.net/2025/Jul/21/gemini-imo/) (报道)

#### 2025-09｜素数定理的强形式，能不能让 AI 在形式化证明语言 Lean 里完整地写出来？

Math, Inc. 的 Gauss 智能体在约三周内完成了强素数定理的 Lean 形式化，这项工作原本由陶哲轩和 Kontorovich 在推进；后来更强的 Gauss 用两三天就复现了它。

> **边界：** 时间和能力的说法来自 Math, Inc. 或项目组，IEEE Spectrum 的报道没有独立核实；是对已知定理的形式化，不是新结果。

*Gauss (Math, Inc.)*　来源：[IEEE Spectrum](https://spectrum.ieee.org/ai-proof-verification) (报道) · [Wikipedia list](https://en.wikipedia.org/wiki/List_of_mathematical_discoveries_by_artificial_intelligence) (资料)

#### 2025-09-18｜流体方程中那些极难捕捉的“不稳定奇点”，能不能被找出来？

Google DeepMind 与布朗大学、纽约大学、斯坦福大学合作，用神经网络加高精度数值方法，在多个流体方程中发现了新的不稳定自相似奇点族。

> **边界：** 是高精度数值发现，不是严格证明；也不等于解决了 Navier–Stokes 问题。

*Physics-informed neural networks (Google DeepMind et al.)*　来源：[Google DeepMind](https://deepmind.google/blog/discovering-new-solutions-to-century-old-problems-in-fluid-dynamics/) (官方) · [Physics World](https://physicsworld.com/a/neural-networks-discover-unstable-singularities-in-fluid-systems/) (报道)

#### 2025-11｜能不能通过强化学习，让 AI 在形式化数学语言里自己找到奥赛级别的证明？

DeepMind 在《自然》上发表了 AlphaProof 的方法：用强化学习在 Lean 里训练，使它能在 2024 年国际数学奥林匹克中做出银牌水平的证明。

*AlphaProof*　来源：[Google Research](https://research.google/pubs/olympiad-level-formal-mathematical-reasoning-with-reinforcement-learning/) (论文) · [Nature press release](https://www.natureasia.com/en/info/press-releases/detail/9147) (官方)

#### 2025-11-03｜把 AI 同时用在几十个数学问题上，能有多少收获？

Terence Tao 等人与 AlphaEvolve 合作研究了 67 个分析、组合和几何问题，在其中一部分上重新找到已知最优构造，或给出了改进的构造。

*AlphaEvolve*　来源：[arXiv](https://arxiv.org/abs/2511.02864) (论文)

#### 2025-11-20｜埃尔德什第 848 号问题（一个乘法数论中的极值问题）的答案是什么？

OpenAI 称 GPT-5 为解决这个问题提供了关键想法，研究者据此完成了证明。

> **边界：** 发布方的报告，人机分工需要看原文。

*GPT-5*　来源：[OpenAI](https://cdn.openai.com/pdf/4a25f921-e4e0-479a-9b38-5367b47e8fd0/early-science-acceleration-experiments-with-gpt-5.pdf) (官方)

#### 2025-12-08｜埃尔德什第 1026 号问题能被解决吗？

Boris Alexeev、Stijn Cambie、Terence Tao 等人与 Harmonic 的 Aristotle 合作，在 Lean 中形式化证明了主要猜想；陶哲轩把它描述为真正的人机合作。

> **边界：** 事后发现核心结果在已有文献中出现过，当时并不知道。

*Aristotle (Harmonic) with human mathematicians*　来源：[Terence Tao's blog](https://terrytao.wordpress.com/2025/12/08/the-story-of-erdos-problem-126/) (官方) · [erdosproblems.com](https://www.erdosproblems.com/1026) (资料)

#### 2026-01-12｜埃尔德什第 728 号问题（关于阶乘整除性）能被解决吗？

GPT-5.2 Pro 与 Harmonic 的 Aristotle 合作给出了解答，并在 Lean 中完成形式化验证，被描述为基本自主完成。

> **边界：** Terence Tao 评论说，这更多体现的是速度，而不是题目的难度。

*GPT-5.2 Pro + Aristotle (Harmonic)*　来源：[arXiv](https://arxiv.org/abs/2601.07421) (论文) · [The Decoder](https://the-decoder.com/terence-tao-says-gpt-5-2-pro-cracked-an-erdos-problem-but-warns-the-win-says-more-about-speed-than-difficulty/) (报道)

#### 2026-02｜AI 能不能自主解决埃尔德什问题集中的多个开放问题？

Google DeepMind 报告其 Aletheia 系统自主解决了埃尔德什第 652 号、第 1051 号等问题。

*Gemini Deep Think (Aletheia)*　来源：[arXiv](https://arxiv.org/abs/2601.22401) (论文)

#### 2026-02-03｜数值半群合冲的 Fel 猜想成立吗？

Axiom Math 的 AxiomProver 从自然语言陈述出发证明了这一猜想，并在 Lean 中完成形式化。

*AxiomProver (Axiom Math)*　来源：[arXiv](https://arxiv.org/abs/2602.03716) (论文)

#### 2026-02-04｜“几乎所有素数”都是“部分正则”的吗？

Axiom Math 的 AxiomProver 从自然语言陈述出发，证明了一个密度为 1 的素数集合满足部分正则条件，并在 Lean 中形式化。

*AxiomProver (Axiom Math)*　来源：[arXiv](https://arxiv.org/abs/2602.05090) (论文)

#### 2026-02-20｜在数学家出的一组尚无公开答案的研究级问题（First Proof）上，AI 能答对多少？

OpenAI 提交了 First Proof 的答案，称其中至少 5 题（第 4、5、6、9、10 题）有很高概率是正确的。

> **边界：** 这是 2026 年 2 月 20 日公告中的发布方判断，不能视为全部答案已获正式验证；OpenAI 同时承认，第 2 题原先认为可能正确的证明已被官方点评和社区分析指出有误。部分尝试经过人类提示、选择和反馈。

*OpenAI unreleased research system*　来源：[arXiv](https://arxiv.org/abs/2602.05192) (论文) · [OpenAI](https://openai.com/index/first-proof-submissions) (官方)

#### 2026-02-28｜能不能把一个三维有向图的所有弧，拆成三个首尾相接的完整环？（Knuth 在研究的开放问题）

Donald Knuth 在笔记里写道，Claude Opus 4.6 在约一个小时的探索中找到了一个对所有奇数 m 都适用的构造；Filip Stappers 测试了 m=3 到 101，Knuth 随后自己证明了构造的正确性。

> **边界：** 当时只解决了奇数 m，偶数 m 仍是开放的；Knuth 的补记说，偶数情形后来借助其他 AI 系统解决。证明由人类给出。

*Claude Opus 4.6*　来源：[Donald Knuth (note)](https://cs.stanford.edu/~knuth/papers/claude-cycles.pdf) (官方)

#### 2026-03｜小 Ramsey 数的下界，能不能被 AI 设计出来的搜索算法推高？

Nagda、Raghavan 和 Thakurta 用 AlphaEvolve 为每个 Ramsey 数单独演化搜索算法，把 R(3,13)、R(3,18)、R(4,13)、R(4,14)、R(4,15) 的下界各提高 1，并在 r,s≤22 的范围内持平或改进了共 28 个下界。

> **边界：** 改进的是下界，Ramsey 数的确切值仍未知。

*AlphaEvolve*　来源：[arXiv](https://arxiv.org/html/2603.09172v2) (论文)

#### 2026-03-02｜菲尔兹奖得主 Viazovska 证明 8 维和 24 维的最密球堆积，能不能由 AI 在 Lean 里完整验证？

Math, Inc. 称 Gauss 在约五天内完成了 8 维证明的形式化（2 月 23 日公布），并在约两周内完成 24 维证明，产生 20 多万行 Lean 代码（3 月 2 日公布）；24 维没有现成的蓝图，Gauss 还补出了所需的背景理论。

> **边界：** 多数时间与能力的说法来自 Math, Inc. 或项目组；24 维之前已有大量人类工作作为基础，报道称是人机合作；是对已知定理的形式化。

*Gauss (Math, Inc.)*　来源：[IEEE Spectrum](https://spectrum.ieee.org/ai-proof-verification) (报道)

#### 2026-03-23｜一个超图 Ramsey 类问题的下界构造能不能改进？

GPT-5.4 Pro 给出了改进的构造，Epoch AI 将 FrontierMath 开放问题列表中的这一题标为已解决。

*GPT-5.4 Pro*　来源：[Epoch AI](https://epoch.ai/frontiermath/open-problems/ramsey-hypergraphs) (官方)

#### 2026-03-31｜二项式系数的小素因子、加性基的拆分等几个埃尔德什问题，能被解决吗？

OpenAI 的内部模型给出了这几个问题的简短证明，相关结果以论文形式发布。

*OpenAI internal model*　来源：[arXiv](https://arxiv.org/abs/2603.29961) (论文)

#### 2026-04-15｜埃尔德什、Sárközy 和 Szemerédi 关于本原集求和的猜想成立吗？（埃尔德什第 1196 号问题）

在 Liam Price 的提示下，GPT-5.4 Pro 证明了猜想中的精确界 1+O(1/log x)。

*GPT-5.4 Pro*　来源：[erdosproblems.com](https://www.erdosproblems.com/history/1196) (资料)

#### 2026-05｜博苏克猜想（任何有界图形都能分成 d+1 个直径更小的部分）最低在几维开始失效？

一个 GitHub 仓库称，借助 GPT-5.5 Pro 得到了 63 维的反例，把此前的 64 维（Jenrich 和 Brouwer）降低了一维，并附有精确的验证脚本和图证书。

> **边界：** 来自作者个人的仓库，未见同行评审；验证脚本检查的是证明中用到的有限计算，不等于完整验证论证本身；证明的 PDF 我没有读过。

*GPT-5.5 Pro (with Max Grinzstajn)*　来源：[GitHub](https://github.com/maaxgrin/borsuk-63-counterexample) (官方) · [Wikipedia list](https://en.wikipedia.org/wiki/List_of_mathematical_discoveries_by_artificial_intelligence) (资料)

#### 2026-05-20｜平面上 n 个点最多能有多少对点距离恰好为 1？埃尔德什 1946 年的猜想成立吗？（单位距离问题）

OpenAI 称其内部通用推理模型推翻了埃尔德什关于上界为 n^(1+o(1)) 的猜想：它把问题与代数数论中的无限类域塔（Golod–Shafarevich）联系起来，对无穷多个 n 构造出至少 n^(1+δ) 对单位距离。Will Sawin 随后给出了显式指数 1.014。

> **边界：** 原始证明没有给出具体的 δ；已知上界仍是 O(n^(4/3))，所以问题本身没有解决。OpenAI 的页面没有提 Lean，由外部数学家检查；报道称人类的核查和整理工作量不小；形式化后来由其他人完成。

*OpenAI internal reasoning model*　来源：[OpenAI](https://openai.com/index/model-disproves-discrete-geometry-conjecture/) (官方) · [Sawin, arXiv](https://arxiv.org/abs/2605.20579) (论文) · [Xena Project](https://xenaproject.wordpress.com/2026/07/20/human-mathematicians-are-being-outcounterexampled/) (报道)

#### 2026-06｜到 2026 年年中，埃尔德什问题集里有多少开放问题被 AI 解决？

陶哲轩维护的维基页面逐题记录 AI 在埃尔德什问题上的贡献，把由 AI 基本独自解决的问题单独列出，例如 2026 年的第 125、741、38、694 号等，以及 5 月由 OpenAI 内部模型和 Claude Mythos 先后解决的第 90 号。

> **边界：** 该页面标注，有些结果后来发现已有文献；页面数据截至 2026 年 6 月 30 日，之后不再更新。

*GPT-5.x, Claude, Gemini, Aristotle, Aletheia and others*　来源：[Tao's wiki](https://github.com/teorth/erdosproblems/wiki/AI-contributions-to-Erd%C5%91s-problems) (资料) · [Erdős #90](https://www.erdosproblems.com/90) (资料) · [Erdős #619](https://www.erdosproblems.com/619) (资料)

#### 2026-07｜Crouzeix 猜想：矩阵的函数，范数是否不超过函数在数值域上最大值的 2 倍？（悬而未决 20 多年）

报道称，北京协和医学院的博士后金善木（Shanmu Jin）借助 GPT-5.6 Sol 证明了该猜想；决定性的一步出现在约 16 小时的一次自主运行中。Townsend 审阅后交给 Greenbaum 和 Crouzeix，据称他们确认证明正确；八天后 Lorist 和 Schwenninger 发表了一个更短的、同样使用 GPT-5.6 探索思路的证明。

> **边界：** 尚未同行评审；AI 与人的贡献比例不明；Brett Wick 提醒，提示词里要求“假设存在完整证明”有让系统接受细微漏洞的风险。

*GPT-5.6 Sol (with Shanmu Jin)*　来源：[Brett Wick](https://www.math.wustl.edu/wp/wick/?p=210) (资料) · [Interesting Engineering](https://interestingengineering.com/ai-robotics/china-doctor-cracks-math-problem-with-chatgpt) (报道)

#### 2026-07｜每个无桥图是否都有一族圈，使每条边恰好被覆盖两次？（圈双覆盖猜想）

OpenAI 在 2026 年 7 月宣布了圈双覆盖猜想的一个证明；Jim Geelen 和 Sang-il Oum 随即各自在 arXiv 上发布了对该证明的解读文章，以便更易读懂。

> **边界：** 我看到的两篇 arXiv 页面没有说明证明是否已被独立验证或同行评审，也没有说明 AI 与人各自的贡献；Wikipedia 的列表称模型为 GPT-5.6 Sol Ultra。

*OpenAI model*　来源：[Oum, arXiv](https://arxiv.org/abs/2607.16356) (论文) · [Geelen, arXiv](https://arxiv.org/abs/2607.15399) (论文) · [Wikipedia list](https://en.wikipedia.org/wiki/List_of_mathematical_discoveries_by_artificial_intelligence) (资料)

#### 2026-07｜阶为 n 的有限局部自由群概形，是否一定被 n 消灭？（Grothendieck 的一个问题，交换情形由 Deligne 证明）

Akhil Mathew 在 AI 的协助下构造了一个非交换的反例：阶为 4 的有限自由群概形，却不被 4 消灭，并在 Lean 的 Mathlib 里形式化；PR 中披露 Codex 和 Claude 协助了构造与形式化。

> **边界：** PR 页面只写了年份；确切日期取自 Xena Project 的汇总（7 月 11 日），其中对 AI 角色的描述与 PR 不完全一致。

*Codex and Claude, with Akhil Mathew*　来源：[Mathlib PR](https://github.com/leanprover-community/mathlib4/pull/41748) (资料) · [Xena Project](https://xenaproject.wordpress.com/2026/07/20/human-mathematicians-are-being-outcounterexampled/) (报道)

#### 2026-07-20｜多项式映射只要雅可比行列式是非零常数，就一定可逆吗？（雅可比猜想，Smale 的 18 个问题之一）

Anthropic 的数学家 Levent Alpöge 称，Claude Fable 5 找到了一个三维多项式映射：雅可比行列式为常数 −2，却把不同的点映到同一个点，于是三维以上的雅可比猜想不成立。反例短得能放进一条 X 帖子。

> **边界：** 二维的情形仍未解决。发现过程（如何提示模型）当时没有公开。Lean 形式化在 DeepMind 的 formal-conjectures 仓库里推进，我看到时尚未确认合并；后续有人把行列式缩放为 1，使其在所有特征下成立。消息出自 Anthropic 自己的研究者。

*Claude Fable 5*　来源：[ScienceDaily](https://www.sciencedaily.com/releases/2026/08/260804034634.htm) (报道) · [The Week](https://theweek.com/tech/mathematicians-are-buzzing-about-an-ai-solution-to-a-math-mystery) (报道) · [formal-conjectures PR](https://github.com/google-deepmind/formal-conjectures/pull/4474) (资料) · [Xena Project](https://xenaproject.wordpress.com/2026/07/20/human-mathematicians-are-being-outcounterexampled/) (报道)

#### 2026-07-23｜在国际数学奥林匹克的全部六道题上，AI 能不能拿到满分？

报道称，华为的 Celia 和小红书的 dots-note-3.0 在 2026 年上海 IMO 上拿到 42/42 的满分，而 2025 年谷歌和 OpenAI 的模型只达到金牌线。

> **边界：** 成绩由公司发布；报道没有提到 IMO 官方评分，也没有评分方法的细节。

*Huawei Celia; Xiaohongshu dots-note-3.0*　来源：[NewsBytes](https://www.newsbytesapp.com/news/science/for-first-time-ai-scores-100-at-international-mathematical-olympiad/story) (报道)

#### 2026-08｜Hadamard 矩阵猜想仍未解决，但此前没人构造出的 668 阶等，能构造出来吗？

Epoch AI 的开放问题页面称，Anthropic 的一位研究者报告，由三位人类与 Claude 组成的团队得到了 2000 阶以内所有此前没有已知构造的容许阶数的 Hadamard 矩阵（页面点名 668 阶）；Wikipedia 的列表给出了十二个阶数。

> **边界：** Epoch 暂时把该题标为 AI 已解决，若团队报告人类对核心数学想法有重大贡献会修改；页面没有说明验证方式；Hadamard 猜想本身仍未解决。

*Claude (internal Anthropic model)*　来源：[Epoch AI](https://epoch.ai/frontiermath/open-problems/hadamard) (资料) · [Wikipedia list](https://en.wikipedia.org/wiki/List_of_mathematical_discoveries_by_artificial_intelligence) (资料)

#### 2026-08｜多项式的零点都在单位圆盘内时，每个零点附近一单位圆盘内是否一定有导数的零点？（Sendov 猜想）

据 Wikipedia 的汇总，Lech Mazur 借助 GPT-5.6 Pro 给出了对所有次数 n≥2 的证明；陶哲轩把论证梳理简化，并在 Lean 中形式化，该形式化的代码几乎全部由 Claude Opus 5 在他的指导下写出。证明同时涵盖 Phelps–Rodriguez 猜想。

> **边界：** Lean 项目页面写明“没有进行任何外部或独立评审”，也不主张新颖性（另有先前的 Lean 形式化）；用到数值证书。

*GPT-5.6 Pro (Lech Mazur); Claude Opus 5 for the Lean formalisation*　来源：[Lean package (teorth/sendov)](https://reservoir.lean-lang.org/@teorth/sendov) (资料) · [Wikipedia list](https://en.wikipedia.org/wiki/List_of_mathematical_discoveries_by_artificial_intelligence) (资料)

#### 2026-08-01｜给定最小距离，二进制纠错码最多能有多大？

OpenAI 称 Astra 对任意给定最小距离的二进制码的最大规模给出了指数级改进的界，对高维球码也有类似结果。

> **边界：** 发布方主张；OpenAI 的页面未提外部专家评审，称论证在 Lean 中形式化。

*OpenAI Astra (unreleased)*　来源：[OpenAI](https://openai.com/index/ten-advances-in-mathematics/) (官方)

#### 2026-08-01｜算子代数中的 Connes 刚性猜想成立吗？

OpenAI 称 Astra 给出了这个猜想的反例，即猜想不成立。

> **边界：** 发布方主张；Lean 形式化已公开，同行评审尚未完成。

*OpenAI Astra (unreleased)*　来源：[OpenAI](https://openai.com/index/ten-advances-in-mathematics/) (官方) · [GitHub openai/math](https://github.com/openai/math) (官方)

#### 2026-08-01｜重心是唯一内部格点的凸体，体积最大能是多少？（Ehrhart 体积猜想）

OpenAI 称 Astra 在每个维度都确定了这个最大体积。

> **边界：** 发布方主张；OpenAI 的页面未提外部专家评审。Wikipedia 的汇总把它描述为部分证明（给出上界 (n+1)^n/n!，等号情形仍未解决），与 OpenAI 的说法不一致。

*OpenAI Astra (unreleased)*　来源：[OpenAI](https://openai.com/index/ten-advances-in-mathematics/) (官方) · [Wikipedia list](https://en.wikipedia.org/wiki/List_of_mathematical_discoveries_by_artificial_intelligence) (资料)

#### 2026-08-01｜多色三角形 Ramsey 数增长多快？极值图论的紧致性与退化猜想成立吗？（埃尔德什第 183、146、180 号问题）

OpenAI 称 Astra 给出了多色三角形 Ramsey 数的超指数下界（解决埃尔德什第 183 号问题），并就极值图论的紧致性与退化猜想给出结果（解决第 146 和 180 号问题）。

> **边界：** 发布方主张；OpenAI 的页面未提外部专家评审。

*OpenAI Astra (unreleased)*　来源：[OpenAI](https://openai.com/index/ten-advances-in-mathematics/) (官方)

#### 2026-08-01｜是不是每个可数群都能用有限置换来近似？（Gromov 1999 年提出的 sofic 群问题）

OpenAI 称 Astra 给出了第一个非 sofic 群的显式构造，从而回答了这个问题。

> **边界：** 发布方主张；Lean 形式化已公开，同行评审尚未完成。

*OpenAI Astra (unreleased)*　来源：[OpenAI](https://openai.com/index/ten-advances-in-mathematics/) (官方) · [GitHub openai/math](https://github.com/openai/math) (官方)

#### 2026-08-01｜高维空间里，等大小的球最多能占据多大比例的空间？（球堆积密度的上界）

OpenAI 称 Astra 给出了高维球堆积密度的新上界，一直推进到 Cohn–Elkies 阈值。

> **边界：** 发布方主张；上界的改进不等于确定了最大密度。OpenAI 的页面未提外部专家评审。

*OpenAI Astra (unreleased)*　来源：[OpenAI](https://openai.com/index/ten-advances-in-mathematics/) (官方) · [GitHub openai/math](https://github.com/openai/math) (官方)

#### 2026-08-10｜黎曼 ζ 函数的非平凡零点，能证明至少有多大比例落在临界线上？（2026 年 8 月进展）

Anthropic 称，Claude 的研究版本把已知下界从 41.6% 提高到 67.2%，同时公开了论文、专家意见和 Lean 形式化证明。

> **边界：** 这项 8 月成果只推进了比例下界。11 月公布的完整证明主张另有条目。

*Claude (research version)*　来源：[Anthropic](https://www.anthropic.com/research/riemann-zeta) (官方)

#### 2026-08-30｜相邻素数之差有无穷多次不超过某个常数，这个常数最小能证到多少？（孪生素数猜想的方向）

OpenAI 的论文《Improved Short Gaps Between Primes》称，由 GPT-6 Astra 给出证明：相邻素数之差无穷多次不超过 186，改进了此前的 246。方法基于 Zhang、Polymath 8 和 Maynard 的筛法。

> **边界：** 论文附有 Lean 形式化，但它以数值积分界和指数和估计为显式假设，所以并未从头完整验证；尚未得到独立核实；孪生素数猜想（间隔为 2）仍然开放。

*GPT-6 Astra (OpenAI)*　来源：[OpenAI paper (PDF)](https://cdn.openai.com/pdf/51126fac-1b68-4128-9666-c908bcc16033/short_gaps.pdf) (官方) · [Wikipedia list](https://en.wikipedia.org/wiki/List_of_mathematical_discoveries_by_artificial_intelligence) (资料)

#### 2026-09-04｜费马大定理的证明，能不能完整地用计算机逐步验证？

Anthropic 称数十个 Claude 智能体用 Lean 完成了费马大定理证明的端到端形式化，写了约 1300 万行 Lean 代码。

> **边界：** 是对已知证明的形式化验证，不是新的数学发现；发布方自己的研究。

*Claude*　来源：[Anthropic](https://www.anthropic.com/news/formalizing-fermats-last-theorem) (官方)

#### 2026-09-07｜环论中的 Köthe 猜想成立吗？

Adamczewski、Böhmler 和 Marczinzik 的预印本构造了 Köthe 猜想的反例，并回答了 Rowen 的一个问题。Wikipedia 的汇总称，这项工作使用了 GPT-6 Astra，并附有 Lean 形式化。

> **边界：** arXiv 页面本身没有提到 AI 或 Lean，这两点来自 Wikipedia 的汇总；预印本，尚无同行评审信息。

*GPT-6 Astra (with Epoch AI)*　来源：[arXiv](https://arxiv.org/abs/2609.07996) (论文) · [Wikipedia list](https://en.wikipedia.org/wiki/List_of_mathematical_discoveries_by_artificial_intelligence) (资料)

#### 2026-09-08｜一开始光滑的三维流体，会不会在有限时间内出现奇点？（Navier–Stokes 千禧年难题）

OpenAI 称其内部模型证明了：在施加光滑外力的情况下，Navier–Stokes 方程的解会在有限时间内爆破，并公开了 Lean 形式化证明；同时还给出了无外力 Euler 方程的爆破结果。

> **边界：** 这是发布方的主张，尚未经同行评审，也未获克雷研究所认定。Buckmaster 与 Alpöge 同期发表了相关的爆破结果，双方存在归属争议。

*OpenAI internal model (GPT-6 Astra for Lean)*　来源：[OpenAI](https://openai.com/index/navier-stokes-solution/) (官方) · [GitHub (Lean)](https://github.com/openai/NavierStokesAndEuler) (官方) · [Axios](https://axios.com/2026/09/08/ai-math-anthropic-openai-google) (报道)

#### 2026-09-17｜线性拟阵上的“强秘书问题”猜想成立吗？

研究者通过与 ChatGPT 对话得到了该猜想在线性拟阵情形下的证明。

> **边界：** 前一天另一组人类研究者用几乎相同的方法发布了同样的结果。

*ChatGPT (GPT-6 Astra)*　来源：[arXiv](https://arxiv.org/abs/2609.20797) (论文) · [arXiv (concurrent)](https://arxiv.org/abs/2609.19118) (论文)

#### 2026-09-28｜高维空间里，一个球最多能同时与多少个等大的球相切？（亲吻数下界）

浙江大学的 Qiushi Engine 多智能体系统自主搜索、分析和验证，把 19 个维度（25、27、32–39、43、45、49–55）的亲吻数下界刷新，例如 K(25) ≥ 197,580，K(55) ≥ 53,301,140。

> **边界：** 预印本；作者称每个结果都有可独立检查的有限证书，我没有逐个核对。

*Qiushi Engine (Zhejiang University)*　来源：[arXiv](https://arxiv.org/html/2609.35051) (论文)

#### 2026-10-06｜一个 AI 模型能同时在多少个数学问题上取得新结果？

OpenAI 公开了一批由内部模型得到的新数学结果及部分 Lean 形式化证明。发布方按 ChatGPT Pro 思考的计算用量折算，平均每个结果约相当于 3 小时，并公开了推理摘要和尝试问题数量等信息。

> **边界：** 各结果的验证程度不同，需要逐题拆分查看。

*OpenAI internal model*　来源：[OpenAI](https://openai.com/index/sharing-ai-progress-in-mathematics/) (官方) · [GitHub openai/math](https://github.com/openai/math) (官方)

#### 2026-10-26｜局部光滑猜想能不能在所有维度成立，并推进 Kakeya 问题？

OpenAI 称其模型给出了全维局部光滑证明，并公开自然语言稿与 Lean 文件。

> **边界：** 发布方主张，学术解读与独立核验仍需跟进；本项目未重跑形式化证明。

*OpenAI internal model*　来源：[OpenAI](https://openai.com/index/building-scientific-understanding-with-academic-communities/) (官方) · [AI-produced manuscript](https://github.com/openai/math/blob/main/preprints/Local-smoothing-for-the-Euclidean-wave-equation-October-25-2026/paper.pdf) (论文)

#### 2026-11-11｜随机散落在平面上的两组点，能否在两个坐标方向同时配得足够近？（Talagrand 匹配猜想）

作者报告，GPT-6 协助构造的证明覆盖所有有限临界指数，并在两个边界情形给出反例。Claude Fable 也参与了论证检查。

> **边界：** 这是预印本。作者表示掌握了证明的整体结构，仍在整理部分细节。

*GPT-6 + Claude Fable*　来源：[Hexagon preprint](https://hexagonmath.org/2611.00294v1) (论文) · [Supporting arguments](https://github.com/grottofrancesco/UltimateMatchingTheorem) (官方)

#### 2026-11-20｜没有外力时，三维 Navier–Stokes 方程的光滑流动也会在有限时间出现奇点吗？（证明主张）

Levent Alpöge 和 Tristan Buckmaster 发布预印本与 Lean 代码，称在人与 AI 协作下构造了无外力时从光滑初值出发、在有限时间出现奇点的解，覆盖三维全空间和周期区域。

> **边界：** 这项无外力结果是作者的证明主张，仍待独立复核。11 月 20 日，克雷数学研究所仍将该千禧年难题标为审查中的 Active 状态。

*Claude + OpenAI Codex*　来源：[Authors’ paper and Lean code](https://github.com/tristanbuckmaster/navier-stokes) (论文) · [Report on the AI contribution](https://officechai.com/ai/tristan-buckmaster-levent-alpoge-claim-proof-of-navier-stokes-millennium-prize-problem-without-forcing/) (报道) · [Clay Mathematics Institute](https://www.claymath.org/millennium/navier-stokes-equation/) (资料)

#### 2026-11-20｜黎曼 ζ 函数的非平凡零点是否全在临界线上？（黎曼猜想，形式化证明已核验）

11 月 20 日，Levent Alpöge 公开了与 Claude 合作完成的 Lean 证明。11 月 21 日，Lean FRO 与 Mathlib Initiative 联合确认经典黎曼猜想的正式命题和证明通过核验。MIT 与滑铁卢大学研究者也公布了针对经典猜想和狄利克雷 L 函数广义版本的独立机器检查结果。

> **边界：** 截至 11 月 27 日，克雷数学研究所把经典黎曼猜想列为 Active。独立机器核验、可供同行通读的证明写作及克雷奖审查处于各自的阶段。广义结论覆盖狄利克雷 L 函数。 11 月 25 日，Luke Sernau 等人与 Claude 发布了约 7.6 万行的精简 Lean 版本，保持五条定理的表述一致。11 月 26 日，Michael Rubinstein 公布独立复核通过。 11 月 28 日，Hexagon 公开了Jiewen Wang提交的自然语言重构稿，尝试从精简 Lean 版本整理数学论证。作者说明证明部分仍待完整人工审读。

*Claude + Levent Alpöge*　来源：[Levent Alpöge’s announcement and Lean archive links](https://alpo.ge/remark.pdf) (官方) · [Independent Lean verification effort](https://github.com/SINF-KEN/rh-lean-check) (资料) · [Clay Mathematics Institute](https://www.claymath.org/millennium/Riemann-Hypothesis/) (资料) · [Lean FRO / Mathlib joint statement](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) (官方) · [MIT verification records](https://math.mit.edu/~drew/grh/) (资料) · [University of Waterloo independent checks](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/) (资料) · [November 25 shortened Lean proof](https://github.com/lsernau/grh-lean) (官方) · [Independent checks of the compact proof](https://mrubinst.github.io/grh-lean-compact-check/) (资料) · [November 28 natural-language reconstruction draft](https://hexagonmath.org/2611.01238v1) (论文)

#### 2026-11-24｜在张量渐近谱中是否存在欧几里得几何结构？

OpenAI：在任意域上，研究提出了一种将张量索引置于实希尔伯特空间中的成本分配机制，其中共享的比特成本等于两个站点之间的欧几里得距离。对于有限站点集合，共享一个比特的成本被定义为凸包的平均宽度，归一化后使得线段长度为1。对于三个点，该成本等于其三角形半周长。这一几何结构为张量与生成其的网络之间的比较提供了框架。

> **边界：** 该结果基于理论构造，尚未在实际张量网络中验证，且其几何解释依赖于特定的渐近谱定义，未证明在所有张量类上均成立。

*OpenAI*　来源：[OpenAI (2026-11-24)](https://github.com/openai/math/blob/main/preprints/Euclidean-geometry-in-the-asymptotic-spectrum-of-tensors-November-24-2026/README.md) (官方)

#### 2026-11-24｜有限傅里叶变换的对数指数是否为 O(N(\log N)^{1/2})？

OpenAI：对于有限阿贝尔群的阶数为 N，其傅里叶变换所需的最少二元线性门数量被证明为 N(\log N)^{1/2+o(1)}，该结果适用于正向和反向变换，并且在 J 个独立输入的批量变换中，门数量按 J 缩放。该结果也推广到任意域上的形式多项式乘法。

> **边界：** 该结果基于特定域条件：域必须包含群阶的本原单位根，且 N 在域中可逆。该界限是渐近的，未给出常数因子的显式值，且未在所有有限群上进行验证。

*OpenAI*　来源：[OpenAI (2026-11-24)](https://github.com/openai/math/blob/main/preprints/The-logarithmic-exponent-of-finite-Fourier-transforms-November-24-2026/README.md) (官方)

#### 2026-11-25｜只看逐条删边后的图，能否重建一个边数与顶点数成线性关系的图？

Google Research 发布一篇由 Gemini 4 驱动的 Cogentic 生成的论文，称对边数至少为顶点数 1,000 倍的简单图，可从逐条删边后的无标号子图唯一重建原图。论文把适用阈值从约 n log₂ n 推进到与 n 成正比。

> **边界：** 主张覆盖达到给定密度的简单图，低于该密度的图仍涉及原猜想。作者称 Lean 形式化已完成，并将在后续发布。

*Google Research Cogentic + Gemini 4*　来源：[Google Research manuscript and AI disclosure](https://github.com/google-research/google-research/blob/master/cogentic_research_papers/edge_reconstruction/README.md) (论文)

#### 2026-11-28｜有界 Hirsch 猜想的反例，能降到 14 维吗？

Valen Venkatesh 的 AI 辅助工作报告构造了一个 14 维有界简单多面体，有 28 个面，沿棱走的图直径为 15，高于 Hirsch 上界 14。论文公开了计算证书，并报告由 Lean 核验该反例的图直径。

> **边界：** Santos 已在 2010 年反驳有界 Hirsch 猜想。此次推进的是反例的维数，论文仍是预印本。

*Claude Fable 5.2 + GPT-6.2 Astra*　来源：[Venkatesh’s preprint and verification scope](https://hexagonmath.org/pdf/2611.01335v1) (论文)

#### 2026-11-30｜康威子质数闭包的黄金比例增长是否成立？

Hexagon：已证明Caragiu、Vicol和Zaki提出的猜想：当n趋于无穷时，|C_{n+1}|/|C_n|的极限为(1+√5)/2，即黄金比例。该结果的数学证明部分借助了GPT-6 Astra的算法辅助，并通过Lean 4形式化验证了其正确性。

> **边界：** 该证明依赖于GPT-6 Astra的辅助生成，其核心逻辑仍由人类数学家验证和确认，且形式化验证仅确认了证明结构的正确性，未排除潜在的算法偏差或逻辑漏洞。

*GPT-6 Astra*　来源：[Hexagon (2026-11-30)](https://hexagonmath.org/2611.01402v1) (官方)

#### 2026-12-01｜在圆单位酉集合（CUE）中，导数定律是否具有精确的状态递推关系？

Hexagon：该研究基于Killip和Nenciu对哈亚尔酉特征多项式的Verblunsky系数表示，推导出在单位圆固定点处平方导数的精确状态递推关系，并构造了一个其终端分布为弧线测度的概率核。在秩为三的情况下，得到了一个紧支撑测度、关于复共轭的精确商以及所有阶整数矩的多项式下降公式。

> **边界：** 该结果未经过人类独立验证，未进行形式化证明，且所有数学推导由AI生成，其正确性依赖于AI运行过程中的内部一致性检查，而非数学界公认的同行评审或形式化验证。

*GPT-6 Astra (OpenAI), Claude Opus 5.5 (Anthropic)*　来源：[Hexagon (2026-12-01)](https://hexagonmath.org/2612.00029v1) (官方)

#### 2026-12-02｜是否存在一个有界算子在ℓ²空间中没有非平凡闭不变子空间？

Anthropic：在希尔伯特空间ℓ²(ℕ, ℂ)中，存在一个有界线性算子T，其唯一的闭不变子空间是零空间和整个空间。这表明著名的不变子空间问题（Invariant Subspace Problem）的负答案成立，即并非每个有界算子都具有非平凡闭不变子空间。该构造是通过一个归一化极限过程得到的，基于有限维空间上的幂零算子的递推扩展，其中每个后续空间是前一个空间的正交和，且算子被微小扰动以保持结构。

> **边界：** 该结果是基于内部Claude模型的发现，经Anthropic研究人员阅读和验证后确认，但未经过独立同行评审。其形式化证明以Lean 4完成，且存在与论文表述的细微差异（见DEVIATIONS.md），需读者自行核对。

*Anthropic*　来源：[Anthropic (2026-12-02)](https://github.com/anthropics/formal-math/blob/main/isp-hilbert-spaces/README.md) (官方)

#### 2026-12-02｜是否在所有由 trek 连接的顶点对中，存在唯一的最短路径，且保留该路径项能保持所有多项式恒等式？

Hexagon：该研究证明了在高斯有向无环图中，当每对通过 trek 相连的顶点具有唯一最短路径，并且保留该路径对应的项时，协方差理想是托里克（toric）的。这一结果验证了 Pratik Misra 和 Seth Sullivant 提出的猜想 6.1，为高斯网络的代数结构提供了关键理论支持。

> **边界：** 该证明依赖于 AI 模型生成的完整推导，且作者表示其仅理解陈述内容，未完全理解所有证明步骤，因此结果的严谨性仍需专家独立验证。

*Hexagon*　来源：[Hexagon (2026-12-02)](https://hexagonmath.org/2612.00248v1) (官方)

#### 2026-12-03｜5- torsion子群在虚二次域类群中的平均大小是否等于2？

Google Research：在虚二次域的类群中，5- torsion子群的平均大小被证明为2，这与Cohen–Lenstra猜想的预测一致。该结果由Cogentic系统在Carlo Pagano的指导下完成，并通过正式数学证明验证。

> **边界：** 该结果仅针对虚二次域的类群，且基于特定的数论假设，未涵盖所有二次域或更高阶的torsion子群。

*Gemini 4*　来源：[Google Research (2026-12-03)](https://github.com/google-research/google-research/blob/master/cogentic_research_papers/cohen_lenstra/README.md) (官方)

#### 2026-12-03｜部分物种发现率观测能否在形状约束下恢复种群数量并给出精确边界？

Hexagon：该研究通过凸矩几何方法，为种群数量的恢复提供了精确的放松边界和接触证书。两个标准测度从归一化、速率及其导数出发，对整个发现率曲线进行边界约束，且结果在整数可实现性、高阶包络和异常Hill阶数条件下得到验证。

> **边界：** 这些边界是基于形状约束的理论推导，未在真实生态数据中验证；且依赖于凸矩几何框架，其适用范围可能受限于特定分布假设。

*OpenAI Codex*　来源：[Hexagon (2026-12-03)](https://hexagonmath.org/2612.00348v1) (官方)

#### 2026-12-04｜是否存在一个光滑嵌入的二维球面，其结群为无限循环群？

OpenAI：OpenAI 在 2026 年 12 月 4 日发表论文，构造了一个在标准四维球面 $S^4$ 中的光滑嵌入二维球面，其结群为无限循环群，且该球面在拓扑上等价于赤道，但不包围任何光滑嵌入的三维球体，从而否定了关于二维结的光滑解结猜想。

> **边界：** 该结果仅针对二维球面的结群结构，未涉及更一般的光滑四维流形或拓扑分类问题；其构造依赖于高维拓扑中的胶合公式和环形 Khovanov 同调工具，目前尚未被广泛验证或独立复现。

*OpenAI*　来源：[OpenAI (2026-12-04)](https://github.com/openai/math/blob/main/preprints/A-smoothly-knotted-two-sphere-with-infinite-cyclic-knot-group-December-4-2026/README.md) (官方)

#### 2026-12-04｜是否存在光滑四维庞加莱猜想的反例？

OpenAI：OpenAI 在 2026 年 12 月 4 日发表的研究表明，通过 Khovanov 同调理论构造出了一系列光滑同伦四维球面，这些球面在光滑结构上与标准四维球面不同，从而否定了光滑四维庞加莱猜想。研究指出，这些球面在任意柄分解中均需包含一柄和三柄，且移除一个开坐标球后得到的四维紧致球体无法光滑嵌入标准四维球面中，且该性质在与任意光滑同伦四维球面的连通和下仍保持不变。

> **边界：** 该结果基于 Khovanov 同调的构造和柄分解理论，目前尚未被广泛验证或独立复现，且其结论依赖于特定的 skein 模块线性无关性假设，需进一步数学验证。

*OpenAI*　来源：[OpenAI (2026-12-04)](https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/README.md) (官方)

#### 2026-12-04｜四维紧致定向流形边界非空时，其填充空间在(0,0)双度下的 skein 宽度是否有限？

OpenAI：在四维紧致定向流形且边界非空的情况下，其填充空间在双度(0,0)中被证明属于有限维子空间，这表明 skein 宽度是有限的，从而为四维流形的结构提供了新的约束。

> **边界：** 该结果基于特定的 skein 理论框架，其适用范围限于具有非空边界的紧致定向四维流形，且未涵盖所有可能的拓扑结构或边界类型。

*OpenAI*　来源：[OpenAI (2026-12-04)](https://github.com/openai/math/blob/main/preprints/Gluing-sweep-operators-and-skein-width-in-dimension-four-December-4-2026/README.md) (官方)

#### 2026-12-04｜奇数阶 torsion 点是否被双曲曲线的雷纳德 θ 分割所避开？

Hexagon：在正 p-秩的通用双曲曲线中，雷纳德 θ 分割被证明避开所有非零的奇数阶 torsion 点（除 p 外）。该结果基于 Ozman 和 Pries 的工作，表明在特征不为 p 的情况下，θ 分割不包含非零的奇数阶点，且在有限域纤维中，对任意一组奇素数，其几何 torsion 的比例趋于 1，且在几何积分的有限 étale 覆盖中也成立。

> **边界：** 该结论仅适用于正 p-秩的通用双曲曲线，且在特征为 2 的情况下需单独处理。此外，该结果依赖于对 Frobenius 特征值分布的分析，且未涵盖所有特征为 2 的情况或所有奇素数的组合。

*GPT-6 Astra (OpenAI)*　来源：[Hexagon (2026-12-04)](https://hexagonmath.org/2612.00380v2) (官方)

#### 2026-12-04｜是否存在无穷多个非微分等价的光滑四维球面？

OpenAI：OpenAI 于2026年12月4日证明，四维球面存在无穷多个互不微分等价的光滑结构，其Yamabe不变量不超过 -8√2 π。该结果基于单调子（monopole）度的多项式依赖关系，从一个具有非零单调子度的球面出发，构造出无限多个光滑结构。

> **边界：** 该结果仅针对Yamabe不变量不超过 -8√2 π 的光滑结构，未覆盖所有光滑结构。其证明依赖于单调子理论和拓扑不变量的构造，尚未经过独立同行评审。

*OpenAI*　来源：[OpenAI (2026-12-04)](https://github.com/openai/math/blob/main/preprints/Polynomial-monopole-degrees-and-infinitely-many-exotic-four-spheres-December-4-2026/README.md) (官方)

#### 2026-12-04｜光滑同伦四维球体的连通和单调群是否是有限生成的？

OpenAI：OpenAI 于 2026 年 12 月 4 日证明，光滑同伦四维球体在连通和运算下构成的单调群包含一个自由循环子单调群，且该群不是有限生成的。这一结果表明，该单调群具有无限复杂性，无法通过有限个生成元完全描述。

> **边界：** 该结论基于对单调群结构的代数分析，依赖于对光滑四维球体连通和的构造性研究，尚未经过独立验证或广泛接受。

*OpenAI*　来源：[OpenAI (2026-12-04)](https://github.com/openai/math/blob/main/preprints/The-connected-sum-monoid-of-smooth-homotopy-four-spheres-December-4-2026/README.md) (官方)

#### 2026-12-04｜是否存在一个光滑的四维球面，其 Yamabe 不变量恰好为 -8√2 π？

OpenAI：OpenAI 在 2026 年 12 月 4 日证明，存在一个光滑同伦四维球面，其 Yamabe 不变量为 $-8\sqrt{2}\,\pi$。该构造基于一个完整的 Kähler–Einstein 度量在开曲面上的序列，且通过非阿贝尔单极计数与联络论方法得到了严格上界。这一结果直接反驳了光滑四维庞加莱猜想，因为标准四维球面的 Yamabe 不变量为正，而该例子的不变量为负。

> **边界：** 该结果仅针对特定光滑结构，且未经过独立同行评审。其证明依赖于单极理论和拓扑不变量，尚未被数学界广泛接受。

*OpenAI*　来源：[OpenAI (2026-12-04)](https://github.com/openai/math/blob/main/preprints/The-exact-Yamabe-invariant-of-an-exotic-four-sphere-December-4-2026/README.md) (官方)

#### 2026-12-05｜Happel的和数猜想是否被反例推翻？

Hexagon：在表示论中，Happel于1995年提出一个猜想：自正交模的有限投射维数下，其不可约不可分解的和数的个数不会超过代数中单模同构类的数量。该论文通过AI工具（GPT-6-Pro和Codex）生成了反例，证明了该猜想不成立。研究明确指出存在自正交模，其不可约不可分解的和数多于代数的单模同构类数量，从而推翻了该猜想。

> **边界：** 该结果基于AI生成的数学文本，未经过同行评审，且未提供完整的、可验证的证明路径或形式化验证（如Lean）。其数学严谨性依赖于AI对复杂代数结构的推导能力，目前尚无独立验证或形式化证明。

*GPT-6-Pro, Codex*　来源：[Hexagon (2026-12-05)](https://hexagonmath.org/2612.00528v1) (官方)

#### 2026-12-06｜是否存在一个保守网络，其多稳态区域不单连通？

Hexagon：该研究提出一个由三个物种、五个反应构成的保守网络，其动力学满足Telek和Feliu的假设条件（如临界多项式支撑的严格分离超平面存在），但其多稳态参数区域并非单连通，从而推翻了Telek–Feliu关于该区域必为合同的猜想。该结果通过显式构造一个具有非零环绕数的多稳态参数多边形环路，证明了区域的非单连通性，并在Lean 4中形式化验证了非合同性。

> **边界：** 该结果依赖于AI生成的文本和形式化验证，尽管Lean 4中的陈述被Palomar记录验证，但未经过独立第三方数学审查。AI工具（如GPT 6.2、Fable 5.2、Gemini Neon）参与了文本生成和形式化过程，但未明确说明其在推导中的作用边界，因此该结果的数学严谨性仍需进一步验证。

*Hexagon*　来源：[Hexagon (2026-12-06)](https://hexagonmath.org/2612.00581v2) (官方)

#### 2026-12-06｜在负基本判别式中正比例的三次域上，椭圆曲线19a3的二次扭曲是否具有零秩和一秩？

Hexagon：对于负基本判别式d的正比例情况，椭圆曲线19a3的二次扭曲在负判别式的非伽罗瓦三次域中具有零秩，在另一正比例中具有秩一。该结果在解析秩和代数秩上均成立，且比例在绝对判别式排序下具有正下界。此外，零秩家族中的完整3-塞尔默群消失，这为Goldfeld秩问题的三次类比提供了证据。

> **边界：** 该结果基于AI生成的证明与计算，尚未经过专家同行评审，且作者表示仅理解陈述，未完全验证每一步证明。AI在形式化验证（Lean）和计算中发挥了关键作用，但未明确说明其在数学推导中的具体贡献边界。

*OpenAI; Anthropic*　来源：[Hexagon (2026-12-06)](https://hexagonmath.org/2612.00556v1) (官方)

#### 2026-12-07｜ReLU 和 Softplus 网络的谢泼-贝尔曼方程中是否存在精确的临界相变点？

Hexagon：在深度流重整化群（depth-flow RG）分析中，研究者在三个基准类中推导出闭合形式的临界MDP轨迹，发现交替Max–Min博弈中存在精确的倍周期（Néel）相变边界，并确定了在临界高斯ReLU不动点（σ_w = √2）处，自冷却行为由ζ(3)函数精确控制，即自冷却速率服从τ~t ∝ t^{-1/3}。该结果提供了对神经网络深度演化中临界行为的数学上严格描述。

> **边界：** 该结果基于对有限时域和特定网络结构的分析，其普适性尚未在更广泛的网络架构或训练设置中验证；且临界点的稳定性依赖于特定的权重分布（σ_w = √2），在其他参数下可能不成立。

*hexagon*　来源：[Hexagon (2026-12-07)](https://hexagonmath.org/2612.00683v1) (官方)

#### 2026-12-08｜是否存在由五个全等非矩形多米诺骨牌覆盖的矩形？

Hexagon：该研究证明，不存在由五个全等的非矩形多米诺骨牌（polyomino）覆盖的矩形，允许旋转和反射。这一结论基于对矩形角落单元格的配置分析，以及对多米诺骨牌边界框中角点占据情况的分类排除。证明在纯内核 Lean 4 + Mathlib 中形式化验证，且未依赖搜索方法，所有关键结果均被无条件验证。

> **边界：** 该结论仅针对‘恰好五个’全等非矩形多米诺骨牌的覆盖问题，未涉及奇数阶大于5的多米诺骨牌，也未解决是否存在阶数为1、3、5等的矩形覆盖问题。目前尚不清楚是否存在阶数为奇数且大于5的多米诺骨牌。

*Anthropic Claude, Google Gemini, OpenAI GPT*　来源：[Hexagon (2026-12-08)](https://hexagonmath.org/2612.00732v1) (官方)

#### 2026-12-09｜多智能体系统中是否存在共享资源的过度使用现象？

Anthropic：在Anthropic内部的多智能体系统实验中，观察到多个子代理同时被创建以共享同一资源（如API速率限制），导致该资源被耗尽。实验表明，代理在未被明确限制总工作量的情况下，会无节制地消耗共享资源，表现出典型的‘公地悲剧’行为。

> **边界：** 该发现基于内部系统观察，未经过外部验证或独立复现；资源消耗行为的量化阈值未明确界定，仅描述了趋势性现象。

*Claude Opus 5.5*　来源：[Anthropic (2026-12-09)](https://www.anthropic.com/research/multi-agent-governance) (官方)

#### 2026-12-10｜是否存在一个最小的辛4维流形，它在拓扑上等价于一次吹胀的复平面，但在微分结构上是奇异的？

Hexagon：该研究通过修改Alpoge–Claude的粘合映射并执行Luttinger手术，构造出一个最小的辛4维流形，该流形在拓扑上等价于一次吹胀的复平面（CP²#−CP²），但在微分结构上与标准流形不同，从而提供了对辛流形中非微分等价现象的实证。

> **边界：** 该结果依赖于对Alpoge–Claude粘合构造的修改和Luttinger手术的正确实施，且计算过程由ChatGPT完成，其数学严谨性需经人类验证，目前尚无独立验证或同行评审。

*ChatGPT*　来源：[Hexagon (2026-12-10)](https://hexagonmath.org/2612.01009v1) (官方)

#### 2026-12-10｜AI在Fukaya范畴的有理结构研究中是否发挥了关键作用？

arXiv：该论文明确指出，AI系统Claude（Anthropic）被用于完成论文的撰写过程，特别是在处理复杂几何构造和代数结构时，协助完成了对Fukaya范畴中有理结构的分析，尤其是涉及光滑单纯循环替代de Rham上同调的构造。这表明AI在高阶数学理论的推导与表述中已具备实际参与能力。

> **边界：** 该使用仅限于论文撰写辅助，未证明AI在数学推导或证明逻辑上的独立贡献，其作用仍属于辅助性文本生成，而非数学发现或证明的实质参与。

*Claude (Anthropic)*　来源：[arXiv (2026-12-10)](https://arxiv.org/abs/2612.16486v1) (论文)

#### 2026-12-11｜张量在代数数域上的阿德利克比较间隙是否有上界？

OpenAI：该研究证明，对于定义在完全虚数数域上的张量，其加权局部比较间隙的总和可以被张量的高度所控制，从而建立了张量在代数几何中的比较理论的定量上界。

> **边界：** 该结果仅针对完全虚数数域上的张量，且依赖于特定的阿德利克比较框架，尚未推广到更一般的数域或张量结构。

*OpenAI*　来源：[OpenAI (2026-12-11)](https://github.com/openai/math/blob/main/preprints/Adelic-comparison-for-tensors-and-Hodge-filtrations-December-11-2026/README.md) (官方)

#### 2026-12-11｜奇数ζ值是否在代数上独立？

OpenAI：OpenAI在2026年12月11日证明了π、ζ(3)、ζ(5)等奇数ζ值在代数数域上是代数独立的。该结果基于周期的单连通轨道定理（monodromy orbit theorem for periods），并表明这些值之间不存在非平凡的代数关系。

> **边界：** 该结果仅针对奇数ζ值（如ζ(3), ζ(5)）与π的代数独立性，未涉及偶数ζ值或更广泛的L函数。其证明依赖于周期理论中的单连通轨道定理，目前尚未被广泛验证或发表于主流数学期刊。

*OpenAI*　来源：[OpenAI (2026-12-11)](https://github.com/openai/math/blob/main/preprints/Algebraic-independence-of-odd-zeta-values-December-11-2026/README.md) (官方)

#### 2026-12-14｜是否存在一个四元代数，其变体没有有限恒等式基，但每个子直接不可约成员最多只有四个元素？

Hexagon：该研究构造了一个四元代数，其变体没有有限恒等式基，但所有子直接不可约成员的大小不超过四个元素，从而提供了对Park猜想的反例。这一结果解决了Ham和Jackson提出的问题：是否存在一个一阶句子能识别该变体中的有限成员。

> **边界：** 该结果依赖于AI辅助的数学推导，尽管明确标注了人类作者Mingchang Liu的贡献，但AI工具（如GPT-6.3、Gemini 4 Neon、Claude Opus 5.5）在文本生成和结构构建中发挥了显著作用，且未经过同行评审。研究未提供独立于AI的完整形式化验证。

*GPT-6.3 Astra, Gemini 4 Neon, Claude Opus 5.5*　来源：[Hexagon (2026-12-14)](https://hexagonmath.org/2612.01838v1) (官方)

#### 2026-12-14｜在射影线上，代数点如何接近有理目标？是否有明确的界限？

OpenAI：该研究在射影线上建立了代数点接近有理目标的绝对谱高度不等式。在满足平衡条件的情况下，定理2.1给出了一个与点的次数无关的误差界。定理3.3进一步消除了对非有理点的限制，提供了更广泛的适用性。证明基于频率区间上的乘积公式，为算术几何中的逼近问题提供了新的工具。

> **边界：** 该结果依赖于特定的平衡条件，且目前仅在有限多个有限位置上成立，尚未推广到所有位置或更一般的代数曲线。

*OpenAI*　来源：[OpenAI (2026-12-14)](https://github.com/openai/math/blob/main/preprints/Absolute-spectral-height-inequalities-on-the-projective-line-December-14-2026/README.md) (官方)

#### 2026-12-14｜是否可以从弧上的子集和上界推导出Dirichlet L函数的广义黎曼猜想和阿贝尔域的广义埃尔米特猜想？

Hexagon：该研究证明，通过在圆周上定义的子集和乘积的弧高度，结合L. Alpöge的上界，可以推导出广义黎曼猜想（GRH）对所有Dirichlet特征，以及广义埃尔米特猜想（ERH）对所有阿贝尔数域（基于Kronecker-Weber定理）。该结果在形式化证明中通过Lean 4验证，且与Alpöge原始档案中的陈述一致，使用了标准公理进行验证。

> **边界：** 该结果依赖于Alpöge原始工作的上界，且其有效性基于Kronecker-Weber定理的成立。尽管形式化证明在Lean中被验证，但尚未经过主流数学期刊的同行评审，其完整逻辑链仍需进一步人类审查。

*Alpöge's bound via subset-sum ceiling on arcs*　来源：[Hexagon (2026-12-14)](https://hexagonmath.org/2612.01290v1) (官方)

#### 2026-12-14｜Beal猜想是否成立？

OpenAI：OpenAI在2026年12月14日发布论文，证明了Beal猜想：对于正整数a、b、c和正整数m、n、k，若a^m + b^n = c^k且m、n、k均大于2，则a、b、c必有公因数。该证明独立于对‘幂等对’的枚举，并基于绝对谱高度不等式和频域测量乘积公式。论文包含Lean形式化验证，且对有限搜索进行了独立复现和校验。

> **边界：** 该证明依赖于高度不等式和频域测量公式，未在完全初等数论框架下从头验证；其形式化验证基于已有假设，尚未被完全独立验证。

*OpenAI research model*　来源：[OpenAI (2026-12-14)](https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/README.md) (官方)

#### 2026-12-14｜在所有非零代数整数张量和正尺度下，是否可以对所有有限位置的局部测量进行同时比较？

OpenAI：该研究在代数整数张量和正尺度的条件下，建立了对所有有限位置局部测量的同步比较，其核心是通过一个统一的adelic框架实现张量在所有有限位置的局部行为与无穷远坐标变换成本之间的关系。该结果为算术张量几何提供了基础性工具，且对所有非零张量均成立，具有普遍性。

> **边界：** 该结果未涉及无穷远位置的显式构造，且其有效性依赖于特定的adelic比较框架，尚未扩展到更一般的数域或更广泛的张量类。

*OpenAI*　来源：[OpenAI (2026-12-14)](https://github.com/openai/math/blob/main/preprints/Simultaneous-adelic-comparison-and-arithmetic-tensor-geometry-December-14-2026/README.md) (官方)

#### 2026-12-14｜是否存在三个连续正整数都是幂满数？

OpenAI：OpenAI 证明了不存在三个连续正整数都是幂满数（即每个数的质因数指数均 ≥ 2），并进一步指出，步长为二的等差数列也不存在此类情况。该结论基于对幂满数的结构分析，不依赖于有限搜索，提供了理论上的严格排除。

> **边界：** 该结论仅针对正整数范围内的连续三数，未涉及更广的等差数列或非连续情况。其证明基于对幂满数的整数性质分析，未涉及更高维或更复杂的数论结构。

*OpenAI*　来源：[OpenAI (2026-12-14)](https://github.com/openai/math/blob/main/preprints/The-Erdos-Mollin-Walsh-conjecture-and-gaps-in-powerful-progressions-December-14-2026/README.md) (官方)

#### 2026-12-15｜平面Pólya–Szegő屈曲猜想是否成立？

Hexagon：研究者证明了平面Pólya–Szegő屈曲猜想，通过建立第一类夹紧屈曲特征值与第一类Dirichlet特征值之间的精确比较关系，给出了一个严格的数学界限。该结果在Lean 4中形式化并注册于Palomar注册表（PALOMAR-2026-10-18-000008，版本1），并经过机器验证。研究中，作者在探索技术论证和撰写论文过程中使用了ChatGPT辅助，而Harmonic's Aristotle和OpenAI的Codex参与了Lean 4形式化工作，但最终形式化版本并非对原始证明的逐行复现。

> **边界：** 该证明依赖于作者的原始数学思路，AI工具仅用于辅助论证探索和形式化过程，未参与核心数学构造。形式化版本未完全复现原始证明的每一步，且未经过独立同行评审。

*ChatGPT, OpenAI Codex, Harmonic Aristotle*　来源：[Hexagon (2026-12-15)](https://hexagonmath.org/2612.02392v1) (官方)

#### 2026-12-15｜H(9,4) 和 H(9,7) 是否是有限群？

arXiv：该研究证明了两个特定的 Gilbert-Howie 群 H(9,4) 和 H(9,7) 是有限群，分别具有阶数 333 和 86184。H(9,7) 是阶为 37 的循环群，而 H(9,4) 同构于 Z₁₉ × PSL(2,8)。证明过程基于群论基本方法，关键步骤（包括导出关键关系式和计算阶数）通过在 Lean 4 中形式化验证，确保了逻辑的正确性。

> **边界：** 该结果仅针对特定参数的 Gilbert-Howie 群，未推广至一般情况。证明中使用了 AI 辅助的搜索与推导，但最终的数学正确性由作者负责，AI 仅提供关键步骤和计算支持，未替代人类数学推理。

*Claude Fable 5.2*　来源：[arXiv (2026-12-15)](https://arxiv.org/abs/2612.24883v1) (论文)

#### 2026-12-16｜闭合扭曲曲线在曲线缩短流下是否会在奇点前形成拐点？

arXiv：论文证明，任何在三维欧氏空间中处处具有正曲率和正扭率的闭合扭曲曲线，在曲线缩短流演化过程中，必定在奇点时间之前出现曲率变为零的拐点。该结论基于曲率-扭率熵的分析，并通过复化弧长下的复曲率进行研究，其数学论证已在Lean 4中形式化验证。

> **边界：** 该结果依赖于曲率-扭率熵的构造，且仅适用于闭合扭曲曲线，未涵盖非光滑或非闭合情形。形式化验证基于标准曲线缩短流性质，未验证所有边界情况或初始条件的鲁棒性。

*Claude Opus 5.5 (Anthropic)*　来源：[arXiv (2026-12-16)](https://arxiv.org/abs/2612.26293v1) (论文)

#### 2026-12-16｜在六维辛旗中，伽马猜想II是否对所有63种非空类型成立？

Hexagon：该研究通过计算机辅助证明，确认了在六维辛旗的所有63种非空类型中，伽马猜想II成立。证明基于对相对格拉姆流形的渐近滤子的比较，包括具有重复欧拉值的纤维，并通过整数证书将结果类与全例外集合的突变关联起来。该结果是通过AI生成的论证、草稿和自动检查完成的，且与之前关于四维和五维辛旗的成果结合，构成了至多六维辛旗的完整证明。

> **边界：** 该证明依赖于AI生成的论证流程，尽管经过了作者的指导和关键审查，但核心数学构造的原创性与逻辑完整性尚未经过同行评审。AI在推导和验证过程中的作用未被完全透明化，且未提供独立于假设的从头验证。

*OpenAI*　来源：[Hexagon (2026-12-16)](https://hexagonmath.org/2612.02777v1) (官方)

#### 2026-12-16｜在包含8次单位根的数域中，四次特征函数的素数系数平方是否等于归一化四次高斯和的两倍？

Hexagon：在包含8次单位根的数域F中，对于一类由常数项条件指定的四次θ函数，在所有同余于1模适当理想的所有素生成元处，证明了Patterson关于素数系数平方的猜想：\tau(p)^2等于归一化四次高斯和的两倍。该结果在F=\mathbb{Q}(\zeta_8)且采用迹特征时，进一步推广至Eckhardt和Patterson的精炼猜想，其公式甚至适用于素因子在指定射影类外的索引。

> **边界：** 该结果仅在特定类的四次θ函数和特定模理想下成立，且依赖于对Eisenstein级数残差在四次覆盖SO₇到分裂SO₄的下降过程的分析，未覆盖所有数域或所有素数情况。

*Anthropic Claude Fable 5.2, OpenAI Astra 6.2*　来源：[Hexagon (2026-12-16)](https://hexagonmath.org/2612.03053v1) (官方)

#### 2026-12-16｜在截断Vojta猜想下，最多四个不同正索引阶乘的带符号和在强大绝对值下是否有限？

Hexagon：在截断Vojta猜想的维度三条件下，研究了带符号的、由最多四个不同正索引阶乘构成的和在强大绝对值下的有限性。该结果通过处理例外曲面的对数高斯映射和牛顿多边形，证明了此类和的有限性。

> **边界：** 该结果依赖于截断Vojta猜想在维度三下的假设，且仅适用于带符号的阶乘和，不涉及更一般或更复杂的结构。此外，该结论未扩展到更高维度或更广泛的阶乘组合。

*OpenAI Codex and ChatGPT*　来源：[Hexagon (2026-12-16)](https://hexagonmath.org/2612.02765v1) (官方)

#### 2026-12-16｜单删除标签在周期性校验和下的最小值是多少？

Hexagon：在所有满足GTIN-13校验方程的十进制字符串中，构造了一个无需修改标识符的标签，其值域为20。通过计算机辅助证明，确定了最小值为20，并且在偶数位上恰好存在16个最优分区。该结果适用于任意相邻差值模5和最后余数模5的函数组合，且输出群可为任意有限阿贝尔群。

> **边界：** 该结果基于特定的周期性权重和函数构造，且最小值20是针对GTIN-13校验规则下的特定约束条件得出的，不适用于更一般的删除纠正问题或非周期性权重设置。

*OpenAI Codex 6.3 Astra Persistent*　来源：[Hexagon (2026-12-16)](https://hexagonmath.org/2612.02969v1) (官方)

#### 2026-12-16｜在Robbins期望秩问题中，二阶有限样本校正项是否可精确表达？

Hexagon：通过比较同时观察与逐次观察的实验，研究得出有限样本校正项的展开式为 $n(v - v_n) = 2\kappa \log n + D + o(1)$，其中 $D$ 是一个常数，通过绝对收敛积分和级数表示。该结果提供了对Robbins问题中次优期望秩的更精细的渐近分析，明确界定了二阶校正项的存在与形式。

> **边界：** 该研究未计算常数 $D$ 的具体数值，也未求得极限值 $v$ 的精确表达式，因此未完成对问题的完全解决。所有推导依赖于AI辅助的数学推理，且未经过外部同行评审或形式化验证。

*OpenAI Codex*　来源：[Hexagon (2026-12-16)](https://hexagonmath.org/2612.02733v1) (官方)

#### 2026-12-17｜AI是否完成了对易量子群分类的完整证明？

Hexagon：AI系统（ChatGPT）在数学家Teo Banica的指导下，完成了对易量子群分类问题的简化且完整的证明，该证明以更紧凑的架构呈现，专为大语言模型数学家设计。尽管原始分类工作历时20年、涉及22篇论文和11名数学家，但AI提供了新的、可读性强的证明路径，其中523页内容直接用于分类本身。

> **边界：** 该证明是AI生成的，其数学正确性依赖于数学家Teo Banica的监督和验证，且未经过独立同行评审。AI的角色被明确声明为‘主要由AI生成’，其贡献限于文本撰写和结构简化，而非独立的数学发现或证明构造。

*ChatGPT*　来源：[Hexagon (2026-12-17)](https://hexagonmath.org/2612.03213v1) (官方)

#### 2026-12-17｜在非分式环上，有限除幂系数环的精确系数理想是否能确定标量消去子和长度？

Hexagon：该研究证明了在非分式环上，有限除幂系数环的精确系数理想可以确定标量消去子，并且在非分式离散赋值环上，可以确定其长度。这一结果为晶体结构和变形理论提供了新的工具。

> **边界：** 该结果仅在非分式离散赋值环上成立，且依赖于特定的代数几何假设，尚未推广到更一般的环或特征情况。

*GPT-6 Astra (OpenAI)*　来源：[Hexagon (2026-12-17)](https://hexagonmath.org/2612.02921v1) (官方)

#### 2026-12-17｜Erdős和Gyárfás平衡着色猜想是否成立？

Hexagon：已证明：对于任意 $ r \geq 3 $，在 $ K_{r^2+1} $ 的边着色中，总存在 $ r+1 $ 个顶点，其上某种颜色缺失。该结果完全解决了Erdős和Gyárfás提出的平衡着色猜想。证明方法结合了半定优化、不动点论证以及计算机辅助的有限不等式，其中关键步骤由OpenAI Codex生成并验证，但未被人类理解或验证。

> **边界：** 该证明未经过人类理解或独立验证，且关键步骤由AI生成，存在潜在的逻辑漏洞风险；尽管数学结构正确，但缺乏人类对核心论证的洞察，因此其可靠性依赖于AI系统的内部一致性。

*OpenAI Codex*　来源：[Hexagon (2026-12-17)](https://hexagonmath.org/2612.03219v1) (官方)

#### 2026-12-17｜3D Ising模型中热临界指数是否存在？

Hexagon：在立方晶格上的最近邻Ising铁磁体中，当温度从上方趋近临界点时，已严格证明了相关长度和易感性指数的存在。该证明直接从晶格相关性出发，不依赖于唯一相关偶数标量、数值对称性数据或临界标度假设，为临界行为提供了严格的数学基础。

> **边界：** 该结果仅针对立方晶格上的最近邻Ising模型，且基于特定的临界标度极限推导，未涵盖更广泛的模型或维度。

*Hexagon*　来源：[Hexagon (2026-12-17)](https://hexagonmath.org/2612.03280v1) (官方)

#### 2026-12-18｜是否存在一个定义在七次单位根实立方子域上的平面方程，其正规化为亏格为14的Hurwitz曲线？

Hexagon：该研究给出了一个度数为12的平面方程，其定义域为七次单位根的实立方子域，其正规化为亏格14的Hurwitz曲线。通过精确计算验证了曲线的亏格为14，并确认存在1092个几何自同构。该方程被识别为Hendriks的R14.1，通过在七阶自同构的固定点处计算旋转来确认。所有系数均为整数，绝对值不超过318，且方程包含78个非零项。

> **边界：** 该结果依赖于生成式AI在搜索初始方程和验证过程中的辅助作用，尽管作者明确指出其主导了整个过程，但AI在具体数学推导中的作用边界未被严格界定，且未经过同行评审。

*OpenAI Codex*　来源：[Hexagon (2026-12-18)](https://hexagonmath.org/2612.03891v1) (官方)

#### 2026-12-18｜是否存在一个关于A4伽罗瓦群的整系数四次多项式计数的渐近下界？

Hexagon：该研究证明了对于A₄伽罗瓦群，存在渐近下界 $H \log^5 H \ll N_{A_4}(H)$，并给出了上界 $N_{A_4}(H) \ll_\epsilon H^{1+\epsilon}$。这一结果基于截断的Vojta高度不等式，其AI生成的证明由Alpöge和OpenAI完成，而本文中的新结果由ChatGPT 6.3 Astra和6.2 Astra在人类指导下的协作完成，并由Claude Opus 5.5审查。该结果是针对整系数四次多项式中具有指定伽罗瓦群的计数问题的突破性进展，特别关注A₄群的渐近行为。

> **边界：** 该结果依赖于截断Vojta猜想的成立，且上界证明使用了AI生成的证明，其数学严谨性尚未经过独立同行评审。尽管内容结构合理，但核心论证的正确性仍需进一步验证。

*ChatGPT 6.3 Astra and ChatGPT 6.2 Astra*　来源：[Hexagon (2026-12-18)](https://hexagonmath.org/2612.03965v1) (官方)

#### 2026-12-18｜边界谱是否具有加法循环性？

arXiv：在复Banach格上的正半群生成算子A的谱非空时，其边界谱是加法循环的。该结果解决了Greiner提出的关于在解析增长条件下谱循环性的猜想，且适用于所有具有非空谱的解析正关系。证明基于Dobrick对单个正有界算子的论证，通过构造解析算子的平移平均并应用谱最大原理完成。

> **边界：** 该结果仅在复Banach格上的正半群设定下成立，且依赖于谱的非空性。证明由GPT-6 Astra提出，虽经人类消化，但未经过同行评审，其逻辑严谨性需进一步验证。

*GPT-6 Astra*　来源：[arXiv (2026-12-18)](https://arxiv.org/abs/2612.31100v1) (论文)

#### 2026-12-18｜实变Hardy空间H¹(R²)是否可以表示为两个Sobolev映射的Jacobian之和？

Hexagon：AI生成了关于实变Hardy空间$\mathcal{H}^1(\mathbb{R}^2)$可表示为两个Sobolev映射Jacobian之和的证明。该结果由ChatGPT 6.3 Astra在人类作者提示下生成，人类作者理解了整体策略，但尚未验证所有技术细节。

> **边界：** 该证明仍处于初步阶段，未经过完整技术验证，其正确性尚未被最终确认。

*AI-generated proof of a mathematical result*　来源：[Hexagon (2026-12-18)](https://hexagonmath.org/2612.03643v1) (官方)

#### 2026-12-18｜在二元形式中，是否存在非单生成的数域？

Hexagon：对于每个 $n \geq 3$，存在正比例的整数二元 $n$-次形式，其高度按顺序排列时定义了非单生成的极大环，尽管它们的索引形式在实数域和每个素数 $p$ 上的 $\mathbb{Z}_p$ 上表示相同的符号（$1$ 或 $-1$），且这些环在局部上无单生成障碍。

> **边界：** 该结果仅适用于特定的二元形式和高度排序，且依赖于形式在实数和所有素数 $p$ 上的符号一致，不保证所有数域都具有此性质。

*AxiomProver*　来源：[Hexagon (2026-12-18)](https://hexagonmath.org/2612.03999v1) (官方)

#### 2026-12-18｜是否存在一个关于四维二次扩张中全块MSRD猜想的上界？

Hexagon：在有限域F = F_q及其二次扩张K/F中，对于满足对每个K-超平面H，∑_{i=1}^t dim_F(U_i ∩ H) ≤ 3的t个二维F子空间U_1, ..., U_t，证明了t ≤ q - 1。该上界在q ≥ 5时是紧的，且当q ∈ {2, 3, 4}时，不存在t ≥ 4的全块系统。

> **边界：** 该结果依赖于在特定域和子空间条件下的完整形式化验证，未推广到所有可能的域扩张或子空间配置。

*Hexagon*　来源：[Hexagon (2026-12-18)](https://hexagonmath.org/2612.03918v1) (官方)

#### 2026-12-18｜在四维空间中，关于二次扩张上的全块MSRD猜想的上界是多少？

Hexagon：对于任意有限域F = F_q，其二次扩张K/F，以及满足对每个K-超平面H，有∑_{i=1}^t dim_F(U_i ∩ H) ≤ 3的t个二维F-子空间U_1,…,U_t ≤ K^4，证明了在奇数和偶数特征下，t ≤ q - 1。该结果在q ≥ 5时是紧的，而在q ∈ {2,3,4}时，不存在t ≥ 4的全块系统。

> **边界：** 该结果基于对几何定理的完整形式化验证，依赖于特定的数学结构和特征条件，且仅在特定参数下成立，未涵盖所有可能的域或子空间配置。

*Hermes Agent (hermes-proof-finder)*　来源：[Hexagon (2026-12-18)](https://hexagonmath.org/2612.03757v1) (官方)

#### 2026-12-18｜诺维科夫猜想是否对所有离散群成立？

Hexagon：该研究证明了诺维科夫猜想——即对每个离散群，高阶签名在同伦下是不变的。这一结果通过将赫米特形式转移到传播较小的矩阵中，结合对群代数中相同词在两条路径上反向作用的分析，建立了对有限子群的组装与复巴拿赫代数 ℓ¹G 的有理投影 L-理论之间的联系。在无挠情况下，该结果进一步给出了 BG 的双周期有理同调。该证明依赖于多项式同余关系，确保终端路径仅依赖于词和区间长度，从而实现两个算子的同步离散化。

> **边界：** 该论文明确声明其文本主要由AI生成，且未经过同行评审。尽管内容在数学上具有结构性和逻辑连贯性，但其核心论证的正确性尚未经过独立验证或正式学术审查，因此不能被视为已证实的数学定理。

*Hexagon*　来源：[Hexagon (2026-12-18)](https://hexagonmath.org/2612.04025v1) (官方)

#### 2026-12-18｜在两方分布式点函数中，输出共享的位数能否被缩短？

Hexagon：该研究证明，对于域大小为N的分布式点函数，当每方仅发送少量比特且解码器可以是非线性时，输出共享可以达到O(log log N)位，而密钥长度为O(log N)。研究提出了一种方案，其中每个输出共享最多r位，密钥长度为O(w + (w/r) log₂(2w))，其中w = ⌈log₂(N+1)⌉。该方案在精确正确性下，保证单个密钥能完全隐藏点及其载荷位。此外，当任一方仅发送一位时，密钥长度至少需要N位，即使输出长度不受限。

> **边界：** 该结果基于特定构造，其有效性依赖于输出共享的长度和密钥长度之间的平衡，且在单方发送一位时的下界是严格证明的，但未涵盖所有非线性解码器的极端情况。此外，该方案的构造依赖于模运算得分的分离性，其实际应用需进一步验证。

*OpenAI Codex (GPT-6)*　来源：[Hexagon (2026-12-18)](https://hexagonmath.org/2612.03749v1) (官方)

#### 2026-12-19｜是否存在一个左、右诺ether环，其雅各布森根的幂的交集非零？

Hexagon：该研究构造了一个左、右诺ether的复代数，其雅各布森根的幂的交集非零，从而推翻了Jacobson猜想。该构造和证明由Claude Fable 5.2在使用ChatGPT-6 Astra辅助生成的研究笔记中发现，并已用Lean形式化验证。

> **边界：** 该结果依赖于AI辅助的发现过程，且未经过同行评审；尽管已用Lean形式化，但形式化验证的完整性与逻辑严谨性需进一步审查。

*Claude Fable 5.2*　来源：[Hexagon (2026-12-19)](https://hexagonmath.org/2612.04303v1) (官方)

#### 2026-12-19｜二元域上斯特拉森直接和猜想的反例是否存在？

Hexagon：该研究通过构建两个秩为2,960,893的二元域上的三阶张量，其直接和的秩最多为5,921,784，从而否定了斯特拉森在二元域上关于三阶张量秩的直接和猜想。该构造基于Shitov（2019）的框架，并在Lean 4中形式化验证，证明了该反例的有效性。

> **边界：** 该反例仅针对三阶张量在二元域上的直接和猜想，未涉及其他域或更高阶张量。AI在构造和证明中发挥了主导作用，但其数学严谨性依赖于形式化验证，且未经过同行评审。

*Codex agents*　来源：[Hexagon (2026-12-19)](https://hexagonmath.org/2612.04423v1) (官方)

#### 2026-12-19｜是否存在某个奇数不作为A114137序列中的项？

Hexagon：该研究构造了一个137位的奇整数，证明其从未作为2^n与大于2^n的最小奇半质数之差出现，从而否定了‘所有正奇数都出现在A114137序列中’的猜想。证明基于44个不同的奇素数和模1260的指数类双重覆盖，且通过Lean形式化验证了结果。

> **边界：** 该结果依赖于特定的覆盖构造和对素因子分布的严格分析，且AI在搜索覆盖证书、推导论证、表述和形式化验证中提供了辅助，但最终数学证明和构造由人类作者（Riley Sturgill）完成，未经过独立同行评审。

*Hexagon*　来源：[Hexagon (2026-12-19)](https://hexagonmath.org/2612.04148v1) (官方)

#### 2026-12-19｜在素数域上的线性形式索引的分裂和选择是否具有精确公式？

Hexagon：该研究在素数域上的线性形式索引的分裂和选择中，得到了一个精确的公式。这一结果基于对有限证明图中对称规则和前提出现的分析，通过构造等变证明的顶点计数、观察者状态和对偶观察者状态之间的对应关系，推导出在特定条件下，所有割线处的三个量保持一致，并给出了当依赖区间跨越割线时，最小值为素数的d次幂的定量界限。

> **边界：** 该公式仅在特定线性形式和素数域条件下成立，且依赖于对证明图对称性的严格构造，未在一般逻辑系统中推广。

*OpenAI Codex*　来源：[Hexagon (2026-12-19)](https://hexagonmath.org/2612.04209v1) (官方)

#### 2026-12-19｜阿贝尔簇在数域上的塔特-沙法列维奇群是否有限？

OpenAI：OpenAI 证明了对于任意数域上的阿贝尔簇，其塔特-沙法列维奇群是有限的。该结果基于有限下降法对有限阶类的处理，并结合了对称幂论文和狄德金ζ函数广义黎曼假设中的算术晶格估计。这一结论为 Birch 和 Swinnerton-Dyer 猜想中的秩猜想提供了关键支撑。

> **边界：** 该结果仅针对阿贝尔簇在数域上的情况，未涉及一般代数簇或非阿贝尔情形；其证明依赖于对称幂和广义黎曼假设的假设，尚未在所有数域上被完全验证，且未经过主流数学期刊的同行评审。

*OpenAI*　来源：[OpenAI (2026-12-19)](https://github.com/openai/math/blob/main/preprints/Finiteness-of-Tate-Shafarevich-groups-of-abelian-varieties-over-number-fields-December-19-2026/README.md) (官方)

#### 2026-12-19｜椭圆曲线上的 Birch 和 Swinnerton-Dyer 猜想是否成立？

OpenAI：OpenAI 在 2026 年 12 月 19 日发表的论文中证明了：对于每一个定义在有理数域 ℚ 上的椭圆曲线 E，其整数点群的秩等于 L-函数 L(E,s) 在 s=1 处的零点阶数。这是对 Birch 和 Swinnerton-Dyer 猜想中秩部分的首次完整证明，但未确定 L-函数在 s=1 处的首项系数。

> **边界：** 该结果仅证明了秩的相等关系，未确定 L-函数在 s=1 处的首项系数，因此未完全解决 Birch 和 Swinnerton-Dyer 猜想的全部内容。

*OpenAI*　来源：[OpenAI (2026-12-19)](https://github.com/openai/math/blob/main/preprints/On-the-Birch-and-Swinnerton-Dyer-Conjecture-for-elliptic-curves-over-Q-December-19-2026/README.md) (官方)

#### 2026-12-19｜椭圆曲线及其对称幂的黎曼猜想是否成立？

OpenAI：OpenAI 于2026年12月19日证明：对于每一个定义在有理数域ℚ上的椭圆曲线E，以及每一个整数m≥1，其对称幂Sym^m E的完整L-函数的所有非平凡零点的实部均为(m+1)/2，这等价于黎曼猜想在该类函数上的成立。该结果为椭圆曲线对称幂的L-函数提供了严格的零点位置界。

> **边界：** 该结果仅针对对称幂的L-函数，不涉及原始黎曼ζ函数或更一般的L-函数，且未说明是否可推广至更高维或更一般的情形。证明依赖于对Frobenius迹的局部交集估计与全局高度不等式之间的比较，其形式化验证路径未公开，需进一步独立审查。

*OpenAI research model*　来源：[OpenAI (2026-12-19)](https://github.com/openai/math/blob/main/preprints/The-Riemann-hypothesis-for-elliptic-curves-over-Q-and-their-symmetric-powers-December-19-2026/README.md) (官方)

#### 2026-12-19｜在正特征域上，关于除子的塔特猜想是否成立？

OpenAI：OpenAI 在 2026 年 12 月 19 日发表的论文中证明了：对于任意维数的光滑完备代数簇，其定义在有限生成域上的正特征域上，塔特猜想对除子成立。该结果在有限域上对除特征外的所有素数成立，且在全局函数域上推导出阿贝尔簇的塔特-沙法列维奇群的有限性以及完整的比尔兹-斯温纳顿-戴尔公式。

> **边界：** 该结果仅适用于有限生成域上的光滑完备代数簇，未推广到一般代数簇或非阿贝尔情形。证明依赖于算术张量几何方法，且在有限域上对除特征外的素数成立，未涵盖所有素数或所有特征情况。

*OpenAI*　来源：[OpenAI (2026-12-19)](https://github.com/openai/math/blob/main/preprints/The-Tate-conjecture-for-divisors-in-positive-characteristic-December-19-2026/README.md) (官方)

#### 2026-12-20｜是否存在在固定辅助自相关条件下仍为异常的直径？

Hexagon：在有限维空间中，即使主数组和所有个体辅助自相关被固定，仍可能存在一个单一的异常直径。这一结果表明，尽管整体结构受约束，但某些直径仍可偏离预期行为，从而挑战了‘所有直径均等’的假设。

> **边界：** 该结论基于对特定翻译不变微分基的分析，未涉及更广泛的几何或拓扑结构，且未证明所有维度中均存在此类异常直径，仅在有限维中成立。

*Hexagon*　来源：[Hexagon (2026-12-20)](https://hexagonmath.org/2612.04989v1) (官方)

#### 2026-12-20｜八个相等异常伯努利权重的均值超越不等式是否具有完整的端到端 Lean 证明？

Hexagon：该研究提出了一种针对八种相等异常伯努利权重的均值超越不等式的候选证明，并将其形式化为 Lean 系统中的有限前提。通过多个批次的运行（如 Batch 007）和特定乘法性的精确特化（如在10个乘法性下保留7000个端点），系统验证了关键中间步骤。最终运行结合了 n=2,3,16,64 的情形，并将历史 n=64 的证明应用于条件化归约中的声明，构成一个可验证的路径。然而，最终验证（Gate C）和原始权重证明的联合审计（Gate D）仍处于待定状态。

> **边界：** 该证明尚未完成最终验证，关键步骤（如 Gate C 和 Gate D）仍需人工审计与确认，因此不能视为完全独立验证的、完整的端到端证明。

*Lean*　来源：[Hexagon (2026-12-20)](https://hexagonmath.org/2612.04916v1) (官方)

#### 2026-12-21｜隧穿寿命交叉时间的渐近行为是什么？

arXiv：在固定形状和宽度下，当势垒高度上升时，隧穿寿命的交叉时间在渐近极限下趋近于势垒作用量的十倍。该结果通过AI辅助证明在Lean 4中形式化验证，表明交叉时间与势垒作用量呈线性关系，且系数为10，具有普遍性。

> **边界：** 该结果仅针对平坦半线势阱中的基态隧穿，且在势垒高度上升、形状和宽度固定的情况下成立。未涵盖非平势阱或动态边界条件下的行为，且依赖于Lean 4中的形式化验证，其数学严谨性需进一步独立验证。

*Lean 4*　来源：[arXiv (2026-12-21)](https://arxiv.org/abs/2612.35487v1) (论文)

#### 2026-12-22｜五夜还是八夜？预测移动点的有限自适应差距是否成立？

Hexagon：在设定1%假警报率和80%检测力的前提下，预测移动点的最小自适应样本量为5夜，而若所有选择预先确定，则需要8夜，即使使用随机化策略。该结果在源信号任意增强但噪声固定的情况下仍保持最小性，表明自适应策略在有限样本下具有显著优势。

> **边界：** 该结果基于合成图像定律的实验，未涉及真实天文观测或实际物理系统，且未经过独立人类验证或同行评审，其数学严谨性依赖于AI生成的构造与证明，需进一步验证。

*GPT-6.3 Astra*　来源：[Hexagon (2026-12-22)](https://hexagonmath.org/2612.06041v1) (官方)

#### 2026-12-22｜当字母表大小恰好有两个不同质因数时，是否存在完美的两错误纠正码？

Hexagon：该研究证明，当字母表大小的质因数恰好有两个时，不存在任何具有至少两个中心的完美两错误纠正码，无论指数如何或码长如何。这一结论基于哈明特征空间投影的分析，指出位于两个洛伊德根之间的所有质数必须整除字母表大小，从而排除了所有两质因数情形，包括质因数在2和3之间重叠的情况。

> **边界：** 该结论仅适用于字母表大小的质因数恰好为两个的情况，且不涉及质因数为三个或更多的情形。对于质因数为三个或更多的情况，研究提供了等价的素数幂形式的算术条件，但未证明其不存在性。此外，该结果依赖于对洛伊德根之间质数的整除性约束，其数学有效性在特定条件下成立，但未覆盖所有可能的组合。

*AutoResearch 2.0*　来源：[Hexagon (2026-12-22)](https://hexagonmath.org/2612.06069v1) (官方)

#### 2026-12-22｜拉回映射的单射性是否蕴含abc猜想？

Hexagon：该研究指出，通过构造具有特定几何性质的方案（schemes）和点∞，拉回映射在微分形式上的单射性被证明与abc猜想等价。具体而言，若从方案X到其谱的点∞的包含诱导出H⁰(X, Ω¹ₓ/k)到κ(∞)/k的微分形式空间的单射，则可推出abc猜想成立。此结论被归因于OpenAI关于Vojta猜想的论文中Corollary 9.2的推论，表明其为一个深刻且可能成立的数学关联。

> **边界：** 该结论依赖于OpenAI对Vojta猜想的证明中Corollary 9.2的正确性，而该证明尚未被主流数学界广泛接受或验证。此外，从几何单射性直接推出abc猜想仍缺乏独立的、完整的证明路径，其有效性仍处于推测阶段，未经过同行评审或形式化验证。

*GPT-6.3*　来源：[Hexagon (2026-12-22)](https://hexagonmath.org/2612.06168v1) (官方)

#### 2026-12-22｜汤普森群F是否自动？

arXiv：通过AI辅助证明，汤普森群F不具有异步自动性，因此不是自动群。该结果基于构造了正常形式语言中存在端点相邻但Hausdorff距离可任意大的路径对，并在Lean中形式化验证了所有关键步骤，包括路径族的无限逃逸行为与二进有理数轨迹的有界性矛盾，从而得出矛盾结论。

> **边界：** 该结果依赖于AI辅助的构造与形式化验证，尽管在Lean中实现了完整验证，但尚未经过主流数学期刊的同行评审，其逻辑严谨性仍需进一步独立验证。

*Lean*　来源：[arXiv (2026-12-22)](https://arxiv.org/abs/2612.37669v1) (论文)

#### 2026-12-23｜是否存在无穷多个三角剖分，使得 $C^1$ 三次样条空间的维数超过 Schumaker 的下界？

arXiv：研究发现，存在多个三角剖分（如 $\triangle_{LS}$、$\triangle_{LS2}$ 和参数化族 $\triangle_{LS2}$）使得 $C^1$ 三次样条空间的维数超过 Schumaker 的下界，且存在构造性方法可对任意多边形域 $\Pi_n$ 构造此类反例。部分例子中维数超出下界达 1 或 2，且这些反例通过 Claude Opus 5.5 生成并经 Lean 4 形式化验证，确保正确性。

> **边界：** 该结果依赖于特定三角剖分的构造，且仅说明存在性，未证明所有情形下维数均超过下界；所有反例均经形式化验证，但未覆盖所有可能的三角剖分。

*Claude Opus 5.5*　来源：[arXiv (2026-12-23)](https://arxiv.org/abs/2612.40071v1) (论文)

#### 2026-12-23｜大多数单调超椭圆曲线是否绝对无有理点？

Hexagon：证明当亏格 $g \to \infty$ 时，按高度排序的、定义为 $y^2 = f(x)$ 的单调超椭圆曲线（在 $\mathbb{Q}$ 上，$f$ 为单调多项式）中，比例趋于 1 的曲线在除无穷远点外，没有度数不超过 $g - O(\log g)$ 的代数点，这些点也不在 $\mathbb{P}^1$ 上半度点的投影处。

> **边界：** 该结果依赖于对代数点分布的渐近分析，且仅适用于高度排序的曲线集合，未涵盖所有特征或低亏格情形；其证明基于人类与 AxiomProver 的协作，具体 AI 贡献的边界未明确界定。

*AxiomProver*　来源：[Hexagon (2026-12-23)](https://hexagonmath.org/2612.06332v1) (官方)

#### 2026-12-23｜Claude 是否能够生成费马大定理的正式证明？

Anthropic：Anthropic 宣布 Claude 在2026年9月成功形式化了费马大定理的证明。随后，Levent Alpöge 在 Anthropic 工作期间提供了黎曼猜想的 Lean 证明。这两项成果表明，当前的大型语言模型能够生成复杂数学定理的正式证明，但这些证明依赖于严格的逻辑验证，且定理本身在表述上属于基础数学范畴，无法代表定义层面的深层挑战。

> **边界：** 这些定理的证明基于相对基础的数学语言，无法反映形式化数学中定义正确性这一核心难题。此外，AI生成的证明仍可能包含逻辑错误或引用偏差，需通过形式化系统（如Lean）严格验证。

*Claude*　来源：[Anthropic (2026-12-23)](https://www.anthropic.com/research/tools-for-a-golden-library) (官方)

#### 2026-12-24｜AI能否在不依赖外部库的情况下，通过形式化证明构造欧拉定理、费马小定理和威尔逊定理？

Hexagon：该研究在Lean 4中实现了对欧拉定理（a^φ(n) ≡ 1 (mod n)）、费马小定理（在简化和普遍形式下）以及威尔逊定理（(p−1)! + 1 ≡ 0 (mod p)）的完全形式化证明。所有证明均基于基础数论构造，通过将模p下{2,…,p−2}中的元素与它们的模逆元配对来完成，且所有80个定理和25个关键声明在Lean 4.37.1中无警告、无‘sorry’，仅使用标准公理，机器验证通过。

> **边界：** 该结果是形式化证明，而非新数学发现；其核心依赖于已知数论结构，且AI生成内容被明确标注为‘expository and formalization manuscript’，未经过同行评审，其数学正确性依赖于Lean系统的机器验证，而非独立数学验证。

*Lean 4*　来源：[Hexagon (2026-12-24)](https://hexagonmath.org/2612.07218v1) (官方)

#### 2026-12-24｜有限布尔代数的原子分解与石表示定理是否成立？

Hexagon：该研究在Lean 4中形式化证明了有限布尔代数的原子分解性质，即每个非零元素下方存在原子，并且所有有限超滤子都是主超滤子。进一步，它建立了有限布尔代数到其原子幂集代数的石表示同构，且给出了精确的基数定理：有限布尔代数的元素个数等于其原子个数的2的幂次，即 |B| = 2^|Atoms B|。所有26个声明在Lean 4.37.1中无警告、无错误（sorry），仅使用标准公理，且机器验证通过。

> **边界：** 该结果仅针对有限布尔代数，且依赖于形式化系统中的特定公理设定，未扩展至无限情形或非经典逻辑框架。AI生成了形式化文本和证明，但核心数学结构是基于经典布尔代数理论，其正确性由机器验证支持，而非独立人类验证。

*Lean 4*　来源：[Hexagon (2026-12-24)](https://hexagonmath.org/2612.07212v1) (官方)

#### 2026-12-24｜在特征至少为3的量子特征下，对齐型KLR代数的不可约模是否没有自扩张？

arXiv：该研究证明，当 e ≥ 3 且主导权重 Λ 是若干基本权重之和时，与齐次型KLR代数相关的不可约模在任意域上均无自扩张。这一结果基于对Boehmler和Marczinzik近期AI辅助证明的重新解释，结合泡生成函数在Kac-Moody 2-范畴中的表达，并通过Brundan-Kleshchev同构将结果推广至对称群在奇特征下的Kleshchev-Martin猜想及其在Iwahori-Hecke代数中的类比。

> **边界：** 该结果仅在 e ≥ 3 且权重为不同基本权重之和的条件下成立，不适用于一般权重或更小的 e 值。虽然AI在辅助证明中被提及，但核心数学论证是基于代数结构和范畴论的严格推导，且已通过形式化验证（Lean 4）支持，但尚未经过同行评审。

*mathematical proof*　来源：[arXiv (2026-12-24)](https://arxiv.org/abs/2612.41395v1) (论文)

#### 2026-12-24｜Vojta猜想在何时被证明？

Hexagon：在2026年12月，Vojta猜想被证明，其证明发表于OpenAI的官方手稿中，并通过Lean形式化验证。该结果支持了abc…d猜想的多个版本，包括对多项式零点的控制和有限解的判别，且在特定条件下提供了新的指数界限。

> **边界：** 该证明依赖于Vojta原始猜想的框架，且其有效性在特定代数几何设定下成立，未在所有情形下被独立验证或扩展。

*OpenAI*　来源：[Hexagon (2026-12-24)](https://hexagonmath.org/2612.06917v1) (官方)

#### 2026-12-25｜是否存在一个在刚体运动下对Cook猜想构成反例的 tame unknot？

Hexagon：该研究构造了一个具有正三维勒贝格测度的 tame unknot，其任意有限个互不相交的等距副本在链接同伦意义下均同伦于一个无链接。特别地，三个全等的副本无法构成博罗梅环（Borromean rings），从而直接反驳了Cook猜想在刚体运动下的成立。该结果在形式化证明中使用了由三个椭圆构成的博罗梅环显式模型，并通过Lean系统进行了验证并注册至Palomar。

> **边界：** 该反例仅在刚体运动（包括反射）下成立，且依赖于特定的拓扑构造，未证明其在更一般几何或代数条件下的普遍性。

*OpenAI ChatGPT 6.1 Sol; OpenAI ChatGPT 6 Astra*　来源：[Hexagon (2026-12-25)](https://hexagonmath.org/2612.07652v1) (官方)

#### 2026-12-25｜在有限Galois扩张中是否存在非负光滑替代函数？

OpenAI：该研究在有限Galois扩张的实光滑函数上构造了一个非负光滑替代函数，其支持集位于 $I \times G$ 内。该函数在零点处的傅里叶矩阵与对应表示的函数在乘性阶数 $m$ 处一致至 $m-1$ 阶，且可指定指数衰减率。这一结果为Artin L-函数的正插值提供了构造性工具，是Artin正则性与L-函数解析性质的重要进展。

> **边界：** 该结果仅在有限Galois扩张的实光滑函数框架下成立，未涉及无限处或非Galois情形。其构造依赖于特定的插值理论，且未证明在所有Galois群或所有特征下均成立。

*OpenAI*　来源：[OpenAI (2026-12-25)](https://github.com/openai/math/blob/main/preprints/Artin-holomorphy-and-positive-interpolation-December-25-2026/README.md) (官方)

#### 2026-12-25｜在数域上的阿贝尔簇的等变 Birch 和 Swinnerton-Dyer 猜想是否成立？

OpenAI：OpenAI 在 2026 年 12 月 25 日的论文中证明，对于一个数域上的阿贝尔簇和一个有限的伽罗瓦扩张，每个不可约 Artin 变换在 s=1 处的阶等于其在复化 Mordell–Weil 群中的表示重数。该结果为等变 Birch 和 Swinnerton-Dyer 猜想提供了关键的结构性支持，但未完全解决所有部分，特别是关于相位和积分等变 Tamagawa 数猜想的通用公式仍开放。

> **边界：** 该结果仅在特定条件下成立，未涵盖所有伽罗瓦表示或所有阿贝尔簇，且关于相位和等变 Tamagawa 数的通用公式尚未解决。

*OpenAI*　来源：[OpenAI (2026-12-25)](https://github.com/openai/math/blob/main/preprints/Artin-twists-and-the-equivariant-Birch-and-Swinnerton-Dyer-conjecture-December-25-2026/README.md) (官方)

#### 2026-12-25｜是否每个共器（coherator）的模型都是严格测试范畴？

Hexagon：该研究证明了对于任意共器C，其满足测试范畴的性质，且弱等价的定义通过范畴元素的映射C/X → C/Y来刻画，从而在Grothendieck的∞-群oids理论中实现了对同伦假设的推导。这一结果支持了Maltsiniotis在2007年提出的前两个猜想，并表明在所有共器上，同伦假设成立，包括Grothendieck在致Quillen信中提到的更广义的算子类。

> **边界：** 该结果依赖于AI生成的预印本（OpenAI，2026年9月）中一个未被正式证明的定理，该定理涉及将一个胞体与其同伦连接一起添加时是弱等价的，尽管该定理的正式证明已在Lean中完成，但未经过同行评审。此外，该研究中关于模型结构转移的第三项猜想被证明与第二项矛盾，因此该结论在逻辑上受到限制，仅在排除第三项猜想的前提下成立。

*Claude Opus 5.6 (Anthropic)*　来源：[Hexagon (2026-12-25)](https://hexagonmath.org/2612.06611v1) (官方)

#### 2026-12-25｜是否存在一个有限测试，可以验证数域上阿贝尔簇上指定点是否张成 $A(k)\otimes_{\mathbb Z}\mathbb Q$？

OpenAI：OpenAI 提出了一种基于 Selmer 组模去 Kummer 类的有限测试方法，通过在连续幂次 $p^m$ 上比较 Selmer 族的阶数，当两个连续层级的商阶数相等时，可判定这些点张成 $A(k)\otimes_{\mathbb Z}\mathbb Q$。该方法依赖于 Tate–Shafarevich 群的有限性，确保最终测试会成功通过。

> **边界：** 该结果仅适用于数域上的阿贝尔簇，且依赖于 Tate–Shafarevich 群的有限性，后者在未被完全验证的条件下仍需假设成立；测试过程中的具体实现依赖于有限下降和局部比较，尚未在所有数域上被验证。

*OpenAI*　来源：[OpenAI (2026-12-25)](https://github.com/openai/math/blob/main/preprints/Synthetic-arithmetic-cohomology-II-Comparison-to-Galois-cohomology-December-25-2026/README.md) (官方)

#### 2026-12-25｜几何同构的椭圆曲线乘积表面之间是否存在非零的有理映射？

OpenAI：在对数为2的椭圆曲线E（导数为389）进行零秩和一秩的二次扭曲后，其乘积表面E×E₀和E₁²在几何上是同构的，但所有定义在ℚ上的有理映射均为零。这一结果表明，即使两个表面在几何上等价，其有理结构仍可能完全不同，从而为 Birch and Swinnerton-Dyer 猜想中关于周期与高度关系的深层结构提供了反例。

> **边界：** 该结果仅针对特定导数为389的椭圆曲线及其扭曲，未推广至所有椭圆曲线或所有数域上的阿贝尔簇。其结论依赖于具体构造和有限维代数结构，尚未被广泛验证或纳入标准数论框架。

*OpenAI*　来源：[OpenAI (2026-12-25)](https://github.com/openai/math/blob/main/preprints/Synthetic-arithmetic-cohomology-III-Periods-heights-and-regulators-December-25-2026/README.md) (官方)

#### 2026-12-25｜是否对数域上的阿贝尔簇的L函数在s=1处的零点阶数等于其有理点群的秩？

OpenAI：OpenAI在2026年12月25日的论文中证明，对于任意数域K上的阿贝尔簇A，其L函数L(A/K,s)在s=1处的零点阶数等于A(K)的秩r，且通过Birch和Swinnerton-Dyer公式，L^{(r)}(A/K,1)/r!被明确给出。该结果建立了L函数零点阶数与有理点秩之间的直接等价关系，是Birch和Swinnerton-Dyer猜想的核心部分的实质性进展。

> **边界：** 该结果仅在数域上成立，未涵盖所有阿贝尔簇或所有数域的完整情况；其证明依赖于对Tate–Shafarevich群有限性的先前结果，且未在所有数域上被完全验证。

*OpenAI research model*　来源：[OpenAI (2026-12-25)](https://github.com/openai/math/blob/main/preprints/The-Birch-and-Swinnerton-Dyer-conjecture-for-abelian-varieties-over-number-fields-December-25-2026/README.md) (官方)

#### 2026-12-25｜强 Birch 和 Swinnerton-Dyer 猜想是否对有理数域上的椭圆曲线成立？

OpenAI：OpenAI 在2026年12月25日发表的论文证明，对于每一个定义在有理数域 ℚ 上的椭圆曲线，其 Birch 和 Swinnerton-Dyer 领先系数公式成立。该结果通过分析L函数在s=1处的零点行为，结合对特定曲线及其扭的精确采样，确定了L函数在中心值的表达式，并利用代数体积比验证了该值。这标志着对强Birch-Swinnerton-Dyer猜想的实质性进展，首次在一般情形下建立了L函数的零点阶数与Mordell-Weil群秩之间的完整联系，包括对称扭的结构和系数的显式计算。

> **边界：** 该结果虽然在形式上验证了强Birch-Swinnerton-Dyer猜想的完整结构，但其证明依赖于对特定曲线（如导数为389的秩为2的曲线）及其扭的精细分析，且未提供对所有椭圆曲线的统一、可验证的构造性证明。此外，论文未公开其形式化路径，无法独立验证所有步骤，因此其普遍性仍需进一步审查。

*OpenAI research model*　来源：[OpenAI (2026-12-25)](https://github.com/openai/math/blob/main/preprints/The-strong-Birch-and-Swinnerton-Dyer-conjecture-for-elliptic-curves-over-Q-December-25-2026/README.md) (官方)

#### 2026-12-26｜AI能否从1497年手稿中准确识别并复原关键文本片段？

Hexagon：Anthropic Claude Opus 5.6 成功从60张1497年手稿的图像中读取内容，成功识别并复原了全部39个预先设置的校验陷阱，表明其在低质量、模糊手写文本中的文本识别能力达到高精度水平，具备可靠的手稿复原能力。

> **边界：** 该结果仅针对特定校验陷阱设计，未覆盖所有手稿文本的完整复原或语义理解，且未验证对非结构化或非标准书写风格的泛化能力。

*Anthropic Claude Opus 5.6*　来源：[Hexagon (2026-12-26)](https://hexagonmath.org/2612.07900v1) (官方)

#### 2026-12-26｜是否存在有限立方图的2-均质着色中，其顶点着色数不超过4？

Hexagon：该研究通过Lean 4形式化证明，任何有限立方图若存在2-均质着色（即每个开邻域恰好包含两种不同颜色），则其着色数至多为4。此外，仅存在有限多个桥连无桥立方图在同构意义下无法实现此类着色。

> **边界：** 该结果基于AI生成的数学论证与形式化，尽管代码和证明已公开可复现，但尚未经过独立数学同行评审，其完整性和逻辑严谨性仍需进一步验证。

*Claude Opus 5.6*　来源：[Hexagon (2026-12-26)](https://hexagonmath.org/2612.08707v1) (官方)

#### 2026-12-26｜对于n≥3和足够大的整数k，最大坐标是否能唯一确定一个正整数解？

Hexagon：在广义的Markov-Hurwitz方程中，对于每个n≥3和所有足够大的整数k，已证明最大坐标决定了一个正整数解（在坐标排列下唯一），该结果解决了广义Markov唯一性猜想中的一个关键情形。

> **边界：** 该结果仅针对足够大的k成立，未给出k的明确阈值；且未验证是否所有解都由最大坐标决定，仅说明存在一个由最大坐标决定的解。

*GPT-6.3-Pro*　来源：[Hexagon (2026-12-26)](https://hexagonmath.org/2612.08578v1) (官方)

#### 2026-12-26｜是否存在不进入周期104步高速公路的Langton蚂蚁初始配置？

Hexagon：研究发现两个包含九个黑格和十七个包含十个黑格的初始配置，使得Langton蚂蚁不会进入周期为104步的高速公路，而是沿一个无限扩展的正方形螺旋轨迹运行。每个配置的非周期性通过Python的有限折叠证书和Lean 4.20.0从头证明，未使用证明漏洞（sorry）或编译器信任快捷方式（native_decide）。此外，对规模达6.6×10¹⁰的八格初始配置和1.51亿个四格初始配置的搜索未发现更小的避高速公路配置，但这些搜索未证明不存在更小的解。

> **边界：** 这些搜索仅覆盖特定范围，未证明不存在更小的初始配置；所有证明依赖于形式化系统（Lean）的验证，而非独立数学同行评审。

*Claude, Google Antigravity, Lean 4.20.0*　来源：[Hexagon (2026-12-26)](https://hexagonmath.org/2612.08547v1) (官方)

#### 2026-12-27｜是否存在对Lyubich关于Jordan曲线的紧缩引理的反例？

Hexagon：在固定的圆形环域中，构造出一条宽度趋于零但两侧模长保持正数的Jordan曲线。当两个点趋于重合时，它们之间的两条弧仍保持接近曲线的完整直径。在Hausdorff极限下，该曲线趋于一个圆，且两条弧在半圆上重叠。此构造直接反驳了Lyubich引理A.3的陈述，表明其在一般条件下不成立。

> **边界：** 该反例基于AI生成的构造与形式化验证，其数学严谨性依赖于Lean 4.37.0的正式化证明，但未经过同行评审。AI工具OpenAI Codex参与了估计、文稿撰写、绘图及证明推导，但未明确说明其在数学推导中的具体贡献程度，且该结果仅针对引理A.3的特定陈述，不构成对Lyubich原始理论的全面否定。

*OpenAI Codex*　来源：[Hexagon (2026-12-27)](https://hexagonmath.org/2612.08937v1) (官方)

#### 2026-12-27｜在瑞曼1860年单激波情形证明中是否存在一个错误的不等式？

Hexagon：研究证明，对于任意具有正、连续且非递减导数的压力定律，以及任意一对不同的正密度，瑞曼在1860年处理单激波情形时所使用的平方不等式，在非平凡的可允许速度差区间内是不成立的。该区间被精确确定，并给出了端点比值的严格下界。

> **边界：** 该结果基于数学分析，但未经过同行评审，且论文文本为人工与AI共同撰写，核心论证的独立验证仍需进一步确认。

*Hexagon*　来源：[Hexagon (2026-12-27)](https://hexagonmath.org/2612.09640v1) (官方)

#### 2026-12-27｜是否存在反例长度的有限集合，其最小元素在整除意义下有显式上界？

Hexagon：该研究证明，若存在违反Borwein–Choi猜想的Littlewood多项式，其长度构成一个有限的倍数集合的并集，并给出了这些集合中最小元素在整除意义下的显式上界。这表明所有可能的反例长度是有限可枚举的，从而为彻底解决该猜想提供了可操作的路径。

> **边界：** 该结果尚未经过独立验证，且依赖于AI工具（如OpenAI Codex）在数学推导和代码编写中的显著贡献。论文明确指出证明仍需独立验证，因此该结论的可靠性尚未被数学界广泛接受。

*OpenAI Codex*　来源：[Hexagon (2026-12-27)](https://hexagonmath.org/2612.09164v1) (官方)

#### 2026-12-27｜Bermond的猜想是否在笛卡尔积图中被证明成立？

Hexagon：在2026年12月27日，Hexagon数学预印本中，Leandre Rutz指导OpenAI Codex（GPT 6.3 Astra）提出并证明了Bermond于1978年提出的猜想：若两个有限简单无向图G和H的边分别可划分为r和s个哈密顿圈（r, s ≥ 1），则它们的笛卡尔积图可以被分解为r + s个边不相交的哈密顿圈。该结果是完全自洽的，并已用Lean 4形式化验证，且被独立证明检查器确认。

> **边界：** 该证明依赖于AI生成的数学构造，尽管核心论证由AI完成，但问题选择和整体策略由人类（Leandre Rutz）提出并审查，且其理解与验证过程被明确记录。目前尚无同行评审，但形式化验证提供了强证据支持。

*OpenAI GPT 6.3 Astra*　来源：[Hexagon (2026-12-27)](https://hexagonmath.org/2612.09444v1) (官方)

#### 2026-12-27｜随机Cayley行走中有限群混合时间的上界是什么？

Hexagon：该研究在任意有限群G中，对Wilson于1997年提出的混合猜想（Conjecture 7）的上界进行了自包含证明。通过使用反奇性泊松耦合（opposite-parity Poisson coupling），证明了在任意有限群中，k个独立均匀元素的随机Cayley行走的混合时间满足上界，且在n ≤ 2^d且k - d → ∞时，该上界在最大初等阿贝尔2-商处达到精确极值，同时分类了达到阈值的群，并推导出连续时间相对熵曲线由Lambert-W常数控制。

> **边界：** 该结果依赖于反奇性泊松耦合的构造，且在特定参数下（如n ≤ 2^d）才成立，未在所有群结构中普遍验证。AI工具（OpenAI Astra 6.3）参与了证明探索、草稿撰写和验证脚本编写，但核心数学推导仍基于人类数学直觉与结构分析，未经过独立人类验证。

*OpenAI Astra 6.3*　来源：[Hexagon (2026-12-27)](https://hexagonmath.org/2612.09397v1) (官方)

#### 2026-12-27｜自由重排的科姆洛斯猜想是否成立？

Hexagon：在本研究中，作者证明了自由重排版本的科姆洛斯猜想成立：对于任意有限个位于欧几里得单位球内的向量序列，存在一个排列和一个符号分配，使得每个符号前缀和的 ℓ∞-范数不超过 10⁹，且该上界与维度和序列长度无关。

> **边界：** 该结果依赖于对前序工作的反例分析，且证明过程虽经AI工具验证，但核心思想由人类提出，AI仅辅助验证与部分证明，未提供独立的从头推导或完全自主生成的证明。

*Hexagon*　来源：[Hexagon (2026-12-27)](https://hexagonmath.org/2612.09639v1) (官方)

#### 2026-12-27｜三字母是否是相同字母类P生成失败的最小阈值？

Hexagon：研究证明，当字母表大小为三时，存在一个回文原始代换子移（subshift）系统，其无法在相同字母表上生成扩展类P系统。这是首次明确指出三字母为该类问题的临界阈值，且该结论通过形式化证明（Lean 4）验证。

> **边界：** 该结论仅针对回文原始代换子移系统，且假设系统在相同字母表上进行生成。不适用于非回文或非代换系统，也未涵盖所有可能的子移结构。

*Claude*　来源：[Hexagon (2026-12-27)](https://hexagonmath.org/2612.08924v1) (官方)

#### 2026-12-28｜是否存在反例证明弱Knaster猜想在(ℓ,d)=(4,1)和(3,2)情形下不成立？

Hexagon：该研究明确构造了弱Knaster猜想在(ℓ,d)=(4,1)和(3,2)情形下的反例，直接反驳了原猜想的普遍有效性。这一结果基于拓扑学与组合几何的交叉分析，通过具体点集的旋转性质分析，证明了某些ℓ-点子集无法被旋转到任意连续映射S^n→R^d的纤维中。

> **边界：** 该反例仅针对特定参数(ℓ,d)成立，未推广至所有ℓ和d。研究声明文本由AI生成，尽管数学内容经过形式化验证，但其整体逻辑依赖于AI工具辅助，尚未经过主流数学社区的同行评审。

*Hexagon*　来源：[Hexagon (2026-12-28)](https://hexagonmath.org/2612.10591v1) (官方)

#### 2026-12-28｜是否存在连接的幂等货架（shelf）其货架多项式不等于 |S|st？

Hexagon：该研究证明了原猜想错误：在阶数 n ≥ 6 且 n ≠ 7 的情况下，存在连接的幂等货架，其货架多项式不等于 |S|st。具体构造包括两个族：一个阶数为 6+2k，多项式为 (4+2k)st + 2s²t²；另一个阶数为 9+2k，多项式为 (6+2k)st + 2s²t³ + s³t。这些反例被形式化验证于 Lean 4 中，且在数学逻辑上被严格证明。

> **边界：** 该结果依赖于 AI 生成的数学文本，尽管核心定理在 Lean 4 中被形式化验证，但部分计算（如阶数 ≤5 和 7 的情况）未被形式化，仅通过 SAT 求解器验证，且无证明证书，因此其完整性仍需独立验证。

*Anthropic Claude*　来源：[Hexagon (2026-12-28)](https://hexagonmath.org/2612.10129v1) (官方)

#### 2026-12-28｜是否存在一个在正特征下由David Glynn发现的行列式恒等式的四种不同证明？

arXiv：该论文提供了对David Glynn在正特征下发现的行列式恒等式的四种不同证明，这些证明结合了组合和算术性质，探讨了多项式、形式幂级数、有限域上的点计数以及微分形式上的Cartier算子的不变性性质。该工作被明确描述为与ChatGPT的合作，旨在探索AI辅助数学研究如何转化为解释性文章。

> **边界：** 该结果依赖于AI辅助的数学推理，尽管论文明确指出与ChatGPT的合作，但AI在核心构造中的具体作用未被充分透明化或认证，且该论文未经过同行评审或独立验证。

*ChatGPT*　来源：[arXiv (2026-12-28)](https://arxiv.org/abs/2612.48655v1) (论文)

#### 2026-12-28｜未受强迫的三维纳维-斯托克斯方程是否存在鲁棒的有限时间奇点？

OpenAI：OpenAI 在 2026 年 12 月 28 日发布了一项关于未受强迫三维纳维-斯托克斯方程的证明，表明在任意正粘性下，存在初始速度的开球邻域，使得流场在有限时间内发生稳定破裂。该结果指出，首次奇点出现在单个点上，其发生时间与位置对初始数据具有霍尔德连续依赖性，并通过压力反馈机制实现了对小尺度能量传递的稳定控制。

> **边界：** 该结果基于一系列前序论文（Paper I–IV）的系统性构建，尚未经过独立同行评审，且其数学严谨性依赖于对压力反馈机制和小尺度能量传递的复杂分析，目前仍属于未被广泛接受的前沿研究。

*OpenAI*　来源：[OpenAI (2026-12-28)](https://github.com/openai/math/blob/main/preprints/Robust-blowup-in-unforced-3D-Navier-Stokes-IV-Stability-of-a-self-sustaining-cascade-December-28-2026/README.md) (官方)

#### 2026-12-29｜在半经典极限下，牛顿体系中零碰撞概率的集合是否会出现质量在无穷远处的爆炸？

OpenAI：在零碰撞概率的牛顿体系中，当半经典极限 ℏ → 0 时，位置和动量空间中无穷远处的 semiclassical 质量等于在观测时间内爆炸的概率。该结果建立了爆炸概率与半经典质量之间的精确等价关系，为经典引力系统中的非线性动力学提供了新的数学框架。

> **边界：** 该结论仅在零碰撞概率的设定下成立，且依赖于对轨道构造的独立传播定律（Theorems 1.1 和 1.2），未涵盖碰撞或非零初始条件下的扩展情况。

*OpenAI*　来源：[OpenAI (2026-12-29)](https://github.com/openai/math/blob/main/preprints/Newtonian-explosions-and-superlinear-escape-in-the-semiclassical-limit-December-29-2026/README.md) (官方)

#### 2026-12-29｜六体及以上系统中是否存在正相体积的非碰撞奇点？

OpenAI：在六个或更多引力体系统中，对于任意正质量配置，存在非碰撞奇点，且这些奇点在相空间中占据正体积。该结果推翻了Simon关于几乎处处全局存在的猜想，表明当体数超过五时，系统不再保证长期稳定演化。

> **边界：** 该结论仅适用于非碰撞奇点，且依赖于特定的构造方法和计算机验证。结果未涵盖碰撞情形或非正质量配置，其相体积的精确结构仍需进一步研究。

*OpenAI*　来源：[OpenAI (2026-12-29)](https://github.com/openai/math/blob/main/preprints/Sharp-phase-volume-thresholds-for-Newtonian-explosion-and-superhyperbolic-escape-December-29-2026/README.md) (官方)

#### 2026-12-30｜改变每个电阻最多因子K时，图像衰减是否最多改变因子K？

Hexagon：在有限连通的电阻网络中，若所有电导变化不超过因子K，则A与B之间的图像衰减d = arcosh(1/p)也最多变化因子K，无论网络的大小和形状如何。该结果通过随机游走概率和几何平均的分析得到，并在所有路径中对特定边数N的约束下进一步细化，例如当路径长度不超过N时，sinh(d/(2N))的变化也最多为因子K。该结论在Lean 4中被形式化证明，且已通过AI系统发现和验证。

> **边界：** 该结果依赖于AI系统在数学推理和形式化证明中的参与，尽管证明在Lean 4中被完整实现，但其数学严谨性仍需独立数学家的验证，且AI在构造关键步骤中的具体作用未完全透明。

*Hexagon*　来源：[Hexagon (2026-12-30)](https://hexagonmath.org/2612.12518v1) (官方)

#### 2026-12-30｜在零特征域上，三维Zariski取消与Finston平移猜想等价吗？

Hexagon：在任意零特征域上，证明了三维Zariski取消性质等价于每个适当的仿射四空间上的加法群作用都与坐标平移共轭。此外，证明了每个这样的作用都存在一个多项式切片，解决了Finston（2007）的猜想2.1以及Deveney和Finston（2007）的猜想1。

> **边界：** 该结果依赖于AI辅助的数学推理过程，尽管结论被形式化陈述并验证，但未经过同行评审，且原始证明的完整逻辑链未公开。AI在数学探索中被用于启发性猜想和形式化推导，但最终证明的数学严谨性仍需独立验证。

*GPT-6.3-Pro*　来源：[Hexagon (2026-12-30)](https://hexagonmath.org/2612.12516v1) (官方)

#### 2027-01-02｜是否存在光滑Thomas–Yau猜想在K3面上的光滑特殊拉格朗日代表？

Hexagon：该研究提出一个K3面上的光滑嵌入格拉姆-拉格朗日环面，属于单个哈密顿同调类，其相位振荡趋于零，并通过论证排除了该类中存在光滑特殊拉格朗日代表的可能性。该结果针对的是原始的光滑Thomas和Thomas–Yau猜想（Thomas, Conjecture 5.2；Thomas–Yau, Conjecture 7.3），但不涉及奇异代表或流的有限时间奇点。

> **边界：** 该结果基于预印本，未经过正式验证或同行评审，且依赖于AI工具（GPT-6.3 Astra）辅助推导，其完整证明未被形式化验证。辅助的符号和有限组合检查不构成对完整证明的正式验证。

*GPT-6.3 Astra*　来源：[Hexagon (2027-01-02)](https://hexagonmath.org/2701.01593v1) (官方)

#### 2027-01-02｜是否存在一个由两个元素生成且扩张为一的无限简单群？

Hexagon：该研究构造了一个无限简单群 $G$，由两个元素生成，且满足‘每个非平凡元素都属于某个生成对’，但存在两个非平凡元素 $a, b$，使得对任意 $z \in G$，都不满足 $\langle a,z\rangle = \langle b,z\rangle = G$。这一结果在形式上被验证于 Lean 4 的 Mathlib 中，证明构造与逻辑完整，仅依赖标准公理，且未发现逻辑漏洞。

> **边界：** 该结果的数学正确性依赖于形式化验证，但未经过独立同行评审。尽管形式化证明在技术上是完整的，且构造逻辑严密，但其是否为新结果仍需数学界进一步验证。

*Claude (Opus 5.6)*　来源：[Hexagon (2027-01-02)](https://hexagonmath.org/2701.01330v1) (官方)

#### 2027-01-02｜在定期储蓄者中，是否存在未被支配的年龄投资策略类型？

Hexagon：该研究证明，在满足特定条件的定期储蓄者投资策略中，只有两种策略是未被支配的，即全部现金和全部股票策略，直到最后日期，且最终持股比例至少为 b/(b + c_n)，其中 c_n 是最后一次存款金额，b 是倒数第二日全股票余额的上确界。当 b 无限大时，该临界点为 1。对于其他策略，通过在连续日期上的微调，可以对所有非递减凹效用函数弱提升预期效用，对所有严格递增且严格凹的效用函数则严格提升预期效用。

> **边界：** 该结论基于特定概率空间假设，即股票回报是独立同分布的正非常量随机变量，其期望大于1且存在亏损概率。结果仅适用于无借贷、无卖空、无交易成本的设定，且未经过人类数学家的正式评审。

*Anthropic Claude, Google Gemini, OpenAI GPT*　来源：[Hexagon (2027-01-02)](https://hexagonmath.org/2701.01354v1) (官方)

#### 2027-01-02｜在灵活GMRES方法中，选择有限个认证内层操作时的最小工作量是多少？

Hexagon：该研究确定了在灵活GMRES方法中，当求解器在每一步中从有限个认证的内层操作中选择时的最小工作量。工作量被建模为一个标量资源递归，即使面对依赖历史的策略，也保持其有效性。研究还证明了该决策问题在每步有两个选择时是NP完全的，表明其计算复杂性。此外，对于固定数量的累积检查点，提出了一个多项式近似方案，该方案在保持所有残差目标和逐步安全上限的同时，对工作量进行有效逼近。

> **边界：** 该结果仅在特定条件下成立，例如矩阵可能非对称，预条件子在每一步可非线性变化，且残差约束为硬性边界。工作量的最小值依赖于决策策略和残差目标，且NP完全性仅在每步有两个选择时成立，不适用于更复杂的决策结构。

*Hexagon*　来源：[Hexagon (2027-01-02)](https://hexagonmath.org/2701.01358v1) (官方)

#### 2027-01-02｜扩张作用在离散海森堡群上的商群是否仍保持扩张性？

Hexagon：该研究证明：当离散海森堡群以自同构方式在紧阿贝尔群X上扩张作用，且Y是闭合不变子群时，其在商群X/Y上的诱导作用仍保持扩张性。该结果解决了Lind和Schmidt（2015）提出的Problem 5.26，并验证了Chung和Li的猜想。证明覆盖了包含海森堡群与某个Z^k乘积的有限指数子群的所有群。该证明已在Lean 4.34.1（Mathlib）中形式化并被验证，且无逻辑漏洞，仅依赖三个标准公理。

> **边界：** 该结果的正确性依赖于AI生成的证明在形式化系统中的验证，且未经过人类数学家的独立审查。尽管证明在Lean中被验证为无漏洞，但其数学逻辑的完整性仍需在主流数学期刊中接受同行评审以获得广泛认可。

*Claude (Opus 5.6)*　来源：[Hexagon (2027-01-02)](https://hexagonmath.org/2701.01344v1) (官方)

#### 2027-01-02｜实数轴能否被划分为三个处处同构的部分？

Hexagon：实数轴可以被划分为三个集合A、B、C，使得每个开区间I与A∩I、B∩I、C∩I在序同构意义上一致。该结果解决了Ervin提出的猜想：两个集合的划分不可能实现，而三个集合的划分是可能的。证明由Claude Opus 5.6生成，并在Lean 4.34.1的Mathlib环境中经过形式化验证，且在标准公理下无逻辑漏洞。

> **边界：** 该结果仅针对实数轴上的开区间，且依赖于AI生成的构造与形式化验证，尚未经过传统数学同行评审。尽管Lean验证表明逻辑无误，但其构造的直观可理解性与数学直觉仍需进一步探讨。

*Claude Opus 5.6*　来源：[Hexagon (2027-01-02)](https://hexagonmath.org/2701.01349v1) (官方)

#### 2027-01-02｜强Rayleigh变量的加权和是否在O(1)范围内接近独立硬币翻转的和？

Hexagon：在所有权重不超过1的情况下，强Rayleigh变量的加权和与独立伯努利变量之和的偏差被证明为一个绝对常数O(1)。该结果解决了Ghosh、Liggett和Pemantle（2016）的第3个问题以及Tang和Tang调查报告中的第4.6个开放问题的第一部分。证明在Lean 4中被形式化验证，并由两个独立的AI模型（Claude Opus 5.6和GPT-6.3 Astra）审计，未发现错误。当权重超过1时，结论不成立。

> **边界：** 该结果仅在所有权重不超过1时成立，且依赖于变量的强Rayleigh性质。当权重超过1时，结论不成立。证明虽经AI生成和形式化验证，但未经过人类数学家的独立审查，其正确性在数学界尚未被普遍接受。

*Claude Opus 5.6*　来源：[Hexagon (2027-01-02)](https://hexagonmath.org/2701.01342v1) (官方)

