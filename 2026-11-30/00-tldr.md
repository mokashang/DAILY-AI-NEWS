# TL;DR — 2026-11-30 (Monday)

End-of-month synthesis across the Nov 15–30 window. The daily editions (Nov 15 through Nov 29) tracked each move in real time; this edition is the fortnight consolidation — the pattern view, the thread deltas, and the Monday **last-business-day-before-Dec-1-cliff** action list. **Three things re-priced across the fortnight: Anthropic traded publicly on Nov 19 as ticker ANT (priced $83, closed day one $97.17, $1.76T first-close valuation, $81.3B raise — the largest IPO on record; closed last trading week at $91.88 Fri Nov 27), OpenAI retook the Intelligence Index on Nov 17 with GPT-6.2 Astra + Sol at Fable-5.2-matching pricing ($8/$40 per M), and the US Commerce Department closed the Singapore/Malaysia GPU-remote-service loophole on Nov 19, turning Chinese open-weight → US-GPU deployments into a compliance problem.** Underneath: **LangChain closed $300M Series C at $3B** (CapitalG-led — Alphabet hedging outside Gemini); **Cognition in talks at $75B** (up from $48B only 10 weeks ago on $900M run-rate ARR); **Amazon bought Decart (~$7.5B)** in the largest acq-hire of 2026; **Moonshot Kimi K3.1 Pro open weights** (2.8T MoE / 104B active / 1M ctx, cyber capability stripped) landed on HuggingFace as the Chinese open frontier. Anthropic kept shipping through the IPO window: **Claude Ship + Install-as-App + Skills-over-MCP** public betas (Nov 23–24). Research-side, **Nov saw a four-paper SWE-bench successor cluster** (SWE-Recreation, SWE-CoWork, CrossSWE, ExpertCrowd-SWE — top frontier agents still ≤25% on real multi-file work), and **Anthropic Project EVE** (Nov 6, missed by the Nov 14 edition) showed teammate Claude agents almost never catch an instructed saboteur from public messages alone. Career re-price: **Microsoft 60K buyout deadline is Dec 9, not Dec 1** (one-week correction from the Nov 14 edition) + **SAP announced 10K AI-restructuring cuts Nov 26** → ~3–5K ex-FAANG/ERP engineers hit the market Jan 1; **Anthropic Residency 2027 closed Nov 22** (next cycle Q1 2027); Ramp AI Index puts **Anthropic token-spend share at 49.3%**, validating the Anthropic-first portfolio bet.

---

