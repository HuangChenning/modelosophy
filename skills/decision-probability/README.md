# Decision & Probability

期望值、决策树、不确定性下的可执行决策 Skill。

与兄弟分类分流：不确定下的量化与流程化决策（期望值/效用/贝叶斯/情景/可逆门等）；认知偏误纠偏见 `behavioral-biases/`；结构化拆解见 `cognitive-thinking-tools/`；仓位/凯利等见 `finance-investing-models/`（本类只互链不复制）。

路径：`skills/decision-probability/<skill-name>/SKILL.md`。

当前合计 **39** 个（迁入种子 2 + M2 首批 11 + **M2b 第二批 11**，新建均为 `v0.x-draft`；名录其余条目见 ROADMAP）。

## Skills

- **[after-action-review](./after-action-review/SKILL.md)** — 复盘四步法（AAR）：意图→实际→落差→下次（`v0.x-draft`）。
- **[asymmetric-payoff](./asymmetric-payoff/SKILL.md)** — 不对称回报：比较上行/下行损益形状（`v0.x-draft`）。
- **[base-rate](./base-rate/SKILL.md)** — 基率/参考类：先锚定同类事件频率，再谨慎并入个案（`v0.x-draft`）。
- **[bayesian-updating](./bayesian-updating/SKILL.md)** — 贝叶斯更新：先验 × 似然 → 后验（`v0.x-draft`）。
- **[confidence-interval](./confidence-interval/SKILL.md)** — 置信区间：一个估计有多不确定，以及 95% 到底指什么（`v0.1-draft`）。
- **[decision-journal](./decision-journal/SKILL.md)** — 决策日志：预注册信念与预测，事后校准（`v0.x-draft`）。
- **[decision-tree](./decision-tree/SKILL.md)** — 决策树：选项已知、结果不确定时可估概率与后果的多阶段选择；折叠期望值并判断是否值得买信息。
- **[ergodicity](./ergodicity/SKILL.md)** — 遍历性：集合平均不等于时间平均，平均划算的赌局可能让个人出局（`v0.1-draft`）。
- **[expected-utility](./expected-utility/SKILL.md)** — 期望效用：金额非线性/破产约束下用 EU 而非只报 EV（`v0.x-draft`）。
- **[expected-value](./expected-value/SKILL.md)** — 期望值：把不确定结果量化为概率加权平均 EV=Σp·x，用于赌局、保险与公平分配直觉。
- **[explore-exploit](./explore-exploit/SKILL.md)** — 探索与利用：多臂老虎机视角，按剩余时间决定试新还是用旧（`v0.1-draft`）。
- **[grey-thinking](./grey-thinking/SKILL.md)** — 灰度认知：用可修订置信度替代非黑即白（`v0.x-draft`）。
- **[kepner-tregoe](./kepner-tregoe/SKILL.md)** — Kepner-Tregoe：IS/IS-NOT 差异找因 + MUST/WANT 决策分析（`v0.1-draft`，改编导入）。
- **[law-of-large-numbers](./law-of-large-numbers/SKILL.md)** — 大数定律：样本均值何时收敛、何时不收敛（独立同分布与厚尾）（`v0.1-draft`）。
- **[loss-function](./loss-function/SKILL.md)** — 损失函数：非对称错误代价下的行动/阈值（`v0.x-draft`）。
- **[margin-of-safety](./margin-of-safety/SKILL.md)** — 安全边际：按误差分布与越界代价在估计与承诺间留缓冲（`v0.1-draft`，改编导入）。
- **[monte-carlo](./monte-carlo/SKILL.md)** — 蒙特卡洛：对不确定输入抽样得结果分布（`v0.x-draft`）。
- **[mvp](./mvp/SKILL.md)** — MVP：以最小投入获得针对危险假设的学习信号（`v0.x-draft`）。
- **[ooda-loop](./ooda-loop/SKILL.md)** — OODA：观察—定向—决策—行动的对抗节奏闭环（`v0.x-draft`）。
- **[optimal-stopping](./optimal-stopping/SKILL.md)** — 最优停止：秘书问题与 37% 规则，先看后定的搜索截止点及其假设（`v0.1-draft`）。
- **[overfitting](./overfitting/SKILL.md)** — 过拟合：样本内漂亮、样本外失灵，区分信号与噪声（`v0.1-draft`）。
- **[oz-principle](./oz-principle/SKILL.md)** — 奥兹原则：Above the Line 问责四步（`v0.x-draft`）。
- **[planning-fallacy](./planning-fallacy/SKILL.md)** — 计划谬误：纠偏系统性低估工期/成本（`v0.x-draft`）。
- **[pre-mortem](./pre-mortem/SKILL.md)** — 事前验尸：假定已失败以生成可预防原因（`v0.x-draft`）。
- **[precautionary-principle](./precautionary-principle/SKILL.md)** — 预防原则：后果严重且不可逆而证据不足时的强 / 弱两种版本与其批评（`v0.1-draft`）。
- **[probability-thinking](./probability-thinking/SKILL.md)** — 概率论思维：事件定义与概率语言入口（`v0.x-draft`）。
- **[rapid-experimentation](./rapid-experimentation/SKILL.md)** — 快速试错：有止损的短周期实验序列（`v0.x-draft`）。
- **[real-options](./real-options/SKILL.md)** — 实物期权：可推迟、可分阶段、可放弃的决策在不确定下更有价值（`v0.1-draft`）。
- **[red-team](./red-team/SKILL.md)** — 红队：独立结构化对抗以找出可利用裂口（`v0.x-draft`）。
- **[regression-to-the-mean](./regression-to-the-mean/SKILL.md)** — 均值回归：极端结果之后的自然回落，不要误读为干预效果（`v0.1-draft`）。
- **[regret-minimization](./regret-minimization/SKILL.md)** — 后悔最小化：Bezos 式未来回望与 Savage 极小化最大后悔两种用法（`v0.1-draft`）。
- **[resulting-fallacy](./resulting-fallacy/SKILL.md)** — 结果导向谬误：把决策质量与结果好坏分开评估（`v0.1-draft`）。
- **[reversible-irreversible](./reversible-irreversible/SKILL.md)** — 可逆/不可逆决策：按反悔成本匹配速度与审查重量（`v0.x-draft`）。
- **[risk-premium](./risk-premium/SKILL.md)** — 风险溢价：无风险基准之上的风险补偿口径（`v0.x-draft`）。
- **[scenario-planning](./scenario-planning/SKILL.md)** — 情景规划：少数可信分歧未来下的稳健选项与预警（`v0.x-draft`）。
- **[sensitivity-analysis](./sensitivity-analysis/SKILL.md)** — 敏感性分析：找翻转假设与稳健区（`v0.x-draft`）。
- **[simpsons-paradox](./simpsons-paradox/SKILL.md)** — 辛普森悖论：分组与汇总结论相反时，用因果结构决定看哪个（`v0.1-draft`）。
- **[threshold-effect](./threshold-effect/SKILL.md)** — 阈值效应：剂量/规则门槛与临界点分流（`v0.x-draft`）。
- **[wrap-decision](./wrap-decision/SKILL.md)** — WRAP 决策流程：拓宽选项、检验假设、拉开距离、为犯错做准备（`v0.1-draft`）。

