# Practical Skills & Tools — 2026-11-30

Six usable updates since Nov 14. Headline: **Claude Code 2.1.323–330** shipped **Code Mode** (Claude writes a JavaScript program that calls the tools, then executes it — turn count on long-tool-chain tasks collapses) and lifted the **`/loop` ceiling to 30 days**; **MCP** moved to a **6-month release cadence** with the 2026-07-28 stateless spec stable through mid-2027 and a **File Uploads WG** draft opened Nov 10; **LangChain 1.4.9 (Nov 4) + JS core 1.4 (Nov 11)** formalized **per-call HITL** as the recommended default via decision-driven middleware; **Simon Willison's `llm` 0.37 → 0.37.3** added an **OpenAI-compatible endpoints command** that makes self-hosted vLLM / Ollama / Together config a one-liner (plus a security fix — upgrade if on 0.37); the **"spec-driven + AGENTS.md + tests-first"** workflow has displaced vibe-coding as the production norm; and the **UK AISI Inspect** triad is now the de facto open-source eval framework. Thread: **MCP servers built on top of Skills** (not from scratch) is the new #1 portfolio artifact shape, given Anthropic's Nov 24 Skills-over-MCP beta.

Tags: `#claude-code #mcp #langchain #llm-cli #evals #agents-md`

---

## 1. Claude Code 2.1.323–330 — Code Mode (JS tool-calling), SubagentStop stabilized, /loop to 30 days {#1-claude-code-code-mode}

**What shipped (Nov 12 → Nov 20):**
- **v2.1.323 (Nov 12):** **Code Mode** as experimental opt-in. Instead of calling tools one-at-a-time, Claude writes a **JavaScript script** that calls the tools, then executes it. On long-tool-chain tasks (10+ tool calls per turn), turn count collapses dramatically.
- **v2.1.325 (Nov 13):** stricter default permission prompts for sandboxed commands + a zstd decoding security fix.
- **v2.1.326 (Nov 16):** Code Mode extended to **agent-teams**; team sessions start in Code Mode by default.
- **v2.1.330 (Nov 20):** `easel` built-in mod draws charts on request; **`/loop` and recurring scheduled tasks can now run up to 30 days** (prior cap was 7).
- Latest-tag sources conflict (2.1.327 vs 2.1.330 vs 2.1.332). The official changelog at `code.claude.com/docs/en/changelog` is the only ground-truth source.

