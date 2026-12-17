<!-- 本文件由 scripts/build-docs.mjs 从 data/events.json 自动生成，请勿手工修改。 / Auto-generated from data/events.json; do not edit by hand. -->

# AI创造的奇迹 · Miracles Made by AI

**网站 / Website：** https://jwcommunity.space/ai/miracles

中文：[AI创造的奇迹](https://jwcommunity.space/ai/miracles) · English: [Miracles Made by AI](https://jwcommunity.space/ai/miracles?lang=en)

按时间顺序收录 AI 实际解决或推进了的具体问题。主角是问题，不是模型。从 1956 年第一个自动证明定理的程序，到今天参与解决数学和物理前沿难题。

A chronological record of concrete problems AI has solved or advanced. The problem is the protagonist, not the model. From the first theorem-proving program in 1956 to AI taking part in frontier mathematics and physics today.

> 每条都附原始来源链接，内容按来源的说法整理，本仓库不作独立核验；有争议或尚未同行评审的条目会标出“边界”。
> Every entry links to its sources and is summarised as they report it; this repository does not independently verify claims, and disputed or non-peer-reviewed items are marked.

## 怎么读 / How to read

| | 中文 | English |
|---|---|---|
| 完整时间线（最早 → 最新）/ Full timeline | [TIMELINE.md](TIMELINE.md) | [TIMELINE.en.md](TIMELINE.en.md) |
| 按领域 / By field | [数学](domains/zh/math.md) · [算法与软件](domains/zh/computing.md) · [博弈](domains/zh/games.md) · [医学](domains/zh/medicine.md) · [生物](domains/zh/biology.md) · [感知与语言](domains/zh/language.md) · [物理](domains/zh/physics.md) · [机器人与自主系统](domains/zh/robotics.md) · [地球与气候](domains/zh/earth.md) · [化学](domains/zh/chemistry.md) · [天文](domains/zh/astronomy.md) · [材料](domains/zh/materials.md) · [其他](domains/zh/other.md) | [Mathematics](domains/en/math.md) · [Algorithms & software](domains/en/computing.md) · [Games](domains/en/games.md) · [Medicine](domains/en/medicine.md) · [Biology](domains/en/biology.md) · [Perception & language](domains/en/language.md) · [Physics](domains/en/physics.md) · [Robotics & autonomy](domains/en/robotics.md) · [Earth & climate](domains/en/earth.md) · [Chemistry](domains/en/chemistry.md) · [Astronomy](domains/en/astronomy.md) · [Materials](domains/en/materials.md) · [Other](domains/en/other.md) |

当前 308 条，覆盖 1956–2026。Currently 308 entries, 1956–2026.

## 分布 / Coverage

| 时期 / Period | 条数 / Entries |
|---|---|
| [1950s-1970s](TIMELINE.md#1950s-1970s) | 21 |
| [1980s-1990s](TIMELINE.md#1980s-1990s) | 15 |
| [2000s](TIMELINE.md#2000s) | 7 |
| [2010s](TIMELINE.md#2010s) | 36 |
| [2020-2023](TIMELINE.md#2020-2023) | 49 |
| [2024](TIMELINE.md#2024) | 14 |
| [2025](TIMELINE.md#2025) | 26 |
| [2026](TIMELINE.md#2026) | 140 |

| 领域 / Field | 条数 / Entries |
|---|---|
| 数学 / Mathematics | 110 |
| 算法与软件 / Algorithms & software | 48 |
| 博弈 / Games | 28 |
| 医学 / Medicine | 23 |
| 生物 / Biology | 23 |
| 感知与语言 / Perception & language | 20 |
| 物理 / Physics | 18 |
| 机器人与自主系统 / Robotics & autonomy | 11 |
| 地球与气候 / Earth & climate | 9 |
| 化学 / Chemistry | 6 |
| 天文 / Astronomy | 6 |
| 材料 / Materials | 5 |
| 其他 / Other | 1 |

## 最近新增 / Most recent

- 2026-12-16｜在六维辛旗中，伽马猜想II是否对所有63种非空类型成立？
- 2026-12-16｜在包含8次单位根的数域中，四次特征函数的素数系数平方是否等于归一化四次高斯和的两倍？
- 2026-12-16｜在截断Vojta猜想下，最多四个不同正索引阶乘的带符号和在强大绝对值下是否有限？
- 2026-12-16｜单删除标签在周期性校验和下的最小值是多少？
- 2026-12-16｜在Robbins期望秩问题中，二阶有限样本校正项是否可精确表达？
- 2026-12-15｜AI使用与收入水平之间是否存在可量化的关系？
- 2026-12-15｜平面Pólya–Szegő屈曲猜想是否成立？
- 2026-12-14｜是否存在一个四元代数，其变体没有有限恒等式基，但每个子直接不可约成员最多只有四个元素？
- 2026-12-14｜在射影线上，代数点如何接近有理目标？是否有明确的界限？
- 2026-12-14｜是否可以从弧上的子集和上界推导出Dirichlet L函数的广义黎曼猜想和阿贝尔域的广义埃尔米特猜想？
- 2026-12-14｜Beal猜想是否成立？
- 2026-12-14｜是否存在宽度为 n−2 时的图，其边可被划分为 b 个生成树和 n 个森林色类？

## 仓库结构 / Structure

```
data/events.json         全部条目（唯一数据源）/ all entries — single source of truth
TIMELINE.md, TIMELINE.en.md, domains/   由脚本生成的可读页面 / generated readable pages
index.html, assets/      静态网站 / static site (reads data/events.json)
scripts/build-docs.mjs   生成上述 Markdown / generates the Markdown
scripts/validate.mjs     格式检查 / format check
scripts/check-links.mjs  链接检查 → data/link-report.json / link check
AGENTS.md                自动更新代理的说明 / instructions for the update agent
```

更新流程：编辑 `data/events.json` → `node scripts/validate.mjs` → `node scripts/build-docs.mjs` → 提交。
Workflow: edit `data/events.json` → `node scripts/validate.mjs` → `node scripts/build-docs.mjs` → commit.

## 网站与同步 / Website and synchronization

正式网站位于健文社区的「AI 学习 → AI创造的奇迹」，首页和产品页也有入口；无需登录即可浏览。支持搜索、领域筛选、中英文、时间排序和入门精选。
The public website is part of Jianwen Community's AI Learning section, with additional links from the homepage and Products. Browsing does not require an account.

本仓库的 `data/events.json` 是案例数据源；README、时间线和领域文档由脚本生成。健文社区使用随站点部署的版本快照，仓库提交不会直接改动已经上线的数据。
This repository owns the event data and generated documentation. The community website serves a deployed snapshot; a commit here does not directly change the live website.

维护者在[社区网站仓库](https://github.com/SmallHorseBrother/jianwen-community)运行 `node scripts/sync-ai-miracles.mjs --write`，先校验上游数据，再更新案例、来源版本和许可说明；检查并提交这些改动后，沿用网站现有部署流程发布。可用 `--ref <commit-sha>` 固定来源版本；不带 `--write` 时仅检查，不修改文件。
Maintainers run `node scripts/sync-ai-miracles.mjs --write` in the community repository, review and commit the validated snapshot, then publish through the existing website deployment. Use `--ref <commit-sha>` to pin a revision, or omit `--write` for a read-only check.

本仓库保留可独立运行的静态页面。GitHub Pages 仅在仓库管理员启用后作为可选部署；旧 Pages 地址目前不是正式网站入口。
The standalone static page is retained. GitHub Pages is optional and only deploys when enabled by a repository administrator; its former address is not the canonical public website.

发现遗漏或错误？欢迎[提交 Issue](https://github.com/tzhu40816-ai/ai-miriacles/issues/new)。Spotted a gap or an error? [Open an issue](https://github.com/tzhu40816-ai/ai-miriacles/issues/new).

## 许可 / License

代码 MIT；数据（`data/`）CC BY 4.0。Code MIT; data CC BY 4.0.
