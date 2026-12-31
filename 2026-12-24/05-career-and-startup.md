# 05 — Career & Startup (2026-12-24)

Four live threads for a CS grad on the twin tracks (startup / FDE-SDE-MLE), read against this week's data.

---

## 1. The 2026 hiring split sharpens; AI-adjacent is the only lane open for new grads {#1-hiring-split}

**What changed.** The numbers now line up across multiple sources.
- **AI job postings up 173% YoY** (Dice via RocketDevs — treat as directional). [RocketDevs — "The AI Engineer Talent Shortage in 2026 is a Hiring Split, Not a Hiring Freeze"](https://rocketdevs.com/blog/ai-engineer-talent-shortage-2026) `[analysis]`
- **Entry-level postings −6.3%** since Jan 2025 (Indeed). **Senior postings +13.5%.** [Finalround AI — "Software Engineering Job Market 2026"](https://www.finalroundai.com/blog/software-engineering-job-market-2026) `[analysis]`
- **Employment for 22-25-year-olds in AI-exposed occupations sits ~19% below counterfactual** had hiring kept pace with less-exposed peers (Stanford).
- **Technical hiring fell 29%** one year post-GitHub-Copilot rollout (MIT + Microsoft study).
- **AI-attributed job cuts: 121,401 through October 2026, ~142,000 projected through November** — more than double 2025's total. [4CornerResources — "Layoffs Stay Low While AI Quietly Closes the Door on New Hires"](https://www.4cornerresources.com/job-market-news/goldman-ai-5000-jobs-a-month-hiring-2026/) `[analysis]` · [Economy.ac — "AI-Driven Employment Shock"](https://economy.ac/news/2026/12/202612301005) `[analysis]`
- **AI/ML engineers face 63% talent shortage + 500,000+ open roles** (vendor-reported).

**The Goldman reading.** "The weakness has operated more through slower hiring than increased layoffs." — jobless claims sit at 181K (low). This is the **"hiring cliff"** framing, not the "layoff wave" framing. **Both are happening, but the cliff is bigger.**

**What this means for your profile specifically.**

- **If you're graduating 2027:** the "generalist SDE" lane is structurally shrinking; the AI-adjacent lane is structurally growing. **Your portfolio needs at least one piece of evidence that you belong in the AI-adjacent lane** — a public MCP server, a Claude integration with observable usage, a safety-pattern implementation, or a published eval harness. Zero AI-adjacent portfolio pieces is the fastest way to be screened out.
- **If you're graduating 2026 (now):** the Q1 hiring window **through February 2027** is the last standard-cycle window before the next model-release cadence accelerates entry-level displacement. **Apply broadly this week**, including to roles that look slightly below your level — getting in the door at a frontier-adjacent company at any level outperforms waiting for the perfect req.
- **Evidence-weighted targeting for the twin-track reader (you, specifically):**
  - **Anthropic** — Solutions / FDE / Integration. Post-IPO comp band leader.
  - **OpenAI** — FDE + Daybreak (Red/Finance/Healthcare if those materialize in Q1).
  - **AWS × Anthropic Enterprise Sales Engineer** — the "Bedrock + AI Factories" new req family from [`2026-12-02 TLDR`](../2026-12-02/00-tldr.md).
  - **Palo Alto Networks / CrowdStrike / Wiz / SentinelOne** — AI-security integration engineering (fastest-consolidating sub-sector).
  - **Mercor / Scale / Surge** — eval-ops roles (lower-competition entry lane to frontier-adjacent).

**Why it matters — three lenses.**

- **Job.** **The new-grad lane is the AI-adjacent lane, specifically.** Not "software engineer who used AI tools"; "software engineer who built the AI tools or the safety around them." Pattern-match your resume against the second description.
- **Startup.** **The founding-engineer market has the inverse dynamics: supply of experienced engineers is going up (MSFT buyout, Google Alphabet rebalancing in H1 2027), demand for founding engineers is bounded by seed deal count.** Founding engineer compensation is likely to stay flat/down in H1; equity > base is the right negotiation posture.
- **Insight.** **"Jobless growth" is a credible 2027-2028 scenario**, per BeInCrypto / Peter-Schiff-style framing. For personal planning, that argues for **investing hard in the AI-adjacent portfolio over the next 12 months**; the window to secure a frontier-adjacent role before the lane narrows further is approximately that long.

---

## 2. AI-security consolidation = the fastest-growing adjacent lane {#2-ai-security-lane}

**What changed this week.**
- Palo Alto → **Terra Security** (Dec 23, ~$450-550M) + **Clutch Security** (week earlier, ~$500M).
- **Ivanti ARTEX / Storm-3429 incident** shows the demand side is now visible at the enterprise level.

**The job-family map for AI-security as of today:**

| Role family | Hiring tier | Fit for CS grad |
|---|---|---|
| **AI Security Engineer / Model Risk Engineer** at Palo Alto, CrowdStrike, Wiz, SentinelOne | Top-tier, high intensity | Yes, with 1 safety-pattern portfolio piece |
| **AI Red Team Engineer** — offensive, Tier-1 labs + security vendors | High-skill niche | Yes, with CTF + NOCA-pattern work |
| **Incident Response — AI-Attack Specialization** | Fast-growing, less-crowded | Yes, GCIH + any AI-attack-tooling exposure |
| **Compliance Engineer — AI Export Controls** | New category post-S.6088 | Yes, if you have policy-adjacent background + Python |
| **Platform Security — LLM pipeline** at frontier labs | Competitive | Yes, if you shipped a secure-by-default MCP server |

**One-weekend positioning.** Combine today's NOCA MCP-server artifact ([`03` §1](./03-practical-skills-and-tools.md#1-nvidia-noca)) with a 1-page incident-response writeup (**"what an AI-attack response looks like, informed by the Ivanti Dec 21 incident"**) and you have two hire-signaling artifacts that specifically target the AI-security lane. Realistic Q1 interview-landing deliverables.

**Why it matters — three lenses.**

- **Job.** **AI-security is the single fastest-growing specialty where the "AI-adjacent + CS grad" profile is a strong match**, because the field is young enough that 10-year security veterans don't dominate it yet. The window is roughly the next 18 months.
- **Startup.** **AI-security startup acquisitions are exiting at <3-year timelines.** The founder-engineer with 2-4 years of AI + 1 year of security has the fastest realistic exit-math in the whole AI-startup landscape right now.
- **Insight.** **"Who defends against AI-automated attacks" is the biggest unsolved enterprise-ops question of 2027.** Whatever answer the market converges on will be worth hundreds of billions.

---

## 3. ANT at $2T + Nasdaq-100 inclusion = the compensation-expectations reset is global {#3-compensation-reset}

**The equity-compensation implications of ANT's week.**

- **Anthropic FDE comp band post-S-1 Exhibit 10.x disclosures:** confirmed **L4 FDE at $280-320K base + $450-650K total comp.**
- **ANT at ~$153 (vs. $83 IPO):** anyone who received Anthropic equity at IPO is now **+84%** on that tranche.
- **OpenAI FDE comp band:** $162-280K base + $350-550K total comp (private-company equity, unresolved IPO timing).
- **Palantir FDE-adjacent (Forward Deployed Software Engineer):** $135-145K base + equity (public, but legacy tier).
- **Big-4 consulting FDE (PwC / Deloitte / Accenture / EY):** $130-165K base + bonus, no equity.

**The structural read.**
- **Tier 1 (frontier labs at IPO or near it):** Anthropic post-IPO equity band is the ceiling. OpenAI equity is the highest-upside but highest-illiquidity; 2027 IPO repricing is the open question.
- **Tier 2 (frontier-adjacent):** Mercor + Scale + Surge + Sierra + Decagon — $220-280K base + equity. Equity liquidity depends on next raises / IPO.
- **Tier 3 (hyperscaler AI divisions):** AWS AI, Azure AI, GCP AI — $210-260K base + RSU. Liquid, lower upside.
- **Tier 4 (consulting FDE arms):** $130-180K base + bonus, no equity.

**For the twin-track reader: how to think about the number.**
1. **If your five-year goal is a startup:** take the frontier-adjacent role that gives you *the specific network edge* — Anthropic FDE for the Anthropic ex-founder network, OpenAI FDE for the OpenAI ex-founder network. The equity is a bonus; the network is the asset.
2. **If your five-year goal is a senior IC path:** optimize on the compensation band + public-stock liquidity. Anthropic (now public) and hyperscaler AI divisions win on this axis.
3. **If you're uncertain:** Anthropic FDE is the highest-expectation option across both paths right now. The post-IPO equity is real; the ex-founder network is unmatched in the industry.

**Why it matters — three lenses.**

- **Job.** **Anthropic's post-IPO comp band is now the public anchor.** You can cite it. In interviews (negotiation) and in 1:1s with mentors (reality-checking your trajectory), it is the reference point. Pre-IPO this number was secret; it isn't anymore.
- **Startup.** **A founder who worked at Anthropic for 2-4 years and exits with mid-7-figures liquid is now a very normal founder archetype.** The "Anthropic PayPal Mafia" is already minting. Watch the first public founder announcements in January.
- **Insight.** **AI-lab comp-band inflation is a 2027-2028 story.** Google DeepMind, Meta Superintelligence, xAI will all have to match or justify not matching. For the CS-grad reader this is pure tailwind on compensation bands across the lane you want to be in.

---

## 4. One Christmas-Eve reflection for your own quarterly review

**Where were you 12 months ago vs. today?** Map it against the hiring-split framing:
- **Profile 12 months ago:** generalist CS grad with coursework + traditional internship.
- **Profile today:** [fill in your artifacts honestly — MCP servers shipped, Claude integrations, safety patterns implemented, FDE write-ups authored, cold emails sent].
- **Delta the lane rewards:** ~1 published portfolio artifact every 2-3 months in the AI-adjacent lane, 3-5 cold emails per week to frontier-lab engineers, monthly re-read of [SOURCES.md](../SOURCES.md).

**One Jan 1 target to commit to.** Pick one of the three artifact lanes from [`03`](./03-practical-skills-and-tools.md):
1. **NOCA-pattern MCP server with public GitHub repo + README referencing the paper.**
2. **"Sign in with Claude" demo + screen recording, as a side-project component.**
3. **Opus 5.5 → 5.6 migration write-up for your own agent / project.**

**Pick exactly one. Ship by Jan 15.** Then put it in your application + take it to your next 3 interviews. The compounding comes from shipping, not from reading.

**→ See also:**
- Twin-track positioning history: [`2026-05-15/05`](../2026-05-15/05-career-and-startup.md), [`2026-05-16/05`](../2026-05-16/05-career-and-startup.md)
- FDE comp-band evolution: [`2026-12-01/05`](../2026-12-01/05-career-and-startup.md), [`2026-12-02/05`](../2026-12-02/05-career-and-startup.md)
- Startup-founding-engineer thesis: [`2026-11-14/05`](../2026-11-14/05-career-and-startup.md)