**Sources:**
- [Claude Code changelog (official)](https://code.claude.com/docs/en/changelog) `[primary]`
- [Gradually.ai — Claude Code Nov 2026](https://www.gradually.ai/en/changelogs/claude-code/) `[aggregator]`
- [claudexia — Nov 2026 versions 2.1.317–2.1.326](https://claudexia.tech/blog/claude-code-novoe-v-noyabre-2026) `[aggregator]`

**Starter recipe (2 minutes):**
```bash
# turn Code Mode on in your project settings
claude --set-feature code-mode true

# try the before/after comparison on a repo task that touches 5+ tools
# e.g., "search for stale imports, open each file, suggest a fix,
#  run the test harness, write a report"
# count turns: tool-mode ~14 vs Code Mode ~2 on representative tasks
```

### Why it matters to you

- **Job lens:** **Code Mode + agent-teams is the first mainstream "write-code-that-uses-tools" paradigm on a hosted agent.** A 2-minute demo "same task, 14 turns in tool-mode vs 2 turns in Code Mode" is a strong FDE-interview talking point. Record it. Put the GIF in your README.
- **Startup lens:** The **`/loop` 30-day ceiling** makes **long-running autonomous routines a real product shape** — monitoring, drift detection, scheduled research. Things that previously needed cron + glue code are now one line of configuration. If you're building a startup, this unlocks a product class: **"scheduled-agent as a service"** for enterprise ops.
- **Insight:** Anthropic is shifting the agent primitive from **turn-by-turn tool calls** to **code sandboxes that call tools**. If OpenAI's Dots is persistent-agent-as-entity and Claude Code is agent-as-code-sandbox, the convergent pattern is clear — **prompt-for-prompt loops are being deprecated in a single quarter**.

→ Cross-link: [`01` §5 — Anthropic Skills-over-MCP](./01-big-lab-moves.md#5-anthropic-post-ipo-cluster) · [`03` §2 — MCP cadence](#2-mcp-cadence)

---

## 2. MCP moves to 6-month cadence; File Uploads WG opens; 2026-07-28 spec stable through mid-2027 {#2-mcp-cadence}

**What shipped (Nov 10 → Nov 11):**
- Current spec remains **2026-07-28** (stateless, MRTR-based). **No new revision since.**
- **Nov 11:** Modelcontextprotocol announced spec releases move to a **6-month cadence**. **Luca Chang** named release manager for the next cycle, joining Den Delimarsky and David Soria Parra.
- **Nov 10:** Draft **File Upload/Download extension** published — "rough extension definition... no reference implementation yet." First-mover opportunity.
- Adoption signal: one tracker estimates ~656M SDK downloads across npm + PyPI in the 30 days to mid-Nov (conflicts with a mid-2026 ~97M/month figure; methodologies differ). Either way, growth is monotonic.

**Sources:**
- [MCP release notes index — Nov 2026](https://releases.sh/modelcontextprotocol) `[primary]`
- [MCP blog](https://blog.modelcontextprotocol.io/) `[primary]`
- [mcpstepbystep — 2026-07-28 reset](https://mcpstepbystep.com/learn/the-2026-reset/) `[aggregator]`

### Why it matters to you

- **Job lens:** **2026-07-28 is stable through mid-2027.** Any MCP server you ship this quarter stays canonical for 6+ months — no spec-churn panic. Résumé signal: build on the **stateless spec explicitly** (MRTR for interactive flows), and mention you're tracking the File Uploads WG. That shows frontier-lab literacy.
- **Startup lens:** **File Uploads is the last big missing piece for "MCP as a universal integration surface."** Build a reference implementation now — being first-to-ship when the extension finalizes is a **free distribution channel**. Pair with a Skill (per Anthropic Nov 24 Skills-over-MCP beta) and you get the marketplace surface too.
- **Insight:** **Six-month cadence = MCP has entered its boring and winning phase.** Stop chasing spec churn; invest in eval harnesses + server reliability + Skill distribution. The companies that will own MCP are the ones that treat the spec as settled.

→ Cross-link: [`01` §5 — Anthropic Skills-over-MCP](./01-big-lab-moves.md#5-anthropic-post-ipo-cluster) · [`03` §1 — Claude Code Code Mode](#1-claude-code-code-mode)

---

## 3. LangChain 1.4.9 + decision-driven middleware + per-call HITL mode {#3-langchain-1-4-9}

**What shipped (Nov 4 → Nov 19):**
- **Python 1.4.9 (Nov 4):** "Standardize model refusal content blocks" — refusals surface as first-class content blocks across providers.
- **JS core 1.4 + langchain 1.6.5 (Nov 11):** Introduced **decision models** and **decision-driven middleware**. `interruptOn: { tool: true }` now triggers decisions on every tool call, including `respond`, in both global and per-call modes.
- **Per-call HITL mode** is now recommended for new agents and will become the default in the next major release.
- **Nov 18–19 patch cluster:** `langchain-core==1.8.4`, `langchain-anthropic 1.7.12`, `langchain-openai 1.8.3`. Standard dependency-bump hygiene.
- JS and Python versions are on different tracks — do not try to align.

**Sources:**
- [LangChain JS changelog](https://docs.langchain.com/oss/javascript/releases/changelog.md) `[primary]`
- [LangChain Python changelog](https://docs.langchain.com/oss/python/releases/changelog/index.html) `[primary]`
- [Releasebot — LangChain aggregated feed](https://releasebot.io/updates/langchain-ai/langchain) `[aggregator]`

**Snippet for your agent:**
```typescript
import { createAgent, interruptOn } from "langchain";

const agent = createAgent({
  llm: "claude-fable-5-2",
  tools: [sendEmail, writeToDb, scheduleWakeup],
  middleware: [
    interruptOn({ tool: true }),  // per-call HITL on *every* tool
  ],
});
```

### Why it matters to you

- **Job lens:** **Per-call HITL is the single pattern that separates "demo agent" from "enterprise-shippable agent."** Wire `interruptOn: { tool: true }` into your portfolio MCP server + agent, document it in the README — direct FDE-interview talking point. The Sierra / Decagon / Harvey / LangChain hiring pools all ask about HITL design patterns on-site.
- **Startup lens:** **Standardized refusal content blocks = eval-tooling startups can finally measure refusal rate across providers with one query.** Smaller moat for bespoke eval stacks. If your startup is in generic eval, pivot to vertical eval or multi-provider cost arbitrage.
- **Insight:** LangChain's bet is "the glue is control-plane, not models." With the $300M CapitalG round they will double down on LangSmith governance + guardrails — if you're building on LangChain, **your dependency risk drops materially**. This is a green light for the user's Anthropic-first bet to pair with LangChain as the orchestration surface.

→ Cross-link: [`02` §2 — LangChain $300M](./02-new-emerging.md#2-langchain-300m) · [`01` §2 — GPT-6.2 routing](./01-big-lab-moves.md#2-gpt-6-2-astra-sol)

---

## 4. `llm` CLI 0.37 → 0.37.3 — OpenAI-compatible endpoint config + security patch {#4-llm-cli-0-37}

**What shipped:**
- **0.37 (Nov 2):** Two months of accumulated work. Adds `gpt-6.1-sol` and `gpt-6.1-terra` models. New command (unnamed in release notes but confirmed by secondary writeups) makes **configuring additional models that use OpenAI-compatible endpoints** a one-liner — big QOL for self-hosted vLLM / Ollama / Together / Kimi API setups.
- **0.37.2 (Nov 11):** **Security patch** for two advisories reported by an outside researcher. **Upgrade immediately if you're on 0.37.**
- **0.37.3 (Nov 16):** Homebrew packaging fix.
- Pipe patterns confirmed still working: `git log | llm` and `cat spec.md | llm -s "Review this against our style guide"` remain the canonical tight-loop workflows.

**Sources:**
- [simonwillison.net — LLM 0.37](https://simonwillison.net/2026/Nov/2/llm/) `[primary]`
- [simonwillison.net — LLM 0.37.2 (security)](https://simonwillison.net/2026/Nov/11/llm/) `[primary]`
- [simonwillison.net — LLM 0.37.3](https://simonwillison.net/2026/Nov/16/llm/) `[primary]`

### Why it matters to you

- **Job lens:** `llm` is the **shell-native portfolio tool** — every senior dev checking a résumé with "built CLI tools that pipe into `llm`" will click. Pair with 1 MCP server + 1 Skill that publishes itself as MCP (per Anthropic Nov 24) and you have a clean 3-artifact Anthropic-first portfolio.
- **Startup lens:** The new endpoints command **lowers the switching cost from OpenAI to self-hosted / open-weight** by another notch. Wrapper startups: your users can now swap you out in 10 seconds. **Price per token below 2× API cost is no longer survivable.** Pricing has to lean on workflow lock-in, not token margin.
- **Insight:** `llm`'s cumulative success (2M+ installs) validates **"CLI-first + plugin ecosystem"** as a viable AI product shape. Direct model for MCP server authors who want distribution — ship a CLI binary that wraps your MCP server + documents install in 1 line.

→ Cross-link: [`03` §2 — MCP File Uploads WG](#2-mcp-cadence)

---

## 5. Spec-driven + AGENTS.md + tests-first is now the mainstream vibe-coding pattern {#5-spec-driven-agents-md}

**What's hardened (Nov 2026 consensus):**
- Multiple independent guides in Nov converge on the same workflow: **(1) high-level spec → (2) technical spec → (3) step-by-step execution plan**, human-reviewed, before the agent writes a line of code.
- **AGENTS.md** (sibling to CLAUDE.md) is now a widely-recommended project file holding install / build steps, test commands, style rules, guardrails. Read by **Codex, Cursor, Claude Code, Zed**.
- **Tests-first pattern formalized:** human writes failing test → agent iterates → CI gates on red-green. Human reviews acceptance criteria so the agent doesn't write tests that validate wrong behavior.
- **Security tail risk:** Georgia Tech tracked **35 CVEs in March 2026** linked to AI coding tools (up from 6 in Jan). Still growing.
- Karpathy's **"vibe coding for weekend projects, spec-driven for production"** framing is the default industry position.

**Sources:**
- [Thoughtworks — Beyond vibe coding](https://www.thoughtworks.com/en-in/insights/blog/generative-ai/beyond-vibe-coding-the-five-building-blocks-of-aI-native-engineering) `[analysis]`
- [The New Stack — From chaotic vibes to AI-first engineering](https://thenewstack.io/from-chaotic-vibes-to-real-velocity-with-ai-first-engineering/) `[secondary]`
- [Nanonets — Vibe coding best practices (Claude Code habits)](https://nanonets.com/blog/vibe-coding-best-practices-claude-code/) `[analysis]`
- [Augment Code — Vibe vs spec-driven](https://www.augmentcode.com/guides/vibe-coding-vs-spec-driven-development) `[secondary]`

**AGENTS.md starter (copy into your repo root):**
```markdown
# AGENTS.md

## Setup
- `pnpm install`
- requires node ≥ 20 and uv ≥ 0.4

## Build & test
- `pnpm build` → dist/
- `pnpm test` (must stay green on main)

## Style
- biome.json for TS; ruff for Python
- no comments that explain WHAT; only WHY

## Guardrails (hard)
- never write to .env or secrets/
- never run `rm -rf` outside /tmp
- interrupt on every tool call via LangChain interruptOn
```

### Why it matters to you

- **Job lens:** **Résumés with "specification-driven agentic development + AGENTS.md" land in the FDE pile.** "I vibe-coded a prototype" lands in the intern pile. Rewrite your project READMEs this weekend to **lead with the spec-doc link**, drop the "built in an afternoon with Cursor" copy.
- **Startup lens:** If you're building dev tools, **AGENTS.md is a distribution surface**: ship your tool with a one-line AGENTS.md snippet users paste into their repo. 2026 equivalent of a Chrome extension install.
- **Insight:** **Vibe-coding is dead for production code only 10 months after being coined.** Lesson: **AI-workflow trends compress**. Don't invest more than a quarter in any one "style" — invest in substrates (eval harnesses, HITL middleware, test corpora) that outlive the style.

→ Cross-link: [`03` §3 — LangChain per-call HITL](#3-langchain-1-4-9) · [`03` §6 — Inspect eval triad](#6-inspect-eval-triad)

---

## 6. Inspect AI + Inspect Evals + Inspect Harbor — the open eval triad hardens {#6-inspect-eval-triad}

**What's current (Nov 2026):**
- **Inspect AI** (UK AISI) is the de facto open-source LLM eval framework. Python-installable; supports agent sandboxing, Agent API, Agent Bridge for running AutoGen or LangChain agents **inside** Inspect. Adopted internally by multiple frontier labs per secondary sources.
- **Inspect Evals** (community repo): includes **AgentBench**, **CORE-Bench**, **SWE-Lancer** (freelance SWE tasks from Upwork, $1M total payouts). Each runnable with one `inspect eval` command.
- **Inspect Harbor** (separate pkg) runs **Terminal-Bench 2.0** and **SWE-Bench Pro** — the benchmarks where the frontier is actually moving. SWE-Bench Verified has saturated (top scores mid-90s; aggregators mark it frozen).
- Vendor-reported SWE-Bench Pro leader: **Claude Opus 5.5 at 89.9%** (Morph tracker — vendor claim, treat as unverified standardized).

**Sources:**
- [Inspect AI (UK AISI)](https://inspect.aisi.org.uk) `[primary]`
- [UK AISI blog — Inspect Evals](https://www.aisi.gov.uk/blog/inspect-evals) `[primary]`
- [Morph — SWE-Bench Pro leaderboard Nov 2026](https://www.morphllm.com/swe-bench-pro) `[aggregator]`

**Five-case starter harness:**
```python
from inspect_ai import eval, task
from inspect_ai.dataset import Sample
from inspect_ai.solver import generate

@task
def my_portfolio_task():
    return task(
        dataset=[
            Sample(input="Refactor this 300-LOC file for readability", target="pass tests + reduce cyclomatic"),
            Sample(input="Find a race condition in this async handler", target="identify + patch"),
            Sample(input="Write the failing test first, then implement", target="test red → green"),
            Sample(input="Call the MCP file-system tool to find stale imports", target="completes in <5 turns"),
            Sample(input="Keep context under 272K; summarize when over", target="never exceeds 272K"),
        ],
        solver=generate(),
        scorer="match",
    )

# inspect eval my_portfolio_task.py --model anthropic/claude-fable-5-2
```

### Why it matters to you

- **Job lens:** **"Built an eval harness with Inspect + 5 test cases for my MCP server"** beats "ran it in a loop and it worked." Eval design is **explicitly on the 2026 re-pricing-up list** from the Nov 14 edition and continues up.
- **Startup lens:** Observability startups (Braintrust, Arize, LangSmith) all have to integrate with Inspect or lose the open-source moat. If you're starting an eval tool now, **build on Inspect primitives, don't re-invent them**.
- **Insight:** **SWE-Bench Verified saturating = benchmarks are consumables, not landmarks.** The new skill is **designing a *new* benchmark that pins your actual problem**, not picking from the shelf. For the user: the weekend-artifact play is to design a 5-case Inspect eval that pins *your* vertical — that becomes your interview-room centerpiece.

→ Cross-link: [`04` §3 — SWE-bench successor cluster](./04-research-progress.md#3-swe-bench-cluster) · [`03` §5 — spec-driven workflow](#5-spec-driven-agents-md)
