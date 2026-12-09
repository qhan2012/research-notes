---
rating: 4.0
tags:
  - verification
  - security
  - memory
  - agent-harness
  - rsi
---

# Building a bug-fixing agent that proves its patches and gets better as it learns

**Authors:** Bill Jia, Ting Liu, Daniel Jacobson (Google AI & Infrastructure)  
**Published:** 2026-12-09  
**Type:** Engineering  
**Source:** [Official article](https://cloud.google.com/blog/topics/systems/bugfixagent-uses-gemini-to-automate-patch-remediation-at-scale) · [Source record](source.md)

## TL;DR

BugFixAgent 是 Google 内部基于 Gemini 的修复 Agent，接在 Mantis 扫描与分诊之后，把安全 finding、sanitizer crash 和生产 crash report 转成带回归测试、可直接 review 的代码变更。最值得借鉴的三件事：用 **bi-directional unit test** 排除“空过”测试；用**按缺陷类别检索、人工审批**的 knowledge store 从过去运行中学习；用贴近代码、经 code owner 审核的 **repository bindings** 注入团队规则。文章只给出个例数据，没有总体修复率或合并率。

## Key Insights

- **验证测试本身。** 修复后新测试必须通过；回退代码、保留测试后必须失败。两边都通过即判定为 vacuous pass，反馈给 Agent 重试。这是低成本、可直接复用的 oracle 质量检查。
- **在昂贵构建之前做便宜检查。** 提交工具先跑静态分析和一个干净上下文中的独立 critic，再编译和跑测试，失败以结构化反馈回到会话，重试预算有上限。
- **知识按类检索，而非全局 prompt。** Knowledge store 以 error category 与 defect pattern 索引，只取与当前 bug 同类的条目。
- **学习闭环有人把关。** 离线 reflection 从执行轨迹、失败提交与 reviewer 修改中起草 lessons / dead ends，自动聚类去重、丢弃一次性失误，再由工程师审核后进入 serving store。
- **本地规则由团队拥有。** 规则文件放在团队目录、走 code owner review、按路径前缀绑定，修复与 critic 都会读取。

## Technical Details

### 1. 流程（原文 intro 与 *Proving every fix with bi-directional unit tests*）

| 阶段 | 作者报告的做法 |
| --- | --- |
| 准备 | 分类缺陷，检索匹配的 knowledge 条目和 repository rules |
| 生成 | 同时提出 code fix 与 regression unit test |
| Submission gate | 静态分析 → 独立 critic（clean context）→ 编译 → 双向测试；失败返回结构化反馈；bounded retry |
| Reproducer | fuzzer / sanitizer bug 通常自带确定性复现命令，修复前后都跑；静态 finding 与生产 crash 很少有，此时以生成的回归测试作为验证 |
| 交付 | 通过双向验证和 presubmit 后进入团队 code review；engineer 可直接合并或留 inline comment 触发定向修改；无团队批准不落地 |

### 2. 双向验证

- **Forward：** 打上补丁，编译通过，现有测试与新回归测试通过。
- **Reverse：** 回退代码改动、保留新测试，在未修复基线上重跑，必须失败。
- 两个方向都通过 → vacuous pass（测试没有覆盖缺陷路径）→ 反馈要求收紧测试或修改补丁。

### 3. Knowledge store（*Learning from past mistakes with a curated knowledge store*）

- 例子：存储服务中 lookup key 含未校验的分隔符。首个补丁对分隔符做 escape，reviewer 指出这会悄悄改变 key 格式、破坏历史查询；正确做法是在 ingestion 处拒绝非法输入。这条教训被沉淀为条目。
- 作者报告：在一个 input-validation bug 上，一条 curated 条目使解决时间从 17 分钟 / 9 次提交降到不到 5 分钟 / 1 次提交，步骤减少 78%，修复质量相同。

### 4. Repository bindings（*Adapting to local team rules with repository bindings*）

- 规则文件通常少于 1,500 词，markdown，注册到路径前缀；改动或 bug 触及该路径时加载，并同时传给 critic。
- 作者报告的个例：
  - Packet handling：4 次无绑定运行都默认检查 `size >= 0`；有绑定时直接采用 16-byte header 最小值，耗时 17 → 3.5 分钟。
  - Signed integer overflow（内部配置服务）：20 → 6.4 分钟，校验集中覆盖全部 8 个受影响文件，而非 4 个。
  - Feature flag：有绑定的运行将检查放在团队 flag 框架后，并补齐 flag-on / flag-off 双分支测试（无耗时数据）。

### 5. 总体结果

原文只称对“绝大多数”尝试的 bug 产生可构建、通过检查的变更，生成补丁“已解决相当数量的问题”。没有 bug 总数、修复率、接受率、合并率或整体耗时。

## Critical Analysis

- **证据层级弱。** 所有量化数据都是单个 bug 的前后对比，样本数、方差和挑选方式未知，且 LLM 运行本身有随机性；不能把 78% 或 17 → 3.5 分钟当作系统级收益。
- **“可构建、通过检查” ≠ “正确修复”。** 原文把前者描述为 vast majority，但真正的接受率未披露。分隔符的例子恰恰说明能通过测试的补丁仍可能在语义上是错的，最终仍靠 reviewer 拦截。
- **双向测试只证明测试会被这个补丁区分，不证明覆盖了根因。** 一个窄测试也能满足 reverse check；它排除了 vacuous test，但不保证补丁完整（例如只修 4 个文件中的问题）。
- **Critic 独立性有限。** “clean context”降低了上下文污染，但若与修复者同模型，仍可能共享盲点；原文未说明模型和失败率。
- **知识库与规则的维护成本未讨论。** 没有说明条目如何过期、冲突如何处理、负迁移如何检测，也没有 held-out 评估。
- **厂商博客。** 文末推广 CodeMender、ADK 与开源 Mantis；内部系统不可复现。

## Takeaways

以下是对 agentic debug / RSI 工作的借鉴建议，并非原文验证过的结论：

1. **把双向测试作为默认 gate。** 任何“修复 + 测试”或“缩小后的 reproducer”都应在有缺陷和无缺陷两个版本上验证区分度；对数值问题（NaN、精度漂移）同样适用：reproducer 必须在坏版本上复现、在好版本上不复现。
2. **先便宜后昂贵。** 静态检查和独立 critic 放在编译 / GPU 运行之前，构建与运行失败以结构化反馈回流。
3. **按类检索经验。** 以错误类别和缺陷模式索引 lessons 与 dead ends，比把所有经验塞进 system prompt 更可控。
4. **Reflection → 自动去重 → 人工审批 → serving。** 学习闭环的晋升需要人把关，同时补上 held-out 评估与退役机制。
5. **规则贴近代码并由 owner 维护。** 路径绑定的短规则文件，与 harness 中的 skill / AGENTS.md 思路一致。

相关笔记：[Mantis pre-submit scanning](../agentic-presubmit-security-scanning/summary.md) · [Mantis harness](../mantis/summary.md) · [Claude Code verification](../claude-code-verification/summary.md) · [Self-Improvement Memory](../self-improvement-memory/summary.md)。

## Rating rationale

4.0/5：双向测试、按类检索并经人工审批的经验库、路径绑定规则三点设计清晰、可直接复用，有具体个例；但缺少系统级指标与对照实验，量化数据仅为个例，且为厂商博客，因此不给更高分。
