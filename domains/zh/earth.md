<!-- 本文件由 scripts/build-docs.mjs 从 data/events.json 自动生成，请勿手工修改。 / Auto-generated from data/events.json; do not edit by hand. -->

# 地球与气候：AI 解决的问题

共 10 条 · [← 返回 README](../../README.md)

#### 1982-09-03｜专家系统能不能预测出地下隐藏的矿藏？

PROSPECTOR 根据地质数据预测了华盛顿州 Mount Tolman 附近一处未被发现的钼矿，后来的钻探证实了这一预测。

*PROSPECTOR*　来源：[Science 1982](https://doi.org/10.1126/science.217.4563.927) (论文)

#### 2021-09-29｜未来一两个小时会在哪里下雨、下多大？

DeepMind 与英国气象局合作的生成模型做短时降水预报；在盲评中，56 位气象专家中 89% 认为它优于现有方法。

*DGMR*　来源：[Nature 2021](https://doi.org/10.1038/s41586-021-03854-z) (论文)

#### 2023-07-05｜中期天气预报，AI 能不能超过传统数值模式？

华为的盘古气象大模型在多项中期预报指标上优于欧洲中期天气预报中心的业务系统，速度快一万倍以上。

*Pangu-Weather (Huawei)*　来源：[Nature 2023](https://doi.org/10.1038/s41586-023-06185-3) (论文)

#### 2023-11-14｜AI 能不能比传统数值天气预报预测得更准？

GraphCast 的 10 天全球天气预报在约 90% 的评测指标上优于欧洲中期天气预报中心的高精度业务系统，单台机器不到一分钟就能算完。

*GraphCast*　来源：[Science 2023](https://doi.org/10.1126/science.adi2336) (论文)

#### 2024-12-04｜天气预报能不能给出更可靠的概率，比如台风走向的不确定性？

GenCast 的 15 天集合预报在 97% 的评测目标上优于欧洲中期天气预报中心的集合预报系统。

*GenCast*　来源：[Nature 2024](https://doi.org/10.1038/s41586-024-08252-9) (论文)

#### 2025-05-21｜一个模型能不能同时预报天气、空气质量、海浪和台风路径？

微软的 Aurora 是一个地球系统基础模型，在空气质量、海浪、热带气旋路径等多项任务上优于现有的业务预报系统，计算成本却低得多。

*Aurora (Microsoft)*　来源：[Nature 2025](https://doi.org/10.1038/s41586-025-09005-y) (论文) · [Microsoft](https://news.microsoft.com/source/features/ai/from-forecasting-storms-to-designing-molecules-how-new-ai-foundation-models-can-speed-up-scientific-discovery/) (官方)

#### 2025-12-17｜国家气象部门能不能把 AI 全球天气预报放进正式业务系统？

美国 NOAA 宣布部署基于 GraphCast 的 AI 全球预报模型 AIGFS，以及 AI 集合预报 AIGEFS 和混合集合 HGEFS；NOAA 称 AIGFS 只需传统 GFS 约 0.3% 的算力，16 天预报约 40 分钟算完。

> **边界：** 第一版对热带气旋强度的预报有所退化，集合与混合系统的结果来自初步测试。

*AIGFS / AIGEFS / HGEFS (NOAA)*　来源：[HPCwire](https://www.hpcwire.com/aiwire/2025/12/17/noaa-deploys-new-generation-of-ai-driven-global-weather-models/) (报道)

#### 2026-10-22｜卫星图里同样是绿色，能不能分清天然林、人工林和树木农场？

Google、WRI 与 IIASA 发布 ForTy 全球 10 米森林类型地图，并提供 2017—2025 年的早期年度序列。团队报告，在逾 9,000 个验证地点，森林类型分类准确率约为 90%。

> **边界：** 分类具有误差和地区差异；年度序列为早期发布，地图不能单独充当每块土地合规性的确定证明。

*ForTy + AlphaEarth Foundations*　来源：[Google DeepMind / WRI / IIASA](https://deepmind.google/blog/beyond-tree-cover-mapping-the-worlds-forest-types/) (官方)

#### 2026-12-15｜AI使用与收入水平之间是否存在可量化的关系？

Anthropic：研究发现，从2024年底以来，AI使用率（以Anthropic AI Usage Index, AUI衡量）与国家收入水平之间保持稳定关系：每增加1%的收入，该国对Claude的使用比例平均上升0.7%。这一关系在多个国家间持续存在，且收入对跨国家AI使用差异的解释力正在增强。

> **边界：** 该关系基于对Claude使用比例的观察，未涵盖所有AI工具或任务类型，且未排除特定职业或行业的影响。此外，该发现反映的是使用趋势，而非AI能力或经济结构的根本性改变。

*Anthropic*　来源：[Anthropic (2026-12-15)](https://www.anthropic.com/research/economic-index-data-release-december-2026) (官方)

#### 2026-12-15｜AI是否导致劳动生产率显著提升？

Anthropic：在2025年以来，美国使用AI程度较高的行业（如IT和金融）的劳动生产率增长比其他行业快6个百分点。尽管AI可能并非唯一原因，但数据显示AI暴露行业劳动生产率增速明显加快，尤其是在数据处理、保险和出版等行业中。这一趋势在2022年底以来持续，AI暴露行业劳动生产率增长超过20%，而低暴露行业仅增长3%。

> **边界：** 该结果基于对Claude使用频率的行业暴露度估算，且未排除其他经济因素（如技术投资、市场需求变化）的干扰，因此AI的因果作用仍需进一步验证。

*Anthropic*　来源：[Anthropic (2026-12-15)](https://www.anthropic.com/research/economic-index-december-2026-report) (官方)

