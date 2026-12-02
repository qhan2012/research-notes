---
rating: 4.0
tags:
  - product-strategy
  - human-ai
  - agent-harness
  - visualization
---

# Software Ate the World. Now It's Starving to Death.

**Author:** Andrew Wilkinson  
**Published:** 2026-11-30 (reported)  
**Type:** Insight  
**Source:** [Original](https://x.com/awilkinson/status/2127434438682542350) · [Chinese translation](https://promangofund.com/ai/trends/wilkinson-software-starving) · [Source record](source.md)

## TL;DR

作者预测，AI 降低软件供给成本并占据用户入口，将削弱传统 SaaS 的定价能力。软件使用量增长与软件供应商利润增长不必同步。这是商业模式假说，不是已验证的产业结论。

## Key Insights

- 通用 Agent 可能吸收独立产品的功能，竞争发生在用户入口而不仅是功能层。
- 人工操作减少可能使按席位收费承压。
- 定制生成与自动迁移可能降低切换摩擦，但并不必然消除所有切换成本。
- 当生成成本下降，产品价值是否随模型能力提升而增强，是值得持续检验的问题。

## Technical Details

原文是行业观点文章，没有 benchmark、受控实验或可复现的系统实现。

| 原文主题（据中文翻译） | 作者主张 |
| --- | --- |
| 功能与产品 | 模型平台可将原本独立收费的功能整合到通用入口 |
| 开源克隆与按需生成 | 竞争可能从替换应用转向直接完成用户任务 |
| 专注作为护城河 | 自动化开发可能降低平台进入细分市场的成本 |
| 席位定价与 Agent API | 自动化降低人工席位需求；简单接口也面临替代 |
| 商品化与产业价值 | 作者预期规模化算力、现实资产、专有网络与分销仍有优势 |

作者以软件克隆案例、历史产业类比和生成速度外推支持上述判断。原文的时间表是条件性预测，并非实测结果；所举企业案例没有在本笔记中逐项核实。

## Critical Analysis

以下为独立分析，而非作者原文结论。

- **Development cost ≠ total cost of ownership.** 生成原型与长期运营存在差距。数据迁移、异常处理、安全、合规、可用性、版本兼容、支持和回滚都需要投入。
- **Feature parity ≠ production readiness.** 功能演示不能证明精度、性能、可靠性和可维护性等非功能需求。对 GPU 软件、EDA、数据库等尤其如此。
- **Switching friction is heterogeneous.** 低风险、短期、独立任务容易被生成式软件替代；共享业务状态、权限模型、监管记录和外部依赖可能仍然需要稳定的系统边界。
- **Unit economics vs market size.** 单位价格下降不必导致产业总收入或利润下降；需求扩张、使用量收费及新的服务模式可能改变结果。作者未建立定量模型。
- **Agent platform competition.** 入口优势会受到多模型选择、开放协议、本地执行和供应商替换的挑战。模型能力增长并不自动证明价值永久集中。
- **Evidence quality.** 原文多为案例与类比，缺少反事实及代表性抽样；中文译者还指出一项市值数据不准确。不引用未经独立核实的具体公司财务数字作为论证依据。

## Takeaways

以下为从文章延伸的通用产品设计与工程建议，尚未实测。

### A. Model capability stress test

对每项产品能力提出三个问题：

1. 模型能力增强时，用户是否还需要该能力作为独立产品？
2. 产品是否拥有模型单靠生成代码无法获得的资源、可信状态、验证机制或低摩擦的执行路径？
3. 更强的模型能否使产品交付更多经过验证的用户成果，而非仅增加生成内容？

比较固定界面、Agent 调用已有应用、Agent 按需生成交互界面三种路径。按需生成不意味着业务状态也应是临时的；保留 durable data、权限、审计与执行契约，允许展示和反馈层动态变化。

### B. Evaluate differentiation instead of counting features

| Candidate capability | How to test |
| --- | --- |
| Terminal access / session navigation | 与现有终端和手机客户端比较任务完成步骤 |
| Dynamic human-agent interaction | 衡量用户理解与决策正确率、反馈时间 |
| Dedicated physical controls | 测量唤醒到干预的时间、误操作、携带及操作摩擦 |
| Trusted execution / verification | 测量越权阻断、错误发现及可追溯性 |
| Long-running agent coordination | 测量恢复成功率、等待决策时间、遗漏与重复干预 |

专用硬件并不天然构成护城河。其价值需要通过相同任务、相同 Agent 能力下的真实用户体验对照证明。不要把原型的新颖性等同于持续付费意愿。

### C. Implications for agent harness

在生成与执行之间保留清晰的验证、状态及权限边界；不要把特定模型、固定 UI 或大量功能当作唯一竞争优势。测量每个经过验证的成果所需总成本、人工介入和维护成本，而非只统计生成速度。把模型升级作为周期性产品压力测试，而不是假设某一技术层永远稀缺。

相关笔记：[The unreasonable effectiveness of HTML](../unreasonable-effectiveness-of-html/summary.md) · [Your Ambition is your Agent's Bottleneck](../agent-ambition-bottleneck/summary.md) · [Claude Code verification](../claude-code-verification/summary.md)。

## Rating rationale

4.0/5：提出了模型能力增长、软件商品化、入口控制与收费模式之间的有价值联系，能够转化为可检验的产品战略问题。但主要是观点和预测，案例证据未经系统验证，也未充分论证复杂软件的生命周期成本，因此不评更高分。
