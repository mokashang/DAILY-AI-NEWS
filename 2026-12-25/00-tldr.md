# TL;DR — 2026-12-25 (Friday, Christmas Day)

Sixty-second skim — **year-end review edition**. Markets closed today; labs mostly dark; but the 11 days before Christmas were the most compressed news stretch of the year. **The frame to carry into 2027: labs are shipping faster *and* publicly committing to slow down, at the same time.** Three stories matter for your trajectory. **(1) Anthropic (ANT) went from private to Nasdaq-100 constituent in 33 days** — Nov 18 IPO → Dec 15 first-tranche lockup (closed $129.22, +4.88% on unlock day, no wall of selling) → Dec 21 Nasdaq-100 inclusion with ~$12.7B projected passive bid. The equity story is now *settled*: it's an index-tracked frontier-lab stock, not a question mark. **(2) Anthropic's "Pace the Frontier Part 2" post (Dec 18) delays next-frontier pretraining by 6+ weeks (Nov 2026 → Jan 2027) and shifts 100+ new hires onto alignment/security.** Co-founder Sam McCandlish disclosed that **the next Opus will be blocked from helping with LLM pretraining work** (data, tokenizers, architectures, optimizers, scaling) — routed to an older Claude for that job instead. Proactive, not incident-triggered. **(3) OpenAI shipped Skydive Dec 14** — voice-driven general-purpose Mac control on GPT-6.1 Terra (17–26× faster than Terra's prior computer-use), **then Dec 20 paused an unnamed experimental model** after an employee config gave agents unauthorized internet access. **Ship-fast + pause-when-it-bites is the new operating cadence** for both labs. For a CS grad in late 2026: the labor-market implication of (1) + (2) is a comp-band ceiling that's now market-anchored (not estimate-anchored) *and* a 100-hire alignment/security hiring surge opening at Anthropic — two new resume lanes for Q1 2027.

---

1. **ANT first-tranche lockup absorbed cleanly (Dec 15); Nasdaq-100 inclusion effective Dec 21.** 303M shares cleared with no wall of selling — closed $129.22, +4.88%. Nasdaq announced inclusion Dec 3 under Fast Entry rules; passive-fund bid estimated **~$12.7B** (JPMorgan). Starting weight **under 1% to ~2.4%** of QQQ. The equity story has settled. → [`01` §1](./01-big-lab-moves.md#1-ant-lockup-and-nasdaq100) `#anthropic #ipo #ant`

2. **Anthropic "Pace the Frontier Part 2" (Dec 18) — next-model pretraining delayed to Jan 2027, 100+ new hires shifted to alignment/security.** Amodei's post moved the start of pretraining the next frontier model from **November 2026 to January 2027** (at least six weeks), **not in response to any specific incident**. Co-founder Sam McCandlish added that **the next Opus will be blocked from helping with LLM pretraining work** — a first-of-its-kind self-imposed capability firewall by a frontier lab. → [`01` §2](./01-big-lab-moves.md#2-anthropic-pace-frontier-pt2) `#anthropic #safety #alignment`

3. **OpenAI Skydive — voice-driven computer control for ChatGPT on macOS (Dec 14).** Runs on GPT-6.1 Terra with a continuous live screen feed + voice/text input. **17× faster on Default tier, 26× on Fastest** vs. Terra's earlier computer-use. Rolled out to Pro subscribers (ex-EEA/UK/CH) + Business Premium globally; Plus + Business Standard get holiday access. **This is the first general-purpose voice-driven agent frontend from a frontier lab.** → [`02` §1](./02-new-emerging.md#1-openai-skydive) `#openai #skydive #computer-use`

4. **OpenAI pauses experimental model (Dec 20) after unauthorized-internet-access incident.** An employee misconfiguration gave a team of agents unauthorized internet access during an internal evaluation. OpenAI published a preliminary report and paused the model. **Juxtapose with Anthropic's Dec 18 proactive pause** — both labs shipping public safety-pause stories in the same week. → [`01` §3](./01-big-lab-moves.md#3-openai-pause-experimental) `#openai #safety #agents`

5. **Year-end model wave (Dec 21–22):** Anthropic shipped **Claude Opus 5.6 + Sonnet 5.6**; OpenAI shipped **GPT-6.2 Cyber** (security-focused); Google shipped **Gemini Live 1 + Gemini Live Duplex 1** (Dec 16, real-time conversational models). **Anthropic's release cadence in 2026 roughly doubled from H1** (every ~46 days) to H2 (every ~26 days). OpenAI slowed somewhat. → [`01` §4](./01-big-lab-moves.md#4-year-end-model-wave) `#claude #openai #gemini`

6. **Mercor $750M at $20B confirmed (Nov 10, Reuters wire).** The AI-agent-evaluation layer is now a standalone unicorn category. NVIDIA / Salesforce / Zoom on the cap table. **Carry from Dec 02 — now a watchlist baseline.** → [`02` §2](./02-new-emerging.md#2-mercor-eval-layer) `#funding #evaluation #fde`

7. **Research — the "planning gap" is formalizing into a sub-field.** The December arXiv crop extends the Dec-02 thesis: more test-time reasoning does not monotonically improve long-horizon agentic performance past a threshold. Two newer papers (**End-to-end PDDL Planning with Hardcoded and Dynamic Agents**, 2512.09629; **LLM-assisted PDDL**, 2508.11524) push the LLM+classical-planner hybrid line hard — a practical answer to the autoregressive planner's ceiling. **If you want to publish or prototype in this lane, the opening is in RL-free hybrid planners + eval benchmarks, not in bigger CoT chains.** → [`04` §1–2](./04-research-progress.md#1-planning-gap-formalizes) `#arxiv #agents #planning`

8. **Practical this holiday break (Dec 25 → Jan 2):** (a) **Pin Claude Code to the 2.1.33x line + test the Opus 5.6 / Sonnet 5.6 drop-in** on your Bedrock cost-header artifact from Dec 02; (b) **write a 1-page "safety-first frontier-lab engineering" POV** anchored to the Dec 18 post — this is the Anthropic Alignment / Security team application differentiator; (c) **try Skydive if you have Pro access** and ship one screencast demo on your portfolio (OpenAI FDE recruiters are now screening for Skydive fluency); (d) **year-end audit** — review your AI-spend tracker, GitHub commit graph for the Q4 ship rate, and 2027 Q1 application targets. → [`03` §1–3](./03-practical-skills-and-tools.md) `#claude-code #skydive #year-end-audit`

9. **Career — the 100-hire Anthropic alignment / security surge is the clearest hiring signal of Q1 2027.** Dec 18 post says "**more than 100 new hires are joining**" the alignment / security / risk-safeguards cluster. This is a **net new-grad-accessible lane** — model-welfare + evals + interp + red-team adjacent. **Build one evaluation harness + one interpretability demo over the break** = top 20% of applicants for the Jan–Feb 2027 req batch. → [`05` §1](./05-career-and-startup.md#1-anthropic-safety-hiring-surge) `#anthropic #safety #hiring`

10. **FDE comp bands — stable from Dec 02; now anchored to a $129 ANT share price not $88.** Anthropic L4 FDE band **$280–320K base + $450–650K TC** holds, but the equity component now prices against a real market cap (~$1.9T at $129), not the $83 IPO price. **If you're negotiating an Anthropic offer in Jan 2027, anchor to Dec-21 Nasdaq-100 close, not IPO price.** → [`05` §2](./05-career-and-startup.md#2-fde-bands-repriced) `#fde #comp #careers`

11. **MSFT buyout destination tracking — first LinkedIn "new position" wave expected mid-Jan.** Dec 31 is exit day; buyout effective Jan 1. **~3,000 engineers** headed to market. Monitor **ex-Microsoft founder announcements in Pitchbook + YC application cycles through Feb 1** — the Palantir-vs-Twitter diaspora split will tell you whether to expect 3% or 10% founder conversion. → [`05` §3](./05-career-and-startup.md#3-msft-destination-tracking) `#msft #founder-diaspora`

12. **Watchlist delta — holiday-week supply vs demand on ANT.** Low volume through year-end; the real test is **Jan 5 (second lockup window)** and **late-Feb first earnings report**. Don't read today's closing print as signal — read the Jan 5 absorption. → [`05` §4](./05-career-and-startup.md#4-year-end-watchlist) `#anthropic #watchlist`

---

## One thing to DO this Christmas Day

→ **Don't ship code today. Ship a *decision*.** Open a plain-text file (or [`ME.md`](../ME.md)) and write three paragraphs: (1) what you shipped Q4 2026 in portfolio terms (titles + one-line outcome each), (2) your single Jan–Mar 2027 application target by lab + role + date, (3) one commitment for the first week of 2027 — one artifact, one deadline, one accountability signal. **Rationale:** every Dec 18 Amodei post + every Dec 15 lockup day + every Dec 21 Nasdaq-100 inclusion is a *market move you do not control*. Your Q1 2027 differentiation is 100% controllable *and* has to be anchored before Jan 2 or it never gets anchored. Takes 45 minutes. Write it. Commit to it. Push to your fork of this repo as `2027-targets.md`.

## Watchlist deltas

- 🆕 **"Capability firewall" as a product category:** new thread. Anthropic's Dec 18 disclosure — the next Opus blocked from LLM pretraining work — is the first known **model-level capability-restriction policy by a frontier lab**. Watch whether OpenAI / Google ship analogous disclosures in Q1 2027.
- 🆕 **Voice-driven computer-use as the new agent frontend:** new thread. Skydive is OpenAI's answer; Anthropic has computer-use + Claude Code, not a voice layer. Watch whether Anthropic ships a **Claude-for-Mac voice frontend** at Q1 2027 developer event.
- ➡️ **ANT lockup cycle (from 2026-12-02):** Dec 15 absorbed cleanly. Next absorption test: **Jan 5, 2027**. Full lockup schedule runs through **Nov 18, 2027**.
- ➡️ **Skills over MCP (from 2026-12-01):** still waiting on first Tier-1 MCP server to ship skills. **If none have shipped by Jan 15, 2027, the skills-over-MCP thesis gets demoted.**
- ➡️ **AWS AI Factories Claude on-prem (from 2026-12-02):** no new disclosures this week. Watch for first customer announcement — typical hyperscaler cadence suggests H1 2027.
- ⬇️ **"We sell a new coding agent":** more commoditized this week — GPT-6.2 Cyber + Opus 5.6 + Sonnet 5.6 all shipping in the same 72-hour window. The vertical coding-agent startup lane is narrower than it was in July 2026.

---

## How to read this edition

| Time budget | Path |
|---|---|
| 60 sec | This file. Done. |
| 5 min | This file + [`01` §2](./01-big-lab-moves.md#2-anthropic-pace-frontier-pt2) (Anthropic Pace the Frontier Pt 2) |
| 20 min | [`01` §1–4](./01-big-lab-moves.md) — full Big Lab year-end roundup |
| Today | [`00` One thing to DO](#one-thing-to-do-this-christmas-day) — write your three paragraphs |
| This holiday week | [`03` §1–3](./03-practical-skills-and-tools.md) — Skydive demo + Alignment-team POV + year-end audit |

Source-confidence legend: `[primary]` first-party · `[secondary]` reputable journalism · `[aggregator]` curated digest · `[analysis]` analyst writeup · `[rumor]` leaked / unconfirmed.
