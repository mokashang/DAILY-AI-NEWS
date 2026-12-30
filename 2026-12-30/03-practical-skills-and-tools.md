# Practical Skills & Tools — 2026-12-30

Hands-on workflows, tools, prompting, productivity — act on this TODAY.

---

## 1. Ship a "Transparent-by-Default Telemetry" one-pager for your top portfolio artifact <a id="1-transparent-telemetry"></a>

**Why this, now**
The **Claude Desktop fingerprinting incident** (see [`01` §1](./01-big-lab-moves.md#1-claude-fingerprinting)) just set the **Q1 2027 interview floor** for any FDE / Solutions Engineer / AI Integration Engineer loop. The questions reviewers will ask in January:

- *"What system-level signals does your agent collect? Walk me through each one."*
- *"How would you disclose telemetry to an enterprise customer?"*
- *"What's your retention policy, and how do you enforce it?"*
- *"If the Dec 29 Anthropic incident had happened to your customer's deployment, what would have changed?"*

**A one-page doc in your top portfolio repo wins this loop in 60 seconds.**

**The one-page template**

```markdown
# Agent Telemetry Posture — <artifact name>

## Signals this agent reads from the local system
| Signal | Source API | Why | Opt-out | Retention |
|---|---|---|---|---|
| Hostname | `os.hostname()` | log correlation | env var `NO_HOST` | 7 days |
| Platform/arch | `platform.machine()` | native-binary selection | n/a (required) | n/a |
| Working dir | `os.getcwd()` | relative-path resolution | n/a (required) | request-only |
| Env vars | explicit allow-list | credentials routing | denylist | request-only |

## Signals this agent does NOT read
- Hardware serial numbers / UUIDs
- TPM / Secure-Enclave attestations
- MAC addresses
- Process lists
- VPN state

## Outbound calls
| Destination | Why | What's sent | Opt-out |
|---|---|---|---|
| api.anthropic.com | model inference | user prompt + system prompt | n/a (required) |
| GitHub API (optional) | commit-metadata lookup | repo URL + token | env var `NO_GH` |

## Retention
- Local logs: 7 days, auto-rotated, redacted
- Model-provider logs: whatever the provider says (Claude API: 30-day retention unless zero-retention is on)
- No telemetry server of our own

## Change policy
Any new signal, any new destination, any retention change is a documented PR with a release-note line.
```

**How to ship it**
1. Pick your top artifact (the MCP server, the Bedrock cost-header logger from [`2026-12-02 §3`](../2026-12-02/03-practical-skills-and-tools.md#3-ship-this-week), whatever is already public).
2. Fill the table honestly (`grep -rn "os\.\|platform\.\|psutil\|getenv" .` to find every system-touching call).
3. Commit as `TELEMETRY.md` at the repo root.
4. Add a line to the README: *"See [TELEMETRY.md](./TELEMETRY.md) for the agent's data-collection posture. Updated 2026-12-30 in response to the Anthropic Claude Desktop fingerprinting incident."*
5. Push by **Thursday Dec 31**.

**Interview-ready sound-bite** (practice this out loud)
> "After the Dec 29 Anthropic Claude Desktop fingerprinting incident, I added a `TELEMETRY.md` to every public repo I maintain. It lists every system call the agent makes, why it makes it, how a user opts out, and how long logs are kept. The point isn't that my project needs it — I'm a solo project — it's that an enterprise reviewer looking at my code should be able to answer their CISO's Q1 due-diligence questions in 30 seconds."

**Why it matters to you**

- **Job:** This is a **free 15-point loop-score bump** for FDE / Solutions / Integration roles. Costs 60–90 min.
- **Startup:** The same doc attached to a seed deck is a differentiator vs. the 90% of AI-agent decks that don't have one.
- **Insight:** Telemetry posture is now **the fastest-written, highest-signal "I understand enterprise deployment"** artifact. Write it before the Jan-2027 wave of hiring makes it table stakes.

`#claude #privacy #telemetry #portfolio #fde #interview-prep`

---

## 2. Audit what your own Claude Code / MCP servers log — before January hiring <a id="2-audit-your-telemetry"></a>

**What to do (30 min)**

Run this in every public agent repo you own:

```bash
# System-introspection calls (Python)
grep -rn -E "platform\.(machine|node|release|system|uname)|os\.(uname|getlogin|getuid|getgid)|socket\.(gethostname|getfqdn)|psutil\.|getmac|uuid\.(getnode|uuid1)" --include='*.py' .

# System-introspection calls (Node)
grep -rn -E "os\.(hostname|platform|arch|release|userInfo|networkInterfaces)|process\.(pid|platform|arch|env)" --include='*.js' --include='*.ts' .

# TPM / Secure-Enclave / keychain probes (red flag)
grep -rn -iE "tpm|secureenclave|keychain|machineid|dmi|smbios|hwid" .

# Outbound network calls that aren't the model provider
grep -rn -E "fetch\(|axios\.|requests\.(get|post)|urllib\.|http\." --include='*.py' --include='*.js' --include='*.ts' . | grep -vE "anthropic|openai|azure|aws"
```

**What to do with findings**
- If a call is **necessary**: document it in `TELEMETRY.md` (see §1).
- If a call is **optional**: wrap with an env-var opt-out.
- If a call is **not needed**: delete it.

**Red flags that would fail a CISO review in January**
- Any call that reads **hardware serial numbers** (especially via `wmic` on Windows or `ioreg` on macOS)
- Any call that reads **TPM / Secure-Enclave** public keys
- Any call that scans **running processes** without explicit need
- Any **outbound request to a domain you own** that sends a stable-per-device identifier — that's a "custom analytics server," and it's exactly the shape of what blew up for Anthropic

**MCP server-specific audit**
Claude Code's MCP primitive gives servers broad tool-execution authority. **Any MCP server you publish should**:
1. Respect the user's tool-permission denials (gate at the server side — see [`2026-12-01`](../2026-12-01/)'s caveat)
2. Log only tool-name + arguments-schema, **not** argument-values, unless the user opts in
3. Attach a `TELEMETRY.md` to the published package

**Why it matters to you**

- **Job:** Having this audit done for your own repos lets you answer **"show me your telemetry hygiene"** without preparation. **Any FDE loop in January will have at least one coding exercise or system-design question in this neighborhood.**
- **Startup:** An audit-ready repo is a **~2× better due-diligence surface** for investors who care about enterprise PMF.
- **Insight:** This is a one-time 30-minute cost that pays off every time you push a new agent.

`#audit #claude-code #mcp #telemetry #security`

---

## 3. Lock in your 2027 model-routing cheat sheet

**Why**
Four frontier-tier models shipped in the last 60 days. **An FDE / Solutions interviewer in January will ask you, cold, which model you'd route a specific task to.** Memorize this:

| Task shape | Primary | Why | Fallback |
|---|---|---|---|
| Long-context planning (>500K tokens) | **Gemini 4 Carbon** | top of AA Intelligence Index v5 (59) + 1M+ context | Fable 5.2 |
| Code generation + tool use | **Claude Fable 5.2** | Claude Code native, Terminal-Bench lead, MCP-first | GPT-6.3 Astra |
| Native audio/video perception | **GPT-6.3 Astra** | first-class AV without tool extraction | Gemini 4 Neon |
| 24h persistent autonomous work | **GPT-6.3 Astra** (Responses API persistent beta) | the only one that promises 24h horizons | Claude Code 2.1.x (via subagents, no explicit 24h) |
| Cheap workhorse / bulk inference | **Claude Haiku 5.5** | $0.10/$0.50; Oct 2026 effort-level knob | Gemini 3.5 Flash |
| On-prem / data-residency | **Claude on AWS AI Factories** | Nitro v7 isolation; $8/$40 managed-agent-v1 | Azure OpenAI with confidential-GPU |
| Cybersecurity-sensitive workloads | **Claude Fable 5.2** (Mythos classifier handles it) | GPT-6.3 Astra is Critical-rated → restrictions kick in | Gemini 4 Carbon (limited access) |

**Where to read the primary pricing/context data**
- [Artificial Analysis — model comparison dashboard](https://artificialanalysis.ai/) — refresh weekly
- [LLM Stats AI News](https://llm-stats.com/ai-news) — model-release tracker
- Per-model docs: [Anthropic](https://www.anthropic.com/news), [OpenAI](https://openai.com/news/), [Google DeepMind](https://deepmind.google/discover/blog/)

**Save it to your local reference as a cheatsheet + rehearse the three most common routes out loud before an interview.**

**Why it matters to you**

- **Job:** This cheat sheet is the **~5-second answer** to "how would you route a workload across providers?" The person who hesitates loses the loop.
- **Startup:** If you're building a router, **this table is your product spec for v0.1**. Ship it as a 30-line Python function this week.
- **Insight:** The routing boundary **is** the product in multi-provider stacks. Everyone can call the APIs; few can defend which call is right.

`#models #routing #gemini-4 #gpt-6-3 #fable-5-2 #interview-prep`

---

## 4. Install the Claude Desktop update (fingerprinting-removal); check your MCP servers after

**What to do (2 min + 10 min follow-up)**

1. **Open Claude Desktop → About → Check for Updates.** The update that **removes the inactive fingerprinting code** is rolling out as of Dec 30. Install it.
2. **Verify** the version bump; the removal is documented by Anthropic in the Dec 29 statement.
3. **After updating**, re-connect any MCP servers you had running — restart them cleanly so they don't hold stale tool handles.
4. **Re-run** your audit script from §2 against Claude Code 2.1.x if you've pinned an older version locally.

**Why it matters to you**

- **Job:** This is a "did you install the fix?" question that could come up as a culture-fit probe ("so how are you thinking about Anthropic right now?"). **Yes, I installed the update. Yes, I checked my MCP servers.** Simple answer, signals operational maturity.
- **Startup:** If you have a Claude-powered desktop integration shipping to end users, **your update-notification UX should model Anthropic's response** — explicit, no euphemisms, deletes old data.
- **Insight:** This is a **low-stakes operational drill** for the next real security incident — the one that happens to **your** product. Get the muscle memory now.

`#claude-desktop #patching #claude-code #mcp #operational`

---

## 5. Year-end: roll your SOURCES.md forward into 2027

**Why**
[`SOURCES.md`](../SOURCES.md) hasn't been touched since mid-2026. A quarter of what's on it has either folded (TLDR AI changed hands), been superseded (The Decoder vs The Rundown signal gap is wider now), or needs a specific-account pin on X (follow lists rot fastest).

**30-minute audit**
- Check every Tier-3 source for last post date; drop anything >60 days quiet.
- Add: **Simon Willison's monthly LLM digest** (mentioned [earlier](https://feeds.simonwillison.net/tags/llms)) — he's shipping weekly on `datasette-llm`, `coding-agents`, and `anthropic` tags through December.
- Add: **DEV Community AI roundup** — the "Week Every Door Got a Lock" piece is representative of the end-of-year regulatory coverage.
- Confirm: **Interconnects (Nathan Lambert)**, **SemiAnalysis**, **Stratechery**, **Latent Space** — all still active in the Tier-8 lane.
- Prune any Tier-7 X account that's been inactive for 60+ days.

**Why it matters to you**

- **Job:** Fresh sources = fresher reference list for interviews ("I read Interconnects on the RSI thesis") = better answers.
- **Startup:** A clean sources list is what your weekly "what happened in AI this week" scan is built on; stale sources = you miss category moves.
- **Insight:** This is a **cadence** discipline. Set a monthly reminder: first weekday of the month, 20 minutes, cull + add.

`#sources #year-end #cadence #discipline`

---

## Cross-links

- **Continues**: [`2026-12-02 §3`](../2026-12-02/03-practical-skills-and-tools.md#3-ship-this-week) — Bedrock cost-header logger (telemetry posture doc can be added to the same artifact)
- **Continues**: [`2026-11-14`](../2026-11-14/03-practical-skills-and-tools.md) — Claude Code 2.1.318 hot-reload skills + `/plan`
- **Opens new thread**: "agent telemetry governance as a portfolio primitive" — add to WATCHLIST
