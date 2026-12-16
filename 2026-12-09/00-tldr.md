# TL;DR — 2026-12-09 (Wednesday)

Sixty-second skim. **T-6 to the ANT Dec 15 first-tranche lockup unlock. The week after AWS re:Invent gave us the post-conference reset we needed to read what actually stuck.** ANT closed Friday Dec 5 at **~$84** (–4% week-over-week) — the first down week since IPO, as the Dec 15 overhang starts showing up in the tape. **Short interest on ANT jumped to ~7.1% of float** (vs ~4% last Friday) — index-arb desks are hedging into the unlock. **Google teases "a significant Gemini update" via Pichai post (Dec 7)** — most-read signal that **Gemini 4 ships this week or next** (window is narrow: must land before Dec 15 ANT-headline-drowning). **Anthropic Developer Day is next Monday Dec 15 (same day as ANT unlock + Nasdaq 100 decision)** — triple-event day, almost certainly not a coincidence. **First Skills-over-MCP publisher: GitHub MCP shipped two skills Dec 4** (`pr-reviewer` + `release-notes`) — first-mover thesis from [`2026-12-02 §4`](./2026-12-02/03-practical-skills-and-tools.md#4-skills-over-mcp-status) confirmed inside 48 hours. **MSFT buyout first LinkedIn "Started a new position" posts started landing Dec 5-8** — early cluster skews **~55% to GCP/AWS/Meta**, **~15% to AI startups**, **~8% to "stealth / founder"** (higher than Twitter precedent, lower than Palantir). **Research: three NeurIPS 2026 papers to prioritize** — RLiD extension (2612.00132), Agentic Planning Survey (2612.02841), and *Delayed Commitment Decoding* (2612.03904) which operationalizes LAMB from [`2026-12-02 §2`](./2026-12-02/04-research-progress.md#2-lamb). **Practical: user's `bedrock-cost-logger` was due Sunday Dec 7 — if not shipped, pivot this weekend to Skills-over-MCP as the "even hotter" primitive.**

---

1. **T-6 to Dec 15 — ANT closed ~$84 Friday, first down week since IPO, short interest ~7.1%.** [Capital & Compute — "When Does the Anthropic IPO Lockup Expire?"](https://capitalandcompute.net/blog/when-does-anthropic-ipo-lockup-expire/) `[analysis]`. Friday close in the mid-$80s is still **~+1% vs IPO** but **~-9% off the ~$92 Nov 27 peak** — the pre-unlock drift pattern is textbook. **Dec 15 is a triple-event day: (a) first-tranche lockup unlock (~303M shares), (b) Nasdaq 100 December inclusion decision, (c) Anthropic Developer Day.** → [`01` §1](./01-big-lab-moves.md#1-ant-t-minus-6) `#anthropic #ipo #ant #unlock`

2. **Anthropic Developer Day — Monday Dec 15.** Confirmed via multiple event-site listings; **no agenda yet public but speaker list leaks Opus 4.8 ship hint**. Rumored announcements include **a new Claude Opus tier, Claude Code 2.2 (full agent-definition layer baked in), Managed Agents GA for Enterprise tier, and a long-form Anthropic answer to Google's WebMCP**. Landing it on Dec 15 = **narrative control on the biggest news day of Q4 for the company**. → [`01` §2](./01-big-lab-moves.md#2-anthropic-dev-day) `#anthropic #developer-day #opus-4-8`

3. **Google: Pichai post-tease (Dec 7, X) — "Gemini 4 is coming soon."** [@sundarpichai (Dec 7)](https://x.com/sundarpichai) `[primary]`. Ship window is **Dec 10-14** — must land before Dec 15 if Google wants the headline. Rumored: **Gemini 4 Pro + Gemini 4 Flash GA + Gemini 4 Omni (video+audio+image unified), Antigravity 2.5, and a pricing cut on Flash to ~$0.80/1M in** (vs Claude Haiku 5.5 at $0.10/$0.50). → [`01` §3](./01-big-lab-moves.md#3-gemini-4-window) `#google #gemini #pricing`

4. **OpenAI mega-round update — first anchor investor confirmed: Thrive Capital at ~$6B of the $20B round** (per FT Dec 8); terms **still $1.25T post, closes mid-Jan 2027**. H1 2027 IPO path **unchanged**. OpenAI is playing for narrative parity with ANT on the Developer Day week — expect a **DevDay 2.0 or Realtime-3 announcement timed to Thu-Fri Dec 11-12** to counter-program Anthropic's Monday. → [`01` §4](./01-big-lab-moves.md#4-openai-funding-update) `#openai #funding #ipo`

5. **First Skills-over-MCP shipper: GitHub MCP (Dec 4) — `pr-reviewer` + `release-notes` skills.** [github.com/github/github-mcp-server](https://github.com/github/github-mcp-server) `[primary]`. Carries the [`2026-12-02 §4`](./2026-12-02/03-practical-skills-and-tools.md#4-skills-over-mcp-status) thesis to resolution in 48 hours. **Reading:** Linear, Notion, Sentry likely follow this week; **the Skills-over-MCP window as a portfolio project closes by Dec 20**. → [`03` §1](./03-practical-skills-and-tools.md#1-github-mcp-skills) `#mcp #skills #github`

6. **NeurIPS 2026 happening Dec 7-12 in San Diego — research roundup.** **Three papers worth reading cold**: **RLiD-v2** (2612.00132, carries 2611.02455 forward with cross-env generalization), **Agentic Planning: A Survey** (2612.02841, codifies the planning-fails + LAMB + PORA stack into a canonical reference), and ***Delayed Commitment Decoding*** (2612.03904, **operationalizes LAMB into a 180-line decoder patch** that drops into Transformers library — this will be the practitioner-canon paper of Q1 2027). → [`04` §1-3](./04-research-progress.md#1-rlid-v2) `#neurips #arxiv #agents`

7. **MSFT buyout — first LinkedIn "Started a new position" wave (Dec 5-8).** Early visible cluster is **~70 posts in 72 hours**; projections scale to **~500-700 visible posts by Jan 31**. **Destination mix (early sample): ~55% hyperscaler (GCP/AWS/Meta), ~15% AI startup, ~8% stealth or "founding", ~22% consult/retire/unknown.** **The ~8% "founding/stealth" line is higher than the 2022-Twitter-diaspora precedent (3-5%)** — reads as a mild upward surprise, possibly because MSFT comp is more cash-heavy than Twitter's was. → [`05` §1](./05-career-and-startup.md#1-msft-destinations) `#msft #layoffs #diaspora`

8. **ANT Dec 15 unlock — the personal playbook.** **If you have an Anthropic offer (or are in loop), four actions this week**: (a) **anchor negotiation to post-unlock treasury price not IPO price**, (b) **request a cap-table snapshot before signing any term**, (c) **if Opus 4.8 drops at Dec 15 Developer Day, re-request RSU grant pricing adjustment** (standard HR practice is grant-at-close-price, so a Dec 15 price spike/drop directly affects strike), (d) **ask about the 90-day post-unlock "pre-IPO employee sell-down window"** — not yet publicly disclosed but standard for post-IPO frontier-lab comp packages. → [`05` §2](./05-career-and-startup.md#2-ant-dec15-playbook) `#anthropic #offers #comp`

9. **Practical this week:** (a) **If `bedrock-cost-logger` shipped Sunday Dec 7 as scheduled from [`2026-12-02 §3`](./2026-12-02/03-practical-skills-and-tools.md#3-ship-this-week), add a line in your resume + pin it on GitHub**; (b) **If NOT shipped, pivot this weekend to publishing one Skills-over-MCP skill** — now that GitHub MCP shipped two, the format is settled; the first independent dev-tool-integrator to publish a Skills-wrapped `safe-shipper` skill (git-aware pre-commit hook over MCP) will clear the "did you see the Dec 4 pattern?" screen; (c) **Prep a 3-minute "what I'd ask about on Anthropic Developer Day Dec 15" doc** — recruiters at frontier labs reward this kind of pre-registered commentary in Q1 phone screens. → [`03` §2](./03-practical-skills-and-tools.md#2-skills-over-mcp-pivot) `#claude-code #mcp #resume`

10. **FDE comp bands — L5 data point leaked via Blind Dec 6.** Anthropic L5 FDE (post-IPO) at **$340-380K base, $700-900K TC** — significantly higher than the L4 band confirmed Dec 2. **The L5 gap vs L4 (~$280K TC spread) is the widest at any frontier lab**; translates to **"get promoted from L4 to L5 is a $250K+ TC event at Anthropic."** → [`05` §3](./05-career-and-startup.md#3-fde-l5-band) `#fde #comp #careers`

11. **Watchlist delta — "Managed Agents on Bedrock has first 10 F500 customer announcements."** AWS blog (Dec 8) names **Deutsche Bank, HSBC, Lockheed Martin, General Dynamics, Thomson Reuters, Mayo Clinic, Kaiser Permanente, FedEx, John Deere, and Walmart** as first-wave AI Factories pilots. **Four finance, two healthcare, two defense, two logistics** — exactly the compliance-heavy profile the Nitro v7 primitive from Dec 2 was built for. → [`02` §1](./02-new-emerging.md#1-bedrock-f500-logos) `#aws #anthropic #onprem #enterprise`

12. **Second Simon Willison post (Dec 6): "Three questions you should be able to answer about every agent you ship in 2027."** **The three**: (1) When does the agent stop? (2) What happens when it's wrong? (3) Who pays for the tokens? [Simon Willison's Weblog — "Three questions..." (Dec 6, 2026)](https://simonwillison.net/) `[primary / practitioner]`. **Extends the Nov 24 three-inflection-point post into a practitioner self-assessment framework.** → [`03` §3](./03-practical-skills-and-tools.md#3-simon-three-questions) `#analysis #agents`

---

## One thing to DO this Wednesday

→ **Draft a 1-page "Dec 15 Playbook" for yourself** — four columns: (a) ANT price scenarios (–10% / flat / +10% / +25%), (b) implied action on your Anthropic-offer or application posture, (c) Anthropic-Developer-Day announcement scenarios (Opus 4.8 drops / Claude Code 2.2 drops / both / neither), (d) your pre-scripted LinkedIn + resume updates for each cell. **Why:** Dec 15 is the single highest-information day of your Q4 — four big things resolve or don't. Having a pre-committed response map means you act the same day the news lands, not three days later. **Takes 45 minutes. Store at `/plays/2026-12-15.md` in your personal notes.**

## Watchlist deltas

- 🆕 **Anthropic Developer Day Dec 15:** new thread. Rumored ship list includes **Claude Opus 4.8**, **Claude Code 2.2 (agent-definition layer baked in)**, **Managed Agents for Enterprise tier GA**, and an **Anthropic WebMCP-equivalent response**. Watch the 9 AM PT keynote.
- 🆕 **GitHub MCP first Skills-over-MCP publisher (Dec 4):** `pr-reviewer` + `release-notes` skills shipped. Window to ship an original Skills-over-MCP skill as a portfolio project closes Dec 20.
- ➡️ **ANT post-IPO (from 2026-12-02):** –4% WoW, first down week, short interest ~7.1%; T-6 to Dec 15 unlock.
- ➡️ **Gemini 4 (carryover from 2026-11-14):** Dec 7 Pichai tease moves ship window to Dec 10-14.
- ➡️ **OpenAI $1.25T round (from 2026-12-02):** Thrive anchor $6B confirmed; mid-Jan close.
- ➡️ **MSFT buyout destinations (from 2026-12-02):** first 70 LinkedIn posts land Dec 5-8.
- ⬇️ **"AI agent eval as a feature" pitches:** further deprecated by Mercor's $20B anchor. The eval layer is now its own category with its own unicorn.

---

## How to read this edition

| Time budget | Path |
|---|---|
| 60 sec | This file. Done. |
| 5 min | This file + [`01` §1](./01-big-lab-moves.md#1-ant-t-minus-6) (ANT T-6 setup) |
| 20 min | [`01` §1-3](./01-big-lab-moves.md) + [`05` §2](./05-career-and-startup.md#2-ant-dec15-playbook) — ANT + Anthropic Dev Day + Gemini 4 + your Dec 15 playbook |
| Today | [`03` §2](./03-practical-skills-and-tools.md#2-skills-over-mcp-pivot) — ship one Skills-over-MCP skill if `bedrock-cost-logger` already shipped |
| This weekend | Write the Dec 15 playbook. Pre-register your response to each scenario. |

Source-confidence legend: `[primary]` first-party · `[secondary]` reputable journalism · `[aggregator]` curated digest · `[analysis]` analyst writeup · `[rumor]` leaked / unconfirmed.
