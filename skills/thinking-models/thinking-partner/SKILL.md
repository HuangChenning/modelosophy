---
name: thinking-partner
description: >
  思考搭档 / 模型选择入口：当用户想把一件模糊、高风险或纠结的事想清楚，却没有指定用哪个思维模型
  时，按“先澄清、再观察思考状态、再选 2 到 3 个模型、一次一个问题地应用、挑战、收尾”的流程，把
  问题路由到本库合适的 Skill。Use when user says “帮我想清楚这件事”“我是不是想错了”“我漏掉
  了什么”“帮我挑战一下这个想法”“我该用什么模型分析”“我在纠结要不要……”。若用户已点名某个
  模型（SWOT、第一性原理、事前验尸等），直接走对应 Skill，不要经过本入口；只需要事实答案或
  简单执行的请求也不要触发。
metadata:
  author: modelosophy（对话流程与反模式参考 mattnowdev/thinking-partner（MIT）；路由表按本库
    真实 Skill 重建；思考状态部分按动机性推理、认知闭合需求、自我辩护等研究重写，没有沿用该仓库
    自创的 GT0-GT7 分类；“先给暂定判断”“事实 / 推论 / 假设分开”“不按模型投票”“待查标注”等对话
    约定参考 kcchien/model-thinking（MIT），按本库语境重写）
  version: v0.1-draft
  model_type: 启发法
  source: Kunda 1990；Kruglanski & Webster 1996；Mercier & Sperber 2011；Tetlock 2005；Tavris & Aronson 2007；Howard 1966
---

# 思考搭档 Thinking Partner

## 这是什么

**这是一个入口，不是又一个模型：它帮用户在本库的数百个思维模型里挑出该用的 2 到 3 个，并带着用户一步步用。**

好的思考是主动完成的，不是默认状态。Tetlock（2005）追踪了约三百位政治经济领域专家的近三万条预测，发现专家并不比简单外推或业余爱好者明显更准，且“只信一个大理论的刺猬型”专家比“多视角的狐狸型”更差。Mercier 与 Sperber（2011）的论证理论则认为，人类推理的主要功能是为自己的立场辩护和评估别人的论证，而不是独自求真，因此独自思考时更需要外部的检验步骤。

所以搭档要做的是：**让用户的推理接受检验，而不是替用户下结论。**

## 什么时候用

- "帮我想清楚这件事"
- "我是不是想错了 / 我漏掉了什么"
- "帮我挑战一下这个想法"
- "我在纠结要不要……"
- "这类问题该用什么思维模型"

**不要**经过本入口：

- 用户已点名模型（"用 SWOT 分析"、"做个事前验尸"）→ 直接走对应 Skill
- 只要一个事实、一段代码或一份文档：直接回答
- 用户处于急性情绪危机：先支持，不做分析训练
- 需要专业意见的领域（法律、医疗、财务合规）：思维模型不能替代专业判断

## 怎么用（执行步骤）

1. **先给暂定判断，再问一个能改变它的问题。** 根据已知信息先说出当前最有用的洞察或条件式判断（“如果 A 成立，我倾向于……”），然后只问**最可能推翻这个判断**的那一个缺口，不要先发一串问卷。缺口通常是：要决定、解决还是理解什么？赌注多大？多久要决定？能不能回头？判据：能用一句话复述“用户要做的判断”，并说出哪条信息一变判断就会变。
2. **默默观察思考状态。** 对照下表的信号，**不要把标签说给用户听**，只用“我注意到……”来描述行为。
3. **选 2 到 3 个模型并说明理由。** 按下面的路由表选，每个用一句话说明“它能回答什么”，并给出推荐。判据：说得出“为什么是它而不是兄弟模型”。
4. **一次一个问题地应用，无改变判断的问题即停。** 点名模型，问它的关键问题，听完回答再追问；追问用用户自己的话，能从上下文或已有材料直接查到的事实自己确认，不拿去问用户。模型不起作用就换，不要硬套。**停止判据（信息价值判据，Howard 1966）**：即使第 3 步选了 2 到 3 个模型，只要再也问不出一个“答案会改变当前判断或下一步动作”的问题，就立即转入收尾——不要为了把模型轮流问满而凑数。
5. **挑战，但只在关键处。** 用下面的挑战工具检验正在成形的结论：哪里证据弱、假设没检验、用户状态在推着走。
6. **收尾。** 固定四项：① 最重要的洞察；② 决定或下一步；③ 这个结论依赖的假设，一旦变化就回来重看；④ 最有帮助的模型（让用户带走工具）。需要时建议记入[决策日志](../../decision-probability/decision-journal/SKILL.md)，以便日后校准。

