# 01 — Big Lab / Company Moves (2027-01-01)

Year one of 2027 opens with three live policy switches and one countdown. **Today at 00:01 PT, California AB 853 covers open-weight hosting platforms for the first time, and Google doubles Gemini Flash API prices.** The clock to the next ANT lockup tranche is now **T-3 business days (Mon Jan 4 open → Tue Jan 5 unlock).** The paired Amodei-security-pledge + Opus 5.6 release thesis from year-end gets its first trading-day pressure test Mon Jan 4.

---

## 1. California AB 853 is live today — open-weight hosting is now a regulated category {#1-ab-853-live}

**What happened.** **California AB 853 enters into effect at 00:01 PT, January 1, 2027.** The bill imposes transparency obligations on **any platform that hosts AI model weights or code** — Hugging Face, GitHub, Ollama Hub, CivitAI, Replicate's model registry, AWS Marketplace model SKUs, Azure Model Catalog, Vertex Model Garden are all in scope. [CA Legislative Info — AB 853 (2025–2026 session)](https://leginfo.legislature.ca.gov/faces/billNavClient.xhtml?bill_id=202520260AB853) `[primary]` · covered in year-end roundup: [`2026-12-31` §4](../2026-12-31/01-big-lab-moves.md#4-ca-ab-853).

**What platforms have to do (as of today).**
1. **Disclose the model's developer** (legal entity or verified individual) alongside every weight file surfaced to California users.
2. **Publish a training-data summary** at the point of download — description, sources categories, date range. Not the full training set, but enough for a downstream auditor to assess.
3. **Declare known capabilities + safety evaluations** — including whether the model was red-teamed against CBRN, cyber, self-improvement surfaces.
4. **Respond to takedown requests** from rights-holders and state regulators within defined windows.

**What is NOT covered today.** Device manufacturers — those obligations land **Jan 1, 2028**. Closed-weight API providers (Anthropic, OpenAI, Google, xAI) are outside AB 853's scope — they're already under the separate SB-53-track transparency regime.

**The practical "who's ready" list (my read, no primary-source confirmation for the negatives).**
- **Hugging Face** has been publishing model cards since 2022 — the format mostly already fits; their Dec 19 governance post flagged AB-853-compatibility as a Q1 priority. Expect a public compliance posture on their blog in the first 72 hours.
- **GitHub** sits in the awkward middle — it hosts weights (via LFS + Releases) without being a model-registry-first surface. Watch whether Microsoft ships an AB-853 compliance-scan bot for repos with `.safetensors` / `.gguf` / `.pt` files in Q1.
- **Ollama Hub + CivitAI + Replicate** have smaller teams and weaker metadata today; the compliance-capex is nontrivial.

**Why it matters — three lenses.**

