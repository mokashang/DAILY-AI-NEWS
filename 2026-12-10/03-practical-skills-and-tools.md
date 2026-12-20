# 03 — Practical Skills & Tools (2026-12-10)

Three things to actually do this week:

1. **Upgrade Claude Code to 2.1.340** and run `/code-review` on your most active repo; commit the output `REVIEW.md` as a tracked artifact.
2. **Migrate off Standalone Claude Design before Dec 14** if you were using it; it shuts down.
3. **Audit your Claude Desktop Gateway settings before Dec 17**; four settings are being removed.

The practitioner thesis this week is Simon Willison's **"Three LLM inflection points in twelve months"** (Nov 25) — still the most useful single mental model for a working engineer in late 2026. We extend it with a fourth-point proposal (capability-boundary-aware product design).

---

## 1. Claude Code 2.1.340 — auto-compact at 400K, REVIEW.md in /code-review, Bedrock sign-in, scheduled-task stop-respect {#1-claude-code-2140}

**What shipped (compressed December release log).**

| Version | Date | What landed |
|---|---|---|
| 2.1.332 | Nov 25 | (earlier baseline; see [`2026-12-01`](../2026-12-01/03-practical-skills-and-tools.md)) |
| 2.1.333 | Early Dec | **REVIEW.md output in `/code-review`** — the review now writes to a file by default |
| 2.1.336 | Early Dec | Hooks and status lines configurable from admin console; **Bedrock sign-in**; faster subagent starts |
| 2.1.337 | ~Dec 4 | **Auto-compact at 400K tokens** (prior default was 300K); `claude mcp add --web` adds remote MCP as a connector from the terminal |
| 2.1.339 | Dec 7 | **Scheduled-task bug fixes**; Stop button is now respected (previously Claude could restart after Stop in some task flows) |
| 2.1.340 | Dec 8 | Latest stable |

