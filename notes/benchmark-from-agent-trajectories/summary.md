---
rating: 4.5
tags:
  - evaluation
  - rsi
  - verification
  - agent-harness
  - observability
---

# 大bench时代生存指南

**Author:** James Zhu  
**Published:** 2026-11-27  
**Type:** Engineering  
**Source:** [Original](https://x.com/jameszhu1102/status/2126350662892138733) · [全文镜像](https://www.nitter.gq/JamesZhu1102/article/2126350662892138733) · [Source record](source.md)

## TL;DR

从真实 Agent 交互中寻找有价值的能力缺口，抽取可独立求解的任务，恢复初始信息和执行环境，通过新 Agent 的试跑与可靠的验收机制不断修正评测任务。比直接追求大型 Benchmark 更重要的是先做好一道有明确价值的题。

## Key Insights

- 在模型犯错前，解决问题所需信息应当已经可获得；后续新增需求不能作为原任务的真值。
- 任务粒度应由能力缺口决定，而不是盲目增加任务长度。
- 评测任务的可靠性依赖环境、参考解、验收标准与轨迹审计共同成立。

## Technical Details

### 1. From trajectory to task

根据原文的“找”“切”“造环境”“跑”以及后续 verifier 和轨迹检查部分，整理为六阶段工程流程：

| Stage | Output |
| --- | --- |
| Find | 高价值失败案例及其原始证据 |
| Slice | 具有明确起始条件和交付物的任务 |
| Reconstruct | 初始上下文、工作区、依赖和工具 |
| Run | 全新上下文的独立尝试及轨迹 |
| Verify | 评分程序、参考解及判定依据 |
| Refine | 根据试跑诊断修订任务、环境或检查 |

来源：[原文镜像](https://www.nitter.gq/JamesZhu1102/article/2126350662892138733)。最后两个名称为本笔记的流程归纳，并非声称原文定义了一个命名算法。

原始失败不必在新环境中再次出现。若新 Agent 成功，应检查环境是否失真、是否提示过多、模型是否已具备该能力、失败是否具有随机性；不能为了维持难度故意隐藏必要信息。

### 2. Task granularity

原文以 A 依赖 B/C/D 为例：若各子任务本身仍难以完成，可以分别评测；若子任务能够完成，但整合后的任务仍失败，则整体任务具有独立诊断价值。不要机械拼接难点以增加时长。自然的长程任务仍有研究价值。

### 3. Verifier and reference solution

对照原文的验收讨论，参考解用于证明任务至少存在一种可行解；verifier 负责检验交付结果，尽量避免误杀正确的替代方案或接受错误结果。分析每次试跑的实际执行证据，判断错误来自被测能力、环境还是评测设计。原文也强调内部 OOD 评测与人类判断的价值；并非要求所有开放式任务都使用二元自动判定。

## Critical Analysis

以下为独立分析。

- **Selection bias:** 从失败轨迹构建任务有意聚焦弱点，适合能力诊断，不代表真实工作负载的失败比例。需要正常成功案例、分层样本及真实任务分布。
- **Reconstruction fidelity:** 截取片段可能移除决定正确行为的早期约束，也可能把后续纠错偷偷写进题面。应保留初始快照、可见信息与版本的来源证据。
- **Solvability ≠ discrimination:** 一个参考解通过只是必要检查之一；还需不同正确解、错误解、边界输入与攻击验收逻辑的探针。困难不等于有价值，稳定通过的任务仍可作为回归测试。
- **No hindsight leakage:** 题目、测试与解答的可见范围应分别记录；从同一轨迹学习的 Skill 不应只在该轨迹衍生的题上被认定为泛化。
- **Evaluation independence:** 候选 Agent 不应能修改隐藏 oracle、评分契约或结果记录。语义评价需独立校准；开放式任务不能仅因可自动打分而改变目标。
- **Security and cost:** 真实交互可能含商业机密、个人信息和凭证。必须获得数据使用授权，保留访问边界，必要时合成替代环境；不能将内部源码或轨迹直接提交给未经授权的外部模型或公共仓库。
- 本文是工程方法论，没有提供受控实验或统计结果。下面的验证方案均为新增建议。

## Takeaways

### A. Benchmark Factory for RSI

Trajectory Store 可同时支持 Learning Factory（KB、Strategy、Skill）和 Benchmark Factory（任务、环境、评价契约）。前者改善求解能力，后者提供独立证据；不能让同一学习过程无约束地改写两边并自行认证进步。

对 GPU 优化或调试，先选择能够隔离能力缺口的可复现小任务，再逐步验证组合任务和真实 workload；将 GPU-hours、数值正确性、性能波动与任务完成质量分开记录。

### B. Minimal evaluation lifecycle

固定任务与环境版本，建立可行参考解与独立验收，先运行 pilot 诊断题目缺陷，再锁定未见任务用于确认。按原始轨迹、任务家族和变体做分组切分，避免同源任务跨集合泄漏。失败任务在实验后可以进入新的训练或开发集，但不得继续声称它们是未见测试。

### C. Reusable skill

[benchmark-builder / SKILL.md](addons/benchmark-builder/SKILL.md) 将本文启发整理为可复用的任务构建协议，增加授权、来源、环境隔离、独立 oracle、正负探针、诊断和晋升条件。默认不依赖具体 benchmark runner；若指定 Terminal-Bench / Harbor 等格式，先核对目标版本的实际 schema。

与 [harness-audit](../freehand/addons/harness-audit/SKILL.md) 配套：前者构建和验证评测任务，后者在冻结验收条件下评估 Harness 变更。两项 Skill 都是实验协议，不能代替真实执行结果。

相关笔记：[TrajectoryStore](../trajectory-store/summary.md) · [Agentic Evaluation](../agentic-evaluation/summary.md) · [Freehand](../freehand/summary.md)。

## Rating rationale

4.5/5：任务来源、粒度选择、初始环境还原与验收诊断形成完整且可复用的实践路线，补充了已有的 Agent Evaluation 研究。原文没有独立实验、质量统计或完整的可执行实现，因此不评为 5.0。
