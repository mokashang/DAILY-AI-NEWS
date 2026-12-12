# 02 — New Emerging (2026-12-11)

Three threads: **Nano Banana 3** closes the last closed-image-model gap and ships SVG export via API, the first week of December shows **mid-cap AI funding alive but below the November pace**, and an **AI-employee-agent category** keeps building out as the "digital workforce" wedge gets priced.

---

## 1. Google ships Nano Banana 3 (Dec 8) — SVG export via API is the new differentiator {#1-nano-banana-3}

**What happened.** On **Dec 8, 2026**, Google announced **Nano Banana 3**, the next iteration of its image-generation model inside the Gemini app and API. [Google Blog — "Introducing Nano Banana 3 and a fresh new image experience in Gemini"](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/) `[primary]` · [VentureBeat — "Google's Nano Banana 3 is here and now lets you spot-edit AI images, upscale to 8K and export SVGs via API"](https://venturebeat.com/ai/googles-nano-banana-3-is-here-and-now-lets-you-spot-edit-ai-images-upscale-to-8k-and-export-svgs-via-api) `[secondary]` · [9to5Google — "Nano Banana 3 launch"](https://9to5google.com/2026/12/08/nano-banana-3-launch/) `[secondary]`

**The feature set.**

- **Spot editing** — select an object inside the generated image and re-prompt just that region (first time a closed consumer image model has shipped this at Figma-Frame level of precision).
- **Iterative creative control** — multi-turn refinement over the same canvas without re-generating from scratch.
- **Transparent backgrounds** — native, not post-processed.
- **8K upscale** — pipeline ships end-to-end at print resolution.
- **SVG export via API** — **vector output** as a first-class format alongside PNG / WebP. This is the differentiator.
- **18+ age gating** in some regions; tiered usage limits per Gemini subscription.

**The model-base question.** TestingCatalog initially expected Nano Banana 3 to be based on Gemini 4 (the "Neon" branch released Nov 18). A separate leak ("Lyra") reports the model card still shows **Gemini 3.6 Flash** as the base. Unresolved; the developer-API documentation would settle it, but hasn't been published in a form the open web indexes yet. [TestingCatalog — "Neon Banana for Antigravity"](https://www.testingcatalog.com/google-prepares-neon-banana-image-generation-for-antigravity.md) `[analysis]`

**Why SVG export matters — the technical lens.** Every prior frontier image model has been a raster-only pipeline. SVG output means **AI-generated designs become editable in Figma / Illustrator / Framer / Lottie** without raster-to-vector conversion loss. **This is the backend wedge the "AI design cofounder" tools (Galileo, Diagram, Uizard) have been waiting for.**

**Why it matters — three lenses.**

- **Job.** **"Multi-modal AI engineer" and "AI design tooling engineer" are now distinct and fast-growing lanes.** If you're interested in design-adjacent AI work, Nano Banana 3's SVG API gives you a weekend-project template: ship an "AI-to-Figma" pipeline that takes a prompt → SVG → direct Figma Plugin import. **One shipped artifact here is a portfolio bullet that reads credibly against Figma, Adobe, or Canva job applications in Q1.**
- **Startup.** **The vector-first AI design pipeline is a new seed-stage wedge.** For 18 months, every AI design startup has been fighting the raster-to-vector-conversion problem. Google just removed that friction. **The seed window opens for "AI-native design tools that start from vectors" — illustrations, icon systems, logos, slide decks, infographics.** The anchor comparable: Figma ($20B+); the wedge: AI-native asset generation at vector fidelity.
- **Insight.** **Image generation has quietly converged to "vector, iterative, high-res" as table stakes.** Every closed model in Q1 2027 will ship these three features. **The real frontier moves to physics-grounded 3D generation (Runway, Pika, Luma, Moonvalley) and "video with full world-model continuity"** — Nano Banana 3 is the end-state of the 2D-image era more than the start of a new one.

---

## 2. December funding roundup — seven mid-cap rounds visible in week one {#2-funding-roundup}

**What happened.** The first week of December shows **mid-cap AI funding sustained but below November's pace** — tracker aggregates range from **~$1.2B across 22 rounds** (AI Funding) to **~$1.33B across 49 rounds** (agenccy.ai) for the first days of the month. Multiple trackers converge on the same marquee deals:

| Startup | Round | Valuation | Lead(s) | Thesis | Date |
|---|---|---|---|---|---|
| **DatologyAI** | $100M Series B | ~$1B | **Bain Capital Ventures + NEA** (co-lead) | Training-data curation and quality | Dec 6–7 |
| **Viktor** | $100M Series B | ~$2B | — | AI **employee-agent** platform | Dec first week |
| **Mecka** | $126M Series C | $1.4B | **Lightspeed Ventures** | Robotics training data | Dec first week |
| **Reflexivity** | $52M Series C | — | **LSEG** (London Stock Exchange Group) | AI investment-research tools | Dec first week |
| **Aries Global** | $500M growth | — | — | Largest single December round reported so far | Dec 1 |
| **Oolka** | $45M Series B | — | — | Reported Dec 10 (top deal in that day's digest) | Dec 10 |
| **Cognition AI** | >$3B | $78B (reported) | — | **Devin** scaling (unconfirmed vs. the Sept $48B Series E; may be an aggregator misquote) | Dec first week |

**Sources (varies by round):** [AI Funding Me — "AI Funding Rounds December 2026: 22 Deals, $1.2B"](https://aifunding.me/roundups/december-2026) `[aggregator]` · [agenccy.ai — "AI Funding News, December 1, 2026: 49 AI funding rounds, $1.33B disclosed"](https://agenccy.ai/ai-funding/2026-12/01/) `[aggregator]` · [name.ai — "AI Startup Funding Report — December 10, 2026"](https://name.ai/insights/ai-funding-2026-12-10) `[aggregator]` · [The CODEW — "Startup Funding Watch: December 9, 2026"](https://www.thecodew.com/2026/12/startup-funding-watch-december-9.html) `[aggregator]`

**Caveats.** The $78B Cognition figure appears on one aggregator (Reuters-cited, aggregator-paraphrased) but conflicts with the **confirmed Series E of $2B at $48B announced Sept 8, 2026** ([SiliconANGLE](https://siliconangle.com/2026/05/27/vibe-coding-startup-cognition-doubles-valuation-new-1b-round/) `[secondary]`). **Treat the $78B as unverified until a primary source (Cognition blog, Reuters wire) prints it.** The other rounds are tracker-reported but not primary-sourced.

**The thesis read.** **DatologyAI's $100M at $1B is the signal of the week.** Training-data quality and curation has been the "boring plumbing" layer for two years — co-lead from Bain + NEA at $1B says it's now the "boring plumbing that pays enterprise-SaaS multiples." **Expect 3–5 more training-data-quality rounds in Q1 2027.**

**Why it matters — three lenses.**

- **Job.** **"Data curation engineer" is now a titled role at frontier labs and at Mercor / DatologyAI / Surge.** For a CS grad, this is a **less-competitive than frontier-lab-research entry** that teaches you how LLMs actually get trained. Apply to Mercor + DatologyAI + Surge in parallel; shortlist bar is "can you write a clean Python pipeline that applies 10 quality heuristics to a 100K-row dataset."
- **Startup.** **If your seed pitch is "AI training-data cleaning," the window is closing — DatologyAI + Scale + Surge will acquire you before you Series-A.** But the adjacent wedge of **"AI eval data for specific domains"** (medical, legal, financial, scientific) is open. Build a defensible rubric + 10K-sample dataset for one domain; license it or build the eval tool around it.
- **Insight.** **The December funding pace (~$1.2B/wk vs November's $17B/4wk = $4.25B/wk) is a ~4× slowdown.** Part is seasonal (December is traditionally quiet for closes), part is Anthropic-IPO aftermath (LPs rebalancing to public ANT exposure instead of writing more private checks), part is OpenAI-$20B-overhang. **This is the sharpest pace-reduction signal of 2026** — if January doesn't reaccelerate, Q1 2027 private-AI pricing re-rates down 15–20%.

---

## 3. Viktor $100M at $2B — "AI employee agents" becomes a priced category {#3-viktor-ai-employees}

**What happened.** **Viktor** raised **$100M Series B at a reported ~$2B valuation** for its **AI employee-agent platform**. [The CODEW — "Startup Funding Watch: December 9, 2026"](https://www.thecodew.com/2026/12/startup-funding-watch-december-9.html) `[aggregator]`. "AI employee agents" positions Viktor against **Lindy, Relevance AI, Decagon, Sierra** — all pitching the same frame: *replace headcount with agents that act with employee-grade persistence and skill*.

**The category state as of today:**

- **Sierra** ~$950M at $15B (CX agents, May 2026 covered in [`2026-05-19`](../2026-05-19/02-new-emerging.md)).
- **Decagon** series-E rumored ~$1B at $10B (not confirmed; aggregator-only).
- **Viktor** $100M at $2B today (horizontal employee-agents).
- **Lindy** $50M+ reported (SMB agent automation).
- **Mercor** $750M at $20B (eval + ops layer — different category but aligned stack).

**The thesis critique.** "AI employee agents" is a **single-category pitch but a multi-vertical market**. Sierra wins CX because CX agents can measure deflection in CSAT and handle time; Viktor wins horizontal if it can measure persistence and task-complexity graph coverage. **The vertical specialists will likely win 80% of the market**; horizontal plays become platforms (Zapier / Make.com for AI agents) or acquisition targets.

**Why it matters — three lenses.**

- **Job.** **"Agent evaluation engineer" and "digital-employee integration specialist" are the two highest-paying new-grad-ish adjacent lanes in Q1.** Viktor, Decagon, Lindy, Sierra all hire against the same profile: CS or systems grad + one shipped agent prototype + comfort with CRM / Slack / ticketing-system APIs. **Target: Viktor's hiring page and the Decagon careers page by Dec 15.**
- **Startup.** **Vertical AI-employee plays are seed-fundable as of today.** A seed pitch of "we are the Sierra for [legal | compliance | accounting | revops | procurement]" has a real anchor comparable and a real unit-economics model. **The wedge: own one vertical's unique workflow data + eval rubric + customer references.**
- **Insight.** **The "digital employee" framing is winning the enterprise-AI messaging war.** It's cleaner than "AI tool" (buyer thinks: add-on, ignore) or "AI agent" (buyer thinks: toy, risky). "Digital employee" fits the 1-FTE replacement ROI math every CFO is already running. **For your resume and interview prep, lean into this framing** — "I built a prototype digital employee for [function]" reads better than "I built an AI agent" in any Q1 2027 F500 interview.

---

## 4. Carry-forward: Chinese open-weight frontier {#4-chinese-open-weight}

Thread from [`2026-12-02` §2](../2026-12-02/02-new-emerging.md#2-open-weight-frontier): **Kimi K3 / Qwen 3.8** remain ~5 points behind closed frontier on Artificial Analysis Intelligence Index (60 / 58 vs 63). **No new release this week.** Next watchpoint: Qwen 4 (rumored Q1) and Kimi K4 (unconfirmed timeline).

**Dec 11 data point.** FrontierCS 2 (BAIR, Dec 2) does not include Chinese open-weights in its reported results — see [`04` §1](./04-research-progress.md#1-frontiercs-2). This is itself a signal; the open-weight gap on **long-horizon research-code-replacement tasks** is the tail of the capability distribution where the closed/open divergence is biggest.

---

## 5. Secondary: Mercor + Scale + Surge trio holds {#5-eval-layer}

No net-new category move; **Mercor's $20B valuation from Nov 10** remains the anchor. **DatologyAI's $1B Series B today repositions the stack** — Mercor owns human-evaluator operations, DatologyAI owns training-data curation, Surge / Scale own labeling. **Three distinct unicorn-category positions in one adjacent-layer stack** — rare, and a signal of mature market structure.

**Prediction.** By end of 2027: one of these three (Mercor most likely) files S-1; the other two get acquired or merge. **Watch for Mercor's $1B+ Series E in Q2** at a $30B+ valuation.
