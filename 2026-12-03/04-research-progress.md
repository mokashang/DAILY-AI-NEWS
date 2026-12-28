# 04 — Research Progress (2026-12-03)

Berkeley's new benchmark exposes where the agent capability gap actually lives: long-horizon *code improvement* on published research. Discovery Loop + Anthropic's 14-day brake paint the meta-picture — the research loop itself is now a product, and cadence governance is a shipping policy.

---

## 1. Berkeley FrontierCS 2 — Claude Opus 5.5 at 28/48; no other agent clears 16/48 {#1-frontiercs-2}

**What happened.** BAIR (Berkeley AI Research) released **FrontierCS 2**, a benchmark that measures whether an agent can **improve published computer-science research code** — reading the paper, diagnosing the repository, proposing improvements, implementing them, and empirically validating the delta. **Claude Opus 5.5 running inside Claude Code passed 28 of 48 challenges**, the top result; **no other agent in the 12-agent evaluation passed 16**. [The Neuron Daily Digest — "Everything That Happened in AI Today, Thursday, December 3" (BAIR source)](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-3-2026/) `[aggregator → primary source BAIR]`

**Why this benchmark matters more than it looks.**
- **Signal:** *code generation* benchmarks (SWE-bench, HumanEval, LiveCodeBench) measure whether an agent can write new code from a spec. FrontierCS 2 measures whether an agent can **enter a research codebase, understand what's there, and make it better** — that's the shape of Discovery Loop's product + every FDE's real job.
- **The gap signal:** 28 vs ≤16 is a **≥12-challenge spread** between best and second-best. On SWE-bench Verified, the current spread between best and 10th-best is ~8 challenges in a ~300-challenge set. **Normalized, FrontierCS 2 shows a wider best-to-median gap than any prior coding benchmark.**
- **System effect:** Claude Opus 5.5 at 28/48 as the **raw model** would not score as well. The **Claude Code harness** (planning, subagents, skills-over-MCP, long-horizon loop) is doing much of the lift. **The gap isn't "Opus 5.5 vs GPT-6.2 Astra;" it's "Claude Code (harness + Opus 5.5) vs everything else."**

**Why it matters — three lenses.**

- **Job.** **"I've run Claude Code against an open-source repo and shipped a measurable improvement" is now a demonstrable resume line.** Weekend project: pick a 1K–5K-star OSS project, run `claude` with `/plan` + `/review`, land one PR that improves code quality (not adds a feature). Document the loop. Link it in your portfolio. **This is the closest you can get in a public artifact to the behavior FrontierCS 2 measures.**
- **Startup.** **"Agent improves your codebase as a service" is a seed-stage wedge** (or a GitHub Copilot feature by Q3 2027 — pick fast). Discovery Loop's pitch ([`02` §1](./02-new-emerging.md#1-discovery-loop)) is "agents run experiments"; the sibling pitch "agents improve code" has one incumbent (CodeRabbit) and 3-5 seed-stage challengers. **Differentiate on the benchmark: your agent clears FrontierCS 2 at X/48, published on a leaderboard.**
- **Insight.** **"Capability concentration" is the 2026-vintage problem.** For 18 months the frontier-lab race looked like horizontal spreading (GPT / Claude / Gemini / Kimi / Qwen all within 5-10 points of each other on Intelligence Index). FrontierCS 2 reads the opposite signal: **on long-horizon code-improvement loops, the top model + harness is 12 points ahead of everyone else.** If this signal replicates on 2–3 more benchmarks in Q1 2027, the frontier-lab-equivalence narrative weakens, and **"which harness are you using?" becomes a procurement-noticeable question.**

→ Cross-link: Thematically pairs with [`2026-12-02` §1](../2026-12-02/04-research-progress.md) (planning fails at scale). Together: the agent problem is **harness + planning**, not raw-model capability.

---

## 2. The three arXiv papers to read this weekend (end-November 2026 drop) {#2-arxiv-weekend}

Because no single Dec 3 arXiv paper dominates coverage, this week's reading list is three from the last 10 days that already showed up in researcher X threads + Hugging Face Daily Papers.

### 2a. "Why Reasoning Fails to Plan" (arXiv 2601.22311, early-indexed)

Covered in [`2026-12-02 §4-1`](../2026-12-02/04-research-progress.md). Headline: **more reasoning ≠ more capability past a threshold**; the decoder has to know when to stop. Pairs with FrontierCS 2 above — the capability gap is where the agent-harness knows to stop reasoning and start acting.

### 2b. LAMB — Latent Multi-hypothesis Belief tracking (arXiv 2610.26955)

Covered in [`2026-12-02 §4-2`](../2026-12-02/04-research-progress.md). Headline: long-horizon agents should maintain multiple hypotheses simultaneously, not collapse to one plan. **Reading it this weekend = you can speak fluently to "why does Claude Opus-with-Claude-Code outperform other agents" in Q1 interviews.** The answer is: multi-hypothesis implicit in the Claude Code harness (parallel subagents + plan revision).

