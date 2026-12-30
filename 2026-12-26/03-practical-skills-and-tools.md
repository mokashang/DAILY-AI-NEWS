# 03 — Practical Skills & Tools (2026-12-26)

Holiday weekend edition — this is the single best 72-hour window of Q4 to **ship one portfolio artifact** that will carry your Q1 2027 job pipeline. The MCP-Skills-GA release (Dec 19) gives you a specific, high-signal target.

---

## 1. Skills over MCP is GA (Claude Code 2.1.353, Dec 19) — what changed and what to use it for {#1-mcp-skills-ga}

**What shipped.** [Claude Code v2.1.353 release notes (classmethod)](https://dev.classmethod.jp/en/articles/20261219-cc-updates-v2-1-353/) `[secondary]` + [Claude Code 2.1.332 beta writeup (redreamality)](https://redreamality.com/blog/claude-code-2-1-332-mcp-skills-pre-skill-shell-hook/) `[analysis]`. **Beta on Nov 25 (2.1.332) → GA on Dec 19 (2.1.353) — 24 days end-to-end.**

**What "Skills over MCP" means in one paragraph.** An MCP server can now **ship its own skills alongside its tools**. When Claude Code connects to the server, it **auto-discovers** the skills and makes them available in the slash menu as `<server-name>:<skill-name>`. Skills from MCP servers are enabled on **Pro, Max, and Ultra plans** (not Free). Compared to local skills (shipped in `.claude/skills/`), MCP-hosted skills have the advantage of **distributable-to-anyone who adds your server with `claude mcp add`**.

**What's still off-limits for MCP skills.**
- **Not available in `claude -p` or the Agent SDK** (headless / non-interactive use cases).
- The companion **PreSkillShellCommand hook** (shipped in 2.1.332) applies to **local skills only**, not MCP-hosted skills. So you can't put a shell guardrail in front of a server-provided skill from the client side.
- In **auto mode**, MCP skills load unprompted. [Clawdocx](https://clawdocx.com/blog/claude-code-2-1-332-mcp-skills-beta) notes this as a caveat — audit what your server ships before trusting it in auto.

**The killer use case for a job-searcher.** Prior to Dec 19, if you wanted to demo "I built an MCP integration" to a recruiter, you had to send:
1. A Github repo (which they won't clone).
2. Ask them to install your server via `claude mcp add`.
3. Have them install your custom skill via `.claude/skills/<you>/SKILL.md`.
4. Hope they have Claude Code configured correctly.

Post-Dec 19, the flow becomes:
1. `claude mcp add <your-server>`.
2. **Done.** Your skills auto-appear.

**This is the exact portability leap that makes MCP-skills a resume-line, not a side project.**

**Why it matters — three lenses.**

- **Job.** **MCP-skills-GA is the strongest Q1 FDE-interview artifact you can build this weekend.** If you ship one public MCP server with (a) 2 tools, (b) 1 skill, (c) a 90-sec recording, you clear the "can-you-ship-agent-integrations" screen at every Anthropic/OpenAI/AWS-ProServe FDE req in Q1. **This is the single highest-ROI weekend project available.**
- **Startup.** **The "canonical third-party skill-server" slot is open.** As of Dec 26 **no Tier-1 MCP server (GitHub, Linear, Notion, Slack, Sentry) has shipped a skill publicly**. Build a **vertical-skill-pack-for-X** (e.g., "**MCP server that exposes Datadog traces + 5 analysis skills**") and you have a seed-stage pitch, because you'll be the first in that vertical by Jan.
- **Insight.** **"Server owns its skills"** is the inverse of the prior pattern (**"user owns their local skills"**). This is a **governance shift**: what the user can do with the model is now partly determined by what skills the server ships. Combined with Constitution v2 ([`01` §2](./01-big-lab-moves.md#2-claude-constitution-v2)), the **authority gradient** is moving from user → model → server → model-provider. Track this — it's the architecture that determines who can and can't steer agent behavior in 2027.

→ Cross-link: thread continues from [`2026-12-01` §5](../2026-12-01/01-big-lab-moves.md) (Skills over MCP beta launch Nov 24) and [`2026-12-02` §3](../2026-12-02/03-practical-skills-and-tools.md).

---

## 2. Ship-this-weekend: the MCP-server + 1 skill portfolio artifact {#2-weekend-mcp-skill}

**The spec.** By **Monday Dec 28, 9am PST** have a public GitHub repo with:
1. **`fastmcp`-scaffolded server** exposing **2 tools** (think: `get_repo_stats`, `summarize_pr`).
2. **1 Skill** — a `skills/<skill-name>/SKILL.md` front-matter file + optional `scripts/*.sh` helpers.
3. **README.md** with:
   - One-sentence pitch.
   - `claude mcp add <your-server>` line for reviewers.
   - 3-line "why this matters" linking back to [MCP-skills-GA](https://dev.classmethod.jp/en/articles/20261219-cc-updates-v2-1-353/).
4. **90-sec `asciinema` or `vhs` recording** showing Claude Code auto-discovering the server + invoking the skill. **Embed it inline in the README.**

**The vertical-skill choice (pick one that matches your target role):**

| If you're targeting | Skill to build | Why |
|---|---|---|
| **Anthropic FDE / AWS Bedrock FDE** | **Bedrock cost-decomposition skill** (reads `x-amzn-bedrock-cost` headers, aggregates to SQLite, outputs per-IAM-role dashboard) | Picks up the [Dec 2 Bedrock Gateway thread](../2026-12-02/03-practical-skills-and-tools.md) directly. |
| **OpenAI Deployment Co / FDE** | **Codex-to-Claude-Code harness switcher** (one skill that can run the same prompt in both agents and diff the outputs) | Shows harness-agnostic thinking — a specific OpenAI FDE talking point. |
| **Agent eval / Mercor / Scale** | **Trace-to-report skill** (reads Langfuse / OpenTelemetry traces, outputs a 1-page agent eval card) | Speaks the exact dialect of the eval-platform lane. |
| **Alignment Engineering (post-Constitution-v2)** | **Agent-conduct-audit skill** (parses a Claude Code transcript, flags any of the four Constitution v2 violations) | Highest-signal artifact for the newly-emerging "Alignment Engineer" product role. |
| **AI Integration Engineer (consulting / F500)** | **Compliance-trace-export skill** (converts agent transcripts to SOC2-ready evidence bundles) | The "**compliance observability**" wedge validated by Runlayer's $90M Series B ([`02` §2](./02-new-emerging.md#2-agent-funding-dec)). |

**Suggested scaffold (fastmcp, Python 3.12).** [FastMCP](https://github.com/jlowin/fastmcp) is the simplest MCP server scaffolder as of Dec 2026. Install:

```bash
pip install fastmcp
fastmcp new my-skill-pack
cd my-skill-pack
```

Add a `skills/` directory with `SKILL.md`:

```markdown
---
name: bedrock-cost-decomposition
description: Reads Bedrock cost headers from a SQLite log, groups by IAM role, outputs a markdown table.
---

# Bedrock Cost Decomposition

[your instructions for Claude]
```

Wire into `fastmcp` server config:

```python
from fastmcp import FastMCP
mcp = FastMCP("my-skill-pack", skills_dir="./skills")
# ... your tools
```

Run locally:

```bash
claude mcp add my-skill-pack --command="python my-skill-pack/server.py"
# In Claude Code, test with: /my-skill-pack:bedrock-cost-decomposition
```

**The 90-sec recording.** Use `vhs` ([charmbracelet/vhs](https://github.com/charmbracelet/vhs)) — generates a GIF from a scripted terminal session. Alternative: `asciinema rec` + upload. **Include this inline in the README via `<img>` tag.**

**Checklist (printed-and-pinned version):**

- [ ] `pip install fastmcp` works in a fresh venv
- [ ] `fastmcp new` scaffold runs locally
- [ ] 2 tools defined in `server.py` (not just 1)
- [ ] 1 skill in `skills/<name>/SKILL.md` with front-matter + instructions
- [ ] `claude mcp add` wires it in without manual edits to `.claude/`
- [ ] 90-sec `vhs` or `asciinema` recording shows: install → Claude Code auto-discovery → skill invocation → successful output
- [ ] README.md has: pitch, install line, recording, "why this matters" paragraph
- [ ] Repo is public, has a LICENSE, has `topics: mcp, claude-code, skills` set
- [ ] You've **tagged yourself** `#mcp #claude-code` on the LinkedIn/X post that links to the repo

**Why it matters — three lenses.**

- **Job.** Already covered — this is the single most Q1-targeted weekend artifact available. **Expect 1–2 recruiter DMs within 7 days of a tagged post** if your vertical is cost-decomposition, compliance, or eval.
- **Startup.** **Any one of these verticals is a valid seed-stage wedge.** Your MCP server is a prototype; the founding pitch is "**productize this into a managed SaaS for teams who can't run their own MCP infra.**" With Runlayer at $90M Series B and NEA writing $180M Series A checks into this layer ([`02` §2](./02-new-emerging.md#2-agent-funding-dec)), there is active LP demand.
- **Insight.** **Shipping a skill is becoming the new "write a blog post" of AI engineering.** 2022 was "ship a Jupyter notebook." 2024 was "ship a Gradio demo." 2026 is "ship an MCP server with skills." **If you want a credible AI-engineering voice in 2027, you need one.**

---

## 3. Week-of-Dec-28 reading list — frontier-lab doc updates to internalize before Q1 interviews {#3-reading-list}

**Read these three primary-source documents this week** — in this order — and you'll have the three most-asked phone-screen anchors for Jan–Feb FDE/AI-Eng interviews:

1. **[OpenAI — "Introducing GPT-6.2 Cyber"](https://openai.com/index/introducing-gpt-6-2-cyber/)** `[primary]`
   - The **tiered-access** framing (Daybreak Red vs Blue vs public) is the policy anchor.
   - The **ExploitBench Plus** scores are the benchmark anchor.
   - The "**patch its own patches**" loop is the capability anchor.
   - **Interview use:** "Walk me through how OpenAI gated GPT-6.2 Cyber and what tradeoffs that reflects" — expect this in every security-adjacent FDE screen.

2. **Claude Constitution v2** (via secondary coverage until Anthropic posts the primary blog)
   - [Al Jazeera — primary summary](https://www.aljazeera.com/economy/2026/12/22/anthropic-updates-claude-constitution-to-curb-ai-misuse) `[secondary]` — the four new agent rules + the whistleblowing narrowing.
   - [Shattered.io — v2 structure analysis](https://shattered.io/claude-constitution-v2-agent-rules-safely-passive-zero-specs-dec-22/) `[analysis]` — what v2 adds, what it omits.
   - **Interview use:** "What's your mental model of the four new agent rules in Constitution v2?" — expect this in every Anthropic FDE / Solutions / Alignment-Eng screen.

3. **[CNBC — "OpenAI and Anthropic end year with dizzying number of model rollouts, setting stage for chaotic 2027"](https://www.cnbc.com/2026/12/22/openai-anthropic-prep-for-chaotic-2027-with-numerous-model-rollouts.html)** `[secondary]`
   - The **"chaotic 2027"** framing is now the dominant industry narrative.
   - Memorize the **model release cadence table** for the top three labs.
   - **Interview use:** Non-technical hiring-manager and recruiter small-talk. "**How are you tracking the model releases?**" — prepared answer: "I keep a monthly grid; Opus 5.6 vs Gemini Helium vs GPT-6.2 Astra are the Q4 releases I'm actively using."

**Also worth 10 minutes each (bonus):**
- **[LLM Stats — AI News Today (December 2026)](https://llm-stats.com/ai-news)** `[aggregator]` — the Intelligence Index chart is the single number that matters.
- **[Artificial Analysis — benchmark + pricing tracker](https://artificialanalysis.ai/)** `[aggregator]` — pair with LLM Stats for a two-source check on any model-release claim.

**Pass-not-fail reads (optional):**
- **[Hacker News — "Anthropic and OpenAI Launch New AI Models With Stronger Offensive Cyber Capabilities"](https://thehackernews.com/2026/12/anthropic-and-openai-launch-new-ai.html)** — the Mythos 5.2 × GPT-6.2 Cyber comparison frame.
- **[TestingCatalog — "Anthropic is developing Playable pages for Claude"](https://www.testingcatalog.com/anthropic-is-developing-playable-pages-for-claude/)** — leak of a Claude product feature in development; low confidence, flag for the watchlist.

---

## 4. Tool tip: use `vhs` to record terminal sessions instead of screen recorders {#4-vhs-tip}

**Specifics.** Install `vhs` ([github.com/charmbracelet/vhs](https://github.com/charmbracelet/vhs)) + ensure `ffmpeg` is on your PATH. Write a `.tape` file:

```
Output demo.gif
Set FontSize 14
Set Width 1200
Set Height 700
Type "claude mcp add my-skill-pack"
Enter
Sleep 2s
Type "claude"
Enter
Sleep 1s
Type "/my-skill-pack:bedrock-cost-decomposition"
Enter
Sleep 5s
```

Run `vhs demo.tape` → get `demo.gif`.

**Why vhs beats Loom / asciinema for recruiter-facing artifacts:**
- **Self-contained GIF**, no third-party player required.
- **Reproducible** — the `.tape` file is a text artifact, which reads as "**this engineer treats their demos like code**".
- **Checked into the repo** — recruiter can see the demo without clicking out.

**Related:** `vhs` was mentioned in passing in [`2026-07-25`](../2026-07-25/) as an emerging tool; it's now the default for MCP-server demos as of December.

---

## Quick hits

- **Claude Code 2.1.353 auto-mode load behavior change** — per [classmethod](https://dev.classmethod.jp/en/articles/20261219-cc-updates-v2-1-353/), auto mode now tells Claude the block rules upfront, rather than discovering them at tool-call time. **Translation:** auto-mode runs are slightly faster + Claude's refusals are more consistent. If your auto-mode usage has felt flakier in November, update to 2.1.353+.
- **`claude mcp add` + skills interaction** — [redreamality](https://redreamality.com/blog/claude-code-2-1-332-mcp-skills-pre-skill-shell-hook/) notes that **skills from servers added via `claude mcp add` are scanned**, but skills from servers listed in `.mcp.json` (but not re-added via the CLI) **are not**. Prefer `claude mcp add` for anything you want skills from.
- **Daily-use watch: Monitor your Claude Code `SessionEnd` hook output for which skills fired** — the Dec 19 release adds skill-invocation telemetry to the session summary. Grep your `~/.claude/logs/` for `skill_invoked:` lines to see how often you're actually using your installed skills vs just carrying them.
