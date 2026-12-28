# 03 — Practical Skills & Tools (2026-12-11)

Three concrete plays this weekend: **upgrade Claude Code and audit what broke**, **ship a Nano-Banana-3-vs-Fable side-by-side**, and **draft the one-liner about FrontierCS 2 you'll actually say in a Q1 interview**.

---

## 1. Claude Code 2.1.334 → 2.1.335 → 2.1.336 shipped Dec 1–3 — upgrade path with gotchas {#1-claude-code-updates}

**What happened.** Three Claude Code releases went out in three days to catch up with the AWS re:Invent + Bedrock-managed-agent news:

- **2.1.334** (Dec 1) — 283 changes, 201 of them fixes. The large fix batch suggests consolidation after the Nov 25 Skills-over-MCP rollout. [Claudekit — "Claude Code 2.1.334"](https://claudekit.io/en/updates/claude-code-2-1-334/) `[aggregator]`
- **2.1.335** (Dec 3) — new MCP, desktop, sign-in, and file-preview capabilities; expanded hooks and audit tools. [Releasebot](https://releasebot.io/updates/anthropic/claude-code) `[aggregator]`
- **2.1.336** (Dec 3) — admin-managed hooks and status lines (enterprise policy knob), **Bedrock sign-in flow**, faster subagent starts. [Hav Optic tracker](https://www.havoptic.com/r/claude-code-2.1.336/index.md) `[aggregator]`

**Breaking change to know about (shipped in 2.1.333, still relevant).** Some `--allowedTools` / `--tools` multi-value usages now stall at launch. [Claudekit — "Claude Code 2.1.333"](https://claudekit.io/en/updates/claude-code-2-1-333/) `[aggregator]`. **If you run Claude Code in CI with tool-restriction flags, read this note before upgrading** or your pipeline will hang on first invocation.

**New: `REVIEW.md` support in local `/code-review`.** The skill now consumes a project-root `REVIEW.md` as a rubric if present — mirror of how `CLAUDE.md` works for general guidance. Put your team's review checklist there.

**New: Bedrock sign-in flow.** Replaces the Dec-2-era env-var setup ([`2026-12-02` §1](../2026-12-02/03-practical-skills-and-tools.md#1-claude-code-bedrock)) with `claude login --provider bedrock`. **Deletes 4 env vars** (`ANTHROPIC_BEDROCK_MODEL_ID`, `AWS_REGION`, `AWS_PROFILE`, provider toggle) from your shell. Cleaner, less leaky.

**Upgrade playbook (10 minutes):**
```bash
# Pin to 2.1.336
npm install -g @anthropic-ai/claude-code@2.1.336

# If you were on the Dec 2 env-var Bedrock setup, drop those:
# (comment out in .zshrc / .bashrc / direnv instead of deleting first time)
# export ANTHROPIC_BEDROCK_MODEL_ID=...
# export AWS_REGION=...
# export AWS_PROFILE=...

# Switch to the new sign-in flow
claude login --provider bedrock
# Follow the browser flow; grants a scoped session instead of long-lived env vars

# Sanity check
claude --provider bedrock -p "list files in cwd and summarize what this repo does"

# If CI breaks on --allowedTools multi-value, migrate to the single-value form
# (check your pipeline's exact invocation against the 2.1.333 release notes)
```

**Caveats.**
- Official changelog pages at [code.claude.com/docs/en/changelog](https://code.claude.com/docs/en/changelog) only indexed up through earlier releases at the time this edition was written — version numbers and dates here are tracker-reported (claudekit, releasebot, hav optic). **Verify against the live `claude --version` and the official changelog before relying on any specific feature.**
- The **"Claude Fable 5.1"** mentioned in some tracker summaries appears to be a tracker mislabel; Anthropic's shipped mainline for the Fable branch remains Fable 5.2 ([`2026-11-14`](../2026-11-14/01-big-lab-moves.md)).

**Why it matters — three lenses.**

- **Job.** **"Pinned to Claude Code 2.1.336 with Bedrock sign-in configured" on your resume or GitHub gist is a Q1 FDE recruiter filter-clearing bullet.** It says: you follow release notes, you upgrade in a controlled way, you know the enterprise auth flow. **These are the three things a hiring manager wants to know you can do independently.**
- **Startup.** **The admin-managed-hooks surface is the enterprise-policy integration point.** If you build any Claude Code-adjacent tool for enterprises, your Q1 differentiator is "we wrap admin-managed hooks so your security team can enforce a policy without the user seeing it." **This is ~1 week of engineering + a strong enterprise-sales talking point.**
- **Insight.** **Three releases in three days around a major enterprise-SKU launch (re:Invent) is now the frontier-lab release cadence.** Anthropic treats Claude Code like a product, not a dev tool; expect release velocity to stay at 2–3x/week through 2027. **Pin your versions, but subscribe to the release feed — "stale in 2 weeks" is a real risk for this stack.**

---

## 2. Nano Banana 3 vs Fable image — the weekend side-by-side {#2-nano-banana-vs-fable}

**What happened.** Google shipped Nano Banana 3 Dec 8 ([`02` §1](./02-new-emerging.md#1-nano-banana-3)), closing the last gap on the closed-image-model feature set — spot edit, 8K upscale, transparent backgrounds, **SVG export via API**.

**The weekend project.** Build a **side-by-side** of Nano Banana 3 and Anthropic's image stack (Claude Fable multimodal input + image generation; today still strongest at semantic understanding rather than pure synthesis). Format:

**One Google Sheet / Markdown table with four rows:**

| Prompt | Nano Banana 3 output | Claude Fable 5.2 output | Verdict (one line) |
|---|---|---|---|
| "A technical architecture diagram of a 3-tier web app with explicit labels" | [img] / [svg] | [img] | Which is readable at ½ resolution? |
| "Logo for a Series-A fintech named 'Rooted' in olive green" | [svg] / [png] | [png] | Which is iterable? |
| "Screenshot of a developer dashboard with 6 metrics tiles — fill with realistic SaaS metrics" | [img] | [img] | Which shows plausible numbers? |
| "Isometric illustration of a startup team of 5 around a whiteboard" | [img] | [img] | Which has no finger/eye artifacts? |

**Why this specific project.** The sheet is a portfolio bullet that reads as "I ran a controlled multi-model eval across the newest state-of-the-art image generation outputs" — which is **exactly the shape of the eval work frontier-lab FDEs do**. Takes 90 minutes. **Ship as a public GitHub README with the four comparison images inline.**

**Pro tip.** For the SVG-export side, open the generated SVG in **Figma or Illustrator** and screenshot the editability (visible path nodes). **The "AI output that is immediately editable" angle is what makes the SVG differentiator legible to non-AI audiences** — product managers, designers, non-technical hiring managers.

**Why it matters — three lenses.**

- **Job.** **Multi-modal AI engineering is the fastest-growing FDE sub-lane for Q1.** If your resume shows one shipped multi-modal artifact (text + image + audio), you clear the keyword filter for Anthropic Solutions, OpenAI Deployment, and Google DeepMind Applied Research reqs that otherwise require 2+ years of experience. **Ship this weekend.**
- **Startup.** **The vector-first AI design pipeline has no credible startup yet.** First-mover opportunity. **Pitch: "Figma plugin that generates SVG assets via Nano Banana 3 API, round-trip editable in Figma."** 2 weeks of work for a credible seed demo.
- **Insight.** **Model comparisons are becoming the dominant work product for AI engineers in 2026–2027.** The 2024 pattern was "I built X with GPT-4". The 2026 pattern is "I compared 4 models on X, here's the eval, here's why I picked Y." **Your portfolio should have 2–3 comparison artifacts by end of Q1.** This is one of them.

---

## 3. Ship this weekend — the four-item checklist {#3-ship-this-weekend}

Four concrete items. Each is 30 min to 3 hours. Ship all four by Sunday Dec 13.

**1. Upgrade Claude Code and journal-note what broke. (30 min)**
- `npm install -g @anthropic-ai/claude-code@2.1.336`
- Migrate Bedrock env vars → `claude login --provider bedrock`
- Write a 3-line note in your project journal: date, what upgraded, what broke, what you did. **Timestamped evidence for "how do you stay current" in Q1 interviews.**

**2. Ship the Nano Banana 3 vs Fable side-by-side. (90 min)**
- 4 prompts, 2 models each, 1 verdict column.
- Public GitHub repo with README + 8 images + 1 SVG.
- LinkedIn + X post with repo link. **"Built weekend eval of Google's new SVG-export image model vs Anthropic's multimodal stack"** is the post headline.

**3. Draft your FrontierCS 2 interview one-liner. (30 min, see [`04` §1](./04-research-progress.md#1-frontiercs-2) for source material)**
- One sentence: what FrontierCS 2 tests. (Take a published paper's research code, replace its central contribution, beat the authors' implementation on 48 tasks.)
- One sentence: what it found. (Claude Opus 5.5 scores 28/48; Gemini 4 Carbon + Argon tie at 26/48; the three frontier agents are statistically indistinguishable on this axis.)
- One sentence: why it matters. (Research-code autonomy at the frontier is now a 3-way tied race, so model selection is cost + ergonomics-driven for this workload — not capability-driven.)
- **Memorize this. Deploy in any "what have you been reading" Q1 interview question.**

**4. Resume line update: "Shipped Bedrock-native X in the week of ANT Nasdaq-100 inclusion (Dec 21, 2026)." (10 min)**
- Replace one old resume bullet with this dated claim. **The specificity of the date signals currency; signals you were paying attention when the ecosystem crossed the public-market threshold.**

**Total time budget this weekend: 2.5 hours.** All four items are independently interview-defensible. **Do all four, not two.** Compounding matters in Q1 recruiting.

---

## 4. Simon Willison's three-inflection-points frame — still your interview answer {#4-simon-inflection}

From [`2026-12-02` §2](../2026-12-02/03-practical-skills-and-tools.md#2-inflection-points): Simon's Nov 24 post enumerates (a) sustained multi-day autonomous work, (b) agent harnesses as programming environments, (c) on-prem frontier-model deployment. **The AWS re:Invent Day 1–2 news (Dec 1–2) retroactively confirmed point (c).** No new Simon post this week confirmed via search; his blog's December 2026 index wasn't indexed by the search engines queried, though his atom feed was. [Simon Willison on Claude tag](https://simonwillison.net/tags/claude) `[primary / practitioner]`.

**Carry-forward interview prep.** Pair Simon's 3 inflection points with the 3 arXiv papers from [`2026-12-02` §4](../2026-12-02/04-research-progress.md) for a complete "what's changed in 2026" answer.

---

## 5. MCP Skills + Tasks + Elicitation (public beta, carry-forward) {#5-mcp-skills}

From [`2026-12-01` §1](../2026-12-01/03-practical-skills-and-tools.md): Skills-over-MCP shipped Nov 24, Tasks + Elicitation GA. [The New Stack — "MCP + Skills + Tasks + Claude"](https://thenewstack.io/mcp-skills-tasks-claude/) `[secondary]`. **No new primitive this week.** The MCP spec current revision remains **2026-07-28** (stateless request/response).

**Still true: Claude Code ignores tool-permission + hook settings declared by MCP-served skills.** Gate at the server, not the client. This is the single most-missed gotcha when onboarding Skills-over-MCP to an enterprise.

---

## 6. Practical cost tip: the "did my frontier bill creep this month" audit {#6-cost-audit}

Fifteen-minute task; rotate monthly.

```python
# Pseudocode for the monthly frontier audit:
# 1. Pull last 30 days of Anthropic + OpenAI + Bedrock bills.
# 2. Group by API endpoint and by Claude Code session ID.
# 3. For each group, compute $-per-task, $-per-tool-call, $-per-session.
# 4. Flag any group that's 2x the 90-day moving average.
# 5. Diff by what changed: new model? new agent harness? new session count?
```

**Your personal baseline (end of November 2026):** Claude Code multi-day autonomous work typically runs **$0.10–$0.60 per task** on Claude Sonnet / Haiku; **$1–$8 per task** on Opus; **$0.30–$5 per Managed Agents invocation** depending on tool fan-out. [ServiceNow coding-agent cost study — "Sonnet 5 $1.19 vs Sonnet 5.5 $0.07 per attempt"](https://www.servicenow.com/community/developer-blog/benchmarking-coding-agents-on-the-now-platform-codebase/ba-p/3617861) `[analysis]` establishes the per-attempt cost ratio shift of ~17x from one model-version upgrade.

**If your December Claude bill is >20% higher than November with similar usage**, you likely upgraded a default model to a more expensive variant unintentionally during the Claude Code 2.1.334 → 2.1.336 cadence. **Audit this before Jan 1.**
