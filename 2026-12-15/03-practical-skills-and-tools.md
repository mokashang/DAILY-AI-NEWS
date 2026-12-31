# Practical Skills & Tools — 2026-12-15

## 1. CVE-2026-140097 (Vite dev-server RCE) — patch Vite, rotate every AI-coding-tool token, today <a id="1-vite-cve-rotate-now"></a>

**TL;DR.** A **CVSS 9.1** improper-escaping bug in Vite's dev-server resolver lets an attacker inject arbitrary code via a crafted URL into virtual modules. The flaw is only exploitable **when the dev server is network-exposed** (`--host`, `server.host`, reverse-proxy, ngrok/tailscale/mkcert). **CISA added it to KEV on Dec 11; active exploitation observed since Dec 10.**

The second-stage implant (Lupovis sensors, Dec 12) **specifically targets the credential stores of AI coding tools:**

- **Claude Code**
- **OpenAI Codex**
- **Google Antigravity**
- **Gemini CLI**
- **opencode**
- **OpenClaw**
- **Hermes**

The implant also **plants the operator's SSH public key** and **exfils the victim's private key**. A parallel operator (Unit 42 reporting) is dropping **Havoc C2 Demon** payloads using LOLBin staging.

**Fixed versions**

| Branch | Fixed |
|---|---|
| Vite 6.x | **6.4.6** |
| Vite 7.x | **7.3.8** |
| Vite 8.1.x | **8.1.7** |
| Vite 8.2.x | **8.2.5** |
| Vite 8.3.x | **8.3.7** |
| vite-plus | **1.5.1** |

**Your 15-minute runbook (do this before your 10am standup):**

```bash
# 1. Scan every project
find ~/code -name package.json | xargs grep -l '"vite"' | head -50

# 2. Upgrade in each
# (in each project)
npm i vite@latest   # or pin to your branch's fixed version

# 3. Kill any running exposed dev servers (lsof for anything bound to non-localhost)
lsof -iTCP -sTCP:LISTEN -n -P | grep -v 127.0.0.1 | grep -v ::1

# 4. Hunt for the implant callback path
grep -r "/_sw_rpc" ~/code 2>/dev/null

# 5. Check ~/.ssh/authorized_keys for unexpected entries
cat ~/.ssh/authorized_keys
```

**If (and only if) you ever ran `--host` or `server.host` on an exposed network:**

1. Rotate: **Anthropic API key**, **OpenAI API key**, **Google AI Studio key**, **Gemini CLI auth token**, **Antigravity auth token**, **GitHub PATs**, **AWS keys**, **SSH private keys on the machine**.
2. Remove unknown keys from `~/.ssh/authorized_keys`.
3. Audit `~/.claude/`, `~/.codex/`, `~/.config/antigravity/`, `~/.gemini-cli/` for unexpected recent writes.
4. Check your billing dashboards (Anthropic Console, OpenAI Billing, Google Cloud Billing) for anomalous use in last 14 days.

**Sources**

