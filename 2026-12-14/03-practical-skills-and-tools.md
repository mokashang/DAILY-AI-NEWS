# 03 — Practical Skills & Tools (2026-12-14)

**Three practical items this week, each actionable in a single sitting.** (1) Spin up Nemotron-Cascade 2 on a free GPU, run it against Claude Haiku 5.5 on three coding prompts, push to GitHub by Sunday — **the single highest-ROI resume artifact of December 2026**. (2) Audit your Gemini-4-cached workloads before the Jan 12, 2027 TTL-floor change. (3) Design a resumable-state checkpoint harness for 24-hour-persistent-mode agents — the GPT-6.3 Astra interview-screen question you'll face in January.

---

## 1. Nemotron-Cascade 2 three-prompt bench — this weekend's portfolio artifact {#1-nemotron-cascade-2}

**What to ship.** A one-page write-up + a GitHub repo containing:

1. A Colab / Modal / fly.io / RunPod notebook or script that spins up **Nemotron-Cascade 2 (30B MoE, 3B active params)** and **Claude Haiku 5.5** behind a common `OpenAI`-compatible interface.
2. **Three coding prompts** of your choice (recommended: one Python data-structure, one SQL query optimization, one bash pipeline). Each prompt run against both models.
3. A **comparison table**: latency (p50 / p95), tokens-per-second, correctness (manually scored 0–3), cost per request.
4. A **two-paragraph README** explaining (a) why Nemotron-Cascade matters (NeurIPS 2026 Best Paper, 14B beats DeepSeek-R1 671B), (b) why your three prompts are representative.

