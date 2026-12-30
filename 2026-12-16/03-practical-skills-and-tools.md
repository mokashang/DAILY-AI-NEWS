# 03 — Practical Skills & Tools (2026-12-16)

Three concrete plays for this week: wire the cryptanalysis-feedback loop (Dec 8 policy artifact), add an ANT options-chain data tool to your personal stack (Dec 21 inclusion artifact), and ship one weekend-sized Bedrock artifact if you haven't from [`2026-12-02`](../2026-12-02/03-practical-skills-and-tools.md).

---

## 1. Cryptanalysis false-positive feedback loop — a 10-line interview artifact {#1-cryptanalysis-feedback}

**What happened.** The Dec 8 cryptanalysis policy ([`01` §3](./01-big-lab-moves.md#3-cryptanalysis-policy)) includes a **per-refusal feedback channel**: Claude Code's `/feedback` command lets you report blocked prompts that you believe are false positives. Anthropic uses these to tune the capability-classifier — which means **active users with a legitimate security-research or CTF use case are directly shaping the classifier's precision/recall tradeoff**.

**The play.** Add a **single hook script** to your Claude Code config that runs on every `cryptanalysis` refusal, prompts you for a quick classification (true positive / false positive / unclear), and queues up a `/feedback` draft. Takes 20 minutes to set up.

**Minimal `~/.claude/hooks/cryptanalysis-feedback.js`:**

```javascript
// Run on every tool-call response; detect cryptanalysis-category refusals
export default async function (event) {
  const text = event.response?.text || "";
  if (!/cryptanalysis|cryptographic attack|post-quantum weakness/i.test(text)) return;
  if (!/I can't help with/i.test(text)) return;

  // Prompt the user inline
  const classification = await event.prompt({
    message: "Cryptanalysis refusal detected. Classification?",
    choices: ["true_positive", "false_positive", "unclear"],
  });

  // Draft a /feedback submission if false_positive
  if (classification === "false_positive") {
    event.enqueueCommand(`/feedback category=cryptanalysis-false-positive prompt="${event.prompt.slice(0, 200)}" context="legitimate security research / CTF"`);
  }
}
```

**Wire it:** in `~/.claude/settings.json`:

```json
{
  "hooks": {
    "ToolCallResponse": [
      { "script": "~/.claude/hooks/cryptanalysis-feedback.js" }
    ]
  }
}
```

**Why this matters as a portfolio artifact.** You're not just "using Claude" — you're **contributing to the classifier precision** on the first customer-facing capability-class restriction live on a frontier model. **Write it up as a 500-word blog post** titled *"Participating in Anthropic's Capability-Class Classifier Through /feedback"*. That is the exact post that lands you a conversation with a trust-safety-policy-eng recruiter at Anthropic, OpenAI, or Google DeepMind.

**Why it matters — three lenses.**

- **Job.** **New-lane application: trust-safety policy engineer.** Writeups like the one above are the entry artifact. **Low competition** — the lane is 6 weeks old; most CS-grad applicants don't know it exists. (See [`05` §3](./05-career-and-startup.md#3-ai-policy-engineer).)
- **Startup.** **The "AI usage-policy-compliance co-pilot" wedge opens here.** Build a tool that watches Claude Code / OpenAI API responses, classifies refusals by Usage Policy category, and gives the user a compliance-audit report. Seed-pitchable. Mastra / LangChain could ship this as a feature in days but would ship it as a feature, not a product — leaving room for a vertical player.
- **Insight.** **"Participatory policy enforcement" is a product-design primitive.** The `/feedback` channel means the usage-policy classifier is a **shared artifact between lab and customer** — the customer's reports steer the classifier, and the classifier steers the customer's access. This is a **governance-feedback-loop design pattern** that will generalize to bio, cyber, and autonomous-replication capability classes through 2027.

---

## 2. ANT options-chain data pull — a Dec 21 inclusion artifact {#2-ant-options}

**What happened.** On **Dec 21**, ANT joins the Nasdaq-100 and the options chain goes live on all major brokerages ([`01` §2](./01-big-lab-moves.md#2-nasdaq-100-inclusion)). For the first time, you can price your Anthropic (or FDE-adjacent) compensation **against market-implied vol** instead of a historical-vol estimate.

**The play.** Build a **daily cron that pulls the ANT options chain, computes the 180-day forward implied strike, and compares it to the current spot** — then use that number in any FDE-offer negotiation through Q1 2027.

**Minimal `fetch_ant_forward.py`:**

```python
#!/usr/bin/env python3
"""Daily cron: fetch ANT options chain and compute 180-day forward strike.
Runs after market close. Logs to sqlite."""

import datetime
import sqlite3
import yfinance  # or alpaca-py / schwab-py depending on broker

def fetch_forward_strike(symbol="ANT", days_forward=180):
    tkr = yfinance.Ticker(symbol)
    expiries = tkr.options
    target = datetime.date.today() + datetime.timedelta(days=days_forward)
    # Nearest expiry to target
    chosen = min(expiries, key=lambda d: abs(
        (datetime.datetime.strptime(d, "%Y-%m-%d").date() - target).days
    ))
    chain = tkr.option_chain(chosen)
    # At-the-money IV average across calls + puts
    spot = tkr.history(period="1d")["Close"].iloc[-1]
    atm_call = chain.calls.iloc[(chain.calls["strike"] - spot).abs().argsort()[:1]]
    atm_put  = chain.puts.iloc[(chain.puts["strike"] - spot).abs().argsort()[:1]]
    atm_iv   = float((atm_call["impliedVolatility"].iloc[0] + atm_put["impliedVolatility"].iloc[0]) / 2)
    # Forward strike = spot × e^(iv × sqrt(T))
    import math
    forward = spot * math.exp(atm_iv * math.sqrt(days_forward / 365))
    return spot, atm_iv, forward, chosen

if __name__ == "__main__":
    spot, iv, fwd, exp = fetch_forward_strike()
    db = sqlite3.connect("ant_forward.db")
    db.execute("""CREATE TABLE IF NOT EXISTS forward (
        date TEXT PRIMARY KEY, spot REAL, atm_iv REAL, forward_strike REAL, expiry TEXT
    )""")
    db.execute("INSERT OR REPLACE INTO forward VALUES (?, ?, ?, ?, ?)",
               (datetime.date.today().isoformat(), spot, iv, fwd, exp))
    db.commit()
    print(f"ANT: spot ${spot:.2f}, ATM IV {iv:.1%}, 180-day forward ${fwd:.2f} (expiry {exp})")
```

**Cron in `~/.config/cron/` (Dec 22 onward):**
```
10 16 * * 1-5 /usr/bin/env python3 ~/code/fetch_ant_forward.py
```

**Gotcha.** Options chain is **available Dec 21 ~10:00 ET, not before**. Any backfill before Dec 21 returns an empty chain. **Test the script Dec 21 PM, not earlier.**

**Why it matters — three lenses.**

- **Job.** **Walking into an Anthropic or Anthropic-adjacent FDE negotiation with your own forward-strike spreadsheet is a 10× leverage move.** The hiring team expects you to price at spot (today's price); you price at 180-day forward. **The gap is 15–25% in most IPO-year volatility regimes.** On a $500K RSU package that's $75–125K in anchoring delta.
- **Startup.** **The "comp-negotiation-math for AI employees" micro-wedge** — a $20/mo subscription tool that computes forward strikes, Nasdaq-100 passive-bid flow, and lockup-clock pricing for the 3,000 ex-MSFT + 1,000 ex-Anthropic + 500 ex-OpenAI employees who'll be negotiating offers through Q1–Q2 2027. **Niche, defensible by expertise, bootstrappable.** Likely $500K–$2M ARR ceiling but $0 dilution.
- **Insight.** **Options-market pricing of AI-lab equity will be the single most important comp-signal of 2027.** Pre-ANT-IPO, FDE comp was anchored on Levels.fyi aggregator data. Post-Dec 21, it's anchored on **real market-implied vol**. This is a structural shift in how AI-engineer comp is priced and negotiated for the next decade.

---

## 3. Ship this week — Bedrock cost-header logger (carryover) + Fable cadence watcher {#3-ship-this-week}

**Primary ship (from [`2026-12-02` TL;DR §9](../2026-12-02/00-tldr.md)):** The 60-line Python script that calls Bedrock's `InvokeModelWithResponseStream` and logs `x-amzn-bedrock-cost` + `x-amzn-bedrock-input-tokens` to sqlite, grouped by IAM role. **If you haven't shipped it, this weekend is the deadline.**

**Secondary ship (new this week):** A **Fable release-cadence watcher** — a 40-line Python script that polls `https://docs.anthropic.com/en/release-notes/claude-code` (or the Claude API `/v1/models` endpoint) every 4 hours, diffs the model list, and emails you on any change. **This catches Fable Next the moment the public changelog entry lands** — which is **before** Yahoo Finance writes about it.

**Minimal `fable_watcher.py`:**

```python
#!/usr/bin/env python3
"""Watch the Anthropic /v1/models endpoint for new model IDs.
Email on diff."""

import json
import os
import pathlib
import smtplib
import anthropic

CACHE = pathlib.Path("~/.local/share/fable_watcher/models.json").expanduser()
CACHE.parent.mkdir(parents=True, exist_ok=True)

def current_models():
    client = anthropic.Anthropic()
    return sorted(m.id for m in client.models.list(limit=200))

def email_diff(added, removed):
    body = f"Added: {added}\nRemoved: {removed}"
    msg = f"Subject: ANTHROPIC MODEL CHANGE\n\n{body}"
    smtp = smtplib.SMTP(os.environ["SMTP_HOST"], 587)
    smtp.starttls(); smtp.login(os.environ["SMTP_USER"], os.environ["SMTP_PASS"])
    smtp.sendmail(os.environ["SMTP_USER"], [os.environ["SMTP_TO"]], msg)

def main():
    now = current_models()
    prev = json.loads(CACHE.read_text()) if CACHE.exists() else []
    added = [m for m in now if m not in prev]
    removed = [m for m in prev if m not in now]
    if added or removed:
        email_diff(added, removed)
    CACHE.write_text(json.dumps(now))

if __name__ == "__main__":
    main()
```

**Cron:**
```
7 */4 * * * /usr/bin/env python3 ~/code/fable_watcher.py
```

**Why.** **Being the first person in your network to know when Fable Next lands is a 3-day-head-start asset on portfolio artifacts.** Ship a benchmark comparison, a pricing analysis, or a vertical-use-case demo the day of release and you own the first-mover attention wave on Twitter / Hacker News / Reddit r/LocalLLaMA.

---

## 4. Simon Willison's three-inflection-point frame — still the interview soundbite of record {#4-inflection-points}

Carryover from [`2026-12-02` §2](../2026-12-02/03-practical-skills-and-tools.md). The frame holds: (1) sustained multi-day autonomous work, (2) agent harnesses as first-class programming environments, (3) on-prem frontier-model deployment. **Dec 15 ANT unlock + Dec 21 Nasdaq-100 inclusion add a fourth candidate inflection point: "frontier models as publicly-traded, index-included equities."**

If you're prepping for the "what's changed in 12 months" interview question, structure your answer as **"Simon's three + the ANT-as-index-asset fourth"**. That is a sophisticated, named-source answer that 95% of candidates don't give.

---

→ Related: [`01` §1](./01-big-lab-moves.md#1-ant-dec15-unlock) (ANT unlock mechanics), [`01` §3](./01-big-lab-moves.md#3-cryptanalysis-policy) (cryptanalysis policy enforcement), [`04` §1](./04-research-progress.md#1-flare-plan-and-act) (planner-training research that complements the practical plays).
