# 05 — Career & Startup (2026-12-10)

Three concrete career shifts crystallized this week:

1. **FDE new-grad postings have become dense enough to need their own job board** ([open-fde.ai](https://open-fde.ai/jobs/)). This is the first time the FDE category has had category-leading infrastructure.
2. **Anthropic's Dec 8 crypto ban creates a new resume keyword** — "capability-boundary-aware applied cryptography / safety." For CS students with security interest, the 2-week window to write a public explainer is uniquely valuable.
3. **The ANT lockup + Nasdaq-100 overlap compresses the Anthropic-diaspora window** to Jan 15 – Feb 15, 2027. That's when the first wave of founder-grade capital arrives at seed/angel markets.

---

## 1. FDE new-grad hiring density — open-fde.ai is now the category-leading board {#1-fde-density}

**What happened.** [**open-fde.ai**](https://open-fde.ai/jobs/) has emerged as the density-leader for Forward Deployed Engineer new-grad postings. Current postings visible this week include:

| Company | Location | Date posted | Band (where disclosed) |
|---|---|---|---|
| **C3 AI** | Redwood City | Oct–Dec 2026 | Not disclosed; C3 historical: $140–170K base |
| **Chalk** | SF / NY | Nov 10, 2026 | Up to **$180K base** (Spring 2027 start) |
| **Netic** | SF | Nov 2026 | **$138–160K base** (multiple hires) |
| **Applied Intuition** | Sunnyvale | Nov 2026 | **$130–158K base** (Dec 2026 grads eligible) |
| **Domino Data Lab** | Various | Nov 2026 | Not disclosed |
| **EpiSci** | Various | Nov 2026 | Not disclosed |
| **Applied Intuition Tokyo** | Tokyo | Nov 2026 | First Japan class |

Sources: [C3 AI posting](https://c3.ai/job-description?gh_jid=8804558002) `[primary]` · [Chalk posting (Ashby HQ)](https://jobs.ashbyhq.com/chalk/927c74a5-1b40-490d-b3be-a29baec4db6f) `[primary]` · [Applied Intuition Tokyo](https://www.dreamworkhq.com/job/19a27ad0-4d3b-4589-b447-2c675079f75f) `[primary]` · [Netic posting](https://www.builtinsf.com/job/forward-deployed-engineer-fde-new-grad-2026-2027/10212029) `[secondary]` · [open-fde.ai](https://open-fde.ai/jobs/) `[aggregator]`

**What these numbers mean relative to the Anthropic FDE band.**
| Tier | Base | Total Comp (approx.) |
|---|---|---|
| **Anthropic FDE L4** | **$280–320K** | **$450–650K** |
| OpenAI FDE | $162–280K | $350–550K |
| **Chalk FDE new grad** | **$180K** | $220–280K (est.) |
| **Netic FDE new grad** | **$138–160K** | $180–230K (est.) |
| Palantir FDSE new grad | $135–145K | $180–230K |

**Reading the band:** Anthropic sits as the ceiling (as noted in [`2026-12-02` §2](../2026-12-02/05-career-and-startup.md#2-fde-bands)). **Chalk at $180K is the most aggressive seed-stage FDE band** — this is the signal that small-but-well-funded AI startups are now paying ~1.3× Palantir's band to pull FDE talent.

**What Netic actually does (as example of the category).** Infrastructure platform for AI startups; FDE embeds with specific customer teams. The description is notable: "**multiple hires**" means Netic is scaling their FDE org 5+ at once, not 1 at a time. **"Multiple hires" in a posting is itself a signal of a company that has secured enterprise revenue momentum** — Netic is not alone this week; Mecka and Applied Intuition both have multi-hire FDE postings up.

**Why it matters — three lenses.**

- **Job.** **The optimal application strategy for Q1 2027 is a 3-pronged portfolio: 1 frontier-lab (Anthropic FDE), 2 series-A-to-C (Chalk, Netic, Cognition), 2 enterprise-AI-FDE (C3 AI, Applied Intuition).** Apply to all 5 in parallel. Use the same core artifacts (REVIEW.md, Bedrock audit-log script, MCP-skill demo from [`03`](./03-practical-skills-and-tools.md)) to populate the portfolio section of each application.
- **Startup.** **FDE hiring density at seed-to-Series-C AI companies has become a leading indicator of who's winning in enterprise AI.** Instead of tracking funding rounds, track how many FDE postings a company has open. Chalk at 1 slot, Netic at "multiple", Mecka at multiple → signal strength ordered strongest-first. **If you're evaluating a startup to join (not just pitching to), their FDE posting count tells you how fast they're shipping to customers.**
- **Insight.** **FDE as a role category is finishing its 18-month "specialist role" phase and entering its "generic high-performance tech role" phase.** When a role gets its own job board, its own band-visibility, and multi-hire postings, it has graduated from specialty to standard. **In 2 years FDE will be as common as "DevOps Engineer" was in 2015** — meaning competition will intensify, bands will moderate, and the differentiator will be depth-of-portfolio, not depth-of-category-fit.

---

## 2. Anthropic's crypto ban creates a new resume keyword: "capability-boundary-aware applied cryptography / safety" {#2-crypto-safety-roles}

**What happened.** The Dec 8 Anthropic cryptography ban (see [`01` §1](./01-big-lab-moves.md#1-anthropic-crypto-ban)) creates a **new category of applied-safety role** at frontier labs: engineers who understand (a) what specific category-level policies apply to a workload, (b) how to design product features that live on the right side of those policies, (c) how to emit audit traces proving compliance.

**Why this is a specific CS-grad opportunity.**
- You don't need to be a PhD cryptographer.
- You **do** need to be able to distinguish "developing new encryption attacks" from "fixing bugs in cryptography code" from "adding encryption to applications" from "studying quantum algorithms unrelated to cryptography."
- The Anthropic Dec 8 policy document is **~1,200 words of specific category definitions** — reading it carefully and being able to cite specific permitted-vs-prohibited examples is a 90-minute study investment that becomes a differentiating interview answer.

**The three CS-grad-sized portfolio moves that work here.**

1. **Public-blog explainer (~400 words).** Title: "What the Anthropic Dec 8 Cryptography Policy Does and Doesn't Prohibit — a Working Engineer's Read." Publish on personal blog or [dev.to](https://dev.to/t/ai). Share on X with `@anthropic` tagged. **This becomes grep-able for Anthropic Trust & Safety recruiters' sourcing searches** (they absolutely search for "Anthropic policy Dec 8" in LinkedIn / Google).

2. **Defensive-crypto-audit demo (~200 lines of code).** A small CLI tool that reads a diff, identifies cryptographic-primitive usage (AES, RSA, elliptic curves, PBKDF2, bcrypt), and asks Claude Haiku to flag implementation mistakes against a known-bad-pattern library (e.g., ECB mode for symmetric encryption, static IVs, broken PRNGs). **This is defensive-side** — hardening, not attacking. Compliant with Dec 8 policy. **Publish on GitHub with a README citing the Dec 8 policy as motivation.**

3. **Audit-log SDK (~60 lines).** The `audit.record(session_id, model, capability_category, user_intent)` snippet from [`03` §2](./03-practical-skills-and-tools.md#2-simon-inflection). Publish with a README explaining how it helps you prove to a regulator-or-auditor that your product only used Claude for policy-permitted categories.

**Who hires for this category.**
- **Anthropic Trust & Safety** (direct) — the team that wrote the Dec 8 policy. Current postings not visible but expect Q1 hiring.
- **Anthropic Solutions / FDE** (indirect) — enterprise FDEs who deploy Claude into regulated industries need capability-boundary fluency.
- **OpenAI Preparedness** (direct) — the team positioning OpenAI's response. Expect a similar policy drop in Q1.
- **Big-4 consulting AI practices (Accenture, Deloitte, EY, PwC)** — enterprise deployments need compliance-aware consultants.
- **Compliance-tooling startups** (not yet funded, will be Q1).

**Why it matters — three lenses.**

- **Job.** **Capability-boundary fluency is the keyword that will differentiate the 20,000 "I built a Claude app" portfolios in Q1 2027.** Writing one explainer blog + one defensive demo moves you from "generic AI-engineer applicant" to "candidate who understands post-Dec-8 Claude deployment constraints." **Specifically relevant for Solutions Engineering, Trust & Safety, Applied Safety, and FDE tracks.**
- **Startup.** **Compliance-audit-SaaS-for-AI is a specific seed wedge.** The combination of (a) Dec 8 Anthropic policy, (b) Nov 10 Managed Agents compliance track, (c) OpenAI's comparable policy expected in Q1, (d) EU AI Act Articles 6–15 enforcement starting Feb 2027 means there is a 3-vendor hiring surge. **Five founders will start this company between now and Mar 2027. One will raise seed by June 2027.**
- **Insight.** **Policy is a product-design surface for frontier AI now.** This changes how the "AI engineer" job description reads. One year ago: "can build AI applications." Today: "can build AI applications that comply with lab-specific capability boundaries." Expand your portfolio accordingly.

---

## 3. The ANT lockup + Nasdaq-100 overlap compresses the Anthropic-diaspora window to Jan 15 – Feb 15, 2027 {#3-ant-overhang}

**The founder-diaspora arithmetic.**

- **Dec 15, 2026:** First lockup tranche — ~303M shares. Insiders who sell face ~26% short-term-capital-gains rate; most will hold.
- **Jan 5, 2027:** Second tranche — ~303M shares. Same tax treatment.
- **Jan 19, 2027:** Third tranche — ~353M shares. Still short-term capital gains, but the cumulative paper wealth is now large enough that **tax-cost-of-selling is no longer the dominant decision factor** for employees who want to exit to found companies.
- **Feb 2, 2027:** Fourth tranche — ~353M shares. Long-term capital gains don't kick in until **May 2027** (one year after the IPO lock), but **operational founder-cash availability is highest** in this window.
- **May 2027:** Final founder-cohort release. First "clean" long-term-capital-gains exit.

**What this means for Anthropic-diaspora founder announcements.**
- **Dec 15 – Jan 14:** Zero founder announcements (noise-level only). The tax cost is prohibitive; the social cost of being first is high.
- **Jan 15 – Feb 15:** **First wave of visible "I left Anthropic to start X" posts.** The social signal has established that senior employees are moving on; the paper-wealth threshold has been crossed.
- **Feb 15 – Apr 15:** Second wave. Diaspora coverage becomes normalized.
- **May 2027+:** Long-term-capital-gains kicks in; founder-cohort-level departures.

**Pre-seed/angel outreach calendar for this diaspora.**
- **Now through Jan 15:** Build relationship infrastructure. Follow 5–10 Anthropic senior ICs on X / LinkedIn. **No pitch yet.** Just read their posts, like-and-engage occasionally.
- **Jan 15 – Feb 1:** When the first announcements land, be ready with a **3-sentence cold-DM template** — specific to the founder's background, not generic, offering one useful introduction (not asking for a meeting).
- **Feb 1 – Mar 1:** This is when Anthropic-alum founders are hiring founding engineers. **If your portfolio has FDE-adjacent artifacts** (MCP server, REVIEW.md commits, audit-log SDK), you have the signal they want.
- **Mar 1 – May 1:** Seed rounds close. Your founding-engineer window closes. Pivot to Series-A hires at the companies you missed.

**Why it matters — three lenses.**

- **Job.** **If you want to join an Anthropic-alum founder's company as #1–5 hire, the first 45 days of 2027 are the single highest-leverage window of the year.** Prep your cold-DM templates this weekend. Update your LinkedIn to include **(a) one Claude-shipped artifact, (b) one Bedrock/MCP-shipped artifact, (c) the Anthropic policy-literacy signal from §2 above**.
- **Startup.** **If you yourself are thinking about founding, this is also when the market for co-founders coalesces around the diaspora.** Identify 3 Anthropic alumni whose public interests match yours; use the Jan 15 – Feb 15 window to connect with them as peer-founders, not as recruits.
- **Insight.** **The Palantir-diaspora template says 10–15% of senior IC alumni start companies within 24 months post-IPO. The Twitter-diaspora template says 3–5%.** Anthropic sits between the two because IPO-wealth is high (favoring Palantir-path) but tech-culture-of-restlessness is lower than Twitter-circa-2022 (favoring lower rate). **Bet: 7–10% of senior ICs start companies by Nov 2028**; that's ~80–120 new companies out of Anthropic alone. **The AI-startup landscape will look materially different by mid-2027 for that reason alone.**

→ Thread connects: [`2026-09-10`](../2026-09-10/01-big-lab-moves.md) → [`2026-11-14`](../2026-11-14/01-big-lab-moves.md) → [`2026-12-01`](../2026-12-01/01-big-lab-moves.md) → [`2026-12-02`](../2026-12-02/05-career-and-startup.md).

---

## 4. Action checklist for this week (for the CS-grad-targeting-2027-starts profile)

**Today (Thursday Dec 10).**
- [ ] Pull Claude Code to 2.1.340; run `/code-review high` on one personal repo; commit the `REVIEW.md`.
- [ ] Read the Anthropic Dec 8 cryptography policy document end-to-end (~1,200 words, ~8 minutes).
- [ ] Bookmark [open-fde.ai/jobs](https://open-fde.ai/jobs/) and skim this week's postings.

**Weekend (Dec 13–14).**
- [ ] Draft a 400-word public blog post on the Dec 8 crypto ban (see [`03` §3](./03-practical-skills-and-tools.md#3-weekend-build)).
- [ ] Ship one of: (a) defensive-crypto-audit demo, (b) audit-log SDK, (c) MCP-skill-with-Claude demo.
- [ ] Update LinkedIn with (1) `/code-review REVIEW.md` repo link, (2) one new artifact from above, (3) "Anthropic policy-literacy" keyword in your summary line.

**Next week (Dec 15–19 — triple-event week).**
- [ ] Monitor ANT price action around Dec 15 lockup and Dec 21 Nasdaq-100 add. Note the magnitude of the move (ballpark % change) for interview talking points.
- [ ] Watch for first wave of Anthropic-employee public-sell announcements (SEC Form 144 filings become public). Add names to your "diaspora watch" list for Jan 15 outreach.
- [ ] Apply to Chalk, Netic, C3 AI, Applied Intuition FDE new-grad postings if you have Spring 2027 availability. Don't wait — FDE postings close faster than SWE postings.

**End of December.**
- [ ] Read Simon Willison's annual roundup (will drop ~Dec 31).
- [ ] Review this `ME.md` file (at repo root) and update your 2027 goals based on how the diaspora-window looks by then.

---

## 5. Threads to watch next week

- **ANT price behavior around Dec 15 + Dec 21.** This is the data-point that calibrates every founder-diaspora analysis.
- **Cognition's first FDE postings post-$78B.** Expected on [open-fde.ai](https://open-fde.ai/jobs/) within 2 weeks.
- **OpenAI Residency 2026 close date.** Probably in the next 2 weeks. Check [openai.com/careers](https://openai.com/careers/).
- **Anthropic AI Safety Fellowship 2027 cohort.** Expected posting mid-to-late December.
- **The first "Anthropic policy-literate" blog post from your peers on X.** First-mover advantage expires fast; publish this weekend.
