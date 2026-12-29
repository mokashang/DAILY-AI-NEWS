# 05 — Career & Startup (2026-12-08)

Where the market structure cracked open or shifted today, lensed to your two tracks (startup / FDE-SDE-MLE). Four live threads this week.

---

## 1. Cognition $78B resets the AI-coding-agent-engineer comp band {#1-cognition-comp-reprice}

**What happened.** Cognition's $3B+ raise at $78B ([`01` §1](./01-big-lab-moves.md#1-cognition-78b)) crosses two comp-band inflection points:

1. **The private "AI coding agent" category now trades at the public "frontier lab" tier.** $78B is ~parity with ANT at ~$80B public mcap.
2. **Devin's $1.4B run-rate / 20%-security-sessions mix** shows the company is monetizing at frontier-lab pace per engineer. For a Cognition engineer, that means **per-head revenue is comparable to Anthropic's** — a mathematically clean justification for comp parity.

**The practical comp effect through Q1 2027:**

| Role | Current band (Dec 2026) | Q1 2027 projected after Cognition reprice | Source |
|---|---|---|---|
| **Anthropic L4 FDE** | $280-320K base; $450-650K TC | Unchanged (ceiling, see 2026-12-02) | S-1 proxy + Glassdoor + Blind |
| **Cognition senior IC (SWE/MLE)** | ~$220-280K base; $220-500K equity | **$280-350K base; $400-700K equity ($600K-1M TC)** | Pattern inference from $78B mark |
| **OpenAI FDE** | $162-280K base; $350-550K TC | $200-310K base; $400-600K TC (counter-reprice) | Levels.fyi + Blind |
| **Sierra / Decagon Customer Eng** | $180-230K base; $280-420K TC | $200-250K base; $300-450K TC (slight widen) | Blind |
| **AWS AI ProServe Specialist (new)** | $160-200K base; $220-350K TC | $180-220K base; $240-400K TC | Expected Q1 reqs |

**The reading.** **Cognition is now the second ceiling** alongside Anthropic — the two companies set the "senior-IC frontier-adjacent" comp band. **If you're applying to either, the other's public comp data is defensible as anchor.**

**Why it matters — three lenses.**

- **Job.** **Specific tactics for Q1 2027:**
  1. **Apply to Cognition if you can show one agent-ships-code artifact.** Even a simple "Devin-style autonomous PR" demo, where an agent reads a GitHub issue and submits a PR, is enough to clear the first filter. A cold-apply with a linked demo in the resume summary line clears at 2-3× the rate of a standard resume.
  2. **If you have an Anthropic Solutions / FDE offer in hand, name-check Cognition in negotiation.** "I understand the Cognition band is now ~$300K base + $600K equity for comparable senior-IC roles — my offer should anchor there, not against the OpenAI band." That's defensible with Dec 3 public data.
  3. **Devin-security work = 20% of sessions is a new titled interview topic for Cognition.** Prepare a one-paragraph answer on how an autonomous agent does security review (SAST, DAST, threat-model generation) — this is Cognition's current PR edge and screeners will test on it.
- **Startup.** **Founding-engineer offer competition tightens.** A seed-stage founder trying to hire a senior IC against a $500K Cognition offer needs either (a) **clearer upside** (meaningful equity + liquidity timeline), (b) **more interesting problem space** (frontier problems not well-suited to a horizontal coding agent), or (c) **rare lifestyle pitch** (remote, specific city, specific team). **Starting salary + 1-2% equity for a $20-40M-post seed is not competitive enough for the top IC tier anymore.** Rethink your compensation design.
- **Insight.** **The private market now has two frontier-adjacent comp benchmarks (ANT public + Cognition private), both setting the same ceiling at ~$600K-1M senior-IC TC.** This compresses the band across the entire frontier-adjacent category and shifts negotiating leverage toward candidates. **2027 AI compensation disclosure expands** as more labs IPO + more private marks get priced; expect Levels.fyi + Blind coverage of frontier roles to be increasingly reliable through Q2.

