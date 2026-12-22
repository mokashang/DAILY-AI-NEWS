# 03 — Practical Skills & Tools (2026-12-21)

What a working AI engineer or founder should actually *do* this week. Three plays — each shippable in a weekend, each tied to a Dec 15–20 primitive shipping.

---

## 1. Skills-over-MCP is GA (Claude Code 2.1.353) — ship the first community MCP-with-skill {#1-skills-ga}

**What happened.** Dec 18, 2026 — **Claude Code 2.1.353** takes Skills-over-MCP out of beta. Pro/Max/Ultra plans default-on today; Team/Enterprise defaults-on **Jan 21, 2027**. See [`01` §4](./01-big-lab-moves.md#4-claude-code-253) for the full rundown.

**The install (3 minutes):**

```bash
# Pin Claude Code to 2.1.353 (or latest)
npm install -g @anthropic-ai/claude-code@^2.1.353

# Verify
claude --version
# expected: 2.1.353 or newer

# If you're on Team/Enterprise, enable skills now (don't wait for Jan 21):
#   Admin console → Workspace → Advanced → "Enable MCP skills (preview)"
```

**The build (one weekend, 6–10h):**

Build an MCP server that exposes **one skill** alongside tools. Server stub:

```python
# mcp_skill_server.py — minimal MCP server with one skill
from mcp.server import Server
from mcp.types import Tool, Skill

app = Server("review-pr-diff")

@app.list_tools()
async def list_tools():
    return [Tool(
        name="fetch_pr_diff",
        description="Fetch the diff of a GitHub PR by owner/repo/number",
        inputSchema={
            "type": "object",
            "properties": {
                "owner": {"type": "string"},
                "repo": {"type": "string"},
                "number": {"type": "integer"},
            },
            "required": ["owner", "repo", "number"],
        },
    )]

@app.list_skills()
async def list_skills():
    return [Skill(
        name="review-pr-diff",
        description=(
            "Review a pull request diff for correctness, security, and style. "
            "Use when the user asks to review a PR, or when a tool returns a "
            "diff that looks like a PR."
        ),
        body="""\
# Reviewing a PR diff

1. Fetch the diff with `fetch_pr_diff`.
2. Apply a four-dimension review:
   - **correctness**: does the change produce the stated behavior?
   - **security**: does it introduce injection / auth / secret-leak risk?
   - **testing**: are there tests that cover the new path?
   - **style**: is it consistent with the repo's conventions?
3. Return a numbered findings list, most-severe first.
4. If no findings survive verification, return an empty list.
""",
    )]
```

**The ship checklist (Dec 21 → Jan 4, i.e., two weekends):**

- [ ] Server runs locally; `claude mcp add` wires it in
- [ ] Skill loads on-demand when invoked (verify with Claude Code `/mcp` debug view)
- [ ] One eval case written: given a sample PR diff, does the harness correctly fire the skill?
- [ ] README: **why this primitive matters**, how to install, three example usages
- [ ] Repo public, MIT license, `README.md` + `LICENSE` + `pyproject.toml` or `package.json`
- [ ] GitHub topic tags: `mcp`, `mcp-server`, `claude-code`, `anthropic`, `skills`
- [ ] Short LinkedIn post announcing the ship, tagged `#MCP #ClaudeCode #SkillsOverMCP`

**Why it matters — three lenses.**

- **Job.** **The window to be publicly-known for shipping an MCP server with an embedded skill is ~30 days.** By Jan 21 (Team/Enterprise default-on), the first wave of commercial MCP servers will have shipped and the "first mover" lane closes. **This is a direct resume-line upgrade: "Shipped first community MCP server with embedded skill (Dec 2026), 2.1.353-compatible, [N] GitHub stars."**
- **Startup.** **The MCP-marketplace wedge is still open.** No one has shipped (a) a discoverability / search layer for MCP servers, (b) a quality / safety rating system for MCP skills, (c) a Docker-for-MCP packaging format. **If you want to build infrastructure-for-AI-tooling in 2027, this is where to start — before Anthropic itself ships a first-party version, which they will, within 6 months.**
- **Insight.** **Skills are the "promp-compilation" primitive for 2027.** The industry has been looking for the right abstraction between (a) a raw prompt (too fragile) and (b) a full agent framework (too heavy). Skills — reusable, installable, invocation-triggered prompt bodies — are the answer. **Every AI tooling project you touch in 2027 will either support skills, be deprecated by something that does, or be a compile-target for skills.** Position for it now.

→ Cross-link: full install + security gotchas in [`01` §4](./01-big-lab-moves.md#4-claude-code-253).

---

## 2. OpenAI Skydive (Dec 14) — ChatGPT macOS computer-use mode, 10× faster {#2-openai-skydive}

**What happened.** Dec 14, 2026 — OpenAI launched **Skydive**, a mode in the **ChatGPT desktop app for macOS** that lets ChatGPT **watch your screen and control the computer by voice or text**. Claimed **10× faster** than OpenAI's prior CUA (Computer-Using-Agent).

[Zapier blog — "OpenAI Skydive"](https://zapier.com/blog/openai-skydive/) `[analysis]` · [MacRumors — "OpenAI Skydive real-time Mac control"](https://macrumors.com/2026/12/14/openai-skydive-real-time-mac-control) `[secondary]` · [BetaNews — "OpenAI Skydive ChatGPT Mac voice control"](https://betanews.com/article/openai-skydive-chatgpt-mac-voice-control/) `[secondary]` · [TalkAndroid — "OpenAI Launches Skydive, Letting ChatGPT Control Your Mac"](https://www.talkandroid.com/540552-openai-skydive-chatgpt-computer-use-mac/) `[secondary]` · [CryptoBriefing — "OpenAI's Ari Weinstein and Frontier Interfaces team launch Skydive"](https://cryptobriefing.com/openai-skydive-ari-weinstein-computer-interface/) `[analysis]` · [learn.chatgpt.com docs](https://learn.chatgpt.com/docs/features/skydive) `[primary]`

**Install + first run (10 minutes, if you're on ChatGPT Pro):**

1. Update the **ChatGPT desktop app on macOS** to the latest version.
2. Click the new **Skydive icon** in the bottom-left corner of the chat input.
3. Grant three macOS permissions:
   - **Screen Recording** (required)
   - **Accessibility** (required — for clicks + keypresses)
   - **Microphone** (optional — for voice input)
4. Give it a task. Reported strong early use cases: file organization, calendar scheduling, cross-app data moves, form-filling.

**Access eligibility (as reported; conflicts in sources):**
- **ChatGPT Pro:** Available **outside** the EU/UK/Switzerland. (EU users excluded due to DSA/AI Act.)
- **ChatGPT Business Premium:** Available **worldwide**.
- **Free / Plus / Team:** Not available.
- **Windows:** "Coming soon" (no date).

**Privacy notes (per OpenAI help docs):**
- Screen captures, video, mic audio **never saved**.
- **Transcripts, screen summaries, and action logs may be retained if safety checks flag concerns**.
- Default behavior: start/stop is user-initiated per session; no background always-on mode.

**What to actually do with it this week (portfolio-grade):**

Record a **2-minute screen capture** of Skydive doing one real task that would take you 10+ minutes manually. Candidate tasks:
- Export last 30 days of Gmail subject lines to a CSV
- Fill a Google Form with data from a spreadsheet
- Audit your Mac's `Downloads` folder — categorize by file type, move images to a dated subfolder
- Deduplicate your browser's open tabs by comparing titles

**Upload to YouTube or Loom; link from your portfolio.** This is the kind of demo that gets picked up by AI aggregator newsletters in Jan — early-mover artifact for a 10-day-old product.

**Why it matters — three lenses.**

- **Job.** **"Computer-use agent" is now a real product category, not a demo.** Skydive is the first consumer-grade computer-use agent with sub-second latency (per OpenAI's 10× claim). **For interview prep:** being able to speak to **(a) how Skydive differs from Claude's Computer Use mode (which has been in beta since Oct 2024), (b) the three-permission model and privacy trade-off, (c) the "10× faster" claim and what it implies about the underlying model**— that is signal-grade for FDE / Solutions / Applied-AI roles at OpenAI, Anthropic, and the agent-platform startups.
- **Startup.** **The desktop-agent lane just got a dominant incumbent for macOS**. If your startup is "GPT-wrapper computer-use agent", pivot: either (a) **cross-platform** (Linux, which Skydive doesn't ship), (b) **enterprise-managed** (Skydive's SSO / audit-log / policy story is thin), (c) **vertical** (Skydive-for-video-editing, Skydive-for-CAD, Skydive-for-trading-terminals). **Skydive does not yet work in sandboxed virtual desktops — if your agent runs in isolated envs (Docker, VNC, Browserless), you have at least 6 months of differentiation.**
- **Insight.** **"AI agent" is bifurcating into (a) desktop operator, (b) browser operator, (c) developer harness.** Skydive is the strongest signal yet of (a). Claude Code + Factory + Cognition is (c). Chrome's Gemini mode + Perplexity Comet + OpenAI browser is (b). **The three lanes have different latency, trust, and monetization curves — 2027 winners will specialize, not try to do all three.** For your career: pick a lane, don't be "generalist AI-agent engineer."

---

## 3. Ship this week: three concrete plays, pick one {#3-ship-this-week}

Choose one, based on what's missing from your portfolio:

### Play A — MCP server with skill (highest resume ROI if you don't have one)

See [§1](#1-skills-ga). **Timeline: Dec 21 → Jan 4. Target: public GitHub repo, 2.1.353-compatible.**

### Play B — Skydive demo clip (highest reach ROI if you have ChatGPT Pro)

See [§2](#2-openai-skydive). **Timeline: Dec 21 → Dec 25. Target: 2-min Loom / YouTube unlisted, linked from portfolio.**

### Play C — Claude Conjectures reading list (highest signal-depth ROI if bio-adjacent)

1. Open the Conjectures catalog (via [Anthropic news](https://www.anthropic.com/news) or the technical paper link in [`02` §3](./02-new-emerging.md#3-claude-conjectures)).
2. Shortlist **3 conjectures** adjacent to any CS/bio course you've taken (e.g., comp-neuroscience, bioinformatics, protein folding).
3. For each, write a one-paragraph **"what would you measure to confirm this"** take, cite the relevant techniques, estimate wet-lab cost.
4. Package as a Gist or short blog post titled **"Three Claude Conjectures I'd Run First (and Why)."**

**Timeline: Dec 21 → Jan 4. Target: public Gist / Notion / blog, linked from portfolio.** This is a lower-volume play but very high signal for Anthropic AI-for-Science hires.

---

## 4. Carry-forward: Bedrock cost-header logger {#4-bedrock-logger-status}

From [`2026-12-02` §3](../2026-12-02/03-practical-skills-and-tools.md#3-ship-this-week): the 60-line Bedrock cost-header logger was the practical ship target. **Status check:** if you shipped by Dec 7, add a **Fairwind Beacon equivalent** (see [`01` §3](./01-big-lab-moves.md#3-gemini-titanium)) note to the README — "this pattern will generalize to Google Fairwind Beacon-tier tenant observability in Q1 2027." That's a one-line forward-pointer that makes the artifact dual-primitive (AWS + Google) instead of AWS-only.

**If you didn't ship Dec 7:** deprioritize. Dec 18's Skills-over-MCP GA is the higher-ROI primitive this week.

---

## 5. Install rollup — pin everything to this week's versions

```bash
# Claude Code to current
npm install -g @anthropic-ai/claude-code@^2.1.353

# llm CLI (Simon Willison's) — Dec cadence has been monthly, pin to most recent
pipx install --force llm

# OpenAI CLI (if you use it)
pipx install --force openai

# MCP Python SDK (for building servers)
pip install --upgrade mcp

# Bedrock SDK (if still on that stack)
pip install --upgrade boto3

# Playwright (for testing Skydive-style desktop automation flows)
pip install --upgrade playwright
playwright install chromium
```

**Save as `./scripts/pin.sh` in your `~/dotfiles`; re-run on first-of-month.**
