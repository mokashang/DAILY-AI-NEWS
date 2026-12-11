# 02 — New Emerging (2026-12-08)

Second-order stories: the Agent-IAM category view across vendors, Apple preparing an agent-distribution rail, Walmart's consumer-agent-commerce first mover, this week's model/tool releases, and AWS's direct shot at Microsoft 365 Copilot.

---

## 1. Agent IAM as a product category — the vendor landscape view {#1-agent-iam-category}

Started in [`01` §3](./01-big-lab-moves.md#3-agent-iam) (Salesforce + F5-Zenity + Akamai). Here's the vendor landscape as of Dec 8.

| Vendor | Position | Primitive shipped | Pricing posture |
|---|---|---|---|
| **Salesforce Agentforce** | SaaS platform | **Agent Identity GA (Dec 8)** + Agent Memory | Bundled in Agentforce; usage-metered |
| **F5 + Zenity** | App-delivery security | **Agent Security (acq Dec 3)** + Agent Inventory | F5 app-delivery tier add-on |
| **Akamai** | CDN + edge security | **Agent Security (Dec 5-7)** + 3rd-party inventory | Edge-security premium tier |
| **AWS Bedrock Managed Agents** | Hyperscaler | IAM role per agent (shipped Dec 2 via re:Invent) | Bedrock pay-per-invocation |
| **Palo Alto Networks** | Enterprise security | Not shipped yet; **AI-SASE roadmap in Q1 2027** | Enterprise security tier |
| **CrowdStrike** | Endpoint + identity | Not shipped yet; **Agent-identity integration with Falcon Identity rumored Q2 2027** | Falcon tier add-on |
| **Okta** | Identity | **"AI agent identity" roadmap announced Oct 2026, GA Q2 2027** | Workforce Identity Cloud add-on |
| **Anthropic Developer Platform** | Frontier lab | **No first-party Agent-Identity primitive yet** — Workspaces + scoped API keys are the current analog | Platform pricing |
| **OpenAI Platform** | Frontier lab | **No first-party Agent-Identity primitive yet** — Organization-scoped keys are current analog | Platform pricing |

**The read.** **Seven vendors sprinting toward the same primitive.** Frontier labs are **behind** on this specific feature — Anthropic and OpenAI both rely on workspace- or org-scoped API keys, which are coarser than per-agent credentials. **If one of the frontier labs ships a first-party Agent Identity primitive in Q1 2027, it reclaims the category; if not, the Agent-IAM category is owned by enterprise-adjacent vendors** (Salesforce + Okta + CrowdStrike + Palo Alto) by H2 2027.

**Why it matters — three lenses.**

- **Job.** **The frontier-lab-vs-enterprise-vendor race for Agent IAM is a specific Q1 2027 recruiting thesis.** Interview question you should prepare: "Which vendor wins Agent IAM — the frontier labs or the identity vendors?" Answer with the above table in your head: "Frontier labs win if they ship first-party Agent Identity by Q2 2027; enterprise identity vendors win by Q4 2027 default if they don't." That answer places you in the top 10% of candidates for any Agent-IAM-adjacent FDE / Solutions / Security-Eng screen.
- **Startup.** **The horizontal Agent-IAM pitch is closed.** Open wedges: (a) **cross-platform Agent-IAM bridge** (one identity layer across Anthropic Developer Platform + Bedrock Managed Agents + Salesforce Agentforce + Google Agentspace); (b) **Agent-IAM audit-evidence tool** (the Sentry for agent-IAM — ship audit-ready evidence packages to compliance); (c) **Agent-IAM for a vertical** (healthcare HIPAA-aligned agent identity, defense FedRAMP-aligned, finance SOC 2 + PCI-aligned).
- **Insight.** **Enterprise identity vendors have a 6-12 month advantage on this category because they already understand "how to sell IAM to CISOs."** The frontier labs understand models; they do not (yet) understand enterprise identity-vendor buying motions. **Prediction: Anthropic will partner with Okta / CyberArk / SailPoint rather than build in-house** — watch for a partnership announcement at the Jan Dreamforce-adjacent cycle or the Mar RSA Conference.

→ Thread forward from [`01` §3](./01-big-lab-moves.md#3-agent-iam). Next update when Anthropic or OpenAI ships their first-party answer, or at RSA 2027.

---

## 2. Apple explores "App Store for AI agents" — review in spring 2027 {#2-apple-agent-app-store}

**What happened.** Mark Gurman (Bloomberg, Dec 6, 2026) reported that Apple is in **internal discussions on an "App Store for AI agents"**, with third-party agent integrations potentially accepted for review in **spring 2027**. Gurman described Apple's current agent approach as a "**legacy approach**," signaling the SVP-level attention required to reclassify the strategy. [Bloomberg Law — "Apple Explores Incorporating AI Agents in App Store"](https://news.bloomberglaw.com/artificial-intelligence/apple-explores-incorporating-ai-agents-in-app-store-information) `[primary]` · [PhoneArena — "Apple discusses an 'App Store for AI agents'"](https://www.phonearena.com/news/apple-discusses-an-app-store-for-ai-agents-as-the-safest-path-past-siri-on-iphone-18-pro_id185388) `[aggregator]`

**Why this is bigger than it sounds.** Apple's App Store is **the dominant mobile-distribution rail for anything that touches a US consumer wallet**. If Apple formally accepts agent integrations by H2 2027, **every consumer-AI-agent startup gets a distribution path that doesn't go through OpenAI's Dots or Google's Gemini** — this is a potential Great Reset for consumer-agent distribution. The reference designs Gurman says Apple is studying: **ChatGPT Wallet (Dec 2 global rollout) + Meta's Muse personal-agent framework**.

**The regulatory tension.** EU Digital Markets Act (DMA) + the ongoing US v. Apple antitrust case constrain Apple's ability to self-prefer; opening an agent-distribution layer with Apple-first-agent default risks re-triggering regulator scrutiny. **Watch: whether Apple includes third-party agent frameworks as peer defaults (Anthropic Claude, OpenAI, Gemini, Meta Muse) from day one, or whether Siri + Apple Intelligence are the default and third parties are "sideloaded."**

**Why it matters — three lenses.**

- **Job.** **Apple iOS AI / Apple Intelligence hiring is still constrained** (most reqs are internal transfers, not new-grad), but **"iOS agent integration specialist"** is a titled Q2 2027 req watching for. If you have an iOS app + MCP skill + Shortcut experience, you're a target candidate the moment Apple opens third-party integration reviews.
- **Startup.** **Consumer-agent startup positioning in Q1 2027 should assume Apple opens the rail in H2 2027.** Build with that rail in mind: **(a) your agent must function as a standalone first** (because Apple's rail has gatekeeping); **(b) your agent should have an iOS Shortcut integration ready to ship** (because that becomes the native-distribution foothold once Apple opens review); **(c) your agent's privacy posture should match Apple's framing** (local-first where possible, on-device processing where possible). Seed VCs will price this strategy at a premium in Q1.
- **Insight.** **Apple is the last major distribution platform that hasn't officially taken a side on agent distribution.** Microsoft bet on OpenAI; Google bet on Gemini; Meta bet on Muse; Amazon bet on Bedrock + Anthropic. Apple's framing — "we'll review third-party agents on our platform" — is the only platform strategy that **preserves platform-level neutrality while monetizing via commission**. If Apple pulls this off, it reclaims AI-platform relevance it lost in 2024-25. **Prediction: WWDC 2027 (June) is the official announcement window.**

---

## 3. Walmart ships agent-authorized shopping {#3-walmart-agent-shopping}

**What happened.** On **Dec 7, 2026**, Walmart launched **agent-authorized shopping** — buyers can grant a scoped authorization to an AI agent to transact on their behalf. [AIAgentsDirectory Dec 7 brief](https://aiagentsdirectory.com/news/ai-agents-news-brief-december-7-2026) `[aggregator]`.

**Pattern recognition.** This is the **consumer mirror of the enterprise Agent-IAM pattern shipping this week** (§1). Where Salesforce ships per-agent identity for enterprise automation, Walmart ships per-agent scoped authorization for consumer purchasing. The primitive is the same: **"this agent, these actions, up to this spend, within this time window."**

**Reference competition.** Amazon's agent-shopping feature (shipped H1 2026, limited beta) remains gated to Prime; Shopify has agent-commerce primitives in developer-preview. **Walmart jumping to GA before Amazon's Prime-scoped GA is a competitive move**: Walmart is positioning as the open consumer agent-commerce rail vs Amazon's Prime-locked version.

**Why it matters — three lenses.**

- **Job.** Walmart Labs + Walmart Global Technology are hiring AI-commerce engineers through Q1 2027. Pair your Agent-IAM demo (from [`03` §3](./03-practical-skills-and-tools.md#3-ship-this-week)) with one Shopify or Stripe Checkout integration and you have the portfolio for an AI-commerce-engineer screen.
- **Startup.** **Consumer AI-shopping assistant startups now have a GA retail rail to build against (Walmart) in addition to the OpenAI Wallet rail ([`01` §5](./01-big-lab-moves.md#5-openai-dots)).** The wedge: build an **agent-shopping-assistant that targets a vertical** (college-dorm setup, moving-to-a-new-city, holiday-gift-budget) where the agent authorizes-and-transacts across Walmart + Amazon + Target. Horizontal "shop for me" is Amazon's lane; vertical-use-case wedges are open.
- **Insight.** **Agent commerce becomes a Q1 2027 F500-retailer talking point.** Target, Kroger, Costco, Home Depot will each ship agent-authorization features by H1 2027 or risk ceding the lane to Walmart + Amazon. **Watch for Kroger (Q1), Target (Q1), Costco (Q2)** as the follower cohort.

---

## 4. Model releases — GLM-5.4, Qwen4-35B-A3B, Mistral Vibe Slides + Workflows SDK v4 {#4-model-releases}

**This week's releases, with sources.**

- **GLM-5.4 GA on Amazon Bedrock (Dec 4, 2026).** "Loop Transformer" architecture — 28 layers of GLM-5 base reused across 2 iterations. Available across US + Global inference profiles. SOURCE: [implicator.ai week-of-Dec-5](https://www.implicator.ai/llm-meter-week-of-dec-5-2026/) `[aggregator]`
- **Qwen4-35B-A3B (Dec 4, 2026).** Next-gen Qwen release by Alibaba. SOURCE: [aireleasetracker.com](https://aireleasetracker.com/latest?x=1) `[aggregator]`
- **Mistral Vibe Slides + Workflows SDK v4 (Dec 3, 2026).** Vibe Slides is a slide-generation primitive (vs Anthropic Skills over MCP which is tooling-first); Workflows SDK v4 is a framework update. Mistral is also previewing **Crash Dynamics**, an industrial-physics open-weights model targeting January 2027 release. SOURCE: [implicator.ai week-of-Dec-5](https://www.implicator.ai/llm-meter-week-of-dec-5-2026/) `[aggregator]`
- **Kimi K3.1 Pro tokenizer patch (Dec 1, 2026, companion to Nov 25 fix).** Preparing self-host teams for K3 → K3.1 Pro migration. SOURCE: [implicator.ai](https://www.implicator.ai/llm-meter-week-of-dec-5-2026/) `[aggregator]`
- **xAI Grok 4.8 — not released** as of Dec 8. Grok 4.7 (September) remains the newest API model. Noted because recent weeks have seen expectations of a Grok 4.8 release the market has not materialized.
- **Gemini 4 — not released** as of Dec 8. Pre-training reported. Naming conventions ("Argon" vs "Neon/Carbon/Hydrogen") are unverified — treat with caution. [The Stack — "Google finally eases open the lid on Gemini 4 'Argon'"](https://www.thestack.technology/google-finally-eases-open-the-lid-on-gemini-4-argon/) `[secondary — treat cautiously]`

**The read.** **Open-weight + hyperscaler-managed inference cadence continues.** The gap-stability thesis from [`2026-12-02` §2](../2026-12-02/02-new-emerging.md#2-open-weight-frontier) holds: Chinese open-weight models sit ~5 points behind US closed-best, and this week's GLM-5.4 + Qwen4-35B-A3B releases **did not visibly close the gap** (both are architecture-level iterations, not capability-tier shifts).

**Why it matters — three lenses.**

- **Job.** **Familiarity with GLM-5.4 "Loop Transformer" is a strong signal in Q1 2027 Bedrock-shop interviews** (because Bedrock hosts it, and the architecture is novel enough to be interview-material). One-paragraph summary to memorize: "GLM-5.4 reuses 28 layers of GLM-5 base across 2 iterations, effectively doubling depth without doubling parameters. Trade-off: 2× inference latency for similar accuracy to a true 56-layer model. Interesting as a cost-optimized alternative where latency budget permits."
- **Startup.** **Mistral Workflows SDK v4 gives EU-based startups a sovereign-AI agent framework** (vs Anthropic's Developer Platform which is US-centric from a sovereignty perspective). If you're building in the EU, the SDK v4 release is worth a weekend eval.
- **Insight.** **No model-tier-shift release this week; the industry pause continues.** The frontier closed-model tier (Claude Fable 5.2, GPT-5, Gemini 3.x, Grok 4.7) has been stable since early October. This is the longest frontier-stable window of 2026. **Reading:** Q1 2027 is the expected next major release window (Anthropic cadence suggests a Fable refresh in Feb-Mar; Gemini 4 expected H1; GPT-6 under pre-training per rumor).

---

## 5. AWS Quick Docs/Sheets/Slides — a direct shot at Microsoft 365 Copilot {#5-aws-quick-docs}

**What happened.** AWS **shipped Quick Docs/Sheets/Slides** as AI-native productivity agents (Nov 30 announcement, Dec preview for Docs; Sheets + Slides in January 2027). Pricing: **Essentials $3/user/mo + $250 account fee; Pro $20; Enterprise $40**. [TechCrunch — "Amazon launches AI-native Docs, Sheets, and Slides" (Nov 30)](https://techcrunch.com/2026/11/30/amazon-launches-ai-native-docs-sheets-and-slides-to-challenge-microsoft-and-google/) `[secondary]` · [Computerworld](https://www.computerworld.com/?p=4255080) `[secondary]`

**The pricing attack.** Microsoft 365 Copilot is **$30/user/mo** ; Google Workspace Gemini is **$25/user/mo**. **AWS Quick Enterprise at $40 is positioned above both — this is not a price-undercut**. Instead, AWS Essentials at $3 + $250/account is a **per-seat-arbitrage**: for a 100-person company, Microsoft Copilot = $3,000/mo; AWS Quick Essentials = $300 + $250 = $550/mo. **~85% cost reduction for the price-sensitive mid-market.**

**The strategic read.** AWS is separating **"full AI-native productivity suite" (Pro / Enterprise)** from **"basic AI-augmented docs" (Essentials)** — the Essentials tier is the mid-market wedge, Pro/Enterprise go after Microsoft's current regulated-F500 base. **This is the opening move in the AI-productivity-suite price war that will dominate 2027.**

**Why it matters — three lenses.**

- **Job.** **"AWS Quick Docs integration engineer"** is a titled Q1 2027 req to watch at AWS ProServe + Big-4 AWS practices (Deloitte, Accenture, Slalom). If you have **Office365 / Google Workspace migration experience + Bedrock familiarity**, you're the target candidate profile for this req.
- **Startup.** **Vertical AI-productivity-startup pitches get harder in the price-sensitive mid-market segment where AWS is now $3/user.** Pivot: build vertical, domain-specific features that AWS Quick won't ship (legal-industry contract review, medical-documentation-adjacent, financial-services audit docs). AWS Essentials is table-stakes for general docs; vertical specialization is defensible.
- **Insight.** **AI-productivity pricing just entered its serious price-war phase.** Microsoft can cut Copilot price; Google can cut Workspace price; AWS can hold $3 because the AWS P&L model (bundle-and-gateway) tolerates it in a way Microsoft and Google's per-seat models don't. **Prediction: 2027 settles at $5-$10/user/mo for base AI-augmented productivity tiers across all three clouds**. If your startup pitches a $20/user "AI for productivity" SKU in Q1 2027, expect buyer pushback.

---

## 6. Weekly funding roundup (Dec 1–8) {#6-funding-roundup}

**Confirmed closes with sources:**

- **Cognition — $3B+ at $78B (Dec 3)**. Covered in [`01` §1](./01-big-lab-moves.md#1-cognition-78b).
- **F5 → Zenity acquisition ~$700M cash + retention (Dec 3)**. Covered in [`01` §3](./01-big-lab-moves.md#3-agent-iam). Agent-security M&A.
- **Aries Global — $500M growth round (Dec 1)**. Largest disclosed Dec round at writing; sector details thin in source snippets. SOURCE: [aifunding.me — December 2026 roundup](https://aifunding.me/roundups/december-2026) `[aggregator]`
- **Pangram, Gestala, Panthalassa, Baseten** — named in the Dec 4 TechStartups roundup as part of the Dec 1 cohort. Details thin. SOURCE: [TechStartups — Dec 4](https://techstartups.com/?p=141164) `[aggregator]`

**December month-to-date tally (per aifunding.me, Dec 8 cut):** ~9 AI rounds totaling ~$595M across 7 USD-disclosed deals; median $9M. **Reading:** the "later-stage, not new-company" pattern from [`2026-12-02` §3](../2026-12-02/02-new-emerging.md#3-funding-roundup) continues — Cognition $3B dominates a thin-headline month.

**Why it matters — insight only.** December is historically the weakest month for AI funding announcements (year-end holiday cadence + Q4 close) and this one is no different in volume. The disproportionate weight of **one $3B Cognition round** making up ~85% of the week's disclosed capital is the defining shape. **Expect January to flood with delayed-from-December announcements** — most notably ex-Anthropic founder-diaspora seed rounds that the Dec 15 unlock enables cash flow for.

→ Carry-forward thread from [`2026-12-02` §3](../2026-12-02/02-new-emerging.md#3-funding-roundup). Next update: Dec 15 unlock + any delayed-December announcements that cluster.

---

## 7. Carry-forward: open-weight gap stability {#7-open-weight-carry}

The Chinese-open-weight-to-US-closed-best gap remained ~5 points this week (Kimi K3 60, Qwen4-35B-A3B too new for the Index snapshot, closed-best 63 — unchanged from [`2026-12-02` §2](../2026-12-02/02-new-emerging.md#2-open-weight-frontier)). The Mistral Vibe Slides release is **not a frontier-tier shift**; it's a tooling-tier addition. **Thesis holds: gap stays at ~5 points through Q1 2027.** No action to take.