Sources: [Claude Code changelog](https://code.claude.com/docs/en/changelog) `[primary]` · [Vandeblaak — "FRIDAY Claude Code news, 4 December 2026"](https://www.vandeblaak.com/blog/friday-claude-code-nieuws-2026-12-04/?lang=en) `[analysis]` · [Gradually.ai — Claude Code Changelog December 2026](https://www.gradually.ai/en/changelogs/claude-code/) `[aggregator]` · [ClaudeNetwork](https://claudenetwork.com/news) `[aggregator]`

**The three features that materially change your workflow.**

### 1a. REVIEW.md in `/code-review`
- Running `/code-review <target>` now writes the findings as a file (`REVIEW.md` in the target branch's working tree) in addition to the inline display.
- **This is what you commit to your repo.** A `REVIEW.md` file in the root of a public GitHub repo is now a legitimate portfolio artifact — it demonstrates (a) you use Claude Code as a review harness, (b) the specific findings the model caught, (c) your subsequent response/fixes via commit history.
- **Weekend build:** run `/code-review high` on one of your personal projects, commit the resulting `REVIEW.md`, then over the next week address each finding in a separate commit. The GitHub log pattern (review → commits that cite the finding) is the readable proof.

### 1b. Auto-compact at 400K (raised from 300K)
- Long sessions no longer drop context at 300K; compaction now triggers at 400K.
- **Practical effect:** multi-hour autonomous runs on large codebases now stay coherent 33% longer. This is the single biggest usability improvement to Claude Code in Q4.
- **Don't fight it:** if you were using manual `/compact` before 300K to pre-empt, you can now let auto-compact run at the new threshold.

### 1c. `claude mcp add --web`
- Register a remote MCP server as a Claude Code connector directly from the terminal, no `.claude.json` editing.
- Format: `claude mcp add --web <server-url>`.
- This matters because Skills over MCP (beta since Nov 24; see [`2026-12-01`](../2026-12-01/03-practical-skills-and-tools.md)) means the first Tier-1 MCP server that ships skills can be wired into your local Claude Code with one shell command.

### 1d. Admin-console-configured hooks + status lines
- If you're on Claude Enterprise, hooks and status lines can now be set org-wide from the admin console. Your personal `settings.json` can still override.
- Relevant for anyone at Deloitte / Accenture / AWS ProServe on a large Claude Code deployment.

### 1e. Bedrock sign-in
- Sign in to Bedrock-hosted Claude from Claude Code directly, without reconfiguring API keys.
- **Direct implication:** the "Claude Code on Bedrock" session from re:Invent Day 2 ([`2026-12-02` §1](../2026-12-02/01-big-lab-moves.md)) is now a one-command-flow for new users.

**Deprecations this week.**
- **Dec 14, 2026:** Standalone Claude Design shuts down. If you were using it (unlikely for a CS student; mostly enterprise brand teams), migrate to the Claude-in-Figma plugin or Claude.ai Canvas.
- **Dec 17, 2026:** Four Claude Desktop Gateway settings are removed. Check your `settings.json` for any of `gateway.proxy_url`, `gateway.oauth_scope`, `gateway.custom_ca`, `gateway.timeout_ms` (names approximate from aggregator reports) — if you have any, migrate them before the deadline.

**Why it matters — three lenses.**

- **Job.** **Running `/code-review` + committing `REVIEW.md` is a 15-minute resume artifact that works at both FDE and traditional-SDE screens.** FDE recruiters pattern-match on "uses Claude Code as a harness"; SDE recruiters pattern-match on "has public code review history." The `REVIEW.md` artifact serves both.
- **Startup.** **The 400K auto-compact raises the ceiling for "one Claude Code session = one feature shipped."** For founder-mode engineers, the practical rule is now: **plan features to fit inside one 400K token window** (approximately 200K lines of codebase + edits). Features bigger than that need explicit decomposition; features smaller than that run in one session.
- **Insight.** **"Which version of Claude Code are you on" is now a readable developer-literacy signal.** 2.1.340 on Dec 10 means you keep current. 2.1.332 means you haven't upgraded in two weeks. 2.0.x means you're not paying attention. **The upgrade cadence (~1–2 minor versions per week) is deliberate** — Anthropic is using Claude Code as its highest-signal feedback-loop with practitioners.

---

## 2. Simon Willison's "Three LLM inflection points" ages well; propose a fourth (capability-boundary-aware product design) {#2-simon-inflection}

**Willison's original three (from Nov 25, 2026).** [Simon Willison's Weblog](https://simonwillison.net/tags/llms+ai/) `[analysis]`
1. **Sustained multi-day autonomous work** (anchor: Claude Code running overnight without supervision).
2. **Agent harnesses as first-class programming environments** (anchor: Claude Code + `.claude/` conventions becoming repo-portable).
3. **On-prem frontier-model deployment** (anchor: Dec 1–2 AWS AI Factories with Claude).

**Why all three held through Dec 10.**
- Point (1): the auto-compact bump to 400K (Dec 4) extended multi-day work; no regression.
- Point (2): REVIEW.md in `/code-review` (Dec 3) and `claude mcp add --web` (Dec 4) extended Claude Code as an environment; no regression.
- Point (3): Nitro v7 is live on the AI Factories SKU (Dec 2); Microsoft's confidential-GPU-on-Azure equivalent has not shipped (as of Dec 10, 2026); no regression.

**The proposed fourth inflection point: capability-boundary-aware product design.**

*Thesis:* **With the Anthropic Dec 8 crypto ban + the Nov 10 Managed Agents Compliance track, "what Claude is allowed to do" is now a first-class design parameter**, not a non-functional requirement. Your product architecture must consider: (a) which category-level bans apply to your workload (b) which audit traces you're required to emit (c) which capability-boundary justifications you're required to document.

*Contrast with 12 months ago:* In Dec 2025 you asked "can Claude do this?" In Dec 2026 you ask three questions: "**can Claude do this?**", "**is Claude *allowed* to do this?**", "**can I *prove* I asked Claude to do only what was allowed?**".

*Operational implication:* The next 3 months is when **"Safety-As-Documentation" tooling becomes a wedge**. Products that make it trivial for a Claude-built application to emit a continuous audit log of **(a) what capability the user asked for, (b) which category-level policies apply, (c) what the model did** become insurance-grade artifacts.

**Why it matters — three lenses.**

- **Job.** **Interview answer for "walk me through how you'd build X with Claude" now needs to end with a capability-boundary paragraph.** Example: "I'd build the fraud-detection pipeline with Claude Haiku 5.5 on the hot path, Claude Opus 5.5 on the escalation path; for each I'd document (a) that we're not using the model for any policy-restricted category, (b) which audit traces we're emitting to prove that." This is the 2-minute closing answer that separates SDE-with-Claude from AI-engineer-with-Claude candidates.
- **Startup.** **"Audit-log-as-a-service for AI products" is a seed-fundable wedge in Q1 2027.** Anthropic + OpenAI's Dec 8 joint statement confirms that capability-boundary questions are now a regulator-facing concern, not just an internal policy concern. **Build the one-line SDK: `audit.record(session_id, model, capability_category, user_intent)` with a storage + replay backend.** This is "Datadog for AI compliance."
- **Insight.** **The pattern "model company ships numbered policy → tooling startup ships compliance product → regulator cites both" is the 2027 flywheel for AI safety as a market.** Anthropic just started the flywheel on Dec 8. The next 3–6 months are the window where compliance-tooling startups can establish the standard before the big players (Datadog, Splunk, ServiceNow) build in-house.

---

## 3. Weekend build checklist (ship by Sunday Dec 14) {#3-weekend-build}

The minimum artifacts to have in-repo by Sunday evening if you're actively targeting Jan–Feb 2027 FDE/AI-Engineer applications:

### Tier 1 (must-have; takes 1–2 hours)
- [ ] **Claude Code at 2.1.340.** (`claude --version` to verify.)
- [ ] **One `REVIEW.md` committed to a public repo of yours**, generated by `/code-review high`. 
- [ ] **One commit addressing a specific finding from that REVIEW.md** with the commit message referencing the finding by section number.

### Tier 2 (differentiating; takes 3–4 hours)
- [ ] **One Claude Desktop → MCP-skill demo.** Pick a tiny MCP server with a Skills extension (e.g., [skill-mcp](https://pypi.org/project/skill-mcp/)), wire it with `claude mcp add --web`, screenshot the "skill loaded on demand" flow, commit screenshot + notes to a `docs/` folder.
- [ ] **One capability-boundary audit log.** Write a 60-line Python script that logs `(session_id, model, user_intent, policy_category)` to SQLite for every Claude API call. Push with a 2-paragraph README citing the Dec 8 crypto-ban as motivation.

### Tier 3 (polish; takes 2 hours)
- [ ] **Public blog post (~400 words) on the Anthropic Dec 8 crypto ban.** Covers (a) what it restricts, (b) what it still permits, (c) your view on how it changes product design. Publish on your personal blog or Dev.to. Share on X with `@simonw` + `@anthropic` tagged (not expectation of reply; expectation of grep-ability for future recruiter search).

**One thing you should NOT do this weekend.** Don't try to ship a "security research tool that uses Claude to find crypto vulnerabilities" portfolio piece. The Dec 8 ban means any such project is both policy-noncompliant and recruiter-negative at Anthropic. Pivot to the defensive side (hardening, auditing, proof-of-correctness).

---

## 4. Threads to follow

- **MCP skills ecosystem.** Which Tier-1 MCP server ships first-skills-attached? Candidates: **GitHub**, **Linear**, **Notion**. Watch [modelcontextprotocol.io](https://modelcontextprotocol.io/).
- **Claude Code integration with `gh pr` workflows.** Expected in 2.2.x — allows `claude pr review` as a single command.
- **Gemini 4 Live CLI.** Google has not yet shipped a Claude-Code-equivalent for Gemini; monitor for a December surprise drop.
- **Simon Willison's end-of-year roundup.** His annual "LLMs in [year]" post typically lands Dec 31; this year's will be the most-cited retrospective of 2026.
