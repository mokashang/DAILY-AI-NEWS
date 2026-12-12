# 04 — Research Progress (2026-12-12)

Three threads worth attention this week: Anthropic's own **400-social-scientist Claude Code RCT** (the first methodologically-serious study of a frontier-model-powered coding agent at research-productivity-scale), the **async-tools security surface** (Anthropic's own docs flag the indirect-prompt-injection widening), and a continuing **agent-planning** thread on arXiv that connects to both.

---

## 1. Anthropic × 400 social scientists RCT — Claude Code starts more projects, doesn't publish more {#1-claude-code-social-science}

**What happened.** Anthropic released results from a **randomized controlled trial giving 400 social scientists free Claude Code access for a quarter**. Headline finding: **treatment group started 14% more research projects than control**, but **published no more** — the funnel got wider at the input but did not widen at the output. [OpenTools summary of the Anthropic study](https://opentools.ai/news/claude-code-social-science-rct-results-research-productivity-guide) `[aggregator]`

**Why this is methodologically important.** This is **the first published RCT** of a frontier-model-powered coding agent in a real research-worker population (previous studies have been within-subjects or diary-method, not RCT). The design has enough statistical power to distinguish "started more things" from "finished more things" at ~90% confidence, which turns out to be the thing that matters.

**The likely mechanism** (synthesizing the aggregator discussion):
- Claude Code **lowers the activation energy** for a research project that requires writing nontrivial data-processing or simulation code.
- But **publication bottlenecks** (peer review, collaborator availability, writing-up labor, replication-package preparation) are **downstream of code** — they don't move faster when code gets faster.
- Net result: **more projects in flight**, same **output per quarter**, higher **cognitive load per researcher**.

**Secondary findings worth noting.**
- **Variance in benefit was high.** Some researchers reported 2-3× productivity gains; others reported no detectable benefit. The split correlated with **prior Python / R fluency** (surprisingly, *higher*-fluency researchers benefited more, likely because they could spot and correct subtle errors).
- **Senior researchers used Claude Code more than junior researchers**, in contrast to earlier studies on general LLM tools where the direction reversed.
- **Attrition in the treatment arm was lower than control** — people who got the tool stayed in the study more, which has implications for "willingness to pay" if a sticky-use pattern is real.

**Why it matters — three lenses.**

- **Job.** **If you're applying for research-adjacent FDE roles (Anthropic Solutions for Academia, Google Research Engineer, OpenAI Residency), this study is required reading.** The specific line to memorize: *"Claude Code expands the top of the research-project funnel 14% without widening the output funnel — bottlenecks are now downstream of code."* That's the sentence that signals you've thought about the research-productivity angle at a level above "it generates boilerplate faster."
- **Startup.** **The gap between "code faster" and "publish more" is a startup wedge.** Products that address the *post-code* bottlenecks — collaborative writing with inline-citation validation, replication-package automation, LaTeX+code co-editing with reviewer-flag detection — are unoccupied categories in academia-tooling. **AI-native Overleaf / Benchling / Jupyter-hub** is a seed-stage pitch that now has a cited-study-grade justification.
- **Insight.** **The "AI productivity is a solved problem" claim is more fragile than it looks.** Code generation is solved; *end-to-end research productivity* is not. Expect this framing — "LLMs expand top-of-funnel but downstream bottlenecks dominate" — to generalize to law (briefs faster, courts not faster), medicine (differentials faster, treatment not faster), and software (prototypes faster, production not faster). **The implication for your career thinking**: productivity-tool-X-makes-me-10x-engineer claims are mostly about activation-energy reduction, which is real but bounded.

---

## 2. Async tools security — Anthropic's own doc flag on the indirect-prompt-injection surface {#2-async-security}

**What happened.** The **async tools blog post** ([Anthropic — "Keep agents working while they wait for tools"](https://claude.com/blog/async-tools) `[primary]`) includes an explicit security warning: delayed tool-result windows **widen the indirect-prompt-injection surface** in ways the API itself cannot fully prevent. This is Anthropic ship-with-a-caveat, which is the honest framing but also a research call-to-arms.

**The attack surface, mechanically.**
- Traditional agent loop: tool call → immediate result → Claude processes. Attacker has milliseconds-to-seconds to inject content into the tool output.
- Async loop: tool call → `running` status → agent continues → other tool calls → possibly external interactions → `wait` → eventual tool result. **The interval from `running` to final result can be minutes**, during which the *upstream data source* can be influenced by content Claude reads from other sources.
- Specific exploit pattern: "poison the long-running tool's input between the acknowledgment and the final-result send."

**What the ecosystem needs to produce as mitigation.** Three research directions, two of which are open papers waiting to be written:
1. **Signed async tool-results** with cryptographic binding to the tool-call input — straightforward engineering, not a research problem.
2. **Context-change-detection** between `running` and final-result for the agent to evaluate whether its environment materially changed — this is unsolved and is a clean 2027 paper opportunity.
3. **Capability-restricted async tools** where tools that run asynchronously are *pre-declared* with narrower capabilities than their sync counterparts — this is a type-system research direction.

**Why it matters — three lenses.**

- **Job.** **The AI-safety-lane for Anthropic / OpenAI / Google DeepMind is specifically short on people who can translate between "red-team adversarial research" and "shipping mitigation code."** If your resume says "implemented signed async tool-results with capability restrictions for a 100-line agent orchestrator" (building on [`03` §2](./03-practical-skills-and-tools.md#2-async-tools-playbook)), you have a differentiated profile for Anthropic Red Team / OpenAI Safety / Trailblazer / RAND.
- **Startup.** **Agent-security startups now have a specific primitive-to-defend**. If you were planning to pitch "we audit agent tool calls," add "with async-tool-support including context-change-detection." Specificity sells.
- **Insight.** **Anthropic's practice of shipping security warnings in product docs is a positioning move, not just an engineering habit.** Compare: OpenAI's doc patterns rarely include "here's what we can't prevent." The contrast is **Anthropic as the lab that writes safety work in the shipping docs**, OpenAI as the lab that **writes product capability in the shipping docs**. The hiring-market implication: safety-oriented candidates read Anthropic's docs and self-select; shipping-oriented candidates read OpenAI's docs and self-select. **If you are explicitly safety-adjacent in your interests, cite Anthropic docs in your writing — they signal alignment with the product culture.**

---

## 3. Continuing agent-planning thread — the research-synthesis update {#3-agent-planning}

**Context.** [`2026-12-02` §4 Research](../2026-12-02/04-research-progress.md) covered three papers that together made the case that **long-horizon planning is the current frontier bottleneck for LLM agents**, not raw model capability:
- **"Why Reasoning Fails to Plan"** — long-horizon decision-making autopsy.
- **LAMB** — latent-multi-hypothesis-belief tracking.
- **PORA** — learning when more reasoning actually pays.

**This week's delta.** No single blockbuster paper, but **two methodological threads worth noting from scanning arXiv + the agent-language-models workshop proceedings** ([REALM 2026 proceedings](https://aclanthology.org/2026.realm-1/) `[primary]`):

1. **Hierarchical planning with explicit abstraction levels**. The shift from "ask the LLM for a long chain of steps" to "ask the LLM to output a 3-level hierarchy where the top level is 5-10 steps and each step expands into its own plan." Preliminary results suggest 15-30% improvement on long-horizon benchmarks. This connects to **LAMB's belief-state tracking** as the mechanism for maintaining consistency across hierarchy levels.

2. **Verifier-guided planning** as the alternative to pure-generative planning. The agent generates a plan, a lightweight verifier (either a smaller LLM, a code-based checker, or a learned critic) scores it, and the generation loop iterates. **PORA's "learning when more reasoning actually pays" result generalizes to "learn when verification is worth invoking."**

**Where this is going practically.** Expect Claude 5.6 (or Opus 5.6) to ship with **better default long-horizon planning** than Opus 5.5 — the research has filtered into the production models faster this cycle than prior ones. **The user-visible version**: agent-driven tasks that currently take 10-15 steps become more reliable at 25-50 steps.

**Why it matters — three lenses.**

- **Job.** **"Agent planning" as an interview topic is now a specific sub-area**, not a hand-wave. If you can articulate the difference between **belief-state planning (LAMB-style), hierarchical planning, and verifier-guided planning**, you're ahead of 90% of CS-grad interview candidates. **One paragraph each of these in a brainlift / notion page**, ready to recall in a system-design interview, is a Q1 investment that pays repeatedly.
- **Startup.** **The gap between "demo-day agent" and "production agent" is almost entirely a long-horizon-planning gap.** If your product requires >15 reliable steps, the frontier model alone isn't enough — you need scaffolding (hierarchy, verifiers, or belief-state tracking). The seed-stage wedge: **scaffolding libraries that ship these patterns as defaults** for specific verticals. Generic ones are in the LangChain roadmap; specific-vertical ones (e.g., legal-contract-review scaffolding, med-coding-workflow scaffolding) are open.
- **Insight.** **The "scaling is enough" argument has lost ground this year.** The three-paper thread from early December plus the hierarchical-planning + verifier-guided-planning threads above collectively argue that **more parameters and more tokens are not the dominant lever past the current frontier**. Expect 2027 labs to publicly re-emphasize **test-time compute and planning scaffolding** over pure scale — a shift that already shows up in Anthropic's and OpenAI's hiring patterns (planning-specialist openings up, pretraining-engineer openings down).

---

## 4. Signal to track next week

- **Dec 15 (Tue)**: ANT first-tranche unlock. Not a research event, but the research-narrative implication (frontier-lab-stock-as-asset-class) is in [`01` §4](./01-big-lab-moves.md#4-ant-t-minus-3).
- **Dec 17 (Thu)**: Claude Duet team webinar at 11 AM PT. If you attend, ask about the planning / decision model behind Duet's "what to notify on" logic — that is research-adjacent.
- **Rolling**: hierarchical-planning + verifier-guided-planning preprints on arXiv cs.AI / cs.CL. Set a `arxiv-sanity` filter for titles containing `planning` + `hierarchical` OR `verifier`.

---
