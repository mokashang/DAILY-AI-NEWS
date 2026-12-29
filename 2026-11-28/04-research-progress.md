# Research Progress — 2026-11-28

Five arXiv threads worth your attention this fortnight. The common pattern: **less "scale harder," more "specify-and-predict harder."** Research is moving toward **understanding training dynamics well enough to manipulate them directly** (write capabilities into weights; predict reward hacking before RL; predict grokking endpoints).

---

## 1. "Don't Train It, Write It" — agent-written capabilities into weights

**arXiv.** `cs.LG`, listed in the Nov 24 digest. Title: **"Don't Train It, Write It: An AI Agent Writes New Capabilities into Language Model Weights."**

**Thesis.** Instead of fine-tuning or RL-tuning to add a capability, the paper proposes an **AI agent that directly edits model weights** to add a new capability. If this generalizes, it reframes capability-addition from a compute-heavy training-run problem into a *programming* problem — an agent that writes weight-deltas the same way it writes code.

**What this would mean, if it holds up:**
- **Capability patching replaces capability training.** Think of weights as a mutable artifact that an agent reasons about and edits, like code. **MCP-shaped tools for "weight-editor" would become a durable interface.**
- **The compute bill for a capability-upgrade drops from "another training run" to "a few agent invocations."** This changes the economics of lab-adjacent startups profoundly.
- **It's not yet replicated.** Treat as a direction to watch — the first reproduction attempts will tell us whether this is a Clever Hans effect or a real method.

**For you, specifically.** If you're thinking about an AI-research-adjacent lane (Mirendil-shape companies, Anthropic Applied AI, OpenAI's research engineering tracks), **know this paper by Monday morning**. It's the most-shared arXiv title in the Nov 24 digest.