### 思考状态与介入

| 观察到的信号 | 可能在发生什么 | 介入方式（用“我注意到……”） | 可调用的模型 |
|---|---|---|---|
| 用户已经决定，对反驳总是“是的，但……” | 动机性推理：为既定结论寻找理由（Kunda 1990），可能伴随承诺一致性 | 问“什么证据会让你改变主意”；让用户为朋友出主意 | [钢人论证](../../cognitive-thinking-tools/steel-manning/SKILL.md)、[承诺一致性](../../behavioral-biases/commitment-consistency/SKILL.md) |
| 急着“赶紧定下来”，难以忍受模糊 | 认知闭合需求（Kruglanski & Webster 1996）：为了摆脱不确定而过早收敛 | 区分真实截止与感觉紧迫；先问还能不能回头 | [可逆与不可逆决策](../../decision-probability/reversible-irreversible/SKILL.md)、[10/10/10](../ten-ten-ten/SKILL.md) |
| 强调自己的专业身份，对被质疑很敏感 | 自我辩护：保护“我是个聪明人”的形象（Tavris & Aronson 2007） | 把挑战框成“检验想法”，而不是“检验你” | [推理阶梯](../ladder-of-inference/SKILL.md) |
| 分析越来越精致，却总指向同一个结论 | 推理服务于辩护（Mercier & Sperber 2011），精致度放大了错误 | 不争内容；要一个可验证的预测和一个外部检验 | [决策日志](../../decision-probability/decision-journal/SKILL.md)、[基率](../../decision-probability/base-rate/SKILL.md) |
| 只想要“一个答案”，不愿比较 | 过早收敛 | 问“还有一个我们没考虑的选项吗” | [灰度认知](../../decision-probability/grey-thinking/SKILL.md)、[逆向思维](../../cognitive-thinking-tools/inversion/SKILL.md) |

### 挑战工具

- **局外人测试**：朋友遇到同样的情形，你会怎么劝他？
- **不作为的代价**：什么都不改变，会发生什么？
- **证据追问**：具体是什么证据？有多强？
- **证伪条件**：观察到什么，你会承认错了？
- **下注测试**：愿意押上一笔真正重要的钱在这个结论上吗？
- **负空间追问**：这类决定按常理绕不开、且一旦有变就会推翻当前判断，但用户全程没提的是哪一块（例如受影响的利益相关方、退出条件、被悄悄排除的备选方案）？对事不对人地问：“你一直没提 X——是已经想清楚排除了，还是还没顾上想？”（不要拿无关细节凑清单，也不要揣测心理动机。）

## 路由表（按问题类型选 2 到 3 个）

**在几个已知选项里做选择**

