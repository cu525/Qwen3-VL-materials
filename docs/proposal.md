# 项目方案与实验矩阵：Qwen3-VL 小模型多模态推理优化（RTX 4060 8GB）

## 1. 背景与目标

本项目面向消费级单卡环境（**NVIDIA GeForce RTX 4060 Laptop GPU, 8GB VRAM, Ada Lovelace `sm_89`**），以开源多模态视觉语言模型 **`Qwen/Qwen3-VL-2B-Instruct`**（~2.13B 参数：~0.41B 24 层 ViT + ~1.72B 28 层 Qwen3 LLM）为统一评测对象，系统性地拆解并优化多模态推理的两个核心阶段：

1. **视觉编码与多模态预填充阶段（Vision Encoder + LLM Prefill / TTFT）**
2. **自回归文本解码阶段（LLM Decode / TPOT & Tokens/s）**

## 2. 硬件与软件基线环境

- **GPU**：NVIDIA GeForce RTX 4060 Laptop GPU（8188 MiB VRAM，`sm_89`，支持 BF16 / FP8 `e4m3fn` / Flash SDPA，TGP 80W）
- **CPU / RAM**：Intel Core i9-14900HX（24 核 32 线程），32 GB RAM
- **运行时环境**：Windows 11，Anaconda `pytorch` 环境（Python 3.10.21，PyTorch 2.14.0+cu126，cuDNN 91002，Transformers 5.20.2，Accelerate 1.15.0，`qwen-vl-utils==0.0.14`，PyAV 17.1.0）

## 3. 统一测试口径

- **标准测试集**：9 条本地离线样本（全部来自上游 `QwenLM/Qwen3-VL` @ `9658872`，Apache-2.0，SHA256 锁定），均匀覆盖 3 类任务：
  - 看图理解（`image_understanding`，3 条）
  - 文档解析与 OCR（`document_ocr`，3 条，含 507 万像素高分辨率中文数学试卷压力样本）
  - 短帧视频理解（`short_video`，3 条，PyAV 确定性均匀采样 `num_frames=8`）
- **统一解码策略**：贪心解码（`do_sample=False`），`use_cache=True`，`max_new_tokens=128`，预热 `warmup=1`，正式重复 `repeats=3` 取均值与标准差。
- **阶段耗时拆解**：
  - `vision_encoder_ms`：通过 `torch.cuda.Event(enable_timing=True)` 挂载于 `model.model.visual` 前后 hook 精确测量 GPU 核执行时间；
  - `ttft_ms`：基于 `TTFTStreamer` 仅在首 token 输出时做一次 CUDA 同步，避免逐 token 同步拖慢自回归解码；
  - `decode_tps` / `tpot_ms`：严格按 `generated_tokens - 1` 与 `(t_end - t_first_token)` 计算；
  - **显存口径**：分别记录 PyTorch 净峰值（`max_memory_allocated`）、缓存分配器峰值（`max_memory_reserved`）、NVML 20ms 轮询整卡峰值（注明 WDDM 语义）与进程 RSS。

## 4. 四阶段执行矩阵

| 阶段 | 核心内容 | 单变量控制实验项 |
|---|---|---|
| 阶段 1 | 仓库调研、硬件/环境摸底、模型选型与架构设计 | 确认 `Qwen3-VL-2B-Instruct` 适配 8GB 纯 GPU 基线 |
| 阶段 2 | 搭建 9 样本标准集、Profiler、单元测试并跑通 BF16 基线 | `baseline_bf16_sdpa`（BF16 + SDPA 默认动态分辨率） |
| 阶段 3.1 | 视觉输入侧优化（像素预算与帧数控制） | `max_pixels` 梯度（原图默认 / 1024×32² / 512×32² / 256×32²）+ `video_num_frames`（4 / 8 / 16） |
| 阶段 3.2 | 显存与量化优化 | 同源权重：BF16 vs `bitsandbytes` INT8 / NF4 vs `torchao` FP8/INT8；并对照官方 `Qwen3-VL-2B-Instruct-FP8` |
| 阶段 3.3 | 注意力与算子加速 | `eager` vs `SDPA-Math` vs `SDPA-MemEfficient` vs `SDPA-Flash` + `torch.compile` 兼容性评估 |
| 阶段 3.4 | 进阶批处理与轻量级推理后端 | 多图 Batching（`bs=1, 2, 4`）+ `llama.cpp` CUDA (`llama-server`/`mtmd`) 统一真实请求对照 |
| 阶段 4 | 一键复现脚本、测试、报告图表与上游 PR 交付 | 汇总加速比/显存/质量 Pareto 图，完成报告 PDF、PPT 与 PR |
