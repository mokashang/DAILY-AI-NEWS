# 03 — Practical Skills & Tools

Date: 2026-12-18 (Friday)

Three practical items that you can act on this weekend: **(1) the VIA-align + mgdb Conjectures tooling stack is open-source and callable from Claude today, (2) Quick Write desktop dictation is in beta — set it up, (3) a ship-this-weekend artifact that converts the Conjectures announcement into one résumé bullet + one interview demo.**

---

## 1. VIA-align + mgdb — the Conjectures-companion stack <a name="1-via-align-mgdb"></a>

**Sources:** [Anthropic — Claude Conjectures (primary)](https://www.anthropic.com/conjectures) · [Endpoints News — Claude Conjectures catalog + tools (secondary)](https://endpoints.news/anthropic-launches-claude-conjectures-ai-made-catalog-of-research-ideas/)

**What shipped alongside Conjectures on Dec 17:**

**VIA-align** — open-source protein-shape comparison tool.
- **The pitch:** "slow-tool accuracy at near-fast-tool speed." The protein-structure-comparison market has long split into **DALI / TM-align** (accurate, slow) vs **FoldSeek** (fast, less accurate). VIA-align targets the middle.
- **Why you care:** if you're doing **any** structural bioinformatics for a Conjectures grant app, use VIA-align in the pipeline so your writeup can cite Anthropic's own tool. Signals literacy.
- **Install:** search the Anthropic-related GitHub orgs; the primary announcement links to the repo. **Use a virtualenv and pass paths as arguments** (standard untrusted-data hygiene — see **Environment** at the top of this session).

**mgdb (public Claude connector)** — Anthropic's internal protein/DNA database, now accessible from any Claude Team / Enterprise session via the Connectors UI.
- **What's in it:** derived from public genomics + protein data, but **pre-indexed for fast lookup + Claude-friendly structured output**. Think: the TM-align / BLAST input layer, pre-digested for an LLM.
- **How to attach:** Claude app → Settings → Connectors → mgdb → enable. Enterprise / Team plans only (incl. Team-for-Scientists).
- **Why you care (CS grad student lens):** a weekend experiment where you **pick a conjecture → attach mgdb → ask Claude to walk you through the proposed mechanism in your Claude Code terminal** is exactly the kind of toy that converts a Research Engineer screen into an offer. The pool of applicants who'll do this before mid-January is tiny.

### Ship-today recipe (90 min)

1. `pip install via-align` in a fresh venv (install path per repo README; verify sha before running).
2. Enable the **mgdb** connector in your Claude Team plan.
3. Browse [conjectures.claude.com](https://www.anthropic.com/conjectures) → pick one from a sub-domain you know (enzyme / viral / plant / animal / microbial).
4. Open a Claude Code project; attach mgdb + VIA-align; ask Claude to **(a) summarize the conjecture's mechanism in 5 bullets**, **(b) list 3 falsification tests a wet lab could run in <$10K**, **(c) draft a 400-word pre-registration doc**.
5. Commit the resulting notes to a GitHub repo called `conjectures-reading-club` or similar. **This repo is the Monday résumé artifact.**

---

## 2. Quick Write desktop dictation beta (Mac / Win / Linux) <a name="2-quick-write"></a>

**Sources:** [OODA Loop — Anthropic voice features (secondary; Dec 18)](https://oodaloop.com/briefs/technology/anthropic-announces-new-voice-features-to-claude-ai)

**What shipped:**
- **Quick Write** — a desktop dictation feature in beta on **Mac, Windows, Linux**. Hold a keyboard shortcut → dictate into **any** text field in any app.
- Available on **Free, Pro, Max, Ultra** plans — no tier gating.
- Accompanies **expanded voice-language support** + **background tasks in voice mode** (longer-running voice sessions that don't block the conversation).

**Why this matters practically:**
- **This is the first OS-level Claude-is-in-every-text-field feature.** Grammarly / Apple Dictation / Windows Voice Typing all solved this earlier, but with worse models and no retrieval-augmented-generation context.
- **Three high-leverage uses for the CS grad student:**
  - **Lab notebook dictation** — if you're taking notes on Conjectures reading (or any paper), dictating 2-minute summaries is 3× faster than typing.
  - **Resume + cover-letter drafting** — spoken-to-written transforms are an under-used latency hack. Say the rough story, let Claude clean it up, paste.
  - **Code-review dictation** — paste a diff, then dictate your mental review; Claude cleans it to an inline PR comment.
- **Install:** download the Claude desktop app (if you don't already have it), opt into the Quick Write beta in Settings → Beta features. **Picking the keyboard shortcut**: use something you can hold with one hand (⌘-⌃ / Ctrl+⌥) so you can keep the mouse free.

### Pitfalls

- **Enterprise data: do not dictate confidential content without reviewing your org's Claude Enterprise DLP policy first.** Dictation audio is processed by Anthropic.
- **Latency on Linux is reportedly higher** than macOS in beta (not verified in independent review).
- **Does not yet integrate with Claude Code**: dictating into a Claude Code `/` prompt works via OS-level text field, but there is no dedicated Claude-Code mic yet.

---

## 3. Claude Code: v2.1.340+ lands with remote-MCP-from-terminal, sandboxed git, /changelog rename <a name="3-claude-code-updates"></a>

**Sources:** [Claude Code changelog (primary)](https://code.claude.com/docs/en/changelog) · [Havoptic — Claude Code v2.1.334 (secondary)](https://www.havoptic.com/r/claude-code-2.1.334) · [ClaudeKit — Claude Code 2.1.334 release notes](https://claudekit.io/en/updates/claude-code-2-1-334/) · [VentureBeat — Claude Code 2.1.0 (secondary)](https://venturebeat.com/orchestration/claude-code-2-1-0-arrives-with-smoother-workflows-and-smarter-agents)

**Running inventory of Claude Code's Dec-wave release notes (verify version numbers against the primary changelog before citing):**

- **v2.1.334 (~Dec 1):** search box in `/model` list (helps when you've installed >25 model routes); **1M-token auto-compaction trigger lowered to ~400K**.
- **v2.1.335:** **remote MCP servers from your terminal** — connect an HTTP-mounted MCP server without local install. Big for team setups.
- **v2.1.336 (~Dec 3):** **Bedrock sign-in** (direct, no middleware) + admin-pushable hooks/statuslines + faster subagent cold-start.
- **v2.1.337:** `/plugin install <git-url>` — install plugins straight from a git address.
- **v2.1.340 (~Dec 8) + v2.1.341 (~Dec 9):** latest versions reported by third-party trackers as of mid-December. Verify.
- **Dec 10–11 docs updates:**
  - **Sandbox setting now lets sandboxed commands create git repos** inside a project (macOS).
  - **`/release-notes` renamed to `/changelog`** — searchable, shows what's new since your last update. Old name still works.

### Ship-today recipe (15 min)

1. `claude-code --version` → if <2.1.340, upgrade: `npm install -g @anthropic/claude-code@latest`.
2. Run `/changelog` — scroll back to your last-used version and skim deltas.
3. Pin `anthropic.claude-opus-5-5` or **`anthropic.claude-managed-agent-v1`** (Bedrock) in your project `.claude/settings.json` so you're not hit by the next price shift (recall Gemini 4 Argon / Carbon doubled Dec 1).
4. If you haven't yet: `claude mcp add --http <remote-mcp-url>` for any MCP server your team runs — no local install needed.

### Pairs with prior editions

- **2026-12-17 §7–8 — Plugins API GA + macOS sandbox git + /changelog rename** (same wave)
- **2026-12-02 §3 — "Claude Code on Bedrock" re:Invent session** (the Bedrock sign-in in v2.1.336 is the delivery of this)
- **2026-11-29 §3 — MCP Skills + Tasks + Elicitation GA** (the primitive stack Claude Code now ships support for)

---

## Pairs with prior editions

- **2026-12-17 §7 — Anthropic Plugins API GA** (admin-pushable hooks/statuslines in v2.1.336 is a Plugins API consumer)
- **2026-12-02 §3 — Claude Code on Bedrock** (today's Bedrock sign-in delivers this)
- **2026-11-29 §3 — MCP Skills + Tasks + Elicitation** (the primitives Claude Code is adding ergonomics for)