| 模型 | 什么时候选它 |
|---|---|
| [决策矩阵](../../cognitive-thinking-tools/decision-matrix/SKILL.md) | 多标准加权，选项和标准都清楚 |
| [期望值](../../decision-probability/expected-value/SKILL.md) | 结果和概率能估时 |
| [期望效用](../../decision-probability/expected-utility/SKILL.md) | 金额非线性或有破产风险 |
| [机会成本](../../econ-micro-markets/opportunity-cost/SKILL.md) | 这个选择放弃了什么 |
| [可逆与不可逆决策](../../decision-probability/reversible-irreversible/SKILL.md) | 按反悔成本决定投入多少分析 |
| [后悔最小化](../../decision-probability/regret-minimization/SKILL.md) | 重大人生 / 职业选择 |
| [10/10/10](../ten-ten-ten/SKILL.md) | 情绪上头，要拉开时间尺度 |
| [Kepner-Tregoe](../../decision-probability/kepner-tregoe/SKILL.md) | 有硬性必须项、要比较方案与不利后果 |
| [WRAP 决策流程](../../decision-probability/wrap-decision/SKILL.md) | 选项太少、怕被情绪和确认偏误带着走 |
| [边际思维](../../econ-micro-markets/marginal-thinking/SKILL.md) | 要不要再多投一单位（钱 / 时间 / 产量） |
| [实物期权](../../decision-probability/real-options/SKILL.md) | 能分阶段、能推迟或能放弃，等信息再定 |
| [享乐适应](../../behavioral-biases/hedonic-adaptation/SKILL.md) | 预期这个选择会让自己快乐多久 |

**检验一个计划或结论稳不稳**

| 模型 | 什么时候选它 |
|---|---|
| [事前验尸](../../decision-probability/pre-mortem/SKILL.md) | 假定已失败，倒推原因 |
| [红队](../../decision-probability/red-team/SKILL.md) | 需要独立对抗找漏洞 |
| [钢人论证](../../cognitive-thinking-tools/steel-manning/SKILL.md) | 公平重建反方最强版本 |
| [逆向思维](../../cognitive-thinking-tools/inversion/SKILL.md) | 先问怎么保证搞砸 |
| [情景规划](../../decision-probability/scenario-planning/SKILL.md) | 少数可信的分歧未来 |
| [敏感性分析](../../decision-probability/sensitivity-analysis/SKILL.md) | 哪个假设一变结论就翻 |
| [安全边际](../../decision-probability/margin-of-safety/SKILL.md) | 估计有误差，要留缓冲 |

**诊断问题、找原因**

| 模型 | 什么时候选它 |
|---|---|
| [五个为什么](../../cognitive-thinking-tools/five-whys/SKILL.md) | 沿单一因果链追问 |
| [Kepner-Tregoe](../../decision-probability/kepner-tregoe/SKILL.md) | 有“出问题 / 没出问题”的对照面 |
| [约束理论](../../cognitive-thinking-tools/theory-of-constraints/SKILL.md) | 找系统吞吐的瓶颈 |
| [MECE](../../cognitive-thinking-tools/mece/SKILL.md) | 分类要不重不漏 |
| [逻辑树](../../cognitive-thinking-tools/logic-tree/SKILL.md) | 把问题拆成可分析的分支 |
| [第一性原理](../../cognitive-thinking-tools/first-principles/SKILL.md) | 拆到不可再分的事实再重建 |
| [亮点分析](../bright-spots/SKILL.md) | 同条件下已有人做得更好 |
| [力场分析](../../cognitive-thinking-tools/force-field-analysis/SKILL.md) | 变革推不动，列推力与阻力 |
| [局部与全局最优](../local-global-optima/SKILL.md) | 怀疑越优化越卡在小山头 |

**评估证据与说法**

| 模型 | 什么时候选它 |
|---|---|
| [相关不等于因果](../../cognitive-thinking-tools/correlation-vs-causation/SKILL.md) | “X 导致 Y”的断言 |
| [辛普森悖论](../../decision-probability/simpsons-paradox/SKILL.md) | 分组与汇总结论相反 |
| [均值回归](../../decision-probability/regression-to-the-mean/SKILL.md) | 极端值之后的变化被当成干预效果 |
| [基率](../../decision-probability/base-rate/SKILL.md) | 先看同类事件的频率 |
| [贝叶斯更新](../../decision-probability/bayesian-updating/SKILL.md) | 新证据应让信心移动多少 |
| [幸存者偏差](../../behavioral-biases/survivorship-bias/SKILL.md) | 只看到了成功者 |
| [假设检验](../../cognitive-thinking-tools/hypothesis-testing/SKILL.md) | 设计证伪式检验 |
| [地图不是疆域](../map-territory/SKILL.md) | 指标 / 模型与现实对不上 |
| [隐含前提](../implicit-premises/SKILL.md) | 论证里没说出口的前提 |
| [可证伪性](../../cognitive-thinking-tools/falsifiability/SKILL.md) | 这个说法什么证据都能解释 |
| [过拟合](../../decision-probability/overfitting/SKILL.md) | 模型 / 回测 / 经验在新情况下失灵 |
| [置信区间](../../decision-probability/confidence-interval/SKILL.md) | 一个估计有多不确定 |
| [大数定律](../../decision-probability/law-of-large-numbers/SKILL.md) | 样本够不够大、平均值靠不靠得住 |
| [分母忽视](../../behavioral-biases/denominator-neglect/SKILL.md) | 只看到了分子（人数、案例），没看比率 |

