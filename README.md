<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="modelosophy — the project name beside a funnel-and-drop distillation mark">
</p>

modelosophy turns centuries of human thinking frameworks into AI Skills an agent can call.

SWOT, first principles, MECE, compound thinking, second-order thinking — each mental model becomes an independent, composable Skill instead of a paragraph in a wiki. An AI agent uses them the way a person would: to break down a problem, build a strategy, or make a decision.

## What's here now

This repository is early. There are **441** executable Skills under `skills/<category>/` (category READMEs remain the per-domain index; `_templates` is not a skill). Every Skill carries a `metadata.model_type` tag (`正式模型` formal model / `实证发现` empirical finding / `启发法` heuristic) so heuristics are not taught as universal laws.

**389 of the 441 Skills have completed Socratic self-checks, test set creation (>=10 test prompts per skill covering 4 categories with >=2 correctness traps), `quick_validate.py` structure validation, and independent blind testing, and are `version: v1.0`. The other 52 are `v0.1-draft` and have not been blind-tested: 10 were adapted from [tjboudreaux/cc-thinking-skills](https://github.com/tjboudreaux/cc-thinking-skills) (MIT), 13 were added after reviewing [mattnowdev/thinking-partner](https://github.com/mattnowdev/thinking-partner) (MIT) — 12 models plus the `thinking-partner` entry-point router — and 29 were added after a gap audit against [kcchien/model-thinking](https://github.com/kcchien/model-thinking) (MIT), all rewritten from primary sources with 7–14 eval cases each. The lateral-thinking toolkit (`provocation`, `random-stimulus`, `concept-fan`, `scamper`, `reverse-brainstorming`, routed from `lateral-thinking`) was added after reviewing [danium/lateral-thinking](https://github.com/danium/lateral-thinking) (MIT) and went through the full v1.0 gate; `critical-thinking` absorbed a "price the verdict" step (base rate → range → falsifier) after reviewing [Johna2an/critical-thinking](https://github.com/Johna2an/critical-thinking) (MIT). Reviewing [bevibing/socrates-skill](https://github.com/bevibing/socrates-skill) exposed a same-name misfire, so `socratic-questioning` (elenchus: stress-testing a claim) now explicitly routes "teach me Socratically" requests to `zpd` / `self-explanation`, and notes that a "never give the answer" rule conflicts with worked-example evidence for novices; reviewing [Jekudy/grillme-skill](https://github.com/Jekudy/grillme-skill) added a value-of-information stopping rule and a negative-space check to `thinking-partner`. Neither repository's content was copied.**

Useful fields from an earlier “9-field card” draft (author, misuse, memory hook, …) may be absorbed into executable `SKILL.md` sections; cards are **not** the primary deliverable. Plan: [`ROADMAP.md`](ROADMAP.md). Repository-level history: [`CHANGELOG.md`](CHANGELOG.md).

Category snapshot (full per-skill blurbs: [Skill catalog](#skill-catalog)):

| Category | Total | `v1.0` | `v0.x-draft` | Index |
| --- | ---: | ---: | ---: | --- |
| [Business / Org Intel](skills/business/README.md) | 6 | 6 | 0 | [index](#business-/-org-intel6) |
| [Thinking Models](skills/thinking-models/README.md) | 32 | 25 | 7 | [index](#thinking-models32) |
| [Cognitive Thinking Tools](skills/cognitive-thinking-tools/README.md) | 43 | 38 | 5 | [index](#cognitive-thinking-tools43) |
| [Decision & Probability](skills/decision-probability/README.md) | 39 | 24 | 15 | [index](#decision--probability39) |
| [Learning & Growth](skills/learning-growth/README.md) | 31 | 30 | 1 | [index](#learning--growth31) |
| [Strategy & Competition](skills/strategy-competition/README.md) | 35 | 31 | 4 | [index](#strategy--competition35) |
| [Efficiency & Execution](skills/efficiency-execution/README.md) | 33 | 31 | 2 | [index](#efficiency--execution33) |
| [Systems & Complexity](skills/systems-complexity/README.md) | 31 | 23 | 8 | [index](#systems--complexity31) |
| [Macroeconomic Theories](skills/econ-macro-theories/README.md) | 30 | 30 | 0 | [index](#macroeconomic-theories30) |
| [Microeconomics & Markets](skills/econ-micro-markets/README.md) | 31 | 30 | 1 | [index](#microeconomics--markets31) |
| [Game Theory & Strategy](skills/game-theory-models/README.md) | 33 | 31 | 2 | [index](#game-theory--strategy33) |
| [Behavioral Biases](skills/behavioral-biases/README.md) | 35 | 30 | 5 | [index](#behavioral-biases35) |
| [Finance & Investing](skills/finance-investing-models/README.md) | 30 | 30 | 0 | [index](#finance--investing30) |
| [Systems & Classic Effects](skills/systems-classic-effects/README.md) | 32 | 30 | 2 | [index](#systems--classic-effects32) |
| **Total** | **441** | **389** | **52** | |

Skills formerly under Thinking Models have been moved into domain categories in batches (including **25** this round into cognitive / decision / learning / strategy / efficiency / complexity); they are listed only under the new categories.

## How it works

<p align="center">
  <img src="./assets/readme/mechanism.svg" width="100%" alt="Three-stage diagram: model, distill, reuse">
</p>

A mental model is first **named as a pattern** (model), then **reduced to its operating steps** (distill) as a `SKILL.md`, then **called by any agent** that reads the skills directory (reuse).

## Usage

Each skill lives in its own directory under `skills/<category>/<name>/` with a `SKILL.md` that an agent (such as Claude Code) reads to learn what the skill does and how to invoke it.

```bash
git clone https://github.com/HuangChenning/modelosophy.git
# or copy a single skill into your own project
cp -r modelosophy/skills/<category>/<name> your-project/skills/<name>
```

Skills that generate reports write them to `output/<skill-name>/`; that directory is local-only and is not tracked in this repository.

## Repository layout

```text
skills/<category>/<name>/SKILL.md      what the skill does, when to use it
skills/<category>/<name>/references/   supporting methodology and reference material
skills/<category>/<name>/scripts/      generation or automation scripts, if any
skills/<category>/<name>/assets/       templates the skill renders into
```

`<category>` groups domains — e.g. `business/`, `thinking-models/`, the six econ/bias/systems categories, plus cognitive tools / decision / learning / strategy / efficiency / complexity.

Skills that render an HTML report follow the shared visual spec in [`DESIGN.md`](DESIGN.md).

## Limitations

The library is still early — **441** executable models across categories (`business/` 6 + `thinking-models/` 32 + the other 12 categories 403). Known gaps, stated plainly:

- **389 of 441 are `v1.0`; 52 are `v0.1-draft`.** The 389 `v1.0` Skills have completed eval set expansion (>=10 test prompts per skill covering should_trigger, should_not_trigger, edge_case, and >=2 correctness traps), Socratic self-checks, and structure validation.
- **All 389 `v1.0` Skills average 10+ eval cases covering 4 types.** Every such skill includes should_trigger, should_not_trigger, edge_case, and >=2 correctness traps. A benchmark run across 3,737 test prompts (predating the Skills added since; not yet re-run) achieved a 99.65% overall pass rate. Note: evals verify triggering and routing precision, not factual accuracy.
- **`v1.0` is not a content-accuracy guarantee.** A 2026-08-19 content audit (three rounds) read all 350 `SKILL.md` files that existed at the time for factual/logical correctness — full coverage of that snapshot, not sampling — and fixed 50 real issues found on both sides of the version line: mojibake'd formula subscripts, misremembered experiment/citation details, a naming clash between two same-named formulas, self-contradictions between a skill's own steps and its stated boundaries, an unresolved theory conflict between two strategy skills, and — in the `v1.0` set specifically — a router skill (`munger-misjudgment`) whose lookup table pointed at five wrong or missing targets. The underlying lesson stands regardless: blind testing checks triggering, not facts, and neither draft nor `v1.0` status should be read as "fact-checked." See [`ROADMAP.md`](ROADMAP.md) for the full audit trail.

Conventions may still change as the library grows.

## Contributing a mental model

Have a thinking framework worth distilling? Open a PR that adds a new `skills/<category>/<name>/SKILL.md` following the structure above.

## Skill catalog

Per-skill blurbs for all **441** Skills. Category READMEs remain the per-domain index.

### Business / Org Intel（6）

Org / IT intelligence and business research.

- **[org-it-intel-report](skills/business/org-it-intel-report/SKILL.md)** — Org / IT intelligence report: McKinsey-style org overview plus IT investment & procurement (vendor-neutral).
- **[huawei-customer-insight](skills/business/huawei-customer-insight/SKILL.md)** — Huawei-style customer insight: analyze a specific customer on the MCR framework across three dimensions (business landscape / decision chain / competitive landscape) plus two extensions (customer value / needs discovery).
- **[dste-framework](skills/business/dste-framework/SKILL.md)** — Huawei DSTE (Develop Strategy To Execute): SP mid/long-term strategy planning, BP annual business plan and budget, BEM strategy decoding into KPIs/PBCs.
- **[ltc-framework](skills/business/ltc-framework/SKILL.md)** — Huawei LTC (Lead to Cash): lead management (ML), opportunity management (MO), contract execution and collection (MCE), and the AR/SR/FR "iron triangle".
- **[ipd-framework](skills/business/ipd-framework/SKILL.md)** — Huawei IPD (Integrated Product Development): treat R&D as managed business investment, with PDT cross-functional teams, six stages, and dual DCP (business) / TR (technical) reviews.
- **[itr-framework](skills/business/itr-framework/SKILL.md)** — Huawei ITR (Issue to Resolution): unified service entry, three-tier technical support (L1/L2/L3), RCA, and a feedback loop into IPD/LTC.

### Thinking Models（32）

General reasoning, leadership, communication (domain-specific items moved out).

- **[abductive-reasoning](skills/thinking-models/abductive-reasoning/SKILL.md)** — Abductive reasoning: from a surprising observation, generate and pick the best current explanation (IBE), marking what still needs testing.
- **[bright-spots](skills/thinking-models/bright-spots/SKILL.md)** — Bright spots / positive deviance: study cases already doing better under the same constraints. (`v0.1-draft`)
- **[chesterton-fence](skills/thinking-models/chesterton-fence/SKILL.md)** — Chesterton's fence: understand why something exists before removing it. (`v0.1-draft`)
- **[circle-of-competence](skills/thinking-models/circle-of-competence/SKILL.md)** — Circle of competence: know the boundary of what you can judge; act inside, learn or abstain outside. (`v0.1-draft`, adapted import)
- **[contrarian-and-right](skills/thinking-models/contrarian-and-right/SKILL.md)** — Contrarian and right: test unconventional views—outsized insight needs both divergence from consensus and falsifiable correctness.
- **[counterfactual-thinking](skills/thinking-models/counterfactual-thinking/SKILL.md)** — Counterfactual thinking: handle “if only…” mental simulations; separate upward/downward counterfactuals and controllable causes.
- **[deductive-reasoning](skills/thinking-models/deductive-reasoning/SKILL.md)** — Deductive reasoning: from accepted premises, derive conclusions that must follow by valid rules.
- **[dual-goal-list](skills/thinking-models/dual-goal-list/SKILL.md)** — Dual goal list (25/5): write ~25 goals, keep Top 5 as List A, and treat the rest as active avoidance.
- **[dual-process](skills/thinking-models/dual-process/SKILL.md)** — Dual process: Kahneman System 1 vs System 2—when to trust intuition and when to force slow thinking.
- **[emotional-abc](skills/thinking-models/emotional-abc/SKILL.md)** — Emotional ABC (REBT): split strong emotion into Activating event, Beliefs, and Consequences.
- **[five-w-one-h](skills/thinking-models/five-w-one-h/SKILL.md)** — 5W1H: nail Who/What/When/Where/Why/How slots for an event, need, or task.
- **[fogg-behavior-model](skills/thinking-models/fogg-behavior-model/SKILL.md)** — Fogg behavior model (B=MAP): diagnose why a behavior happens or fails via Motivation×Ability×Prompt.
- **[gaslighting](skills/thinking-models/gaslighting/SKILL.md)** — Gaslighting: spot manipulation that denies someone’s perception/memory to seize definition of reality.
- **[hanlons-razor](skills/thinking-models/hanlons-razor/SKILL.md)** — Hanlon's razor: prefer error and incentives over malice, until evidence says otherwise. (`v0.1-draft`)
- **[hook-model](skills/thinking-models/hook-model/SKILL.md)** — Hook Model: design habit loops as Trigger→Action→Variable Reward→Investment.
- **[implicit-premises](skills/thinking-models/implicit-premises/SKILL.md)** — Implicit premises: surface unstated premises that carry an argument, then classify and test them.
- **[johari-window](skills/thinking-models/johari-window/SKILL.md)** — Johari window: expand the open quadrant via feedback and disclosure to reduce blind spots.
- **[ladder-of-inference](skills/thinking-models/ladder-of-inference/SKILL.md)** — Ladder of inference: unpack the climb from selected data to meaning, belief, and action.
- **[local-global-optima](skills/thinking-models/local-global-optima/SKILL.md)** — Local vs global optima: ask whether polishing the current path is stuck on a small hill.
- **[long-term-thinking](skills/thinking-models/long-term-thinking/SKILL.md)** — Long-term thinking: place decisions in multi-period consequences and incentive cycles.
- **[map-territory](skills/thinking-models/map-territory/SKILL.md)** — Map vs territory: when a model or metric disagrees with reality, check reality and fix the model. (`v0.1-draft`, adapted import)
- **[maslow-hierarchy](skills/thinking-models/maslow-hierarchy/SKILL.md)** — Maslow hierarchy: use need categories as a checklist (not a universal law).
- **[munger-misjudgment](skills/thinking-models/munger-misjudgment/SKILL.md)** — Psychology of human misjudgment: scan Munger’s tendencies and Lollapalooza stacking.
- **[negentropy](skills/thinking-models/negentropy/SKILL.md)** — Negentropy: track how open systems import free energy/information to keep local order.
- **[process-replication](skills/thinking-models/process-replication/SKILL.md)** — Process replication: distill success into transferable steps, adapt to local constraints, then scale.
- **[redundancy](skills/thinking-models/redundancy/SKILL.md)** — Redundancy: design spare capacity, paths, or copies against single points of failure.
- **[situational-leadership](skills/thinking-models/situational-leadership/SKILL.md)** — Situational leadership: match style to a follower’s readiness (ability×willingness) on a specific task.
- **[socratic-questioning](skills/thinking-models/socratic-questioning/SKILL.md)** — Socratic questioning: test a claim by elenchus—questions that surface contradictions—not by assertion. Not a tutoring method: "teach me Socratically" requests route to `zpd` / `self-explanation`.
- **[spiral-of-silence](skills/thinking-models/spiral-of-silence/SKILL.md)** — Spiral of silence: fear of isolation → misread climate → minority silence → louder majority.
- **[ten-ten-ten](skills/thinking-models/ten-ten-ten/SKILL.md)** — 10/10/10: pull decisions out of hot emotion by checking ~10 minutes / 10 months / 10 years.
- **[thinking-partner](skills/thinking-models/thinking-partner/SKILL.md)** — Thinking partner (entry point): clarify, read the user's thinking state, route to 2-3 models and apply them one question at a time; stops when no remaining question could change the judgment, and checks for decision-critical omissions. (`v0.1-draft`)
- **[via-negativa](skills/thinking-models/via-negativa/SKILL.md)** — Via negativa: ask what to remove before adding; guard load-bearing controls with a Chesterton's-fence check. (`v0.1-draft`, adapted import)

### Cognitive Thinking Tools（43）

First principles, structured decomposition, critical thinking tools.

- **[abstraction-ladder](skills/cognitive-thinking-tools/abstraction-ladder/SKILL.md)** — Abstraction ladder: move deliberately between concrete and abstract wording (≠ ladder of inference).
- **[aida](skills/cognitive-thinking-tools/aida/SKILL.md)** — AIDA: Attention–Interest–Desire–Action copy structure for cold, unfamiliar audiences (≠ pas for warm audiences).
- **[analogical-thinking](skills/cognitive-thinking-tools/analogical-thinking/SKILL.md)** — Analogical thinking: structure-mapping transfer with explicit failure boundaries.
- **[bab](skills/cognitive-thinking-tools/bab/SKILL.md)** — BAB: Before–After–Bridge — a positive-vision sales copy structure (≠ pas's fear-driven agitation).
- **[backward-goal](skills/cognitive-thinking-tools/backward-goal/SKILL.md)** — Backward goal: define a verifiable end state, then plan prerequisites back to today.
- **[concept-fan](skills/cognitive-thinking-tools/concept-fan/SKILL.md)** — Concept fan: climb from the current solution to the purpose it serves, fan out alternative concepts, prune cosmetic variants.
- **[concept-map](skills/cognitive-thinking-tools/concept-map/SKILL.md)** — Concept map: proposition networks with linking words.
- **[constraint-relaxation](skills/cognitive-thinking-tools/constraint-relaxation/SKILL.md)** — Constraint relaxation: when over-constrained, relax to find bounds, then tighten back. (`v0.1-draft`)
- **[correlation-vs-causation](skills/cognitive-thinking-tools/correlation-vs-causation/SKILL.md)** — Correlation vs causation: rule out reverse causality, confounding, selection and chance before claiming an effect. (`v0.1-draft`)
- **[critical-thinking](skills/cognitive-thinking-tools/critical-thinking/SKILL.md)** — Critical thinking: Facione Delphi skills (interpretation, analysis, evaluation, inference, explanation, self-regulation), plus pricing each factual verdict with a base rate, a range, and a falsifier.
- **[cross-validation-thinking](skills/cognitive-thinking-tools/cross-validation-thinking/SKILL.md)** — Cross-validation thinking: corroborate claims via independent evidence paths (≠ ML k-fold).
- **[decision-matrix](skills/cognitive-thinking-tools/decision-matrix/SKILL.md)** — Decision matrix: multi-criteria weighted scoring with sensitivity (probability trees → decision-probability).
- **[diamond-six-steps](skills/cognitive-thinking-tools/diamond-six-steps/SKILL.md)** — Diamond six steps: two diverge–converge cycles with stage gates.
- **[fab](skills/cognitive-thinking-tools/fab/SKILL.md)** — FAB: Feature–Advantage–Benefit structure for explaining a product/feature's value.
- **[falsifiability](skills/cognitive-thinking-tools/falsifiability/SKILL.md)** — Falsifiability: ask what evidence would refute a claim, and know the limits of naive falsificationism. (`v0.1-draft`)
- **[first-principles](skills/cognitive-thinking-tools/first-principles/SKILL.md)** — First principles: strip a claim to hard facts/constraints, then rebuild upward without analogy crutches.
- **[five-whys](skills/cognitive-thinking-tools/five-whys/SKILL.md)** — Five Whys: drill a causal chain to an actionable root cause.
- **[force-field-analysis](skills/cognitive-thinking-tools/force-field-analysis/SKILL.md)** — Force field analysis: list driving and restraining forces; weaken restraints before pushing harder. (`v0.1-draft`)
- **[golden-circle](skills/cognitive-thinking-tools/golden-circle/SKILL.md)** — Golden Circle: structure narrative as WHY→HOW→WHAT (purpose before product).
- **[hypothesis-testing](skills/cognitive-thinking-tools/hypothesis-testing/SKILL.md)** — Hypothesis testing: state falsifiable claims and design contrasting evidence.
- **[inversion](skills/cognitive-thinking-tools/inversion/SKILL.md)** — Inversion: work backward from failure—“how could this go wrong?”—then avoid those paths.
- **[lateral-thinking](skills/cognitive-thinking-tools/lateral-thinking/SKILL.md)** — Lateral thinking (entry point): diagnose how you are stuck, run exactly one technique with visible abandonments, then vertically evaluate.
- **[logic-tree](skills/cognitive-thinking-tools/logic-tree/SKILL.md)** — Logic tree: decompose a master question into actionable issue/hypothesis leaves.
- **[mece](skills/cognitive-thinking-tools/mece/SKILL.md)** — MECE: split issues into mutually exclusive, collectively exhaustive categories.
- **[mind-map](skills/cognitive-thinking-tools/mind-map/SKILL.md)** — Mind map: radial hierarchical association for notes and brainstorming.
- **[occams-razor](skills/cognitive-thinking-tools/occams-razor/SKILL.md)** — Occam’s razor: among explanations that fit, prefer fewer ad hoc assumptions—then verify.
- **[octopus-diagram](skills/cognitive-thinking-tools/octopus-diagram/SKILL.md)** — Octopus diagram: center topic with multi-arm dimension coverage.
- **[pas](skills/cognitive-thinking-tools/pas/SKILL.md)** — PAS: Problem–Agitate–Solve short copy structure for sales/ads (≠ scqa's neutral opening).
- **[pros-cons-list](skills/cognitive-thinking-tools/pros-cons-list/SKILL.md)** — Pros and cons list: explicit benefit/cost scan (weighted scoring → decision-matrix).
- **[provocation](skills/cognitive-thinking-tools/provocation/SKILL.md)** — Provocation (Po): state something deliberately absurd about a fixed constraint, then extract movement instead of judging it.
- **[pyramid-principle](skills/cognitive-thinking-tools/pyramid-principle/SKILL.md)** — Pyramid principle: lead with the answer; group supporting arguments MECE under it.
- **[random-stimulus](skills/cognitive-thinking-tools/random-stimulus/SKILL.md)** — Random stimulus: force a connection from an externally random word; drop anything the stimulus did not cause.
- **[reverse-brainstorming](skills/cognitive-thinking-tools/reverse-brainstorming/SKILL.md)** — Reverse brainstorming: design plausible worst ideas, name why each fails, invert the mechanism into a feature.
- **[scamper](skills/cognitive-thinking-tools/scamper/SKILL.md)** — SCAMPER: seven transformations of an existing idea; empty operations shown empty, each variant priced.
- **[scqa](skills/cognitive-thinking-tools/scqa/SKILL.md)** — SCQA: Situation–Complication–Question–Answer for openings and problem definition.
- **[six-thinking-hats](skills/cognitive-thinking-tools/six-thinking-hats/SKILL.md)** — Six Thinking Hats: separate facts, feelings, benefits, risks, and ideas in parallel meeting modes.
- **[star-method](skills/cognitive-thinking-tools/star-method/SKILL.md)** — STAR: Situation–Task–Action–Result stories for interviews and reviews.
- **[steel-manning](skills/cognitive-thinking-tools/steel-manning/SKILL.md)** — Steel-manning: rebuild the opposing case at its strongest, then test and decide whether to update. (`v0.1-draft`, adapted import)
- **[storybrand-sb7](skills/cognitive-thinking-tools/storybrand-sb7/SKILL.md)** — StoryBrand SB7: seven-part brand narrative skeleton with the customer as hero and the brand as guide.
- **[structured-thinking](skills/cognitive-thinking-tools/structured-thinking/SKILL.md)** — Structured thinking: orchestrate define→decompose→analyze→synthesize.
- **[theory-of-constraints](skills/cognitive-thinking-tools/theory-of-constraints/SKILL.md)** — TOC: focus improvement on the system throughput constraint.
- **[thought-experiment](skills/cognitive-thinking-tools/thought-experiment/SKILL.md)** — Thought experiment: probe principles in counterfactual setups with explicit limits.
- **[triz](skills/cognitive-thinking-tools/triz/SKILL.md)** — TRIZ: frame design contradictions and seek non-compromise inventive moves.

### Decision & Probability（39）

Expected value, decision trees, Bayesian updating, Monte Carlo, journals/AAR, and other decisions under uncertainty (M2 + M2b batches included).

- **[after-action-review](skills/decision-probability/after-action-review/SKILL.md)** — After Action Review: intent → actual → gap → next actions.
- **[asymmetric-payoff](skills/decision-probability/asymmetric-payoff/SKILL.md)** — Asymmetric payoff: compare upside/downside shapes, not means alone.
- **[base-rate](skills/decision-probability/base-rate/SKILL.md)** — Base rate / reference class: anchor on class frequencies before case details.
- **[bayesian-updating](skills/decision-probability/bayesian-updating/SKILL.md)** — Bayesian updating: prior × likelihood → posterior.
- **[confidence-interval](skills/decision-probability/confidence-interval/SKILL.md)** — Confidence intervals: how uncertain an estimate is, and what '95%' actually means. (`v0.1-draft`)
- **[decision-journal](skills/decision-probability/decision-journal/SKILL.md)** — Decision journal: pre-register beliefs/forecasts for calibration.
- **[decision-tree](skills/decision-probability/decision-tree/SKILL.md)** — Decision tree: multi-stage choices with known options, uncertain outcomes, and estimable probabilities/payoffs.
- **[ergodicity](skills/decision-probability/ergodicity/SKILL.md)** — Ergodicity: ensemble averages are not time averages; a positive-EV bet can still ruin the individual. (`v0.1-draft`)
- **[expected-utility](skills/decision-probability/expected-utility/SKILL.md)** — Expected utility: choose when money is nonlinear or ruin matters.
- **[expected-value](skills/decision-probability/expected-value/SKILL.md)** — Expected value: quantify uncertain outcomes as probability-weighted averages (EV = Σ p·x).
- **[explore-exploit](skills/decision-probability/explore-exploit/SKILL.md)** — Explore/exploit: the multi-armed bandit view; let the remaining horizon decide how much to try new options. (`v0.1-draft`)
- **[grey-thinking](skills/decision-probability/grey-thinking/SKILL.md)** — Grey thinking: hold revisable confidence instead of binary certainty.
- **[kepner-tregoe](skills/decision-probability/kepner-tregoe/SKILL.md)** — Kepner-Tregoe: IS/IS-NOT difference analysis for causes plus MUST/WANT decision analysis. (`v0.1-draft`, adapted import)
- **[law-of-large-numbers](skills/decision-probability/law-of-large-numbers/SKILL.md)** — Law of large numbers: when sample averages converge, and when they don't (i.i.d. vs fat tails). (`v0.1-draft`)
- **[loss-function](skills/decision-probability/loss-function/SKILL.md)** — Loss function: asymmetric error costs → action/threshold.
- **[margin-of-safety](skills/decision-probability/margin-of-safety/SKILL.md)** — Margin of safety: size the buffer from error distribution and breach cost, not a magic multiplier. (`v0.1-draft`, adapted import)
- **[monte-carlo](skills/decision-probability/monte-carlo/SKILL.md)** — Monte Carlo: sample uncertain inputs to get outcome distributions.
- **[mvp](skills/decision-probability/mvp/SKILL.md)** — MVP: minimum artifact that tests the riskiest assumption.
- **[ooda-loop](skills/decision-probability/ooda-loop/SKILL.md)** — OODA loop: observe–orient–decide–act under competitive tempo.
- **[optimal-stopping](skills/decision-probability/optimal-stopping/SKILL.md)** — Optimal stopping: the secretary problem and the 37% rule, and the assumptions behind them. (`v0.1-draft`)
- **[overfitting](skills/decision-probability/overfitting/SKILL.md)** — Overfitting: great in-sample, broken out-of-sample; separate signal from noise. (`v0.1-draft`)
- **[oz-principle](skills/decision-probability/oz-principle/SKILL.md)** — Oz Principle: Above the Line accountability (See–Own–Solve–Do).
- **[planning-fallacy](skills/decision-probability/planning-fallacy/SKILL.md)** — Planning fallacy: correct optimistic schedules with outside view.
- **[pre-mortem](skills/decision-probability/pre-mortem/SKILL.md)** — Pre-mortem: assume failure already happened to surface preventable causes.
- **[precautionary-principle](skills/decision-probability/precautionary-principle/SKILL.md)** — Precautionary principle: strong and weak versions for severe, irreversible risks under thin evidence, and their critiques. (`v0.1-draft`)
- **[probability-thinking](skills/decision-probability/probability-thinking/SKILL.md)** — Probability thinking: define events and speak in probabilities.
- **[rapid-experimentation](skills/decision-probability/rapid-experimentation/SKILL.md)** — Rapid experimentation: short falsifiable loops with kill criteria.
- **[real-options](skills/decision-probability/real-options/SKILL.md)** — Real options: the right to delay, stage or abandon is worth more under uncertainty. (`v0.1-draft`)
- **[red-team](skills/decision-probability/red-team/SKILL.md)** — Red team: structured independent attack on a plan.
- **[regression-to-the-mean](skills/decision-probability/regression-to-the-mean/SKILL.md)** — Regression to the mean: extreme outcomes drift back on their own; don't credit the intervention. (`v0.1-draft`)
- **[regret-minimization](skills/decision-probability/regret-minimization/SKILL.md)** — Regret minimization: the Bezos 'look back at 80' heuristic versus Savage's minimax regret. (`v0.1-draft`)
- **[resulting-fallacy](skills/decision-probability/resulting-fallacy/SKILL.md)** — Resulting: judge decision quality separately from outcome luck. (`v0.1-draft`)
- **[reversible-irreversible](skills/decision-probability/reversible-irreversible/SKILL.md)** — Reversible vs irreversible decisions: match process weight to undo cost.
- **[risk-premium](skills/decision-probability/risk-premium/SKILL.md)** — Risk premium: extra required return above a risk-free baseline.
- **[scenario-planning](skills/decision-probability/scenario-planning/SKILL.md)** — Scenario planning: few divergent futures for robust options and signals.
- **[sensitivity-analysis](skills/decision-probability/sensitivity-analysis/SKILL.md)** — Sensitivity analysis: find flip assumptions and robust regions.
- **[simpsons-paradox](skills/decision-probability/simpsons-paradox/SKILL.md)** — Simpson's paradox: when subgroup and aggregate results flip, use causal structure to pick which to trust. (`v0.1-draft`)
- **[threshold-effect](skills/decision-probability/threshold-effect/SKILL.md)** — Threshold effect: dose/rule cutoffs (≠ tipping-point phase change).
- **[wrap-decision](skills/decision-probability/wrap-decision/SKILL.md)** — WRAP: widen options, reality-test assumptions, attain distance, prepare to be wrong. (`v0.1-draft`)

### Learning & Growth（31）

Feynman, flow, metacognition, forgetting curve, antifragility, M3 batch (deliberate practice, SRS, growth mindset, deep work, ZPD, 10k-hours), plus batches (retrieval/interleaving/transfer, dual coding, elaborative interrogation, chunking, T-shaped, learning-pyramid caveat, mentorship, learning-by-teaching, meta-learning, unlearning), plus a 2026-08-19 roster-completion batch (habit formation, project-based learning, peer instruction, cognitive load, self-explanation, production effect, sleep consolidation).

- **[antifragility](skills/learning-growth/antifragility/SKILL.md)** — Antifragility: design strategies that gain from volatility and uncertainty—not merely withstand risk.
- **[chunking](skills/learning-growth/chunking/SKILL.md)** — Chunking: pack items into named meaningful units to cut working-memory load.
- **[cognitive-load](skills/learning-growth/cognitive-load/SKILL.md)** — Cognitive load theory: keep intrinsic/extraneous/germane load within limited working-memory capacity.
- **[deep-work](skills/learning-growth/deep-work/SKILL.md)** — Deep work: protect uninterrupted high-cognitive focus blocks (canonical home; efficiency category cross-links only).
- **[deliberate-practice](skills/learning-growth/deliberate-practice/SKILL.md)** — Deliberate practice: train just beyond comfort with goals, feedback, and weak-point focus.
- **[desirable-difficulties](skills/learning-growth/desirable-difficulties/SKILL.md)** — Desirable difficulties: which kinds and how much difficulty help long-term retention. (`v0.1-draft`)
- **[dual-coding](skills/learning-growth/dual-coding/SKILL.md)** — Dual coding: align verbal and imagistic representations for dual retrieval cues.
- **[elaborative-interrogation](skills/learning-growth/elaborative-interrogation/SKILL.md)** — Elaborative interrogation: ask why a claim is sensible to anchor it in prior knowledge.
- **[feynman-technique](skills/learning-growth/feynman-technique/SKILL.md)** — Feynman technique: expose gaps by teaching a concept in plain language, then repair and retry.
- **[flow](skills/learning-growth/flow/SKILL.md)** — Flow: diagnose deep engagement when challenge≈skill, goals are clear, and feedback is timely.
- **[forgetting-curve](skills/learning-growth/forgetting-curve/SKILL.md)** — Forgetting curve: explain memory decay over time; schedule ops live in spaced repetition.
- **[growth-mindset](skills/learning-growth/growth-mindset/SKILL.md)** — Growth mindset: treat ability as developable; rewrite feedback/goals (not effort-only pep talk).
- **[habit-formation](skills/learning-growth/habit-formation/SKILL.md)** — Habit formation: automate behavior via stable context cues, not willpower (debunks the 21-day myth).
- **[interleaved-practice](skills/learning-growth/interleaved-practice/SKILL.md)** — Interleaved practice: mix confusable categories to improve discrimination and transfer.
- **[learning-by-teaching](skills/learning-growth/learning-by-teaching/SKILL.md)** — Learning by teaching: use real/simulated teaching tasks to force retrieval and organization.
- **[learning-pyramid](skills/learning-growth/learning-pyramid/SKILL.md)** — Learning pyramid (caveat): debunk fake retention %; keep only a weak active-engagement heuristic.
- **[mentorship](skills/learning-growth/mentorship/SKILL.md)** — Mentorship: goal–cadence–feedback–fade protocols for apprenticeship.
- **[meta-learning](skills/learning-growth/meta-learning/SKILL.md)** — Meta-learning: choose and experiment with how-to-learn strategy menus across tasks.
- **[metacognition](skills/learning-growth/metacognition/SKILL.md)** — Metacognition: monitor and regulate your own thinking—notice misunderstanding and switch strategies.
- **[peer-learning](skills/learning-growth/peer-learning/SKILL.md)** — Peer instruction: answer independently, discuss with a disagreeing peer, re-answer, to force conceptual conflict.
- **[production-effect](skills/learning-growth/production-effect/SKILL.md)** — Production effect: producing (reading aloud/writing) an item beats passive reading, but only relative to silently-studied items.
- **[project-based-learning](skills/learning-growth/project-based-learning/SKILL.md)** — Project-based learning: extended inquiry into a real problem drives knowledge/skill acquisition in use.
- **[retrieval-practice](skills/learning-growth/retrieval-practice/SKILL.md)** — Retrieval practice: active recall (testing effect) to strengthen retention and diagnose gaps.
- **[self-explanation](skills/learning-growth/self-explanation/SKILL.md)** — Self-explanation: generate inferences not stated in the material to expose and repair comprehension gaps.
- **[sleep-consolidation](skills/learning-growth/sleep-consolidation/SKILL.md)** — Sleep consolidation: new memories are actively stabilized during sleep, far less efficiently while awake.
- **[spaced-repetition](skills/learning-growth/spaced-repetition/SKILL.md)** — Spaced repetition: active retrieval + expanding intervals (SRS/review schedules).
- **[t-shaped-skills](skills/learning-growth/t-shaped-skills/SKILL.md)** — T-shaped skills: one deliverable depth bar plus conversational breadth bars.
- **[ten-thousand-hours](skills/learning-growth/ten-thousand-hours/SKILL.md)** — Ten-thousand-hours myth check: hours ≠ expertise; redirect to deliberate practice.
- **[transfer-of-learning](skills/learning-growth/transfer-of-learning/SKILL.md)** — Transfer of learning: design near/far transfer variants and cross-context checks.
- **[unlearning](skills/learning-growth/unlearning/SKILL.md)** — Unlearning: retire interfering old knowledge/responses under managed triggers.
- **[zpd](skills/learning-growth/zpd/SKILL.md)** — Zone of proximal development: place tasks between independent and assisted success with fading scaffolds.

### Strategy & Competition（35）

Five forces, moats, flywheels, SWOT, blue ocean, second curve, disruption, BCG, GE–McKinsey, 7S, OKR, VRIO, plus batches (Ansoff, BSC, value chain, generic strategies/clock, positioning, platform, RBV/core competence, KPI), plus a 2026-08-19 roster-completion batch (Business Model Canvas, strategy map, dynamic capabilities, Porter's Diamond, Three Horizons, strategic intent) awaiting blind testing.

- **[ansoff-matrix](skills/strategy-competition/ansoff-matrix/SKILL.md)** — Ansoff matrix: existing/new market × product growth paths with rising risk.
- **[balanced-scorecard](skills/strategy-competition/balanced-scorecard/SKILL.md)** — Balanced scorecard: give existing strategic objectives metrics, targets, and initiatives as a running measurement system.
- **[bcg-matrix](skills/strategy-competition/bcg-matrix/SKILL.md)** — BCG matrix: growth×relative share quadrants for portfolio invest/harvest/exit.
- **[blue-ocean](skills/strategy-competition/blue-ocean/SKILL.md)** — Blue ocean: value innovation via ERRC to rebuild buyer utility and cost.
- **[business-model-canvas](skills/strategy-competition/business-model-canvas/SKILL.md)** — Business Model Canvas: nine blocks describing how an org creates, delivers, and captures value (descriptive, not evaluative).
- **[core-competence](skills/strategy-competition/core-competence/SKILL.md)** — Core competence: shared hard-to-imitate capabilities that open multiple markets.
- **[cost-leadership](skills/strategy-competition/cost-leadership/SKILL.md)** — Cost leadership: structural lowest-cost advantage in a broad market.
- **[differentiation-strategy](skills/strategy-competition/differentiation-strategy/SKILL.md)** — Differentiation: buyer-valued uniqueness and premium via activity-system trade-offs.
- **[disruptive-innovation](skills/strategy-competition/disruptive-innovation/SKILL.md)** — Disruptive innovation: low-end/new-market trajectories vs incumbent incentives.
- **[dynamic-capabilities](skills/strategy-competition/dynamic-capabilities/SKILL.md)** — Dynamic capabilities: sensing-seizing-transforming ability to reconfigure resources as environments shift fast — a direct critique of static RBV/VRIO.
- **[economic-moat](skills/strategy-competition/economic-moat/SKILL.md)** — Economic moat: assess whether a firm can sustain excess returns via durable competitive advantages.
- **[effectuation](skills/strategy-competition/effectuation/SKILL.md)** — Effectuation: start from means and affordable loss, advance via real commitments rather than forecasts. (`v0.1-draft`, adapted import)
- **[first-mover-advantage](skills/strategy-competition/first-mover-advantage/SKILL.md)** — First-mover advantage vs fast following: where pioneering pays off and where it backfires. (`v0.1-draft`)
- **[flywheel](skills/strategy-competition/flywheel/SKILL.md)** — Flywheel: design or diagnose accelerating causal loops where each turn strengthens the next.
- **[ge-mckinsey-matrix](skills/strategy-competition/ge-mckinsey-matrix/SKILL.md)** — GE–McKinsey nine-box: industry attractiveness × competitive strength for invest/select/harvest.
- **[jobs-to-be-done](skills/strategy-competition/jobs-to-be-done/SKILL.md)** — Jobs to be done: users hire products for progress in a situation, not for feature lists. (`v0.1-draft`, adapted import)
- **[kpi-framework](skills/strategy-competition/kpi-framework/SKILL.md)** — KPI framework: few sharp metrics with owners; watch Goodhart.
- **[mckinsey-7s](skills/strategy-competition/mckinsey-7s/SKILL.md)** — McKinsey 7S: align hard/soft Ss around shared values to diagnose strategy–organization congruence.
- **[niche-strategy](skills/strategy-competition/niche-strategy/SKILL.md)** — Niche/focus: narrow arena cost or differentiation with explicit breadth trade-offs.
- **[okr](skills/strategy-competition/okr/SKILL.md)** — OKR: align ambitious objectives with measurable key results (not task lists).
- **[platform-strategy](skills/strategy-competition/platform-strategy/SKILL.md)** — Platform strategy: multi-sided markets, network effects, cold start, governance.
- **[porters-diamond](skills/strategy-competition/porters-diamond/SKILL.md)** — Porter's Diamond: why a nation/region's industry cluster keeps producing globally leading firms (≠ Porter's five forces).
- **[porters-five-forces](skills/strategy-competition/porters-five-forces/SKILL.md)** — Porter’s five forces: diagnose industry profit structure via rivalry, entrants, substitutes, buyers, suppliers.
- **[positioning](skills/strategy-competition/positioning/SKILL.md)** — Positioning: own a clear, defensible spot in the target mind.
- **[red-queen-effect](skills/strategy-competition/red-queen-effect/SKILL.md)** — Red Queen effect: rivals all improve while relative positions stay put. (`v0.1-draft`)
- **[resource-based-view](skills/strategy-competition/resource-based-view/SKILL.md)** — Resource-based view: internal heterogeneous resources/capabilities as advantage sources.
- **[second-curve](skills/strategy-competition/second-curve/SKILL.md)** — Second curve: start the next S-curve before the first peaks; set funding and kill rules.
- **[strategic-clock](skills/strategy-competition/strategic-clock/SKILL.md)** — Strategic clock: price × perceived value paths; spot stuck-in-the-middle.
- **[strategic-intent](skills/strategy-competition/strategic-intent/SKILL.md)** — Strategic intent: a resource-weak challenger sets a decade-long ambition and uses the gap as a mobilization lever, not a reason to shrink ambition.
- **[strategy-map](skills/strategy-competition/strategy-map/SKILL.md)** — Strategy map: the four-layer objective causal chain alone (no metrics yet) — the deep-dive tool for BSC's step 2.
- **[swot](skills/strategy-competition/swot/SKILL.md)** — SWOT: structure internal strengths/weaknesses × external opportunities/threats, then TOWS matching.
- **[three-horizons](skills/strategy-competition/three-horizons/SKILL.md)** — Three Horizons: manage three maturity-stage businesses/options permanently in parallel, not sequentially (≠ second curve).
- **[value-chain](skills/strategy-competition/value-chain/SKILL.md)** — Value chain: primary/support activities for cost and differentiation loci.
- **[value-proposition-canvas](skills/strategy-competition/value-proposition-canvas/SKILL.md)** — Value Proposition Canvas: match customer jobs/pains/gains against a value map, item by item (≠ positioning).
- **[vrio](skills/strategy-competition/vrio/SKILL.md)** — VRIO: audit whether resources are valuable, rare, costly to imitate, and organized.

### Efficiency & Execution（33）

Eisenhower, PDCA, M3 batch (Pomodoro, GTD, Kanban, agile, lean, critical path, 5S), plus batches (batching, checklist/SOP, continuous improvement, delegation, eat-the-frog, energy, Gantt, milestones, standup, time-blocking, two-minute rule, WIP limits), plus a 2026-08-19 roster-completion batch (meeting hygiene, single-tasking, task-switching cost, Inbox Zero, structured procrastination, buffer time, mise en place, weekly review, commitment devices). Deep work lives under Learning & Growth.

- **[agile-iteration](skills/efficiency-execution/agile-iteration/SKILL.md)** — Agile iteration: short timeboxes delivering inspectable increments, then adapt.
- **[batching](skills/efficiency-execution/batching/SKILL.md)** — Batching: group similar tasks to cut context switching.
- **[buffer-time](skills/efficiency-execution/buffer-time/SKILL.md)** — Buffer time: pool per-task safety margins into a few strategic buffers, monitored by consumption rate not per-task deadlines (Critical Chain).
- **[caching](skills/efficiency-execution/caching/SKILL.md)** — Caching: arrange things, files and knowledge by recency of use to cut retrieval cost. (`v0.1-draft`)
- **[checklist-sop](skills/efficiency-execution/checklist-sop/SKILL.md)** — Checklist/SOP: externalize critical steps to cut omission variance.
- **[commitment-devices](skills/efficiency-execution/commitment-devices/SKILL.md)** — Commitment devices: bind your future self to an externally-enforced cost while calm, so backing out becomes worse than finishing.
- **[continuous-improvement](skills/efficiency-execution/continuous-improvement/SKILL.md)** — Continuous improvement (Kaizen): small, frequent standard raises.
- **[critical-path](skills/efficiency-execution/critical-path/SKILL.md)** — Critical path: longest dependency chain that sets project duration.
- **[delegation](skills/efficiency-execution/delegation/SKILL.md)** — Delegation: hand off outcomes and authority with clear follow-up.
- **[eat-the-frog](skills/efficiency-execution/eat-the-frog/SKILL.md)** — Eat the frog: finish the day’s hardest high-leverage task first.
- **[eisenhower-matrix](skills/efficiency-execution/eisenhower-matrix/SKILL.md)** — Eisenhower matrix: sort work by urgent×important; prioritize important-but-not-urgent.
- **[energy-management](skills/efficiency-execution/energy-management/SKILL.md)** — Energy management: match task type to peak/trough capacity.
- **[five-s](skills/efficiency-execution/five-s/SKILL.md)** — 5S: sort, set in order, shine, standardize, sustain for workplace/digital hygiene.
- **[gantt-chart](skills/efficiency-execution/gantt-chart/SKILL.md)** — Gantt chart: timeline bars and dependencies for schedule communication.
- **[gtd](skills/efficiency-execution/gtd/SKILL.md)** — GTD: capture–clarify–organize–review into trusted next actions.
- **[inbox-zero](skills/efficiency-execution/inbox-zero/SKILL.md)** — Inbox Zero: not an unread-count target — clearing the mental cycles a pending inbox occupies.
- **[kanban](skills/efficiency-execution/kanban/SKILL.md)** — Kanban: visualize flow and limit WIP in a pull system.
- **[lean-thinking](skills/efficiency-execution/lean-thinking/SKILL.md)** — Lean thinking: map value streams and remove waste (Kanban/5S as tools).
- **[meeting-hygiene](skills/efficiency-execution/meeting-hygiene/SKILL.md)** — Meeting hygiene: agenda-first, single decision owner, timeboxing, headcount discipline — a verified rule set, not one theory.
- **[milestone-planning](skills/efficiency-execution/milestone-planning/SKILL.md)** — Milestone planning: few verifiable stage gates for scope/date alignment.
- **[mise-en-place](skills/efficiency-execution/mise-en-place/SKILL.md)** — Mise en place: get all materials/info/permissions ready before execution starts, avoiding mid-task scrambling.
- **[pdca](skills/efficiency-execution/pdca/SKILL.md)** — PDCA: Plan–Do–Check/Study–Act continuous improvement loops with explicit measures.
- **[pomodoro](skills/efficiency-execution/pomodoro/SKILL.md)** — Pomodoro: fixed focus/break timeboxes (≠ deep-work long blocks).
- **[raci](skills/efficiency-execution/raci/SKILL.md)** — RACI: cross-role responsibility matrix — exactly one Accountable owner per task (≠ delegation).
- **[scheduling-rules](skills/efficiency-execution/scheduling-rules/SKILL.md)** — Scheduling rules: pick earliest-due-date, shortest-job-first or weighted SJF by what you're minimizing. (`v0.1-draft`)
- **[single-tasking](skills/efficiency-execution/single-tasking/SKILL.md)** — Single-tasking: process one task at a time, finishing cleanly before switching, instead of being interrupt-driven.
- **[standup](skills/efficiency-execution/standup/SKILL.md)** — Standup: short sync of yesterday/today/blockers.
- **[structured-procrastination](skills/efficiency-execution/structured-procrastination/SKILL.md)** — Structured procrastination: Perry's tongue-in-cheek trick — let avoidance of a big task drive completion of other useful ones; not for real procrastination addiction.
- **[task-switching-cost](skills/efficiency-execution/task-switching-cost/SKILL.md)** — Task-switching cost: switching tasks slows reaction time and raises errors, a cost that persists even with prep time — the diagnostic layer behind single-tasking.
- **[time-blocking](skills/efficiency-execution/time-blocking/SKILL.md)** — Time blocking: calendar slices with dedicated purpose.
- **[two-minute-rule](skills/efficiency-execution/two-minute-rule/SKILL.md)** — Two-minute rule: do ≤2-minute actions immediately when clarifying.
- **[weekly-review](skills/efficiency-execution/weekly-review/SKILL.md)** — Weekly review: a protected timebox to clear, check, and redirect — usable standalone outside GTD.
- **[wip-limits](skills/efficiency-execution/wip-limits/SKILL.md)** — WIP limits: cap in-progress work to expose bottlenecks.

### Systems & Complexity（31）
- **[causal-loop-diagram](skills/systems-complexity/causal-loop-diagram/SKILL.md)** — Causal loop diagram: polarity-marked reinforcing/balancing loops with delays.
- **[collective-intelligence](skills/systems-complexity/collective-intelligence/SKILL.md)** — Collective intelligence: diversity, independence, and aggregation design.
- **[complex-adaptive-systems](skills/systems-complexity/complex-adaptive-systems/SKILL.md)** — Complex adaptive systems: heterogeneous adapting agents, local rules, coevolution.
- **[complex-contagion](skills/systems-complexity/complex-contagion/SKILL.md)** — Complex contagion and SIR: how behaviors that need reinforcement from several contacts spread. (`v0.1-draft`)
- **[cynefin](skills/systems-complexity/cynefin/SKILL.md)** — Cynefin: classify the cause-effect domain first, then pick the matching response sequence. (`v0.1-draft`, adapted import)
- **[delay-feedback](skills/systems-complexity/delay-feedback/SKILL.md)** — Delay feedback: how lags create overshoot and oscillation.
- **[dissipative-structures](skills/systems-complexity/dissipative-structures/SKILL.md)** — Dissipative structures: far-from-equilibrium order via fluctuations past a threshold, sustained by ongoing dissipation.
- **[dunbars-number](skills/systems-complexity/dunbars-number/SKILL.md)** — Dunbar's number: the ~150 stable-relationship hypothesis and the evidence against treating it as a law. (`v0.1-draft`)
- **[echo-chamber](skills/systems-complexity/echo-chamber/SKILL.md)** — Echo chambers and homophily, and the mixed evidence on filter bubbles. (`v0.1-draft`)
- **[edge-of-chaos](skills/systems-complexity/edge-of-chaos/SKILL.md)** — Edge of chaos: workable zone between freeze and scramble.
- **[emergence](skills/systems-complexity/emergence/SKILL.md)** — Emergence: macro patterns from micro interactions, not linear sums of parts.
- **[fitness-landscape](skills/systems-complexity/fitness-landscape/SKILL.md)** — Fitness landscape: multi-peak search, local optima, jump or reshape.
- **[fractals](skills/systems-complexity/fractals/SKILL.md)** — Fractals: cross-scale self-similarity within a stated scale window.
- **[homeostasis](skills/systems-complexity/homeostasis/SKILL.md)** — Homeostasis: sense–compare–actuate regulation around a setpoint.
- **[iceberg-model](skills/systems-complexity/iceberg-model/SKILL.md)** — Iceberg model: layer artifacts/behaviors above norms and basic assumptions—don’t only change the waterline.
- **[information-cascade](skills/systems-complexity/information-cascade/SKILL.md)** — Information cascades: rational people drop private signals to follow predecessors; cascades are fragile. (`v0.1-draft`)
- **[leverage](skills/systems-complexity/leverage/SKILL.md)** — Leverage points: find small interventions with large structural effect (Meadows)—not financial leverage cheerleading.
- **[multistability](skills/systems-complexity/multistability/SKILL.md)** — Multistability: multiple attractors and hysteresis.
- **[network-topology](skills/systems-complexity/network-topology/SKILL.md)** — Network topology: graph metrics and structural interventions.
- **[normal-distribution](skills/systems-complexity/normal-distribution/SKILL.md)** — Normal distribution: thin-tailed bell curve; contrast with power laws.
- **[power-law](skills/systems-complexity/power-law/SKILL.md)** — Power law: heavy tails and tail-aware strategy; contrast with the normal.
- **[requisite-variety](skills/systems-complexity/requisite-variety/SKILL.md)** — Requisite variety: Ashby matching of disturbance vs response menus.
- **[resilience](skills/systems-complexity/resilience/SKILL.md)** — Resilience: engineering resilience (recovery speed) vs ecological resilience (absorbing shocks without crossing thresholds). (`v0.1-draft`)
- **[scale-free-network](skills/systems-complexity/scale-free-network/SKILL.md)** — Scale-free network: heavy-tailed degrees and hubs; preferential attachment and fragility.
- **[self-organization](skills/systems-complexity/self-organization/SKILL.md)** — Self-organization: order from local rules and flows without a central blueprint.
- **[small-world-network](skills/systems-complexity/small-world-network/SKILL.md)** — Small-world network: high clustering with short paths via a few long-range shortcuts.
- **[stock-and-flow](skills/systems-complexity/stock-and-flow/SKILL.md)** — Stock and flow: bathtub accumulation with unit-consistent rates.
- **[structural-holes](skills/systems-complexity/structural-holes/SKILL.md)** — Structural holes: brokering between disconnected groups brings information and control advantages, at a cost. (`v0.1-draft`)
- **[system-archetypes](skills/systems-complexity/system-archetypes/SKILL.md)** — System archetypes: reusable feedback stories (limits to growth, fixes that fail, …).
- **[tipping-point](skills/systems-complexity/tipping-point/SKILL.md)** — Tipping point: nonlinear phase change near critical mass—state can flip quickly past a threshold.
- **[weak-ties](skills/systems-complexity/weak-ties/SKILL.md)** — Weak ties: new information and opportunities tend to come from moderate, cross-cluster ties. (`v0.1-draft`)

### Macroeconomic Theories（30）

Macroeconomic theories.

- **[ad-as-model](skills/econ-macro-theories/ad-as-model/SKILL.md)** — AD–AS: aggregate demand and supply jointly determine the price level and output.
- **[austrian-school](skills/econ-macro-theories/austrian-school/SKILL.md)** — Austrian school: subjective value, entrepreneurial discovery, spontaneous order; wary of credit-driven distortion.
- **[balance-sheet-recession](skills/econ-macro-theories/balance-sheet-recession/SKILL.md)** — Balance-sheet recession: after a bubble burst, firms prioritize debt minimization even at near-zero rates.
- **[creative-destruction](skills/econ-macro-theories/creative-destruction/SKILL.md)** — Creative destruction: innovation rebuilds higher productivity by destroying old products, firms, and skills.
- **[crowding-out-effect](skills/econ-macro-theories/crowding-out-effect/SKILL.md)** — Crowding out: government borrowing may raise rates or bid away real resources from private spending.
- **[endogenous-growth-theory](skills/econ-macro-theories/endogenous-growth-theory/SKILL.md)** — Endogenous growth: knowledge, human capital, and innovation investment make long-run growth an economic choice.
- **[fisher-equation](skills/econ-macro-theories/fisher-equation/SKILL.md)** — Fisher / quantity equation (MV=PQ): money×velocity ≈ price level×output—nominal anchoring intuition.
- **[impossible-trinity](skills/econ-macro-theories/impossible-trinity/SKILL.md)** — Impossible trinity: free capital flow, fixed FX, and independent monetary policy—pick at most two.
- **[invisible-hand](skills/econ-macro-theories/invisible-hand/SKILL.md)** — Invisible hand: decentralized choices can coordinate allocation via price signals without a central planner.
- **[is-lm-model](skills/econ-macro-theories/is-lm-model/SKILL.md)** — IS–LM: short-run fixed-price link of goods (IS) and money (LM) markets via the interest rate.
- **[juglar-cycle](skills/econ-macro-theories/juglar-cycle/SKILL.md)** — Juglar cycle: ~7–11 year medium business cycle often tied to fixed-capital / equipment investment.
- **[keynesianism](skills/econ-macro-theories/keynesianism/SKILL.md)** — Keynesianism: when effective demand is weak, countercyclical fiscal/monetary stimulus can lift spending.
- **[kitchin-cycle](skills/econ-macro-theories/kitchin-cycle/SKILL.md)** — Kitchin cycle: ~3–5 year (often ~40-month) short cycle driven mainly by inventory adjustment.
- **[kondratiev-wave](skills/econ-macro-theories/kondratiev-wave/SKILL.md)** — Kondratiev wave: alleged ~40–60 year tech–price long cycles; evidence and mechanism remain debated.
- **[kuznets-curve](skills/econ-macro-theories/kuznets-curve/SKILL.md)** — Kuznets curve: inequality may rise then fall with development—a hypothesis, not a law.
- **[laffer-curve](skills/econ-macro-theories/laffer-curve/SKILL.md)** — Laffer curve: tax revenue rises then falls as rates go 0→100%; too-high rates can shrink the base.
- **[malthusian-trap](skills/econ-macro-theories/malthusian-trap/SKILL.md)** — Malthusian trap: pre-industrial productivity gains often absorbed by population, stalling per-capita rise.
- **[modern-monetary-theory](skills/econ-macro-theories/modern-monetary-theory/SKILL.md)** — MMT: for a sovereign currency issuer, the hard constraint is inflation/real resources—not household-style “tax first.”
- **[monetarism](skills/econ-macro-theories/monetarism/SKILL.md)** — Monetarism: inflation is ultimately a monetary phenomenon; prefer rules over fine-tuned stimulus.
- **[multiplier-effect](skills/econ-macro-theories/multiplier-effect/SKILL.md)** — Multiplier effect: autonomous spending can amplify into larger output changes via income–consumption chains.
- **[okuns-law](skills/econ-macro-theories/okuns-law/SKILL.md)** — Okun’s law: faster growth vs potential usually lowers unemployment (empirical rule, not identity).
- **[phillips-curve](skills/econ-macro-theories/phillips-curve/SKILL.md)** — Phillips curve: short-run inflation–unemployment tradeoff; long run may be vertical at natural unemployment.
- **[purchasing-power-parity](skills/econ-macro-theories/purchasing-power-parity/SKILL.md)** — Purchasing power parity: long-run FX should equalize basket purchasing power across countries (relative/absolute PPP).
- **[rational-expectations](skills/econ-macro-theories/rational-expectations/SKILL.md)** — Rational expectations: agents use available info to anticipate policy, so systematic “tricks” rarely last.
- **[ricardian-equivalence](skills/econ-macro-theories/ricardian-equivalence/SKILL.md)** — Ricardian equivalence: under strict assumptions, debt-financed vs tax-financed spending leaves consumption unchanged.
- **[solow-growth-model](skills/econ-macro-theories/solow-growth-model/SKILL.md)** — Solow growth: capital has diminishing returns; long-run per-capita growth rests mainly on exogenous technical progress.
- **[supply-side-economics](skills/econ-macro-theories/supply-side-economics/SKILL.md)** — Supply-side economics: raise potential output via production-side incentives (taxes, regulation), not only demand.
- **[taylor-rule](skills/econ-macro-theories/taylor-rule/SKILL.md)** — Taylor rule: set policy rates from inflation gap and output gap systematically.
- **[tobins-q](skills/econ-macro-theories/tobins-q/SKILL.md)** — Tobin’s Q: market value vs replacement cost of assets; Q>1 favors expansion.
- **[trickle-down-economics](skills/econ-macro-theories/trickle-down-economics/SKILL.md)** — Trickle-down: claim that gains at the top percolate downward—often weakly evidenced and easily misused.

### Microeconomics & Markets（31）

Microeconomics and market mechanisms.

- **[adverse-selection](skills/econ-micro-markets/adverse-selection/SKILL.md)** — Adverse selection: before contracting, the less-informed side disproportionately attracts “bad” counterparties.
- **[asymmetric-information](skills/econ-micro-markets/asymmetric-information/SKILL.md)** — Asymmetric information: one side knows critically more than the other.
- **[barriers-to-entry](skills/econ-micro-markets/barriers-to-entry/SKILL.md)** — Barriers to entry: obstacles that block or delay competitive entry.
- **[comparative-advantage](skills/econ-micro-markets/comparative-advantage/SKILL.md)** — Comparative advantage: specialize where relative cost is lowest, then trade for mutual gains.
- **[consumer-surplus](skills/econ-micro-markets/consumer-surplus/SKILL.md)** — Consumer surplus: sum of gaps between willingness to pay and actual price.
- **[diminishing-marginal-utility](skills/econ-micro-markets/diminishing-marginal-utility/SKILL.md)** — Diminishing marginal utility: each extra unit usually adds less satisfaction.
- **[diminishing-returns](skills/econ-micro-markets/diminishing-returns/SKILL.md)** — Diminishing returns: with other inputs fixed, extra units of one input eventually add less output.
- **[economies-of-scale](skills/econ-micro-markets/economies-of-scale/SKILL.md)** — Economies of scale: long-run average cost falls as output expands.
- **[economies-of-scope](skills/econ-micro-markets/economies-of-scope/SKILL.md)** — Economies of scope: producing multiple goods together costs less than producing them separately.
- **[equilibrium-price](skills/econ-micro-markets/equilibrium-price/SKILL.md)** — Equilibrium price: market-clearing price where quantity supplied equals quantity demanded.
- **[externality](skills/econ-micro-markets/externality/SKILL.md)** — Externality: effects on bystanders not reflected in market prices.
- **[general-equilibrium](skills/econ-micro-markets/general-equilibrium/SKILL.md)** — General equilibrium: linked analysis where all markets clear simultaneously.
- **[lemons-market](skills/econ-micro-markets/lemons-market/SKILL.md)** — Lemons market: quality asymmetry can drive bad products to crowd out good ones.
- **[marginal-thinking](skills/econ-micro-markets/marginal-thinking/SKILL.md)** — Marginal thinking: compare the benefit and cost of one more unit, not the average. (`v0.1-draft`)
- **[monopolistic-competition](skills/econ-micro-markets/monopolistic-competition/SKILL.md)** — Monopolistic competition: many firms sell differentiated goods—some pricing power plus intense rivalry.
- **[monopoly-natural-monopoly](skills/econ-micro-markets/monopoly-natural-monopoly/SKILL.md)** — Monopoly / natural monopoly: sole supply; natural monopoly when one firm is the cheapest way to produce.
- **[moral-hazard](skills/econ-micro-markets/moral-hazard/SKILL.md)** — Moral hazard: after contracting, one party changes hidden behavior because they don’t bear full consequences.
- **[oligopoly](skills/econ-micro-markets/oligopoly/SKILL.md)** — Oligopoly: a few large firms strategically watch each other’s price and output.
- **[opportunity-cost](skills/econ-micro-markets/opportunity-cost/SKILL.md)** — Opportunity cost: value of the best forgone alternative under mutually exclusive choices.
- **[pareto-efficiency](skills/econ-micro-markets/pareto-efficiency/SKILL.md)** — Pareto efficiency: no one can be made better off without making someone worse off.
- **[perfect-competition](skills/econ-micro-markets/perfect-competition/SKILL.md)** — Perfect competition: many small firms, homogeneous goods, everyone a price taker.
- **[price-discrimination](skills/econ-micro-markets/price-discrimination/SKILL.md)** — Price discrimination: charging different buyers different prices for the same-cost good.
- **[price-elasticity](skills/econ-micro-markets/price-elasticity/SKILL.md)** — Price elasticity: how sensitive quantity is to price changes.
- **[principal-agent](skills/econ-micro-markets/principal-agent/SKILL.md)** — Principal–agent: agents don’t fully act for principals when goals and information diverge.
- **[producer-surplus](skills/econ-micro-markets/producer-surplus/SKILL.md)** — Producer surplus: gap between price and seller marginal cost (or minimum willingness to sell).
- **[public-goods](skills/econ-micro-markets/public-goods/SKILL.md)** — Public goods: non-excludable and non-rival; markets often undersupply them.
- **[signaling](skills/econ-micro-markets/signaling/SKILL.md)** — Signaling: costly, observable actions used to prove a hidden type.
- **[supply-and-demand](skills/econ-micro-markets/supply-and-demand/SKILL.md)** — Supply and demand: price emerges from both sides, not unilateral will.
- **[tragedy-of-the-commons](skills/econ-micro-markets/tragedy-of-the-commons/SKILL.md)** — Tragedy of the commons: rival shared resources tend to be overused and depleted.
- **[transaction-costs-coase](skills/econ-micro-markets/transaction-costs-coase/SKILL.md)** — Transaction costs & Coase: with clear rights and low enough costs, parties can bargain externalities; else institutions matter.
- **[veblen-effect](skills/econ-micro-markets/veblen-effect/SKILL.md)** — Veblen effect: higher price raises demand via status/conspicuous signaling.

### Game Theory & Strategy（33）

Game theory and strategy models.

- **[auction-theory](skills/game-theory-models/auction-theory/SKILL.md)** — Auction theory: how rules shape bidding strategy and revenue.
- **[backward-induction](skills/game-theory-models/backward-induction/SKILL.md)** — Backward induction: solve from the last move backward to today’s best action.
- **[batna](skills/game-theory-models/batna/SKILL.md)** — BATNA: anchor your floor on the best alternative to a deal, find the ZOPA, and expand joint value. (`v0.1-draft`)
- **[bayesian-games](skills/game-theory-models/bayesian-games/SKILL.md)** — Bayesian games: strategic play under incomplete information and beliefs.
- **[bounded-rationality](skills/game-theory-models/bounded-rationality/SKILL.md)** — Bounded rationality & satisficing: seek “good enough,” not global optima.
- **[boxed-pigs](skills/game-theory-models/boxed-pigs/SKILL.md)** — Boxed pigs: the small pig free-rides while the big pig presses the lever.
- **[centipede-game](skills/game-theory-models/centipede-game/SKILL.md)** — Centipede game: rational early stop vs observed cooperation along the path.
- **[chicken-game](skills/game-theory-models/chicken-game/SKILL.md)** — Chicken game: first to yield loses face; mutual hardline crashes both.
- **[cooperative-games](skills/game-theory-models/cooperative-games/SKILL.md)** — Cooperative games: how coalitions form and divide the surplus.
- **[coordination-game](skills/game-theory-models/coordination-game/SKILL.md)** — Coordination game: multiple equilibria—players want to match the same one.
- **[core](skills/game-theory-models/core/SKILL.md)** — Core: allocations no coalition can improve upon for all its members.
- **[dictator-game](skills/game-theory-models/dictator-game/SKILL.md)** — Dictator game: giving when the receiver has no rejection power.
- **[evolutionary-stable-strategy](skills/game-theory-models/evolutionary-stable-strategy/SKILL.md)** — ESS: an evolutionarily stable strategy that resists invasion by mutants.
- **[folk-theorem](skills/game-theory-models/folk-theorem/SKILL.md)** — Folk theorem: in infinitely repeated games, cooperation can be sustained under patience.
- **[game-theory](skills/game-theory-models/game-theory/SKILL.md)** — Game theory (intro): players, strategies, payoffs; dominant strategies; Nash intuition; prisoner’s-dilemma demo.
- **[hawk-dove](skills/game-theory-models/hawk-dove/SKILL.md)** — Hawk–dove: evolutionary tradeoff between aggression and yielding.
- **[matching-theory](skills/game-theory-models/matching-theory/SKILL.md)** — Matching theory (Gale–Shapley): stable matching via deferred acceptance.
- **[mechanism-design](skills/game-theory-models/mechanism-design/SKILL.md)** — Mechanism design: reverse-engineer rules to achieve a target outcome.
- **[minimax-theorem](skills/game-theory-models/minimax-theorem/SKILL.md)** — Minimax theorem: optimal defensive value in zero-sum play.
- **[nash-equilibrium](skills/game-theory-models/nash-equilibrium/SKILL.md)** — Nash equilibrium: a stable profile where no one gains by unilaterally changing strategy.
- **[positive-negative-sum-game](skills/game-theory-models/positive-negative-sum-game/SKILL.md)** — Positive/negative-sum games: cooperation can create surplus; conflict can destroy total value.
- **[prisoners-dilemma](skills/game-theory-models/prisoners-dilemma/SKILL.md)** — Prisoner’s dilemma: individually rational moves yield collectively worse outcomes.
- **[repeated-games](skills/game-theory-models/repeated-games/SKILL.md)** — Repeated games: long interaction can sustain cooperation (e.g., tit-for-tat).
- **[schelling-point](skills/game-theory-models/schelling-point/SKILL.md)** — Schelling point: the option people converge on without communication.
- **[shapley-value](skills/game-theory-models/shapley-value/SKILL.md)** — Shapley value: fair division by average marginal contribution.
- **[signaling-games](skills/game-theory-models/signaling-games/SKILL.md)** — Signaling games: informed senders and uninformed receivers contest information.
- **[skin-in-the-game](skills/game-theory-models/skin-in-the-game/SKILL.md)** — Skin in the game: whether advisers and decision-makers bear the downside. (`v0.1-draft`)
- **[stag-hunt](skills/game-theory-models/stag-hunt/SKILL.md)** — Stag hunt: cooperation pays more but requires mutual trust; safe hare is tempting.
- **[subgame-perfect-equilibrium](skills/game-theory-models/subgame-perfect-equilibrium/SKILL.md)** — Subgame-perfect equilibrium: refine Nash by eliminating non-credible threats.
- **[travelers-dilemma](skills/game-theory-models/travelers-dilemma/SKILL.md)** — Traveler’s dilemma: chasing individual optimum can make both worse off.
- **[trust-game](skills/game-theory-models/trust-game/SKILL.md)** — Trust game: first mover risks resources betting on reciprocal return.
- **[ultimatum-game](skills/game-theory-models/ultimatum-game/SKILL.md)** — Ultimatum game: responders may reject unfair splits even at a personal cost.
- **[zero-sum-game](skills/game-theory-models/zero-sum-game/SKILL.md)** — Zero-sum game: one side’s gain equals the other’s loss.

### Behavioral Biases（35）

Prospect theory, heuristics, and systematic biases.

- **[ambiguity-aversion](skills/behavioral-biases/ambiguity-aversion/SKILL.md)** — Ambiguity aversion: prefer known risks over unknown probabilities—even when expected value may favor the latter.
- **[anchoring](skills/behavioral-biases/anchoring/SKILL.md)** — Anchoring: first numbers/impressions unduly pull later judgments and negotiation offers.
- **[attribution-theory](skills/behavioral-biases/attribution-theory/SKILL.md)** — Attribution theory: separate internal vs external explanations of outcomes; watch bias patterns.
- **[authority-bias](skills/behavioral-biases/authority-bias/SKILL.md)** — Authority bias: titles, uniforms, or expert aura lower independent verification standards.
- **[availability-heuristic](skills/behavioral-biases/availability-heuristic/SKILL.md)** — Availability heuristic: vivid/recent/easy-to-recall cases mistaken for higher base rates.
- **[bystander-effect](skills/behavioral-biases/bystander-effect/SKILL.md)** — Bystander effect: diffusion of responsibility in groups, and the evidence limits (including the Genovese myth). (`v0.1-draft`)
- **[commitment-consistency](skills/behavioral-biases/commitment-consistency/SKILL.md)** — Commitment & consistency: small pledges escalate into larger compliance—or help lock better habits.
- **[confirmation-bias](skills/behavioral-biases/confirmation-bias/SKILL.md)** — Confirmation bias: search, remember, and interpret evidence in ways that protect prior beliefs.
- **[curse-of-knowledge](skills/behavioral-biases/curse-of-knowledge/SKILL.md)** — Curse of knowledge: once you know it, you can't imagine not knowing it; explanations and docs fail. (`v0.1-draft`)
- **[decoy-effect](skills/behavioral-biases/decoy-effect/SKILL.md)** — Decoy effect: an asymmetrically dominated third option steers share between two real options.
- **[default-effect](skills/behavioral-biases/default-effect/SKILL.md)** — Default effect: preset options (opt-in/out) heavily shape choices like donations or privacy.
- **[denominator-neglect](skills/behavioral-biases/denominator-neglect/SKILL.md)** — Denominator neglect: attending to counts and cases while ignoring rates and absolute risk. (`v0.1-draft`)
- **[dunning-kruger](skills/behavioral-biases/dunning-kruger/SKILL.md)** — Dunning–Kruger: low performers often overestimate relative ability; calibrate self-assessment.
- **[endowment-effect](skills/behavioral-biases/endowment-effect/SKILL.md)** — Endowment effect: mere ownership inflates valuation and blocks trades/rebalancing.
- **[framing-effect](skills/behavioral-biases/framing-effect/SKILL.md)** — Framing effect: identical outcomes change choices when worded as gains vs losses.
- **[gamblers-fallacy](skills/behavioral-biases/gamblers-fallacy/SKILL.md)** — Gambler’s fallacy: believing independent random sequences “owe” a correction.
- **[hedonic-adaptation](skills/behavioral-biases/hedonic-adaptation/SKILL.md)** — Hedonic adaptation: emotional impact fades, though not every life event is fully adapted to. (`v0.1-draft`)
- **[hindsight-bias](skills/behavioral-biases/hindsight-bias/SKILL.md)** — Hindsight bias: after outcomes, exaggerate how predictable they felt beforehand.
- **[hot-hand-fallacy](skills/behavioral-biases/hot-hand-fallacy/SKILL.md)** — Hot-hand fallacy: treat random or weak streaks as a hot state that warrants chasing.
- **[hyperbolic-discounting](skills/behavioral-biases/hyperbolic-discounting/SKILL.md)** — Hyperbolic discounting: overweight near-term rewards/costs → time-inconsistent plans.
- **[illusion-of-control](skills/behavioral-biases/illusion-of-control/SKILL.md)** — Illusion of control: overestimate influence over random or uncontrollable outcomes.
- **[law-of-small-numbers](skills/behavioral-biases/law-of-small-numbers/SKILL.md)** — Law of small numbers: treat tiny-sample noise as a stable law.
- **[loss-aversion](skills/behavioral-biases/loss-aversion/SKILL.md)** — Loss aversion: losses loom larger than equal-sized gains relative to a reference point.
- **[mental-accounting](skills/behavioral-biases/mental-accounting/SKILL.md)** — Mental accounting: fungible money is split into mental buckets that drive inconsistent choices.
- **[overconfidence](skills/behavioral-biases/overconfidence/SKILL.md)** — Overconfidence: overrate knowledge precision, control, or relative rank → oversized bets/plans.
- **[peak-end-rule](skills/behavioral-biases/peak-end-rule/SKILL.md)** — Peak-end rule: remembered experience is dominated by the peak and the ending.
- **[prospect-theory](skills/behavioral-biases/prospect-theory/SKILL.md)** — Prospect theory: reference dependence, S-shaped value, and probability weighting in risky choice.
- **[reciprocity](skills/behavioral-biases/reciprocity/SKILL.md)** — Reciprocity: “give first, then ask” creates return pressure—for defense or fair design.
- **[representativeness-heuristic](skills/behavioral-biases/representativeness-heuristic/SKILL.md)** — Representativeness: judge probability by “how typical the story looks,” ignoring base rates.
- **[scarcity-principle](skills/behavioral-biases/scarcity-principle/SKILL.md)** — Scarcity principle: limited/urgent/exclusive cues inflate subjective value beyond real constraints.
- **[self-serving-bias](skills/behavioral-biases/self-serving-bias/SKILL.md)** — Self-serving bias: credit for success, blame for failure on circumstances, with cross-cultural variation. (`v0.1-draft`)
- **[social-proof](skills/behavioral-biases/social-proof/SKILL.md)** — Social proof: follow “what others do,” especially under uncertainty.
- **[status-quo-bias](skills/behavioral-biases/status-quo-bias/SKILL.md)** — Status quo bias: prefer keeping current arrangements even when switching has higher expected net value.
- **[sunk-cost](skills/behavioral-biases/sunk-cost/SKILL.md)** — Sunk cost: ignore irrecoverable past outlays when deciding whether to continue.
- **[survivorship-bias](skills/behavioral-biases/survivorship-bias/SKILL.md)** — Survivorship bias: infer success rules only from survivors; failures were filtered out of view.

### Finance & Investing（30）

Finance and investing models.

- **[beta-alpha](skills/finance-investing-models/beta-alpha/SKILL.md)** — Beta / alpha: split returns into factor exposure (β) vs unexplained intercept (α).
- **[black-scholes](skills/finance-investing-models/black-scholes/SKILL.md)** — Black–Scholes: European option pricing intuition driven by spot, strike, time, rates, dividends, vol.
- **[bubble-cycle](skills/finance-investing-models/bubble-cycle/SKILL.md)** — Bubble cycle: check leverage, narrative, and valuation stretch by stage—not post-hoc labels.
- **[cantillon-effect](skills/finance-investing-models/cantillon-effect/SKILL.md)** — Cantillon effect: new money/credit benefits early receivers; later ones face higher prices.
- **[capm](skills/finance-investing-models/capm/SKILL.md)** — CAPM: expected return = risk-free + β×market premium; separate diversifiable vs systematic risk.
- **[compounding](skills/finance-investing-models/compounding/SKILL.md)** — Compounding: long-run growth needs reinvested returns × sustainable rate × enough time.
- **[dcf](skills/finance-investing-models/dcf/SKILL.md)** — DCF: discount future cash flows to today; write CF, discount rate, and terminal assumptions first.
- **[dividend-discount-model](skills/finance-investing-models/dividend-discount-model/SKILL.md)** — Dividend discount model: stock as PV of future dividends (Gordon / multi-stage DDM).
- **[duration-convexity](skills/finance-investing-models/duration-convexity/SKILL.md)** — Duration & convexity: first- and second-order bond price sensitivity to rates.
- **[efficient-market-hypothesis](skills/finance-investing-models/efficient-market-hypothesis/SKILL.md)** — EMH: whether prices reflect available information and active outperformance is predictable (weak/semi/strong).
- **[fama-french-three-factor](skills/finance-investing-models/fama-french-three-factor/SKILL.md)** — Fama–French 3-factor: decompose excess returns into market, size (SMB), and value (HML).
- **[financial-accelerator](skills/finance-investing-models/financial-accelerator/SKILL.md)** — Financial accelerator: asset prices and credit constraints amplify each other.
- **[fisher-effect](skills/finance-investing-models/fisher-effect/SKILL.md)** — Fisher effect: nominal rate ≈ real rate + expected inflation; keep nominal/real consistent.
- **[greater-fool-theory](skills/finance-investing-models/greater-fool-theory/SKILL.md)** — Greater fool theory: buy only to sell to someone willing to pay more.
- **[investment-clock](skills/finance-investing-models/investment-clock/SKILL.md)** — Investment clock: map growth×inflation regimes to tactical asset-class tilts.
- **[kelly-criterion](skills/finance-investing-models/kelly-criterion/SKILL.md)** — Kelly criterion: size bets from odds and edge; practice often uses fractional Kelly.
- **[limits-to-arbitrage](skills/finance-investing-models/limits-to-arbitrage/SKILL.md)** — Limits to arbitrage: why mispricing can persist despite “knowing better.”
- **[liquidity-preference](skills/finance-investing-models/liquidity-preference/SKILL.md)** — Liquidity preference: motives to hold money and how they shape interest rates.
- **[minsky-moment](skills/finance-investing-models/minsky-moment/SKILL.md)** — Minsky moment: stability breeds leverage/speculation until refinancing breaks.
- **[modern-portfolio-theory](skills/finance-investing-models/modern-portfolio-theory/SKILL.md)** — Modern portfolio theory: mean–variance diversification and the efficient frontier.
- **[momentum-reversal](skills/finance-investing-models/momentum-reversal/SKILL.md)** — Momentum & reversal: empirical continuation vs extreme mean-reversion patterns.
- **[noise-trader-risk](skills/finance-investing-models/noise-trader-risk/SKILL.md)** — Noise-trader risk: being right can still force losses if irrational flows push prices further.
- **[pe-pb-valuation](skills/finance-investing-models/pe-pb-valuation/SKILL.md)** — P/E & P/B: relative valuation in comps and historical percentiles.
- **[rebalancing](skills/finance-investing-models/rebalancing/SKILL.md)** — Rebalancing: pull weights back to targets on time or band triggers.
- **[risk-parity](skills/finance-investing-models/risk-parity/SKILL.md)** — Risk parity: allocate by risk contribution, not by capital weights.
- **[rule-of-72](skills/finance-investing-models/rule-of-72/SKILL.md)** — Rule of 72: quick mental estimate of years to double under compounding.
- **[sharpe-ratio](skills/finance-investing-models/sharpe-ratio/SKILL.md)** — Sharpe ratio: excess return per unit of total volatility.
- **[stock-bond-seesaw](skills/finance-investing-models/stock-bond-seesaw/SKILL.md)** — Stock–bond seesaw: risk-appetite shifts often move equities and bonds in opposite directions.
- **[value-premium](skills/finance-investing-models/value-premium/SKILL.md)** — Value premium: cheaper valuation portfolios’ long-run average excess (with long drawdowns).
- **[yield-curve](skills/finance-investing-models/yield-curve/SKILL.md)** — Yield curve: term structure as a read on expectations, term premium, and macro regime.

### Systems & Classic Effects（32）

System dynamics and classic effects.

- **[barrel-effect](skills/systems-classic-effects/barrel-effect/SKILL.md)** — Barrel effect: effective capacity is set by the shortest stave / tightest constraint.
- **[black-swan](skills/systems-classic-effects/black-swan/SKILL.md)** — Black swan: rare, high-impact, retrospectively narratable extremes.
- **[boiling-frog](skills/systems-classic-effects/boiling-frog/SKILL.md)** — Boiling frog: gradual harm with baseline numbness (metaphor—use carefully).
- **[broken-windows](skills/systems-classic-effects/broken-windows/SKILL.md)** — Broken windows: tolerated small disorder signals invite larger disorder.
- **[butterfly-effect](skills/systems-classic-effects/butterfly-effect/SKILL.md)** — Butterfly effect: sensitive dependence—tiny initial differences explode in nonlinear systems.
- **[catfish-effect](skills/systems-classic-effects/catfish-effect/SKILL.md)** — Catfish effect: introduce credible competition to wake a stagnant group.
- **[domino-effect](skills/systems-classic-effects/domino-effect/SKILL.md)** — Domino effect: stepwise cascade along a coupled chain.
- **[entropy-increase](skills/systems-classic-effects/entropy-increase/SKILL.md)** — Entropy increase: isolated systems tend toward disorder; organizational metaphors need clear boundaries.
- **[feedback-loops](skills/systems-classic-effects/feedback-loops/SKILL.md)** — Feedback loops: reinforcing vs balancing polarity and where to intervene.
- **[free-rider-effect](skills/systems-classic-effects/free-rider-effect/SKILL.md)** — Free-rider effect: enjoy collective benefits while underpaying—public goods undersupply.
- **[goodhart-law](skills/systems-classic-effects/goodhart-law/SKILL.md)** — Goodhart's law: a metric that becomes a target gets gamed and stops tracking the goal. (`v0.1-draft`)
- **[gray-rhino](skills/systems-classic-effects/gray-rhino/SKILL.md)** — Gray rhino: high-probability, high-impact threats already in view but still deferred.
- **[halo-effect](skills/systems-classic-effects/halo-effect/SKILL.md)** — Halo effect: one salient trait improperly generalizes to overall evaluation.
- **[hawthorne-effect](skills/systems-classic-effects/hawthorne-effect/SKILL.md)** — Hawthorne effect: being observed itself changes behavior and contaminates causal claims.
- **[lindy-effect](skills/systems-classic-effects/lindy-effect/SKILL.md)** — Lindy effect: for non-perishables, longer survival implies longer expected remaining life. (`v0.1-draft`, adapted import)
- **[lock-in-effect](skills/systems-classic-effects/lock-in-effect/SKILL.md)** — Lock-in: switching costs trap users or organizations in a path.
- **[long-tail](skills/systems-classic-effects/long-tail/SKILL.md)** — Long tail: when distribution costs are low enough, niche demand aggregates into meaningful volume.
- **[matthew-effect](skills/systems-classic-effects/matthew-effect/SKILL.md)** — Matthew effect: cumulative advantage—the strong get stronger, the weak weaker.
- **[metcalfes-law](skills/systems-classic-effects/metcalfes-law/SKILL.md)** — Metcalfe’s law: potential connections in a compatible network grow ~n² with nodes.
- **[murphys-law](skills/systems-classic-effects/murphys-law/SKILL.md)** — Murphy’s law: what can go wrong eventually will—if chance and exposure suffice; use for poka-yoke.
- **[pareto-principle](skills/systems-classic-effects/pareto-principle/SKILL.md)** — Pareto principle: a minority of causes often drive a majority of results—measure concentration first.
- **[parkinsons-law](skills/systems-classic-effects/parkinsons-law/SKILL.md)** — Parkinson’s law: work/org expands to fill available time and headcount.
- **[path-dependence](skills/systems-classic-effects/path-dependence/SKILL.md)** — Path dependence: historical choices lock future direction via increasing returns and related mechanisms.
- **[peter-principle](skills/systems-classic-effects/peter-principle/SKILL.md)** — Peter principle: promotion for competence until reaching a level of incompetence.
- **[projection-effect](skills/systems-classic-effects/projection-effect/SKILL.md)** — Projection: assume others share your model/preferences—mind-reading by default.
- **[pygmalion-effect](skills/systems-classic-effects/pygmalion-effect/SKILL.md)** — Pygmalion effect: expectations shape treatment, which shapes actual performance.
- **[ratchet-effect](skills/systems-classic-effects/ratchet-effect/SKILL.md)** — Ratchet effect: consumption, pay, or standards rise easily and fall hard.
- **[second-order-thinking](skills/systems-classic-effects/second-order-thinking/SKILL.md)** — Second-order thinking: ask “and then what?”—consequences of consequences and others’ reactions.
- **[serial-position-effect](skills/systems-classic-effects/serial-position-effect/SKILL.md)** — Serial position: primacy and recency make starts and ends more memorable in ordered lists.
- **[stereotyping](skills/systems-classic-effects/stereotyping/SKILL.md)** — Stereotyping: replace individual evidence with group labels.
- **[system-dynamics](skills/systems-classic-effects/system-dynamics/SKILL.md)** — System dynamics: stocks, flows, delays—dynamic modeling and policy experiments.
- **[systems-thinking](skills/systems-classic-effects/systems-thinking/SKILL.md)** — Systems thinking: climb from events to patterns, stocks/flows, feedback, and leverage points.

---

[中文](README.zh-CN.md)
