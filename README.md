# Qwen3-VL 多模态推理优化（RTX 4060 8GB）—— 资料仓库

计算机组成原理课程期末项目资料仓库，选题：**题目（二）多模态与语音 —— Qwen3-VL 小模型多模态推理优化**。

## 仓库对应关系

- **上游原始仓库**：`https://github.com/QwenLM/Qwen3-VL`（Apache-2.0，基准 commit `9658872`）
- **核心代码仓库**：`https://github.com/cu525/Qwen3-VL`（fork，包含独立基准测试模块 `benchmarks/rtx4060_vl_opt/` 与上游修复分支）
- **资料仓库（本仓库）**：文档、数据来源与许可清单、技术决策记录、结构化实验日志、汇报 PPT 与图表素材

## 目录结构

```text
Qwen3-VL-materials/
├── docs/
│   ├── proposal.md        # 项目方案与四阶段实验矩阵
│   ├── data-sources.md    # 模型权重、测试数据出处、版本哈希与开源许可
│   ├── decision-log.md    # 工程与架构关键决策记录（含上游 PR 去重评估）
│   └── experiment-log.md  # 分阶段实验原始日志与指标对比
├── results/               # 从核心仓库同步的结构化实验产物（JSON / CSV / MD）
├── figures/               # 实验对比图表（阶段 4 生成）
├── slides/                # 答辩 / 汇报 PPT
└── README.md
```
