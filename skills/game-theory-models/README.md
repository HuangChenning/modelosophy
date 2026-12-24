# Game Theory & Strategy

博弈论与策略互动相关的可执行 Skill。

与兄弟分类分流：策略互动与均衡；产业竞争结构/护城河见 `strategy-competition/`，微观市场失灵见 `econ-micro-markets/`。

路径：`skills/game-theory-models/<skill-name>/SKILL.md`。

本分类合计 **33** 条（1 入门切片 + 需求清单 30 条 draft）。

## Skills

- **[auction-theory](./auction-theory/SKILL.md)** — 拍卖理论：规则引导出价策略
- **[backward-induction](./backward-induction/SKILL.md)** — 逆向归纳法：从最后一步倒推最优决策
- **[batna](./batna/SKILL.md)** — BATNA：以谈不成时的最佳替代方案定底线，找可协议区间并扩大共同价值（`v0.1-draft`）。
- **[bayesian-games](./bayesian-games/SKILL.md)** — 贝叶斯博弈：不完全信息下的信念博弈
- **[bounded-rationality](./bounded-rationality/SKILL.md)** — 有限理性与满意化：不求最优只求够好
- **[boxed-pigs](./boxed-pigs/SKILL.md)** — 智猪博弈：小猪搭大猪便车
- **[centipede-game](./centipede-game/SKILL.md)** — 蜈蚣博弈：理性早停 vs 现实合作
- **[chicken-game](./chicken-game/SKILL.md)** — 斗鸡博弈：谁先退让谁输，对撞两败俱伤
- **[cooperative-games](./cooperative-games/SKILL.md)** — 合作博弈与联盟：集体如何分蛋糕
- **[coordination-game](./coordination-game/SKILL.md)** — 协调博弈：多均衡下倾向选同一个
- **[core](./core/SKILL.md)** — 核（Core）：任何联盟都无法改进的分配集
- **[dictator-game](./dictator-game/SKILL.md)** — 独裁者博弈：无拒绝权下的给予
- **[evolutionary-stable-strategy](./evolutionary-stable-strategy/SKILL.md)** — 演化博弈与 ESS：演化稳定策略不可被入侵
- **[folk-theorem](./folk-theorem/SKILL.md)** — 无名氏定理：无限重复下合作可持续
- **[game-theory](./game-theory/SKILL.md)** — 博弈论（入门切片）：参与人/策略/收益、优势策略、纳什直觉、囚徒困境结构示范
- **[hawk-dove](./hawk-dove/SKILL.md)** — 鹰鸽博弈：攻击与退让的演化权衡
- **[matching-theory](./matching-theory/SKILL.md)** — 匹配理论（Gale–Shapley）：稳定匹配求婚算法
- **[mechanism-design](./mechanism-design/SKILL.md)** — 机制设计：逆向设计规则达成目标
- **[minimax-theorem](./minimax-theorem/SKILL.md)** — 最小最大定理：零和最优防御
- **[nash-equilibrium](./nash-equilibrium/SKILL.md)** — 纳什均衡：无人愿单方面改变策略的稳定态
- **[positive-negative-sum-game](./positive-negative-sum-game/SKILL.md)** — 正和/负和博弈：合作创造增量、对抗损耗总量
- **[prisoners-dilemma](./prisoners-dilemma/SKILL.md)** — 囚徒困境：个体理性导致集体非理性
- **[repeated-games](./repeated-games/SKILL.md)** — 重复博弈：长期互动催生合作（一报还一报）
- **[schelling-point](./schelling-point/SKILL.md)** — 谢林点：无沟通时自然汇聚的选项
- **[shapley-value](./shapley-value/SKILL.md)** — 夏普利值：按边际贡献公平分配
- **[signaling-games](./signaling-games/SKILL.md)** — 信号博弈：发送方与接收方的信息较量
- **[skin-in-the-game](./skin-in-the-game/SKILL.md)** — 风险共担：给建议或做决策的人是否承担下行后果（`v0.1-draft`）。
- **[stag-hunt](./stag-hunt/SKILL.md)** — 猎鹿博弈：合作收益大，但需要互信
- **[subgame-perfect-equilibrium](./subgame-perfect-equilibrium/SKILL.md)** — 子博弈精炼均衡：剔除不可信威胁
- **[travelers-dilemma](./travelers-dilemma/SKILL.md)** — 旅行者困境：追求自身最优反而双输
- **[trust-game](./trust-game/SKILL.md)** — 信任博弈：先付出赌对方回报
- **[ultimatum-game](./ultimatum-game/SKILL.md)** — 最后通牒博弈：宁可两败俱伤也要惩罚不公
- **[zero-sum-game](./zero-sum-game/SKILL.md)** — 零和博弈：一方所得必为另一方所失

## Notes

- 本目录均为**可执行** Skill（何时用 / 怎么用 / 边界 / 相关模型）。
- 新建 30 条均为 `version: v0.x-draft`；`game-theory` 保持既有入门切片（未把 30 条塞进单文件）。
- 护城河 / 波特五力 → [`strategy-competition`](../strategy-competition/)；长线思考 → [`thinking-models`](../thinking-models/)。
- 原「9 字段知识卡」不作主交付；有用字段可吸收进各 `SKILL.md`。
- **缺口 / 后续**：混策略完整计算教学、完美贝叶斯均衡（PBE）专条、收益等价定理细目、不可转让效用（NTU）合作博弈、策略性误报的匹配机制专论、evals 压力测试与 `skill-creator` 后处理尚未做。

- **补缺批次（`v0.1-draft`）**：batna——参考 mattnowdev/thinking-partner（MIT）的模型清单选题，正文按学科原始文献重写，未经盲测。

- **补缺批次（`v0.1-draft`）**：skin-in-the-game——对照 kcchien/model-thinking（MIT）找出的缺口选题，正文按学科原始文献重写，未经盲测。

## Other categories

[`behavioral-biases`](../behavioral-biases/) · [`business`](../business/) · [`cognitive-thinking-tools`](../cognitive-thinking-tools/) · [`decision-probability`](../decision-probability/) · [`econ-macro-theories`](../econ-macro-theories/) · [`econ-micro-markets`](../econ-micro-markets/) · [`efficiency-execution`](../efficiency-execution/) · [`finance-investing-models`](../finance-investing-models/) · [`learning-growth`](../learning-growth/) · [`strategy-competition`](../strategy-competition/) · [`systems-classic-effects`](../systems-classic-effects/) · [`systems-complexity`](../systems-complexity/) · [`thinking-models`](../thinking-models/)
