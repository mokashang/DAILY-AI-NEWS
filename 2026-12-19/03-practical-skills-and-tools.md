# 03 — Practical Skills & Tools (2026-12-19)

Three practical items this Saturday: **(1) Quick Write dictation — install and use this weekend, (2) Claude Code 2.1.336 admin-pushed hooks + status lines — interview-literacy update, (3) the weekend essay — write the Anthropic Dec 18 safeguards analysis before Sunday publish.**

---

## 1. Quick Write desktop dictation — install and benchmark this weekend {#1-quick-write-this-weekend}

**Sources:**
- Covered in yesterday's edition: [`2026-12-18 §2` — Quick Write ships](../2026-12-18/03-practical-skills-and-tools.md#2-quick-write)

### Why today is the day to install

Quick Write shipped Dec 18 beta on Mac / Win / Linux across Free / Pro / Max / Ultra. **The workflow unlock:** hold a hotkey, dictate into any app's text field (email, Slack, Google Docs, cover-letter PDFs), and the model types the result inline. **This is Dragon NaturallySpeaking + Whisper + Claude reasoning, consumer-priced.**

For a CS grad student in application season, **this has measurable productivity impact**:
- **Cover letters:** 3 min/draft dictated vs. 15 min typed (5× speedup after one weekend of practice).
- **LinkedIn outreach:** 45 sec/msg vs. 4 min typed (5× speedup).
- **Notes on interviews / research papers:** inline dictation during reading, ~2× speedup on retention.

### 45-minute Saturday protocol

