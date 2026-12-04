---
tags:
  - attention
  - gpu-systems
  - inference
  - evaluation
rating: 4.5
---

# Not Every Token Deserves Softmax

## TL;DR

Ark 将 KV 存储分配变成可学习的架构决策：每层、每个 KV group 将 token 路由到显式 cache 或循环状态，而 query 读取两者。它需要相应训练，不是已有 Transformer 的直接 kernel 替换。[§3](https://arxiv.org/html/2612.06276v1#S3)

## Key Insights

混合 attention/recurrent 模型通常按层划分，Ark 将选择细化到 token。其系统价值在于按需保留精确检索信息，同时压缩其余历史；代价是要提前判断未来查询需要什么。[§3、§9](https://arxiv.org/html/2612.06276v1)

## Technical Details

指数分支处理保留的 KV，线性分支更新 recurrent state，再合并输出。[§4](https://arxiv.org/html/2612.06276v1#S4)

| 结果或限制 | 正确解释 |
| --- | --- |
| 400M–2B 评估 | 尚不能直接外推到大规模模型 |
| 2B、64K、10% retention 下 3.8× FA4 / 1.8× GLA hybrid decoding throughput | 受控 runtime 比较，不是所有工作负载的端到端倍数 |
| memory 比较 | recurrent state + KV 的存储，不是整个训练显存 |
| cache 长度 | 仍线性增长，只是增长更慢 |
| 写入时路由 | 被压缩的信息不能在未来恢复为精确原条目 |

来源：[§5.2、§9、Appendix A.7](https://arxiv.org/html/2612.06276v1)。

## Critical Analysis

以下为本笔记分析。

这类结果必须联合检查质量、存储和运行时间。只有减少 KV 数量，而不检查检索退化，可能只是改变了质量—成本权衡。

实际吞吐还取决于 batch、序列长度、保留分布、打包开销、分支合并以及 GPU 上 kernel 的实现。FA4 比较不能直接证明 AMD 平台也有同样倍数。循环状态的固定开销也值得在短上下文单独测量。

训练架构、router 和 runtime 相互依赖；应先复现质量与数值正确性，再判断是否值得投入移植。源码入口是论文给出的 [goombalab/ark](https://github.com/goombalab/ark)，本笔记不代表完成代码审查或运行验证。

## Takeaways

### GPU 系统探索提案（未实现、未运行）

1. 固定模型规模、精度、batch、上下文与 retention，建立质量和性能基线。
2. 将 prefill、decode、训练分别计时，拆出 router、packing、两分支和 merge；记录实际分配显存，而不仅计算理论元素数。
3. 比较均衡与不均衡的保留分布，检查同样 token 数是否出现吞吐差异。
4. 测多位置检索、后出现的问题、多个关键事实，观察路由压缩对答案的影响。
5. 移植到 AMD 时，先验证结果与梯度，再报告端到端吞吐及热点占比，避免只展示最快 kernel。

建议的决策标准：在可接受质量损失下，真实目标工作负载的收益能否覆盖训练与维护成本。它是 LLM systems 研究方向，与 Groove 的文本经验库属于不同层次。

## Rating rationale

4.5/5：将架构、存储与计算结合起来，有明确的对照和局限，值得系统研究者参考。模型规模和受控运行条件限制了泛化；尚未进行独立复现。