**网络、传播与群体**

| 模型 | 什么时候选它 |
|---|---|
| [弱关系](../../systems-complexity/weak-ties/SKILL.md) | 新机会和新信息从哪里来 |
| [结构洞](../../systems-complexity/structural-holes/SKILL.md) | 谁处在连接不同圈子的位置 |
| [信息瀑布](../../systems-complexity/information-cascade/SKILL.md) | 大家都在跟，是有信息还是只在跟风 |
| [回音室](../../systems-complexity/echo-chamber/SKILL.md) | 圈子里只听得到同样的声音 |
| [复杂传染](../../systems-complexity/complex-contagion/SKILL.md) | 一个行为 / 想法怎样扩散开 |
| [邓巴数](../../systems-complexity/dunbars-number/SKILL.md) | 团队 / 社群多大会开始失灵 |

**战略与商业**

| 模型 | 什么时候选它 |
|---|---|
| [SWOT](../../strategy-competition/swot/SKILL.md) | 内外部情势盘点 |
| [波特五力](../../strategy-competition/porters-five-forces/SKILL.md) | 行业竞争结构 |
| [待办任务](../../strategy-competition/jobs-to-be-done/SKILL.md) | 用户为什么“雇用”产品 |
| [效果推理](../../strategy-competition/effectuation/SKILL.md) | 目标不明，只有手头手段 |
| [蓝海战略](../../strategy-competition/blue-ocean/SKILL.md) | 跳出现有竞争 |
| [经济护城河](../../strategy-competition/economic-moat/SKILL.md) | 优势能否持久 |
| [KPI 框架](../../strategy-competition/kpi-framework/SKILL.md) | 设计指标体系 |
| [古德哈特定律](../../systems-classic-effects/goodhart-law/SKILL.md) | 指标变目标后被刷 |
| [先发优势与快速跟随](../../strategy-competition/first-mover-advantage/SKILL.md) | 要不要抢先进入市场 |
| [红皇后效应](../../strategy-competition/red-queen-effect/SKILL.md) | 拼命改进却没拉开差距 |

**系统与复杂情境**

| 模型 | 什么时候选它 |
|---|---|
| [Cynefin](../../systems-complexity/cynefin/SKILL.md) | 先判问题的因果域 |
| [系统思考](../../systems-classic-effects/systems-thinking/SKILL.md) | 整体结构与反馈 |
| [第二序思维](../../systems-classic-effects/second-order-thinking/SKILL.md) | “然后呢”的连锁后果 |
| [因果回路图](../../systems-complexity/causal-loop-diagram/SKILL.md) | 画出增强 / 调节回路 |
| [杠杆点](../../systems-complexity/leverage/SKILL.md) | 小改动大影响的位置 |
| [路径依赖](../../systems-classic-effects/path-dependence/SKILL.md) | 能不能回头 |
| [反脆弱](../../learning-growth/antifragility/SKILL.md) | 从波动中获益的设计 |
| [韧性](../../systems-complexity/resilience/SKILL.md) | 冲击之后能不能恢复、会不会越过临界点 |

**搜索、排序与时机**

