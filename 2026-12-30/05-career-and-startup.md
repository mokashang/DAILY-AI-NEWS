# Career & Startup — 2026-12-30

Job market, VC trends, skills to build, startup playbook.

---

## 1. FDE landscape heading into Q1 2027 — senior-only at frontier labs, Palantir is still the new-grad pipeline <a id="1-fde-landscape-q1-27"></a>

**The current state (verified against open postings)**

- **Anthropic FDE**: posted roles require **4+ years** of technical customer-facing experience; tryexponent summaries describe **3–4+ years customer-facing engineering + production LLM work** as minimum. **Some roles show "Paused"** status as recently as July. **This is not a new-grad program.**
- **OpenAI FDE**: aggregator summaries describe the OpenAI FDE spread as **Intern → Senior**, but new-grad lanes are **not visible** on the public careers site. Verify directly on openai.com/careers before applying.
- **Palantir FDSE (Forward Deployed Software Engineer)**: **still the one true new-grad FDE pipeline** at scale. $135–145K base + equity per [`2026-12-02 §2`](../2026-12-02/05-career-and-startup.md). Multiple cohorts annually.
- **Big-4 AI Engineer (client delivery)**: $85–110K base; the "FDE-adjacent" lane with the lowest bar to entry. Deloitte, PwC, EY, Accenture. See [`2026-10-14 §1`](../2026-10-14/01-big-lab-moves.md) (Claude Frontier Academy — 10,000 FDEs by EOY 2027 across these partner firms).
- **Industry commentary (Pragmatic Engineer)**: *"With product companies hiring fewer new grads, new grads will increasingly find FDE roles that they have a chance at getting."* **Opinion, not data** — but consistent with 2026 postings volume.

