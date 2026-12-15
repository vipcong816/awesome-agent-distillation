# Awesome Agent Distillation（Agent 蒸馏精选清单）

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![](https://img.shields.io/badge/PRs-Welcome-red)
![](https://img.shields.io/github/last-commit/vipcong816/awesome-agent-distillation?color=green)
![](https://img.shields.io/github/stars/vipcong816/awesome-agent-distillation?style=social)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)

<p align="center"><sub>93 个条目 · 30+ 附代码 · 更新于 2026-12-15</sub></p>

<p align="center"><b>[English](README.md)</b> | <b>中文</b></p>

一份关于 **Agent 蒸馏（Agent Distillation）** 的论文、代码库与资源精选清单——将 **教师 Agent**（如前沿大模型 Agent）的任务解决能力迁移给 **学生 Agent**（更小、开源或可自我进化），并使知识持久保留在学生的 **模型参数**、**外部件（Artifact：记忆 / 技能 / 工具）** 或 **执行框架（Harness：工作流与执行逻辑）** 之中。

*本清单受 [Awesome-Knowledge-Distillation-of-LLMs](https://github.com/Tebmer/Awesome-Knowledge-Distillation-of-LLMs) 与 [Awesome-LLM-On-Policy-Distillation](https://github.com/nick7nlp/Awesome-LLM-On-Policy-Distillation) 启发。欢迎 star ⭐️ 关注更新。*

## 💡 最新动态

- **2026-12-15**：🎉 **awesome-agent-distillation** 首次发布——按照 Agent 蒸馏的 模型 / 外部件 / 执行框架 三大知识载体分类法，收录 93 个条目。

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
- [领域专用蒸馏](#领域专用蒸馏)
    - [工具使用与函数调用](#工具使用与函数调用)
    - [Web 与深度研究 Agent](#web-与深度研究-agent)
- [奠基性工作](#奠基性工作)
- [基准与评测](#基准与评测)
- [代码库与训练框架](#代码库与训练框架)
- [相关 Awesome 清单](#相关-awesome-清单)
- [参与贡献](#参与贡献)

## 综述

|  标题  |   发表  |   日期   | 代码 | 数据 |
|:--------|:--------:|:--------:|:--------:|:--------:|
| [**A Comprehensive Survey of Agent Distillation across Models, Artifacts, and Harnesses**](https://arxiv.org/abs/2609.36630) | arXiv | 2026-09 |
| [**Self-Improvements in Modern Agentic Systems: A Survey**](https://arxiv.org/abs/2607.13104) | arXiv | 2026-07 |
| [**A Survey of On-Policy Distillation for Large Language Models**](https://arxiv.org/abs/2604.00626) | arXiv | 2026-04 | [Github](https://github.com/nick7nlp/Awesome-LLM-On-Policy-Distillation) |
| [**A Survey of Self-Evolving Agents: What, When, How, and Where to Evolve on the Path to ASI**](https://arxiv.org/abs/2507.21046) | TMLR | 2025-07 |
| [**A Survey on Knowledge Distillation of Large Language Models**](https://arxiv.org/abs/2402.13116) | arXiv | 2024-02 | [Github](https://github.com/Tebmer/Awesome-Knowledge-Distillation-of-LLMs) |
| [**Knowledge Distillation: A Survey**](https://arxiv.org/abs/2006.05525) | IJCV | 2020-06 |

## 参数化蒸馏

*蒸馏知识被内化到学生模型的参数中。*

### 轨迹蒸馏

*离线策略学习：在教师生成的 思考–行动–观察 轨迹上做监督微调（即 Agent Tuning）。*

|  标题  |   发表  |   日期   | 代码 | 数据 |
|:--------|:--------:|:--------:|:--------:|:--------:|
| [**Student-Centered Distillation Narrows the Agentic Gap between Small and Large LLMs**](https://arxiv.org/abs/2509.14257) | ICML | 2025-09 |
| [**Structured Agent Distillation for Large Language Model Agents**](https://arxiv.org/abs/2505.13820) | AAMAS | 2025-05 |
| [**Distilling LLM Agent into Small Models with Retrieval and Code Tools**](https://arxiv.org/abs/2505.17612) | NeurIPS | 2025-05 | [Github](https://github.com/Nardien/agent-distillation) |
| [**SmartAD: Capacity-Aligned Agent Distillation for Small Language Models**](https://aclanthology.org/2026.findings-acl.1349/) | Findings of ACL | 2026-07 |
| [**AgentRefine: Enhancing Agent Generalization through Refinement Tuning**](https://arxiv.org/abs/2501.01702) | ICLR | 2025-01 | [Page](https://agentrefine.github.io/) |
| [**xLAM: A Family of Large Action Models to Empower AI Agent Systems**](https://arxiv.org/abs/2409.03215) | arXiv | 2024-09 | [Github](https://github.com/SalesforceAIResearch/xLAM) |
| [**AgentBank: Towards Generalized LLM Agents via Fine-Tuning on 50000+ Interaction Trajectories**](https://arxiv.org/abs/2410.07706) | Findings of EMNLP | 2024-10 |
| [**Watch Every Step! LLM Agent Learning via Iterative Step-Level Process Refinement**](https://arxiv.org/abs/2406.11176) | EMNLP | 2024-06 |
| [**Agent-FLAN: Designing Data and Methods of Effective Agent Tuning for Large Language Models**](https://arxiv.org/abs/2403.12881) | Findings of ACL | 2024-03 | [Github](https://github.com/InternLM/Agent-FLAN) |
| [**Trial and Error: Exploration-Based Trajectory Optimization for LLM Agents**](https://arxiv.org/abs/2403.02502) | ACL | 2024-03 | [Github](https://github.com/Yifan-Song793/ETO) |
| [**KnowAgent: Knowledge-Augmented Planning for LLM-Based Agents**](https://arxiv.org/abs/2403.03101) | ICLR | 2024-03 | [Github](https://github.com/zjunlp/KnowAgent) |
| [**AgentOhana: Design Unified Data and Training Pipeline for Effective Agent Learning**](https://arxiv.org/abs/2402.15506) | arXiv | 2024-02 | [Github](https://github.com/SalesforceAIResearch/xLAM) |
| [**AutoAct: Automatic Agent Learning from Scratch for QA via Self-Planning**](https://arxiv.org/abs/2401.05268) | ACL | 2024-01 |
| [**Lumos: Learning Agents with Unified Data Formats, Modular Design, and Open-Source LLMs**](https://arxiv.org/abs/2311.05661) | ICLR | 2023-11 | [Github](https://github.com/allenai/lumos) |
| [**AgentTuning: Enabling Generalized Agent Abilities for LLMs**](https://arxiv.org/abs/2310.12823) | Findings of ACL | 2023-10 | [Github](https://github.com/THUDM/AgentTuning) | [Data](https://huggingface.co/datasets/THUDM/AgentInstruct) |
| [**FireAct: Toward Language Agent Fine-tuning**](https://arxiv.org/abs/2310.05915) | arXiv | 2023-10 |

### On-Policy 与 RL 蒸馏

*学生在 **自身** 轨迹上学习：教师纠错、logits 对齐、自蒸馏，或在学生 rollout 上的 RL 式更新。*

|  标题  |   发表  |   日期   | 代码 | 数据 |
|:--------|:--------:|:--------:|:--------:|:--------:|
| [**AgentOPSD: Recursive Self-Distillation for Agentic Reinforcement Learning**](https://arxiv.org/abs/2608.05987) | arXiv | 2026-08 |
| [**Agentic Reinforcement Learning with Observation-Calibrated Self-Distillation**](https://arxiv.org/abs/2608.04788) | arXiv | 2026-08 |
| [**Look Ahead Before You Distill: Future Trajectory Validation of Teacher Guidance for Agentic On-Policy Distillation**](https://arxiv.org/abs/2608.01953) | arXiv | 2026-08 |
| [**TurnOPD: Making On-Policy Distillation Turn-Aware for Efficient Long-Horizon Agent Training**](https://arxiv.org/abs/2607.05804) | arXiv | 2026-07 |
| [**Multi-Turn On-Policy Distillation with Prefix Replay**](https://arxiv.org/abs/2607.04763) | arXiv | 2026-07 |
| [**ATOD: Annealed Turn-Aware On-Policy Distillation for Multi-Turn Agentic Tasks**](https://arxiv.org/abs/2606.27814) | arXiv | 2026-06 |
| [**HERO: Hindsight-Enhanced Reflection from Environment Observations for Agentic Self-Distillation**](https://arxiv.org/abs/2606.11559) | arXiv | 2026-06 |
| [**HINT-SD: Targeted Hindsight Self-Distillation for Long-Horizon Agents**](https://arxiv.org/abs/2605.17873) | Findings of EMNLP | 2026-05 |
| [**StepOPSD: Step-Aware Online Preference Self-Distillation for Agent Reinforcement Learning**](https://arxiv.org/abs/2605.27140) | Findings of EMNLP | 2026-05 |
| [**Self-Distilled Agentic Reinforcement Learning**](https://arxiv.org/abs/2605.15155) | arXiv | 2026-05 |
| [**Revisiting DAgger in the Era of LLM Agents**](https://arxiv.org/abs/2605.12913) | arXiv | 2026-05 |
| [**SOD: Step-wise On-Policy Distillation for Small Language Model Agents**](https://arxiv.org/abs/2605.07725) | arXiv | 2026-05 |
| [**TCOD: Exploring Temporal Curriculum in On-Policy Distillation for Multi-Turn Autonomous Agents**](https://arxiv.org/abs/2604.24005) | arXiv | 2026-04 |
| [**Self-Distilled Reasoner: On-Policy Self-Distillation for Large Language Models**](https://arxiv.org/abs/2601.18734) | arXiv | 2026-01 |
| [**Imitation Learning for Multi-Turn LM Agents via On-Policy Expert Corrections**](https://arxiv.org/abs/2512.14895) | arXiv | 2025-12 |
| [**On-Policy Distillation of Language Models: Learning from Self-Generated Mistakes (GKD)**](https://arxiv.org/abs/2306.13649) | ICLR | 2023-06 |

## 外部件蒸馏

*蒸馏知识被外置为 **可复用外部件**——经验与记忆、技能库、工具、MCP Box、行为指南——无需更新权重即可挂载到学生 Agent 上。*

|  标题  |   发表  |   日期   | 代码 | 数据 |
|:--------|:--------:|:--------:|:--------:|:--------:|
| [**Agent Memory Distillation: Empowering Small LLM Agents with Hierarchical Teacher Memory**](https://arxiv.org/abs/2608.07169) | arXiv | 2026-08 |
| [**SKILL-KD: Contrastive Skill Distillation for LLM Agents**](https://arxiv.org/abs/2607.28048) | arXiv | 2026-07 |
| [**ClawTrace: Cost-Aware Tracing for LLM Agent Skill Distillation**](https://arxiv.org/abs/2604.23853) | arXiv | 2026-04 |
| [**From Multi-Agent to Single-Agent: When Is Skill Distillation Beneficial?**](https://arxiv.org/abs/2604.01608) | arXiv | 2026-04 |
| [**AgentDistill: Training-Free Agent Distillation with Generalizable MCP Boxes**](https://arxiv.org/abs/2506.14728) | arXiv | 2025-06 |
| [**Agent Workflow Memory**](https://arxiv.org/abs/2409.07429) | arXiv | 2024-09 | [Github](https://github.com/zorazrw/agent-workflow-memory) |
| [**AutoGuide: Automated Generation and Selection of Context-Aware Guidelines for Large Language Model Agents**](https://arxiv.org/abs/2403.08978) | arXiv | 2024-03 |
| [**MAGDi: Structured Distillation of Multi-Agent Interaction Graphs Improves Reasoning in Smaller Language Models**](https://arxiv.org/abs/2402.01620) | ICML | 2024-02 |
| [**ExpeL: LLM Agents Are Experiential Learners**](https://arxiv.org/abs/2308.10144) | AAAI | 2023-08 |
| [**Large Language Models as Tool Makers (LATM)**](https://arxiv.org/abs/2305.17126) | ICLR | 2023-05 | [Github](https://github.com/ctiml/LATM) |
| [**CREATOR: Tool Creation for Disentangling Abstract and Concrete Reasoning of Large Language Models**](https://arxiv.org/abs/2305.14318) | Findings of EMNLP | 2023-05 |
| [**Voyager: An Open-Ended Embodied Agent with Large Language Models**](https://arxiv.org/abs/2305.16291) | TMLR | 2023-05 | [Github](https://github.com/MineDojo/Voyager) |

## 执行框架与工作流蒸馏

*蒸馏知识被固化到 **执行框架**——工作流、Agent 图、控制器、路由与恢复逻辑——而非权重或外部件中。*

|  标题  |   发表  |   日期   | 代码 | 数据 |
|:--------|:--------:|:--------:|:--------:|:--------:|
| [**FlowScout: From Execution Feedback to Reliable Tool-Using Agent Workflows**](https://arxiv.org/abs/2608.10039) | arXiv | 2026-08 |
| [**Agent Harness Distillation: Inference-Time Harness Extraction and Exploitation in Autonomous Multi-Agent Systems**](https://arxiv.org/abs/2607.28147) | arXiv | 2026-07 |
| [**A²Flow: Automating Agentic Workflow Generation via Self-Adaptive Abstraction Operators**](https://arxiv.org/abs/2511.20693) | arXiv | 2025-11 |
| [**Smurfs: Multi-Agent System using Context-Efficient DFSDT for Tool Planning**](https://arxiv.org/abs/2405.05955) | NAACL | 2024-05 | [Github](https://github.com/FreedomIntelligence/Smurfs) |
| [**WorkflowLLM: Enhancing Workflow Orchestration Capability of Large Language Models**](https://arxiv.org/abs/2411.05451) | arXiv | 2024-11 |
| [**AFlow: Automating Agentic Workflow Generation**](https://arxiv.org/abs/2410.10762) | ICLR | 2024-10 | [Github](https://github.com/FoundationAgents/AFlow) |
| [**Automated Design of Agentic Systems (ADAS)**](https://arxiv.org/abs/2408.08435) | ICLR | 2024-08 | [Github](https://github.com/ShengranHu/ADAS) |
| [**GPTSwarm: Language Agents as Optimizable Graphs**](https://arxiv.org/abs/2402.16823) | ICML | 2024-02 | [Github](https://github.com/metauto-ai/GPTSwarm) |

## 领域专用蒸馏

### 工具使用与函数调用

|  标题  |   发表  |   日期   | 代码 | 数据 |
|:--------|:--------:|:--------:|:--------:|:--------:|
| [**ToolACE: Winning the Points of LLM Function Calling**](https://arxiv.org/abs/2409.00920) | arXiv | 2024-09 | [Github](https://github.com/Team-ACE/ToolACE) | [Data](https://huggingface.co/Team-ACE) |
| [**ToolLLM: Facilitating Large Language Models to Master 16000+ Real-World APIs**](https://arxiv.org/abs/2307.16789) | ICLR | 2023-07 | [Github](https://github.com/OpenBMB/ToolBench) |
| [**ToolAlpaca: Generalized Tool Learning for Language Models with 3000 Simulated Cases**](https://arxiv.org/abs/2306.05301) | arXiv | 2023-06 | [Github](https://github.com/tangqiaoyu/ToolAlpaca) |
| [**Gorilla: Large Language Model Connected with Massive APIs**](https://arxiv.org/abs/2305.15334) | arXiv | 2023-05 | [Github](https://github.com/ShishirPatil/gorilla) |
| [**Toolformer: Language Models Can Teach Themselves to Use Tools**](https://arxiv.org/abs/2302.04761) | NeurIPS | 2023-02 |

### Web 与深度研究 Agent

|  标题  |   发表  |   日期   | 代码 | 数据 |
|:--------|:--------:|:--------:|:--------:|:--------:|
| [**rStar2-Agent: Agentic Reasoning Technical Report**](https://arxiv.org/abs/2508.20722) | arXiv | 2025-08 |
| [**WebWatcher: Breaking New Frontier of Vision-Language Deep Research Agent**](https://arxiv.org/abs/2508.05748) | arXiv | 2025-08 | [Github](https://github.com/Alibaba-NLP/WebAgent) |
| [**WebShaper: Agentically Data Synthesizing via Information-Seeking Formalization**](https://arxiv.org/abs/2507.15061) | arXiv | 2025-07 | [Github](https://github.com/Alibaba-NLP/WebAgent) |
| [**WebSailor: Navigating Super-human Reasoning for Web Agent**](https://arxiv.org/abs/2507.02592) | arXiv | 2025-07 | [Github](https://github.com/Alibaba-NLP/WebAgent) |
| [**WebDancer: Towards Autonomous Information Seeking Agency**](https://arxiv.org/abs/2505.22648) | arXiv | 2025-05 | [Github](https://github.com/Alibaba-NLP/WebAgent) |

## 奠基性工作

*Agent 蒸馏所依托的经典工作：知识蒸馏与策略蒸馏、模仿学习、推理蒸馏。*

|  标题  |   发表  |   日期   | 代码 | 数据 |
|:--------|:--------:|:--------:|:--------:|:--------:|
| [**Small Models Struggle to Learn from Strong Reasoners**](https://arxiv.org/abs/2502.12143) | Findings of ACL | 2025-02 |
| [**DistiLLM: Towards Streamlined Distillation for Large Language Models**](https://arxiv.org/abs/2402.03898) | ICML | 2024-02 |
| [**MiniLLM: Knowledge Distillation of Large Language Models**](https://arxiv.org/abs/2306.08543) | ICLR | 2023-06 | [Github](https://github.com/microsoft/LMOps) |
| [**Orca: Progressive Learning from Complex Explanation Traces of GPT-4**](https://arxiv.org/abs/2306.02707) | arXiv | 2023-06 |
| [**Distilling Step-by-Step! Outperforming Larger Language Models with Less Training Data and Smaller Model Sizes**](https://arxiv.org/abs/2305.02301) | Findings of ACL | 2023-05 | [Github](https://github.com/google-research/distilling-step-by-step) |
| [**Reflexion: Language Agents with Verbal Reinforcement Learning**](https://arxiv.org/abs/2303.11366) | NeurIPS | 2023-03 | [Github](https://github.com/noahshinn/reflexion) |
| [**ReAct: Synergizing Reasoning and Acting in Language Models**](https://arxiv.org/abs/2210.03629) | ICLR | 2022-10 |
| [**Sequence-Level Knowledge Distillation**](https://arxiv.org/abs/1606.07947) | EMNLP | 2016-06 |
| [**Policy Distillation**](https://arxiv.org/abs/1511.06295) | ICLR | 2015-11 |
| [**Distilling the Knowledge in a Neural Network**](https://arxiv.org/abs/1503.02531) | NeurIPS Workshop | 2015-03 |
| [**A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning (DAgger)**](https://proceedings.mlr.press/v15/ross11a.html) | AISTATS | 2011-04 |

## 基准与评测

*评测蒸馏后学生 Agent 的常用 Agentic 基准。*

|  标题  |   发表  |   日期   | 代码 | 数据 |
|:--------|:--------:|:--------:|:--------:|:--------:|
| [**SkillsBench: Benchmarking How Well Agent Skills Work across Diverse Tasks**](https://arxiv.org/abs/2602.12670) | arXiv | 2026-02 |
| [**AgentHarm: A Benchmark for Measuring Harmfulness of LLM Agents**](https://arxiv.org/abs/2410.09024) | ICLR | 2024-10 |
| [**LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory**](https://arxiv.org/abs/2410.10813) | ICLR | 2024-10 | [Github](https://github.com/xiaowu0162/LongMemEval) |
| [**The Berkeley Function Calling Leaderboard (BFCL): From Tool Use to Agentic Evaluation of Large Language Models**](https://gorilla.cs.berkeley.edu/leaderboard.html) | ICML | 2025-02 | [Page](https://gorilla.cs.berkeley.edu/leaderboard.html) |
| [**ToolSandbox: A Stateful, Conversational, Interactive Evaluation Benchmark for LLM Tool Use Capabilities**](https://arxiv.org/abs/2408.04682) | Findings of NAACL | 2024-08 | [Github](https://github.com/apple/ml-tool-sandbox) |
| [**AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents**](https://arxiv.org/abs/2406.13352) | NeurIPS | 2024-06 | [Github](https://github.com/ethz-spylab/agentdojo) |
| [**AppWorld: A Controllable World of Apps and People for Benchmarking Interactive Coding Agents**](https://arxiv.org/abs/2407.18901) | ACL | 2024-07 | [Github](https://github.com/StonyBrookNLP/appworld) |
| [**τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains**](https://arxiv.org/abs/2406.12045) | ICLR | 2024-06 | [Github](https://github.com/sierra-research/tau-bench) |
| [**OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments**](https://arxiv.org/abs/2404.07972) | NeurIPS | 2024-04 | [Github](https://github.com/xlang-ai/OSWorld) |
| [**GAIA: A Benchmark for General AI Assistants**](https://arxiv.org/abs/2311.12983) | arXiv | 2023-11 |
| [**SWE-bench: Can Language Models Resolve Real-World GitHub Issues?**](https://arxiv.org/abs/2310.06770) | ICLR | 2023-10 | [Github](https://github.com/princeton-nlp/SWE-bench) |
| [**AgentBench: Evaluating LLMs as Agents**](https://arxiv.org/abs/2308.03688) | ICLR | 2023-08 | [Github](https://github.com/THUDM/AgentBench) |
| [**WebArena: A Realistic Web Environment for Building Autonomous Agents**](https://arxiv.org/abs/2307.13854) | ICLR | 2023-07 | [Github](https://github.com/web-arena-x/webarena) |
| [**API-Bank: A Comprehensive Benchmark for Tool-Augmented LLMs**](https://arxiv.org/abs/2304.08244) | EMNLP | 2023-04 | [Github](https://github.com/AlibabaResearch/DAMO-ConvAI) |

## 代码库与训练框架

- [**Nardien/agent-distillation**](https://github.com/Nardien/agent-distillation) — *Agent Distillation*（NeurIPS 2025）官方实现：将 LLM Agent 蒸馏到 0.5B–7B 学生模型（带检索与代码工具）。
- [**SalesforceAIResearch/xLAM**](https://github.com/SalesforceAIResearch/xLAM) — AgentOhana 统一轨迹管线与 xLAM 大型动作模型家族。
- [**OpenBMB/ToolBench**](https://github.com/OpenBMB/ToolBench) — ToolLLM 的数据、训练与评测（16,000+ 真实 API）。
- [**THUDM/AgentTuning**](https://github.com/THUDM/AgentTuning) — AgentInstruct 数据集与 AgentLM 模型。
- [**allenai/lumos**](https://github.com/allenai/lumos) — 统一数据格式的模块化开源语言 Agent。
- [**Alibaba-NLP/WebAgent**](https://github.com/Alibaba-NLP/WebAgent) — WebDancer / WebSailor / WebShaper / WebWatcher 等 Web Agent 训练方案。
- [**FoundationAgents/AFlow**](https://github.com/FoundationAgents/AFlow) — 基于蒙特卡洛树搜索的 Agentic 工作流自动生成。
- [**huggingface/smolagents**](https://github.com/huggingface/smolagents) — 支持 MCP 的轻量级 Agent 框架，AgentDistill 的学生运行时。
- [**huggingface/trl**](https://github.com/huggingface/trl) — SFT / DPO / GRPO 训练器，内含用于 On-Policy 蒸馏的 GKD。
- [**arcee-ai/DistillKit**](https://github.com/arcee-ai/DistillKit) — 通用 logits 知识蒸馏工具包。

## 相关 Awesome 清单

- [**Tebmer/Awesome-Knowledge-Distillation-of-LLMs**](https://github.com/Tebmer/Awesome-Knowledge-Distillation-of-LLMs) — LLM 知识蒸馏：算法、技能、垂直领域。
- [**nick7nlp/Awesome-LLM-On-Policy-Distillation**](https://github.com/nick7nlp/Awesome-LLM-On-Policy-Distillation) — LLM On-Policy 蒸馏（OPD 综述配套阅读清单）。
- [**e2b-dev/awesome-ai-agents**](https://github.com/e2b-dev/awesome-ai-agents) — AI 自主 Agent 全景。
- [**kyrolabs/awesome-agents**](https://github.com/kyrolabs/awesome-agents) — LLM Agent 框架、基准与公司。

## 参与贡献

欢迎贡献！如果发现遗漏的论文、失效链接或新的分类维度，请 **提交 issue 或 PR**——提交前请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。

## ⭐ Star 历史

<a href="https://star-history.com/#vipcong816/awesome-agent-distillation&Date">
  <img src="https://api.star-history.com/svg?repos=vipcong816/awesome-agent-distillation&type=Date" alt="Star History Chart">
</a>

## 许可证

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](LICENSE)

在法律允许的最大范围内，作者已放弃本作品的全部著作权及相关邻接权利——详见 [LICENSE](LICENSE)。