→ Cross-link: thread extends from [`2026-12-02` §2](../2026-12-02/05-career-and-startup.md#2-fde-bands) (FDE comp bands). Cognition joins Anthropic as the second anchor.

---

## 2. "Agent IAM" as a new hiring lane {#2-agent-iam-hiring-lane}

**What happened.** The Salesforce + F5-Zenity + Akamai convergence on per-agent identity primitives (see [`01` §3](./01-big-lab-moves.md#3-agent-iam)) creates a new titled hiring category for Q1 2027: **Agent Identity Engineer / Agent Security Engineer / Agent Governance Engineer**.

**Titled reqs to watch (expected to post Jan 5 – Feb 15, 2027):**

- **Salesforce — Agent Identity Platform Engineer** (3-5 reqs expected)
- **F5 — Agent Security Engineer (Zenity team integration)** (post-close staffing wave)
- **Akamai — Agent Security Specialist**
- **Palo Alto Networks — AI-SASE Engineer, Agent-Focus** (Q1 2027 roadmap)
- **Okta — Agent Identity Product Engineer** (Q2 2027 GA = Q1 hiring wave)
- **Anthropic — Solutions / FDE with "agent governance" scoping** (indirect, not standalone req yet)
- **AWS Bedrock Managed Agents — Identity + Access Specialist** (likely new Q1 req at ProServe)
- **Big-4 (Deloitte / Accenture / PwC / EY) — AI Agent Governance Consultant** (consulting arm will follow)

**Who clears the bar.** **CS grad + one Agent-IAM demo artifact (from [`03` §3](./03-practical-skills-and-tools.md#3-ship-this-week)) + one familiarity doc on Nitro v7 ([`2026-12-02` §1](../2026-12-02/01-big-lab-moves.md#1-aws-reinvent-day2)) + basic IAM / Okta / Auth0 vocabulary** = above median applicant.

**Why it matters — three lenses.**

- **Job.** **This is the single most-realistic "new category of frontier-lab-adjacent job for a CS grad in Q1 2027."** FDE lanes at Anthropic / OpenAI are brutally competitive; AWS AI Factories Deployment Engineer is forming slowly; **Agent IAM Engineer is forming fast and the bar is unformed**. **Ship the Agent-IAM demo this week. Mention Salesforce + F5-Zenity + Akamai + Nitro v7 as a four-vendor convergence talking point in your Q1 cold applications.** Lane width through Q1-Q2 2027 estimated at **300-800 titled reqs across US, UK, DE, AU**.
- **Startup.** **The consulting-arm partner ecosystem around Agent IAM is open territory for solo consultants.** "I help F500 CISOs design their Agent IAM policy stack" is a billable pitch in Q1-Q2 2027 for independent consultants. **$3-8K engagement sizes, 1-2 week durations, 20-40 engagements/year possible for a well-networked independent.** Solid first-year revenue for a founder in a side-door path.
- **Insight.** **Governance primitives (isolation + identity) become 2027's defining enterprise-AI sales motion.** The pitch in 2024 was "AI capability"; in 2025 was "AI deployment"; in 2026 was "AI infrastructure"; **in 2027 it's AI governance**. **For a CS grad choosing a lane: specializing in isolation + identity primitives is both high-paying and under-crowded**, with multiple career directions (lab engineering, enterprise sales engineering, consulting, founding) all open.

---

## 3. ANT Dec 15 unlock — 7 days out; re-anchor any pending offer now {#3-ant-unlock-prep}

**What happened.** [`01` §4](./01-big-lab-moves.md#4-ant-week-two) covered the week-2 price action + the Dec 15 first-tranche unlock mechanics (6% of locked shares clear; founders excluded until spring 2027). Here's the action-item list specific to you.

**This week, if you have an Anthropic offer in hand:**
- [ ] **Request a current-forward-anchored RSU valuation** from your recruiter. The 60-day ANT treasury forward now trades (roughly $87-95 depending on week); your offer should quote RSU count × that forward price, not × $83 IPO or × $111.50 Day-1 open.
- [ ] **Ask for the vesting schedule start date** — if your offer was dated before Nov 18 (IPO date), your RSUs may be grandfathered at the pre-IPO cliff. If dated after, they're normal RSUs. **This can affect your first-year take by $50-150K.**
- [ ] **Ask for a Dec 15 unlock buyback clause** (uncommon but non-zero) — some labs offer a "if ANT dips >15% from offer anchor in your first 90 days, we top up" clause. Worth asking.
- [ ] **Benchmark against Cognition** (§1) and against the OpenAI post-dots growth narrative — you now have three private-public comparables for the frontier-lab senior-IC comp band.

**Dec 15 – Dec 31 price watchlist:**
- **Dec 15 (Mon):** First-tranche unlock. Watch opening-hour volume and intraday range.
- **Dec 16-19:** Absorption. Expected price action: -3% to +5% depending on sector-rotation sentiment.
- **Dec 17-22:** Potential Nasdaq 100 inclusion announcement (if included, +3-5% passive-index demand over 3-5 days).
- **Dec 22-Jan 2:** Holiday-week volume; low-signal price moves.
- **Jan 6:** First trading day after holidays; sentiment reset.

**Why it matters — three lenses.**

- **Job.** Covered in action-item list above. **Key move: don't sign anything before Dec 15 if your offer uses pre-IPO or IPO-anchored RSU pricing.** Wait one week; the forward-anchored number will be defensible.
- **Startup.** **The 7-45 day window for ex-Anthropic non-founder founder-diaspora announcements is now open.** Prepare your angel/pre-seed cold outreach list; schedule first contact for Jan 15-30 after the first wave of LinkedIn "I'm starting something" posts.
- **Insight.** **A 6% unlock isn't a catastrophic supply event.** The historical IPO-unlock-absorption model says 40-60% of newly-tradeable shares clear in the first 2 sessions, the rest trickle. For ANT: ~303M shares × 40-60% = **120-180M cleared in two days** against an average 60M/day baseline = ~2× volume spike, modest price pressure. **The Dec 15 unlock is not an inflection point; the Nasdaq 100 decision is.** Focus analyst attention there.

→ Thread: [`2026-12-01`](../2026-12-01/01-big-lab-moves.md) → [`2026-12-02` §3](../2026-12-02/01-big-lab-moves.md#3-ant-post-ipo-weekone) → [`today` §4](./01-big-lab-moves.md#4-ant-week-two) → **Dec 15 update next week**.

---

## 4. EU AI Act probe creates an EU AI Compliance Engineer lane {#4-eu-compliance-engineer}

**What happened.** The Bloomberg-reported EU formal-probe readiness against OpenAI and Anthropic ([`01` §2](./01-big-lab-moves.md#2-eu-ai-act-probes)) implies **both labs will staff out EU-compliance teams within 30-60 days of formal-proceedings notice**. Beyond the labs themselves, EU-exposed F500 (SAP, Siemens, Allianz, Volkswagen, Airbus, ING, L'Oréal, LVMH, Accor, Deutsche Bank, BBVA) will need parallel internal compliance for their own AI deployments.

**Titled reqs to watch (Q1 2027):**

- **Anthropic — EU Policy & Compliance Engineer** (likely 2-4 reqs in Dublin or Brussels)
- **OpenAI — EU AI Act Compliance Engineer** (likely 2-5 reqs in Dublin or Paris)
- **Big-4 — EU AI Governance Consultant** (Deloitte, EY, KPMG, PwC — each probably opens 10-30 reqs across EU offices)
- **F500 EU — AI Governance Specialist** (varies by company; SAP + Siemens most likely bellwethers)

**The role profile.** **Not a pure legal role** — combines engineering familiarity (what a model-card contains, how red-team logs are structured, how agent-escape incidents get recorded + reported) with EU-policy literacy (Articles 50, 51, 72-79 of the AI Act). **A CS grad with EU citizenship / work rights + Agent-IAM demo + one blog post summarizing the AI Act GPAI obligations** is a strong candidate.

**Why it matters — three lenses.**

- **Job.** **If you have EU work rights, this is a plausible entry lane to a frontier lab that bypasses the standard FDE / SWE pipelines.** The role is forming now; the hiring bar is undefined; your competition is small (legal grads who can't code + CS grads who don't know policy). **One weekend's work on an AI Act summary + the Agent-IAM demo = sufficient portfolio for a first-screen pass.**
- **Startup.** **"AI compliance audit services for F500 EU deployments"** is a billable lane for independent consultants and small boutiques through Q1-Q2 2027. $5-15K engagement sizes; multi-week durations. Not seed-VC-fundable as a standalone product (consulting revenue, not SaaS); **viable as a founder-cash-flow source while you build a related product.**
- **Insight.** **AI regulation is now a hiring thread, not just a policy thread.** For the last two years, "AI regulation" was a discussion about future rules; this week it became a specific hiring lane at specific labs with specific titles. **Expect a US parallel in 2027** — California AG or Massachusetts AG action against a frontier lab triggers a parallel US-side compliance-engineer hiring wave by H2 2027.

---

## 5. Carry-forward: MSFT buyout destinations still tracking Jan 2027 {#5-msft-carryforward}

From [`2026-12-02` §1](../2026-12-02/05-career-and-startup.md#1-msft-buyout-tick): Dec 1 buyout deadline passed; ~3,000 engineers heading to market. **No visible destination landings this week** — mid-January is still the expected first-signal window. No action to take this week; pre-build your "LinkedIn Started a New Position from @microsoft.com" search alert for Jan 10.

---

## 6. Applications to run this week {#6-applications}

From [`APPLICATIONS.md`](../APPLICATIONS.md), active lanes this week:

- **Anthropic Solutions Engineer / FDE / Integration** — [careers.anthropic.com](https://www.anthropic.com/careers) — add "Agent IAM pattern (Salesforce + F5-Zenity + Akamai converged Dec 2026)" as a talking point. Mention your in-progress demo.
- **Cognition — Senior Software Engineer** — [cognition.com/careers](https://cognition.com/careers) — Dec 3 funding round is a hiring surge trigger. Apply this week with your most Devin-adjacent artifact linked in the resume summary line.
- **Salesforce — Agent Identity Platform Engineer** (watch for Dec 8 announcement + Q1 new reqs) — [salesforce.com/careers](https://salesforce.com/careers)
- **F5 — Agent Security Engineer** (post Zenity-close staffing wave) — [f5.com/careers](https://f5.com/careers)
- **AWS Principal Specialist Generative AI (Bedrock)** — [jobs.amazon.com](https://jobs.amazon.com) — new reqs still expected mid-January; alerts set from last week.
- **Palantir Forward-Deployed SWE** — [jobs.lever.co/palantir](https://jobs.lever.co/palantir) — reach-lane; Palantir's on-prem defense background matches the AI-factories thesis
- **Sierra / Decagon / Cognigy (Customer Engineering)** — refresh with Agent IAM pattern mention

**→ Target: 4 applications submitted this week (2 Anthropic/OpenAI, 1 Cognition, 1 Agent-IAM vendor); 3 cold emails to Agent-IAM engineers at Salesforce / F5 / Akamai / Anthropic.**

**→ Content to produce this week:** Agent-IAM demo (from [`03` §3](./03-practical-skills-and-tools.md#3-ship-this-week)) + one 300-word LinkedIn post summarizing "what Agent IAM is and why it matters" with four-vendor convergence framing. **The LinkedIn post is cheap distribution — it's what makes your resume findable by the Agent-IAM-engineer recruiters when they open sourcing searches in Q1.**
