# New & Emerging — 2026-12-30

New models, startups, tools, funding rounds, paradigm shifts.

---

## 1. Cognition $3B at $78B — the coding-agent category is a standalone unicorn-bucket <a id="1-cognition-78b"></a>

**What happened**
- **Cognition** (maker of **Devin**) announced on **Thursday, Dec 3, 2026**: **more than $3 billion raised** at **$78 billion valuation**.
- **Leads**: Avenir, Founders Fund, General Catalyst, Khosla Ventures, Lightspeed.
- **Valuation trajectory**: **$10B → $48B (Sept 2026) → $78B (Dec 2026)** — **roughly tripled in seven months**.
- **Revenue**: Company blog post (cited by Reuters) says revenue **run-rate grew from ~$900M to >$1.4B** since the prior round. **Not audited.**
- **Stated use of funds**: build **teams of AI coding agents** that can **take responsibility for an entire area of a company's software**.

**Why this matters as a category-defining print**
Three months ago, "coding agent" was a **product feature** (Claude Code, Codex, Cursor, Zed). Cognition at $78B makes it a **$78B standalone company category** — a comp that will be used to justify every Series A pitch in the "coding agent as a service" wedge through 2027. **This re-prices four adjacent categories**:

1. **Open-source coding agents** (Aider, OpenDevin, Continue): the comparable "closed is 100× more valuable than open" multiple just hardened.
2. **Vertical coding agents** ("Devin for healthcare EMR integrations," "Devin for Salesforce config"): these go from "weird niche" to "the obvious $100M ARR path."
3. **Dev-tool giants** (Cursor at ~$10B, Zed, GitHub Copilot inside Microsoft): either acquire or get squeezed. Expect Cursor to raise at $20–25B in Q1.
4. **AI-SWE-as-a-service** (teams-replacement pitches): now defensible to say "$78B comp."

**The bear case**
Revenue is unaudited. "$900M → $1.4B run-rate" claims come **from the company**, cited through Reuters, and no outside firm has verified them. Tracker databases are explicit: **Cognition has not published audited revenue figures**. **Plan for a 2027 reset** if the numbers don't survive diligence.

**Why it matters to you**

- **Job:** If you're interviewing at Cognition, **the pitch is "agent orchestration at team-scale"** — not "I can prompt a model." Prepare for questions about **how to coordinate 10+ long-running coding agents**, **how to detect regressions in multi-agent commits**, **how to keep a human-in-the-loop sane at scale**. See [`04` §1 RSIBench](./04-research-progress.md#1-rsibench) for the research framing.
- **Startup:** The **"vertical Devin-for-X" lane** is wide open through Q2 2027. **Highest-signal verticals: SAP / Oracle / NetSuite configuration (B2B enterprise glue is unglamorous but enormous), EMR integration, financial-services reconciliation, Salesforce admin work.** Pick one, build in 90 days.
- **Insight:** The "coding agent as a product" question was answered in 2026. The 2027 question is **"what is the agent team's interface to the human team?"** — i.e., **how does a 20-engineer SWE team actually manage a fleet of 50 Devins?** That's the primitive worth building.

