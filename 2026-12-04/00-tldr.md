# TL;DR — 2026-12-04 (Friday)

Sixty-second skim. **AWS re:Invent 2026 wrap-up week delivered the biggest hyperscaler counter-punch of the year — AWS is now a first-party model company.** Three days after the Claude-on-prem announcement, Amazon shipped **Ergo**, its own frontier-grade open-weights model (**1.1T parameters total, ~55B active, MoE**), with downloadable weights on Hugging Face under the **Amazon Ergo Open-Weights License** (not OSI-approved — redistributors with >$20M in Ergo-hosted revenue need a separate agreement). Amazon claims #1 on all seven coding benchmarks among US open-weights models — but Ergo still trails closed models on Amazon's own leaderboard. **The real punchline is the deployment stack:** standard Ergo runs >400 tok/s on **Trainium3**; **Ergo Turbo on Trainium3SR** (new high-interactivity rack) hits ~**2,200 tok/s** — ~10× the GB300 baseline on NVIDIA's own benchmark. **Pricing: $1/$3 per 1M (input/output), significantly undercutting Opus and Fable.** · **NVIDIA Vera Rubin went GA on Amazon EC2** (Dec 1) — P7-VeraRubin UltraServers + P7-Rubin instances live; AWS + NVIDIA announced **2M additional GPUs for 2027-2028** across AWS Global Infrastructure. · **Shared Kiro Crew** (Day 1) extends Kiro's agent workspace to whole engineering teams — one developer's corrections + context become shared across the team; **Claude Code, Codex, Cursor, and Kiro all get a common API + skill set**, developers can set agent-scoped guardrails. · **Sierra closed $1.75B Series F at $30B** (Nov 23, Greenoaks + Lightspeed lead; $400M+ ARR) — the AI-agent CX category now has a clear leader with >2× its May valuation. · **ANT stock** closed the second week in the **$81-88 band** — the Dec 15 lockup (**~303M shares, ~31% of IPO float**) is still the biggest supply event of 2026. · **Research: the "when to think more" question got two more papers** — PORA (2610.27119) + "When Should Agents Think?" (2610.12061) — both argue adaptive-reasoning policies beat fixed-depth chain-of-thought by ~20-40% in token cost at matched accuracy. · **Practical: Download Ergo weights this weekend + benchmark on one real coding task vs Claude Haiku 5.5 and GPT-5.6 Sol — this is the resume artifact of the week.**

---

