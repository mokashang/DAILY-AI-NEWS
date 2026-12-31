# 04 — Research Progress (2026-12-25)

What's moving in the papers. Holiday-week edition — arXiv cadence slows between Dec 22 and Jan 2, so this is a synthesis of the Dec 1-22 crop plus the single thesis to carry into 2027.

---

## 1. The "planning gap" is formalizing into a recognized sub-field {#1-planning-gap-formalizes}

**Thesis carrying forward from [`2026-12-02` §7](../2026-12-02/00-tldr.md).** Three papers from the Dec-02 roundup set the frame:

- **"Why Reasoning Fails to Plan"** (2601.22311) — planning-centric autopsy of long-horizon decision-making
- **LAMB** (2610.26955) — latent-multi-hypothesis-belief tracking
- **PORA** (2610.27119) — learning when more reasoning actually pays off

**The thesis in one line.** *More test-time reasoning (longer CoT, bigger scratchpads, more token budget) does not monotonically improve long-horizon agentic performance past a threshold. The decoder has to know when to stop reasoning and start acting.*

**What's new in the Dec 15-22 crop.** Two directions are pushing on the thesis:

### Direction A: LLM + classical planner hybrids (new December paper: 2512.09629) {#1a-llm-classical-hybrid}

**"End-to-end PDDL Planning with Hardcoded and Dynamic Agents"** ([arXiv:2512.09629](https://arxiv.org/pdf/2512.09629)) is the latest in the LLM+PDDL-planner hybrid line. **PDDL** (Planning Domain Definition Language) is the classical AI-planning community's domain-specification language; the pitch here is: have the LLM **generate PDDL specifications** of the problem, then hand to a **classical solver** that actually finds the plan (rather than having the LLM try to generate the plan autoregressively).

**Why it matters.** The autoregressive-planning ceiling that Dec-02 highlighted has a **clear workaround**: you don't need to improve the LLM's planning capability monotonically; you can use the LLM for the parts it's good at (language → formal spec translation) and hand off the hard combinatorial part to tools with provable guarantees.

### Direction B: LLM-assisted planning surveys and benchmarks {#1b-surveys-and-benchmarks}

- **"Large Language Models for Planning: A Comprehensive and Systematic Survey"** ([arXiv:2505.19683v1](https://arxiv.org/pdf/2505.19683v1)) — curates **300+** planning-related papers. This is the benchmark reference for anyone entering the field in 2027. [GitHub reference repo linked in paper.]
- **"Inspire or Predict? Exploring New Paradigms in Assisting Classical Planners with Large Language Models"** ([arXiv:2508.11524](https://arxiv.org/pdf/2508.11524)) — frames two distinct paradigms (LLM as inspiration source for search heuristics vs. LLM as plan-completion predictor); argues the former is more robust than the latter.
- **"Robotouille: An Asynchronous Planning Benchmark for LLM Agents"** ([arXiv:2502.05227](https://arxiv.org/pdf/2502.05227)) — asynchronous multi-step cooking task benchmark; **currently top open-source benchmark for long-horizon agent planning**.

### Direction C: Survey of agentic reasoning {#1c-agentic-reasoning-survey}

**"A Survey of Agentic Reasoning for Large Language Models: Towards Recursively Self-Improving and Collective Agents"** ([arXiv:2601.12538](https://arxiv.org/pdf/2601.12538)) — January 2026 ID; comprehensive synthesis of agentic reasoning techniques.

**Why it matters — three lenses.**

- **Job.** **"I've read the planning survey" is a credible interview answer in Jan 2027.** Specifically for the FDE / Applied Research / Deployment Engineer lane at frontier labs, having **one page of notes on the 2505.19683 survey's main taxonomy** is a defensible response to the standard "where do you think agent research is heading" question. **30 minutes of reading + 15 minutes of note-taking** = a measurable interview upgrade.
- **Startup.** **The LLM+classical-planner hybrid lane is under-productized.** PDDL has been around since 1998; it's been academic-only forever. **A commercial API wrapper** that takes a natural-language problem spec, generates PDDL, runs a modern classical solver (Fast Downward, LAMA, OPTIC), and returns a plan — is a pitch you can ship in one month and sell to robotics / logistics / workflow-automation startups immediately. **Nobody has productized this.**
- **Insight.** **"Reasoning" vs. "planning" is now a distinct taxonomic split**, not interchangeable terms. The 2026 vocabulary has settled on: **reasoning** = step-by-step chain-of-thought on a single problem; **planning** = finding a sequence of actions in a combinatorial state space to achieve a goal. **These are different cognitive primitives**, and 2027 papers will treat them that way.

---

## 2. Research the Dec 18 Anthropic post implicitly cites: automated AI R&D risk {#2-automated-ai-rd-risk}

**Context.** Amodei's Dec 18 post cites "revised assessment of automated AI research risk" as the motivation for the Nov → Jan pretraining delay. **This isn't a specific paper citation; it's a reference to an evolving research sub-field**.

**The relevant research threads to know.**

### Thread A: Recursive self-improvement risk analyses {#2a-rsi-risk}

**The classic statement** is in Bostrom + Yudkowsky's early-2010s decision-theoretic work on **recursively self-improving AI (RSI)**. The modern version lives in posts on **alignmentforum.org** and **lesswrong.com** rather than arXiv. The **"Pace the Frontier Part 1"** post (Amodei, Sept 2026) is itself the canonical lab-side statement.

### Thread B: Empirical automated-research-assistant capability benchmarks {#2b-benchmarks}

The frontier-lab-side empirical case for pacing cites increasingly capable **ML-research-assistant** benchmarks. Example lines of evidence:
- **MLE-Bench** (OpenAI, late 2024-era) — tests whether an LLM can win Kaggle competitions autonomously.
- **PaperQA / ScienceAgent** benchmarks — tests autonomous scientific paper writing.
- **AI agents that write and critique ML training code** — various 2025-2026 papers.

**The empirical case:** as these benchmarks approach human-expert parity, the probability that a frontier model can meaningfully accelerate the next frontier model's development crosses a threshold where the lab-internal recursion becomes a risk pattern. Dec 18 is Anthropic asserting we're near that threshold.

### Thread C: Weight exfiltration + model autonomy {#2c-weight-exfil}

**The implicit second concern in the Dec 18 post** (and McCandlish's capability-firewall disclosure): if the next Opus could materially help design its successor, the **weight-exfiltration surface area** expands — any party that gains access to the Opus 5.6 weights gains research-acceleration capability, not just chat-capability. Anthropic's internal response: firewall the LLM-pretraining capability at the model level. This closes the research-acceleration leak even if weights leak.

**Why it matters — one lens.**

- **Insight.** **"Capability firewall" + "automated AI R&D risk" are the two phrases Q1 2027 safety researchers will bind together.** If you're applying to Anthropic Alignment / Preparedness / RSP / Policy roles in Q1, read: (1) the Dec 18 Amodei post, (2) **Pace the Frontier Part 1** (Sept 2026), (3) Anthropic's RSP V2 (whenever last updated — check anthropic.com/rsp). **These are the three documents** the hiring team will assume you've read. Not reading them is a rejection signal.

---

## 3. Carry-forward threads from prior editions {#3-carry-forward-research}

### From [`2026-11-14`](../2026-11-14/04-research-progress.md): Long-Lived Agent Memory benchmark + MRTPO
Still active threads. If relevant to your work, check for citations of the MRTPO paper in mid-January arXiv (expect 5-10 followup papers).

### From [`2026-12-01`](../2026-12-01/04-research-progress.md): RLiD decision-plane RL (2611.02455) + Multi-Turn RL critique (2611.06483) + RL-from-LLM-demos (2611.29732)
RLiD is the thesis-level interesting one — "RL in decision plane, not token plane." Watch for an open-source implementation in Q1.

### From [`2026-05-18`](../2026-05-18/04-research-progress.md): CHAL + MemReread + ARIS + Storage Is Not Memory
All four papers have received 50+ citations as of Dec. Still active threads in cs.LG + cs.CL.

---

## 4. One paper to read this holiday break if you can only read one {#4-one-paper}

**Recommended:** [arXiv:2505.19683v1 "Large Language Models for Planning: A Comprehensive and Systematic Survey"](https://arxiv.org/pdf/2505.19683v1).

**Why.** (1) It's a survey — reads faster than a methods paper. (2) It curates 300+ papers so you compound broad coverage in one sitting. (3) Planning is the **widest open research lane** for a 2027 CS-grad to make a visible contribution in without a PhD. (4) After reading, you can defensibly answer "where do you see agent research heading in 2027" in any frontier-lab interview.

**Deliverable from reading it:** one page of notes (Markdown, in your scratchpad or this repo) organized around the survey's main taxonomy, with **three paper IDs** you'd want to read next. Commit to this repo. That commit is itself a resume artifact.
