# 05 — Career & Startup

Date: 2026-12-18 (Friday)

Three career/startup moves today: **(1) a net-new Anthropic Science / Applied Scientist hiring lane just opened, (2) three biotech startup wedges are addressable this weekend, (3) and the exact 60-minute Conjectures-reading brief that turns today's news into Monday's résumé line.**

---

## 1. Anthropic Science / Applied Scientist / Conjectures-FDE — the net-new hiring lane <a name="1-anthropic-science-lane"></a>

**Sources:** This edition §1 + [Anthropic Careers page](https://www.anthropic.com/careers) · prior-week FDE band data in [2026-12-17 §1](../2026-12-17/05-career-and-startup.md#1-fde-comp-liquid).

**What opened up today:**

Yesterday there was no public **Research Engineer (Science)** or **Applied Scientist (Molecular Biology)** or **FDE (Conjectures program)** posting at Anthropic. In 2–4 weeks there will be. **The Conjectures program cannot run at $100M scale without (a) engineers maintaining the curation infrastructure, (b) scientists reviewing grantee submissions, (c) FDEs supporting grantees who are not Claude-expert.**

**Estimated role shapes** (inferred from program structure, not posted job descriptions yet):

| Role | Scope | Residency | Likely band (projected from 12-17 FDE bands) |
|---|---|---|---|
| **Research Engineer (Science infra)** | curation ranking + VIA-align maintenance + mgdb connector | SF or remote | $280–$400K TC |
| **Applied Scientist (Molecular Biology)** | review grantee submissions + prior-art adjudication + wet-lab liaison | SF (hybrid) | $320–$500K TC |
| **Forward Deployed Engineer — Conjectures** | onboard grantees to Claude Enterprise + build program-specific tooling | SF + travel | $280–$420K TC |

**None of these require a bio PhD.** The ideal candidate for (1) is a CS grad student who has **spent a weekend reading the catalog + using VIA-align + mgdb**. The ideal candidate for (3) is already-applied FDE applicants from the Oct–Dec wave, **differentiated by one bio-literacy signal**.

### The 2-week action plan

| Day | Action |
|---|---|
| Fri Dec 18 (today) | Create a github.com/<you>/conjectures-reading-club repo. Add a README explaining what Conjectures is, in your words. |
| Sat Dec 19 | Browse the catalog end-to-end (90 min). Pick 3 conjectures from different sub-domains. For each, write a 3-sentence mechanism summary + 1 falsification test. |
| Sun Dec 20 | Publish a ~400-word blog post: *"What I learned reading 10 Claude Conjectures"*. Post to [your personal blog or dev.to]. Quote-tweet an adjacent researcher. |
| Mon Dec 22 | Check Anthropic careers page: filter for "Science" and "Research Engineer." If a new req is posted, apply **same day** with the repo + blog in the application. |
| Dec 22–Jan 5 (holiday window) | Cold-email one Anthropic Science-adjacent person per day with the question: *"I built [tool X] on top of mgdb this holiday — is this useful for your team?"* **Low-inbox season = highest reply rate.** |
| Jan 5 (Mon) | Apply to any Anthropic posting that mentions "Conjectures," "Science," "Applied Research." |

### Comp ranges to anchor expectations

From [2026-12-17 §1](../2026-12-17/05-career-and-startup.md#1-fde-comp-liquid), post-ANT-unlock liquid bands:
- **L4 FDE:** $280–$320K base + $450–$650K TC.
- **Custom Agents FDE:** $280–$400K base.
- **Staff FDE / Head of FDE** live postings (London / Munich / SF / NYC / Seattle).
- **Applied Scientist** historically prices 10–20% above FDE base.

**For a CS grad student targeting a 2027 start, these bands are available and real** — ANT equity is now liquid, so RSU value is a mark-to-market number, not a promise.

### Backup options if Anthropic Science doesn't post by Jan 15

- **Isomorphic Labs** (DeepMind drug-discovery spinout; raised $5B Series C Nov 17): ML / research-engineering roles open; **the closest demand-side comp to Conjectures**.
- **Terray Therapeutics** (just raised $157M Series C Dec 16): early-stage AI-biology ML engineering.
- **Mercor + Irregular**: if you want the eval / red-team adjacency, the Dec-15 funding rounds mean both are hiring aggressively Q1 2027.
- **Google DeepMind CellGemma team** (Dec 10 Gemma-4-based cell-response model): biology-adjacent ML research.

---

## 2. Three biotech startup wedges addressable this weekend <a name="2-biotech-wedge"></a>

**Framing:** Conjectures created a $100M distribution event with structural gaps Anthropic will not fill. **Each gap is a seed-stage opportunity.**

### Wedge A: CRO-matching marketplace for Conjectures grantees

- **Problem:** Each grant is $120K cash. **Many grantees won't have a wet-lab with capacity for the specific assay.** CRO marketplace shortens time-to-first-result.
- **TAM anchor:** If Conjectures funds ~500 grants in year-one, and ~60% need some CRO capacity, that's **~300 experiments at ~$30–80K each in CRO spend = $9–24M GMV**. At 15% take-rate, the vendor earns $1.4–3.6M in GMV commissions. **Small but real seed-stage ARR for a solo founder.**
- **Expansion path:** The tool extends to **every AI-generated biology hypothesis**, not just Conjectures. The $9–24M year-one is the wedge; the 2028–30 opportunity is the CRO booking layer for AI-biology at scale (TAM ~$500M+).
- **Why you'd win:** Two-sided market with small liquidity requirement to start. The hard part is (a) grantee list (Anthropic will publish it), (b) CRO relationships (a weekend of cold email).

### Wedge B: Replication-management + registry for AI-generated biology claims

- **Problem:** FRIDGE + 3 other Conjecture claims will need independent replication. **There is no canonical venue for "AI-generated biology claim → replication status."** Preprint servers don't track replication.
- **TAM anchor:** Narrow — **this is more a public-goods / open-source play than a revenue startup.** But: the registry becomes the de-facto Google-Scholar-for-AI-generated-biology-claims, and **sits upstream of insurance + due-diligence + VC-diligence spend** on the resulting discoveries.
- **Expansion path:** Turn into a **professional / institutional subscription** for biotech VC due-diligence desks.
- **Why you'd win:** First-mover + credibility. Harder to monetize year-one but builds **the most defensible moat** of the three.

### Wedge C: VIA-align + mgdb developer-tooling wrapper

- **Problem:** VIA-align + mgdb are released raw. **The first developer tool that packages them into a "install this one thing, write this one Python function, get a structured mechanism proposal" API will capture the long tail.**
- **TAM anchor:** Developer-tooling for biology is small (~$200M market) but **high-margin** and **has default-distribution if Anthropic links to it from Conjectures docs**.
- **Expansion path:** Extend to every protein / DNA / small-molecule analysis workflow, then to materials-science when Anthropic launches the materials version in ~Q2 2027.
- **Why you'd win:** The weekend-engineer play. You can ship v0 by Christmas, get 100 GitHub stars by New Year's.

### The weekend plan if you pick one

1. **Pick wedge.** My rank for a CS grad student working solo: **C (shippable this weekend) > A (needs cold-email volume) > B (long-game, public-goods).**
2. **Ship v0.** Pick one conjecture → write a Python function that walks the catalog → mgdb → VIA-align → returns a structured mechanism proposal. GitHub repo + 2-page README.
3. **Share.** Post to Hacker News on Monday morning (10 a.m. ET). Quote-tweet one Conjectures-adjacent researcher. Email the Anthropic Science team cold with the link.

### Pairs with prior editions

- **2026-12-17 §12 — "misuse-detection-as-a-category"** (adjacent wedge; biology is the current one)
- **2026-11-29 §3 — MCP Skills over MCP** (the SDK layer under wedge C)
- **2026-10-14 — Claude Frontier Academy** (supply-side funnel to the biology talent market)

---

## 3. The 60-minute Conjectures reading brief (today's "one thing") <a name="3-the-60-min-brief"></a>

**Why:** Among CS grad students globally, <500 will spend 60 min reading the Conjectures catalog this weekend. Among new-grad applicants for Anthropic Science roles in Q1 2027, **~20,000 will apply**. The 60 minutes puts you in the **<3% signal band** for the lane.

### Timer breakdown

| Minutes | Activity | Deliverable |
|---|---|---|
| 0–10 | Load [conjectures.claude.com](https://www.anthropic.com/conjectures). Read the preamble + methodology. | None — just prime. |
| 10–30 | Browse 10 conjectures at random across ≥4 sub-domains (enzymology / plant / viral / animal / microbial / structural / regulatory / medical). For each: read mechanism in <2 min. | 10 Markdown bullets in a scratch file, one per conjecture. |
| 30–45 | Pick ONE you understand well enough to explain to a non-biologist. Write 3-sentence summary. Write 1 falsification test a wet lab could run for <$10K. | 1 structured note (~150 words). |
| 45–60 | Open a fresh document. Write a ~400-word draft: *"What I learned reading 10 Claude Conjectures: [the one I'd bet on]."* Publish Sunday. | ~400-word draft; publish-ready. |

### Blog post structure (the draft)

- **Opening paragraph (~50 words):** What Conjectures is in plain English + the one you picked.
- **Section 1 (~120 words):** Why you think that one matters — biology-literate or CS-literate framing OK, just **be specific** about what would change if it replicates.
- **Section 2 (~120 words):** One honest critique — what you'd want to see in the replication paper that isn't in the catalog yet.
- **Section 3 (~100 words):** What this means for the next 12 months — AI-biology distribution, the hiring surface opening, and your personal take.
- **Closing CTA (~30 words):** Link to [conjectures.claude.com](https://www.anthropic.com/conjectures) + invite responses.

### Posting checklist

- [ ] Publish Sunday ~10 a.m. PT (Sun-morning blog window is high-reply).
- [ ] Share on X with a quote-tweet of a Conjectures-adjacent Anthropic researcher (Jared Kaplan, Dario Amodei, or the molecular-biology team lead).
- [ ] Share in the Anthropic Dev Discord's `#feedback-and-ideas` or `#community` channel.
- [ ] Share in r/MachineLearning with a neutral, substantive framing (titled: *"A reading of Anthropic's new Claude Conjectures biology catalog"*, not *"omg AI invented CRISPR"*).
- [ ] Share with any lab-adjacent group chat you're in; **direct personal signal >> any public post**.
- [ ] Link from your GitHub profile README + your resume's "selected writing" section.

### Expected outcome

- **Short-term (Mon Dec 22):** You have a ~400-word artifact you can link from a job application. **That alone is above median** for Q1 2027 Anthropic Science applicants.
- **Medium-term (Jan 15):** You've cold-emailed 10 Anthropic Science-adjacent people with the blog. ~20% reply rate on holiday-season cold emails ≈ 2 replies. One of those becomes a referral or an informal chat.
- **Long-term (Q1 2027):** You're on the shortlist for the first-wave Science hiring round.

---

## Pairs with prior editions

- **2026-12-17 §1 — FDE comp now liquid** (comp bands you'd anchor to in a new-lane negotiation)
- **2026-12-02 §10 — MSFT 60K buyout destinations** (the parallel macro job-market move; Palantir-2015 base rate applies)
- **2026-11-29 (Sun before Dec-1 cliff) — fire-5-FDE-applications action plan** (same muscle, bio-adjacent lane)
- **2026-10-14 — Claude Frontier Academy** (the hiring wave whose second cohort is about to open)
