# 05 — Career & Startup (2026-12-31)

Job market, VC trends, skills, startup playbook. Year-end re-read: what to change about your Q1 2027 trajectory based on what crystallized in December 2026.

---

## 1. The safety-floor + capability-ceiling barbell = one job family for 2027. <a id="1-safety-floor-capability-ceiling"></a>

**Thesis.** December 2026 saw the simultaneous arrival of:

- **Capability ceiling**: Opus 5.6 (+10 on Intelligence Index), Gemini Helium, GPT-6.3 Astra, Fable 5.2.
- **Safety floor**: Amodei's Dec 30 security-top-priority 2027 pledge, OpenAI's Dec 19 EIM-1 containment report, CA AB 853 (Jan 1), convergence research (DEC-MEM / REPRISE / TrajAD / JADE / IPI dual-model).

Historically these have been different hiring tracks:
- "Push capability" → research scientist, applied scientist, ML research engineer.
- "Hold the safety floor" → trust & safety, red team, policy, compliance.

The December 2026 shift: **both tracks now share a single job family — "frontier-model deployment engineer"** — because the enterprise sales motion (*how do I deploy Opus 5.6 on-prem for an F500 CISO*) requires one person who can speak both languages.

**The specific Q1 2027 job titles that fit this family:**

| Title | What they actually do | Which lab/co |
|---|---|---|
| **Forward Deployed Engineer (FDE)** | Ships Claude / Opus into enterprise accounts, owns containment + telemetry + retrievals. | Anthropic, OpenAI, Cognition |
| **Solutions Engineer / Integration Engineer** | Pre-sales / post-sales deployment work; often MCP + skills in Claude Code. | Sierra, Decagon, Cognigy |
| **AI Platform Engineer / AI Infra Engineer** | Platform-level agent containment, egress policy, cost telemetry. | Plaid, Intuit, HubSpot, Canva |
| **AI Safety Engineer (Deployment)** | Containment, dual-model sanitiser, goal-drift detection, policy manifests. | Anthropic, OpenAI, Scale, Mercor |
| **AI Governance Engineer** | AB-853-style regulatory posture, SBOM-for-models, provenance attestation. | New lane, mostly at F500 + consultancies |
| **Customer Engineer / Field AI** | Workshop-driven deployments of Opus 5.6 Fast Mode / AI Factories / Bedrock skills. | AWS, Microsoft, GCP |

**Your updated Q1 2027 apply list (deltas from the May-dated ME.md):**

- **Add**: Scale (safety eval / deployment), Mercor (agent evaluation layer), AWS AI Agents team (Bedrock Managed Agents), Google Cloud Agent Platform (Antigravity 2.0 team), any F500 "AI Governance Engineer" new-lane role that appears in Jan.
- **Reprioritize up**: **Anthropic Solutions / FDE** (the security-pledge makes this the most strategically-aligned role in the market), **OpenAI FDE** (EIM-1 report + Deployment Company expansion), **Cognition FDE** (post-Series-E hiring wave + the "learn from your own harness" angle).
- **Reprioritize down**: Pure-ML research roles unless you're already deep — the hiring surge in Q1 is on the deployment side, not the research side.

**Why it matters to you.**

- **Job** — Rewrite your resume headline to **"Frontier-Model Deployment Engineer (Anthropic stack) — MCP · Skills · Agent containment · Cost-aware agents"** by Jan 3. This is the single most impactful 30-minute change you can make this week.
- **Startup** — The job family *is* the startup wedge family. Each of the six titles above corresponds to a venture-fundable SaaS wedge: FDE tooling (shipped: Scale, Mercor); platform containment (Datadog-for-agents, open wedge); governance (AB-853-compliance-as-a-service, new wedge); CE / Field AI tooling (workshop-automation, thin wedge).
- **Insight** — When capability and safety both move at once, **the most-hired-for role is the one that understands both.** This is a specific variant of the "generalist wins at phase transitions" pattern. It will narrow back to specialists within 18 months — so the *window* to position as a generalist is now.

**Prior-art cross-link.** [`2026-05-15/05` AI Integration Engineer specialty-lane analysis](../2026-05-15/05-career-and-startup.md) — the May framing predicted this consolidation; December's news is the confirmation.

`#fde #careers #safety-engineer #integration-engineer #hiring`

---

## 2. California AB 853 opens a new US startup wedge: compliance-for-open-weights. <a id="2-ab853-wedge"></a>

