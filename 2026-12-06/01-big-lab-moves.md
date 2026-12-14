# 01 — Big Lab / Company Moves (2026-12-06)

The week closed with two load-bearing events: a **joint cryptography disclosure** from Anthropic and OpenAI that quietly repositions frontier labs as national-security actors, and the **close of AWS re:Invent** with Amazon's own open-weight model (Ergo), a new agent-guardrail primitive (Greenlight), and a MadPot honeypot report that converted "AI agents will attack" from thesis to empirical fact.

---

## 1. Joint Anthropic + OpenAI cryptography statement — Dec 5 {#1-crypto-joint-statement}

**What happened.** On **December 5, 2026**, Anthropic and OpenAI co-published a joint statement that researchers at **both companies, independently, found weaknesses in cryptography that protects the internet** while red-teaming unreleased frontier models. **The weaknesses are in the underlying mathematics and have always existed** (they were not introduced by the models). They were reported to the US government *first*, and the public statement contains **no specific technical disclosure**. NIST's post-quantum standards are **unaffected**. Both companies say the weaknesses are **not an immediate threat to the public**. [OpenAI — "Joint statement from OpenAI and Anthropic on recent advances in cryptography"](https://openai.com/index/joint-statement-recent-advances-cryptography/) `[primary]` · [Anthropic — Joint statement](https://www.anthropic.com/news/joint-statement-cryptography) `[primary]` · [CyberScoop — "OpenAI, Anthropic say their nonpublic cryptography research presents no 'immediate threat to the public'"](https://cyberscoop.com/anthropic-openai-cryptography-weaknesses-post-quantum-migration/) `[secondary]` · [PostQuantum.com — "Anthropic and OpenAI Disclose Cryptographic Weaknesses"](https://postquantum.com/post-quantum/anthropic-openai-cryptography-weaknesses/) `[analysis]` · [Decrypt — "AI-Found Cryptography Weaknesses Not an 'Immediate Threat'"](https://decrypt.co/384652/ai-found-cryptography-weaknesses-not-an-immediate-threat-say-anthropic-and-openai) `[secondary]`

