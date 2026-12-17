# 03 — Practical Skills and Tools (2026-12-04)

This is a weekend-shippable artifact week. Three concrete 2-4 hour projects that each turn into a resume line or a portfolio GitHub repo. The Ergo benchmark is the single highest-signal one — every Q1 2027 FDE recruiter will ask "what do you think of Ergo?" and you want the pre-staged answer.

---

## 1. Download Amazon Ergo this weekend and run a real benchmark {#1-download-ergo}

**What to ship.** A GitHub repo with (a) a `pull_ergo.sh` script pulling the Ergo weights from Hugging Face, (b) a `benchmark.py` that runs the same N tasks on Ergo, Claude Haiku 5.5, and GPT-5.6 Sol (whichever you have API keys for), (c) a `results.json` with per-task cost + latency + quality metrics, (d) a 1-page `README.md` comparing the three.

### Step-by-step

**1. Pull the weights.**
```bash
# Amazon Ergo is on Hugging Face under the Amazon Ergo Open-Weights License
# Accept the license once, then:
huggingface-cli download amazon/ergo-base --local-dir ./ergo-weights
# Full 1.1T MoE download is ~2TB; the quantized versions are ~350GB (Q8) or ~175GB (Q4)
# For a laptop test, pull the Q4 quant:
huggingface-cli download amazon/ergo-base-q4 --local-dir ./ergo-weights-q4
```

**2. Or just use Bedrock.** Easier for benchmarking, no need to provision GPU:
```python
import boto3
bedrock = boto3.client("bedrock-runtime", region_name="us-east-1")
response = bedrock.invoke_model(
    modelId="amazon.ergo-v1",  # verify exact model ID in Bedrock console
    body='{"prompt": "...", "max_tokens": 1000}'
)
# Pricing: $1/1M in, $3/1M out — track with the x-amzn-bedrock-cost header
```

**3. Pick a benchmark that's representative of your target job.** Options (pick one, don't spread):

- **SWE-bench-lite subset** (10-20 tasks) — directly comparable to Claude Code benchmarks; good for SWE / FDE interviews.
- **Aider polyglot benchmark** (~50 tasks across Python / JS / Rust / Go) — multilingual-coding signal.
- **A custom "refactor this file" benchmark** — pick 5-10 real open-source Python/JS files, prompt the model to improve them, score diffs.

**4. Record cost + latency + quality.**
```python
import time, json
tasks = load_tasks()
results = []
for task in tasks:
    for model in ["ergo", "claude-haiku-5-5", "gpt-5-6-sol"]:
        t0 = time.time()
        output = call(model, task.prompt)
        t1 = time.time()
        results.append({
            "task_id": task.id,
            "model": model,
            "latency_s": t1 - t0,
            "input_tokens": output.usage.input,
            "output_tokens": output.usage.output,
            "cost_usd": output.usage.cost,
            "output": output.text,
            "quality_score": score(output.text, task.reference),  # test-pass rate, diff quality, etc.
        })
json.dump(results, open("results.json", "w"), indent=2)
```

**5. Write the README in one page.** Three sections: (a) what you tested, (b) three bar charts (cost, latency, quality), (c) a 3-sentence conclusion on when each model is the right pick.

**Time estimate.** 3-4 hours. Weekend-shippable.

**Why it matters — three lenses.**

- **Job.** This is **the resume line of Q1 2027** — "Benchmarked Amazon Ergo in launch week against Claude Haiku 5.5 and GPT-5.6 Sol on [benchmark]; results: [key finding]." Every FDE / MLE / AI Engineer loop in Q1 will ask about Ergo; you'll have 72-hour first-mover evidence.
- **Startup.** The "cost/latency/quality router" artifact is one of the strongest seed-stage pre-pitches — "we help enterprises route to the right model for each task; our benchmark shows Ergo is the right choice for X category of tasks, Claude for Y, GPT for Z." This is the kernel of a startup pitch in its own right.
- **Insight.** **First-week benchmarks beat first-month benchmarks** — the Ergo launch window is 72 hours old. By Monday 12/8, 20-50 benchmark-posts will appear on Hacker News + X; yours needs to land this weekend or get crowded out. Speed > polish.

