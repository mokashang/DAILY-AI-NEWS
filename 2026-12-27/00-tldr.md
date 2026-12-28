# TL;DR — 2026-12-27 (Sunday)

Sixty-second skim. **The year ends with the frontier ranking rewritten in one week.** Anthropic shipped **Claude Opus 5.6 and Sonnet 5.6 on Dec 21** at the same prices as 5.5 ($4/$20 and $2/$10 per 1M tokens) — Opus 5.6 is **#1 on the Artificial Analysis Intelligence Index at 65**, three points ahead of **Claude Fable 5.2**, and matches Fable 5.2's quality at **~1/10 the task cost** ($3.35 vs $32.63). Same day, Anthropic also published a **revised Constitution v2** — new rules for Claude working with other AI systems, mandatory reporting of agent misconduct, CC0 license. **Google shipped Gemini Helium on Dec 18** ($1.50/$7.50, 1M context, 251 tok/s) at the cheap-tier price; **OpenAI's GPT-6.3 Astra (Dec 11)** added native audio/video and a 24-hour Persistent mode but holds second on the AA Index at 64. On the ticker, **ANT closed $137.85 on Dec 22 (+66% from the $83 IPO)** — the **Dec 15 303M-share lockup unlock cleared without a dump**, with the second same-size tranche due **Jan 5, 2027**. Three $3B+ funding rounds landed in early December: **Cognition $3B at $78B** (Devin ARR $1.4B, Citi rolling to 14K engineers), **Baseten $3B Series G at $30B** (inference layer), **Exa $500M Series D at $7B** (agent-search). **Claude Code shipped 2.1.333→355 in December**: MCP Skills GA, Admin Console hooks for local sessions, `/eval-builder`, `/changelog`, `--stack`, up to 64 subagents. **This morning (Dec 27, ~6:25 am ET)** Claude Code and Cowork had a **~2-hour outage** — status back now but recent cloud-session files may be missing. **arXiv closer: 2612.35831 (Thompson et al., Dec 21)** — reasoning-efficiency paper showing **tokens-per-correct-solution dropped 8.5× for OpenAI and 4.8× for Anthropic from 2024→2026** at rising accuracy. **This weekend's move:** pin Claude Code to latest stable, flip default to **Opus 5.6**, write the 1-page "Opus 5.6 vs Fable 5.2 vs GPT-6.3 Astra vs Gemini Helium" comparison for your portfolio.

---

1. **Opus 5.6 + Sonnet 5.6 ship (Dec 21). Opus 5.6 is #1 on Artificial Analysis Intelligence Index at 65 — three points above Fable 5.2.** Same price as 5.5 ($4/$20 for Opus, $2/$10 for Sonnet), 1M context, 128K output. Anthropic held release for stronger CB-2 biology safeguards. **Opus 5.6 matches Fable 5.2's xhigh-effort quality at ~1/10 the task cost** ($3.35 vs $32.63/task). → [`01` §1](./01-big-lab-moves.md#1-opus-sonnet-56) `#anthropic #claude #frontier-ranking`