**Why Nemotron-Cascade 2 specifically.**
- Open-weight, Apache-2.0-licensed (confirmed in the research page footer).
- **30B MoE architecture with only 3B active params** — fits on consumer-grade GPU hardware (24GB VRAM) or free-tier Colab.
- **Direct descendant of the Dec-8 NeurIPS 2026 Best Paper winner** ([arXiv 2512.13607](https://arxiv.org/abs/2512.13607v1)).
- Trained with **Cascade RL + multi-domain on-policy distillation** — the NeurIPS-winning recipe. [NVIDIA Research — "Nemotron-Cascade 2: Post-Training LLMs with Cascade RL and Multi-Domain On-Policy Distillation"](https://research.nvidia.com/labs/nemotron/nemotron-cascade-2) `[primary]`
- **Headline result from the paper:** 14B beats DeepSeek-R1-0528 (671B) on LCB v5/v6/Pro coding benchmarks. (Note: this is the Nemotron-Cascade *1* result; Nemotron-Cascade 2 at 30B MoE is the production heir.)

**The 3-hour checklist.**
- **0–30 min.** Clone the model weights. `huggingface-cli download nvidia/Nemotron-Cascade-2-30B-A3B --local-dir ./nc2`
- **30–60 min.** Spin up on vLLM or SGLang. (vLLM has better MoE routing; SGLang is faster at startup.) `vllm serve ./nc2 --port 8000 --tensor-parallel-size 1`
- **60–90 min.** Wire a common OpenAI-compatible client. Run three prompts against both Nemotron-Cascade 2 and Claude Haiku 5.5 via Anthropic's API. Record responses.
- **90–150 min.** Write a 50-line Python scorer (regex-based + manual review) for correctness. Measure latency + tokens-per-second.
- **150–180 min.** Write README + push to GitHub. Tweet the result with a screenshot.

**Prompt templates (pick 3).**
```
(1) "Write a Python function to find the longest palindromic substring in O(n) using Manacher's algorithm. Include tests."
(2) "Given a PostgreSQL query that joins 5 tables with WHERE on an unindexed TEXT column, rewrite for performance. Explain each change."
(3) "Write a bash one-liner that finds every file modified in the last 24h larger than 1MB and groups them by the first path component."
```

**Why this specifically is the Dec 2026 highest-ROI artifact.**
- **Timeliness.** Dec 8 NeurIPS announcement + Dec 11 Nemotron-Cascade 2 release. If you ship by Dec 21, you're the first 5% of candidates with this on a resume. By Jan 15, it's a common bullet.
- **Precision of signal.** The artifact proves: (a) you track frontier research in real time, (b) you can stand up a frontier open-weight model on infra, (c) you can design a fair comparison harness, (d) you know Claude's API ecosystem. **Four screening filters cleared in one artifact.**
- **Specific recruiter traction.** NVIDIA, Databricks, Snowflake, HuggingFace, and every Big-4 AI practice has an active hiring filter for "can run and evaluate open-weight models in production." This artifact hits that filter cleanly.

**Gotchas.**
- **MoE routing on a single GPU** can be slow; if latency is an issue, try `--tensor-parallel-size 2` on a 2×24GB node.
- **Claude Haiku 5.5** is the right comparison tier (price parity + speed parity); don't compare against Opus — that's not the apples-to-apples target.
- **Correctness scoring** must be manual + reproducible; don't just use LLM-as-judge (reviewers will catch that).

→ Track the artifact in [`ME.md`](../ME.md) active-portfolio checklist.

---

## 2. Gemini 4 caching audit — before Jan 12, 2027 {#2-gemini-caching-change}

**What's changing.** On **Jan 12, 2027**, Gemini 4 caching gets a **5-minute minimum TTL for discounted reads**. [Google Developer release note (Dec 11)](https://releasebot.io/updates/google/gemini-api) `[aggregator, pointing at Google's own changelog]`

**What this means in practice.** Today, you can cache a 100K-token document for 60 seconds, read it back many times, and pay the discounted cache-read rate. After Jan 12, you have to **cache for at least 5 minutes** to qualify for the discounted rate. **If your agent refreshes context every 30 seconds** (e.g., a real-time dashboard context layer), **your effective per-request cost becomes 10× higher after Jan 12** because you pay the full input-token rate on every call.

**The 20-minute audit.**
1. **Grep your codebase** for `cachedContent` / `ttl` / `cache_control` / `cachedToken` references in Gemini API calls.
2. For each one, check the TTL parameter. If less than `PT5M`, note it.
3. For each one found, decide: **(a)** bump the TTL to `PT5M` — accept the slightly longer cache window, or **(b)** drop the cache entirely and pay full input-token rate — if the context won't survive 5 minutes anyway, or **(c)** cache at 5 minutes and rely on the version-mismatch key to invalidate — if the context changes within 5 minutes but you can tolerate stale reads.
4. Note the decision + reasoning in a one-paragraph decision log.

**The pattern recognition.** Gemini + Anthropic + OpenAI all have **slightly different caching semantics** that change on 90-day cycles. Building an **abstraction layer that normalizes caching behavior across the three major lab APIs** is a one-weekend project that pays off every quarter. **This is a real portfolio artifact**: a 400-line Python library that takes `cache_strategy: "aggressive" | "balanced" | "none"` and translates to the correct per-vendor cache parameters. Call it `multi-cache` and push to PyPI.

**Why it matters — three lenses.**

- **Job.** **Cost-aware agent design** is a top-3 question in frontier-lab FDE screens. Being able to say "I built a 400-line abstraction layer that normalizes caching across Gemini, Claude, and OpenAI and shipped it to PyPI" is a conversation that passes the second screen at Anthropic + OpenAI + NVIDIA. **This is an under-indexed resume artifact category** — most candidates focus on model-capability artifacts (RAG, fine-tuning), not cost-infra artifacts.
- **Startup.** **Pre-Jan-12 is the window to pitch "AI spend visibility" verticals.** The vendor pricing changes are the forcing function for AI-cost-visibility SaaS adoption. **Vantage for LLMs** (if it existed) would have a specific sales pitch this week: "Gemini is changing the cache rules Jan 12; you need to audit before then or lose 10× on your real-time context pipelines." Build this pitch deck in 30 minutes if you're seeding a Vantage-for-AI company.
- **Insight.** **Caching semantics is where frontier labs will differentiate (and lock customers in) in 2027.** The 5-minute floor is Google's first real **anti-competitive-caching move** — it discourages the "write once / read many times at short refresh cadence" pattern that benefited real-time dashboards. **Watch Anthropic's response in Jan–Feb**; a differentiated Claude-caching SKU ("sub-minute cache floor") would be a direct counter-move.

---

## 3. 24-hour persistent-mode agents — the GPT-6.3 Astra resumable-state harness {#3-persistent-mode-harness}

**What's new.** GPT-6.3 Astra's **persistent mode** lets a single API request spend hours (and sometimes over 24 hours) on one task. [VentureBeat (Dec 11)](https://venturebeat.com/ai/openai-launches-gpt-6-3-astra-with-native-audio-video-perception-and-24-hour-persistent-mode) `[secondary]` This is **a new primitive**. The old primitive was "request-response-inside-a-few-minutes-timeout."

**The interview question you'll get in Q1 2027.** *"Design a checkpoint harness for a 24-hour-persistent-mode agent. What happens when the client loses network at hour 8? What happens when the server restarts at hour 12? How do you make the agent's downstream side-effects idempotent?"*

**The right answer sketch (memorize for the first screen).**

1. **Resumable state via server-sent events (SSE).** Open an SSE channel to the model's persistent-mode endpoint; **buffer the last 5 seconds of events on the client**; on disconnection, reconnect with `Last-Event-ID` header so the model re-sends the buffered events.
2. **Checkpoint-on-side-effect.** Every time the agent calls a tool that has a side-effect (writes to DB, sends email, API call), **persist the (checkpoint_id, tool_call_id, result) tuple to durable storage** *before* returning to the model. On server restart, replay the checkpoint log to reconstruct the agent state.
3. **Idempotency layer at the tool-call layer.** Every tool call carries an **idempotency key** (deterministic hash of arguments). The tool server deduplicates against a 24-hour TTL. This makes "retry this tool call" safe whether the original succeeded, failed, or is still pending.
4. **Progress narration to a second channel.** Every ~60 seconds, the agent emits a `progress` event with (current_step, total_steps_estimated, confidence). The client aggregates these to a progress bar. **This is the user-trust layer**: a 24-hour job that silently works is operationally unusable; a 24-hour job with a progress log is production-viable.
5. **Timeout + cost circuit-breakers.** If `elapsed > wall_clock_cap` OR `cost_accumulated > budget_cap` OR `event_rate < min_rate`, terminate the request + persist the last checkpoint. The user's UI exposes "resume from checkpoint" as a button.

**The two under-indexed answers (these impress senior interviewers).**
- **Blast-radius staging.** For destructive side-effects (DELETE, DROP, send-irreversible-email), **the agent requests human approval via a second channel + waits with a 24-hour expiration.** The expiration prevents a 48-hour-hung agent from blasting "approved" actions when the human finally responds. This is the right primitive for "AI agent with destructive production access."
- **State as a graph, not a list.** The agent's intermediate state is a **DAG**, not a tape. On resume, the agent replays non-side-effected steps in parallel (branches of the DAG that are not causally linked). This is a 2–10× resume-time speedup for long jobs.

**Why it matters — three lenses.**

- **Job.** **Persistent-mode agent design is the Q1 2027 interview-screen topic.** The resumable-state harness answer above is good for 15–25 minutes of a 45-minute system-design interview. **Memorize the 5-point sketch + the 2 under-indexed answers** this week. This is specifically the interview topic that distinguishes "wrapper-SKU engineer" from "genuine agent engineer" in frontier-lab hiring.
- **Startup.** **The "agent checkpoint-and-resume" primitive is a seed-stage opportunity.** Nobody has shipped **"Temporal.io but for AI agents"** as a dedicated product yet (Temporal itself is a general-purpose workflow engine, not specifically AI-agent-aware). A seed-stage product that handles checkpoint + resume + idempotency + blast-radius-staging as a first-class AI-agent primitive is a $1B category opportunity. **The specific hook** is the OAuth-flow equivalent for AI agent destructive actions — "AgentAuth" in the colloquial sense.
- **Insight.** **24-hour autonomous mode changes the error-mode landscape for AI agents.** The dominant failure mode for a 30-second LLM call is a wrong answer. The dominant failure mode for a 24-hour agent is **drift**: the agent gets distracted, loses the thread, re-interprets the task. **The engineering primitives for 2027 are drift-detection + checkpoint-and-resume + blast-radius-staging + progress-narration — not "better prompts."** The best book to read on this: **A Philosophy of Software Design** (Ousterhout) + any Temporal documentation. Treat the agent as a long-running distributed system, not a model call.

---

*Worth re-reading from recent editions:*
- [`2026-11-14 §03`](../2026-11-14/03-practical-skills-and-tools.md) — Claude Code 2.1.318 hot-reload skills + `/plan` + SubagentStop hooks. Context for the resumable-state harness.
- [`2026-12-02 §03`](../2026-12-02/03-practical-skills-and-tools.md) — AWS Bedrock cost-header logger. Context for the cost-circuit-breaker checklist.
- [`2026-09-10 §03`](../2026-09-10/03-practical-skills-and-tools.md) — the 30-line router shim + 5-case eval. Baseline for the three-prompt bench pattern.