**Sources:**
- [ArXiv AI Research Digest 2026-11-24 (ai-radar)](https://github.com/HuggerHustle/ai-radar/issues/315) `[aggregator]`
- [arxiv.org — cs.LG new listings](https://arxiv.org/list/cs.LG/new) `[primary]`

---

## 2. Predicting Reward Hacking of LLM Judges Before RL Training

**arXiv.** `2611.29651`. Title (digest-level): **"Predicting Reward Hacking of LLM Judges Before RL Training."**

**Thesis.** Before you run an expensive RL pass with an LLM-judge in the reward model, **predict which loopholes will be exploited** by the policy — and flag them. The paper claims a method to forecast reward-hacking patterns before training begins.

**Why this matters.**
- **RL-from-LLM-judge is now a standard technique**, but reward-hacking (exploit the judge rather than the task) is a universal failure mode. A pre-training *prediction* of which exploits a policy will discover is a deployment-grade safety primitive.
- **For an eval-design career lane:** this paper's method is a natural companion to LangSmith / Promptfoo flows. **Building an eval that catches the top 5 predicted reward-hacks** on your use case is a résumé-visible artifact.

**For you.** This is a direct skill for a safety-adjacent FDE role. Anthropic / OpenAI / DeepMind / Scale red-team teams are the hiring pool. Read the paper and write up one applied extension — "I predicted the top-5 exploits for a customer-service-agent RL training loop and ran an eval that catches them."

**Sources:**
- [ArXiv AI Research Digest 2026-11-24 (agents-radar)](https://github.com/leisure3318/agents-radar/issues/3381) `[aggregator]`

---

## 3. Grokking as a Subspace Search — Computing the Destination Before Training

**arXiv digest.** Title: **"Grokking as a Subspace Search: Computing the Destination Before Training."**

**Thesis.** The grokking phenomenon (where a model suddenly generalizes long after it has memorized) is reframed as **a search over low-dimensional subspaces**. If you can **compute the endpoint subspace before training starts**, you can skip grokking entirely — jump to the generalized solution.

**Why this matters.**
- **Grokking has haunted interpretability since 2022.** Reframing it as a subspace-search problem puts it in the same mathematical family as *neural collapse* and *loss-landscape geometry* — i.e., something you can reason about at the linear-algebra level rather than as a mystical phase transition.
- **Practical implication:** training-time savings could be substantial on tasks with a known grokking profile. More importantly, the method provides **a predictive signal** about which tasks will grok — which is valuable for curriculum design and compute allocation.
- **For CS grads with a math background:** this is the kind of paper that reads like linear algebra + opt theory and rewards careful study. Anthropic and DeepMind interpretability teams love candidates who can speak this language.

**Sources:**
- [ArXiv Digest — Chinese-language mirror](https://github.com/Chestnuts-Sisyphus/gittok/issues/2094) `[aggregator]`

---

## 4. TowerBridge — Weight-Space Programming for CLIP-style modality gap

**Thesis.** The **modality gap** in CLIP-style dual encoders — image embeddings and text embeddings live in slightly different parts of the embedding space, even after joint training — gets a new treatment: **programming the weight-space directly** to narrow the gap, in a way that generalizes beyond a specific contrastive loss.

**Why this matters.**
- **Modality gap is a known bottleneck** for any multimodal retrieval system. Narrowing it improves zero-shot classification, caption generation, image-to-text retrieval.
- **Intersects with #1 above** (writing capabilities into weights) — TowerBridge is another example of the "program the weights, don't train them" family. Suggests a broader shift in how researchers think about model internals.
- **For you.** If you're building a multimodal application (image-generation, PDF-RAG, visual QA), this is worth a scan before Monday. Specifically relevant to anyone touching Isomorphic (multimodal protein + mol-structure embeddings), Runway (video+action VLAs), or vertical healthcare / legal document platforms.

**Sources:**
- [ArXiv AI Research Digest 2026-11-24 (news-radar)](https://github.com/datnguyenquy94/news-radar/issues/1187) `[aggregator]`

---

## 5. ComplexIF — multi-turn instruction-following benchmark

**Thesis.** A new benchmark for **multi-turn instruction following**, with specific attention to constraint compounding across turns (e.g., "do X, but not Y, and remember Z from turn 3"). Models that can "follow step-by-step" on single-turn benchmarks fall off on compound-constraint multi-turn.

**Why this matters.**
- **Multi-turn is the agentic-era benchmark gap.** Most published benchmarks are single-turn or single-task. Real agents accumulate constraints over tens of turns.
- **Read-through.** Expect labs to tune for ComplexIF-style tasks over the next six months. If an agent model's benchmarks suddenly spike on "multi-turn" without explaining how, suspect ComplexIF saturation.
- **For eval designers:** the benchmark is a drop-in dataset for stress-testing your own agent before deployment. Essential companion to LangSmith / Promptfoo flows for anyone shipping an agent to production.

**Sources:**
- [ArXiv AI Research Digest 2026-11-24 (ai-radar)](https://github.com/HuggerHustle/ai-radar/issues/315) `[aggregator]`

---

## Also noted

**OpenAI reports Astra meets "High" AI Self-Improvement.** See [`01` §2](./01-big-lab-moves.md#2-gpt-62-astra-sol). First publicly-shipped High-tier Self-Improvement model. The Preparedness Framework documentation should be available on `openai.com/safety` when published — read it when it lands.

**arXiv 2611.29651 / 2611.05450 / 2611.01231 range** holds the Nov 2026 cluster for RL + memory + agent-framework papers. Scan a few.

---

## How to read this material efficiently

**30-minute protocol.**
1. Read **title + abstract + Figure 1** of each paper above (10 min).
2. For papers #1 and #2, read Section 1 + Experiments table (10 min).
3. Write one tweet-length summary per paper in your notes. Specifically: **"What would change in my work if this is true?"** (10 min).

**Weekend protocol (longer).**
- Pick one paper (I'd pick #1 — "Don't Train It, Write It" — for highest career leverage).
- Reproduce the simplest experiment described in the paper on a toy model (nanoGPT or similar).
- Write a 300-word explainer with the reproduction result and publish it.
- **This replaces a research-interview "tell me about a paper you've read recently" answer with a *demonstrated* paper understanding.**

---

## Lens roll-up

**Job lens.** Research-engineer-adjacent roles ask one of: (a) "what paper excited you in the last month?", (b) "which direction do you think is next?". The five above span the answers: write-not-train (capability patching), predict-before-train (safety eval), subspace-search (interp theory), weight-space multimodal programming (production ML), multi-turn eval (agent benchmarks).

**Startup lens.** If #1 generalizes, it compresses the compute moat for frontier labs considerably — expect follow-on startups (Mirendil-shape) building explicit "weight-editor agent" tools in Q1-Q2 2027.

**Insight lens.** 2024 was scale. 2025 was agents. **2026 Q4 is interpretability-informed capability engineering.** The lab that figures out how to *write* a capability into weights at lab-grade quality wins 2027.
