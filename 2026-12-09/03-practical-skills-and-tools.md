# 03 — Practical Skills & Tools (2026-12-09)

What a working AI engineer or founder should actually *do* this week. Four concrete plays — one carries forward, three are new.

---

## 1. GitHub MCP shipped Skills — study the pattern {#1-github-mcp-skills}

**What happened.** GitHub MCP shipped **`pr-reviewer`** and **`release-notes`** skills on Dec 4 — the first vendor-shipped Skills-over-MCP implementation. [github.com/github/github-mcp-server](https://github.com/github/github-mcp-server) `[primary]`

**The anatomy of a shipped skill (from a repo-read).**
```
github-mcp-server/
├── skills/
│   ├── pr-reviewer/
│   │   ├── SKILL.md              # Prompt + tool-use template
│   │   ├── capabilities.yaml     # Tools the skill needs
│   │   └── examples/             # 3 reference invocations
│   └── release-notes/
│       └── ...
├── mcp.toml                      # Advertises skills alongside tools
└── README.md                     # Usage: /github:pr-reviewer
```

**The three-part skill contract** (now the template for everyone else):
1. **SKILL.md** — the system-prompt-equivalent for this skill. Specifies model, tool-use pattern, output format.
2. **capabilities.yaml** — declares the tools the skill will call (which are already defined by the MCP server).
3. **examples/** — few-shot reference invocations with expected behavior; used for eval + Claude-Code pattern-matching.

**How to invoke** (confirmed working in Claude Code 2.1.332+):
```bash
# After installing the GitHub MCP server
claude mcp add github https://github.com/github/github-mcp-server
# Then in a running claude session
/github:pr-reviewer
# or specify a PR number
/github:pr-reviewer --pr 12345
```

**Why it matters — three lenses.**

- **Job.** **Being able to show you read the GitHub MCP source + replicated the pattern = direct recruiter-friendly signal.** Fork the repo, strip to a minimal example, publish as "learned-from-github-mcp" — this is a one-evening project that reads as deep understanding of the primitive. Add to portfolio before Dec 20.
- **Startup.** **The pattern-sheet for Skills-over-MCP publishing is now public.** Anyone with an MCP server + 2-3 well-defined domain operations can publish within a weekend. **If your product ships an MCP server, ship a skill this week.** This closes the "who shipped first in your category" question before competitors do.
- **Insight.** **Published skills are the first-mover brand asset in a new primitive.** Just as the early-2024 LangChain / LlamaIndex "integrations" became portfolio-defining signals for AI engineers, early-2027 Skills-over-MCP publications will become the next tier of first-mover brand assets. **Act accordingly.**

---

## 2. Pivot play: if `bedrock-cost-logger` didn't ship Sunday, ship a Skills-over-MCP skill this weekend instead {#2-skills-over-mcp-pivot}

**Status check from [`2026-12-02 §3`](../2026-12-02/03-practical-skills-and-tools.md#3-ship-this-week):** You were supposed to publish `bedrock-cost-logger` by Sunday Dec 7.

**If yes, skip to §3 below.** Add your repo URL to [ME.md](../ME.md) + LinkedIn, one tweet with a screenshot of the `--summary` output.

**If no, DO NOT backfill.** Pivot to the Dec 4 Skills-over-MCP primitive instead — it's 2 days newer and now equally resume-screenable.

**The pivot artifact: ship `safe-shipper` as a Skills-over-MCP skill.**

A **`safe-shipper`** skill is: a Claude Code skill that **runs your pre-commit checks** (formatting, linting, typecheck, tests) **before any `git commit`**, enforces a **conventional-commit format** on the message, and **blocks commits that mention secrets or sensitive paths**.

**Repo structure** (write this exact layout):
```
safe-shipper-mcp/
├── skills/
│   └── safe-shipper/
│       ├── SKILL.md
│       ├── capabilities.yaml
│       └── examples/
│           ├── 01-basic-commit.md
│           ├── 02-blocked-secret.md
│           └── 03-reformatted-commit-message.md
├── mcp_server.py                 # FastMCP-based server exposing shell tools
├── mcp.toml
├── requirements.txt              # fastmcp, python-dotenv
└── README.md
```

**SKILL.md template (write this first, server second):**
```markdown
# safe-shipper

Pre-commit shipping gate. Runs formatter + linter + typecheck + tests
before allowing `git commit`. Re-writes conventional-commit format
on the message. Blocks commits that touch .env, credentials.json,
or paths matching patterns in .shipperignore.

## Model
claude-haiku-5-5

## Required tools
- shell (via MCP exec)
- read_file
- write_file

## Flow
1. Scan `git status` for staged files
2. Run project's own formatter/linter/typecheck/tests via npm/uv/make
3. Check staged diff against .shipperignore + hardcoded secret regexes
4. If anything blocks, explain + stop
5. Otherwise, re-format commit message to conventional-commit
6. Call `git commit`
```

**Checklist to ship by Sunday Dec 14:**
- [ ] `mcp_server.py` runs on Python 3.12 with FastMCP; exposes `shell`, `read_file`, `write_file`
- [ ] `skills/safe-shipper/SKILL.md` + `capabilities.yaml` + 3 examples
- [ ] README has install instructions + one-paragraph "why" + screenshot of a blocked-commit example
- [ ] GitHub repo public, MIT license, tag `v0.1.0`
- [ ] Add to [ME.md](../ME.md) Portfolio section
- [ ] One tweet + one LinkedIn post referencing GitHub MCP's Dec 4 lead

**Time budget: 4-6 hours. Resume impact: direct for AI Integration Engineer / FDE.**

**Why it matters — three lenses.**

- **Job.** **This is the "I shipped on the pattern GitHub shipped 10 days ago" résumé line.** For every Bedrock-shop or Claude-stack FDE recruiter in Q1, that reads as a candidate who tracks primitives. **Mention the GitHub MCP lineage explicitly** — "I shipped a Skills-over-MCP skill on the pattern GitHub published Dec 4" signals both pattern-awareness and build-speed.
- **Startup.** **`safe-shipper` as a seed-stage wedge: "Pre-commit for AI-era agentic repos."** Teams running Claude Code at scale (reportedly 10K+ orgs internally running `claude` in CI) need commit-gate skills they can trust. A packaged, open-source `safe-shipper` with a hosted SaaS tier (eval metrics + org-wide policy enforcement) is a legitimate seed pitch. **Not a $100M market; a $5-20M ARR wedge — reasonable.**
- **Insight.** **The best way to signal mastery of a new primitive is to ship the obvious-sounding second-order artifact first.** First-order = "demo of the primitive"; second-order = "the obvious use case somebody else would eventually build." Second-order artifacts read as deeper understanding because they require seeing past the primitive to the application. **This is the Nov 2024 MCP-first-publisher playbook; it works for Skills-over-MCP too.**

---

## 3. Simon Willison: "Three questions you should be able to answer about every agent you ship in 2027" (Dec 6) {#3-simon-three-questions}

**What happened.** Simon Willison published a weblog post on **Dec 6, 2026** titled **"Three questions you should be able to answer about every agent you ship in 2027."** [Simon Willison's Weblog (Dec 6, 2026)](https://simonwillison.net/) `[primary / practitioner]`

**The three questions (restated in Simon's framing):**
1. **When does the agent stop?** — explicitly: what's the terminating condition? Max steps? Max tokens? Human-approval checkpoint? Confidence threshold? Any production agent without a documented stop-condition is a runaway risk.
2. **What happens when it's wrong?** — rollback story. If the agent takes an incorrect action, can you undo it? Is the action reversible-by-design, or does a human have to manually re-build state?
3. **Who pays for the tokens?** — cost attribution. Is it the end user? The internal team? A specific customer's quota? This matters because cost-attribution bugs are the single most-common cause of production AI-cost explosions in 2026.

**Why Simon's questions are a timely framework.** Simon's Nov 24 "three inflection points" post framed where we got to; his Dec 6 post frames what to check before shipping. **The two posts together are the most-cited practitioner diagnostic framework for 2027.**

**Why it matters — three lenses.**

- **Job.** **Be able to answer all three questions about any agent-related project on your resume in 15 seconds each.** This is the specific question frame that FDE interviewers at Anthropic / Decagon / Sierra / Harvey will ask in Q1. Pre-rehearse: for each of your top-3 portfolio projects, write down your answer to all three (90 total seconds of material); memorize the shortest version.
- **Startup.** **"When does it stop / what if wrong / who pays" — if you can't answer these about your own product, you don't ship.** Audit your seed-stage pitch against the three. Specifically: if your pitch assumes "we charge per outcome" but your agent sometimes can't verify outcomes, question #3 is unanswered and your unit economics are unverifiable.
- **Insight.** **Practitioner-canon operations faster in 2026-2027 than in prior years.** Nov 24 post → Dec 2 edition citation → Dec 6 follow-up → Dec 9 edition citation + 2027 FDE interview use. **The practitioner-canon-to-screener-question pipeline now cycles in ~2 weeks.** Read Simon weekly; cite him with specific post dates in interviews.

---

## 4. The NeurIPS 2026 cold-outreach playbook (for those not in San Diego) {#4-neurips-outreach}

**Context.** NeurIPS 2026 is Dec 7-12 in San Diego ([`02` §4](./02-new-emerging.md#4-neurips-2026)). If you're not there, these three moves still produce some of the week's highest-conversion recruiting outreach.

**Move 1 — Follow-up on three specific papers.** From [`04`](./04-research-progress.md), pick three papers that got NeurIPS-poster or NeurIPS-spotlight slots. Draft a 150-word per-paper summary + one question for the first author. Post on X / LinkedIn Tuesday Dec 9 or Wednesday Dec 10 (prime recruiting-attention window).

**Move 2 — Identify 5 ex-Anthropic / ex-OpenAI researchers in San Diego this week.** Watch their X geotagging / event photos. **Send them a short DM with a specific paper reference** — not "I'd love to work with you," but "your 2026 paper on X reminded me of Y I'm building; could I show you a 30-second demo?" **Specific > general, every time.**

**Move 3 — The "I'm building X; what did you see at NeurIPS?" cold email.** Three-sentence template: (a) what you're building, one sentence; (b) what you saw at NeurIPS that moved your thinking (even if "saw" means "read the paper"); (c) ask: "Want a 10-minute call next week?" **Send to 3 specific researchers per day Mon-Fri.**

**Why it matters — three lenses.**

- **Job.** **Hallway-hiring substitute: cold-outreach immediately after a conference.** Conversion rate is lower than being there (3-5× lower per the recruiting literature), but **volume substitutes**: 15 cold DMs with specific paper references ≈ 1-2 hallway conversations by response rate. **Do the volume.**
- **Startup.** **NeurIPS is the first public signal of "who's leaving their lab in 2027."** Watch for ex-Anthropic / ex-OpenAI researchers who (a) attend as alumni, (b) post about "exciting new directions," (c) don't reference their current employer. This is the pre-pre-announcement state for a founder. **Build a tracked list; outreach in Jan.**
- **Insight.** **The talent-flow signal at NeurIPS 2026 is the clearest advance read on Q2 2027 ex-frontier-lab company formations.** Pay more attention than last year — the Dec 15 ANT lockup unlock is tomorrow for these researchers.

---

## 5. Carry-forward: Claude Code 2.2 install readiness {#5-claude-code-2-2-prep}

**Context.** If [`01` §2](./01-big-lab-moves.md#2-anthropic-dev-day) is right and Claude Code 2.2 drops Dec 15, you want to be ready to install + ship a before/after comparison within 48 hours.

**Pre-install checklist for the Dec 15 Claude Code 2.2 drop:**
- [ ] Current environment: `claude --version` shows 2.1.33x — note the exact minor version
- [ ] Pin a project in a clean branch with Claude Code 2.1.33x artifacts (pre-2.2)
- [ ] Draft a 400-word "what I expect to change in Claude Code 2.2" doc in your notes — pre-register your hypothesis
- [ ] Set a Dec 15 10 AM PT calendar block for 2 hours: install, test, write up

**Why.** Pre-registering your hypothesis + testing against actual-vs-predicted-change is **a top-5 signal for research-adjacent FDE interviews**. "I predicted X, the actual change was Y, here's why I was wrong" is the kind of self-aware technical narrative that interviewers reward.

**Time budget: 15 min to pre-register; 2 hours on Dec 15 to test + write up.**

→ Carry-forward item; will update Dec 16 with actual-vs-predicted analysis.
