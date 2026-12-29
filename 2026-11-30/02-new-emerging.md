# New Emerging — 2026-11-30

The window's funding and M&A set a clear theme: **agent-infra + vertical-agent startups remain fundable at Series-B-is-the-new-Series-A levels, horizontal-agent pitches raised nothing visible, and hyperscalers are willing to pay frontier-adjacent prices for the gaps they trail.** Cognition is in talks at **$75B** on ~$900M ARR (56% mark-up 10 weeks after its $48B round). **LangChain** closed **$300M Series C at $3B** with **CapitalG leading** — Alphabet hedging agent-infra outside Gemini. **Amazon acquired Decart (~$7.5B)**, the largest AI acq-hire of 2026. **Moonshot shipped Kimi K3.1 Pro open weights** (2.8T MoE / 104B active / 1M ctx) with **cyber capability stripped** — a first-of-its-kind voluntary capability-scoping on an open-weight release. And the **Chinese open frontier is now in stress-test territory**: Z.AI behind schedule, Moonshot expecting longer dev cycles, provinces offering 40% compute subsidies. Agent funding ran **~$17B across 42 rounds in Nov** per aggregator tracking — this is the second-biggest monthly tally of the year.

Tags: `#startups #funding #m-and-a #china #open-weight #agent-infra`

---

## 1. Cognition in talks at $75B valuation — 56% mark-up in 10 weeks, Devin ARR ~$900M {#1-cognition-75b}

**What happened (2026-11-20):**
- Bloomberg reported Cognition is in talks to raise **$2B+ at a $75B valuation**.
- Prior rounds: **Series E Sep 8, 2026 at $48B** (+$2B+); **Series D May 2026 at $26B**. **Three rounds in 7 months.**
- **Devin ARR trajectory:** **$492M (May) → ~$900M (September)** — **~83% ARR growth in 4 months**.
- **Competitive context:** Days after SpaceX closed the $60B Cursor/Anysphere acquisition, SpaceX reportedly approached Cognition about a takeover. The $75B round is partly defensive — pricing out the acquirer.

