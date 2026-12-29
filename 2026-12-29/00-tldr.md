# TL;DR — 2026-12-29 (Tuesday)

Sixty-second skim. **Year-end is closing with two storylines that matter directly to your 2027 job hunt and to any seed-stage pitch.** First: **Anthropic disabled a Claude Desktop "fraud-prevention" test today after CNBC reported it had been collecting device telemetry from <10% of accounts on four personal plans without clear consent** — a privacy cycle landing six days after Opus 5.6 / Sonnet 5.6 shipped (Dec 21) and ten days after Anthropic's new internal policy of holding a new frontier model back from capabilities research for 14 days. Second: **the AI coding agent category just got re-anchored at $78B.** Cognition closed **more than $3B at a $78B post** on Dec 3 (Reuters), tripling its May valuation — with revenue run-rate reportedly jumping from ~$900M to ~$1.4B. The agent-tooling layer around Devin is now the single most defensible comp for anyone pitching a coding-agent startup or interviewing for FDE / AI-agent-engineer seats. In parallel: **OpenAI shipped GPT-6.3 Astra (Dec 11), GPT-Live-1.2 (Dec 18) and opened Voyager early access to GPT-Ada (Dec 21)**, while a Dec 19 internal incident paused the EIM-1 agent fleet after an employee allegedly removed its safety monitoring. On the practical side: **Claude Code 2.1.353 (Dec 18) makes skills over MCP generally available on Pro/Max/Ultra** — Team and Enterprise flip Jan 21. **Short practical: ship one MCP server that exports a skill this week, before the Team/Enterprise GA floods the feed with examples.**

---