## Notes

- 本目录均为**可执行** Skill（何时用 / 怎么用 / 边界 / 相关模型）。
- 原「9 字段知识卡」不作主交付；有用字段可吸收进各 `SKILL.md`。
- 迁入种子：expected-value / decision-tree。
- **M2 首批**（`v0.x-draft`）：bayesian-updating / grey-thinking / reversible-irreversible / mvp / red-team / pre-mortem / ooda-loop / planning-fallacy / scenario-planning / expected-utility / base-rate。
- **M2b 第二批**（`v0.x-draft`）：monte-carlo / decision-journal / after-action-review / rapid-experimentation / probability-thinking / sensitivity-analysis / asymmetric-payoff / threshold-effect / loss-function / risk-premium / oz-principle。
- **已有@他类（本类不复制）**：凯利 → `finance-investing-models/kelly-criterion`；沉没成本 → `behavioral-biases/sunk-cost`；机会成本 → `econ-micro-markets/opportunity-cost`；满意化 → `game-theory-models/bounded-rationality`；临界质量 → `systems-complexity/tipping-point`；杠铃/反脆弱 → `learning-growth/antifragility`。
- 新建条目标 `v0.x-draft`；迁入项保留原 version。名录其余缺口见 ROADMAP。

- **导入批次（`v0.1-draft`）**：kepner-tregoe / margin-of-safety——改编自 tjboudreaux/cc-thinking-skills（MIT）的同名条目，内容按学科原始文献重写，未经盲测。

- **补缺批次（`v0.1-draft`）**：regression-to-the-mean / simpsons-paradox / resulting-fallacy / regret-minimization——参考 mattnowdev/thinking-partner（MIT）的模型清单选题，正文按学科原始文献重写，未经盲测。

- **补缺批次（`v0.1-draft`）**：optimal-stopping / explore-exploit / real-options / overfitting / confidence-interval / law-of-large-numbers / wrap-decision / ergodicity / precautionary-principle——对照 kcchien/model-thinking（MIT）找出的缺口选题，正文按学科原始文献重写，未经盲测。

## Other categories

[`behavioral-biases`](../behavioral-biases/) · [`business`](../business/) · [`cognitive-thinking-tools`](../cognitive-thinking-tools/) · [`econ-macro-theories`](../econ-macro-theories/) · [`econ-micro-markets`](../econ-micro-markets/) · [`efficiency-execution`](../efficiency-execution/) · [`finance-investing-models`](../finance-investing-models/) · [`game-theory-models`](../game-theory-models/) · [`learning-growth`](../learning-growth/) · [`strategy-competition`](../strategy-competition/) · [`systems-classic-effects`](../systems-classic-effects/) · [`systems-complexity`](../systems-complexity/) · [`thinking-models`](../thinking-models/)
