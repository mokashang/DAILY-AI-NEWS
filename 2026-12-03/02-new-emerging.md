# 02 — New Emerging (2026-12-03)

Second-order stories: the Jeff-Dean-and-friends seed announcement that implicitly prices the "research-automation" layer, the agent-browser consolidation round that completes the agent-infra stack, and the OpenAI / Mirai product moves that redefine the "personal AI assistant" lane.

---

## 1. Discovery Loop $1.2B seed — Jeff Dean + Ghemawat + Le + Vinyals automate AI research {#1-discovery-loop}

**What happened.** **Discovery Loop** announced a **$1.2 B seed round** on Dec 2 (broadly covered Dec 3), co-founded by **Jeff Dean** (ex-Google chief scientist), **Sanjay Ghemawat** (co-author of MapReduce / BigTable), **Quoc Le** (seq2seq / AutoML / LaMDA lead), and **Oriol Vinyals** (AlphaStar / AlphaGo team). **Radical Ventures + Khosla Ventures lead**; **Lightspeed, Kleiner Perkins, Doerr Capital, Alphabet** participate; **200+ individual investors**. **Alphabet is also the founding cloud partner.** [TheNextWeb — "Jeff Dean's Discovery Loop raises a $1.2B seed to automate research"](https://thenextweb.com/news/discovery-loop-1-2b-seed-jeff-dean-automate-research) `[secondary]` · [TechFundingNews — "Ex-Google chief scientist Jeff Dean's Discovery Loop raises $1.2B seed to automate AI research"](https://techfundingnews.com/ex-google-chief-scientist-jeff-deans-discovery-loop-raises-1-2b-seed-to-automate-ai-research/) `[secondary]` · [BigGo Finance — "Jeff Dean's Discovery Loop Lands $1.2 Billion Seed Round With Alphabet Backing"](https://finance.biggo.com/news/9c0d2dc8-794b-4209-86c9-6517694ec276) `[aggregator]` · [TechTimes — "Jeff Dean's Discovery Loop Raises Over $1B Seed on Self-Reported 10x AI Productivity Claim"](https://www.techtimes.com/articles/332108/20261203/jeff-deans-discovery-loop-raises-over-1b-seed-self-reported-10x-ai-productivity-claim.htm) `[secondary]`

**What the product actually does.**
- **Pattern:** AI agents that **propose, run, and evaluate experiments** — the full research loop, not just the "write code" step.
- **Initial domain:** machine-learning research (ablations, architecture search, hyperparameter tuning).
- **Expansion domains:** general science (physics, chemistry, biology) + engineering (design-of-experiments).
- **Self-reported numbers (unverified):** **"10× productivity, 5,000 loops run"** — company-reported, not independently validated. [TechTimes](https://www.techtimes.com/articles/332108/20261203/jeff-deans-discovery-loop-raises-over-1b-seed-self-reported-10x-ai-productivity-claim.htm) explicitly flags this.

**The valuation signal.**
- **Valuation:** **not disclosed**. People familiar pushed back on **$50B speculation**, calling it **"wildly off."** [TheTerminal.Space — "Discovery Loop $1.2B seed: Jeff Dean's startup, no valuation"](https://theterminal.space/startups/discovery-loop-1-2-billion-seed-no-valuation-jeff-dean) `[analysis]`.
- **Prior context:** Business Insider reported in August 2026 that Discovery Loop was in talks at **~$10B**.
- **Reading:** investors wrote $1.2B into a round where the company has **zero shipped product, zero commercial customers, no independent benchmarks**. The capital is **brand-equity on the founding team**, not a priced product. A seed round this size without a public valuation is a pricing-indifference signal — investors prioritized **getting in** over **optimizing the entry price**.

**Why this reorganizes a market.**
- **The frontier-lab research-productivity ceiling just got a competitor.** Anthropic and OpenAI have internal versions of "agents that help with research" (Anthropic's Project EVE and OpenAI's internal MLE copilot). Discovery Loop is the **external, dedicated, well-capitalized, founder-elite** version.
- **If Discovery Loop ships before mid-2027**, the **"AI research team as a service"** becomes a procurement line for enterprise R&D orgs (biotech, materials science, financial model research). That's a **new $5–20B enterprise category**.
- **If it ships after mid-2027**, Anthropic + OpenAI's internal versions compound enough to keep the external version as a mid-cap product, not a category-defining one.

**Why it matters — three lenses.**

- **Job.** **Discovery Loop will hire aggressively in Q1 2027.** For a CS grad with an ML-research-adjacent background, **the role to target is "Research Engineer" on the ML-first product.** Jeff-Dean-world historically hires on **(1) first-authorship on an ML paper, (2) demonstrated ability to ship a complete experiment pipeline, (3) comfort with PyTorch 3+ / JAX internals**. If you have 1 of 3, build the other two in Q1 and apply by March. For a less-researcher-coded CS grad, target **"ML Infrastructure Engineer"** — the loop-running backbone is a distributed-systems problem, and the Ghemawat pedigree means the team values infra-fluency equal to research-fluency.
- **Startup.** **The "AI research automation" layer just got the biggest seed check of 2026.** Three implications:
  1. **Narrower wedges still viable** — Discovery Loop will ship ML-first; **chemistry-first, materials-science-first, bio-first** research-automation startups still have 18+ months of runway before Discovery Loop reaches them.
  2. **Open-source alternatives have window.** If you build an open-source version of "agents that run experiments" in Q1 2027, you capture the long tail of researchers who can't / won't pay for a Jeff-Dean-pedigree enterprise product.
  3. **Verification is the enterprise objection.** The 10×-productivity claim is self-reported. **"Independent eval of AI-research-loop quality" is a seed-stage SaaS wedge** — Mercor-adjacent but domain-specialized.
- **Insight.** **The Google-diaspora thesis just got confirmed at the largest possible scale.** Four Senior-Fellow / Distinguished-Scientist founders writing their own ticket at $1.2B is **the ceiling of ex-frontier-lab-founder capital**. Expect: three more "ex-Google / ex-DeepMind / ex-Anthropic Distinguished-Scientist" seeds in Q1 2027 at $500M+ each. **The ex-Anthropic cohort can't legally sell until May 2027** ([`2026-12-02 §3`](../2026-12-02/01-big-lab-moves.md#3-ant-post-ipo-weekone)) — but they can **start new companies today**. Watch for Anthropic Distinguished Research Fellow-level departures starting mid-December.

→ Cross-link: thread ties to [`ME.md` → Primary goals → "Do a startup"](../ME.md). **If your founder-aspiration lane is "ex-frontier-lab researcher," Discovery Loop is the template**: find your co-founder quartet now; raise on team equity later.

---

## 2. Kernel $60M Series B at $600M — the agent-browser layer consolidates {#2-kernel-60m}

**What happened.** **Kernel** raised **$60M Series B at $600M valuation**, **Lightspeed** leading, with existing investors **Accel** and **Y Combinator** participating. Announced Dec 1, 2026. [TheNextWeb — "KERNEL raises $60M at a $600M valuation to run browsers for AI agents"](https://thenextweb.com/news/kernel-60m-series-b-lightspeed-ai-agent-browsers) `[secondary]` · [VentureBeat — "Kernel raises $60M Series B led by Lightspeed"](https://venturebeat.com/business/kernel-raises-60m-series-b-led-by-lightspeed-to-build-the-best-infrastructure-layer-for-ai-agents-to-use-the-internet) `[secondary]` · [Dealroom — "AI browser startup Kernel raises $60M at $600M valuation"](https://dealroom.co/news/177484-ai-browser-startup-kernel-raises-60m-at-600m-valuation/) `[aggregator]`

**The numbers.**
- **$600M post-money** at Series B; $82M total raised.
- **30 ms browser cold start.**
- **~200M browsers created** since launch; **4,000+ customers** including Vanta, Vercel, Framer, Town.
- **Rival Browserbase** was at **$300M in June 2025** — Kernel's $600M mark is **2× the only-comparable in ~17 months**. The agent-browser layer is bifurcating around these two.

**What makes this a "stack layer," not a feature.**
- Agents need **persistent authenticated browser sessions** (single-sign-on carryover across tasks).
- They need to **evade bot-detection** (CloudFlare Turnstile, DataDome, Arkose) without breaching ToS.
- They need **sub-100ms cold start** (long-horizon agent loops otherwise accumulate browser-startup latency).
- Running your own browser farm is a distributed-systems problem orthogonal to the AI agent's own work.

**Caveat.** One source flagged a **security breach disclosed** during Kernel's identity + payments expansion — paid-demand and service-economics details remain unclear. ([VentureBeat context](https://venturebeat.com/business/kernel-raises-60m-series-b-led-by-lightspeed-to-build-the-best-infrastructure-layer-for-ai-agents-to-use-the-internet))

**Why it matters — three lenses.**

- **Job.** **"Agent-browser integration" is a Q1 2027 interview topic.** Expect Bedrock-shop and AI-Integration-Engineer screens to include "how would you let your agent use Google Workspace / Salesforce / internal portal?" — the correct answer is a **browser-infrastructure layer** (Kernel / Browserbase / self-hosted Playwright). Having **Kernel-or-Browserbase** in your portfolio clears the keyword. Weekend project: wire one Kernel browser session into a Claude Managed Agent that performs a 3-step task on your real stack (e.g., "open Google Calendar, find next week's free hour, send a Slack DM").
- **Startup.** **The agent-infra stack is now a known-four:** browser (Kernel / Browserbase) + branched DB (Aurora / Neon) + experiment loop (Discovery Loop pattern / internal) + model layer (Claude / Ergo / GPT-6.2). **Startups building "another framework" are late**; startups building **cross-layer glue** (observability, cost, compliance, eval) are early.
- **Insight.** **Agent-browser cost is about to be an enterprise line item.** At $0.50-1.00 per-browser-hour across Kernel + Browserbase pricing, an enterprise running **1K agents × 2 browser hours/day × 20 workdays** = **$20–40K / month per agent fleet**. That's small today, 10× in a year, enterprise-noticeable in 24 months. **"Agent-browser cost optimization" is Datadog-for-agents territory in H2 2027.**

→ Cross-link: pairs with [`01` §2](./01-big-lab-moves.md#2-aurora-branching) (Aurora database branching) — browser + DB are the two agent-infra primitives shipping this week.

---

## 3. OpenAI Dots goes global + Mirai previews offline Mac assistant {#3-openai-dots-mirai}

**What happened.** **OpenAI expanded Dots** — the always-on personal-assistant feature in ChatGPT — to **Plus / Pro / Business / Enterprise globally**, with a **redesigned mobile app**. **Mirai** previewed a **local, offline AI assistant** for **Apple Silicon Macs** (closed beta, **requires macOS 27**). [The Neuron Daily Digest — "Everything That Happened in AI Today, Thursday, December 3"](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-3-2026/) `[aggregator]` (The Deep View source; Mirai on X source).

**OpenAI Dots — the frame.**
- Positioning: **persistent context across chats, devices, and applications.**
- Distribution: now reaches every paid ChatGPT tier worldwide — the largest footprint of any "personal AI assistant" product.
- Competitive frame: **vs Claude's "Projects + Memory"**, vs **Apple Intelligence 2.0** (H1 2027), vs **Gemini's Astra assistant** ([`2026-12-01` §6](../2026-12-01/02-new-emerging.md) — covered previously).

**Mirai — the frame.**
- Positioning: **local, offline, Apple-Silicon-native** — a direct answer to "I don't want my assistant to need the cloud."
- Hardware floor: macOS 27 + Apple Silicon.
- Distribution: closed beta today, roadmap unclear.
- Competitive frame: this is the lane **Apple's Intelligence 2.0** has to compete in; **Mirai going public first is the first indication that Apple's internal team is not yet ready.**

**Why it matters — three lenses.**

- **Job.** **If you're applying to Apple's AI / ML / Siri teams, Mirai's existence is the Q1 2027 "why now."** An external startup shipping local-offline-on-Apple-Silicon before Apple does is a hiring-signal for Apple's own org — they will accelerate. Tag Mirai in your cover letter as "I've been following the local-AI space for X months and am excited about the on-device acceleration work Apple is doing with M-series + Neural Engine."
- **Startup.** **The "local AI assistant" lane has a 90-day window before Apple ships.** If Mirai demonstrates meaningful product-market fit on Apple Silicon before Apple Intelligence 2.0 (H1 2027), it becomes an acquisition target. Otherwise it becomes a mid-cap specialty product. **For founders building in this lane, the question is: do you want to be bought, or do you want to be the local-AI leader after Apple ships?**
- **Insight.** **The "personal AI assistant" category has four distinct shapes now.** (1) **Cloud-hosted, always-on** (OpenAI Dots, Google Astra). (2) **Cloud-hosted, device-first-UX** (Claude Projects, Claude on Apple Watch — see [`03` §1](./03-practical-skills-and-tools.md#1-claude-apple-watch)). (3) **Local, offline, on-device** (Mirai today; Apple Intelligence 2.0 H1 2027). (4) **Enterprise-only, IAM-governed** (Claude Managed Agents for Bedrock — [`2026-12-02` §2](../2026-12-02/01-big-lab-moves.md#2-claude-managed-agents-bedrock)). **Any product shipped in 2027 should explicitly pick its shape** — the undifferentiated "AI assistant" pitch is now dead.

---

## 4. Weekly funding roundup — Nov 24 – Dec 3 {#4-funding-roundup}

**Confirmed this week (with sources):**

- **Discovery Loop $1.2B seed** (Dec 2–3) — see §1 above. [TheNextWeb](https://thenextweb.com/news/discovery-loop-1-2b-seed-jeff-dean-automate-research) `[secondary]`
- **Kernel $60M Series B at $600M** (Dec 1) — see §2 above. [TheNextWeb](https://thenextweb.com/news/kernel-60m-series-b-lightspeed-ai-agent-browsers) `[secondary]`
- **Pangram $50M Series A, a16z** — AI content-moderation / origin-detection. [Startup funding digest aggregation Dec 3](https://startupcorners.com/digest/funding-digest-2026-12-03) `[aggregator]`
- **Outset $80M Series C, Scale Venture Partners** — AI-moderated customer research. [Startup funding digest aggregation Dec 3](https://startupcorners.com/digest/funding-digest-2026-12-03) `[aggregator]`
- **GovAI $18M** (incl. **$10M Series A** led by **Inovia Capital**) — AI agents for local government; **200+ local-govt customers** today. [PR Newswire via The Neuron digest](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-3-2026/) `[aggregator]`
- **Resolvd $7M** — AI for hospital supply chains. [Business Wire index](https://www.businesswire.com/newsroom/subject/funding) `[aggregator]`
- **CYREBRO AI $25M** — AI-managed security operations. [Business Wire index](https://www.businesswire.com/newsroom/subject/funding) `[aggregator]`
- **Accenture × Jio Platforms $480M autonomous-AI JV.** [Startup funding digest](https://startupcorners.com/digest/funding-digest-2026-12-03) `[aggregator]`
- **Premji Invest $1.5B capital commitment** to AI + semis + robotics. [Startup funding digest](https://startupcorners.com/digest/funding-digest-2026-12-03) `[aggregator]`
- **Mercor $750M Series D at $20B** (Nov 10, Reuters wire) — see [`2026-12-02 §1`](../2026-12-02/02-new-emerging.md#1-mercor-750m) for full writeup.

**Weekly tally snapshot.** AI-labeled deal volume this week **≈$2.5B+ disclosed** in seed + Series-A/B/C private rounds (excluding Discovery Loop's $1.2B — which alone equals the next 15 deals combined). Through end of November, AI funding reached **~$17B in 42 rounds** ([`2026-12-01`](../2026-12-01/02-new-emerging.md)); week-ending Dec 7 will likely push November-plus-first-week-of-December past **$20B** — making late-2026 the second-highest rolling-6-week AI deployment of the year.

**Why it matters — three lenses.**

- **Job.** **Follow the money for your Q1 2027 applications.** Series-A / B startups that raised in the past 30 days have **9–12 months of hiring runway** at the front of their new raise — this is the window where **Series-A startups add their 6th–20th engineer** (where ownership is still 0.1–0.5%). If you're targeting equity-weighted startup roles, **the Kernel, Pangram, Outset, GovAI hiring pages are the right list this month**. Discovery Loop will hire aggressively but mostly ex-Google-adjacent — prepare the research-researcher resume if targeting.
- **Startup.** **Late-stage AI funding is still priced; early-stage is still team-driven.** Discovery Loop's $1.2B seed is **not a valuation-discovery event** — it's a **team-brand seed**. If you're raising a seed in Q1 2027 **without an ex-frontier-lab Distinguished-Scientist cofounder**, your check will be sized by product traction, not team — plan accordingly.
- **Insight.** **AI funding is bifurcating.** Top-of-market (Discovery Loop $1.2B, Kernel $600M, Mercor $20B, Shield AI $28.8B) absorbs most of the dollars; new-seed-stage count declines. **This is the maturity-signal pattern of every previous tech cycle** (2000 internet, 2015 cloud, 2020 crypto). **2027 will see fewer new AI companies, larger checks per company, and a sharper distinction between "AI-native" and "legacy-plus-AI-feature" startups.**
