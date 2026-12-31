# 02 — New Emerging (2026-12-25)

What just emerged that matters. Holiday-week edition — most of today is pickups from the pre-Christmas run, two with real portfolio implications.

---

## 1. OpenAI Skydive — voice-driven general-purpose Mac control shipping via ChatGPT (Dec 14) {#1-openai-skydive}

**What happened.** OpenAI launched **Skydive** on **Dec 14, 2026**, a voice- and text-driven computer-control feature inside the ChatGPT desktop app for macOS. Runs on **GPT-6.1 Terra** with a **continuous live video feed** of the user's screen + voice or text commands. Users can switch input modes mid-session, watch the agent work, and redirect it at will. [Al Jazeera — "OpenAI launches AI tool allowing users to control their computer by voice"](https://aljazeera.com/economy/2026/12/15/openai-launches-ai-interface-for-controlling-computer-by-voice) `[secondary]` · [HelpNetSecurity — "OpenAI's Skydive brings voice-driven computer control to ChatGPT"](https://www.helpnetsecurity.com/2026/12/15/openai-skydive-chatgpt-feature/) `[secondary]` · [TechSpot — "OpenAI Skydive: ChatGPT can operate your computer, but time 20× faster"](https://www.techspot.com/news/114962-openai-skydive-chatgpt-operate-computer-but-time-20x.html) `[secondary]` · [TechStartups — "OpenAI launches Skydive"](https://techstartups.com/2026/12/14/openai-launches-skydive-letting-users-control-their-computers-with-voice-commands-via-chatgpt/) `[secondary]` · [FastCompany — "OpenAI Skydive AI Model Release"](https://fastcompany.com/91658001/openai-skydive-ai-model-release) `[secondary]` · [The National — "AI Explained: Will OpenAI's Skydive change computing forever?"](https://www.thenationalnews.com/future/2026/12/18/ai-explained-will-openais-skydive-change-computing-forever/) `[analysis]` · [CryptoBriefing — Ari Weinstein and Frontier Interfaces team](https://cryptobriefing.com/openai-skydive-ari-weinstein-computer-interface/) `[aggregator]`

**The speed claim.** **17× faster on Default tier, 26× faster on Fastest tier** vs. GPT-6.1 Terra's earlier computer-use capability. Expect typical real-world speedups between those two depending on task.

**Rollout footprint.**
- **ChatGPT Pro** subscribers outside EEA / UK / Switzerland
- **Business Premium** subscribers globally
- **ChatGPT Plus + Business Standard** get temporary holiday access
- **Not available** on EEA / UK / CH for Pro users (regulatory delay typical for computer-use features)

**Positioning.** OpenAI frames Skydive **partly as an accessibility tool** — voice-first interaction for users for whom keyboard/mouse is hard or impossible. The product team is the **"Frontier Interfaces"** group, led by **Ari Weinstein** (Shortcuts lineage via Apple pre-OpenAI). That team's product philosophy is explicitly **"the interface IS the frontier"** — an interface-layer thesis analogous to Anthropic's agent-harness thesis.

**Why it matters — three lenses.**

- **Job.** **"Skydive-fluency" is now a hiring signal for OpenAI Deployment / FDE roles.** Build a 2-minute screencast of Skydive doing a real task you own (not a hello-world) and link it from your resume. Example tasks that would produce a differentiated demo: (a) "Reconcile my AWS Cost Explorer with my Stripe revenue dashboard in Numbers," (b) "Open my Claude Code commit history, extract the top 5 shippable artifacts, and format them as resume bullets in Pages." **Both demos take 20 minutes to produce, 5 seconds for a recruiter to evaluate.** First-mover advantage on the Jan 2027 FDE-cycle applicants.
- **Startup.** **The voice-driven-Mac category now has a frontier-lab anchor.** Two startup wedges open:
  1. **Voice-driven desktop automation for a vertical** (medical dictation, legal review, accounting reconciliation) — Skydive is horizontal; the vertical lanes still need different UX + workflow libraries.
  2. **Enterprise Skydive deployment tooling** — "my F500 wants Skydive but needs SSO + audit logging + PII redaction." Classic "paid ChatGPT for enterprise" wedge, now extended to computer-use workflows.
- **Insight.** **The next product fight is about continuous-screen-feed privacy.** Skydive looks at your screen continuously, by design. That is a dramatically different data-exhaust profile than "paste text into ChatGPT." **Expect Dec 2026 to be the start of the enterprise-agent-privacy regulatory thread** — anticipate state-level privacy proposals targeting continuous-screen-capture features in H1 2027.

