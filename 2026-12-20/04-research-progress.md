# 04 — Research Progress (2026-12-20)

Four arXiv papers from the last 17 days that **converge on one thesis**: **reasoning is a cost, measure it, and spend it selectively**. This is the engineering-actionable story of the month.

---

## 1. Reasoning-as-Cost planning (arXiv:2612.20708, Dec 13) {#1-reasoning-as-cost}

**Title.** "Treating Reasoning as a Cost in Open-World Agentic Planning"

**Link.** [arXiv:2612.20708](https://arxiv.org/abs/2612.20708) `[primary]`

**Headline result.** Selective reasoning + persistent-model revision drops LLM token spend **by an order of magnitude or more** at matched task performance.

**What the paper actually does.** The authors model an **open-world agent** (one that discovers new information as it acts, vs a closed task spec). They ask: given that **LLM reasoning is expensive but information-gathering is also expensive**, when should the agent **invoke reasoning** vs **gather more information** vs **just act**? They train a controller that **persistently updates its world-model** based on tool-call results, and **only invokes LLM reasoning when the model's own uncertainty is high enough to justify the cost**.

**The key engineering idea** (useful whether you read the full paper or not): **cache the model's beliefs between tool calls; don't re-reason from scratch**. Most agent architectures today re-prompt the model with the full history on every step, which **re-computes the same reasoning**. Treating the model's internal state as **persistent** and **only reasoning on uncertainty-triggered events** is the ~10× cost reduction.

**Why it matters for your work.**

- **Practical.** This is the paper the Dec-20 "ship this weekend" artifact ([`03` §3](./03-practical-skills-and-tools.md#3-ship-this-weekend)) implements in miniature. If you only read one paper this month, read this one.
- **Theoretical.** It formalizes something practitioners have been doing ad hoc for 18 months: **"ReAct with budget"**, **"CoT with skip-logic"**. **The paper gives those patterns a measurable name.** Useful in interviews.
- **Business.** This is the **academic grounding for agent-cost-observability startups**. If someone's pitching one, this is their theoretical reference.

---

## 2. Medical AgentTool-RL (arXiv:2612.27998, Dec 17) {#2-medical-agent-rl}

**Title.** "Decoupling Medical LLM Reasoning with AgentTool Reinforcement Learning"

**Link.** [arXiv:2612.27998](https://arxiv.org/abs/2612.27998) `[primary]`

**Headline result.** Splitting medical question-answering into **(knowledge, recall, inference)** — and training **reasoning and recall with separate GRPO-group objectives** — outperforms a single-objective CoT baseline on medical reasoning benchmarks.

**What they did.** Classical medical-LLM work treats a diagnostic question as **one chain-of-thought problem**: read the case, think, produce an answer. The authors argue this conflates three distinct skills:
1. **Knowledge** — the model has to recall relevant medical facts.
2. **Recall** — the model has to pull the *right* facts for this case.
3. **Inference** — the model has to combine those facts into a diagnostic conclusion.

They train with **separate group-wise objectives** (within the GRPO-style multi-trajectory RL framework): the **reasoning trajectory** is rewarded by final-answer correctness; the **recall trajectory** is rewarded by **length-regularized recall coverage** (did it pull the right facts, in minimum tokens).

**Why this generalizes beyond medicine.** The **"separate reward signals for separate agent sub-skills"** idea is the real contribution. It applies to **any domain** where agents must (a) recall a knowledge base, (b) reason over it, (c) produce a final decision. Legal-tech, biotech, finance, complex customer-support — all have the same shape.

**Why it matters for your work.**

- **Practical.** If you're building a RAG-plus-agent system, **log recall and reasoning separately**. The paper's engineering-actionable insight is **you can (and should) measure recall quality independently of answer quality**. Most production RAG stacks don't.
- **Theoretical.** GRPO is the **post-DeepSeek, post-DPO-era alignment primitive** of 2026. Reading one of the better applications of it to agent sub-skill training is calibrating for interview conversations about RL finetuning.
- **Startup.** **"Vertical AI agent with trained-recall + trained-reasoning stages"** is a real seed pitch in Q1 2027 for any vertical that has **a dense, structured knowledge base** (medical records, legal precedents, SEC filings). The paper is the methodological validation.

---

## 3. Physical Reasoning Agent benchmark (arXiv:2612.25837, Dec 16) {#3-physical-reasoning-benchmark}

**Title.** "Benchmarking and Advancing Physical Reasoning in Large Language Models Through Agents"

**Link.** [arXiv:2612.25837](https://arxiv.org/abs/2612.25837) `[primary]`

**Headline result.** A **200-case physics-reasoning benchmark** across 10 domains (manipulation, locomotion, collision, friction, etc.) with **ranked agent scaffolds**: **plain CoT < RAG < executable-Python**. Giving an LLM a Python interpreter closes most of the physical-reasoning gap.

**What they did.** Took 200 physics problems spanning 10 domains from robotics and simulation literature. Evaluated **5 agent scaffolds**:
1. Plain prompting
2. Chain-of-thought
3. Retrieval-augmented generation (RAG) over physics-reference materials
4. **Executable Python** (LLM writes code, Python runs it, answer returned)
5. Combination (RAG + Python)

**The result confirms practitioner intuition with real numbers.** Plain CoT does poorly on anything requiring multi-step physical quantity tracking (e.g., projectile motion with air resistance). RAG helps when the issue is **knowing the formula**. Executable Python helps when the issue is **doing the computation correctly**. The combination is the ceiling.

**Why this matters beyond robotics.** The pattern generalizes: **if your task has a "do the arithmetic / do the simulation correctly" bottleneck**, giving the model **executable Python** beats more reasoning. **This is the "LLMs are bad calculators; teach them to call one" principle, rigorously benchmarked** for a specific domain.

**Why it matters for your work.**

- **Practical.** **If your agent is doing anything quantitative**, your first optimization is **give it Python, not more reasoning tokens**. This paper is the benchmark number to cite.
- **Theoretical.** **Executable-Python-as-tool** is arguably the **highest-leverage single tool** in the agent toolbox. Papers that quantify this are gold for building architectural intuition.
- **Startup.** **"AI agent for physical / simulation workflows"** — robotics, structural engineering, materials science, manufacturing — the stack is now **LLM + Python + domain-specific numerical library**. The paper validates the shape.

---

## 4. Risk-Aware Decisions in Tool-Using Agents (arXiv:2612.05236, Dec 3) {#4-risk-aware-decisions}

**Title.** "Risk-Aware Decision-Making in LLM Agents: Evaluating Abstention, Verification, and Evidence Freshness"

**Link.** [arXiv:2612.05236](https://arxiv.org/abs/2612.05236) `[primary]`

**Headline result.** Compares **5 agent decision strategies** — **act, verify, ask-for-clarification, abstain, re-gather-fresh-evidence** — across **5 simulated tool-use domains**. Finds that **abstention and verification** are systematically **under-used by default-tuned agents** and **over-used by safety-tuned agents**; there's a well-measurable Pareto frontier.

**What the paper actually formalizes.** Every agent decision falls into one of five responses when uncertainty is non-zero:
1. **Act** — execute the best-guess action immediately.
2. **Verify** — call a verification tool before acting.
3. **Ask** — surface a clarification question to the user.
4. **Abstain** — decline to act (output "I don't know" / "insufficient data").
5. **Freshen** — re-gather evidence (e.g., re-search, re-query) before deciding.

**The engineering value is the decision-tree.** When should an agent abstain vs ask? When should it verify vs just act? **Default-tuned agents (Claude Opus / GPT-6 base behaviors) under-abstain and under-verify** — they act too fast. **Over-safety-tuned agents (some Anthropic post-deployment classifiers) over-abstain** — they refuse to act when they should just verify. **The Pareto-optimal policy depends on the domain**.

**Why it matters for your work.**

- **Practical.** **Every production agent you build needs an explicit abstention/verification policy.** Most teams don't set one and inherit the model's default behavior. **This paper's framework is the vocabulary for the policy decision.**
- **Theoretical.** Links to the Dec-18 Anthropic safeguard move ([`01` §2](./01-big-lab-moves.md#2-anthropic-safeguards)): Anthropic is **structurally shifting their models toward more abstention** in capability-sensitive domains. The paper tells you what that policy choice costs on non-sensitive tasks.
- **Startup.** **"Agent-policy framework for enterprise AI governance"** is a real seed-stage pitch. The customer is any regulated F500 deploying Claude / GPT; they need a declarative policy language ("abstain when confidence <X; verify when financial impact >Y; ask when ambiguity >Z"). **The paper is the vocabulary primer.**

---

## 5. The through-line {#5-the-through-line}

**One sentence read of all four papers.** **Reasoning is a cost. Measure it. Spend it selectively. Give the agent cheaper tools (executable Python, trained recall, verification) and only pay for reasoning when the task needs it.**

**This is a different thesis from 2025's.** Two years ago, the research direction was **"scale up reasoning — more tokens, longer chains, deeper thought"**. **In 2026, the frontier is scaling it down — keep reasoning sharp, use it rarely, use cheaper tools everywhere else.**

**For your 2027 engineering choices.**

1. **Default thinking-budget should be 0.** Enable thinking only on tasks where it demonstrably pays. (See [`03` §3](./03-practical-skills-and-tools.md#3-ship-this-weekend) for how to measure which ones.)
2. **Give every agent executable Python.** It's the highest-leverage single tool.
3. **Train (or specify) a verification sub-skill.** Don't rely on the model's default act-fast behavior.
4. **Log reasoning and recall separately.** You can't optimize what you don't measure.

**For interview conversations.** These four papers form a coherent "state of the field end of 2026" story. If asked **"what's been interesting in LLM research this quarter?"** — answer with **"the reasoning-as-cost cluster. Three papers from December 2026 converge on the idea that selective reasoning beats always-on CoT by ~10× in cost at matched quality. The engineering implication is that thinking-budget should be a per-task setting, not a global one."** That's a strong, specific, current-research-informed answer that puts you above median applicants in Q1 2027 screens.

→ Cross-link: this thread continues from the Dec-1 planning-not-scale thesis ([`2026-12-01` §4](../2026-12-01/04-research-progress.md)) and the Dec-2 three-paper arXiv cluster ([`2026-12-02` §1-3](../2026-12-02/04-research-progress.md)). Next watch: **whether a major lab publishes a reasoning-budget scheduling paper in Q1 2027** + **whether Anthropic exposes `thinking_budget` as a user-tunable parameter in production**.
