# 02 — New & Emerging (2027-01-01)

Year-one opens on three emerging patterns that the December funding + product data crystallized: **the agent-SRE stack (eval + security + observability + control-testing) is now a bucket with $20B+ in priced comps**; **Chinese open-weight audio ate specialty models in Q4 and won't give the ground back**; and **the "harness on phone" product category has its first consumer-scale evidence (DSH Go, 86.7K stars)**.

---

## 1. Agent-SRE Stack: four fundable layers, one hiring family {#1-agent-sre-stack}

**What happened (year-end consolidation).** Four wedges that felt separate six months ago now compose into one stack, confirmed by the December funding cluster documented in the year-end recap: [`2026-12-28` §3](../2026-12-28/02-new-emerging.md) (Agent-SRE primitives) · [`2026-12-21` §1](../2026-12-21/02-new-emerging.md) (Irregular $200M at $1.5B) · [`2026-12-02` §1](../2026-12-02/02-new-emerging.md#1-mercor-750m) (Mercor $20B).

**The stack, priced from year-end:**

| Layer | Best-known comp | Priced valuation | What it sells |
|---|---|---:|---|
| **Eval** | Mercor | ~$20B | Post-deployment quality scoring; "did the agent actually do the job" |
| **Security / red-team** | Irregular | ~$1.5B | Pre-deployment attack surface tests; adversarial probes |
| **Observability** | Baseten ($3B round) + Braintrust + Langfuse | $3B–$30B | Traces, prompt versioning, replay harness |
| **Control-testing** | Petual ($25M Series A, ICONIQ) | ~$200M range | Continuous conformance checks against a published spec (Constitution v2) |

**The pattern.** Every F500 Claude / GPT / Gemini deployment in 2027 needs one vendor from each row. Startups that claim to sell the whole stack (Arize, LangSmith, some Braintrust positioning) have to choose: be the best at one row, or build the integrator. **Integrator play is where the acquisition multiple lives** — expect one $5B+ roll-up announcement in H1 2027.

**Why it matters — three lenses.**

- **Job.** **"Agent-SRE" is now a job title hiring managers recognize.** If you're writing your CS-grad resume this week, replace "ML Engineer (intern, DevOps-adjacent)" with **"Agent-SRE — eval harnesses, red-team probes, observability pipelines, Constitution-v2 conformance testing."** The keyword stack clears Q1 filters at all four comp companies plus every Big-4 AI practice.
- **Startup.** **The control-testing row is the one still open for a founder with no brand.** Eval (Mercor) and security (Irregular) and observability (Baseten + incumbents) are priced; control-testing is newest and least saturated. A **200-line MVP that takes a published constitution + a 20-probe eval set + continuous runs against an agent endpoint** is the YC-W27 fundable artifact.
- **Insight.** **The SRE metaphor will carry weight in 2027 the way the DevOps metaphor carried 2015–2018.** Every story that can be told as "agents need eval + security + observability + control" can be funded as a platform; every story that can't, can't. Index your portfolio language against this frame this week.

→ Cross-link: [`2026-12-28` §3](../2026-12-28/02-new-emerging.md) · [`2026-12-26` Agent-middleware Dec funding wave](../2026-12-26/02-new-emerging.md). Next update: **first $5B+ agent-SRE roll-up announcement or first Palantir-scale enterprise integrator play.**

---

## 2. Chinese open-weight audio owns the specialty long tail {#2-chinese-audio-long-tail}

**What happened.** The year-end recap flagged **Qwen-Audio-4** at #1 on Artificial Analysis Speech Arena (TTS) and **Meta Stem Fission (MIT) topping Logic Pro + Demucs on MUSDB18-HQ** ([`2026-12-31` §6–7](../2026-12-31/00-tldr.md)). Together with 2026 Q3–Q4 **Qwen-Audio-3 (ASR lead)**, **CosyVoice-2 (multilingual TTS)**, **DeepSeek-Speech (low-latency TTS)**, this is a five-model sweep of the speech specialty bucket by Chinese labs and open-weight releases.

**Why this matters for the US closed-weight stack.** OpenAI's Voice Mode, Anthropic's voice I/O, and Google's Duplex 1 are still **intelligence-frontier** audio models — they compete on *reasoning across audio*, not on pure audio quality. But **when the task is pure audio I/O** (TTS, ASR, stem separation, noise suppression), the frontier has ceded the ground to open weights. Expect US closed-weight providers to **either wrap an open-weight audio backend into their voice stack, or stop competing on the audio-quality axis entirely** in H1 2027.

**The wedges still open for a solo builder.**
- **Rights-management layer** over Stem Fission outputs — because the model is MIT but the resulting stems carry the original track's copyright.
- **Mobile-app-grade integration** of Qwen-Audio-4 into a Whisper-replacement SDK — "Whisper was 2022, Qwen-Audio-4 is 2027."
- **Cross-lingual TTS** clone-of-voice in Cantonese / Vietnamese / Tagalog / Thai — markets the US closed-weight providers don't prioritize.

**Why it matters — three lenses.**

- **Job.** **Audio AI as an employable specialty has fragmented — the "I do AI voice" resume line is now too broad.** Replace it with one of: *"real-time ASR pipelines (Qwen-Audio-4 + DeepSeek-Speech fallback)"*, *"stem-separation + rights routing on Meta Stem Fission"*, *"voice-cloning low-latency TTS on CosyVoice-2"*. One specific stack gets you the interview; "AI voice" gets you filtered.
- **Startup.** **Open-weight-audio-wrapped-for-rights-management is a fundable wedge** with no priced comp over $500M yet. Build a SaaS that (a) ingests a master track, (b) runs Stem Fission locally, (c) attaches an audit trail that tracks who used which stem for what, (d) integrates with Splice / BandLab / PatternEd rights APIs. This is a $10M Series A pitch by Q3 2027.
- **Insight.** **The "open weights eat specialties" pattern is now empirical, not just theoretical.** 2024: open weights eat small-LLM chat. 2025: open weights eat vision. 2026: open weights eat audio. 2027 candidate: open weights eat agent planning (watch the Qwen + DeepSeek agent-planning releases in Q1).

→ Cross-link: [`2026-12-31` §6–7](../2026-12-31/00-tldr.md) · [`2026-11-14` Kimi K3/Qwen 3.8 benchmark pressure](../2026-11-14/01-big-lab-moves.md). Next update: **first Chinese open-weight long-context or planning model to take an Arena #1 slot in Q1.**

---

## 3. "Harness on phone" as a shipped consumer product (DSH Go, 86.7K stars) {#3-harness-on-phone}

**What happened.** **DSH Go**, an **AGPL-licensed phone client for DeepSeek Harness + Claude Code + Codex**, crossed **86.7K GitHub stars by year-end** ([`2026-12-31` §9](../2026-12-31/02-new-emerging.md#3-dsh-go)). This is the first consumer-scale evidence that **developers want the full coding-agent harness experience (plan + tool-use + diff + approval) on their phone**, not just a chat UI.

**Why this is the real news.** "ChatGPT on phone" (since 2022) is a chat product. "Claude on iOS" (since 2024) is a chat product. **DSH Go is the first harness product on a phone** — you can approve tool-use from a lock screen, review a diff mid-commute, and trigger a test run on a remote sandbox from your watch. The UX deltas are:
1. **Approval interrupts are the primary interaction**, not messages.
2. **Diff review surfaces adapted for small screens** — Git-worthy minified diff + natural-language summary.
3. **Background-execution state is carried cross-device** — start on desktop, approve on phone, check status on tablet.

**The first-party response to watch.**
- **Anthropic** has "Claude for iOS" but no harness-on-phone integration; plausible Q1 ship is a **Claude Code mobile preview** on TestFlight / Play Store internal.
- **OpenAI** has Codex on web but no mobile harness; plausible Q1 ship is a **Codex iOS app** with approval-via-notification UX.
- **Google** has Gemini Live but no coding-harness focus; less likely to move in Q1.

**Why it matters — three lenses.**

- **Job.** **"Mobile engineer with AI-harness literacy" is about to be a live job category.** If you've shipped one iOS app with a notification-flow UX and one Claude-stack server-side artifact, you're a rare combination in the Q1 market. Tag both on your resume.
- **Startup.** **DSH Go's AGPL license is deliberate — it poisons commercial forks but allows first-party Anthropic/OpenAI adoption.** The wedge for a solo founder: **an MIT-licensed harness-on-phone SDK** that the frontier labs can wrap into their own first-party apps without license conflict. Ship a 500-line TypeScript SDK on React Native by end of January; present to Anthropic's Developer Platform team in Q2.
- **Insight.** **Harness-on-phone is the 2015 "mobile-first" moment for agent UX.** The companies that shipped mobile-first (Slack, Notion, Figma) won 2015–2020; the companies that retrofitted (Trello, Asana, Atlassian) lost the velocity. **The same pattern starts with harness-on-phone in Q1 2027.**

→ Cross-link: [`2026-12-31` §9](../2026-12-31/02-new-emerging.md#3-dsh-go) · [`2026-12-21` Claude Code 2.1.353 Skills over MCP GA](../2026-12-21/03-practical-skills-and-tools.md). Next update: **first first-party mobile harness app from Anthropic, OpenAI, or Google.**