1. **Anthropic prices at $83, trades as ANT (Nov 18–19).** Largest IPO on record: **~980M shares, $81.3B raise**, day-one open $111.50, close **$97.17 (+17%)**, **first-close valuation $1.76T**. By Nov 25 round-tripped to $82.79, back to **~$91.88 on Nov 29**. **~90× revenue multiple** on $19.7B TTM. **Lockup expiry ≈ May 2027** — mark Q2 2027 for the ex-Anthropic researcher seed wave + attrition backfill reqs. → [`01` §1](./01-big-lab-moves.md#1-anthropic-ant-ipo) `#anthropic #ipo #comp`

2. **OpenAI GPT-6.2 Astra + Sol (Nov 17) — 20% cheaper frontier.** Astra **$8 input / $40 output per M** (same as Fable 5.2); Sol **$2/$10** per M. Context cliff: **>272K tokens doubles input price, 1.5× output**. AA Intelligence Index: Astra **62** (+5), Sol **57** (+2), reportedly above Gemini 4 Carbon (60) and Claude Opus 5.5 (59). **Three labs at $8/$40 within 3 Intelligence-Index points = fluency is no longer a moat.** → [`01` §2](./01-big-lab-moves.md#2-gpt-6-2-astra-sol) `#openai #pricing #routing`

3. **NVIDIA Q3 FY27 (Nov 17): $115.8B revenue (+103% YoY); Vera Rubin NVL72 shipping to CoreWeave, Google, Azure, Oracle, Nebius.** DC $107.6B, GM 74.8%, EPS $2.70, Q4 guide $130B ± 3%. **No China DC revenue assumed in guidance** (the Nov 19 chip rule next). Rubin reportedly generated ~$20B in first production quarter (secondary, treat with caution). → [`01` §3](./01-big-lab-moves.md#3-nvidia-q3-fy27) `#nvidia #chips #rubin`

4. **US tightens AI chip export controls (Nov 16 → effective Nov 19); Biden AI Diffusion Rule rescinded.** New BIS interim-final rule requires licenses for exports to Indonesia / Malaysia / Singapore / Thailand / Brazil DCs whenever compute may reach restricted-country customers. **NVIDIA halted H200 shipments to China.** House Foreign Affairs disclosed: NVIDIA + AMD applied to sell **3.4M AI chips to China, 879K+ approved** historically. Z.AI behind schedule; Chinese provinces offering **40% subsidies** for homegrown compute. → [`01` §4](./01-big-lab-moves.md#4-us-chip-export-controls) `#policy #china #export-controls`

5. **Cognition in talks at $75B (Nov 20) — 56% mark-up in 10 weeks on $900M ARR.** Devin run-rate **$492M (May) → ~$900M (Sept)**. Trajectory: $26B (May) → $48B (Sept) → $75B (Nov) talks. **~83× ARR multiple** (vs Rox's ~160×). SpaceX reportedly approached about a takeover; the round is partly defensive. → [`02` §1](./02-new-emerging.md#1-cognition-75b) `#funding #coding-agents`

6. **LangChain $300M Series C at $3B (Nov 13, announced through Nov 20).** CapitalG leads; IVP + Sapphire + GIC + DFJ Growth participate. Cumulative **$460M**. Earmarked for **LangSmith governance** build-out. **CapitalG leading = Google hedging agent-infra outside Gemini.** → [`02` §2](./02-new-emerging.md#2-langchain-300m) `#funding #agent-infra #langchain`

7. **Amazon acquires Decart ~$7.5B (Nov 23) — largest AI acq-hire of 2026.** World-models + real-time rendering team joins AWS. Subject to regulatory clearance. **~$7.5B for a <3-year-old video/world-model company = hyperscalers will now pay frontier-adjacent prices to catch up on gaps (video, VLAs, formal methods).** → [`02` §3](./02-new-emerging.md#3-amazon-decart) `#m-and-a #world-models #aws`

8. **Moonshot Kimi K3.1 Pro open weights (Nov 2–4; HF live through Nov 30).** 2.8T MoE / 104B active / **1,048,576-token context**, ~1.56 TB download. **Cyber capability stripped from the open release** — first time a Chinese frontier lab has done voluntary capability-scoping on open weights. Combined with Nov 19 chip rule, the geopolitical arbitrage is: Chinese open model + non-US GPUs + non-US customers. → [`02` §4](./02-new-emerging.md#4-kimi-k3-1-pro) `#china #open-weight #geopolitics`

9. **Anthropic post-IPO product cluster (Nov 20–24): Claude Ship beta, Install-as-App (all plans), Skills-over-MCP public beta.** Artifacts become packaged Mac/Windows desktop apps; Skills can now distribute themselves as MCP tools. **Skills marketplace within 90 days = first-mover window for MCP-server authors.** → [`01` §5](./01-big-lab-moves.md#5-anthropic-post-ipo-cluster) `#anthropic #claude #skills #mcp`

10. **Microsoft 60K buyout deadline Dec 1 (TOMORROW); SAP announced 10K AI-restructuring cuts Nov 26.** ~60K MSFT eligible (27% of workforce), <5% expected uptake = **1,800–3K ex-MSFT engineers hit market Jan 1**. SAP's 10K overlaps the same window. **Apply to AI companies before Dec 15.** This Monday is the last business day before the wave. → [`05` §1](./05-career-and-startup.md#1-msft-sap-wave) `#msft #sap #layoffs #timing`

11. **Research (Nov 15–30):** **(a) Reward Budgeting (arXiv 2611.05942)** — plug-in GRPO/DAPO successor, +12.5 on AMC23, +10 on AIME24/25 for Qwen3-8B; **(b) Phase-Conditioned Reward Shaping (arXiv 2611.11024)** — token-efficient reasoning without blanket length penalty; **(c) SWE-bench successor cluster** (2611.26311, 20218, 01484, 13246, 05665) — top frontier agents ≤25% on real multi-file work; **(d) Asynchronous Robot Policies (2611.05155)** + **Intervention-Robust VLA (2611.28289)** — slow-VLM + fast-action-expert stack with staleness compensation; **(e) Anthropic Project EVE (Nov 6)** — multi-agent sabotage barely detected from public messages. → [`04`](./04-research-progress.md) `#arxiv #rl #swe-bench #vla #safety`

12. **Practical: Claude Code 2.1.323–330 ships Code Mode (JS tool-calling), stabilizes SubagentStop, lifts /loop ceiling to 30 days; MCP moves to 6-month cadence + File Uploads WG opens; LangChain 1.4.9 formalizes per-call HITL as the recommended default; `llm` 0.37.3 adds OpenAI-compatible endpoint config + security fix; AGENTS.md + tests-first is now the mainstream spec-driven-coding pattern; Inspect AI + Inspect Evals + Inspect Harbor is the de facto open eval triad.** → [`03`](./03-practical-skills-and-tools.md) `#claude-code #mcp #langchain #evals`

13. **Ramp AI Index Nov 2026 (Oct data): Anthropic 49.3% token-spend share; median firm $16.32/employee/mo; top 1% $10,199/employee/mo.** Total AI spend +1.65% MoM (record October). Token prices fell ~21%, usage kept growing — revenue growth slowing even as usage accelerates. **~80% of OpenAI + Anthropic spend sits in ~1% of enterprise customers.** → [`05` §6](./05-career-and-startup.md#6-ramp-nov-2026) `#ramp #spend #anthropic-first`

14. **Re-price of the fortnight:** (a) **Anthropic-first portfolio bet validated by Ramp 49.3% token share** — double down; (b) **"Spec-driven + AGENTS.md + tests-first"** has displaced vibe-coding as the production norm (vibe lasted 10 months); (c) **Routing ($8/$40 Astra ⇄ $2/$10 Sol) is the single most interviewable AI-engineering question** for 2026-27; (d) **MCP servers built on top of Skills** (not from scratch) is the new #1 portfolio artifact shape; (e) **Chinese open-weight + non-US GPUs + non-US customers** is the first real geopolitical arbitrage wedge of the cycle. → [`05`](./05-career-and-startup.md) `#careers #portfolio #reprice`

---

## One thing to DO this Monday

→ **Spend 90 minutes shipping one MCP server built as a Skill — with an Inspect eval harness + per-call HITL — then fire 5 FDE applications before 5pm PT.** This is the LAST business day before the Dec 1 cliff + Dec 2 YC F26 Demo Day. Pick a narrow vertical (pick from your résumé: a repo you know, a dataset you've worked with, a workflow you've automated). Three tools, five eval cases, a README that leads with the spec doc, an AGENTS.md in the root. **Then 5 applications in one sitting: Glean (Founding FDE), Distyl, Decagon, Sierra, Harvey — still open; LangChain is now hiring post-round; Model ML (just raised $250M) is hiring aggressively on the agent side.** Apply before Dec 15, not January, because **the MSFT Dec-1 wave + SAP Nov-26 10K cuts both hit the market Jan 1** and YC F26 adds 165 AI-tagged companies on Tuesday.

## Watchlist deltas

- ✅ **Anthropic ANT ticker (from 2026-11-14):** resolved. Priced $83, closed Day 1 $97.17 / $1.76T, round-tripped to the IPO line by Nov 25, bounced back ~10% by Nov 29. **Next milestone: Q4 FY26 earnings (~Feb 2027) + ~May 2027 lockup expiry.**
- 🆕 **GPT-6.2 Astra/Sol + 272K context cliff:** new thread. Watch Claude Fable 5.2 + Gemini 4 Carbon for symmetric 20% cuts. Watch first product that routes Sol ⇄ Astra automatically and ships cost telemetry.
- 🆕 **US chip export rule (Nov 19) + Southeast Asia loophole closure:** new thread. Track whether China revenue returns to NVIDIA guidance in Q4; watch Huawei Ascend 950B parity news; watch the first US-regulated startup to productize Chinese open weights on non-US compute.
- 🆕 **Cognition $26B → $48B → $75B in 7 months:** new thread. The resolution signal is Q1 2027 ARR growth. If Devin ARR is still doubling the markup held; if not, the agent-coding bubble popped first.
- 🆕 **LangChain $3B / CapitalG lead:** new thread. Watch LangChain + Gemini flagship integration (60-day window). Watch LangSmith governance feature cadence.
- 🆕 **Amazon-Decart (~$7.5B) acq-hire:** new thread. Watch FTC commentary; watch the second hyperscaler acq-hire (Google-X? Microsoft-Y?) in a lane they trail (video, VLAs, formal methods).
- 🆕 **Kimi K3.1 Pro open weights + cyber-capability scoping:** new thread. Watch whether Western labs copy voluntary capability-scoping on open-weight releases.
- 🆕 **Anthropic Claude Ship + Install-as-App + Skills-over-MCP:** new thread. Watch for a formal Skills marketplace (90-day window).
- 🆕 **SWE-bench successor cluster:** new thread. Watch which benchmark becomes the "SWE-bench Verified of Dec 2026" — SWE-Recreation and CrossSWE are the two best candidates.
- 🆕 **Anthropic Project EVE multi-agent sabotage benchmark:** new thread. Watch whether any Western lab publishes a monitor spec that reliably catches instructed saboteurs from public messages alone.
- 🆕 **Microsoft Dec 1 (tomorrow) + SAP 10K cuts (Nov 26):** continuous thread from Nov 14. Watch MSFT uptake disclosure mid-December; watch which mid-stage AI startups absorb the wave; watch whether SAP enterprise-integration ex-engineers cluster into the same hiring pools.
- ➡️ **FDE lane (from 2026-10-14, 11-14):** still open, applications get crowded Jan 2. LangChain + Model ML are new targets. Apply **this week**.
- ➡️ **MCP (from 11-14):** cadence now 6 months (so July-2026-07-28 spec stable through mid-2027). **Portfolio-artifact answer upgraded: ship a Skill that publishes itself as an MCP tool.**
- ⬇️ **"We fine-tuned a Llama"-style résumé line:** continuing to deprecate. The hireable 2026-27 version is "I shipped one evaluable, HITL-gated agent with routing between $2/$10 and $8/$40 tiers and documented the 15% cost reduction."
- ⬇️ **Horizontal-agent startup pitches:** continuing to deprecate. Nov 2026 funding saw $17B across 42 rounds — none for horizontal-agent pitches. Pick a vertical.

---

## How to read this edition

| Time budget | Path |
|---|---|
| 60 sec | This file. Done. |
| 5 min | This file + [`01` §1](./01-big-lab-moves.md#1-anthropic-ant-ipo) (the ANT IPO landing) |
| 20 min | [`01` §1–2](./01-big-lab-moves.md) + [`05` §1–2](./05-career-and-startup.md) — IPO + GPT-6.2 + MSFT/SAP timing + Series B funding wave |
| Today | [`05` §1](./05-career-and-startup.md#1-msft-sap-wave) — 5 FDE apps before Monday morning |
| This weekend | [`03` §1](./03-practical-skills-and-tools.md#1-claude-code-code-mode) + [`03` §6](./03-practical-skills-and-tools.md#6-inspect-eval-triad) — build one MCP server built on top of a Skill + Inspect eval harness |

Source-confidence legend: `[primary]` first-party · `[secondary]` reputable journalism · `[aggregator]` curated digest · `[analysis]` analyst writeup · `[rumor]` leaked / unconfirmed.
