# 01 — Big Lab / Company Moves (2026-12-04)

AWS re:Invent 2026 closed its mid-week with the biggest hyperscaler strategic pivot of the year: Amazon is now a first-party frontier-grade model company, alongside the on-prem Claude SKU it shipped on Monday. The AWS × Anthropic coopetition thesis crystallized inside one business week.

---

## 1. Amazon Ergo — AWS's first open-weights frontier-grade model {#1-amazon-ergo}

**What happened.** On **Dec 1, 2026**, AWS announced **Amazon Ergo**, its first internally developed open-weights AI model, with weights downloadable from Hugging Face and runnable on Amazon Bedrock. On Dec 3 at the Technical Innovations keynote, AWS showcased **Ergo Turbo** running on the new **Trainium3SR** rack. [TechCrunch — "Amazon releases its first open-weight model Ergo to protect enterprise exhaust" (Dec 1)](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/) `[primary]` · [About Amazon — "Introducing Amazon Ergo"](https://www.aboutamazon.com/amazon-ergo) `[primary]` · [GeekWire — "Amazon shifts AI strategy with new open-weights Ergo model and faster Trainium3SR system"](https://geekwire.com/2026/amazon-shifts-ai-strategy-with-new-open-weights-ergo-model-and-faster-trainium3sr-system) `[secondary]` · [The New Stack — "AWS Ergo model"](https://thenewstack.io/aws-ergo-model) `[secondary]` · [Online Tech Tips — "AWS launches Ergo, a 1.1-trillion-parameter open-weights AI model"](https://www.online-tech-tips.com/aws-launches-ergo-a-1-1-trillion-parameter-open-weights-ai-model/) `[aggregator]`

**The architecture.**
- **1.1 trillion parameters total, ~55B active per token** — a sparse Mixture-of-Experts architecture (Amazon reports ~5% of parameters active per token).
- Trained to be an **agentic / long-horizon coding** model specifically (not a general chat model).
- **Open-weights** on Hugging Face under the **Amazon Ergo Open-Weights License** — permits run, fine-tune, modify, redistribute, and commercial embedding, **but requires a separate agreement with Amazon** if you sell Ergo as a hosted service generating >$20M in annual revenue. **Not an OSI-approved open-source license.**

**Performance claims (vendor-reported).**
- Amazon claims **#1 among US open-weights models on all seven of its reported coding benchmarks** — directly positioned against Kimi K3, Qwen 3.8, GLM 5.3, Meta Muse Spark Open, and Llama 5.
- **Closed frontier models (Claude Opus 5.5 / Sonnet 5.5, GPT-5.6 Sol, Gemini 3.8) still outperform Ergo on Amazon's own internal comparisons.** This is an explicit disclosure in the launch materials — "most capable *open-weights* model" is the careful framing, not "most capable model period."
- **Caveat:** Independent benchmarks (Artificial Analysis, OpenRouter) will lag by 1-2 weeks; current rankings are Amazon-reported only.

**Pricing.**
- **$1 per 1M input tokens, $3 per 1M output tokens** on Amazon Bedrock.
- For comparison: Claude Opus 5.5 is ~$15/$75 per 1M; Claude Fable 5.2 is $8/$40; GPT-5.6 Sol (published) ~$10/$30. **Ergo is ~65% cheaper than Fable and ~85% cheaper than Opus.**

**Deployment modes.**
- **Standard Ergo on Trainium3:** >400 output tokens/sec.
- **Ergo Turbo on Trainium3SR (limited preview):** ~2,200 output tokens/sec — ~5× faster, enabling true real-time conversational agents.
- Self-deployable: download weights from Hugging Face, run on your own GPU/accelerator hardware (any CUDA-compatible setup; AWS provides a reference deployment stack for Trainium and NVIDIA GPUs).

**Why it matters — three lenses.**

- **Job.** **"Ergo evaluation / benchmark artifact"** is the single most recruiter-visible portfolio project you can ship in 72 hours — Ergo launched 3 days ago, and no FDE or MLE recruiter has a first-week benchmark in their hiring pipeline yet. Script: pull weights + run `aider`-style refactor + benchmark cost/latency/quality vs Claude Haiku 5.5 and GPT-5.6 Sol + push to GitHub with README. **The "I evaluated Ergo in launch week" line clears every Big-4, AWS ProServe, and frontier-lab FDE loop in Q1.**
- **Startup.** **The seed-stage "AI product company" pitch just got easier** — an Ergo-based product has: (a) 65-85% lower unit cost than a Claude- or GPT-based product, (b) data-residency story (open weights, self-hostable), (c) **default-hosted on Bedrock** for the 80% of customers who want managed infrastructure, (d) **portable** to on-prem via AI Factories (which hit GA on Dec 2). The pitch "AI product with 70% cost advantage + open-weights + Bedrock-native + on-prem-ready" was impossible to assemble 72 hours ago; today it's one license acceptance away.
- **Insight.** **AWS has now fully executed the hyperscaler coopetition playbook in 72 hours.** Dec 1: sign deeper partnership with Anthropic (on-prem Claude via AI Factories). Dec 2: GA the managed-agent SKU built on Anthropic's primitive. Dec 3: ship your own model that competes head-to-head on coding. **This is the pattern the Google Cloud + OpenAI relationship will follow in Q1-Q2 2027** (Gemma 4 commercial GA + Vertex Agent Platform wrapper for GPT models). **It is the pattern Microsoft + OpenAI has been executing since Phi-3 but accelerated by the Ignite 2026 Maia-native model roadmap.**

→ Cross-link: thread starts [`2026-12-01` §2](../2026-12-01/01-big-lab-moves.md) (re:Invent Day 1 — AI Factories teased) → [`2026-12-02` §1](../2026-12-02/01-big-lab-moves.md) (Day 2 — Claude on-prem GA + Nitro v7) → today (Day 3 — Ergo + Trainium3SR).

---

## 2. Trainium3SR + Trainium4 roadmap — AWS's silicon answer to NVIDIA {#2-trainium3sr}

**What happened.** AWS detailed the **Trainium3SR** rack (new high-speed configuration of Trainium3 silicon) at the Dec 3 Technical Innovations keynote and committed to **Trainium4 in H2 2027** with a disclosed performance update "ahead of earlier projections." [Logicata — "31 Announcements from Matt Garman's AWS re:Invent 2026 Keynote"](https://www.logicata.com/blog/31-announcements-aws-reinvent-2026-keynote/) `[aggregator]` · [DEV Community — "AWS re:Invent 2026 Technical Innovations Keynote"](https://dev.to/pmamidala/aws-reinvent-2026-technical-innovations-keynote-infrastructure-for-the-agentic-era-40nk) `[aggregator]` · [Moor Insights & Strategy — "AWS re:Invent 2026 recap: Silicon And On-Prem Models"](https://moorinsightsstrategy.com/field-notes/aws-reinvent-2026-recap-silicon-and-on-prem-models-for-enterprise/) `[analysis]` · [QZ — "AWS unveils its Ergo model, new chips and Claude on-premises at re:Invent 2026"](https://qz.com/aws-re-invent-2026-roundup-ergo-model-trainium3sr-chip-claude-on-premises-and-more) `[secondary]`

**The silicon disclosure.**
- **Trainium3SR** = high-speed-rack configuration of existing Trainium3 silicon; optimized for **inference latency**, not training throughput. **Ergo Turbo on Trainium3SR hits ~2,200 output tokens/sec**, roughly 5× standard Trainium3.
- **Trainium4** scheduled for **H2 2027**; AWS claims chip-level performance is ahead of earlier projections. No comparative benchmark vs NVIDIA Rubin Ultra disclosed.
- **Bedrock on Trainium absorbs ~80% of Bedrock token volume today** (per AWS); **80% of Fortune 100** uses Trainium-powered models via Bedrock.

**Why it matters — three lenses.**

- **Job.** **Trainium-specific deployment experience is now a scarcity differentiator.** The job posting language will be "experience with Trainium1/2/3/3SR inference optimization" or "Neuron SDK fluency." Even one artifact — a Hugging Face model deployed to Trainium3 with a benchmarked throughput/cost table — clears the AWS AI/ML Specialist and AWS ProServe FDE filter. **Pair with Ergo-benchmark artifact (see §1): one weekend's work, two first-order recruiter signals.**
- **Startup.** **"Latency-native AI product" is now a real category.** Standard LLM-based agents operate at 50-200 tok/s. Ergo Turbo at 2,200 tok/s + 150ms first-token latency enables real-time **voice agents, code-completion-grade copilots, and interactive-as-conversation UX** at $3/1M output. The seed pitch "latency-native AI for X" (X = customer support, sales call coaching, live coding, medical scribing, legal interview) is credible for the first time. Three-cost-curve pattern now: Opus/Fable for depth, Haiku 5.5 / GPT-5.6-mini for breadth, **Ergo Turbo for latency**.
- **Insight.** **AWS is winning on the "cost per watt per ms" dimension, not the "quality per dollar" dimension.** Claude and GPT still win on quality; Trainium3SR wins on **latency × cost × managed-service convenience**. **The frontier labs will have to ship latency-optimized SKUs (Fable-Turbo? Opus-Flash?) in H1 2027 or watch the latency-native product lane commoditize around Ergo Turbo.**

---

## 3. NVIDIA Vera Rubin GA on Amazon EC2 + 2M-GPU commitment {#3-nvidia-vera-rubin}

**What happened.** **Dec 1, 2026** — NVIDIA and AWS announced that **Vera Rubin is generally available on Amazon EC2** as P7-VeraRubin UltraServers and P7-Rubin instances. AWS + NVIDIA jointly committed to **2 million additional GPUs across 2027-2028** (Blackwell Ultra, Rubin, Rubin Ultra) in AWS Global Infrastructure, including AWS AI Factories. [NVIDIA Newsroom — "AWS and NVIDIA to Deliver 2 Million Additional GPUs"](https://nvidianews.nvidia.com/news/aws-and-nvidia-to-deliver-2-million-additional-gpus-and-next-generation-infrastructure-for-agentic-and-physical-ai) `[primary]` · [NVIDIA Blog — "NVIDIA and AWS Bring Vera Rubin to General Availability on Amazon EC2"](https://blogs.nvidia.com/blog/aws-partnership-expansion-reinvent/) `[primary]` · [Blockchain.News — "AWS NVIDIA Vera Rubin EC2 launch"](https://blockchain.news/news/aws-nvidia-vera-rubin-ec2-launch) `[aggregator]`

**The benchmark co-announce.**
- NVIDIA ran Ergo on Vera Rubin to showcase the GPU: reported **10× performance vs GB300 at matched interactivity**. **Caveat:** NVIDIA's own benchmark, run in co-production with AWS; wait for independent numbers from Artificial Analysis or MLPerf.
- **Vera CPU-based infrastructure** also coming to AWS — NVIDIA-designed CPU, not just GPU.

**Why it matters — three lenses.**

- **Job.** **The "AWS + NVIDIA stack" is now an officially blessed distribution for F500 pilots** — you can confidently list "Vera Rubin on EC2" alongside "Trainium3" in your resume's Infrastructure-stack section, and both will be recognized. **MLOps / Inference Platform roles at AWS, NVIDIA, Databricks, Snowflake all screen for this pairing.**
- **Startup.** **The 2M-GPU commitment is how to read AWS's capacity story for 2027.** If you're a seed-stage AI product company planning to grow 20× in 2027, AWS now has budget-committed GPU supply at the scale needed to absorb that — vs the 2024-2025 scarcity narrative. **Budgeting: assume you can get Vera Rubin on EC2 in H2 2027 without a 6-month wait, if you commit by Q1 2027.**
- **Insight.** **The hyperscaler GPU-buildout wave is converging** — Microsoft announced its own 2M-GPU-equivalent commitments at Ignite 2026, GCP will announce at Cloud Next 2027 in April. **This is the end of the "GPU scarcity as moat" phase of AI** — through 2028, the moat moves to (a) frontier-model weights, (b) agent-orchestration tooling, (c) distribution channels, (d) data moats. **Your resume's AI-infra section should now de-emphasize "got H100 access" and emphasize "built X on top of elastic GPU supply."**

---

## 4. Shared Kiro Crew — AWS extends agentic IDE to team scope {#4-shared-kiro-crew}

**What happened.** At the AWS re:Invent 2026 Developer Keynote (Monday Dec 1 evening), AWS announced **Shared Kiro Crew**, which extends Kiro's agentic workspace from individual developers to engineering teams. [SD Times — "AWS Launches Shared Kiro Crew to Unify AI Coding Agents Across Engineering Teams"](https://sdtimes.com/ai/aws-launches-shared-kiro-crew-to-unify-ai-coding-agents-across-engineering-teams/) `[secondary]` · [Diginomica — "AWS re:Invent 2026 – how AWS claims to make AI-enabled software development faster, more collaborative and safer"](https://diginomica.com/aws-reinvent-2026-aws-looks-make-ai-enabled-software-development-faster-more-collaborative-and) `[analysis]` · [Constellation Research — "AWS' Kiro launches autonomous agents for individual developers"](https://www.constellationr.com/blog-news/insights/aws-kiro-launches-autonomous-agents-individual-developers) `[analysis]` · [TBreak — "AWS re:Invent 2026: Amplify, Kiro Crews, Project C2"](https://tbreak.com/aws-reinvent-2026-amplify-kiro-crews-project-c2/) `[aggregator]`

**The design.**
- **A "Kiro Crew" is a persistent group of agents that keeps context between sessions.** Before this launch, a crew belonged to one developer. **Shared Kiro Crew makes crews team-scoped** — one developer's corrections + context propagate to the whole team.
- **A common API + skill registry across Kiro, Claude Code, Codex, and Cursor.** All four coding agents can now read the same team-scoped skills and operate against the same tool contracts.
- **Developer-scoped guardrails:** developers can constrain what their agents may do (file access, write permissions, API calls) — explicit per-agent-session scoping.

**Why it matters — three lenses.**

- **Job.** **The multi-agent coding stack is now the SWE interview baseline** — if you can't explain how Kiro Crew, Claude Code, and Codex differ in context-persistence model (session-scoped vs team-scoped vs project-scoped), you can't credibly claim "AI-native engineer" in a 2027 loop. **Spend 30 min reading the three products' docs this weekend; write one bullet on your resume's Tools section for each.**
- **Startup.** **"AI agent governance / observability for engineering teams"** is now a real wedge with concrete anchors — Kiro Crew is the first-party version, but the cross-team policy, audit, cost-attribution, and skill-approval layers are open. Seed-stage pitch: "Vanta for AI coding agents" — SOC 2-adjacent compliance surface for Kiro + Claude Code + Codex deployments. Not a mega-market (maybe $500M-1B TAM), but a credible seed-stage bet.
- **Insight.** **The "coding agent" is becoming a managed enterprise resource**, not a developer-side-car. Kiro Crew is to Claude Code what Jira is to a text editor — the team-collaboration + policy wrapper around a single-developer productivity tool. **In 2027, every F500 will have "coding agent policy" alongside "GitHub Enterprise policy."**

---

## 5. ANT stock — week 2: $81-88 range, Dec 15 unlock T-11 days {#5-ant-week2}

**What happened.** **ANT (Anthropic, NASDAQ)** spent the second trading week (Nov 30 - Dec 4) in a **$81-88 band**: Nov 25 low of $81.90 (CNBC Investing Club noted a "clunker" day), Nov 27 recovery to ~$92, Dec 2 close ~$88.30. [FourWeekMBA — "What's Next for Anthropic Stock: 9 Dates After $97.17"](https://fourweekmba.com/anthropic-stock-9-dates/) `[aggregator]` · [Capital & Compute — "When Does the Anthropic IPO Lockup Expire?"](https://capitalandcompute.net/blog/when-does-anthropic-ipo-lockup-expire/) `[analysis]` · [CryptoBriefing — "Anthropic's first major lock-up expiration arrives December 15"](https://cryptobriefing.com/anthropic-lock-up-expiration-december-15/) `[aggregator]` · [Parameter.io — "Is Anthropic ANT stock a buy before the Dec 15 lock up date"](https://parameter.io/is-anthropic-ant-stock-a-buy-before-the-dec-15-lock-up-date/) `[analysis]` · [TIKR — "Will Anthropic's Float Tripling by February Sink a Stock Already Below Its IPO Price?"](https://www.tikr.com/blog/will-anthropics-float-tripling-by-february-sink-a-stock-already-below-its-ipo-price) `[analysis]`

**The lockup disclosure.**
- Anthropic's S-1 sets **23 release dates** — not a single-day unlock.
- **Day 1: 315M employee shares** were already unlocked on IPO day.
- **Dec 15, 2026: ~303M-share tranche**, **~31% of IPO float**. (Early-employee tranche + certain institutional holders.)
- **Feb 15, 2027: next major tranche.**
- **May 2027: founder-cohort final unlock.**
- **~93% of outstanding shares still locked** today across 22 remaining release dates; last release Nov 18, 2027.
- **~$26B of strategic equity (Google, NVIDIA, AMD, Broadcom, Micron, Microsoft, TSMC) is *not* subject to lockup** — these can sell any time but are structurally long because they are also commercial partners.

**Why it matters — three lenses.**

- **Job.** **If you have an Anthropic offer on sign-table this month, Dec 15 is the compensation-package-recut date.** Negotiate RSU valuation against the **post-unlock treasury price**, not IPO price; brokerages now trade 180-day forwards on ANT. If you don't have an offer yet, **the next Anthropic hiring surge will be mid-Jan to mid-Feb**, after Q4 earnings guidance (projected Feb 2027) resets the comp bands.
- **Startup.** **The founder-diaspora announcement surge is still 60-90 days out** — founders can't sell until May 2027, so actual "left Anthropic to start X" announcements will cluster **early Jan 2027** (people who can sell Dec 15 + commit to launch in Q1) and **May-June 2027** (founder-cohort exits). **Time your pre-seed outreach for Feb-Apr 2027.**
- **Insight.** **ANT stock is a lockup clock for the next 6 months**, not a revenue multiple. Don't anchor on current price; anchor on post-first-earnings price (late Feb 2027), which is when the stock finally trades on fundamentals rather than supply.

→ Cross-link: thread starts [`2026-09-10`](../2026-09-10/01-big-lab-moves.md) → confidential S-1 → [`2026-11-14`](../2026-11-14/01-big-lab-moves.md) → roadshow → [`2026-12-01`](../2026-12-01/01-big-lab-moves.md) → public → [`2026-12-02` §3](../2026-12-02/01-big-lab-moves.md#3-ant-post-ipo-weekone) → today → **next update: Dec 15 unlock day**.

---

## 6. The AWS × Anthropic coopetition thesis — crystallized in 72 hours {#6-coopetition-thesis}

**What happened.** Three AWS announcements inside 72 hours completely reshape the hyperscaler-vs-frontier-lab relationship:
- **Dec 1 (Mon):** AWS AI Factories (on-prem Claude) + Shared Kiro Crew + Bedrock Gateway (cost attribution) + NVIDIA Vera Rubin GA + Project C2.
- **Dec 2 (Tue):** Claude Managed Agents for Bedrock GA + "Claude Code on Bedrock" marquee session + Nitro v7 disclosure.
- **Dec 3 (Wed):** Amazon Ergo + Trainium3SR + Trainium4 roadmap reveal + Ergo Turbo demos.

**The playbook pattern.**
1. **Deepen the frontier-lab partnership** (on-prem Claude + Managed Agents for Bedrock).
2. **Wrap the lab's tech in managed AWS services** (IAM-governed agent SKUs + Bedrock Gateway cost attribution).
3. **Ship your own model that competes directly** (Amazon Ergo, 65-85% cheaper, open-weights).

**Why it matters — three lenses.**

- **Job.** **"Hyperscaler + frontier-lab relationship fluency"** is now an interview filter, not a nice-to-have. The question "how would you choose between Claude on Bedrock, Amazon Ergo, and self-hosted open-weights for use case X?" will be asked in every FDE loop in Q1 2027. **Pre-stage the answer: Claude for quality-critical + regulated + customer-facing; Ergo for cost-critical + internal-tools + high-volume; self-hosted for data-residency-critical + modest-quality-tolerant.**
- **Startup.** **The hyperscaler-attached distribution channel is now a two-sided market** — you can sell through AWS Marketplace with **either** Claude-based **or** Ergo-based product, both paid through Bedrock billing, both benefit from Bedrock Gateway cost attribution, both inherit IAM governance. **Dual-model orchestration** (route to the cheapest model that passes the eval) is now a 1-weekend build, not a 1-quarter engineering project.
- **Insight.** **Frontier labs just lost pricing power on hyperscaler channels.** For the last 2 years, Claude/GPT could command premium pricing on Bedrock/Azure OpenAI because no credible first-party alternative existed. Ergo, Phi-6, and Gemini-on-GCP change that. **Inside 12 months, expect a 20-30% effective-price compression on hyperscaler-routed frontier inference** — the labs will either (a) match hyperscaler first-party pricing, (b) differentiate hard on quality where measurable, or (c) retreat to direct channels where branding dominates (Claude.ai, ChatGPT Plus).

---

## What to watch next week

| Date | Event | Why it matters |
|---|---|---|
| **Dec 5 (Fri)** | AWS re:Invent closes | Final-day keynote / recap videos — if anything AI-related wasn't shown in Day 1-3, it drops here. Watch for **AWS re:Invent-exclusive Bedrock tier** announcements. |
| **Dec 8-10** | Google Gemini 4 rumored window | Gemini 4 flagship model ship has been projected by Kavukcuoglu for before EOY. Watch blog.google and ai.google/discover for drops. |
| **Dec 15** | ANT first lockup tranche | ~303M shares (~31% IPO float) unlock. Expect 2-5% single-day move either direction. Form 4 insider-sale filings land 48-72h after. |
| **Dec 18-20** | Nasdaq 100 inclusion decision | Mid-to-late December. If included, +1-2% passive index demand on ANT over 5 trading days of effective date. |
| **Dec 31** | MSFT voluntary buyout last day | Final day for ~3,000 engineers to exit. LinkedIn "Started a new position" cluster hits ~Jan 10-20. |
