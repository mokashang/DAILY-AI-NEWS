# 03 — Practical Skills, Tips & Tools (2026-12-01)

Ship-this-week tactical layer. The theme this edition: **the Claude developer-platform surface got big enough that a single weekend MCP-server-with-skill is now a stronger portfolio artifact than a 10-week agent tutorial**.

---

## 1. Skills over MCP — the public-beta primitive you should publish on this weekend {#1-skills-over-mcp}

**What it is.** As of **Nov 24**, Anthropic lets **any MCP server** declare a **`skill`** resource. When Claude Desktop or Claude Code connects to the server, it discovers the skill and surfaces it in the `/` menu with a `server:skill` namespace (e.g. `/github:pr-review`, `/linear:triage`). This is the first time third parties can publish a skill for Claude to load. Tasks + Elicitation went **GA** on Pro/Max/Ultra the same day.

**Anchors.** [CryptoBriefing — public-beta announcement](https://cryptobriefing.com/anthropic-skills-over-mcp-claude-beta/) `[secondary]` · [Dataconomy — Anthropic adds Skills over MCP](https://dataconomy.com/2026/11/26/anthropic-adds-skills-over-mcp-to-claude-and-claude-code/) `[secondary]` · [SmartScope — MCP update Nov 2026](https://smartscope.blog/en/blog/claude-skills-over-mcp-public-beta-tasks-elicitation-2026/) `[aggregator]` · [Matthew S. Wong — "Skills over MCP, Tasks and Elicitation: MCP Update, Nov 2026"](https://www.matthewswong.com/en/blog/skills-over-mcp-tasks-elicitation-file-uploads/) `[analysis]` · [FourWeekMBA — "Claude Code Gets MCP Server Skills, 7 Days After VS Code"](https://fourweekmba.com/ai-claude-code-gets-mcp-server-skills-7-days-after-vs-code/) `[analysis]` · [Releasebot — Anthropic November release notes](https://releasebot.io/updates/anthropic) `[aggregator]`

**Claude Code 2.1.332 (Nov 25)** is the first Claude Code release that integrates the public beta. Earlier release 2.1.317 (Nov 3) added MCP + security primitives per [Jigar Joshi's changelog digest](https://jigarjoshi.in/blog/november-03-claude-code-2-1-317-mcp-security-2026/) `[analysis]`. Minimum version to use the new skill-over-MCP flow is **2.1.331+** per some outlets; the exact feature-shipping version is 2.1.332 per the Nov-25 changelog.

### Weekend checklist — "Ship an MCP-published skill by Sunday Dec 7"

1. **Update Claude Code to 2.1.332+.** `npm i -g @anthropic-ai/claude-code@latest` then `claude --version`. (Your existing settings carry over; the Nov 25 release includes a fix for lost settings when multiple processes save concurrently — good hygiene is still to `cp ~/.claude/settings.json ~/.claude/settings.json.bak` before upgrading.)
2. **Pick a 1-tool, 1-skill wedge.** Candidates in rising order of originality: (a) `linear:triage` — fetch untriaged issues, suggest P1/P2/P3 labels based on content; (b) `gh:stale-pr` — list PRs ≥14 days old on your repos with a 2-line summary; (c) `brag:weekly-wrap` — pull your own commits + GitHub comments for the week, write a 150-word wrap for your Slack #standup or your resume brag doc. Pick the one you'd actually use, not the one that sounds best.
3. **Scaffold the MCP server.** `uv init my-mcp-skill && cd my-mcp-skill && uv add mcp fastmcp`. Use **FastMCP** for the server (the stateless 2026-07-28 MCP spec from [`2026-11-14 §13c`](../2026-11-14/03-practical-skills-and-tools.md) applies). Minimum server: one tool (data access) + one skill resource (the `SKILL.md`-shaped prompt that tells Claude when and how to call the tool).
4. **Write the skill prompt.** Format: a 30–80 line `SKILL.md`-style block with (a) a one-line description that triggers reliably, (b) an "inputs" section listing the context you expect, (c) a "steps" section describing the agent loop, (d) an "outputs" section describing the artifact. **The description-matching is the hireable craft** — test with 10 user utterances that *should* trigger and 10 that *shouldn't*.
5. **Caveat: gate tool permissions and hooks at the server, NOT in the skill.** Claude Code **ignores** tool-permission and hook settings declared by an MCP-served skill (per the 2.1.332 changelog). If your skill needs write access to GitHub or Linear, the OAuth scopes and rate-limits must be enforced in the MCP server implementation.
6. **Add an install one-liner to the README.** Example:
   ```
   claude mcp add my-skill -- uvx my-mcp-skill
   ```
   Then `/` in Claude Code should show `my-skill:<skill-name>` as an option.
7. **Record a 60-second demo gif.** Use `peek` or `vhs` — this is the artifact every recruiter will ask to see. The gif, not the repo stars, is what gets interviews.
8. **Publish Sunday night.** Repo + README + gif. Tweet it with `#mcp #claudecode`. Minimum viable; iterate after you have an audience.

**Target total time: 6 hours.** Target audience: anyone evaluating you for an FDE or AI-integration role in Q1 2027.

### Why this is the single highest-leverage artifact right now

- It's **7 days old**, so you're not competing against 1,000 existing repos.
- It ships on the **Anthropic developer platform's newest primitive**, which every FDE screener will know to ask about.
- It demonstrates **three distinct skills in one artifact** — MCP protocol, skill-prompt authoring, Claude Code dev-loop. One repo = three bullet points.
- The **gif is self-explaining**, so the artifact survives drive-by resume reviews.

---

## 2. Bedrock Gateway — your one-afternoon AI-spend-governance ship {#2-bedrock-gateway}

**What it is.** AWS re:Invent Day 1 (today) announced **Amazon Bedrock Gateway** — a request-layer policy engine that enforces a **$ budget per user / group / IAM role** *before the request reaches a model*, plus smart routing across Bedrock model SKUs. [Seoul Economic Daily — AWS re:Invent 2026 AI announcements](https://en.sedaily.com/business/2026/12/01/aws-unveils-ai-strategy-from-chips-to-agents-at-reinvent) `[secondary]` · [FourWeekMBA — AWS re:Invent keynote live blog](https://fourweekmba.com/ai-aws-reinvent-keynote-live-garman-altman-every-launch/) `[secondary]`

**Why this is the practical tip of the week.** Before Bedrock Gateway, if you wanted to put a cap on how much your team can spend on Claude via Bedrock, you had to either (a) rely on CloudWatch alarms, which fire *after* the bill lands, (b) write a lambda middleware that intercepted every request, or (c) use a third-party FinOps tool (Vantage, Finout). All three are retroactive or expensive. **Bedrock Gateway is pre-request enforcement at the IAM-role layer** — the gold standard for cost governance.

### The 30-line IAM-role→$ budget policy you can draft today

Rough shape of the policy you'll attach to your IAM role (actual syntax will match AWS's final docs when they publish Dec 4):

- Role: `claude-dev-eng`
- Monthly budget: **$500**
- Daily budget: **$30**
- Per-request max cost: **$0.50**
- Rate limit: **100 requests/minute**
- On-exceeded: **hard-deny** (not degrade-to-smaller-model)

Then add a second role `claude-dev-eng-exceeded` with the same perms but a route to a cheaper model (Haiku 5.5 instead of Fable 5.2). Lambda-switch roles when the daily hard-deny fires. **Net effect: your team never ships surprises on the AWS bill.**

**Insight.** This is the **first primitive that makes "AI spend governance" an IAM-identity problem** rather than a middleware problem. Azure and GCP equivalents are not yet announced — expect them by Q1 2027. **If you're a solo dev on Claude, you get the same benefit by using the identity-based rate limiting that Anthropic's own Developer Platform exposed on June 15 (`[2026-05-16 §1]`).**

---

## 3. "Tests-as-spec" with `/plan` + SubagentStop hooks — now the project-template default {#3-tests-as-spec}

**What's changed.** The "tests-as-spec" pattern (human writes the failing test, agent iterates until green, CI gates on red) was the vibe-coding highlight of [`2026-11-14 §13e`](../2026-11-14/03-practical-skills-and-tools.md). Since then, **Claude Code `/plan`** (planning primitive) and **SubagentStop hooks** (stop-when-condition hook that fires on subagent termination) have shipped in stable. The combined pattern is now the recommended project-template default for any new `.claude/` directory.

### The template

Repo structure:
```
.claude/
  skills/
    tests-as-spec/
      SKILL.md       # 60-line prompt
  hooks/
    subagent-stop.sh # fires when subagent finishes; grep-asserts test still red
```

**Loop:**

1. Human writes a **failing test** in the standard test dir (`tests/test_feature.py` or `tests/feature.test.ts`).
2. Human runs `/plan "Make tests/test_feature.py pass"`.
3. Claude writes a plan with explicit stop conditions (max 10 subagent iterations, max X lines of diff).
4. Claude dispatches a coding subagent. The subagent iterates on the implementation. On each cycle, it runs the test.
5. The **SubagentStop hook** fires when the subagent terminates and asserts: "did the test go from red to green? did the diff stay under the bound?" If no, the hook signals "retry" or "escalate to human".
6. On green, the commit lands with a `tests-as-spec` trailer in the message, so git-log is self-documenting.

### Why this matters

- **Human bandwidth is the scarce resource.** Writing the failing test takes 10–30 minutes of real thought (what should the system do?). The iteration loop is 0–2 hours of agent wall-clock, mostly background. That's a 3–10× productivity multiplier on well-scoped tasks.
- **CI gates on red-to-green state transitions, not on commit counts.** This is more robust than "did the agent commit N times" because it's semantic.
- **The SubagentStop hook is auditable** — one bash script checked into the repo, readable by any teammate.

**Caveat.** Tests-as-spec **fails silently on under-specified tests**. If your failing test allows a trivial implementation (e.g., hardcoded return value), the agent will find and ship it. **Pair tests-as-spec with property-based testing (Hypothesis in Python, fast-check in TS)** to keep the agent honest on the input space.

---

## 4. `llm` 0.37 + Simon Willison's pipe-native workflow (continuing thread) {#4-llm-037}

**Why this is still in the rotation.** The November 14 edition flagged `llm` 0.37 as the pipe-native workflow (`git log | llm -s "summarize this PR"`); it continues to be the cleanest default for small CLI-driven agent loops. **Three new recipes worth adopting this fortnight:**

### Recipe A — brag-doc weekly aggregator (10 lines of shell)

```bash
git log --since="1 week ago" --author="$(git config user.email)" --format="%H %s" \
  | while read sha msg; do
      echo "## $sha"
      echo "### Commit"
      echo "$msg"
      echo "### Diff summary"
      git show --stat "$sha" | head -20
    done \
  | llm -s "Write a 150-word engineering brag doc entry for this week's commits. Emphasize impact, not activity. Use bullet points." \
  > "brag/$(date +%Y-%m-%d).md"
```

Run every Friday afternoon; feed to your resume refresh at month-end.

### Recipe B — PR review pre-triage

```bash
gh pr view "$PR_URL" --json title,body,files \
  | llm -s "Review this PR's description against the diff. Flag any (a) missing tests, (b) mismatched title vs change, (c) likely merge conflicts with main. 100 words." 
```

Bind to a Claude Code SubagentStop hook if you want it to fire automatically on `gh pr create`.

### Recipe C — arXiv paper triage

```bash
curl -s "https://arxiv.org/list/cs.CL/new" \
  | llm -s "Which papers from this listing are specifically about (a) MCP, (b) RL for agents, or (c) code generation benchmarks? Return title, arXiv ID, and one-sentence why for each match. Skip others."
```

Paste once a week over coffee.

---

## 5. OpenAI Dots + ChatGPT Space — the persistent-agent pattern worth stealing {#5-openai-dots-space}

**What they are.** Shipped at OpenAI DevDay 2026 (Sept 29): **Dots** (persistent agents that live across sessions and can run long-horizon tasks in the background) and **ChatGPT Space** (shared workspace with common context for a team-plus-agent setup). [OpenAI — DevDay 2026 Recap](https://openai.com/index/devday-2026-recap/) `[primary]` · [NoCode MBA — DevDay 2026 recap](https://www.nocode.mba/articles/openai-devday-2026-recap) `[aggregator]` · [InfoQ — DevDay 2026 for Developers](https://www.infoq.com/news/2026/10/openai-devday-2026/) `[secondary]`

**Why they belong in this list despite being 2-months old.** Dots + Space are the **pattern templates** for the next generation of agent UX: **persistent memory + shared workspace + background execution + session-spanning context**. If you're designing an agent product in Q1 2027, your UX will look like Dots or Space whether you build on OpenAI or Anthropic.

### The three primitives to implement (any model)

1. **Persistent task state** — agents that remember a task across chat sessions. Minimum: a `task_id` that survives context resets; a resume protocol that reconstructs context from durable storage (not the chat transcript).
2. **Shared workspace context** — multiple users (or multiple agents) read/write a common context blob. Minimum: a Redis-backed or S3-backed context store with append-only semantics so you can diff who-added-what.
3. **Background execution + notification** — the agent can run while the user is away and surface results asynchronously. Minimum: a webhook or push-notification path that wakes the user at a meaningful event.

Build this trio in a weekend on top of your MCP server from §1 and you have a demo that wins any Series-A AI startup's technical screen.

---

## 6. AI Factories (AWS) — the "frontier model on-prem" SKU that creates a new job lane {#6-ai-factories}

**What's new.** AWS re:Invent Day 1 (today): **AI Factories** ships Claude on customer-owned hardware (Trainium and/or NVIDIA GPUs) inside the customer's own data center, with the full Bedrock control plane. [Piq Markets — AWS × Claude on-premises](https://piqmarkets.com/story/aws-to-offer-anthropic-s-claude-on-premises-via-ai-factories) `[aggregator]` · [News Minimalist — AWS brings Claude to enterprise data centers](https://www.newsminimalist.com/articles/aws-brings-anthropic-claude-to-enterprise-data-centers-16f620a9) `[aggregator]`

**Why this is practical (not just a market move).** **Air-gap-deployable Claude unlocks a buyer class that was previously forced to use lobotomized models** — defense primes, regulated finance, healthcare systems, critical-infrastructure operators. **The implementation work — the FDE lane for this SKU — is a new job family:**

- Deploy Trainium + NVIDIA hardware in a classified or near-classified DC.
- Set up Bedrock control plane on customer hardware.
- Integrate with customer's existing IAM / SSO / SIEM.
- Wire up per-role budgets via Bedrock Gateway (§2).
- Train the customer's internal AI ops team on monitoring.

**Required skills:** **AWS + Anthropic + enterprise security basics** (IAM, SOC 2, FedRAMP-adjacent). That's a 3-to-6-month skill-up path from a CS-grad baseline, and at the end of it, you are hireable at $200K+ base + bonus for the next 18 months.

**Concrete action this week.** Sign up for the free AWS Solutions Architect – Associate study path (not the full cert, just the study materials) and pair it with your existing Claude Code portfolio. **A one-page writeup — "What a Claude-on-AI-Factories deployment actually looks like"** (even hypothetical, in the absence of real customer access) is a differentiator at any AWS ProServe / Accenture / Deloitte / PwC interview.

---

## Weekend ship list — rank-ordered by portfolio ROI

1. **Ship a Skills-over-MCP artifact by Sunday Dec 7 (§1).** 6 hours. #1 priority if you only do one thing.
2. **Draft the Bedrock Gateway IAM-$ policy (§2).** 1–2 hours. #1 priority for "cost-aware agent design" portfolio, which is your active-focus goal in `ME.md`.
3. **Convert one of your existing repos to use tests-as-spec + SubagentStop (§3).** 2 hours. Commit the `.claude/` directory as the before-after proof.
4. **Build the persistent-task-state + shared-workspace trio on top of your MCP server (§5).** Weekend 2 project.
5. **One-page "Claude on AI Factories" writeup (§6).** 1 hour. Publish as a GitHub Gist + tweet. Interview-ready by next Friday.

---

## Watchlist

- 🆕 **Which 10 MCP servers publish skills by Jan 1?** GitHub, Linear, Notion, Slack, Figma, Postgres, Snowflake, Jira, Datadog, Sentry — the "big 10" enterprise-dev tools are the first dominoes.
- 🆕 **Bedrock Gateway cross-cloud copycats.** Azure + GCP equivalents expected by Q1 2027.
- 🆕 **Claude Code weekly release cadence.** 2.1.317 → 2.1.332 in 3 weeks = **new feature or fix every ~1.5 days**. Stay on `@latest` through Q1.
- ➡️ **FastMCP as MCP server default framework.** Still true; no credible challenger emerged this fortnight.
- ⬇️ **Hand-rolled JSON-RPC MCP servers.** Deprecated by FastMCP ergonomics. Don't start a new project without the framework.
