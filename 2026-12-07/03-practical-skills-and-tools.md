# 03 — Practical Skills & Tools (2026-12-07)

Three practical items this Sunday: (1) **learn AWS Greenlight cold** — this week's new interview keyword, (2) **Simon Willison watch** — the public analyst voice on Anthropic reliability, (3) **Sunday ship checkpoint** — commit the Bedrock cost-header logger today.

---

## 1. Learn AWS Greenlight cold — this week's new interview keyword {#1-greenlight}

**Why today.** Greenlight shipped in preview Dec 2–4. By Q1 2027, every AWS ProServe / Deloitte / Accenture / Slalom FDE req will have "**AWS Greenlight** / automated reasoning / agent policy formalization" in its "preferred skills" section. **Your ~45-day keyword-positioning window opens now.**

### 1.1 The minimum you need to be able to say

Memorize these four sentences; they clear the "walk me through Greenlight" interview question:

> *Greenlight turns plain-English business rules into automated-reasoning-formalized deterministic checks. Those checks execute **outside** the agent, so the agent cannot modify or bypass them. Greenlight deploys rules to AgentCore Gateway or Strands Box as runtime bounds, and it analyzes agent traces to propose new rules for human approval. It is the **Bound** layer of AWS's four-layer agent-governance framework: **Scope · Know · Bound · Observe**.*

**Follow-up question you'll get:** *"What is automated reasoning actually doing under the hood?"*

**Short answer:** translating the plain-English rule into a formal logic (likely SMT — Satisfiability Modulo Theories, as used by AWS Zelkova / Access Analyzer) and checking each agent action against the SMT model for consistency before permitting it. The difference from an LLM judge: **deterministic verdict**, same input → same verdict every time.

### 1.2 The 60-minute hands-on