1. **AWS ships Amazon Ergo — its first frontier-grade open-weights model, at ~55B active / 1.1T total MoE, running at ~2,200 tok/s on Trainium3SR.** The strategic read: **AWS no longer has to route every Bedrock inference dollar back to Anthropic or OpenAI.** Amazon now has a credible first-party model for its own Bedrock stack, open-weighted under a commercial-friendly (but not OSI-open-source) license. **Priced $1/$3 per 1M — ~65% cheaper than Fable, ~85% cheaper than Opus.** → [`01` §1](./01-big-lab-moves.md#1-amazon-ergo) `#aws #ergo #open-weights #trainium`

2. **Trainium3SR + Ergo Turbo = the "interactive agent" SKU.** Standard Trainium3 → >400 tok/s on Ergo; Trainium3SR (new high-speed rack) + Ergo Turbo → ~2,200 tok/s. **This is what makes "500ms-latency conversational agent" economically feasible at $3/1M output.** Trainium4 slated for **H2 2027** — NVIDIA Vera Rubin GA on AWS EC2 is the near-term NVIDIA alternative. → [`01` §2](./01-big-lab-moves.md#2-trainium3sr) `#trainium #inference #aws #latency`

3. **NVIDIA Vera Rubin GA on Amazon EC2 (Dec 1, 2026).** P7-VeraRubin UltraServers + P7-Rubin instances generally available. **AWS + NVIDIA jointly committed 2M additional GPUs for 2027-2028** across AWS Global Infrastructure (Blackwell Ultra, Rubin, Rubin Ultra). Ergo on Vera Rubin shows **~10× performance vs GB300** per NVIDIA's own benchmark. → [`01` §3](./01-big-lab-moves.md#3-nvidia-vera-rubin) `#nvidia #vera-rubin #aws #gpu`

4. **Shared Kiro Crew: Kiro's agentic IDE expands from solo-developer to team.** AWS re:Invent Day 1 launch (Dec 1). **A "Kiro Crew" is a persistent group of agents that keeps context between sessions.** Before: one developer owned a crew. Now: crews shared across engineering teams, one dev's corrections propagate. **Common API + skill registry across Kiro / Claude Code / Codex / Cursor** — AWS is pushing itself to be the agent interoperability layer. → [`01` §4](./01-big-lab-moves.md#4-shared-kiro-crew) `#aws #kiro #agents #claude-code`

5. **Sierra $1.75B Series F at $30B valuation (Nov 23, 2026) — officially the largest AI-agent-platform round of 2026.** Greenoaks + Lightspeed lead; Benchmark, Sequoia, GV, Tiger Global follow-on. **$400M+ ARR, up from <$100M at the May 2026 raise.** Valuation doubled in ~6 months. **Bret Taylor's playbook validated: enterprise AI-agent platforms with CX as the first wedge is now a real category, not a frame.** → [`02` §1](./02-new-emerging.md#1-sierra-series-f) `#funding #sierra #agents #cx`

6. **ANT stock week 2: $81-88 band; Nov 25 $81.90 low, Nov 27 ~$92, Dec 2 close ~$88.30.** Range-bound as the Dec 15 lockup draws near. **Dec 15 first tranche: ~303M shares, roughly 31% of IPO float.** First visible insider-seller behavior drops in the S-1 Form 4 filings 48-72 hrs after the unlock. **Nasdaq 100 inclusion decision mid-to-late December** is the only remaining positive catalyst for December. → [`01` §5](./01-big-lab-moves.md#5-ant-week2) `#anthropic #ant #ipo #lockup`

7. **Research: adaptive reasoning depth is the current frontier knob.** Two arXiv papers this cycle: **PORA** (arXiv:2610.27119, learning when extended reasoning pays off — ~90% accuracy at ~40% token cost on their benchmark) and **"When Should Agents Think?"** (arXiv:2610.12061, cross-turn estimation for agent reasoning depth). **Together with Dec 2's "Why Reasoning Fails to Plan," the three papers form a 2026 Q4 research arc: more reasoning ≠ more capability; the decoder has to know when to stop.** → [`04` §1-2](./04-research-progress.md#1-adaptive-reasoning) `#arxiv #reasoning #agents`

8. **Practical this week:** (a) Download **Ergo weights from Hugging Face** this weekend + run on one coding benchmark vs Claude Haiku 5.5 and GPT-5.6 Sol → the single most recruiter-visible artifact you can ship in 72 hours. (b) **Add one Trainium3SR + Bedrock Gateway cost-router shim** to your MCP server portfolio — this is "FDE interview whiteboard problem of Q1." (c) Draft a **one-page "Ergo vs Claude vs GPT: when to route where"** memo (open-weights vs closed; cost vs latency vs quality) — publish on Monday. → [`03` §1-3](./03-practical-skills-and-tools.md) `#ergo #claude-code #resume`

9. **The AWS × Anthropic coopetition thesis crystallizes.** On Monday Dec 1, AWS shipped Claude on-prem via AI Factories. On Wednesday Dec 3, AWS shipped Ergo and said Ergo matches Claude on coding benchmarks. **This is the pattern every hyperscaler will follow: (a) sign massive multi-year commit with the frontier lab, (b) wrap the lab's model in a managed-agent SKU, (c) quietly ship your own model that competes head-to-head.** AWS executed all three in **72 hours**. **Azure (Phi-6) and GCP (Gemma 4) will finish the same pattern in Q1 2027.** → [`01` §6](./01-big-lab-moves.md#6-coopetition-thesis) `#aws #anthropic #coopetition #hyperscaler`

10. **Career: "Open-weights model deployment engineer" just became a real titled role.** Ergo + Kimi K3 + Qwen 3.8 + GLM 5.3 + Llama 5 are all deployable today; enterprise adopters need engineers who can (a) stand up the model on Trainium/H200/GB300, (b) wire it to a Bedrock Gateway cost router, (c) fine-tune on proprietary data. **AWS ProServe + Big-4 consulting will spin up this req family in Q1.** Pair with Managed Agents fluency and you have the full Q1 2027 FDE differentiator. → [`05` §1](./05-career-and-startup.md#1-open-weights-engineer) `#fde #open-weights #careers`

11. **MSFT buyout destination tracking: T-28 days to LinkedIn signal cluster.** Dec 1 deadline passed; ~3,000 engs projected to market Jan 1. **First "Started a new position" posts hit LinkedIn mid-January.** 2022-Twitter-diaspora benchmark: ~3-5% start companies in following 24 months (vs 10-15% for 2015-Palantir-diaspora, which had equity-weighted exits). MSFT voluntary-separation terms are closer to Twitter's — expect the lower bound. → [`05` §2](./05-career-and-startup.md#2-msft-buyout-tracker) `#msft #layoffs #founder-diaspora`

12. **Watchlist delta — Ergo opens a new line.** The "AWS as a first-party model company" thesis didn't exist 72 hours ago; today it is the dominant narrative out of re:Invent. Watch whether Google (Gemma 4 commercial GA) and Microsoft (Phi-6 or Maia-native model) counter in the Q1 2027 window. → [`05` §3](./05-career-and-startup.md#3-watchlist-delta) `#thesis #hyperscaler #open-weights`

---

## One thing to DO this Friday

→ **Pull Amazon Ergo weights from Hugging Face tonight. Run it on one real coding task — `aider`-style refactor of a 500-LOC Python file, or a 20-case SWE-bench-lite subset. Benchmark total cost, latency, quality side-by-side against Claude Haiku 5.5 and GPT-5.6 Sol.** **Why:** this is the one artifact that lets you say "I evaluated Ergo in the first week it shipped" on a resume or in a loop. Push to GitHub with (a) script, (b) results JSON, (c) 1-page README comparing cost/latency/quality. Takes 3-4 hours. **Every Big-4 and FDE recruiter will ask "what do you think of Ergo?" in Q1 — this is the pre-staged answer.**

## Watchlist deltas

- 🆕 **Amazon Ergo + Trainium3SR as the AWS first-party stack:** new thread. Watch Q1 2027 for (a) Ergo fine-tuning tutorials on AWS blog, (b) Bedrock Marketplace adding Ergo as the "cheap default" tier, (c) whether Ergo appears in enterprise case studies alongside Claude or replacing it.
- 🆕 **Hyperscaler coopetition pattern formalized:** new thread. If GCP and Azure execute the same 72-hour-pivot in Q1 2027 (sign w/ frontier lab + ship own model), frontier labs lose pricing power on the hyperscaler channel inside 12 months.
- ➡️ **ANT post-IPO (from 2026-12-02):** $81-88 band this week; Dec 15 unlock is T-11 days. Watch Form 4 filings 48-72 hrs after.
- ➡️ **Claude on-prem via AI Factories (from 2026-12-02):** no customer announcements yet; watch for the first named F500 pilot — most likely a defense prime, financial-services incumbent, or federal civilian agency.
- ➡️ **OpenAI $1.25T talks (from 2026-12-02):** still open. FT's Dec 1 reporting stands as the latest confirmed status.
- ⬇️ **"Fine-tuned a Llama" as a resume line:** further commoditized by Ergo. Open-weights fine-tuning is now the baseline, not the differentiator; what differentiates is (a) fine-tune on proprietary data behind Nitro v7, (b) cost-aware routing between open-weights and closed-frontier.

---

## How to read this edition

| Time budget | Path |
|---|---|
| 60 sec | This file. Done. |
| 5 min | This file + [`01` §1](./01-big-lab-moves.md#1-amazon-ergo) (Amazon Ergo launch) |
| 20 min | [`01` §1–6](./01-big-lab-moves.md) — full AWS re:Invent wrap + ANT week 2 |
| Today | [`03` §1](./03-practical-skills-and-tools.md#1-download-ergo) — download Ergo, run one benchmark |
| This weekend | Publish benchmark repo to GitHub with README. See [`03` §3](./03-practical-skills-and-tools.md#3-weekend-plan) checklist. |

Source-confidence legend: `[primary]` first-party · `[secondary]` reputable journalism · `[aggregator]` curated digest · `[analysis]` analyst writeup · `[rumor]` leaked / unconfirmed.
