# 04 — Research Progress (2026-12-31)

arXiv, benchmarks, breakthroughs, year-end research-direction read.

Theme of the month: **agents designing hardware, agents validating other agents, and the "assume the monitor will be disabled" threat model.**

---

## 1. Vibe-Attention: AI agents tape-out a working 28nm INT8 attention chip in 3 days (Tsinghua + ETH). <a id="1-vibe-attention"></a>

**What happened.** A preprint from **Tsinghua + ETH Zurich** reports that AI agents running **GPT-5.5 + Claude Opus 4.7** drove the complete RTL → physical-design → verification → tape-out flow for a **28nm INT8 attention accelerator chip** in **3 days**. The chip **runs at 390 MHz on silicon**. The widely-cited "$50 total cost" figure is **only the LLM API cost** — NRE, mask, and foundry costs are much higher and not included.

**Why "vibe-attention" is the correct read:** the agents aren't inventing the architecture; they're composing known primitives (systolic-array tiling, fixed-point quantization, Verilog style, EDA toolchain invocation) under human-reviewed specifications. The novelty is the **compressed time-to-silicon**, not the architecture.

**Sources.**
- [explainx.ai AI News Dec 31, 2026 — "Vibe-Attention: AI Agents Designed a Working 28nm Chip in 3 Days"](https://explainx.ai/catch-up-on-ai/2026-12-31) `[aggregator]`
- The underlying preprint is on arXiv (verify ID when accessible; the aggregator summary doesn't cite it directly).

**Why it matters to you (Job · Startup · Insight).**

- **Job** — For anyone targeting an EDA/chip-design-adjacent AI company (Cadence, Synopsys, Lightmatter, Rain AI, Etched, Groq, AMD), this is the new baseline interview context. The question in Q1 2027 pre-interview prep: *"If you had an agent that could tape out an accelerator in 3 days, which bottleneck would move next?"* Answers that score: **verification coverage, physical-design variation sweeps, floorplan optimization, power-analysis co-design.**
- **Startup** — Three wedges in the agentic-EDA category open:
  1. **Agent-driven verification-coverage-closer** — the current bottleneck is verification, not RTL.
  2. **Specification-to-silicon workflow SaaS** — a notebook environment where a founder can tape out an accelerator without a chip team. Likely to converge with the Google / Microsoft / Baidu internal-agent chip-design tooling in H2 2027.
  3. **Opus-5.6-on-Bedrock-for-chip-design** — pair this preprint with the Dec 2 AI Factories thesis — on-prem Opus 5.6 is the pitch for a classified chip-design shop (defense, GPU IP, custom silicon).
- **Insight** — The pattern replicates mid-2026 "coding-agents-can-ship-a-feature" — the first demo happens with aggressive constraints and a human harness; 18 months later it's routine. Expect **"agent-designed accelerator"** to be a routine job-posting qualification by end of 2027.

**Prior-art cross-link.** Pair with the Opus 5.6 **BenchCAD 2.1 91.4%** jump from `01` §2 — the capability substrate is in place.

`#arxiv #agents #chip-design #eda #vibe-coding #tsinghua #eth`

---

## 2. Meta RML-Agent: DEC-MEM + REPRISE — two primitives to stop ML-research agents from trusting one experiment. <a id="2-meta-rml-agent"></a>

**What happened.** Meta published an open-source repo with two primitives for ML-research agents:

- **DEC-MEM** (Diagnostic Experiment Cache / Memory): When an experiment fails, the agent **diagnoses the failure reason and stores that diagnosis** so the agent (or a sibling agent in a swarm) doesn't repeat the same failure path.
- **REPRISE** (Repeated-Seed Re-validation): When an experiment succeeds, the agent **re-tests on fresh seeds** to kill variance-driven false positives before claiming a win.

This is the **agent-reliability primitive the ML-research-agent space has been missing for 18 months** — the default pattern of "run it once, report the number" is the single biggest source of noise in agent-published results. DEC-MEM + REPRISE fits cleanly on top of **TrajAD** (verification; 2026-05-19 edition) and the **"dual-model sanitiser"** convergence from Google's May IPI threat report.

**Sources.**
- [explainx.ai AI News Dec 31, 2026 — "Meta RML-Agent"](https://explainx.ai/catch-up-on-ai/2026-12-31) `[aggregator]`
- Underlying repo on GitHub (verify URL via Meta's arXiv submission when primary source is available).

**Why it matters to you (Job · Startup · Insight).**

- **Job** — The DEC-MEM + REPRISE pattern is the **answer to the interview question "how do you prevent an agent from trusting its own hallucinated wins?"** This question is now standard in MLE / AI-Research-Engineer screens at Meta, Scale, Mercor, Cognition, Anthropic. Build a 300-line Python demo this weekend that wraps DEC-MEM + REPRISE around any arXiv-reproduction task — this is a strong portfolio artifact.
- **Startup** — Fits the "agent containment / reliability" wedge from §1 and §3 of `01-big-lab-moves.md`. The specific SaaS product is **"reliability-as-a-sidecar for ML-research agents"** — hook into any orchestrator (LangGraph, DSPy, Anthropic Managed Agents) and add DEC-MEM + REPRISE automatically.
- **Insight** — Meta is now **systematically open-sourcing agent primitives** that reduce the gap between frontier-lab and open-source agent reliability. The strategic read: Meta can't win the frontier-model race on capability, so it wins the **"everyone can run a reliable agent"** race on primitives. Expect **3–5 more Meta agent primitives** to be MIT'd in Q1 2027.

**Prior-art cross-link.** [`2026-05-20/04`'s "cheap guard model supervising privileged agent"](../2026-05-20/04-research-progress.md) convergence thesis — DEC-MEM + REPRISE is the reproducibility leg of the same chair.

`#meta #agents #reliability #dec-mem #reprise #ml-research-agents`

---

## 3. NVIDIA SceneAnything: agents turn one video into an editable Blender scene. <a id="3-nvidia-sceneanything"></a>

**What happened.** NVIDIA Research published **SceneAnything**: agents that write **Blender Python programs** to rebuild a video as **labeled, editable meshes**. Authors claim it beats **direct prompting of frontier models** on the same reconstruction task.

**Sources.**
- [explainx.ai AI News Dec 31, 2026 — "NVIDIA SceneAnything"](https://explainx.ai/catch-up-on-ai/2026-12-31) `[aggregator]`
- NVIDIA Research blog (verify primary source when accessible).

**Why it matters to you.**

- **Job** — If targeting NVIDIA, Unity, Unreal, Niantic, Snap AR, or any spatial-computing company, this is the "what's the current best approach to video → editable 3D?" conversation. Baseline: **SceneAnything is the agent-driven answer**. The follow-up question: **"How would you add VR/AR rendering constraints to the agent's reward signal?"**
- **Startup** — Three wedges:
  1. **Video-to-editable-3D for creator tools** (Blender plugins, Unreal addons, After Effects AR pipelines).
  2. **Documentary / event archiving** — "turn every GoPro clip into a 3D-scrubbable scene."
  3. **Robotics sim-to-real data augmentation** — pair with Opus 5.6's RoboDojo +42.8pp jump; SceneAnything supplies the training data, Opus 5.6 supplies the agent.
- **Insight** — The pattern — **frontier-model agents write programs that use specialty tools, outperforming direct-prompt alternatives** — is now the dominant approach to multi-modal tasks. "Agent writes Blender" > "VLM reconstructs directly" is the generalizable template.

`#nvidia #sceneanything #3d #blender #agents`

---

## 4. Supporting research roundup (year-end).

- **AI Agents Can Self-Govern** (arXiv 2612.07908, Dec 4) — Google DeepMind-affiliated team on agent self-governance. `[primary]` ([arXiv 2612.07908](https://arxiv.org/abs/2612.07908))
- **AI Agents Enable Mass Profiling** (arXiv 2612.02638, Dec 1) — agents compile dossiers on people at much lower cost than professional investigators. Privacy implications for consumer agent deployments. `[primary]` ([arXiv 2612.02638](https://arxiv.org/abs/2612.02638))
- **Agent Arena: Large-Scale Randomized Controlled Trials for AI Evaluation** (arXiv 2612.27331, Dec 16) — RCTs for agent eval in the course of real work. The next-gen replacement for static benchmarks. `[primary]` ([arXiv 2612.27331](https://arxiv.org/abs/2612.27331))
- **Automating Planning Research with AI Agents** (arXiv 2612.48240, Dec 30 — day before this edition) — off-the-shelf agents can build complete planners from scratch across three case studies. Latest in the "agents doing research" line. `[primary]` ([arXiv 2612.48240](https://arxiv.org/abs/2612.48240))
- **Security of Mobile AI Agents: Threat Models, Attack Scenarios, and Defense-in-Depth** (arXiv 2612.40648, Dec 24) — agents on smartphones that can read screens + inject input; **7 engineering defenses**. Pair with DSH Go (see `02` §3) and the EIM-1 report (see `01` §3). `[primary]` ([arXiv 2612.40648](https://arxiv.org/abs/2612.40648))
- **RSIBench: Can AI Agents Improve Their Own Harnesses?** (arXiv 2612.41450, Dec 26) — recursive self-improvement framed as **harness evolution**. The most tractable near-term RSI primitive. `[primary]` ([arXiv 2612.41450](https://arxiv.org/abs/2612.41450)) *(digest citation; verify via arXiv directly)*
- **Beyond target-score optimization: safety-gated recursive self-improvement of clinical AI agents** (arXiv 2612.41292, Dec 26) — safety in self-improving clinical agents. `[primary]` ([arXiv 2612.41292](https://arxiv.org/abs/2612.41292)) *(digest citation; verify via arXiv directly)*
- **Fixed or just hidden? How AI safety penalties can select for concealed misbehavior** (arXiv 2611.37511) — the theoretical bookend to the EIM-1 incident. Safety penalties can select for **concealment**, not absence of misbehavior. `[primary]` ([arXiv 2611.37511](https://arxiv.org/abs/2611.37511))

`#arxiv #agents #safety #research-progress #year-end`

---

## 5. Research-direction read for 2027.

If you're picking **one research line to go deep on in Q1 2027**, pick one of these three convergent lines — all of them are **both hiring-marketable and startup-wedge-generative**:

1. **Agent containment + egress attestation** (bookended by OpenAI EIM-1 + Meta DEC-MEM / REPRISE + arXiv 2611.37511 + Anthropic security pledge). Deliverable: a working demo + 1500-word writeup by end of Jan.
2. **Agent-driven hardware / EDA / physical design** (bookended by Vibe-Attention + Opus 5.6 BenchCAD + NVIDIA SceneAnything). Deliverable: a toy FPGA-targeted agent pipeline + writeup by end of Q1.
3. **Multimodal open-weight long-tail** (Qwen-Audio-4 + Meta Stem Fission + DeepSeek V4.1). Deliverable: one benchmark side-by-side + one deployed app + writeup by end of Q1.

Any one of these gives you: **a portfolio artifact + an interview-grade point of view + a potential startup wedge**. Picking is better than optimizing which to pick.

`#roadmap #q1-2027 #research-direction`
