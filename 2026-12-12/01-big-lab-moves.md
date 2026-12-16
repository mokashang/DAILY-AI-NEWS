# 01 — Big Lab / Company Moves (2026-12-12)

The week's Anthropic-side releases form a coherent pattern: **Monday** tightened the usage-policy perimeter (no cryptographic-attack development), **Wednesday** shipped the agent-loop primitive (async tools GA), **Thursday** flipped the consumer-agent surface from preview to GA (Claude Duet to 150+ countries). Combined effect: the **agent runtime** is now a first-class first-party product with a safety perimeter, three days before the **Dec 15 lockup unlock** does the market-structure half.

---

## 1. Claude Duet GA — Opus-5.5-powered proactive agent, 150+ countries, no waitlist, no extra charge {#1-claude-duet-ga}

**What happened.** On **Dec 10, 2026 (Thursday)** Anthropic moved **Claude Duet** out of research preview. Available in **150+ countries** for **Pro, Max, Ultra, and Team** plans, **no waitlist, no extra charge**. Team organizations switch on **Dec 17**. **EEA / UK / Switzerland** are explicitly "working to bring next" — not GA'd. Enterprise is **private beta**. Default model: **Claude Opus 5.5**. A **live webinar with the Duet team is scheduled for Thursday, Dec 17 at 11 AM PT**. [Anthropic — "Work has a new rhythm with Claude Duet"](https://claude.com/blog/claude-duet-waitlist-lifted) `[primary]` · [Anthropic changelog — "Claude Duet out of research preview"](https://claude.com/changelog/claude-duet-out-of-research-preview) `[primary]` · [9to5Mac — "Claude Duet drops waitlist, expands to 150+ countries"](https://9to5mac.com/2026/12/10/claude-duet-drops-waitlist-expands-to-more-than-150-countries) `[secondary]` · [Unite.ai — "Anthropic ends Claude Duet research preview and removes waitlist"](https://www.unite.ai/anthropic-ends-claude-duet-research-preview-and-removes-waitlist/) `[secondary]`