- [Help Net Security — CVE-2026-140097 exploited in the wild](https://www.helpnetsecurity.com/2026/12/15/cve-2026-140097-vite-dev-server-vulnerability-exploited/) `[secondary]`
- [The Hacker News — attackers exploit Vite to plant backdoor targeting Claude Code, Codex](https://thecybersecguru.com/exploits/vite-cve-2026-140097-havoc-c2-exploitation/) `[secondary]`
- [Infosecurity Magazine — Vite flaw used to steal AI coding tool logins](https://www.infosecurity-magazine.com/news/vite-flaw-ai-coding-tool-logins/) `[secondary]`
- [Corgea Research — CVE-2026-140097 virtual-module injection exploited Dec 2026](https://corgea.com/research/cve-2026-140097-vite-dev-server-virtual-module-injection-exploited-december-2026) `[analysis]`
- [Red Hat CVE page](https://access.redhat.com/security/cve/cve-2026-140097) `[primary]`
- [Security Affairs — CISA KEV listing](https://securityaffairs.com/205403/security/u-s-cisa-adds-vite-flaw-to-its-known-exploited-vulnerabilities-catalog.html) `[secondary]`
- [BreachNews — exploited to steal AI and cloud credentials](https://breachnews.com/cyber-attacks/vite-cve-2026-140097-exploited-dev-servers/) `[secondary]`

### What this means for me

**Job lens.** The one-line resume bullet: **"Patched CVE-2026-140097 across N projects + rotated AI-coding-tool credentials on day 1 of CISA KEV listing."** Security hygiene at this level is a hiring signal at any shop that's ever been bitten by a supply-chain attack — which is now effectively every F500. Mention it in your cover letter to Anthropic Solutions / OpenAI Deployment Co / Palantir FDSE and it reads as "operates like staff+."

**Startup lens.** The attack surface the implant proves: **AI coding tools are now *first-class* credential targets.** Three wedges just opened: (1) **AI-tool-aware secrets manager** (per-tool rotation + least-privilege scopes for Claude Code / Codex / Gemini tokens); (2) **anomalous-API-usage detection** (datadog-for-your-anthropic-bill, anomaly-tuned to coding-tool burst patterns); (3) **sandbox-first dev server** (Vite-equivalent that runs each dev server in a per-project namespace with no outbound network by default). (3) is the hardest and the biggest.

**Insight.** 18 months ago, the AI-coding-tool threat model was "the model might generate insecure code." 72 hours ago it became **"the model has a credential store on your machine and an attacker is going after that credential store first."** Nothing in your model-eval benchmark captures that second threat; nothing in your prompt-injection safeguard captures it either. Credentials are now the primary attack surface, and that changes which security startups are fundable.

---

## 2. Claude Code 2.1.336 → 2.1.338 — Bedrock sign-in + subagent panels + `/changelog` <a id="2-claude-code-2-1-338"></a>

**TL;DR.** Over Dec 3 → Dec 11, Claude Code moved **2.1.336 → 2.1.338+** with several enterprise-flavored additions:

- **Bedrock sign-in** (v2.1.336) — authenticate Claude Code directly against your AWS Bedrock account; **no API-key management**. **This is the AI-Factories/on-prem pilot entry point** (see 2026-12-02 edition).
- **Hooks + status lines from admin console** (v2.1.336) — org admins push hook configs and status-line formats centrally; no per-dev config drift.
- **Faster subagent starts** (v2.1.336) — measurable latency drop on `/fork` + `Agent(subagent_type=…)`.
- **Subagent message box** (Dec 10) — inline panel in cloud + Remote Control sessions to message a running subagent.
- **`/release-notes` → `/changelog`** (Dec 10) — searchable, shows deltas since your last update.
- **macOS: `sandbox.allowNewRepositories`** (Dec 11) — sandboxed commands can `git clone` and `git init` inside the project folder.

**One-liner upgrade:**

```bash
curl -fsSL https://claude.ai/code/install | bash   # self-updates to latest
```

**Config add to your `~/.claude/settings.json`:**

```json
{
  "auth": { "bedrock": { "enabled": true, "region": "us-east-1" } },
  "sandbox": { "allowNewRepositories": true }
}
```

**Sources**

- [Official Claude Code changelog](https://code.claude.com/docs/en/changelog) `[primary]`
- [What's new in Claude Code](https://code.claude.com/docs/en/whats-new/index.md) `[primary]`
- [ClaudeKit — Claude Code 2.1.334 notes](https://claudekit.io/en/updates/claude-code-2-1-334/) `[analysis]`
- [Havoptic — Claude Code 2.1.336 Bedrock sign-in + hooks](https://www.havoptic.com/r/claude-code-2.1.336/index.md) `[aggregator]`
- [Blake Crosley — Claude Code changelog guide](https://blakecrosley.com/guides/claude-code/changelog) `[analysis]`

### What this means for me

**Job lens.** Any FDE interview from now until Q1 end will include **"walk me through configuring Claude Code against Bedrock for an F500 pilot."** The 2.1.336 Bedrock sign-in makes the practical answer a 30-second demo instead of a 10-minute manual-key story. **Build that demo + record 60 seconds + link in your resume.**

**Startup lens.** The admin-console hooks + status-line **centralization is the wedge for a Claude-Code-management product** — multi-dev teams need visibility into which hooks are running, which fail, which block too often, and which dev has an outdated status-line format. A "Terraform-for-Claude-Code-org-settings" is a 30-user seed company.

**Insight.** Claude Code was a developer tool in Nov 2025. One year later, the ship-list items are **admin console, Bedrock sign-in, org-wide hooks, sandbox scoping** — all enterprise-server concerns. This is **exactly the trajectory GitHub Enterprise took 2008–2012** before the Microsoft acquisition. The person who becomes **"Claude Code admin" at a 500-dev shop** in 2027 is a $220K staff-infra role. If you like plumbing more than front-ends, there's a lane here.

---

## 3. Ship this weekend — three artifacts, each ~2–3 hours <a id="3-ship-this-week"></a>

Three resume-grade artifacts, pick one and push by Sunday Dec 21:

### A. Bedrock cost-header logger (still outstanding from Dec 2 edition)

**60-line Python script**: calls Bedrock `InvokeModelWithResponseStream` on `anthropic.claude-sonnet-5.5-20260601-v1:0`, streams response, logs the response headers `x-amzn-bedrock-cost`, `x-amzn-bedrock-input-tokens`, `x-amzn-bedrock-output-tokens`, `x-amzn-bedrock-request-id` into a SQLite DB keyed by IAM role and request time. README explains: this is the primitive for "LLM cost observability per IAM identity in a multi-team Bedrock account."

### B. Nano Banana 3 layer explorer

**100-line Gradio app**: user uploads an image, calls Nano Banana 3's layer-decomposition endpoint, renders each returned layer in a separate collapsible panel, lets the user toggle visibility + download individual PNG/SVG. **Cost to test: ~$0.50 of API calls.** README: "when layer decomposition commoditizes PSD editing, the UI is the only remaining moat."

### C. Dynamic Workflow — 3-phase paper triage

**30-line workflow script** (per `workflow-authoring` skill): phase 1 fans out 20 agents to crawl arXiv listings; phase 2 fans out 20 agents to score each paper on a rubric; phase 3 produces a 5-paper digest. Publish as a public gist + GitHub repo. README: "this is what 'agent orchestration' looks like when phase boundaries are first-class."

### Ship checklist

- [ ] **Upgrade Vite + rotate every AI-coding token** (see §1) — do this first, today.
- [ ] Upgrade Claude Code to 2.1.338+; enable Bedrock sign-in + sandbox allowNewRepositories.
- [ ] Pick one of A/B/C and complete by Sun Dec 21.
- [ ] Push to GitHub with README explaining **the primitive** (not the artifact).
- [ ] Tweet a 30-second screencap with the shipped commit link.
- [ ] Add one line to resume: "Shipped <artifact> during ANT-unlock week, Dec 15–21 2026."

**Why all three are small-and-sharp:** each is a 2–3 hour project that proves *one specific thing* about how you think, not a weekend monster that proves generic competence. Recruiter scanning time is 7 seconds; **the primitive matters more than the volume.**
