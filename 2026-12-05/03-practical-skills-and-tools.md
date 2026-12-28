# Practical Skills & Tools — 2026-12-05

Hands-on workflows, tools, prompting, productivity. Act on this today.

---

## 1. Claude Code 2.1.33x — Code Mode + OpenTelemetry, Remote Control streaming, billing-group attribution <a id="1-claude-code-213x"></a>

**What's new in the rolling 2.1.x patch window (last 7 days):**

| Patch | What changed | Why it's useful |
|---|---|---|
| **2.1.333** | **Code Mode now works in sessions with OpenTelemetry tracing on.** Each tool call that Claude's generated code makes gets its own OTel span. | Per-feature cost attribution for Claude Code work. If you've ever wanted to answer "which Claude Code feature cost us $X last week," this is the primitive. |
| **2.1.332** | Computer-use setup improved. The Screen Recording permission prompt can restart Claude Code and resume the chat. | Smaller quality-of-life. If you've been doing computer-use dev and getting kicked out by macOS permission prompts, this unblocks it. |
| **2.1.327** | Added a note in `/config` when other settings override a row, plus `attributionProject` for naming a session's billing group. | The billing-group feature is **the resume line**. You can now do per-project cost attribution out of the box — exactly what F500 pilots need. |
| **2.1.326** | Remote Control replies from CLI, Desktop, VS Code stream to your phone/browser as they're written. | "I'll babysit this from my phone while in a meeting" is now viable for Claude Code sessions, not just long-running tasks. |

**Three concrete things to do today:**

1. **Bump to 2.1.33x+** with `npm i -g @anthropic-ai/claude-code@latest`. Verify with `claude --version`.
2. **Set `attributionProject`** in your Claude Code `/config` so every session you run this week is grouped under the project you're actually billing (see §3 below for why this matters this weekend).
3. **If you're doing Bedrock work:** wire `ANTHROPIC_BEDROCK_MODEL_ID` to the Managed Agent variant and run one Hello-World tool-calling session with OTel on. The Code Mode + OTel integration is the **highest-leverage new primitive for a resume this quarter** — it's the exact architecture an F500 FDE screen will ask you to whiteboard.

