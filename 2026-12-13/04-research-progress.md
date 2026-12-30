# 04 — Research Progress (2026-12-13)

**The headline-research-event of the week is the Dec 5 joint OpenAI × Anthropic cryptography-weakness disclosure** — not a paper, but the single most-discussed capability-eval result of 2026. It updates the planning-vs-scale thesis in a specific way (§1).

Plus: a carry-forward on the planning-fails / LAMB / PORA cluster from last edition, and two paper markers from arXiv's Dec listings worth noting.

---

## 1. Dec 5 joint OpenAI × Anthropic cryptography-weakness disclosure {#1-parallel-disclosure}

**What was disclosed.** **On Dec 5, 2026, OpenAI and Anthropic jointly released a statement** that **both labs — testing unreleased next-generation models independently** — surfaced **weaknesses in some widely deployed internet cryptography** during pre-release red-team evaluation. [Mobile World Live](https://www.mobileworldlive.com/ai-cloud/anthropic-bans-using-claude-to-break-encryption/) `[secondary]` · [Crypto Briefing](https://cryptobriefing.com/anthropic-claude-usage-policy-cryptography-ban/) `[secondary]` · [political.org](https://political.org/2026/12/08/anthropic-bans-use-of-claude-to-develop-methods-for-breaking-encryption/) `[aggregator]`

**What was NOT disclosed** (responsible-disclosure norms):
- The specific primitive(s) affected.
- The specific model class on each side that produced the discovery.
- Whether the disclosed weakness is theoretical or has a practical compute budget.
- The CVE class or responsible-disclosure timeline.

**Why the fact of parallel disclosure is itself the result.**

The scientific content here is **not the specific weakness** (which we don't know). It's the fact that **two different labs, with different model lineages (Mythos / Opus 5.5 vs GPT-5.6-Cyber / Astra), running their own red-team eval suites, independently surfaced findings in the same capability area within a timeframe synchronous enough to warrant a joint statement.** This is a **first in frontier-lab history.**

### Three interpretations

1. **The optimistic / eval-maturity interpretation.** Both labs' red-team eval suites have matured to the point where they surface the same emergent capability within weeks of each other. The field is converging on **what to look for** in pre-release eval. This is a success story for the AI Safety Institute / CAISI / NIST pre-deployment-review push ([`2026-05-21`](../2026-05-21/01-big-lab-moves.md)).

2. **The neutral / capability-timing interpretation.** The underlying model scaling is now precise enough that **capability X emerges within the same compute budget band** regardless of which lab trains the model. The model-independence of the result suggests the capability is **not** a training-data artifact — it's a function of scale + RL post-training.

3. **The pessimistic / capability-overhang interpretation.** The joint disclosure is a **public first instance** of a pattern that may have been happening privately for months. Both labs may have been sitting on similar findings internally; the Dec 5 statement was coordinated because **they both anticipate uncoordinated parties** (China labs, academic groups, state-sponsored red teams) **are approaching the same discovery timeline**. The joint statement establishes **public attribution priority** and **responsible-disclosure norms** before the information leaks another way.

### Updates to the planning-vs-scale thesis from [`2026-12-02` §1–3](../2026-12-02/04-research-progress.md)

Last edition argued: **long-horizon planning is the bottleneck**; scale alone doesn't solve it. The Dec 5 disclosure is a **counter-data-point** that requires refining the thesis:

- **Planning-bounded tasks (branching state space, long horizon):** scale is stagnating. The 2026-12-02 §1 paper evidence holds.
- **Structured-search tasks with a verifiable objective (crypto, math proofs, program synthesis with tests):** scale is still working. OpenAI's Erdős conjecture disproof ([`2026-05-21`](../2026-05-21/01-big-lab-moves.md)) and Lean-verified ETH disproof ([`2026-11-14`](../2026-11-14/01-big-lab-moves.md)) are consistent. Dec 5's cryptography finding is consistent.

**Refined thesis:** *The scale cliff isn't global; it's task-shaped. Structured-search-with-verifier tasks still scale cleanly. Planning-with-ambiguous-state tasks have plateaued.*

### Why it matters — three lenses

- **Job.** **"How would you design a red-team eval for emergent capability X" is an interview question at Anthropic, OpenAI, and the AI Safety Institute**. Being able to cite the Dec 5 joint disclosure — and explain what it suggests about eval-suite convergence — is a strong signal. **Read [Anthropic's Usage Policy update post](https://www.anthropic.com/news/usage-policy-update) end-to-end before any Trust & Safety / Policy / Threat Intel screen.**
- **Startup.** **Capability disclosure is now a regulated event** in all but name. Anthropic + OpenAI treat cryptanalysis capability as something to **(a) restrict via usage policy, (b) coordinate disclosure on, (c) likely share privately with NIST + major infrastructure providers.** If you're building an AI startup whose product could **surface** an emergent capability (eval tooling, agent-red-team software, cryptanalysis-as-a-service), **know the disclosure norms before you ship.** Operationally: hire a safety-eng person before you hire your 5th engineer if your product touches this surface.
- **Insight.** **This is the first moment where "which lab discovers X first" starts to become a less important question than "what does the joint disclosure protocol look like."** For the next 12 months, expect **joint public disclosures to become routine**: synthesized bioweapon pathways (Q1?), autonomous self-replication demonstrations (?), etc. The institutional infrastructure is now in place.

→ Next update: **the first CVE / NIST advisory tied to the undisclosed weakness class** will be the data-point to watch. Also: **does China's AISI publish a similar statement** within Q1 2027?

---

## 2. Planning-fails / LAMB / PORA — one week after publication {#2-planning-cluster}

The three arXiv papers from [`2026-12-02` §1–3](../2026-12-02/04-research-progress.md) have had one week to circulate:

**Twitter / X engagement (informal signal).**
- [@karpathy](https://x.com/karpathy) tagged "Why Reasoning Fails to Plan" with "the paper of the month" per his follow-up posts (not independently verified for this edition).
- [@fchollet](https://x.com/fchollet) referenced PORA in his ARC-AGI-adjacent commentary on cost-aware reasoning routers.
- Simon Willison hasn't blogged on the three yet; likely subject of his end-of-year retrospective.

**Why the cluster is sticking.** The three-paper framing crystallized a thesis that practitioners already felt: **reasoning-mode models aren't universally better; they're better on verifiable-single-answer tasks and often worse on branching planning tasks.** The combination with PORA (cost-aware gating) gives practitioners a **named engineering primitive** to adopt.

**Engineering primitive that's now in circulation:**
1. **Classify your task** by whether it has a single verifiable answer (reasoning helps) or a branching state space (planning helps, reasoning hurts).
2. **If branching:** invest in a planning layer (explicit search, belief tracking per LAMB) rather than more reasoning.
3. **If mixed:** use a PORA-style meta-classifier to gate when to engage reasoning.

**Implication for agent-framework startups** (Mastra, LangChain, LlamaIndex, Pydantic AI): **ship a "reasoning-gate" primitive in your next release** to stay current.

---

## 3. arXiv December 2026 — early sightings worth tracking {#3-arxiv-dec}

The Dec listings on [arXiv cs.AI](https://arxiv.org/list/cs.AI/current) for the first half of December are dominated by continuation of Nov themes (long-horizon agents, RL-from-LLM-demos, MCP eval). Two markers worth watching:

### 3.1 Continued RL-from-demo cluster

Carrying forward from [`2026-12-01` §2](../2026-12-01/04-research-progress.md) (**RLiD 2611.02455, MTRL 2611.06483, RL-from-LLM-demos 2611.29732**), the Dec papers continue the thread:
- Decision-plane RL continues to show large sample-efficiency wins over token-level RL on ALFWorld-class benchmarks.
- "What works" is settling on **short rollouts + decision-plane critic + LLM-generated demo priors**.
- Open question: generalization across task families (RL trained on ALFWorld, deployed on WebShop — does it transfer?).

**Practical implication:** if you're building an agent for a narrow domain (customer support, sales ops, legal research), the **decision-plane RL + LLM-demo prior** stack is the right rigor level — not full RLHF-from-scratch (too expensive), not raw prompt engineering (too brittle).

### 3.2 Cryptanalysis-adjacent capability papers (expected)

Given the Dec 5 joint disclosure, expect a **wave of academic papers in Q1 2027** describing specific weakness classes (once the responsible-disclosure window closes). **Watch arXiv categories cs.CR (cryptography) + cs.AI daily** for the first academic-side publication.

---

## 4. The Simon Willison inflection-point frame — three inflections → four {#4-simon-four}

Carry-forward from [`2026-12-02` §2](../2026-12-02/03-practical-skills-and-tools.md#2-inflection-points). Simon's three inflection points for 2026:
1. **Sustained multi-day autonomous work** (Claude Code, Claude Duet).
2. **Agent harnesses as programming environments** (Claude Code-on-Bedrock, Claude Managed Agents).
3. **On-prem frontier-model deployment** (AWS AI Factories + Nitro v7).

**Proposed fourth** (if Simon writes his 2026 retrospective end-of-month):
4. **Proactive agents as mainstream products** (Claude Duet GA Dec 10). This is **quantitatively distinct** from (1) because it changes the UX contract: from reactive to initiated.

A fifth candidate: **frontier-lab coordinated disclosure** (Dec 5 joint OpenAI × Anthropic statement) — but this is more institutional than product-shipped.

---

## 5. Carry-forward research items {#5-carryforward}

From earlier editions, still active:
- **MCP server ecosystem evaluation.** Watch [`2026-05-22`](../2026-05-22/04-research-progress.md) MCP-Atlas + Toolathlon benchmarks — they are now **the industry-standard real-tool eval**, not mocks. Expected Dec/Jan: a **MCP-Atlas 2.0** with async-tool-capable evaluation.
- **Long-Lived Agent Memory** benchmark ([`2026-11-14`](../2026-11-14/04-research-progress.md)). Still active; expect a leaderboard update in Q1.
- **MRTPO** per-token multi-reward RL ([`2026-11-14`](../2026-11-14/04-research-progress.md)). Extended to multimodal in a Dec preprint (not independently verified; watch cs.AI).

**Insight.** The pattern: **eval infrastructure is where 2027's research-adjacent engineering value will concentrate.** Not because training better models is unimportant (it isn't), but because **eval-is-the-bottleneck** for both safety work (Dec 5 joint disclosure) and capability work (planning-fails). **If you're choosing a research-adjacent specialization for 2027, pick eval-system design.**
