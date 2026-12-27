# 02 — New & Emerging (2026-12-27)

The early-December funding wave left three $3B-plus rounds and one $500M agent-search round on the board. The emerging thesis: **infra and agent-search commoditize fast, but coding-agents + inference remain concentrated winners.**

---

## 1. Cognition raises $3B+ at $78B — Devin ARR $1.4B, Citi deployment to 14,000 engineers {#1-cognition-3b}

**What happened.** Cognition (maker of **Devin**) announced a **$3B+** funding round at a **$78B valuation** on **Dec 3, 2026**. [SiliconANGLE — "Cognition raises $3B+ in funding for its Devin vibe coding platform"](https://siliconangle.com/2026/12/03/cognition-raises-3b-in-funding-for-its-devin-vibe-coding-platform/) `[secondary]` · [Yahoo Finance](https://finance.yahoo.com/news/cognition-raises-over-3bn-78bn-073655614.html) `[secondary]` · [DEV Community — Citi deployment coverage](https://dev.to/paullovelace/cognition-just-raised-3b-at-a-78b-valuation-devin-now-runs-inside-citis-14000-engineers-4nkm) `[analysis]`

**The round.**
- **Lead investors:** Founders Fund, General Catalyst, Lightspeed, Khosla Ventures, Avenir.
- **Round sequence (2026):** May $1B at $26B → Sept $2B at $48B → **Dec $3B at $78B**. Valuation tripled in seven months.
- **Cognition total raised since founding:** **$6.6B+** (SiliconANGLE's count).

**Devin's revenue and usage.**
- **ARR: $1.4B**, up $500M in the three months since the Sept raise — ~56% quarter-over-quarter.
- **Daily merged PRs: +95% between September and December.**
- **~20% of sessions now involve security work** — matches the PurpAgent arXiv paper trend (see [`04`](./04-research-progress.md)).
- **Citi deployment:** reportedly rolling Devin to **14,000 engineers** across the global engineering org (one-source claim, DEV Community).

**Use of funds.** Expand Devin Bots + strengthen security products + cybersecurity hiring + potential acquisitions.

**Why it matters — three lenses.**

- **Job.** **The SDE-replacement pricing ceiling is now $78B / $1.4B ARR = 56× revenue** — that's the comp that every competing agentic-coding startup has to anchor against. **For job-seekers:** **if your target company is directly or indirectly competing with Devin, their case to recruiters is "we beat Devin on X" — know what X is for Decagon, Factory, All Hands, Lovable, Cursor, Windsurf, Magic, before any screen.** Interview answer template: "Cognition is at 56× ARR because they ship one unambiguous metric (PRs merged); competing offerings are either shallower (coding assistants like Copilot) or less productized (framework-style like LangChain)."
- **Startup.** **The founding-engineer opportunity space just narrowed in coding-agent.** Devin's ARR + Cursor's $2.3B/Nov-2025 round + the 56× revenue multiple make the direct-competitor seed market **crowded at the top and thin-at-margin elsewhere**. **Where to found instead:** (a) **vertical-coding-agents** (SRE, data engineering, DBA, security specifically — see PurpAgent as the public signal), (b) **coding-agent eval tooling** (Mercor's $20B at the Nov raise was the eval-platform ceiling), (c) **coding-agent cost observability** (the Datadog-for-AI-spend lane, now with real $$ justifying it).
- **Insight.** **Coding-agents are the first fully-monetized agentic category.** All other agent verticals (sales, research, legal, support) are still pre-ARR-$500M. Coding is past $1B at a single vendor — this is what "AI pays for itself" looks like at category level. **The 2027 narrative becomes: which vertical crosses $500M ARR next?** Current leaders: customer support (Sierra, Decagon, Cognigy ~$200-400M combined), legal (Harvey, Legora), sales (Clay, Common Room), code review and eval (Mercor, CodeRabbit, Scale Engineering).

→ Cross-link: [`2026-12-02` §6](../2026-12-02/00-tldr.md) first flagged Mercor's $750M at $20B as the eval-layer comp; Cognition at $78B is the direct SDE-replacement anchor.

---

## 2. Baseten $3B Series G at $30B — inference platform tripled ARR since June {#2-baseten-3b}

**What happened.** **Baseten** raised a **$3B Series G** at **$26B then $30B** (two tranches) on **Dec 3, 2026**. [Yahoo Finance — "Inference startup Baseten raises $3B at $30B valuation"](https://finance.yahoo.com/technology/ai/articles/inference-startup-baseten-raises-3b-234946840.html) `[secondary]` · [American Bazaar Online](https://americanbazaaronline.com/2026/12/04/baseten-raises-3-billion-in-series-g-funding-at-30-billion-valuation-493862/) `[aggregator]`

**The round.**
- **Lead investors:** Sands Capital, Altimeter Capital, General Atlantic.
- **Other investors:** Conviction, Spark Capital, Wellington Management, Battery Ventures, BOND, CapitalG, NVIDIA.
- **Round sequence (2026):** June $1.5B in two tranches at $11B / $13B → **Dec $3B at $26B / $30B**.
- **ARR tripled since June.**
- **Total raised since founding:** $5B+ per some sources, $4.5B+ per others.

**Positioning vs the inference peer group.** Baseten pitches a **unified platform**: routing + sandboxes + post-training **on top of** model serving — distinct from Together AI (open-weight serving focus) and Fireworks AI (throughput-leader on open-weight). The implicit value prop: **"your AI infra bill is bigger than your AI model bill — here's where it lives."**

**Why it matters — three lenses.**

- **Job.** **Inference-infra specialist is now a titled role at 10+ companies.** Skills to brag about in portfolio: serving-stack benchmarking (tok/s + p95 latency + $/req), model-routing design, sandbox isolation, post-training ergonomics. **Companies hiring in this lane in Q1 2027:** Baseten, Together, Fireworks, Modal, Cerebras, Groq, Lambda Labs. **Resume differentiator:** one open-source LLM served with p95 under 500ms on consumer-grade H100 + a README explaining routing choice + a cost/req chart.
- **Startup.** **The horizontal inference layer is now crowded with billion-$-funded players.** **Where to found instead:** (a) **vertical-inference** (regulated-data inference for health/finance/government — overlap with the Dec 2 Nitro v7 thread), (b) **inference observability** (cost + latency + quality joint-optimizer), (c) **post-training as a managed service** (the Baseten platform includes it; could unbundle as its own startup for teams who want it standalone). The last lane is where a seed-stage pitch today still has clear air.
- **Insight.** **Inference is now a bigger budget line than model API at many enterprise AI deployments.** The $3B at $30B valuation implies Baseten's buyer segment has budget authority rivaling the model-vendor contract. **This repositions "your AI infra" from a cost-center-under-platform-eng to a product-owned-strategic-line-item.** The hiring-manager implication: you're increasingly reporting into product or data, not platform-infra.

---

## 3. Exa $500M Series D at $7B — agent-search becomes a billion-$-category {#3-exa-500m}

**What happened.** **Exa** — "search engine built for AI agents" — raised a **$500M Series D** at a **$7B valuation** on **Dec 9, 2026**. [Fortune — "Exclusive: Exa, the search engine built for AI agents, secures $500M Series D"](https://fortune.com/2026/12/09/exclusive-exa-search-engine-built-for-ai-agents-raises-500-million-series-d/) `[secondary]` · [aiweekly.co](https://aiweekly.co/alerts/exa-hits-7b-valuation-with-500m-series-d-for-agent-search) `[aggregator]` · [Chip Dispatch](https://chipdispatch.com/articles/agent-search-firm-exa-hits-7b-valuation-on-500m-series-d) `[aggregator]`

**The round.**
- **Lead:** Menlo Ventures. **Participants:** TCV, Tiger Global, Evantic Capital, Madrona, Sapphire Ventures.
- **Prior round:** $250M Series C at **$2.2B** seven months earlier, led by a16z. **~3× valuation jump.**
- **Customer list disclosed:** AWS, Cognition, Firefox, Vercel, Legora (legal AI), Mercor.
- **Customer count:** **7,000+**.
- **Revenue status:** some sources say **$100M ARR crossed**; Exa itself hasn't disclosed.

**What agent-search is.** API designed for LLM retrieval queries — returning text extracted and structured for ingestion, not HTML pages. Competes with Perplexity's search API, Brave Search API, Tavily, and (indirectly) direct SerpAPI.

**Why it matters — three lenses.**

- **Job.** **Agent-search integration is the new "RAG pipeline" interview question.** Any AI Engineer / Integration Engineer / FDE role will ask "how would you pick a search provider for your agent." **The three-provider answer** — Exa for depth, Perplexity for breadth, Tavily for budget — plus knowing their pricing and token-efficiency differentials is a 15-minute study session. **Portfolio:** one Claude Code tool that wraps all three behind an abstraction + a cost/accuracy benchmark across 20 queries.
- **Startup.** **The agent-tool-provider wedge is now a billion-$-category.** Exa for search, Mercor for eval, Baseten for inference, Scrapybara for browser. **The seed-stage founder opportunity is in the specialized-tool slots** — the equivalent of "Exa for enterprise-document-retrieval" or "Exa for code-base-search-within-GitHub-orgs." **One-page thesis:** "For an agent to compose N tools, each tool must be best-in-class on some axis; the long tail is fundable."
- **Insight.** **The agent-stack is modularizing faster than any prior infrastructure wave.** In 24 months: MCP as the interface, Exa/Perplexity/Tavily as the search layer, Baseten/Together as the serving layer, Mercor/Scale for eval, Cognition's Devin as the top coding-agent. **Each layer at $500M-$3B funding at unicorn + valuations.** The 2027 infra-map is going to look more like the modern data-stack than the original cloud wave.

---

## Honorable mentions (early-December funding not covered above)

| Company | Lane | Round | Date | Source |
|---|---|---|---|---|
| **Augment** | Freight & logistics agents | $100M Series B | Dec 2026 | [agentunfolded.com](https://agentunfolded.com/ai-agent-funding-december-2026/) `[aggregator]` |
| **Viktor** | (Not specified) | $100M Series B | Dec 2026 | Same |
| **Runlayer** | Enterprise agent security | $90M Series B | Dec 2026 | Same |
| **Brain Co.** | Agents for insurers, finance, govt | $150M Series B at $1B | Dec 2026 (Kleiner Perkins led) | Same |

**Pattern recognition.** Three themes: **(1) vertical-agent platforms** ($100M-$150M at $1B is the pre-Series-C ceiling), **(2) agent security + eval** (Runlayer + Mercor), **(3) horizontal agent-tool providers** (Exa).

---

## Why it matters — summary

- **Job.** Pick one Series-C-or-D company in a vertical adjacent to your target lab (Decagon for support, Cognition for coding, Harvey for legal) — **apply with a demo** showing you used their product + Claude Opus 5.6 for something real.
- **Startup.** **Vertical-agent space is still open at seed.** The $100-150M Series B rounds at ~$1B valuations are the ceiling for vertical-category seed-stage pitches in Q1 2027. Horizontal-infra lane is mostly closed.
- **Insight.** **The agent-stack is now six layers:** interface (MCP), model (Claude/GPT/Gemini), inference (Baseten/Together/Fireworks), search (Exa/Perplexity/Tavily), eval (Mercor/Scale/Surge), orchestration (LangChain/LlamaIndex/direct-SDK). **Each layer has 2-3 concentrated leaders. By YE 2027, each likely has one dominant player with 40%+ share.** Bet accordingly.

---

## Sources this section

- [SiliconANGLE — Cognition raises $3B+](https://siliconangle.com/2026/12/03/cognition-raises-3b-in-funding-for-its-devin-vibe-coding-platform/) `[secondary]`
- [Yahoo Finance — Cognition $3B at $78B](https://finance.yahoo.com/news/cognition-raises-over-3bn-78bn-073655614.html) `[secondary]`
- [DEV Community — Devin inside Citi's 14K engineers](https://dev.to/paullovelace/cognition-just-raised-3b-at-a-78b-valuation-devin-now-runs-inside-citis-14000-engineers-4nkm) `[analysis]`
- [Yahoo Finance — Baseten $3B at $30B](https://finance.yahoo.com/technology/ai/articles/inference-startup-baseten-raises-3b-234946840.html) `[secondary]`
- [American Bazaar — Baseten $3B Series G](https://americanbazaaronline.com/2026/12/04/baseten-raises-3-billion-in-series-g-funding-at-30-billion-valuation-493862/) `[aggregator]`
- [Fortune — Exa $500M Series D](https://fortune.com/2026/12/09/exclusive-exa-search-engine-built-for-ai-agents-raises-500-million-series-d/) `[secondary]`
- [Chip Dispatch — Exa agent search $7B](https://chipdispatch.com/articles/agent-search-firm-exa-hits-7b-valuation-on-500m-series-d) `[aggregator]`
- [agentunfolded.com — AI Agent Funding Tracker Dec 2026](https://agentunfolded.com/ai-agent-funding-december-2026/) `[aggregator]`
- [genztech.blog — AI Funding Rounds Dec 2026](https://genztech.blog/funding-tracker/2026-12/) `[aggregator]`
