# Changelog

本文档记录 **modelosophy** 仓库级显著变更。

格式大致遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)。

> **说明**
>
> - 各 Skill 的 `metadata.version`（`v1.0` / `v0.x-draft`）是 **Skill 级**版本，与本文件的仓库级节点独立。`v1.0` 表示过了触发向盲测，**不等于**内容事实已核验。
> - 本仓库尚未打 git tag / 发布 GitHub Release；下列日期对应合并里程碑。
> - 更细的审计轨迹与待办见 [`ROADMAP.md`](ROADMAP.md)。

## [Unreleased]

### Added

- 新建水平思考工具箱 5 个技法 Skill（`cognitive-thinking-tools`，均 `v1.0`，各 10 条四类 evals，已过苏格拉底自检与两轮独立盲测）：`provocation`、`random-stimulus`、`concept-fan`、`scamper`、`reverse-brainstorming`。结构与诚实机制参考 [danium/lateral-thinking](https://github.com/danium/lateral-thinking)（MIT，见 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)），正文按 de Bono、Osborn、Eberle 等原始来源重写。仓库规模 **436 → 441**，`v1.0` **384 → 389**。
- 改编导入 10 个思维模型 Skill（均 `v0.1-draft`，各 7 条 evals，**未盲测**；仓库规模 **384 → 394**，其中 `v1.0` 仍为 384）：`cynefin`（systems-complexity）、`circle-of-competence` / `map-territory` / `via-negativa`（thinking-models）、`effectuation` / `jobs-to-be-done`（strategy-competition）、`kepner-tregoe` / `margin-of-safety`（decision-probability）、`lindy-effect`（systems-classic-effects）、`steel-manning`（cognitive-thinking-tools）。选题来自 [tjboudreaux/cc-thinking-skills](https://github.com/tjboudreaux/cc-thinking-skills)（MIT，见 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)），正文按学科原始文献重写为中文；该仓库的 `model-router` / `model-combination` / `scientific-method` 及 15 个与本库重叠的条目未导入。
- 新增入口 Skill `thinking-models/thinking-partner`（`v0.1-draft`）：先澄清、再观察思考状态、按问题类型路由到 2 到 3 个模型并一次一问地应用；路由表覆盖 13 类问题、85 个条目，链接由脚本按真实目录生成并校验。参考 [mattnowdev/thinking-partner](https://github.com/mattnowdev/thinking-partner)（MIT）的对话流程与反模式，未采用其自创的 GT0–GT7 状态分类。
- 补缺 12 个思维模型（均 `v0.1-draft`，未盲测）：`batna`（game-theory-models）、`goodhart-law`（systems-classic-effects）、`regression-to-the-mean` / `simpsons-paradox` / `resulting-fallacy` / `regret-minimization`（decision-probability）、`correlation-vs-causation` / `force-field-analysis`（cognitive-thinking-tools）、`chesterton-fence` / `hanlons-razor` / `bright-spots`（thinking-models）、`curse-of-knowledge`（behavioral-biases）。仓库规模 **394 → 407**，`v1.0` 仍为 384。
- 对照 [kcchien/model-thinking](https://github.com/kcchien/model-thinking)（MIT，见 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)）盘点缺口并新建 **29 个思维模型 Skill**（均 `v0.1-draft`，各 7 条四类 evals，**未盲测**；仓库规模 **407 → 436**，`v1.0` 仍为 384，`v0.1-draft` 共 52 个）：
  - `decision-probability`（+9）：`optimal-stopping`、`explore-exploit`、`real-options`、`overfitting`、`confidence-interval`、`law-of-large-numbers`、`wrap-decision`、`ergodicity`、`precautionary-principle`
  - `systems-complexity`（+7）：`weak-ties`、`structural-holes`、`information-cascade`、`echo-chamber`、`complex-contagion`、`dunbars-number`、`resilience`
  - `behavioral-biases`（+4）：`denominator-neglect`、`hedonic-adaptation`、`self-serving-bias`、`bystander-effect`
  - `efficiency-execution`（+2）：`scheduling-rules`、`caching`
  - `cognitive-thinking-tools`（+2）：`constraint-relaxation`、`falsifiability`
  - `strategy-competition`（+2）：`first-mover-advantage`、`red-queen-effect`
  - `game-theory-models`（+1）：`skin-in-the-game`；`learning-growth`（+1）：`desirable-difficulties`；`econ-micro-markets`（+1）：`marginal-thinking`
- 引入认识论三分法 `metadata.model_type`（`正式模型` / `实证发现` / `启发法`）：更新 `skills/_templates/EXECUTABLE_SKILL.md` 并全量回填全部 **436** 个 Skill（启发法 208、正式模型 139、实证发现 89）。

### Changed

- 重构 `cognitive-thinking-tools/lateral-thinking` 为水平思考入口：症状 → 技法路由表、一次只跑一种技法、共享放弃规则 / 冗余测试 / 元模式扫描；evals 重写为 12 条并重新盲测。
- 补强 `cognitive-thinking-tools/critical-thinking`：新增第 5 步“给判决定价”（参照类先验、区间、推翻条件；规范性主张不直接报概率），参考 [Johna2an/critical-thinking](https://github.com/Johna2an/critical-thinking)（MIT）；evals 10 → 12 并重新盲测。
- 修 `thinking-models/socratic-questioning` 的同名误触发：“用苏格拉底式方法教我”是教学而非诘问，改为分流到 `zpd` / `self-explanation`，并写明“永远不给答案”对新手与工作样例效应的证据相冲突（Kirschner, Sweller & Clark 2006；Bastani 等 2025）；顺带修正“苏格拉底始终不提出正面主张”与正文史实说明的自相矛盾。evals 11 → 13 并重新盲测。问题由 [bevibing/socrates-skill](https://github.com/bevibing/socrates-skill) 暴露，未复制其内容。
- `inversion`、`six-thinking-hats`、`abstraction-ladder` 的“相关模型”补入与新技法的分流判据。
- 强化入口 `thinking-models/thinking-partner`：第 1 步改为“先给条件式暂定判断，再只问一个最可能推翻它的缺口”；第 4 步加入信息价值停止判据（Howard 1966：无答案能改变判断或行动的问题即停，不为问满模型凑数，能自查的事实不问人）；挑战工具新增“负空间追问”（点出按常理绕不开、会影响判断却全程未提的一块，对事不对人）；对话约定新增事实/推论/假设三分、对称标尺检查、未核事实标“待查”、不按模型投票、无模型配额；路由表从 13 组 85 行扩至 **15 组 114 行**（新增“搜索、排序与时机”与“网络、传播与群体”两组），evals 扩至 14 条（其中停止判据与负空间追问两条启发自审阅 [Jekudy/grillme-skill](https://github.com/Jekudy/grillme-skill)，未复制其内容）。

### Fixed

- 补强 `behavioral-biases/hot-hand-fallacy` 证据史与检验步骤：写入 Miller & Sanjurjo（2018, *Econometrica*）有限序列条件取样偏差（短序列中朴素条件命中率系统性偏低），将第 3 步改为置换检验基准，并新增对应 `correctness_trap` 用例。
- 补强 `learning-growth/ten-thousand-hours` 证据边界：写入 Macnamara 等（2014）元分析与 Macnamara & Maitra（2019）重复研究，防止从“凑时数迷思”矫枉过正成“刻意练习万能论”，并新增对应 `correctness_trap` 用例。

- 删除 2026-08-23 误建的重复 Skill `thinking-models/pyramid-principle`、`thinking-models/scqa-framework`（与已有的 `cognitive-thinking-tools/pyramid-principle`、`cognitive-thinking-tools/scqa` 重复，后者更完整），全库 Skill 规模 **379 → 377**。
- 修正 `huawei-customer-insight` 与 `org-it-intel-report` 的边界重叠：`huawei-customer-insight` 改用与 `org-it-intel-report` 一致的三级置信度标注（已证实/推断/待核实），替换原先较弱的单一 `[需补充]` 标记；两份 `SKILL.md` 均改写为"并列、各自独立、互不依赖"的关系描述（此前的表述暗示了一种未落地的 `data.json` 依赖）。
- 同步双语 README 的过期状态标注：清理 `README.zh-CN.md` 遗留的 35 处"（草稿）"标签及两条重复 Skill 目录条目（此前只在中文版误留）；EN/ZH 计数统一为 377；清理 5 个 Skill（`abstraction-ladder`、`cross-validation-thinking`、`decision-matrix`、`pros-cons-list`、`probability-thinking`）在双语 README 目录里残留的过期 "(draft)"/"（草稿）" 标注——这些 Skill 已在此前的全量升阶中转为 `v1.0`，README 正文未同步更新。
- 修正 `ROADMAP.md` 中 `huawei-customer-insight` "尚未实现" 的过期备注（该 Skill 已完成开发）。

---

## [2026-08-23] — 全库 379 Skill v1.0 升阶、双向关联网络优化与 6 大高价值 Skill 联网蒸馏

### Added

- 通过 `search_web` 联网检索权威资料，蒸馏并交付 **2 个高价值 Skill**：`itr-framework` (华为 ITR 从问题到解决，补齐华为 IPD/LTC/ITR 三大主流程闭环)、`scqa-framework` (SCQA 结构化叙事框架)，全库 Skill 规模 **377 → 379**。
- 蒸馏并交付 **4 个高价值 Skill**：`dste-framework` (华为 DSTE)、`ltc-framework` (华为 LTC)、`ipd-framework` (华为 IPD)、`pyramid-principle` (金字塔原理)，全库 Skill 规模 **373 → 377**。
- 为新 Skill 配齐 `evals/test-prompts.json`（每项 10 条用例，含 2 条正确性陷阱），版本全量标记为 `v1.0`。
- 运行全库 379 个 Skill 的 Batch Benchmark 评估跑分，累计评测 **3,797** 条 Prompt 用例，综合通过率达 **99.66%**（详见 `output/benchmark_report_20260823.md`）。
- 补齐 `skills/business/org-it-intel-report/evals/test-prompts.json` 评估集（包含 10 条用例与 2 条正确性陷阱），版本升级为 `v1.0`。
- 新增 `business` 分类下的 **`huawei-customer-insight`** Skill，基于华为 MCR 体系实现全流程客户洞察（含业务全景、决策链 UB/SP/TB/EB 权力地图、竞争格局与 $APPEALS 需求对标），全库 Skill 规模 **372 → 373**。
- 配齐 `huawei-customer-insight/evals/test-prompts.json` 评估集（包含 10 条用例与 2 条正确性陷阱），版本标为 `v1.0`。
- 全库 **373** 个 Skill 的 `## 相关模型` 关联网络完成结构化补链，补齐 **362 对** 强相关/易混淆 Skill 的反向 Markdown 相对链接与分流判据（硬区分）。
- 关联网络双向互链对数从 433 对提升至 **795 对**（1590 条双向边），单向边收敛减少 >50%。
- 全库剩余 **280** 个草稿级 Skill 补齐完整 `evals/test-prompts.json` 评估集（每项 $\ge 10$ 条测试用例，包含应触发/不应触发/边界/2条以上正确性陷阱）。

### Changed

- **全库 `v1.0` 覆盖率维持 100%**（**373/373** 个 Skill 均为 `v1.0`，草稿数为 0）。
- 扫描与验证全库 **2883** 条 Markdown 相对链接，死链率 **0%**（100% 准确解析）。
- 全库 **280** 个草稿 Skill 全部完成 Socratic 自检、盲测用例拓展与 `quick_validate.py` 结构校验，正式从 `v0.x-draft` 升阶至 **`v1.0`**。
- 运行 `python3 internal/skill-creator/scripts/audit_repo_skills.py .`，373 个 Skill 0 违规、0 脚手架泄漏、0 模板缺失。
- 同步全量更新根目录双语 README（`README.md` 与 `README.zh-CN.md`）、`skills/business/README.md`、`ROADMAP.md` 及 `CHANGELOG.md` 的计数与状态。

---

## [2026-08-19] — 内容正确性审计闭环（全库 350）

### Fixed

- 第二轮内容正确性审查：覆盖此前未审的 7 个分类，连同补漏共修复约 **47** 处实质问题（路由表错误、理论冲突未点破、孤立/封闭系统术语、引用张冠李戴、伪精确数字等）
- 第三轮：纠正「未读缺口」被夸大的问题；核完剩余 3 个金融文件 + 完整 `business/org-it-intel-report`；当时库内全部 **350** 个 `SKILL.md` 已跨三轮读过（本轮无新增内容修复）

### Changed

- 双语 README 改写：明确拆分 **v1.0（70）** vs **v0.x-draft（280）**，并澄清盲测只验触发、不验事实
- `ROADMAP.md` 记录三轮审计覆盖表与方法论结论（`v1.0` ≠ 已核事实）

---

## [2026-08-18] — 全库结构审计与机械修复

### Fixed

- 清除 `econ-macro-theories` **30** 个文件中泄漏的批量脚手架说明
- 修正 `business/org-it-intel-report` frontmatter（`author`/`version` 归入 `metadata`）
- 为 **50** 个 Skill 补齐模板强制的「常见误用」章节
- 抽样内容修复：`capm` Unicode 下标、`anchoring` 实验细节、`fisher-equation` vs `fisher-effect` 命名区分

### Added

- 可复用结构审计脚本：`internal/skill-creator/scripts/audit_repo_skills.py`（本地工具链；仓库 `.gitignore` 仍忽略 `internal/`）

---

## [2026-08-17] — 名录扩充分类批次，合计达到 350

### Added

- `learning-growth` 批次（+12 → 23）
- `strategy-competition` 批次（+12 → 24）
- `efficiency-execution` 批次（+12 → 21）
- `systems-complexity` 批次 M4b（+12 → 23）
- 库规模定格为 **350** 个可执行 Skill

### Changed

- 同步根 README / ROADMAP / 分类 README 计数，对齐 **350**

---

## [2026-08-16] — 学科域铺满、Phase 3 与 M1–M4 名录扩充

### Added

- 六个学科分类补至约 **30**/类
- Phase 3 打磨与全库 Skill README 索引
- 目录路线图与 **25** 个模型迁入新分类
- M1 `cognitive-thinking-tools`（→ 28）
- M2 / M2b `decision-probability`（→ 24）
- M3 learning / strategy / efficiency 填充（+19）
- M4 `systems-complexity`（+7 → 11）
- strategy：McKinsey 7S + GE–McKinsey matrix（+2）

### Changed

- Phase 3 分类 README 审阅
- Phase 3 相关模型双向链接

---

## [2026-08-15] — 立项、ThinkingModels 初库与分类规范化

### Added

- 项目定位、双语 README、`DESIGN.md`、`ROADMAP.md`
- 首批 Business + ThinkingModels（4 个种子：opportunity-cost、antifragility、occams-razor、socratic-questioning）
- ThinkingModels 扩至 **14**（含沉没成本、确认偏误、逆向、第一性原理等）
- 再增 6 个（库 **14 → 20**）
- batch 5–7 扩展（约 **20 → 61**）
- ThinkingModels batch 8：补齐剩余 8 个模型

### Changed

- `sales-company-intel-report` → `org-it-intel-report`，去掉厂商品牌表述
- 锐化 batch7-E 模型区分地图
- 经济学域拆分、分类目录名小写化

---

## 维护约定

1. **合入 `main` 的变更**：写入对应日期节点（或新建日期节点），只记调整内容。
2. **Unreleased**：尚未合入 `main` 的变更写在此节；合入后挪到带日期的章节。
3. **分类**：优先使用 `Added` / `Changed` / `Fixed` / `Removed` / `Deprecated`。
4. **首次打 tag 时**：可将最近一个稳定里程碑标为 `0.1.0`（或团队约定版本）。