2. **Anthropic Constitution v2 (Dec 21).** Revised document reorganizes the four ranked values into "Claude's character × Claude's role," **adds explicit rules for when Claude works with other AI systems** (flag suspicious instructions, report misconduct, seek human approval before destructive actions), **removes "corrigibility" as a named concept**, published **CC0 1.0** for anyone to copy. Al Jazeera, Reuters cover it the next day. → [`01` §2](./01-big-lab-moves.md#2-constitution-v2) `#anthropic #safety #governance`

3. **Gemini Helium (Dec 18) priced at $1.50/$7.50 per 1M at 251 tok/s, 1M context.** Successor to Hydrogen at same price, with a free API tier. Rolled across Gemini API, AI Studio, Antigravity, Gemini app. **The cheap-tier is now the competitive front** — Helium vs Haiku 5.5 vs GPT-mini. → [`01` §3](./01-big-lab-moves.md#3-gemini-helium) `#google #gemini #cheap-tier`

4. **GPT-6.3 Astra (Dec 11): native audio/video understanding + 24-hour Persistent mode.** Same price as 6.2 Astra ($8/$40), 25% faster API, hour-long video Q&A at ~1/20 the cost. AA Index 64 (vs Opus 5.6's 65, Fable 5.2's 62). Labeled Critical for cybersecurity, High for self-improvement and bio/chem. → [`01` §4](./01-big-lab-moves.md#4-gpt-63-astra) `#openai #multimodal #persistent-mode`

5. **ANT ~$137.85 Dec 22 (+66% from $83 IPO). Dec 15 lockup unlock cleared without a dump.** 303M shares freed (174M Class A + 129M Class N nonvoting); market absorbed it. **Next tranche (same size) Jan 5, 2027.** Full lockup expires Nov 18, 2027. Record high so far: **$155.07 on Dec 18**. → [`01` §5](./01-big-lab-moves.md#5-ant-post-lockup) `#anthropic #ipo #ant`

6. **Cognition raises $3B+ at $78B (Dec 3) — Devin ARR hits $1.4B, Citi deploys to 14,000 engineers.** Third raise of 2026 (May $1B at $26B, Sept $2B at $48B, Dec $3B at $78B). Daily merged PRs +95% since Sept, ~20% of sessions now security work. Founders Fund + General Catalyst + Lightspeed + Khosla + Avenir. → [`02` §1](./02-new-emerging.md#1-cognition-3b) `#funding #devin #sde-replacement`

7. **Baseten $3B Series G at $30B (Dec 3) — inference-layer kingmaker emerges.** Two tranches at $26B and $30B. Sands + Altimeter + General Atlantic led; NVIDIA, Conviction, Spark, Wellington, Battery, BOND, CapitalG in. ARR tripled since June. **The platform pitches routing + sandboxes + post-training over serving — the Together AI / Fireworks parallel.** → [`02` §2](./02-new-emerging.md#2-baseten-3b) `#funding #inference #infrastructure`

8. **Exa $500M Series D at $7B (Dec 9) — agent-search is a unicorn category.** Menlo Ventures led; TCV, Tiger Global, Evantic, Madrona, Sapphire joined. 7,000+ customers (AWS, Cognition, Firefox, Vercel, Legora, Mercor). **~3× from the a16z-led $2.2B Series C seven months earlier.** → [`02` §3](./02-new-emerging.md#3-exa-500m) `#funding #search #agents`

9. **Claude Code shipped v2.1.333 → 2.1.355 in December.** **MCP Skills GA (v2.1.353)**; Admin Console hooks + status lines for local sessions (v2.1.336); admins can **lock effort levels** via managed settings (v2.1.340); **`/eval-builder` beta** runs `/code-review` on past PRs (Dec 14); **`--stack`** for stacked branches; **up to 64 subagents** at once (v2.1.349); `/release-notes` → `/changelog`; **Opus 5.6 + Sonnet 5.6 became default** (v2.1.354), with effort starting at medium. → [`03` §1](./03-practical-skills-and-tools.md#1-claude-code-december) `#claude-code #mcp #skills`

10. **This weekend's ship-list: three artifacts, all under four hours each.** (a) **"4-way flagship comparison doc"** — Opus 5.6 / Fable 5.2 / GPT-6.3 Astra / Gemini Helium on 10 real coding tasks with cost/accuracy numbers from Artificial Analysis. (b) **One MCP server that publishes a skill**, deployed to Claude Code. (c) **Resume rewrite with the new 2026 frontier models mentioned by name** — recruiter keyword filters just updated. → [`03` §3](./03-practical-skills-and-tools.md#3-ship-this-weekend) `#resume #portfolio #mcp`

11. **Research closer of the year (arXiv 2612.35831, Thompson et al., Dec 21): "Is AI Becoming an Expert Reasoner?"** On AIME + HMMT 2026, 15 frontier models: **tokens-per-correct-solution fell 8.5× for OpenAI and 4.8× for Anthropic, at rising accuracy.** Introduces **"minimal human derivation"** (MHD) as the expert-length benchmark. Excess length above MHD drops **22-33% per quarter for OpenAI, 32-45% for Anthropic.** **Take-home: the reasoning-efficiency curve is as steep as the reasoning-capability curve.** → [`04` §1](./04-research-progress.md#1-thompson-reasoning-efficiency) `#arxiv #reasoning #benchmarks`

12. **Four more December arXiv papers to skim this week** — **BayesReAct (2612.38526, Dec 23)**: implicit Bayesian framework for LLM agents with evolving belief state; **PurpAgent (2612.37651, Dec 22)**: 27B coding+security model, +2–14pp SecPass on SusVibes; **Treating Reasoning as a Cost (2612.20708, Dec 13)**: selective reasoning cuts LLM token spend ~10×; **Benchmarking Physical Reasoning (2612.25837, Dec 16)**: 200-case physics benchmark where a hybrid retrieval+staged-derivation+code agent scores 0.676 vs 0.157 baseline. → [`04` §2–5](./04-research-progress.md#2-bayesreact) `#arxiv #agents #decision`

13. **FDE market snapshot going into Q1 2027.** Revelio Labs: **FDE postings grew from <150 in Jan 2025 to >7,500 globally in Oct 2026 — ~50× in 21 months.** Anthropic lists **~75 FDE / FDE-adjacent roles** across 22 cities (SF, NY, London, Munich, Paris, Seattle, Tokyo weighted); OpenAI **~76**; Palantir **84**; Databricks **46**. **Opus 5.6 in your code samples is the Q1 2027 differentiator.** → [`05` §1](./05-career-and-startup.md#1-fde-year-end) `#fde #careers #anthropic`

14. **Claude Code + Cowork outage this morning (Dec 27, ~6:25 am ET, ~1h 55m).** Anthropic confirmed restored. **Some users' recent cloud-session files may be missing or damaged.** **Checklist: pull and commit anything from the last 48 hours of cloud sessions by end of weekend; snapshot your plugin + skill configs locally.** → [`03` §2](./03-practical-skills-and-tools.md#2-outage-hygiene) `#outage #claude-code #hygiene`

15. **Watchlist delta — the price-performance frontier moved three times in two weeks.** Dec 11 (GPT-6.3 Astra), Dec 18 (Gemini Helium), Dec 21 (Opus 5.6 + Sonnet 5.6 + Constitution v2). **The month's lesson: price-at-quality has compressed so fast that any coding agent you built before Dec 11 is overpriced today.** → [`05` §3](./05-career-and-startup.md#3-price-compression) `#pricing #frontier`

---

## One thing to DO this Sunday

→ **Set Claude Code's default model to Opus 5.6 (`claude-opus-5-6`), run `/eval-builder` on the last 3 PRs you authored, and commit the resulting eval file to your public portfolio repo with a 1-paragraph README.** **Why:** this closes a visible loop for any Q1 2027 FDE recruiter — they land on your GitHub, see `/eval-builder` output tied to real PRs, see Opus 5.6 named, and pattern-match you to someone already fluent in the latest Anthropic agentic stack. Takes ~90 minutes. **This is the single-highest-signal 90 minutes you can spend on your job-search side today.**

## Watchlist deltas

- 🆕 **Price-at-quality compression as the dominant thread of Q1 2027:** new. **If your startup pitch had a cost-ceiling in the pricing deck pre-Dec 21, rewrite it this week.** Opus 5.6 at 1/10 Fable 5.2's task cost broke the ceiling.
- 🆕 **Agent-to-agent governance as a titled role:** new. Constitution v2's agent-interaction rules (misconduct reporting, destructive-action gating) legitimize **"Agent Compliance Engineer"** as an enterprise-tier hiring lane in Q1 2027.
- ➡️ **ANT post-IPO (from 2026-12-02):** +66% from IPO; Dec 15 lockup cleared. **Watch Jan 5 tranche; first insider public-founder announcement likely late January.**
- ➡️ **Skills over MCP (from 2026-12-01):** **GA in Claude Code v2.1.353**; first tier-1 server to ship a skill is the one to track.
- ➡️ **Cognition $3B / Devin at Citi (from 2026-11-14):** confirmed. **Devin ARR $1.4B at $78B valuation ≈ 56× revenue multiple — that's the SDE-replacement pricing ceiling for competing startups.**
- ⬇️ **"We charge frontier-model prices":** deprecated by Opus 5.6 price-at-quality. If your pricing page is still at $15/$75 or $20/$100 per 1M, your enterprise reps already have objections to handle this week.

---

## How to read this edition

| Time budget | Path |
|---|---|
| 60 sec | This file. Done. |
| 5 min | This file + [`01` §1](./01-big-lab-moves.md#1-opus-sonnet-56) (Opus 5.6 ranking + pricing) |
| 20 min | [`01` §1–4](./01-big-lab-moves.md) — all four flagship releases of December |
| Today | [`03` §3](./03-practical-skills-and-tools.md#3-ship-this-weekend) — set Opus 5.6 as default + run `/eval-builder` on your last 3 PRs |
| This weekend | Publish the 4-way flagship comparison doc to your portfolio GitHub. See [`03` §3](./03-practical-skills-and-tools.md#3-ship-this-weekend) checklist. |

Source-confidence legend: `[primary]` first-party · `[secondary]` reputable journalism · `[aggregator]` curated digest · `[analysis]` analyst writeup · `[rumor]` leaked / unconfirmed.
