# Awesome Agent Distillation

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![](https://img.shields.io/badge/PRs-Welcome-red)
![](https://img.shields.io/github/last-commit/vipcong816/awesome-agent-distillation?color=green)
![](https://img.shields.io/github/stars/vipcong816/awesome-agent-distillation?style=social)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)

<p align="center"><sub>35 entries · 2026+ only · Updated 2026-12-15</sub></p>

<p align="center"><b>English</b> | <a href="README_CN.md"><b>中文</b></a></p>

A curated collection of papers and resources on **Agent Distillation** — transferring task-solving competence from a **teacher agent** (e.g., a frontier-LLM agent) to a **student agent** (smaller, open-source, or self-evolving), so that the knowledge persists in the student's **model parameters**, **artifacts** (memory / skills / tools), or **harness** (workflows & execution logic).

> 📌 **Scope**: frontier-focused — only works **first released in 2026 or later** are listed.

*Inspired by [Awesome-Knowledge-Distillation-of-LLMs](https://github.com/Tebmer/Awesome-Knowledge-Distillation-of-LLMs) and [Awesome-LLM-On-Policy-Distillation](https://github.com/nick7nlp/Awesome-LLM-On-Policy-Distillation). Welcome to star ⭐️ this repo to keep track of the updates.*

## 💡 News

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

|  Title  |   Venue  |   Date   | Code | Data |
|:--------|:--------:|:--------:|:--------:|:--------:|
| [**A Comprehensive Survey of Agent Distillation across Models, Artifacts, and Harnesses**](https://arxiv.org/abs/2609.36630) | arXiv | 2026-09 |
| [**Self-Improvements in Modern Agentic Systems: A Survey**](https://arxiv.org/abs/2607.13104) | arXiv | 2026-07 |
| [**A Survey of On-Policy Distillation for Large Language Models**](https://arxiv.org/abs/2604.00626) | arXiv | 2026-04 | [Github](https://github.com/nick7nlp/Awesome-LLM-On-Policy-Distillation) |

## Parametric Distillation

*Distilled knowledge is internalized in the student model's parameters.*

### Trajectory Distillation

*Off-policy learning: supervised fine-tuning on teacher-generated thought–action–observation trajectories (a.k.a. agent tuning).*

|  Title  |   Venue  |   Date   | Code | Data |
|:--------|:--------:|:--------:|:--------:|:--------:|
| [**SmartAD: Capacity-Aligned Agent Distillation for Small Language Models**](https://aclanthology.org/2026.findings-acl.1349/) | Findings of ACL | 2026-07 |

### On-Policy & RL-Based Distillation

*The student learns on its **own** trajectories: teacher corrections, logit matching, self-distillation, or RL-style updates on student rollouts.*

|  Title  |   Venue  |   Date   | Code | Data |
|:--------|:--------:|:--------:|:--------:|:--------:|
| [**DTDD: Divergence-Triggered Dynamic Distillation for Reliable On-Policy Supervision**](https://arxiv.org/abs/2610.19302) | arXiv | 2026-10 |
| [**Harness-Aware Distillation for Small Language Model Agents (HAD)**](https://arxiv.org/abs/2610.02858) | arXiv | 2026-10 |
| [**AgentOPSD: Recursive Self-Distillation for Agentic Reinforcement Learning**](https://arxiv.org/abs/2608.05987) | arXiv | 2026-08 | [Github](https://github.com/ZethWang/AgentOPSD) |
| [**When Privileged Guidance Misaligns: State-Matched Routing and Contextualized Self-Distillation for Multi-Turn Agents (SMRC-SD)**](https://arxiv.org/abs/2608.05219) | arXiv | 2026-08 | [Github](https://github.com/liujunzhuo/SMRC-SD) |
| [**Agentic Reinforcement Learning with Observation-Calibrated Self-Distillation**](https://arxiv.org/abs/2608.04788) | arXiv | 2026-08 |
| [**Look Ahead Before You Distill: Future Trajectory Validation of Teacher Guidance for Agentic On-Policy Distillation (FutureBridge-OPD)**](https://arxiv.org/abs/2608.01953) | arXiv | 2026-08 | [Github](https://github.com/ChenChiShui/FutureBridge-OPD) |
| [**TurnOPD: Making On-Policy Distillation Turn-Aware for Efficient Long-Horizon Agent Training**](https://arxiv.org/abs/2607.05804) | arXiv | 2026-07 |
| [**Multi-Turn On-Policy Distillation with Prefix Replay**](https://arxiv.org/abs/2607.04763) | arXiv | 2026-07 |
| [**ATOD: Annealed Turn-Aware On-Policy Distillation for Multi-Turn Agentic Tasks**](https://arxiv.org/abs/2606.27814) | arXiv | 2026-06 |
| [**OPID: On-Policy Skill Distillation for Agentic Reinforcement Learning**](https://arxiv.org/abs/2606.26790) | arXiv | 2026-06 | [Github](https://github.com/jinyangwu/OPID) |
| [**Multi-Turn Agent Self-Distillation with Compressed Hindsight (HERO)**](https://arxiv.org/abs/2606.11559) | arXiv | 2026-06 |
| [**StepOPSD: Step-Aware Online Preference Self-Distillation for Agent Reinforcement Learning**](https://arxiv.org/abs/2605.27140) | Findings of EMNLP | 2026-05 |
| [**HINT-SD: Targeted Hindsight Self-Distillation for Long-Horizon Agents**](https://arxiv.org/abs/2605.17873) | Findings of EMNLP | 2026-05 |
| [**Self-Distilled Agentic Reinforcement Learning**](https://arxiv.org/abs/2605.15155) | arXiv | 2026-05 |
| [**Revisiting DAgger in the Era of LLM Agents**](https://arxiv.org/abs/2605.12913) | arXiv | 2026-05 |
| [**SOD: Step-wise On-Policy Distillation for Small Language Model Agents**](https://arxiv.org/abs/2605.07725) | arXiv | 2026-05 |
| [**TCOD: Exploring Temporal Curriculum in On-Policy Distillation for Multi-Turn Autonomous Agents**](https://arxiv.org/abs/2604.24005) | arXiv | 2026-04 |
| [**Skill-SD: Skill-Conditioned Self-Distillation for Multi-turn LLM Agents**](https://arxiv.org/abs/2604.10674) | arXiv | 2026-04 |
| [**Self-Distilled Reasoner: On-Policy Self-Distillation for Large Language Models**](https://arxiv.org/abs/2601.18734) | arXiv | 2026-01 |

## Artifact Distillation

*Distilled knowledge is externalized as **reusable artifacts** — experience & memory, skill libraries, tools, MCP boxes, guidelines — mounted onto the student without weight updates.*

|  Title  |   Venue  |   Date   | Code | Data |
|:--------|:--------:|:--------:|:--------:|:--------:|
| [**Agent Memory Distillation: Empowering Small LLM Agents with Hierarchical Teacher Memory**](https://arxiv.org/abs/2608.07169) | arXiv | 2026-08 |
| [**SKILL-KD: Contrastive Skill Distillation for LLM Agents**](https://arxiv.org/abs/2607.28048) | arXiv | 2026-07 |
| [**ClawTrace: Cost-Aware Tracing for LLM Agent Skill Distillation**](https://arxiv.org/abs/2604.23853) | arXiv | 2026-04 |
| [**From Multi-Agent to Single-Agent: When Is Skill Distillation Beneficial?**](https://arxiv.org/abs/2604.01608) | arXiv | 2026-04 |

## Harness & Workflow Distillation

*Distilled knowledge is operationalized in the **execution harness** — workflows, agent graphs, controllers, routing and recovery logic — rather than in weights or artifacts.*

|  Title  |   Venue  |   Date   | Code | Data |
|:--------|:--------:|:--------:|:--------:|:--------:|
| [**FlowScout: From Execution Feedback to Reliable Tool-Using Agent Workflows**](https://arxiv.org/abs/2608.10039) | arXiv | 2026-08 |
| [**Agent Harness Distillation: Inference-Time Harness Extraction and Exploitation in Autonomous Multi-Agent Systems**](https://arxiv.org/abs/2607.28147) | arXiv | 2026-07 |

## Benchmarks & Evaluation

*2026 agentic benchmarks commonly used to evaluate distilled students.*

|  Title  |   Venue  |   Date   | Code | Data |
|:--------|:--------:|:--------:|:--------:|:--------:|
| [**E-Bench: Benchmarking Multi-Step Tool-Use Agents in Real-World Product Scenarios**](https://arxiv.org/abs/2607.23722) | arXiv | 2026-07 |
| [**MCPEvol-Bench: Benchmarking LLM Agent Performance Across Dynamic Evolutions of MCP Servers**](https://arxiv.org/abs/2607.14642) | arXiv | 2026-07 |
| [**ComplexMCP: Evaluation of LLM Agents in Dynamic, Interdependent, and Large-Scale Tool Sandbox**](https://arxiv.org/abs/2605.10787) | arXiv | 2026-05 | [Github](https://github.com/AIDC-AI/complex-mcp) |
| [**ProEvolve: The World Won't Stay Still — Programmable Evolution for Agent Benchmarks**](https://arxiv.org/abs/2603.05910) | arXiv | 2026-03 |
| [**Gaia2: Benchmarking LLM Agents on Dynamic and Asynchronous Environments**](https://arxiv.org/abs/2602.11964) | arXiv | 2026-02 |
| [**SkillsBench: Benchmarking How Well Agent Skills Work across Diverse Tasks**](https://arxiv.org/abs/2602.12670) | arXiv | 2026-02 |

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
