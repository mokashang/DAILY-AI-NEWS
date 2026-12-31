# 03 — Practical Skills & Tools (2026-12-20)

What a working AI engineer or founder should actually *do* this week. Three concrete plays — one measurement artifact, one SQLite pattern, one MCP hygiene move.

---

## 1. The CLI-over-MCP pattern is now the dominant 2026 Claude-Code-tips consensus {#1-cli-over-mcp}

**What happened.** The week's roundup of Claude-Code best-practice posts (published across the last 60 days) converges on one strong recommendation: **where a CLI exists, prefer it over an MCP server for the same tool.** The reasoning is structural, not stylistic.

[Builder.io — "50 Claude Code Tips and Best Practices For Daily Use"](https://www.builder.io/blog/claude-code-tips-best-practices) `[secondary]` · [Axify — "39 Claude Code Best Practices: A Guide for Engineering Teams"](https://axify.io/blog/claude-code-best-practices) `[secondary]` · [Anthropic — "Claude Code power user tips"](https://support.claude.com/en/articles/14554000-claude-code-power-user-tips) `[primary]` · [AI Engineer Insights — "Claude Code Best Practices (2026): A Setup That Scales From One Engineer to a Team"](https://aiengineerinsights.com/blog/claude-code-best-practices/) `[secondary]`

**The structural reason: MCP servers load their tool schemas into the model's context window.** Every active MCP server costs ~500–2000 tokens of persistent context, **before any tool call fires**. A CLI tool costs **zero** context until you invoke it (the model generates a Bash call; the output lands in the conversation as a single tool result).

**The practical heuristic.**

| Task | Prefer | Why |
|---|---|---|
| GitHub ops | **`gh` CLI** | Rich CLI, zero context cost, strong auth story |
| Postgres / MySQL queries | **`psql` / `mysql` CLI** | Schema caching, well-known interface |
| Slack posts | **`curl` to incoming webhook** | Minimal; skills can own the wrapper |
| Browser automation | **MCP Playwright** | No CLI-native equivalent for the agent loop |
| BigQuery | **`bq` CLI** (already preconfigured in cloud sessions) | Native proxy-aware auth |
| Linear / Jira | **MCP** (fine — no stable CLI) | CLI gap |
| Sentry | **MCP** or CLI (`sentry-cli`); either works | Mixed |
| Figma | **MCP** | No usable CLI |

**The "do this Sunday" move.** Open your `~/.claude/mcp.json` (or `claude mcp list`) and **remove every MCP server where a well-known CLI exists**. Keep MCP only where there's no CLI equivalent (Figma, Linear, headless-browser, Notion). Expected savings: **2,000–8,000 context tokens persistent per session** depending on how many MCP servers you had.

**The deeper principle: skills-over-MCP for procedures; CLI-over-MCP for tool invocations.** The 2026 Claude Code architecture that actually scales looks like:
- **Skills** for *procedures* (recipes, workflows, repeatable processes — Markdown files loaded on demand).
- **CLIs** for *tool invocations* (gh, psql, bq, curl — zero persistent context cost).
- **MCP** only where CLI doesn't exist (Figma, Linear, long-running headless-browser sessions).

**Why it matters — three lenses.**

- **Job.** **This is the single most interview-screenable "practitioner's opinion" question for Q1 FDE / AI-eng screens.** "You've worked with Claude Code — when do you add an MCP server vs use a CLI?" has a right answer now, and it's not the obvious "always MCP." Prepare the 60-second version of the above table.
- **Startup.** **If you were building an MCP server for something with a mature CLI, pivot.** The market just quietly decided the pattern. **If you're building an MCP server for a tool with no CLI** (Figma, legal-tech systems, niche enterprise SaaS), you're in the right lane — just acknowledge you're serving the CLI gap, not competing with the CLI.
- **Insight.** **Context-window economics are the new memory-allocation economics.** The way C programmers in 1985 cared about kilobytes, Claude-Code-era engineers in 2027 will care about kilotokens of persistent context. **Every tool that costs persistent tokens has to justify them.** This is a **first-order architectural constraint**, not an optimization afterthought.

---

## 2. Simon Willison's December thread: SQLite as the agent-output primitive {#2-simon-sqlite-thread}

**What happened.** Simon Willison's early-December posts form a consistent thread around **SQLite as the storage primitive for agent and tool outputs**:
1. **Dec 2:** Datasette alpha with "several neat new features" (precise features vary by snapshot).
2. **Dec 9:** `dbshare.town` launched — **publish SQLite databases over the AT Protocol / Bluesky**, same social-protocol surface, databases as portable content.
3. **Early December:** sqlite-utils migrations series — the schema-evolution tool for SQLite-as-a-rolling-store.
4. **Advent of SQL / Advent of sqlite-utils:** daily patterns across Dec.

[Simon Willison's Weblog — Dec 2026 archive](https://simonwillison.net/2026/dec/) `[primary]` · [Simon Willison's monthly newsletter — Dec 2025 (format reference)](https://simonwillison.net/newsletters/monthly-2025-12-december/) `[primary]`

**Why this pattern matters.** Agent outputs have three default storage shapes: (a) plain-text logs, (b) JSONL append-only files, (c) PostgreSQL / Snowflake for serious analytical work. **SQLite sits in the gap** — richer than JSONL (indexes, FTS, SQL queries), lighter than Postgres (no server, one file, trivially portable), and **publishable** (via Datasette → public web interface; via dbshare.town → social-protocol distribution). **This is the format a single-engineer side-project ships output in**, and the one that scales up to a small team's shared analytics without needing infra.

**The portfolio-artifact pattern Simon implicitly endorses.** Pick one of these for the next weekend:

1. **An agent-log Datasette.** Any agent you run produces logs; dump them into SQLite; publish via Datasette; the URL is a live queryable interface. Use it for your reasoning-cost dashboard (see §3 below).
2. **A Devin / Claude Code commit-trace SQLite.** Every commit from an AI-assisted session logged with prompt / cost / wall-time / result. Publish via Datasette. **This is the "I understand agent-engineering ops"** artifact — rare in current portfolios.
3. **A knowledge-base SQLite + dbshare.town publish.** Any structured knowledge you want to share — a reading-notes DB, a research-paper DB, a job-opening tracker — SQLite + Datasette.

**Why it matters — three lenses.**

- **Job.** **"Show me a project where you've shipped ML / agent output to a public interface"** is a high-leverage portfolio bullet. Datasette does this in a weekend. If your portfolio has a Datasette-published SQLite of an agent you ran, **you clear the "did they ship beyond notebooks" filter** that a surprising number of MLE / AI-eng candidates still fail.
- **Startup.** **The "portable agent-output" storage layer is open for a niche startup.** Something like **"Datasette-for-agent-teams"** — multi-tenant SQLite-based agent-output explorer with FTS, cost dashboards, and permissioned sharing. $30–100/mo per team. Simon's own work is the reference architecture; the productization gap is still open.
- **Insight.** **The best practitioners default to simpler, more portable storage than their teams' infra pressure would suggest.** Simon's been publishing on this pattern for years because it keeps working. **In 2027, the winning agent-engineering teams will have local-first, portable-first storage defaults** — SQLite, DuckDB, plain Parquet — not Snowflake / BigQuery by default.

---

## 3. Ship this weekend: the reasoning-cost dashboard {#3-ship-this-weekend}

**What happened.** The arXiv planning-cost cluster this month (see [`04`](./04-research-progress.md)) converges on one engineering-actionable thesis: **selective reasoning beats always-on reasoning by ~10× in token spend at matched task performance.** The specific paper — **"Treating Reasoning as a Cost in Open-World Agentic Planning"** ([arXiv:2612.20708](https://arxiv.org/abs/2612.20708)) — is tractable enough to re-implement as a half-day project against real Claude-on-Bedrock calls.

**This is the right weekend artifact for a CS grad targeting Q1-2027 FDE / MLE roles.** Three structural reasons:
1. **It's measurable** — the output is a chart, not an opinion. A recruiter can see it works in 5 seconds.
2. **It's contemporary** — references a Dec 2026 arXiv paper, demonstrating you read current research, not just books.
3. **It's Bedrock-flavored** — demonstrates you can wire up enterprise-grade AI stack, not just Playground API calls.

**The build spec (3 hours).**

```python
# reasoning_cost_dashboard.py
# Dependencies: boto3, sqlite3, matplotlib (standard-lib + one pip install)

import boto3
import json
import sqlite3
import time
from datetime import datetime

MODEL_ID = "anthropic.claude-opus-5-5-v1:0"  # or managed-agent variant
REGION   = "us-east-1"

TASKS = [
    ("sum",       "What is 2847 + 5192? Reply with only the number."),
    ("regex",     "Write a regex that matches a US zip code. Reply with only the regex, no explanation."),
    ("json",      'Parse: {"name":"Alice","age":30,"tags":["ai","ml"]}. List the tags only.'),
    ("summarize", "Summarize in one sentence: Transformers are neural networks that use self-attention to process sequences in parallel."),
    ("plan",      "Plan 3 tool-call steps to answer 'What is the current stock price of ANT'? Be concrete."),
]

CAPS = [0, 1024, 4096, 8192]  # thinking-budget sweep

def run_task(bedrock, prompt, thinking_budget):
    body = {
        "anthropic_version": "bedrock-2026-10-01",
        "max_tokens": 1024,
        "messages": [{"role": "user", "content": prompt}],
    }
    if thinking_budget > 0:
        body["thinking"] = {"type": "enabled", "budget_tokens": thinking_budget}

    start = time.time()
    resp = bedrock.invoke_model(modelId=MODEL_ID, body=json.dumps(body))
    wall = time.time() - start

    payload = json.loads(resp["body"].read())
    usage   = payload.get("usage", {})

    return {
        "input_tokens":    usage.get("input_tokens", 0),
        "thinking_tokens": usage.get("thinking_tokens", 0),
        "output_tokens":   usage.get("output_tokens", 0),
        "wall_time_s":     wall,
        "output":          "".join(b.get("text","") for b in payload.get("content", [])),
    }

def main():
    bedrock = boto3.client("bedrock-runtime", region_name=REGION)
    conn    = sqlite3.connect("reasoning_cost.db")
    conn.execute("""
        CREATE TABLE IF NOT EXISTS runs (
            ts TEXT, task TEXT, budget INTEGER,
            input_tok INTEGER, thinking_tok INTEGER, output_tok INTEGER,
            wall_s REAL, output TEXT
        )
    """)
    for task_name, prompt in TASKS:
        for cap in CAPS:
            r = run_task(bedrock, prompt, cap)
            conn.execute(
                "INSERT INTO runs VALUES (?,?,?,?,?,?,?,?)",
                (datetime.utcnow().isoformat(), task_name, cap,
                 r["input_tokens"], r["thinking_tokens"], r["output_tokens"],
                 r["wall_time_s"], r["output"])
            )
            print(f"{task_name:12s} budget={cap:5d} "
                  f"think={r['thinking_tokens']:5d} out={r['output_tokens']:4d} "
                  f"wall={r['wall_time_s']:.2f}s")
    conn.commit()

if __name__ == "__main__":
    main()
```

**Then publish the DB via Datasette** (see §2):

```bash
pip install datasette
datasette serve reasoning_cost.db
# Opens on :8001 with a queryable UI
```

**The one chart that proves the thesis.** `$ per correct answer` vs `thinking_budget`. For easy tasks (sum, regex, json), **the curve goes up** — more thinking tokens = more $ for identical correctness. For hard tasks (plan), the curve can go **down** — more thinking tokens yield correct plans where 0-thinking fails. **That U-shape per-task-class is the whole point of the arXiv paper.**

**README template.**
```markdown
# When reasoning pays, measured.

Reimplementation of the "Reasoning as a Cost" thesis (arXiv:2612.20708)
against Claude 5.5 on Amazon Bedrock. Five toy tasks, four thinking-budget
caps, logged to SQLite, charted.

**Key finding.** For 4 of 5 toy tasks, thinking-budget=0 matches
thinking-budget=8192 in correctness but costs ~10× less. The one task
where thinking pays is multi-step planning.

**Takeaway.** Agent cost budgets should set thinking-budget per task class,
not globally. This is a cheap, measurable engineering artifact you can
run against your own workload in 20 minutes.
```

**Why it matters — three lenses.**

- **Job.** **This is the single most-screenable "did they actually understand the arXiv paper" artifact you can ship in a weekend.** Every Q1 2027 FDE / MLE screener who's reading current research will grok it in 30 seconds. **Push to a public repo tonight; pin to your GitHub profile; mention it in cover letters through Jan.**
- **Startup.** **The "agent-cost observability" lane is still open at seed-stage.** Vantage + Cloudability don't decompose by thinking-budget. A product that does — "Datadog for agent thinking-budgets" — has ~$5–15M ARR potential inside the frontier-lab enterprise customer base. **If your reasoning-cost dashboard graphs well, you have the seed-pitch demo.**
- **Insight.** **In 2027, reasoning-budget-aware agent orchestration is the engineering table-stakes the way rate-limiting-aware was in 2024.** The teams that get this right have 10× cost leverage on the ones that don't. **Your portfolio having a dashboard that even *shows* you understand this puts you above the median FDE/MLE applicant.**

→ Cross-link: builds on the Dec-2 Bedrock-cost-header logger ([`2026-12-02` §3](../2026-12-02/03-practical-skills-and-tools.md#3-ship-this-week)). Next Sunday: ship a second iteration that **adds a classifier predicting which task class needs thinking tokens**.
