# TL;DR — 2026-12-02 (Wednesday)

Sixty-second skim. **AWS re:Invent Day 2 locks in the on-prem story and ships the primitive that makes it legally defensible.** TechCrunch confirms (6:00 AM PST, Dec 2) that **AWS AI Factories now runs Claude inside the customer's own data center**, through Amazon Bedrock, with **AWS-managed hardware** (Trainium + NVIDIA GPUs) that the customer powers and houses. The new primitive: **Nitro v7** — a workload-isolation layer that the article specifically says **blocks prompts, outputs, and file uploads from reaching either AWS or Anthropic** (no "context exhaust" available for training or for competing-product building). Anthropic says Nitro v7 is **"one reason it allowed on-premises deployment."** Alongside: **Claude Managed Agents for Amazon Bedrock** goes GA — enterprises can now define, govern, and run Claude agents inside their own AWS account. Day 2 also ran **"Claude Code on Amazon Bedrock: ship a feature or orchestrate agents"** — the marquee Anthropic session positioning Claude Code as the Bedrock-native agent orchestration frontend. **ANT trades ~$88 Friday (first-week recap) heading into the Dec 15 first-tranche unlock.** **OpenAI's scaled-back ~$20B/$1.25T round is still being negotiated; IPO slipped to H1 2027.** **Mercor's $750M at $20B (Nov 10)** gets confirmed from Reuters wire — the AI-agent-evaluation layer is now a unicorn category of its own. Short practical: **install Claude Code 2.1.33x + wire the Bedrock AWS_BEDROCK_MODEL_ID = anthropic.claude-managed-agent-v1 env var** before this weekend.

---

1. **AWS re:Invent Day 2 (Dec 2): Claude on-prem goes GA on AI Factories; Nitro v7 is the isolation primitive.** AWS AI Factories is a **fully managed AWS AI stack** (Trainium chips + NVIDIA GPUs + Bedrock control plane + networking + storage) that AWS installs and operates inside the customer's own facility. **Customers supply power and square footage; Amazon supplies and operates everything else.** **Nitro v7 blocks prompt / output / file-upload data from reaching AWS or Anthropic** — the "context exhaust" firewall. TechCrunch (Dec 2) is the primary wire. → [`01` §1](./01-big-lab-moves.md#1-aws-reinvent-day2) `#aws #anthropic #onprem #nitrov7`

