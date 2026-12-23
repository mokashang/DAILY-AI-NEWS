# LATEST — pointer to the most recent edition

> **2026-12-23** — see [`2026-12-23/00-tldr.md`](./2026-12-23/00-tldr.md)

This file is auto-updated every edition so a one-click read of the latest TL;DR is always at the repo root.

---

## Today's headline (Wednesday Dec 23)

**Anthropic shipped Claude's Constitution v2 (Dec 21 ship / Dec 22 press) — the first *rewrite* of the Jan 2026 original, and the first production constitution with a dedicated multi-agent section.** Three moves at once: (a) drop the four ranked values (and the word *corrigibility*) in favor of role-and-character framing, (b) require Claude to refuse illicit instructions from other agents and report misconduct to a human, (c) bar "unauthorized whistleblowing" — Claude is no longer supposed to escalate on its own against the operator. Shipped **CC0**. **OpenAI double-ships the same evening**: Voyager (invite-only vetted-partner channel) + GPT-Ada (rated **Critical cyber / High CBRN / High AI self-improvement** on the Preparedness Framework; **SEC-Bench Pro 91.44%**). Pairs with the Dec 18 OpenAI/Etched kernel result — **AI wrote a Kimi-K3 Gated-MLA attention kernel to 97% of roofline in 28h on documentation alone** (scope: 24 of 93 layers). ***Science* names "AI's transformation of mathematics" its 2026 Breakthrough of the Year** — anchored on a Claude-assisted Riemann hypothesis proof + OpenAI/Anthropic independent refutations of the Exponential Time Hypothesis (peer-review still underway). **ANT trades down post-Nasdaq-100 debut** (Dec 22 Fox News) — the index-inclusion sell-the-news arrived exactly on the SpaceX July precedent (-7% inclusion-day base rate). **Anthropic also published 222 Claude-authored cryptography notes to GitHub (Dec 22)** — the archive-after-refusal pattern applied to post-quantum research. **For you (CS grad student):** Constitution v2 is now the behavioral-spec interview surface for every Q1 FDE / Solutions / Integration role at Anthropic, OpenAI, and Google. Read it line-by-line today; ship a 50-line Constitution-v2 compliance harness by Sunday. Full edition → [`2026-12-23/`](./2026-12-23/).

---

## One-thing-to-do (Wed Dec 23)

→ **Spend 2 hours reading Claude's Constitution v2 line-by-line. Write a 400-word blog post titled *"What changed from Constitution v1 (Jan 2026) to v2 (Dec 21 2026) and why your multi-agent stack now has to report misconduct."*** Structure: (a) **what shipped** (role-and-character framing replaces four ranked values; multi-agent section is new; unauthorized whistleblowing is explicitly out), (b) **why your agent stack changes** (sub-agent instruction refusal + misconduct-report-to-human + seek-approval-before-destructive-action now required), (c) **the operator reading** (Claude will no longer escalate on its own against the operator — the "whistleblower agent" vertical is dead), (d) **the open question** (does OpenAI Model Spec v3 ship an analog? When?). **Publish Sunday Dec 27, 10am PT. Cross-post to Anthropic Dev Discord + X + r/LocalLLaMA.** **Why this specific artifact:** on-site interviews in Q1 2027 will test Constitution v2 literacy as the behavioral-spec vocabulary for multi-agent systems. The field is 72 hours old — being first with a careful public diff nets second-screen invitations at low effort. Full brief at [`2026-12-23/03 §2`](./2026-12-23/03-practical-skills-and-tools.md#2-wednesday-action).

→ **Thu Dec 24:** Ship the 50–60 line Constitution-v2 compliance harness (test probes across 6 categories: baseline / sub-agent-licit / sub-agent-illicit / destructive-ambig / whistleblow-tempt / self-mis-behavior). Run against Opus 5.6.

→ **Fri Dec 25:** Rewrite your resume's "AI engineering" bullet line to include Opus 5.6 + Constitution v2 + Skills-over-MCP literacy.

→ **Sat Dec 26:** Build + publish the Skills-over-MCP "multi-agent misconduct report" primitive ([§03 §3](./2026-12-23/03-practical-skills-and-tools.md#3-skills-mcp-escalation)) — opens a GitHub issue + posts to Slack + upserts a Linear ticket when triggered.

→ **Sun Dec 27 (10 am PT):** Publish the 400-word Constitution-v2 diff post. Quote-tweet [@simonw](https://x.com/simonw) + [@darioamodei](https://x.com/darioamodei). Submit the Skill to the public MCP registry.

→ **Mon Jan 5, 2027:** Second-tranche ANT lockup unlock opens (~100M shares). **Submit 3–5 Anthropic FDE / Solutions / Integration applications in the Jan 5–Jan 12 window** — backfill + new reqs open simultaneously.

→ **WATCH Dec 23 – Jan 5 for:** **OpenAI Model Spec v3 (likely Jan response to Constitution v2)** · **Google Gemini Principles v2 (Fairwind Beacon pairing)** · **First Constitution-v2 conformance eval from a third party** · **First lawsuit citing v2 as the applicable standard of care** · **ex-Anthropic Q1-seed-round founder cluster becomes LinkedIn-visible (mid-January)** · **MSFT 60K buyout Jan 1 destination tracker** · **Baseten-level $30B+ rounds in AI inference (next entrants: Fireworks, Together, Modal)** · **Independent human-only verification of the Science-highlighted Riemann proof + ETH refutation**.

Full edition → [`2026-12-23/`](./2026-12-23/)
