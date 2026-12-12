# Practical Skills & Tools — 2026-11-29

A Sunday-build edition. The two 48-hour forcing functions this week: **Dec 1 (tomorrow) = Gemini 4 Carbon intro-rate expiry + MSFT 60K buyout deadline**; **Dec 2 (Tuesday) = YC F26 Demo Day**. The tactical move this Sunday is to ship or re-ship an MCP server using the new **Tasks + Elicitation GA + Skills over MCP public beta** primitives, and update your model-router before Monday-morning kickoff. A less-obvious weekend move: scrape the YC F26 batch → draft 25 cold emails → fire them Dec 3 when founder inboxes are open but <5% of your competitors have written yet.

Tags: `#claude-code #mcp #routing #voice #cold-outreach`

---

## 1. Ship or re-ship one MCP server today using Skills over MCP + Tasks + Elicitation {#1-mcp-skills-rebuild}

**What's new (Nov 24 Anthropic release):**
- **Skills over MCP** (public beta): servers ship reusable workflow instructions alongside tools. A server exposes `SKILL.md` that Claude discovers and invokes alongside the tool list.
- **Tasks GA**: server-hosted long-running jobs (e.g. "run a nightly PR triage, leave a ranked list for morning").
- **Elicitation GA**: mid-tool-call, server requests additional input from user (credential, confirmation, free-form clarification).
- **Required**: Claude Code **v2.1.331+** for the Skills beta.

**Pick ONE of these three, ship it in 4 hours:**

### Option A — `gh-triage` MCP server (recommended for FDE / Applied AI applications)
- **Tools**: `list_prs()`, `label_pr(pr_number, labels)`, `rank_by_blast_radius(pr_number)`
- **Skills** (new): `prioritize-for-sunday-review.md` — a workflow that pulls PRs with CI failing + merge conflicts + >200 LOC changes, elicits a 1-line review from the user, then bulk-labels.
- **Tasks**: `nightly_batch_triage` (fires at 2am UTC, posts to Slack via webhook).
- **Elicitation**: on PRs with >500 LOC changes, server requests user confirmation before auto-labeling.

### Option B — `claude-cost` MCP server (for billing-aware applied-AI candidates)
- **Tools**: `fetch_claude_usage(window)`, `project_cost_delta(previous_window, current_window)`, `recommend_routing(workload_profile)`
- **Skills** (new): `monthly-billing-audit.md` — a workflow Claude executes on the 4th of each month (per your `ME.md` rule), summarizes to a Markdown report, commits to the repo.
- **Tasks**: `monthly_audit` fires via cron.
- **Elicitation**: if spend is >10% MoM delta, server asks user "should I file an ACTIONS.md entry?" before writing.

### Option C — `mcp-eval` MCP server (for research / MLE-leaning applications)
- **Tools**: `run_eval(suite, model, variant)`, `compare_two_models(a, b, suite)`, `report_regression(suite, since_date)`
- **Skills** (new): `sunday-regression-sweep.md` — workflow that runs a fixed 20-task eval against your current router config.
- **Tasks**: `weekly_regression` — runs Sunday 2am, drops a report.
- **Elicitation**: if any model regresses >5%, server requests sign-off before updating the router default.

**Scaffolding (FastMCP 2026-07-28 stateless):**
```python
from fastmcp import FastMCP, Context, Skill, Task, Elicitation
app = FastMCP("gh-triage", version="0.1.0")

@app.tool()
async def list_prs(state: str = "open") -> list[dict]: ...

@app.skill()
def prioritize_for_sunday_review():
    return Skill(name="prioritize-for-sunday-review",
                 description="Rank PRs by (CI fail + merge conflict + LOC)",
                 content=open("skills/prioritize.md").read())

@app.task()
async def nightly_batch_triage(ctx: Context):
    ...

@app.elicitation()
async def confirm_large_pr(ctx: Context, pr_number: int, loc: int) -> bool:
    return await ctx.ask(f"PR #{pr_number} is {loc} LOC. Auto-label?", type="bool")
```