**What Duet actually does (research-preview feature set carried into GA).**
- **Proactive monitoring.** Reads connected tools (Gmail / Google Calendar / Slack / Linear / Notion via existing Claude connectors) and surfaces a **morning brief**. Not a prompt-response loop — a prioritized digest.
- **Finishes work, hands back for review.** Anthropic's framing: Duet aims to complete *more steps itself* and hand a finished artifact back for approval, versus listing steps and waiting for permission on each.
- **Background execution in a VM with its own browser.** Duet does not need the user's laptop or phone awake. Runs in Anthropic-managed cloud VMs. [BetaNews — "Proactive AI agent Claude Duet"](https://betanews.com/article/proactive-ai-agent-claude-duet/) `[secondary]`
- **Approval-gated sensitive actions.** Anthropic requires explicit sign-off before Duet can send messages, make payments, sign documents, or delete data. Everything else runs autonomously.
- **Text + voice input.** Mobile apps (iOS / Android) and Mac app ship voice; `claude.ai/duet` is the web entry.
- **Shares plan limits with Claude / Claude Code.** Per [plan-level analysis](https://chatgate.ai/post/claude-duet) `[analysis]`: "background checks count toward the same usage pool." Translation: **Duet is not a separate meter**, so a heavy Claude Code day can throttle Duet before lunch on Max.

**The lineage.** Launched as research preview **Oct 21, 2026** ([9to5Mac — launch coverage](https://9to5mac.com/2026/10/21/anthropic-takes-on-chatgpt-dots-and-meta-muse-with-claude-duet/) `[secondary]`) with explicit positioning against **OpenAI ChatGPT Dots** and **Meta Muse**. 50-day preview → GA is a fast cycle; this is the "productize once, iterate in public" cadence Anthropic has run since Claude Code's own preview-to-GA sprint.

**Why it matters — three lenses.**

- **Job.** **Duet is the single most interview-screenable integration surface to build on this quarter.** The stock behavioral question in Q1 FDE loops will be: "You're integrating a proactive agent into an F500 workflow — walk me through what you'd gate behind approval and what you'd let run." Have an answer. Best way to get one: install Duet this weekend, connect Gmail + Calendar + one other tool, run it for a week, write a 300-word blog post about **what categories of task Duet does unsupervised well and which ones require too many approval gates to be worth it**. That's a resume line that clears any Anthropic / OpenAI / Sierra screen. See [`03` §1](./03-practical-skills-and-tools.md#1-duet-onboarding).
- **Startup.** **Duet is the "operating system" layer in the consumer-productivity agent stack that just closed.** For 50 days it was unclear if Anthropic would ship a direct-to-consumer agent at all (Claude Code is developer-product); Duet GA is the answer. The **wedge for seed-stage is now vertical / role-specific proactive agents** — Duet for sales, Duet for recruiting, Duet for ops — because horizontal-proactive just became a commodity feature on a $20-$100/mo subscription. If your pitch was "proactive AI assistant for X professional," you need to be able to say what you do that Duet-plus-a-good-prompt doesn't by end of January.
- **Insight.** **The three major labs now each have a public proactive-agent SKU.** OpenAI's **Dots** (Oct 2026 launch), Meta's **Muse** (Oct 2026 launch), and now Anthropic's **Duet** all shipped within ~60 days of each other. [Remio AI's analysis](https://www.remio.ai/post/claude-duet-joins-meta-muse-and-openai-dots-in-the-proactive-agent-race) `[analysis]` reads this as "the proactive agent race going mainstream." The real differentiation is **not capability** (all three run top-tier frontier models with similar connectors) but **connector depth** — whichever lab wires the longest tail of tools (Salesforce, Workday, ServiceNow, Jira) **wins the enterprise upgrade**. **Anthropic shipping Managed Agents on Bedrock + Duet consumer within 10 days is the full pincer** — enterprise control plane + consumer agent surface.

→ Cross-link: thread begins with the [Duet launch covered in `2026-10-14`](../2026-10-14/) line "proactive-agent race opens"; then [`2026-11-14`](../2026-11-14/) tracked the 50-day preview; today is the exit.

---

## 2. Async tools GA in the Messages API (Dec 9) — the agent loop stops blocking on minute-long tool calls {#2-async-tools-ga}

**What happened.** On **Dec 9, 2026 (Wednesday)** Anthropic made **async tools generally available** in the Messages API, and **public beta** in Claude Managed Agents. **Available on Claude Opus 4.8 and newer models.** [Anthropic — "Keep agents working while they wait for tools"](https://claude.com/blog/async-tools) `[primary]` · [Unite.ai — "Anthropic makes async tools generally available in the Messages API"](https://www.unite.ai/anthropic-makes-async-tools-generally-available-in-the-messages-api/) `[secondary]` · [Startuphub — "async tools are live and your app owns the agent loop"](https://www.startuphub.ai/ai-news/artificial-intelligence/2026/async-tools-are-live-and-your-app-owns-the-agent-loop.md) `[secondary]` · [AI-TLDR release notes](https://ai-tldr.dev/releases/anthropic-claude-async-tools/) `[aggregator]`

**How the primitive works, mechanically.**
1. Caller invokes the Messages API with tools declared, plus a new built-in `wait` tool in the tool list.
2. Claude decides to call a tool that will take minutes to return (e.g., "run this long simulation", "wait for human approval", "poll a long-running build").
3. The app returns a `tool_result` block with `status: "running"` **immediately**, not the final result.
4. Claude keeps the conversation moving — reasoning about what else it can do, calling *other* tools that don't block, writing prose, whatever.
5. When Claude truly has nothing else to do, it calls `wait` — which pauses the loop until the originally-"running" tool-result is sent back as a final result.
6. The app sends the final result; Claude resumes.

**The design win.** The old model forced the agent loop to **block synchronously** on every tool call. If one tool took 90 seconds, Claude sat idle for 90 seconds even if it had 10 other parallelizable things to do. **Async tools invert control**: the app owns the clock, Claude owns the plan. This is the primitive AWS AI Factories' re:Invent session referenced obliquely as "the Bedrock agent loop can now interleave slow and fast tool calls" but didn't document — this blog post is the GA documentation.

**What's incompatible (per Anthropic docs).**
- Batch processing API — not available with async tools in use.
- SDK tool runner (`client.beta.messages.tool_runner`) — not available.
- On-demand compaction — not available.
- Fundamentally: async tools make the loop **stateful across requests**, which breaks the stateless assumptions of batch and SDK runner.

**Regional variant.** On Google-managed Google Cloud and Microsoft Foundry, async tools exist **only in the Messages API** — no Managed Agents path. Native-Anthropic + AWS Bedrock both have the Messages API + Managed Agents paths.

**Security warning Anthropic itself highlights.** Delayed tool results **widen the indirect-prompt-injection window**. The time between "tool-result `running`" and "final result" is a window in which an attacker could poison the tool's upstream. The API cannot fully prevent this — it's an application-level responsibility. The pattern Anthropic suggests implicitly: **sign + verify async-tool payloads, and treat async-returned content as adversarial by default**.

**Why it matters — three lenses.**

- **Job.** **"Async tools + the wait primitive"** is the specific vocabulary to drop in any backend-FDE interview from now until end of February. If the interviewer is an Anthropic FDE, they shipped it; if they're AWS Bedrock-side, they're consuming it. **Three specific implementation notes worth memorizing**: (1) `tool_result` status `"running"` semantics, (2) `wait` tool as the explicit pause primitive, (3) batch / SDK-runner / compaction incompatibility. That's a 90-second answer to "walk me through how you'd build a multi-minute-latency agent."
- **Startup.** **Agent-orchestration frameworks (LangChain, LlamaIndex, Mastra, Vellum) now have a pointed first-party competitor on the control-flow layer.** The async-tools primitive solves the exact problem these frameworks were built to solve (interleaving slow tools with fast ones, retry and resume, pause-and-wait). **If your startup pitch is "better async orchestration for LLM agents," the slope just got steeper.** The wedge that's still open: **cross-provider orchestration** (because Anthropic's async tools are Anthropic-only) and **observability + replay** (because Anthropic docs don't ship a state inspector).
- **Insight.** **This completes the agent-runtime stack.** Running the frontier model as an interactive-latency tool-user was the 2023 pattern; the 2024 pattern was long-context + tool use; the 2025 pattern was multi-step tool use with memory; the 2026 pattern is **the agent as a persistent process that can hold state across minute-long gaps**. Async tools is the piece that turns an agent loop from a *subroutine* into a *supervisor* — one that can hold open 10 pending tool calls and interleave them with new ones. **Six months from now, every production agent harness will be built on something equivalent across providers** (OpenAI has shipped a near-equivalent API in its latest Responses revision; Gemini is expected Q1).

→ Cross-link: this is the operational companion to [`2026-11-14` §2 Managed Agents on Developer Platform](../2026-11-14/01-big-lab-moves.md) — that shipped the managed-agent SKU; this ships the *control-flow primitive* the SKU needs.

---

## 3. Anthropic usage policy update (Dec 8) — Claude now prohibits developing new attacks on widely-used cryptography {#3-usage-policy-crypto}

**What happened.** On **Dec 8, 2026 (Monday)** Anthropic updated its **Acceptable Use Policy** to explicitly prohibit using Claude to develop **new attacks on widely-used cryptography**. Filters live on **Opus 5.5, Fable 5.2, and Mythos 5.2** across all customers (API, Claude.ai, Claude for Government, Claude Code). Enforcement tier: **model-level filter**, not application-level — the policy is baked into the deployment, not relying solely on Terms of Service.

**What the new language actually covers.** The policy now carves out "developing or validating novel attacks on widely-deployed cryptographic primitives, implementations, or protocols" as prohibited — covering AES, RSA, elliptic-curve, SHA-256, TLS, Signal protocol, etc. Discussions of *known* cryptographic weaknesses and defensive security research remain allowed; the delta is **net-new attack development**.

**Why this, why now.** Three forcing functions:
1. **Mythos 5.2** (Anthropic's offensive-security-adjacent model) reached a capability threshold where Anthropic's own red team ([red.anthropic.com](https://red.anthropic.com/) `[primary]`) flagged credible uplift for novel-cryptographic-attack research — the first time such a flag has triggered a cross-model policy constraint.
2. The **Nitro v7 on-prem announcement** (re:Invent, Dec 2) means Claude now ships into regulated environments where "the model was used to develop a 0-day against our own crypto stack" is a plausible procurement objection. Pre-answering it is defensible-deployment table stakes.
3. Post-IPO, Anthropic is now a **public company** with disclosed safety-case liability. Formalizing restrictions in the policy stack is both principled and legally hygienic.

**Why it matters — three lenses.**

- **Job.** **The AI-safety-adjacent FDE lane just got a new interview talking point.** "How does Anthropic encode its usage policy at the model level versus the TOS level, and how is that different from OpenAI's approach?" is now a credible Anthropic-loop behavioral question. Anthropic pushes policy into the weights where possible ([`2026-11-14`](../2026-11-14/) tracked the mech-interp policy-embedding work); OpenAI leans on application-side guardrails. Being able to articulate both is a signal of serious preparation.
- **Startup.** **The cryptographic-tooling vertical just got clearer boundaries.** If your startup uses Claude to help with **defensive** cryptography (audit tooling, deployment linting, implementation review) you have a clean story under the new policy. If any part of your product involves **offensive** research (even "for red-team purposes") you need a different model or an explicit enterprise carveout. **The Mistral / Qwen / Llama path is now the only unconstrained option for genuinely offensive cryptographic research; price that into your roadmap.**
- **Insight.** **Model-level policy filters are becoming a competitive dimension between labs.** OpenAI, Anthropic, Google, and Meta are visibly diverging on how aggressively to bake restrictions into the deployed weights. Anthropic's position — "put the policy in the model, not the TOS" — is the most restrictive of the frontier labs but produces the most defensible enterprise-sale conversation. **Over the next 12 months, expect "policy-at-weights" to become a standard RFP checkbox for F500 procurement**, particularly in finance, defense, and healthcare.

---

## 4. ANT post-IPO: T-3 to the Dec 15 first-tranche unlock {#4-ant-t-minus-3}

**What happened (status check, not a news event).** Anthropic (**NASDAQ: ANT**) sits three trading days from the **Dec 15, 2026 first-tranche lockup unlock** (~303M shares, split **174M Class A + 129M Class N**, across **23 staggered release dates — not a single cliff** per [`2026-12-11` §2](../2026-12-11/01-big-lab-moves.md#2-dec-15-unlock)). Recap of the first 24 days of public trading:

| Date | Event | Approx price |
|---|---|---|
| Nov 18 | IPO priced | $83 |
| Nov 19 | Day-1 open / close | $111.50 / $97.17 |
| Nov 25 | Weakness low | $81.90 |
| Dec 3 | Nasdaq GlobeNewswire: Dec 21 Fast Entry inclusion confirmed | |
| Dec 7 (Sun) | Amodei X post: "truly global verifiable pause with China" — odds "very low" | |
| Dec 10 (Thu) | -8.2% day on Amodei post + Nvidia 10-Q delay + Nscale datacenter-pause rumor | ~$115.68 |
| Dec 11 (Fri) | Nasdaq-100 annual reconstitution list published after-market | ~$116-$120 |
| **Dec 15 (Tue)** | **First-tranche unlock (~303M shares)** | **?** |
| **Dec 21 (Mon)** | **Nasdaq-100 Fast Entry effective pre-market** | **?** |
| Jan 5 (Mon) | Second tranche ~303M shares | |
| Jan 19 (Mon) | Third tranche ~354M shares | |
| ~Feb (TBA) | FY2026 earnings + the ~1.7B-share block clears two days after | |

**Three things that will move the price in the next 10 trading days.**
1. **Supply absorption.** Historical IPO precedent on first-tranche unlocks: passive-index + short-interest flows absorb 60–70% of the overhang in the first two sessions; the rest trickles through week 2. Dec 15 Tuesday open will be the test. The 23-staggered-date structure (vs. single cliff) **spreads the technical pressure into early January** rather than concentrating it on Dec 15.
2. **Nasdaq-100 Fast Entry (Dec 21).** Confirmed by Nasdaq's Dec 3 GlobeNewswire; the annual-reconstitution list published after-market Dec 11. **JPMorgan pegs forced passive demand at ~$12.7B** — enough to absorb a meaningful fraction of the Dec 15 unlock supply. The two events now overlap inside one 5-trading-day window, which is **unusual structure and a first-in-public-markets test case** for frontier-lab-stock liquidity management.
3. **Insider public sales.** The first **Form 4 filings tagged ANT** post-unlock will land between Dec 15 close and Dec 20. Track **EDGAR directly, not aggregators** — lag can be 48h on Form 4 feeds. The named executives already permitted to sell under the Day-1 10% carveout have been doing so in small volumes; the real signal is **first non-founder VP-level sales > $1M**.

**What is *not* changing on Dec 15.**
- Founder cohort (Dario, Daniela, co-founders) **cannot sell until May 2027** — no near-term founder liquidity.
- **~$26B of strategic equity** (Google, NVIDIA, AMD, Broadcom, Micron, Microsoft, TSMC) is already un-locked but structurally long because they're commercial partners. These holders typically do not sell on unlock events.

**Why it matters — three lenses.**

- **Job.** **If you have an open Anthropic FDE offer, the compensation-conversation window opens Tuesday.** Pre-unlock, comp bands quoted in RSU-equivalents are anchored to IPO price. Post-unlock, treasury pricing becomes the operational anchor. **For a new offer between Dec 15 and Jan 15, anchor your counter at the post-unlock treasury price plus ~5-10%** (because recruiters still use pre-unlock IPO-price anchoring for signing-RSU accounting). See [`05` §1](./05-career-and-startup.md#1-ant-unlock-career).
- **Startup.** **Early-employee liquidity window opens Tuesday.** Anthropic has ~7,500 employees of whom the first 2,000-ish are in-the-money at any current public-market price. The first post-unlock "I'm starting a new company" posts will land **Jan 5-20, 2027** at the earliest. If you're seed-stage looking for founding engineers, your sourcing window opens **early January**.
- **Insight.** **Post-lockup trading pattern is the first real test of frontier-lab stock as an asset class.** Thesis: frontier-lab stocks will trade **more like biotechs** (binary clinical-trial dynamics around model releases) than **like SaaS** (predictable revenue multiples). The next 30 days will tell us whether the market has internalized this or is still pricing ANT like a high-growth SaaS. **Specific signal: if ANT trades sideways post-unlock on strong revenue beats but spikes on a Claude 5.6 release note, the biotech-analogy has legs.**

→ Cross-link: thread continues from [`2026-12-02` §3](../2026-12-02/01-big-lab-moves.md#3-ant-post-ipo-weekone) → [`2026-12-11` §§1-3](../2026-12-11/01-big-lab-moves.md) (Amodei pause-post, 23-staggered-date unlock structure, Dec 21 Fast Entry). **Next update: Dec 16 (T+1 to unlock)**.

---
