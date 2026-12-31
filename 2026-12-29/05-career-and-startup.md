# 05 — Career & Startup (2026-12-29)

Where the job and startup market structure shifted this cycle. Three live threads, all directly linked to your two tracks (startup / FDE-SDE-MLE).

---

## 1. December FDE market snapshot — 506 open roles, Databricks leads at 119 {#1-fde-index-dec}

**What happened.** The **Top Forward Deployed Engineer Index** (Dec 28 snapshot) reports **506 open FDE roles across 39 employers**. Of those, **238 use the "FDE" title directly**; the rest are "Forward Deployed AI Engineer," "Applied AI Engineer," "Deployment Solutions Engineer," etc. The top-5 employers by open-role count:

| Rank | Employer | Open FDE roles |
|---|---|---:|
| 1 | **Databricks** | 119 |
| 2 | **OpenAI** | 106 |
| 3 | **Palantir** | 75 |
| 4 | **Anthropic** | 54 |
| 5 | **Mistral AI** | 48 |

Compensation (posted US ranges, non-outlier):

- **Posted range: ~$149,400 – $245,000 base**
- **Average posted: ~$193,000 base**
- **Senior outlier: ~$485,000 total comp** at frontier labs (treat as outlier, not median)

Skills signal: **Python appears in 77% of postings** per the December index. Delivery / communication skills listed alongside AI/SWE skills in nearly every posting.

Talent-supply framing: **~2,000 US engineers can plausibly deliver enterprise AI results** against **~17,000 title-holders** (search-firm estimate). Demand > supply.

**Sources.**

