# 02 — New & Emerging (2026-12-06)

The week's funding and cross-industry positioning map. **Post-quantum migration is now the broadest cross-industry alignment of the year.** December 1 was a $1.33B / 49-rounds day, with three distinct AI-primitive wedges breaking Series B thresholds the same morning.

---

## 1. Industry joint statement on post-quantum migration — Dec 2 {#1-industry-pqc}

**What happened.** On **December 2, 2026**, nine companies co-signed a joint statement endorsing the US government's guidance to migrate to NIST-approved post-quantum cryptography algorithms: **Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI, Oracle**. [Anthropic on X (Dec 2)](https://x.com/AnthropicAI/status/2128328091781226844) `[primary]` · follow-on context [`01` §1](./01-big-lab-moves.md#1-crypto-joint-statement).

**Why it matters.**

- **Breadth.** This is the broadest cross-industry AI/cloud/consumer-hardware alignment of 2026. Nine companies that compete directly on model quality, consumer trust, developer mind-share, and enterprise sales all publicly aligning on a security migration = a **genuine collective-action moment**, not a positioning game.
- **Precedent.** The structural parallel is the April 2019 "climate pledge" letters from Amazon/Google/Microsoft — a coordinated statement that preceded multi-year hiring + capex ramps across all signatories. Expect the same shape here for PQC migration staffing over 2027.
- **Enforcement teeth.** NIST FIPS 203 (Kyber), FIPS 204 (Dilithium), FIPS 205 (SPHINCS+) were finalized Aug 2024. US federal agencies had until 2026-end to inventory crypto; by 2030 federal systems must migrate. Dec 2's statement = the non-federal half of the US economy publicly committing to the same timeline.

**Why it matters — three lenses.**

