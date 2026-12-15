# Awesome Agent Distillation

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![](https://img.shields.io/badge/PRs-Welcome-red)
![](https://img.shields.io/github/last-commit/vipcong816/awesome-agent-distillation?color=green)
![](https://img.shields.io/github/stars/vipcong816/awesome-agent-distillation?style=social)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)

<p align="center"><sub>35 entries · all with summaries · 2026+ only · Updated 2026-12-15</sub></p>

<p align="center"><b>English</b> | <a href="README_CN.md"><b>中文</b></a></p>

The first curated collection of papers and resources on **Agent Distillation** — transferring task-solving competence from a **teacher agent** (e.g., a frontier-LLM agent) to a **student agent** (smaller, open-source, or self-evolving), so that the knowledge persists in the student's **model parameters**, **artifacts** (memory / skills / tools), or **harness** (workflows & execution logic).

> 📌 **Scope**: frontier-focused — only works **first released in 2026 or later** are listed.

*Inspired by [Awesome-Knowledge-Distillation-of-LLMs](https://github.com/Tebmer/Awesome-Knowledge-Distillation-of-LLMs) and [Awesome-LLM-On-Policy-Distillation](https://github.com/nick7nlp/Awesome-LLM-On-Policy-Distillation). Welcome to star ⭐️ this repo to keep track of the updates.*

## 💡 News

- **2026-12-15**: ✍️ Every entry now carries a one-line summary — the list doubles as a reading companion.
- **2026-12-15**: 🔥 Refocused the list on the **2026+ frontier** — removed all pre-2026 works and added the latest 2026 methods (DTDD, HAD, Skill-SD, OPID, SMRC-SD, FutureBridge-OPD, …) and 2026 agentic benchmarks (Gaia2, ComplexMCP, ProEvolve, MCPEvol-Bench, E-Bench).
- **2026-12-15**: 🎉 Initial release of **awesome-agent-distillation**, organized by the model / artifact / harness knowledge-substrate taxonomy of Agent Distillation.

## 📝 Introduction

**Agent Distillation** extends classical knowledge distillation from *model-to-model* transfer to *agent-to-agent* transfer. Instead of only matching a teacher model's outputs, the student agent acquires the teacher's full task-solving behavior — planning, tool use, memory usage, error recovery, and multi-turn interaction with environments — and retains it **persistently** for future episodes. Following the taxonomy of [A Comprehensive Survey of Agent Distillation across Models, Artifacts, and Harnesses](https://arxiv.org/abs/2609.36630), we organize the literature by *where the distilled knowledge lives*:

<div align="center">
  <img src="assets/taxonomy.svg" width="880"><br>
</div>
<br>

**Why Agent Distillation?**

|  Role  |   Description  |   Trend   |
|:--------|:--------:|:--------:|
| **① Efficient Deployment** | Compressing large, expensive teacher agents into small student agents (0.5B–8B) that keep planning & tool-use competence. | Most common |
| **② Capability Transfer** | Distilling closed-source teacher behavior (GPT-4/5, Claude, Gemini agents) into open-source students without access to teacher internals. | Rapidly growing |
| **③ Self-Evolution** | An agent distilling its *own* experience into persistent knowledge (parameters, skills, memory, workflows) for continual improvement. | New frontier |

**Three knowledge substrates** (and their representative mechanisms):

- **Parametric Distillation → Model**: SFT on teacher trajectories (agent tuning), on-policy distillation on student rollouts, RL with teacher feedback.
- **Artifact Distillation → Resources**: distilled experience & memory, skill libraries, reusable tools / MCP boxes, guidelines.
- **Harness Distillation → Execution**: distilled workflows, agent graphs, controllers, routing & recovery logic.

## 📒 Table of Contents

- [Surveys](#surveys)
- [Parametric Distillation](#parametric-distillation)
    - [Trajectory Distillation](#trajectory-distillation)
    - [On-Policy & RL-Based Distillation](#on-policy--rl-based-distillation)
- [Artifact Distillation](#artifact-distillation)
- [Harness & Workflow Distillation](#harness--workflow-distillation)
- [Benchmarks & Evaluation](#benchmarks--evaluation)
- [Related Awesome Lists](#related-awesome-lists)
- [Contributing](#contributing)

## Surveys

- **[A Comprehensive Survey of Agent Distillation across Models, Artifacts, and Harnesses](https://arxiv.org/abs/2609.36630)**  
  <sub>arXiv · 2026-09</sub>  
  The first unified survey of agent distillation: formalizes it as persistent knowledge transfer between teacher and student agents, and organizes the field by where the knowledge persists — models, artifacts, or harnesses — plus evaluation protocols for deployed utility.

- **[Self-Improvements in Modern Agentic Systems: A Survey](https://arxiv.org/abs/2607.13104)**  
  <sub>arXiv · 2026-07</sub>  
  Reviews how agents turn their own experience into persistent gains — from in-episode reflection to cross-episode experience reuse and self-distillation.

- **[A Survey of On-Policy Distillation for Large Language Models](https://arxiv.org/abs/2604.00626)**  
  <sub>arXiv · 2026-04 · [Github](https://github.com/nick7nlp/Awesome-LLM-On-Policy-Distillation)</sub>  
  Survey of on-policy distillation for LLMs — supervising the student's own generations with teacher feedback. The model-level companion to this list.

## Parametric Distillation

*Distilled knowledge is internalized in the student model's parameters.*

### Trajectory Distillation

*Off-policy learning: supervised fine-tuning on teacher-generated thought–action–observation trajectories (a.k.a. agent tuning).*

- **[SmartAD: Capacity-Aligned Agent Distillation for Small Language Models](https://aclanthology.org/2026.findings-acl.1349/)**  
  <sub>Findings of ACL · 2026-07</sub>  
  Among correct teacher trajectories, picks the one with the lowest student NLL (the most student-friendly), and applies a segment-weighted loss emphasizing action and final-decision spans — capacity-aligned distillation for 1.5B–3B agents.

### On-Policy & RL-Based Distillation

*The student learns on its **own** trajectories: teacher corrections, logit matching, self-distillation, or RL-style updates on student rollouts.*

- **[DTDD: Divergence-Triggered Dynamic Distillation for Reliable On-Policy Supervision](https://arxiv.org/abs/2610.19302)**  
  <sub>arXiv · 2026-10</sub>  
  Triggers teacher takeover when segment-level student–teacher divergence spikes: rewind to the segment start, let the teacher complete the trajectory, behavior-clone the suffix. Stabilizes long-horizon training and roughly halves serial cost vs offline SFT + OPD.

- **[Harness-Aware Distillation for Small Language Model Agents (HAD)](https://arxiv.org/abs/2610.02858)**  
  <sub>arXiv · 2026-10</sub>  
  Distills only what the teacher adds *beyond* the harness: contrasts teacher actions with and without harness information (plus a validity check), so the student stops imitating what the runtime already provides. Fewer unproductive loops, better error recovery — no rewards or labels needed.

- **[AgentOPSD: Recursive Self-Distillation for Agentic Reinforcement Learning](https://arxiv.org/abs/2608.05987)**  
  <sub>arXiv · 2026-08 · [Github](https://github.com/ZethWang/AgentOPSD)</sub>  
  Critic-free recursive turn-level credit assignment: aggregates token-level teacher–student log-prob gaps into a Bayesian belief over turn quality. Reaches 89.1% on ALFWorld with Qwen2.5-7B and requires no extra rollouts.

- **[When Privileged Guidance Misaligns: State-Matched Routing and Contextualized Self-Distillation for Multi-Turn Agents (SMRC-SD)](https://arxiv.org/abs/2608.05219)**  
  <sub>arXiv · 2026-08 · [Github](https://github.com/liujunzhuo/SMRC-SD)</sub>  
  Privileged demonstrations mislead when the student reaches states the reference never covers. Applies privileged distillation only at state-matched turns with state-conditioned teacher context — ALFWorld success 0.746 → 0.865 (Qwen3-1.7B).

- **[Agentic Reinforcement Learning with Observation-Calibrated Self-Distillation](https://arxiv.org/abs/2608.04788)**  
  <sub>arXiv · 2026-08</sub>  
  Calibrates self-distillation signals against environment observations, keeping privileged guidance consistent with what the student actually observed during agentic RL.

- **[Look Ahead Before You Distill: Future Trajectory Validation of Teacher Guidance for Agentic On-Policy Distillation (FutureBridge-OPD)](https://arxiv.org/abs/2608.01953)**  
  <sub>arXiv · 2026-08 · [Github](https://github.com/ChenChiShui/FutureBridge-OPD)</sub>  
  At high-disagreement states, executes a short teacher "bridge" and keeps it only if the student's continuation improves — validating guidance by its future effect. +16.6 pts over vanilla OPD on ALFWorld / WebShop / ScienceWorld (32B→1.7B).

- **[TurnOPD: Making On-Policy Distillation Turn-Aware for Efficient Long-Horizon Agent Training](https://arxiv.org/abs/2607.05804)**  
  <sub>arXiv · 2026-07</sub>  
  Assigns distillation supervision at turn granularity instead of flat token-level matching, improving efficiency in long-horizon agent training.

- **[Multi-Turn On-Policy Distillation with Prefix Replay](https://arxiv.org/abs/2607.04763)**  
  <sub>arXiv · 2026-07</sub>  
  Replays student prefixes across turns so teacher supervision stays aligned with the states the student actually visits in multi-turn interaction.

- **[ATOD: Annealed Turn-Aware On-Policy Distillation for Multi-Turn Agentic Tasks](https://arxiv.org/abs/2606.27814)**  
  <sub>arXiv · 2026-06</sub>  
  Anneals distillation strength across turns — strong teacher guidance early, relaxing as the student improves — for multi-turn agentic tasks.

- **[OPID: On-Policy Skill Distillation for Agentic Reinforcement Learning](https://arxiv.org/abs/2606.26790)**  
  <sub>arXiv · 2026-06 · [Github](https://github.com/jinyangwu/OPID)</sub>  
  Mines hierarchical skills (episode-level workflows + step-level critical decisions) from completed on-policy trajectories, re-scores the same response under skill-augmented context, and adds the log-prob shift as a self-distillation advantage on top of outcome RL.

- **[Multi-Turn Agent Self-Distillation with Compressed Hindsight (HERO)](https://arxiv.org/abs/2606.11559)**  
  <sub>arXiv · 2026-06</sub>  
  Shows full demonstrations as privileged context *degrade* multi-turn self-distillation — the student is rewarded for copying later actions blindly. Compressed turn-level hindsight ("Hint") matches GRPO with 1/8 as many rollouts on τ-bench and WebShop.

- **[StepOPSD: Step-Aware Online Preference Self-Distillation for Agent Reinforcement Learning](https://arxiv.org/abs/2605.27140)**  
  <sub>Findings of EMNLP · 2026-05</sub>  
  Builds step-level preference pairs from the agent's own rollouts for finer-grained credit than trajectory-level RL advantage.

- **[HINT-SD: Targeted Hindsight Self-Distillation for Long-Horizon Agents](https://arxiv.org/abs/2605.17873)**  
  <sub>Findings of EMNLP · 2026-05</sub>  
  Injects hindsight hints selectively — at turns where they actually change decisions — instead of conditioning the teacher on full hindsight everywhere.

- **[Self-Distilled Agentic Reinforcement Learning](https://arxiv.org/abs/2605.15155)**  
  <sub>arXiv · 2026-05</sub>  
  The policy teaches itself during agentic RL: a privileged self-teacher scores the student's own trajectories, giving dense supervision without any external teacher model.

- **[Revisiting DAgger in the Era of LLM Agents](https://arxiv.org/abs/2605.12913)**  
  <sub>arXiv · 2026-05</sub>  
  Re-examines classic DAgger — iterative expert relabeling on student-visited states — for LLM agents, clarifying when expert corrections beat offline trajectory SFT and on-policy variants.

- **[SOD: Step-wise On-Policy Distillation for Small Language Model Agents](https://arxiv.org/abs/2605.07725)**  
  <sub>arXiv · 2026-05</sub>  
  Erroneous tool calls cascade and corrupt teacher supervision; SOD reweights distillation strength per step by student–teacher divergence, attenuating misleading signals after tool-induced drift. A 0.6B student reaches 26.13% (avg@32) on AIME 2025.

- **[TCOD: Exploring Temporal Curriculum in On-Policy Distillation for Multi-Turn Autonomous Agents](https://arxiv.org/abs/2604.24005)**  
  <sub>arXiv · 2026-04</sub>  
  Explores temporal curricula in OPD — ordering which turns to distill first — for multi-turn autonomous agents.

- **[Skill-SD: Skill-Conditioned Self-Distillation for Multi-turn LLM Agents](https://arxiv.org/abs/2604.10674)**  
  <sub>arXiv · 2026-04</sub>  
  Summarizes the agent's own completed trajectories into compact natural-language skills that condition only the teacher, while the student acts under the plain task prompt; importance-weighted reverse-KL keeps training stable. +14.0% / +10.9% over GRPO on AppWorld / Sokoban.

- **[Self-Distilled Reasoner: On-Policy Self-Distillation for Large Language Models](https://arxiv.org/abs/2601.18734)**  
  <sub>arXiv · 2026-01</sub>  
  The on-policy self-distillation foundation: a privileged self-teacher (seeing reference context) supervises tokens on the student's own rollouts — the recipe most 2026 agentic variants extend.

## Artifact Distillation

*Distilled knowledge is externalized as **reusable artifacts** — experience & memory, skill libraries, tools, MCP boxes, guidelines — mounted onto the student without weight updates.*

- **[Agent Memory Distillation: Empowering Small LLM Agents with Hierarchical Teacher Memory](https://arxiv.org/abs/2608.07169)**  
  <sub>arXiv · 2026-08</sub>  
  Distills a teacher agent's hierarchical memory into small LLM agents — transferring *what to remember* without access to teacher weights.

- **[SKILL-KD: Contrastive Skill Distillation for LLM Agents](https://arxiv.org/abs/2607.28048)**  
  <sub>arXiv · 2026-07</sub>  
  Contrastive skill distillation: pulls the student's behavior toward teacher-verified skills and away from failure modes.

- **[ClawTrace: Cost-Aware Tracing for LLM Agent Skill Distillation](https://arxiv.org/abs/2604.23853)**  
  <sub>arXiv · 2026-04</sub>  
  Decides which teacher behaviors are worth distilling under a budget — tracing distilled skills back to their utility per unit cost.

- **[From Multi-Agent to Single-Agent: When Is Skill Distillation Beneficial?](https://arxiv.org/abs/2604.01608)**  
  <sub>arXiv · 2026-04</sub>  
  Analyzes when collapsing a multi-agent system into a single distilled agent pays off, and when the multi-agent structure is itself the knowledge.

## Harness & Workflow Distillation

*Distilled knowledge is operationalized in the **execution harness** — workflows, agent graphs, controllers, routing and recovery logic — rather than in weights or artifacts.*

- **[FlowScout: From Execution Feedback to Reliable Tool-Using Agent Workflows](https://arxiv.org/abs/2608.10039)**  
  <sub>arXiv · 2026-08</sub>  
  Turns execution feedback into increasingly reliable tool-using workflows — distilling what worked at runtime back into the workflow structure.

- **[Agent Harness Distillation: Inference-Time Harness Extraction and Exploitation in Autonomous Multi-Agent Systems](https://arxiv.org/abs/2607.28147)**  
  <sub>arXiv · 2026-07</sub>  
  Extracts reusable execution harnesses from successful multi-agent runs at inference time and exploits them on new tasks — no retraining required.

## Benchmarks & Evaluation

*2026 agentic benchmarks commonly used to evaluate distilled students.*

- **[E-Bench: Benchmarking Multi-Step Tool-Use Agents in Real-World Product Scenarios](https://arxiv.org/abs/2607.23722)**  
  <sub>arXiv · 2026-07</sub>  
  323 state-changing multi-step tool-use tasks in real product scenarios (Honor of Kings, QQ Music, Tencent Meeting), graded by deterministic database diffs; even the strongest models stay below ~60% Pass^3 reliability.

- **[MCPEvol-Bench: Benchmarking LLM Agent Performance Across Dynamic Evolutions of MCP Servers](https://arxiv.org/abs/2607.14642)**  
  <sub>arXiv · 2026-07</sub>  
  Measures agent adaptability as MCP servers evolve (11 mutation operators over 123 servers); frontier models lose 13–14% accuracy on evolved toolsets.

- **[ComplexMCP: Evaluation of LLM Agents in Dynamic, Interdependent, and Large-Scale Tool Sandbox](https://arxiv.org/abs/2605.10787)**  
  <sub>arXiv · 2026-05 · [Github](https://github.com/AIDC-AI/complex-mcp)</sub>  
  300+ interdependent MCP tools across 7 stateful sandboxes with dynamic states and API failures; top models stay under 60% success vs 90%+ human.

- **[ProEvolve: The World Won't Stay Still — Programmable Evolution for Agent Benchmarks](https://arxiv.org/abs/2603.05910)**  
  <sub>arXiv · 2026-03</sub>  
  Makes environment evolution programmable via typed relational graphs — grows one seed environment into 200 environments and 3,000 task sandboxes.

- **[Gaia2: Benchmarking LLM Agents on Dynamic and Asynchronous Environments](https://arxiv.org/abs/2602.11964)**  
  <sub>arXiv · 2026-02</sub>  
  GAIA's successor: dynamic, asynchronous scenarios with time constraints, noisy events and multi-agent collaboration; action-level verifiers make it RLVR-ready. GPT-5 (high) tops at 42% pass@1.

- **[SkillsBench: Benchmarking How Well Agent Skills Work across Diverse Tasks](https://arxiv.org/abs/2602.12670)**  
  <sub>arXiv · 2026-02</sub>  
  Benchmarks how well agent skills actually work across diverse tasks — the missing evaluation layer for skill-distillation claims.

## Related Awesome Lists

- [**Tebmer/Awesome-Knowledge-Distillation-of-LLMs**](https://github.com/Tebmer/Awesome-Knowledge-Distillation-of-LLMs) — Knowledge distillation of LLMs: algorithms, skills, verticals.
- [**nick7nlp/Awesome-LLM-On-Policy-Distillation**](https://github.com/nick7nlp/Awesome-LLM-On-Policy-Distillation) — On-policy distillation for LLMs (reading companion to the OPD survey).
- [**e2b-dev/awesome-ai-agents**](https://github.com/e2b-dev/awesome-ai-agents) — AI autonomous agents landscape.
- [**kyrolabs/awesome-agents**](https://github.com/kyrolabs/awesome-agents) — LLM agents frameworks, benchmarks and companies.

## Contributing

Contributions are welcome! If you find a missing **2026+** paper, a wrong link, or a new taxonomy dimension, feel free to **open an issue or PR** — please read [CONTRIBUTING.md](CONTRIBUTING.md) first.

## ⭐ Star History

<a href="https://star-history.com/#vipcong816/awesome-agent-distillation&Date">
  <img src="https://api.star-history.com/svg?repos=vipcong816/awesome-agent-distillation&type=Date" alt="Star History Chart">
</a>

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](LICENSE)

To the extent possible under law, the authors have waived all copyright and related or neighboring rights to this work — see [LICENSE](LICENSE).