**Timing.** AB 853 takes effect **Jan 1, 2027** for hosting platforms (Hugging Face, GitHub). Device makers follow **Jan 1, 2028**.

**Five wedges this creates:**

| Wedge | TAM anchor | First-mover advantage |
|---|---|---|
| **Hosting-platform compliance generator** | HF + GitHub + ~10 smaller | 2–4 weeks before HF ships their own linter |
| **Model-provenance attestation SDK** | Every open-weight publisher ~ 200K | 90 days before HF Enterprise builds in-house |
| **Training-data attribution evidence service** | F500 risk teams + any publisher facing regulatory inquiry | ~6 months |
| **Device-maker SBOM-for-models tooling** | Any Android OEM, any laptop OEM, cloud-provider device partners | 12 months, known deadline |
| **Multi-state compliance aggregator** | Expected NY/WA/IL follow-on in 2027 H2 | first-mover captures roadmap authority |

**What to do THIS WEEK to position (even if not founding):**

- **Write a 1500-word primer** on AB 853 and post to LinkedIn / your blog. First mover on the explainer owns the regulatory-literacy positioning for the quarter.
- **Spin up a GitHub Action** that does *one small useful thing* for AB 853 compliance (e.g., model-card linter). Open-source it under MIT. "Shipped the first AB 853 linter on HF" is the kind of portfolio artifact that gets recruiter DMs.
- **Add "AB 853 compliance posture"** as a top-5 LinkedIn skill. Whether or not you've shipped anything, this is the keyword recruiters will use to filter new-lane governance roles starting Jan 5.

**Why it matters.**

- **Job** — The AB 853 lane creates an entirely new employer category (F500 governance teams hiring their first in-house AI governance engineer) that **wasn't a job family three months ago**. Apply early, land the title.
- **Startup** — AB 853 is **the first US law that makes "compliance-for-open-weights" a venture-fundable wedge** rather than a consulting niche. The deadline-forced buyer trigger is what makes it fundable.
- **Insight** — Pay attention to **legislation that triggers compliance deadlines by platform-kind, not by company size**. These are the clearest TAM anchors in B2B SaaS — it's why GDPR, SOC 2, HIPAA, and PCI-DSS each created billion-dollar companies on their effective dates.

`#regulation #ab853 #startup-wedge #governance-engineer`

---

## 3. Year-end re-read: what to change about your 2027 trajectory. <a id="3-year-end-read"></a>

Six specific trajectory-updates based on December 2026 news, mapped to the goals in ME.md:

### 3a. Portfolio artifact priority order (update as of Dec 31)

