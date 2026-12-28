# 02 — New / Emerging (2026-12-12)

What's new that matters this week, outside the big-lab control plane: **three AI-adjacent mega-rounds** (Overland AI, Aikido, Cognition+Baseten) that collectively show the shape of the "post-foundation-model" layer, and the **proactive-agent category** going from one-horse (Duet in preview) to three (Duet GA + Dots + Muse). Taken together: capital is moving to the application layer *and* the security + infra layer, with the model-layer round-count flat.

---

## 1. Overland AI — $360M Series B at $1.5B, Benchmark + Paradigm + NEA (Dec 8) {#1-overland-ai}

**What happened.** Seattle-based **Overland AI** raised a **$360M Series B** at a **$1.5B valuation** on **Dec 8, 2026**. Round led by **Benchmark**, joined by **Paradigm, NEA, Sands Capital, Manhattan Venture Partners**, and existing investors. [TechStartups — Dec 9 roundup](https://techstartups.com/2026/12/04/startup-funding-news-today-december-4-2026-cognition-baseten-gestala-pangram-panthalassa-more) `[aggregator]` · [AI Funding — Dec 2026 roundup](https://aifunding.me/roundups/december-2026) `[aggregator]`

**What Overland does.** Autonomous off-road ground vehicles for defense, mining, logistics. **Foundation-model-driven perception + policy stack trained on physical-world data**, deployed on retrofit-and-bolt-on hardware for existing commercial vehicles. **Not a self-driving-cars-for-highway play** — the wedge is "the terrain where Waymo-grade LiDAR is impractical."

**The round structure is what matters.** Benchmark + Paradigm + NEA is the "both West Coast consumer VC and East Coast growth" pattern we saw with Scale AI's Series E. **The implication: defense-adjacent AI startups are now being funded like consumer tech**, not like traditional defense primes. Shield AI's $2B at $28.8B ([`2026-12-01`](../2026-12-01/)) and Overland's $1.5B are both inside the first 12 months of post-Anthropic-IPO comp-style rounds for the "AI applied to physical systems" category.

**Why it matters — three lenses.**

- **Job.** **Defense-AI as a hiring lane matured this quarter.** Overland + Shield + Anduril + Palantir all have listed FDE-equivalents at $240-320K TC for L3-L4 grads with ML or robotics background. The security-clearance lane has lower competition than the frontier-lab lane because fewer new grads tolerate the clearance process. **If you have (or are willing to start) a Public Trust / Secret clearance process, the Shield / Overland / Anduril applied-research lane is the under-crowded path to $250K+ TC for new grad CS.**
- **Startup.** **The "foundation-model-on-physical-sensors" layer is an open category.** Overland is well-funded but narrowly-vertical (ground vehicles). The adjacent categories — maritime autonomy, warehouse robotics, agricultural equipment autonomy — have no $1B+ winners yet. **Seed-stage pitch that works in Q1 2027: "Overland's thesis applied to \<vertical with existing hardware ecosystem\>."** The hard part is the bootstrap data; the soft part is the compute budget (which is now cheap on Bedrock + Trainium).
- **Insight.** **The strongest 2027 seed-stage themes are "take a 2026 Series B winner and go one level more specialized."** Overland = Shield AI minus the loitering-munitions vertical plus the commercial-logistics vertical. Replicate that pattern into: Mercor minus-general-labor-marketplace plus-specialized-evaluation; LangChain minus-horizontal-framework plus-vertical-SDK; Baseten minus-general-inference plus-specialized-serving. **Vertical specialization is the only way seed-stage beats the YC AI mean on fundraising velocity in 2027.**

---

## 2. Aikido Security — $370M Series C led by PSG Equity (Dec 3) {#2-aikido-security}

**What happened.** Belgian application-security startup **Aikido Security** raised a **$370M Series C** led by **PSG Equity** on **Dec 3, 2026**. Previously raised $17M Series A (2024) and $50M Series B (2025); the C is a **~5× capital jump** in one year. Core product: **AI-powered application security scanning + SAST/DAST/SCA + runtime protection** for SMB and mid-market devs — "Snyk for the AI-era application stack."

**What makes this a real signal rather than a frothy-funding story.** Three structural reasons:
1. **PSG Equity is a growth-stage specialist**, not a traditional VC — a $370M PSG lead at Series C implies **validated revenue >$30M ARR** with gross margins >75%. This is a late-growth round in a Series-C wrapper, not a speculative bet.
2. **The AI-era application-security category now has at least five $1B+ players** (Snyk, Semgrep, Legit, Aikido, Wiz-of-dev-time). This is **category-definition done** — buyers are now choosing winners, not discovering the space.
3. **Aikido's growth has been retention-driven, not land-driven** per recent interviews with the founders — SMB AppSec is sticky if the scans catch things, which is the proof that "LLM-powered AppSec" moved past demos into production.

**Why it matters — three lenses.**

- **Job.** **Application security now hires AI-forward.** If your resume mentions "wrote a SAST rule" or "evaluated LLM-based vuln-detection," you clear a filter at Aikido, Semgrep, Snyk, Wiz, Legit — all actively hiring. **Pair with a one-weekend MCP-server-for-security-scanning side project** (e.g., Semgrep output → Claude analysis → GitHub comment) and you have an application for Customer Engineering / Solutions Engineer at any of these companies, titles pay $160-240K base + equity for new grad.
- **Startup.** **"AI-powered security tool for \<technical category\>"** is still a fundable pattern, but only if you can show a **differentiated model + a validated detection improvement** versus the generic LLM baseline. Buyers are sophisticated; a thin LLM wrapper won't clear the pitch anymore.
- **Insight.** **Security is the one AI-application category that has survived the "vertical SaaS is dead" argument.** Why: regulatory and liability framing make "I pay an AI-forward vendor" a defensible procurement story in a way that "I pay an AI-forward note-taking app" is not. **Every F500 CISO has budget. Every F500 CMO has to argue for it.** Expect two more $1B+ security AI startups to raise in Q1 2027.

---

## 3. Cognition + Baseten Series G, Dec 4 roundup — inference / inference-infra consolidation tick {#3-cognition-baseten}

**What happened.** **Cognition** (Devin, autonomous software engineer) and **Baseten** (ML inference infrastructure) both landed on the **Dec 4 funding roundup**; both described as **Series G**, both specific amounts not disclosed in the public roundup, both stage-signaling $1B+ valuations. [TechStartups — Dec 4 roundup](https://techstartups.com/2026/12/04/startup-funding-news-today-december-4-2026-cognition-baseten-gestala-pangram-panthalassa-more) `[aggregator]`

**Why this bundle tells a story.** Cognition and Baseten sit on opposite ends of the same stack:
- **Cognition** = application layer (Devin as an autonomous dev tool, consumed by product-eng teams).
- **Baseten** = infrastructure layer (hosted inference, consumed by ML teams at Cognition-type companies).

**Both raising Series G simultaneously means**:
1. The **autonomous-coding-agent** category (Devin, Factory, Lovable, Cursor) has enough paying customers that infrastructure consumption on their behalf (Baseten, Fireworks, Together) is a durable revenue stream.
2. The **inference-infra category** is **bifurcating** — Baseten is positioning as the "boutique premium" lane (expensive, reliable, enterprise-focused) vs. the hyperscaler-managed-inference (Bedrock, Vertex, Foundry) that just underpriced them at re:Invent.

**Why it matters — three lenses.**

- **Job.** **Cognition hires aggressively for applied ML + product engineering** — the kind of role that doesn't advertise as "AI Engineer" but ends up being one. **Baseten hires aggressively for Rust + GPU infrastructure** — pays $280-350K TC for L4-L5 systems engineers. Both are **under the radar relative to the big labs**, meaning less-competitive interview loops. For a grad with systems or compiler background, Baseten is one of the highest EV applications in the market this quarter.
- **Startup.** **The autonomous-coding agents have graduated from novelty to recurring-revenue.** If your startup *also* consumes LLMs (which every AI startup does), budget 2027 for the realistic scenario that **Devin / Factory / Lovable ships a feature you'd otherwise build in-house** before you ship v1. Prefer categories where human judgment is the bottleneck, not code production.
- **Insight.** **The "premium inference" lane is a thinner wedge than six months ago.** Bedrock Gateway + Vertex managed inference are both now good enough for 80% of production workloads. Baseten + Fireworks + Together must defend on the 20% — latency-SLA-critical, custom-model-serving, GPU-choice-sensitive workloads. **This is a defensible but narrower market than the pitch deck said 12 months ago.**

---

## 4. Augment — $100M Series B led by Generation Investment Management (Dec 1) {#4-augment}

**What happened.** **Augment** raised a **$100M Series B** led by **Generation Investment Management** on **Dec 1, 2026**. Augment builds enterprise AI copilots with a long-context-code-aware wedge, competing directly with GitHub Copilot and Cursor. Generation as the lead is notable — it's the ESG-oriented growth fund founded by Al Gore and David Blood, rarely leads AI growth rounds. [TechStartups — Dec 1 roundup](https://techstartups.com/?p=141164) `[aggregator]` · [AI Funding — Dec 2026 insights](https://aifunding.me/insights/december-2026) `[aggregator]`

**Why Generation leading is the story.** Generation's thesis is **sustainability-weighted return**, which they operationalize as "companies whose economics compound through long-term efficiency gains." Their underwriting Augment implies **they see developer-productivity AI as a durable efficiency play**, not a cyclical software bet. **This is the first ESG-flavored growth check into AI dev-tools** and signals that the category has passed the "is this a bubble?" gate for conservative institutional capital.

**Why it matters — three lenses.**

- **Job.** **Augment, Cursor, Codeium, Zed, Replit all hire aggressively for IDE / editor / language-server engineers.** The specific-skill differentiator: **tree-sitter grammars + LSP protocol internals + any experience with VS Code extension APIs**. This is a less-crowded applied-AI lane than "Python + PyTorch + fine-tuning."
- **Startup.** **Developer-tooling is a crowded category but the rising tide is real.** GitHub Copilot (included with VS Code), Cursor ($20/mo widely adopted), Codeium (free tier), Replit (incl. with hosting), Zed (new), Augment (enterprise) are all simultaneously growing. **The seed-stage insight is not "another AI code editor"** — it's **"AI-native tool for a software-development adjacent workflow that current IDEs don't address"** (code review, legacy migration, test authoring, documentation drift, API contract evolution).
- **Insight.** **Generation Investment Management's entry marks the maturation of AI dev-tools as an institutional investment category.** This is the pattern that took SaaS from 2008 (crisis) to 2012 (institutional acceptance) to 2015 (every pension fund has exposure). **AI dev-tools is at 2013 in that cycle** — past the risk-off moment, pre-pension-fund saturation.

---

## 5. Proactive-agent category hits three — Duet GA closes a 60-day race {#5-proactive-agent-race}

**What happened (synthesis, not a single news event).** With **Claude Duet** going GA on **Dec 10**, the three major labs now each have a proactive-agent SKU:

| Lab | Product | Model | Launched | Status |
|---|---|---|---|---|
| Anthropic | **Claude Duet** | Claude Opus 5.5 | Oct 21 preview → Dec 10 GA | GA, 150+ countries |
| OpenAI | **ChatGPT Dots** | GPT-5 | Oct 2026 | GA |
| Meta | **Muse** | Llama 4 Behemoth | Oct 2026 | GA (US) |

Google is the expected fourth entrant (Gemini-based proactive agent, rumored Q1 2027, not yet announced).

**The feature axes to track as these commoditize.**
1. **Connector depth** — how many SaaS tools (CRM, ERP, HR, finance) does each surface read + write? Duet currently leads in cross-app read; Dots leads in web-action breadth; Muse leads in media-generation.
2. **Approval UX** — how the agent surfaces sensitive actions. Duet's "sign off before sending / paying / signing / deleting" maps cleanly to F500 compliance language; Dots and Muse are more consumer-flavored.
3. **Memory model** — long-horizon preference learning. Duet inherits Claude's long-context memory; Dots uses OpenAI's new persistent-memory feature; Muse is fuzziest publicly.
4. **Pricing** — all three bundle with existing plans at no extra charge for now. **First lab to monetize separately (either tier split or metered) signals their category-maturity read.**

**Why it matters — three lenses.**

- **Job.** **Proactive-agent integration is the specific skill-set to call out on your resume right now.** Specifically: "wrote connector / tool / integration for \<proactive agent\> that \<outcome\>." Even a side project ("built a Duet-side-tool-that-exports-my-calendar-digest-to-a-static-site") is a resume-line that clears Anthropic / OpenAI / Meta screens because it signals *you can build on the proactive-agent abstraction*, not just prompt it.
- **Startup.** **The proactive-agent-for-vertical lane is now open.** Horizontal is commoditized (all three labs will converge); vertical is open — **proactive-agent-for-sales-reps, proactive-agent-for-CS, proactive-agent-for-doctors-in-EHR-workflow, proactive-agent-for-lawyers-in-doc-review**. The wedge: domain-specific *approval-UX design* that generic Duet/Dots/Muse don't provide. Plus domain-specific tool-integration depth.
- **Insight.** **Proactive agents are the UX pattern that will define 2027 consumer AI** the way chat defined 2023-2025. By end of 2027, the median knowledge-worker will have 1-2 proactive agents running in their stack. **The implication for your personal workflow**: adopt Duet (or Dots) *now*, in preview-calibration mode — spend 2 weeks learning what it does well and poorly, before the pattern becomes table stakes in interviews.

→ Cross-link: [`03` §1](./03-practical-skills-and-tools.md#1-duet-onboarding) has the step-by-step weekend install playbook.

---
