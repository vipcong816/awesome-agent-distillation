# Awesome Agent Distillation（Agent 蒸馏精选清单）

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![](https://img.shields.io/badge/PRs-Welcome-red)
![](https://img.shields.io/github/last-commit/vipcong816/awesome-agent-distillation?color=green)
![](https://img.shields.io/github/stars/vipcong816/awesome-agent-distillation?style=social)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)

<p align="center"><sub>35 个条目 · 每篇附一句话解读 · 仅收录 2026 年及以后 · 更新于 2026-12-15</sub></p>

<p align="center"><a href="README.md"><b>English</b></a> | <b>中文</b></p>

全网第一份 **Agent 蒸馏（Agent Distillation）** 精选清单——将 **教师 Agent**（如前沿大模型 Agent）的任务解决能力迁移给 **学生 Agent**（更小、开源或可自我进化），并使知识持久保留在学生的 **模型参数**、**外部件（Artifact：记忆 / 技能 / 工具）** 或 **执行框架（Harness：工作流与执行逻辑）** 之中。

> 📌 **收录范围**：聚焦前沿——仅收录 **2026 年及以后首次公开** 的工作。

*本清单受 [Awesome-Knowledge-Distillation-of-LLMs](https://github.com/Tebmer/Awesome-Knowledge-Distillation-of-LLMs) 与 [Awesome-LLM-On-Policy-Distillation](https://github.com/nick7nlp/Awesome-LLM-On-Policy-Distillation) 启发。欢迎 star ⭐️ 关注更新。*

## 💡 最新动态

- **2026-12-15**：✍️ 所有条目新增一句话解读——清单同时也是一份阅读指南。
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

- **[A Comprehensive Survey of Agent Distillation across Models, Artifacts, and Harnesses](https://arxiv.org/abs/2609.36630)**  
  <sub>arXiv · 2026-09</sub>  
  Agent 蒸馏领域第一篇统一综述：将其形式化为教师与学生 Agent 之间的持久知识迁移，按知识存留位置（模型 / 外部件 / 执行框架）组织全领域，并给出部署效用的评测协议。

- **[Self-Improvements in Modern Agentic Systems: A Survey](https://arxiv.org/abs/2607.13104)**  
  <sub>arXiv · 2026-07</sub>  
  综述现代 Agentic 系统的自我改进机制——从单轮反思到跨任务经验复用与自蒸馏，看 Agent 如何把自身经验转化为持久收益。

- **[A Survey of On-Policy Distillation for Large Language Models](https://arxiv.org/abs/2604.00626)**  
  <sub>arXiv · 2026-04 · [Github](https://github.com/nick7nlp/Awesome-LLM-On-Policy-Distillation)</sub>  
  LLM On-Policy 蒸馏综述——在学生自身生成上施加教师监督。本清单在模型层面的姊妹读物。

## 参数化蒸馏

*蒸馏知识被内化到学生模型的参数中。*

### 轨迹蒸馏

*离线策略学习：在教师生成的 思考–行动–观察 轨迹上做监督微调（即 Agent Tuning）。*

- **[SmartAD: Capacity-Aligned Agent Distillation for Small Language Models](https://aclanthology.org/2026.findings-acl.1349/)**  
  <sub>Findings of ACL · 2026-07</sub>  
  在多条正确教师轨迹中挑选学生 NLL 最低（对学生最友好）的一条，并对动作与最终决策片段加权损失——面向 1.5B–3B Agent 的容量对齐蒸馏。

### On-Policy 与 RL 蒸馏

*学生在 **自身** 轨迹上学习：教师纠错、logits 对齐、自蒸馏，或在学生 rollout 上的 RL 式更新。*

- **[DTDD: Divergence-Triggered Dynamic Distillation for Reliable On-Policy Supervision](https://arxiv.org/abs/2610.19302)**  
  <sub>arXiv · 2026-10</sub>  
  当分段级师生散度飙升时触发教师接管：回退到分段起点、由教师补完轨迹、对教师后缀做行为克隆。稳定长程训练，相比离线 SFT+OPD 串行成本约减半。

- **[Harness-Aware Distillation for Small Language Model Agents (HAD)](https://arxiv.org/abs/2610.02858)**  
  <sub>arXiv · 2026-10</sub>  
  只蒸馏教师在执行框架（harness）之外真正贡献的部分：对比教师在有/无 harness 信息下的动作（并做有效性校验），让学生不再模仿运行时本已提供的能力。无效循环更少、错误恢复更强——无需奖励或标签。

- **[AgentOPSD: Recursive Self-Distillation for Agentic Reinforcement Learning](https://arxiv.org/abs/2608.05987)**  
  <sub>arXiv · 2026-08 · [Github](https://github.com/ZethWang/AgentOPSD)</sub>  
  无 critic 的递归轮次级信用分配：将 token 级师生 log-prob 差聚合为对轮次质量的贝叶斯信念。Qwen2.5-7B 在 ALFWorld 达 89.1% 成功率，且无需额外 rollout。

- **[When Privileged Guidance Misaligns: State-Matched Routing and Contextualized Self-Distillation for Multi-Turn Agents (SMRC-SD)](https://arxiv.org/abs/2608.05219)**  
  <sub>arXiv · 2026-08 · [Github](https://github.com/liujunzhuo/SMRC-SD)</sub>  
  当学生到达参考轨迹未覆盖的状态时，特权示范会产生误导。SMRC-SD 仅在状态匹配的轮次施加特权蒸馏，并构造状态条件的教师上下文——ALFWorld 成功率 0.746 → 0.865（Qwen3-1.7B）。

- **[Agentic Reinforcement Learning with Observation-Calibrated Self-Distillation](https://arxiv.org/abs/2608.04788)**  
  <sub>arXiv · 2026-08</sub>  
  用环境观测校准自蒸馏信号，使特权指导与学生在 agentic RL 中实际观察到的状态保持一致。

- **[Look Ahead Before You Distill: Future Trajectory Validation of Teacher Guidance for Agentic On-Policy Distillation (FutureBridge-OPD)](https://arxiv.org/abs/2608.01953)**  
  <sub>arXiv · 2026-08 · [Github](https://github.com/ChenChiShui/FutureBridge-OPD)</sub>  
  在高分歧状态执行一小段教师「桥梁」轨迹，仅当学生后续延续确实变好才保留——用未来效果验证指导价值。ALFWorld / WebShop / ScienceWorld 上较 vanilla OPD 平均 +16.6 分（32B→1.7B）。

- **[TurnOPD: Making On-Policy Distillation Turn-Aware for Efficient Long-Horizon Agent Training](https://arxiv.org/abs/2607.05804)**  
  <sub>arXiv · 2026-07</sub>  
  将蒸馏监督从平坦的 token 级改为轮次级粒度，提升长程 Agent 训练效率。

- **[Multi-Turn On-Policy Distillation with Prefix Replay](https://arxiv.org/abs/2607.04763)**  
  <sub>arXiv · 2026-07</sub>  
  通过跨轮次重放学生前缀，让教师监督始终对齐学生在多轮交互中实际到达的状态。

- **[ATOD: Annealed Turn-Aware On-Policy Distillation for Multi-Turn Agentic Tasks](https://arxiv.org/abs/2606.27814)**  
  <sub>arXiv · 2026-06</sub>  
  随轮次退火蒸馏强度——早期强教师指导，学生变强后逐渐放松——面向多轮 agentic 任务。

- **[OPID: On-Policy Skill Distillation for Agentic Reinforcement Learning](https://arxiv.org/abs/2606.26790)**  
  <sub>arXiv · 2026-06 · [Github](https://github.com/jinyangwu/OPID)</sub>  
  从已完成的 on-policy 轨迹中挖掘层级技能（episode 级工作流 + step 级关键决策），在技能增强上下文下对同一回复重新打分，将 log-prob 变化作为自蒸馏优势叠加到结果 RL 之上。

- **[Multi-Turn Agent Self-Distillation with Compressed Hindsight (HERO)](https://arxiv.org/abs/2606.11559)**  
  <sub>arXiv · 2026-06</sub>  
  发现把完整成功示范作为特权上下文反而会 *损害* 多轮自蒸馏——学生因盲目照抄后续动作而被错误奖励。压缩后的轮次级事后反馈（"Hint"）仅用 1/8 的 rollout 即可匹敌 GRPO（τ-bench、WebShop）。

- **[StepOPSD: Step-Aware Online Preference Self-Distillation for Agent Reinforcement Learning](https://arxiv.org/abs/2605.27140)**  
  <sub>Findings of EMNLP · 2026-05</sub>  
  从 Agent 自身 rollout 构建步级偏好对，提供比轨迹级 RL 优势更细粒度的信用分配。

- **[HINT-SD: Targeted Hindsight Self-Distillation for Long-Horizon Agents](https://arxiv.org/abs/2605.17873)**  
  <sub>Findings of EMNLP · 2026-05</sub>  
  有选择地注入事后提示——只在真正改变决策的轮次——而非让教师处处条件于完整事后信息。

- **[Self-Distilled Agentic Reinforcement Learning](https://arxiv.org/abs/2605.15155)**  
  <sub>arXiv · 2026-05</sub>  
  策略在 agentic RL 中自我教学：特权自教师为学生的自身轨迹打分，无需外部教师模型即可获得稠密监督。

- **[Revisiting DAgger in the Era of LLM Agents](https://arxiv.org/abs/2605.12913)**  
  <sub>arXiv · 2026-05</sub>  
  在 LLM Agent 时代重新审视经典 DAgger（在学生访问的状态上迭代式专家重标注），厘清专家纠偏何时优于离线轨迹 SFT 与 on-policy 变体。

- **[SOD: Step-wise On-Policy Distillation for Small Language Model Agents](https://arxiv.org/abs/2605.07725)**  
  <sub>arXiv · 2026-05</sub>  
  错误的工具调用会级联放大并污染教师监督；SOD 按步级师生散度自适应重加权蒸馏强度，在工具导致的状态漂移后削弱误导信号。0.6B 学生在 AIME 2025 达 26.13%（avg@32）。

- **[TCOD: Exploring Temporal Curriculum in On-Policy Distillation for Multi-Turn Autonomous Agents](https://arxiv.org/abs/2604.24005)**  
  <sub>arXiv · 2026-04</sub>  
  在 OPD 中引入时间课程——安排先蒸馏哪些轮次——面向多轮自主 Agent。

- **[Skill-SD: Skill-Conditioned Self-Distillation for Multi-turn LLM Agents](https://arxiv.org/abs/2604.10674)**  
  <sub>arXiv · 2026-04</sub>  
  将 Agent 自身完成的轨迹总结为紧凑的自然语言技能，仅作为教师的动态特权信息，学生始终在普通任务提示下行动；重要性加权的 reverse-KL 保证训练稳定。AppWorld / Sokoban 上较 GRPO +14.0% / +10.9%。

- **[Self-Distilled Reasoner: On-Policy Self-Distillation for Large Language Models](https://arxiv.org/abs/2601.18734)**  
  <sub>arXiv · 2026-01</sub>  
  On-policy 自蒸馏的基础范式：特权自教师（可见参考上下文）在学生自身 rollout 上做 token 级监督——2026 年多数 agentic 变体都建立在它之上。

## 外部件蒸馏

*蒸馏知识被外置为 **可复用外部件**——经验与记忆、技能库、工具、MCP Box、行为指南——无需更新权重即可挂载到学生 Agent 上。*

- **[Agent Memory Distillation: Empowering Small LLM Agents with Hierarchical Teacher Memory](https://arxiv.org/abs/2608.07169)**  
  <sub>arXiv · 2026-08</sub>  
  将教师 Agent 的层级化记忆蒸馏进小型 LLM Agent——无需访问教师权重即可迁移「该记住什么」。

- **[SKILL-KD: Contrastive Skill Distillation for LLM Agents](https://arxiv.org/abs/2607.28048)**  
  <sub>arXiv · 2026-07</sub>  
  对比式技能蒸馏：将学生行为拉向教师验证过的成功技能、推离失败模式。

- **[ClawTrace: Cost-Aware Tracing for LLM Agent Skill Distillation](https://arxiv.org/abs/2604.23853)**  
  <sub>arXiv · 2026-04</sub>  
  在预算约束下决定哪些教师行为值得蒸馏——将蒸馏出的技能回溯到其单位成本效用。

- **[From Multi-Agent to Single-Agent: When Is Skill Distillation Beneficial?](https://arxiv.org/abs/2604.01608)**  
  <sub>arXiv · 2026-04</sub>  
  分析何时把多智能体系统压缩成单个蒸馏 Agent 是划算的，何时多智能体结构本身就是知识。

## 执行框架与工作流蒸馏

*蒸馏知识被固化到 **执行框架**——工作流、Agent 图、控制器、路由与恢复逻辑——而非权重或外部件中。*

- **[FlowScout: From Execution Feedback to Reliable Tool-Using Agent Workflows](https://arxiv.org/abs/2608.10039)**  
  <sub>arXiv · 2026-08</sub>  
  将执行反馈转化为越来越可靠的工具调用工作流——把运行时被验证有效的做法蒸馏回工作流结构。

- **[Agent Harness Distillation: Inference-Time Harness Extraction and Exploitation in Autonomous Multi-Agent Systems](https://arxiv.org/abs/2607.28147)**  
  <sub>arXiv · 2026-07</sub>  
  在推理时从成功的多智能体运行中抽取可复用的执行框架，并在新任务上加以利用——无需重新训练。

## 基准与评测

*评测蒸馏后学生 Agent 的 2026 年 Agentic 基准。*

- **[E-Bench: Benchmarking Multi-Step Tool-Use Agents in Real-World Product Scenarios](https://arxiv.org/abs/2607.23722)**  
  <sub>arXiv · 2026-07</sub>  
  323 个真实产品场景（王者荣耀、QQ 音乐、腾讯会议）中的多步状态变更工具任务，以确定性数据库 diff 判分；最强模型的可靠性 Pass^3 也不到 60%。

- **[MCPEvol-Bench: Benchmarking LLM Agent Performance Across Dynamic Evolutions of MCP Servers](https://arxiv.org/abs/2607.14642)**  
  <sub>arXiv · 2026-07</sub>  
  衡量 MCP 服务器接口持续演化时 Agent 的适应力（11 种变异算子 × 123 个服务器）；前沿模型在演化后的工具集上准确率下降 13–14%。

- **[ComplexMCP: Evaluation of LLM Agents in Dynamic, Interdependent, and Large-Scale Tool Sandbox](https://arxiv.org/abs/2605.10787)**  
  <sub>arXiv · 2026-05 · [Github](https://github.com/AIDC-AI/complex-mcp)</sub>  
  7 个有状态沙盒中 300+ 相互依赖的 MCP 工具，含动态状态与 API 故障注入；顶级模型成功率不足 60%，远低于人类的 90%+。

- **[ProEvolve: The World Won't Stay Still — Programmable Evolution for Agent Benchmarks](https://arxiv.org/abs/2603.05910)**  
  <sub>arXiv · 2026-03</sub>  
  用类型化关系图让环境演化可编程——从一个种子环境生长出 200 个环境与 3000 个任务沙盒。

- **[Gaia2: Benchmarking LLM Agents on Dynamic and Asynchronous Environments](https://arxiv.org/abs/2602.11964)**  
  <sub>arXiv · 2026-02</sub>  
  GAIA 的继任者：动态异步场景，含时间约束、噪声事件与多 Agent 协作；动作级验证器使其可直接用于 RLVR。GPT-5 (high) 最高仅 42% pass@1。

- **[SkillsBench: Benchmarking How Well Agent Skills Work across Diverse Tasks](https://arxiv.org/abs/2602.12670)**  
  <sub>arXiv · 2026-02</sub>  
  专门衡量 Agent 技能在多样任务上的实际效果——技能蒸馏主张所缺的评测层。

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
