# 02 — New & Emerging (2026-12-10)

Funding this week confirms three category splits that have been forming through Q4:

1. **Coding-agents is now its own platform tier.** Cognition's $78B mark crossed the line separating "application layer" from "platform layer." The comparable is no longer LangChain; the comparable is Databricks or Snowflake in their mid-growth years.
2. **Data-curation-for-training is a unicorn primitive.** DatologyAI at $1B says the "upstream of pre-training" layer finally has a fundable business model (previously thought to be a rounding error on compute spend).
3. **Vertical AI is category-specific, not horizontally venture-fundable.** Three $50M+ rounds this week went to three different vertical categories — robotics-data (Mecka), investment research (Reflexivity), defense-logistics (TerraFirma) — with no horizontal "AI for everything" winner.

---

## 1. Cognition raises $3B+ at $78B post-money — Devin's parent is now a platform-tier comparable {#1-cognition-78b}

**What happened.** On **December 3, 2026**, Cognition — the maker of the Devin autonomous coding agent — announced a **$3B+ funding round at a $78B post-money valuation**. Investors across sources: **Founders Fund, General Catalyst, Lightspeed Ventures, Khosla Ventures, Avenir**. [TheAIInsider — "Cognition raises more than $3B at $78B valuation"](https://theaiinsider.tech/2026/12/07/cognition-raises-more-than-3b-at-78b-valuation-to-build-teams-of-ai-coding-agents/) `[secondary]` · [TechLoy](https://www.techloy.com/brief/ai-coding-startup-cognition-raises-3b-at-78b-valuation-qqjxuv/) `[aggregator]` · [FourWeekMBA](https://fourweekmba.com/?p=340764) `[analysis]` · [GCN](https://gcn.com/cognition-raises-3-billion-valuation/23796/) `[secondary]`

**The valuation trajectory.**
| Date | Valuation | Multiple on previous |
|---|---|---|
| Mar 2025 | $4B | — |
| May 2026 | $26B | 6.5× in 14 months |
| Sep 2026 | $48B | 1.85× in 4 months |
| **Dec 3, 2026** | **$78B** | **1.63× in 3 months** |

The $78B figure is **post-money, Bloomberg-reported**. Pre-money is approximately $75B.

**Reported run-rate:** **$1.4B+ annualized**. Revenue is not audited and Cognition has not published official figures.

**Where Cognition sits in the frontier-adjacent comparable set.**
| Company | Latest valuation | Revenue multiple (implied) | Category |
|---|---|---|---|
| OpenAI | $1.25T | ~25× | Horizontal LLM |
| Anthropic | ~$1.2T public mark | ~60× | Horizontal LLM |
| **Cognition** | **$78B** | **~55×** | **Coding-agent vertical** |
| Databricks | ~$62B | ~17× | Data platform |
| Cursor | ~$10B (last reported) | ~40× (estimated) | Coding IDE |
| Replit | ~$3B | — | Coding IDE |

**Cognition at 55× revenue is being priced like a frontier lab, not a coding-tool vertical.** The $78B mark is the market saying "Devin is not an application; Devin is a platform."

**What Cognition will do with the $3B.** Sources are thin on specifics. Based on the Founders Fund → Khosla → Lightspeed syndicate pattern and the "teams of AI coding agents" framing in the AIInsider headline, plausible uses:
1. **Training compute.** Cognition has in-house training infra; the $3B likely funds a frontier-class training run in H1 2027.
2. **Enterprise go-to-market.** Devin-for-enterprise requires a Palantir-shaped FDE org; $3B funds 300–500 FDE hires in Q1–Q2 2027.
3. **Acquisition of adjacencies.** At $78B, Cognition can tuck-in $100–500M-scale coding-tool startups. Candidates: Zed, Aider, Cline (open-source coding agents), or Warp (AI-native terminal).

**Why it matters — three lenses.**

- **Job.** **Cognition FDE/ML/Infra postings should start landing on open-fde.ai within 2 weeks.** Pay band projection (based on Cognition's existing SF HQ and the $78B mark): **$180–240K base + $400–650K TC for new-grad FDE**, likely with aggressive equity-forward comp (small base + large equity grant). **This is the first pre-IPO FDE lane since Anthropic Mar 2026** that has the right risk/reward profile for a CS grad targeting a 2029–2030 liquidity window.
- **Startup.** **The "coding agent" category is now closed to new seed-stage entrants.** At $78B, Cognition has the capital to out-spend any seed company on training, GTM, and FDE org-building. **If your startup idea is "a better coding agent," either (a) pivot to a specific vertical slice Cognition won't bother with (SAP, legacy COBOL, embedded systems), or (b) acquire-hire path yourself into Cognition.** The horizontal coding-agent window closed Dec 3.
- **Insight.** **Coding is the first *application* to clear the $50B threshold where a vertical becomes a platform.** Every subsequent application layer — customer support, legal, sales enablement, healthcare — now has a visible ceiling. **The question for 2027: which application category crosses $50B next?** Candidates: **customer support (Sierra, Decagon, Cognigy)** has the clearest line of sight; **legal (Harvey, Casetext/Thomson Reuters)** is second; **sales enablement (Clay, Gong, Clari)** is third.

---

## 2. DatologyAI raises $100M Series B at ~$1B (data-curation primitive is now unicorn-tier) {#2-datology-100m}

**What happened.** **DatologyAI** announced a **$100M Series B at approximately $1B valuation** on **December 7, 2026**, co-led by **Bain Capital Ventures and NEA**. [Startup Funding Watch — Dec 9, 2026](https://www.thecodew.com/2026/12/startup-funding-watch-december-9.html) `[aggregator]` · [AI Funding Tracker](https://aifundingtracker.com/) `[aggregator]` · [Agenccy — AI Funding Dec 2026](https://agenccy.ai/ai-funding/2026-12/) `[aggregator]`

**What DatologyAI does.** Pre-training dataset curation. The product is a combination of **(a) deduplication, (b) quality filtering, (c) difficulty ranking, (d) domain-balancing** applied to web-scale training corpora. Customers are frontier labs and enterprise-scale LLM training operations.

**Why $1B now and not two years ago.** Two factors:
1. **The scaling-plateau thesis.** As pre-training compute scales become saturated at frontier labs (now in the $10B–$50B/year range per lab), the **marginal return per training FLOP** has become the binding constraint. Data quality is the lowest-hanging fruit.
2. **The post-RLHF-economy structure.** Labels are a service market (Scale, Surge, Mercor). **Pre-training data curation is a one-time-pipeline market** where the vendor sells a *tool* rather than *labor*. This is a more defensible business model — software margins, not services margins.

**Thesis context.** The Dec 2 Anthropic × AWS stack extension (on-prem Claude via AI Factories) means enterprises will soon be running fine-tunes on their own data inside Nitro v7-isolated environments. **That creates a new customer segment for pre-training data tooling: regulated-industry fine-tuners who need quality controls.** DatologyAI is early to that segment.

**Why it matters — three lenses.**

- **Job.** **"Pre-training data engineer" is now a specific titled role at seed-to-Series-B startups.** Skills: Python 3.12, DuckDB/Polars/Ray, deduplication-at-scale (MinHash, SimHash), content-classification pipelines, GPU-powered embedding indexing. **The resume signal** that opens the lane: one open-source project that processes a ≥1B-token corpus with a measurable quality lift. **Weekend build:** take FineWeb or CommonCorpus, apply a deduplication + quality-filter pass, publish the diff as a huggingface dataset.
- **Startup.** **The "curate your own fine-tuning data" vertical is now fundable.** Angle: a **domain-specific curated-corpus-as-a-service** (medical, legal, financial) sold to Fortune 1000 fine-tuners. DatologyAI is the horizontal; the verticals are seed-stage-open. Call this the "Scale AI for pre-training, but domain-specific."
- **Insight.** **Data-centric AI finally has a priced-market comparable.** For 3 years the thesis was "data quality matters more than model size"; now there's a $1B company that proves the market agrees. Expect **3–5 more data-curation startups to Series-A in Q1 2027** riding this proof point.

---

## 3. Vertical-AI roundup — Mecka $126M, Reflexivity $52M, TerraFirma $290M, Viktor $100M {#3-vertical-ai-rounds}

**What happened.** Four vertical-AI Series B/C rounds landed in the Dec 1–7 window:

**Mecka — $126M Series C at $1.4B (robotics-data).** Lead: **Lightspeed Ventures**. Positioning: training data for robotics foundation models. Comparable: Figure, Physical Intelligence. [Agenccy](https://agenccy.ai/ai-funding/2026-12/) `[aggregator]`

**Reflexivity — $52M Series C (AI investment research).** Lead: **LSEG (London Stock Exchange Group)**. Positioning: AI-first research terminal competing with Bloomberg + FactSet. Strategic LSEG round means **investment-platform distribution is already attached**. [Startup Funding Watch](https://www.thecodew.com/2026/12/startup-funding-watch-december-9.html) `[aggregator]`

**TerraFirma — $290M Series B (defense-logistics AI).** Lead: **Felicis Ventures**. Date: **December 1, 2026**. Positioning: logistics optimization for defense contractors. Comparable: Anduril's software stack. [AI Funding Me — Dec 2026](https://aifunding.me/roundups/december-2026) `[aggregator]`

**Viktor — $100M Series B at ~$2B (AI employee-agent platform).** Positioning: horizontal employee-agent/EA automation. Comparable: Harvey (legal), but horizontal. [Startup Funding Watch](https://www.thecodew.com/2026/12/startup-funding-watch-december-9.html) `[aggregator]`

**And the running total (per aggregator):** **$3.14B across 101 disclosed rounds in Dec 2026** through week 1. [Agenccy](https://agenccy.ai/ai-funding/2026-12/) · aggregator totals disagree — another tracker counts 22 rounds at ~$1.2B. Pattern: **first 7 days of December are already pacing ~$400M/day in disclosed AI funding**.

**Why it matters — three lenses.**

- **Job.** **Four new categories added to the Q1 2027 target list:** (a) **robotics-data** at Mecka, (b) **investment-research AI** at Reflexivity, (c) **defense-logistics AI** at TerraFirma, (d) **employee-agent horizontal** at Viktor. **TerraFirma specifically — Felicis-led + defense vertical = the fastest-growing intersection of 2027 by projection**. If you have a defense-adjacent clearance path (ROTC, prior DoD contracting), this is a high-leverage first-job.
- **Startup.** **The "which vertical comes next" question has at least four live comparables now.** Pattern matching: pick a vertical with (i) a measurable productivity gain from LLM agents (ii) an existing enterprise-software incumbent (iii) buyer willingness to pay for AI (healthcare's slow is still slow; finance is paying). Investment research cleared both bars; defense cleared both bars. Next bars likely to clear: **supply-chain procurement** (Coupa / SAP Ariba incumbents), **sales enablement** (Clari / Gong incumbents), **HR / recruiting ops** (Workday / Greenhouse incumbents).
- **Insight.** **"Horizontal AI startup" and "vertical AI startup" are no longer competing frames; they are sequenced.** Horizontal foundation models (Anthropic, OpenAI, Google) build the capability; vertical application layers (Harvey, Sierra, Cognition for coding) capture the margin. **The vertical-application layer is where the $1B–$80B value creation happens for seed-stage founders in 2027.** Horizontal is now closed.

---

## 4. Threads to follow

- **Cognition's first FDE postings.** Watch open-fde.ai + cognition.ai/careers through Dec 20.
- **DatologyAI's first product launch.** Watch for an open-source "curated-slice-of-FineWeb" demo in Q1 as a developer-outreach signal.
- **The 5th vertical-AI round (unknown yet).** Likely categories: insurance claims, legal e-discovery, HR screening.
- **Anthropic's own data-curation story.** Does Anthropic buy a DatologyAI-like company to control the pre-training pipeline? Unclear, but Mythos 5.2 shipping with the data-quality improvements it did suggests they've already built equivalent in-house.