---

## 2. Wire Claude Code to Bedrock + Managed Agents (if you haven't yet) {#2-claude-code-bedrock}

**What to ship.** Your `~/.claude/settings.json` wired to Claude Code running on Bedrock, plus one Managed Agent that performs a real task (e.g., "read this GitHub issue, draft a fix, create a PR").

### Step-by-step

**1. Install Claude Code 2.1.321+** (verify version in settings).
```bash
npm install -g @anthropic-ai/claude-code
claude --version  # should show 2.1.321 or newer
```

**2. Configure Bedrock backend.**
```bash
# Set env vars (or put in ~/.claude/settings.json)
export CLAUDE_CODE_USE_BEDROCK=1
export ANTHROPIC_BEDROCK_MODEL_ID="us.anthropic.claude-opus-5-5-20260701-v1:0"
# AWS credentials via standard env vars or ~/.aws/credentials
```

**3. Define a Managed Agent in your AWS account.**
```python
# agent_def.py (pseudocode — use Bedrock Agent Builder in console for actual definition)
agent = BedrockAgent(
    name="pr-drafter",
    model="anthropic.claude-sonnet-5-5",
    instructions="Read the GitHub issue, draft a code fix, open a PR.",
    tools=[
        LambdaTool("fetch_issue", "arn:...:fetch_issue"),
        LambdaTool("read_repo", "arn:...:read_repo"),
        LambdaTool("create_pr", "arn:...:create_pr"),
    ],
    knowledge_bases=["github-repo-kb"],
)
```

**4. Invoke it from Claude Code.**
```bash
# From a Claude Code session:
claude --mcp bedrock-agents invoke pr-drafter --issue-url https://github.com/you/repo/issues/42
```

**Time estimate.** 2-3 hours end-to-end, including setting up Lambda + Bedrock permissions.

**Why it matters — three lenses.**

- **Job.** **"I ran Claude Code against Bedrock Managed Agents"** is the specific resume phrasing. AWS ProServe + Big-4 FDE roles explicitly ask this in loops. **Pair with the Ergo benchmark (above) for the full two-artifact portfolio.**
- **Startup.** This is the production-grade deployment pattern every F500 Claude Code deployment will use starting Q1 2027. If your product's CLI wraps Claude Code + delegates agent work to Bedrock Managed Agents, you inherit F500-compatible IAM / audit / cost / policy automatically. **"We're Claude-Code-on-Bedrock-native"** is a clean seed-stage positioning.
- **Insight.** **Claude Code is becoming the FDE equivalent of the Terraform CLI** — the local-CLI + managed-service-backend stack that every enterprise FDE uses. Terraform-on-AWS took ~3 years to become the default cloud deployment pattern. **Claude Code on Bedrock is tracking a 6-month timeline for the same arc, catalyzed by re:Invent 2026 Day 2.**

---

## 3. Weekend plan: ship both artifacts, one blog post {#3-weekend-plan}

**By Sunday Dec 7 23:59:**

- [ ] Ergo benchmark repo pushed to GitHub with cost/latency/quality table.
- [ ] Claude Code + Bedrock Managed Agent working end-to-end for one real task.
- [ ] 500-word blog post or LinkedIn post: **"I benchmarked Amazon Ergo in launch week — here's what I found"**. Include (a) one chart, (b) one surprising finding, (c) one actionable conclusion. Link to the repo.

**Time budget: 8 hours total.** Saturday for the Ergo benchmark; Sunday morning for the Claude Code / Bedrock wiring; Sunday afternoon for writing + publishing.

### Rubric for the blog post (so it actually gets read)

- **Title:** direct, benefit-oriented. "I benchmarked Amazon Ergo in launch week" beats "Thoughts on Ergo."
- **First 2 sentences:** state the headline finding. "Ergo matched Claude Haiku 5.5 on 7 of 10 refactor tasks at 1/3 the cost, and beat it on 2 of them. Here's the data."
- **One chart:** cost-per-correct-answer across models, bar chart. Takes 10 min in Matplotlib.
- **One caveat section:** benchmarks are directional, not definitive. Quantization settings, prompt strategy, and benchmark design all move numbers.
- **One call to action:** repo link + an invitation ("try the same benchmark on your tasks, send me results").

