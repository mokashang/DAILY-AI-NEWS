# 02 — New and Emerging (2026-12-04)

Sierra's $1.75B Series F confirms the enterprise-AI-agent category now has a $30B anchor. Ergo's open-weight release reshuffles the "when do you need the frontier?" question for every startup pitch. The open-weights frontier is now a US-AWS story, not only a Chinese-lab story, for the first time since Llama 2.

---

## 1. Sierra $1.75B Series F at $30B valuation {#1-sierra-series-f}

**What happened.** On **Nov 23, 2026**, Sierra announced a **$1.75B Series F** at a **$30B post-money valuation** — ~2× its May 2026 valuation of $15-15.8B after the $950M Series E. [SiliconAngle — "AI agent provider Sierra closes $1.75B investment amid rapid revenue growth"](https://siliconangle.com/2026/11/23/ai-agent-provider-sierra-closes-1-75b-investment-amid-rapid-revenue-growth/) `[secondary]` · [CMSWire — "Sierra Hits $30B Valuation on $1.75B Series F"](https://www.cmswire.com/contact-center/sierra-hits-30b-valuation-on-175b-series-f/) `[secondary]` · [Ventureburn — "Sierra Raises $1.75B Series F at $30B Valuation to Expand Enterprise AI Agents"](https://ventureburn.com/sierra-raises-1-75b-series-f-30b-valuation/) `[secondary]` · [LetsDataScience — "Sierra raises $1.75B Series F at $30B valuation"](https://letsdatascience.com/news/sierra-raises-175b-series-f-at-30b-valuation-83b0a54c) `[aggregator]`

**The disclosed numbers.**
- **Round size:** $1.75B (confirmed; some aggregators report $1.8B as rounded).
- **Valuation:** $30B post-money.
- **Investors:** **Greenoaks + Lightspeed Venture Partners co-lead;** follow-on from Benchmark, Sequoia, GV, Tiger Global.
- **Revenue:** **$400M+ ARR** reported as the round basis (up from <$100M at May 2026 raise). ~4-5× growth in 6 months.
- **Previous round:** May 2026, $950M at $15-15.8B (co-led GV + Tiger Global).

**Sierra's commercial architecture.**
- **Customer experience (CX) first wedge:** AI agents for customer-facing conversational interfaces — the enterprise-grade voice/chat agent category.
- **Vertical-specific "digital front doors":** Sierra now positions its agents as the "digital front door" for healthcare, finance, retail, and travel — the first customer-visible interaction layer that replaces the IVR/chatbot layer.
- **Enterprise anchors:** Shopify, SoFi, WeightWatchers, ADT, Chubb, OluKai, Mint Mobile, Stitch Fix — Bret Taylor's CEO-network leverage fully visible in the customer list.

**Why it matters — three lenses.**

- **Job.** **Sierra's hiring is now in surge mode** — $1.75B capital infusion + $400M ARR means Sierra will aggressively hire (a) Solutions / Forward Deployed Engineers for enterprise anchors, (b) AI agent product engineers, (c) go-to-market / Customer Eng for vertical expansion. **Sierra FDE comp disclosed previously at $150-250K + equity (see [2026-11-14/05](../2026-11-14/05-career-and-startup.md))**; post-$30B valuation equity is now meaningful. **One Sierra FDE application this weekend is worth 3 cold applications to earlier-stage startups.**
- **Startup.** **The enterprise-AI-agent category is now a clear category with an anchor.** For the next 6-12 months, every seed-stage agent startup will be positioned against Sierra (horizontal CX anchor) and Decagon (vertical CX). **This is category-defining capital** — the Palantir-at-$20B moment for the agent category. **Implication for founder pitches:** stop saying "we build AI agents for enterprises"; say "we build [X] that Sierra doesn't cover." Thin wedges only, from here.
- **Insight.** **$30B at $400M ARR is a 75× revenue multiple** — this is a Palantir-at-DPO, SpaceX-pre-crewed-Dragon level growth-stock multiple. Sierra is being priced on **next-24-months revenue growth to $1.5-2B ARR**. **If growth slips below ~3× in 2027, Sierra becomes a down-round story.** Watch (a) Shopify / SoFi enterprise case-study announcements, (b) new vertical launches, (c) any revenue-growth disclosure in Q1 2027.

---

## 2. AI agent funding wave: Nov 23-27 week in review {#2-funding-wave}

**What happened.** AI Funding tracker recorded **33 rounds** for the **week of Nov 23-27, 2026** — **21 USD-denominated rounds totaling $2.2B**. [AI Funding — "This Week in AI Funding: Nov 23-27, 2026"](https://aifunding.me/insights/weekly-roundup-nov-23-27-2026) `[aggregator]`

**Notable rounds (beyond Sierra).**
- **Corma $125M Series A** (week of Nov 16-20; AI compliance / governance).
- **Isomorphic Labs $5B Series C** (Nov 17; largest AI-drug-discovery round ever, confirmed via [2026-12-01` §4](../2026-12-01/01-big-lab-moves.md) cross-reference).
- **Other rounds:** 30+ smaller agent / platform companies.

**Week of Nov 16-20 context:** 47 rounds, 31 USD-denominated totaling **$7.2B** — the largest weekly AI funding total since mid-October 2026.

**Why it matters — three lenses.**

- **Job.** **The seed / Series A / Series B hiring wave of Q1 2027 is being funded right now.** Each $5-100M round translates to 3-15 hires over the following 2 quarters. **If you want to join a $20-100M-ARR AI-agent startup by Q1 2027, your pipeline needs 20-30 companies on your watch-list; this week added 7-10 qualifying companies to that pool.**
- **Startup.** **The AI-compliance / governance lane is heating up** (Corma $125M, plus dozens of smaller rounds) — this is the "Vanta for AI agents" category and remains a credible seed-stage wedge. **Alternative framing:** AI audit trail / observability (OpenReplay-for-agents), AI-agent policy enforcement (Kiro Crew's policy layer is now a competitor though), AI-agent cost attribution (crowded with Bedrock Gateway and Vantage-for-LLMs).
- **Insight.** **AI funding concentration continued through Nov 2026** — AI took record 82.7% of US VC deal value through Q3 2026 (CB Insights); Q4 running higher. **The non-AI startup category is in capital famine** — if you're considering an AI-adjacent pitch (dev-tools, observability, security, CX), reframe the AI angle to lead; if you're considering a pure-non-AI pitch, prepare for 2024-style capital drought.

---

## 3. Open-weights frontier: Ergo joins K3, Qwen 3.8, GLM 5.3, Muse Spark Open {#3-open-weights-landscape}

**What happened.** Ergo's launch (see [`01` §1](./01-big-lab-moves.md#1-amazon-ergo)) formally adds a US-hyperscaler-backed model to the open-weights frontier. Current standings on the Artificial Analysis Intelligence Index + OpenRouter traffic:

| Model | Lab | Params (total/active) | License | Est. Intelligence Index |
|---|---|---|---|---|
| **Kimi K3** | Moonshot AI | ~1T / ~55B | MIT (permissive) | 60 |
| **Qwen 3.8** | Alibaba | ~900B / ~50B | Apache 2.0 | 58 |
| **GLM 5.3** | Z.ai (THUDM) | ~750B / ~45B | MIT | 57 |
| **Amazon Ergo** | AWS | 1.1T / ~55B | Amazon Ergo Open-Weights License | **TBD (vendor-reports #1 US)** |
| **Meta Muse Spark Open** | Meta | 816B / 42B | Llama 5 Community License | 55 |
| **Llama 5** | Meta | ~800B / ~50B | Llama 5 Community License | 53 |
| Best closed (reference) | Anthropic / OpenAI | — | — | 63 |

**Why it matters — three lenses.**

- **Job.** **The "open-weights model deployment engineer" is now a titled role** — enterprises adopting Ergo / K3 / Qwen / GLM need engineers who can (a) stand up the model on Trainium/H200/GB300, (b) wire to a cost-aware router (Bedrock Gateway, LiteLLM, OpenRouter), (c) fine-tune on proprietary data behind compliance boundaries (Nitro v7, Azure Confidential Compute, GCP Confidential VMs). **Resume differentiator:** "Deployed [Ergo / Kimi K3 / Qwen 3.8] in production at [X scale] with [Y cost impact]."
- **Startup.** **The seed-stage "AI product with open-weights core" pitch is now defensible across three dimensions:** (a) cost (50-85% vs closed frontier), (b) data-residency (self-hosted or AWS AI Factories), (c) portability (switch from Ergo to K3 to Qwen in a quarter if pricing shifts). **Three product categories where this is a strong wedge:** regulated vertical SaaS (healthcare, legal, financial), high-volume consumer AI (where $1-3/1M makes the unit economics work), embedded-in-hardware (edge / robotics).
- **Insight.** **The open-weights gap to closed frontier is now ~3-5 points on Intelligence Index** — down from ~10-15 points at the start of 2026. **Projection for mid-2027:** gap narrows to 0-2 points on most benchmarks; closed frontier retains lead on long-horizon agentic tasks (multi-day work, Claude Code on Bedrock-scale codebases) and on frontier reasoning (novel mathematical proofs, multi-domain research synthesis).

---

## 4. The AI-agent category map (Q4 2026 update) {#4-category-map}

Rebuild of the agent landscape as it stands post-Sierra Series F:

### Horizontal CX agents
- **Sierra ($30B, $400M+ ARR, Series F)** — anchor
- **Decagon** — close #2
- **Cognigy** — Europe, enterprise-contact-center focus
- **Ada** — SMB / self-serve, longer tenure

### Vertical sales / RevOps agents
- **Rox ($1.3B, $100M Series B)** — AI sales agents
- **Nooks ($500M non-dilutive, General Catalyst Customer Value Fund)** — outbound sales
- **Clay** — enrichment + GTM agents

### Developer-facing coding agents
- **Cursor ($10B-ish, acquired by MS / standalone?)** — IDE
- **Cognition (Devin)** — $25B+ at last mark; autonomous SWE
- **Factory** — coding automation
- **Kiro / Shared Kiro Crew (AWS native)** — team-scoped
- **Claude Code / Codex / Gemini Code Assist** — frontier-lab SKUs

### Enterprise horizontal "agentic OS"
- **Glean ($5B+)** — enterprise search + agents
- **Writer** — gen-AI platform
- **Distyl** — FDE-like deployment services + platform

### Vertical AI-first (not horizontal agent platforms)
- **Harvey (legal), Hippocratic (healthcare), Robin AI (contracts), Chapter (Medicare), Luminai (claims)**

### Agent-eval / evaluation / data labelers
- **Mercor ($20B, $750M Series D)** — evaluation infrastructure
- **Scale AI** — training data + eval
- **Surge** — data labeling + eval

### Agent infrastructure / tooling
- **LangChain ($3B, $300M Series C)** — agent framework
- **Mastra, LlamaIndex, Agno, Haystack, AutoGen** — framework competitors
- **Fragment ($12M Series A)** — agent ledger / audit

**Why it matters — three lenses.**

- **Job.** **Target the top-2 anchors per category, not the top 20** — Sierra + Decagon for CX agents; Harvey + Hippocratic for vertical AI; Mercor + Scale for eval infrastructure. These are the companies where $150-300K comp + meaningful equity + 10-20× growth is still available. **Secondary tier** (Nooks, Rox, Writer, Glean) still viable but lower equity leverage.
- **Startup.** **The seed-stage opportunity map:** avoid horizontal CX agents (Sierra / Decagon won), avoid horizontal agent frameworks (LangChain won), avoid enterprise search (Glean won). **Winnable wedges:** regulated-vertical AI (health subsegments, legal subsegments, finance subsegments where incumbents are weak), latency-native products (new Ergo Turbo lane), AI-agent governance / compliance (crowded but Q1 window still open).
- **Insight.** **The agent-platform category is consolidating into oligopoly faster than SaaS did.** Sierra / Decagon / Cognigy for CX is ~90% of the category; Cursor / Cognition / Codex / Claude Code for coding is ~95%. **The 2024-2025 "a thousand agent startups" phase is ending** — by mid-2027, the surviving ~50 agent startups will occupy a Postgres-plus-Snowflake-plus-SAP stack-equivalent topology. **If you're not shipping in a defensible wedge by H1 2027, you're building for acquihire, not for standalone exit.**

---

## 5. One more watch: Claude Mythos 5.2 one-year anniversary + what ships next {#5-mythos-anniversary}

**What happened.** Per Simon Willison's series page, **Nov 24, 2026 marked one year since the release of Claude Opus 4.5** (predecessor to the current Fable 5.2 / Mythos 5.2 lineage). Mythos 5.2 remains partner-restricted (vetted cybersecurity + biodefense + critical-infra partners). [Simon Willison's Weblog — Anthropic tag feed](https://simonwillison.net/tags/anthropic.atom) `[primary]`

**The observable release cadence over the past 12 months.**
- **Nov 2025:** Claude Opus 4.5
- **Jan 2026:** Claude Opus 5 (default in Claude Code late July)
- **Apr 2026:** Claude Opus 4.7 (Max / Team Premium default)
- **May 2026:** Claude Fable 5.0 + Mythos 5.0
- **Sep 2026:** Claude Fable 5.1 + Mythos 5.1 + Haiku 5.5
- **Nov 2026:** Claude Fable 5.2 + Mythos 5.2

**Projected H1 2027 window (based on cadence + S-1 R&D disclosures).**
- **Feb-Mar 2027:** Claude Haiku 5.6 or Sonnet 5.6 (minor model refresh).
- **May-Jul 2027:** Claude Opus 6 / Fable 6 (major frontier push, coincident with Google I/O 2027 counter-programming).

**Why it matters — three lenses.**

- **Job.** **Resume currency check** — if your resume says "worked with Claude Opus 4.x" without mentioning 5.x or the Fable/Mythos line, it reads outdated for a Q1 2027 loop. **Update to**: "Claude Fable 5.2 / Mythos 5.2 (2026 line)" and note any Claude Code + Managed Agents work explicitly.
- **Startup.** **Model-cadence budgeting** — expect one major Anthropic frontier release every ~6 months. If your product relies on current-frontier quality, assume quality will meaningfully improve in May-Jul 2027. Don't over-engineer prompt scaffolding today that the next-gen model will handle natively.
- **Insight.** **Model-to-product gap is closing** — a year ago, Opus 4.5 was 3-6 months ahead of the capability frontier available in production agent products. Today, Claude Code + Managed Agents expose the frontier-model capability within weeks of model release. **This is what makes Claude Code + Bedrock + Managed Agents the dominant distribution channel** and why "I can build with the latest model within the quarter it ships" is now the baseline, not a differentiator.
