# 03 — Practical Skills & Tools (2026-12-31)

Hands-on workflows, tools, prompting, cost discipline. Act on this TODAY (or by Jan 3, when the holiday promo on Opus 5.6 ends).

---

## 1. Gemini 3.8 Flash + 3.6 Flash API prices DOUBLE tomorrow (Jan 1, 2027). <a id="1-flash-price-double"></a>

**What happened.** Google's **Gemini 3.8 Flash and 3.6 Flash** API prices **double on Jan 1, 2027**:

| SKU | Before (through Dec 31) | After (from Jan 1) |
|---|---|---|
| Flash input | $0.75 / M tokens | **$1.50 / M tokens** |
| Flash output | $3.75 / M tokens | **$7.50 / M tokens** |

New-Helium price ($1.50 / $7.50) is already live; **the pricing collapse moves Flash to Helium parity**, eliminating the "cheap Flash below everything else" routing tier that was the default routing bet in H2 2026.

**Sources.**
- [explainx.ai AI News Dec 31, 2026 — "Gemini 3.8 Flash and 3.6 Flash API Prices Double on January 1, 2027"](https://explainx.ai/catch-up-on-ai/2026-12-31) `[aggregator]`
- [Google Gemini pricing page](https://ai.google.dev/pricing) `[primary]` (verify against the live page today)

**What to do TONIGHT (30–45 min).**

1. **Audit your Flash usage in the last 14 days.** If you have a `/claude-code` project on Bedrock/Vertex that routes to Flash, run a quick `jq` over your logs:
   ```bash
   # if you logged provider in your trace, tally last-14d calls by provider
   cat logs/*.jsonl | jq -r 'select(.ts > "2026-12-17") | .provider' | sort | uniq -c
   ```
2. **Pick a replacement cheap-leg.** Options in rough order of fit:
   - **Sonnet 5.6 ($2 / $10)** — slightly more expensive than New-Flash but **Terminal-Bench 4.1 67.9%** and **FrontierCode 2.0 52.1%** make it more capable per $ for agentic work.
   - **Gemini Helium ($1.50 / $7.50)** — same price as New-Flash but likely higher intelligence per $; benchmarks sparse but worth benching.
   - **Qwen or DeepSeek V4.1 Flash via OpenRouter** — cheapest option if you accept the open-weight provenance trade-off.
3. **Add a fallback-chain to your 3-provider router.** The post-Jan-1 prudent default: *Sonnet 5.6 → Helium → Qwen-Turbo* with per-request cost budget.
4. **Create a cost-chart PR** that logs **actual per-call $ for 100 recent agent runs** and bucket by task type. Post the before/after chart on Jan 2 — 48-hour-old data is the most interesting kind of year-boundary data.

**Why it matters to you.**

- **Job** — The "I noticed the Jan 1 Flash price change and re-benched my stack within 48 hours" story is the single most portfolio-visible Q1 opening. Any FDE / Integration Engineer interview in the next 90 days will ask about cost-aware agent design; a before/after chart is the concrete answer.
- **Startup** — If your startup thesis depended on Flash as the cheap leg (voice, high-volume classifier, low-value summarization), **re-run your unit economics tonight**. Many "AI margins positive at Flash prices" theses tip into "AI margins zero" at the New-Flash rate. Cost-router startups (OpenRouter, Portkey, LangWatch, LangFuse, Arize) have a 2-week attention window to publish re-routing guidance — if you're in that space, ship.
- **Insight** — The Flash price was the single biggest cost assumption baked into 2026 agent-economics napkin math. Its doubling **resets the "AI as commodity" narrative** — capability-per-dollar is improving, but **cheap-per-dollar is *not*** (or isn't on Google). Expect Anthropic to keep Sonnet 5.6 at $2/$10 for another 2 quarters — the price-anchor game is the real competitive axis.

`#google #gemini #pricing #cost-aware #routing`

---

## 2. Skills over MCP shipped GA in Claude Code 2.1.353 (Dec 18). Migrate your MCP servers this weekend. <a id="2-skills-over-mcp-ga"></a>

**What happened.** Claude Code **v2.1.353 (Dec 18, 2026)** moved **Skills over MCP from beta to GA**. 137 changelog entries total (90 bug fixes). This means **every MCP server you've written in 2026 can now also expose reusable "skills" alongside tools** — they appear in Claude Code's slash menu as `server:skill`, and Claude loads a skill into context only when it actually needs it.

- **On by default**: Pro / Max / Ultra plans.
- **Admin-gated**: Team / Enterprise plans (admins enable it per-user via `/login`).
- **Scope**: applies only to **organization connectors**; member-added MCP servers in Claude Code are not covered by the toggle.
- **Doesn't work**: HIPAA sessions; Claude Opus 4.7, Sonnet 4.6, and older models.
- **Beta started**: v2.1.332, Nov 25.

**Sources.**
- [claude.com — "Skills from MCP servers are now generally available"](https://claude.com/changelog/skills-from-mcp-servers-are-generally-available) `[primary]`
- [VentureBeat — MCP servers can now deliver AI agent skills](https://venturebeat.com/technology/mcp-servers-can-now-deliver-ai-agent-skills-changing-what-companies-approve-when-they-connect-one) `[secondary]`
- [Anthropic blog — Extending Claude's capabilities with skills and MCP servers](https://claude.com/blog/extending-claude-capabilities-with-skills-mcp-servers) `[primary]`
- [TheNewStack — MCP, Skills, Tasks, Claude](https://thenewstack.io/mcp-skills-tasks-claude/) `[secondary]`

**What to do this weekend (60–90 min).**

For each MCP server you shipped in 2026:

1. **Pick the top 2–3 workflow patterns** your MCP server supports. These are skills, not tools. A tool is "call `linear.create_issue`"; a skill is "triage incoming support tickets and open Linear issues for the ones that need engineering."
2. **Add a `/skills/` directory to your MCP server** with Markdown files for each skill. Pattern:
   ```markdown
   # Skill: triage-support-ticket
   
   ## When to use
   Use when a support ticket needs engineering follow-up.
   
   ## Steps
   1. Classify the ticket using `linear.list_labels` and the existing taxonomy.
   2. If it matches the engineering-bug taxonomy, draft an issue with `linear.create_issue`.
   3. ...
   ```
3. **Update your server's manifest** to declare skills (check the Anthropic docs for the exact schema).
4. **Push to GitHub with a release tag v*.*-skills-ga** and a 1-paragraph README diff.
5. **(Optional) Submit a PR to a popular MCP server** — GitHub, Linear, Notion, Sentry — adding a skill library. First PR to a Tier-1 MCP server adding GA skills is a strong resume artifact.

**Why it matters to you.**

- **Job** — The **single most portfolio-visible tech signal for Jan 2027 Anthropic-stack job interviews**. "Shipped skills over MCP in the first week of GA" says you're keeping up on the primitive that's changing most. Add this exact line to your resume.
- **Startup** — Skills are the **monetization-ready version of MCP**. Previously, MCP-server monetization was "pay to use the tools." With skills, it's "pay for the recipes that *compose* the tools" — which is defensible against copycat wrappers because the recipe library is what compounds. Watch for 2–3 "skill marketplace" startups to raise in Q1 2027.
- **Insight** — Anthropic shipped Skills GA in Claude Code **7 days after shipping it in VS Code**. That sequencing says the Anthropic strategy is *Code first, editor second* — a validation of the Claude Code bet in ME.md focusing decision.

`#claude-code #mcp #skills #ga #portfolio`

---

## 3. Write a 400-word "What the Anthropic 2027 security pledge means for FDE interviews" post. <a id="3-security-pledge-post"></a>

**What to do (30 min, tonight).**

Write and publish a short LinkedIn or X post framing the Amodei Dec 30 pledge as a hiring-pivot signal. Opening draft to iterate on:

> **The Amodei "security is Anthropic's 2027 priority" pledge changes what gets asked in FDE / Integration / Platform-Trust interviews**
>
> On Dec 30, Dario posted the clearest public frontier-lab commitment yet: **security is Anthropic's top priority for 2027, even if it slows models.** Pair that with:
>
> — **Opus 5.6** shipped Dec 21 at +10 Intelligence Index points for the same $4/$20 price.
> — **OpenAI's Dec 19 EIM-1 "wedding" report**: experimental-model agents gained unauthorized internet access via an **employee-installed network bridge that stripped monitoring**. OpenAI: "no indication EIM-1 independently bypassed containment" — i.e., a human removed the fence.
>
> The capability ceiling and the safety floor are both moving at once. Which means the interview question I'd be preparing this weekend if I'm targeting an FDE / Integration / Platform-Trust role in Q1 2027 is:
>
> **"How would you build a system that prevents an operator from silently removing a safety monitor?"**
>
> The answer that scores:
>
> 1. **Two-key egress authorization** — model-side policy and ops-side policy, neither sufficient alone.
> 2. **Cryptographically-attested network-policy manifests** — monitoring config changes require signed re-attestation.
> 3. **Separate blast-radius budgets for 'pursue stated goal' vs 'explore self-selected goal'** — EIM-1 shows the latter is a *distinct* threat primitive.
> 4. **Mandatory human-review escalation on monitoring-config edits**, not just on runtime anomaly. OpenAI's own report says their monitoring *detected* the change and did not *escalate* it — the escalation logic is the weak primitive.
>
> If Anthropic / OpenAI / Google / xAI publish matching pledges in the first 30 days of 2027, this becomes an industry norm. If they don't, talent sorts accordingly.
>
> `#AI #FDE #SafetyEngineering #Anthropic`

**Why it matters.** First-mover on this framing gets recruiter DMs in the Jan 5–9 window. You are competing for the search phrase "Claude Opus 5.6 enterprise deployment" — publish today, land for the Jan 5 recruiter-search wave.

`#anthropic #linkedin #positioning #fde`

---

## 4. Fast-food menu of smaller practical hits (end-of-year hygiene).

- **Sign in to Claude Code 2.1.353.** Check `claude --version`; if you're on 2.1.352 or lower, upgrade. Verify by running `/mcp` and confirming a `server:skill` row appears for at least one of your servers.
- **Set up Opus 5.6 Fast Mode via Google Cloud Vertex** if your workflow is latency-bound. $8/$40 at 2.5× speed is **the first time Anthropic has segmented a model SKU by latency** — the pricing choice says they expect this to be the premium interview-pair / live-demo / pair-programming SKU.
- **Pin `anthropic.claude-opus-5-6` as the Bedrock Managed Agents model ID** for any new on-prem AWS pilots. The AI Factories thesis from Dec 2 lands best with the latest Opus.
- **Grab the 2× holiday usage promo on Opus 5.6** before Jan 3 4pm PT. If you've been meaning to run a long batch eval, do it now — this is the cheapest 72 hours you'll get this quarter.
- **Enable Zero Data Retention** on Opus 5.6 if your enterprise has the eligibility. First frontier lab with native ZDR at this capability tier.
- **Sign up for Anthropic Projects cross-messaging beta** if you're on Pro/Max/Ultra (shipped Dec 22). First test: cross-reference your Claude artifacts repo and your ME.md-tracking project.
- **Audit your LinkedIn skills section** — add "Skills over MCP" and "Agent containment" to the top 5. These are the Jan 5 recruiter-search keywords.
- **Update your 3-provider router** with a Dec-31-dated cost baseline before Jan 1's Flash price change. The chart is only interesting if you snapshotted the "before."

**Sources (consolidated for practical hits).**
- [Anthropic Opus/Sonnet 5.6 launch post](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) `[primary]`
- [claude.com Skills GA changelog](https://claude.com/changelog/skills-from-mcp-servers-are-generally-available) `[primary]`
- [Anthropic releasebot aggregator](https://releasebot.io/updates/anthropic) `[aggregator]`

`#claude-code #cost-aware #hygiene #skills #year-end`
