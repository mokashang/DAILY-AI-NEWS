# Career & Startup — 2026-11-28

Five career-and-startup levers that moved this fortnight. Every one translates to a concrete action for a CS grad targeting the 2026–2027 window.

---

## 1. Anthropic post-IPO hiring surge — the window is imminent {#1-anthropic-post-ipo-hiring}

**The signal.** Anthropic's S-1 (filed Oct 26) disclosed **$6.6M revenue per employee** (up from $1.4M a year earlier, per [`01` §1](./01-big-lab-moves.md#1-anthropic-ant-public)). That ratio is unprecedented for enterprise software — Google at its 2004 IPO was around $925K; Meta at 2012 was around $1.2M. **$6.6M is a signal that Anthropic has been intentionally slow on headcount through 2026 to clean up pre-IPO margins.**

**Historical base-rate.** Public enterprise-software companies typically grow headcount **40–60% in the 12 months after IPO.** If Anthropic follows that pattern, that's **~3,000+ new roles opening between now and November 2027.** Even at half that, it is the largest hiring window Anthropic will ever have.

**What to do this week:**
1. **Apply to Applied AI / FDE / Solutions / Research-Engineer roles before Dec 15.** The Dec–Feb window is when the funnel is widest; it narrows in March when MSFT-buyout and FAANG-layoff applicants begin to overload the queue.
2. **Lead with an MCP-server portfolio artifact** (see [`03` §2](./03-practical-skills-and-tools.md#2-mcp-ship-one-today)).
3. **Cross-reference: Anthropic Applied AI postings by location** (SF, London, Singapore, Tokyo, Dublin). Non-SF offices are historically less competitive and have the same TC bands.

**Interview talking points.**
- **Routing + evals:** "I benchmarked Fable 5.2 vs GPT-6.2 Astra on a 10-case LangSmith eval and route by task shape."
- **MCP fluency:** "I've shipped a stateless MCP server using the 2026-07-28 spec with FastMCP."
- **Business literacy:** "I think about the Nov 16 BIS SEA rule as a chip-geography problem, not a chip-list problem."
- **Lockup awareness:** Don't mention this one externally, but internally: time the equity grant window against a Q2 2027 lockup expiry.

**Sources:**
- [Anthropic Careers (Applied AI)](https://www.anthropic.com/careers) `[primary]`
- [Axios — Anthropic IPO prospectus revenue details](https://axios.com/2026/10/26/anthropic-ipo) `[secondary]`
- Previous editions: [2026-11-14 §1](../2026-11-14/01-big-lab-moves.md#1-anthropic-ipo-roadshow), [2026-10-14 FDE context](../2026-10-14/05-career-and-startup.md)

---

## 2. Microsoft 60K buyout — Dec 1 deadline = 72 hours

**What's known.** From the 2026-11-14 edition: Microsoft opened voluntary buyout to ~60K employees (approximately 27% of global workforce, including VP-level). **Deadline: Dec 1, 2026 (72 hours as of this edition).** Exit date Dec 31. **Industry baseline uptake: 3–5% → 1,800–3,000 ex-MSFT engineers hit the market Jan 1.**

**What it means for you:**

1. **If you're applying to AI roles in Dec/Jan/Feb, you are competing against this wave.** Expect every mid-stage AI startup (Series B – pre-IPO) to see **3–5× inbound applications in January**. Your résumé in the queue gets 8 seconds of eyeballs.
2. **Apply this weekend.** Any FDE / Applied AI req you can get in front of **before Jan 1** moves through a less-crowded queue.
3. **The MSFT buyout wave is specifically technical.** Expect ~1,000 senior engineers (L5–L7-equivalent) in the pool. **A new-grad résumé beats a senior ex-MSFT résumé on exactly one axis: *recency of agent-era artifacts.*** Hence the MCP-server imperative.

**Portfolio timing.** By Dec 15 you want: (a) one public MCP server, (b) one documented router + eval comparison, (c) 5 live applications in flight. **By Jan 15 you want:** written responses from 2+ phone-screens. **By Feb 15 you want:** on-site invitations from 2+ companies.

**Sources:**
- Previous edition: [2026-11-14 §1](../2026-11-14/05-career-and-startup.md#1-microsoft-buyout) — baseline numbers
- [Pragmatic Engineer — Forward deployed engineering heats up](https://blog.pragmaticengineer.com/the-pulse-forward-deployed-engineering-heats-up-again/) `[analysis]`

---

## 3. MCP is the screen {#3-mcp-is-the-screen}

**The repricing.** Six months ago, "I built an MCP server" was an above-average résumé line. **Today it is table stakes for FDE / Applied AI.** Recruiters at OpenAI's Deployment Company, Anthropic Applied AI, Palantir FDE, Glean, Distyl, Decagon, Sierra, Harvey, and Crescendo have shifted from "MCP is impressive" to "MCP shipping is the minimum bar to pass phone screen."

**Why:** the **stateless 2026-07-28 spec + FastMCP + Claude Code 2.1.319's background-task MCP calls** have collapsed the cost-of-building to a Saturday. Anyone serious ships one. The screen is **"did you ship? can you talk about tradeoffs? can you extend it live?"**

**The specific interview flow (based on recent recruiter conversations across the FDE pool):**

1. **Pre-screen (async):** Submit the MCP repo. Must include: README with 15-sec gif, 5-case eval suite, visible stateless-spec compliance, explicit auth approach.
2. **Phone screen (30 min):** "Walk me through your MCP server. Why these three tools? What did you consider adding? If the server had to scale 100× in request rate, what would you change?"
3. **Technical (60 min):** Live-extend your MCP server to add one tool, deploy to a cloud environment, show the client (Claude Desktop / Cursor / Antigravity) using it. The work happens on your repo, not theirs.
4. **Case (60–90 min):** "This customer is trying to [plausible scenario]. Draft the agent architecture: which models, which MCP servers, which eval suite, which rollback plan. Defend your choices."
5. **Values / fit (30 min):** Standard.

**Portfolio template.** The MCP server is the hinge. Everything else (résumé, LinkedIn, GitHub README) should point to it. **Pin it on your GitHub profile, link it in your résumé top-line, name it in your LinkedIn headline.**

**Top 10 companies to apply to this weekend (aligned to your `ME.md`):**

| Company | Target role | Why this fortnight |
|---|---|---|
| **Anthropic** | Applied AI Engineer / FDE | Post-IPO hiring surge imminent |
| **OpenAI** | Forward Deployed Engineer | Deployment Company expansion (The Pulse: hiring re-opened) |
| **Sierra** | Founding/Senior Engineer | $30B talks; broad engineering push expected |
| **LangChain** | Platform Engineer (LangSmith) | $3B / $300M C; LangSmith buildout |
| **Mercor** | Platform Engineer | $20B Series D close; product + evals buildout |
| **Mirendil** | Research Engineer | $1B Series A; ex-Anthropic founders mean high-signal interviews |
| **Harvey** | Applied AI / FDE | Vertical legal; Sierra-adjacent comp |
| **Decagon** | FDE / AE Engineer | Vertical CX; Sierra competitor |
| **Isomorphic Labs** | Platform / ML Eng | $5B Series C; clinical-stage ramp |
| **Glean** | Founding FDE | Enterprise search; top of comp table for new grads |

**Sources:**
- [Pragmatic Engineer — Forward deployed heats up](https://blog.pragmaticengineer.com/the-pulse-forward-deployed-engineering-heats-up-again/) `[analysis]`
- [eWeek — Why FDEs are in high demand](https://www.eweek.com/news/openai-anthropic-cohere-ai-hiring/) `[secondary]`
- [Paraform — FDE role breakdown](https://www.paraform.com/insights/openai-forward-deployed-engineer) `[aggregator]`

---

## 4. Sierra $30B at 75× ARR — the new comp print {#4-sierra-30b-comp}

**The signal.** Sierra's **in-talks round** at **~$30B valuation** on **~$400M ARR** (per [`02` §5](./02-new-emerging.md#5-sierra-30b-talks)) sets a **75× ARR multiple** as the vertical-agent benchmark. This is **~5× the median SaaS comp** of 15× ARR, and ~25% above 2024's most expensive AI deals.

**What this does for every founder/employee:**

- **Equity math at any vertical-AI startup just re-marked.** If you're a founding engineer at Decagon / Harvey / Crescendo / Rox / Nooks, your equity grant's expected value went up this week. **The appropriate reaction: accelerate vesting-cliff awareness, and consider early-exercising ISO grants if you have liquidity + tax runway.**
- **Rounds across the cohort will mark up.** Expect at least 2–3 of Decagon, Harvey, Crescendo to announce ~$10B+ rounds in Q1 2027.
- **For founders raising now.** You can credibly pitch "we're at $8M ARR — our $600M valuation at 75× is in-line with Sierra's category comp." VCs will push back but the comp print is now defensible.

**The founder question for you.** If your startup idea doesn't have a path to **75× on $400M ARR = $30B comp**, you are not building a vertical-agent category leader. That's okay — but know the ceiling.

**What makes Sierra defensible (and what to steal in your deck):**
1. **Enterprise logos:** $100K+ annual spenders.
2. **Service + agent:** Sierra isn't just software — it's a partnership product (Bret Taylor explicitly).
3. **Vertical depth in CX specifically**, but with a horizontal pattern that lets them cross-sell.

**Sources:**
- [The Information — Sierra talks at $30B](https://www.theinformation.com/articles/bret-taylors-sierra-talks-raise-30-billion-valuation) `[primary]`
- [FourWeekMBA — 75× on $400M ARR analysis](https://fourweekmba.com/ai-sierra-eyes-30b-valuation-75x-its-400m-revenue-run-rate/) `[analysis]`

---

## 5. The re-price of the fortnight {#5-reprice-of-the-fortnight}

**Price parity** (Fable 5.2 = GPT-6.2 Astra = $8/$40) + **chip geography** (BIS SEA rule) + **IPO rerating** (ANT public, $1.5T implied) + **CEO reinstatement** (Jensen) = **the single most-concentrated two weeks of structural AI change of 2026.**

**Skills re-pricing UP:**

- **Routing + eval design.** Covered in [`03` §4](./03-practical-skills-and-tools.md#4-router-is-the-skill). Résumé-defining.
- **Chip-geography awareness.** You must be able to talk about **where** compute runs — in the US, in Europe, in SEA, in GCC. The BIS rule makes this a board-level question.
- **Formal compliance across stacks.** EU AI Act + Kenya DPA + BIS + CCPA + HIPAA + SOC 2. The person who can say "our agent architecture is HITL-gated per the Kenya DPA model, evalable to EU AI Act Article 6, and runs on US-only compute per BIS designation" is 2× the comp of the one who says "we use OpenAI."
- **MCP-server engineering.** See [`03` §2](./03-practical-skills-and-tools.md#2-mcp-ship-one-today).
- **Agent-eval design.** LangSmith / Promptfoo / Braintrust fluency.
- **Confidential-compute literacy.** TEEs, attested compute, nitro-enclave-equivalent on Azure. OpenAI Private Intelligence + Anthropic self-hosted Managed Agents put this on the career map.
- **Interpretability-informed capability engineering.** Research-adjacent skill. The arXiv #1 paper "Don't Train It, Write It" is the thesis.

**Skills re-pricing DOWN:**

- **"We picked GPT-5"** as a technical answer. See [`01` §2](./01-big-lab-moves.md#2-gpt-62-astra-sol).
- **Raw prompting as a differentiator.** The prompt is the smallest part of a production agent.
- **"We fine-tuned a Llama"** as a résumé line (unless accompanied by eval results and deployment).
- **"Latest model" fluency** without routing awareness.
- **Thin-wrapper startup pitches** without enterprise logos.

**Insight lens.** 2024 asked "what can the model do?" 2025 asked "what can we chain the model into?" **2026 Q4 asks three questions:** (1) which eval is this measured on? (2) where does the compute run geographically? (3) who is accountable when it fails? A career that engages all three outperforms 95% of the field.

---

## Weekend checklist (re-pasted for action)

- [ ] **Saturday morning (4 hrs):** ship an MCP server. ([`03` §2](./03-practical-skills-and-tools.md#2-mcp-ship-one-today))
- [ ] **Saturday afternoon (2 hrs):** 10-case router + eval suite comparing Fable 5.2, GPT-6.2 Astra, Gemini 4 Neon, GPT-6.2 Sol. Publish results. ([`03` §4](./03-practical-skills-and-tools.md#4-router-is-the-skill))
- [ ] **Saturday evening (1 hr):** Update LinkedIn headline + résumé top-line to reference the shipped MCP + router.
- [ ] **Sunday morning (2 hrs):** README + demo gif + push to repo; tag your work.
- [ ] **Sunday afternoon (2 hrs):** **Send 5 applications.** Priority order: Sierra, Anthropic Applied AI, OpenAI FDE, LangChain Platform, Glean Founding FDE. ([`05` §3 table](#3-mcp-is-the-screen))
- [ ] **Sunday evening (1 hr):** 2 cold emails to mid-level engineers at the above (LinkedIn + personal domain if findable; note the MCP server + ask one specific technical question).

**By Monday morning: you have beaten the inbound queue for Q1 2027 roles.**

---

## Cross-edition continuity

- **FDE lane** — tracked since [2026-05-15](../2026-05-15/05-career-and-startup.md). Compensation + role definition has crystallized at $160K–$550K TC depending on seniority and location. See [2026-10-14 §1](../2026-10-14/01-big-lab-moves.md) and [2026-11-14 §2](../2026-11-14/05-career-and-startup.md#2-fde-boom).
- **MCP portfolio imperative** — tracked since [2026-05-19](../2026-05-19). Status: **table stakes**.
- **Anthropic agentic-stack commitment** — from `ME.md`. Still correct. ANT public makes the comp math defensible.
- **Weekend-artifact discipline** — personal rule from `ME.md`. This week: ship the MCP server.
