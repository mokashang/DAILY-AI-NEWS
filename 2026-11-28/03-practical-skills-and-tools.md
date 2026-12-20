# Practical Skills & Tools — 2026-11-28

Six practical items landed this fortnight. Ordered by immediate payoff: ship one weekend artifact, upgrade one workflow, add one skill. Each one has a concrete "what to do today" at the bottom.

---

## 1. Claude Code 2.1.319 — MCP tool calls run as background tasks

**What shipped (Nov 6, 2026).** Claude Code 2.1.319 released. Headline change: **MCP tool calls that run as tasks now move to the background immediately**, and Claude reports the result when they finish. This is an under-sold productivity change for anyone using a long-running MCP server (e.g., a repo-indexer, an eval runner, a notebook executor).

**Why it matters, specifically:**
- **Blocking → non-blocking.** Previously, a 60-second MCP tool call would freeze your prompt. Now it returns immediately and resolves when done — you can keep working.
- **Multi-agent-friendly.** Combined with 2.1.292's stdio-protocol migration and the `MCP_PROTOCOL_NEGOTIATION` env var, you can now pipeline 3+ MCP-hosted tools against one agent turn.
- **Hot-reload still there** (`.claude/skills/`, `/plan`, SubagentStop hooks from 2.1.318 last edition). This means a loop like **(write skill file → hit tool → get background result → iterate)** is now the fastest skill-dev loop any lab ships.

**What to do today:**
1. `claude --version` → confirm you're on 2.1.319 or later.
2. Pick one of your MCP tools (or write one — see §2 below) and verify the background-task behavior.
3. **Commit a `.claude/skills/safe-shipper.md`** that encodes your personal shipping rules (e.g., "always run tests + typecheck + a quick dry-run before `git push`"). The hot-reload on skills means you iterate the skill file against real sessions in minutes.

