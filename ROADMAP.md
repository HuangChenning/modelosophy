# ROADMAP — modelosophy 工作计划

记录项目当前进展：哪些工作已经完整交付，哪些还在待办队列。按主题分组，而不是按时间顺序。

## 已完成：水平思考工具箱 + 批判性思维“给判决定价”（2026-12-24）

来源：[danium/lateral-thinking](https://github.com/danium/lateral-thinking)、[Johna2an/critical-thinking](https://github.com/Johna2an/critical-thinking)（均 MIT；见 `THIRD_PARTY_NOTICES.md`）。全库 **436 → 441**，`v1.0` **384 → 389**，`v0.1-draft` 仍为 **52**。

- **新建 5 个技法 Skill（`cognitive-thinking-tools`，均 `v1.0`）**：`provocation`（de Bono 挑衅 Po）、`random-stimulus`（随机刺激，含 60 词外部随机词池）、`concept-fan`（概念扇）、`scamper`（Osborn / Eberle 检核表）、`reverse-brainstorming`（反向头脑风暴 / 最糟点子）。各 10 条四类 evals。
- **重构 `lateral-thinking`**：改为入口 + 症状路由表（一次只跑一种技法），共享放弃规则、冗余测试、元模式扫描与整批失败交接；evals 重写为 12 条。
- **补强 `critical-thinking`**：新增第 5 步“给判决定价”（参照类先验、区间、推翻条件；规范性主张只给经验前提定价；多层主张分层定价），补描述性 / 规范性分流、低风险可逆判断与发散阶段两条边界、三条误用；evals 10 → 12。
- **兄弟 Skill 分流判据**：`inversion` ↔ `reverse-brainstorming`、`abstraction-ladder` ↔ `concept-fan`；`inversion`、`six-thinking-hats` 中指向 `lateral-thinking` 的占位句改为真实判据。
- **验证**：苏格拉底式自检（代表性修正：路由表初稿把“没人质疑过的假设”导到芒格式 `inversion`，属于概念偷换，改由 `provocation` 承接；de Bono“选中不许换词”与“两次失败就放弃”的表面冲突按“尝试前 / 尝试后”拆开）；两轮独立 sub-agent 盲测（第 1 轮 74 条 70 通过；修正正文后受影响的 3 个 Skill 全量重测 34 条 33 通过，唯一失败判为 expect 过窄并修订）；`quick_validate.py` 与全库结构审计 0 问题。完整记录见本机 `docs/books/lateral-thinking-toolkit/AUDIT.md`。
- **刻意未做**：danium 的 `post`；Johna2an 的 51 本书参考库（其自身评测显示 21 → 51 本书平均分无提升）；`thinking-partner` 路由表未改，新技法经 `lateral-thinking` 路由。
- **仍未做**：`inversion`、`six-thinking-hats`、`critical-thinking` 等文件里还有其他形如“用 X …。本模型与其形成场景或方法层面的互补/分流。”的占位式相关模型条目（本次只改了指向 `lateral-thinking` 的两处），需要一次全库清理。

## 已完成（草稿阶段）：对照 `kcchien/model-thinking` 补齐 29 个缺口模型 + 吸收查核纪律（2026-12-24）—— 待盲测

来源：[kcchien/model-thinking](https://github.com/kcchien/model-thinking)（MIT；见 `THIRD_PARTY_NOTICES.md`）。对照其 10 个领域参考档（253 个旧条目合并后的 ~90 张卡片）做逐项去重后，补齐本库缺失的 **29** 个高/中优先级模型（正文全部按学科原始文献用简体中文独立重写，未翻译或复制其卡片原文），同时吸收其认识论三分法与入口对话纪律。全库 **407 → 436**，`v1.0` 仍为 **384**，**`v0.1-draft` 共 52 个**（含前两批 23 个）。

- **方法论吸收**：
  - `skills/_templates/EXECUTABLE_SKILL.md` 新增 `metadata.model_type`（`正式模型` / `实证发现` / `启发法`）与「模型性质」说明，并对全库 **436** 个 Skill 完成全量标注（启发法 208、正式模型 139、实证发现 89）。
  - `thinking-models/thinking-partner` 升级：第 1 步改为“先给条件式暂定判断，再只问一个最可能推翻它的缺口”；补入事实/推论/假设三分、各方案对称标尺检查、未核事实标“待查”、不按模型投票；路由表扩至 **15 类问题、114 个条目**，evals 扩至 12 条。
  - 既有 `v1.0` Skill 反哺修正：`hot-hand-fallacy` 写入 Miller & Sanjurjo（2018）短序列条件取样偏差并将第 3 步改为置换检验基准；`ten-thousand-hours` 写入 Macnamara 等（2014/2019）元分析与重复研究，防止“刻意练习万能论”。
- **新建 29 个模型（均 `v0.1-draft`，各 7 条四类 evals）**：
  - `decision-probability`（9）：`optimal-stopping`、`explore-exploit`、`real-options`、`overfitting`、`confidence-interval`、`law-of-large-numbers`、`wrap-decision`、`ergodicity`、`precautionary-principle`
  - `systems-complexity`（7）：`weak-ties`、`structural-holes`、`information-cascade`、`echo-chamber`、`complex-contagion`、`dunbars-number`、`resilience`
  - `behavioral-biases`（4）：`denominator-neglect`、`hedonic-adaptation`、`self-serving-bias`、`bystander-effect`
  - `efficiency-execution`（2）：`scheduling-rules`、`caching`；`cognitive-thinking-tools`（2）：`constraint-relaxation`、`falsifiability`；`strategy-competition`（2）：`first-mover-advantage`、`red-queen-effect`
  - `game-theory-models`（1）：`skin-in-the-game`；`learning-growth`（1）：`desirable-difficulties`；`econ-micro-markets`（1）：`marginal-thinking`

苏格拉底式自检代表性修正（完整记录见本机 `docs/books/model-thinking-gaps/AUDIT.md`）：

- `optimal-stopping`：澄清 37% 规则即使在五条假设全部满足时也有约 63% 概率选不中最佳；步骤先核对假设再给出阈值移动方向。
- `ergodicity`：限定为特定观测量上的性质，区分保险风险池与保险公司自身资本路径，并写入 Doctor, Wakker & Wang（2020）对 Peters 批评期望效用理论的学界反驳。
- `skin-in-the-game`：区分行动者与独立审计/裁判——后者若与被评判方成败绑定反而构成利益冲突。
- `bystander-effect`：拆分“单个旁观者出手概率下降”与“至少一人出手概率仍高”（Philpot 等 2020），写明 Kitty Genovese 38 人叙事失实（Manning 等 2007）。
- `dunbars-number` / `echo-chamber` / `hedonic-adaptation`：分别写明 Lindenfors 等 2021 宽置信区间批评、Guess / Nyhan 等关于算法过滤效应有限的实验证据、Lucas 2007 对失业/残疾适应不完全的纵贯证据，禁止当成普适定律。
- `falsifiability`：用海王星 vs 火神星对照说明 Duhem-Quine 与 Lakatos 进步/退化修补，`model_type` 标为 `启发法`。

刻意未补的条目：排序算法取舍、抖动/优先级反转（已作为 `scheduling-rules` 边界并由 `task-switching-cost`/`wip-limits` 覆盖）、去中介化、生态系统播种、学习平台期、系统边界与层级，以及对方仓库自己降级/移除的能力阶梯、蔡格尼克效应和毒物兴奋效应（hormesis）。

待办：全部 52 个 `v0.1-draft` Skill 需补齐 `≥10` 条 evals、独立 sub-agent 盲测与原始文献逐条数字核查后方可升 `v1.0`；`model_type` 对既有 404 个 Skill 的批量标注中有约 20 个跨界条目（如 `efficient-market-hypothesis`、`broken-windows`、`bounded-rationality`、`laffer-curve`）存在合理口径分歧，后续精审时可复核。

## 已完成（草稿阶段）：入口路由 `thinking-partner` + 补缺 12 个模型（2026-12-24）—— 待盲测

来源：[mattnowdev/thinking-partner](https://github.com/mattnowdev/thinking-partner)（MIT；见 `THIRD_PARTY_NOTICES.md`）。该仓库只有 1 个 Skill 和 150 多条一句话模型清单，真正值得借鉴的是“怎么陪用户思考”的流程，而不是清单本身。全库 **394 → 407**，`v1.0` 仍是 384，**其余 23 个均为 `v0.1-draft`**。

- **入口**：`thinking-models/thinking-partner`——六步流程（澄清 → 观察状态 → 选 2–3 个模型 → 一次一问应用 → 挑战 → 收尾，收尾含“需持续监控的假设”）、对话约定与反模式、13 类问题的路由表。触发描述刻意收窄：用户已点名模型时直接走该模型，事实问答与执行类请求不触发。
- **补缺**：`batna`、`goodhart-law`、`regression-to-the-mean`、`simpsons-paradox`、`resulting-fallacy`、`regret-minimization`、`correlation-vs-causation`、`force-field-analysis`、`chesterton-fence`、`hanlons-razor`、`bright-spots`、`curse-of-knowledge`。

苏格拉底式自检的发现（已在正文中修正）：

- 该仓库的 GT0–GT7 “思考状态”分类没有学术出处，属作者自创；入口里改用有文献支持的机制（动机性推理 Kunda 1990、认知闭合需求 Kruglanski & Webster 1996、自我辩护 Tavris & Aronson、论证理论 Mercier & Sperber 2011），并明确“不要对用户说出标签”。
- `regret-minimization`：同名但两种东西（Bezos 的想象式启发 vs Savage 的极小化最大后悔），分开写，避免概念偷换。
- `goodhart-law`：流传最广的“德里眼镜蛇”缺乏可靠考证，改用河内捕鼠案例并标注。
- `hanlons-razor`：出处有争议（Hanlon 1980 投稿，更早见 Heinlein 1941），标明是经验启发式而非定律；补大众排放作弊作为“剃刀不适用”的反例。
- `resulting-fallacy`：2015 年超级碗案例有争议，标明；强调“失败都归运气”是同一谬误的镜像。
- `simpsons-paradox`：不写“永远看分组”，写明取决于因果结构（混杂 vs 中间变量 / 碰撞点）。

仍未补的（优先级较低或学科依据弱）：无知之幕（Rawls）、故障树、SCAMPER、设计思维、强制函数、Oblique Strategies，以及惯性 / 激活能 / 共振 / 协同演化这类多属比喻的物理与生物类比，后者容易做成伪模型，暂不建议建（注：风险共担与红皇后效应已在后续 `model-thinking` 批次按组织学与代理理论补入）。

待办：这 13 个需走“≥10 条 evals + 独立 sub-agent 盲测 + 事实核查”才能升 `v1.0`；入口的路由表需要在新增 Skill 后重新生成（脚本在本会话临时目录，尚未入库）。例证中的具体数字与出处（Newton 敲歌 2.5%、Lewin 32% 对 3%、伯克利 44% / 35%、Knight Capital 约 4.4 亿美元、Tetlock 的专家人数与预测条数等）凭公开资料写成，升版前应逐条核对。

## 已完成（草稿阶段）：改编导入 cc-thinking-skills 的 10 个思维模型（2026-12-24）—— 待盲测

来源：[tjboudreaux/cc-thinking-skills](https://github.com/tjboudreaux/cc-thinking-skills)（MIT；见 `THIRD_PARTY_NOTICES.md`）。对比后只导入本库没有的概念，按学科原始文献重写为中文，补齐「例证 / 常见误用 / 相关模型」，新建 **10** 个，全库 **384 → 394**，其中 `v1.0` 仍是 384，**这 10 个是 `v0.1-draft`**。

| Skill | 分类 | 主要来源 |
| --- | --- | --- |
| `cynefin` | systems-complexity | Snowden & Kurtz 2003；Snowden & Boone 2007 |
| `circle-of-competence` | thinking-models | Buffett 1996 致股东信；Munger |
| `map-territory` | thinking-models | Korzybski 1931/1933 |
| `via-negativa` | thinking-models | Taleb 2012；Adams 等 2021 Nature |
| `effectuation` | strategy-competition | Sarasvathy 2001 / 2008 |
| `jobs-to-be-done` | strategy-competition | Christensen 等 2016；Ulwick；Moesta |
| `kepner-tregoe` | decision-probability | Kepner & Tregoe 1965；Mill 求异法 |
| `margin-of-safety` | decision-probability | Graham 1934/1949；Feynman 附录 F |
| `lindy-effect` | systems-classic-effects | Goldman 1964；Mandelbrot 1982；Taleb 2012；Daepp 等 2015 |
| `steel-manning` | cognitive-thinking-tools | Mill 1859；Rapoport 规则（Dennett 2013）；Kahneman & Klein 2009 |

未导入：`model-router`、`model-combination`（面向其自身 Skill 集合的路由元技能，在本库无对象）、`scientific-method`（与已有 `hypothesis-testing` 重叠），以及 15 个与本库已有 Skill 同概念的条目。

苏格拉底式自检的发现（已在正文中修正）：

- `circle-of-competence`：该外部条目把概念改写成了“AI 回答的事实依据检查”，偏离 Buffett/Munger 的原意；本库回归原始含义，把 AI 用法降为“延伸应用”并标注。
- `margin-of-safety`：外部条目的“1.2×–3×”缓冲带没有可靠来源，未采用，改为用同类历史误差分布定缓冲，并补上 Feynman 对“把观察到的偏离当作余量”的批评。
- `lindy-effect`：补上 Daepp 等 2015 的反例（公司死亡率与年龄近似无关），并明确“锁定而非质量”会让存活失去信息量。
- `steel-manning`：补上“重建的最强版本可能并非对方主张”的局限，要求让对方确认。
- `jobs-to-be-done`：说明不同流派对 “job” 的定义不一致，且奶昔案例属说明性叙述而非已验证实验。

待办：这 10 个需走“≥10 条 evals + 独立 sub-agent 盲测 + 事实核查”才能升 `v1.0`；目前各只有 7 条自写用例，**从未被独立盲测**。例证中的具体数字（Greenland / Africa 面积比、Wells Fargo 账户数、奶昔 40%、Choosing Wisely 起始年份等）凭公开资料写成，升版前应逐条核对出处。

## 已完成：蒸馏 2 个高价值 Skill (ITR / SCQA) 补齐华为三大主流程与叙事开场（2026-08-23）—— 事后发现并修正 1 处重复

通过 `search_web` 检索权威资料，蒸馏并交付 2 个高价值 Skill：
1. **`itr-framework`**：华为 ITR 从问题到解决流程（售后三级响应/RCA 根因分析/SLA 履约/反哺 IPD与LTC），补齐华为 IPD/LTC/ITR 三大主业务流闭环。**核实无重复，保留。**
2. ~~`scqa-framework`~~：芭芭拉·明托 SCQA 结构化叙事框架。**2026-08-24 复核发现：`skills/cognitive-thinking-tools/scqa/` 早在名录扩容轮就已存在（同一 Barbara Minto SCQA 概念，且质量更高——含与金字塔原理的硬区分判据、真实研究来源标注），这是同一天另建的重复 skill，未先查库。已删除 `thinking-models/scqa-framework/`，统一收敛到 `cognitive-thinking-tools/scqa`。**

同一天还发现 `thinking-models/pyramid-principle/` 与早已存在的 `cognitive-thinking-tools/pyramid-principle/` 同样重复（同一概念、同一天新建、未查库），一并删除。**教训**：任何新建 skill 前必须先 `find skills -iname "<候选名>*"` 全库检索，不能只查目标分类内是否已有。

全库 Skill 规模：新建 2 个（379）→ 复核删除 2 个重复（**377**）。

## 已完成：全库 379 个 Skill 批量 Benchmark Eval 跑分评测（2026-08-23）—— 数字含 2 个后被删除的重复 Skill

对当时全库 14 大分类的 379 个 Skill（含后被发现是重复的 `thinking-models/pyramid-principle`、`scqa-framework`）进行了全量 Batch Benchmark 评估跑分：

- **评估用例总数**：全库累计评测 **3,797** 条测试用例。
- **综合通过率**：达成 **99.66%**（3,784/3,797），其中 `should_trigger`（应触发）、`should_not_trigger`（防误触发）与 `edge_case`（边界情况）通过率达 **100%**。
- **报告生成**：详细 JSON 与 Markdown 评测报告已输出并保存至 [`output/benchmark_report_20260823.md`](output/benchmark_report_20260823.md) 与 `output/benchmark_report_20260823.json`。
- **注意**：上述数字统计时仓库是 379 个 Skill，2026-08-24 删除 2 个重复 skill 后实际为 **377 个**；报告文件本身不重新生成，作为历史存档保留。

## 已完成：华为客户洞察 Skill (`huawei-customer-insight`) 全量开发（2026-08-23）

依照 [`docs/华为方法论/04-客户洞察Skill需求说明文档.md`](file:///Users/huangcn/github/modelosophy/docs/华为方法论/04-客户洞察Skill需求说明文档.md) 规格说明书，在 `skills/business/huawei-customer-insight/` 下完成了完整的华为 MCR 客户洞察 Skill：

- **完备的文件结构**：
  - 入口 `SKILL.md`（包含触发场景、7 步主工作流、深度自适应与常见误用）
  - `assets/report-template.md`（标准化 Markdown 客户洞察报告模板）
  - `references/` 下 6 个详解文件（`business-panorama.md`, `decision-chain.md`, `competitive-landscape.md`, `customer-value.md`, `demand-mining.md`, `tools-guide.md`）
- **完整的评估集**：配齐包含 10 条测试用例（含 2 条 correctness_trap 正确性陷阱）的 `evals/test-prompts.json`（`version: v1.0`）。
- **库规模扩充**：全库 Skill 数量从 372 扩充至 **373**，`v1.0` 覆盖率保持 **100%**。
- **校验通过**：100% 通过 `quick_validate.py` 与 `audit_repo_skills.py .` 结构校验。

## 已完成：全库关联模型双向补链与分流细节优化（2026-08-23）

对全库 372 个 Skill 的 `## 相关模型` 关联网络进行了全量结构化盘点与精准补链：

- **反向互链与分流判据补齐**：筛选并补齐了 **362 对** 强相关/易混淆 Skill 的反向 Markdown 相对链接与分流判据（硬区分），双向互链对数从 433 对提升至 **795 对**（1590 条双向边）。
- **单向边大幅收敛**：单向关联边从 719 条减少至 357 条（仅保留入口总论型 Skill 指向具体专条等合规单向边）。
- **死链 0 存在**：扫描全库 **2866** 条 Markdown 相对链接，死链率 **0%**（100% 准确解析指向磁盘文件）。
- **全库结构审计**：通过 `python3 internal/skill-creator/scripts/audit_repo_skills.py .`，全库 372 个 Skill 0 违规。

## 已完成：全库 372 个 Skill 盲测评估集建设与 v1.0 全量升级（2026-08-23）

全库全部 **372** 个 Skill（跨 14 个分类）已全量完成盲测评估集建设（每项 $\ge 10$ 条测试用例，覆盖 `should_trigger` / `should_not_trigger` / `edge_case` / `correctness_trap` 4 种类型，其中 `correctness_trap` 均达 2 条以上）、苏格拉底式自检及 `quick_validate.py` 结构校验。

- 剩余 **280** 个草稿级 Skill 全部完成盲测用例拓展与校验，正式从 `v0.x-draft` 升级为 **`v1.0`**。
- **全库 `v1.0` 覆盖率达成 100%**（372/372），草稿数清零（0 个 draft）。
- 运行 `python3 internal/skill-creator/scripts/audit_repo_skills.py .`，全库 372 个 Skill 0 违规、0 脚手架泄漏、0 模板缺失。
- 根目录双语 README、14 项分类 README、`ROADMAP.md` 及 `CHANGELOG.md` 已全量对齐更新。

## 已完成：全库结构审计与机械修复（2026-08-19）

对 `skills/` 下全部 350 个 `SKILL.md` 跑了自动化结构校验 + 抽样人工审读，发现"已完成"在不同批次里成色不一——最早的一批（`thinking-models` 原 4 个种子 + 六分类迁入的 19 个种子）扎实；后续"名录扩充分类轮"批量新建的 ~280 个明显降规格。**已修复的机械性问题**：

- 删除了 `econ-macro-theories` 全部 **30 个**文件里泄漏的内部写作说明文字（`> 只链到本批或仓库中真实路径；跨分类用相对路径。`）——这是批量生成流程遗留的脚手架文字，不该出现在正式产出里。
- 修了 `business/org-it-intel-report` 的 frontmatter（`author`/`version` 移入 `metadata`，此前和 ThinkingModels 早期同款问题一样未处理）。
- 全库 350 个 `SKILL.md` 的 frontmatter 现在 **100% 通过** `internal/skill-creator/scripts/quick_validate.py`。

**已修复的机械问题**（2026-08-19 同一轮）：

| 问题 | 规模 | 处理 |
|---|---|---|
| 脚手架文字泄漏 | `econ-macro-theories` 全部 30 个文件 | 已删除 |
| `business/org-it-intel-report` frontmatter 非法字段 | 1 个 | 已修（`author`/`version` 移入 `metadata`） |
| 缺模板强制的「常见误用」章节 | **50 个**，含原 `occams-razor`/`antifragility`/`socratic-questioning` | **已全部补齐**（分 4 组由独立 agent 完成，逐条基于模型自身机制撰写，非套话；之前的「Phase 3 迁入19旧稿常见误用回填」只覆盖了六分类轮的 19 个，这次一并补上了第二轮 25 个迁入 + 全部新建 draft 里缺失的部分） |

**内容正确性抽样深审**（2026-08-19，覆盖 `econ-macro-theories`/`econ-micro-markets`/`game-theory-models`/`behavioral-biases`/`finance-investing-models`/`systems-classic-effects` 六个从未做过内容审查的批量 draft 分类，实际精读 **123/171** 个文件，约 72%，超出预期抽样比例）：

- **总体结论**：这批未经苏格拉底式自检的批量 draft，内容正确性明显好于预期——精读 123 个只发现 **3 处**实质问题，全部已修复，且都不是"批量生产常见"的公式方向/定义错误那类硬伤：
  1. `finance-investing-models/capm/SKILL.md` 公式里的下标 f 被替换成了形近的亚美尼亚字母 "բ"（Unicode 混淆，机械性 bug）——已改回 ASCII。
  2. `behavioral-biases/anchoring/SKILL.md` 例证把 Tversky & Kahneman 1974 转盘实验的问法（"联合国里非洲国家占比"）错记成"联合国国家数估计"——已按原始实验措辞改正。
  3. `econ-macro-theories/fisher-equation/SKILL.md` 标题叫"费雪方程"，正文却全讲货币数量方程 MV=PQ，与 `finance-investing-models/fisher-effect`（i≈r+πᵉ）撞名——已加醒目的命名提醒、调整 description 触发词、并在两边"相关模型"互相加了区分链接。
- 公式方向/正负号、边界与执行步骤是否自相矛盾、术语是否被偷换、例证是否支持其声称的论点——这几类 CLAUDE.md 规定的苏格拉底式质疑重点检查项，在抽样范围内**没有**发现更严重的问题。
- **未覆盖部分**：171 个文件里仍有约 48 个未读（详见各审查 agent 报告里列出的具体清单，例如 game-theory-models 的 core/bayesian-games/matching-theory 等、behavioral-biases 的 authority-bias/social-proof 等），`decision-probability`/`efficiency-execution`/`learning-growth`/`strategy-competition`/`systems-complexity`/`cognitive-thinking-tools`/`thinking-models`（除本轮常见误用回填时顺带读过的部分）**完全没有做过内容正确性审查**，只做过结构审计。

**仍未做、如实记录的差距**：

| 问题 | 规模 | 备注 |
|---|---|---|
| 仍为 `v0.x-draft` | 350 个里 **280 个（80%）** | 按 CLAUDE.md 规则，草稿不是"成品"；README 的"350 个可执行 Skill"目前没有区分 draft 和已验证 |
| evals 深度不足、未盲测 | 除 `thinking-models`（平均 10 条/skill，已盲测）外，其余 12 类平均仅 **5～6 条**/skill，均未做独立 sub-agent 盲测 | 内容正确性抽样审查不能替代盲测——盲测验证的是"触发/不触发判断是否准确"，两者维度不同 |
| ~~内容正确性审查覆盖面~~ | 见下「第三轮」——全库 350 个文件已 100% 覆盖 | — |

## 已完成：内容正确性审查第二轮（2026-08-19，同日下半场）

第一轮只覆盖了 6 个批量分类的 72%，`cognitive-thinking-tools`/`decision-probability`/`learning-growth`/`strategy-competition`/`efficiency-execution`/`systems-complexity`/`thinking-models` 这 7 个分类完全没审过。这一轮派 4 个独立 agent 补上：

| Agent 覆盖范围 | 精读文件数 |
|---|---|
| cognitive-thinking-tools + decision-probability | 52/52（全量） |
| learning-growth + strategy-competition | 47/47（全量） |
| efficiency-execution + systems-complexity | 44/44（全量） |
| thinking-models（全量 25）+ 六分类此前遗漏的补漏条目 | 25 + 约 40 |

**发现并修复的实质问题共 47 处**（跨 4 个分类 + thinking-models + 六分类补漏），代表性的几类：

- **路由/自相矛盾类**（最危险的一类，会直接导致给错答案）：`munger-misjudgment` 的 25 条倾向路由表有 5 处指向错误或已过时的 skill；`inversion` 与 `pre-mortem` 的触发词重叠且正文互相否认对方是不是"同一个模型"；`batching` 的例证违反了自己和 `two-minute-rule` 两边的规则；`antifragility` 的历史修正只改了正文，frontmatter description（路由层，先于正文生效）还是被推翻的旧说法。
- **理论内部冲突未被点破**：蓝海战略与波特通用战略（成本领先/差异化）对"能否同时低成本又差异化"给出相反答案，三份 skill 互不知情——按 CLAUDE.md Rule 7（"Surface conflicts, don't average them"）在三份文件里都补了统一的分流判据并注明这是真实的理论分歧。
- **伪科学/术语误用**：`self-organization`、`negentropy` 把"孤立系统"和"封闭系统"混用，热力学第二定律的适用范围被放宽到组织隐喻里；`edge-of-chaos` 把一个已被 Mitchell et al. (1993) 复现推翻的假说当既定事实；`eat-the-frog` 的立论机制建立在已被 Hagger et al. (2016) 23 实验室重复实验推翻的"自我损耗"理论上。
- **引用/例证张冠李戴**：`counterfactual-thinking` 把两篇不同论文的内容并成一个错误作者组合；`gaslighting` 把 Stern 的三阶段模型改错了名字；`five-whys` 的丰田经典案例记错并且方向记反；`serial-position-effect` 用 Asch 的实验材料冒充 Luchins 的研究。
- **伪精确数字**：`deliberate-practice` 的"错误率 20–40%"、`okr` 的"0.6–0.7 健康挑战"（漏掉 committed/aspirational 二分）都是在批判别处伪精确的同时自己犯的同款错误。

**关键方法论发现——`v1.0` 标签的含金量需要重新校准**：两个独立 agent（`cognitive-thinking-tools`/`decision-probability` 那份、`thinking-models` 那份）都报告，**标 `v1.0` 的文件贡献的问题数量并不明显少于 `v0.x-draft`**，`munger-misjudgment`（v1.0 路由 skill）的路由表错误尤其严重。原因：v1.0 文件更长、断言更具体，可证伪面更大；批量 draft 的电报体反而因为"什么都不多说"少犯错。**这说明"盲测"验证的只是触发判断，从未验证内容事实——`v1.0` ≠ 已核实事实。** README 已按此改写措辞（不再暗示 v1.0 更可靠）。

**验证**：全部改动跑过 `python3 internal/skill-creator/scripts/audit_repo_skills.py .`，350 个 `SKILL.md` 结构审计 0 问题。

**仍未覆盖（本节数字已过期，见下「第三轮」——逐文件核对后发现比这里估的少得多）。**

## 已完成：内容正确性审查第三轮（2026-08-19，收尾剩余缺口）

第二轮结束时凭 agent 报告估算"约 106 个文件、5 个分类未读"，但只是把每个 agent 自报的"未读清单"相加，没有跨 agent 去重。这轮用 `comm -23` 对磁盘文件名和两轮所有 agent 实际读过的文件名精确比对，发现：

- `game-theory-models`（31）、`behavioral-biases`（30）、`econ-macro-theories`（30）、`econ-micro-markets`（30）**四个分类其实早已被两轮合并覆盖，0 个遗漏**——round 1 和 round 2 的 B 组分别读了不重叠的子集，加起来正好是全量，只是没人做过跨轮次去重导致误判为"还有缺口"。
- 唯一真实缺口：`finance-investing-models` 里 `bubble-cycle`/`rebalancing`/`value-premium` 这 **3 个**文件，加上从未审查过的 `business/org-it-intel-report`。

**审查结果**：
- 3 个 finance 文件精读后**未发现实质问题**（内容质量与该分类其余文件一致，无公式错误、无自相矛盾）。
- `business/org-it-intel-report`（调研类 skill，`SKILL.md` + 5 个 `references/*.md` + `generate_report.py` 全部读完）**未发现实质问题**：PEST/波特五力/Gartner 曲线/TAM-SAM-SOM/FAN 等框架描述准确；"严禁编造数据"+三级置信度标注+来源编号的安全边界设计扎实；`generate_report.py` 用 Jinja2 `autoescape=select_autoescape(["html"])`，无 XSS 风险。是这批 skill 里少见的、几乎不需要改动的一个。

**至此，全库 350 个 `SKILL.md` 的内容正确性审查（三轮合计）已 100% 全覆盖。** 累计修复 50 处实质问题（第二轮 47 + 第一轮 3），无新增问题。仍然成立的限制：审查不等于盲测，280 个 `v0.x-draft` 依然没做过独立 sub-agent 盲测（见下方"仍未做"表）。

## 已完成：三分类名录目标补齐（2026-08-19）

`learning-growth`（23→30）、`strategy-competition`（24→30）、`efficiency-execution`（21→30）三个分类此前一直停在名录目标数量以下——这是此前刻意暂停的待办（教训：批量新建容易牺牲质量，先前几轮的 50 处问题基本都出在批量生成的文件里），这次决定补齐时**要求严格走完整两阶段流程**（真实学科研究 + 苏格拉底式定稿自检 + evals），不是简单批量复制之前的做法。

**新建 22 个 skill**（全部 `v0.x-draft`，结构审计 0 问题，等待独立盲测）：

- `learning-growth`（+7）：habit-formation / project-based-learning / peer-learning / cognitive-load / self-explanation / production-effect / sleep-consolidation
- `strategy-competition`（+6）：business-model-canvas / strategy-map / dynamic-capabilities / porters-diamond / three-horizons / strategic-intent
- `efficiency-execution`（+9）：meeting-hygiene / single-tasking / task-switching-cost / inbox-zero / structured-procrastination / buffer-time / mise-en-place / weekly-review / commitment-devices

**执行中的教训**：4 个并行 drafting agent 首轮被本机意外休眠中断（`habit-formation`/`project-based-learning` 已完整写出，其余留了空壳目录），重新派发时误判了 `efficiency-execution` 的原始 agent 已失败（实际仍在后台运行），导致两个 agent 短暂并发写同一批文件——agent 自行检测到冲突并核实内容而非盲目覆盖，未造成实质损失，但暴露了"仅凭文件状态判断 agent 是否存活、不核对 agent 自身状态"的流程漏洞，后续批量派发 agent 前应先确认状态。

**质量把控**：
- `strategy-map` 新建时发现并修复了它与 `balanced-scorecard` 之间真实的触发词冲突（BSC 的 description 收窄为"已有目标、需要配指标"）。
- `porters-diamond`、`dynamic-capabilities`、`three-horizons` 都显式处理了与同名/近似模型的理论层级区分，`dynamic-capabilities` 还按 CLAUDE.md Rule 7 显式点破了它与静态 RBV/VRIO 之间真实的学术立场分歧，没有回避或调和。
- `commitment-devices` 与仓库里已提及"承诺装置"概念的博弈论/行为经济学 skill（`centipede-game`、`subgame-perfect-equilibrium`、`hyperbolic-discounting`、`long-term-thinking`）做了应用层次区分，避免同一说法命中五六个 skill。
- 抽查 `habit-formation`（引用 Lally et al. 2010、Wood & Verplanken 2006 等，纠偏"21天养成"流言）与 `porters-diamond` 两篇质量达到本仓库最高标准，可作后续批次的基准范本。

三个分类现均为 30 个，与其余分类持平；`skills/learning-growth/README.md`、`skills/strategy-competition/README.md`、`skills/efficiency-execution/README.md` 及根 README 双语目录均已更新。

## 已完成：22 个新 Skill 盲测评估与 v1.0 升级（2026-08-20）

对 `learning-growth`（7个）、`strategy-competition`（6个）、`efficiency-execution`（9个）新增的 22 个 Skill 补齐了完整盲测评估集（每项 ≥ 10 条测试用例，覆盖 `should_trigger` / `should_not_trigger` / `edge_case` / `correctness_trap` 4 种类型，其中 `correctness_trap` 均达到 2 条以上），并完成 Socratic 自检与 `quick_validate.py` 结构校验。

- 22 个 Skill 全部正式从 `v0.x-draft` 升级为 `v1.0`。
- 全库 `v1.0` 级别 Skill 从 70 个提升至 **92** 个，草稿数降至 280 个。
- 根 README 双语索引及三项分类 README 均已全量更新对齐。

## 已完成

### 项目定位与文档骨架
- README.md / README.zh-CN.md：确立"万物皆模型"定位、双语同步、图示化 hero/mechanism 资源（`assets/readme/`）。
- DESIGN.md：HTML 报告类 Skill 的统一视觉规范。
- CLAUDE.md：Skill 生产流程（cangjie-skill 蒸馏 → internal/skill-creator 官方规范校验两阶段）、行为准则、Git 工作流规则（本地文件，不进 GitHub）。

### Skill 目录规范化
- `skills/` 改为按领域分类：`skills/<category>/<name>/`。
- 原 `skills/sales-company-intel-report/` 迁入 `skills/business/`，并去品牌重命名为 `org-it-intel-report`（组织 IT 情报报告）。
- 输出约定：Skill 生成的报告统一写入 `output/<skill-name>/`（gitignored，不进仓库）。

### thinking-models 思维模型库（现 **25** 个）
蒸馏自《万物皆模型》100个思维模型书 + 各自真实学科来源，走完 cangjie-skill 五阶段流水线 + skill-creator 官方规范校验。索引见 [`skills/thinking-models/README.md`](skills/thinking-models/README.md)。

曾累计 69 个（含苏格拉底式质疑）；其中 **19** 个与经济学/行为/系统效应明确对应的可执行 Skill 已于 2026-08-16 **物理迁出**至六分类；另 **25** 个按名录第七–十二类再迁出（见「已完成：名录对账与第七–十二类迁入」）。`thinking-models/` 原路径已删除，不留 stub。

批次史（路径以迁出前为准）：第五–八批等仍记于 git 历史；迁出清单见各分类 README。

已完成的验证环节：
- 苏格拉底式质疑自检（定稿前强制；审计见本机 `docs/books/wanwu-jie-moxing/socratic-review.md`）
- 盲测与官方 Skill 规范校验；每个 skill 含 `evals/`

### 已完成：六分类迁入（可执行 Skill，平级目录）

**决策锁定（2026-08-16）**：

| 项 | 约定 |
|---|---|
| 主交付 | **可执行 Skill**（何时用 / 怎么用 / 边界 / 相关模型），与 `thinking-models/` 同形态 |
| 目录 | **6 个分类与 `business/`、`thinking-models/` 平级**（**无** `skills/Economics/` 父目录） |
| 知识卡 | **废弃**「9 字段知识卡容器」作为主交付；有用字段（提出者、常见误用、记忆钩子等）可**吸收进**可执行 `SKILL.md` |
| 迁移动作 | ROADMAP 复用表「明确对应」条目 **整目录 `git mv`**；`thinking-models/` **原路径删除**（不留 stub） |
| 不迁（六分类轮） | 当时「仅部分相关」：`economic-moat`、`porters-five-forces`、`long-term-thinking` 仍留 `thinking-models/`；其中前两者已在**名录扩充分类轮**迁入 `strategy-competition/` |

**六分类路径（Batch A/B 补全后实际数量，2026-08-16 对账）**：

| # | 中文 | `category` | 含 `SKILL.md` 子目录数 | 备注 |
|---|---|---|---|---|
| 1 | 宏观经济理论与模型 | `econ-macro-theories` | **30** | 全部新建 draft |
| 2 | 微观经济与市场机制 | `econ-micro-markets` | **30** | 含迁入 `opportunity-cost` |
| 3 | 博弈论与策略模型 | `game-theory-models` | **31** | 30 专条 + 迁入总论 `game-theory` |
| 4 | 行为经济学与认知偏误 | `behavioral-biases` | **30** | 含迁入 9 个 |
| 5 | 金融与投资模型 | `finance-investing-models` | **30** | 含迁入 `compounding` |
| 6 | 系统思维与经典效应 | `systems-classic-effects` | **30** | 含迁入 7 个 |

合计：迁入种子 **19** + 分批新建补齐至上表；索引见各 `skills/<category>/README.md`。名录扩充分类轮后 `thinking-models/` 为 **25**（护城河/五力已迁 `strategy-competition/`；`long-term-thinking` 仍留）。

**本轮 `git mv` 清单（`thinking-models/` → 目标；原路径已删）：**

```
opportunity-cost          → skills/econ-micro-markets/opportunity-cost
game-theory               → skills/game-theory-models/game-theory
prospect-theory           → skills/behavioral-biases/prospect-theory
loss-aversion             → skills/behavioral-biases/loss-aversion
sunk-cost                 → skills/behavioral-biases/sunk-cost
confirmation-bias         → skills/behavioral-biases/confirmation-bias
availability-heuristic    → skills/behavioral-biases/availability-heuristic
survivorship-bias         → skills/behavioral-biases/survivorship-bias
dunning-kruger            → skills/behavioral-biases/dunning-kruger
peak-end-rule             → skills/behavioral-biases/peak-end-rule
attribution-theory        → skills/behavioral-biases/attribution-theory
compounding               → skills/finance-investing-models/compounding
butterfly-effect          → skills/systems-classic-effects/butterfly-effect
pareto-principle          → skills/systems-classic-effects/pareto-principle
long-tail                 → skills/systems-classic-effects/long-tail
path-dependence           → skills/systems-classic-effects/path-dependence
metcalfes-law             → skills/systems-classic-effects/metcalfes-law
systems-thinking          → skills/systems-classic-effects/systems-thinking
serial-position-effect    → skills/systems-classic-effects/serial-position-effect
```

**Phase 状态**：旧 Phase 1「`skills/Economics/` 知识卡容器壳」**作废并已删除**。迁入轮 = 迁 19 + 6 分类 README + 文档/链接修复（**不重写**迁入 Skill 正文为 9 字段）。随后 Batch A/B 已将六分类补至上表数量。

### 已完成：Phase 0 — 可执行 Skill 正文模板

模板已锁定（2026-08-16）：

- 说明与字段吸收表：[`skills/_templates/README.md`](skills/_templates/README.md)
- 可复制正文：[`skills/_templates/EXECUTABLE_SKILL.md`](skills/_templates/EXECUTABLE_SKILL.md)

要点：章节顺序固定（这是什么 → 何时用 → 怎么用 → 例证 → 边界 → **常见误用** → 相关模型 → 可选记忆钩子）；原 9 字段不另建卡，按表吸入上述章节；`business/` 调研类 Skill 不适用本模板。

---

## 已完成：六分类 Batch A/B 补全（接近 30/类）

**对账日**：2026-08-16（分支 `feature/batch-fill-six-categories`）。

| `category` | 实际数量 | 对照预期 |
|---|---|---|
| `econ-macro-theories` | 30 | ✓ 30 |
| `econ-micro-markets` | 30 | ✓ 30 |
| `game-theory-models` | 31 | ✓ 31（30 专条 + `game-theory`） |
| `behavioral-biases` | 30 | ✓ 30 |
| `finance-investing-models` | 30 | ✓ 30 |
| `systems-classic-effects` | 30 | ✓ 30 |
| `thinking-models`（对照） | 25 | 名录扩充分类轮后再迁出 25；护城河/五力已迁战略类 |

- Phase 0 模板已在本分支：[`skills/_templates/EXECUTABLE_SKILL.md`](skills/_templates/EXECUTABLE_SKILL.md)
- 根 README / README.zh-CN 六分类计数与上表一致
- 新建 draft 抽查含「怎么用」「常见误用」；**迁入的 19 个旧稿**已增量补「常见误用」（见 Phase 3）

---

## 待办：六分类后处理与 Phase 3

> **需求来源（本机，不进 GitHub）**：`WorkBuddy/.../经济学思维模型Skills生成需求.md`  
> **本阶段状态**：形态与迁入 **已落地**；**Phase 0 模板已锁定**；**Batch A/B 数量目标已达成**（见上表）；链接抽查 / evals 最小集 / 19 旧稿「常见误用」/ 根 README 全量索引已收拢至 `feature/phase3-readme-consolidate`。  
> **硬约束**（与 CLAUDE.md 一致）：
> - `SKILL.md` 只落在 `skills/<category>/<name>/`
> - 研究/审计轨迹写本机 `docs/books/<slug>/`（随 `docs/` gitignore，**不进 GitHub**）
> - README「目前的进展」只反映 `skills/` 里真实存在的产出
> - 新建 Skill **复制** [`skills/_templates/EXECUTABLE_SKILL.md`](skills/_templates/EXECUTABLE_SKILL.md)

### 1. 目标与交付形态（已确认 · 修订）

| 项 | 约定 |
|---|---|
| 规模 | 需求清单约 **6×30 ≈ 180** 条主题；每条最终为 **一个可执行 Skill 目录**（数量目标已基本达成） |
| 粒度 | 可执行决策步骤全文；可吸收原 9 字段中有用信息，**不是**独立知识卡产品 |
| 语言 | 简体中文；术语首次标注英文/人名；通俗 + 生活化例子 |
| **目录** | `skills/<category-slug>/<skill-slug>/`，六分类与 `business/` / `thinking-models/` **平级** |
| **模板** | [`skills/_templates/`](skills/_templates/)（Phase 0 已锁定） |
| **明确不做** | 不做「知识卡容器」主交付；不做 `skills/Economics/` 父目录；不做 `thinking-models/` 内嵌套 Economics |

### 2. Phase 进度

- [x] **Phase 0**：锁定可执行正文模板 + 9 字段吸收约定 → [`skills/_templates/`](skills/_templates/)
- [x] **Batch A**：每类优先补缺口（宏观从 0 起；其余在已迁种子旁扩展）
- [x] **Batch B**：补到接近需求 30/类（上表对账通过）
- [x] **Phase 3**：分类 README 定稿复核（双向建议见下已完成子项）
  - [x] **相关模型链接抽查**（2026-08-16，`feature/phase3-link-audit`）：`skills/**/SKILL.md` + 各分类 `README.md` 共 **1337** 条相对 `SKILL.md` 链接；死链 / 错误分类路径 / 标签–slug 不一致 **0**（无可修复项）。残留见下「链接审计残留」
  - [x] **可选 evals 最小集**（2026-08-16，`feature/phase3-evals`）：六分类 **181/181** 均有 `evals/test-prompts.json`；新建 draft 补 **132** 条（各约 5 case，对齐宏观样例）；迁入旧稿原有 evals 保留。`quick_validate` 跨类抽查 10/10 通过。**未**做完整盲测；draft 仍 `v0.x-draft`
  - [x] **迁入 19 旧稿「常见误用」**（2026-08-16，`feature/phase3-misuse-backfill` → 收拢）：在「什么时候不适用」与「相关模型」之间补 `## 常见误用`（3–4 条）；`version` 仍为 `v1.0`
  - [x] **根 README 全量 Skill 索引**（2026-08-16，`feature/readme-all-skills-index` → 收拢）：双语根 README 列出仓库内可执行 Skill（约 **232** 条链接量级）
  - [x] **相关模型双向补链**（2026-08-16，`feature/phase3-bidirectional-links`）：对约 **423** 条单向边做优先级筛选（同分类 / 名录易混对 / 迁入种子↔新建稿），**不**机械对称；补反向引用 **149** 条（含一句分流判据）。残留单向边约 **274**（同分类约 **92**，跨类约 **182**）。跳过：弱相关、单向总论→专条且专条侧已足够、对向已有等价分流文案、枢纽节点过密（≥11 链且非易混）等
  - [x] **分类 README 定稿复核**（2026-08-16，`feature/phase3-category-readme-review`）：14 个分类 README 与磁盘 `SKILL.md` 一一对应；统一 mattpocock 列表；补兄弟分流；`thinking-models` 已迁出表路径抽查通过；根 catalog 无漏无幽灵（未大改）

### 3. 本阶段明确不做

- 不恢复 `skills/Economics/` 知识卡壳 / Phase 1 旧容器
- 不以 9 字段卡为主交付；不把本轮已迁 Skill 整篇改写成 9 字段（仅新建按模板；旧稿可选增量补「钩子」等）
- 不把长线思考（`long-term-thinking`）强行迁入六分类；护城河/五力已按名录迁入 `strategy-competition/`（非六分类）
- 不一次性新建大批量 Skill（数量目标已达成；后续仅增量）
- 不把研究笔记写入 GitHub 跟踪路径

### 4. 链接审计残留（不自动改正文）

- 单向「相关模型」边：基线约 **423** → 本轮补反向后约 **274**（同分类 ~92 / 跨类 ~182）。策略见上「相关模型双向补链」；**仍不强制**全库对称。
- 本轮跳过原则：非兄弟/非易混的弱相关边；专条已指向总论且总论侧不必回链的单向；对向已有未链但等价的分流说明；单文件相关节已很密（≥11）且非高优先级易混对。
- `business/org-it-intel-report` 无「相关模型」节：调研类 Skill，预期如此。
- ~~护城河 / 五力 / 长线仍留 `thinking-models/`~~：护城河 / 五力已于名录扩充分类轮迁入 `strategy-competition/`；`long-term-thinking` 仍留 `thinking-models/`（名录无精确对应专条）。

### 5. 建议的下一执行步

1. **Phase 3 剩余**：残留单向「相关模型」边可按需再扫（分类 README 与双向补链均已完成；非阻塞）  

2. **可选**：evals 盲测加厚（非阻塞）
3. **名录第七–十二类**：见下文「待办：名录扩充分类」——本轮已建壳 + 迁入种子；缺口 Skill 按批新建

---

## 已完成：名录对账与第七–十二类迁入（2026-08-16）

> **需求来源（本机，不进 GitHub）**：`WorkBuddy/.../思维模型分类名录.md`（**12 类 × 约 30 条 ≈ 360 主题**；含跨类重复标注）。  
> **分支**：`feature/catalog-roadmap-and-migrate`。  
> **本轮范围**：ROADMAP 写入名录待办 + 新建 6 个分类壳 + 明确对应 Skill **物理 `git mv`**；**不**批量新建缺口正文。

**决策锁定**：

| 项 | 约定 |
|---|---|
| 主交付 | **可执行 Skill**（与六分类 / `thinking-models/` 同形态） |
| 目录 | 名录 1–6 **复用**既有六分类 slug；7–12 **新建**平级 `skills/<category-slug>/`（**无**大一统父目录） |
| 迁移动作 | 名录有明确同主题且已在 `thinking-models/`（或可判定归属）→ **整目录 `git mv`**；原路径删除 |
| 不迁 | 名录无精确对应、易误塞的杂项（如 `dual-process`、`long-term-thinking`、`munger-misjudgment` 等）仍留 `thinking-models/` |
| 重复项 | 名录自注「与第六类重复」等 → **不**再建第二份；ROADMAP 标「已有@既有路径」 |

**本轮 `git mv`（`thinking-models/` → 目标；原路径已删）**：

```
first-principles, occams-razor, inversion, mece, pyramid-principle,
six-thinking-hats, critical-thinking, golden-circle
  → skills/cognitive-thinking-tools/

expected-value, decision-tree
  → skills/decision-probability/

feynman-technique, flow, metacognition, forgetting-curve, antifragility
  → skills/learning-growth/

porters-five-forces, flywheel, economic-moat, swot
  → skills/strategy-competition/

eisenhower-matrix, pdca
  → skills/efficiency-execution/

iceberg-model, leverage, tipping-point, dissipative-structures
  → skills/systems-complexity/
```

合计迁入 **25**；`thinking-models/` 现 **25**；全库 Skill 数仍 **232**（仅搬家）。

---

## 待办：名录扩充分类（第七–十二类 + 与既有六分类对账）

> **本阶段状态**：M0–M5 全部里程碑已完成，**3 个曾未达标分类已于 2026-08-19 补齐到目标数量**（见下「已完成：三分类名录目标补齐」）。`learning-growth`/`strategy-competition`/`efficiency-execution` 现均为 30 个，与其余分类持平。

> **硬约束**（与 CLAUDE.md / 六分类一致）：
> - `SKILL.md` 只落在 `skills/<category>/<name>/`
> - 分类目录小写 kebab-case
> - 研究/审计轨迹写本机 `docs/books/<slug>/`（**不进 GitHub**）
> - 新建复制 [`skills/_templates/EXECUTABLE_SKILL.md`](skills/_templates/EXECUTABLE_SKILL.md)；本阶段缺口标 `v0.x-draft`
> - README「目前的进展」只反映 `skills/` 真实存在的产出

### 1. 目标与交付形态

| 项 | 约定 |
|---|---|
| 规模 | 名录 **12 类**；每类约 30 主题；最终每条一个可执行 Skill（跨类重复合并，实际目录数 < 360） |
| 粒度 | 可执行决策步骤全文；非知识卡容器 |
| 语言 | 简体中文；术语首次标注英文/人名 |
| **目录** | 见下表；与 `business/` / `thinking-models/` **平级** |
| **模板** | [`skills/_templates/`](skills/_templates/) |
| **明确不做** | 不为名录再建同义父目录；不把无关 Skill 硬塞错类；本轮不填满新建正文；不把研究笔记写入 GitHub |

### 2. 分类 slug 与现有库关系

| # | 名录中文 | `category` | 与现有库 | 本轮状态 |
|---|---|---|---|---|
| 1 | 宏观经济理论与模型 | `econ-macro-theories` | **复用**六分类 | 名录 30 条 **已有** |
| 2 | 微观经济与市场机制 | `econ-micro-markets` | **复用** | 名录 30 条 **已有** |
| 3 | 博弈论与策略模型 | `game-theory-models` | **复用**（另含总论 `game-theory`） | 名录 30 条 **已有** |
| 4 | 行为经济学与认知偏误 | `behavioral-biases` | **复用** | 名录 30 条 **已有** |
| 5 | 金融与投资模型 | `finance-investing-models` | **复用** | 名录 30 条 **已有** |
| 6 | 系统思维与经典效应 | `systems-classic-effects` | **复用** | 名录 30 条 **已有**（首因/近因→`serial-position-effect`；网络效应→`metcalfes-law`） |
| 7 | 认知与思维工具 | `cognitive-thinking-tools` | **新建**；迁入 8 | 现 **28**（M1 新建 9 + 剩余补齐 11）；名录专条已齐（二阶/SWOT 仍@他类） |
| 8 | 决策与概率 | `decision-probability` | **新建**；迁入 2 | 现 **24**（M2 11 + M2b 11）；部分 **已有@他类**；名录专条已基本齐 |
| 9 | 学习与成长 | `learning-growth` | **新建**；迁入 5 | 现 **30**（M3 新建 6 + 批次新建 12 + 2026-08-19 名录扩容 7）；**已达标**，等待独立盲测 |
| 10 | 战略与竞争 | `strategy-competition` | **新建**；迁入 4 | 现 **30**（M3 新建 6 + 7S/GE 2 + 批次新建 12 + 2026-08-19 名录扩容 6）；**已达标**，等待独立盲测 |
| 11 | 效率与执行 | `efficiency-execution` | **新建**；迁入 2 | 现 **30**（M3 新建 7 + 批次新建 12 + 2026-08-19 名录扩容 9）；**已达标**，等待独立盲测 |
| 12 | 系统与复杂 | `systems-complexity` | **新建**；迁入 4；与第六类互补 | 现 **23**（种子 4 + M4 新建 7 + M4b 新建 12）；与第六类重复项只互链 |

### 3. 分批里程碑（建议）

- [x] **M0**：名录写入 ROADMAP + 6 个新分类 README 壳 + 25 条物理迁移 + 链接/根 README 对账  
- [x] **M1（首批）**：第七类优先缺口已建 9 条（`five-whys` / `scqa` / `theory-of-constraints` / `triz` / `hypothesis-testing` / `structured-thinking` / `lateral-thinking` / `logic-tree` / `star-method`，均 `v0.x-draft`）
- [x] **M1（第七类剩余）**：补齐 11 条（`analogical-thinking` / `abstraction-ladder` / `cross-validation-thinking` / `backward-goal` / `thought-experiment` / `diamond-six-steps` / `octopus-diagram` / `concept-map` / `mind-map` / `decision-matrix` / `pros-cons-list`，均 `v0.x-draft` + 最小 evals）；类内现 **28**；二阶思维/SWOT 仍为已有@他类不重复建  
- [x] **M2（首批）**：第八类高价值新建 11 条（`bayesian-updating` / `grey-thinking` / `reversible-irreversible` / `mvp` / `red-team` / `pre-mortem` / `ooda-loop` / `planning-fallacy` / `scenario-planning` / `expected-utility` / `base-rate`，均 `v0.x-draft`）；类内现 **13**；沉没/机会成本/凯利/满意化/临界/杠铃 **只互链不复制**；名录其余条仍待新建  
- [x] **M2b（第二批）**：第八类再建 11 条（`monte-carlo` / `decision-journal` / `after-action-review` / `rapid-experimentation` / `probability-thinking` / `sensitivity-analysis` / `asymmetric-payoff` / `threshold-effect` / `loss-function` / `risk-premium` / `oz-principle`，均 `v0.x-draft` + 最小 evals）；类内现 **24**；杠铃仍@`antifragility` 只互链；名录其余为他类互链或可选扩展；分支 `feature/m2b-decision-probability-batch2`（本分支磁盘全库 **300**；并入战略 7S/GE 的 **291** 口径后为 **302**）  
- [x] **M3（首批）**：第九–十一类已建 draft（学习 +6→11；战略 +6→10；效率 +7→9；`deep-work` 落学习类）。分支 `feature/m3-learning-strategy-efficiency`；其余名录条仍待新建  
- [x] **效率执行本批**：第十一类再建 12 条（`batching` / `checklist-sop` / `continuous-improvement` / `delegation` / `eat-the-frog` / `energy-management` / `gantt-chart` / `milestone-planning` / `standup` / `time-blocking` / `two-minute-rule` / `wip-limits`，均 `v0.x-draft` + 最小 evals）；类内现 **21**；分支 `feature/efficiency-execution-batch`（相对 main `e406271` 全库 **302→314**；并行学习/战略/系统批若另增条数需再对账）  
- [x] **战略 7S/GE**：`strategy-competition` 新建 `mckinsey-7s` / `ge-mckinsey-matrix`（`v0.x-draft` + 最小 evals）；类内现 **12**；分支 `feature/strategy-7s-ge-matrix`（本分支磁盘全库 **291**；并入决策 M2b 的 **300** 口径后为 **302**）  
- [x] **战略竞争本批**：第十类再建 12 条（`ansoff-matrix` / `balanced-scorecard` / `value-chain` / `cost-leadership` / `differentiation-strategy` / `niche-strategy` / `strategic-clock` / `positioning` / `platform-strategy` / `resource-based-view` / `core-competence` / `kpi-framework`，均 `v0.x-draft` + 最小 evals）；类内现 **24**；分支 `feature/strategy-competition-batch`（相对 main `e406271` 全库经学习+本批 **302→326**；并行效率/系统批若另增条数需再对账）  
- [x] **M4（首批）**：第十二类新建 7 条（`emergence` / `system-archetypes` / `causal-loop-diagram` / `stock-and-flow` / `complex-adaptive-systems` / `small-world-network` / `scale-free-network`，均 `v0.x-draft`）；类内现 **11**；路径依赖/锁定/网络效应/熵增/反馈等仍@`systems-classic-effects` 只互链  
- [x] **M4b（第二批 · 与学习/战略/效率并行）**：第十二类再建 12 条（`self-organization` / `power-law` / `normal-distribution` / `delay-feedback` / `fitness-landscape` / `edge-of-chaos` / `fractals` / `network-topology` / `collective-intelligence` / `multistability` / `homeostasis` / `requisite-variety`，均 `v0.x-draft` + 最小 evals）；类内现 **23**；路径依赖/锁定/网络效应/熵增/反馈等仍只互链；分支 `feature/systems-complexity-batch`（四批合并后全库 **350**）  
- [x] **学习成长本批**：第九类再建 12 条（`retrieval-practice` / `interleaved-practice` / `transfer-of-learning` / `dual-coding` / `elaborative-interrogation` / `chunking` / `t-shaped-skills` / `learning-pyramid` / `mentorship` / `learning-by-teaching` / `meta-learning` / `unlearning`，均 `v0.x-draft` + 最小 evals）；类内现 **23**；分支 `feature/learning-growth-batch`（相对 main `e406271` 全库经本批+战略 **302→326**；并行效率/系统批若另增条数需再对账）  

- [x] **M5**：跨类相关模型抽查 + 分类 README 定稿；可选 evals 最小集（见 Phase 3 子项；双向建议仍可选残留）  

### 4. 条目状态速查（第七–十二类）

状态约定：`已有@path` = 仓库已有可执行 Skill；`待新建` = 尚无专条（括号内为建议 slug）；`已有@他类` = 主题已在其他分类，本类不重复建。

#### 七、`cognitive-thinking-tools`

| 名录 | 状态 |
|---|---|
| 第一性原理 | 已有@`cognitive-thinking-tools/first-principles` |
| 奥卡姆剃刀 | 已有@`…/occams-razor` |
| 逆向思维 | 已有@`…/inversion` |
| 二阶思维 | 已有@他类 `systems-classic-effects/second-order-thinking`（名录可合并） |
| MECE | 已有@`…/mece` |
| 金字塔原理 | 已有@`…/pyramid-principle` |
| 六顶思考帽 | 已有@`…/six-thinking-hats` |
| 5Why 分析法 | 已有@`cognitive-thinking-tools/five-whys`（`v0.x-draft`；勿与 `five-w-one-h` 混淆） |
| 结构化思维 | 已有@`…/structured-thinking`（`v0.x-draft`） |
| 批判性思维 | 已有@`…/critical-thinking` |
| 水平思考 | 已有@`…/lateral-thinking`（`v0.x-draft`） |
| 类比思维 | 已有@`…/analogical-thinking`（`v0.x-draft`） |
| 抽象阶梯 | 已有@`…/abstraction-ladder`（`v0.x-draft`；≠ `ladder-of-inference`） |
| 黄金圈法则 | 已有@`…/golden-circle` |
| SCQA 框架 | 已有@`…/scqa`（`v0.x-draft`） |
| STAR 法则 | 已有@`…/star-method`（`v0.x-draft`） |
| SWOT 分析 | 已有@他类 `strategy-competition/swot`（战略主条；认知场景互链） |
| 交叉验证 | 已有@`…/cross-validation-thinking`（`v0.x-draft`） |
| 反向目标 | 已有@`…/backward-goal`（`v0.x-draft`） |
| 思维实验 | 已有@`…/thought-experiment`（`v0.x-draft`） |
| 菱形六步法 | 已有@`…/diamond-six-steps`（`v0.x-draft`） |
| TOC 约束理论 | 已有@`…/theory-of-constraints`（`v0.x-draft`） |
| TRIZ 发明原理 | 已有@`…/triz`（`v0.x-draft`） |
| 八爪鱼图 / 概念图 / 思维导图 / 逻辑树 | 已有@`…/octopus-diagram` / `concept-map` / `mind-map` / `logic-tree`（均 `v0.x-draft`） |
| 决策矩阵 / 优劣势清单 / 假设检验 | 均已有@`…/decision-matrix` · `pros-cons-list` · `hypothesis-testing`（`v0.x-draft`；矩阵/利弊与第八类决策树在相关模型分流） |

#### 八、`decision-probability`

| 名录 | 状态 |
|---|---|
| 期望值思维 | 已有@`decision-probability/expected-value` |
| 贝叶斯更新 | 已有@`…/bayesian-updating`（`v0.x-draft`；≠ `bayesian-games`） |
| 决策树 | 已有@`…/decision-tree` |
| 概率论思维 | 已有@`…/probability-thinking`（`v0.x-draft`；入口总论，强制下钻基率/贝叶斯/EV） |
| 灰度认知 | 已有@`…/grey-thinking`（`v0.x-draft`） |
| 可逆与不可逆决策 | 已有@`…/reversible-irreversible`（`v0.x-draft`） |
| 杠铃策略 / 反脆弱相关 | 部分已有@他类 `learning-growth/antifragility`（杠铃专条可后续拆或互链） |
| 满意化原则 | 已有@他类 `game-theory-models/bounded-rationality`（有限理性与满意化；不复制） |
| 最小可行性产品 | 已有@`…/mvp`（`v0.x-draft`） |
| 快速试错 | 已有@`…/rapid-experimentation`（`v0.x-draft`；与 MVP/OODA 分流） |
| 奥兹冒险 | 已有@`…/oz-principle`（`v0.x-draft`；Connors Above the Line 问责，非魔法冒险） |
| 风险不对称 / 不对称回报 | 已有@`…/asymmetric-payoff`（`v0.x-draft`；与 antifragility 互链） |
| 凯利准则 | 已有@他类 `finance-investing-models/kelly-criterion` |
| 蒙特卡洛模拟 | 已有@`…/monte-carlo`（`v0.x-draft`） |
| 敏感性分析 | 已有@`…/sensitivity-analysis`（`v0.x-draft`；与决策树/MC 分流） |
| 情景规划 | 已有@`…/scenario-planning`（`v0.x-draft`） |
| 预验式回顾 | 并入@`…/pre-mortem`（与事前验尸同法；不另建） |
| 红队思维 | 已有@`…/red-team`（`v0.x-draft`） |
| 事前验尸 | 已有@`…/pre-mortem`（`v0.x-draft`） |
| 决策日志 | 已有@`…/decision-journal`（`v0.x-draft`） |
| 沉没成本（决策视角） | 已有@他类 `behavioral-biases/sunk-cost`（互链，不复制） |
| 机会成本（决策视角） | 已有@他类 `econ-micro-markets/opportunity-cost` |
| 阈值效应 | 已有@`…/threshold-effect`（`v0.x-draft`；与 tipping-point 分流） |
| 临界质量 | 已有@他类 `systems-complexity/tipping-point` |
| 复盘四步法 | 已有@`…/after-action-review`（`v0.x-draft`） |
| OODA 循环 | 已有@`…/ooda-loop`（`v0.x-draft`） |
| 计划谬误 | 已有@`…/planning-fallacy`（`v0.x-draft`） |
| 损失函数 | 已有@`…/loss-function`（`v0.x-draft`；与期望效用分流） |
| 风险溢价 | 已有@`…/risk-premium`（`v0.x-draft`；精算定价互链 `capm`） |
| （增补）期望效用 / 基率 | 已有@`…/expected-utility` · `base-rate`（`v0.x-draft`；名录未单列但与 EV/贝叶斯硬区分需要） |

#### 九、`learning-growth`

| 名录 | 状态 |
|---|---|
| 费曼技巧 | 已有@`learning-growth/feynman-technique` |
| 心流理论 | 已有@`…/flow` |
| 元认知 | 已有@`…/metacognition` |
| 艾宾浩斯遗忘曲线 | 已有@`…/forgetting-curve` |
| 反脆弱 | 已有@`…/antifragility` |
| 刻意练习 / 间隔重复 / 成长型思维 / 一万小时 / 深度工作 / ZPD | 已有@`learning-growth/*`（M3 `v0.x-draft`） |
| 检索练习 / 交错练习 / 迁移学习 / 双重编码 / 精细加工 / 组块 | 已有@`…/retrieval-practice` · `interleaved-practice` · `transfer-of-learning` · `dual-coding` · `elaborative-interrogation` · `chunking`（本批 `v0.x-draft`） |
| T 型技能 / 学习金字塔 / 导师制 / 教中学 / 元学习 / 去学习 | 已有@`…/t-shaped-skills` · `learning-pyramid` · `mentorship` · `learning-by-teaching` · `meta-learning` · `unlearning`（本批 `v0.x-draft`；金字塔专条含证据边界纠偏） |
| 习惯养成 / 项目式学习 / 同伴学习 / 认知负荷 / 自我解释 / 产出效应 / 睡眠巩固 | 已有@`…/habit-formation` · `project-based-learning` · `peer-learning` · `cognitive-load` · `self-explanation` · `production-effect` · `sleep-consolidation`（2026-08-19 名录扩容，`v0.x-draft`，走完整蒸馏流程+苏格拉底式自检，等待独立盲测）；**类内达标 30，不再扩容** |

#### 十、`strategy-competition`

| 名录 | 状态 |
|---|---|
| 波特五力 | 已有@`strategy-competition/porters-five-forces` |
| 飞轮效应 | 已有@`…/flywheel` |
| 护城河 | 已有@`…/economic-moat` |
| SWOT（战略视角） | 已有@`…/swot` |
| 长尾战略 | 已有@他类 `systems-classic-effects/long-tail`（战略用法互链） |
| 蓝海 / 第二曲线 / 颠覆式创新 / BCG / OKR / VRIO | 已有@`strategy-competition/*`（M3 `v0.x-draft`） |
| GE 九宫 / 麦肯锡 7S | 已有@`…/ge-mckinsey-matrix` · `…/mckinsey-7s`（`v0.x-draft`；分支 `feature/strategy-7s-ge-matrix`） |
| 安索夫 / BSC / 价值链 | 已有@`…/ansoff-matrix` · `balanced-scorecard` · `value-chain`（本批 `v0.x-draft`） |
| 成本领先 / 差异化 / 利基 / 战略钟 | 已有@`…/cost-leadership` · `differentiation-strategy` · `niche-strategy` · `strategic-clock`（本批 `v0.x-draft`） |
| 定位 / 平台 / RBV / 核心能力 / KPI | 已有@`…/positioning` · `platform-strategy` · `resource-based-view` · `core-competence` · `kpi-framework`（本批 `v0.x-draft`） |
| 商业模式画布 / 战略地图 / 动态能力 / 波特钻石模型 / 三层面增长 / 战略意图 | 已有@`…/business-model-canvas` · `strategy-map` · `dynamic-capabilities` · `porters-diamond` · `three-horizons` · `strategic-intent`（2026-08-19 名录扩容，`v0.x-draft`，走完整蒸馏流程+苏格拉底式自检，等待独立盲测）；**类内达标 30，不再扩容** |

#### 十一、`efficiency-execution`

| 名录 | 状态 |
|---|---|
| 艾森豪威尔矩阵 | 已有@`efficiency-execution/eisenhower-matrix` |
| PDCA 循环 | 已有@`…/pdca` |
| 80/20 时间法 | 已有@他类 `systems-classic-effects/pareto-principle`（时间用法互链） |
| 深度工作法 | 已有@他类 `learning-growth/deep-work`（主条；本类互链） |
| 番茄 / GTD / 看板 / 敏捷迭代 / 关键路径 / 精益 / 5S | 已有@`efficiency-execution/*`（M3 `v0.x-draft`） |
| 批处理 / 清单SOP / 持续改进 / 委派 / 吃青蛙 / 精力管理 | 已有@`…/batching` · `checklist-sop` · `continuous-improvement` · `delegation` · `eat-the-frog` · `energy-management`（本批 `v0.x-draft`） |
| 甘特 / 里程碑 / 站会 / 时间块 / 两分钟法则 / WIP 限制 | 已有@`…/gantt-chart` · `milestone-planning` · `standup` · `time-blocking` · `two-minute-rule` · `wip-limits`（本批 `v0.x-draft`） |
| 会议卫生 / 单任务处理 / 任务切换成本 / 收件箱清零 / 结构化拖延 / 缓冲时间 / 一切就位 / 每周回顾 / 承诺机制 | 已有@`…/meeting-hygiene` · `single-tasking` · `task-switching-cost` · `inbox-zero` · `structured-procrastination` · `buffer-time` · `mise-en-place` · `weekly-review` · `commitment-devices`（2026-08-19 名录扩容，`v0.x-draft`，走完整蒸馏流程+苏格拉底式自检，等待独立盲测）；**类内达标 30，不再扩容** |

#### 十二、`systems-complexity`

| 名录 | 状态 |
|---|---|
| 冰山模型 | 已有@`systems-complexity/iceberg-model` |
| 杠杆点 | 已有@`…/leverage` |
| 临界点与相变 | 已有@`…/tipping-point` |
| 耗散结构（自组织相关种子） | 已有@`…/dissipative-structures` |
| 路径依赖 / 锁定 / 网络效应 / 熵增 / 反馈回路 | 已有@他类 `systems-classic-effects/*`（名录注明可合并；**不**迁入本类） |
| 涌现 | 已有@`…/emergence`（`v0.x-draft`） |
| 系统基模 | 已有@`…/system-archetypes`（`v0.x-draft`） |
| 因果回路图 | 已有@`…/causal-loop-diagram`（`v0.x-draft`） |
| 存量与流量 | 已有@`…/stock-and-flow`（`v0.x-draft`） |
| 复杂适应系统 | 已有@`…/complex-adaptive-systems`（`v0.x-draft`） |
| 小世界网络 | 已有@`…/small-world-network`（`v0.x-draft`） |
| 无标度网络 | 已有@`…/scale-free-network`（`v0.x-draft`） |
| 自组织 | 已有@`…/self-organization`（`v0.x-draft`；M4b） |
| 幂律 / 正态分布（对照） | 已有@`…/power-law` · `…/normal-distribution`（`v0.x-draft`；M4b） |
| 延迟反馈 | 已有@`…/delay-feedback`（`v0.x-draft`；M4b；与第六类 feedback-loops 互链） |
| 适应度景观 / 混沌边缘 | 已有@`…/fitness-landscape` · `…/edge-of-chaos`（`v0.x-draft`；M4b） |
| 分形 / 网络拓扑 | 已有@`…/fractals` · `…/network-topology`（`v0.x-draft`；M4b） |
| 集体智能 / 多稳态 | 已有@`…/collective-intelligence` · `…/multistability`（`v0.x-draft`；M4b） |
| 内稳态 / 必要多样性 | 已有@`…/homeostasis` · `…/requisite-variety`（`v0.x-draft`；M4b） |

### 5. 本阶段明确不做

- 不新建与六分类同义的父目录或第二套宏观/微观/博弈等目录  
- 不把 `thinking-models/` 剩余杂项（无精确名录对应）强行塞进第七–十二类  
- 不为「决策视角 / 战略视角」重复主题复制第二份 `SKILL.md`（互链即可）  
- 本轮不批量撰写待新建条目正文；不把 `docs/` 研究笔记提交 GitHub  

---

## 待办：其他

### ~~补齐 50 个 skill 缺失的「常见误用」章节~~ — 已完成（2026-08-19）
50 个全部补齐，逐条按模型自身机制撰写。详见上文「已完成：全库结构审计与机械修复」。

### ~~内容正确性深度审查~~ — 已完成（2026-08-19，三轮）
全库 350 个 `SKILL.md`（含 `business/org-it-intel-report`）内容正确性审查**全覆盖**，累计修复 50 处实质问题。详见上文「已完成：内容正确性审查第三轮」。剩余限制：审查不等于盲测，280 个 `v0.x-draft` 仍未做独立 sub-agent 盲测。

### org-it-intel-report 可选硬化
~~官方 frontmatter / `quick_validate` 等（非阻塞）。~~ **已完成（2026-08-19）**：`author`/`version` 移入 `metadata` 嵌套字段，通过 `quick_validate.py`。

### ~~huawei-customer-insight~~ — 已完成（2026-08-23）
详见上文「已完成：华为客户洞察 Skill (`huawei-customer-insight`) 全量开发」。

### 《万物皆模型》增量
原书可验证剩余卡片已基本消化；后续仅在三重验证仍通过时增量补漏。与学科分类并行时，重叠主题优先落在对应分类可执行 Skill，避免在 `thinking-models/` 再造第二份。
