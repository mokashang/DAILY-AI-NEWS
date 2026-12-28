# 05 — Career & Startup (2026-12-19)

The career and startup surface *moved* this week — the Anthropic Dec 18 safeguards post is the kind of policy that shifts which bullet-points appear on a competitive CS-grad-student resume. **This file is the action-plan for turning that shift into your Monday-morning edge.**

---

## 1. The Anthropic research-lane shift — rewrite your CV before Monday {#1-research-lane-shift}

### What the Dec 18 post implies for how Anthropic hires

Anthropic published a map of their internal strategic research priorities. The *blocked* categories (training data, tokenizers, architectures, optimizers, scaling) are the categories where **Anthropic uses Claude as a research partner internally** — meaning they are already staffed and executing. The *allowed* categories (interpretability, eval, scalable oversight, mechanistic analysis) are where **they want external help**.

If your CV research-interests paragraph currently says "pretraining efficiency," "scaling laws," "mixture of experts," or "efficient attention mechanisms," the **signal-value just dropped** at Anthropic:
- They have *already solved* the parts of these problems they care about internally.
- A new-grad or MLE candidate pitching on these areas now looks *12–24 months behind* their internal thinking.

If your CV research-interests paragraph says "mechanistic interpretability," "alignment," "evaluation benchmarks," "scalable oversight," or "mechanistic analysis of MoE routing," the **signal-value just rose**:
- Anthropic has explicitly said they want external help here.
- The research is undersubscribed; one good preprint can get you an email back.

### Specific CV-edit prompt — do this Saturday afternoon

**Before:** *"Research interests: large-scale pretraining efficiency, mixture-of-experts architectures, continual learning."*

**After:** *"Research interests: mechanistic interpretability of frontier-model internals (MoE-routing circuits, scaling monosemanticity for MoE); scalable-oversight protocols for long-horizon agents; evaluation harnesses for agentic benchmarks beyond WebArena."*

Note how the **after** version:
- Signals you read Anthropic's Dec 18 post (implicit).
- Names specific technical primitives (MoE-routing circuits) that match internal lab vocabulary.
- References current benchmarks (WebArena) and signals you know they're saturating.
- Does *not* claim you've done this research — it claims you're *interested* in it, which is what a grad-student CV should claim.

### Application timing

Mon Dec 21 is **Anthropic's Nasdaq-100 inclusion day**. Historically, tech companies see a **job-application spike in the week after a major index-inclusion event** (visibility jump). **Submit on Mon–Tue for weekday-of-inclusion arrival to the applicant tracking system.** Don't submit on Dec 22+ — your resume lands in a stack 3× larger than if you submit Mon.

**Three Anthropic reqs to filter for on Mon Dec 21:**
1. Research Engineer — Science / Interpretability
2. Applied Scientist — Safety / Alignment
3. Forward Deployed Engineer — Conjectures / Enterprise Biology