2. **Claude Managed Agents for Amazon Bedrock is GA.** Enterprises can define a Claude-based agent inside their own AWS account, attach AWS-native tools (Lambda, Step Functions, Bedrock Knowledge Bases), and inherit AWS IAM for policy. **This is the IAM-governed version of the Managed Agents Anthropic shipped Nov 10 on its own platform.** → [`01` §2](./01-big-lab-moves.md#2-claude-managed-agents-bedrock) `#aws #claude #agents`

3. **"Claude Code on Amazon Bedrock" session — Dec 2 at The Venetian.** Anthropic's Day-2 marquee session positions **Claude Code as the Bedrock-native agent frontend** — the same coding harness FDEs use internally, now wired to Bedrock agents + Knowledge Bases. If you build one AWS-hosted MCP-published skill this quarter, this is the deployment path to target. → [`03` §1](./03-practical-skills-and-tools.md#1-claude-code-bedrock) `#claude-code #bedrock #mcp`

4. **ANT post-IPO: ~$88 Friday close, +~7% above the $83 IPO after one full week.** First full trading week behind us; **Dec 15 first-tranche lockup unlock** (~303M shares) is the next supply event. Nasdaq 100 inclusion decision later this month. **Still no insider public-founder announcement for seed-stage LPs**; expect the first in January. → [`01` §3](./01-big-lab-moves.md#3-ant-post-ipo-weekone) `#anthropic #ipo #ant`

5. **OpenAI's scaled-back mega-round talks continue at ~$20B / $1.25T.** FT (Dec 1) cited weak demand after the Anthropic debut; **IPO explicitly pushed to H1 2027** (CFO Friar had flagged the 2027 slip in June). Revenue mix: ~$10B/qtr with growing losses. Altman's **bounded-superintelligence safety-cap** post (Nov 30) is the paired positioning move. → [`01` §4](./01-big-lab-moves.md#4-openai-funding-reset) `#openai #funding #ipo`

6. **Mercor $750M Series D at $20B valuation (Nov 10, 2026) — Reuters wire confirmed.** The AI-agent-evaluation layer is now a standalone $20B category. **Corporate check-writers: NVIDIA, Salesforce, Zoom.** No single lead-investor disclosed. Thesis: **the one layer every Claude / Gemini / GPT agent customer must pay someone for is "did it actually do the job"** — Mercor + Scale + Surge are the three private comparables to track for FDE-lane job markets. → [`02` §1](./02-new-emerging.md#1-mercor-750m) `#funding #evaluation #fde`

7. **Research this week: planning is *still* the hard part for long-horizon LLM agents.** Three January-indexed papers on arXiv lay out the thesis: **"Why Reasoning Fails to Plan"** (2601.22311, a planning-centric autopsy of long-horizon decision-making), **LAMB** (2610.26955, latent-multi-hypothesis-belief tracking for long-horizon agents), and **PORA** (2610.27119, learning when more reasoning actually pays). **Together: more reasoning ≠ more capability past a threshold; the decoder has to know when to stop.** → [`04` §1–3](./04-research-progress.md#1-planning-fails) `#arxiv #agents #planning`

8. **Simon Willison: "Three LLM inflection points in twelve months"** (simonwillison.net, Nov 24). Argues the three real jumps of the year were (a) sustained multi-day autonomous work (Claude Code), (b) agent harnesses as first-class programming environments, (c) on-prem frontier-model deployment. **Dec 2's AWS AI Factories news hits (c) on the nose — Simon's thesis just got confirmed.** → [`03` §2](./03-practical-skills-and-tools.md#2-inflection-points) `#analysis #claude-code`

9. **Practical this week: (a) Pin Claude Code to 2.1.33x + wire ANTHROPIC_BEDROCK_MODEL_ID=anthropic.claude-managed-agent-v1 before AI Factories pilots open to Startup tier; (b) Build one AWS Lambda tool for Claude Managed Agents — this is the "hello world" FDEs will ask you to draw on a whiteboard in Q1 screens; (c) Add a "Claude Code on Bedrock" bullet to your resume if you've shipped anything on the AWS stack; (d) Prototype one cost-decomposition dashboard reading from the Bedrock Gateway cost headers → that's the "Datadog-for-AI-spend" wedge opened up by Bedrock Gateway shipping as table-stakes.** → [`03` §3](./03-practical-skills-and-tools.md#3-ship-this-week) `#claude-code #bedrock #resume`

10. **MSFT buyout outcome tick: Jan 1 destination tracking.** Dec 1 deadline passed yesterday; voluntary-separation uptake projected **<5% = ~3,000 engineers** headed to market. First visible destinations will land on LinkedIn mid-January. **The 2015-Palantir-diaspora precedent says 10–15% start companies in the following 24 months; the 2022-Twitter-diaspora precedent says 3–5%.** MSFT sits closer to the latter because non-equity-weighted exits don't create founder-grade capital. → [`05` §1](./05-career-and-startup.md#1-msft-buyout-tick) `#msft #layoffs #founder-diaspora`

11. **FDE comp bands further crystallize post-ANT-IPO.** Anthropic S-1 Exhibit 10.x discloses NEO comp but not FDE bands directly; **secondary verification via first-public-filing proxies now anchors the band at $280–320K base + $450–650K TC for L4 FDE**. OpenAI FDE unchanged at $162–280K base + $350–550K TC. Palantir new-grad FDE-adjacent (Forward Deployed Software Engineer) $135–145K base + equity. **The Anthropic band is now the ceiling**; every other lab anchor-prices against it. → [`05` §2](./05-career-and-startup.md#2-fde-bands) `#fde #comp #careers`

12. **Watchlist delta — the on-prem thesis crystallized today.** Yesterday Day 1 teased it; Dec 2 TechCrunch + Anthropic confirmed the specific technical primitive (Nitro v7) that makes it defensible. **This is now an enterprise-AI-sales-engineer hiring surge thread**; every F500 CISO just got a budget-line reason to run Claude-on-prem pilots in H1 2027. → [`05` §3](./05-career-and-startup.md#3-ai-sales-eng) `#enterprise #sales-eng #hiring`

---

## One thing to DO this Wednesday

→ **Write a 60-line Python script that calls Bedrock's `InvokeModelWithResponseStream` on a Claude model and logs the `x-amzn-bedrock-cost` + `x-amzn-bedrock-input-tokens` response headers to a sqlite DB, grouped by IAM role.** **Why:** this is the minimum viable artifact that proves you understand (a) Bedrock-native Claude invocation, (b) the Bedrock Gateway cost headers (shipped Dec 1), (c) IAM-identity-scoped observability. Push to GitHub by Sunday with a 2-paragraph README explaining why this matters as a "pre-governance" primitive. Takes 2–3 hours. **This is the resume line that gets a second screen from any Bedrock-shop FDE recruiter in Q1.**

## Watchlist deltas

- 🆕 **Nitro v7 as a context-exhaust firewall:** new thread. Watch whether Azure (Confidential-GPU) and GCP (Confidential-Compute-for-Vertex) ship marketing-equivalent isolation stories in Q1.
- 🆕 **Claude Code on Bedrock as the agent frontend:** new thread. If the Bedrock Agents + Claude Code pairing becomes the F500-pilot default pattern, the "AI Integration Engineer with Bedrock cert" lane becomes even wider than the AWS AI Factories lane.
- ➡️ **ANT post-IPO (from 2026-12-01):** +7% above IPO after week one; watch Dec 15 first-tranche unlock + Nasdaq 100 inclusion.
- ➡️ **Skills over MCP (from 2026-12-01):** 8 days old; watch which Tier-1 MCP server publishes the first skill. Candidates: GitHub (most likely), Linear, Notion, Slack, Sentry.
- ➡️ **OpenAI $1.25T talks (from 2026-12-01):** still open. First confirmed lead would move the number — watch for Thrive or Softbank anchor announcement.
- ⬇️ **"We sell AI cost visibility":** further deprecated by Bedrock Gateway. If your pitch is "Vantage-for-LLMs", pivot to cross-cloud or per-feature decomposition this week.

---

## How to read this edition

| Time budget | Path |
|---|---|
| 60 sec | This file. Done. |
| 5 min | This file + [`01` §1](./01-big-lab-moves.md#1-aws-reinvent-day2) (AI Factories + Nitro v7) |
| 20 min | [`01` §1–4](./01-big-lab-moves.md) + [`03` §1](./03-practical-skills-and-tools.md#1-claude-code-bedrock) — AWS × Anthropic + Claude Code on Bedrock |
| Today | [`03` §3](./03-practical-skills-and-tools.md#3-ship-this-week) — write the 60-line Bedrock cost-header logger |
| This weekend | Publish the Bedrock cost-header logger to GitHub with README. See [`03` §3](./03-practical-skills-and-tools.md#3-ship-this-week) checklist. |

Source-confidence legend: `[primary]` first-party · `[secondary]` reputable journalism · `[aggregator]` curated digest · `[analysis]` analyst writeup · `[rumor]` leaked / unconfirmed.