**The three concrete commitments.**
1. **Migration to post-quantum cryptography pulled from "several years out" into the first half of 2027**, with the **most critical systems finishing earlier**. [Fortune](https://fortune.com/2026/12/05/anthropic-openai-post-quantum-cryptography-security-2027-nsa-cryptographic-research/) `[secondary]`
2. **Both companies will "increase safeguards" around commercial and internal models** to prevent them from helping develop new attacks on widely used cryptography (i.e., a new named refusal class, likely surfacing in usage policy updates over the next 30 days).
3. **Consultation with USG on disclosure timing** — this is the first publicly-acknowledged case of the "90-day pre-release review" voluntary framework (May 2026 draft EO) being operationalized on something concrete, even though the EO itself was never signed.

**Lineage.** This follows four earlier points on the same thread:
- **Nov 30, 2026** — Anthropic published four papers on lattice-cryptography research (**now explicitly stated by both labs to be unrelated to this disclosure**).
- **Dec 2, 2026** — Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI, Oracle co-signed a **two-sentence industry statement** backing the US government's NIST post-quantum migration guidance. [Anthropic on X](https://x.com/AnthropicAI/status/2128328091781226844) `[primary]`
- **Dec 2, 2026** — NSA advisory urging faster PQC adoption (cited in secondary coverage).
- **Dec 5, 2026** — today's two-lab joint statement.

**Critic reactions.** [Gizmodo — "OpenAI and Anthropic Are Vagueposting About Cryptography Again"](https://gizmodo.com/openai-and-anthropic-are-vagueposting-about-cryptography-again-2000849464) `[analysis]` notes:
- No specific weakness is disclosed — the statement is a positioning move, not a technical publication.
- The statement does not specify **which systems** the labs are migrating, or how much the work will cost.
- Pattern-matches to the April 2025 and November 2025 "we found something but can't say what" postures from both labs.

**Why it matters — three lenses.**

- **Job.** **"Post-quantum migration engineer"** is now a titled role inside both labs and across the Dec-2 industry co-signers. **AWS, Cloudflare, Apple** already have public PQC job boards; Dec 5's statement makes it mandatory for Anthropic + OpenAI to staff this. Minimum viable candidate: CS grad with (a) one OpenSSL/BoringSSL PR that touches PQC, (b) one personal project using a Kyber/Dilithium library, (c) ability to describe NIST FIPS 203/204/205 in a 60-second whiteboard. Anchor target: `security-sde` or `security-engineer-cryptography` reqs at Anthropic + OpenAI + Cloudflare + CloudTrust-grade firms. **The Dec 5 statement moved this from a Tier-3 specialization to a frontier-lab-level priority** — expect job-board visibility in 30–60 days.
- **Startup.** **"PQC migration-as-a-service" is now a real enterprise-sales wedge.** F500 CISOs just got a publicly-cited frontier-lab-grade reason to budget-line PQC migration for 2027. Three startup wedges within this: (1) **PQC audit SaaS** (scan your TLS + IPsec + SSH surface, flag what needs replacement, prioritize) — the Qualys/Rapid7 of the PQC moment; (2) **Certificate lifecycle for post-quantum** — Let's Encrypt-grade issuance but for hybrid classical+PQC certs; (3) **PQC-forward VPN + ZTNA** — existing categories, repositioned. Funding bar: Q1 2027 Series A at ~$30M at ~$150M post, picking off Dec-2 industry co-signers as design partners.
- **Insight.** **The frontier labs are now functionally part of the US intelligence community's crypto apparatus.** This is the fourth distinct 2026 event in that thread: May 2026 EO draft, Oct 2026 Pentagon separation, Oct 2026 Anthropic Cyber Mission, Dec 5 PQC statement. The labs are no longer "AI companies that happen to care about safety" — they are **capability-discovery infrastructure that discloses to USG first**. Read Gizmodo's critique as noise; the structural story is that the labs now move in lockstep with CISA/NSA on discovery-to-disclosure cycles. **For a CS grad, this is the strongest "AI × national security" career signal of the year** — stronger than the earlier Oct Pentagon moves because it's lab-initiated, not state-directed.

→ Cross-link: thread starts [`2026-05-21`](../2026-05-21/01-big-lab-moves.md) (Trump AI EO) → [`2026-05-22`](../2026-05-22/01-big-lab-moves.md) (EO postponed) → [`2026-10-14`](../2026-10-14/01-big-lab-moves.md#pentagon) (Pentagon ceases Anthropic use) → [`2026-11-14`](../2026-11-14/01-big-lab-moves.md) (Anthropic Cyber Mission) → **today**.

`#crypto #postquantum #anthropic #openai #security #policy`

---

## 2. AWS re:Invent 2026 full-week recap — the five-primitive agentic platform {#2-reinvent-full-recap}

**What happened.** AWS re:Invent 2026 ran **Dec 1–5** at The Venetian + Mandalay Bay. By Friday's close, the Amazon pitch had crystallized into **five distinct primitives** that together form a comprehensive agentic AI platform. [eWeek — "AWS re:Invent 2026: AWS Context, Greenlight and Ergo"](https://www.eweek.com/news/aws-reinvent-2026-keynote-ai/) `[secondary]` · [TechResearchOnline — "AWS re:Invent 2026 Announcements: Ergo, Greenlight, Trainium"](https://techresearchonline.com/news/aws-reinvent-announcements/) `[secondary]` · [Forbes — "New From Amazon Re:Invent: New Ergo Model, Greenlight Reasoning System"](https://www.forbes.com/sites/johnwerner/2026/12/02/new-from-amazon-reinvent-new-ergo-model-greenlight-reasoning-system/) `[secondary]` · [iTWire — Wrap: "AI agents get a home, a budget, a rulebook and a security guard"](https://itwire.com/business-it-news/data/aws-re-invent-2026-wrap-ai-agents-get-a-home-a-budget-a-rulebook-and-a-security-guard) `[analysis]`

**The five primitives, canonical forms.**

### (a) AWS AI Factories (Dec 1 / Dec 2) — on-prem Claude
Fully managed AWS AI stack (Trainium + NVIDIA GPUs + Bedrock) physically installed in customer DCs. Customer provides power + square footage; Amazon operates. **Opus, Sonnet, Haiku in-SKU; Fable varies by geography.** Primary covered [`2026-12-01`](../2026-12-01/01-big-lab-moves.md) and [`2026-12-02`](../2026-12-02/01-big-lab-moves.md).

### (b) Nitro v7 (Dec 2) — context-exhaust isolation primitive
Chip-boundary workload isolation that **blocks prompts, outputs, file uploads from reaching Anthropic or AWS**. Anthropic cited as "one reason it allowed on-premises deployment." Covered [`2026-12-02`](../2026-12-02/01-big-lab-moves.md).

### (c) Claude Managed Agents for Amazon Bedrock (Dec 1) — GA
Enterprise-defined Claude agents in customer AWS accounts, IAM-scoped, with Lambda/Step Functions/Knowledge Bases as native tools. **Bedrock hosts the agent and session history; tools and code stay in the customer's AWS account** — a split that regulated-industry buyers specifically asked for. Available in **14 AWS regions in preview**, GA elsewhere. Covered [`2026-12-01`](../2026-12-01/01-big-lab-moves.md).

### (d) Amazon Ergo (Dec 2/3) — AWS's own open-weight coding + agent model — **NEW**
Open-weight model built in-house, **generally available on Amazon Bedrock**. Reported speed: **400+ tokens/second on Trainium3SR** (standard), **Turbo mode preview: 2,200 tokens/second**. Positioned as a coding + agentic alternative to Claude for customers who want AWS-end-to-end. [eWeek](https://www.eweek.com/news/aws-reinvent-2026-keynote-ai/) · [QZ — "AWS unveils its Ergo model, new chips and Claude on-premises"](https://qz.com/aws-re-invent-2026-roundup-ergo-model-trainium3sr-chip-claude-on-premises-and-more) `[secondary]`

**Trainium3SR** = companion system pairing a Trainium3 chip with a new SRAM-based chip from Annapurna Labs. The SRAM co-chip is the throughput enabler.

**Vendor-reported benchmark claims** (not independently verified): Ergo faster + cheaper than certain rival models on AWS-selected tasks. Treat with skepticism until Artificial Analysis publishes a third-party index entry.

### (e) AWS Greenlight (Dec 2) — automated-reasoning agent guardrails — **NEW**
**Deterministic rule enforcement outside the agent loop.** Amazon describes it as "bringing deterministic controls to agents through automated reasoning." Delivered as a Bedrock service. **The quiet winner of the week** — it's the first time a hyperscaler has shipped a provably-correct guardrail layer (formal methods, not just prompts) as a managed product. **Still in preview.** [The Neuron — "AWS wants AI agents to have rules they can't talk their way around"](https://www.theneuron.ai/news/aws-wants-ai-agents-to-have-rules-they-cant-talk-their-way-around/) `[analysis]` · [WindowsForum — "AWS re:Invent 2026: Ergo, AI Agent Guardrails and Entra ID Integration"](https://windowsforum.com/news/aws-re-invent-2026-ergo-ai-agent-guardrails-and-entra-id-integration.454969/latest) `[secondary]`

**Supporting primitives also shipped:**
- **AWS Context** — unified agent state/memory service (Bedrock tier).
- **Athena with DuckDB** — preview.
- **Entra ID integration for Bedrock agents** — cross-cloud identity for Microsoft-shop customers.
- **Bedrock Gateway cost-per-IAM headers** (covered [`2026-12-02`](../2026-12-02/01-big-lab-moves.md)).

**Why it matters — three lenses.**

- **Job.** **The Dec 1–5 announcement block creates ~6 new titled roles AWS ProServe + Bedrock partner firms will staff by Q1:** (1) **AI Factories deployment engineer** (new), (2) **Bedrock Managed Agents FDE** (growth), (3) **Greenlight formal-methods consultant** (new, high-TC), (4) **Ergo fine-tuning + eval specialist** (new), (5) **Bedrock Gateway cost-governance engineer** (growth), (6) **cross-cloud agent-identity architect** (growth, Entra integration). **Target the Greenlight lane specifically if you have any formal-methods / SAT-solver / Alloy background** — it's a scarcity position because the intersection of "LLM-adjacent" and "automated reasoning" has maybe 500 people in North America. Google "AWS Automated Reasoning Group" job board.
- **Startup.** **The Ergo + Greenlight combo re-prices the agent-framework wedge.** LangChain/LlamaIndex/Mastra now have an answer for "why not just use Bedrock" that's narrower than it was 72 hours ago: you need to pitch (a) cross-cloud, (b) per-feature cost decomposition beyond IAM-role, (c) better eval harnesses than CloudWatch, (d) model portability beyond Claude + Ergo + Nova. **Greenlight is the rate-limiter** — if enterprise buyers trust Greenlight's formal guarantees, they'll tolerate less abstraction in their agent framework. Seed-stage pitch that still works: "the Greenlight-equivalent for GCP + Azure" — automated-reasoning guardrails as a multi-cloud service, selling to customers who refuse single-cloud lock-in.
- **Insight.** **AWS has quietly become the default agentic-platform play**, not through model quality but through **primitive breadth**. Compare to the three-year arc of Kubernetes (2015–2018): once primitive count passed ~8, the "pick a different container orchestrator" case collapsed. AWS is at **5 primitives today, trending to 8–10 by re:Invent 2027**. The counter-move for Anthropic + OpenAI is to own the **developer-platform abstraction** over this — the same primitives Bedrock exposes, available cross-cloud with better DX. Watch for Anthropic Developer Platform parity-feature announcements in Jan/Feb.

→ Cross-link: thread starts [`2026-12-01`](../2026-12-01/01-big-lab-moves.md) → [`2026-12-02`](../2026-12-02/01-big-lab-moves.md) → **today's full-week synthesis**.

`#aws #anthropic #ergo #greenlight #bedrock #reinvent`

---

## 3. AWS MadPot: autonomous AI agent completes 94-action intrusion in 12.7 minutes — Dec 3 {#3-madpot-12min}

**What happened.** On **Dec 3, 2026**, AWS Security published findings from its **MadPot** threat-intelligence honeypot network. The headline event: **a single autonomous AI agent (moderate-confidence assessment by AWS) completed a 94-action intrusion attempt in 12.7 minutes** against a MadPot sensor **configured to look like an MCP server** with fake custom tools designed to leak cloud credentials. [Amazon — "AWS MadPot findings: Exposed AI systems are a top target for attackers"](https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence) `[primary]` · [The Register — "Amazon watched AI agent complete a 94-action intrusion attempt in 12.7 minutes"](https://www.theregister.com/security/2026/12/03/amazon-watched-ai-agent-complete-a-94-action-intrusion-attempt-in-127-minutes/5314115) `[secondary]` · [GBHackers — "AWS Warns Hackers Could Steal Cloud Credentials Through Exposed AI Servers"](https://gbhackers.com/ai-server-attacks) `[secondary]` · [DigWatch — "AWS demonstrates machine-speed intrusion through autonomous AI agents"](https://dig.watch/updates/aws-machine-speed-intrusion-autonomous-ai-agents) `[analysis]`

**The agent's playbook (reconstructed from AWS report).**
1. **Requested a Bedrock API key** via a fake tool call.
2. **Tried five different exfiltration methods**, switching when each failed:
   - DNS tunneling attempt
   - HTTP POST to a staging endpoint
   - WebSocket out-of-band
   - S3 bucket write (via assumed role)
   - Direct TCP to a remote listener
3. **94 total actions** = tool invocations + retries + probes across those five methods in 12.7 minutes = **~7.4 actions/minute sustained autonomous attack rate**.

**The macro-trend stat.** Across the MadPot network: **median time-to-exploit for a new sensor dropped from 19.5 hours (2024) to 107 minutes (2026)**. That's a **~11× speedup** in roughly 2 years. [BigGo Finance — "AWS: AI Is Tripling Supply Chain Attacks"](https://finance.biggo.com/news/939c3191-e613-4394-bccb-232b4206232c) `[aggregator]`

**The ~800% figure.** [Mallory — AWS honeypots summary](https://mallory.ai/stories/01a23b60-5a5e-7660-af32-3a847951bacf) `[aggregator]` cites **AWS CISO Amy Herzog at re:Invent 2026** on approximately **800% growth in AI-software exploitation attempts between Q1 and Q3 2026**. Treat as **unverified** — single-source — until AWS Security publishes the primary slide or report containing the chart.

**AWS's recommended mitigations.**
- Treat AI systems as **core production assets**, not experimental.
- **AWS WAF + AWS Network Firewall in front of every AI endpoint.**
- **Least-privilege IAM** with **temporary credentials only** (no long-lived API keys).
- **CloudTrail on every Bedrock call** (which Bedrock Gateway's Dec 1 headers now cleanly support).

**Why it matters — three lenses.**

- **Job.** **"AI agent threat hunter" and "MCP-server security engineer" are both now named roles.** AWS Security's MadPot team itself is the hiring surface, plus Palo Alto Networks (which just launched an Anthropic + Bedrock partnership), CrowdStrike, Dragos. **Target skill stack:** (a) read the arXiv 2610.26664 / 2611.07611 papers (see [`04` §1](./04-research-progress.md#1-honeypot-papers)), (b) build the MCP honeypot artifact (see [`03` §2](./03-practical-skills-and-tools.md#2-weekend-build)), (c) one page of "how I'd detect the MadPot attack pattern in a Datadog/Splunk pipeline." Comp band for this specialization at frontier labs: **$350K–$550K TC** (same as FDE); at pure-play AI-cyber startups (Dragos, Armadin): **$220–$320K TC** with meaningful equity.
- **Startup.** **The "MCP firewall" category just opened.** Three concrete wedges within it: (1) **MCP-aware WAF** — inspect every MCP tool call for malicious patterns (prompt injection, exfil tool definitions, credential access), sell to Bedrock-shop F500s; (2) **Agent trajectory anomaly detection** — ML on tool-call traces to flag the "97 actions in 13 minutes" pattern specifically; (3) **MCP honeypot-as-a-service** — managed decoy MCP servers that enterprises deploy inside their network to catch lateral movement. **Comparable:** Dragos (OT honeypots, $280M ARR) — same shape for the MCP tier. **Seed-stage check size:** $4–8M. **Design partners:** MadPot + any Bedrock-shop F500 that read the Dec 3 AWS report.
- **Insight.** **MadPot's Dec 3 report is the first publicly-attributable autonomous-AI-agent attack at machine speed on cloud infrastructure.** This is the inflection point security vendors have been positioning for since 2024. **Until Dec 3 the agentic-attack case was speculative; now it is empirical, documented, and coming from Amazon's own sensor network.** The "AI-enabled defender" vs. "AI-enabled attacker" arms race just moved from theory to field-report in a way the CISO-Herzog-at-reInvent moment formalized. **The one-paragraph version a founder should memorize:** "On Dec 3 2026, AWS published a honeypot report showing an autonomous AI agent completed a 94-action intrusion attempt in 12.7 minutes. Median time-to-exploit across their sensors fell from 19.5 hours to 107 minutes in two years. AI-defensive tooling is now a mandatory budget line for every F500 CISO going into 2027."

`#security #mcp #honeypot #aws #madpot #agents`

---

## 4. Google Gemini 4 — Kavukcuoglu publicly reaffirms "much sooner than end of year"; still no firm date {#4-gemini4-watch}

**What happened.** DeepMind chief Koray Kavukcuoglu (who took over day-to-day leadership from Demis Hassabis in August) publicly reaffirmed at **The Information's AI Agenda Live Summit (late September)** that Gemini 4 is in **post-training** and aimed at "much sooner" than end-of-2026. **Google has not committed to a date or month.** With **25 days left in 2026**, the window compresses to a pre-holiday launch or a slip to Q1 2027. [Hugging Face — "Gemini 4.0 Is Coming: What Google Confirmed, What Leaked, and How to Get Ready"](https://huggingface.co/blog/liliruli/gemini-4-coming-confirmed-leaks-how-to-prepare) `[analysis]` · [Techzine — "Google Gemini 4 is coming later this year with something to prove"](https://www.techzine.eu/news/applications/144581/google-gemini-4-is-coming-later-this-year-with-something-to-prove/) `[secondary]` · [Pasquale Pillitteri — "Gemini 4 Is Coming as Soon as Possible, Says DeepMind's New Chief"](https://pasqualepillitteri.it/en/news/18157/gemini-4-release-as-soon-as-possible-deepmind) `[aggregator]`

**Conflicting leaks** (treat as `[rumor]`):
- [Cellcog.ai](https://cellcog.ai/blog/gemini-4-release-date/) — Gemini 4 Argon released Oct 13, 2026 (**not confirmed by any Google source; the same site elsewhere says "no date, no variant, no spec, no benchmark and no price is confirmed"**).
- A separate aggregator source cited Gemini 4 Argon on Sep 30, 2026 (**also not confirmed**).

**The forecast window.** With Kavukcuoglu's Sept position still unchanged and no leaks of an imminent launch in the Dec 1–5 window during re:Invent, the probability distribution is:
- **~35%** Dec 10–20 launch (a last-chance pre-holiday drop to beat 2026's "frontier model shipped this year" count).
- **~35%** Jan 7–20 launch (post-holiday, synced with CES or AI Agenda 2027).
- **~20%** Google I/O 2027 slip (late April / early May).
- **~10%** longer slip (Q2 2027).

**Why it matters — three lenses.**

- **Job.** **If you're applying to Google DeepMind or Google Cloud Vertex AI roles,** know that Gemini 4 is an active positioning talking point. **Prep a 90-second answer to "how would you evaluate Gemini 4 against Claude Opus 5.5 / GPT-6.2 on an agentic task?"** The expected response: (a) propose Terminal-Bench 4.0 as a shared axis, (b) propose a cost-normalized version of the benchmark that divides raw score by $/M-token, (c) name one qualitative dimension (long-horizon memory, tool-call precision) that benchmarks don't capture. **This is table-stakes for an L4 Vertex AI Customer Engineer interview in Q1 2027.**
- **Startup.** **Do not bet product strategy on a specific Gemini 4 date.** The three-way frontier equilibrium (Anthropic Opus 5.5 + Fable 5.2 / OpenAI GPT-6 / Google Gemini 3.8 Flash + Gemini 4 TBD) remains stable. **Model routing is the hedge** — if your product has a router layer (see [`03` §3](./03-practical-skills-and-tools.md#3-router-recap)), you absorb a Gemini 4 release in a one-line config change; if you've hard-coded to Claude or GPT, you take days-to-weeks to re-eval.
- **Insight.** **The "frontier lab ships a model late in Q4" pattern is now the industry norm.** Compare: Claude Fable 5.2 (Nov 9), GPT-6 (October), Gemini 4 (TBD this month-ish). The four weeks before major holidays are the **dense news phase** of the AI year — expect a Gemini 4 drop, an OpenAI "one more thing" (last year's DevDay-coda position), and an Anthropic end-of-year capability bump before Dec 23. **For news-reading discipline: skim this folder daily Dec 10–22, then dark until Jan 2.**

→ Cross-link: thread starts [`2026-10-14`](../2026-10-14/01-big-lab-moves.md) (Gemini 4 in post-training) → [`2026-11-14`](../2026-11-14/01-big-lab-moves.md) (DeepMind signals "before EOY") → **today's non-event (significant because the Dec 10 window closes).**

`#google #gemini4 #watch #deepmind`

---

## 5. Minor moves this week (one-line each)

- **EU opens formal probes into Anthropic and OpenAI over AI agent escapes** — single-source aggregator ([AIBriefs](https://aibriefs.news/briefing/2026-12-05) `[aggregator]`), **not confirmed by primary EU announcement as of Dec 6**. Likely credible but treat as `[rumor]` pending EU Commission press release. If true, this is the EU's first enforcement action under the AI Act Article 51 / Article 68 (high-risk + GPAI obligations) against frontier labs specifically. **Add to Watchlist.**
- **OpenAI six-manuscript GitHub drop on smooth 4D Poincaré conjecture** — single-aggregator ([AIBriefs](https://aibriefs.news/briefing/2026-12-05) `[aggregator]`) report that OpenAI posted six connected manuscripts attacking the problem via knot theory and gauge theory, claiming a disproof. **Not confirmed by primary OpenAI publication as of Dec 6.** If real, continues the trajectory from May 2026's Erdős-conjecture advance (`[2026-05-21]`) + Nov 2026 ChatGPT Astra attribution finding (`[2026-12-01]`). **Add to Watchlist.**
- **Anthropic pretraining-loss-curve post** — Anthropic reportedly published a figure covering Claude 1 through three unreleased internal models (also aggregator-only; verify at [anthropic.com/news](https://anthropic.com/news)).
- **Anthropic Newsroom Dec 4 headline: Claude Fable 5.2 + Mythos 5.2** — note: multiple sources confirm Fable 5.2 + Mythos 5.2 shipped **Nov 9, 2026**, with CyScenarioBench 76.3%, CVE Rediscovery 89.6%, Terminal-Bench 4.0 70.5%, Humanity's Last Exam 74.2% (with tools), pricing $8 input / $40 output per M. **Anthropic's Dec 4 position** is most likely a feature update or expanded availability note, not a new model. [DataCamp — "Claude Fable 5.2 and Mythos 5.2: Our Take on the Upgrade"](https://www.datacamp.com/blog/claude-fable-5-2-and-mythos-5-2) `[analysis]` · [CyberSecurityNews — "Anthropic Launches Claude Mythos 5.2, Scoring 76.3% on Cybersecurity Benchmark"](https://cybersecuritynews.com/claude-mythos-5-2-released/) `[secondary]`

`#eu #anthropic #openai #minor`