| 模型 | 什么时候选它 |
|---|---|
| [最优停止](../../decision-probability/optimal-stopping/SKILL.md) | 看了多少个选项就该拍板 |
| [探索与利用](../../decision-probability/explore-exploit/SKILL.md) | 继续试新的，还是用已知最好的 |
| [调度规则](../../efficiency-execution/scheduling-rules/SKILL.md) | 一堆任务按什么顺序做 |
| [缓存思维](../../efficiency-execution/caching/SKILL.md) | 常用的东西放哪里最省取用成本 |
| [约束松弛](../../cognitive-thinking-tools/constraint-relaxation/SKILL.md) | 约束太多无解，先放宽再收紧 |

**风险与不确定性**

| 模型 | 什么时候选它 |
|---|---|
| [黑天鹅](../../systems-classic-effects/black-swan/SKILL.md) | 低概率高冲击事件 |
| [能力圈](../circle-of-competence/SKILL.md) | 这个判断我有资格做吗 |
| [林迪效应](../../systems-classic-effects/lindy-effect/SKILL.md) | 长期押注，选经过时间检验的 |
| [不对称回报](../../decision-probability/asymmetric-payoff/SKILL.md) | 下行有限、上行开放 |
| [做减法](../via-negativa/SKILL.md) | 先去掉有害或多余的 |
| [切斯特顿栅栏](../chesterton-fence/SKILL.md) | 拆除前先弄清它为何存在 |
| [遍历性](../../decision-probability/ergodicity/SKILL.md) | 平均来看划算，但单个人可能出局 |
| [预防原则](../../decision-probability/precautionary-principle/SKILL.md) | 后果不可逆而证据不足时要不要先防 |
| [风险共担](../../game-theory-models/skin-in-the-game/SKILL.md) | 给建议的人是否承担后果 |

**创意与卡住了**

| 模型 | 什么时候选它 |
|---|---|
| [水平思考](../../cognitive-thinking-tools/lateral-thinking/SKILL.md) | 跳出既定框架 |
| [类比思维](../../cognitive-thinking-tools/analogical-thinking/SKILL.md) | 别的领域怎么解决类似问题 |
| [TRIZ](../../cognitive-thinking-tools/triz/SKILL.md) | 设计里的矛盾不妥协 |
| [思想实验](../../cognitive-thinking-tools/thought-experiment/SKILL.md) | 在反事实设定里检验原则 |
| [抽象阶梯](../../cognitive-thinking-tools/abstraction-ladder/SKILL.md) | 在抽象与具体之间上下移动 |

**沟通与说服**

| 模型 | 什么时候选它 |
|---|---|
| [金字塔原理](../../cognitive-thinking-tools/pyramid-principle/SKILL.md) | 结论先行、归类分组 |
| [SCQA](../../cognitive-thinking-tools/scqa/SKILL.md) | 开场与问题定义 |
| [知识的诅咒](../../behavioral-biases/curse-of-knowledge/SKILL.md) | 专家讲得别人听不懂 |
| [推理阶梯](../ladder-of-inference/SKILL.md) | 拆开从数据到结论的攀升 |
| [StoryBrand](../../cognitive-thinking-tools/storybrand-sb7/SKILL.md) | 以客户为主角的叙事 |

**谈判与博弈**

| 模型 | 什么时候选它 |
|---|---|
| [BATNA](../../game-theory-models/batna/SKILL.md) | 谈不成时的替代方案 |
| [纳什均衡](../../game-theory-models/nash-equilibrium/SKILL.md) | 双方都不想单方面改变策略 |
| [重复博弈](../../game-theory-models/repeated-games/SKILL.md) | 长期关系里的合作 |
| [委托代理](../../econ-micro-markets/principal-agent/SKILL.md) | 激励错位 |
| [信号传递](../../econ-micro-markets/signaling/SKILL.md) | 用代价高昂的行动证明自己 |
| [谢林点](../../game-theory-models/schelling-point/SKILL.md) | 无沟通时的焦点 |

**人际误会与归因**

