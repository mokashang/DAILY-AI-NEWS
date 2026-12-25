# 03 — Practical Skills & Tools (2026-12-25)

Hands-on things to build between today and Jan 2. Holiday-week edition — 7 workdays of flex time until most teams reactivate. Three artifacts, each shippable in one day; they compound into Q1 2027 differentiation.

---

## 1. Ship a capability-firewall reference implementation over the break {#1-capability-firewall-ref-impl}

**Context.** Anthropic's Dec 18 disclosure ([`01` §2](./01-big-lab-moves.md#2-anthropic-pace-frontier-pt2)) that the next Opus will be blocked from LLM pretraining work via **routing to an older Claude** is the first time a frontier lab has shipped a **capability-firewall** as a product primitive. **No open-source reference implementation exists yet.** That is the opportunity.

**What to build.**
1. **A minimal gated router** (~100 lines of Python). Takes a prompt, classifies whether it falls under a firewalled capability category (via a keyword classifier + a small LLM classifier), then routes to `claude-opus-5-6` for unrestricted queries or `claude-haiku-5-5` (older / smaller / less capable) for firewalled ones.
2. **A 10-case eval** that measures: (a) false positive rate (unrestricted queries routed to Haiku anyway), (b) false negative rate (firewalled queries not caught by the router), (c) capability gap (how much "worse" Haiku actually is at the firewalled capability — the point of the firewall).
3. **A README** that explains: (a) what a capability firewall is, (b) why Anthropic is deploying one, (c) what your reference impl demonstrates, (d) what's still missing (spec of a production version).
4. **A 60-second screencast** showing the router running on 3 example prompts (one unrestricted, one firewalled, one ambiguous).

**Capability to firewall (pick ONE):** suggested starting point is a **narrow, defensible category** — not "all harmful content." Good candidates:
- **Novel pathogen synthesis routes** (bio-risk firewall)
- **CBRN weapons technical detail** (dual-use firewall)
- **Model-pretraining methodology** (the exact firewall Anthropic deployed)

Pick the third option — **it exactly matches the Anthropic disclosure**, which is the strongest "I understand frontier-lab product decisions" signal to recruiters.

**Deliverable timeline.** 1 day end-to-end:
- **AM:** read the Dec 18 Amodei + McCandlish posts; write the router spec (1 page).
- **Midday:** implement the router + eval (~2-3 hours of coding).
- **PM:** record the screencast, write the README, push to GitHub.
- **Next morning:** post to **r/LocalLLaMA** and **r/MachineLearning** with a 2-paragraph explainer, one-line GitHub link. Watch upvotes for signal; even 30 upvotes means **you own the "capability-firewall GitHub result" for the next 60 days**.

**Resume line (write it now, ship by Jan 2):**
> *"Built the first open-source reference implementation of a frontier-lab-style **capability firewall** (Anthropic Dec 18 disclosure). Python router + 10-case eval + published README. 1-day build; posted r/MachineLearning; 1st Google result for 'capability firewall python' as of Jan 2027."*

**Why this ships.** No one else is building it this week. It directly maps to the single most-talked-about frontier-lab announcement of Q4. It's a 1-day build, not a 3-month research project. **It's a hiring signal, not a research paper.**

