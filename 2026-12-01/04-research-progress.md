# 04 — Research Progress (2026-12-01)

Papers, benchmarks, and empirical findings worth paying attention to. **Themes:** agentic RL is maturing from tokens-level to decision-plane; LLMs are starting to contribute meaningfully to humanities / primary-source research; the "multi-turn RL for agents" wave has the first critical analysis paper warning about brittleness.

---

## 1. ChatGPT 6.2 Astra attributes an anonymous 1808 sketchbook — the first notable LLM primary-source research result {#1-chatgpt-62-primary-source}

**What happened.** On **Nov 30**, TechCrunch reported that a historian with early access to **OpenAI's ChatGPT 6.2 Astra** used it to identify the likely author of an **anonymous 1808 sketchbook** from the Canadian fur-trade era in ~20 minutes. The historian was asking questions about primary sources — the model made connections across period-specific writing conventions, trade-post records, and visual-style motifs that would have taken a human expert weeks. [TechCrunch — "OpenAI's latest model cracked a historical mystery. That's a warning for the future."](https://techcrunch.com/2026/11/30/openais-latest-model-cracked-a-historical-mystery-thats-a-warning-for-the-future) `[secondary]`

**Why this matters as research.** This is the **first widely-reported case of a frontier LLM contributing meaningfully to primary-source historical attribution**. Prior "LLM in the humanities" work was limited to (a) text summarization, (b) translation, (c) stylometric analysis with pre-trained classifiers. This case is different because:

- The model was reasoning across **three different modalities of evidence** (text content, writing-style conventions, historical metadata).
- The attribution was **novel** — not reciting a known answer but producing one.
- The validation path (cross-referencing with existing fur-trade-era archives) was **auditable by a human expert**.

**Caveat.** TechCrunch's article is anecdotal; there's no peer-reviewed paper yet. The historian's methodology, the model's actual prompts, and the ground-truth verification are not public. Treat this as a **high-confidence single data point**, not a benchmark result.

**Implication: "LLM research assistant for the humanities" is now a defensible startup wedge.** Research universities, archival institutions (national archives, presidential libraries, university special collections), and documentary production houses are all plausible customers. The product: upload a set of primary-source documents; the LLM produces attribution hypotheses + cross-references + confidence scores + source citations. **Pricing anchor: an archival-research specialist bills ~$150–$300/hour.**

**Three lenses:**

- **Job.** **"AI for humanities researchers" is a hiring lane that didn't exist 6 months ago.** Candidates: digital-humanities centers at large research universities, specialized AI-for-archives startups emerging in 2027. Compensation will be lower than frontier-lab FDE but higher than academic postdoc — expect $120K–$180K base for a CS-grad-with-humanities-adjacency hire.
- **Startup.** The wedge above is credible. Minimum viable: pick one well-defined archival domain (US Civil War letters, 19th-c. shipping manifests, pre-WW2 Chinese photography archives), build a vertical LLM-powered research assistant on GPT-6.2 Astra's API, sell to the top 10 institutions that hold the primary sources. Price $5K–$20K/year/institution. Not venture-scale, but a credible solo founder path.
- **Insight.** **Primary-source research is a reasoning benchmark** — the task requires integrating three evidence modalities over a vast prior-knowledge space. The result is a **tangible qualitative signal of frontier-model progress** that benchmarks like MMLU or HLE don't capture.

---

## 2. RLiD: Reinforcement Learning in the Decision Plane — 99.3% on ALFWorld at 12.7 H100-hours {#2-rlid}

