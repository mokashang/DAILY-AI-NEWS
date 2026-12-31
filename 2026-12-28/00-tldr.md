# TL;DR — 2026-12-28 (Monday, holiday week)

Sixty-second skim. Holiday-week catch-up edition: big things happened in the 26 days since the Dec 2 AWS re:Invent edition. **Anthropic shipped Claude Opus 5.6 + Sonnet 5.6 on Dec 21 at unchanged API prices** — Opus 5.6 lands at **59 on Artificial Analysis Intelligence Index at Medium effort, 65 at Max** (above GPT-6.3 Astra and Fable 5.2 on most coding/agent benchmarks); Sonnet 5.6 is now the default on the free tier. **OpenAI shipped GPT-6.3 Astra on Dec 11** (reset after the 6.2 Astra lukewarm reception), then **GPT-6.2 Cyber + GPT-Ada (new "Voyager" program)** on Dec 21 — **51 model releases this year from OpenAI**. **Google shipped Gemini Helium on Dec 18** at **$1.50/$7.50 per M** — lower-cost high-volume model for parallel subagents, 40% fewer output tokens at default effort than Hydrogen. **ANT (Anthropic) crossed the Dec 15 first-tranche lockup unlock without a selloff** — 303M shares unlocked, stock hit record **$131.84 intraday Dec 15**, closed **$131.40 Dec 16**, **joined Nasdaq 100 effective Dec 21**, **closed $137.85 Dec 22** (+66% from $83 IPO price). **Cognition raised $3B at $78B (Dec 3)**; **Baseten $3B at $30B** same day; **Databricks $4B at $236B (Dec 16)**. **The "Microsoft Windows + IDC ~50% January cut" rumor on Blind** is unconfirmed but widely discussed — WARN notice would land late January if real.

---

1. **Claude Opus 5.6 and Sonnet 5.6 ship Dec 21 at unchanged prices.** Opus 5.6 is **$4/$20 per M** (Fast Opus $8/$40); Sonnet 5.6 is **$2/$10 per M**. **Opus 5.6 beats Fable 5.2 on most coding/agent benchmarks**; Artificial Analysis Intelligence Index **59 Medium / 65 Max**. **Sonnet 5.6's default effort dropped from High (5.5) to Medium**, so naïve comparisons under-report gains. **Free users now get Sonnet 5.6 by default.** Mixed regression notes: Sonnet 5.6 doesn't beat its predecessor on Terminal-Bench 4.1; Opus 5.6 falls on ProgramBench + PhysicianBench but rises on Terminal-Bench-Science. The "Claude restrictions criticism" of Nov–Dec is referenced in Bloomberg's headline — safeguards still route some sensitive-area requests to earlier models. → [`01` §1](./01-big-lab-moves.md#1-claude-5-6) `#anthropic #claude #release`

