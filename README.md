# Awesome Agent Distillation

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![](https://img.shields.io/badge/PRs-Welcome-red)
![](https://img.shields.io/github/last-commit/vipcong816/awesome-agent-distillation?color=green)
![](https://img.shields.io/github/stars/vipcong816/awesome-agent-distillation?style=social)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)

<p align="center"><sub>93 entries · 30+ with code · Updated 2026-12-15</sub></p>

<p align="center"><b>English</b> | <b>[中文](README_CN.md)</b></p>

A curated collection of papers, codebases, and resources on **Agent Distillation** — transferring task-solving competence from a **teacher agent** (e.g., a frontier-LLM agent) to a **student agent** (smaller, open-source, or self-evolving), so that the knowledge persists in the student's **model parameters**, **artifacts** (memory / skills / tools), or **harness** (workflows & execution logic).

*Inspired by [Awesome-Knowledge-Distillation-of-LLMs](https://github.com/Tebmer/Awesome-Knowledge-Distillation-of-LLMs) and [Awesome-LLM-On-Policy-Distillation](https://github.com/nick7nlp/Awesome-LLM-On-Policy-Distillation). Welcome to star ⭐️ this repo to keep track of the updates.*

## 💡 News

- **2026-12-15**: 🎉 Initial release of **awesome-agent-distillation** — 93 entries organized by the model / artifact / harness knowledge-substrate taxonomy of Agent Distillation.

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
- [Domain-Specific Distillation](#domain-specific-distillation)
    - [Tool Use & Function Calling](#tool-use--function-calling)
    - [Web & Deep-Research Agents](#web--deep-research-agents)
- [Foundations](#foundations)
- [Benchmarks & Evaluation](#benchmarks--evaluation)
- [Codebases & Frameworks](#codebases--frameworks)
- [Related Awesome Lists](#related-awesome-lists)
- [Contributing](#contributing)

## Surveys

|  Title  |   Venue  |   Date   | Code | Data |
|:--------|:--------:|:--------:|:--------:|:--------:|
| [**A Comprehensive Survey of Agent Distillation across Models, Artifacts, and Harnesses**](https://arxiv.org/abs/2609.36630) | arXiv | 2026-09 |
| [**Self-Improvements in Modern Agentic Systems: A Survey**](https://arxiv.org/abs/2607.13104) | arXiv | 2026-07 |
| [**A Survey of On-Policy Distillation for Large Language Models**](https://arxiv.org/abs/2604.00626) | arXiv | 2026-04 | [Github](https://github.com/nick7nlp/Awesome-LLM-On-Policy-Distillation) |
| [**A Survey of Self-Evolving Agents: What, When, How, and Where to Evolve on the Path to ASI**](https://arxiv.org/abs/2507.21046) | TMLR | 2025-07 |
| [**A Survey on Knowledge Distillation of Large Language Models**](https://arxiv.org/abs/2402.13116) | arXiv | 2024-02 | [Github](https://github.com/Tebmer/Awesome-Knowledge-Distillation-of-LLMs) |
| [**Knowledge Distillation: A Survey**](https://arxiv.org/abs/2006.05525) | IJCV | 2020-06 |

## Parametric Distillation

*Distilled knowledge is internalized in the student model's parameters.*

### Trajectory Distillation

*Off-policy learning: supervised fine-tuning on teacher-generated thought–action–observation trajectories (a.k.a. agent tuning).*

|  Title  |   Venue  |   Date   | Code | Data |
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

### On-Policy & RL-Based Distillation

*The student learns on its **own** trajectories: teacher corrections, logit matching, self-distillation, or RL-style updates on student rollouts.*

|  Title  |   Venue  |   Date   | Code | Data |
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

## Artifact Distillation

*Distilled knowledge is externalized as **reusable artifacts** — experience & memory, skill libraries, tools, MCP boxes, guidelines — mounted onto the student without weight updates.*

|  Title  |   Venue  |   Date   | Code | Data |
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

## Harness & Workflow Distillation

*Distilled knowledge is operationalized in the **execution harness** — workflows, agent graphs, controllers, routing and recovery logic — rather than in weights or artifacts.*

|  Title  |   Venue  |   Date   | Code | Data |
|:--------|:--------:|:--------:|:--------:|:--------:|
| [**FlowScout: From Execution Feedback to Reliable Tool-Using Agent Workflows**](https://arxiv.org/abs/2608.10039) | arXiv | 2026-08 |
| [**Agent Harness Distillation: Inference-Time Harness Extraction and Exploitation in Autonomous Multi-Agent Systems**](https://arxiv.org/abs/2607.28147) | arXiv | 2026-07 |
| [**A²Flow: Automating Agentic Workflow Generation via Self-Adaptive Abstraction Operators**](https://arxiv.org/abs/2511.20693) | arXiv | 2025-11 |
| [**Smurfs: Multi-Agent System using Context-Efficient DFSDT for Tool Planning**](https://arxiv.org/abs/2405.05955) | NAACL | 2024-05 | [Github](https://github.com/FreedomIntelligence/Smurfs) |
| [**WorkflowLLM: Enhancing Workflow Orchestration Capability of Large Language Models**](https://arxiv.org/abs/2411.05451) | arXiv | 2024-11 |
| [**AFlow: Automating Agentic Workflow Generation**](https://arxiv.org/abs/2410.10762) | ICLR | 2024-10 | [Github](https://github.com/FoundationAgents/AFlow) |
| [**Automated Design of Agentic Systems (ADAS)**](https://arxiv.org/abs/2408.08435) | ICLR | 2024-08 | [Github](https://github.com/ShengranHu/ADAS) |
| [**GPTSwarm: Language Agents as Optimizable Graphs**](https://arxiv.org/abs/2402.16823) | ICML | 2024-02 | [Github](https://github.com/metauto-ai/GPTSwarm) |

## Domain-Specific Distillation

### Tool Use & Function Calling

|  Title  |   Venue  |   Date   | Code | Data |
|:--------|:--------:|:--------:|:--------:|:--------:|
| [**ToolACE: Winning the Points of LLM Function Calling**](https://arxiv.org/abs/2409.00920) | arXiv | 2024-09 | [Github](https://github.com/Team-ACE/ToolACE) | [Data](https://huggingface.co/Team-ACE) |
| [**ToolLLM: Facilitating Large Language Models to Master 16000+ Real-World APIs**](https://arxiv.org/abs/2307.16789) | ICLR | 2023-07 | [Github](https://github.com/OpenBMB/ToolBench) |
| [**ToolAlpaca: Generalized Tool Learning for Language Models with 3000 Simulated Cases**](https://arxiv.org/abs/2306.05301) | arXiv | 2023-06 | [Github](https://github.com/tangqiaoyu/ToolAlpaca) |
| [**Gorilla: Large Language Model Connected with Massive APIs**](https://arxiv.org/abs/2305.15334) | arXiv | 2023-05 | [Github](https://github.com/ShishirPatil/gorilla) |
| [**Toolformer: Language Models Can Teach Themselves to Use Tools**](https://arxiv.org/abs/2302.04761) | NeurIPS | 2023-02 |

### Web & Deep-Research Agents

|  Title  |   Venue  |   Date   | Code | Data |
|:--------|:--------:|:--------:|:--------:|:--------:|
| [**rStar2-Agent: Agentic Reasoning Technical Report**](https://arxiv.org/abs/2508.20722) | arXiv | 2025-08 |
| [**WebWatcher: Breaking New Frontier of Vision-Language Deep Research Agent**](https://arxiv.org/abs/2508.05748) | arXiv | 2025-08 | [Github](https://github.com/Alibaba-NLP/WebAgent) |
| [**WebShaper: Agentically Data Synthesizing via Information-Seeking Formalization**](https://arxiv.org/abs/2507.15061) | arXiv | 2025-07 | [Github](https://github.com/Alibaba-NLP/WebAgent) |
| [**WebSailor: Navigating Super-human Reasoning for Web Agent**](https://arxiv.org/abs/2507.02592) | arXiv | 2025-07 | [Github](https://github.com/Alibaba-NLP/WebAgent) |
| [**WebDancer: Towards Autonomous Information Seeking Agency**](https://arxiv.org/abs/2505.22648) | arXiv | 2025-05 | [Github](https://github.com/Alibaba-NLP/WebAgent) |

## Foundations

*Classical works that Agent Distillation builds upon: knowledge & policy distillation, imitation learning, and reasoning distillation.*

|  Title  |   Venue  |   Date   | Code | Data |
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

## Benchmarks & Evaluation

*Agentic benchmarks commonly used to evaluate distilled students.*

|  Title  |   Venue  |   Date   | Code | Data |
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

## Codebases & Frameworks

- [**Nardien/agent-distillation**](https://github.com/Nardien/agent-distillation) — Official implementation of *Agent Distillation* (NeurIPS 2025): distilling LLM agents into 0.5B–7B students with retrieval & code tools.
- [**SalesforceAIResearch/xLAM**](https://github.com/SalesforceAIResearch/xLAM) — AgentOhana unified trajectory pipeline and the xLAM family of large action models.
- [**OpenBMB/ToolBench**](https://github.com/OpenBMB/ToolBench) — Data, training and evaluation for ToolLLM (16,000+ real-world APIs).
- [**THUDM/AgentTuning**](https://github.com/THUDM/AgentTuning) — AgentInstruct dataset and AgentLM models.
- [**allenai/lumos**](https://github.com/allenai/lumos) — Modular open-source language agents with unified data formats.
- [**Alibaba-NLP/WebAgent**](https://github.com/Alibaba-NLP/WebAgent) — WebDancer / WebSailor / WebShaper / WebWatcher web-agent training recipes.
- [**FoundationAgents/AFlow**](https://github.com/FoundationAgents/AFlow) — Automating agentic workflow generation via Monte Carlo Tree Search.
- [**huggingface/smolagents**](https://github.com/huggingface/smolagents) — Lightweight agent framework with MCP support, used as the student runtime in AgentDistill.
- [**huggingface/trl**](https://github.com/huggingface/trl) — SFT / DPO / GRPO trainers including GKD for on-policy distillation.
- [**arcee-ai/DistillKit**](https://github.com/arcee-ai/DistillKit) — General-purpose logit-based knowledge distillation toolkit.

## Related Awesome Lists

- [**Tebmer/Awesome-Knowledge-Distillation-of-LLMs**](https://github.com/Tebmer/Awesome-Knowledge-Distillation-of-LLMs) — Knowledge distillation of LLMs: algorithms, skills, verticals.
- [**nick7nlp/Awesome-LLM-On-Policy-Distillation**](https://github.com/nick7nlp/Awesome-LLM-On-Policy-Distillation) — On-policy distillation for LLMs (reading companion to the OPD survey).
- [**e2b-dev/awesome-ai-agents**](https://github.com/e2b-dev/awesome-ai-agents) — AI autonomous agents landscape.
- [**kyrolabs/awesome-agents**](https://github.com/kyrolabs/awesome-agents) — LLM agents frameworks, benchmarks and companies.

## Contributing

Contributions are welcome! If you find a missing paper, a wrong link, or a new taxonomy dimension, feel free to **open an issue or PR** — please read [CONTRIBUTING.md](CONTRIBUTING.md) first.

## ⭐ Star History

<a href="https://star-history.com/#vipcong816/awesome-agent-distillation&Date">
  <img src="https://api.star-history.com/svg?repos=vipcong816/awesome-agent-distillation&type=Date" alt="Star History Chart">
</a>

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](LICENSE)

To the extent possible under law, the authors have waived all copyright and related or neighboring rights to this work — see [LICENSE](LICENSE).
