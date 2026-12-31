# 03 — Practical Skills & Tools (2026-12-29)

Hands-on workflows you can act on this week. The Dec 18 Claude Code release is the headline; act on it before Jan 21.

---

## 1. Claude Code 2.1.353 (Dec 18): skills over MCP are now GA on Pro / Max / Ultra {#1-claude-code-2-1-353}

**What changed.** Skills delivered by MCP servers are now generally available in Claude Code, **on by default for Pro, Max, and Ultra plans**. **Team and Enterprise flip Jan 21, 2027.** Skills show up as **`server:skill`** in the `/` menu; other (non-MCP) skills keep their bare names.

Related recent versions:

- **2.1.352 (Dec 17)** — **deny / ask rules can now target a single parameter of an MCP tool**, not just the whole tool. This closes the obvious hole in per-call policy enforcement.
- **2.1.349 (Dec 16)** — **MCP events (beta)**, behind `CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1`. Agents can now react to MCP-server-emitted events rather than only call-response.
- **`claude mcp add --web`** — **add a remote MCP server as a claude.ai connector from the terminal** (paid plans). Dates vary by source (Dec 2 vs Dec 3) — treat as around Dec 3.

**Sources.**

- [Official Claude Code changelog](https://code.claude.com/docs/en/changelog) `[primary]`
- [havoptic.com — Claude Code v2.1.353 release notes (Dec 18)](https://www.havoptic.com/r/claude-code-2.1.353) `[aggregator]`
- [aiparabellum.com — "What's New in Claude Code: December 14–20, 2026"](https://aiparabellum.com/whats-new-in-claude-code-dec-14-20/) `[aggregator]`

**Do this today (15 min).**

```bash
# 1. Make sure you're on 2.1.353 or later
claude --version

# 2. Add a remote MCP server to claude.ai from terminal
claude mcp add --web "https://mcp.example.com/sse"

# 3. Confirm skills show in the / menu as "server:skill"
# Inside Claude Code:
# /         →  look for server:skill entries alongside bare-name skills

# 4. Scope deny rules per-parameter (the 2.1.352 change)
# In .claude/settings.json or ~/.claude/settings.json:
#  {
#    "permissions": {
#      "deny": [
#        "mcp__github__create_issue(body: *@everyone*)"
#      ]
#    }
#  }

# 5. Turn on MCP events (beta) to react to server-emitted signals
CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1 claude
```

**Why it matters — three lenses.**

- **Job.** **Interviews in Q1 will ask: "walk me through how a skill is delivered over MCP today."** The one-paragraph answer: *"The MCP server declares a skill in its capabilities handshake; Claude Code exposes it under `server:skill` in the slash menu; per-parameter deny/ask rules in `settings.json` enforce policy before the server call; MCP events (behind a 2.1.349 flag) let the agent react to server-pushed state."*
- **Startup.** **The 3-week GA window between Pro/Max/Ultra (today) and Team/Enterprise (Jan 21) is a free-marketing window.** Ship your MCP-skill server this week and you're in the Jan 21 enterprise-launch articles' "already-shipping examples" paragraph.
- **Insight.** **The per-parameter deny/ask rules in 2.1.352 are the quiet-big change.** They are the first time Anthropic has shipped a policy-as-code primitive that enterprises can realistically run without a bespoke proxy. **Watch which cloud-native security vendor announces "policy-as-code for Claude Code" wrapped around these rules — that announcement is an inbound you may be able to intercept with your own open-source version this week.**

`#claude-code #mcp #skills #policy-as-code`

---

## 2. "Sign in with Claude" OAuth beta + Quick Write + Live Translation + Claude Conjectures {#2-sign-in-with-claude}

**What changed.** A cluster of smaller December betas, per the aiweekly.co roundup (Dec 20) and the Anthropic newsroom:

- **"Sign in with Claude" (OAuth beta).** Third-party apps can accept Claude-authenticated sign-ins. **This is the artifact that turns your MCP server into a product anyone can sign into.**
- **Claude Quick Write (beta).** Short-form generation surface on claude.ai — the "tell me what you want in one sentence, I'll draft it in context" flow.
- **Live Translation (beta).** Real-time translation flow inside Claude.
- **Claude Conjectures (Dec 17).** Scientific pattern-finding tool, positioned for researchers to iterate on hypothesis generation. Good adjacent reading for the [`04` §2](./04-research-progress.md#2-long-horizon-agents) long-horizon-agents block below.

**Sources.** [aiweekly.co — Anthropic News Today, December 20](https://aiweekly.co/ai-news-today/anthropic-news) `[aggregator]`. [Anthropic News](https://www.anthropic.com/news) `[primary]`.

**Why it matters — three lenses.**

- **Job.** **"Sign in with Claude" is the new line item on your resume/portfolio** if you've been showing off an MCP server. Add an OAuth sign-in and the demo turns from "cool CLI toy" to "multi-user product." That rewrite is a 2–3 hour weekend task, not a sprint.
- **Startup.** **If you're pre-seed and want to pitch an "AI-native Auth0", the window is closing fast.** But a vertical wrapper — "Sign in with Claude + role-scoped MCP tool exposure for a specific vertical SaaS" — is still open. **Startup wedge: the one no vendor has shipped is "Sign in with Claude → emit a scoped per-user MCP token" as a one-file service.**
- **Insight.** **OAuth is the integration primitive that always turns experimental APIs into platforms** (see: Stripe Connect, Plaid Link, Sign in with Apple). **Anthropic shipping OAuth is the clearest signal in six months that Claude is being positioned as a consumer identity surface, not just an API.** The adjacent bet — Anthropic ships a payments or profile primitive next — becomes more likely, not less.

`#claude #oauth #sign-in #quick-write #live-translation`

---

## 3. Hands-on: wire a per-parameter MCP deny rule in 10 minutes {#3-per-param-deny-rule}

**What.** The 2.1.352 per-parameter deny rules are the fastest-to-ship real policy you can land in a public repo this week. Example — block `create_issue` calls that spam `@everyone`:

```jsonc
// .claude/settings.json
{
  "permissions": {
    "deny": [
      // block an MCP tool call with a specific parameter pattern
      "mcp__github__create_issue(body: *@everyone*)",
      // block writes to anything outside the workspace
      "mcp__fs__write_file(path: /tmp/*)",
      "mcp__fs__write_file(path: /etc/*)"
    ],
    "ask": [
      // ask before resolving a GitHub PR review thread
      "mcp__github__resolve_review_thread(*)"
    ]
  }
}
```

**Why.** Three high-signal posts this week will be variations on "here's my policy-as-code setup for Claude Code." **Beat the wave by committing yours to a public repo today** with a 3-paragraph README that (a) names the version, (b) explains why per-parameter > per-tool, (c) shows one concrete attack the rule blocks. 30 min end to end.

**Source.** [Claude Code changelog](https://code.claude.com/docs/en/changelog) `[primary]`.

`#claude-code #mcp #policy-as-code #settings-json`

---

## 4. Ship this Tuesday: one MCP server that exports one skill, before Jan 21 {#4-ship-this-week}

**The artifact.** A **FastMCP server** exposing **one skill** (plus one supporting tool), with:

- `SKILL.md` — ≤30 lines, trigger description + do/don't.
- `README.md` — 20-second demo gif, one-paragraph motivation, one-paragraph "how to use with Claude Code 2.1.353".
- `pyproject.toml` or `package.json` with a semver.
- A **public GitHub repo** with the `claude-code` + `mcp` + `skills` topics set.
- A single resume line: "Published public MCP skill server (`server:skill-name`) before Claude Code Team/Enterprise GA (Jan 21, 2027)."

**Suggested skill ideas (pick one, ship today):**

1. **`grade-commit-message`** — reads `git log` and scores the last commit; useful to anyone using Claude Code daily.
2. **`summarize-pr`** — one-shot PR description from a diff.
3. **`cost-tally`** — reads Bedrock or Anthropic usage headers and prints spend-by-role for the day.
4. **`eval-prompt`** — runs a prompt through a 5-case eval from a `evals.yaml` and prints a pass/fail table.

**Why.** Three weeks from today (Jan 21) Team/Enterprise flips. The post-flip content pulse will crowd the feed with examples. **Being in the "already-shipping" column on Jan 21 is a free spot in the first-wave examples article the content shops will publish.**

**Checklist.**

- [ ] Pick one skill from the list above (or your own) — 10 min
- [ ] `uvx fastmcp init` or `npm create mcp` scaffold — 10 min
- [ ] Write `SKILL.md` and the one tool — 60 min
- [ ] Record 20-second demo gif — 20 min
- [ ] Push to GitHub with topics `claude-code mcp skills` — 10 min
- [ ] Add resume line + LinkedIn post — 15 min

Total: **~2 hours.**

`#claude-code #mcp #skills #weekend-artifact`

---

## Cross-refs

- Prior Claude Code / MCP coverage: [`2026-12-01/03`](../2026-12-01/03-practical-skills-and-tools.md), [`2026-11-14/03` §1–3](../2026-11-14/03-practical-skills-and-tools.md)
- Prior MCP server shipping guide: [`2026-11-14/03` §3](../2026-11-14/03-practical-skills-and-tools.md#3-mcp-fastmcp)