**arXiv:** [2611.02455 — "RLiD: Reinforcement Learning in the Decision Plane for Language Agents and LLMs"](https://arxiv.org/abs/2611.02455) · submitted Nov 2, 2026.

**Core claim.** Instead of applying RL at the **token level** (the standard approach — PPO / DPO / GRPO over LLM outputs), RLiD optimizes directly at the **decision plane**: the probabilities of executable actions, with the LLM policy distilled from the result. On the **ALFWorld** benchmark (embodied language-agent tasks):

- **RLiD: 99.3% success in 12.7 H100 GPU-hours.**
- **Token-level RL (same base LLM): 86.6% success in 17.3 H100 GPU-hours.**

That's **~13 percentage points of task success improvement with ~27% less compute**.

**Why the result is interesting.** Token-level RL has a well-known credit-assignment problem for agent tasks: the final outcome (task success or failure) depends on a long sequence of multi-token decisions, and backprop struggles to attribute reward correctly. Decision-plane RL skips the problem by optimizing over the executable-action probability space directly, then uses distillation to push the optimized policy back into the LLM.

**Where this fits in the literature.**

- **SIRI (arXiv [2606.02355](https://arxiv.org/abs/2606.02355), revised Nov 16):** "Self-Internalizing Reinforcement Learning with Intrinsic Skills" — agents discover and internalize reusable skills during training, without needing external skill generators at inference. Complementary to RLiD: SIRI is about the *skill* representation; RLiD is about the *action-level optimization*.
- **RWML (arXiv [2602.05842](https://arxiv.org/abs/2602.05842), v3 revised Nov 1):** "Reinforcement World Model Learning for LLM-based Agents" — self-supervised world-model learning for LLM agents. Original paper from February; v3 is a refinement, not a new result.
- **DeltaTTG (arXiv [2610.17666](https://arxiv.org/pdf/2610.17666)):** "Training Multi-Turn Agents with a Token-to-Go Progress Meter" — multi-turn agent training with explicit progress signals.

**Three lenses:**

- **Job.** **RL for agents is still an open lab-research problem** — the paper is submitted but not yet peer-reviewed, and the benchmark is one task family (ALFWorld). If you're pursuing an RL-flavored MLE/AI-researcher path, **read this paper + SIRI + the critical-analysis paper below** and be able to compare them in an interview. Three papers deep = instant credibility.
- **Startup.** **RLiD's decision-plane approach will likely get productized** — the "fine-tune your agent policy with 10× less compute" pitch writes itself. Watch for an open-source implementation on GitHub; if one doesn't appear by Jan, consider publishing one (even a reproduction is a notable portfolio artifact for an RL-lane job).
- **Insight.** **Agentic RL is where supervised fine-tuning was in 2023** — rapid progress, rough benchmarks, lots of reproducibility questions. The practical implication for builders: **don't fine-tune your own agent with your own RL stack in Q1 2027 unless it's your startup's core moat**; use the frontier labs' RL-tuned agent SKUs (Claude Managed Agents, OpenAI Dots) and focus differentiation elsewhere.

---

## 3. "What Does Multi-Turn RL Really Improve in LLM Agents?" — the critical paper to read with RLiD {#3-multi-turn-rl-critique}

**arXiv:** [2611.06483 — "What Does Multi-Turn Reinforcement Learning Really Improve in LLM Agents?"](https://arxiv.org/pdf/2611.06483) · submitted Nov 4, 2026.

**Core finding.** Multi-turn RL gains are **highly sensitive to interaction constraints** — specifically the number of turns allowed, the tool-call budget, and the structure of the evaluation prompt. **Gains that look like 10%+ absolute improvement in the paper's headline number collapse when the constraints change.** The paper is a careful analysis of what multi-turn RL is actually learning — and often, the answer is "exploiting a specific evaluation setup" rather than "learning robust multi-turn behavior".

**Why this is the paper to read alongside RLiD.** RLiD reports a dramatic ALFWorld result. This paper warns that **ALFWorld results in particular are known to be brittle to evaluation choices**. The combination: **be skeptical of agent-RL papers whose headline number is ALFWorld-driven.**

**Three lenses:**

- **Job.** **Being able to read a benchmark result critically is a hireable skill at every RL lab.** This paper is a template for how to do that. Memorize the three questions it asks: (1) how many turns did the benchmark allow? (2) did the agent get to see error messages between turns? (3) was the evaluation prompt the same at train and test time?
- **Startup.** **If you're building an agent product, "robust to interaction constraints" is a demo-able property** — show your agent working at 1 turn, 5 turns, 20 turns, with and without tool-call errors. That's a direct answer to the concern this paper raises, and it will differentiate your demo from the ones that hand-tune evaluation setups.
- **Insight.** **The "benchmark reproducibility crisis" is coming for agent RL.** Expect multiple high-profile reproducibility failures in the next 6 months. **If you're writing an agent-RL paper or running an eval, report confidence intervals + ablation across interaction constraints by default.**

---

## 4. RL from LLM-Generated (Suboptimal) Demonstrations — the pragmatic pre-training path {#4-rl-from-llm-demos}

**arXiv:** [2611.29732 — "Reinforcement Learning from LLM-Generated (Suboptimal) Demonstrations"](https://arxiv.org/abs/2611.29732) · submitted Nov 22, 2026.

**Core claim.** Even **suboptimal LLM-generated advice** accelerates RL training over unaided baselines. The empirical result: the LLM produces a starting policy that's not great, but *correlated-with-good* — good enough to seed the RL loop much more efficiently than random exploration.

**Why this matters practically.** The classic RL cold-start problem is that random-exploration policies rarely visit informative states. LLMs are already good at producing "plausible-but-not-optimal" policies for most common tasks — using them as the warm-start source cuts sample complexity.

**Compare with:**

- **Need-Aware Multi-Objective RL for Emotionally Intelligent LLM Agents (arXiv [2611.40462](https://arxiv.org/abs/2611.40462), submitted Nov 30):** marked as a NeurIPS 2026 submission. Targets emotional-support dialogue. **Caveat: the arXiv ID and submission dates for this paper look unusual** — verify before citing in a project.
- **Qwen3-VL Technical Report (arXiv [2511.21631](https://arxiv.org/pdf/2511.21631)):** Alibaba's technical report for Qwen 3.8-VL. Primary-source reference if you're serving Chinese open-weight VLMs.

**Three lenses:**

- **Job.** **RL-from-LLM-demos is a cheap, under-appreciated technique** that most ML-engineer candidates haven't heard of. If you're doing an interview prep cycle, this + RLiD + the critique paper form a tight "state of agent-RL in 2026" triangle that's interview-ready.
- **Startup.** **If you're building custom RL for a vertical agent**, the "warm-start with an LLM-generated policy" pattern reduces your training cost by **1–2 orders of magnitude**. Practical implication: a 2-person team can realistically fine-tune a custom agent on a single H100 pod rather than needing a cluster.
- **Insight.** **The LLM itself is becoming infrastructure for its own training.** This is a recursion pattern worth watching — frontier labs are increasingly bootstrapping RL from their own prior-generation models, which creates compounding-advantage dynamics for whoever has the most mature model line.

---

## 5. Also worth skimming — November 2026 arXiv notable items {#5-also-worth-skimming}

- **ATLAS: Discovering Agent Strategies through LLM-Guided Abstraction and Automata Learning** (arXiv [2608.14352](https://arxiv.org/pdf/2608.14352)). Combines LLM-guided abstraction with automata-learning to extract agent strategies from execution traces. Relevant if you're building an agent-debugging tool.
- **Agent-Editing World Model** (arXiv [2609.28416](https://arxiv.org/pdf/2609.28416)): "Rethinking World Modeling for LLM Agents" — a different take on the RWML line. Less-cited but potentially influential.
- **Vision2Code benchmark** (arXiv [2605.11307](https://arxiv.org/pdf/2605.11307)): multi-domain image-to-code generation. Useful reference if you care about where frontier models stand on image-to-code (which is still a weak lane even for Fable 5.2 and GPT-6.1 Sol).
- **J-tau** (arXiv [2610.19638](https://arxiv.org/pdf/2610.19638)): Japanese tool-agent-user interaction benchmark. Interesting for anyone building agents for non-English markets.

---

## 6. Benchmark landscape — where frontier models actually stand (Nov 2026) {#6-benchmark-landscape}

Pulled together from the Artificial Analysis Intelligence Index + vendor cards + the Qwen3-VL technical report:

| Benchmark | Best closed | Kimi K3 (open) | Qwen 3.8 (open) | Muse Spark Open (open, US) |
|---|---|---|---|---|
| **Intelligence Index** | 63 | **60** | 58 | ~52 |
| **DeepSWE (code)** | — | **67.5** | 56.6 | ~50 |
| **GPQA Diamond** | — | **93.5** | 92.6 | — |
| **Terminal-Bench 2.1** | — | ~top | ~top | **trails** |
| **HLE** | — | **top of open** | — | — |

**Reading guide.** The closed frontier retains a **3-point lead on the Intelligence Index** — which translates, roughly, to "closed frontier is still noticeably better for the hardest reasoning tasks". But the **gap has shrunk from ~10 points a year ago to ~3 points now**. If the trend continues, parity is 6–12 months out.

**Caveats:** vendor-reported numbers; Artificial Analysis is an aggregator; closed-frontier isn't named because different closed models top different sub-benchmarks.

---

## Watchlist

- 🆕 **RLiD open-source implementation.** Watch GitHub for an implementation with ALFWorld reproduction scripts; if none appears by Jan, this is a high-leverage reproduction project.
- 🆕 **Peer-reviewed version of the ChatGPT-6.2-Astra humanities result.** A proper writeup from the historian + OpenAI collaboration would be a big methodology paper; watch for it in Q1.
- 🆕 **Agent-RL reproducibility papers.** Expect 2–3 high-profile "tried to reproduce XYZ, couldn't" posts in the next 6 months.
- ➡️ **Chinese open-weight model gap closure.** Track whether Kimi K4 / Qwen 4 shrink the Intelligence-Index gap to the closed frontier.
- ➡️ **Long-Lived Agent Memory benchmark** (prior edition's thread, arXiv 2611.05450). Watch which labs start reporting on it.
- ⬇️ **MMLU-era benchmarks.** MMLU / HellaSwag / Winogrande are deprecated as frontier-comparison tools — they saturate at >95% for all serious models. Move to HLE, GPQA, DeepSWE, Terminal-Bench as your mental anchors.
