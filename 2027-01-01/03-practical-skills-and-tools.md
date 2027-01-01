# 03 — Practical Skills & Tools (2027-01-01)

Three shippable artifacts today, each calibrated to a live event. **New Year's Day is a high-leverage publishing day** — most working engineers are not shipping, so a Jan 1 push carries a **2–3× recruiter-view multiplier for Monday Jan 4 morning DMs**.

---

## 1. 90-minute build: AB-853 Scanner (Hugging Face / GitHub repo → compliance diff) {#1-ab-853-scanner}

**Why.** **AB 853 is live today** ([`01` §1](./01-big-lab-moves.md#1-ab-853-live)). Every open-weight hosting platform has to publish four disclosures per model. **No tool exists yet** that reads a model repo and emits an AB-853 compliance diff. The first competent open-source implementation in Jan 1–5 gets cited in every AB-853 LinkedIn post for the following month.

**What to build (one file, one CLI).**

```bash
# scanner/main.py
python -m ab853_scanner scan huggingface://meta-llama/Llama-5-8B-Instruct
python -m ab853_scanner scan github://ggml-org/llama.cpp/releases/tag/b4872
```

**Checks (four, matching the AB-853 obligations):**
1. **Developer disclosure:** model card names a legal entity or verified individual? `README.md` or `model_card.md` has an `## About` / `## Organization` section?
2. **Training-data summary:** presence of `## Training Data` section with sources, categories, date range?
3. **Capability + safety eval disclosure:** presence of `## Evaluations` section with CBRN / cyber / self-improvement subsections (or equivalents)?
4. **Takedown contact:** presence of a `CONTACT` / `REPORT_ABUSE` / `legal@` link?

**Output format.** Emit a JSON compliance diff + a one-page Markdown report. Each missing item includes the AB-853 subsection reference.

**Why it beats the obvious prior art.** Hugging Face model cards have been around since 2022, but **they're a convention, not an audit format**. The AB-853 scanner is the first tool to grade them against a legal spec rather than a documentation convention.

**Ship checklist.**
- [ ] One-line `pipx install ab853-scanner`
- [ ] `--format markdown` flag for copy-paste-into-PR output
- [ ] `--ci` flag that exits non-zero on failure (for GitHub Actions)
- [ ] README with 3 example runs on public Hugging Face repos
- [ ] A 300-word blog post: *"I built an AB-853 compliance scanner on Jan 1. Here's what 10 popular open-weight repos got wrong."*

**Estimated time.** 90 minutes for a Python CLI with `huggingface_hub` + `PyGithub`. Add 30 minutes for the blog post. **Target push: Jan 1 by 6 PM local.**

---

## 2. 45-minute build: Flash-Price-Shock Cost Telemetry Chart {#2-flash-cost-shock-chart}

**Why.** **Gemini Flash prices doubled at midnight** ([`01` §2](./01-big-lab-moves.md#2-flash-price-double)). Anyone whose routing stack included Flash as the cheap leg is overspending as of 9 AM Monday. **A public chart that shows the before-vs-after cost delta for a realistic agent workload will get 500+ impressions on X in the first 48 hours.**

**What to build.**

A Jupyter notebook (or Streamlit app) that:
1. **Seeds with a sample agent-trajectory dataset** (your own captured traces, or open-source traces from an existing eval set).
2. **Prices the trajectories against four routing stacks:**
   - (a) Flash-only (pre-change) — baseline
   - (b) Flash-only (post-change) — 2× of baseline
   - (c) Sonnet-5.6-only — +25% vs (a)
   - (d) Haiku-5.5-only — new winner on pure cost
3. **Emits one chart + a 3-row table** showing $/1000-runs for each routing stack, highlighted with the % delta vs baseline.
4. **Emits one "what I would route to after Jan 1"** paragraph at the bottom.

**Why it's more than a chart.** The Jan 5–9 recruiter scan window will surface anyone who shipped a Flash-price-shock artifact. The top-of-recruiter-feed positioning is the chart + one paragraph; the rest of the story is the repo that proves you can wire cost telemetry. You want both visible.

**Ship checklist.**
- [ ] Jupyter notebook or Streamlit app with one-command run
- [ ] `requirements.txt` (no exotic dependencies — pandas + matplotlib + requests)
- [ ] Sample traces committed to the repo (if you don't have your own, use [OpenAgents public traces](https://github.com/xlang-ai/OpenAgents) or the [AgentBench](https://github.com/THUDM/AgentBench) released set)
- [ ] One chart export as PNG (for X attachment)
- [ ] 200-word X thread draft scheduled for Mon Jan 4, 8 AM PT

**Estimated time.** 45 minutes for the notebook + 20 minutes for the X thread draft. **Target push: Jan 1 by 8 PM local.**

---

## 3. 30-minute upgrade: Add Skills to your shipped 2026 MCP server {#3-mcp-skill-upgrade}

**Why.** **Skills over MCP shipped GA in Claude Code 2.1.353 on Dec 18** ([`2026-12-31` §8](../2026-12-31/00-tldr.md) · [`2026-12-21` §3](../2026-12-21/03-practical-skills-and-tools.md)). If you shipped any MCP server in 2026, adding a `server:skill` to it today is the **single highest-leverage resume update you can make in 30 minutes**. Every Q1 FDE / Solutions / Integration interview will ask about Skills-over-MCP literacy.

**What to add.**

Pick one of your 2026 MCP servers. Add one skill that composes 2–3 of its tools into a workflow. Example — if your server exposes `list_issues`, `get_issue`, `comment_on_issue` for a support-ticket backend, add:

```yaml
# skills/triage-ticket.yaml
name: triage-ticket
description: Triage a support ticket by reading its history, looking for a matching resolved ticket, and drafting a reply.
steps:
  - tool: list_issues
    args: { status: "open", assignee: null }
  - tool: get_issue
    args: { id: "{{ ticket_id }}" }
  - tool: search_resolved
    args: { query: "{{ ticket_subject }}" }
  - prompt: "Draft a reply citing any matching resolved ticket. Assume the user is a CS grad student asking about an AI API."
```

**Why one skill is enough.** The portfolio-signal point is demonstrating you understand the **tools vs. skills distinction**: tools are atomic operations; skills are opinionated workflows over those tools. One well-named skill with a reasonable workflow proves the point. Ten skills just prove you have time.

**Ship checklist.**
- [ ] One `skills/<name>.yaml` (or equivalent per the [MCP Skills spec](https://modelcontextprotocol.io/specification/)) committed to the existing MCP server repo
- [ ] `declare_capabilities` or the equivalent registration call updated to emit the skill
- [ ] One-line CHANGELOG entry: *"Added `<skill-name>` skill per MCP 2026-07-28 Skills extension (Claude Code 2.1.353 GA 2026-12-18)."*
- [ ] Update your resume / portfolio README: *"Skills-over-MCP literate (Claude Code 2.1.353 GA)."*

**Estimated time.** 30 minutes if the server is yours and recent. 60 if you have to reacquaint yourself with the codebase.

---

## One thing to DO this Friday (New Year's Day)

→ **Pick ONE of the three above. Ship by midnight local.** The first two are new-year policy-event artifacts (AB 853 + Flash shock); the third is a 2026-portfolio upgrade. If you only have 30 minutes, do #3 — it's the highest leverage-per-minute. If you have 90 minutes, do #1 — it's the highest leverage-per-hour. If you have 45 minutes and want X impressions, do #2.

→ **Saturday Jan 2:** Draft the 400-word LinkedIn post for whichever artifact you shipped. Schedule for Mon Jan 4, 8 AM PT local.

→ **Sunday Jan 3:** Close the loop — submit 3–5 Anthropic / OpenAI / Palantir FDE applications before noon Mon Jan 4. The Jan 5 tranche unlock + first-trading-day positioning puts FDE recruiters in peak-scan mode on Mon–Tue.

→ **Mon Jan 4:** 8 AM PT local post goes live. 9:30 AM ET: first trading day of 2027 opens. Watch ANT for the first 30 minutes but don't let it eat your day.

→ **Tue Jan 5:** ANT second-tranche lockup opens. Watch LinkedIn for the first wave of ex-Anthropic "I've started a new company" posts in the 48 hours that follow.

---

## Watchlist — tool + SDK releases to pin to the calendar

- **Q1 2027, ongoing:** Claude Code 2.2.x — first minor after the Skills-over-MCP GA; expect enterprise-admin policy surfaces, HIPAA gating, Opus-4.7/Sonnet-4.6 compatibility (today: neither is supported).
- **Q1 2027, expected:** first first-party Anthropic mobile harness app (TestFlight or Play Store preview); the DSH Go AGPL 86.7K stars is the forcing function ([`02` §3](./02-new-emerging.md#3-harness-on-phone)).
- **Q1 2027, watch:** first Tier-1 MCP server (GitHub, Linear, Notion, Slack, Sentry) to publish an official skill library per the MCP 2026-07-28 Skills extension.
- **Jan–Feb 2027, watch:** first F500 Claude-on-prem pilot announcement (Nitro v7 + AWS AI Factories, announced Dec 2; [`2026-12-02` §1](../2026-12-02/01-big-lab-moves.md)); my base case is a single named customer announcement at an AWS public sector event in Feb.