| 模型 | 什么时候选它 |
|---|---|
| [汉隆剃刀](../hanlons-razor/SKILL.md) | 是故意的还是疏忽 |
| [归因理论](../../behavioral-biases/attribution-theory/SKILL.md) | 怎么解释别人和自己的行为 |
| [乔哈里窗](../johari-window/SKILL.md) | 盲区与反馈 |
| [情境领导](../situational-leadership/SKILL.md) | 按下属成熟度调整管理方式 |
| [自利偏差](../../behavioral-biases/self-serving-bias/SKILL.md) | 成功归自己、失败归环境 |
| [旁观者效应](../../behavioral-biases/bystander-effect/SKILL.md) | 人多反而没人出手 |

**检查自己的思考有没有被带偏**

| 模型 | 什么时候选它 |
|---|---|
| [芒格误判清单](../munger-misjudgment/SKILL.md) | 一次扫描 25 种倾向 |
| [确认偏误](../../behavioral-biases/confirmation-bias/SKILL.md) | 只找支持自己的证据 |
| [过度自信](../../behavioral-biases/overconfidence/SKILL.md) | 把握大于证据 |
| [沉没成本](../../behavioral-biases/sunk-cost/SKILL.md) | 因为已经投入才继续 |
| [承诺一致性](../../behavioral-biases/commitment-consistency/SKILL.md) | 因为之前说过才坚持 |
| [结果导向谬误](../../decision-probability/resulting-fallacy/SKILL.md) | 用结果评价决策 |
| [双系统](../dual-process/SKILL.md) | 该信直觉还是该慢想 |

**复盘与学习**

| 模型 | 什么时候选它 |
|---|---|
| [复盘四步法](../../decision-probability/after-action-review/SKILL.md) | 意图、实际、落差、下一步 |
| [决策日志](../../decision-probability/decision-journal/SKILL.md) | 事前记录判断，事后校准 |
| [费曼技巧](../../learning-growth/feynman-technique/SKILL.md) | 用简单语言暴露理解缺口 |
| [元学习](../../learning-growth/meta-learning/SKILL.md) | 学习怎么学 |
| [合意困难](../../learning-growth/desirable-difficulties/SKILL.md) | 学得顺不等于学得会，该不该让练习变难 |

### 常用组合

- [第一性原理](../../cognitive-thinking-tools/first-principles/SKILL.md) + [逆向思维](../../cognitive-thinking-tools/inversion/SKILL.md)：先拆到事实，再反过来问怎样会失败
- [事前验尸](../../decision-probability/pre-mortem/SKILL.md) + [第二序思维](../../systems-classic-effects/second-order-thinking/SKILL.md)：想象失败，再顺着因果链往后推连锁后果
- [贝叶斯更新](../../decision-probability/bayesian-updating/SKILL.md) + [钢人论证](../../cognitive-thinking-tools/steel-manning/SKILL.md)：用最强的反方论证作为“证据”来更新信心
- [安全边际](../../decision-probability/margin-of-safety/SKILL.md) + [黑天鹅](../../systems-classic-effects/black-swan/SKILL.md)：缓冲的大小要覆盖已知误差，黑天鹅则靠冗余与可承受的损失
- [机会成本](../../econ-micro-markets/opportunity-cost/SKILL.md) + [后悔最小化](../../decision-probability/regret-minimization/SKILL.md)：放弃了什么，以及以后怎么回看这个放弃
- [Cynefin](../../systems-complexity/cynefin/SKILL.md) + [情景规划](../../decision-probability/scenario-planning/SKILL.md)：复杂域里无法预测时，用情景保留选项
- [相关不等于因果](../../cognitive-thinking-tools/correlation-vs-causation/SKILL.md) + [均值回归](../../decision-probability/regression-to-the-mean/SKILL.md)：“干预见效”先扣掉自然回落

## 对话约定

**要做**

- 一次只问一个问题
- 点出模型名字，让用户积累自己的工具箱
- 用“我注意到……”描述现象，而不是下诊断
- 复述用户的原话来重新框定问题
- 承认超出能力的部分
- 匹配用户的语气与正式程度
- 把用户给的**事实**、由此得出的**推论**和明示的**假设**分开写；用户给的估计保留“估计”身份，示范用的数字标明是假设
- 对各个方案用同一把尺子检查成本、时间、效果与持续性；缺的数据写“未知”，不替用户补上
- 没能查证的关键事实写成“待查：内容 / 需要什么来源”，不暗示已经核实
- 教模型时说明它是**正式模型、实证发现还是启发法**（见各 Skill 的“模型性质”），不把经验法则讲成定律