1. Read the [AWS Greenlight product page](https://aws.amazon.com/greenlight/) end-to-end. `[primary]`
2. Read [explainx.ai — "AWS Greenlight Preview: How Automated Reasoning Stops Agents"](https://explainx.ai/blog/aws-greenlight-automated-reasoning-bedrock-agents-december-2026). `[aggregator]`
3. **Write three plain-English rules for a toy Claude-based "customer-support agent."** Examples:
   - *"The agent must never issue a refund over $500 without a named human approver."*
   - *"The agent must never send PII (SSN, credit card, address) outside the EU."*
   - *"The agent must not spend more than $10/day in Bedrock inference on any single ticket."*
4. **Note which rules Greenlight can plausibly formalize automatically, which require you to supply a schema (PII types), and which need external state (daily spend counter).** This is the FDE-level depth; most candidates will not have gone this far.

### 1.3 Resume line

> *"Shipped a 3-rule Greenlight ruleset for a toy Claude agent deployed to AgentCore Gateway; included a per-agent-daily-spend rule using Bedrock cost-headers. (Dec 2026, [github.com/your-handle/greenlight-starter](https://github.com))"*

**Signal density:** this one line proves Bedrock familiarity, Greenlight familiarity, cost-header integration, and Agent Core deployment — four Q1 2027 interview checkboxes in one bullet.

---

## 2. Simon Willison watch — expected weekend analysis on today's outage {#2-willison-watch}

**Why.** Simon's blog is the single highest-signal practitioner voice on Anthropic reliability and tooling. His Nov 24 "three LLM inflection points" post (tracked in [`2026-12-02` §2](../2026-12-02/03-practical-skills-and-tools.md#2-inflection-points)) called **on-prem frontier-model deployment** as inflection point (c). Today's outage is empirical validation.

**Watch for** by end of Dec 8:
- A weekend post titled something like *"The Claude outage and what Bedrock changed"* or *"Why I'm glad I moved 60% of my LLM traffic to Bedrock in October"*.
- Public tweet-length commentary on the shape of the failure (control plane vs. serving plane).
- A `/tag/outage` or `/tag/reliability` cross-reference post rolling up historical Anthropic incidents.

**Search hooks to check later today or tomorrow:**
- [simonwillison.net/tags/claude-code/](https://simonwillison.net/tags/claude-code/) `[primary]`
- [simonwillison.net/tags/ai-agents/](https://simonwillison.net/tags/ai-agents/) `[primary]`
- [simonwillison.net](https://simonwillison.net) front page `[primary]`

**His last relevant work** (from earlier searches): the Jul 2026 "spec-driven prompt for a Claude Code-style coding agent with file and command tools" piece is the practitioner-template for anyone shipping their own agent harness. Re-read it as a Sunday afternoon artifact.

---

## 3. Sunday ship — commit the Bedrock cost-header logger with the Dec 7 timestamp {#3-sunday-ship}

This week's committed artifact from [`2026-12-02` §3](../2026-12-02/03-practical-skills-and-tools.md#3-ship-this-week) was: **a 60-line Python script that calls Bedrock's `InvokeModelWithResponseStream` on a Claude model and logs the `x-amzn-bedrock-cost` + `x-amzn-bedrock-input-tokens` response headers to a SQLite DB, grouped by IAM role.**

### 3.1 Status check — three branches

**(a) You started and finished it earlier this week.**
→ **Commit and push today.** Tag `v0.1-cost-header`. Write a 2-paragraph README ending with: *"Next: read `x-amzn-bedrock-budget-remaining` and alarm at 80%."* Add a one-line ref to the [Dec 1 AI Budgets announcement](https://aws.amazon.com/billing/) at the bottom of the README.

**(b) You started it but it isn't finished.**
→ **Commit what you have as `v0.1-wip-cost-header` with "WIP — basic cost-header read, SQLite not yet wired" in the README.** Timestamp matters more than polish this week — see §3.3.

**(c) You haven't started.**
→ **Drop in the skeleton below. 30 minutes to a committable starting state.**

### 3.2 Working skeleton (drop into `cost_logger.py`)

```python
# 60 lines — minimum viable Bedrock cost-header logger.
# Runs against any Claude on Bedrock model; logs cost + token headers to SQLite.

import boto3, json, sqlite3, time, os
from datetime import datetime, timezone

MODEL = os.environ.get("BEDROCK_MODEL_ID", "anthropic.claude-haiku-5-5-v1:0")
REGION = os.environ.get("AWS_REGION", "us-east-1")
DB = os.environ.get("COST_DB", "bedrock_cost.db")

def init_db(path: str) -> sqlite3.Connection:
    conn = sqlite3.connect(path)
    conn.execute("""
        CREATE TABLE IF NOT EXISTS invocations (
            ts TEXT, iam_role TEXT, model TEXT,
            input_tokens INTEGER, output_tokens INTEGER,
            cost_usd REAL, prompt_sha1 TEXT
        )
    """)
    return conn

def invoke(prompt: str, iam_role: str, conn: sqlite3.Connection):
    client = boto3.client("bedrock-runtime", region_name=REGION)
    body = json.dumps({
        "anthropic_version": "bedrock-2026-11-01",
        "max_tokens": 256,
        "messages": [{"role": "user", "content": prompt}],
    })
    resp = client.invoke_model(modelId=MODEL, body=body)
    headers = resp.get("ResponseMetadata", {}).get("HTTPHeaders", {})
    conn.execute(
        "INSERT INTO invocations VALUES (?,?,?,?,?,?,?)",
        (
            datetime.now(timezone.utc).isoformat(),
            iam_role, MODEL,
            int(headers.get("x-amzn-bedrock-input-token-count", 0)),
            int(headers.get("x-amzn-bedrock-output-token-count", 0)),
            float(headers.get("x-amzn-bedrock-cost", 0.0)),
            __import__("hashlib").sha1(prompt.encode()).hexdigest()[:8],
        ),
    )
    conn.commit()
    return json.loads(resp["body"].read())

if __name__ == "__main__":
    conn = init_db(DB)
    sts = boto3.client("sts").get_caller_identity()
    role = sts.get("Arn", "unknown").split("/")[-1]
    out = invoke("Say hi in 5 words.", role, conn)
    print("logged. bytes:", len(json.dumps(out)))
```

**Caveats** (what to say in your README, which recruiters *do* read):
- Bedrock response headers are documented but not uniformly populated across all models; `x-amzn-bedrock-cost` may require Bedrock Gateway enablement to appear.
- The `anthropic_version` string varies by region/account; check AWS docs for your account's current string.
- This logs *per-invocation* cost, not *per-user* cost — you need upstream identity-to-role mapping for the latter.

### 3.3 Why the Dec 7 timestamp specifically

Recruiters and FDE hiring managers do a Sunday or Monday pass on GitHub activity of candidates they're considering. **The commit timestamp on a Bedrock-reliability artifact dated Dec 7, 2026 — the day of the Anthropic outage — is a signal of situational awareness** that an identical artifact dated Dec 14 won't carry. (This isn't signal theater; it's actual operator awareness demonstrated through action.)

**One-line commit message to use:**
> *"v0.1: Bedrock cost-header logger (Dec 7 2026 — Anthropic single-plane outage day; multi-cloud observability matters)."*

### 3.4 Next ship — Greenlight rule-writing playbook (weekend of Dec 13)

**Spec.** A GitHub repo with:
- Three plain-English business rules for a toy customer-support agent.
- An explanation of what each rule compiles to (deterministic check / SMT-style assertion / schema-required / state-required).
- A one-page diagram of the Scope / Know / Bound / Observe framework.
- A short README with the "why Greenlight" paragraph from §1.1 above.

**Estimated time:** 3–4 hours, suitable as a Dec 13–14 Saturday afternoon + Sunday morning project. **Resume impact:** compounds with the cost-header logger — you now have *two* AWS × Anthropic artifacts from the re:Invent news cycle.
