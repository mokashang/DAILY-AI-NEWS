# TL;DR — 2026-12-12 (Saturday)

Sixty-second skim. **This week closed the loop on the "agent as persistent product" stack: Mon tightened the safety perimeter, Wed shipped the agent-loop primitive, Thu flipped the consumer-agent surface from preview to GA.** **Claude Duet** goes GA Thursday (Dec 10) on **Opus 5.5**, **150+ countries, no waitlist, no extra charge**, Team orgs switch Dec 17, Enterprise still private-beta ([Anthropic blog](https://claude.com/blog/claude-duet-waitlist-lifted)). **Async tools GA in the Messages API** Wednesday (Dec 9), on **Opus 4.8+** — the `tool_result status: "running"` + built-in `wait` primitive that lets agents interleave minute-long and millisecond tool calls ([Anthropic blog](https://claude.com/blog/async-tools)). **Usage policy update Monday (Dec 8)** prohibits using Claude to develop novel attacks on widely-used cryptography — enforced at the model level on Opus 5.5 / Fable 5.2 / Mythos 5.2 across all surfaces. **ANT trades in the $115-$120 band Friday (T-3 to the Dec 15 first-tranche unlock; -8.2% Thursday on Amodei-pause + Nvidia 10-Q delay; still +~40% above the $83 IPO).** Capital this week: **Overland AI $360M Series B at $1.5B** (Benchmark/Paradigm/NEA, defense off-road autonomy), **Aikido Security $370M Series C** (PSG Equity, AI-powered AppSec), **Cognition + Baseten Series G** (autonomous-dev + premium inference infra), **Augment $100M Series B** (Generation Investment — first ESG-flavored check into AI dev-tools). Research: **Anthropic's own 400-social-scientist Claude Code RCT** shows +14% project-starts, no publication-count increase — "LLMs widen top-of-funnel; downstream bottlenecks dominate." Saturday ship: **publish the Duet-field-journal Day-1 repo + the 100-line async-tools orchestrator** by Sunday night.

---

1. **Claude Duet GA — proactive agent on Opus 5.5, 150+ countries, no extra charge.** [Anthropic blog](https://claude.com/blog/claude-duet-waitlist-lifted) + [changelog](https://claude.com/changelog/claude-duet-out-of-research-preview). Pro/Max/Ultra/Team; Team orgs flip **Dec 17**; Enterprise private beta; EEA/UK/CH "working next." Features: proactive monitoring + morning brief, finishes-work-and-hands-back, runs in Anthropic-managed VM, approval-gated for sends/payments/signs/deletes, text + voice. **Shares usage pool with Claude/Claude Code — Duet background activity will burn into a heavy Code day.** Dec 17 Duet-team webinar 11 AM PT. → [`01` §1](./01-big-lab-moves.md#1-claude-duet-ga) `#duet #proactive-agent #opus-5-5`

2. **Async tools GA in Messages API + public-beta in Managed Agents (Dec 9).** [Anthropic blog](https://claude.com/blog/async-tools). Requires Opus 4.8+. New primitive: `tool_result` can return `status: "running"`, and a built-in `wait` tool pauses the loop when nothing else is runnable. **Incompatible with batch processing, SDK tool_runner, on-demand compaction.** On Google Cloud + Microsoft Foundry: Messages API only, no Managed Agents path. **Anthropic's own doc flags the indirect-prompt-injection window widens** between `running` and final result — application-level signing/verification is the responsibility. → [`01` §2](./01-big-lab-moves.md#2-async-tools-ga) `#async-tools #messages-api #security`

3. **Usage policy update (Dec 8): no developing novel attacks on widely-used cryptography.** Covers AES / RSA / ECC / SHA-256 / TLS / Signal. Model-level filter (not TOS-only) on **Opus 5.5 + Fable 5.2 + Mythos 5.2** across all surfaces. **Three forcing functions**: Mythos 5.2 capability-flag, Nitro v7 on-prem defensible-deployment story, post-IPO disclosed-safety liability. → [`01` §3](./01-big-lab-moves.md#3-usage-policy-crypto) `#safety #policy #cryptography`

4. **ANT post-IPO T-3: $115-$120 band Fri pre-unlock.** Dec 15 (Tue) first-tranche unlock (~303M shares total, split 174M Class A + 129M Class N, **23 staggered release dates not a single cliff**; Jan 5 tranche adds ~303M; Jan 19 adds ~354M). **Dec 21 Nasdaq-100 inclusion confirmed under Fast Entry rules** (Nasdaq GlobeNewswire Dec 3); **JPMorgan pegs forced passive demand at ~$12.7B** — the index-flow supply-absorber lands inside the unlock-supply window. Founder cohort still locked until May 2027. **First EDGAR Form 4 insider-sales land Dec 15-22 — set up the alert this weekend for granular comp-band triangulation.** → [`01` §4](./01-big-lab-moves.md#4-ant-t-minus-3) `#anthropic #ipo #ant #unlock`

5. **Overland AI $360M Series B at $1.5B (Dec 8, Benchmark/Paradigm/NEA).** Autonomous off-road vehicle stack for defense + mining + logistics. **"Foundation model applied to physical systems"** is the pattern that just graduated to late-growth funding alongside Shield AI ($28.8B). The clearance-adjacent FDE lane is under-crowded for CS grads willing to start the Public Trust process. → [`02` §1](./02-new-emerging.md#1-overland-ai) `#defense-ai #funding #overland`

6. **Aikido Security $370M Series C (PSG Equity, Dec 3).** 5× capital in one year on AI-powered AppSec. **PSG as lead means validated >$30M ARR 75%+ GM** — this is late-growth structure in a C wrapper. AppSec is one of the few AI-vertical categories that survived the "vertical SaaS is dead" argument because of CISO budget + liability framing. → [`02` §2](./02-new-emerging.md#2-aikido-security) `#appsec #funding #aikido`

7. **Cognition + Baseten Series G (Dec 4) — the inference/inference-infra bifurcation signal.** Autonomous-dev-agents (Cognition, Factory, Lovable, Cursor) are now durable-revenue; boutique inference infra (Baseten, Fireworks, Together) must defend the 20% that Bedrock Gateway + Vertex don't well-serve. **Baseten pays $280-350K TC for L4-L5 systems eng — one of the highest-EV under-the-radar applications this quarter.** → [`02` §3](./02-new-emerging.md#3-cognition-baseten) `#inference #funding #baseten #cognition`

8. **Augment $100M Series B led by Generation Investment Management (Dec 1).** Enterprise AI copilots with long-context + code-aware wedge, competing with GitHub Copilot + Cursor. **Generation as lead = first ESG-flavored check into AI dev-tools** — thesis is "developer productivity is a durable efficiency play, not cyclical software." → [`02` §4](./02-new-emerging.md#4-augment) `#dev-tools #funding #augment`

9. **Proactive-agent race hits three — Duet GA closes a 60-day sprint alongside OpenAI Dots + Meta Muse.** All ship free with existing plans; **first to monetize separately signals their category-maturity read**. Vertical-specific proactive agents (sales / CS / recruiting / healthcare / legal / finance) are the seed-stage lane for Q1 2027 — [`05` §2](./05-career-and-startup.md#2-proactive-vertical-pitches) has six specific verticals. → [`02` §5](./02-new-emerging.md#5-proactive-agent-race) `#duet #dots #muse #proactive`

10. **Research: Anthropic's own 400-social-scientist Claude Code RCT.** +14% project-starts, **no publication-count increase**. First methodologically-serious RCT of a frontier-coding-agent at research-productivity scale. **The sentence to memorize for Anthropic interviews: "Claude Code widens top-of-funnel; downstream bottlenecks dominate."** Senior researchers benefited *more* than junior (surprising); benefit correlated with prior Python/R fluency. → [`04` §1](./04-research-progress.md#1-claude-code-social-science) `#research #productivity #claude-code`

11. **Agent-planning thread update — hierarchical + verifier-guided planning as the production-grade pattern.** Three-paper thread from early December (planning-fails + LAMB + PORA) now extended by REALM 2026 proceedings work on 3-level planning hierarchies + verifier-guided generation loops. **Expect Claude 5.6 to ship with better default long-horizon planning** than 5.5 — research cycle is filtering into production faster this cycle. → [`04` §3](./04-research-progress.md#3-agent-planning) `#planning #agents #research`

12. **Career tick: Dec 15 unlock window is the single most compensation-information-dense week of 2026-2027.** Pre-unlock recruiter anchor = IPO price ($83); post-unlock = treasury pricing. **Anchor counter-offers at treasury + 5-10%.** First non-NEO EDGAR Form 4 insider-sales = granular comp-band data; set the alert this weekend. → [`05` §1](./05-career-and-startup.md#1-ant-unlock-career) `#compensation #fde #careers`

---

## One thing to DO this Saturday

→ **Ship two artifacts by Sunday Dec 13, 11 PM PT:**
1. **A `duet-field-journal` repo** (publicly readable) with your Day-1 install notes — connectors chosen, approval rules set, first morning-brief screenshot. Even if you're in EEA / UK / CH and blocked, a clean "I couldn't install, so I set up Claude Code's agent-mode as the research-preview substitute" writeup still works as a portfolio piece.
2. **A `claude-async-orchestrator-demo` repo** (publicly readable, MIT-licensed) with a 100-line async-tools orchestrator: config-driven tool wrapping, sqlite state persistence, OpenTelemetry tracing, one passing `pytest`. See [`03` §2](./03-practical-skills-and-tools.md#2-async-tools-playbook) for the exact pattern.

Both artifacts are legible in cover letters as *"shipped on the newest Anthropic primitive within 48 hours of GA"* — the specific sentence that clears FDE / Solutions / Applied-AI recruiter filters in Q1.

## Watchlist deltas

- 🆕 **Claude Duet GA** — new thread. Watch Dec 17 Team-org flip + Dec 17 webinar + EEA/UK/CH expansion timing. First lab to monetize proactive-agent separately signals category-maturity read.
- 🆕 **Async tools as agent-loop primitive** — new thread. Watch (a) OpenAI / Gemini equivalents in Q1, (b) first open-source signed-async-tool-result library, (c) first production incident attributed to async-tool indirect-prompt-injection.
- 🆕 **Usage policy as model-level filter** — new thread. Watch which other labs ship explicit model-level (not TOS) policy restrictions in Q1.
- ➡️ **ANT post-IPO (from [2026-12-02](../2026-12-02/01-big-lab-moves.md#3-ant-post-ipo-weekone))** — T-3 to first-tranche unlock. **Next update Dec 16 (T+1)**.
- ➡️ **Proactive-agent race (new from Oct)** — Duet closes the 3-horse starting gate. Watch Google's expected Q1 2027 entry.
- ➡️ **Agent planning thread (from [2026-12-02 §4 research](../2026-12-02/04-research-progress.md))** — now extended to hierarchical + verifier-guided. Expect Claude 5.6 release with these defaults in Q1.
- ⬇️ **"Generic LLM wrapper AppSec" pitch** — further deprecated by Aikido's Series C at specialist-growth capital. Need validated-detection improvement vs. baseline, not demo-grade.
- ⬇️ **"Open-weight-only on-prem" argument** — continues from Dec 2. Nitro v7 + AI Factories + today's week-of-releases close the loop on closed-model-on-prem defensibility.

---

## How to read this edition

| Time budget | Path |
|---|---|
| 60 sec | This file. Done. |
| 5 min | This file + [`01` §1](./01-big-lab-moves.md#1-claude-duet-ga) (Duet GA) |
| 20 min | [`01` §§1-3](./01-big-lab-moves.md) + [`03` §1](./03-practical-skills-and-tools.md#1-duet-onboarding) + [`05` §1](./05-career-and-startup.md#1-ant-unlock-career) — Duet + async-tools + unlock-week comp moves |
| Today | [`03` §2](./03-practical-skills-and-tools.md#2-async-tools-playbook) — write the 100-line async-tools orchestrator |
| This weekend | Publish both artifacts from [`03` §3](./03-practical-skills-and-tools.md#3-weekend-ship) + set up the EDGAR Form 4 alert from [`05` §1](./05-career-and-startup.md#1-ant-unlock-career) |

Source-confidence legend: `[primary]` first-party · `[secondary]` reputable journalism · `[aggregator]` curated digest · `[analysis]` analyst writeup · `[rumor]` leaked / unconfirmed.
