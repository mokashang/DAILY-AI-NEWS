# 03 — Practical Skills & Tools (2026-12-08)

What a working AI engineer or founder should actually *do* this week. Three concrete plays, each shippable in a weekend.

---

## 1. Claude Code 2.1.334 — what shipped Dec 4 and why to pin it {#1-claude-code-2-1-334}

**What happened.** On **Dec 4, 2026**, Anthropic shipped **Claude Code 2.1.334**. The release-note headline features:

1. **`/model` picker gains a search box** when >25 models are configured in your Workspace. (If you've been switching between Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.2, plus Bedrock-mirrored variants — this is the quality-of-life fix you wanted.)
2. **`/code-review` now walks the folder tree looking for `REVIEW.md`** — place review rules in your repo root (or any ancestor directory), and Claude Code picks them up automatically.
3. **Auto-compact triggers at ~400K tokens on 1M-context models** (Fable 5.2 primary). This is the first automatic context-management behavior shipped — previously users had to `/compact` manually.
4. **201 bug fixes**, including the Code Mode subagent 10-min stall that blocked many fork-based workflows in 2.1.33x.

[ai-tldr.dev — Claude Code 2.1.334 release notes](https://ai-tldr.dev/releases/anthropic-claude-code-2-1-334/) `[aggregator]` · [claudekit — 2.1.334 changelog](https://claudekit.io/en/updates/claude-code-2-1-334/) `[aggregator]`

**Install playbook (today, 2 min):**
```bash
# Pin to 2.1.334
npm install -g @anthropic-ai/claude-code@2.1.334

# Verify version
claude --version   # should print 2.1.334

# Verify auto-compact behavior (Fable 5.2 only)
claude --model claude-fable-5-2 -p "echo 'ok'"
# then run a large context session — auto-compact fires at ~400K tokens
```

**REVIEW.md placement pattern.** Put a `REVIEW.md` at your monorepo root with top-level rules (security, licensing), then per-package `REVIEW.md` with package-specific rules (test coverage threshold, naming conventions). Claude Code merges from deepest-match up — the deepest `REVIEW.md` takes precedence, with the next level up supplementing.

**Gotcha.** The **auto-compact behavior is specific to 1M-context models** (Fable 5.2). It does **not** fire on Opus 5.5 / Sonnet 5.5 / Haiku 5.5 (200K-context). If you're on a non-Fable model and hit the context window, you still get the classic "near context limit" warning, not an auto-compact.

**Why it matters — three lenses.**

- **Job.** **Rerun your Dec 2 Bedrock cost-logger (from [`2026-12-02` §3](../2026-12-02/03-practical-skills-and-tools.md#3-ship-this-week)) against the 2.1.334 auto-compact behavior** and add a paragraph to your README on how auto-compact changes your cost pattern (**fewer multi-session invocations → different IAM-role spend pattern**). This small iteration is a signal-rich portfolio update.
- **Startup.** **The "developer harness for AI agents" wedge still has room**, but Anthropic is shipping toward a fully-managed experience (auto-compact, REVIEW.md tree walking). **If you're building an agent-dev tool, pick a lane that is not "better default UX" — Anthropic will match you**. Pick instead: cross-model routing, team-shared memory, vertical-specific review harnesses.
- **Insight.** **Auto-compact is a leading indicator of 1M-context being treated as the new default.** When auto-compact ships, it's because the 400K-token management overhead became the top user complaint. **Reading: Fable 5.2 (and 1M-context Opus / Sonnet variants when they ship in Q1) become the recommended daily driver, not a specialized tool.** Adjust your mental model: **"the standard is 1M-context, the exception is 200K."**

---

## 2. ChatGPT Dots + Password Manager pattern — what to understand, what to copy {#2-chatgpt-dots-pattern}

**What happened.** Dec 2 global rollout of Dots + ChatGPT Password Manager + ChatGPT Wallet (US-only for Plus/Pro). Covered in [`01` §5](./01-big-lab-moves.md#5-openai-dots).

**The architecture to understand.** ChatGPT Password Manager uses a **split-ciphertext architecture**: the master key is derived from account credentials; stored passwords are encrypted at rest and only decrypted on the client. The 1Password integration provides a **bridge**: existing 1Password users link vaults without migration, and the bridge handles encryption/decryption translation.

**Why this pattern matters outside OpenAI.** This is the same pattern **Anthropic will probably ship for agent-scoped credentials** when Agent Identity (see [`02` §1](./02-new-emerging.md#1-agent-iam-category)) lands as a first-party feature on the Developer Platform. **If you understand the split-ciphertext + bridge pattern, you understand how Agent Identity will likely be shipped across all frontier labs in 2027.**

**Why it matters — three lenses.**

- **Job.** **Interview answer stub for Anthropic / OpenAI Solutions-Engineer screens:** "For Agent Identity, I'd ship a split-ciphertext credential vault per agent, with a bridge from existing enterprise IAM vendors (Okta, 1Password, CyberArk). Credentials are derived from the agent's lifecycle identity, encrypted at rest, decrypted only at inference-time in the runtime boundary." That answer places you ahead of the median candidate on an Agent-IAM interview topic.
- **Startup.** **The consumer-agent-startup checkout rail is now ChatGPT Wallet first, Stripe second** (see [`01` §5](./01-big-lab-moves.md#5-openai-dots)). Build that rail today — it's 3-5 hours of integration work, saves 4-8 weeks of PCI compliance work, and gives you distribution access.
- **Insight.** **Credential architecture is becoming a user-facing differentiator.** Previously, how you stored passwords was invisible plumbing. With agents transacting on behalf of users across OpenAI / Anthropic / Google / Apple surfaces, **credential architecture becomes part of the UX story**. Expect "we don't see your passwords" to appear in marketing copy across the lab-level AI product category by Q2 2027.

---

## 3. Ship this week: the 40-line Claude Agent IAM demo {#3-ship-this-week}

**What to build.** A **40-line Python script** that:

1. Defines three tools: **(a) read-only** (filesystem list), **(b) write-ish** (filesystem append), **(c) external** (weather API call).
2. Initializes three separate `Anthropic` clients from three workspace-scoped API keys (`ANTHROPIC_API_KEY_READ`, `ANTHROPIC_API_KEY_WRITE`, `ANTHROPIC_API_KEY_EXTERNAL`).
3. Routes each tool-call to the client whose scope matches the tool category.
4. Prints a per-tool-call log line: `{ts, tool, scope_used, result_status}`.

**Why this specifically.** This is **the minimum-viable artifact that demonstrates understanding of the Agent-IAM pattern** that Salesforce / F5-Zenity / Akamai converged on this week (see [`01` §3](./01-big-lab-moves.md#3-agent-iam)). A recruiter looking at your GitHub cannot distinguish "I read the Salesforce Agent Identity blog post" from "I grokked the primitive" unless they see **one working demo**.

**Minimal `agent_iam_demo.py` skeleton (write and commit this before Thursday):**
```python
import os, time, requests
from anthropic import Anthropic

# Three scoped clients (three different API keys with workspace-scoped perms)
CLIENTS = {
    "read":     Anthropic(api_key=os.environ["ANTHROPIC_API_KEY_READ"]),
    "write":    Anthropic(api_key=os.environ["ANTHROPIC_API_KEY_WRITE"]),
    "external": Anthropic(api_key=os.environ["ANTHROPIC_API_KEY_EXTERNAL"]),
}

TOOLS = {
    "list_files":  "read",
    "append_file": "write",
    "get_weather": "external",
}

def dispatch(tool_name: str, args: dict) -> str:
    scope = TOOLS[tool_name]
    client = CLIENTS[scope]
    ts = time.strftime("%Y-%m-%dT%H:%M:%SZ", time.gmtime())
    # ... actual tool implementation and client.messages.create() call ...
    result = run_tool(tool_name, args)
    print(f"{ts}  tool={tool_name}  scope={scope}  status={result['status']}")
    return result["output"]

def run_tool(name: str, args: dict) -> dict:
    if name == "list_files":  return {"status": "ok", "output": str(os.listdir(args.get("path", ".")))}
    if name == "append_file": open(args["path"], "a").write(args["text"]); return {"status": "ok", "output": "appended"}
    if name == "get_weather": r = requests.get(f"https://wttr.in/{args['city']}?format=3"); return {"status": "ok", "output": r.text}
    return {"status": "err", "output": "unknown tool"}

if __name__ == "__main__":
    for tool, args in [("list_files", {}), ("append_file", {"path": "/tmp/x", "text": "hi"}), ("get_weather", {"city": "LA"})]:
        print(dispatch(tool, args))
```

**Repo structure:**
```
claude-agent-iam-demo/
├── README.md            # 2 paragraphs: pattern, why, how to run
├── agent_iam_demo.py    # ~40 lines
├── requirements.txt     # anthropic, requests
├── .env.example         # three ANTHROPIC_API_KEY_* vars
└── LICENSE              # MIT
```

**README template (write this first, code second):**
```markdown
# claude-agent-iam-demo

Minimal demonstration of the "Agent IAM" pattern that Salesforce, F5-Zenity,
and Akamai converged on in Dec 2026: each AI agent (or tool category) gets
its own scoped credential.

## Why
In Dec 2026, Salesforce shipped Agent Identity GA, F5 acquired Zenity, and
Akamai launched Agent Security — all converging on per-agent credentials +
scoped access + audit trail. This script is the minimum-viable Anthropic SDK
instance of that pattern: three tools, three scoped API keys, one audit log.

## Run
    cp .env.example .env    # fill in three workspace-scoped keys
    pip install -r requirements.txt
    python agent_iam_demo.py
```

**Checklist to ship by Thursday Dec 10:**
- [ ] `agent_iam_demo.py` compiles, runs against three real workspace-scoped keys
- [ ] README has the "why" paragraph tying to the Salesforce / F5-Zenity / Akamai converged Dec 2026 pattern
- [ ] One screenshot of a sample run (the three audit-log lines) in the README
- [ ] GitHub repo public, MIT license
- [ ] Linked from your [`ME.md`](../ME.md) portfolio section
- [ ] Add to the **Q4-2026 Agent-Governance Portfolio** bundle alongside last week's Bedrock cost-logger ([`2026-12-02` §3](../2026-12-02/03-practical-skills-and-tools.md#3-ship-this-week))

**Time budget: 90 minutes. Resume impact: direct.**

**Why it matters — three lenses.**

- **Job.** **This is the single artifact that answers "what did you build when Agent IAM crystallized as a category?" in every Q1 FDE interview.** With it, you clear the "actually understands the primitive" filter cold. Without it, you're another candidate who reads AI newsletters. Mention within the first 60 seconds of a first phone screen for Anthropic Solutions / FDE / Integration, OpenAI FDE, Sierra Customer Engineering, and the AWS AI-sales lane.
- **Startup.** **The 40-line demo is also your opening slide for an angel pitch on cross-platform Agent-IAM.** "This is the primitive at the SDK level; the product is making this work across every lab-plus-hyperscaler combination." If you can show that demo plus a napkin-sketch wedge, you have a seed-check-sized pitch.
- **Insight.** **The pattern of "ship a 40-80 line observability or wrapper demo of every new category" is the single highest-ROI portfolio-building habit for a CS grad in 2027.** Each new primitive (MCP, Skills, Managed Agents, Bedrock Gateway, Agent IAM) creates a 48-hour window in which a shipped minimal demo wins recognition. **Set a weekly schedule to produce one such artifact.**

---

## 4. Read this week: arXiv 2612.09361 LHCA (abstract + one figure, 20 min) {#4-read-this-week}

**Paper to read.** *Learned Hindsight Credit Assignment for Long-Horizon LLM Agents* (arXiv **2612.09361**, Yerram et al., Dec 6, 2026). See [`04` §1](./04-research-progress.md#1-lhca) for the full writeup.

**Read budget: 20 minutes.** Load abstract, skim the central figure, and the comparison table.

**Why read it today.** It is the **direct Dec follow-up to the planning-fails + LAMB + PORA trio flagged on Dec 2** ([`2026-12-02` §4](../2026-12-02/04-research-progress.md)). Being able to say in a Q1 interview — "the arc of 2026 research is from reasoning-vs-planning to planning-vs-credit-assignment, and the Dec 6 LHCA paper is the inflection on the second" — is a two-sentence signal that places you in the top 5% of candidates on "do you read research?"

**Quote to memorize:** "Credit assignment, not reasoning capability, is the current long-horizon agent bottleneck" — paraphrase from the paper's framing.

---

## 5. Carry-forward: Skills-over-MCP checklist status {#5-skills-over-mcp-status}

From [`2026-12-02` §4](../2026-12-02/03-practical-skills-and-tools.md#4-skills-over-mcp-status): the Skills-over-MCP public beta is now **14 days old** as of today, and **still no Tier-1 MCP server has shipped a published skill**. Watchlist targets unchanged: GitHub, Linear, Notion, Slack, Sentry.

**Reading:** the watch window closes mid-December. If no first-mover ships by Dec 20, the thesis shifts from "Tier-1 MCP server shipping skill = category validation" to "skills over MCP is a niche feature, not a platform-shift." Action to take: **set an alert-on-commit webhook on github.com/github/github-mcp-server, github.com/linear/linear-mcp-server, github.com/modelcontextprotocol/* for the `skill:` prefix in commit messages.**