**Sources**
- [Cognition — company blog + Reuters wire via secondary coverage](https://theaiinsider.tech/2026/12/07/cognition-raises-more-than-3b-at-78b-valuation-to-build-teams-of-ai-coding-agents/) `[secondary]`
- [GCN — Cognition raises over $3 billion, triples valuation to $78 billion](https://gcn.com/cognition-raises-3-billion-valuation/23796/) `[secondary]`
- [The Outpost — Cognition's valuation has tripled in seven months to $78 billion](https://theoutpost.ai/news-story/cognition-s-valuation-has-tripled-in-seven-months-to-78-billion-34565/) `[aggregator]`
- [Cognition Wikipedia (summary; dates uncertain)](https://en.wikipedia.org/wiki/Cognition_AI) `[aggregator]`

`#funding #cognition #devin #coding-agents #category`

---

## 2. December 2026 funding cluster — Baseten $3B, Databricks $4B, Discovery Loop $1.2B, Irregular $200M, Pickle $73M

**What happened**
Across the month of December 2026, **AI-adjacent funding totals clustered around $10B+ across 50+ rounds** (DryPowder-tracked aggregate, through Dec 18). Standouts:

- **Baseten — $3B** (inference-infra; the Modal/Together/Fireworks category consolidation)
- **Databricks — $4B** (counted as "AI-adjacent enterprise-software" rather than pure AI)
- **Discovery Loop — $1.2B** (undisclosed sector; search for primary filings)
- **Irregular — $200M Series B** (week of Dec 14 lead; AI-security positioning)
- **Pickle — $73M** (week of Dec 21–26 lead)
- **TerraFirma — $290M Series B** (Dec 1 cluster, largest named equity round that day)
- Earlier-December cluster: **49 funding rounds, $1.33B disclosed on Dec 1 alone** per `agenccy.ai` aggregate.

**Weekly volume**
- Dec 6–12: **63 announcements**
- Dec 14–17: **31 rounds** (Irregular $200M lead)
- Dec 21–26: **16 rounds** (Pickle $73M lead)
- Dec 1 (snapshot): **49 rounds, $1.33B**

**What the data says**
Year-end deployment continued. **No visible "December slowdown."** The ratio is still heavy toward **inference-infra (Baseten), security (Irregular), and enterprise data (Databricks)** — the three categories that historically compound into Q1 breakouts.

**Caveats (important)**
- Aggregators disagree on totals and methodology. **Treat round sizes as approximate.**
- Many "AI" classifications are generous (Databricks is only AI-adjacent).
- Cross-verify any specific round against **Crunchbase + Sacra + The Information** before putting it in a decision.

**Why it matters to you**

- **Job:** The three heaviest-funded categories (inference infra, AI security, enterprise data) **each have clear new-grad lanes**. Highest signal: **Baseten / Together / Modal / Fireworks** for inference-infra SRE roles; **Irregular / Gradient** for AI-security engineering; **Databricks / Snowflake Cortex** for ML-platform engineering.
- **Startup:** Year-end check-cutting means **Q1 2027 opens with ~$10B in fresh AI-capital looking for product-market fit signals**. **Ship something public in January.**
- **Insight:** "Pure-AI" vs "AI-adjacent" classification is going to matter a lot in 2027 — the pure plays ride a regulatory + public-market cycle, the adjacent ones ride enterprise-software gravity. **Classify your own pitch.**

**Sources**
- [Presspool — AI Startup Funding, December 21–26, 2026: 16 Rounds](https://presspool.ai/ai-startup-funding/week-of-2026-12-21) `[aggregator]`
- [Presspool — AI Startup Funding, December 6–12, 2026: 63 Announcements](https://presspool.ai/ai-startup-funding/week-of-2026-12-07) `[aggregator]`
- [Presspool — AI Startup Funding Through December 17: 31 Rounds](https://presspool.ai/ai-startup-funding/week-of-2026-12-14) `[aggregator]`
- [name.ai — AI Startup Funding Report, December 17, 2026](https://name.ai/insights/ai-funding-2026-12-17) `[aggregator]`
- [Agenccy — AI Funding News, December 1, 2026: 49 AI funding rounds, $1.33B disclosed](https://agenccy.ai/ai-funding/2026-12/01/) `[aggregator]`
- [DigiCreates — AI Startup Funding December 2026: Databricks, Ramp Lead the Big Rounds](https://digicreates.com/blog/startups/ai-startup-funding-december-2026-early-deals/) `[aggregator]`

`#funding #baseten #databricks #irregular #inference-infra`

---

## 3. GPT-6.3 Astra reshapes the "native multimodal" bar + Gemini 4 Carbon/Neon/Hydrogen ship cluster

**What happened**

**OpenAI GPT-6.3 Astra (Dec 11, 2026)** — see [`01` §4](./01-big-lab-moves.md#4-openai-wobbles) for the full breakdown. Key deltas for the "emerging capability" lens:
- **Native audio + video input** (no tool-based frame extraction, no Whisper-style transcription — the model consumes raw AV)
- **24-hour persistent-reasoning mode** (Responses API beta)
- **3× usage quota** at the same list price (margin-sacrifice move)

**Google DeepMind Gemini 4 Carbon / Neon / Hydrogen** — the Gemini 4 line shipped in rapid succession through Q4:
- **Gemini 4 Argon → Carbon** — Carbon reportedly tops **Artificial Analysis Intelligence Index v5 at 59 points**, with access restricted at launch to "selected cybersecurity experts" + US government pre-release review
- **Gemini 4 Neon** — launched globally Nov 18, ranked #3 on the Intelligence Index
- **Gemini 4 Hydrogen** — a fourth variant, specifics unclear

**Note on reporting quality**: multiple sources disagree on exact dates and intelligence-index numbers for the Gemini 4 line. **Verify on Google DeepMind's own model cards before using any of these numbers in an interview.**

**Anthropic Claude Opus 5.6 + Sonnet 5.6 (Dec 21, 2026)**
- Released Dec 21; **API pricing unchanged**.
- Minor-increment release, not a flagship step-up. **The December-2026 flagship from Anthropic is still Fable 5.2** (Nov 2026). **Watch for Fable 5.3 or Opus 6.0 at Code w/ Claude 2027.**

**Why it matters to you**

- **Job:** If your resume says "benchmarked Claude vs Gemini vs GPT," **make sure the model versions are current**. Fable 5.2 + GPT-6.3 Astra + Gemini 4 Neon is the Dec-2026 triplet. **Gemini 4 Carbon is the one to drop into your "I follow the frontier" line** — it's the newest flagship-tier release.
- **Startup:** **"Multi-model routing where the routing decision is inferred from task-shape"** is now a legitimate agent-SDK primitive. You can defensibly say: send non-urgent long-context planning to Gemini 4 Carbon, send code generation to Fable 5.2, send 24h persistent-execution tasks to GPT-6.3 Astra.
- **Insight:** "Native AV" + "24h persistent" + "frozen weights, mutable harness" (see [RSIBench](./04-research-progress.md#1-rsibench)) are the three non-parametric capability axes for 2027. **No one wins on parameter count anymore.**

**Sources**
- [OpenAI — Introducing GPT-6.3 Astra (Dec 11)](https://openai.com/index/introducing-gpt-6-3-astra/) `[primary]`
- [The Decoder — Gemini 4 Carbon just two weeks after Argon](https://the-decoder.com/google-deepmind-releases-gemini-4-carbon-just-two-weeks-after-argon-with-gains-across-the-board/) `[secondary]`
- [AI Magazine — Gemini 4 Neon: Google DeepMind's Frontier Coding Agent](https://aimagazine.com/news/gemini-4-neon-google-deepminds-frontier-coding-agent) `[secondary]`
- [AI Magazine — Google DeepMind: Are the Gemini 4 Models the Result of RSI?](https://aimagazine.com/news/google-deepmind-are-the-gemini-4-models-the-result-of-rsi) `[analysis]`

`#models #gemini-4 #gpt-6-3 #astra #claude-opus-5-6 #multimodal #routing`

---

## Cross-links

- **Cognition thread continues from**: this is a new thread for the WATCHLIST — add a "coding-agent category as a $100B bucket" row
- **Multi-model routing thread**: [`2026-09-10 §05 'Skill re-price: model-routing + eval-authoring up'`](../2026-09-10/05-career-and-startup.md)
- **Inference-infra thread**: [`2026-05-19 §02 Runware $50M`](../2026-05-19/02-new-emerging.md) → Baseten $3B six months later
