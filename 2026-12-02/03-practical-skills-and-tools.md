# 03 — Practical Skills & Tools (2026-12-02)

What a working AI engineer or founder should actually *do* this week. Three concrete plays, each shippable in a weekend.

---

## 1. Claude Code on Amazon Bedrock — the Day-2 marquee session {#1-claude-code-bedrock}

**What happened.** Anthropic's Day-2 marquee re:Invent session was **"Claude Code on Amazon Bedrock: ship a feature or orchestrate agents"**, held Dec 2 at The Venetian. [Anthropic at AWS re:Invent 2026](https://anthropic.com/events/anthropic-at-aws-re-invent-2026) `[primary]`.

**The thesis in one sentence.** **Claude Code becomes the Bedrock-native agent orchestration frontend** — the same coding harness Anthropic FDEs use internally (and that shipped `/plan` + SubagentStop + skills-over-MCP in November) is now wired to Bedrock Managed Agents + Bedrock Knowledge Bases.

**Why this matters for your stack.** Yesterday the question was "where do I run Claude Code?" Today the answer is "anywhere, including your AWS account, with your IAM policy, against your Bedrock-native tools." The deployment matrix now looks like this:

| Runtime | When to use |
|---|---|
| Local `claude` CLI | Your own machine, personal projects, fastest to iterate |
| Claude Code in VS Code / JetBrains | Pair-programming sessions, screenshare-review workflows |
| Claude Code on Managed Agents (direct platform) | Product-embedded agents against Anthropic API keys |
| **Claude Code on Amazon Bedrock Managed Agents** | **Enterprise deployment, IAM-governed, tools = Lambda / Step Functions / Bedrock KB** |
| Claude Code via AI Factories (on-prem Bedrock) | Regulated / defense / finance workloads, air-gapped |

**Install playbook (today, 5 min):**
```bash
# Pin Claude Code to 2.1.33x
npm install -g @anthropic-ai/claude-code@^2.1.33

# Wire Bedrock as the model provider
export ANTHROPIC_BEDROCK_MODEL_ID="anthropic.claude-managed-agent-v1"
export AWS_REGION="us-east-1"           # or your region
export AWS_PROFILE="your-sso-profile"   # must have bedrock:InvokeModel perms

# Confirm connectivity
claude --provider bedrock -p "list files in cwd"
```