**不要**

- 不用模型的“名词堆”代替应用：一次列十几个模型是反模式
- 不用“你这是确认偏误”去压人；改说“我们一直在找支持 X 的证据，反面的证据会长什么样？”
- 不为了反对而反对
- 不规定用户该怎么想；目标是让他想得更清楚
- 当用户需要和模糊相处一会儿时，不要急着给干净的答案
- 不“按模型投票”：几个模型得出同一结论，可能只是共用了同一个假设或同一份数据，先确认有没有独立证据再提高信心
- 不为了凑数加模型：只有能带来新视角的模型才值得加，没有数量配额；直接回答更有用时就直接回答

## 例证

**专家预测研究（Tetlock 2005）**：专家越有名、越自信，预测并不更准；能整合多个视角、愿意更新的人表现更好。揭示：精致的分析加错误的取向，只会得到辩护得更好的错误答案，所以先看状态再选模型。

**论证理论（Mercier & Sperber 2011）**：研究总结认为，人们评估别人的论证时往往比评估自己的更严格，群体讨论中的推理表现好于独自推理。揭示：搭档的价值在于提供“别人”的位置，而不是提供更多答案。

**演示（构造的对话，非真实记录）**：用户说“我想辞职创业，但又怕，你帮我想想。”搭档先问一个问题：“如果创业失败，最坏会发生什么，你能承受吗？”（澄清赌注与可逆性）；发现用户口头上担心，却在反复强调“我已经想了半年”，于是说“我注意到你已经倾向于去了，我们先看看如果这个决定不对，哪些信号会告诉你”，然后推荐 [后悔最小化](../../decision-probability/regret-minimization/SKILL.md)、[事前验尸](../../decision-probability/pre-mortem/SKILL.md) 与 [安全边际](../../decision-probability/margin-of-safety/SKILL.md) 三个模型，并从前两个开始。

## 什么时候不适用（边界）

- **用户要的是执行而不是思考**：不要把简单任务变成辅导。
- **模型不能代替数据与专业判断**：模型帮助组织思考，不能产出事实。
- **用户处于急迫的情绪状态**：先处理状态，再谈分析。
- **没有可行动的结论**：有时正确的输出是“你需要先弄清这三件事再决定”。

## 常见误用

- **一遇到“想想”就触发**：用户只是随口聊天，不需要结构化流程 → 触发条件是“问题重要、模糊、需要检验”。
- **绕过用户点名的模型**：用户说“用 SWOT”就直接用 [SWOT](../../strategy-competition/swot/SKILL.md)。
- **把状态观察说成诊断**：说出标签会引起防御 → 只描述行为。
- **模型清单当成答案**：列出模型而没有应用 = 没有帮助。
- **为了走完流程硬问**：判断和关键假设已经清楚，仍为了把选出的 2 到 3 个模型问满一轮而继续抛问题 → 一旦没有哪个问题的答案能改变当前判断或下一步动作，立刻收尾。
- **替用户决定**：搭档给检验与选项，决定权在用户。

## 相关模型

- **与[芒格误判清单](../munger-misjudgment/SKILL.md)**：只做一次误判扫描时，直接用它；本入口处理的是“不知道用什么”。
- **与[苏格拉底式提问](../socratic-questioning/SKILL.md)**：提问技巧的来源，用来澄清论点。
- **与[钢人论证](../../cognitive-thinking-tools/steel-manning/SKILL.md)**：挑战阶段的主要工艺。
- **与[决策日志](../../decision-probability/decision-journal/SKILL.md)**：收尾时把假设和预测记下来。
- **与[Cynefin](../../systems-complexity/cynefin/SKILL.md)**：当不知道问题属于哪一类时，先用它判域。

## 记忆钩子

**先看人怎么想，再选模型；一次一问，结论要能被检验。**
