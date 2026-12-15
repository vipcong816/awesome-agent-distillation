# Awesome Agent Distillation（Agent 蒸馏精选清单）

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![](https://img.shields.io/badge/PRs-Welcome-red)
![](https://img.shields.io/github/last-commit/vipcong816/awesome-agent-distillation?color=green)
![](https://img.shields.io/github/stars/vipcong816/awesome-agent-distillation?style=social)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)

<p align="center"><sub>35 个条目 · 仅收录 2026 年及以后 · 更新于 2026-12-15</sub></p>

<p align="center"><a href="README.md"><b>English</b></a> | <b>中文</b></p>

一份关于 **Agent 蒸馏（Agent Distillation）** 的论文与资源精选清单——将 **教师 Agent**（如前沿大模型 Agent）的任务解决能力迁移给 **学生 Agent**（更小、开源或可自我进化），并使知识持久保留在学生的 **模型参数**、**外部件（Artifact：记忆 / 技能 / 工具）** 或 **执行框架（Harness：工作流与执行逻辑）** 之中。

> 📌 **收录范围**：聚焦前沿——仅收录 **2026 年及以后首次公开** 的工作。

*本清单受 [Awesome-Knowledge-Distillation-of-LLMs](https://github.com/Tebmer/Awesome-Knowledge-Distillation-of-LLMs) 与 [Awesome-LLM-On-Policy-Distillation](https://github.com/nick7nlp/Awesome-LLM-On-Policy-Distillation) 启发。欢迎 star ⭐️ 关注更新。*

## 💡 最新动态

- **2026-12-15**：🔥 清单重新聚焦 **2026+ 前沿**——移除全部 2026 年前的早期工作，并补充最新 2026 方法（DTDD、HAD、Skill-SD、OPID、SMRC-SD、FutureBridge-OPD 等）与 2026 Agentic 基准（Gaia2、ComplexMCP、ProEvolve、MCPEvol-Bench、E-Bench）。
- **2026-12-15**：🎉 **awesome-agent-distillation** 首次发布——按照 Agent 蒸馏的 模型 / 外部件 / 执行框架 三大知识载体分类法组织。

## 📝 简介

**Agent 蒸馏** 将经典知识蒸馏从 *模型到模型* 的迁移扩展到 *Agent 到 Agent* 的迁移：学生 Agent 不再仅仅拟合教师模型的输出，而是习得教师完整的任务解决行为——规划、工具调用、记忆使用、错误恢复以及与环境的多轮交互——并将其 **持久化** 用于后续任务。参照综述 [A Comprehensive Survey of Agent Distillation across Models, Artifacts, and Harnesses](https://arxiv.org/abs/2609.36630) 的分类法，本清单按 *蒸馏知识存放在哪里* 组织文献：

<div align="center">
  <img src="assets/taxonomy.svg" width="880"><br>
</div>
<br>

**为什么需要 Agent 蒸馏？**

|  作用  |   描述  |   趋势   |
|:--------|:--------:|:--------:|
| **① 高效部署** | 将庞大昂贵的教师 Agent 压缩为小型学生 Agent（0.5B–8B），保留规划与工具调用能力 | 最普遍 |
| **② 能力迁移** | 将闭源教师（GPT-4/5、Claude、Gemini Agent）的行为蒸馏到开源学生，无需访问教师内部 | 快速增长 |
| **③ 自我进化** | Agent 将 *自身* 经验蒸馏为持久知识（参数、技能、记忆、工作流），实现持续改进 | 新前沿 |

**三大知识载体**（及代表性机制）：

- **参数化蒸馏 → 模型**：教师轨迹 SFT（Agent Tuning）、学生自身 rollout 上的 On-Policy 蒸馏、教师反馈驱动的 RL。
- **外部件蒸馏 → 资源**：蒸馏出的经验与记忆、技能库、可复用工具 / MCP Box、行为指南。
- **执行框架蒸馏 → 运行结构**：蒸馏出的工作流、Agent 图、控制器、路由与恢复逻辑。

## 📒 目录

- [综述](#综述)
- [参数化蒸馏](#参数化蒸馏)
    - [轨迹蒸馏](#轨迹蒸馏)
    - [On-Policy 与 RL 蒸馏](#on-policy-与-rl-蒸馏)
- [外部件蒸馏](#外部件蒸馏)
- [执行框架与工作流蒸馏](#执行框架与工作流蒸馏)
- [基准与评测](#基准与评测)
- [相关 Awesome 清单](#相关-awesome-清单)
- [参与贡献](#参与贡献)

## 综述

|  标题  |   发表  |   日期   | 代码 | 数据 |
|:--------|:--------:|:--------:|:--------:|:--------:|
| [**A Comprehensive Survey of Agent Distillation across Models, Artifacts, and Harnesses**](https://arxiv.org/abs/2609.36630) | arXiv | 2026-09 |
| [**Self-Improvements in Modern Agentic Systems: A Survey**](https://arxiv.org/abs/2607.13104) | arXiv | 2026-07 |
| [**A Survey of On-Policy Distillation for Large Language Models**](https://arxiv.org/abs/2604.00626) | arXiv | 2026-04 | [Github](https://github.com/nick7nlp/Awesome-LLM-On-Policy-Distillation) |

## 参数化蒸馏

*蒸馏知识被内化到学生模型的参数中。*

### 轨迹蒸馏

*离线策略学习：在教师生成的 思考–行动–观察 轨迹上做监督微调（即 Agent Tuning）。*

|  标题  |   发表  |   日期   | 代码 | 数据 |
|:--------|:--------:|:--------:|:--------:|:--------:|
| [**SmartAD: Capacity-Aligned Agent Distillation for Small Language Models**](https://aclanthology.org/2026.findings-acl.1349/) | Findings of ACL | 2026-07 |

### On-Policy 与 RL 蒸馏

*学生在 **自身** 轨迹上学习：教师纠错、logits 对齐、自蒸馏，或在学生 rollout 上的 RL 式更新。*

|  标题  |   发表  |   日期   | 代码 | 数据 |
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

## 外部件蒸馏

*蒸馏知识被外置为 **可复用外部件**——经验与记忆、技能库、工具、MCP Box、行为指南——无需更新权重即可挂载到学生 Agent 上。*

|  标题  |   发表  |   日期   | 代码 | 数据 |
|:--------|:--------:|:--------:|:--------:|:--------:|
| [**Agent Memory Distillation: Empowering Small LLM Agents with Hierarchical Teacher Memory**](https://arxiv.org/abs/2608.07169) | arXiv | 2026-08 |
| [**SKILL-KD: Contrastive Skill Distillation for LLM Agents**](https://arxiv.org/abs/2607.28048) | arXiv | 2026-07 |
| [**ClawTrace: Cost-Aware Tracing for LLM Agent Skill Distillation**](https://arxiv.org/abs/2604.23853) | arXiv | 2026-04 |
| [**From Multi-Agent to Single-Agent: When Is Skill Distillation Beneficial?**](https://arxiv.org/abs/2604.01608) | arXiv | 2026-04 |

## 执行框架与工作流蒸馏

*蒸馏知识被固化到 **执行框架**——工作流、Agent 图、控制器、路由与恢复逻辑——而非权重或外部件中。*

|  标题  |   发表  |   日期   | 代码 | 数据 |
|:--------|:--------:|:--------:|:--------:|:--------:|
| [**FlowScout: From Execution Feedback to Reliable Tool-Using Agent Workflows**](https://arxiv.org/abs/2608.10039) | arXiv | 2026-08 |
| [**Agent Harness Distillation: Inference-Time Harness Extraction and Exploitation in Autonomous Multi-Agent Systems**](https://arxiv.org/abs/2607.28147) | arXiv | 2026-07 |

## 基准与评测

*评测蒸馏后学生 Agent 的 2026 年 Agentic 基准。*

|  标题  |   发表  |   日期   | 代码 | 数据 |
|:--------|:--------:|:--------:|:--------:|:--------:|
| [**E-Bench: Benchmarking Multi-Step Tool-Use Agents in Real-World Product Scenarios**](https://arxiv.org/abs/2607.23722) | arXiv | 2026-07 |
| [**MCPEvol-Bench: Benchmarking LLM Agent Performance Across Dynamic Evolutions of MCP Servers**](https://arxiv.org/abs/2607.14642) | arXiv | 2026-07 |
| [**ComplexMCP: Evaluation of LLM Agents in Dynamic, Interdependent, and Large-Scale Tool Sandbox**](https://arxiv.org/abs/2605.10787) | arXiv | 2026-05 | [Github](https://github.com/AIDC-AI/complex-mcp) |
| [**ProEvolve: The World Won't Stay Still — Programmable Evolution for Agent Benchmarks**](https://arxiv.org/abs/2603.05910) | arXiv | 2026-03 |
| [**Gaia2: Benchmarking LLM Agents on Dynamic and Asynchronous Environments**](https://arxiv.org/abs/2602.11964) | arXiv | 2026-02 |
| [**SkillsBench: Benchmarking How Well Agent Skills Work across Diverse Tasks**](https://arxiv.org/abs/2602.12670) | arXiv | 2026-02 |

## 相关 Awesome 清单

- [**Tebmer/Awesome-Knowledge-Distillation-of-LLMs**](https://github.com/Tebmer/Awesome-Knowledge-Distillation-of-LLMs) — LLM 知识蒸馏：算法、技能、垂直领域。
- [**nick7nlp/Awesome-LLM-On-Policy-Distillation**](https://github.com/nick7nlp/Awesome-LLM-On-Policy-Distillation) — LLM On-Policy 蒸馏（OPD 综述配套阅读清单）。
- [**e2b-dev/awesome-ai-agents**](https://github.com/e2b-dev/awesome-ai-agents) — AI 自主 Agent 全景。
- [**kyrolabs/awesome-agents**](https://github.com/kyrolabs/awesome-agents) — LLM Agent 框架、基准与公司。

## 参与贡献

欢迎贡献！如果发现遗漏的 **2026 年及以后** 的论文、失效链接或新的分类维度，请 **提交 issue 或 PR**——提交前请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。

## ⭐ Star 历史

<a href="https://star-history.com/#vipcong816/awesome-agent-distillation&Date">
  <img src="https://api.star-history.com/svg?repos=vipcong816/awesome-agent-distillation&type=Date" alt="Star History Chart">
</a>

## 许可证

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](LICENSE)

在法律允许的最大范围内，作者已放弃本作品的全部著作权及相关邻接权利——详见 [LICENSE](LICENSE)。