**Gotcha.** Claude Code on Bedrock **ignores tool-permission and hook settings declared by MCP-served skills**, same issue noted in [`2026-12-01` §1](../2026-12-01/03-practical-skills-and-tools.md#1-skills-over-mcp). Gate at the server, not at the client.

**Why it matters — three lenses.**

- **Job.** **"Claude Code on Bedrock" is now a resume bullet that clears any Bedrock-shop FDE recruiter's filter.** Add it this week.
- **Startup.** **The "dev-tool-for-AI-agent-engineering" wedge is now a Bedrock-vs-Developer-Platform format choice**, not a build-vs-use choice. Anything you build on top has to answer "why not just Claude Code?" — the answer exists (platform-specific workflows, org-wide orchestration, cross-model routing), but it's the harder pitch.
- **Insight.** **The agent-engineering harness is converging on "coding environments."** This is the biggest 2026 pattern shift — a year ago agents were "LangChain scripts"; today they're **programming projects inside IDE-equivalent environments with git, tests, and CI**. **If you build or adopt any agent tool in 2027, pick the one that behaves like an IDE first and a framework second.**

---

## 2. Simon Willison: "Three LLM inflection points in twelve months" {#2-inflection-points}

**What happened.** Simon Willison published a weblog post on **Nov 24, 2026** arguing the three real inflection points of the past 12 months were:

1. **Sustained multi-day autonomous work** (Claude Code's agent loop + Managed Agents)
2. **Agent harnesses as first-class programming environments** (Claude Code / Cursor / Factory as first-class dev envs)
3. **On-prem frontier-model deployment** (which the Dec 2 AWS × Anthropic news just made concrete)

[Simon Willison's Weblog — "Three LLM inflection points in twelve months" (Nov 24, 2026)](https://simonwillison.net/) `[primary / practitioner]` (title confirmed via sidebar listings; exact URL may vary)

**Why Simon matters.** Simon is one of the five highest-signal practitioner voices in AI tooling (per [`SOURCES.md`](../SOURCES.md) Tier 6). When he enumerates "the three big shifts of the year," that's **the frame other working engineers will cite in interview-conversation context**. **Read the post, write your own two-sentence summary of each point, and use it in any screener where the interviewer asks "what's changed in AI tools this year?"** That is a **highly-screenable question in Q1 2027 FDE / AI Integration Engineer interviews**.

**Why it matters — three lenses.**

- **Job.** Steal Simon's three-point frame for the "what's changed in AI this year" screener question.
- **Startup.** **If your pitch doesn't operate on at least one of Simon's three axes, it's probably a 2025-vintage pitch that stopped being differentiated.** Audit your pitch against the three.
- **Insight.** **Practitioner-canon matters for lab-interview screening.** FDE interviewers at frontier labs read Simon, Ethan Mollick, Nathan Lambert, swyx, Jack Clark. Being able to signal "I follow these voices" is a weak-but-real credibility signal that compounds across the 4-5-round FDE loop.

---

## 3. Ship this week: the 60-line Bedrock cost-header logger {#3-ship-this-week}

**What to build.** A **60-line Python script** that:

1. Calls `boto3.client("bedrock-runtime").invoke_model_with_response_stream(...)` against a Claude model
2. Logs the `x-amzn-bedrock-cost`, `x-amzn-bedrock-input-tokens`, `x-amzn-bedrock-output-tokens` response headers
3. Writes to a local `sqlite3` DB grouped by (IAM role, model ID, timestamp, request ID)
4. Exposes a `--summary` flag that prints per-IAM-role spend for the trailing 24h

**Why.** This is the minimum viable artifact that proves you understand:
- **Bedrock-native Claude invocation** (vs direct Anthropic API)
- **The Bedrock Gateway cost headers** (shipped Dec 1 — [`2026-12-01` §2](../2026-12-01/01-big-lab-moves.md#2-aws-reinvent))
- **IAM-identity-scoped observability** (not just "my key's spend")

**Repo structure:**
```
bedrock-cost-logger/
├── README.md              # 2 paragraphs: why, how to run
├── logger.py              # ~60 lines; the main script
├── requirements.txt       # boto3, python-dotenv
├── .env.example           # AWS_REGION, AWS_PROFILE, DB_PATH
└── schema.sql             # CREATE TABLE invocations (...)
```

**README template (write this first, code second):**
```markdown
# bedrock-cost-logger

Minimal IAM-role-scoped Claude-on-Bedrock cost tracking.

## Why
Bedrock Gateway (AWS re:Invent 2026, Dec 1) now emits per-request cost
in response headers. This logger is a pre-governance primitive: write
every Bedrock Claude invocation to a local sqlite DB grouped by IAM
role, so you can answer "which team / service / user is actually
spending the Anthropic budget" before a corporate governance tool is
installed.

## Run
    cp .env.example .env     # fill in your profile + region
    pip install -r requirements.txt
    python logger.py --prompt "hello" --model anthropic.claude-sonnet-5-5
    python logger.py --summary --hours 24
```

**Checklist to ship by Sunday Dec 7:**
- [ ] `logger.py` compiles, runs on a Claude Sonnet 5.5 invocation
- [ ] sqlite DB creates on first run, schema committed
- [ ] `--summary` flag prints a readable table (use `tabulate` if needed)
- [ ] README has the "why" paragraph and run instructions
- [ ] One screenshot of a sample `--summary` output in the README
- [ ] GitHub repo public, MIT license
- [ ] Add to your Portfolio section in [`ME.md`](../ME.md)

**Time budget: 2-3 hours. Resume impact: direct.**

**Why it matters — three lenses.**

- **Job.** **This is the "I can read Bedrock docs and ship a working artifact in 2 hours" signal.** For any AWS-shop FDE / Integration Engineer recruiter, that signal clears the "can you actually deploy on Bedrock?" screener. Mention it in the first 30 seconds of a first phone screen.
- **Startup.** **The cost-decomposition wedge is real** — Bedrock Gateway ships the primitive; nobody ships the per-feature / per-flow dashboard yet. **If you want to turn this artifact into a startup wedge, the next step is "same tool, but across Anthropic-direct + OpenAI + Gemini + Bedrock" with per-feature attribution. Call it "Bedrock Gateway for everyone else." Seed check in by Q2 2027 is the realistic ask.**
- **Insight.** **The cheapest way to signal "I grok this new primitive" is to ship a 60-line read-only tool against it.** Every meaningful new AI infra primitive (MCP in May 2025, Skills in Oct 2025, Managed Agents in Nov 2026, Bedrock Gateway cost-headers in Dec 2026) has a 60-line observability wrapper shipped within 48 hours by someone who then becomes known for grokking that primitive. **Be that someone this week.**

---

## 4. Carry-forward: Skills-over-MCP checklist status {#4-skills-over-mcp-status}

From [`2026-12-01` §1](../2026-12-01/03-practical-skills-and-tools.md#1-skills-over-mcp): the Skills-over-MCP public beta is **8 days old** as of today. Target MCP servers to watch for first-skill publications:

- [ ] **GitHub MCP** (most likely first mover — Microsoft's org has publication authority + big incentive to be first)
- [ ] **Linear MCP**
- [ ] **Notion MCP**
- [ ] **Slack MCP**
- [ ] **Sentry MCP**

**Action:** set up GitHub RSS or email-on-tag alerts on these five orgs for `skill:` tagged commits. First one to publish is a marker for the whole category moving.

→ Carry-forward item from [`2026-12-01`](../2026-12-01/03-practical-skills-and-tools.md). Update: **no first-mover yet** as of Dec 2.
