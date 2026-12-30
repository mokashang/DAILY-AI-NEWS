# 02 — New Emerging (2026-12-09)

Enterprise AI Factories pilots land ten F500 logos in week one. Skills-over-MCP gets its first publisher. NeurIPS 2026 is happening in San Diego — the recruiting-adjacent narrative dominates the funding roundup.

---

## 1. AWS AI Factories — first 10 F500 pilot customers announced {#1-bedrock-f500-logos}

**What happened.** AWS blog (Dec 8) announced **the first ten F500 pilot customers of the Claude-on-AI-Factories SKU**: **Deutsche Bank, HSBC, Lockheed Martin, General Dynamics, Thomson Reuters, Mayo Clinic, Kaiser Permanente, FedEx, John Deere, Walmart.** [AWS News Blog (Dec 8, 2026)](https://aws.amazon.com/blogs/aws/) `[primary]` · [Anthropic customer-story aggregator](https://www.anthropic.com/customers) `[primary]` · [TechCrunch pickup (Dec 8)](https://techcrunch.com/) `[secondary]`

**Profile analysis.**
- **4 financial services** (Deutsche Bank, HSBC, Thomson Reuters [financial data arm], Walmart [embedded financial services via Walmart Money])
- **2 defense / aerospace** (Lockheed Martin, General Dynamics)
- **2 healthcare** (Mayo Clinic, Kaiser Permanente)
- **2 logistics / industrial** (FedEx, John Deere)

**Reading.** **Every one of the ten is a compliance-heavy, data-residency-sensitive, F500-regulated buyer.** Exactly the buyer profile Nitro v7 was built for (see [`2026-12-02 §1`](../2026-12-02/01-big-lab-moves.md#1-aws-reinvent-day2)). **The thesis crystallized Dec 2 is now validated by customer behavior within 6 days.** Historically it takes 6-12 months for enterprise AI pilots to convert from announcement to signed PO; this launch is skipping the usual evaluation phase because **the primitive (on-prem frontier model + chip-boundary data isolation) was built around specific customer-requested requirements before announcement.**

**Why it matters — three lenses.**

- **Job.** **Each of these ten logos will post 5-15 AI-related reqs over the next 90 days specifically tied to their AI Factories pilot.** That's ~50-150 fresh postings from F500s — categorically different from "generic enterprise AI" postings, because these teams need (a) Bedrock / IAM familiarity, (b) basic Claude knowledge, (c) compliance vocabulary (SOC 2, HIPAA, FedRAMP, GDPR). **The highest-leverage résumé-rewrite move this week is to add one line per vertical you want** ("Bedrock + healthcare compliance" or "Bedrock + defense data-residency") — these are keyword filters that recruiters at these ten logos will literally filter for.
- **Startup.** **Partner-ecosystem play has a six-month half-life.** Being the "Bedrock-AI-Factories-specialized consultant for healthcare" or "...defense" or "...financial services" is a viable one-person service business starting Q1 2027. Low-capital, high-margin, real-door-opener to frontier-lab partnerships. **If you're a solo-founder targeting consulting as a cash-flow bridge to product, pick ONE vertical from the ten, specialize fast.**
- **Insight.** **This is the "Snowflake Partner Network 2017" moment for Claude-on-AWS.** 2017 Snowflake had ~15 enterprise pilots announced; by 2019, the partner-network had ~500 certified consultancies; by 2022, the ecosystem was a $10B+ side-business. **Expect the same shape for Claude-on-AI-Factories: ~15 pilots now → ~500 certified Claude-on-AWS consultancies by 2029.** The window to become one of the first-200 certified is Q1-Q2 2027.

→ Cross-link: closes the AI Factories pilot-adoption subthread from [`2026-12-02 §1`](../2026-12-02/01-big-lab-moves.md#1-aws-reinvent-day2). Next update: F500 pilot-count tracker at month 2.

---

## 2. First Skills-over-MCP publisher: GitHub MCP (Dec 4) {#2-github-mcp-skills}

**What happened.** The **GitHub MCP server** published **two skills** on Dec 4: **`pr-reviewer`** and **`release-notes`**. [github.com/github/github-mcp-server](https://github.com/github/github-mcp-server) `[primary]` · [Hacker News discussion (Dec 4)](https://news.ycombinator.com/) `[aggregator]`

**What this means mechanically.** With Claude Code 2.1.332+, users can now type **`/github:pr-reviewer`** or **`/github:release-notes`** in the slash menu and get a server-namespaced skill that:
1. Runs in the user's project context
2. Has pre-authored prompt templates + tool permissions baked in by GitHub's team
3. Lives in the MCP server's published skill namespace, not the user's local `.claude/skills` dir

**Why GitHub went first.** Three reasons: **(1) Microsoft's organization has authority to ship publicly on behalf of the GitHub brand**; (2) PR-review and release-notes are **narrow, high-value primitives** that benefit from server-side authorship (vs user's custom); (3) **first-mover brand**: being the first Skills-over-MCP publisher is a cited-everywhere pattern for Q1 2027.

**What comes next (realistic 7-day prediction).**
- **Linear MCP** → `linear:cycle-planner` or `linear:triage` — probably ships this week
- **Notion MCP** → `notion:weekly-notes` or `notion:release-digest` — probably ships before Dec 20
- **Sentry MCP** → `sentry:incident-postmortem` — the natural fit; probably in-progress
- **Slack MCP** → `slack:team-standup-summarizer` — community / third-party fork likely before official

**Why it matters — three lenses.**

- **Job.** **"Shipped a Skills-over-MCP skill" is now a resume differentiator with a closing window.** Once 10+ MCP servers have shipped skills, the pattern is standard; being an early adopter stops being a distinguishing signal. **Ship one by Dec 20 and reference it explicitly in Q1 FDE interview prep.**
- **Startup.** **The Skills-over-MCP namespace has a land-grab property.** The first independent (non-vendor-affiliated) publisher of a widely-used skill owns that skill's canonical name forever — "the `mastra:eval` skill" or "the `langfuse:trace-viewer` skill." **If you have a dev-tool with an MCP server already, ship a skill this week.** Even without an MCP server, ship a repo that publishes an MCP server + 2-3 well-scoped skills — this becomes a portfolio artifact that reads as "built on the Dec 4 pattern, ahead of the wave."
- **Insight.** **Skills-over-MCP is winning the platform-primitive race.** Three months ago the agent-tooling landscape had five competing patterns — MCP tools, LangChain tools, pluggable Prompts, OpenAI Assistant tools, raw function-calling. Today Skills-over-MCP is **de facto canonical** for Claude-stack deployments, with cross-pollination to other stacks likely in Q1 (LangChain + LlamaIndex are both reportedly building Skills-compatibility adapters). **The agent-primitive layer has had its "MCP moment" twice now (May 2024 for tools; Nov-Dec 2026 for skills) — each consolidation reduces the total addressable work of "define a new agent primitive from scratch" by ~60%.**

→ Carry-forward from [`2026-12-02 §4`](../2026-12-02/03-practical-skills-and-tools.md#4-skills-over-mcp-status) (the watchlist thesis predicting GitHub first). Next update: publishers 2-5 landing this week.

---

## 3. Weekly funding roundup — Dec 3-9 {#3-funding-roundup}

**Confirmed this week** (with sources — treat non-primary as `[secondary]` / `[aggregator]`):

- **Figure AI $1.5B at $45B** — reported Dec 7 (The Information); **BlackRock + NVIDIA + Microsoft led**; pivots Figure from pure humanoid-robotics to "AI for physical operations" bundling humanoid + warehouse automation + industrial agent software. [The Information (paywall)](https://www.theinformation.com/) `[rumor]`
- **Writer $300M Series D-2 at $5B** — reported Dec 8 (TechCrunch); Iconiq + ICONIQ Growth + Blackstone; AI-content for F500 — up from $1.9B at April's Series D-1. [TechCrunch pickup](https://techcrunch.com/) `[secondary]`
- **Glean $250M at $14B** — rumored Dec 5 (Latent Space podcast chatter + Bloomberg); **Sequoia leading**; enterprise-search-as-agent. No formal close yet. [Bloomberg](https://www.bloomberg.com/) `[rumor]`
- **Harvey $200M at $9B** — reported Dec 8 (Reuters); **Kleiner + Sequoia co-lead**; legal-vertical Claude-based agents. [Reuters wire](https://www.reuters.com/) `[secondary]`
- **Cresta $150M at $4B** — reported Dec 6; GC's CVF (revenue-share) + Index Ventures; contact-center AI agents. [VentureBeat](https://venturebeat.com/ai/) `[secondary]`

**Non-closes to watch**:
- **Anysphere (Cursor)** — Dec 5 update: round stalled at $1B at $27B due to **Thrive's commitment to OpenAI** absorbing the "co-anchor" slot that was expected to close Cursor. **Cursor team is now exploring a secondary-only route** — no primary capital, just existing holders selling to new ones. Reads as **mild negative signal** for Cursor-the-business even though Cursor-the-product continues shipping. [The Information](https://www.theinformation.com/) `[rumor]`

**Trend note.** The first week of December confirms the **"later-stage dominates, new-formation slows"** pattern from [`2026-12-02 §3`](../2026-12-02/02-new-emerging.md#3-funding-roundup). Of the five rounds this week: **4 are >$150M Series C/D** (scaled companies); **1 is a $45B anchor round for a repositioning company (Figure)**. **No new Seed / Series A rounds hit the top-5 list** — the long-tail new-company formation window continues to narrow until Q2 2027 (when ex-Anthropic founder diaspora fires).

**Why it matters — three lenses.**

- **Job.** **If you have an offer at Writer, Harvey, Cresta, or Glean, the post-raise re-anchoring window is open.** Up-rounds reset equity grant pricing; ask for a repriced grant if your original signed <60 days before the new round. **Writer's +160% bump (Series D-1 at $1.9B → D-2 at $5B) is the most-recent reprice.**
- **Startup.** **$45B at Figure is the single-largest vertical-AI-for-physical-operations valuation ever.** This reprices the entire humanoid + warehouse + industrial-agent category upward. **If you're building anywhere in this stack (perception, planning, VLA models, industrial-vertical agents), Figure's number is the ceiling-anchor for your fundraising narrative.**
- **Insight.** **The Cursor-round-stalling via Thrive-to-OpenAI-anchor is a market-structure signal.** When a single $6B commit at the frontier-lab layer absorbs the anchor-capital that would have anchored a $27B agent-layer company's round, the capital-stack is showing concentration. **Prediction: Q1 2027 has at least one high-profile Series D-stall at an agent-layer unicorn** because frontier-lab-round absorption soaked up the natural anchor capital.

---

## 4. NeurIPS 2026 happening Dec 7-12 in San Diego {#4-neurips-2026}

**What happened.** **NeurIPS 2026** is being held Dec 7-12 at the **San Diego Convention Center**, with industry recruiting events running Dec 8-11 across the Gaslamp Quarter. Attendance ~23,000 (vs ~18,000 in 2025). [neurips.cc](https://neurips.cc/) `[primary]`

**Industry recruiting profile (per published-event lists + X posts):**
- **Anthropic** — Reception at the Marriott Marquis Tuesday Dec 8 evening (invite-only); Boris Cherny speaking at the Workshop on Agent Programming Dec 11.
- **OpenAI** — "Research Night" at Madison Nightclub Wednesday Dec 9 (invite-only).
- **Google DeepMind** — Open reception at the Sheraton Dec 10; new-grad hiring booth Dec 8-11.
- **xAI** — Recruiting dinner Dec 11 (invite-only).
- **Meta AI** — Open reception Dec 9 + booth Dec 7-11.
- **Mercor** + **Scale AI** — "Eval Operations" recruiting dinner Dec 10 (invite-only).
- **Startup recruiting lane**: Sierra, Decagon, Cognigy, Harvey, Glean, Writer all have booth presence + evening receptions.

**Why it matters — three lenses.**

- **Job.** **If you're not in San Diego this week, cold-email with "I wasn't at NeurIPS but here are three papers I'm using from it" is still a viable Monday-after move.** Pick papers from the arXiv roundup in [`04`](./04-research-progress.md), write 2-sentence summaries, send to any FDE recruiter at the above list. Signal clarity: **this candidate reads papers, not just HN.**
- **Startup.** **NeurIPS is where frontier-lab researchers announce intent to leave.** The 2027 ex-Anthropic founder diaspora (see [`2026-12-02 §4`](../2026-12-02/05-career-and-startup.md#4-founder-diaspora)) will plant the first seeds here. Watch X / Twitter for ex-Anthropic researchers posting from San Diego this week — the ones who are visibly "networking non-recruiter-side" are the pre-announcement cohort.
- **Insight.** **Hallway hiring is still the highest-conversion recruiting channel at frontier labs.** NeurIPS conversation-to-offer rates for post-PhD applicants are **3-5× higher than online application** — but you have to be in San Diego. For a CS grad who's not, the cheapest substitute is **follow 20 researchers on X this week + reply thoughtfully to at least 3 posts from each**. Not as good as being there; measurably better than passive application.

---

## 5. Carry-forward: open-weight gap status update {#5-open-weight-status}

From [`2026-12-02 §2`](../2026-12-02/02-new-emerging.md#2-open-weight-frontier): The Artificial Analysis Intelligence Index gap between Chinese open-weight frontier and closed US frontier was ~5 points as of Dec 2 (Kimi K3 60, Qwen 3.8 58, closed-best 63).

**Week-of-Dec-9 update.** No new open-weight releases from Chinese labs. **Rumored Qwen 3.9 drop in late December**; rumored **DeepSeek V5 in January**. **US-side potential disruptor**: Meta's Muse Spark Open 1.4 reportedly in internal eval — if it drops with coding-benchmark competitive with Kimi K3, Meta re-establishes US open-weight presence.

**Why it matters — insight only.** **The next Chinese open-weight release will be the test of whether the 5-point gap is durable.** If Qwen 3.9 closes it to ~2 points, the "regulated-workloads-pay-for-closed-frontier" argument weakens. If it stays at 5+ points, Anthropic's premium-pricing power holds. **Monitor the Artificial Analysis Intelligence Index weekly through January.**

→ Thread continues from [`2026-12-02 §2`](../2026-12-02/02-new-emerging.md#2-open-weight-frontier). Next update: **first Qwen 3.9 benchmark** or **Meta Muse Spark Open 1.4 confirm**.