2. **OpenAI shipped GPT-6.3 Astra (Dec 11) + GPT-6.2 Cyber + GPT-Ada (Dec 21).** **GPT-6.3 Astra** is the flagship reset after 6.2 Astra disappointed users; rolling out in ChatGPT + Codex for paid/enterprise; API id `gpt-6.3-astra`. **GPT-6.2 Cyber** goes to Daybreak Red vetted defenders only, now on Amazon Bedrock. **GPT-Ada** is the first model of the new **Voyager** program. **Fortune counts 51 OpenAI model releases this year** — the "no moat, just ship faster" strategy continues. OpenAI also **loosened model restrictions for cybersecurity professionals** (TechCrunch, Dec 21). → [`01` §2](./01-big-lab-moves.md#2-openai-december-trio) `#openai #gpt63 #cyber`

3. **Google Gemini Helium ships Dec 18 — low-cost high-volume model at $1.50/$7.50 per M.** **5 thinking levels (minimal → xhigh)**; default is High. **1,048,576-token context window**; text/image/audio/video/PDF in, text out. **At default, Helium matches Hydrogen's best intelligence at >40% fewer output tokens.** Developers canceled/reverted its edits **40% less often** in internal tests. Full tool support: function calling, structured outputs, code execution, Search + Maps grounding, URL context, computer use, parallel tool calls. **Video defaults to automatic processing; PDFs default to rendered page images, no extracted text.** → [`01` §3](./01-big-lab-moves.md#3-gemini-helium) `#google #gemini #helium`

4. **ANT cleared the Dec 15 first-tranche unlock without a selloff — joined Nasdaq 100 Dec 21.** Prior close **$123.21 Dec 14** → intraday high **$131.84 Dec 15** → close **$131.40 Dec 16** → **$137.85 Dec 22** (**+66% from the $83 IPO price**). 303M shares unlocked Dec 15 (174M Class A + 129M Class N); **next tranche is Jan 5, 2027 (up to 303M more)**. **Nasdaq 100 inclusion effective pre-open Monday Dec 21** — passive-index flow absorbed the unlock supply cleanly. → [`01` §4](./01-big-lab-moves.md#4-ant-dec15-unlock) `#anthropic #ant #ipo`

5. **Cognition $3B at $78B (Dec 3) + Baseten $3B at $30B same day — bots-are-hot week.** **Cognition** (Devin coding agent) led by Founders Fund + General Catalyst + Lightspeed + Khosla + Avenir; **ARR passed $1.4B** (from ~$900M in September); daily merged Devin PRs **+95% over same period**. **Baseten** inference closed in two tranches ($26B + $30B); Sands Capital + Altimeter + NVIDIA + CapitalG + General Atlantic; **Baseten lists Cognition as a customer** — vertically-coupled round. → [`02` §1](./02-new-emerging.md#1-cognition-baseten) `#funding #cognition #baseten`

6. **Databricks $4B at $236B (Dec 16, TPG-led) — ~$8B ARR.** Clearlake + J.P. Morgan AM + T. Rowe co-leads; a16z + BlackRock + Fidelity + Temasek + 20+ others. **70%+ YoY Q3 growth**; **~29.5× annualized revenue multiple**; **24% step-up from August's $190B**. → [`02` §2](./02-new-emerging.md#2-databricks) `#funding #databricks #data-platform`

7. **Research this cycle: planning + multi-agent coordination still the frontier.** **arXiv 2601.22311 "From Myopic to Foresighted" (FLARE)** — foresighted planning method. **arXiv 2612.39379 (Dec 23) coordinating domain-specialized LLM agents** with **decision contracts** — separates semantic reasoning from deterministic execution; cross-domain coordination critical for coupled long-horizon problems. **arXiv 2612.06884 diagnosing coordination failures in multi-agent LLM systems.** Research digest naming **RSIBench + RSI-Galaxy** (self-improving agent harnesses) and **Ramulus** (multi-agent for long-horizon research). → [`04` §1–3](./04-research-progress.md#1-planning-wave) `#arxiv #agents #planning`

8. **Simon Willison "LLM UI Smells" (Dec 7)** — recurring tells in AI-generated UI design, drawing on Taylor Finley's gist. **Dec 21 Claude 5.6 analysis** notes Sonnet/Opus 5.6 are priced the same as 5.5 but are "major upgrades in capabilities." **llm-anthropic 0.32 (Dec 22)** adds `claude-opus-5.6` + `claude-sonnet-5.6`. **datasette-llm 0.2a0 (Dec 5)** adds a `datasette llm` subcommand. → [`03` §1](./03-practical-skills-and-tools.md#1-simon-willison) `#simon-willison #llm #tooling`

9. **Claude Code 2.1.358 (Dec 24) — Windows auto-mode recognizes Git Bash `rm` targets.** **2.1.353 (Dec 18) made Skills over MCP GA** (the beta from Nov 24 graduated after ~4 weeks). **2.1.354 (Dec 21) added `claude-opus-5-6` as the default Opus model** on most plans/providers. **`/eval-builder` (beta on paid plans)** tests `/code-review` on your past pull requests. **Deprecated: cloud-session connections to DSA-only or original-DH servers end on/after Jan 4, 2027** — if you run your own MCP mirror, update before then. → [`03` §2](./03-practical-skills-and-tools.md#2-claude-code) `#claude-code #mcp #skills`

10. **Opus 5.6 pricing hold = agent-margin expansion signal.** Anthropic kept Opus at $4/$20 and Sonnet at $2/$10 **while shipping measurable capability gains** — the first time a frontier release delivered the "same price, better model" story since Haiku 5.5 in October. **If your agent product's inference cost was 35%+ of revenue, you just got a free margin tick.** The pattern that landed in Haiku (effort levels) is now spreading model-family-wide (Sonnet 5.6 default effort dropped a tier). → [`03` §3](./03-practical-skills-and-tools.md#3-pricing-signal) `#pricing #margins #startup`

11. **MSFT rumor: Windows + IDC ~50% cut January 2027 — Blind-sourced, unconfirmed.** No WARN notice filed in Washington state as of Dec 25. The named teams: Data Intelligence, Engineering Systems, Windows Client and Experiences, Windows Services. **Separate from the 60K voluntary-buyout program that closed Dec 1**; destinations from that wave begin showing on LinkedIn mid-January. If the rumor is real, **the Q1 2027 clearing event for mid/senior Microsoft engineers to market would be larger than the July 2026 cut (4,800)** — watch for a WARN filing in the second half of January. → [`05` §1](./05-career-and-startup.md#1-msft-rumor) `#msft #layoffs #careers`

12. **ANT options market matures — mid-$130s is the new anchor.** Post-unlock + Nasdaq 100 inclusion, **180-day forwards on ANT trade in the $140–160 range** at various brokerages. **If you have an Anthropic offer, anchor RSU value to mid-$130s**, not the $83 IPO price — the recut is operationally real after the Dec 15 and Dec 21 catalysts cleared. Jan 5 is the next supply event; watch for a brief dip there as a possible entry window for the next tranche of RSU vesting decisions. → [`05` §2](./05-career-and-startup.md#2-ant-comp) `#anthropic #comp #rsus`

---

## One thing to DO this Monday (holiday-week edition)

→ **Run your existing agent eval suite against `claude-opus-5-6` AND `claude-sonnet-5-6` AND `gemini-helium` in parallel, log per-task cost + latency + success-rate, and publish the 3-way comparison table as a GitHub repo this week.** **Why:** three new frontier releases landed in two weeks; the under-leveraged artifact right now is a **model-comparison harness that runs YOUR eval against the latest three** and produces a cost-weighted score. That's the piece every FDE recruiter asks about in Q1 screens — "show me your eval harness" — and you can wire it in a holiday-week afternoon. Target: 20 tasks, 3 models, 7 effort settings. One repo, 1-page README, cost spreadsheet included.

## Watchlist deltas

- 🆕 **Three frontier models in two weeks (Opus 5.6, GPT-6.3 Astra, Gemini Helium):** the "same price, better model" pattern crystallized at Anthropic; Google pushed the floor down to $1.50/$7.50. Watch whether OpenAI matches on price in Q1 2027.
- 🆕 **ANT Nasdaq 100 inclusion (Dec 21):** passive-index flow + lockup supply balanced out; next supply event Jan 5, 2027 (next tranche).
- 🆕 **Agent coordination research wave:** decision contracts, foresighted planning, coordination-failure diagnosis — the "planning is the bottleneck" thesis from Dec 2 is now backed by three Dec-23-indexed papers.
- ➡️ **AWS AI Factories + Nitro v7 (from 2026-12-02):** no new announcements this cycle; watch Azure Confidential-GPU + GCP Confidential-Compute-for-Vertex Q1 responses.
- ➡️ **Skills over MCP (from 2026-12-01):** Claude Code 2.1.353 moved it from beta to GA. Watch which Tier-1 MCP server (GitHub, Linear, Notion, Slack, Sentry) ships the first "server-published skill" showcase.
- ⬇️ **"Fine-tuned a smaller model for cheaper inference":** further deprecated by Gemini Helium ($1.50/$7.50) + Opus-5.6-at-unchanged-prices. The margin lever this quarter is **cheaper inference from the frontier**, not fine-tuning.

---

## How to read this edition

| Time budget | Path |
|---|---|
| 60 sec | This file. Done. |
| 5 min | This file + [`01` §1](./01-big-lab-moves.md#1-claude-5-6) (Claude 5.6) + [`01` §3](./01-big-lab-moves.md#3-gemini-helium) (Helium) |
| 20 min | [`01` §1–4](./01-big-lab-moves.md) — the three-frontier-model cycle + ANT post-unlock |
| Holiday week | [`03` §3](./03-practical-skills-and-tools.md#3-pricing-signal) action — 3-model eval harness repo |
| By Jan 5 | Review your Anthropic/OpenAI/Google API bills for the Dec cost-per-task delta; re-price any customer quote that was anchored on Nov pricing |

Source-confidence legend: `[primary]` first-party · `[secondary]` reputable journalism · `[aggregator]` curated digest · `[analysis]` analyst writeup · `[rumor]` leaked / unconfirmed.
