# New / Emerging That Matters — 2026-12-23 (Wednesday)

Three emerging threads today: (a) Anthropic ships a public GitHub dataset of 222 Claude-authored crypto notes, (b) Baseten's $3B Series G at $30B valuation (Dec 3) puts the inference-layer-of-AI on the standalone-category map, (c) the "two safety stacks" split (OpenAI Voyager vs Anthropic Constitution v2) crystallizes as a strategic choice founders now have to pick between.

---

## 1. Anthropic publishes 222 Claude-authored cryptography notes to GitHub (Dec 22) {#1-claude-crypto-notes}

`[aggregator]` [aiweekly — Anthropic posts 222 Claude-authored crypto notes](https://aiweekly.co/alerts/anthropic-posts-222-claude-authored-crypto-notes) · `[secondary]` [Tech Yahoo — Anthropic posts Claude's research on quantum-proofing Bitcoin and Zcash](https://tech.yahoo.com/ai/claude/articles/anthropic-posts-claudes-research-quantum-211930650.html) · `[secondary]` [TheStreet Crypto — Anthropic publishes Claude's notes on Bitcoin's security](https://thestreet.com/crypto/markets/anthropic-publishes-claudes-notes-on-bitcoins-security) · `[analysis]` [BeInCrypto — Anthropic encryption papers impact on Bitcoin quantum plan](https://beincrypto.com/anthropic-encryption-papers-bitcoin-quantum-plan/)

**What dropped.** A public GitHub repository of Claude-written cryptography research notes. **Source counts disagree: aiweekly reports 222, TheStreet reports 99.** The content includes:

- Post-quantum signature analyses for **Bitcoin** (BIP 360 / BIP 361 discussion drafts).
- Post-quantum signature analyses for **Zcash**.
- Earlier work on the four Nov 30 Anthropic papers around theoretical weaknesses in NIST module-lattice problems (ML-KEM, ML-DSA); Anthropic's own GitHub README notes the algorithms are "not practical for the settings ML-KEM and ML-DSA use."

**The context trail.** This repo is the *archived* research Anthropic could legally publish *before* the Dec 8, 2026 internal policy that blocks Claude from developing new cryptanalytic methods ([covered in 2026-12-08–2026-12-17 editions](../2026-12-17/01-big-lab-moves.md)). It is also the sibling announcement to the July 2026 **Claude Mythos / HAWK-256** result (cut HAWK-256 effective key strength in half at ~$100K of compute; not used by Bitcoin's migration drafts).

**Why this matters (Insight).** Two downstream signals: (a) **the dataset is a public training corpus of Claude-style mathematical / cryptographic prose** — anyone building a crypto-research tutor model can distill on this without IP exposure; (b) **the publication pattern is the one Anthropic will keep repeating** — refuse new work on a topic (Dec 8), then publish the existing memory as a legitimizing move (Dec 22). Watch for this pattern applied to LLM-pretraining-research in Q1 2027.

- **Job:** For a CS grad student targeting research-adjacent Anthropic roles (Research Engineer, Science FDE), reading the 10 most-starred notes in this repo within a week and writing a 300-word takeaways post is a direct interview-prep artifact. The Anthropic hiring team will recognize the material instantly.
- **Startup:** Three wedges — (a) a verified-replication registry for Claude-authored cryptographic claims (Science's "AI proofs need independent verification" problem meets public dataset), (b) a tutor-model-wrapper on the published corpus for crypto-curious engineers ($20/mo), (c) a "diff tool" that tracks when Anthropic publishes previously-confidential research after a refusal policy ships.
- **Insight:** Anthropic is treating *refusal policies* as moat and *post-refusal archive dumps* as PR. The pattern is: Oct refusal → Dec archive → Jan analyst reports → April competitor response. Price the Anthropic calendar on this cycle for the first half of 2027.

---

## 2. Baseten $3B Series G at $30B valuation — AI inference is a standalone category (Dec 3) {#2-baseten-30b}

`[primary]` [SiliconANGLE — AI cloud provider Baseten raises $3B](https://siliconangle.com/2026/12/03/ai-cloud-provider-baseten-raises-3b-more-in-funding/) · `[secondary]` [citybiz.co — Baseten Raises $3B Series G at $30B Valuation](https://www.citybiz.co/?p=941591) · `[analysis]` [thenextweb — Baseten funding frenzy pours $1.5bn into AI inference](https://thenextweb.com/news/baseten-13-billion-valuation-blackbird) · `[aggregator]` [DEV — Baseten $1.5B inference bet](https://dev.to/xoomar/baseten-funding-frenzy-pours-15b-into-ai-inference-221h)

**What raised.** Series G, **$3B lead by Sands Capital + Altimeter Capital, at a $30B valuation**. About 6 months after Baseten's $1.5B round at ~$13B (June 2026), a 2.3× step-up. Use of funds: inference features + infrastructure expansion.

**Where Baseten sits in the stack.** Inference-provider layer *below* the frontier labs: Baseten runs other people's open models (DeepSeek, Qwen, Llama) and takes margin on hosting + routing + observability. The thesis: **"AI's profits lie in cheap inference"**, the same thesis Groq/Together/Fireworks/Modal all chase.

**Peer private-markets comparables at year-end 2026.**

| Company | Valuation (Dec 2026) | Specialty | Last round date |
|---|---|---|---|
| Cognition (Devin) | $78B | Coding agents | Dec 3, 2026 ($3B+) |
| Baseten | **$30B** | Inference layer | Dec 3, 2026 ($3B) |
| Databricks | ~$134B | Data+AI platform | ~Q4 2026 |
| Mercor | $20B | Eval / FDE marketplace | Nov 10, 2026 ($750M) |
| Scale | $25B+ | Labels / RLHF | Prior |
| Irregular | $1.5B | AI red-team | Dec 15, 2026 ($200M) |

**Why this matters (Insight).** The "AI application layer" (Cognition / Mercor) and the "AI infrastructure layer" (Baseten / Databricks) are now both $20B+ private-markets categories *simultaneously*. In 2024 only one was; in 2025 maybe one-and-a-half. **2026 is the year both layers unlocked at the same time** — which is the historical signature of a durable platform shift, not a hype cycle.

- **Job:** Baseten at $30B with Sands Capital + Altimeter leading implies hiring surges in Q1 — ML infra engineers, inference routing, GPU scheduling, observability, cost-optimization. Baseten is a strong fallback employer if frontier-lab FDE applications don't land.
- **Startup:** Two wedges still open below Baseten — (a) **inference observability** (Datadog for inference latency/cost by model/prompt), (b) **inference router** (route traffic to cheapest-adequate model, cross-provider). Mercor-for-inference-quality is already partly covered.
- **Insight:** With Databricks at $134B + Baseten at $30B, the "AI infra category" is at ~$200B in private markets alone. That scales 10× in 3 years if adoption holds. **The infra lane now has as much absolute private capital as the app lane.** For a CS grad, infra roles are *as* financially attractive as agent-eng roles going into 2027 — a fact that was not true even 6 months ago.

---

## 3. The "two safety stacks" split (Voyager vs Constitution v2) crystallizes (Dec 21) {#3-two-safety-stacks}

`[analysis]` cross-reads of today's §01 §1 + §01 §2 · `[primary]` [OpenAI Preparedness Framework](https://openai.com/safety/preparedness) (background) · `[primary]` [Anthropic — Updating Claude's constitution](https://www.anthropic.com/news/updating-claudes-constitution) (background)

**What crystallized.** The Dec 21 double-ship (Voyager + Constitution v2) makes the strategic split between OpenAI's and Anthropic's safety playbooks legible for the first time. Side-by-side:

| Dimension | OpenAI (Voyager) | Anthropic (Constitution v2) |
|---|---|---|
| **Gate on** | Who gets access | What the model does |
| **Model layer** | Vetted-partner-only (invite) | Classifier reroute (silent) |
| **Policy layer** | Preparedness Framework ratings (Critical/High/Medium) | Constitution v2 (CC0 behavioral spec) |
| **External check** | "Did not appear to have let outside evaluators test" (contested) | CC0 text; anyone can audit |
| **Agent coordination** | Not formalized publicly yet | Multi-agent section is new |
| **Whistleblowing** | Not specified | Explicitly banned ("unauthorized") |
| **Consumer tier** | ChatGPT (gated to non-frontier) | Claude.ai Free (5.6, not 5.6-Cyber) |

**Why this matters (Insight).** Two strategic patterns for any founder choosing where to build their AI company:

- **Pattern A (OpenAI-style, Voyager):** sell into a small set of vetted partners with the best model, invest in business-development + account management, accept that ChatGPT-the-product is a feeder funnel, not the frontier.
- **Pattern B (Anthropic-style, Constitution v2):** publish the spec openly, stay broadly API-available with classifier-reroute underneath, invest in open behavioral standards + developer evangelism, let the behavioral spec become the industry default.

Startups on top of each stack look different:
- Voyager-wedge startups: **custom-vertical deployments**, high-touch ESA agreements, regulated industries.
- Constitution-v2-wedge startups: **open ecosystem tools**, eval / conformance / observability, developer experience.

**Pick one before Jan 1.** A startup that straddles both will suffer from either dual sales motion or dual compliance stacks — both expensive for a seed round.

- **Job:** If you're interviewing for FDE / AI Integration in Q1, it is now interview-relevant which stack you're more fluent in. Anthropic FDE will test v2 literacy; OpenAI FDE will test Preparedness Framework + partner-program literacy.
- **Startup:** Two concrete wedges — (a) **Stack-A compliance consulting** (help F500 pass Voyager eligibility checks), (b) **Stack-B conformance eval** (certify that a multi-agent product obeys Constitution v2).
- **Insight:** Google (Fairwind Beacon) is a Stack-A clone of Voyager, shipped one week earlier (Dec 16). Meta's Llama 5 line is still pre-safety-stack; this is where the Llama line's "open frontier" position will either harden or crack in Q1 2027.

---

## Cross-links & threads continuing

- **Baseten $30B (Dec 3) → inference-layer unicorns:** pairs with Cognition $78B (Dec 3) on the application side; both rounds closed the same day.
- **Claude crypto notes (Dec 22) → Dec 8 cryptography-research refusal ([2026-12-15 §3](../2026-12-15/01-big-lab-moves.md), [2026-12-17 §3](../2026-12-17/01-big-lab-moves.md)):** the "refuse → publish archive" pattern is now on the record.
- **Two safety stacks (Dec 21) → Dec 16 Gemini Titanium via Fairwind Beacon ([2026-12-21 §3](../2026-12-21/01-big-lab-moves.md)):** three labs, two playbooks, Dec 16–21 as the crystallization window.