(The third req probably doesn't exist yet; watch for the posting over the week of Dec 21 — Conjectures grant review starts first week of Jan, so the FDE role posting precedes that.)

---

## 2. Weekend startup wedge — interpretability-tooling-for-F500 {#2-startup-wedge}

### The wedge

**Problem:** Every F500 deploying Claude / GPT / Gemini / Llama at material scale (>100 engineers, >$1M/yr API spend) will need an **external interpretability + behavior-audit tool** by H2 2027. Three forcing functions:
- **Regulatory:** EU AI Act compliance deadline for GPAI deployments is Feb 2027.
- **Insurance:** Lloyd's of London + major reinsurers started pricing AI-deployment liability policies in Nov 2026 — the premium drops with audit-evidence, drops more with external audit-evidence.
- **Audit-committee pressure:** post-Anthropic-IPO, every F500 audit committee will ask the CIO how they'd defend a model-deployment-caused loss in a shareholder lawsuit.

**Solution** (one of three candidate wedges):
1. **"Datadog for frontier-model behavior"** — SaaS that logs prompt + response at the API gateway, extracts features via dictionary-learning / sparse-autoencoders, flags behavior drift. **Hardest — requires interpretability research chops.**
2. **"Compliance-grade interpretability runbook"** — Services-first consulting that installs open-source interpretability tooling (Neuronpedia, TransformerLens, Anthropic's SAE libraries) at F500 customer, documents the behavior baseline, hands over an audit-ready report. **Easier — services business, FDE-style delivery model.**
3. **"Governance co-pilot for CIOs"** — product that ingests EU AI Act text + insurance policy text + customer's own AI-deployment inventory, produces continuous-compliance evidence package. **Mid-tier — requires regulatory domain depth more than interpretability depth.**

### Weekend MVP — pick #2 (services wedge)

Over the weekend, build:
1. **One-page "AI Deployment Audit Checklist" PDF.** Combines EU AI Act articles 9–15 (GPAI obligations) + Anthropic's published safety-evals schema + a 6-item sparse-autoencoder behavior-baseline.
2. **One-pager landing page** ("getai-audit.com" or similar). Lists the 20-point audit protocol you'd run as a 2-week engagement. Price: $25K per engagement.
3. **5 cold LinkedIn messages** to F500 CIOs / Chief Data Officers who have posted about AI-deployment in the last 90 days.

**No code required this weekend.** Code comes in week 2 after the first discovery call.

### Lenses

**→ Job.** **This is simultaneously a startup wedge AND a job-interview differentiator.** Walking into an on-site at Anthropic / Scale / Mercor / Irregular in Jan 2027 with a one-pager titled "AI Deployment Audit Checklist for F500 CIOs" **is the kind of artifact that gets you re-slotted into the FDE / Solutions lane within the hiring committee's discussion.** You are telling them: *I think about AI commercialization the way they do*.

**→ Insight.** **The "services first, product later" wedge is the post-ANT-IPO default for capital-light AI founders.** Pre-IPO, the venture-math incentivized "raise $10M seed, build a product no one asked for, hope." Post-IPO, with ANT trading at ~1.5T and OpenAI reporting revenue shortfalls, **seed investors are back to asking for "revenue in year 1."** A services-first wedge delivers that; a product-only wedge doesn't.

---

## 3. The market fork — two AI R&D stacks {#3-market-fork}

### What happened

Before Dec 18, every F500 ML team doing any kind of pretraining-adjacent research had essentially one copilot choice: Claude Code / Claude Opus, with GPT and Gemini as second-tier. **After Dec 18, that single market fragmented** into:

**Allowed surface (on Claude):** fraud detection, recommenders, applied CV / NLP, agent evaluation, interpretability, RLHF, safety research. **~80% of enterprise ML work.**

**Blocked surface (on Claude):** tokenizer design, architecture variants, optimizer tuning, pretraining-data curation at the recipe level, scaling-law experiments. **~20% of enterprise ML work — but it's the *high-prestige* 20%.**

For the blocked 20%, the default copilot stack now becomes:
- **Google:** Gemini + Vertex AI
- **Meta:** Llama 5 (open-weights) + llama.cpp / vLLM
- **Qwen:** Qwen 4 (Alibaba) — strong on tokenizer / multilingual-architecture research
- **DeepSeek V3-descendants** — open-weight MoE research

### The read-through for job-seekers

- **If you want to work on the blocked 20% (pretraining research)**: your employer-of-choice is now Google DeepMind or an open-weight-first shop (Together AI, Fireworks, Perplexity Labs, Meta AI).
- **If you want to work on the allowed 80%**: Anthropic is the stronger choice (better frontier model, post-IPO stability, clearer internal strategic alignment).

**For a CS grad student uncertain about which lane:** the 80% is a larger market by headcount, and the Anthropic-lane commute-into-FDE-land is well-trodden. **Pick the 80% lane for your first job; pivot to the 20% later from inside a frontier-lab network.**

### Three-month forecast — does Gemini follow?

**Base case (60% probability):** Gemini quietly ships an equivalent block by end of Q1 2027, probably framed as "safety-aligned research posture" rather than refusal. Why: DeepMind has a long safety-reputation; Alphabet's compliance posture makes a public safety policy a competitive asset.

**Alt case (30% probability):** Gemini explicitly *markets the inverse* — "we help you build AI, Anthropic doesn't." GCP sales team pitches "Gemini for ML R&D" through Q1 2027. Captures some F500 pretraining-pilot revenue.

**Tail case (10% probability):** Government regulators (EU AI Act, US NIST AI RMF) step in and mandate the Anthropic-style refusal across all frontier labs. Pushed by national-security concerns about model-development-rate acceleration. **This is the regulated-outcome case; watch Senate AI Working Group statements in Q1.**

---

## 4. Sunday publish protocol — your Dec 20 10am PT checklist {#4-sunday-publish-protocol}

### Saturday evening (tonight)

- [ ] Finish the first draft of the 500-word Anthropic Dec 18 safeguards analysis essay (outline in [`03` §3](./03-practical-skills-and-tools.md#3-weekend-essay)).
- [ ] Open a draft blog post on your personal blog / Medium / Substack. Title candidate: *"Anthropic's Pretraining Refusal Is a Moat, Not a Safety Policy."*
- [ ] Rewrite your CV research-interests paragraph (template in §1 above).
- [ ] Draft 3 cold-outreach LinkedIn messages targeted at Anthropic Research Engineer (Science) hiring managers. Save as drafts.

### Sunday morning

- [ ] 8am PT: reread essay, fix typos, polish the thesis paragraph.
- [ ] 9am PT: prepare the X/Bluesky thread (5 tweets, numbered).
- [ ] 10am PT: publish blog + post X thread simultaneously.
- [ ] 11am PT: cross-post to Anthropic Dev Discord (#news-and-discussion).
- [ ] 12pm PT: submit to r/MachineLearning with "D" flair.
- [ ] 1pm PT: submit URL to Hacker News.
- [ ] 2pm PT: **stop promoting. Switch to Monday prep.**

### Sunday afternoon (post-publish Monday prep)

- [ ] 3pm PT: load Anthropic careers page in a browser tab. Set alert for new reqs matching "Research Engineer Science" / "Applied Scientist Safety" / "Forward Deployed Conjectures."
- [ ] 4pm PT: review your rewritten CV one more time. Fix any typos.
- [ ] 5pm PT: prepare 3-5 target applications for Mon Dec 21 morning submission.
- [ ] 6pm PT: close the laptop, go for a walk. Mon Dec 21 is the market-moving day — rest before it.

---

## 5. One-week-ahead calendar (Mon Dec 21 → Sun Dec 27)

| Day | Action | Why |
|---|---|---|
| **Mon Dec 21** | 9:30 ET: watch ANT Nasdaq-100 inclusion open. Submit 3–5 Anthropic / adjacent applications. | Index-inclusion visibility spike; historical pattern of post-event hiring-pipeline activity. |
| **Tue Dec 22** | Send 3 cold-outreach messages to Anthropic Science / Interpretability team contacts. Reference your Sunday essay. | Pre-holiday window = highest reply-rate of year. |
| **Wed Dec 23** | Last pre-Christmas trading day. Read any analyst notes that dropped on ANT since inclusion. | Tactical market-info gathering for a founder / employee's equity thinking. |
| **Thu Dec 24** | Holiday rest. One side-project commit if available (Claude Code hook, interpretability-reading notes). | Maintain streak. |
| **Fri Dec 25** | Holiday. | — |
| **Sat Dec 26** | Review the week. Update [`ACTIONS.md`](../ACTIONS.md) with weekly completion. Plan Dec 27–Jan 3. | Continuity. |
| **Sun Dec 27** | Longform read: 2 of the 5 interpretability papers from [`04` §3](./04-research-progress.md#3-weekend-reading). Write 500-word synthesis. | Next weekend's artifact. |

---

## Pairs with prior editions

- [`2026-12-18 §1` — Anthropic Science hiring lane opens](../2026-12-18/05-career-and-startup.md#1-anthropic-science-lane) — the FDE / Research Engineer Science req thesis ties directly to today's CV rewrite recommendation.
- [`2026-12-17 §1` — FDE comp liquid post-unlock](../2026-12-17/05-career-and-startup.md#1-fde-comp-liquid) — $280–400K Custom Agents FDE band; still the number to anchor on.
- [`2026-12-02 §3` — AI Sales Engineer hiring surge](../2026-12-02/05-career-and-startup.md#3-ai-sales-eng) — the on-prem Bedrock lane that pairs with today's interpretability-services wedge.
- [`2026-11-14 §5` — FDE as #1 new-grad AI role](../2026-11-14/05-career-and-startup.md) — the broader lane context.
