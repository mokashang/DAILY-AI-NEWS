# TL;DR — 2026-12-01 (Tuesday)

Sixty-second skim. **Anthropic is a public company. The rest of the market re-rated around it.** On **Nov 18** Anthropic priced the IPO at **$83/share** (above the $70–78 range); on **Nov 19** ANT opened at **$111.50 (+34%)** and peaked near a **$2T intraday valuation**, then round-tripped — by **Nov 25** CNBC called it a "clunker" at **$81.90 (below IPO)**; by **Nov 27** the stock had recovered to **~$92**, closing the first full week **~11% above IPO**, market cap **~$1.3T**. **The first lockup tranche — ~303M shares — unlocks Dec 15**; **Nasdaq 100 inclusion decision this month** is the next bid. Underneath: **AWS re:Invent kicked off today** with **Claude on-prem via AWS AI Factories + Claude Managed Agents for Bedrock + Bedrock Gateway (per-user/group/role $ budget pre-request + smart routing)** — Anthropic is now deployable *inside* a customer's own data center, through AWS. **Skills over MCP shipped to public beta (Nov 24); Tasks + Elicitation went GA** on Pro/Max/Ultra; **Claude Code 2.1.332 (Nov 25)** namespaces MCP-served skills as `server:skill` in the `/` menu. On the funding side: **Isomorphic Labs $5B Series C** (Nov 17, Greenoaks + Sequoia lead) is the largest AI drug-discovery round ever; **LangChain $300M Series C at $3B** (Nov 13, CapitalG lead) locks in the agent-tooling layer; **Shield AI $2B at $28.8B** (Nov 5) and **Mercor $750M Series D** (mid-Nov) complete the month's ≥$750M club. **OpenAI scaled back its mega-round** to ~$20B at **$1.25T valuation** (FT, Dec 1) and **pushed its IPO to H1 2027** — "frontier lab IPO track" is now officially a two-horse race with Anthropic ~6 months ahead. **MSFT 60K buyout deadline is today** — projected uptake **<5% = ~3,000 engineers** to market by Jan 1. **ChatGPT 6.2 Astra** (early access) identified the author of an anonymous 1808 sketchbook in ~20 min (TechCrunch, Nov 30) — the "LLM as primary-source historian" use case is live.

---

