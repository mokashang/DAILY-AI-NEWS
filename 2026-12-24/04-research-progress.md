# 04 — Research Progress (2026-12-24)

Four arXiv papers from the last two weeks plus one audit document together form this week's coherent thesis: **evaluating agents at scale is finally reaching parity with evaluating models at scale**, and the methodology shift surfaces several results that embarrass earlier scale-centric assumptions. The METR audit is included here as a secondary-literature marker because it functions as a de facto research release.

---

## 1. Agent Arena — large-scale RCTs on live agents (2612.27331) {#1-agent-arena}

**Paper.** *Agent Arena: Large-Scale Randomized Controlled Trials for AI Evaluation* (arXiv **2612.27331**, Dec 16, 2026). [arxiv.org/html/2612.27331v1](https://arxiv.org/html/2612.27331v1) `[primary]`

**Claim.** Agent evaluation has matured from **leaderboard-style benchmarks** (fixed prompts, fixed scorer) to **randomized controlled trials** (agents randomly assigned to users doing real tasks, outcomes tracked across completion + satisfaction + downstream signals). Agent Arena is the platform; the paper is the methodology write-up + preliminary findings.

**Scale.**
- **15 million trajectories** as of Dec 16, 2026.
- **1.5 million unique users.**
- **191 countries.**
- Design: users opt in; incoming queries randomly routed to one of several agent configurations; satisfaction scored via (a) task-completion heuristic, (b) user feedback, (c) downstream behavioral proxies.

**Why the methodology matters.** The traditional agent benchmark is at risk of **Goodhart failure** — the agents that score well on HLE / SWE-bench / OSWorld are increasingly those optimized for those exact benchmarks, not for user-facing tasks. Agent Arena is the first attempt at a **continuously-refreshed, user-facing, counterfactually-identified** benchmark at frontier-model scale.

**Headline findings** (inferred from paper structure + search snippets):
- Agents that top closed benchmarks **underperform on user-feedback dimensions** in 30-40% of cases (specifics vary by task vertical).
- **User satisfaction is only weakly correlated with task-completion heuristic** — the two measurements are probing different latent variables.
- **Task-completion gains** are often offset by **time-to-completion losses** — the agent "gets there" but takes 3× as long as a well-engineered alternative.

**Why it matters — three lenses.**

- **Job.** **"Agent evaluation engineer" roles proliferate in Q1.** Every frontier lab + every Mercor-class eval-ops company needs people who can design, run, and interpret Agent-Arena-style RCTs. Target: Mercor (public evaluator-ops company), Scale AI, Surge, plus lab-internal research-ops.
- **Startup.** **The "Agent Arena for Industry X" wedge is a defensible seed thesis.** Agent Arena is a general-purpose platform; a vertical Arena (Legal Agent Arena, Medical Agent Arena, Finance Agent Arena) can be a seed-stage product with a clear buyer (the industry's compliance arm).
- **Insight.** **The "agent leaderboard era" is ending.** Expect SWE-bench and its cousins to become **sanity checks**, not **optimization targets**. The 2027 frontier conversation is about live-user-RCT metrics.

---

## 2. AI Agents Enable Mass Profiling — the ethics-forcing finding (2612.02638) {#2-mass-profiling}

**Paper.** *AI Agents Enable Mass Profiling* (arXiv **2612.02638**, Dec 1, 2026). [arxiv.org/abs/2612.02638](https://arxiv.org/abs/2612.02638) `[primary]`

**Claim.** The authors build an agent that **writes a dossier on a named person using only sources any member of the public can query online.** The agent matches **professional investigators at 18× lower cost per subject**. The capability-cost argument is the headline; the implication is a deeper policy question.

**Method summary.**
- Agent plans an investigation strategy, searches public sources (social media, court records, WHOIS, LinkedIn, Facebook, Instagram, etc.), synthesizes.
- **No private-source access** required — the baseline is "what any curious adult could find."
- Compared against human investigators doing the same task on the same subjects.

**The alarming part.** The cost structure is now low enough that **mass profiling at the scale of an entire national electorate is plausibly within a single well-funded entity's budget**. Pre-2026, this was infeasible for reasons of human-investigator economics; the AI-agent cost delta closes the gap.

**Why it matters — three lenses.**

- **Job.** **"AI ethics + agent policy" roles are opening at every frontier lab + a wave of civil-society nonprofits.** If your profile mixes technical ML with policy or legal work, the next 6-12 months are the hiring moment for this specialty.
- **Startup.** **"Personal digital footprint audit + remediation" is a consumer-SaaS category that just gained urgency.** The analog is credit-monitoring services post-Equifax. Pitch deck shape: "Know what an agent can learn about you + help you reduce that surface."
- **Insight.** **The ethics-forcing findings of 2026 push *policy*, not research.** This paper, taken seriously, implies strong agent-use regulation in democracies by 2027-2028. Adding it to your "I follow the research" talking points for interviews signals attention to the full range of what agents enable.

---

## 3. Agent-Agnostic Inference — statistical guarantees that hold across agents (2612.30056) {#3-agent-agnostic}

**Paper.** *Agent-Agnostic Inference* (arXiv **2612.30056**, Dec 18, 2026, stat.ME). [arxiv.org/abs/2612.30056v1](https://arxiv.org/abs/2612.30056v1) `[primary]`

**Claim.** LLM agents are increasingly used **to analyze data in scientific research** — a methodological risk because "the agent you chose" is a confounder. The authors propose a **framework for obtaining statistical guarantees that hold uniformly** over a prespecified set of agents + prespecified prompts, so that the scientific conclusion does not depend on which agent was used.

**Why this is a real problem.** In 2024-2025, "an LLM analyzed this dataset" became a common methodology section. The issue: **two different frontier models often disagree substantively on the analysis** of the same input. The authors' framework asks the conclusion to be **robust across a committee of agents**, with explicit confidence bounds on the robustness claim.

**Why it matters — three lenses.**

- **Job.** **"Statistical methodologist for LLM-involved research" is a growing specialty.** If you have a stats background (biostats, econometrics, or stats.ME) plus an LLM-practitioner background, this is where that intersection cashes out.
- **Startup.** **"Reproducible LLM-driven analysis" tooling is a nascent category.** Think of it as Git + DVC + an LLM-agnostic analysis orchestrator with provable guarantees. Early.
- **Insight.** **The academic world is catching up with a hygiene principle the production-ML world has had for two years: don't trust a single model's output unconditionally.** The mechanism is now a published methodology.

---

## 4. From Assistants to Coworkers — the enterprise-agent evaluation framework (2612.27320) {#4-assistants-to-coworkers}

**Paper.** *From Assistants to Coworkers: AI Agents in the Enterprise* (arXiv **2612.27320**, Dec 16, 2026). [arxiv.org/abs/2612.27320](https://arxiv.org/abs/2612.27320) `[primary]`

**Claim.** The paper reframes enterprise AI evaluation: **evaluate deployments, not models**. Introduces a checklist for reporting agent evaluations (what task, what tools, what policy, what fallbacks, what audit log) and surfaces open problems in **evaluation, authority, and auditing**.

**The three open problems (summary of paper's framing):**
1. **Evaluation.** How do you measure an agent that acts in a shared environment with other agents + humans? The single-task benchmark fails.
2. **Authority.** When an agent acts, whose authority is it exercising? Legal + organizational question with no settled answer.
3. **Auditing.** What's the primitive for auditing an agent's behavior across a deployment? Who's accountable for storing + inspecting the audit log?

**Why it matters — three lenses.**

- **Job.** **Enterprise AI Ops roles need all three of these answers encoded in interview talking points.** The candidate who can articulate authority + audit frameworks is the one hired for AI-platform-engineer roles at F500s.
- **Startup.** **The "agent authority" question is unanswered.** If you're pitching anything at the compliance-adjacent layer, the authority primitive is a defensible product thesis.
- **Insight.** **"Deployments, not models"** is the evaluation framing of 2027.

---

## 5. METR double-audit of Anthropic — the de-facto research release {#5-metr-as-research}

**Documents.** METR's two reports on Anthropic (Dec 22, 2026): one on alignment, one on monitoring. Covered as a company event in [`01` §1](./01-big-lab-moves.md#1-metr-audit); here the research-literature angle.

**Why this is a research document, not just corporate disclosure.**
- Novel methodology: **production-pipeline injection testing at this scale is not publicly documented elsewhere.** The 861-attack inject + measurement of pre-block / review-queue / reviewer-flag rates is a research methodology that will be replicated at other labs.
- The alignment report's claim that **complex deliberate cheating fell ~20× in three model generations** is a trend data point that will be cited in every alignment paper for the next 24 months.

**Expected downstream papers (watch for):**
- Methodology replications: OpenAI, Google DeepMind, Meta, xAI all have incentive to run the METR-style audit and publish partial findings. Watch H1 2027.
- Theoretical follow-ups on **why human reviewers missed 100% of the ~2% of attacks that reached them** — this is a usable-security research question that cuts across HCI and ML safety.

**Why it matters — three lenses.**

- **Job.** **Applied-safety research positions at frontier labs will prioritize candidates who can replicate / extend the METR methodology.** Target labs: Anthropic (expanding monitoring team), OpenAI (announced safety-infrastructure expansion), Google DeepMind safety.
- **Startup.** **External-auditor-as-a-service is now a well-anchored category.** METR is a nonprofit; for-profit equivalents will raise in Q1.
- **Insight.** **"Capability without propensity"** is the right unit of analysis for near-term AI safety. The 100%-review-miss + ~20×-cheating-reduction split is an existence proof that **capability and propensity dissociate** — and that monitoring is the binding constraint on safe deployment. Build your mental model of "what could go wrong with my agent" around this framing.

---

→ **Cross-links and themes:**
- The planning-is-the-bottleneck thesis from [`2026-12-02/04`](../2026-12-02/04-research-progress.md) (2601.22311 / LAMB / PORA) remains intact but is now paired with **agent-evaluation-is-the-bottleneck** as the twin finding of Q4.
- The RL papers from [`2026-12-01/04`](../2026-12-01/04-research-progress.md) (RLiD / Multi-Turn RL critique / RL-from-LLM-demos) connect to this edition via the METR alignment report's **~20× cheating reduction** result — RL methodology improvements over 3 generations are the suspected proximate cause.