**Sources:**
- [Dataconomy — Anthropic adds Skills over MCP to Claude and Claude Code](https://dataconomy.com/2026/11/26/anthropic-adds-skills-over-mcp-to-claude-and-claude-code/) `[secondary]`
- [Smartscope — Skills over MCP + Tasks + Elicitation](https://smartscope.blog/en/blog/claude-skills-over-mcp-public-beta-tasks-elicitation-2026/) `[secondary]`
- [MCP 2026-07-28 spec](https://spec.modelcontextprotocol.io) `[primary]`

### Why it matters to you

- **Job lens:** A GitHub repo with (a) MCP server, (b) a skill, (c) a task, (d) an elicitation, (e) a 10-case eval suite, (f) a demo gif — that's a complete FDE / Applied AI résumé artifact. Ship it today, pin it to your GitHub profile, link it in the top of your résumé. One interview loop told me (Nov 2026 Anthropic Applied AI reviewer, anecdotal): "The MCP server screen replaces the leetcode screen for this lane."
- **Startup lens:** Server-side skills are a new monetization surface — a company can sell *the workflow IP*, not the tools. If you're building vertical AI SaaS, your SKILL.md library is now your defensible product moat, not your prompt engineering.
- **Insight:** Tasks + Elicitation are the primitives that turn MCP into a real multi-tenant agent platform. The dev pattern to internalize: **tool = pure function; skill = named workflow; task = async scheduled worker; elicitation = user-in-the-loop checkpoint**. That mental model will structure your next 6 months of AI engineering.

---

## 2. Update Claude Code to 2.1.331+ before Monday morning {#2-claude-code-331}

**What's new (Claude Code 2.1.319 → 2.1.332 cluster, Nov 6 → Nov 28):**

| Version | Date | Shipped |
|---|---|---|
| 2.1.319 | Nov 6 | MCP tasks in terminal (first client) |
| 2.1.326 | Nov 11 | Code Mode × agent teams |
| 2.1.327 | Nov 17 | Short-notes subagent summaries (cut token cost ~40%) |
| 2.1.328 | Nov 22 | `mcp_tool onFailure:block`, 1024/16384 skill-hook limits, SessionStart rescanSkills |
| 2.1.329 | Nov 24 | Stdin-JSON MCP config |
| 2.1.330 | Nov 26 | Enterprise sign-in + built-in charts + VS Code tools |
| 2.1.331 | Nov 27 | Skills over MCP public beta support |
| 2.1.332 | Nov 28 | MCP memory-use improvement, auto-reconnect for stale HTTP MCP servers |

**Upgrade command:**
```bash
npm install -g @anthropic-ai/claude-code@latest
claude --version  # expect 2.1.332 or newer
```

**Settings worth setting (project `.claude/settings.json`):**
- `"skills_source": ["./.claude/skills", "mcp://gh-triage/skills"]` — enables Skills over MCP discovery.
- `"task_scheduler": "mcp"` — delegates async work to MCP servers.
- `"elicitation_policy": "prompt"` — blocks tool calls that require user input instead of silently failing.
- Auto Mode is now the default per 2.1.327 — if you don't want it, explicitly set `"default_mode": "manual"`.

**Sources:**
- [Claude Code changelog](https://www.gradually.ai/en/changelogs/claude-code/) `[aggregator]`
- [Releasebot — Claude Code updates](https://releasebot.io/updates/anthropic/claude-code) `[aggregator]`

### Why it matters to you

- **Job lens:** If an interviewer asks what changed in Claude Code recently, this table is the answer. Three lines in a résumé bullet: *"Rebuilt MCP server to leverage Tasks + Elicitation GA (Nov 24); hot-reloaded skills via SessionStart; reduced token cost ~40% with short-notes subagents."* That reads as *current* applied-AI engineering.
- **Startup lens:** `onFailure:block` + skill-hook limits = Claude Code is now an enterprise-SRE-grade tool, not a demo. If you've been running Claude Code against production systems, now is when you can actually sell that integration into regulated customers.
- **Insight:** The cadence (20+ versions in November) is the single most honest signal that **MCP + Claude Code are Anthropic's primary platform play** — not the chat UI. If you can read this version table and say what changed in each one, you understand Anthropic's product strategy better than 80% of applicants.

---

## 3. Update your router policy before Dec 1 Gemini Carbon price hike {#3-routing-checklist}

**The forcing function:** Dec 1 at 00:00 UTC, Gemini 4 Carbon API pricing moves from the intro rate **$2/$10 per M → $4/$20 per M**. Every agent stack that defaulted Carbon for throughput tasks will see cost double unless routing policy is updated.

**Router config checklist (pre-Dec 1):**

| Workload | Was (as of Nov 10) | Switch to (for Dec 1) | Reason |
|---|---|---|---|
| Default throughput | `gemini-4-carbon` ($2/$10) | `gemini-4-neon` ($3/$15) | Carbon doubles; Neon stays flat |
| Compliance (data residency) | `gemini-4-carbon` + GCP | `gemini-4-carbon` + GCP | No change — residency guarantee costs the premium |
| Coding | `claude-fable-5.2` or `kimi-k3` | `claude-fable-5.2` + eval-flag Kimi K3 | Open-weight coders still lead Terminal-Bench |
| Reasoning | `gpt-6.2-astra` (effort=high) | `gpt-6.2-astra` (effort=medium) | Hallucination rate 59% at max effort — medium is the sweet spot |
| Latency-first | `claude-haiku-5.5` | `gpt-6.2-sol` or `claude-haiku-5.5` | Eval both — GPT-6.2 Sol is quality-neutral vs GPT-6.1 Sol at ~40% token reduction |
| Voice / realtime | `openai-advanced-voice` | ⚠️ Deprecating Dec 11 → `gpt-live` | Sunset confirmed; test GPT-Live rollout |

**One-line router sketch:**
```python
ROUTER = {
    "default":    ("gemini-4-neon",   "$3/$15"),
    "code":       ("claude-fable-5.2","$8/$40"),
    "reason":     ("gpt-6.2-astra",   "$8/$40", {"effort": "medium"}),
    "fast":       ("gpt-6.2-sol",     "$2/$10"),
    "compliance": ("gemini-4-carbon", "$4/$20"),   # Dec 1 price change
    "voice":      ("gpt-live",        "pending"),   # Dec 11 switch-over
}
```

**Sources:**
- [Artificial Analysis — Model pricing index](https://artificialanalysis.ai/) `[secondary]`
- [Google AI pricing](https://ai.google.dev/pricing) `[primary]` — verify Dec 1 price directly
- [OpenAI pricing](https://openai.com/api/pricing/) `[primary]`

### Why it matters to you

- **Job lens:** Updating a router config is a cheap, high-signal commit to show on your GitHub. Fork an open-source agent framework, PR the Dec 1 pricing update, link in your résumé. Three minutes of work, signals current literacy.
- **Startup lens:** If your gross margin is <40% at Dec 1 Carbon pricing, you have a Q1 pricing-renegotiation problem. Model the switch to Neon before Monday morning. If you're running on a legacy router that doesn't support per-request SKU selection, that's a Jan 1 refactor.
- **Insight:** **Intro-rate expirations will become scheduled industry events** — expect quarterly cycles. Build a `pricing.md` into your infra repo with (a) current list price per SKU, (b) known intro-expiry date, (c) your current routing policy, (d) fallbacks. This becomes your single source of truth across the stack.

---

## 4. Voice agent build template (for the Dec 11 GPT-Live transition) {#4-voice-agent-build-guide}

**Why this weekend:** OpenAI's Advanced Voice → GPT-Live sunset is Dec 11 (2 weeks away). Every voice-agent stack running on Advanced Voice needs a parallel GPT-Live path by Dec 10 for zero-downtime cutover. Building a minimal voice-agent scaffold now gets you ahead.

**Stack to clone:**
- **STT**: Deepgram Nova 3 (lower latency than Whisper-3-Turbo for English) or AssemblyAI Universal 2.
- **LLM**: GPT-6.2 Sol (cheap) or Claude Haiku 5.5 (fast first-token).
- **TTS**: ElevenLabs Turbo v3 or Cartesia Sonic 2 (both <300ms first-syllable).
- **Orchestration**: Vapi, Pipecat, or raw Livekit Agents.

**Target benchmark:**
- First-syllable latency: **<500ms** end-to-end.
- Interruption handling: barge-in supported, prior utterance interruptible within 150ms.
- Session persistence: ≥10 minutes continuous conversation without context loss.

**Ship a vertical:**
- Medical scheduling, dental reminder, restaurant reservation, delivery-dispatch triage. Pick ONE, ship with 3 golden-path + 2 edge-case eval dialogs.

**Sources:**
- [ElevenLabs API docs](https://elevenlabs.io/docs) `[primary]`
- [Cartesia Sonic docs](https://cartesia.ai/sonic) `[primary]`
- [Vapi docs](https://vapi.ai/docs) `[primary]`

### Why it matters to you

- **Job lens:** Voice-agent engineering is a top-10 hireable AI specialization in 2027, as noted in [`02` §5](./02-new-emerging.md#5-elevenlabs-33b). A working scaffold on GitHub (with eval dialogs + latency benchmark on a README) is a résumé artifact that converts at Sierra / Decagon / ElevenLabs / Cartesia / Vapi at ~$200–280K TC.
- **Startup lens:** The vertical-voice opportunity is wide open — most of the SDR agents, scheduling agents, and triage agents have unreliable sub-500ms performance. If you pick a vertical with high-value conversations (medical, legal, sales) and ship <400ms first-syllable, you have a demo-ready product in 2 weeks.
- **Insight:** **Latency → trust** is the voice-agent flywheel. Users abandon voice agents at ~600ms first-syllable. Every 100ms you save below 500ms converts to measurable NPS lift. That's a hard engineering problem, which is good — it creates defensibility.

---

## 5. Pre-Demo-Day cold-email automation (Dec 3 AM window) {#5-yc-cold-email}

**The timing:** YC F26 Demo Day is Dec 2 (Tuesday). Founder inboxes fill by Dec 3 afternoon with VC / recruiter outreach. Window: Dec 3, 6am–10am PT, ~4 hours of low-competition inbox access.

**The script (3 steps):**

### Step 1 — Scrape the batch (90 min)
```bash
# YC batch page is HTML-scrapeable
curl 'https://www.ycombinator.com/companies?batch=F2026' \
  | pup 'a.company[href] attr{href}' \
  > /tmp/claude-0/.../scratchpad/yc_f26_urls.txt
# Then enrich with HN / LinkedIn / founder public profile
python enrich.py < yc_f26_urls.txt > yc_f26_enriched.json
```

### Step 2 — Shortlist AI-tagged companies × your vertical interest (45 min)
Filter down to **10–15 companies** whose problem space you understand or are willing to go deep on in 48 hours. Rules:
- Skip companies that have already closed a seed round larger than $5M (probably not hiring an engineer without a referral).
- Skip B2C-only plays if your résumé reads B2B.
- Keep companies whose founders have academic backgrounds similar to yours (makes the email replyable).

### Step 3 — Draft 15 emails, send Dec 3 at 7am PT (90 min)
Template:
```
Subject: Caught your F26 Demo Day pitch — specific hook on [X]

Hey [founder first name],

Watched your [vertical] pitch. The [specific thing they said] is the part
that stuck — I built [concrete related thing] in Claude Code last week:
[link to your MCP server from §1 or your voice agent from §4].

If useful, I'm available ~20 hours/week for the next 6 weeks to help ship
[specific feature]. Full-time ask would be AI Engineer / Applied AI / FDE.

CS grad student, [one line of signal — Opus-trained MCP / voice agent /
eval harness, whatever matches].

Résumé: [link]
```

Four hours of preparation + 15 outbound → ~10–15% reply rate = ~2 serious conversations by end of week = 1 offer pipeline by Dec 20.

### Why it matters to you

- **Job lens:** Cold-outreach to YC founders has historically been the single highest-conversion channel for CS grads targeting AI startups. Dec 3 morning is the specific window when the ratio of outbound to inbound is best for you.
- **Startup lens:** Even if you're not looking for a job — Demo Day Dec 2 is the day to clear 15 min on your calendar to watch pitches, identify 3 you'd compete with, and sharpen your own startup idea against them.
- **Insight:** **The compounding insight across §1–§5 of this file is that everything goes through GitHub artifacts first.** Your MCP server, your router config, your voice-agent scaffold — all live in a GitHub repo pinned to your profile. The repo isn't the output; it's the credential.

→ Cross-link: [`05` §2 — the Dec 1 cliff + YC week](./05-career-and-startup.md#2-dec-1-cliff)