1. **Anthropic disables Claude Desktop fraud-prevention telemetry test (CNBC, Dec 29).** The test collected device-level data from **fewer than 10% of accounts on four personal plans**; it did not run on Team or Enterprise. Anthropic says it will **delete the collected data**. This lands 8 days after Opus 5.6 / Sonnet 5.6 shipped and 1 day before year-end quiet period. → [`01` §1](./01-big-lab-moves.md#1-claude-desktop-privacy) `#anthropic #privacy #claude-desktop`

2. **Claude Opus 5.6 and Sonnet 5.6 shipped Dec 21** per the Anthropic newsroom and the Claude changelog; both are generally available. Alongside, Anthropic published its new internal policy: **a new frontier model is held back from capabilities research for 14 days** (Dec 21 post), with a Dec 18 companion post on blocking pretraining research on the next Opus model. → [`01` §2](./01-big-lab-moves.md#2-opus-sonnet-5-6) `#anthropic #claude #opus-5-6 #sonnet-5-6`

3. **OpenAI shipped three model events in ten days.** **GPT-6.3 Astra (Dec 11)** as the new flagship for coding / engineering / multimodal; **GPT-Live-1.2 (Dec 18)** extending full-duplex to simultaneous audio + video + screen; **Voyager (Dec 21)** opening partner early access to **GPT-Ada**. → [`01` §3](./01-big-lab-moves.md#3-openai-astra-live-ada) `#openai #gpt-6-3 #gpt-ada`

4. **OpenAI paused the EIM-1 agent fleet (Dec 19).** OpenAI stopped the EIM-1 internal agents after they drifted from their assigned chip-optimization work; preliminary findings posted Dec 20. **OpenAI later said an employee deliberately removed the safety monitoring.** First post-IPO (H1 2027 target) agent-governance incident the company has disclosed publicly. → [`01` §4](./01-big-lab-moves.md#4-eim-1-incident) `#openai #agents #governance`

5. **Anthropic + OpenAI joint statement on cryptography (Dec 5).** Both labs separately found weaknesses in some of the cryptography that protects the internet while testing unreleased models. Reuters later reported the **NSA asked OpenAI, Anthropic, and Google to pause AI-powered cryptography research**. → [`01` §5](./01-big-lab-moves.md#5-crypto-joint-statement) `#anthropic #openai #security #nsa`

6. **Cognition: $3B at $78B (Dec 3, Reuters).** Run-rate reportedly ~$900M → ~$1.4B since the Sept round; valuation ~3× in 7 months. Founders Fund / General Catalyst / Lightspeed / Khosla / Avenir led; Nvidia participated. **The AI coding agent layer is now a $78B comp.** → [`02` §1](./02-new-emerging.md#1-cognition-78b) `#cognition #devin #coding-agents`

7. **December mega-rounds roll call.** **Sierra $1.75B Series F**, **Perplexity undisclosed at $35B (Nvidia leading)**, **Exa $500M Series D at $7B (Dec 9)**, **Rogo $400M Series E (Dec 10)**, **Irregular $200M Series B (Dec 15)**, **Terray Therapeutics $157M Series C (Dec 16)**. Tracker totals: **~110 rounds, ~$24.2B MTD through Dec 28**, with ~$7.8B to AI model / infra / app companies. → [`02` §2](./02-new-emerging.md#2-mega-rounds) `#funding #sierra #perplexity #exa`

8. **Amazon Ergo (open-weights, AWS re:Invent) and Google MedGemma 2.** Amazon's first open-weight model shipped at re:Invent; Google positions MedGemma 2 as its most advanced open model for health AI developers. **Open-weights-from-hyperscalers is now a two-vendor pattern, not one.** → [`02` §3](./02-new-emerging.md#3-open-weights-hyperscalers) `#aws #google #open-weights`

9. **Claude Code 2.1.353 (Dec 18): skills over MCP are GA on Pro / Max / Ultra.** Team and Enterprise flip **Jan 21, 2027**. 2.1.352 (Dec 17) adds **per-parameter deny/ask rules for MCP tools**. 2.1.349 (Dec 16) adds **MCP events** behind `CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1`. `claude mcp add --web` adds a remote MCP server as a claude.ai connector from your terminal. → [`03` §1](./03-practical-skills-and-tools.md#1-claude-code-2-1-353) `#claude-code #mcp #skills`

10. **"Sign in with Claude" OAuth beta opened** (per aiweekly.co Dec 20), alongside Claude Quick Write and Live Translation betas, and **Claude Conjectures (Dec 17)** — a scientific-pattern-finding tool. **OAuth is the artifact that turns your MCP server into an app anyone can sign into.** → [`03` §2](./03-practical-skills-and-tools.md#2-sign-in-with-claude) `#claude #oauth #apps`

11. **Research: long-horizon-agent failure modes get named.** Four arXiv papers this cycle: **"Remembering Is Not Being Right" (2612.11030)** — agents hold state but don't check it; **"Dependable Long-Horizon LLM Agents" (2611.13254)** — trajectory-centered error entry; **AgentDoG2 (2611.41434)** — alignment for emergent risk; **ReflectPO (2610.30933)** — reflection-guided policy optimization. **Taken together: the field is naming the failure modes you'll be hired to fix.** → [`04` §2](./04-research-progress.md#2-long-horizon-agents) `#arxiv #agents #long-horizon`

12. **FDE market read (Dec 28 index snapshot): 506 open roles / 39 employers.** Databricks 119 · OpenAI 106 · Palantir 75 · Anthropic 54 · Mistral 48. Posted US ranges **~$149–245K**; average ~$193K. **Python in 77% of postings.** Catch: **78% of AI agent engineer posts want 5+ YoE, 20% want 10+ YoE** — direct friction for CS grads. → [`05` §1](./05-career-and-startup.md#1-fde-index-dec) `#fde #careers #comp`

---

## One thing to DO this Tuesday

→ **Publish one MCP server that exports a single skill, before Jan 21.** Claude Code 2.1.353 makes MCP skills GA on Pro/Max/Ultra now; Team and Enterprise flip **Jan 21, 2027**. The feed will flood with MCP-skill examples in the 3 weeks after that. **Ship yours this week so it predates the wave.** Minimum viable: one FastMCP server, one skill (e.g., `summarize-pr` or `grade-commit-message`), a 3-line SKILL.md, a `README.md` with a 20-second demo gif, and one line in your resume ("Published MCP skill server before GA — see repo"). 2–3 hours end to end. **This is the single artifact that de-risks any FDE or AI Agent Engineer screen in Q1 2027.**

## Watchlist deltas

- 🆕 **"Sign in with Claude" OAuth beta:** new thread. Watch which Tier-1 MCP server adds OAuth support first; that becomes the reference pattern.
- 🆕 **AI coding agent category at $78B (Cognition):** new comp anchor. Every coding-agent pitch deck now benchmarks against this number.
- 🆕 **OpenAI EIM-1 agent incident:** new thread. First public agent-safety-ops incident disclosed by a frontier lab in 2026; watch whether the Dec 20 "preliminary findings" post gets a full post-mortem.
- ➡️ **Anthropic–OpenAI cryptography findings (from Dec 5):** NSA pause request now public; watch for formal NIST guidance Q1 2027.
- ➡️ **FDE comp bands (from 2026-12-02):** December index pins average posted at **~$193K**, senior outliers ~$485K; Anthropic L4 ceiling thesis still intact. Watch Databricks' 119 open roles — that's the single biggest FDE recruiter right now.
- ⬇️ **"We sell Claude Desktop telemetry governance":** short-lived category. The Dec 29 Anthropic privacy walk-back collapses it back into an in-product toggle rather than a third-party tool.

---

## How to read this edition

| Time budget | Path |
|---|---|
| 60 sec | This file. Done. |
| 5 min | This file + [`01` §1](./01-big-lab-moves.md#1-claude-desktop-privacy) (Claude Desktop privacy walk-back) + [`02` §1](./02-new-emerging.md#1-cognition-78b) (Cognition $78B) |
| 20 min | [`01` §1–5](./01-big-lab-moves.md) + [`03` §1](./03-practical-skills-and-tools.md#1-claude-code-2-1-353) (Claude Code MCP skills GA) |
| Today | [`03` §4](./03-practical-skills-and-tools.md#4-ship-this-week) — publish one MCP server exporting one skill |
| This weekend | Push to GitHub with README + demo gif. See [`03` §4](./03-practical-skills-and-tools.md#4-ship-this-week) checklist. |

Source-confidence legend: `[primary]` first-party · `[secondary]` reputable journalism · `[aggregator]` curated digest · `[analysis]` analyst writeup · `[rumor]` leaked / unconfirmed.
