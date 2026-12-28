# 04 — Research Progress

Date: 2026-12-18 (Friday)

Today's research story is the Conjectures catalog itself. **A production biology-research artifact produced by teams of Claude agents is simultaneously (a) the most interesting single piece of 2026 AI-for-science evidence, (b) a reframe of what "benchmark" means, and (c) a plausible answer to the "long-horizon reasoning is representational not budgetary" thesis published Dec 17.**

---

## 1. FRIDGE + the four preliminary wet-lab confirmations <a name="1-fridge-and-the-four"></a>

**Sources:** [Anthropic — Claude Conjectures (primary)](https://www.anthropic.com/conjectures) · [DataCamp — Claude Conjectures breakdown](https://www.datacamp.com/blog/claude-conjectures) · [Decrypt — Anthropic $100M to prove Claude wrong](https://decrypt.co/385368/morning-minute-anthropic-offers-100m-to-test-claudes-biology-ideas)

Anthropic reports **four conjectures with preliminary wet-lab support** from its own molecular-biology team:

1. **FRIDGE** — a **new family of RNA-guided enzymes that cut DNA**. Headline finding. If this holds up outside Anthropic's lab, it is a **new CRISPR-adjacent discovery vector** — i.e., a categorically different family of guided-nucleases, not an incremental variant of Cas9 / Cas12 / Cas13. **Replication risk: moderate-to-high** — RNA-guided enzyme claims have a well-documented false-positive track record in the field (the 2020 NgAgo controversy is the canonical reference). Watch for a second-lab result in Q1 2027.

2. **A bacterial enzyme that has puzzled scientists for ~50 years** — specifics not disclosed in the public summary; Anthropic claims Claude proposed the likely substrate-mechanism pairing and the lab confirmed it. **Replication risk: likely low if a defined substrate and reaction product are claimed.**

3. **A DNA-cutting enzyme in corals** — surprising because coral genomics is underexplored for nucleases. If real, opens a new taxonomic source for enzyme discovery.

4. **What may be the first described "self-splicing" proteins in animals** — self-splicing (inteins) is well-characterized in archaea + some bacteria. **An animal-kingdom example would be high-impact.**

**Why this cluster matters beyond the individual findings:**

- **Four hits is not four papers; it's four existence proofs.** Each is a candidate for a separate publication / separate lab's follow-up / separate biotech startup. Compare to AlphaFold's launch (2020), which was **one** marquee result (the structure prediction itself); **Conjectures is marquee-style quality at catalog scale**.
- **Discovery has shifted from "the model predicts a structure" to "the model proposes a mechanism."** Mechanisms are **compositional claims** (this + that + conditions → outcome) — categorically harder than structure prediction and categorically more scientifically valuable because they generalize to new experiments.
- **The curation step is the part the paper (when it drops) will have to justify most carefully.** Anthropic's molecular-biology team chose which of tens-of-thousands of ideas to pursue. That human-in-the-loop is where the signal gets concentrated — *but also where a critical reader will ask: was it Claude that found the signal, or was it the curator?* Expect the eventual paper to include ablation experiments on the curation step.

### Lenses

**→ Job:** The research-engineering job that lands at Anthropic in Q1 is **"Research Engineer — Conjectures curation infrastructure"**: the tooling that let curators spot FRIDGE in 10K candidates. Signals you'd want on your résumé: **retrieval + ranking over scientific literature, ML-for-biology, ablation study design**. A weekend-of-code building a toy curation-ranking demo over arXiv abstracts is the artifact.

**→ Startup:** The **"curation-as-a-service"** wedge. The Conjectures program will produce more hypothesis-generation cycles in 2027–28; **every one of them needs a ranking layer**. A seed-stage startup that builds ranking-over-hypotheses for biology (and extends to chemistry / materials) matches the shape of a $5B+ TAM by 2030.

**→ Insight:** The deeper reframing: AI for science has quietly bifurcated. **Structure prediction (AlphaFold-shaped, 2020–2024)** was about one task done 100M times. **Mechanism proposal (Conjectures-shaped, 2026+)** is about 100,000 tasks each done once. **The economics are different**: the first wants cheaper inference; the second wants better curation + evaluation. **If you are allocating weekend time in 2027, bet on the second curve.**

---

## 2. Conjectures as the new benchmark paradigm <a name="2-conjectures-as-benchmark"></a>

**Sources:** [Anthropic (primary)](https://www.anthropic.com/conjectures) + 2026-12-17 §9 context (Model-First Reasoning + adaptive-reasoning cluster).

**The reframe:** For 15+ years, benchmarks in AI have been **leaderboards** — a fixed test set + a scalar metric + a race. SuperGLUE, ARC, MMLU, HumanEval, SWE-Bench — all leaderboards. Each gets saturated, each gets replaced.

**Conjectures is not a leaderboard.** It is **a production artifact that demonstrates capability by producing real scientific output at scale**. The claim is not "Claude scored X on benchmark Y"; the claim is "**Claude produced 10,000 candidate biology ideas, from which 4 have already been wet-lab-confirmed, and the rest are open for the world to validate**." **This is closer to how real science evaluates itself** than any leaderboard: the question is whether the claims replicate, not whether the model hit a scalar.

**Why this matters now:**
- Pairs with the **Model-First Reasoning** thesis (Dec 17): long-horizon planning failures are **representational**. If representations are the bottleneck, **the way you demonstrate improvement is not by adding reasoning tokens — it's by showing that the representations produce useful work on downstream tasks that couldn't be faked by chain-of-thought gymnastics.** Conjectures passes this bar: you can't fake proposing FRIDGE.
- **Paired with adaptive-reasoning** (2610.12061, covered 2026-12-17): the decoder deciding **when** to spend reasoning budget is the micro-level claim; **Conjectures is the macro-level claim**. Both say the same thing: reasoning quantity ≠ reasoning capability.
- **Expect imitation from the other labs in Q1–Q2 2027.** DeepMind has the strongest parallel assets (AlphaFold + Isomorphic + CellGemma from Dec 10 + the Kinome megabatch from Dec 13). OpenAI will likely answer with an engineering-adjacent catalog (CAD + materials + algorithms rather than biology).

### Lenses

**→ Job:** If you're interviewing at any frontier lab in Q1, **study the Conjectures writeup end-to-end** — this is the "we don't do benchmarks the old way" moment. Interview answer: "*The Conjectures paradigm is production-first evaluation — Anthropic effectively released a leaderboard whose leaderboard positions are published scientific papers. I'd want to help build the equivalent for [your lab's chosen field].*"

**→ Startup:** Seed-stage opportunity: **"production-first evaluation infrastructure"** — the tooling that lets a lab generate, curate, publish, and track replication of a candidate-ideas catalog, in **any** scientific field. This is a horizontal tooling play with distribution into every university / industrial research lab.

**→ Insight:** Benchmarks die; **artifacts endure**. Twenty years from now no one will remember what score GPT-6.3 got on MMLU. Someone will remember that a catalog of Claude-generated biology leads produced a replicated CRISPR-adjacent enzyme family. **Optimize your work in 2027 for artifact-leaving, not leaderboard-climbing.** This applies to startup pitches, to papers, to open-source projects, and to résumé bullets.

---

## 3. AI biology is now an Anthropic distribution channel <a name="3-ai-biology-distribution"></a>

**Sources:** This edition §1 + §2 + [2026-10-14 Frontier Academy edition](../2026-10-14/) + Nov 17 Isomorphic Series C.

**Three major AI-biology moves in 60 days:**

| Date | Move | What it builds |
|---|---|---|
| 2026-10-14 | **Claude Frontier Academy** ($100M, 10K FDEs) | Supply-side: biology-literate FDE talent |
| 2026-11-17 | **Isomorphic Labs $5B Series C** | Demand-side: pharma-funded AI-biology spend |
| 2026-12-17 | **Claude Conjectures** ($100M in grants) | Marketplace: catalog + grantees + distribution |

**Read together: Anthropic has built a full three-sided market for AI-biology in 60 days.** The hiring pipeline (Frontier Academy FDEs), the enterprise customers (Isomorphic + the Terray-sized Series C's it unblocks), and the distribution + evidence layer (Conjectures) are all in place.

**Compare to AWS's 2010–2012 play:**
- 2010: AWS Start-Up Challenge + credits = supply (developers + startups).
- 2011: Netflix migrates to AWS = demand (enterprise anchor).
- 2012: AWS Marketplace launches = distribution + attachment layer.

**Anthropic's 2026 play is structurally identical.** This is not a coincidence; it's a template for scaling a platform into a new vertical. **Next bet:** the equivalent three-sided move for **AI + legal** or **AI + materials-science** probably launches in H1 2027. Watch which is first. If I were in Anthropic Ops, I'd bet legal first (TAM is higher per customer; fewer regulatory moats than biology).

### Lenses

**→ Job:** The "biology-literate Research Engineer at Anthropic" role is net-new as of today, but **the "legal-literate Research Engineer" role is coming in H1 2027**. If you have any legal background (undergrad pre-law, parent who's a lawyer, two cases of personally dealing with the bar), **start now**.

**→ Startup:** Three-sided market moves tell you **what Anthropic will *not* build**. They won't build the CRO-matching marketplace for Conjectures grantees (that's the demand-side tool, not the platform). They won't build the ELN / lab-ops tool. They won't build the hiring marketplace for biology-literate FDEs. **These are your opportunities.**

**→ Insight:** Watch the distribution of **$100M bets** from the frontier labs over the next 6 months. Each $100M is the seed for a full three-sided market move in a new vertical. **The labs' 2027 competitive differentiation is going to be which 3–5 verticals they anchored platforms in, not which model benchmark they led.**

---

## Pairs with prior editions

- **2026-12-17 §9 — Model-First Reasoning + adaptive reasoning cluster** (the representational-bottleneck thesis Conjectures is evidence for)
- **2026-12-02 §7 — "Why Reasoning Fails to Plan" + LAMB + PORA** (the planning-not-scale thesis; Conjectures is the "it's planning + curation" existence proof)
- **2026-11-17 — Isomorphic $5B Series C** (demand-side of the AI-biology three-sided market)
- **2026-10-14 — Claude Frontier Academy** (supply-side)
- **2026-09-10 — model fatigue** (why single-model benchmarks lose relevance)