**Sources:**
- [TNW — Cognition in talks at $75B valuation, Bloomberg reports](https://thenextweb.com/news/cognition-funding-75bn-valuation-bloomberg-devin) `[secondary]`
- [MLQ.ai — Cognition in talks for $75B, two months after $48B](https://mlq.ai/news/cognition-is-in-talks-to-raise-at-a-75-billion-valuation-two-months-after-its-48-billion-round/) `[aggregator]`
- [Wikipedia — Cognition AI](https://en.wikipedia.org/wiki/Cognition_AI) `[aggregator]`

### Why it matters to you

- **Job lens:** Cognition is now **~$83M ARR per employee** at a rough 1,080-person headcount estimate — the **most leveraged post-pivot team of the cycle**. Interview path: **"describe how you'd rebuild one piece of Devin"** is now a standard question at every AI-coding competitor (Augment, Cursor, Codeium/Windsurf, Factory, Replit, Sourcegraph Cody). Have a 90-second answer ready. The hireable version: pick **one observable behavior** (long-horizon task recovery, test-first loop, PR review integration), explain how you'd eval it, propose a prototype you'd build in a week.
- **Startup lens:** **~83× ARR multiple** at $75B is below Rox's ~160× — enterprise-logo premium still dominant, but **product-led coding agents are catching up on multiple**. Comp benchmarks to pitch into: a coding-adjacent startup at **$10M ARR = ~$600–800M target** today; at **$20M ARR, ~$1.2–1.5B**.
- **Insight:** Three rounds in 7 months at **26B → 48B → 75B = ~2.9× markup every 3 months**. Either (a) a bubble sign or (b) the market finally pricing in SWE labor substitution. The resolution is Q1 2027 revenue — **if ARR is still doubling, the markup held**; if not, this is the first signal the coding-agent bubble has topped.

→ Cross-link: [`04` §3 — SWE-bench successor cluster](./04-research-progress.md#3-swe-bench-cluster) · [`03` §1 — Claude Code Code Mode](./03-practical-skills-and-tools.md#1-claude-code-code-mode)

---

## 2. LangChain $300M Series C at $3B — CapitalG leads, cumulative $460M raised {#2-langchain-300m}

**What happened (2026-11-13 → 2026-11-20):**
- **$300M Series C** led by **CapitalG** (Alphabet's growth fund). Existing investors **IVP, Sapphire Ventures, GIC, DFJ Growth** participated.
- **Post-money $3B** (2.4× the Oct 2025 $1.25B prior round). **Cumulative funding ~$460M.**
- Trajectory: $25M at $200M (Feb 2024) → $125M at $1.25B (Oct 2025) → **$300M at $3B** (Nov 2026).
- Capital earmarked for **LangSmith** — enterprise platform for dev, eval, deploy, **governance** of AI agents.
- LangChain release event **Nov 20** teased additional LangSmith capabilities (details not fully disclosed in public reporting).

**Sources:**
- [Unite.AI — LangChain secures $300M Series C at $3B](https://unite.ai/langchain-secures-300m-series-c-at-3b-valuation-for-agent-governance) `[secondary]`
- [GrowthList — CapitalG doubles down on AI agent infra](https://growthlist.co/?p=27551) `[analysis]`
- [SaaS News — LangChain raises $300M](https://www.thesaasnews.com/news/langchain-raises-300m-series-c/) `[aggregator]`

### Why it matters to you

- **Job lens:** LangChain + LangSmith are now hiring on the back of the round. Watch for **FDE / DevRel / Solutions Architect** openings — this is a direct target for the Integration Engineer lane the user is leading with. The re-pricing round usually opens hiring 4–8 weeks post-announcement — so **mid-December through mid-January**. Portfolio artifact for the interview: **one evaluable, HITL-gated agent built on LangGraph + LangSmith with eval data showing a measurable improvement**. That resume line beats 10 half-finished chatbots.
- **Startup lens:** **Agent-governance = the new observability line item in enterprise AI budgets.** If you built an MCP-server observability tool or an agent-trace analyzer, now is the window to pitch into every LangSmith-adjacent gap. Caveat: LangChain is explicitly expanding into general governance/evaluation, so "general-purpose agent eval" is their lane now — pick a **vertical** (finance agents, legal agents, support agents) or a **failure mode** (latency, cost, hallucination QA) to defend.
- **Insight:** **CapitalG (Alphabet) leading an agent-infra round while Google ships Gemini 4 = Google is hedging its own frontier stack** by funding the model-agnostic governance layer. Watch for a **LangChain + Gemini** flagship integration within 60 days. For the user: this is the first clear signal that the agent-infra market has **four layers** (models → control-plane → MCP/tool-mesh → evals) and the two fragmented layers (tool-mesh + evals) are where seed-stage founders can still win.

→ Cross-link: [`03` §3 — LangChain 1.4.9 decision middleware](./03-practical-skills-and-tools.md#3-langchain-1-4-9) · [`05` §2 — Nov funding wave $17B](./05-career-and-startup.md#2-agent-funding-wave)

---

## 3. Amazon acquires Decart (~$7.5B) — largest AI acq-hire of 2026 {#3-amazon-decart}

**What happened (2026-11-23):**
- Amazon signed an agreement for **Decart's "Optimization Stack"** — world-models, video gen, real-time rendering. Co-founders + engineering team joining Amazon.
- **Bloomberg reported ~$7.5B deal value.** Amazon did not officially disclose terms.
- Subject to **regulatory clearance** (customary conditions). Earlier reporting (FT Nov 21) had flagged "advanced talks."
- Decart was previously an independent video-gen / world-model startup; closes a 3-year independent run.

**Sources:**
- [PYMNTS — Amazon nears $7.5B deal for Decart](https://www.pymnts.com/news/artificial-intelligence/2026/amazon-nears-7-5-billion-purchase-of-ai-startup-decart/) `[secondary]`
- [Latin Times — Amazon agrees to acquire Decart technology](https://www.latintimes.com/amazon-decart-ai-startup-acquisition-nvidia-601901) `[secondary]`

### Why it matters to you

- **Job lens:** **AWS AI applied-scientist / research-engineering reqs just re-opened** on the back of the Decart integration. AWS AI is the quiet second-best-paying AI lane after frontier labs, with much lighter interview competition. Target the Decart-adjacent intake specifically.
- **Startup lens:** **~$7.5B for a <3-year-old video/world-model company = hyperscalers will now pay frontier-adjacent prices to catch up on gaps.** If your startup is in a lane Amazon trails (**video, robotics VLAs, formal methods, agent-governance**), your acq-target valuation just re-marked up. Comp data for your next fundraise: cite Decart.
- **Insight:** The deal is **acq-hire + tech license** more than classic M&A — regulators will read it as a **talent raid under antitrust pressure** (precedents: Microsoft-Inflection, Google-Character). **Watch FTC commentary in December** — if the signal is "we'll let it close," expect more hyperscaler acq-hires through Q1 2027. If it's "we're investigating," the acq-hire window partly closes and valuations compress.

→ Cross-link: [`01` §3 — NVIDIA Q3 FY27 + hyperscaler compute buildout](./01-big-lab-moves.md#3-nvidia-q3-fy27) · [`04` §4 — VLA progress](./04-research-progress.md#4-vla-progress)

---

## 4. Moonshot Kimi K3.1 Pro open weights — 2.8T MoE / 104B active / 1M ctx; cyber capability stripped {#4-kimi-k3-1-pro}

**What happened (2026-10-23 announcement → 2026-11-2/4 weights publication → Nov 30 still live):**
- **Kimi K3.1 Pro**: **2.8T total parameters, 104B active per token, 1,048,576-token context window.**
- Moonshot's "**most capable 3T-class open-weight model to date**." Hosted via Kimi apps + API; **weights on Hugging Face, ungated**. Total download ~**1.56 TB**.
- **Cyber capability removed from the open-weight release.** Moonshot stated it will not open-weight models that extend the frontier of cyber capability — first time a Chinese frontier lab has done voluntary capability-scoping on an open-weight release.
- Faster variant **Kimi K3.1 Pro Highspeed** shipped the same day.
- An independent scoreboard ranked it **4th overall** on launch, behind only Fable 5.2 + Astra + Opus 5.5.

**Sources:**
- [Morphllm — Kimi K3.1 (Pro): Benchmarks, pricing, open weights](https://www.morphllm.com/kimi-k3-1) `[aggregator]`
- [Emergent — Moonshot releases Kimi K3.1 Pro: 2.8T MoE, 1M context](https://emergent.sh/news/moonshot-releases-kimi-k3-1-pro-2-8t-moe-1m) `[aggregator]`
- [DataCamp — Kimi K3.1 Pro: Benchmarks, pricing, access](https://www.datacamp.com/blog/kimi-k3-1-pro) `[aggregator]`

### Why it matters to you

- **Job lens:** A **US-based FDE/MLE who can fine-tune Kimi K3.1 Pro + deploy with cost-aware routing** is now a scarce profile. Portfolio artifact: **10-task eval comparing Kimi K3.1 Pro vs Fable 5.2 vs GPT-6.2 Astra** on your vertical with cost per solved task. That's a résumé bullet frontier-lab recruiters will pause on — it demonstrates the cost-aware agent design the user already has in their active-portfolio list.
- **Startup lens:** Combining **(Nov 16 US chip export rule) + (Kimi K3.1 Pro open weights)** = a **geopolitical arbitrage wedge**. The Chinese frontier is on Hugging Face, but you can only run it at scale on **non-US GPUs** for **non-US customers**. First US startup to ship Kimi K3.1 Pro in a regulated non-US vertical (EU health, GCC finance, SE-Asia fintech) wins the "sovereign open-model" wedge. **12-month moat** before regulations catch up.
- **Insight:** **Removing cyber capability from the open release** is the first voluntary capability-scoping by a Chinese frontier lab — a signal to Western regulators that Chinese labs will *also* self-regulate narrowly to keep exports flowing. Watch whether Meta / Mistral / Alibaba copy the pattern on their next open-weight releases. If they do, "capability-scoped open release" becomes the new industry norm.

→ Cross-link: [`01` §4 — US chip export rule](./01-big-lab-moves.md#4-us-chip-export-controls) · [`02` §5 — China AI slowdown signals](#5-china-slowdown)

---

## 5. Chinese AI dev slows, 40% provincial compute subsidies — first evidence export controls bite {#5-china-slowdown}

**What happened (2026-11-19 → 2026-11-30):**
- **Z.AI reported behind schedule** on its next flagship AI model (Reuters, cited by CNBC Nov 30).
- **Moonshot expects longer development cycles** post-chip-rule.
- Chinese provinces offering up to **40% subsidies** for homegrown AI compute (Digitimes Nov 30).
- The new BIS rule closes the **Singapore-Malaysia remote-compute route** — how most Chinese labs had been accessing US chips at scale through mid-2026.
- Watch Huawei Ascend 950B parity news + Chinese HBM supply for the Q2 2027 resolution.

**Sources:**
- [CNBC — US shuts chip loophole; could China's AI momentum stall?](https://www.cnbc.com/2026/11/30/us-chip-curbs-china-ai-models.html) `[secondary]`
- [Digitimes — US shuts China's Singapore-Malaysia GPU route; 40% compute subsidies](https://www.digitimes.com/news/a20261130PD221/china-ai-chip-gpu-subsidies-us-china-trade-war.html) `[secondary]`
- [China-Global South Project — US AI chip export controls impact on China](https://chinaglobalsouth.com/2026/11/24/us-ai-chip-export-controls-china-southeast-asia/) `[analysis]`

### Why it matters to you

- **Job lens:** **GPU-aware infra roles** just got more valuable on both sides — US hyperscalers trying to lock in the chip advantage; **non-US sovereign-compute buildouts** (GCC, India, Brazil, EU) hiring to replicate Cerebras / Groq / Huawei stacks. Kernel-level work, custom collective-comms, mixed-precision routing: all re-pricing up.
- **Startup lens:** The arbitrage: a **US-regulated startup that packages Chinese open models + certified-sovereign compute** for EU + GCC + SEA customers. **Compliance-safe integrator** = BIS license trail + model provenance + chain-of-custody attestation. **12-month moat.**
- **Insight:** Watch **Huawei Ascend 950B + Chinese HBM** closely. If China ships Ascend 950B at FP8 parity by Q2 2027, the chip rule is a **capacity delay, not a capability veto**. If not, the next 18 months are a **US-frontier monopoly on >GPT-6.2-class capability**, Chinese open-weights fall 6–9 months behind the frontier, and the open-vs-closed debate reshapes around US-only frontier.

→ Cross-link: [`01` §4 — Chip export rule](./01-big-lab-moves.md#4-us-chip-export-controls) · [`02` §4 — Kimi K3.1 Pro](#4-kimi-k3-1-pro)

---

## 6. Nov funding wave: $17B across 42 agent rounds — Series B is the new Series A {#6-nov-funding-wave}

**What happened (Nov 2026):**
- **42 AI startup funding rounds in November, totaling ~$17B** per Genztech funding tracker.
- **Model ML ($250M Series B, Nov 17, co-led General Atlantic + QED):** autonomous AI agents for financial modeling, pitch books, due diligence.
- **Traversal ($120M Series B at $1B, Nov 3, Khosla / Kleiner / Redpoint):** enterprise agents.
- **Rox ($100M Series B at $1.3B, Nov 11, General Catalyst + March, carry-over from Nov 14):** AI sales agents, ~160× ARR multiple.
- **LangChain ($300M Series C at $3B, Nov 13):** see §2 above.
- **Kindo (Nov 12):** enterprise AI agent management. **Pretxt (seed):** agent supervision. Several smaller agent-governance rounds round out the wave.
- **Pattern:** ~$1B valuations at Series B for applied-agent startups with $5–10M ARR is the current market clearing price.

**Sources:**
- [AgentUnfolded — AI Agent Funding Nov 2026](https://agentunfolded.com/ai-agent-funding-november-2026/) `[aggregator]`
- [TechJack Solutions — Model ML $250M](https://techjacksolutions.com/ai-brief/model-ml-250m-series-b-investment-banking-ai-agents/) `[secondary]`
- [Genztech funding tracker Nov 2026](https://genztech.blog/funding-tracker/2026-11/) `[aggregator]`

### Why it matters to you

- **Job lens:** **Series-B vertical-agent companies are the highest-leverage hiring lane for a CS grad right now.** Cash, urgent builder needs, comp caught up to late-stage. Target: 50–200-person headcount, $1B–$2B valuation, 18-month-old product. **Model ML, Traversal, Rox, Kindo all fit**. Hiring opens 4–8 weeks post-round = **mid-Dec through Jan** for these specifically.
- **Startup lens:** **Horizontal-agent pitches raised $0 of visible Series B+ money in Nov 2026.** If your pitch doesn't lead with a vertical (finance, sales, legal, insurance, manufacturing, healthcare), it's already behind. The winning pattern: **narrow enterprise workflow + 3 customer logos + ~160× ARR multiple at Series B**. This is literally the mid-2010s SaaS playbook but agent-native.
- **Insight:** **The ex-FDE-turned-founder round class of mid-2027 will be the hottest seed cohort of the year.** If you came from an FDE role at any of the Series B agent companies above, you'll have both pedigree + inside knowledge of a vertical workflow + warm GTM introductions. Mark Q2 2027 as your potential seed window if you take an FDE role now.

→ Cross-link: [`05` §2 — Nov funding wave career implications](./05-career-and-startup.md#2-agent-funding-wave) · [`05` §5 — entry-level hiring split](./05-career-and-startup.md#5-entry-level-split)