**Sources:**
- [Claudekit — Claude Code 2.1.319 update](https://claudekit.io/en/updates/claude-code-2-1-319/) `[aggregator]`
- [code.claude.com — Claude Code docs](https://code.claude.com/docs/en/mcp?frame=0) `[primary]`
- [mixed-news.com — 2.1.292 stdio protocol context](https://mixed-news.com/en/claude-code-2-1-292-stdio-mcp-protocol-2026-07-28-docs-contradict/) `[secondary]`

---

## 2. MCP: ship one today (the 2026-11-28 Saturday artifact) {#2-mcp-ship-one-today}

**Why MCP is the #1 portfolio artifact for FDE / Applied AI / Solutions Engineer applications.** The **MCP 2026-07-28 stateless spec** (the fifth MCP revision) has shipped and is rolling out across Claude products. Stateless core + hardened auth + graduated extensions = a *working MCP server is now a 4-hour Saturday project*. No lab can afford to onboard FDEs who haven't shipped one.

**The recipe (do this today).** Target: **blank repo at 9 AM → published tool at 1 PM**.

```bash
# 1. Create a project with FastMCP (Python)
mkdir gh-triage-mcp && cd gh-triage-mcp
python -m venv .venv && source .venv/bin/activate
pip install fastmcp "requests[security]"

# 2. Three tools, one evalset, one README. That's the entire deliverable.
# server.py (~40 lines total)
from fastmcp import FastMCP
import requests

mcp = FastMCP("gh-triage")

@mcp.tool
def list_open_prs(owner: str, repo: str) -> list[dict]:
    r = requests.get(f"https://api.github.com/repos/{owner}/{repo}/pulls?state=open")
    return [{"number": p["number"], "title": p["title"], "author": p["user"]["login"]} for p in r.json()]

@mcp.tool
def pr_labels_suggest(owner: str, repo: str, number: int) -> list[str]:
    # simple heuristic: inspect diff, label by filepath
    files = requests.get(f"https://api.github.com/repos/{owner}/{repo}/pulls/{number}/files").json()
    labels = set()
    for f in files:
        if f["filename"].startswith("tests/"): labels.add("tests")
        if f["filename"].endswith(".md"): labels.add("docs")
        if "CI" in f["filename"] or ".github" in f["filename"]: labels.add("ci")
    return list(labels)

@mcp.tool
def summarize_pr(owner: str, repo: str, number: int) -> str:
    pr = requests.get(f"https://api.github.com/repos/{owner}/{repo}/pulls/{number}").json()
    return f"#{pr['number']} '{pr['title']}' by {pr['user']['login']}: {pr['body'][:400]}"

if __name__ == "__main__":
    mcp.run()
```

**Add a 5-case eval** (`evals/golden.jsonl`) — 5 real PRs from public repos and the expected label set. Use `langsmith`, `promptfoo`, or just `pytest` to run.

**Add a README** with: (1) install instructions, (2) a 15-second demo gif (record with `peek` or `asciinema`), (3) one "how to extend" section, (4) a note on observability/logging. **Publish to GitHub.** **Pin it on your résumé.**

**Why this is résumé-decisive right now.** Every Applied AI / FDE reviewer is screening for "can you ship an MCP server." A **public repo + evals + README + a gif** replaces 60% of the interview loop. See [`05` §3](./05-career-and-startup.md#3-mcp-is-the-screen) for interview-prep specifics.

**Sources:**
- [Anthropic — Bringing MCP 2026-07-28 to Claude](https://claude.com/blog/bringing-mcp-2026-07-28-to-claude) `[primary]`
- [code.claude.com — What's new (2026 w26)](https://code.claude.com/docs/en/whats-new/2026-w26.md) `[primary]`
- [Anthropic — Claude Code remote MCP launch](https://anthropic.com/news/claude-code-remote-mcp) `[primary]`
- [DEV — Claude Code MCP server config 2026 guide](https://dev.to/nishilbhave/claude-code-mcp-server-configuration-2026-setup-guide-16nj) `[aggregator]`

---

## 3. Google Workspace MCP OAuth cutoff — Nov 12 deadline (if you're building Workspace agents)

**What shipped.** Google Workspace's MCP endpoints require **OAuth clients marked as "agent use"** by their Google Cloud administrator. **From Nov 12, Workspace MCP servers reject requests from clients that aren't marked appropriately.** After that date, un-marked clients require a **new OAuth client + MCP integration rebuild.**

**Quotas evolution (per Google's docs):**
- Existing projects: **60-day grace period** on new agent quotas.
- **Later in 2026, with 90-day notice, quota-increase requests require Google Cloud billing to be enabled.** Translation: **expect every Workspace-agent startup to pay by mid-Q1 2027.**

**Why this matters, directly.**
- **If you're building a Gmail / Calendar / Drive agent** — go verify your OAuth client classification *this weekend*. If missed the Nov 12 cutoff, the fastest fix is a new OAuth client + migration, not a retroactive mark.
- **If you're an FDE candidate who mentions "I built a Gmail agent"** — be ready to speak to this specific OAuth classification in interviews. It's the kind of detail that distinguishes "I built a toy" from "I understand how Workspace actually gates agent access."
- **Startup lens.** Google Workspace MCP + billing means **any Google-connected agent startup pricing below $20/user/month cannot run long-term** without losing money on quota. Price accordingly.

**Sources:**
- [Google Developers — Workspace standardized model for agent tools and APIs](https://developers.google.com/workspace/tools-safety?hl=en) `[primary]`
- [Google Workspace Updates — Agent tools and security updates (May 2026)](https://workspaceupdates.googleblog.com/2026/05/agent-tools-and-security-updates-for-workspace-developers.html) `[primary]`

---

## 4. Router / eval design is the skill {#4-router-is-the-skill}

**Why now.** With **Fable 5.2 and GPT-6.2 Astra at identical $8/$40 pricing** (see [`01` §2](./01-big-lab-moves.md#2-gpt-62-astra-sol)) and **Gemini 4 Neon at $3/$15** (see [`01` §3](./01-big-lab-moves.md#3-gemini-4-neon)), "which model do we use" is no longer a reasonable technical answer. **The real answer is a per-task router with a live eval suite.**

**The template.** A production-grade router is three artifacts:

```python
# 1. Eval dataset (jsonl, 50–100 cases, labeled)
# 2. Scoring function (per-task: exact match, LLM-judge, embedding match, cost)
# 3. Router policy (task shape → model choice, with fallback chain)

MODELS = {
    "flagship": {"id": "claude-fable-5-2", "in": 8.0, "out": 40.0},
    "flagship_alt": {"id": "gpt-6.2-astra", "in": 8.0, "out": 40.0},
    "mid_tier": {"id": "gemini-4-neon", "in": 3.0, "out": 15.0},
    "efficient": {"id": "gpt-6.2-sol", "in": 2.0, "out": 10.0},
    "efficient_alt": {"id": "claude-haiku-5-5", "in": 1.0, "out": 5.0},
}

def route(task):
    if task.needs_long_context: return "flagship"  # Fable 5.2 context, cheap cached reads
    if task.is_coding_agent:    return "flagship_alt"  # GPT-6.2 Astra; 22% fewer output tokens
    if task.is_summarization:   return "efficient"
    return "mid_tier"
```

**What to measure (golden-eval suite):**
- **Quality** (LLM-judge + rubric)
- **Cost** (input + output tokens × price)
- **Latency** (p50 / p95)
- **Refusal rate** (safety classifier triggers)
- **Hallucination rate** (fact-check sub-eval)

**Tools that matter:**
- **LangSmith** (now at 7,000 orgs, $3B valuation — see [`02` §3](./02-new-emerging.md#3-langchain-300m-series-c-at-3b-nov-13)) for enterprise + governance
- **Promptfoo** (OSS) for CI-friendly evals
- **Braintrust / Freeplay / Langfuse / Arize Phoenix** for small-team tracing

**Résumé-decisive sentence.** "I built a 10-case eval suite that routes between Fable 5.2 / GPT-6.2 Astra / Gemini 4 Neon by task shape, hits 93% quality at 42% of pure-flagship cost." This is the exact answer interviewers want to hear.

**Sources:**
- [LangChain docs — LangSmith evals](https://docs.langchain.com/langsmith) `[primary]`
- [Artificial Analysis — Intelligence Index v5](https://artificialanalysis.ai/) `[analysis]`

---

## 5. Cognition SWE-2 Flash — free through Nov 30 for paid Devin users

**What shipped (Nov 4).** SWE-2 Flash, Cognition's efficient coding model. **276B total / 12B active MoE**, built on **Thinking Machines' Inkling-Small**. **3× faster, 1/5 the cost** of flagship SWE-2. **Free through Nov 30** for paid Devin users. Runs in **Devin Desktop + Devin CLI**.

**Benchmarks (vendor-reported):**
- **FrontierCode 2.0:** Flash 24.0 vs SWE-2 23.8 (narrow edge to Flash)
- **Terminal-Bench 4.0:** SWE-2 27.3 vs Flash 20.0 (flagship wins)
- **DeepSWE 1.1:** SWE-2 73.0 vs Flash 60.1 (flagship wins)

**What to do this week (if you have a paid Devin seat).** Use the free window to **run the same coding task through SWE-2, SWE-2 Flash, Claude Fable 5.2 (via Claude Code), and Gemini 4 Neon (via Antigravity)** on identical specs. Record quality + cost + latency. This 4-model benchmark is a résumé artifact in itself — publish it.

**If you don't have Devin access.** The Inkling-Small base model is from Thinking Machines (not public). This is still an interesting data point: **Thinking Machines is quietly powering real products** (Cognition SWE-2 Flash), even as their $5B Series C talks continue at $40B.

**Sources:**
- [Cognition — Introducing SWE-2 Flash](https://cognition.com/blog/swe-2-flash) `[primary]`
- [AlphaSignal — SWE-2 Flash 3× faster, 1/5 cost](https://alphasignal.ai/news/cognition-s-swe-2-flash-runs-3x-faster-at-one-fifth-the-cost) `[secondary]`
- [TheNewStack — Cognition Flash private weights](https://thenewstack.io/cognition-flash-private-weights/) `[secondary]`

---

## 6. Google Antigravity 2.0 — CLI + SDK + multi-agent orchestration

**What matters.** Google's agent-first dev platform now ships a **desktop app + CLI + SDK**. Multi-agent orchestration is first-class: coding / reviewing / debugging / research in **parallel subagents**. A **Chrome subagent** (via the Antigravity Chrome extension, Chrome-only) can **launch pages, click, read, screenshot** — a native browser-use capability equivalent to the Claude desktop's built-in browser pane.

**Compare to Claude Code / Devin:**
- **Claude Code:** open-ended, skills-first, hooks-driven, MCP-native. Best for long-tail workflows.
- **Devin + SWE-2 Flash:** autonomous coding agent, strongest at bounded coding tasks.
- **Antigravity 2.0:** multi-agent orchestration, Gemini-native, strongest at research + code + verify loops that need a real browser.

**Which to use for what.** Running three in parallel on the same task for two weeks and keeping internal evals is the fastest way to earn router-mastery that pays in interviews.

**Sources:**
- [Google Developers Blog — Build with Antigravity](https://developers.googleblog.com/build-with-google-antigravity-our-new-agentic-development-platform/) `[primary]`
- [TechCrunch — Antigravity 2.0 desktop + CLI](https://techcrunch.com/2026/05/19/google-launches-antigravity-2-0-with-an-updated-desktop-app-and-cli-tool-at-io-2026/) `[secondary]`
- [VentureBeat — Antigravity agent-first architecture](https://venturebeat.com/ai/google-antigravity-introduces-agent-first-architecture-for-asynchronous) `[secondary]`

---

## This weekend's practical checklist

- [ ] **Saturday morning (4 hrs):** ship an MCP server (§2). Blank repo → public + published.
- [ ] **Saturday afternoon (2 hrs):** write a 10-case eval that compares 4 models (Fable 5.2, GPT-6.2 Astra, Gemini 4 Neon, GPT-6.2 Sol) on your MCP tool. Record quality + cost + latency.
- [ ] **Sunday morning (2 hrs):** README + demo gif + résumé-summary bullet. Push the eval results to the repo.
- [ ] **Sunday afternoon (1 hr):** 5 FDE / Applied-AI applications sent (see [`05` §3](./05-career-and-startup.md#3-mcp-is-the-screen)).

**Done = you have beaten 80% of the inbound queue for Q1 2027 roles.**

---

## Lens roll-up

**Job lens.** Three skill lanes compound this fortnight: **MCP server engineering, router / eval design, confidential-compute literacy** (from [`01` §7](./01-big-lab-moves.md#7-openai-cluster)). Portfolio artifact that touches all three in one repo = high-leverage.

**Startup lens.** The infrastructure stack is settling. If you're building an application-layer startup, your technical defensibility is NOT "we use GPT" — it's "we have a routed, evaluated pipeline that reliably produces the business outcome." Make sure your pitch talks about evals, not models.

**Insight lens.** The arms-race has moved up a layer. In 2024 it was "which model is best?" In 2025 it was "which agent framework?" In 2026 Q4 it is **"whose eval suite + router + MCP ecology?"** That is the layer where frontier labs are now competing for developer mindshare — build *there*, not below.
