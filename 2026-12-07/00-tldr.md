# TL;DR — 2026-12-07 (Sunday)

Sixty-second skim. **Outage Sunday on the heels of re:Invent.** Anthropic's status page marked **claude.ai + api.anthropic.com + Claude Code + Claude Cowork as "Major Outage" starting 15:30 Beijing (07:30 UTC) today** — "elevated errors for multiple models," no root cause yet. **Everything hosted outside Anthropic's own plane stayed green**: Claude Console (platform.claude.com), Claude for Government, and Claude on AWS Bedrock / Microsoft Foundry / Google Vertex kept serving. **Dec 2's AWS AI Factories / Managed-Agents thesis just proved itself inside a 5-day window** — the on-prem/multi-region pitch isn't a slide anymore, it's a continuity artifact. Two days earlier (**Dec 5**) AWS re:Invent closed with three more primitives on the Anthropic stack: **Amazon Ergo** (open-weights coding/agent model, 400+ tok/s/user on Trainium3 in Bedrock, weights downloadable, shipping in Kiro), **Trainium3SR** (SRAM-based decode chip, limited preview, AWS's answer to Groq / Cerebras / SambaNova), and **AWS Greenlight** (preview — **automated-reasoning-based "deterministic brakes" that run outside the agent and can't be bypassed by it**, deployable to AgentCore Gateway or Strands Box). The Dec 1 Billing & Cost Management AI-budget layer hardens it: SCP-level kill switches across Bedrock, Kiro, Quick spend. **Nov 30 lattice-crypto drop**: an unreleased internal Claude model found **the first quasi-polynomial quantum algorithm for module-lattice problems** (dimensions > 2^10,400 — far from practical) across **four papers, 541 pages, with a Lean 4 formalization** reviewed by a **21-cryptographer CIRG panel** two weeks before release. Not a break of ML-KEM or ML-DSA; a **capability milestone** for "frontier model as research collaborator." **OpenAI funding reset gets messier**: FT says only **$11B of the $20B round committed at $1.25T**; "biggest loser from Anthropic's IPO" quote from an investor; IPO explicitly pushed to **H1 2027** and leaked guidance says *list below $1.25T if AI sentiment doesn't recover*. **ANT heads into Dec 15 first-tranche unlock in 8 days.** Short practical: **you had the 60-line Bedrock cost-header logger as this week's ship. Today is Sunday — commit it, tag it `v0.1-cost-header`, and start the Greenlight rule-writing playbook as next week's ship.**

---

1. **🔴 Claude major outage this morning — Anthropic plane down, hyperscaler planes green.** Status page confirms Major Outage on claude.ai + API + Claude Code + Cowork starting 15:30 BJT (07:30 UTC) Dec 7; "elevated errors for multiple models"; Console + Claude-on-AWS/Azure/GCP unaffected. **The multi-region/on-prem thesis from Dec 2 is now an operational receipt, not a slide.** → [`01` §1](./01-big-lab-moves.md#1-outage) `#anthropic #outage #reliability`

2. **AWS re:Invent Day 4–5 close: Amazon Ergo (open-weights coding model) + Trainium3SR (SRAM decode chip) + Greenlight (automated-reasoning agent brakes).** Ergo serves 400+ tok/s/user on Trainium3 in Bedrock, weights downloadable, shipping in Kiro. Trainium3SR is a decode-focused inference system in limited preview — AWS's Groq/Cerebras/SambaNova answer; Trainium4 slated 2H 2027. Greenlight turns plain-English rules into automated-reasoning checks that run *outside* the agent — the agent cannot modify or bypass them. → [`01` §2](./01-big-lab-moves.md#2-reinvent-close) `#aws #ergo #trainium3sr #greenlight`

3. **Anthropic lattice-crypto papers (Nov 30): internal Claude model found first quasi-polynomial quantum algorithm for module-lattice problems.** Four papers, 541 pages, Lean 4 formalization, reviewed by a 21-cryptographer Cryptography Incident Review Group (CIRG) two weeks pre-publication. Only beats classical attacks for lattices > 2^10,400 dimensions — "galactic" sizes, not a practical ML-KEM / ML-DSA break. **Real signal: an unreleased model produced a cryptographer-grade result the field reviewed on its merits.** → [`04` §1](./04-research-progress.md#1-lattice-crypto) `#anthropic #cryptography #research`

4. **OpenAI's $20B at $1.25T round: only ~$11B committed, FT says.** "Biggest loser from Anthropic's IPO" — quoted investor. IPO explicitly pushed to **H1 2027**; CFO Friar reportedly preferred the slip. Nov annualized revenue ~$50B (20% below plan); projected cash burn $45B; operating loss ~$13.5B last quarter. Guidance leaking: list below $1.25T if AI sentiment doesn't recover. → [`01` §3](./01-big-lab-moves.md#3-openai-reset) `#openai #funding #ipo`

5. **ANT: 8 days to first-tranche unlock (Dec 15).** ~303M shares clear. Historical precedent: passive/short flows absorb 60–70% in first two sessions. Then Nasdaq 100 inclusion decision mid-to-late Dec; ~$26B strategic equity (Google / NVIDIA / AMD / Broadcom / Micron / MSFT / TSMC) is **not** locked up but is structurally long. Post-earnings price (late Feb 2027) is the real compensation anchor. → [`01` §4](./01-big-lab-moves.md#4-ant-unlock-countdown) `#anthropic #ipo #ant`

6. **AWS Greenlight is the week's new primitive worth learning cold.** Four-layer "Trust-in-Depth" framework (Scope / Know / Bound / Observe). Greenlight is the **Bound** layer — automated reasoning turns plain-English rules into deterministic checks that **run outside the agent** and deploy to **AgentCore Gateway** or **Strands Box**. Bonus: it proposes new rules from agent traces for human approval. **This is the agent-governance product category.** → [`03` §1](./03-practical-skills-and-tools.md#1-greenlight) `#aws #agents #governance`

7. **AWS Bedrock Gateway budget caps + Dec 1 Billing & Cost Management AI budgets.** Daily/weekly/monthly caps across Bedrock + Kiro + Quick. At 100% utilization an SCP blocks new Bedrock calls account-wide. Covers only those three services — **spend on EC2 GPU and SageMaker endpoints is explicitly outside the cap**. The gap is a pitch-deck wedge. → [`02` §1](./02-new-emerging.md#1-cost-governance-gap) `#aws #cost #observability`

8. **Mercor-style agent-eval layer gets a second validator: Ramp data expected mid-month.** Watch for Ramp AI Index's Dec release — the Nov figure showed agent-eval SaaS crossed into Top-15 enterprise AI line-items for the first time. Three private comparables (Mercor / Scale / Surge) + two newer entrants (Braintrust, Helicone) now have real enterprise budget-line presence. → [`02` §2](./02-new-emerging.md#2-eval-layer-pricing) `#eval #mercor #budget-tracker`

9. **Research: three threads to watch this week.** (a) **"Waiting for Gödel"** — tries to *measure* self-improvement feedback-loop strength rather than assert it; useful honest counterweight to recursive-self-improvement narratives. (b) **"Freehand"** (2612.02442) — argues hand-built agent scaffolds are following hand-crafted features' path from state-of-the-art to legacy. (c) **"AI Agents Can Self-Govern"** (2612.07908) + **"AI Agents Enable Mass Profiling"** (2612.02638) — two Dec-indexed papers on the safety-governance axis the Greenlight launch targets. → [`04` §2–4](./04-research-progress.md#2-waiting-godel) `#arxiv #agents #self-improvement`

10. **FDE market: 1,333 live roles across 565 companies (Sept); ~7,300 postings YTD.** Palantir remains the only major new-grad entry at ~$135–145K FDSE. Databricks postings now say *outright* the job is **not** for interns / new grads / entry-level. **Reading: the ladder entry has narrowed, not widened** — AWS ProServe + Deloitte + Accenture are the Q1 clearing channels for new-grads, because they have dedicated "FDE Associate" rungs. → [`05` §1](./05-career-and-startup.md#1-fde-market-map) `#fde #hiring #careers`

11. **Sunday ship checkpoint.** This week's committed artifact: the **60-line Bedrock cost-header logger** proposed in [`2026-12-02` §3](../2026-12-02/03-practical-skills-and-tools.md#3-ship-this-week). Status check inside — including a working-stub to drop in if you didn't start — and the **next ship (Greenlight rule-writing playbook)** proposed for weekend of Dec 13. → [`03` §3](./03-practical-skills-and-tools.md#3-sunday-ship) `#ship #portfolio`

12. **Simon Willison blog quiet this week.** Nothing new since Nov 24's "Three inflection points" post ([`2026-12-02` §2 tracked it](../2026-12-02/03-practical-skills-and-tools.md#2-inflection-points)). Treat the Dec 2 AWS-on-prem confirmation + today's outage as empirical validation of his point (c), on-prem frontier-model deployment. His blog has reliably posted a weekend summary — watch for one on today's outage. → [`03` §2](./03-practical-skills-and-tools.md#2-willison-watch) `#simonw #analysis`

---

## One thing to DO this Sunday

→ **Commit whatever you have of the Bedrock cost-header logger to GitHub today, even if it's only the 20-line skeleton.** Tag it `v0.1-cost-header`. Write a 2-paragraph README ending with the sentence "Next: read `x-amzn-bedrock-budget-remaining` and alarm at 80%." **Why today specifically:** the outage is the live exhibit for why cost + reliability observability matter — *recruiters reading your GitHub this week will read it against today's outage*. A Dec 7 commit on a Bedrock-reliability artifact will outperform the same artifact committed Dec 14.

## Watchlist deltas

- 🆕 **Anthropic single-plane availability risk:** new thread. Watch post-mortem (Anthropic historically publishes within 72h for Major Outage). If Claude Code autosave-to-local-disk behavior during outage is clarified, that's a portfolio item.
- 🆕 **AWS Greenlight as the "agent governance" category:** new thread. If a seed-stage startup ships a Greenlight-competitive cross-cloud SDK by Q1, that's a template to copy for a founder-track portfolio artifact.
- 🆕 **Amazon Ergo + Trainium3SR = AWS first-party coding/agent stack:** new thread. Watch whether Ergo gets a Kiro-exclusive flag, or stays open-weights across Hugging Face.
- ➡️ **Nitro v7 (from Dec 2):** validated by today's outage; still no Azure / GCP marketing-equivalent isolation story.
- ➡️ **ANT post-IPO (from Dec 1 / Dec 2):** 8 days to first-tranche unlock. No change in supply-forecast; Nasdaq 100 decision still pending.
- ➡️ **OpenAI reset (from Dec 1 / Dec 2):** $11B of $20B reportedly committed; still open. No confirmed Thrive / Softbank anchor yet.
- ⬇️ **"We sell AI cost visibility" (the Vantage-for-LLMs pitch):** further deprecated by Dec 1 Billing & Cost Management AI budgets + Bedrock Gateway caps. **This is the second week in a row the wedge narrows.** If it's still your pitch, pivot to cross-cloud *decomposition* or per-agent *attribution* (SKU-level), not per-model.

---

## How to read this edition

| Time budget | Path |
|---|---|
| 60 sec | This file. Done. |
| 5 min | This file + [`01` §1](./01-big-lab-moves.md#1-outage) (outage read-through) |
| 20 min | [`01` §1–2](./01-big-lab-moves.md) + [`03` §1](./03-practical-skills-and-tools.md#1-greenlight) — outage + Ergo/Trainium3SR/Greenlight close |
| Today | [`03` §3](./03-practical-skills-and-tools.md#3-sunday-ship) — commit the cost-header logger with the Dec 7 timestamp |
| This week | [`04` §1](./04-research-progress.md#1-lattice-crypto) — read the lattice-crypto abstract-of-abstracts; the Lean 4 formalization is the real interview gold |

Source-confidence legend: `[primary]` first-party · `[secondary]` reputable journalism · `[aggregator]` curated digest · `[analysis]` analyst writeup · `[rumor]` leaked / unconfirmed.
