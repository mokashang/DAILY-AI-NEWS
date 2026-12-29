# 03 — Practical Skills & Tools (2026-12-12 — Saturday Ship Day)

Three things to install, two things to build, one thing to read. Saturday is the Ship-Day slot in your weekly rhythm; today's output is a committed-to-GitHub portfolio artifact by Sunday end-of-day.

---

## 1. Claude Duet install + two-week calibration playbook {#1-duet-onboarding}

**Why this exists.** Duet went GA on **Dec 10** ([`01` §1](./01-big-lab-moves.md#1-claude-duet-ga)). Hiring managers in Q1 will ask behavioral questions about proactive agents; **having two weeks of real Duet usage is the single cheapest differentiator you can get before Jan 15**.

**Step-by-step, 60 minutes to initial install, 15 minutes/day for two weeks.**

### Install (today, Saturday, 60 minutes)
1. On the Pro / Max / Ultra plan, open `claude.ai/duet` in a desktop browser. **If you see a waitlist, your country isn't GA — Anthropic listed 150+ countries but excluded EEA / UK / Switzerland.** If blocked: use `claude-code` CLI's agent-mode as the research-preview substitute instead and note the gap in your writeup.
2. Connect **Gmail** first (universally relevant), then **Google Calendar**, then **one third connector relevant to your actual workflow** — Slack if you're on a work team, Linear if you contribute to an active open-source project, Notion if you journal/document your learning.
3. Set approval rules: **require sign-off on all four sensitive categories** (messages, payments, document-signing, data deletion) initially. Loosen only after you've seen 1 week of proposed-action patterns.
4. Opt-in to the **Dec 17 webinar with the Duet team** (11 AM PT, Thursday) — Anthropic FDEs attend these. This is an unmoderated chance to ask real product questions and signal your name to the team.

### Calibration (Mon Dec 14 → Sat Dec 27, 15 min/day)
5. **Day 1-3 (Mon-Wed)**: Just read the morning brief. Don't take any action. Note the signal/noise ratio in a log file (`duet-journal.md` — keep it in a scratch repo).
6. **Day 4-7 (Thu-Sun)**: Approve three low-stakes actions per day. Note which ones Duet executes correctly vs. requires follow-up correction.
7. **Day 8-11 (Mon-Thu)**: Expand one approval rule (e.g., allow email sends to specific recipient domains without sign-off). See what breaks.
8. **Day 12-14 (Fri-Sun)**: Write a 500-word blog post or Markdown writeup in your repo: **"Two weeks with Claude Duet: what worked, what didn't, and what a proactive agent for X vertical would need to do differently."** This is the deliverable.

**Why this is worth 2 hours/week.** By Jan 10, you have:
- A portfolio piece on proactive-agent integration (the hottest pattern of Q1 2027).
- A specific vertical-pitch grounded in observed Duet limitations ("Duet struggles with X, which is why a vertical agent for doctors / lawyers / recruiters would win by doing Y").
- A talking point for any Anthropic / Sierra / Decagon / Mercor interview from here forward.

**Trap to avoid.** Don't connect financial / healthcare connectors early. **Duet reads what it's connected to**; privacy-sensitive data categories should wait until you've seen the approval UX pattern work on low-sensitivity material first.

---

## 2. Async tools ship playbook — the 30-line pattern + the 100-line deployment {#2-async-tools-playbook}

**Why this exists.** Async tools GA'd on **Dec 9** ([`01` §2](./01-big-lab-moves.md#2-async-tools-ga)). The specific implementation vocabulary (`tool_result status: "running"`, the built-in `wait` tool, incompatibility with batch/SDK-runner/compaction) is the kind of detail recruiters test for in agent-stack FDE loops.

### The 30-line pattern — minimum demo
```python
from anthropic import Anthropic
client = Anthropic()

long_running_tool = {
    "name": "run_simulation",
    "description": "Simulates a scenario; takes minutes.",
    "input_schema": {"type": "object", "properties": {"scenario": {"type": "string"}}},
}

tools = [long_running_tool, {"type": "wait"}]  # built-in wait

resp = client.messages.create(
    model="claude-opus-4-8",  # async requires 4.8+
    tools=tools,
    messages=[{"role": "user", "content": "Run scenario A and B in parallel, then compare."}],
    max_tokens=2048,
)

# When Claude calls run_simulation, return immediately:
#   {"type": "tool_result", "tool_use_id": <id>, "content": [...],
#    "status": "running"}
# Claude continues, may call other tools, eventually calls `wait`.
# When simulation finishes, send a follow-up message:
#   {"role": "user", "content": [{"type": "tool_result",
#                                 "tool_use_id": <id>,
#                                 "content": "sim result..."}]}
```

**Why `"status": "running"` is the whole trick.** It flips the semantics of `tool_result` from "the answer" to "an acknowledgment that the question is in flight." Without this flag, you'd have to block the request/response cycle for the full tool duration.

### The 100-line deployment — the portfolio artifact
Build an **async-tool orchestrator in 100 lines** that:
1. Reads a config YAML listing tools and their expected latencies (`fast`, `slow`, `human-in-loop`).
2. Wraps slow + human tools with the async pattern automatically.
3. Persists in-flight tool-call state to sqlite so you can resume after process restart.
4. Exports OpenTelemetry spans for each tool call for observability.
5. Has one `pytest` test that verifies: an agent-loop with one 60-second mock tool and five fast mock tools **completes in <75 seconds total**, not 300+ seconds.

**Repo name convention**: `claude-async-orchestrator-demo`. README: 2 paragraphs — what async tools solve, why your orchestrator is 100 lines instead of 1,000. That README is a resume line.

**Trap to avoid.** Do **not** combine async tools with batch processing or on-demand compaction — the Anthropic docs are explicit. If the recruiter asks why you didn't, answer: "incompatible by design, because async tools make the loop stateful."

---

## 3. Weekend ship this Saturday → Sunday: "Duet preview" article + "async orchestrator" 100-line repo {#3-weekend-ship}

**Goal.** By **Sunday Dec 13, 11 PM PT**, commit two artifacts:
1. A **`duet-field-journal` repo** with today's Day-1 install notes (not the full 2-week writeup — just Day 1 hooks: connectors chosen, approval rules set, first morning-brief screenshot).
2. The **`claude-async-orchestrator-demo` repo** with the 100-line orchestrator + 1 test + 2-paragraph README.

**Why both are high-leverage.**
- **Duet field journal** = commitment device for the 2-week calibration. You're more likely to finish if there's a public repo already live.
- **Async orchestrator** = the specific "I shipped an artifact using the newest Anthropic primitive" story that reads strongly on any application the next 6 months.

**Resume lines after this weekend:**
- *"Built a Claude async-tools orchestrator in 100 lines demonstrating resumable long-running-tool coordination with sqlite state + OpenTelemetry tracing."*
- *"Running 2-week calibration study of Claude Duet, publishing findings on connector-depth and approval-UX tradeoffs for proactive agents in vertical workflows."*

Both read cleanly on LinkedIn, GitHub, and in cover letters.

**The bar to clear before pushing.**
- Repo has a `LICENSE` (MIT is fine).
- README has a 2-sentence "what" + 2-sentence "why."
- At least one `pytest` test that runs and passes in CI (use GitHub Actions free tier, save a day on setup by copying from an existing repo).
- Commits are atomic and have meaningful messages — *not* "init" and "update" as your only two commits.

---

## 4. Carried from yesterday / the week: Bedrock cost-header logger (if not shipped yet) {#4-bedrock-logger}

**Status check.** [`2026-12-02` §3](../2026-12-02/03-practical-skills-and-tools.md#3-ship-this-week) proposed a 60-line Bedrock cost-header logger. If shipped — add a line to your resume. If not — **this weekend is the second window**; Bedrock pricing patterns got more developer-visible with the Dec 1 Bedrock Gateway cost-headers release, and anyone in an AWS-adjacent FDE loop will ask about it.

**Minimum version (60 lines):**
- `boto3` client calls `bedrock-runtime.invoke_model_with_response_stream` on `anthropic.claude-sonnet-5-5`.
- Captures `x-amzn-bedrock-input-tokens`, `x-amzn-bedrock-output-tokens`, `x-amzn-bedrock-cost` response headers.
- Groups by IAM role (STS `get_caller_identity` → `Arn`).
- Logs to sqlite with a timestamp index.

**Extension (nice-to-have):**
- A `streamlit` dashboard reading from the sqlite file.
- A 4-hour rolling-cost query that fires a webhook when spend-per-role exceeds a threshold.

Still roughly 2-3 hours of work. **If you've shipped both this and the async-tools orchestrator by Sunday night, you have two cleanly-positioned portfolio pieces for Q1 applications.**

---

## 5. Read this weekend — Simon Willison on the three inflection points, revisited {#5-simon-reread}

**Pointer.** [Simon Willison — "Three LLM inflection points in twelve months" (Nov 24, 2026)](https://simonwillison.net/) `[analysis]`. The Dec 2 AI Factories news confirmed his third inflection (on-prem frontier-model deployment); this week's **Duet GA + async tools GA** collectively add a *fourth* candidate — **proactive agents as first-class consumer surfaces**. **Re-read Simon's piece this weekend and draft your own 500-word "the four inflection points" response**; publish it to your personal site or a public gist. **This is the single lowest-effort way to signal technical maturity to an Anthropic reviewer** because Simon's blog is widely read internally.

---

## 6. Tooling updates worth knowing

- **Claude Code**: **current stable is 2.1.336 (shipped Dec 3)** per [`2026-12-11` §8](../2026-12-11/00-tldr.md). 2.1.334→2.1.336 adds **admin-managed hooks + status lines** (enterprise policy knob), a new **Bedrock sign-in flow** that deletes 4 env vars, faster subagent starts, and REVIEW.md support in local `/code-review`. **Breaking change in 2.1.333**: some `--allowedTools` / `--tools` multi-value usages now stall at launch — read release notes before upgrading in CI.
- **`llm` CLI** (Simon Willison): latest version adds direct support for the async-tool pattern via `--async` flag. One-line change for existing agent scripts.
- **MCP ecosystem**: Skills-over-MCP (see [`2026-12-01`](../2026-12-01/)) now has three published skills in the public registry. If you were planning to ship a skill this month, **be first-mover in your niche** — the registry is small enough that being the only `pdf-ingest-for-legal` skill wins search by default.

---
