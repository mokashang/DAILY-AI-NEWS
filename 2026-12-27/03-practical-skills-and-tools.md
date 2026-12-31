# 03 — Practical Skills & Tools (2026-12-27)

Sunday is a good day for hands-on hygiene. Claude Code shipped ~20 versions in December; MCP Skills went GA; Opus 5.6 flipped to default; this morning there was an outage. All of this can be absorbed into a ~3-hour weekend session that materially levels up your portfolio for Q1 2027 screens.

---

## 1. Claude Code December recap — v2.1.333 → 2.1.355, MCP Skills GA, Admin Console for local sessions {#1-claude-code-december}

**What happened.** Claude Code shipped roughly **22 point-releases** across December 2026 (v2.1.333 on Dec 1 → v2.1.355 by Dec 23). The highlights: [Claude Code Changelog Archive](https://claude-world.com/changelog/) `[aggregator]` · [What's New in Claude Code: December 2026 updates](https://agentvera.dev/en/blog/claude-code-december-2026-updates/) `[aggregator]` · [Claude Code Release Notes — December 2026](https://www.havoptic.com/releases/claude-code/2026/12) `[aggregator]`

**The releases that change workflow.**

| Version | Date (approx) | What landed | Why it matters |
|---|---|---|---|
| **v2.1.336** | Early Dec | **Admin Console hooks + status lines for local sessions.** Hooks and restrictions saved in Admin Console now apply to local Code sessions. | **Enterprise policy now reaches the dev workstation.** Expect first interview question in Q1 2027. |
| **v2.1.340** | Mid Dec | **Admins can lock effort levels via managed settings.** | For Startup-tier builders: your free-tier effort ceiling is now admin-controlled when you're on a team plan. |
| **v2.1.349** | Dec 17 ish | **MCP event subscriptions in beta** + **up to 64 subagents at once**. | Multi-agent orchestration ceiling raised; subscription model unblocks real pub-sub flows between MCP servers. |
| **v2.1.353** | ~Dec 19 | **MCP Skills GA** — MCP servers now ship skills, by default on Pro/Max/Ultra. Team/Enterprise off until Jan 21, 2027 unless admin changes it. | **The headline event of December.** Builder-opportunity for Tier-1 MCP servers to publish skills. |
| **v2.1.354** | Dec 22 ish | **Opus 5.6 + Sonnet 5.6 as default.** Effort now starts at **medium**. `/release-notes` renamed `/changelog`. | **Pin to 2.1.354 or later** for Opus 5.6 default. |
| **~Dec 14 (beta)** | — | **`/eval-builder` (beta, paid plans)** runs `/code-review` on your past PRs. | Portfolio builder: run on your public PRs and commit the output. |
| **December (various)** | — | **`--stack` flag** for stacked branches on `/code-review`. | For contributors using Graphite / stacked-diff workflows. |
| **v2.1.355** | ~Dec 23 | Several sandbox and auto-mode checks tightened. | **Review your auto-mode scripts this weekend** — some will break silently. |

**The MCP Skills GA deserves its own paragraph.** [Anthropic — "MCP servers can now ship skills, run tasks, and more with Claude"](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more) `[primary]` · [Blog.bokvi — "Skills over MCP is GA: your MCP server now ships its manual"](https://blog.bokvi.com/blog/skills-over-mcp-ga/) `[aggregator]`. Before this: MCP servers exposed tools, and skills were a Claude-side primitive. After this: **the MCP server ships its own manual**, Claude loads the skill when it sees the server in use. **This is the biggest MCP primitive since Resources.** Implication: if you've shipped an MCP server, **ship a skill alongside it this weekend** — the first-mover advantage on well-documented MCP skills is real.

**Pin-points.**
- Pin Claude Code to **v2.1.354+** today — anything older gives you the pre-5.6 default.
- Review `/eval-builder` output on three of your past PRs — commit it to your public GitHub.
- If you ship an MCP server, add a `skills/` folder with at least two example skills.

**Why it matters — three lenses.**

- **Job.** **"Which Claude Code version are you on" is now a screen question.** The release pace means the right answer updates weekly; show you know the delta. Specifically: **the default-model flip from 4.5 to 5.6 is the easiest tell** that someone has or hasn't updated recently.
- **Startup.** **MCP Skills GA opens a "published skill" marketplace layer.** First-mover advantage on well-documented skills for Tier-1 servers (GitHub, Linear, Sentry, Notion, Slack, Postgres) is real. **Pitch: "The App Store for MCP skills"** — but execute as a seed-stage startup only if you have strong relationships to Tier-1 server teams; otherwise you'll just compete with the Anthropic + Claude directory.
- **Insight.** **Claude Code is running at 2-3 point releases per week.** This velocity is the tell for Anthropic's internal priority — Claude Code is the agent harness they bet most on, and point-release velocity means **it's where they ship first and unbuild later.** Follow the Claude Code changelog as your leading indicator for Anthropic product direction.

---

## 2. Dec 27 outage hygiene — what to do today if you used Claude Code or Cowork in the last 48 hours {#2-outage-hygiene}

**What happened.** Claude Code and Claude Cowork had a **~1 hour 55 minute outage** starting **~6:25 am ET on Sunday Dec 27, 2026**. [PC Guide — "Claude is back up: Anthropic confirms outage over after 1 hour and 55 minutes"](https://pcguide.com/news/is-claude-down-anthropic-confirms-problems-with-claude-code) `[secondary]`. Services restored; Anthropic noted that **some users may have recent files in their cloud sessions missing or damaged.**

**Checklist for this afternoon.**

1. **Open each cloud session you used Dec 25–27** and verify any files you edited are intact. If you see partial writes or missing files, **note which session**.
2. **Pull-and-commit anything live from the last 48 hours** into your local git. For Claude Code cloud sessions, `git status` inside the session; commit and push everything.
3. **Snapshot your Claude Code settings locally.** Run:
   ```bash
   cp -r ~/.claude ~/claude-backup-$(date +%F)
   ```
   This captures hooks, allowed/denied tool rules, memory files. If any were in-flight when the outage hit, the local copy is your source of truth going forward.
4. **Save your plugin and skill configs separately.** If you have custom plugins installed, confirm they still load after a Claude Code restart. Note which ones.
5. **Set a `/loop` or scheduled-task reminder to re-check this evening.** The status page can lag; the morning-outage recovery sometimes surfaces a late-afternoon aftershock.

**Why it matters — three lenses.**

- **Job.** **Real-world outage hygiene is a soft-skill differentiator.** In an FDE / Solutions Engineer interview, "what do you do when Claude Code goes down mid-deploy" has a real answer: the checklist above. Practice it today; recall it in Q1.
- **Startup.** **Your product must survive its provider's outage.** If your startup uses Claude Code as a build-time tool and the Dec 27 outage blocked your deploy, that's data. **Design for two providers** — add a Gemini or GPT fallback for the critical path. Multi-vendor is production discipline (per [`ME.md`](../ME.md)).
- **Insight.** **Cloud-session memory is still more fragile than file-system memory.** Even post-outage, cloud-session-recent files can be lost. **Rule of thumb for Q1 2027:** anything a scheduled task writes should land in git within 30 minutes of being written. **Scheduled tasks on cloud sessions should always commit-and-push as the last step.**

---

## 3. This weekend's ship-list — three artifacts, each under four hours {#3-ship-this-weekend}

**Context.** You're a CS grad student. Opus 5.6 just shipped. Opus 5.6 undercuts Fable 5.2 by ~10× on task cost. The interview season for Q1 2027 opens in ~3 weeks. Four hours this weekend produces three resume-signal artifacts.

**Artifact 1 — The 4-way flagship comparison doc (90 min).**

Write a single-page markdown that compares **Claude Opus 5.6, Claude Fable 5.2, GPT-6.3 Astra, Gemini Helium** on 10 real coding tasks. Include:

- **Price per task** (from Artificial Analysis).
- **Accuracy** (your own eval, measured by test pass-rate).
- **Latency** (P50 and P95, from Artificial Analysis or your own run).
- **Multimodal spec** (what each model natively handles).
- **One recommendation per task** ("I'd use X here because Y").

Commit to `public-github/ai-model-comparison-2026-12.md`. **Why this works for recruiters:** it demonstrates you know the current flagships by name, can read benchmarks critically, and can write about trade-offs.

**Artifact 2 — One MCP server that publishes a skill (90-120 min).**

Pick one of your existing tools you use daily (git PR creator, Linear-issue-opener, time-tracker, journal-entry-writer — anything). Wrap it as:

- An **MCP server** (3-4 tools).
- One **skill** (markdown with SKILL.md front-matter) that describes when to use the server, with 2 example invocations.

Follow the docs: [MCP servers can now ship skills](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more). Commit to a new repo named `mcp-<tool-name>-with-skill`. Push to your portfolio.

**Why this works:** MCP Skills GA is 8 days old. Public examples of "MCP server that bundles a skill" are rare. A recruiter searching MCP + Skill on your GitHub finds you and **you look like a 2027-current builder, not a 2026-ago one.**

**Artifact 3 — Opus 5.6 named in your resume + `/eval-builder` output committed (60 min).**

- Add "Claude Opus 5.6" by name to your resume (not generic "Claude" or "Anthropic models").
- Set Claude Code default to Opus 5.6.
- Run `/eval-builder` on three recent public PRs you authored (or commits if no PRs).
- Commit the generated eval files to a `code-reviews/` folder in your portfolio with a 1-paragraph README.

**Why this works:** It closes the loop on "do you actually use the newest tools or just talk about them." The `/eval-builder` output looks like real engineering artifact, not resume bullet points.

**Why it matters — three lenses.**

- **Job.** **Four hours produces three Q1-2027-timely signals.** The alternative is spending four hours on a long-form essay — more effort, less signal. Pick signals that time-stamp themselves: Opus 5.6, MCP Skill, `/eval-builder`.
- **Startup.** **Artifact 2 doubles as a product-market-fit dart for a seed-stage pitch.** If the MCP server + skill combo gets 50+ stars in two weeks, you have signal on what personal-productivity + skills-over-MCP looks like commercially.
- **Insight.** **The best resume artifact in Q1 2027 is one that can only be built with December 2026 tooling.** If a hiring manager sees your artifact uses Opus 5.6 + MCP Skills, they date-stamp you to the current frontier automatically.

---

## 4. Simon Willison's Dec 27 post — Armin Ronacher's end-of-year agentic-engineering review {#4-ronacher-review}

**What happened.** Simon Willison linked **Armin Ronacher's end-of-year review** of agentic engineering on Dec 27. [Simon Willison — "Endings and Beginnings" (Dec 27, 2026)](https://simonwillison.net/2026/Dec/27/endings-and-beginnings/) `[analysis]`

**Why I'm flagging it without reading first.** Armin (Flask author, Sentry co-founder, Rye/UV behind-the-scenes contributor) is a reliable signal-source on real builder-tooling adoption at scale. His end-of-year post is likely to argue (1) what worked for builders in 2026, (2) what tooling needs to come in 2027. **Read it this weekend alongside the comparison doc you write (Artifact 1).**

**Pattern:** Simon's Dec posts over the quarter also cover the GPT-6.3 Astra video/3D modeling release (Dec 13), the Opus 5.6 ranking quote (Dec 21), LLM-generated-UI anti-patterns (Dec 7), and a Datasette Advent video series with an Agent for SQLite analysis. These + Jack Clark's Import AI are the top-of-funnel for "what practitioners think in private" relative to lab-blog posts.

**Why it matters — three lenses.**

- **Job.** **Quote one Simon or Armin blog post by title in the cover letter / interview answer.** "I've been reading Armin Ronacher's end-of-year review" signals you're pattern-matching to the practitioner-conversation, not just lab blog posts.
- **Startup.** **Follow the Datasette Advent for the "AI assistant on top of SQLite" product shape.** Simon's Datasette Agent is a case study for the vertical-data-analyst-agent category.
- **Insight.** **The "what worked in 2026" post is where the implicit 2027 roadmap leaks.** Pattern-match Ronacher + Clark + Willison against the Anthropic / OpenAI changelogs and the paper-list this week to find the three themes you should be bettting on in Q1-Q2 2027.

---

## Sources this section

- [Anthropic — Skills over MCP GA announcement](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more) `[primary]`
- [Claude Code Changelog Archive (ClaudeWorld)](https://claude-world.com/changelog/) `[aggregator]`
- [What's New in Claude Code: December 2026 updates (agentvera.dev)](https://agentvera.dev/en/blog/claude-code-december-2026-updates/) `[aggregator]`
- [What's New in Claude Code: Dec 14–20, 2026 (aiparabellum.com)](https://aiparabellum.com/whats-new-in-claude-code-dec-14-20/) `[aggregator]`
- [Claude Code Release Notes — December 2026 (havoptic.com)](https://www.havoptic.com/releases/claude-code/2026/12) `[aggregator]`
- [Claude Code in December 2026, v2.1.334–346 (claude-world.com)](https://claude-world.com/articles/claude-code-december-2026-whats-new/) `[aggregator]`
- [PC Guide — Claude Code outage Dec 27](https://pcguide.com/news/is-claude-down-anthropic-confirms-problems-with-claude-code) `[secondary]`
- [Simon Willison — Endings and Beginnings (Dec 27)](https://simonwillison.net/2026/Dec/27/endings-and-beginnings/) `[analysis]`
- [Simon Willison — LLM UI Smells (Dec 7)](https://simonwillison.net/2026/Dec/7/llm-ui-smells/) `[analysis]`
- [Simon Willison — A quote from Artificial Analysis (Dec 21)](https://simonwillison.net/2026/Dec/21/artificial-analysis/) `[analysis]`
- [Blog.bokvi — Skills over MCP is GA](https://blog.bokvi.com/blog/skills-over-mcp-ga/) `[aggregator]`
