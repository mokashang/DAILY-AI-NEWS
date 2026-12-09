# 02 — New Emerging That Matters (2026-12-07)

Two emerging stories today, both feeding the "agent governance as a product category" thesis that Greenlight just defined.

---

## 1. The AI cost-governance stack is now three-sided — and still has an EC2/SageMaker-shaped hole {#1-cost-governance-gap}

**What happened.** AWS shipped three overlapping cost-governance primitives in the last 7 days:

1. **AWS Bedrock Gateway spending caps** (gated preview, Dec 1 / Dec 4) — stops requests at the gateway once a budget is hit; response headers show remaining budget. [AWS re:Invent 2026 wrap (ITWire)](https://itwire.com/business-it-news/data/aws-re-invent-2026-wrap-ai-agents-get-a-home-a-budget-a-rulebook-and-a-security-guard) `[analysis]`
2. **AI Budgets in AWS Billing & Cost Management** (announced Dec 1, 2026) — daily/weekly/monthly caps across **Bedrock + Kiro + Quick**. At 100%, an SCP blocks new Bedrock calls account-wide. [DEV — "AWS AI cost governance: what the AI cost dashboard shows, what it leaves out and what it blocks"](https://dev.to/controlcloud/aws-ai-cost-governance-what-the-ai-cost-dashboard-shows-what-it-leaves-out-and-what-it-blocks-5ggh) `[analysis]` · [DEV — "A Brake and a Kill Switch for Runaway Amazon Bedrock Spend"](https://dev.to/sascha-ms/a-brake-and-a-kill-switch-for-runaway-amazon-bedrock-spend-26mc) `[aggregator]` · [MLQ — "AWS says Bedrock spend is up 10x this year as it adds AI budget caps and agent rules"](https://mlq.ai/news/aws-says-bedrock-spend-is-up-10x-this-year-as-it-adds-ai-budget-caps-and-agent-rules/) `[secondary]` · [ChipDispatch — "AWS Bedrock Spend Up 10x as AWS Rolls Out AI Budget Caps"](https://chipdispatch.com/articles/aws-bedrock-spend-up-10x-as-it-rolls-out-budget-caps) `[aggregator]`
3. **AWS Greenlight** (preview, Dec 2–4) — automated-reasoning agent brakes that include per-agent cumulative-spend rules. Governance-side, not cost-side, but overlaps materially. (See [`01` §2.3](./01-big-lab-moves.md#2-reinvent-close).)

**The gap in the stack.** The AI-Budgets dashboard **only covers Bedrock + Kiro + Quick**. Everything else is outside: **EC2 GPU instances (p5en, g6e, trn2/3), SageMaker endpoints, EKS clusters running self-hosted models, Lambda running Bedrock calls indirectly**. For most F500 enterprises, that means **the AI-Budgets dashboard sees ~30–50% of true AI-adjacent spend**. The remaining 50–70% is on infra line-items the dashboard doesn't attribute to "AI."

**The 10× claim.** AWS stated **Bedrock spend is up 10× this year** — unprecedented YoY infra growth even against the 2025 cloud-AI boom. This is the budget pressure the kill-switch is responding to.

**Why it matters — three lenses.**

- **Job.** **If you're a new-grad targeting FinOps-adjacent AI roles** (increasingly a titled lane: "AI Cost Engineer", "FinOps for AI", "LLM Platform Economist"), the week's resume update is: **"shipped one dashboard decomposing Bedrock cost headers + EC2 GPU utilization + SageMaker inference endpoint spend"**. That's the hole in AWS's native dashboard, and hitting it with one real artifact is a top-5% candidate signal.
- **Startup.** **The seed-stage "AI cost visibility" pitch is now a two-layer problem.** Layer 1 (per-service spend observability) is now AWS native — dead for a seed-stage startup. Layer 2 (**cross-service attribution**: this Bedrock call was driven by this user action via this Lambda via this EKS pod) is **not** solved natively and is the remaining wedge. Example: *"Split your real per-user Claude-driven infra cost including the Lambda + S3 + CloudWatch overhead triggered by the LLM call."* **This is a Series-A-capable wedge for a team with cloud-infra chops.**
- **Insight.** **Governance and cost are converging.** Six months ago, "agent governance" meant policy / safety / prompt-injection; "cost" meant pricing / budget / observability. **Greenlight + Bedrock Gateway + AI Budgets converge them**: the same preview-stage AWS stack enforces both the "don't call the production model with user PII" check *and* the "this workflow has spent $400 this month, stop" check. **For the career-planning side: the job titles that will hire in Q1 2027 are "AI Platform Engineer" (both axes) and "Agent Governance Engineer" (both axes). "Pure MLE" shrinks relative to platform roles.**

---

## 2. The agent-eval SaaS category gets a budget-line validator — Ramp AI Index Dec release due this week {#2-eval-layer-pricing}

**What happened.** The Ramp AI Index publishes monthly — the **Dec 2026 release is due mid-month** (historically the 10th–15th). The November release broke a new line-item: **agent-evaluation SaaS crossed into Top-15 enterprise AI line-items for the first time**, driven by a cohort of five startups now with real enterprise budget-line presence:

- **Mercor** — $750M Series D at $20B (Nov 10). [Covered in `2026-12-02` §2](../2026-12-02/02-new-emerging.md#1-mercor-750m). `[primary]`
- **Scale AI** — private; last reported valuation band in the $20–30B range (pre-2026-fundraise posture); evaluation + data-labeling composite.
- **Surge AI** — private; competitor to Scale; evaluation + data layer.
- **Braintrust** — Series B at $300M+ (mid-2026), evaluation-first SaaS, LangChain-friendly integrations.
- **Helicone** — observability+evaluation hybrid, high in developer-tool survey mentions this fall.

**The signal.** The agent-eval layer is the one SaaS category every Claude / GPT / Gemini agent enterprise customer *pays* for, because **it's what proves the LLM did the thing it was supposed to do**. It is the **"CI for AI applications"** market and it just crossed the budget-line-reality threshold for the Nov Ramp data.

**Watch items for the Dec Ramp release.**
- Does **agent-evaluation** stay in the Top-15 line-items or move higher (Top-10)?
- Does **Mercor's post-funding distribution** show up as Nov–Dec adoption acceleration?
- **Does Claude vs. GPT line-item share shift post Anthropic-IPO** — the IPO is itself a buy-signal for enterprise procurement because "we buy from a public company" is a line in enterprise-vendor-approval docs.

**Why it matters — three lenses.**

- **Job.** **"Evaluation Engineer" is a titled role that wasn't on the map 6 months ago.** If your portfolio has one artifact that is a *proper* agent-eval harness — multi-agent trajectory evaluation with human-grader anchor + LLM-judge calibration + per-task cost tracking — you clear the keyword filter on every Mercor / Scale / Surge / Braintrust / Helicone req. **Easier entry point than AI research engineer**, with FDE-adjacent comp bands.
- **Startup.** **The category has a $20B anchor (Mercor) but is not single-player-take-all.** Reason: the data-annotation side (Scale, Surge) and the SaaS-eval side (Braintrust, Helicone) are **structurally different go-to-market motions**. The uncontested lane right now: **vertical eval SaaS** — "evaluation for X" where X is a specific industry (legal, medical, financial services). Vertical eval is cheaper to build (narrower rubric), easier to charge for (compliance budget), and has no $20B incumbent yet. **Ten-startup clearinghouse opportunity for seed-stage.**
- **Insight.** **"Does the agent do the job" is the market-structural bottleneck for 2027 AI adoption.** Every Claude / Gemini / GPT sale ends with the customer asking "how do we measure this against our current process." If you only know *how to build* the agent, you're half the story. **For CS-grad career-portfolio planning: one eval project > three building projects in signal density.**

---

## Watchlist additions this week

- 🆕 **"Vertical eval SaaS"** — specifically, any new company shipping vertical-specific agent eval tooling (healthcare FDA-style submission eval, legal contract-review eval, SOC-2 compliance-agent eval). Watch for seed announcements in Jan / Feb.
- 🆕 **"Cross-cloud governance SDK"** — any seed-stage team shipping a Greenlight-compatible rule engine that *also* works on GCP + Azure + open-source frameworks. Expect 2–3 announcements by end of Q1.
- ➡️ **AI budget-cap third-party gap** — if a seed team ships "AWS AI Budgets but across EC2/SageMaker/EKS too" by Q1, it has a Series-A wedge.
- ⬇️ **Pure LLM-judge SaaS** — the "we evaluate your LLM with another LLM" pitch loses airspace to formal + hybrid approaches post-Greenlight. If your eval story is 100% LLM-judge, expect investors to ask about formal-methods backing in 2027.