→ Cross-link to **Claude Code on Bedrock** story at [`2026-12-02` §3](../2026-12-02/01-big-lab-moves.md#3-claude-code-bedrock-session). Anthropic's agent frontend story is Claude Code + agent-harness; OpenAI's is Skydive + voice. **Two competing frontend bets.**

---

## 2. Mercor $750M Series D at $20B (Nov 10, Reuters wire confirmed) — carry-forward from Dec 02 {#2-mercor-eval-layer}

**What happened.** **Mercor** closed a **$750M Series D at $20B valuation** on Nov 10, 2026 (Reuters wire, previously surfaced in [`2026-12-02` §1](../2026-12-02/00-tldr.md)). Investors include **NVIDIA, Salesforce, Zoom** on the strategic side. No single lead-investor disclosed. The AI-agent-evaluation layer is now a standalone $20B category — Mercor + Scale + Surge are the three private comparables to track.

**Why it's still relevant this week.** The Dec 18 Anthropic post disclosed **100+ new alignment / security / risk-safeguards hires**. A sizable fraction of those headcount lines will be **eval-engineering roles**. Mercor's $20B valuation is built on providing the human-expert eval labor those teams consume. **The Dec 18 announcement is a $20M+ ARR tailwind event for Mercor** — not a market mover for the stock but a market-mover for the lane's job market.

**Why it matters — three lenses.**

- **Job.** **Eval engineering is now hireable as a job title, not just a skill.** Mercor's internal headcount expansion + Anthropic's hiring surge + Scale's existing stance = ~500+ new US-side eval engineering reqs in Q1 2027. **This is the closest parallel to data-labeling-ops jobs in 2018-2020** — early, hard to credential, but a measurable entry lane.
- **Startup.** **"Evaluation harness as a service" has a $20B comparable now.** If your startup is an eval-first product (LangSmith, Braintrust, Patronus, HumanLoop class), the valuation anchor just got reset upward. **Pitch calibration matters** — Series A multiples for eval-harness companies likely compress against Mercor's bigger pure-eval multiple.
- **Insight.** **"Eval" is now a layer, not a feature.** For two years, every AI agent startup claimed their eval was "built-in." The Mercor $20B valuation is the market saying: **evaluation is a standalone platform, not a module in the agent stack.** This is exactly how observability became a standalone layer (Datadog) vs. a feature of the platform stack (Splunk inside a bigger IT stack).

→ Carry from [`2026-12-02` §1](../2026-12-02/00-tldr.md). Next watchpoint: **Mercor's Series E or M&A event in Q2 2027**.

---

## 3. "Capability firewall" as a new ML product category (emerging thesis) {#3-capability-firewall-thesis}

**Emerging thesis.** Anthropic's Dec 18 disclosure that **the next Opus will be routed to an older Claude for LLM pretraining work** ([`01` §2](./01-big-lab-moves.md#2-anthropic-pace-frontier-pt2)) is the first known **model-level capability-restriction policy by a frontier lab**. Capability-restriction primitives have existed in research for years (unlearning, refusal training, concept erasure, SAE steering) but were research papers, not shipped product constraints. **Dec 18 is the first time a frontier lab has shipped a capability-firewall as a product feature.**

**Why it's emerging-rather-than-emerged.** No market comparable yet. No open-source implementation. No benchmark. **This is the opportunity window.** First-mover advantage goes to the team that ships:
- A **capability-firewall reference architecture** (one new model + one old model + a gated router)
- A **capability-firewall benchmark** (test cases that evaluate whether the router actually blocks the firewalled capability)
- A **capability-firewall admin console** (enterprise product — route some capability tiers to older models by IAM role)

**Why it matters — three lenses.**

- **Job.** **"I built a capability-firewall reference implementation" is a conference-poster-grade portfolio artifact.** Over the Christmas break, pick one capability to firewall (e.g., "bioweapon synthesis queries route to Claude Haiku 5.5; everything else goes to Opus 5.6"), ship a minimal router (100 lines of Python), measure the capability-gap on a 10-case eval. Push to GitHub by Jan 2. **This artifact lands you a Jan Anthropic Alignment / Preparedness screen** — the lane is that small.
- **Startup.** **"Capability firewall as a service" is a Y Combinator W26 pitch today.** Market: F500 regulated buyers (pharma, finance, defense) who need to deploy frontier capability selectively — some workflows get Opus, some get Haiku, the routing decision is auditable. Think **Cloudflare Workers, but for capability tiers**. Anthropic has validated the primitive internally; the enterprise productization window is open.
- **Insight.** **Every frontier-lab safety primitive becomes a product category within 18 months.** 2023 constitutional AI → 2024 commercial RLHF-as-a-service. 2024 RSP evaluations → 2025 third-party eval providers. **2026 capability firewall → 2027 capability-firewall-as-a-service.** This is a pattern, not a prediction.

→ Thread origin: Dec 18 Amodei post + McCandlish companion disclosure. Expected follow-up: **first open-source capability-firewall project on GitHub within 30 days**.

---

## 4. Carry-forward: AWS AI Factories Claude on-prem (watch for first customer) {#4-aws-ai-factories-carry}

From [`2026-12-02` §1](../2026-12-02/01-big-lab-moves.md): Claude GA on AWS AI Factories with Nitro v7 isolation. **No new customer disclosures this week** (holiday quiet period). Hyperscaler pattern suggests first F500 customer announcement in **H1 2027 — typically Mar-May window**.

**What to watch:**
- **Bank-of-America-class pilot announcement** in financial services (highest probability vertical given Bedrock IAM maturity)
- **Defense contractor announcement** (second highest probability — AWS GovCloud already has the plumbing)
- **Healthcare large-chain** (third probability — HIPAA-driven need for on-prem)

**Why it matters — one lens.** **Startup.** If your pitch depends on "no one will run frontier models on-prem," your pitch has a 6-month shelf life. **Reposition before Jan 15, 2027.**

→ Carry from [`2026-12-02` §1](../2026-12-02/01-big-lab-moves.md).

---

## 5. Carry-forward: OpenAI's scaled-back $20B/$1.25T round + H1 2027 IPO slip {#5-openai-funding-carry}

From [`2026-12-02` §4](../2026-12-02/01-big-lab-moves.md#4-openai-funding-reset): OpenAI's mega-round continues at ~$20B / $1.25T. IPO pushed to H1 2027. No material delta this week.

**Watch:** first confirmed lead investor (Thrive or Softbank anchor) in Jan 2027. The number moves materially if either commits publicly.

→ Carry from [`2026-12-02` §4](../2026-12-02/01-big-lab-moves.md#4-openai-funding-reset).