**Sources:**
- [analysis] [Gradually.ai — Claude Code Changelog (December 2026)](https://www.gradually.ai/en/changelogs/claude-code/)
- [analysis] [claudeupdates.dev — Claude Code v2.1.0 Release Notes (109 changes)](https://www.claudeupdates.dev/version/2.1.0)
- [analysis] [ClaudeWorld — v2.1.32, v2.1.81, v2.1.129 writeups](https://claude-world.com/articles/claude-code-2132-release/)
- [analysis] [VentureBeat — "Claude Code 2.1.0 arrives with smoother workflows"](https://venturebeat.com/orchestration/claude-code-2-1-0-arrives-with-smoother-workflows-and-smarter-agents)

**Why it matters to you — Job · Startup · Insight**
- **Job:** The **Code Mode + OTel integration** is the exact primitive F500 AI-platform teams will be building their internal "Claude Code cost dashboard" around in Q1. Build one yourself this weekend (see §3) and you have a resume line that reads "built Claude Code per-feature cost attribution in OTel; demoed in 48 hours."
- **Startup:** A **"Datadog for Claude Code"** wedge exists if you can ship a hosted ingestion + dashboard for Claude Code OTel spans with per-feature + per-session breakdowns. **The OTel spans are the data source; the product is the dashboard, slicing, and alerting.** Two-person team, three-month build.
- **Insight:** This continues the Anthropic trend of **"ship the primitive, let the ecosystem build the product."** Compare with the Nov 24 "Skills over MCP" move — Anthropic shipped the protocol; the ecosystem now ships the skill library. The OTel span is the same story. **If you have a wedge idea, look for the next protocol-primitive Anthropic ships and build the product on top within 60 days.**

`#claude-code #opentelemetry #observability #cost`

---

## 2. Install Dots, use it for 30 minutes, write a 1-page governance brief <a id="2-use-dots"></a>

**What to do:** Open ChatGPT (Plus, Pro, Business, or Enterprise — all have Dots now). Create **one Dot** for a real task you're procrastinating on — e.g., "watch Anthropic's news page, ping me when a new Claude model drops." Use it for **30 minutes**, note three things that work and three things that don't, then draft a 1-page brief titled **"Governing Background Agents in an Enterprise Workplace: 5 Open Questions."**

**The five open questions to seed from:**
1. **Memory delete:** How do you delete an individual Dot's memory today? (Answer: you can't. This is the gotcha.)
2. **Permission inheritance:** A Dot inherits the app permissions you've granted ChatGPT. Which specific permissions? Where does the admin see them?
3. **Audit trail:** OpenAI's planned Activity view isn't confirmed to ship by the Jan 13 free-trial end. What interim audit mechanism exists?
4. **Cross-user collaboration:** Can two users on the same workspace share a Dot's output without sharing memory?
5. **Governance surface:** What specifically does the workspace admin see in their admin dashboard today?

**Why this is a weekend-worthy exercise.** The 5 questions above are **literally the first 5 screening questions a workspace admin at any F500 will ask you** if you interview for a ChatGPT-integration role in Q1. Spend 2 hours; publish the brief as a public Gist; link it from your resume with the title "Hands-on governance brief: OpenAI Dots Enterprise rollout (Dec 2026)."

**Sources** (same as `02` §1):
- [primary] [OpenAI tweet](https://x.com/OpenAI/status/2128136924430991456)
- [secondary] [The New Stack](https://thenewstack.io/openai-dots-plus-enterprise/)
- [analysis] [9to5Mac](https://9to5mac.com/2026/12/02/openai-just-made-chatgpt-dots-way-more-affordable-while-vastly-expanding-availability/)

**Why it matters to you — Job · Startup · Insight**
- **Job:** The Dots rollout is a **live interview topic** at every ChatGPT-adjacent Enterprise sales eng / FDE / AI-integration eng screen through Q1 2027. Being hands-on + having a published brief is the #1 differentiation signal.
- **Startup:** The 5-question list **is** the startup wedge list. If any of them pulls on you, that's a 3-month build to a demo.
- **Insight:** This is OpenAI's **"always-on co-worker"** move — the product-strategy equivalent of Claude Skills + MCP persistent-capability. Watch which lab's version wins enterprise hearts in Q1 (metric to track: which product is default-used in a Fortune-50 all-hands demo first).

`#dots #openai #governance #enterprise`

---

## 3. Weekend ship: "Anthropic Lattice Papers — 1-Page Brief for Infra Teams" <a id="3-weekend-ship"></a>

**The artifact.** A **1-page Markdown brief** titled **"Anthropic Lattice Papers (Nov 30, 2026): What Infra Teams Should Do in Q1 2027,"** published as a public GitHub Gist, linked from your resume.

**Structure (1 page = 450-500 words):**
- **Section 1 — The headline** (2-3 sentences): Claude discovered a quasi-polynomial quantum algorithm for structured lattices; three companion papers strengthen unstructured-lattice confidence. Not a practical break.
- **Section 2 — Why it's not practical** (3-4 sentences): Only large key sizes; MIT's Vaikuntanathan called it "very, very theoretical"; Anthropic tested extensibility and found none; pre-published through outside cryptographers + US government review.
- **Section 3 — What infra teams should do in Q1 2027** (4-5 bullets):
  - **Audit** which protocols in your stack use ML-KEM vs. NTRU vs. hybrids. Make a spreadsheet.
  - **Deploy hybrid setups** (classical + post-quantum in parallel) wherever single-primitive deployments live today.
  - **Run a crypto-agility drill**: can you swap your KEM primitive in two weeks? If no, that's the Q1 OKR.
  - **Watch for product moves**: which vendor pivots their default primitive from structured to unstructured first (marketing signal, not technical).
  - **Track NIST**: if NIST updates its recommendation in 2027, you need a change-management pipeline ready.
- **Section 4 — What the governance precedent means** (2-3 sentences): Pre-publication review with outside cryptographers + USG is now the de-facto norm. Expect every next AI-discovered capability to cite this handoff path.
- **Sources** (bibliography): the 6 links from `01` §1.

**Timeline:** 3 hours this Saturday.

**Publishing instructions:**
1. Write in `~/notes/anthropic-lattice-brief.md`.
2. Publish as a GitHub Gist (private → make public once you proofread).
3. Add to your resume under "Writing" or "Technical Briefs": "Anthropic Lattice Papers: 1-Page Brief for Infra Teams (Dec 2026)" with the Gist URL.
4. Tweet it with the hashtag `#postquantum` or `#aisafety`.

**Why it matters to you — Job · Startup · Insight**
- **Job:** This exact kind of "I read the paper and briefed non-technical stakeholders" artifact is what FDE recruiters are now actively hunting for. **See §4 below for the full "why write briefs" argument.**
- **Startup:** The brief is also **your market research for the crypto-agility-as-a-service startup wedge** (see `01` §1 Startup lens).
- **Insight:** This weekend's brief establishes a **habit**: "when a frontier lab drops a safety-adjacent paper, I publish a 1-page brief within 48 hours." Do this 4-5 times and you have a personal brand in a market where FDE recruiters and seed VCs are both triangulating signals from Twitter and Gists.

`#ship #resume #writing #briefing`

---

## 4. Why "write a brief" beats "write a project" for a Q1 2027 job hunt <a id="4-write-briefs"></a>

**The argument.** For the AI-adjacent FDE / Policy-Engineer / Safety-Evals lanes, **a 1-page brief is more interview-useful than a 500-line GitHub project** because:

1. **FDEs read + brief customers for a living.** The job is 50% "reading a paper or doc and extracting the 5 things the customer should know." A published brief is a direct audition for that skill.
2. **Briefs compound.** One brief every 2 weeks = 26 briefs in a year. By Q4 2027 you have a **public body of technical reading**. GitHub projects don't compound this way — each project competes with the previous one for attention.
3. **Briefs scale across lanes.** A Policy-Engineer screen, an FDE screen, a Safety-Evals screen, and a seed-stage VC pitch meeting all benefit from a published body of technical briefs. A side project usually benefits only one of these.
4. **Briefs are cheap to ship.** 3 hours per brief; 1 page of Markdown; a Gist link. No infra, no deployment, no maintenance. Side projects need maintenance.

**The counter-argument (fair):** For pure SDE roles (Google L4 interview, LeetCode-heavy screens), briefs don't substitute for code. You still need one well-maintained GitHub repo that shows real engineering.

**The compromise:** Keep **one** side project running + ship **one brief every 2 weeks**. The project is your SDE audition; the brief stream is your FDE/Policy/Safety audition.

**Why it matters to you — Job · Startup · Insight**
- **Job:** This is the single-most-leveraged habit change you can make going into Q1 2027. **26 published briefs by Dec 2027** is a massive differentiation signal.
- **Startup:** Briefs also audition you for **writing-driven founder-collective applications** (On Deck, South Park Commons, EF Fellows). First-party published writing is a well-known accelerator-admissions signal.
- **Insight:** The "write a brief" habit is what Jack Clark (Anthropic co-founder) has been modeling in public with Import AI since 2018. **Every lab has 2-3 people on the policy/safety teams who got there through a similar public-writing pipeline.** Model the habit, not the specific topic.

`#careers #writing #briefing #compound`

---