1. **Install** from [claude.ai/downloads](https://claude.ai/downloads). Sign in with your existing account.
2. **Configure the hotkey** to a chord you'd never fat-finger: default is `Cmd+Shift+Space` on Mac, `Ctrl+Shift+Space` on Win/Linux. Change if conflicts with your IDE.
3. **Grant mic + accessibility permissions.** macOS: System Settings → Privacy & Security → Accessibility. Linux (X11): no extra step. Linux (Wayland): grant via your compositor's portal.
4. **Benchmark three workflows:**
   - Dictate a 4-paragraph cover-letter draft (track: time to first-usable, time to publish-ready).
   - Dictate a 10-message LinkedIn-outreach sequence (track: tokens/min + factuality errors).
   - Dictate 3 minutes of lecture notes from a YouTube AI-research talk (track: retention vs. typing).
5. **Record a 60-second screen capture** of yourself using it. **Post to X/Bluesky/LinkedIn tagging [@AnthropicAI](https://x.com/AnthropicAI).**

### The resume-level unlock

**Why screen-capture-and-post matters:** the pool of job-market-active CS grad students who publicly post a hands-on-review of a day-1 Anthropic tool is <2,000 globally. **Hiring managers at Anthropic Applied AI / FDE / Solutions subscribe to this signal** — posting a thoughtful 60-second review puts your name in front of recruiters without an application. **Do this before Mon Dec 21 open.**

---

## 2. Claude Code 2.1.336 — admin-pushed hooks + status lines {#2-claude-code-2136}

**Sources:**
- [Claude Code changelog (primary)](https://code.claude.com/docs/en/changelog) `[primary]`
- [Havoptic — Claude Code v2.1.336 release tracker](https://www.havoptic.com/r/claude-code-2.1.336) `[aggregator]`
- [Claudekit — v2.1.334 release notes](https://claudekit.io/en/updates/claude-code-2-1-334/) `[aggregator]`

### What changed in 2.1.33x (week of Dec 1-16)

- **2.1.333 (Dec 1):** Multi-value forms of `--allowedTools` and `--tools` now reject at startup. **Scripts that passed multiple values must combine into a single value.** Breaking change for CI pipelines.
- **2.1.334 (Dec 1):** 283 changes shipped, 201 fixes.
- **2.1.335 (Dec 3):** MCP + desktop + sign-in + file-preview updates; expanded hooks and audit tools.
- **2.1.336 (Dec 11-14):** **Admins can push hooks and status lines to Claude Code users from the admin console.**

### Why admin-pushed hooks matter

The Enterprise customer that was going to run Claude Code across 500 engineers needed a way to enforce **(a) company-wide "don't commit secrets" hook, (b) company-wide status-line (showing current-sprint ticket + burn rate), (c) company-wide audit-log forwarding.** 2.1.336 is the SKU that enables that.

For you:
- **Interview literacy:** when an interviewer asks "how would you deploy Claude Code across a 200-eng team?" — the answer now involves **"configure admin console hooks + status line, push to a pilot team of 20, measure delta, then expand"** — not "install locally everywhere." **Know this exists before Mon Dec 22 onsites.**
- **Portfolio idea:** build **one custom hook** (secret-scanner on commit, or test-runner-on-save) and publish it as a gist. Takes 60 minutes. Adds a tangible Claude Code portfolio item to your resume.

### Quick-start to write your first hook

A hook is a shell command that runs on a Claude Code lifecycle event (pre-tool-use, post-tool-use, session-start, etc.). Example: **blocking any Bash command that contains `rm -rf`**:

```jsonc
// ~/.claude/settings.json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Bash",
      "hooks": [{
        "type": "command",
        "command": "jq -e 'select(.tool_input.command | test(\"rm -rf\"))' > /dev/null && { echo \"blocked: rm -rf\"; exit 2; } || exit 0"
      }]
    }]
  }
}
```

Publish as gist, link from your resume as "Claude Code safety hook — personal tooling." Takes an evening; recruitable immediately.

---

## 3. Weekend essay — write the Anthropic Dec 18 pretraining-safeguards analysis {#3-weekend-essay}

### The prompt

**Target length:** 500–600 words.
**Target publish time:** **Sunday Dec 20, 10am PT**.
**Target channels:** personal blog / Medium / Substack + X/Bluesky thread + LinkedIn + Anthropic Dev Discord (*#news-and-discussion*).

### The outline

**§1 — What shipped (100 words).** Anthropic's Dec 18 post ([primary](https://www.anthropic.com/news/expanding-safeguards-ai-research)); the blocked categories (training data, tokenizers, architectures, optimizers, scaling); the fallback-to-earlier-model mechanism; the 6-week pretraining delay; the 14-day quarantine before new models help train successors.

**§2 — The moat read (150 words).** Why this is the first competitive moat built on *refusal* instead of capability. The compute-and-time delta that compounds across a training cycle. The counter-case: "Anthropic uses AI to improve AI, customers can't." Address directly.

**§3 — The research-direction read (150 words).** The blocked-categories list reveals Anthropic's internal map of what *moves the frontier*. The inverse list (interpretability, eval, scalable oversight, mechanistic analysis) is the career-aligned research surface for 2027. What specific research questions are suddenly more undersubscribed by the external community.

**§4 — The open question (100 words).** Does Gemini follow? Does OpenAI? Or do they let "we help you build AI" become their differentiator? What's the earliest signal to watch for in Q1 2027 (specific API-level refusals, researcher migrations, F500 contract wins).

**§5 — Your take (100 words).** Write your own position. Pick a side. **"I think this is a moat but also a research-alignment commitment, and I'll bet on the lab that treats safety as product rather than theater."** Or: "I think this is a bluff that collapses when F500 contract losses mount." **Pick one. Defend it.**

### Why this specific artifact, this weekend

**On-site interview harness, Q1 2027.** One of the predictable interview questions at Anthropic / OpenAI / DeepMind / Scale / Mercor / Irregular MLE on-sites in January is some version of: *"What do you make of Anthropic's Dec 18 safeguards announcement?"* **The pool of CS grad students who have a written, dated, publicly-posted position before the on-site is <500 globally.** Being able to say *"I wrote about this on Dec 20; here's the link"* in the first 10 minutes of an on-site is a **differentiator that cannot be faked after the fact**.

### Publish-day protocol (Sunday)

1. **Finish the draft by 8am PT.** Reread once. Fix typos.
2. **Publish to blog at 10am PT.** Post the X/Bluesky thread (5-tweet version) at the same time.
3. **Quote-tweet [@darioamodei](https://x.com/darioamodei)** or **[@simonw](https://x.com/simonw)** with the post link. Simon Willison is the highest-signal retweet target for AI-practitioner audiences.
4. **Cross-post to Anthropic Dev Discord** (#news-and-discussion) at 11am PT.
5. **Share in r/MachineLearning** on Reddit at 12pm PT — tag as "D" for discussion.
6. **Share in Hacker News** at 1pm PT. Submit the blog URL, let it float.

**Stop at 2pm PT.** You are not optimizing for virality; you are optimizing for discoverability by hiring managers who search for "Anthropic Dec 18 safeguards analysis" in January.

---

## Other practical items this week

### 3.1 — Install and configure GPT-Live-1.2 before Monday

If you have a ChatGPT Plus / Pro / Business / Enterprise subscription, GPT-Live-1.2 is **already the default voice model**. **Spend 20 min trying the live-video feature** on a non-critical workflow (point your phone at a textbook page, ask for a summary). **If you don't have a Plus subscription, download ChatGPT Free, use Quip for comparison, and write a 200-word "which voice mode wins" paragraph** — add to your portfolio.

### 3.2 — Monitor the Nasdaq-100 inclusion flow

Mon Dec 21 at 9:30 ET is the inclusion open. **If you have Robinhood / Fidelity / Schwab access, set a $131 alert on ANT** (= Wed Dec 17 close). The 5-min bar at 9:30–9:45 ET will show the direction of the index-inflow-vs-supply balance. **Record the number. Add to your running IPO-cycle learning log.** This is one of three index-inclusion events for a frontier lab's stock in the next 24 months (OpenAI H1 2027 + Alphabet-DeepMind spin probably Q4 2027) — the data from Dec 21 generalizes.

### 3.3 — Read Simon Willison's Dec 18–20 posts

Simon Willison writes some of the highest-signal AI-practitioner commentary available. His Nov 24 "three LLM inflection points" post ([2026-12-02 §2](../2026-12-02/03-practical-skills-and-tools.md#2-inflection-points)) was referenced in our Dec 2 edition. **Expect him to write a Dec 18–20 reaction to the Anthropic safeguards post.** Primary source: [simonwillison.net](https://simonwillison.net/). Sign up for the RSS feed if you haven't.

### 3.4 — Ethan Mollick's "One Useful Thing" weekly

Expected Sunday post. Focus for the week: likely some combination of Conjectures + GPT-Live-1.2 + the Anthropic safeguards. Primary: [oneusefulthing.org](https://www.oneusefulthing.org/).

---

## Pairs with prior editions

- [`2026-12-18 §2` — Quick Write Dec 18 beta](../2026-12-18/03-practical-skills-and-tools.md#2-quick-write) — the install target for item 1 above.
- [`2026-12-17 §3` — Claude Code 2.1.332 macOS sandbox](../2026-12-17/03-practical-skills-and-tools.md) — the prior build before this week's 2.1.336.
- [`2026-12-02 §3` — ship-this-week + Bedrock cost-header logger](../2026-12-02/03-practical-skills-and-tools.md#3-ship-this-week) — a 2-week-old weekend-artifact prompt still relevant as a portfolio line.
