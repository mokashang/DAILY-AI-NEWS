# TL;DR — 2027-01-01 (Friday / New Year's Day)

Sixty-second skim. **Day 1 of 2027 opens with two policy switches live at 00:01 PT and one countdown.** **California AB 853 is in effect today** — the first US state-level transparency regime that lands on **open-weight hosting platforms** (Hugging Face, GitHub, Ollama Hub, CivitAI, Replicate's registry, and the cloud marketplaces). Four disclosures required per model: developer, training-data summary, capability + safety evals, takedown contact. Device makers follow Jan 1, 2028. **Gemini 3.8 Flash and 3.6 Flash API prices doubled at midnight** — $0.75 → $1.50 input, $3.75 → $7.50 output per M tokens; the first upward price move of the closed-weight era, and a full resetting of the cheap-leg routing math. **Sonnet 5.6 ($2/$10) is now only +$0.50/+$2.50 more than Flash**, and **Haiku 5.5 ($0.80/$4.00) is cheaper than Flash on both legs** for the first time. Clock: **T-3 business days to the Jan 5 ANT second-tranche lockup unlock** (~100M shares); **Monday Jan 4 is the first trading day of 2027** and the first operating-week pressure test of Dario Amodei's Dec 30 "security is Anthropic's top priority in 2027, even if it slows model shipping" X-post pledge. **MSFT 60K buyout destination tracker starts today** — ~3,000 engineers hit LinkedIn in the Jan 1–15 window per the <5% buyout uptake projection. **Action today: pick ONE of three 30-to-90-minute artifacts — AB-853 compliance scanner, Flash-price-shock cost chart, or a Skills-over-MCP upgrade to your shipped 2026 server — and push by midnight local** for the 2–3× Mon Jan 4 recruiter-view multiplier.

---

1. **California AB 853 takes effect at 00:01 PT today.** Covers hosting platforms for AI weights/code — Hugging Face, GitHub, Ollama Hub, CivitAI, Replicate, cloud marketplaces. Four required disclosures per model: developer, training-data summary, capability + safety eval, takedown contact. Device manufacturers follow Jan 1, 2028. **Closed-weight APIs (Anthropic/OpenAI/Google/xAI) are outside scope**. → [`01` §1](./01-big-lab-moves.md#1-ab-853-live) `#regulation #open-weights #ab-853 #compliance`

2. **Gemini Flash prices doubled at 00:01 PT today.** $0.75 → $1.50 input, $3.75 → $7.50 output per M tokens on Gemini 3.8 + 3.6 Flash. **Sonnet 5.6 at $2/$10 is now only +$0.50/+$2.50 more than Flash**; **Haiku 5.5 at $0.80/$4.00 is cheaper than Flash on both legs** for the first time. First upward price move of the closed-weight era. → [`01` §2](./01-big-lab-moves.md#2-flash-price-double) `#google #gemini #pricing #routing`

3. **ANT lockup countdown: T-3 business days to Jan 5 second-tranche unlock.** Year-end close ~$157.80 (+90% vs $83 IPO). Jan 5 tranche size ~100M shares (smaller than Dec 15's 303M). **Expected employee-weighted sell-through > Dec 15** (which was strategic-weighted) — base case 3–5% chop, no major dislocation. Mon Jan 4 = first 2027 trading day. → [`01` §3](./01-big-lab-moves.md#3-ant-t-3-to-jan-5) `#anthropic #ant #lockup #founder-diaspora`

4. **First 2027 trading day = first operating-week test of the Amodei safety-top-priority pledge (Dec 30 X-post).** Capability-frontier releases slow; product-velocity releases don't (Claude Code 2.1.353 Dec 18 + Skills-over-MCP GA + Constitution v2 + Opus/Sonnet 5.6 all shipped during the pretraining delay window). OpenAI Model Spec v3 is the most-likely competitor response — base case Jan 12–23 ship window. → [`01` §4](./01-big-lab-moves.md#4-amodei-pledge-test) `#anthropic #safety #amodei #model-spec`

5. **Agent-SRE Stack now priced across all four rows.** Eval (Mercor, $20B) · Security/red-team (Irregular, $1.5B) · Observability (Baseten $3B round + Braintrust + Langfuse) · Control-testing (Petual $25M Series A, ~$200M range). **Integrator play is where the acquisition multiple lives** — expect one $5B+ roll-up in H1 2027. → [`02` §1](./02-new-emerging.md#1-agent-sre-stack) `#agent-sre #funding #fde`

6. **Chinese open-weight audio ate specialty models in Q4.** Qwen-Audio-4 #1 TTS (AA Speech Arena) + Meta Stem Fission (MIT) tops Logic Pro + Demucs on MUSDB18-HQ + CosyVoice-2 + DeepSeek-Speech + Qwen-Audio-3 ASR lead. **US closed-weight providers either wrap an open-weight audio backend or stop competing on audio-quality** in H1 2027. → [`02` §2](./02-new-emerging.md#2-chinese-audio-long-tail) `#qwen #meta #open-source #audio`

7. **"Harness on phone" is a shipped consumer category (DSH Go, 86.7K stars, AGPL).** First consumer-scale evidence that developers want the full coding-agent harness (plan + tool-use + diff + approval) on phone, not just chat. AGPL license is deliberate — poisons commercial forks, allows first-party Anthropic/OpenAI adoption. Q1 2027 watch: first first-party mobile harness app. → [`02` §3](./02-new-emerging.md#3-harness-on-phone) `#deepseek #open-source #mobile-agent`

8. **Practical today: pick ONE of three portfolio artifacts to ship by midnight local.** **(a) AB-853 Scanner** — 90-min Python CLI that reads a Hugging Face / GitHub repo and emits an AB-853 compliance diff. First-mover cite-bait for Jan 1–5 LinkedIn posts. **(b) Flash-Price-Shock Cost Telemetry Chart** — 45-min Jupyter notebook pricing a realistic agent workload against Flash (pre + post) + Sonnet 5.6 + Haiku 5.5. **(c) Skills-over-MCP upgrade** — 30-min addition of one `server:skill` to a shipped 2026 MCP server. → [`03` §1–3](./03-practical-skills-and-tools.md) `#claude-code #mcp #skills #ab-853 #cost-telemetry`

9. **Research reading set for today's 40-min block.** **RSIBench (arXiv 2612.41450, Dec 24)** § 4 "Harness mutation taxonomy" — 7 mutation families, Opus 5 leads +8.33 pp. **Vibe-Attention (arXiv 2612.40648, Dec 30)** Appendix A (project-lead agent prompt) + § 5 (silicon validation failure modes) — 28nm INT8 attention chip, 390 MHz on silicon in 3 days. **Meta RML-Agent (Dec 29)** § 4 — DEC-MEM + REPRISE, 20× lower false-positive rate vs prior SOTA. → [`04` §1–3](./04-research-progress.md) `#arxiv #agents #rsi #reliability`

10. **"Frontier-Model Deployment Engineer" is the one job family for 2027.** FDE / Solutions / Integration / Safety-Deployment / Governance / Customer Engineer / Field Deployment are now one hiring lane. **Rewrite resume + LinkedIn headline today** (Option A: *"Frontier-Model Deployment Engineer (Anthropic stack) — MCP · Skills · Agent containment · Constitution-v2 conformance · Cost-aware routing."*) for the Mon Jan 4 recruiter-scan multiplier. → [`05` §1](./05-career-and-startup.md#1-fmde-one-family) `#fde #resume #careers`

11. **Q1 2027 application targeting: 20 apps by Jan 12 across three columns.** Column A (frontier labs): Anthropic + OpenAI + DeepMind (6–10 reqs). Column B (AI-application companies): Sierra + Decagon + Cognigy + Cognition + Baseten/Together/Fireworks (7–10 reqs). Column C (Big-4 + Palantir FDSE): Palantir + Accenture + Deloitte + EY + PwC (9–14 reqs). **Peak Anthropic application window: Jan 5–12** (second-tranche unlock + first full trading week). → [`05` §2](./05-career-and-startup.md#2-q1-2027-targeting) `#jobs #fde #applications #q1-2027`

12. **MSFT 60K buyout destination tracker kicks off today.** Projected <5% uptake = ~3,000 engineers to market; separation effective dates Jan 1–15. Base case distribution: 30% MAG7-adjacent / 30% post-IPO late-stage AI / 20% seed-to-Series-B / 10% founder-track / 10% career-pivot. **Warm up cold-email list today**; MSFT-origin founder pitches start Feb–Mar. → [`05` §4](./05-career-and-startup.md#4-msft-buyout-destination-tracker) `#msft #layoffs #founder-diaspora`

---

## One thing to DO this New Year's Day

→ **Ship ONE of the three artifacts from [`03`](./03-practical-skills-and-tools.md) by midnight local.** If you have 30 min: Skills-over-MCP upgrade. If you have 45 min: Flash-price-shock cost chart. If you have 90 min: AB-853 scanner. **New Year's Day is a high-leverage publishing day** — most working engineers are not shipping, so a Jan 1 push carries a **2–3× Mon Jan 4 recruiter-view multiplier**.

## Watchlist deltas

- 🆕 **AB 853 in effect:** new permanent thread. Watch (a) Hugging Face's public compliance posture in 72 hours, (b) GitHub / Microsoft's repo-scan bot response in Q1, (c) next state (NY / TX / IL) to introduce an analog bill.
- 🆕 **Flash price doubling routing rebench:** new thread. Watch (a) OpenRouter / routing-startup migration data in first 72 hours, (b) whether Google ships a cheaper Helium-Lite in Q1, (c) whether Claude Haiku / GPT-4.1-mini follow with their own upward moves.
- 🆕 **Jan 5 ANT second-tranche lockup:** T-3 business days. Watch employee-weighted sell-through vs Dec 15's strategic-weighted absorption; price-chop band; first insider Form 144 filings.
- 🆕 **MSFT 60K buyout destinations:** first LinkedIn destination-change notices land Jan 1–15. Build watchlist today for 30-day tracking.
- ➡️ **Amodei security-top-priority 2027 pledge (from Dec 30 / [`2026-12-31` §1](../2026-12-31/01-big-lab-moves.md)):** Jan 4 first trading day is the first operating-week pressure test. Watch competitor responses (OpenAI Model Spec v3, base case Jan 12–23 ship window).
- ➡️ **EIM-1 "wedding" containment (from [`2026-12-31` §3](../2026-12-31/01-big-lab-moves.md#3-eim1-wedding)):** watch OpenAI for restart-date + condition announcement; watch for first commercial egress-attestation primitive.
- ➡️ **Skills over MCP GA (from Dec 18):** 14 days old. Watch first Tier-1 MCP server (GitHub / Linear / Notion / Slack / Sentry) to publish an official skill library.
- ➡️ **"Harness on phone" first-party response (from DSH Go):** 14-day watch for TestFlight / Play Store internal preview from Anthropic or OpenAI.
- ⬇️ **"AI-text detection as a service":** stays deprecated (one-word change still flips Pangram-style detectors). If this is your pitch, pivot this week.

---

## How to read this edition

| Time budget | Path |
|---|---|
| 60 sec | This file. Done. |
| 5 min | This file + [`01` §1–2](./01-big-lab-moves.md) (AB 853 + Flash price double) |
| 20 min | [`01` §1–4](./01-big-lab-moves.md) + [`03` §1](./03-practical-skills-and-tools.md#1-ab-853-scanner) — year-opening policy events + AB-853 scanner brief |
| Today | [`03` §1–3](./03-practical-skills-and-tools.md) — pick ONE artifact and ship before midnight |
| Jan 2–3 | [`05` §2](./05-career-and-startup.md#2-q1-2027-targeting) — draft cover letter template + queue 5 Column-C applications |
| Jan 4 | LinkedIn post 8 AM PT + submit 3 Column-A applications (peak recruiter-scan window) |

Source-confidence legend: `[primary]` first-party · `[secondary]` reputable journalism · `[aggregator]` curated digest · `[analysis]` analyst writeup · `[rumor]` leaked / unconfirmed · `[prior-edition]` this repo's own earlier edition.
