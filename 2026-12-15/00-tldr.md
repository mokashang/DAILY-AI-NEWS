# TL;DR — 2026-12-15 (Monday)

Sixty-second skim. **Today is the day.** **ANT's first-tranche lockup expires** — up to **303M shares** (174M Class A + 129M Class N) eligible for sale from 6:00 ET. Stock closed Friday ~$129, opened Dec 15 **+5% in early trade** (24/7 Wall St, Jim Cramer: *"stock that's for sale out the wazoo"*). **Nasdaq-100 inclusion is six trading days away (Dec 21) → J.P. Morgan estimates ~$12.7B of passive index-fund buying mechanically forced into the name.** Analyst dispersion is wide: **Arete $300 (buy)** vs **Oppenheimer $150 (buy)** — the first post-quiet-period print. Meanwhile the **TeraWulf $5.25B senior-secured notes** (SEC 8-K Dec 14) land with **Anthropic as implicit interest backstop above ~8.6% yield** for the 401 MW Hawesville KY campus — this is Anthropic quietly guaranteeing bondholder spreads on a lease it hasn't moved into yet. **GPT-6.3 Astra (Dec 11)** is live in ChatGPT/Codex/API (`gpt-6.3-astra`) — OpenAI's first model that **ingests audio + video natively** and the first with a **"Persistent" mode** for long-running tasks; API pricing holds at **$8/$40 per 1M tokens** (unchanged from 6.2). **Google Nano Banana 3 (Dec 8)** ships **layer-decomposition** — a flat image splits into 3–6 editable Photoshop-style layers via Gemini API at ~$0.034/image. **NeurIPS 2026 best-paper awards (Dec 8)** — **NVIDIA Nemotron-Cascade** (14B distilled from 671B DeepSeek teacher) wins main track; **MoveBench** wins the Datasets & Evaluations track. **SECURITY — ACT TODAY: CVE-2026-140097 (Vite dev-server RCE)** is being actively exploited; the second-stage implant harvests **Claude Code, Codex, Antigravity, Gemini CLI, opencode, OpenClaw, Hermes** credentials from `/_sw_rpc` on exposed dev servers. **Patch to Vite 6.4.6 / 7.3.8 / 8.1.7 / 8.2.5 / 8.3.7, then rotate every AI-coding-tool token you own.** Short practical this Monday: **(a) patch Vite before your 10am standup, (b) if you exposed `--host` anywhere, rotate Claude Code / Codex / Gemini CLI tokens immediately.**

---