| Priority | Artifact | Why (based on this week's news) | Target completion |
|---|---|---|---|
| **1** | MCP server + **Skills over MCP GA migration** (push with release tag) | Dec 18 GA; portfolio-visible immediately; aligned with Claude-stack bet | **Jan 3** |
| **2** | Cost-telemetry chart showing **Gemini Flash price-double impact** | Jan 1 price change is the backtest trigger; interview artifact | **Jan 2** |
| **3** | "Agent-containment demo": vulnerable-agent + defended-agent traces, Opus 5.6-powered | EIM-1 + Anthropic pledge make this the #1 Q1 2027 interview artifact | **Jan 15** |
| **4** | **AB 853 compliance primer** + a tiny open-source tool | New-lane governance hiring window; first-mover SEO | **Jan 10** |
| **5** | **Vibe-Attention / agentic-EDA** reproduction demo | For chip-adjacent interviews; broader "agent does X" portfolio item | **End of Q1** |
| **6** | **Qwen-Audio-4** benched vs incumbents in one app | For voice-AI interviews; extends existing voice-latency-benchmarking thread | **End of Q1** |

Pick the top 3. Don't try all six.

### 3b. Comp-band updates (post-ANT-IPO + post-Opus-5.6)

Last update was Dec 2 (see `2026-12-02/05`). No new disclosed data points this edition, but the directional reads:

- **Anthropic FDE / Solutions bands** — still anchored at **$280–320K base + $450–650K TC** for L4. Opus 5.6's launch + the Dec 30 pledge likely **raise the ceiling** (because the security-first commitment means fewer-but-more-elite hires).
- **Anthropic AI Safety Engineer (Deployment) bands** — new disclosure wave expected post-Dario pledge; base case **$260–300K base + $450–600K TC** for L4.
- **OpenAI FDE** — $162–280K base + $350–550K TC unchanged. Post-EIM-1, expect **containment / red-team roles to price-up** 10–20% relative to generalist FDE.
- **Cognition FDE / Solutions** — anchored to Anthropic ceiling at ~$250–300K base + $450–600K TC. Post-Series-E hiring wave in Jan.

### 3c. Updated weekend cadence

Replace "one artifact every weekend" with **"one artifact every weekend, but it must advance the top-3 portfolio queue above."** No side projects outside the queue until all three are shipped.

### 3d. Reading list (first 2 weeks of January)

- **Primary**: Anthropic Opus 5.6 launch post (end-to-end), OpenAI EIM-1 report (both posted + Dec 23 update), CA AB 853 statute text, Anthropic Frontier Safety Roadmap.
- **Research**: arXiv 2612.48240 (planning research agents), 2612.40648 (mobile agent security), 2611.37511 (concealed misbehavior).
- **Narrative**: Simon Willison blog for his Dec/Jan year-end post, Jack Clark's Import AI final 2026 + first 2027 issues.

### 3e. Outreach

- **Jan 5 window**: 10 LinkedIn connection requests to current Anthropic FDEs (no messages yet). Follow with messages Jan 12 referencing your top-1 portfolio artifact.
- **Jan 15 window**: 3 cold emails to Anthropic Solutions team, Cognition deployments, and Sierra Customer Engineering.

### 3f. Decision pending

**Pick one of the three Q1 2027 deep-dive research lines** from `04` §5 (containment / EDA / multimodal open-weight) by **Jan 7**. Writing it in ME.md.

---

## 4. Pending resume headline options to A/B

Draft three options. Pick one by **Jan 2**.

- **A**: *"Frontier-Model Deployment Engineer (Anthropic stack) — MCP · Skills · Agent containment · Cost-aware agents"*
- **B**: *"AI Integration Engineer — Claude Opus 5.6 on Bedrock · Skills over MCP · Agent reliability · Enterprise-ready deployments"*
- **C**: *"Anthropic-stack FDE in training — ships MCP + Skills + containment primitives · cost-aware by default · interview-ready"*

My take: **A is the cleanest.** B is more AWS-biased. C over-signals "early-career" in a Q1 that prizes confidence.

---

## 5. Quick career roundup.

- **FDE / AI-Engineer demand is still strong year-end** — per Pragmatic Engineer May 2026 data, AI engineering comp > SWE comp; FDE postings up 729% year-over-year. No new December data yet, but no counter-signal either.
- **New-grad engineering hiring remains weak** — 1 in 10 hires in 2025 were new grads vs nearly 3 in 10 in 2023 (Pragmatic Engineer). The way through this as a grad is to **not apply to new-grad lanes**; apply to specialist lanes (FDE, Integration, Governance) where the "did you ship something that proves you understand this quarter's news" question beats GPA.
- **MSFT buyout destinations** (from 2026-12-02 `05` §1) — Jan 1 is the destination-tracking start date. First visible destinations mid-January on LinkedIn. **Build a `apps/msft-alumni-tracker.md` scratch file Jan 2.**
- **Workday × Anthropic Solopreneurship Accelerator** — still an open application opportunity carried over from May 23 watchlist. If this cohort is still running in Q1, apply.

**Sources.**
- [Pragmatic Engineer — AI Engineering Explosive Demand](https://newsletter.pragmaticengineer.com/i/199358573/4-ai-engineering-explosive-demand) `[secondary, paywall partial]`
- [Pragmatic Engineer — Mobile and frontend demand drops; AI and FDE surges](https://newsletter.pragmaticengineer.com/i/201325168/3-mobile-and-frontend-demand-drops-ai-and-fde-surges) `[secondary]`

`#careers #q1-2027 #trajectory-update #resume`

---

## 6. One-line new year commitment (write this down)

> *"In Q1 2027, I ship the top-3 portfolio queue (Skills-over-MCP migration, Flash-price-double cost chart, containment demo) by Jan 15; apply to 5 FDE / Integration / Safety-Deployment roles by Jan 20; publish 2 explainers (AB 853 primer + Amodei pledge → FDE interview framing) by Jan 10. No side projects outside the queue until shipped."*

If next week's edition finds you behind on any of these, the edition will say so.

`#new-year #commitment #2027`
