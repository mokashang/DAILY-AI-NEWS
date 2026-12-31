# 03 — Practical Skills & Tools (2026-12-17)

What to install, upgrade, or wire this week. Short list — three high-signal updates landed between Dec 10 and Dec 14.

---

## 1. Dec 14: Anthropic Plugins API leaves beta — 18 endpoints GA {#1-plugins-api-ga}

**What happened.** Anthropic's **Plugins API** moved out of beta on **Dec 14, 2026**. No more `ce-plugins-2026-09-01` beta header required. [Cryptobriefing — "Anthropic makes its Plugins API generally available for Claude Enterprise"](https://cryptobriefing.com/anthropic-plugins-api-generally-available/) `[aggregator]` · [FourWeekMBA — "Anthropic's Plugins API Leaves Beta With 18 Endpoints"](https://fourweekmba.com/ai-anthropics-plugins-api-leaves-beta-with-18-endpoints/) `[aggregator]` · [Platform docs — Plugins API](https://platform.claude.com/docs/manage-claude/plugins-api) `[primary]` · [Anthropic changelog — auto-connect at login (Nov 3 beta)](https://claude.com/changelog/plugins-auto-connect-at-login) `[primary]`

**What's in it:**
- **18 endpoints** covering plugin CRUD + member-matching + auth status.
- **Auto-connect at login** (from the Nov 3 beta) is now the default UX. Members with a matching email **log into Claude and already have the plugin connected** — no sign-in page, no re-authorization dance.
- **Trusted-issuer connectors (as of Dec 14):** Amplitude, Atlassian, Datadog, Figma, Linear, Notion, Supabase. **These seven accept Claude as a trusted identity issuer** today. [RuntimeWire — "Claude auto-connects 14 workplace plugins when enterprise users log in"](https://runtimewire.com/article/claude-auto-connects-workplace-plugins-enterprise-login) `[aggregator]`
- Caveat: Anthropic **does not verify SSO, MFA, or the connected app's own sign-in rules** in this mode — it matches members by email. Organization membership is the only check.

**The "write once, deploy everywhere" angle.** The Plugins API is **the "write a Claude plugin the way you write a Zapier action"** layer. For an FDE-lane portfolio artifact: **ship one plugin that exposes a vertical workflow** (expense approval, incident triage, PR-review summarization) and dog-food it in your own Claude Enterprise account.

**Ship this week (2–4 hour task):**
1. Pick a workflow you already do manually in Claude every week.
2. Wrap its tools behind one Plugin API endpoint.
3. Add the plugin to your personal Claude account via admin.
4. Record a 90-second demo GIF.
5. Push the plugin repo to GitHub with a README that cites this changelog entry.

**Why it matters — three lenses.**

- **Job.** **"Claude Plugin Author"** in your GitHub bio with one working plugin = clears the keyword filter for every Anthropic FDE / Solutions Engineer / Customer Engineering req open right now. The Nov-25 Staff FDE listing explicitly calls out **"direct customer agent/plugin build experience"** — one GitHub plugin = you qualify.
- **Startup.** **"Plugin-as-a-product"** is a thin-wedge seed thesis. Pick a vertical (legal review, medical coding, customer support macros), ship one Plugin, charge $200/seat/month to the first 10 teams. Whole thing takes a week.
- **Insight.** **GA = Anthropic committed to backwards-compat.** Breaking changes now require deprecation windows. This means plugins written in Dec 2026 will keep working through late 2027 — safe to depend on.

---

## 2. Dec 10–11: Claude Code changelog — macOS sandbox for git + `/changelog` rename {#2-claude-code-updates}

**What happened.** Two small but useful Claude Code updates Dec 10–11. [Claude Code changelog (official)](https://code.claude.com/docs/en/changelog) `[primary]`

**Dec 10:** macOS sandbox setting now lets **sandboxed commands clone or create git repositories inside your project**. Prior constraint — sandbox blocked git writes — is lifted.

**Dec 11:** **`/release-notes` renamed to `/changelog`** — new command is searchable and shows diff since your last update. Old name still works.

**Earlier in the month (third-party trackers, verify against official):**
- **Build 2.1.336 (Dec 3)** per [Havoptic tracker](https://www.havoptic.com/r/claude-code-2.1.336/index.md) `[aggregator]`: admins can push hooks and status lines to Claude Code; **Bedrock sign-in**; faster subagent starts.
- **Build 2.1.334 (Dec 1)** per [ClaudeKit tracker](https://claudekit.io/en/updates/claude-code-2-1-334/) `[aggregator]`: search box in `/model`; **1M-token-context auto-compaction trigger moved to ~400K tokens** (matters if you work with very long contexts).

**Install / upgrade sequence:**
```bash
# Upgrade (your package manager varies)
npm install -g @anthropic-ai/claude-code@latest
# Verify
claude --version
# Try the new command
/changelog
```

**The Bedrock sign-in detail** is the sleeper. If you're on an AWS-shop team using Bedrock + Claude, you can now sign into Claude Code **with your AWS SSO identity** rather than an Anthropic API key. This closes the "we can't use Claude Code because we can't issue API keys at scale" blocker that was common at F500 Bedrock pilots in Q3-Q4 2026.

**Why it matters.**

- **Job.** **"Shipped one Claude Code hook / status line + wrote the blog post explaining why"** is a 2-hour portfolio artifact that lands interview callbacks. The admin-push feature means teams can deploy your hook across their whole org — that's distribution.
- **Startup.** **Claude Code hooks are the Zapier-for-your-terminal layer.** Write one that reads your CalDAV calendar and inserts "meeting in 5 min" alerts in your Claude Code status bar. Dog-food, publish, charge $5/month — small-but-real signal to seed VCs that you can ship a product start-to-finish.
- **Insight.** **Rename from `/release-notes` to `/changelog`** is semantic: Anthropic wants you to use this command **weekly** (the word "release" implies "every few weeks"). Model behavior for how to deploy Claude Code in-team: **weekly team-wide `/changelog` review** should be in your dev-team's standing agenda.

---

## 3. Ship this weekend: the 60-min misuse-detection memo + one Plugins-API hello-world {#3-ship-this-weekend}

**The two-artifact weekend:**

**Artifact 1 — The 300-word memo** (60 min). Topic: *"What a misuse-detection-as-a-service MVP would look like, given Dec 15's GTG-23003 three-lab joint disclosure."* See [`05` §3](./05-career-and-startup.md#3-the-45-min-memo) for the full outline. **Why this is the weekend's #1 artifact:** three-lab joint disclosure was two days ago. Every seed VC in Jan 2027 is reading the same facts; the person who writes a thoughtful 300-word framing first wins the "can I call you?" call.

**Artifact 2 — One Plugins-API hello-world** (2–3 hours). **The spec:**
- One endpoint that takes a Claude session's conversation context and returns a 3-bullet summary with action items.
- Register as a plugin against your Claude account.
- Push to GitHub with a README citing the Dec 14 GA.
- Record a 60-second demo GIF.

**Deliverable format:**
- Public GitHub repo
- README includes: (a) 1-sentence problem, (b) screenshots, (c) `#claude-plugin #plugins-api` tags, (d) your contact info.

**Why this combo.** The memo is your **thesis artifact** — recruiter-proof evidence of judgment. The Plugins-API hello-world is your **shipping artifact** — recruiter-proof evidence of execution. Together they answer the two questions every FDE / Founding Engineer interview asks: "can you think?" and "can you ship?"

**Target completion:** Sunday Dec 20 by 11pm PT. Share links in:
- The Anthropic Dev Discord (`#community-builds` channel).
- Your LinkedIn (one line each, not a thread).
- Your resume (if you don't already have a "Recent Builds" section, add one).

**What to NOT do this weekend:**
- Don't rewrite your resume (comp bands aren't going anywhere; see [`05` §1](./05-career-and-startup.md#1-fde-comp-liquid)).
- Don't shop for a new laptop because of the ANT IPO windfall of people around you (it's not your windfall yet).
- Don't apply to 20 jobs — apply to 3 you actually want and spend the rest of the time on the two artifacts above.

→ Cross-link: cadence rule in [`ME.md`](../ME.md#personal-rules) is "one artifact every weekend. Cadence > intensity." Two small artifacts in one weekend beats one big artifact once a month.