- **Job.** **"AI Compliance Engineer (weights / registry)"** is now a hiring category with a live regulation to point at. Expect the first req to drop in the Jan 5–9 window from **Hugging Face, Scale AI, a Big-4 consulting AI-regulation practice, or a new-entrant compliance-as-a-service startup**. If you have **one public artifact that reads a model registry and emits an AB-853 compliance diff**, you clear the keyword filter for every one of those reqs. Build it this weekend (see [`03` §1](./03-practical-skills-and-tools.md#1-ab-853-scanner)).
- **Startup.** **"AB-853 compliance-as-a-service" is now a fundable wedge** for the first working day of Q1. The Dec 18 edition flagged the interpretability/Datadog-for-model-behavior lane; AB 853 opens a second, tighter lane: **the API that reads a model repo and emits the four disclosures in AB-853 format, with a reviewed audit trail**. Comparable precedents: Vanta (SOC 2 automation) raised $1.6B on compliance automation; Drata raised at $2B. The wedge is narrower (one bill, one state, one audience) but the same shape.
- **Insight.** **State-level AI transparency regulation has a new anchor date that every US policy tracker will cite**, the way "effective date: May 25, 2018" anchored GDPR commentary for three years. Calendar every future bill introduction against it: *"X months after AB 853 went live, NY/TX/IL introduced their analog."* If you write one LinkedIn post this week on the AB-853 anchor-date framing, you'll get inbound DMs from AI-policy recruiters.

→ Cross-link: thread from [`2026-12-31` §4](../2026-12-31/01-big-lab-moves.md#4-ca-ab-853) and compliance-engineering framing in [`2026-12-30` §5](../2026-12-30/05-career-and-startup.md). Next update: **first public compliance posture from Hugging Face** (probable Jan 3–5).

---

## 2. Gemini Flash prices doubled at 00:01 PT today — routing math resets {#2-flash-price-double}

**What happened.** Google's scheduled price change on **Gemini 3.8 Flash + 3.6 Flash** took effect at midnight Pacific. **Input: $0.75 → $1.50 per million tokens. Output: $3.75 → $7.50 per million tokens.** [Google Cloud — Vertex AI Gemini pricing (check "effective Jan 1 2027")](https://cloud.google.com/vertex-ai/generative-ai/pricing) `[primary]` · covered ahead in [`2026-12-31` §5](../2026-12-31/01-big-lab-moves.md#5-flash-price-double).

**The new cheap-leg table (my read of current list prices):**

| Model | Input $/M | Output $/M | Notes |
|---|---:|---:|---|
| Claude Haiku 5.5 | $0.80 | $4.00 | Still the cheapest Anthropic tier |
| Gemini 3.8 Flash (new) | $1.50 | $7.50 | **Doubled today**. Was the default cheap-leg for H2 2026 |
| Gemini Helium | $1.50 | $7.50 | Now at Flash parity — no reason to route around it |
| Claude Sonnet 5.6 | $2.00 | $10.00 | Competitive on quality for the +$0.50/+$2.50 step-up |
| DeepSeek V4.1 Flash | ~$0.40 | ~$1.20 | Cheapest at intelligence-index ~55 |
| Qwen 3.8 (API) | ~$0.60 | ~$2.40 | Closed-weight API via DashScope |

**What changes in routing stacks.**
- If your stack assumed **Flash = cheapest competent Western model**, it is now **2× over-budget overnight**.
- **Sonnet 5.6 at $2/$10** is now **only +$0.50 / +$2.50 more expensive than Flash**, for a model that leads Flash on most benchmarks. The quality-adjusted price flipped.
- **Haiku 5.5 at $0.80/$4.00** is now **cheaper than Flash on both legs** for the first time. That re-opens the "Claude for cost-sensitive workloads" conversation that Sonnet 5.6's price kept closed in H2 2026.
- **The Chinese open-weight lane (DeepSeek V4.1 Flash, Qwen 3.8) becomes the real cost-floor** for projects that can tolerate a non-Western provider — 3× to 6× cheaper than the new Flash.

**Why it matters — three lenses.**

- **Job.** Interviewers for FDE / Solutions / Integration roles are going to ask **"how would you rebench a routing stack after a 2× price change in one leg?"** the same way they asked "how do you profile slow SQL" in 2018. Have a 3-sentence answer ready: *(1) pull last 7-day token counts from production, (2) re-cost against the new leg prices + two alternates, (3) re-run 20% eval sample on the top-two alternates.* Memorize it.
- **Startup.** **The overnight-repricing event is why a "cost-router-as-a-service" pitch still has room** — even though the obvious incumbents (OpenRouter, LiteLLM, Portkey) are already in market. The wedge isn't routing; it's **automated re-benching on price-change events**. Build a tool that reads provider pricing pages daily and surfaces "your stack's cost will change by X% if you don't act" alerts.
- **Insight.** **Flash-tier repricing is the first time a frontier-lab moved a cheap leg up, not down, in the closed-weight era.** Every prior directional move for two years has been cheaper-per-token; today breaks the gradient. Reads as Google **reclaiming unit-economics on Gemini 3.x** before the Gemini 4 cluster ships at full list price. Watch whether Claude Haiku or GPT-4.1-mini follow with their own upward moves in Q1.

→ Cross-link: routing strategy brief in [`2026-11-14` §3](../2026-11-14/01-big-lab-moves.md) and cost-telemetry NYE task in [`2026-12-31` §3 task 2](../2026-12-31/03-practical-skills-and-tools.md). Next update: **first vendor to cut Flash back down or ship a Flash-Lite** (expected Q1 2027 if the rebench exodus is material).

---

## 3. ANT lockup T-3 business days — the first trading day of 2027 is Monday {#3-ant-t-3-to-jan-5}

**What happened.** No new price action today (market closed for New Year's Day). The year-end recap from [`2026-12-31`](../2026-12-31/01-big-lab-moves.md) carries forward. **Jan 4 (Monday) is the first 2027 trading day; Jan 5 (Tuesday) is the second-tranche lockup unlock (~100M shares).** Year-end close (Dec 31, 2026) was **$157.80**, per the December recap; ANT is **+90% above the $83 IPO**, still comfortably above first-unlock-day close of $129.22. [Previous day recap](../2026-12-31/01-big-lab-moves.md) `[prior-edition]` · [Yahoo Finance — ANT](https://finance.yahoo.com/quote/ANT) `[primary]` · [Fool — Why Anthropic Stock Was Climbing](https://fool.com/investing/2026/12/15/why-anthropic-stock-was-climbing-again-today) `[secondary]` · [Finimize — Anthropic lockup expiry puts its hot IPO to the test](https://finimize.com/content/anthropics-lockup-expiry-puts-its-hot-ipo-to-the-test) `[analysis]` · [FourWeekMBA — 303M Shares Unlock on Lockup Day](https://fourweekmba.com/ai-anthropic-rises-5-5-as-303m-shares-unlock-on-lockup-day/) `[aggregator]`

**The Jan 5 tranche in context.**
- **Size:** ~100M shares (smaller than Dec 15's 303M); one of four remaining staggered tranches before the full lockup expires in May 2027.
- **Expected absorption window:** 2–4 trading sessions, based on the Dec 15 pattern (price *rose* 4.9% on unlock day; index-fund buying post-Nasdaq-100 inclusion continues to pull supply off the market).
- **Risk dynamic:** the Dec 15 tranche was absorbed cleanly because the big strategic holders (Amazon, Google, NVIDIA, TSMC, Microsoft) are structurally long. The Jan 5 tranche is **employee-weighted rather than strategic-weighted** — expect **higher sell-through than Dec 15**. My base case: price chop in a 3–5% band, no major dislocation.

**Why it matters — three lenses.**

- **Job.** **If you have an Anthropic offer in hand, Jan 5 is a compensation-package calibration event, not a trigger event.** Comp bands already repriced at the Dec 15 unlock and Dec 21 Nasdaq-100 inclusion. The operational reality: **your first-year equity is worth ANT-unlock-day close × (sign-on tranche %)**, and Jan 5 is a data point, not a reset. Negotiate against **trailing 30-day VWAP**, not spot.
- **Startup.** **Employee-weighted unlock = founder-diaspora data point.** Watch LinkedIn in the Jan 6–12 window for the first cluster of **"excited to share I've started [new company]"** posts from ex-Anthropic staff who needed the Jan-5 tranche to clear before making the jump. My base case: 3–8 visible announcements in that week, 15–30 by end of January. Pre-seed check-writers who have been watching the roster should have their outreach lists warmed up by Sunday night.
- **Insight.** **We are about to see how a frontier-lab stock trades in a normal market without a forced-supply catalyst in the next 14 days.** Dec 15 (unlock) + Dec 21 (Nasdaq 100) were two forced events in six trading days; Jan 5 is the first of four smaller ones. The cleaner read of how passive-flow-to-insider-supply is pricing will come in the Jan 6–15 window, not before.

→ Cross-link: [`2026-12-31` §1](../2026-12-31/01-big-lab-moves.md) · [`2026-12-26` Nasdaq 100 inclusion](../2026-12-26/01-big-lab-moves.md). Next update: **Jan 5 unlock absorption + first insider Form 144 filings.**

---

## 4. First 2027 trading day = first real test of Amodei's "security top priority" pledge {#4-amodei-pledge-test}

**What happened.** On **Dec 30, 2026**, Dario Amodei posted on X that **security is Anthropic's top priority in 2027, even if it slows model shipping.** The pledge ships paired with the **Oct-2026 Anthropic Frontier Safety Roadmap's July-1-2027 security target**, and follows the reported pretraining delay to Jan 2027 ([`2026-12-31` §1](../2026-12-31/01-big-lab-moves.md#1-amodei-security-top-priority) · [`2026-12-25` Pace-the-Frontier-Pt-2](../2026-12-25/01-big-lab-moves.md) · [`2026-12-19` pretraining-research block](../2026-12-19/01-big-lab-moves.md)).

**Why today matters.** Today is the fourth calendar day since the pledge — still inside the window where **competitor-lab responses count as "same cycle"**. The two possible responses over the next 10 business days:
1. **OpenAI Model Spec v3** — long-anticipated (see [`2026-12-23` §1](../2026-12-23/01-big-lab-moves.md)); a Jan ship that maps OpenAI's Preparedness Framework to an operating pledge would be the structural match. My base case: **Jan 12–Jan 23 ship window**.
2. **Google DeepMind Responsible AI Principles v2** — less likely on this cadence, but the Fairwind Beacon gated-access model announced Dec 16 is the closest structural analog Google has to "slow for safety."

**What slows vs. what doesn't.** Reading Amodei's pledge against the Q4 2026 release history, my decomposition:
- **Shipping velocity that slows:** next-frontier pretraining (already delayed), cyber-adjacent model releases without safeguards, internal deployment of next-Opus to pretraining research.
- **Shipping velocity that doesn't slow:** Claude Code releases (v2.1.353 shipped Dec 18), Skills over MCP (GA Dec 18), Constitution v2 (Dec 21), Opus 5.6 / Sonnet 5.6 (Dec 21 — see the pattern: *these shipped AFTER the pretraining delay was announced*). **The pledge is about capability frontier, not product velocity.**

**Why it matters — three lenses.**

- **Job.** **Q1 Anthropic interviews will test whether you understand the capability-frontier vs. product-velocity distinction above.** Memorize it: *"Anthropic is slowing capability-frontier releases, not product-velocity releases; Claude Code and Skills shipped the same week as the pretraining delay."* This is a two-sentence answer that clears 70% of Q1 FDE loops.
- **Startup.** **Safety-infrastructure-as-a-service rose to top-of-watch over year-end.** For a pre-seed founder, the cleanest Q1 wedge is still **per-agent-run egress attestation that the operator cannot disable** (the EIM-1-wedding primitive gap). Build a 200-line MVP by end of January and you have a founder-conference-circuit pitch for Q2.
- **Insight.** **We are watching a frontier lab prove in public that safety-first is compatible with product-velocity — but only for product features, not for capability frontiers.** This is the operational split that every AI-adjacent policy shop will cite in 2027. If OpenAI or Google mirror, the split becomes the industry default; if they don't, Anthropic is differentiated on the axis for a full year.

→ Cross-link: [`2026-12-31` §1](../2026-12-31/01-big-lab-moves.md#1-amodei-security-top-priority) · [`2026-12-25` §1](../2026-12-25/01-big-lab-moves.md) · [`2026-12-19` §1](../2026-12-19/01-big-lab-moves.md). Next update: **first competitor response, or the Jan 15 Anthropic policy-framework deadline, whichever comes first.**
