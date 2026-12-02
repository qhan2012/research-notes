---
rating: 4.5
tags:
  - human-ai
  - orchestration
  - rsi
  - strategy
  - verification
---

# Prompt和Skill之后，我们可能都得学一点「AI管理学」。

**作者：** 数字生命卡兹克  
**日期：** 2026-12-02  
**Type:** Insight  
**Source:** [作者发布全文](https://www.woshipm.com/ai/6503829.html) · [X](https://x.com/khazix0918/status/2127977232861974939) · [Source record](source.md)

## TL;DR

当执行智能可以大量调用，人类的稀缺能力可能转向目标定义、协作结构、可信验证、资源调度、经验制度化以及权力治理。对 RSI 的启发是：不只积累上下文经验，也研究如何将稳定经验转化为可验证、可执行的系统机制。

## Key Insights

- Agent 数量并不等于有效产出；人工验收、依赖和共享错误可能成为瓶颈。
- 独立探索与共享上下文各有用途。过早共享结论可能减少独立证据。
- 生成速度越快，验证与终止机制越重要。
- 对重复出现的错误，作者倾向优先建立自动检查，而非不断追加文字指导。
- 组织可以继承经验，也可能放大错误和偏见，需要允许纠正并限制权限。

## Technical Details

这是管理与系统设计的观点文章，没有提出可复现的 Agent 算法或受控实验。

| 原文主题（第三至八节） | 对应工程问题 |
| --- | --- |
| 问题定义 | Goal specification、价值与完成条件 |
| 系统抽象 | Task decomposition、依赖与上下文边界 |
| 真值构建 | Independent verification、现实反馈 |
| 资源配置 | Budget-aware scheduling、停止规则 |
| 制度设计 | 将重复经验转为规则、检查与工具 |
| 价值治理 | 授权范围、不可突破的约束 |

第二节的思想实验假定 3,000 个 Agent，每个结果需要人工验收一分钟，一轮即消耗 50 小时；若每个任务有 1% 概率需要人工决策，期望每轮出现 30 个决策请求。这些只是给定假设下的算术示例，不是规模化实验结果。

第七节强调将重复错误转为检查、测试或约束；第八节讨论决策权与目标边界。第六节关于按风险控制审查深度与轮次的实践是作者经验，没有报告严格的边际收益测量。

## Critical Analysis

以下为独立分析。

- 自动化规则不是事实本身。错误规则被广泛执行可能比偶发模型错误造成更大损失；应保存证据、适用条件、反例和撤销路径。
- 独立调用不保证统计独立；相同模型、训练分布和错误数据可能产生相关失败。多模型一致也不等于正确。
- 可执行约束适合明确不变量，不适合将有例外的启发式经验一律硬编码。开放性任务仍需判断与探索。
- 验证成本可能与生成成本一起增长。应衡量真实业务结果、false accept、false reject、人工介入和完整生命周期成本。
- 自动修改自身验收标准、权限或预算会形成 reward hacking 风险；学习资产不能自行授权其晋升。
- 文章以组织类比为主，尚无实证证明六项能力的充分性，也不证明单人能有效组织 3,000 个 Agent。

## Takeaways

以下为 Groove / RSI 的工程研究延伸，并非原文已有的实现。

### A. Experience-to-Executable-Policy

| 资产形式 | 作用 | 适用条件 |
| --- | --- | --- |
| KB | 保存事实、证据与适用环境 | 可复核事实 |
| Strategy | 指导条件化决策 | 开放性判断、有例外 |
| Skill | 封装可复用操作 | 稳定操作流程 |
| Verifier | 产生独立检查结果 | 存在可靠 oracle 或明确性质 |
| Runtime constraint | 阻断违反不变量的行为 | 必须满足、可执行的边界 |

这不是必须逐级晋升的层级，也不表示所有经验最终都应变成代码。按知识性质、验证成本、例外频率和误拒风险选择资产形式。

例如，GPU 优化中跳过数值检查的失败，可形成带证据的 KB、适用条件明确的 Strategy、验证 Skill、独立数值 Verifier 或由 Runtime 执行的硬性验收门禁。

### B. Context-level vs. Harness-level RSI

Context-level 更新 KB、Strategy、Skill；Harness-level 则提出 verifier、policy 或 workflow 的变更。保持现有 stateless roles 和显式 RunContext，不允许候选资产直接修改受保护的目标、验收门槛和权限。

推荐闭环：观察失败 → 提出最小改动 → 独立评测 → 受控晋升或拒绝 → 记录版本与证据 → 必要时回滚。Verifier 本身的改动必须使用独立且冻结的外层评测验证，而不是由新 verifier 自证可靠。

### C. Controlled comparison

对同类重复错误，比较四组：

| Arm | Intervention |
| --- | --- |
| A | 无新增资产 |
| B | 自然语言 Strategy |
| C | 可执行 Skill |
| D | 独立 Verifier / gate |

固定 Model、任务、环境和预算；开发集用于产生候选，未见任务及反例用于检验泛化。指标包含重复错误率、false accept/reject、完成率、资源成本、人工介入以及负迁移。不要将拒绝更多候选等同于性能提升。

### D. Resource allocation

先通过低成本实验或静态检查筛选候选，再用高成本验证确认收益。预算与终止约束由 Orchestrator 强制执行；策略可以建议如何分配剩余资源，但不能越权扩大资源上限。

相关笔记：[Your Ambition is your Agent's Bottleneck](../agent-ambition-bottleneck/summary.md) · [Claude Code verification](../claude-code-verification/summary.md) · [UCE](../unified-context-evolution/summary.md) · [Correction-driven learning](../learn-anything-fast/summary.md)。

## Rating rationale

4.5/5：将目标、协作、验证、预算、经验制度化和治理组织成连贯的设计框架，尤其具有把经验转为可执行约束的实践价值；主要依据思想实验、类比及个人经验，缺少受控研究与具体算法，因此不评满分。
