# 05 — Career & Startup (2026-12-06)

The week consolidated three career lanes: **FDE numbers tightened on the public side, the MCP-honeypot artifact opened a differentiated resume lane, and the AI-labs-as-national-security thread ossified into a real hiring surface.** For an ambitious CS grad with ~6 months to plant flags before the January application rush, this is the most actionable week since the Nov 14 Anthropic IPO.

---

## 1. FDE market tightens — 94 Databricks / 59 Google / 43 OpenAI open reqs, +729% YoY {#1-fde-numbers}

**The December 2026 snapshot.** Across public job boards and tracker aggregators, the FDE + Applied AI + Integration Engineer lane counts: [getperspective.ai — "2026 FDE Hiring Trends"](https://getperspective.ai/blog/2026-fde-hiring-trends-what-1000-job-posts-reveal) `[analysis]` · [echoharbor.news — "Tech layoffs hit 148K, forward-deployed engineers see 729% hiring surge"](https://echoharbor.news/articles/tech-layoffs-hit-148k-but-forward-deployed-engineers-see-729-hiring-surge) `[aggregator]` · [channeldive.com — "Google Cloud is hiring an army of AI deployment engineers"](https://www.channeldive.com/news/google-cloud-forward-deployed-engineering-jobs/820176/) `[secondary]` · [paraform.com — "What Is a Forward Deployed AI Engineer?"](https://www.paraform.com/insights/forward-deployed-ai-engineer) `[analysis]`

**Headline numbers.**
- **Databricks:** ~94 open FDE-family reqs (highest single-company count).
- **Google Cloud:** ~59 open reqs globally (US + abroad).
- **OpenAI:** ~43 open reqs.
- **Anthropic:** reportedly in the 20s — tighter funnel, higher bar.
- **Palantir:** ongoing, usage-adjacent titles ("Forward Deployed Software Engineer" at new-grad band).
- **Scale AI:** hiring continues at pace, broad FDE-adjacent stack.
- **PwC / Deloitte / Accenture / EY:** collectively 400+ "AI Engineer" or "AI Engagement Lead" roles (consulting-FDE lane).

**Supply side.**
- Postings grew from **643 → 5,330** in the twelve months to Q3 2026 (**+729% YoY**).
- Alongside: **148K+ tech layoffs** in 2026 across 150+ companies (Meta + Microsoft + Amazon + Google each contributing). Most layoffs are *not* FDE-adjacent — they're in the roles that FDE growth is offsetting (ops, support, middle-tier engineering, non-AI product).
- Net effect: **supply and demand are both rising, with demand rising faster**.

**Comp bands (updated with latest public postings).**
- **Entry FDE** (new-grad, 0–1 year) → $200K–$250K TC at startups; $160K–$200K TC at consulting.
- **L4 FDE** (2–4 years) → $280K–$550K TC at frontier labs; $180K–$280K at Big-4 consulting.
- **Senior FDE** (5+ years) → $450K–$700K TC at frontier labs; QuantumBlack / McKinsey AI roles can hit $600K+.
- **Google Cloud public band** (NY / Atlanta): $127K–$183K **base** (TC with stock + bonus ≈ $200K–$280K).
- **Anthropic L4 FDE** (post-IPO S-1 proxy, from [`2026-12-02 §11`](../2026-12-02/00-tldr.md)): $280K–$320K base + $450K–$650K TC.

**Travel + lifestyle reality check.**
- **40–60% travel is typical** for most FDE roles.
- **Client-facing work** — be ready to present to a CTO, not just write code.
- **Deployment cadence**: 2–6 weeks per engagement, often parallelized.

**Why it matters — three lenses.**

- **Job.** **Target 3 FDE applications this week before Dec 13**:
  1. **Anthropic Solutions / FDE** — target highest; artifact path: MCP honeypot ([`03` §2](./03-practical-skills-and-tools.md#2-weekend-build)) + any Bedrock-shipped Claude Code project.
  2. **Palantir Forward Deployed Software Engineer** — target second; artifact path: your MCP honeypot + any data-pipeline + any ontology-flavored side project.
  3. **Databricks Field CTO / AI Specialist** — target third; artifact path: your MCP honeypot + any PySpark + any LLM-eval-on-top-of-Delta-Lake.
- **Startup.** **FDE comp bands crossing $500K TC = founder opportunity cost is now at a historical high for a technical co-founder.** The "I'll quit my FDE job and start a company" calculation needs to clear a $500K-TC-per-year baseline + a 10x-outcome-probability threshold. **For new grads, this is actually a tailwind for the founder path:** if you've never had an FDE job, your opportunity cost is $0, and you have 2–3 years before you "should" have one. **Time-box your founder attempt** to 18 months, with a known fallback (FDE role at an AI-Y-Combinator-adjacent company).
- **Insight.** **The FDE market has structurally bifurcated.** Frontier labs (Anthropic / OpenAI / Google / Meta) pay $350K–$700K TC and demand model-fluency + agentic-stack ownership + client-facing polish. Consulting shops (Big-4 + Slalom + QuantumBlack + Cognizant) pay $180K–$320K TC and demand vertical-domain expertise + stakeholder management + deploying-at-scale. **These are now two different careers that share a job title.** Pick one explicitly in your resume positioning; applying to both without differentiation reads as unfocused.

→ Cross-link: thread opens [`2026-05-17`](../2026-05-17/05-career-and-startup.md) (FDE +800% YoY) → [`2026-09-10`](../2026-09-10/05-career-and-startup.md) (FDE playbook) → [`2026-11-14`](../2026-11-14/05-career-and-startup.md) (FDE as #1 highest-leverage role) → [`2026-12-02 §11`](../2026-12-02/00-tldr.md) (Anthropic post-IPO FDE bands) → today.

`#fde #careers #comp #hiring`

---

## 2. The MCP-honeypot artifact lane just opened — timestamp primacy matters {#2-mcp-honeypot-lane}

**What happened.** The three-event confluence this week:
1. **Dec 3 AWS MadPot report** — MCP honeypot pattern put on the public enterprise-security news cycle for the first time.
2. **arXiv 2610.26664 (Oct) + 2611.07611 (Nov)** — academic papers describing the primitive, available since 60+ days ago but not yet widely implemented.
3. **Skills-over-MCP public beta (Nov 24)** — MCP tooling is at its most accessible point of the year.

**The window.** The MadPot report just created a 4–8 week window where "I built an MCP honeypot" is a **novel and timely** resume line. By **Feb 2027**, there will be at least 2–3 Series A startups shipping this as a product, and the artifact becomes table-stakes instead of differentiated. **Build and ship now; resume-insert by Dec 15.**

**Why it matters — three lenses.**

- **Job.** **This is the single highest-ROI weekend of Q4 2026 for a CS grad.** 3–4 hours of build + 1 hour of README + 1 hour of deployment + 30 min of resume insertion = a differentiated artifact that carries you through the entire January FDE application rush. **Compare to "I built a RAG chatbot" (table-stakes since 2023) or "I built an MCP weather tool" (table-stakes since October 2025).** Timeliness + specificity + topical relevance is the artifact pattern that recruiters remember.
- **Startup.** **If you ship a lure-adaptive honeypot (per arXiv 2611.07611) as a managed SaaS with a 14-day trial, you can get 3–5 design-partner conversations with F500 CISOs in Q1 2027.** Design partner pitch: "AWS just published a report showing autonomous agents attacking MCP-shaped infrastructure in under 15 minutes; we make managed MCP honeypots that detect this in real time." Comparable: Honeycomb for observability's early days — tight niche, loud enterprise demand, defensible technical edge.
- **Insight.** **The "weekend-build-aligned-to-this-week's-news" pattern is the compounding resume primitive.** The names you recognize from the Anthropic + OpenAI engineering orgs (Simon Willison, Karpathy, Mollick) all do this weekly or monthly; the names you don't recognize usually don't. **Make it a habit:** one weekend-build per month, each aligned to a specific news event. By mid-2027, you have 6 artifacts that each cite a specific inflection point. That's an interview-driver portfolio.

`#mcp #security #resume #timing`

---

## 3. AI-labs-as-national-security hiring lane — Dec 5 statement consolidates 6 months of signal {#3-nat-sec-lane}

**The 2026 chain.**
1. **May 21, 2026** — Trump AI/cybersecurity EO draft with 90-day pre-release review (never signed; survives as voluntary framework).
2. **Oct 2026** — Pentagon ceases Anthropic access (six-month phaseout starting Feb 2026).
3. **Oct 2026** — Anthropic Cyber Mission + CIDP (11 founding partners) + OSS Scanner.
4. **Nov 2026** — ~$26B of strategic equity in Anthropic from NVIDIA + Google + AMD + Microsoft + Broadcom + Micron + TSMC (per IPO disclosures).
5. **Dec 5, 2026** — Joint Anthropic + OpenAI cryptography statement (covered [`01` §1](./01-big-lab-moves.md#1-crypto-joint-statement)). Lab-initiated, USG-coordinated disclosure.

**What's forming.** A **hiring surface for "AI-safety-and-national-security engineers"** at the intersection of frontier labs, hyperscalers, and consultancies like Booz Allen / Palantir / Anduril. Comp pattern: **$300K–$500K TC entry; $450K–$700K TC senior.** Geography: Washington DC + Bay Area dual-site, often with security-clearance requirement.

**Entry paths for a CS grad.**
1. **Anthropic Safety Fellowship / OpenAI Residency** — the "reach" track. Low acceptance rate (~2%) but highest ceiling.
2. **Big-4 consulting → cleared federal AI** — the "systematic" track. Join Deloitte / Accenture / Booz Allen's AI practice; apply for clearance after 12 months; transition into their federal AI arm at 24 months.
3. **AI-cyber startup** (Dragos, Armadin, Hone, CrowdStrike's new AI team) — the "startup" track. Get hired on technical merit; pick up federal-adjacent work through the company's natural customer base.
4. **Palantir FDE or Anduril AI** — the "directly-aligned" track. These companies are federal-first by charter.

**Clearance realities.**
- Secret clearance: 6–12 months from application to grant.
- Top Secret: 12–18 months.
- Top Secret / SCI: 18–24 months (typical for Anthropic Cyber Mission-adjacent roles).
- Most frontier-lab roles at this intersection can **start without clearance**, but you're expected to be eligible (US citizen, no major financial issues, no foreign contacts of concern).

**Why it matters — three lenses.**

- **Job.** **If you have US citizenship + a clean background, start the clearance clock now even if you're not sure you want this track.** 6+ months of lead time means **starting the application in December 2026** unlocks Secret-cleared roles in Summer 2027. Specific action: **apply for one Big-4 consulting AI role this month with a note that you're interested in their federal practice** — that starts their internal clearance-sponsorship pipeline.
- **Startup.** **Federal-adjacent AI startups are the second-fastest-growing AI startup category of 2026** (after agent-application startups). The 2026 funded examples: Scout AI ($100M Series A, May 2026), Anduril's AI division (internal), Dragos (established), Shield AI ($2B at $28.8B, November). **Co-founder profile:** CS grad + one former-DoD / former-NSA / former-intelligence-community co-founder. If you have the contacts, this is a 2027 seed-check-friendly category.
- **Insight.** **"AI × national security" is the newest career lane that didn't exist cleanly 18 months ago.** The compression from "speculative" to "real hiring surface" happened across these 5 events in 7 months. **For a CS grad, the strategic read is:** this lane will either (a) become the highest-TC lane in AI by 2028 (if US-China AI competition intensifies), or (b) stay niche but defensible (if things cool). Either way, early entry has high optionality.

→ Cross-link: thread opens [`2026-05-21`](../2026-05-21/05-career-and-startup.md) (Trump EO + cyber-adjacent lane) → [`2026-10-14`](../2026-10-14/01-big-lab-moves.md) (Pentagon separation) → **today**.

`#nat-sec #careers #policy #clearance`

---

## 4. ME.md-aligned actions this weekend

Pulled directly from [`ME.md`](../ME.md) and the current focusing decision:

- **Active portfolio artifact today:** MCP honeypot server (see [`03` §2](./03-practical-skills-and-tools.md#2-weekend-build)). This replaces the generic "Public MCP server (3 tools, 5-case eval, README, demo gif)" line in ME.md's active list. **Update ME.md checkbox when shipped.**
- **Job-search targeting adjustment:** add **AWS Security Specialist (ProServe)** + **Palantir Forward Deployed Software Engineer** + **Dragos AI Engineer** to the "Apply to" list. Three roles that the MCP-honeypot artifact uniquely qualifies for.
- **5 cold emails this week.** Target MCP-server-adjacent engineers at Anthropic (Boris Cherny if public; use GitHub commit history to find skill-publishing MCP engineers), Dragos, Palantir Forward Deployed. One sentence: "I built an MCP honeypot after reading your [X]; curious if you're hiring in Q1."
- **Re-read [`ME.md`](../ME.md) this weekend and update** the "Current focusing decision" if the Dec 5 PQC statement + Dec 3 MadPot report push you toward the national-security lane. The current committed lane ("AI Integration Engineer / MCP servers + cost-aware agent design") is **compatible** with a national-security pivot, so the update is additive, not substitutive.

**Tag archive:** `#weekend-action #me-aligned`

---

## 5. One-line career micro-updates

- **MSFT Dec 1 buyout deadline passed** (covered [`2026-12-01`](../2026-12-01/05-career-and-startup.md)) — projected uptake <5% = ~3,000 engineers to market by Dec 31. **LinkedIn "Started a new position" signal cluster lands Jan 7–20.** Watch and triangulate: if 10%+ of ex-MSFT engineers go to Anthropic / OpenAI / Google, that's a hiring-surge signal; if 5%+ go to Palantir / Anduril / Scale, that's a nat-sec-track signal.
- **Anthropic post-IPO Dec 15 lockup unlock — 9 days out.** If you have a Jan interview at Anthropic, this is the comp-package-recut moment. Anchor to **post-unlock treasury price**, not IPO price.
- **End-of-year hiring freeze window: Dec 15–Jan 2.** Most AI companies pause active hiring through year-end budget close. **Submit applications Dec 8–12 to land in the queue before the freeze**; follow up Jan 5–9.

`#careers #micro`