- [Top Forward Deployed Engineer Index launch announcement](https://www.abnewswire.com/pressreleases/top-forward-deployed-engineer-index-launches-as-demand-for-ai-deployment-talent-climbs_853759.html) `[secondary]`
- [aicodex.to — "260 open FDE roles compared (Dec 28, 2026)"](https://www.aicodex.to/fde-jobs) `[aggregator]`
- [getperspective.ai — "2026 FDE Hiring Trends: What 1,000 Job Posts Reveal"](https://getperspective.ai/blog/2026-fde-hiring-trends-what-1000-job-posts-reveal) `[analysis]`
- [analyticsindiamag.com — "2026 Made Forward Deployed Engineers a Hot Hire"](https://analyticsindiamag.com/ai-features/2026-made-forward-deployed-engineers-a-hot-hire-finding-them-is-harder) `[analysis]`

**Why it matters — three lenses.**

- **Job.** **Databricks at 119 open roles is the top FDE recruiter right now — and Databricks is the one that most reliably converts a strong interview into an offer at the new-grad-to-2-YoE band.** Over the next 10 days: **open Databricks' career page, filter for Forward Deployed / Resident Solutions Engineer / Field Engineering, pick 5, send 5.** Secondary: Anthropic (54 roles) and Mistral (48) are the two frontier-lab lanes most likely to interview a CS grad with an MCP-skill artifact (see [`03` §4](./03-practical-skills-and-tools.md#4-ship-this-week)). **Palantir's 75 roles are mostly senior-biased** (the original FDE template) — only apply if you have a very specific vertical story.
- **Startup.** **A talent gap of 2,000 vs 17,000 is a "pick-and-shovel" opportunity.** Two wedges: (a) **FDE-staffing marketplaces that specialize in agent-era work** (vs Palantir-template deployment); (b) **FDE-training programs** that produce the first ~500 of the missing ~15,000 engineers. The second needs curriculum credibility and a brand (Anthropic Academy–adjacent), so it's not a cold-start wedge — but a pre-seed founder with a strong lab network can get interest at Q1 2027 pitch meetings.
- **Insight.** **The **average posted $193K base** number is the honest comp anchor for 2027 negotiations.** The **$485K senior outlier** is the right ceiling to name in a stretch negotiation, but only at a frontier lab and only with 3+ years of production-FDE delivery. Don't anchor new-grad conversations on it.

`#fde #careers #comp #databricks #anthropic`

---

## 2. The YoE gate: 78% of AI agent engineer posts want 5+ YoE, 20% want 10+ {#2-yoe-gate}

**What happened.** A December scrape of AI agent engineer postings (Mobius Engine Jobs) reports that **78% of postings require 5+ years of experience**, and **20% require 10+ years**. This is the headline friction for CS grads trying to enter the agent-engineering lane directly.

**Sources.** [dev.to — "78% of 'AI agent engineer' job posts want 5+ years" (Mobius Engine Jobs)](https://dev.to/mobiusenginejobs/78-of-ai-agent-engineer-job-posts-want-5-years-of-experience-20-want-10-years-1fmp) `[analysis]`.

**Why it matters — three lenses.**

- **Job.** **Do not apply to the 5+-YoE postings as a new grad unless you have a demonstrable production artifact that reads like 2–3 years of agent engineering.** The MCP-skill server from [`03` §4](./03-practical-skills-and-tools.md#4-ship-this-week), plus 1–2 blog posts about it, plus the Bedrock cost-header logger from [`2026-12-02/03` §3](../2026-12-02/03-practical-skills-and-tools.md#3-ship-this-week) is the right portfolio. **Lead with "Forward Deployed Engineer" / "Resident Solutions Engineer" / "Field Engineering" / "Deployment Engineer" titles instead** — those skew less YoE-gated in practice than the "AI Agent Engineer" title does, even when the actual work overlaps.
- **Startup.** **The YoE-mismatch is a pricing signal.** If the market wants 5+ YoE and the pool doesn't exist, **founders who can credential a new-grad into agent-engineer-grade output in 90 days are extracting real economic value** (see "FDE training programs" wedge in §1). Compensation to the 90-day-converted engineer matters: pricing the output is more valuable than owning the input.
- **Insight.** **Posted YoE requirements are usually ~2 years inflated relative to what the role actually requires.** This is the "job description is a wishlist, not a spec" rule. **In practice, strong candidates clear 5+-YoE postings at 2–3 YoE, and new-grads clear 5+-YoE postings when their public portfolio reads like 2+ YoE of domain-specific work.** The portfolio bar is the actual bar.

`#careers #yoe #agent-engineer #fde`

---

## 3. Cognition at $78B — what it means for coding-agent interviews and pitches {#3-cognition-78b-careers}

**What happened.** Cross-reference: [`02` §1](./02-new-emerging.md#1-cognition-78b). Cognition closed **$3B+ at $78B** on Dec 3. Run-rate reportedly jumped from **$900M to $1.4B** since the September round. Devin remains the flagship product.

**Why it matters — three lenses.**

- **Job.** **Cognition's hiring tempo should visibly step up in Q1** — the $78B round funds a step-change in hiring capacity, not a maintenance budget. Watch their careers page weekly. The specific wedge: Cognition's historical hiring bar is high (MIT / CMU / IOI-adjacent), but **post-$78B they'll need to hire FDE-equivalent seats at scale**, and the FDE bar is more delivery-oriented than contest-oriented. **If you have one FDE-grade portfolio artifact (MCP skill + deployment blog + one customer-facing story), apply.** Don't wait.
- **Startup.** **Any coding-agent startup pitch now benchmarks against $78B as the category ceiling.** The three surviving wedges (see [`02` §1](./02-new-emerging.md#1-cognition-78b)): **vertical-specific**, **governance-first**, **evaluation-layer**. Of these, **evaluation-layer has the cleanest comp (Mercor at $20B)** and the lowest technical-moat requirement — a first-time-founder-friendly wedge.
- **Insight.** **$900M → $1.4B run-rate is ~55% QoQ at >$1B scale. That growth, if sustained, prints a $100B+ private comp in mid-2027** — which would be the first clean "private AI unicorn at $100B that isn't a frontier model lab." Watch for secondary-market transactions at $90B+ as a leading signal.

`#cognition #devin #coding-agents #careers`

---

## This week's action list

- [ ] **Open Databricks careers page, filter for Forward Deployed / Resident Solutions / Field Engineering, pick 5, apply by Friday** (see §1)
- [ ] **Apply 1 Anthropic Solutions / FDE / Integration role** (see §1 — 54 open)
- [ ] **Ship one MCP skill server to GitHub** (see [`03` §4](./03-practical-skills-and-tools.md#4-ship-this-week))
- [ ] **Skim arXiv 2612.11030 + 2611.13254 + 2610.30933** — be able to summarize each in 3 sentences (see [`04` §2](./04-research-progress.md#2-long-horizon-agents))
- [ ] **Add "Sign in with Claude OAuth" to one portfolio artifact** (see [`03` §2](./03-practical-skills-and-tools.md#2-sign-in-with-claude))
- [ ] **Run ProgramBench Pro on your coding-agent MVP if any** (see [`04` §3](./04-research-progress.md#3-programbench-pro))

---

## Cross-refs

- Prior FDE comp band: [`2026-12-02/05` §2](../2026-12-02/05-career-and-startup.md#2-fde-bands), [`2026-11-14/05`](../2026-11-14/05-career-and-startup.md)
- Prior MSFT buyout destination tracking: [`2026-12-02/05` §1](../2026-12-02/05-career-and-startup.md#1-msft-buyout-tick)
- Prior coding-agent comp anchors: [`2026-12-02/02` §1 (Mercor $20B)](../2026-12-02/02-new-emerging.md#1-mercor-750m)