---

## 4. Tool watch: notable updates this week {#4-tool-watch}

### Claude Code
- **v2.1.321+** on the stable channel. [Changelog](https://raw.githubusercontent.com/anthropics/claude-code/v2.1.321/CHANGELOG.md).
- Opus 5 remains default on Max / Team Premium plans; Opus 4.7 default on Pro.
- `/model` command now shows Bedrock-routed model IDs alongside Anthropic-direct IDs.
- Skills-over-MCP (public beta since Nov 24) means MCP servers can publish skills that appear as `server:skill` in the `/` menu.

### Simon Willison's `llm` CLI
- v0.37+: adds reasoning-trace recording, server-side tool-use support.
- Good "evaluation harness" scaffold for the weekend Ergo benchmark — can run a single prompt against N models with one command:
  ```bash
  llm "refactor this" -m ergo -m claude-5.5-haiku -m gpt-5.6-sol < file.py
  ```

### MCP ecosystem
- **MCP 2026-07-28 stateless spec** remains current.
- **FastMCP** still the fastest-growing MCP server framework for Python.
- **Skills over MCP**: watch which Tier-1 MCP server publishes the first production skill — candidates: GitHub, Linear, Notion, Slack, Sentry.

### Bedrock Gateway
- **Gated preview** since Dec 1. Per-user / per-group / per-role dollar budget enforcement + smart routing + non-Bedrock model support.
- **Request access via your AWS account team.** If you can get in, it's the single biggest cost-attribution upgrade for enterprise AI spend in 2026.

---

## 5. Prompting tip of the week: adaptive reasoning depth {#5-prompting-tip}

Based on this week's arXiv papers (see [`04`](./04-research-progress.md)), the single most under-used prompting pattern for cost-aware agentic work:

**Don't force-set reasoning depth for every task. Let the model decide.**

```
System prompt:
"For this task, first briefly assess whether the task is (a) simple
(single-step lookup / known pattern), (b) moderate (multi-step but
mechanical), or (c) complex (requires planning, search, or verification).
If (a) or (b), respond directly in one pass. If (c), think step-by-step
and verify each step.

Rationale: more reasoning does not reliably improve capability past a
task-dependent threshold. Over-reasoning on simple tasks wastes tokens
and sometimes degrades quality."
```

**Why it works.** The current research arc (PORA, "When Should Agents Think?", "Why Reasoning Fails to Plan") converges on: **reasoning return curve is concave-then-decreasing in task difficulty**. For most real production tasks (>60% in typical workloads), the model's first-pass answer is correct and additional reasoning adds cost without accuracy. The pattern above gets 85-90% of the accuracy of always-think-step-by-step at 30-50% of the token cost.

**Pair with** Claude Fable 5.2's native "effort levels" (configurable since Oct 2026, [`2026-10-14` §1](../2026-10-14/01-big-lab-moves.md)) — set effort to "low" by default, instruct the model to self-escalate for genuinely hard tasks.

---

## 6. Meta-note: calibrate your news intake for the week {#6-meta-note}

A reminder, since this is my job: **daily news skimming without weekend synthesis is noise.** Sunday evening, take 30 min to:

1. Reread the week's six daily editions (Dec 1-5).
2. Cross-check for threads continuing (ANT stock, Ergo adoption, Claude Code roadmap).
3. Update [`ACTIONS.md`](../ACTIONS.md) with this week's three top actions (likely: Ergo benchmark + Claude Code Bedrock + 5 FDE applications).
4. Update [`WATCHLIST.md`](../WATCHLIST.md) with two or three threads worth continuing.

**The daily edition is the inbox; the weekend review is the project plan.** If you only ever read dailies, you miss the thesis-level thread. If you only ever do weekend reviews, you miss the day-of-launch window.
