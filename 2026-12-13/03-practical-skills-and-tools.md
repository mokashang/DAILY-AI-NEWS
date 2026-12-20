# 03 — Practical Skills & Tools (2026-12-13)

**One primitive to learn this week: async tools.** It shipped Tue; you have 48 hours to be ahead of the pack. Second priority: wire Claude Duet into one personal workflow. Third: forward the Dec 7 Bedrock cost-logger to v0.2.

---

## 1. Async tools in the Claude Messages API — the migration playbook {#1-async-tools}

**The feature (Dec 9).** The agent keeps generating while a long tool runs in the background; your app tracks a `tool_use_id`, holds the pending call, and returns an `async_tool_result` when the tool finishes. [Anthropic — "Keep agents working while they wait for tools"](https://www.claude.com/resources/articles/async-tools) `[primary]` · [Unite.ai](https://www.unite.ai/anthropic-makes-async-tools-generally-available-in-the-messages-api/) `[secondary]`

**When to migrate.** A tool call is a good async candidate when **expected wall-clock latency > 5 seconds** AND the agent has other work it could do in the meantime. Common candidates:
- Web search (Exa, Tavily, SerpAPI): 2–15 seconds typical.
- SQL query against a non-cached warehouse (BigQuery, Snowflake, Redshift): 5–60 seconds.
- PDF parse + extract (especially multi-hundred-page docs): 10–120 seconds.
- Image generation or editing: 5–30 seconds.
- External API calls with network cold-start (Lambda, serverless): 1–10 seconds.

**When NOT to migrate.**
- Sub-second tools (file reads, local shell commands): the overhead isn't worth it.
- Tools whose result is on the critical path for the next generation step (the agent has nothing else to do).
- Tools where the agent's current generation is near-completion anyway.

### The 60-minute migration pattern

Assume you have a working sync-mode Claude Messages agent that calls `exa.search(query)`. The sync pattern:

```python
# BEFORE: synchronous
tool_result = exa.search(query)  # blocks for 5-15 seconds
messages.append({"role": "user", "content": [{"type": "tool_result", "tool_use_id": tool_use_id, "content": tool_result}]})
response = claude.messages.create(model="claude-opus-4-8", messages=messages, tools=tools)
```

The async pattern:

```python
# AFTER: async
pending_call = pool.submit(exa.search, query)  # returns immediately
# agent continues generating via streaming; may make other tool calls
# ...
# when pending_call is ready, submit the async_tool_result
tool_result = pending_call.result()
messages.append({
    "role": "user",
    "content": [{
        "type": "async_tool_result",
        "tool_use_id": tool_use_id,
        "content": tool_result,
    }]
})
response = claude.messages.create(model="claude-opus-4-8", messages=messages, tools=tools, async_tools=True)
```

**The three gotchas.**
1. **Model gate.** Must use **Opus 4.8 or newer**. Check `model="claude-opus-4-8"` or later. Haiku 5.5 and Sonnet-tier models **do not yet support async tools** as of Dec 13.
2. **ID management.** The `tool_use_id` is your handle to the pending call. **Persist it in your app's state machine** (Redis / SQLite / in-memory keyed by conversation). Lose it and you can't reconcile the async result when it comes back.
3. **Out-of-order returns.** If the agent kicks off two async tools, they may return in any order. Your app must handle this. Pattern: a dict keyed by `tool_use_id` → `pending_future`, polled or callback-triggered.

**Hyperscaler variance.**
- **Anthropic Developer Platform (claude.ai + API):** GA.
- **Amazon Bedrock Messages API:** GA.
- **Google Cloud (Google-managed Claude):** GA in the Messages API; **not yet in Google-managed agent primitive**.
- **Microsoft Foundry:** GA in Messages API; **not yet in Foundry agent primitive**.
- **Claude Managed Agents (Anthropic-native):** Public beta. Turn on per-session with `async_tools=True` at session create.

**Why it matters — three lenses.**

- **Job.** **This primitive is 5 days old.** The resume line **"Shipped the week async-tools went GA — reduced p99 agent turn-time by X%"** is, right now, something **every recruiter at Anthropic / OpenAI / Sierra / Decagon / Glean / Harvey / Mercor will ask about in Q1 2027.** Nobody has migrated yet — you have a 1–2 week window to be meaningfully ahead.
- **Startup.** **If your startup's agent product is tool-heavy** (research agents, SQL-agent-over-warehouse, document-processing agents), **async-tools is a competitive weapon this week**. Your p99 latency vs non-async competitors drops materially. This is a visible UX difference; ship by Dec 20.
- **Insight.** **The orchestration boundary is moving outward**, from model to app. The industry arc: agent loop logic was first inside the model (chain-of-thought), then outside the model (ReAct patterns), now outside the API itself (app-owned async orchestration). **The job description for "AI engineer" in 2027 looks less like "prompt engineer" and more like "distributed-systems engineer whose distributed system happens to include a frontier model."**

---

## 2. Wire Claude Duet into one personal workflow — a Sunday afternoon exercise {#2-duet-personal}

**The context (Dec 10 GA, see [`01` §4](./01-big-lab-moves.md#4-claude-duet-ga)).** Claude Duet is a proactive agent — it watches, it messages you first. 15K marketplace connectors + remote browser as fallback. Available on Pro / Max / Ultra / Team.

**The exercise.** In the next 60 minutes, teach Duet one specific **"wake-me-up" condition** tied to your goals from [`ME.md`](../ME.md).

### Suggested conditions (pick one)

**For the startup lane:**
- *Wake me if any ex-Anthropic employee posts a "new role" / "started a new position" update on LinkedIn.* Connector: LinkedIn (via remote browser if not direct). Watch: 24h cycle. Message frequency: at most 1/day.
- *Wake me if TechCrunch, VentureBeat, or The Information publishes an AI-funding article with ">$500M" or "unicorn."* Connectors: TechCrunch RSS + remote browser for paywalled. Cycle: 2h.
- *Wake me when Mercor or Sierra posts a new engineering role.* Connectors: Greenhouse (direct). Cycle: 6h.

**For the job-hunt lane:**
- *Wake me when Anthropic, OpenAI, or Glean post any role with "Forward Deployed" or "Solutions" or "Integration" in the title.* Connectors: Greenhouse (direct, both). Cycle: 12h.
- *Wake me when a role I've applied to transitions status (viewed, screened, rejected).* Connectors: Gmail (direct). Cycle: 3h.

**For the research / learning lane:**
- *Wake me when arXiv publishes a new cs.AI paper with "planning" OR "agents" OR "RL" in the title from a Claude / OpenAI / DeepMind affiliated author.* Connectors: arXiv RSS (direct). Cycle: 24h.
- *Wake me when Simon Willison posts anything tagged #claude-code or #agents.* Connectors: RSS. Cycle: 6h.

### The "don't become notification spam" rule

Duet asks you at setup for a **daily budget of interruptions** (e.g., 3/day). Start at **3/day max**. If you're getting pinged more, your condition is too loose — tighten it. **The whole point of Duet over an RSS reader is that it only pings when the signal clears a learned threshold.**

### Portfolio artifact (optional, 90 minutes extra)

Publish a **"my Claude Duet policies" GitHub repo** with:
- Your 3–5 named Duet policies (YAML or Markdown description).
- The interrupt-rate data over a week (Duet tells you this in its settings panel).
- A 500-word reflection on which policies converged to useful vs. which were spam.

**Why.** **This artifact doesn't exist anywhere on the internet right now** — Duet GA'd 3 days ago. First-mover claim on "proactive agent policy design" as a public body of work. **Expect hiring managers at Anthropic Applied, Sierra's agent team, and any proactive-AI startup to RSS this repo once a few of them exist.**

---

## 3. Follow up on [`2026-12-02`](../2026-12-02/03-practical-skills-and-tools.md) — v0.2 of the Bedrock cost-header logger {#3-bedrock-logger-v2}

The Dec 7 exercise was to write a 60-line Python logger that captures Bedrock cost + token response headers. **This week, extend it to capture async-tool metadata.**

### What to add

The async-tools response adds a new header class:
- `x-amzn-bedrock-async-wait-ms` — total wall-clock the agent spent waiting on async tool returns (Bedrock-specific, per [Anthropic blog](https://claude.com/blog/async-tools) analog behavior; for raw Messages API, same signal is in the response metadata).
- `x-amzn-bedrock-async-tool-count` — number of async tools kicked off this turn.
- `x-amzn-bedrock-agent-wall-ms` — total wall-clock of the agent turn.

**The useful derived metric: agent-utilization.** `agent-utilization = (agent-wall-ms - async-wait-ms) / agent-wall-ms`. At 100%, the agent is always doing something (either generating or waiting on async tools in parallel). At 50%, half the turn is waiting.

### The v0.2 features

- Add a `--async-stats` CLI flag that prints utilization distribution per IAM role.
- Add a `--p99-latency` flag that reports p99 turn wall-clock pre- vs post-migration.
- Add a README section titled **"Why async-tools matters for cost accounting"**: the point is that **async-tools doesn't reduce *your* bill (you pay for the model time either way)**, but it reduces the **wall-clock you charge your customer** — so for usage-priced products, async-tools is **pure margin** unlocked. Write the 200 words.

### Portfolio artifact

The artifact that gets a Q1 FDE screen: **"I wrote a 90-line Bedrock cost + utilization logger the week async-tools went GA; here's the p99 drop for our async-migrated pipeline."** Push to your GitHub by **Wednesday Dec 16**.

---

## 4. The this-week action checklist (3 artifacts, 4–6 hours total) {#4-ship-this-week}

- [ ] **Sunday afternoon (today, 90 min):** Migrate one tool call in your Managed Agent from sync → async per §1. Verify end-to-end with a timed test.
- [ ] **Sunday evening (today, 45 min):** Wire Claude Duet to one personal workflow per §2. Set interruption budget to 3/day. Let it run.
- [ ] **Monday–Tuesday (combined 90 min):** Fork the Dec 7 Bedrock logger; add async-tools metadata capture; publish v0.2 per §3.
- [ ] **Wednesday evening (45 min):** Write the 200-word "async-tools-as-margin" blog-post draft. Publish on your personal site Thursday AM.
- [ ] **Friday (30 min):** Screenshot the week's Duet interrupt log. Add to the Duet policy repo per §2. Reflect: which policies worked?

**Total:** ~5–6 hours of focused work. Output: **three new resume-grade artifacts** in the one week that async-tools was GA'd and Duet went mainstream. **Timing is the compounding advantage here — the value of these artifacts decays by ~30% per week as more people ship their own.**

---

## 5. Standing recommendations (carry-forward from [`2026-12-02`](../2026-12-02/03-practical-skills-and-tools.md)) {#5-carryforward}

- **Claude Code 2.1.33x** stays pinned; async-tools support in Claude Code itself is **not yet shipped** per Anthropic's blog scope. Expected mid-Q1. Watch the [Claude Code changelog](https://code.claude.com/docs/en/changelog.md).
- **Simon Willison's three inflection points frame ([`2026-12-02` §2](../2026-12-02/03-practical-skills-and-tools.md#2-inflection-points))** adds a fourth candidate this week: **proactive agent as a mainstream product** (Duet GA). The on-prem (c), the agent-harness (b), the multi-day autonomy (a), and now the proactive-agent (d). **Pair with async-tools (which makes multi-day agents actually fast) and this is the 2027 story the industry writes from here.**
- **Bedrock Gateway + Managed Agents + Claude Code on Bedrock** remain the FDE / Deployment / Integration-Engineer portfolio stack for F500 pilots. Add **async-tools support (coming)** to your talking points when it lands.
