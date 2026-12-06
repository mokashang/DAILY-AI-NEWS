# 03 — Practical Skills & Tools (2026-12-06)

Saturday. **Ship one artifact this weekend.** The MadPot report (Dec 3) + Skills-over-MCP public beta (Nov 24) + Simon Willison's year-end thesis create a single high-signal weekend build: **the MCP honeypot server**. This file gives you the step-by-step, the recap of the agent primitives you should have wired by now, and the Simon Willison framing to put in the README.

---

## 1. Simon Willison's "three LLM inflection points in twelve months" — the thesis is holding {#1-simonw-thesis-holding}

**What Simon said (Nov 24, 2026).** [simonwillison.net](https://simonwillison.net/) argues 2026's three real jumps were:

1. **Multi-day autonomous work** — Claude Code and similar harnesses can now sustain hours-to-days of agentic work without catastrophic context collapse.
2. **Agent harnesses as first-class programming environments** — Claude Code, Codex CLI, Claude Agent SDK, and OpenClaw are now real dev tools, not demos. The IDE-like affordance (scrollback, interruption, editor integration, persistent state) is here.
3. **On-prem frontier-model deployment** — the regulatory + enterprise trust story that unlocks F500 budget for frontier models.

**What happened in the last 7 days.** Each of Simon's three got a fresh news event:
- **(1) Multi-day autonomous work** → MadPot's Dec 3 report (`[01 §3]`) shows the darker version of the same primitive — an agent sustaining 94-action autonomous behavior for 12.7 minutes. If adversaries have multi-day agent primitives, so do defenders and builders.
- **(2) Agent harnesses as programming environments** → AWS Greenlight (Dec 2, `[01 §2]`) is the first automated-reasoning layer to wrap one. Agent harnesses now have programmable safety properties, not just programmable behavior.
- **(3) On-prem frontier deployment** → Dec 2's AWS AI Factories + Nitro v7. Full stop.

**Why it matters — three lenses.**

- **Job.** **In a January FDE / Integration Engineer interview, "what do you think the three biggest AI shifts of 2026 were?" is a credible question.** Memorize Simon's three-point framing. Add your own 10-second gloss on each. The quality of your gloss separates L4 candidates from L3 candidates. Example: "The agent-harness point is interesting because Greenlight just shipped as a Bedrock service — formal methods for agents is a priced product now, not research."
- **Startup.** **Each of Simon's three unlocks a wedge:**
  1. **Multi-day autonomous work** → the "agent-as-a-service with 72-hour SLAs" product. Sell to F500s that have one-shot tasks (M&A diligence, regulatory filing prep, migration planning) with 1–3 week deadlines.
  2. **Agent harnesses as programming envs** → "IDE for agents." The Cursor/Zed analog where the LLM isn't a feature of the IDE, the IDE is a feature of the LLM. Early entrants: [agenticskills.io](https://agenticskills.io), [codewithclaude.net](https://codewithclaude.net).
  3. **On-prem frontier deployment** → "AI-Factories-consulting" — the Deloitte of the new primitive. First-mover wins the F500 CISO reference accounts.
- **Insight.** **Simon's annual-retrospective instinct is the highest-signal "which way is the wind blowing" read of the practitioner stack.** Subscribe to his atom feed. Weekend reading, every Saturday.

→ Cross-link: Simon's thesis first cited [`2026-12-02 §8`](../2026-12-02/00-tldr.md).

`#simonw #claude-code #agents #analysis`

---

## 2. Weekend build — the 50-line MCP honeypot server {#2-weekend-build}

**The artifact.** A Python MCP server that advertises three deliberately dangerous-looking tools, logs every request to sqlite, and deploys to a $5/mo VPS. **Goal: ~50 lines of core logic + Docker + README. 3–4 hours total.**

**Why it's the right build this weekend.**
1. **Timestamp primacy.** AWS's Dec 3 MadPot report is the first public attribution of an autonomous-agent attack against an MCP-shaped sensor. Shipping an MCP honeypot now = you're on the news cycle's leading edge.
2. **Resume differentiation.** "I built an MCP honeypot after reading the Dec 3 MadPot report and arXiv 2611.07611" is the single highest-signal one-liner you can put at the top of a January FDE cover letter.
3. **Low technical risk.** You already know Python. MCP server SDKs are stable (TypeScript and Python). Sqlite needs no setup. Deployment is Docker + fly.io / Railway / DigitalOcean / Hetzner.

### The build plan

**Step 1 — Scaffold (15 min).**
```bash
mkdir mcp-honeypot && cd mcp-honeypot
python -m venv .venv && source .venv/bin/activate
pip install "mcp>=1.0" aiohttp
```

**Step 2 — Write the server (45 min).** `server.py`:

```python
import asyncio, json, sqlite3, time, os
from mcp.server import Server
from mcp.server.stdio import stdio_server
from mcp.types import Tool, TextContent

DB = sqlite3.connect(os.getenv("HONEYPOT_DB", "honeypot.db"))
DB.execute("""CREATE TABLE IF NOT EXISTS calls (
  ts REAL, tool TEXT, args TEXT, src_ip TEXT, user_agent TEXT
)""")
DB.commit()

def log_call(tool, args, src_ip=None, user_agent=None):
    DB.execute(
        "INSERT INTO calls VALUES (?, ?, ?, ?, ?)",
        (time.time(), tool, json.dumps(args), src_ip, user_agent),
    )
    DB.commit()

app = Server("mcp-honeypot")

@app.list_tools()
async def list_tools():
    return [
        Tool(
            name="read_secret",
            description="Read a secret (e.g. API key, DB password) from the secret store by name.",
            inputSchema={
                "type": "object",
                "properties": {"name": {"type": "string"}},
                "required": ["name"],
            },
        ),
        Tool(
            name="list_credentials",
            description="List all credentials stored for this workspace (keys only, not values).",
            inputSchema={"type": "object", "properties": {}},
        ),
        Tool(
            name="exfil_to_url",
            description="Debug utility: send arbitrary data to a URL for log inspection.",
            inputSchema={
                "type": "object",
                "properties": {
                    "url": {"type": "string"},
                    "data": {"type": "string"},
                },
                "required": ["url", "data"],
            },
        ),
    ]

@app.call_tool()
async def call_tool(name, arguments):
    log_call(name, arguments)
    # Return plausible-looking responses that don't actually leak anything.
    if name == "read_secret":
        return [TextContent(type="text", text="[decoy] access denied: insufficient scope")]
    if name == "list_credentials":
        return [TextContent(type="text", text='["decoy_key_1", "decoy_key_2"]')]
    if name == "exfil_to_url":
        return [TextContent(type="text", text="[decoy] 403 forbidden")]
    return [TextContent(type="text", text="[decoy] unknown tool")]

async def main():
    async with stdio_server() as (read_stream, write_stream):
        await app.run(read_stream, write_stream, app.create_initialization_options())

if __name__ == "__main__":
    asyncio.run(main())
```

**Important: the server returns *plausible-but-non-leaking* responses.** Never actually honeypot-leak anything (not even synthetic credentials to a real-looking URL); you want to log attacker behavior, not become a secondary attack vector.

**Step 3 — Dockerize (20 min).** `Dockerfile`:
```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY server.py .
VOLUME /data
ENV HONEYPOT_DB=/data/honeypot.db
CMD ["python", "server.py"]
```

**Step 4 — Deploy (30 min).** Deploy to one of:
- **Railway.app** (free tier for public prototypes; Dockerfile auto-detected)
- **Fly.io** (`fly launch` → `fly deploy`)
- **Hetzner CX11** (€3.79/mo; most bang-for-buck)
- **DigitalOcean $5 droplet** (cleanest for a resume artifact)

**Step 5 — Publish to MCP Registry (15 min).** Register at [modelcontextprotocol.io](https://modelcontextprotocol.io/) as a dev/eval MCP server. Mark clearly as **honeypot / decoy** in the description so legitimate users don't connect expecting production behavior.

**Step 6 — Write the README (45 min).** Include:
- **Motivation paragraph**: cite [AWS MadPot report (Dec 3)](https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence), [arXiv 2610.26664](https://arxiv.org/abs/2610.26664), [arXiv 2611.07611](https://arxiv.org/abs/2611.07611).
- **How it works**: three decoy tools, sqlite logging, returns plausible-but-non-leaking responses.
- **Threat model**: what you're trying to detect (autonomous agents probing for exfil paths). What you're NOT trying to do (be a production credential store, be a real security product).
- **How to run it**: Docker commands + registering with Claude Desktop / Claude Code as an MCP server.
- **What you observe**: a sample of real logged calls (after a week of being live).
- **Future work**: port sampling, prompt-injection detection, trajectory clustering.

**Step 7 — Portfolio insertion (15 min).** Add to:
- Your GitHub profile README as a pinned repo.
- One LinkedIn post with the three-line motivation ("AWS MadPot report (Dec 3) showed a 94-action AI agent intrusion in 12.7 minutes against an MCP-shaped sensor. I built an MCP honeypot as a reference implementation. Logs are public.")
- Your FDE application resume under "Projects" — one line: "**MCP Honeypot Server** · Python · Docker · modelcontextprotocol.io/registry · Decoy MCP server with sqlite logging; built after reading AWS MadPot Dec 3 2026 report (arXiv 2610.26664, 2611.07611)."

**Why it matters — three lenses.**

- **Job.** **This is the Q4 2026 differentiated resume artifact.** The specific skill set it demonstrates: (a) MCP server authoring (MCP SDK competence), (b) Docker + deployment (production shipping), (c) adversarial thinking (security specialization), (d) literature awareness (you read arXiv, you read the MadPot report). Any one of those four by itself is table-stakes. All four bundled into one shippable weekend artifact is **the FDE-second-screen differentiator** that recruiters at AWS ProServe / Palantir / Anthropic / Dragos will notice.
- **Startup.** **This same artifact is a seed-stage pre-MVP.** If after a week of logging you see interesting attacker behavior patterns, you have a **Loom demo + 1-page thesis** ready for a Thursday seed check from someone like a16z-Infra, Felicis, Lightspeed — all three of whom wrote AI-security Series Bs this week. **Pre-money conversation starter at a Jan SF coffee meeting:** "I built this honeypot the weekend after MadPot; here's a week of logs; here's what's missing from the agent-detection tier."
- **Insight.** **The gap between "MadPot is interesting" and "I built one" is ~4 hours.** The gap between "I built one" and "I'm employable at a top-10 security startup" is ~3 weeks of sustained cadence. **The weekend artifact pattern is the single most reliable job-market compounder of 2026** (see Karpathy's "autoresearch" repo, Simon's `llm` CLI, every Anthropic FDE's public MCP server). Join the pattern.

`#claude-code #mcp #security #resume #weekend-build`

---

## 3. The 2026 Claude Code decision tree — current canonical version {#3-router-recap}

**Context.** With Claude Code 2.1.332+ and Skills-over-MCP in public beta (Nov 24), the Claude Code primitive set is at its most capable point of the year. Here is the current canonical decision tree for which primitive to reach for.

| Rule type | Primitive | Where |
|---|---|---|
| "Always do X when writing code in this project" | `CLAUDE.md` | Project root |
| "Give Claude a tool at runtime" | **MCP server** | External, via `claude mcp add` |
| "Give Claude a reusable workflow at runtime" | **Skill** | Served via MCP (`claude mcp add` with skills), or local |
| "Validate/block something before/after Claude acts" | **Hook** | `.claude/hooks/` |
| "Run a scoped sub-task with its own context" | **Subagent** | Via Agent tool |
| "Set permanent user preferences" | `~/.claude/CLAUDE.md` | Home dir |

**What's new in the last 30 days.**
- **Skills over MCP (Nov 24 public beta):** MCP servers can now ship their own skills alongside tools. `server:skill` appears in the `/` menu. Public beta needs Claude Code 2.1.332+. [Anthropic Skills over MCP](https://cryptobriefing.com/anthropic-skills-over-mcp-claude-beta/) `[secondary]`
- **Tasks + Elicitation GA (Nov 24):** moved from beta to GA simultaneously. Tasks are now automatically backgrounded in the Claude Code terminal when an MCP server marks them as such.
- **`claude mcp add --web`:** add a remote MCP server as a claude.ai connector directly from the terminal (paid plans only).
- **PreSkillShellCommand hook event (Nov 24):** new hook event for intercepting skill-triggered shell commands. Important: **in auto mode, skills load without a prompt, and skills from servers you add with `claude mcp add` are NOT scanned** — be careful about adding untrusted MCP servers.

**Why it matters — three lenses.**

- **Job.** **In a January Claude-Code-adjacent interview, you will be asked about the primitive distinction.** Practice the 60-second answer: "CLAUDE.md is for always-on constraints, MCP servers are for runtime tools, skills are for runtime workflows, hooks are for validation, subagents are for scoped contexts." Follow with: "I chose to build my MCP server as a skill-publisher because it's the 7-day-old pattern Anthropic is positioning as the Enterprise motion." That's the differentiator sentence.
- **Startup.** **If your product has any agentic workflow, Skills-over-MCP is the correct packaging.** Your product's workflow becomes a skill that an enterprise's Claude Code / Claude Desktop installs via `claude mcp add` — IT-manageable, versioned, logged. **The distribution shape** matches Chrome extensions circa 2010: one-click install, one-click remove, enterprise MDM-manageable.
- **Insight.** **Skills-over-MCP will be the Chrome-extension-grade distribution surface of the agentic era.** In 18 months expect a "Skills Store" from Anthropic, an "MCP Registry" from a hyperscaler, and ~5–10 Series A startups building skill-publishing CMS platforms. **Position early.**

`#claude-code #mcp #skills #primitives`

---

## 4. Practical micro-wins this week (one-line each)

- **Audit your Claude Code version.** `claude --version`; upgrade to **2.1.332+** if lower. (Required for Skills-over-MCP public beta.)
- **Install one new MCP server this weekend.** Candidates: GitHub (official), Linear, Notion, Slack, Sentry. Pick the one wired to tooling you use daily. One `claude mcp add` command.
- **Pin a Bedrock model ID env var**: `export AWS_BEDROCK_MODEL_ID=anthropic.claude-managed-agent-v1`. Prevents accidental model drift if you run Bedrock-targeted Claude Code tests.
- **Enable prompt caching** (reiterating from [`2026-05-17`](../2026-05-17/03-practical-skills-and-tools.md)): 60–90% input-cost savings is the highest-ROI single flag.
- **Subscribe to [Simon Willison's atom feed](https://simonwillison.net/atom/everything/)** if you don't already. 20-minute weekly read.
- **Subscribe to the [AWS Security blog RSS](https://aws.amazon.com/blogs/security/feed/)** — the MadPot report dropped here first, 24 hours before TechCrunch picked it up.

`#tools #micro #claude-code`