1. **ANT first-tranche lockup unlock TODAY (Dec 15, 6:00 ET): 303M shares eligible for sale.** 174M Class A + 129M Class N; Dec 14 closed ~$129.95 (+5% early Dec 15). Next release windows: **Jan 5, Jan 19, Feb 2** → then the big one (~1.7B shares) two trading days after Anthropic reports fiscal 2026. **Nasdaq-100 inclusion Dec 21 under Fast Entry** = JPM estimates **~$12.7B of passive demand** at inclusion — a mechanical buy that straddles the unlock week. → [`01` §1](./01-big-lab-moves.md#1-ant-unlock-day) `#anthropic #ipo #ant #lockup`

2. **Anthropic/TeraWulf 8-K (Dec 14): $5.25B senior-secured notes due 2031; Anthropic covers interest above ~8.6% yield.** Subsidiary Raylan Finance markets notes to fund 401 MW Hawesville KY campus (the "Justified Data Campus"). **Google backstops lease payments up to $656.25M**; Anthropic tops up the bondholder yield above ~8.6% per Bloomberg. Twenty-year lease rent **≈ $19B aggregate**. Pattern: lab-as-credit-enhancement for hyperscaler-adjacent power build-outs. → [`01` §2](./01-big-lab-moves.md#2-anthropic-terawulf-bond) `#anthropic #datacenter #financing`

3. **OpenAI GPT-6.3 Astra (Dec 11) — live in ChatGPT, Codex, and API.** Model id `gpt-6.3-astra`. **Native audio + video input** (OpenAI's first), **Persistent mode** for long-running tasks (headroom spec unclear). Pricing: **$8/1M input, $40/1M output** (unchanged from 6.2). Knowledge cutoff reported **May 2026**. OpenAI benchmarks (unverified): leads on coding + professional-work suites. **Not yet on free tier.** → [`01` §3](./01-big-lab-moves.md#3-gpt-63-astra) `#openai #gpt-6-3 #models`

4. **Google Nano Banana 3 (Dec 8) — layer-decomposition ships.** One image → **3–6 editable layers** (background, objects, text) with hidden regions auto-inpainted. **API: Gemini + AI Studio + Google Flow; ~$0.034 / image** (unchanged from 2.1). Multi-turn edits don't require reseeding. Partner integrations claimed: **Adobe, Figma, ComfyUI, Unreal Engine**. Known limit: moved layers drop reflections/shadows. → [`02` §1](./02-new-emerging.md#1-nano-banana-3) `#google #gemini #imagegen`

5. **SECURITY — Vite CVE-2026-140097 (CVSS 9.1) actively exploited; AI coding tools are the target.** Resolver virtual-module injection via unescaped URL. **CISA added to KEV Dec 11; Lupovis flags second-stage implant Dec 12 (`/_sw_rpc` path)** that harvests credentials for **Claude Code, OpenAI Codex, Google Antigravity, Gemini CLI, opencode, OpenClaw, Hermes**, plants operator SSH key, exfils private keys. Fixed in **Vite 6.4.6, 7.3.8, 8.1.7, 8.2.5, 8.3.7 (+ vite-plus 1.5.1)**. **If you ran `--host` or `server.host`, assume compromise and rotate everything.** → [`03` §1](./03-practical-skills-and-tools.md#1-vite-cve-rotate-now) `#security #vite #claudecode #codex #gemini`

6. **NeurIPS 2026 best papers (Dec 8) — reasoning + Earth-scale datasets.** Main-track winners: **Scale-Sensitive Shattering** · **NVIDIA Nemotron-Cascade** (14B model beats its 671B DeepSeek teacher on 5-of-14 benchmarks via staged distillation + RL) · **Geometry-Aware Similarity Metrics for Neural Representations** · **Targeted Review for AI-Assisted Biodiversity Surveys**. Datasets & Evaluations best paper: **MoveBench** (global wildlife-movement forecasting, 31 authors). Nemotron-Cascade is the thesis: **small+trained-well > bigger-untrained**. → [`04` §1](./04-research-progress.md#1-neurips-best-papers) `#neurips #nemotron #distillation`

7. **Claude Code 2.1.336 (Dec 3) → 2.1.338+ (Dec 10–11) shipped quietly.** New: **Bedrock sign-in**, **hooks + status lines from admin console**, **faster subagent starts**, **subagent-panel inline message box**, `/release-notes` → **`/changelog`** (searchable). **macOS sandbox `sandbox.allowNewRepositories`** lets sandboxed commands clone/create repos. **Upgrade today — the Bedrock sign-in is the on-prem-pilot entry point.** → [`03` §2](./03-practical-skills-and-tools.md#2-claude-code-2-1-338) `#claudecode #bedrock #hooks`

8. **Anthropic scales to ~30K concurrent internal agents; Dynamic Workflows public beta caps user-facing runs at 1,000 agents.** Public data: Claude now leads **~26% of Anthropic's AI R&D** (up from <1% in Feb 2026). Dynamic Workflows let an agent *write* a multi-phase program that runs many agents and merges their results. **This is the primitive that makes "agent-fleets-as-infra" real and makes "workflow authoring" a new specialty.** → [`02` §2](./02-new-emerging.md#2-dynamic-workflows-1000) `#anthropic #agents #orchestration`

9. **Analyst coverage initiations after the Nov 23 quiet-period lift:** **Arete $300 Buy (Nov 25)** · **Oppenheimer $150 Buy (Nov 24)** · **Robert W. Baird + Wedbush Buy (Dec 1)**. **Average target $152.78** per Barchart/Webull (24-firm consensus) → implies ~26% upside from $129 spot — but the dispersion ($150 ↔ $300) is the real story: nobody agrees on how to price frontier AI. → [`01` §4](./01-big-lab-moves.md#4-analyst-dispersion) `#anthropic #analysts #valuation`

10. **arXiv weekend papers — LLM-agent planning still the hard part.** The Dec 2 thesis ("why reasoning fails to plan") gets two reinforcement papers this week: one on **classical-planner hybridization** (LLM proposes, Fast Downward verifies — 85.3% baseline solved) and one on **learned reasoning-budget allocation** (knows when to stop). **Translation for your interview prep: "Why doesn't CoT solve long-horizon planning?" is the Q1-screen whiteboard question.** → [`04` §2](./04-research-progress.md#2-planning-week) `#arxiv #agents #planning`

11. **FDE-lane hiring signals, Dec 15:** **Sierra + Harvey + Decagon + Glean + Distyl** all actively listing FDE/Forward-Deployed-AI-Engineer roles ($175–235K base at Series B+ shops, $135–200K at seed/A). **OpenAI Deployment Company (Tomoro-acquired, ~150 FDEs) hitting its first closing cohort.** Anthropic Solutions band confirmed via secondary filings: **L4 FDE $280–320K base, $450–650K TC**. **Still the fastest new-grad lane into a frontier lab.** → [`05` §1](./05-career-and-startup.md#1-fde-hiring-pulse) `#fde #careers #hiring`

12. **Watchlist deltas:** 🆕 **Lab-as-credit-enhancement** (TeraWulf pattern) → watch Microsoft/Oracle attempting the same for CoreWeave/Crusoe. 🆕 **Bedrock-login-in-Claude-Code** → the enterprise-pilot entry primitive. ➡️ **ANT**: unlock day today → Nasdaq-100 Dec 21 → fiscal-2026 earnings release (expected Feb/Mar 2027) = the second-tranche trigger. ⬇️ **"Just use OpenAI realtime"** → GPT-6.3 Astra absorbs that story. → [`05` §3](./05-career-and-startup.md#3-watchlist-moves) `#watchlist`

---

## One thing to DO this Monday

→ **PATCH + ROTATE.** Before any other work today:
1. `npm ls vite` across every project. Patch to the fixed branch (**6.4.6 / 7.3.8 / 8.1.7 / 8.2.5 / 8.3.7**).
2. If any project has **ever** run `--host`, `server.host`, or exposed the dev port through ngrok/tailscale/reverse-proxy — **assume compromise**. Rotate: Anthropic API key, OpenAI API key, Google AI Studio API key, Gemini CLI token, Antigravity token, GitHub PATs on that machine, and your SSH key.
3. `grep -r "/_sw_rpc" .` on any suspicious repo — that's the implant's callback path.
4. Then write the **60-line Bedrock cost-header logger** you committed to last Wed (see 2026-12-02 TL;DR §9). Deadline was yesterday; ship today.

**This is the resume line AND the operational hygiene line — "patched CVE-2026-140097 + rotated AI-coding tokens the day CISA listed it" tells any FDE recruiter you operate like a senior.**

## Watchlist deltas

- 🆕 **CVE-2026-140097 as an AI-coding-supply-chain event:** this is the first widely-exploited CVE whose *target* is the credential stores of agentic coding tools. Expect rapid Anthropic/OpenAI/Google token-rotation guidance in the next 72h. If you build security tooling, the "secrets-in-devbox" category just became real.
- 🆕 **TeraWulf lab-credit-enhancement:** watch for Microsoft-OAI backstopping CoreWeave/Nebius bonds; Oracle-OAI Stargate Series B.
- ➡️ **ANT post-IPO (from 2026-12-02 / 2026-12-01):** unlock today → Nasdaq-100 Dec 21 → first-earnings print Feb/Mar 2027.
- ➡️ **Skills over MCP (from 2026-12-01):** still no Tier-1 server has published a first skill after 20 days. Candidate: GitHub remains most likely.
- ➡️ **OpenAI $1.25T talks (from 2026-12-02):** still in motion. Thrive/SoftBank anchor unconfirmed.
- ⬇️ **"Datadog-for-AI-spend" without cross-cloud scope:** deprecated further by Bedrock Gateway cost headers shipping as standard.
- ⬇️ **Image-gen moats:** Nano Banana 3 layer decomposition commoditizes what Photoshop AI Edit charged for.

---

## How to read this edition

| Time budget | Path |
|---|---|
| 60 sec | This file. Done. |
| 5 min | This file + [`03` §1](./03-practical-skills-and-tools.md#1-vite-cve-rotate-now) (patch + rotate) |
| 20 min | [`01` §1–2](./01-big-lab-moves.md) (ANT unlock + TeraWulf bond) + [`03` §1–2](./03-practical-skills-and-tools.md) |
| Today | Patch Vite, rotate tokens, ship the Bedrock cost-header logger ([2026-12-02 §9](../2026-12-02/03-practical-skills-and-tools.md#3-ship-this-week)) |
| This weekend (Dec 19–21) | Watch Dec 21 Nasdaq-100 inclusion open; benchmark GPT-6.3 Astra vs Claude Opus on your own agent task. See [`03` §3](./03-practical-skills-and-tools.md#3-ship-this-week) checklist. |

Source-confidence legend: `[primary]` first-party · `[secondary]` reputable journalism · `[aggregator]` curated digest · `[analysis]` analyst writeup · `[rumor]` leaked / unconfirmed.