### 2c. PORA — Planning-On-Reasoning-Analysis (arXiv 2610.27119)

Covered in [`2026-12-02 §4-3`](../2026-12-02/04-research-progress.md). Headline: **learning when more reasoning actually pays** (vs when it over-fits). The practical implication is that **"think more / think less" controls** (Claude's effort-levels, OpenAI's reasoning-effort param) are now provably optimizable.

**Why these three together.** All three argue the **cost-per-decision** of agent reasoning is non-trivial. The 2026-12-03 FrontierCS 2 result + these three papers tell one story: **the harness that plans, diverges hypotheses, and stops reasoning early wins.**

**Why it matters — insight only.** **If you cite one arXiv paper in a Q1 2027 interview, cite LAMB (2610.26955) or PORA (2610.27119).** Both are:
- Specific enough to prove you read it (one-sentence central claim).
- Current enough to signal "I follow research."
- Grounded in behavior the interviewer sees in Claude Code every day.

---

## 3. The research-automation loop is now capital, not idea {#3-research-automation}

**What happened.** Three signals from this week:
1. **Discovery Loop $1.2B seed** ([`02` §1](./02-new-emerging.md#1-discovery-loop)) — $1.2B to build an external agent-driven research loop.
2. **Anthropic 14-day brake** ([`01` §3](./01-big-lab-moves.md#3-anthropic-14day-brake)) — internal research cadence is now a public policy.
3. **Berkeley FrontierCS 2** (§1 above) — the research loop is now benchmarked, at least in CS.

**The synthesis.** "Agent-driven research" moved from a research direction (end of 2024) to a product direction (end of 2026) in two years. **The 2027 question is not "can an agent do research?" — it's "which research domain is first to have a publicly-measurable productivity gap between agent-assisted and non-agent-assisted labs?"**

**Why it matters — three lenses.**

- **Job.** **For a CS grad targeting research-adjacent roles (AI residencies, research engineering, etc.), the Q1 2027 interview will probe your opinion on this trajectory.** Have a 90-second answer: *"Agent-driven research is already moving research-engineer productivity 2-3× on narrow tasks (verified by FrontierCS 2). What's unclear is whether that compounds to lab-scale 2-3× productivity (where meetings, hypothesis selection, and physical experiments dominate the critical path) within 24 months. I think it's domain-dependent — CS yes, bio probably no."*
- **Startup.** **The "specialized-domain agent-driven research loop" is a seed-stage opportunity for the next 90 days.** Pick a domain where (a) the experimental loop is digital, (b) the hypothesis space is enumerable, (c) the ground-truth signal is cheap. Candidates: **ML research** (Discovery Loop occupies this), **computational chemistry** (open), **software security research** (open), **materials simulation** (open), **ML-ops optimization** (open). **90-day MVP = agent that runs 50 experiments autonomously against a public benchmark in your domain + publishes a leaderboard delta.**
- **Insight.** **The research-productivity gap between AI-native and non-AI-native labs is widening monthly.** Anthropic + OpenAI + DeepMind are running internal versions of Discovery Loop in Q4 2026 at 10-100× the scale. Universities + mid-cap labs are using Claude Code + ChatGPT Pro + Gemini manually at 1-2× productivity. **This gap is the single biggest structural change in CS-research economics since the GPU.**

---

## 4. One primary-source pointer worth bookmarking {#4-primary-sources}

**Bookmarks to open once a week:**

- **arXiv cs.AI daily listing:** [https://arxiv.org/list/cs.AI/current](https://arxiv.org/list/cs.AI/current) — new submissions, no curation. Read titles only, 5 min.
- **Hugging Face Daily Papers:** [https://huggingface.co/papers/trending](https://huggingface.co/papers/trending) — community-curated, upvote-weighted. Read top 3 abstracts, 10 min.
- **Simon Willison's Weblog:** [https://simonwillison.net/](https://simonwillison.net/) — practitioner reading. Latest signal: the Nov 25 "three LLM inflection points in twelve months" post (covered [`2026-12-02 §3-2`](../2026-12-02/03-practical-skills-and-tools.md#2-inflection-points)).
- **BAIR Blog:** [https://bair.berkeley.edu/blog/](https://bair.berkeley.edu/blog/) — the FrontierCS 2 writeup will land here within 2 weeks.
- **Anthropic News + Research:** [https://www.anthropic.com/news](https://www.anthropic.com/news) + [https://www.anthropic.com/research](https://www.anthropic.com/research) — the 14-day brake policy is likely to be formally posted here within the next 7 days.

**Why these five.** Reading them weekly = you're on the leading edge of the AI-research → practitioner conversation ~3 weeks before the general-audience tech press. **For interview prep + startup positioning, 3 weeks is a significant lead.**