**The Q1 2027 action plan (for the user's profile)**

1. **This week (before Jan 5)**: apply **Palantir FDSE** + any **OpenAI Residency 2027 equivalent** + **2–3 Big-4 AI-Engineer client-delivery** roles.
2. **Week of Jan 5–12**: apply **Anthropic Solutions Engineer** (lower experience bar than FDE) + **Sierra Customer Engineering** + **Decagon Customer Engineering** (per [`2026-11-14`](../2026-11-14/05-career-and-startup.md)).
3. **Week of Jan 12–19**: apply **AWS × Anthropic Enterprise Sales Engineer** when the req opens (expected mid-January per [`2026-12-02 §3`](../2026-12-02/05-career-and-startup.md)).
4. **Month of February**: build the lateral story from Palantir / Big-4 → frontier-lab FDE in 2028 by shipping **one Claude-on-AWS artifact** + **one MCP server** + **one eval suite**.

**Why the "lateral in 2028" framing**
The frontier-lab FDE market **demands 3–4 years of production-LLM experience**. A CS grad cannot get there directly. The reliable path is: **(a) land a customer-facing engineering role with LLM exposure in Q1 2027 → (b) ship 2–3 public artifacts in 2027 → (c) lateral to frontier-lab FDE in Q4 2027 or Q1 2028.**

**Why it matters to you**

- **Job (direct):** Apply to **5 roles by Monday Jan 5**. The Palantir FDSE pipeline is the single highest-value one.
- **Startup:** If the FDE lateral path doesn't work out in 2028, **"ex-Palantir FDSE with 2 Claude-stack open-source projects"** is a seed-founder resume — the Palantir diaspora of 2015 is the proof.
- **Insight:** The frontier-lab FDE loop is **gatekept by production-LLM experience**, not by raw talent. Buy that experience cheaply in 2027.

**Sources**
- [Anthropic — FDE job posting (4+ years required)](https://job-boards.greenhouse.io/anthropic/jobs/4985877008) `[primary]`
- [Anthropic — FDE Applied AI posting](https://www.anthropic.com/careers/jobs/4985877008) `[primary]`
- [The Pragmatic Engineer — The Pulse: Forward Deployed Engineering Heats Up Again](https://blog.pragmaticengineer.com/the-pulse-forward-deployed-engineering-heats-up-again/) `[analysis]`
- [eWeek — Why Forward-Deployed Engineers Are in High Demand](https://www.eweek.com/news/openai-anthropic-cohere-ai-hiring/) `[secondary]`
- [Paraform — What Is OpenAI's Forward Deployed Engineer? Role Breakdown](https://www.paraform.com/insights/openai-forward-deployed-engineer) `[analysis]`

`#fde #careers #new-grad #palantir #anthropic #openai #q1-2027`

---

## 2. Startup wedge of the week: agent-telemetry governance SDK

**The thesis**
The Claude Desktop fingerprinting incident ([`01` §1](./01-big-lab-moves.md#1-claude-fingerprinting)) created a specific, named gap in the agent-ecosystem tooling: **every team shipping an agent (Claude, OpenAI, Gemini, or local) needs a way to prove — auditably — what their agent collects from the user's machine.** 

**The product (seed-scale MVP, 90 days)**
- A **drop-in SDK** (`npm install agent-telemetry` / `pip install agent-telemetry`) that **wraps every system-level call** your agent makes
- Auto-generates a **`TELEMETRY.md` manifest** from code (see [`03` §1](./03-practical-skills-and-tools.md#1-transparent-telemetry) for the template)
- Produces a **cryptographic attestation** that the manifest matches the code (signed + versioned)
- Ships a **drop-in dashboard page** for end-users (Claude Desktop's "Privacy" tab, but as a component)
- Enterprise tier: **retention-policy enforcement** (auto-expire logs, redact PII) + **per-tenant opt-outs**

**The pitch to investors**
*"After the Dec 29 Anthropic Claude Desktop fingerprinting incident, every agent team's next CISO call will be about telemetry governance. We're the SDK that answers that call in 5 minutes instead of 5 weeks. The TAM is every enterprise-grade Claude/OpenAI/Gemini-powered application — a market that is doubling annually. Our wedge is the 60-day window where this is urgent and nobody else has shipped."*

**Why this is a real company, not a feature**
- **Pattern match**: Auth0 was "every app needs login"; Vanta was "every B2B SaaS needs SOC 2"; this is "every agent needs a telemetry manifest."
- **Moat**: the **attestation + enterprise retention layer** is hard to replicate and accrues network effects (one attested manifest is trusted by many customers).
- **Timing**: 2027 is the year AI governance becomes a procurement line item in F500 deals (see [`01` §5](./01-big-lab-moves.md#5-chip-export-law) policy convergence).

**The anti-pitch (be honest)**
- **Model-provider platforms will probably ship this themselves** (Anthropic especially, post-incident). You need to be out ~90 days before they do, or be clearly more cross-cloud.
- **Open-source competitors will emerge fast**. Pick a defensible wedge (enterprise retention, compliance mapping, attestation chain) rather than the SDK itself.

**Your-fit score (user profile)**
- CS grad, Anthropic-first stack: **8/10** fit. You already own the mental model.
- Primary skill gap: **compliance / policy vocabulary**. Spend ~20 hours on GDPR / CCPA / SOC 2 before the first pitch.
- Co-founder: ideally someone from **Privacy Engineering** at Google / Meta / Palantir / Vanta.

**First concrete step (this weekend)**
1. **Build the open-source MVP** — fork your top portfolio repo, add the SDK, publish to npm/PyPI.
2. **Write a 400-word Medium / Substack post**: *"After the Claude Desktop incident, I built a drop-in agent-telemetry SDK. Here's what it does."* Post it; link from your GitHub.
3. **Cold DM 5 agent-startup founders** — Decagon, Sierra, Harvey, Glean, Distyl — asking for 15 min of feedback on the primitive.

**Why it matters to you**

- **Job:** Even if this doesn't become a company, **the GitHub repo is a hiring artifact** that wins FDE loops in January.
- **Startup:** This is the first wedge in 2026 that aligns **(a) a trust-event catalyst**, **(b) a shippable MVP**, and **(c) your actual skill set** cleanly. Move on it.
- **Insight:** The best time to start a company is **~60 days after a market-defining trust incident**. We're on day 1.

`#startup #wedge #telemetry #governance #seed #anthropic #claude`

---

## 3. Compliance-engineering as a Q1 2027 career lane <a id="3-compliance-lane"></a>

**Why this lane is widening fast**
- **US chip-export bill becomes law** (late December, [`01` §5](./01-big-lab-moves.md#5-chip-export-law)) — every AWS AI Factories customer now inherits a specific compliance posture
- **China's 81-article AI law** — multinational products have to handle divergent legal regimes
- **EU AI Act Article 51 enforcement** window opens August 2026 — expect first fines in Q1–Q2 2027
- **Google blocks Gemini from cryptography-assist** — product-side policy, not just regulatory, becomes a shipping constraint
- **The Anthropic Claude Desktop incident** — makes **data-collection disclosure** a first-order operational competence

**What a "Compliance Engineer / Governance Engineer" role looks like in 2027**
- **Reads** customer deployment configs (cloud, model provider, data-residency rules) and produces a policy
- **Writes** per-jurisdiction playbooks (EU AI Act, China AI Law, US export controls, SOC 2, HIPAA, PCI)
- **Ships** telemetry manifests + opt-out plumbing + retention enforcement as code
- **Interfaces** with legal, procurement, and security teams at customer accounts
- **Comp band** (projected, 2027): **$150–250K base + $250–450K TC** at frontier labs; **$120–180K base** at F500 enterprise; **$90–130K base** at Big-4 AI practices

**How to position (for a CS grad targeting this lane)**
- **Portfolio**: the agent-telemetry SDK ([`§2` above](#2-startup-wedge-of-the-week-agent-telemetry-governance-sdk)) + a **per-jurisdiction compliance playbook** PDF (write it; it's a weekend of work with Claude as research assistant)
- **Vocabulary**: GDPR, CCPA, SOC 2 Type II, HIPAA, PCI DSS, EU AI Act Article 51, China AI Law
- **Open-source**: contribute to **Vanta / Drata / OneTrust** open modules, or **Google Cloud's confidential-compute / AWS Nitro Enclaves** sample code
- **First companies to target**: **Anthropic (Trust & Safety), OpenAI (Preparedness), Google DeepMind (Responsibility), Palantir (Privacy & Civil Liberties), Vanta, Drata, OneTrust, Watershed**

**Why it matters to you**

- **Job:** This lane has **less competition** than generalist AI-engineering — most CS grads self-select into "I want to train models" and ignore the policy layer. **~15 points of comp-and-selectivity leverage** by picking it.
- **Startup:** The same positioning carries into the SDK wedge above.
- **Insight:** Policy is where capital and attention flow after a trust event. 2027 is a compliance-engineering year.

`#compliance #governance #careers #policy #lane`

---

## 4. Year-end cleanup — close out 2026, open 2027 <a id="4-year-end-cleanup"></a>

**90-minute checklist (do this before Jan 1)**

### Portfolio
- [ ] **`TELEMETRY.md`** added to your top public repo (see [`03` §1](./03-practical-skills-and-tools.md#1-transparent-telemetry))
- [ ] **One commit on your MCP server** — a bug fix, a doc update, anything. The GitHub streak graph matters at the Q1 recruiter-screen step.
- [ ] **README update** on your top repo: pin the "what this is + why to look" line to the top
- [ ] **Resume update**: add any Dec project + the Claude Code / Fable 5.2 / GPT-6.3 / Gemini 4 model names you've actually used

### Applications
- [ ] [`APPLICATIONS.md`](../APPLICATIONS.md) — update status of every open application; close dead loops
- [ ] Draft **5 new applications** for the first week of Jan: **Palantir FDSE + Anthropic Solutions + Sierra CE + Decagon CE + 1 wildcard** (OpenAI Residency 2027 or AWS × Anthropic Enterprise Sales Engineer when it opens)
- [ ] Draft **3 cold emails** to frontier-lab engineers (ping them Tue Jan 5 — Monday returns are too noisy)

### Sources + repo hygiene
- [ ] [`SOURCES.md`](../SOURCES.md) — 30-minute audit per [`03` §5](./03-practical-skills-and-tools.md#5-year-end-roll-your-sourcesmd-forward-into-2027). Prune stale, add Simon Willison digest + 1-2 new 2026 entrants.
- [ ] [`WATCHLIST.md`](../WATCHLIST.md) — fold today's **telemetry-governance** thread + **RSIBench** thread + **Cognition $78B** thread
- [ ] [`ACTIONS.md`](../ACTIONS.md) — close completed items; roll the "ship one artifact per weekend" cadence into 2027

### Personal
- [ ] Monthly Claude-billing audit (you said 4th of month, so this falls on Jan 4 — do it then). Pay attention to **Agent SDK metering post-June-15** patterns.
- [ ] Re-read [`ME.md`](../ME.md); **revise the "current focusing decision"** section if any of the Q4 developments (Anthropic IPO, fingerprinting incident, Cognition $78B, GPT-6.3 Astra) have changed your thesis.

### Reflection (optional but high-value)
- [ ] 20-min free-write: *"What I thought was going to matter in 2026 (as of May 2026) and what actually mattered."* The miss-rate on your own May-2026 predictions is the best calibration data you have.

**Why it matters to you**

- **Job:** You walk into Q1 with a clean slate + 5 queued applications. Beats the average job-seeker by ~4 weeks.
- **Startup:** A fresh WATCHLIST that reflects **December's actual moves** means your Q1 thinking is current, not stale.
- **Insight:** Year-end is the only time cheap to pay the cost of re-baselining. Pay it.

`#year-end #discipline #applications #portfolio #cadence`

---

## 5. New Year's thesis paragraph (bookmark for January planning)

**2027 Q1 bets (as of 2026-12-30), ranked by conviction:**

1. **Agent telemetry governance** is a seed-fundable category. First 3–5 seeds close by March. You can be either (a) a founder of one, or (b) first hire at one. **Act by Feb 1.**
2. **Harness-rewriting (RSIBench-style) self-improvement** becomes a production feature in at least one frontier-lab stack by Q3 2027. **Watch Code w/ Claude 2027 keynote (likely March)**.
3. **FDE comp bands stabilize or compress** — Anthropic's ceiling holds, OpenAI's wobble pulls the mid, Palantir's new-grad floor stays flat. **Apply broad, early.**
4. **Compliance engineering** is the fastest-widening sub-lane in AI engineering — get vocabulary before Feb to catch the Q1 req expansion.
5. **Cognition $78B is a top-of-cycle print, not a sustainable comp** — plan for a 2027 reset if revenue doesn't survive diligence. Don't over-anchor your startup pitch on it.
6. **Anthropic recovers brand after the fingerprinting incident within 60 days** if (and only if) there's a public post-mortem + a developer-facing telemetry SDK primitive. Watch for both by end of February.

**If one bet feels wrong, write a note here in your Jan 20 edition and re-weight.**

---

## Cross-links

- **Continues**: [`2026-12-02 §1,2,3`](../2026-12-02/05-career-and-startup.md) — MSFT 60K buyout + FDE bands + AWS × Anthropic Enterprise Sales Engineer
- **Continues**: [`2026-11-14`](../2026-11-14/05-career-and-startup.md) — FDE as #1 new-grad AI role
- **Opens new threads**:
  - Agent telemetry governance SDK (startup wedge)
  - Compliance engineering as a 2027 career lane
  - "Lateral to frontier-lab FDE in 2028" as the realistic multi-year path for a CS grad
