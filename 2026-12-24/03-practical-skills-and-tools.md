# 03 — Practical Skills & Tools (2026-12-24)

Three shippable plays for the week. Two are small enough to finish today; the third is a weekend artifact.

---

## 1. NVIDIA NOCA — "guardrails outside the model" as an open-source primitive {#1-nvidia-noca}

**What it is.** **NOCA (NVIDIA-labs Open Computer Agent)** is an **Apache-2.0 open-source toolkit** for running LLM-driven computer-use agents with **deterministic, host-side guardrails**. The design slogan: **the model proposes actions, code outside the model decides whether they run.** [NVIDIA Research — "Five Controls That Help Keep Computer-Use Agents Within Scope"](https://research.nvidia.com/ai-security/five-controls-help-keep-computer-use-agents-within-scope) `[primary]` · [AlphaSignal — "NVIDIA's Open-Source NOCA Locks Down AI Agents Hitting 88% on OSWorld"](https://alphasignal.ai/news/nvidia-s-open-source-noca-locks-down-ai-agents-hitting-88-on-osworld) `[secondary]` · [Super Power Daily — "NVIDIA releases NOCA to put computer-use agent controls outside the model"](https://superpowerdaily.com/posts/nvidia-releases-noca-to-put-computer-use-agent-controls-outside-the-model) `[analysis]` · [Stackademic](https://stackademic.com/blog/nvidia-noca-open-source-agent-control-framework) `[analysis]`

**Timing:** v0.0.1 landed **Dec 16**; companion **arXiv paper Dec 17**; NVIDIA Research blog post **Dec 18**. Repo: `NVIDIA/NOCA` on GitHub. **Ships without pretrained weights** — bring your own model (Claude / GPT / Qwen / Kimi all compatible via standard agent-framework adapters).

**The architecture in five pieces (from NVIDIA Research).**
1. **OpenShell sandbox** — the agent's "whole computer" runs isolated.
2. **Model router** — routes model calls (letting you swap frontier model without rewriting the agent).
3. **Tool relay** — every tool invocation flows through a host-side policy check.
4. **File-transfer broker** — all file-system I/O arbitrated by a broker that can gate / log / rewrite.
5. **Credential service** — sandboxed agent **never sees credentials directly**; host-side service injects them only when the request matches a credentialed template.

**The five controls (the exportable mental model).**
1. **Click-blocking on outdated screens** — if the screen the agent is clicking on is stale vs. the actual DOM/pixels, block the click. (Defeats most click-jacking + screen-race attacks.)
2. **Approval protocols for destructive actions.**
3. **Evidence-required-before-complete** — the agent cannot mark a task done without producing an artifact (screenshot + diff) that the host can verify.
4. **Permission inheritance from the target user account** — explicit limit NVIDIA calls out: the agent cannot elevate above its launching user.
5. **Observable boundaries** — every boundary crossing (tool call, file transfer, credential request) is logged + inspectable.

**Benchmark.** **88.1% on OSWorld 1.0** with safeguards enabled (per AlphaSignal; single-source). For context, best-reported scores on OSWorld 1.0 for non-sandboxed agents through November 2026 were in the 85-90% band — so NOCA achieves comparable success *while running inside its control surface*, which is the actual point.

**Install playbook (30 min, today).**

```bash
# Clone
git clone https://github.com/NVIDIA/NOCA && cd NOCA

# Python env (use -I to prevent planted module hijacks per our standard practice)
python3 -I -m venv .venv && source .venv/bin/activate
pip install -e .

# Bring your own model credential
export ANTHROPIC_API_KEY=sk-ant-...     # or OPENAI_API_KEY or AWS creds
export NOCA_MODEL_PROVIDER=anthropic    # or openai, bedrock, gcp

# Start the sandbox (uses OpenShell under the hood)
noca sandbox start --name demo

# Run a simple task
noca run --task "Open a browser, go to news.ycombinator.com, screenshot the top story"
```

**The critical reading checklist for Q1 interviews.**
- `agent_runtime/approval_protocol.py` — understand the **state machine** for human-in-the-loop approvals.
- `tool_relay/policy_engine.py` — this is where the "which tool calls get executed?" decisions live. Read it; it's the shape of the question every Q1 safety-engineer interview will ask.
- `credential_service/broker.py` — the pattern you want for any production MCP server you ship in 2027.

**The one-weekend artifact (your deliverable for Dec 27).**
Ship one **MCP server** that adheres to the **NOCA five-controls mental model** — i.e., you implement the server such that:
- It validates screen-freshness before accepting destructive calls (even if your tool doesn't operate on screens, adopt an "input-freshness" check).
- It requires an approval token for destructive operations.
- It emits a structured evidence log for every call.
- Credentials live in a host-side service, not in the MCP server.
- Every boundary crossing logs to a reviewable stream.

**Push the repo to GitHub with a README that references the NOCA paper and NVIDIA blog post + 60-second screen recording of the server in action.** This is the single most hire-able "shows safety-pattern fluency" artifact you can ship between now and Q1 interview season.

**Why it matters — three lenses.**

- **Job.** **"Can you implement the NOCA pattern?"** will be a Q1 FDE + AI-safety-engineer screening question. The candidates who can draw the five controls on a whiteboard **and** point to a GitHub repo where they've implemented them are the ones who get second interviews. Deadline for this to matter: **mid-January**.
- **Startup.** **The "managed NOCA-equivalent runtime as a service" wedge is open.** NVIDIA shipped the open-source primitive; who ships **the SaaS version with usage-based billing + hosted sandbox + compliance reports**? If you're pitching infrastructure in Q1, this is a fundable wedge.
- **Insight.** **The primitive the field needed in 2026 is now shipped.** For two years, the "AI safety is a product-layer problem" argument has been handicapped by the absence of a referenceable open-source architecture. NOCA is that architecture. **The next 12 months of safety-tooling startups and research papers will anchor on it.**

---

## 2. "Sign in with Claude" OAuth beta opens — Airtable, Vercel, Zapier are launch partners {#2-sign-in-with-claude}

**What it is.** **"Sign in with Claude"** — Anthropic's new OAuth flow — opened in beta this week. First launch partners: **Airtable, Vercel, Zapier**. End-user flow: standard OAuth consent screen, Anthropic-hosted, returning a Claude-identity token the partner app can use for both authentication and (optionally) Claude-powered features. [Coverage via Anthropic newsroom summary and aggregator survey] `[primary — referenced]`

**Why this is a move, not a feature.**
- **OAuth + Agentic:** Sign in with Claude bundles an identity primitive with **agent permissions** — the partner app can request scoped permission to call Claude on the user's behalf. Think "Sign in with Google" + "Agent scopes" in one flow.
- **Three partners is not a random selection:**
  - **Vercel** — the frontier developer platform. Sign-in-with-Claude is positioned as a drop-in replacement for the current Vercel auth story at the MVP stage.
  - **Airtable** — the long-tail-SaaS low-code platform. Signals vertical interest in ops-tool identity.
  - **Zapier** — the automation plumbing company. Sign-in-with-Claude becomes the identity layer for Zapier's Claude-powered automations.

**Install playbook (today, 15 min).**

```bash
# If you already have an Anthropic developer account
# 1. Visit claude.ai/developers/oauth → "Create OAuth App"
# 2. Copy client_id + client_secret into .env
# 3. Add the callback URL pattern

# React/Next.js drop-in (sketch)
npm install @anthropic-ai/sign-in
```

```tsx
import { SignInWithClaude } from "@anthropic-ai/sign-in"

export function LoginButton() {
  return (
    <SignInWithClaude
      clientId={process.env.NEXT_PUBLIC_CLAUDE_CLIENT_ID!}
      scopes={["profile", "email", "claude.read"]}
      onSuccess={(claims) => {/* ... */}}
    />
  )
}
```

**Why it matters — three lenses.**

- **Job.** **Add "Sign in with Claude integration" to any portfolio side-project** before your next interview. 15 minutes of work, visible UX diff, directly demonstrates knowledge of the newest agentic-identity primitive.
- **Startup.** **If you're shipping anything B2B SaaS-adjacent in Q1, offer Sign in with Claude alongside Google/GitHub** — zero marginal engineering cost, upside brand association with the frontier lab the enterprise security team is currently most-impressed-by. The downside case is nobody uses it; the upside case is you ship the first marketing screenshot of "Login with Google / GitHub / Claude" in your category.
- **Insight.** **Identity is a frontier-lab moat.** Over the next two years, "which lab's identity primitive does your agent stack anchor on?" becomes a real architectural question. OpenAI has ChatGPT accounts; Anthropic now has Claude accounts; Google has Workspace. The multi-lab stack will have to solve federation — this is where the next generation of auth startups will fit.

---

## 3. Shipping the Claude 5.6 upgrade safely (the Monday morning playbook) {#3-shipping-claude-5-6}

**What it is.** Three concrete migration patterns for teams running Claude 5.5 in production and moving to 5.6 this week.

**Pattern 1: Opus 5.5 → Opus 5.6 (drop-in).** Same pricing, strictly better per Anthropic release notes. **Cutover plan:**
```bash
# One-line env change
export ANTHROPIC_MODEL_ID="claude-opus-5-6"
# Rerun your eval harness; compare win rate vs. 5.5 on your top-10 production prompts
# Ship when 5.6 ≥ 5.5 on all dimensions
```

**Pattern 2: Sonnet 5.5 → Sonnet 5.6 (watch the thinking tax).** Sonnet 5.6 has **mandatory thinking**. For workloads previously running 5.5 without thinking, budget a **20-40% thinking-token tax** — the 5.6 pricing didn't change, but the effective per-call cost did.
- **Cost-mitigation #1:** Set effort level to `minimal` for latency-sensitive paths. This is the knob that replaces the old thinking-off.
- **Cost-mitigation #2:** For truly cost-critical paths (e.g., per-message chatbot tier), stay on Sonnet 5.5 for another cycle; migrate the premium tier first.
- **Cost-mitigation #3:** If you can route by intent, use Haiku 5.5 for the "no thinking needed" path and Sonnet 5.6 for the "thinking helps" path.

**Pattern 3: Enterprise opt-in gate.** Opus 5.6 availability on **Enterprise is opt-in** (org admin toggle). If your SOC2-reviewed stack uses Enterprise, allow a **2-4 week delay** before flipping the toggle to let your security team review the 5.6 behavior deltas against your acceptable-use policy. (The "held back for safeguards" story in Anthropic's release notes is the thing to reference in the security review.)

**Add to your `settings.json`:**
```json
{
  "env": {
    "ANTHROPIC_MODEL_ID": "claude-opus-5-6",
    "ANTHROPIC_SONNET_EFFORT_DEFAULT": "medium"
  }
}
```

**Why it matters — three lenses.**

- **Job.** **Articulating this migration in an interview is a signal of production fluency.** The candidate who can say "Sonnet 5.6 has a thinking tax; here's how I'd gate the rollout" stands out in any screen for FDE / Integration Engineer / Platform Engineer roles.
- **Startup.** **The Opus 5.6 drop-in is free quality uplift.** For most startups running Anthropic as their primary model, this is a Monday-morning deploy with no engineering work beyond a config change. **Ship the upgrade, then update your product's "powered by Claude Opus 5.6" marketing screenshot** — it's the cheapest brand uplift of Q1.
- **Insight.** **Model-upgrade day is now predictable enough to planning-calendar.** The Nov → Dec cadence of 5.5 → 5.6 (with corresponding Sonnet upgrade) is the same pattern Opus 5.4 → 5.5 followed in H1. Expect **~6-8 week model-generation cadence through 2027**.

---

## 4. One quick-hit: the Daybreak ↔ Managed Agents mental model

- **Anthropic's Managed Agents (GA'd Nov 10)** = model + tools + policy, running inside the customer's cloud / Anthropic's cloud, IAM-governed.
- **OpenAI's Daybreak program (Daybreak Red for Cyber, forthcoming Daybreak Finance / Legal / Healthcare)** = model + vertical capabilities + controlled access, running inside OpenAI's cloud with program-gated features.
- **AWS × Anthropic Managed Agents for Bedrock (GA'd Dec 2)** = Anthropic's primitive wrapped in AWS IAM + VPC + Bedrock Knowledge Bases.

**The three are competitive-but-coexistable** — the enterprise customer in H1 2027 likely runs **one of each** for different workloads. Worth diagramming on your whiteboard before any FDE / Solutions Engineer interview.
