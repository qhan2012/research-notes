# Source

- Title: GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning
- Authors: Lakshya A. Agrawal et al.（完整名单见论文）
- Canonical URL: https://arxiv.org/abs/2507.19457
- Version read: https://arxiv.org/html/2507.19457v2
- Original submission: 2025-07-25
- Version date: 2026-02-14 (v2)
- Access date: 2026-12-04
- Type: Research paper with official implementation/documentation
- Official implementation: https://github.com/gepa-ai/gepa
- Adapter documentation: https://gepa.dev/api/core/GEPAAdapter/
- DSPy documentation: https://dspy.ai/current/api/optimizers/GEPA/overview/
- Evidence map: 算法见 §3、§3.1、Algorithms 1–2；merge 见 Appendix D.1；具体结果见 §4 Table 1。API 与扩展功能来自当前官方文档，不能当作原始论文的全部实验范围。
- Reproducibility status: 阅读与分析，未安装 GEPA、未运行论文实验、未实现 Groove adapter。文档与仓库为浮动页面，没有声称固定到某个发行版；实际实现前需固定版本。
- Archive status: Link-only source record and original Chinese analysis; no full paper, third-party code, or figures archived.

## Supplement: Chinese GEPA walkthrough

- Title: 万字长文：一文读懂 Agent RSI（Harness 自进化）——六层谱系、GEPA 完整推演与工程落地教程
- Author: 我喜欢秋天 (@FishWoWaterA)
- Canonical article: https://x.com/i/article/2136869084155572224
- Discovery post: https://x.com/fishwowatera/status/2136869361550037060
- Published / accessed: 2026-12-26 / 2026-12-26
- Reading route: FxTwitter public mirror; read prose, embedded Markdown tables and pseudocode. Illustrative images were not independently audited.
- Cross-check: GEPA v2 Algorithms 1–2 and Table 1; official GEPA README for current optimization scope. Hyperagents abstract checked for the editable meta-agent distinction, not a full independent audit of all six papers.
- Evidence map: article §3 labels the example as constructed; §5 discusses rollout/cost boundaries; §6.2 contains the hidden-test-based budget adjustment corrected in our supplement.
- Reproducibility status: no tutorial execution, GEPA installation, or Groove experiment performed.
- Archive status: link-only; no full article, images or third-party code archived. Original GEPA note rating remains 4.5; tutorial is supplementary reading.