- **Job.** **PQC migration becomes a hiring surface across all nine co-signers simultaneously.** Compare the shape to the 2019 climate-pledge → 2020 sustainability-engineering role surge. Expected 2027 effect: every co-signer hires 5–50 PQC migration engineers (so ~100–500 titled roles across the nine). CS grad entry path: (a) one PR to OpenSSL/BoringSSL/liboqs touching a PQC primitive, (b) one small project using pyca/cryptography or liboqs, (c) a 1-page "state of PQC migration at $COMPANY" memo on GitHub. Target AWS, Cloudflare, Apple first (they have the largest existing PQC teams).
- **Startup.** **"PQC audit + migration-as-a-service" is a repeatable sell across 9 named buyers**, each of whom just committed in writing to the migration. The sales pitch writes itself. Three concrete wedges (expanded from [`01` §1](./01-big-lab-moves.md#1-crypto-joint-statement)):
  1. **Crypto inventory scanner** (the Snyk/Datadog-Audit of PQC). Scan customer TLS surface, SSH/IPsec stack, signed-code pipeline, VPN/ZTNA; flag classical primitives; prioritize by risk. Comparable: SentinelOne or Rapid7. Seed check: $3–6M.
  2. **Hybrid-cert lifecycle manager** (the Let's Encrypt of PQC). Issue + rotate classical+PQC hybrid certificates; sell to enterprises that cannot flip overnight. Comparable: HashiCorp Vault's PKI module. Seed check: $5–10M.
  3. **PQC-forward VPN + ZTNA** (repositioned category). Tailscale/Twingate but PQC-native by default. Seed check: $8–15M (crowded category, higher bar).
- **Insight.** **The nine co-signers hold ~60% of US consumer + enterprise-cloud mindshare between them.** When they align on a migration, the migration happens. The signal for CS grads: **crypto + PQC is a hiring tailwind for the full 2027 calendar**, not a quarter-long surge.

`#postquantum #crypto #policy #industry`

---

## 2. December 1 funding snapshot — $1.33B across 49 rounds in one day {#2-funding-dec1}

**What happened.** **December 1, 2026** was one of the largest single-day AI funding events of Q4 — 49 disclosed rounds totaling ~$1.33B. December 2026 month-to-date tracks ~$3.14B across ~101 rounds. [Agenccy — "AI Funding News, December 1, 2026"](https://agenccy.ai/ai-funding/2026-12/01/) `[aggregator]` · [Agenccy — "AI Funding — December 2026"](https://agenccy.ai/ai-funding/2026-12/) `[aggregator]`

**Headliners.**

### TerraFirma — $290M Series B (construction robotics)
Lead: **Felicis**. Construction-specific AI robotics (bricklaying, drywalling, framing). **The largest Series B of the week.** Construction is the last major labor-intensive industry that hasn't seen a successful AI-native company reach scale; TerraFirma is positioning as the Boston Dynamics of commercial real estate. **Comparable:** Dusty Robotics (floor-plan plotting), Canvas (drywalling). Thesis: robotics + vertical SaaS stack sold to GC (general contractor) networks.

### Augment — $100M Series B (supply-chain AI copilot)
Lead: **Generation Investment Management**. AI copilot for supply-chain operations teams. **The "Harvey for logistics"** — vertical agent product targeting a labor pool of ~1.5M US supply-chain analysts. Thesis: transformer-based demand forecasting + LLM chat interface + ERP integrations (NetSuite, SAP, Oracle).

### Kernel — $60M Series B (browser infrastructure for AI agents)
Lead: **Lightspeed Venture Partners**. Browser-as-a-service infra specifically for AI agents (headless Chromium + anti-detection + session isolation + credential storage). **Competitor:** Browserbase ($40M Series A in 2025). The "AWS of browser automation" play. Thesis: as agents proliferate, agent-controlled browsing becomes a cost center for every AI product company; Kernel sells the shovels.

### Reonic — Series B (AI agents for energy installers)
Amount unclear: one listing shows **€40M**, another **$500M** — treat as `[rumor]` until the company's press release confirms. Vertical AI agents for solar installers and HVAC contractors. Operator pattern: German domestic market, now expanding to US + UK.

### Defendify — $8M Series B (cybersecurity, Dec 2)
Lead: **Advantage Capital**. SMB-tier managed cybersecurity. **Small round, but notable pairing:** Dec 2 cyber round + Dec 3 MadPot report = the cyber-AI thesis gets real-world validation the same week.

**Why it matters — three lenses.**

- **Job.** **TerraFirma + Augment + Kernel each need a founding ML engineer in Q1 2027.** Target the "founding engineer" posts specifically — comp is lower than FDE ($180–240K base, 0.5–2.0% equity) but the trajectory bend is far steeper. **Specifically for Kernel:** if your background is in browser automation, Playwright/Puppeteer, or WebDriver, this is a direct-fit role; cold-apply with a 2-paragraph note + a GitHub link to any browser-automation side project.
- **Startup.** **Three vertical wedges got validated in one day:** construction robotics (TerraFirma), supply-chain agents (Augment), agent-infra primitives (Kernel). **The pattern:** vertical agent products that sell into a labor pool of 500K+ US workers are the Q1 2027 sweet spot — large enough TAM to support a Series B story, specific enough to avoid the "agent framework" commoditization squeeze. **If you're brainstorming wedges**, map the US BLS occupation database → find the 50-largest occupations where the job description is >50% transferable to an LLM-driven agent → drop the ones already covered (sales, SDR, customer support, legal research, financial analyst). What remains is probably where Q2 2027 funding flows.
- **Insight.** **December 1's $1.33B/day set a Q4 2026 single-day AI funding record** that is unlikely to be matched until mid-January 2027 (post-holiday deployment wave). The 2-year cadence of AI funding has clear seasonality: **early-December single-day peak** → **pre-holiday pause Dec 14–Jan 6** → **January deployment wave** (JPM Healthcare Conference + CES overlap). Plan outreach accordingly: **Dec 10–13 = last clean fundraising week of 2026**; **Jan 7–20 = the broadest 2027 fundraising window**.

`#funding #seriesB #agents #robotics #verticalai`

---

## 3. Amazon Ergo opens the "frontier-lab-by-hyperscaler" lane

**What happened.** Amazon shipped its own open-weight frontier coding + agent model, **Ergo**, at AWS re:Invent (Dec 2/3). Generally available on Bedrock, **400+ tokens/second on Trainium3SR**, **Turbo preview 2,200 tokens/second**. Primary covered [`01` §2(d)](./01-big-lab-moves.md#2-reinvent-full-recap). [QZ](https://qz.com/aws-re-invent-2026-roundup-ergo-model-trainium3sr-chip-claude-on-premises-and-more) `[secondary]`.

**Why it matters — three lenses.**

- **Job.** **"Ergo fine-tuning engineer" is a titled role at AWS ProServe within 60 days** — same pattern as Bedrock-Titan launch created titled roles in 2023. The hire shape: ML engineer with (a) one open-weight fine-tune on HF Hub, (b) one evaluation on a public coding benchmark (HumanEval, LiveCodeBench, SWE-bench), (c) a bias toward production-RLHF / DPO over pure research.
- **Startup.** **The open-weight-by-hyperscaler pattern re-opens the "fine-tune-as-a-service" wedge** that OpenPipe + Predibase had been competing in. If Ergo is actually open-weight (needs confirmation), a startup that specializes in **Ergo fine-tunes for vertical tasks** (legal doc review, medical coding, financial compliance) can get to $1M ARR in 12 months. Target buyer: AWS-shop F500s that want the compliance of "our model" but don't want to run the training infra.
- **Insight.** **Every hyperscaler now has its own frontier-quality model**: Amazon (Ergo + Nova) · Microsoft (GPT-6 via OpenAI deal + Phi) · Google (Gemini) · Oracle (Cohere partnership). **The model is no longer the moat for hyperscalers; the primitive bundle is.** Ergo exists primarily to lock Bedrock customers in, not to compete with Claude on a benchmark. **For a CS grad reading model-release news:** the question is no longer "is this model the frontier?" — it's "what primitive bundle does this model unlock?"

`#aws #ergo #open-weight #hyperscaler`

---

## 4. The AI agent attack surface is now a priced category

**What happened.** Paired signals:
- **Dec 3:** AWS MadPot report (covered [`01` §3](./01-big-lab-moves.md#3-madpot-12min)).
- **Dec 1:** Kernel $60M Series B (agent browser infra).
- **Dec 2:** Defendify $8M Series B (cybersecurity).
- **Ongoing:** Palo Alto Networks + Anthropic + AWS Bedrock partnership announced [`2026-11-14`](../2026-11-14/01-big-lab-moves.md).

**The category now looks like this:**
- **Infrastructure tier:** Kernel (browser), Browserbase (browser), Beaker / Modal (code exec sandboxes).
- **Detection tier:** _market gap_ — nobody yet, though MadPot-inspired startups will emerge in Q1 2027.
- **Guardrail tier:** AWS Greenlight (automated reasoning), Lakera (prompt injection), Protect AI.
- **Eval tier:** Mercor ($20B, [`2026-12-02`](../2026-12-02/02-new-emerging.md)), Scale, Surge.

**Why it matters — three lenses.**

- **Job.** **The detection-tier gap is the most hireable + most defensible specialization you can pick in Q4 2026.** No incumbent yet; large enterprise demand (every F500 CISO now has budget pressure post-MadPot); low talent supply (crosses AI + cyber). Entry path: build the MCP honeypot ([`03` §2](./03-practical-skills-and-tools.md#2-weekend-build)) + apply to agent-sec startups that will emerge in Q1.
- **Startup.** **The detection-tier gap is the most exciting seed check of Dec 2026 – Mar 2027.** Comparable: Dragos (industrial OT honeypots, $280M ARR in 2024), Snyk (developer security, $5B valuation). **Model:** sell to F500 CISOs who just read the Dec 3 MadPot report. Pre-seed check size: $2–5M.
- **Insight.** **The agent attack surface stack is now 4 tiers deep.** Three years ago it was undefined. Two years ago it was speculative. One year ago it was pre-category. Today it has priced rounds + hyperscaler primitives in every tier except detection. **The detection-tier incumbent that wins will be the Dragos/CrowdStrike equivalent for the agent era** — $1–5B valuation in 24 months.

`#security #funding #agents #attacksurface`