1. **Anthropic ANT public: Nov 18 priced $83, Nov 19 opened $111.50, by Nov 27 ~$92 (first week +11%).** 980M Class A shares; $19.7B TTM revenue; dual-class founder control preserved. **~303M shares unlock Dec 15** (first tranche). Nasdaq 100 inclusion decision this month. Full lockup clears on earlier of (a) release of Q1 2027 earnings or (b) 180 days = mid-May 2027. **Founders fully locked through spring 2027.** → [`01` §1](./01-big-lab-moves.md#1-anthropic-ant-public) `#anthropic #ipo #ant`

2. **AWS re:Invent Day 1 (Dec 1): Claude on-prem via AWS AI Factories + Claude Managed Agents for Bedrock + Bedrock Gateway.** AI Factories ship a managed AWS AI stack (Trainium and/or NVIDIA GPUs) into the customer's own DC — **Claude becomes air-gap-deployable without leaving the Anthropic model line**. Bedrock Gateway enforces a **$ budget per user / group / IAM role pre-request** + smart routing. Amazon also announced direct Trainium sales to outside customers from late 2027. → [`01` §2](./01-big-lab-moves.md#2-aws-reinvent) `#aws #anthropic #onprem`

3. **Skills over MCP + Tasks + Elicitation (Nov 24) → Claude Code 2.1.332 (Nov 25).** Public beta lets any MCP server publish skills Claude discovers at startup; they show as `server:skill` in the `/` menu alongside local skills. **Tasks and Elicitation are now GA** on Pro/Max/Ultra plans. Caveat: Claude Code **ignores tool-permission and hook settings declared by an MCP-served skill** — gate those at the server. → [`03` §1](./03-practical-skills-and-tools.md#1-skills-over-mcp) `#claude-code #mcp #skills`

4. **OpenAI scaled back mega-round to ~$20B at $1.25T (FT, Dec 1); IPO pushed to H1 2027.** Original target was larger; weak investor demand after the Anthropic debut forced a re-cut. **Q3 revenue ~$10B (quarterly) with growing losses.** Sam Altman also called publicly (Nov 30) for **bounded superintelligence capability caps that loosen as safety measures improve** — the first substantive post-IPO OpenAI positioning move. → [`01` §3](./01-big-lab-moves.md#3-openai-funding-reset) `#openai #funding #ipo`

5. **Isomorphic Labs $5B Series C (Nov 17, Greenoaks + Sequoia co-lead).** Alphabet-backed, London-based AI drug discovery. Oversubscribed, with a16z + Thrive + GV + CapitalG participating. **Total external funding now ~$7.7B.** Use of funds: push lead candidates into clinical trials; expand global compute. No molecule in human trials yet — this is a bet on the design engine. → [`02` §1](./02-new-emerging.md#1-isomorphic-labs) `#funding #biotech #alphafold`

6. **LangChain $300M Series C at $3B (Nov 13, CapitalG lead).** IVP + Sapphire + GIC + DFJ Growth participate; **valuation 2.4× the Oct 2025 Series B ($1.25B)**. Use of funds: LangSmith enterprise. **7,000+ orgs on LangSmith.** This closes the "generic agent framework" wedge — any new agent-tooling startup now has to justify why it's not a LangSmith plugin. → [`02` §2](./02-new-emerging.md#2-langchain) `#funding #agents #infra`

7. **Shield AI $2B Series H + structured equity at $28.8B (Nov 5); Mercor $750M Series D (~$20B); Genesis AI $500M Series A at $3.5B (Nov 17); Agon $70M Series A (Nov 27).** Defense-AI + talent-marketplace + robotics-foundation-model got the biggest cuts of the month. **November 2026 AI funding tracker: ~$17B across 42 rounds through Nov 27.** → [`02` §3–4](./02-new-emerging.md#3-shield-ai) `#funding #defense #robotics`

8. **MSFT 60K voluntary buyout: deadline today (Dec 1), exit by Dec 31.** Projected uptake **<5% = ~3,000 engineers** to market by Jan 1. **Xbox, Windows, Copilot, finance divisions eligible.** Third voluntary-separation program in 2026. **Nadella explicitly ties this to AI efficiency** — $500M in reported AI-driven cost savings YTD. → [`05` §1](./05-career-and-startup.md#1-microsoft-buyout-closes) `#msft #layoffs #jan2027`

9. **ChatGPT 6.2 Astra (early access) attributes 1808 sketchbook to a specific Canadian fur-trade artist in ~20 min** (TechCrunch, Nov 30). First widely-reported case of an LLM meaningfully contributing to primary-source historical attribution. **Humanities-AI research assistant is now a defensible startup wedge.** → [`04` §1](./04-research-progress.md#1-chatgpt-62-primary-source) `#openai #research #humanities`

10. **Research this week: RLiD (arXiv 2611.02455) — decision-plane RL hits 99.3% on ALFWorld in 12.7 H100-hours vs 86.6% / 17.3h for token-level RL on the same base LLM.** Also: **"What Does Multi-Turn RL Really Improve in LLM Agents?" (2611.06483)** warns that gains remain brittle to interaction constraints; **RL from LLM-Generated Suboptimal Demos (2611.29732)** shows even noisy LLM advice accelerates RL. → [`04` §2–3](./04-research-progress.md#2-rlid) `#arxiv #rl #agents`

11. **Chinese open-weight frontier update: Kimi K3 (Moonshot) 60 Intelligence-Index vs Qwen 3.8 (Alibaba) 58, vs best closed 63 (Artificial Analysis).** K3 leads on DeepSWE (67.5 vs 56.6) and HLE; Qwen 3.8-Max edges some tool-use benches. **The gap to closed frontier is now <5 points on the Intelligence Index** — serving a Chinese open model on your own GPUs is a plausible pricing play for non-US customers. → [`02` §5](./02-new-emerging.md#5-open-weight-frontier) `#china #open-source #meta`

12. **FDE comp bands now public (post-IPO disclosure effect): OpenAI base $162K–$280K + TC est. $350K–$550K; Anthropic $280K–$320K (now verifiable via S-1 / proxy data); Palantir new-grad $135K–$145K + equity; Big 4 consulting FDE track $85K–$110K base.** Aced + FDE Pulse comp guides updated. **The Anthropic IPO made frontier-lab comp bands disclosable**, which means **your counter-offer leverage just increased** if you have an offer in hand. → [`05` §2](./05-career-and-startup.md#2-fde-comp-public) `#fde #careers #comp`

13. **Practical this week: (a) Skills over MCP → publish a skill from your own MCP server (your public portfolio artifact now has a direct Claude Code integration path); (b) Bedrock Gateway → write a 30-line IAM-role→$ budget policy for your Anthropic key before your usage audit; (c) `/plan` + SubagentStop hooks from Claude Code 2.1.3xx → the "tests-as-spec" loop now has a stop-condition primitive; (d) ChatGPT Dots + Space (DevDay 2026 Sept 29) — persistent agents with shared context are the pattern copy-paste-ready for your weekend build; (e) AI Factories = first real "frontier model on-prem" SKU — enterprise-AI-integration roles just got a new clearing rate. → [`03`](./03-practical-skills-and-tools.md) `#claude-code #mcp #bedrock #tests-as-spec`

14. **Re-price of the month: *liquidity* for frontier-lab equity is real.** Anthropic insiders at ≤10% day-1 ceiling + Dec 15 first-tranche unlock + May 2027 full unlock = **Q1–Q2 2027 is the largest ex-frontier-lab seed deployment window of the cycle**, bigger than the ex-Palantir 2015 or ex-FAANG 2022 waves. OpenAI Residency / Anthropic AIS Fellowship / DeepMind Early Career apps for the fall 2027 cohort now have a plausible 2-year "join-build-exit-fund" arc. **If you were ever going to try a startup off a frontier-lab job, the window opens in Q1 2027.** → [`05`](./05-career-and-startup.md) `#careers #ipo #seed-window`

---

## One thing to DO this Tuesday

→ **Build-and-publish one MCP server that exposes a skill via the Skills-over-MCP protocol — ship by Sunday Dec 7.** The public beta is 7 days old; **every FDE / Integration-Engineer screener this quarter will ask whether you've tried it**, because it's the newest Anthropic developer-platform primitive. Minimum viable artifact: 1 MCP server, 1 skill (`SKILL.md` + prompt), 1 README with install instructions for Claude Code `/mcp add`, 1 demo gif. Target: **~6 hours total**. Even an imperfect version answers the question "have you shipped on the latest primitive?" with "yes, here's the repo" — that beats any answer that starts with "I was planning to." Details in [`03` §1](./03-practical-skills-and-tools.md#1-skills-over-mcp).

## Watchlist deltas

- 🆕 **ANT first lockup tranche Dec 15 + Nasdaq 100 inclusion decision in December:** new thread. Track price action around the unlock and whether index-fund passive demand absorbs the supply.
- 🆕 **ANT founders' May 2027 unlock = Q2 2027 seed window:** new thread. Track which early Anthropic employees publicly set up angel syndicates this quarter.
- 🆕 **Claude on-prem via AWS AI Factories:** new thread. Watch which first-wave F500 customer (Palantir? JPMC? Lockheed?) announces a signed AI Factories deployment first.
- 🆕 **Bedrock Gateway (per-role $ budget):** new thread. This is a cost-governance primitive — watch whether Azure + GCP ship equivalents by Q1 2027 and whether a "Bedrock Gateway for your stack" open-source copycat emerges.
- 🆕 **Skills over MCP:** new thread. Track whether the top MCP-registry servers (GitHub, Linear, Notion, Slack) publish skills by Jan 1.
- 🆕 **OpenAI IPO delay to H1 2027:** new thread. Track whether the $1.25T talks close and whether Anthropic's Day-1 pop convinced any OpenAI insider to leak a more aggressive target.
- 🆕 **ChatGPT 6.2 Astra primary-source attribution:** new thread. Watch which humanities / law / archival-research startup is the first to publicly build on 6.2 Astra as its research-assistant base model.
- 🆕 **MSFT buyout outcome Jan 1:** new thread. Track uptake %, destination companies, and whether Q1 2027 pre-seed deal flow spikes from ex-MSFT founders — compare against the 2023 Twitter-diaspora rate.
- 🆕 **Isomorphic $7.7B total funding + no human trial yet:** new thread. Watch the first IND filing timing; that's the moment the "AI-first pharma" thesis gets tested with an FDA decision.
- ➡️ **FDE lane (from 2026-11-14):** comp bands crystallize further; ANT IPO makes Anthropic bands disclosable. Apply this week.
- ➡️ **Anthropic IPO (from 2026-11-14):** closed as of Nov 19. Thread folds into **ANT post-IPO** watchlist above.
- ➡️ **"Tests-as-spec" (from 2026-11-14):** Claude Code `/plan` + SubagentStop hooks now ship in stable; the pattern is now the project-template default for new `.claude/` repos.
- ⬇️ **Generic LLM agent framework pitches:** further deprecated. LangChain's $300M at $3B and the Skills-over-MCP release close the wedge.
- ⬇️ **"We can fine-tune Llama":** further deprecated. US open-weight frontier (Muse Spark Open) continues to trail Kimi K3 / Qwen 3.8 — if you're going to serve on open weights you're serving on Chinese weights, which is a *geopolitical* bet, not a *technical* one.

---

## How to read this edition

| Time budget | Path |
|---|---|
| 60 sec | This file. Done. |
| 5 min | This file + [`01` §1](./01-big-lab-moves.md#1-anthropic-ant-public) (ANT post-IPO) |
| 20 min | [`01` §1–3](./01-big-lab-moves.md) + [`05` §1–2](./05-career-and-startup.md) — ANT + AWS + OpenAI reset + MSFT exit + FDE comp |
| Today | [`03` §1](./03-practical-skills-and-tools.md#1-skills-over-mcp) — install Claude Code 2.1.332 + wire one MCP server to publish a skill |
| This weekend | Ship the MCP-published-skill artifact by Sunday Dec 7. See [`03` §1](./03-practical-skills-and-tools.md#1-skills-over-mcp) checklist. |

Source-confidence legend: `[primary]` first-party · `[secondary]` reputable journalism · `[aggregator]` curated digest · `[analysis]` analyst writeup · `[rumor]` leaked / unconfirmed.