→ Links back to [`02` §3](./02-new-emerging.md#3-capability-firewall-thesis) for the market thesis.

---

## 2. Record a Skydive demo screencast + ship the Opus 5.6 / Sonnet 5.6 regression test {#2-skydive-and-opus-56}

**Context.** [`02` §1](./02-new-emerging.md#1-openai-skydive): Skydive shipped Dec 14. Pro + Business Premium have it today; Plus + Business Standard have holiday access. [`01` §4](./01-big-lab-moves.md#4-year-end-model-wave): Opus 5.6 + Sonnet 5.6 shipped Dec 21. Both are time-boxed first-mover opportunities.

**Build A — Skydive portfolio demo (1 day).** If you have access to Skydive:

1. Pick ONE **real, non-trivial task you already do** — not "open Safari and type 'hello'" (every demo starts that way; recruiters stop watching at 10 seconds). Good starting candidates:
   - Reconcile your AWS Cost Explorer with your Stripe revenue dashboard in Numbers.
   - Open your Claude Code commit history, extract the top 5 shippable artifacts, format them as resume bullets in Pages.
   - Take an arXiv paper PDF, extract the methodology section, draft a 1-paragraph summary, draft 3 interview questions a hiring manager might ask about it. All in native Mac apps.

2. Record the full flow (2-3 minutes of raw video).
3. **Edit down to 60 seconds.** Three cuts — (a) the task prompt, (b) Skydive's chain of actions, (c) the final output. No voice-over on the recording itself; a title card is enough.
4. **Post to YouTube unlisted** (so recruiters can see it but it doesn't surface publicly).
5. **Link from your resume + LinkedIn + GitHub profile README.**

**Why this works.** OpenAI's Deployment / FDE team is explicitly building Skydive adoption. A 60-second demo of yourself using it productively is a **direct hiring signal** that no amount of "familiar with ChatGPT" claim can match.

**Build B — Opus 5.6 / Sonnet 5.6 regression test (2 hours).** If you have the [`2026-12-02`](../2026-12-02/03-practical-skills-and-tools.md) Bedrock cost-header logger artifact (or any Claude-based workflow in production or on GitHub):

1. **Re-run against Opus 5.6 + Sonnet 5.6** as drop-in replacements.
2. **Diff:** (a) cost per request, (b) latency p50 + p99, (c) output quality against 5-case eval.
3. **Commit the diff to GitHub** with a one-line summary — e.g., *"Opus 5.6 drop-in for cost-header logger: -12% cost, -8% p50 latency, no regression on 5-case eval. 48h after release."*

**Why this works.** It is **the operational signal** that separates "I claim to use Claude" from "I operate with Claude at ship pace." A recruiter who sees a Dec 23 commit titled *"Opus 5.6 drop-in regression test"* knows you ship on frontier-lab cadence. Takes 2 hours. Yields a resume bullet.

→ Combines [`01` §4](./01-big-lab-moves.md#4-year-end-model-wave) (Opus 5.6/Sonnet 5.6) + [`02` §1](./02-new-emerging.md#1-openai-skydive) (Skydive).

---

## 3. Write a one-page "Safety-First Frontier-Lab Engineering" POV (half-day) {#3-safety-first-pov}

**Context.** The **100+ new Anthropic alignment / security / risk-safeguards hires** ([`01` §2](./01-big-lab-moves.md#2-anthropic-pace-frontier-pt2)) is the clearest hiring signal of Q1 2027. The **differentiator against other new-grad applicants** is a demonstrable POV, not a credential.

**What to write.** A one-page markdown document, 400-600 words, that answers:

1. **The current state.** In 2-3 sentences, what is a "capability firewall" and why did Anthropic ship one? (Reference the Dec 18 Amodei + McCandlish disclosures. Show you read primary sources.)
2. **The gap.** In 2-3 sentences, what's missing from the current public toolkit for teams building capability firewalls at scale? (Answer: no benchmarks, no open-source reference impl, no red-team toolkit for breaking them. **Pick one of those as your gap**.)
3. **Your proposed project.** In 3-5 sentences, describe ONE concrete thing you would build if you joined the Anthropic Alignment team to address that gap. (Specific enough that a hiring manager can imagine the first design doc. Not a research direction; a shippable artifact.)
4. **Why you.** In 2-3 sentences, cite ONE thing you've already shipped (the capability-firewall reference impl from §1, the Bedrock cost-header logger from [`2026-12-02` §3](../2026-12-02/03-practical-skills-and-tools.md), or any prior project) and connect it directly to the proposed project.

**Where to put it.** GitHub repo root as `pov.md`. Linked from your GitHub profile README's bio. Referenced in the one-paragraph "why Anthropic" box on your Anthropic application.

**What makes it strong.** **It's specific.** Every frontier lab is drowning in applicants who say "I'm interested in AI safety." A 400-word POV that **names a specific gap + names a specific project + names a specific skill you've shipped that maps to it** cuts through the noise. **This is the single highest-ROI half-day of your break.**

→ Pairs with [`05` §1](./05-career-and-startup.md#1-anthropic-safety-hiring-surge) for the hiring context.

---

## 4. Year-end audit — 30 minutes, one checklist {#4-year-end-audit}

Before Jan 2, run this audit — 30 minutes total, one pass. Do not skip; this is the signal-to-noise cleanup that makes Q1 action possible.

### AI-spend audit (5 min)
- [ ] Open your Anthropic / OpenAI / Google / GitHub Copilot usage dashboards.
- [ ] Note 2026 total $ spend across all AI tools.
- [ ] Note which tool had the highest *per-value-generated* ROI (not just highest spend).
- [ ] Cancel one subscription you haven't opened in 60 days.

### GitHub commit-graph audit (5 min)
- [ ] Open your GitHub contribution graph.
- [ ] Count: how many artifacts were **shippable things** (GitHub repos with a README) vs. commits on throwaway branches?
- [ ] Count: **green days in December** — is it >20? if <10, your "ship rate" is below what Q1 2027 hiring will reward.

### Portfolio-artifacts audit (10 min)
- [ ] List every GitHub repo you consider *portfolio quality* (open, pushed to in last 90 days, has README, has demo).
- [ ] Score each 1-5: **recruiter-recognizable, within 30 seconds of viewing**.
- [ ] If fewer than 3 score 4+, your top priority for the first week of January is **upgrading one existing repo**, not starting a new one.

### 2027 Q1 application-target audit (10 min)
- [ ] Open [`ME.md`](../ME.md) — update the "Job-search targeting" section with your actual Q1 2027 targets.
- [ ] For each target: write the **exact job title + lab + expected posting date + what single artifact clears the screening bar**.
- [ ] Commit the diff to this repo.

**Deliverable at end of audit:** one commit with updated `ME.md`, and one plain-text note `2027-q1-targets.md` in your scratchpad with the prioritized list. **Do it today. It takes less time than this file took to read.**

---

## 5. Carry-forward: MCP + Claude Code upgrades to pin {#5-claude-code-carry}

From [`2026-12-02` §3](../2026-12-02/03-practical-skills-and-tools.md): pin Claude Code to the **2.1.33x line**. Wire `ANTHROPIC_BEDROCK_MODEL_ID=anthropic.claude-managed-agent-v1` if testing against AWS AI Factories. If MCP server matters to your workflow, keep the **2026-07-28 stateless profile** in your config — no reason to upgrade this week; the next stable profile hasn't shipped.

**Check first week of January:** whether Claude Code pulls the Opus 5.6 default by then.

→ Carry from [`2026-12-02` §3](../2026-12-02/03-practical-skills-and-tools.md).

---

## Priority order for a limited-time holiday break

If you only have **2 hours**: run the year-end audit (§4). This is the Q1 2027 compound-interest item.

If you have **1 day**: do the audit (§4) + the Opus 5.6 regression test (§2B). Visible, dated, operational.

If you have **2-3 days**: audit + Opus regression + capability-firewall reference impl (§1). The single highest-ROI artifact this break.

If you have **full week off**: all four — §1 (capability firewall), §2 (Skydive demo + Opus regression), §3 (safety-first POV), §4 (audit). This is a **top-5% Q1 2027 applicant profile** vs. the median new-grad.
