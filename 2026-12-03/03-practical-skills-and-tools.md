# 03 — Practical Skills & Tools (2026-12-03)

Three concrete plays shippable this week. Each builds a resume line that didn't exist 72 hours ago.

---

## 1. Claude on Apple Watch — set up the voice-first agent shortcut {#1-claude-apple-watch}

**What happened.** On **Dec 1, 2026**, Anthropic released a dedicated **Claude app for Apple Watch** (watchOS). **Available on all plans including free tier.** [MacRumors — "Anthropic Launches Claude App for Apple Watch"](https://www.macrumors.com/2026/12/01/claude-app-apple-watch/) `[primary]` · [9to5Mac](https://9to5mac.com/2026/12/01/anthropic-just-released-the-first-claude-app-for-apple-watch/) `[primary]` · [TheNextWeb — "Anthropic brings Claude voice chats to the Apple Watch on all plans"](https://thenextweb.com/news/anthropic-claude-apple-watch-voice-app) `[secondary]`

**The product shape.**
- **Voice-first.** Primary interaction is a voice conversation. In-app controls for model switch (Opus / Sonnet / Haiku / Fable), language, voice, speaking speed.
- **Complication = one-tap voice mode.** Add the Claude complication to your watch face; tap starts a voice session.
- **Data access, read-only.** Can read **location, calendar, reminders** (user opt-in). **Cannot create or modify** calendar events or reminders. (This is the deliberate safety boundary.)
- **Hardware floor.** **watchOS 26 or later**, latest Claude iPhone app, paired to the watch.
- **Network.** Wi-Fi or cellular, **without needing the paired iPhone nearby**.
- **Sign-in refresh.** Every ~2 weeks, re-authenticate on the iPhone.
- **Enterprise.** Off by default; admins must enable.

**Install + configure (5 min today):**
```
1. Update iPhone Claude app to latest (2.1.33x-era client).
2. On Apple Watch: Watch App Store → "Claude" → Install.
3. Sign in using the iPhone pairing prompt.
4. Watch face → long-press → Edit → Complications → add Claude.
5. Settings → Privacy → Location / Calendar / Reminders → enable for Claude.
6. Enterprise: ask your admin to enable Apple Watch access for your org.
```

**Three use cases that actually matter.**
- **"What's on my calendar in the next 2 hours?"** — read-only calendar access makes this a real answer, not a 20-second dictation session.
- **Verbal note capture.** Dictate a thought → Claude transcribes + organizes into your Projects (via sync through iPhone pairing).
- **Ask-a-tool actions.** Pair the Claude Apple Watch with Claude Managed Agents and your watch becomes a **voice-triggered approval UI for agent actions** (the agent runs headless on your Mac; Watch is the approve/deny surface).

**Competitive context.**
- **Meta's Muse** was on Apple Watch first (Sept 2026).
- **OpenAI** has not shipped a dedicated watchOS app.
- **Gemini** has watchOS support but no complication-launchable voice mode.

**Why it matters — three lenses.**

- **Job.** **"I've used Claude on Apple Watch in my daily workflow" is a weird-but-effective FDE interview signal.** It demonstrates (a) you follow Anthropic releases closely, (b) you think about multi-device agent UX, (c) you care about voice-triggered agent approval flows. **Add a bullet to your portfolio writeup:** "Prototyped voice-approval UI for Claude Managed Agent actions using the Apple Watch complication as the approval surface."
- **Startup.** **The "wearable agent approval surface" is an underexplored UX lane.** Agents that require human-in-the-loop approval have been built mostly as web dashboards + Slack DMs. **Wearable (Watch + Oura + Meta Ray-Ban) as the "silent approval" layer** is a seed-stage wedge. Build the Mac-daemon + Watch-complication + Claude-Managed-Agent stack as a demo this weekend.
- **Insight.** **Anthropic's product distribution is now explicitly multi-device, free-tier-included.** Apple Watch + Install-as-App (Mac/Windows, [`2026-11-30`](../2026-11-30/)) + Managed Agents on Bedrock = **the Anthropic frontier model is reaching users through 4+ surfaces by Q1 2027**. This is distribution-matching with OpenAI's ChatGPT footprint, done before OpenAI's IPO window opens.

---

## 2. AWS Context GA + Aurora branching — the agent-native data stack you can use today {#2-aws-context-aurora-branching}

**What happened.** Covered in [`01` §2](./01-big-lab-moves.md#2-aurora-branching): **AWS Context went GA Dec 2** (connects agents to enterprise data); **Aurora PostgreSQL database branching is in preview** as of Dec 3.

**Why this is a practical section, not a lab-moves section.** The primitives exist in your AWS account **now**. The hireable skill is "I've wired an agent to use these primitives on real data." Below is the 90-minute path to that resume line.

**Weekend project: an Aurora-branching agent (90 min total).**

```
Stack:
- Bedrock Managed Agent (Claude Sonnet or Haiku)
- Aurora PostgreSQL cluster with branching enabled (preview feature flag)
- AWS Lambda (Python 3.12) as the tool runtime
- AWS MCP server (connects the agent to AWS services)
- One sample schema (users, orders, items) with 1K rows of fake data

Build:
1. Create the agent in Bedrock console (choose Claude Sonnet).
2. Attach two Lambda tools:
   - create_branch(parent_cluster_id, branch_name) → aurora.CreateDbBranch
   - run_migration(branch_cluster_id, sql) → execute SQL via RDS Data API
   - run_tests(branch_cluster_id) → run a smoke-test SQL + return pass/fail
   - destroy_branch(branch_cluster_id) → aurora.DeleteDbBranch
3. System prompt: "Given a schema change, branch the DB, apply the migration,
   run the regression test, report pass/fail, destroy the branch."
4. Test with a change that will pass (add nullable column) and one that will fail
   (add NOT NULL without default to populated table).
5. Capture CloudWatch trace of agent execution.

Deliverable:
- 1 GitHub repo
- 1 README with architecture diagram (mermaid)
- 1 CloudWatch trace screenshot showing pass + fail cases
- 1 cost analysis (branch create/destroy is ~$0; agent + lambda is pennies)
```

**Gotcha.** Aurora branching is **preview** (Dec 3) — AWS may rename the API, change the IAM shape, or require a quota increase. **Build on the preview; be ready to adapt in Q1.**

**Why this artifact.** Every FDE / AI Integration Engineer interview in Q1 2027 will ask some version of **"how would you let an agent safely modify production data?"** The correct answer is **"branch, apply, test, promote-or-destroy."** Having shipped it = you've already drawn the whiteboard.

---

## 3. Ship this week: Ergo-vs-Haiku cost+quality comparison {#3-ship-this-week}

**What to build.** A **≤120-line Python script** that:

1. Takes a **set of 100 real prompts** from your own daily agent / LLM use (pull from your Claude Projects, from your logs, or from one of your GitHub projects).
2. Calls both **Ergo on Bedrock** (`model_id = "amazon.ergo-v1"`, `$1/$3 per M`) and **Claude Haiku 5.5 on Bedrock** (`model_id = "anthropic.claude-haiku-5.5-v1"`, `$0.80/$4 per M`) with identical prompts.
3. Logs for each call: **latency, input tokens, output tokens, total cost** (via `x-amzn-bedrock-cost` response headers), and **output text**.
4. For each prompt pair, runs a **third-model judge** (Claude Sonnet 5.5 or GPT-6.2) with a rubric: *"Which output better answers the prompt, and by how much (1–5)? Explain in one sentence."*
5. Outputs **`cost-vs-quality.csv`** with: `prompt_id, task_type, ergo_cost, haiku_cost, judge_score_delta, judge_rationale`.
6. Prints summary: **mean cost delta, mean quality delta, correlation.**

**Why this specific shape.**
- **Covers the "benchmarked Ergo"** keyword every Bedrock FDE recruiter in Q1 will screen for.
- **LLM-as-judge is itself a Q1 interview topic** — you demonstrate it works in code.
- **Real prompts > synthetic prompts** — the artifact is yours, not a copy-pasteable template.
- **CSV is the artifact a non-engineer PM / recruiter can open** — don't hide the data in a notebook.

**Code skeleton (write this today, run this weekend):**

```python
import boto3, csv, json, time
from decimal import Decimal

bedrock = boto3.client("bedrock-runtime", region_name="us-east-1")

PROMPTS = json.load(open("prompts.json"))  # your 100 real prompts
JUDGE_MODEL = "anthropic.claude-sonnet-5-5-v1"

def call(model_id, prompt):
    t0 = time.time()
    r = bedrock.invoke_model(
        modelId=model_id,
        body=json.dumps({"messages":[{"role":"user","content":prompt}]}),
    )
    latency_ms = int((time.time() - t0) * 1000)
    cost = float(r["ResponseMetadata"]["HTTPHeaders"].get("x-amzn-bedrock-cost", "0"))
    body = json.loads(r["body"].read())
    return {"text": body["content"][0]["text"], "cost": cost, "latency_ms": latency_ms}

def judge(prompt, a, b):
    rubric = (
        "You are a strict rubric judge. Compare outputs A and B on how well "
        "they answer the prompt. Return JSON: "
        '{"winner":"A"|"B"|"tie","margin":1-5,"why":"one sentence"}'
    )
    j = bedrock.invoke_model(
        modelId=JUDGE_MODEL,
        body=json.dumps({"messages":[
            {"role":"system","content":rubric},
            {"role":"user","content":f"PROMPT:\n{prompt}\n\nA:\n{a}\n\nB:\n{b}"}
        ]}),
    )
    return json.loads(json.loads(j["body"].read())["content"][0]["text"])

with open("cost-vs-quality.csv","w") as f:
    w = csv.writer(f)
    w.writerow(["prompt_id","task_type","ergo_cost","haiku_cost","winner","margin","why"])
    for i, p in enumerate(PROMPTS):
        ergo = call("amazon.ergo-v1", p["text"])
        haiku = call("anthropic.claude-haiku-5-5-v1", p["text"])
        verdict = judge(p["text"], ergo["text"], haiku["text"])
        w.writerow([i, p.get("task_type","general"),
                    ergo["cost"], haiku["cost"],
                    verdict["winner"], verdict["margin"], verdict["why"]])
```

**Ship checklist (by Sunday Dec 6):**
- [ ] 100-prompt JSON file (your own prompts, redacted)
- [ ] Script runs end-to-end, writes `cost-vs-quality.csv`
- [ ] 2-paragraph `README.md`: what you measured, what you learned, what surprised you
- [ ] Chart: cost ratio × quality delta per task type (use Vega-Lite or matplotlib; small multiples if ≥3 task types)
- [ ] Push to GitHub as `ergo-vs-haiku-bench-dec2026` (public repo)
- [ ] Add to resume: "Ergo-vs-Haiku cost-quality benchmark, 100 prompts, published Dec 2026"
- [ ] Share link on X / LinkedIn with one specific finding ("Ergo wins on X-type prompts at 30% lower cost; Haiku wins on Y-type by 40% quality margin")

**Gotcha.** Ergo's **$1/$3 pricing is for the standard tier, not Turbo**. If your benchmark is latency-sensitive, Ergo standard (>400 tok/s on Trainium3) is still faster than Haiku (~250 tok/s on Bedrock's backing infra); if you want the 2,200 tok/s number, you need Ergo Turbo on Trainium3SR which is **limited preview with undisclosed Turbo pricing** — explicitly flag this in your README.

**Why this is the right one-weekend artifact for a job hunter.**
- **Specific enough that it demonstrates execution** (not just a thought piece).
- **Current enough that it's not already on GitHub** (as of Dec 3, 0 repos exist).
- **Reusable as a template** — you can re-run it in Q1 2027 when **Gemini 4.5 Flash on Vertex** or **GPT-6.2-mini on Azure** needs the same comparison.
- **Hireable:** a Bedrock-shop FDE recruiter opens your GitHub, sees this repo, has a specific question to ask on the screen. Keywords `ergo` + `trainium3sr` + `bedrock` + `cost-vs-quality` are all in-filter.

→ Cross-link: full context on Ergo + Trainium3SR in [`01` §1](./01-big-lab-moves.md#1-ergo-trainium3sr); Aurora data-layer context in [`01` §2](./01-big-lab-moves.md#2-aurora-branching); why hyperscalers now ship frontier models in [`05` §3](./05-career-and-startup.md#3-watchlist-delta).
