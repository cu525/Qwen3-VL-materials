# 实验日志（Experiment Log）

## 实验环境与硬件基准（2026-12-26）

- **主机环境**：Windows 11 (`10.0.26300`), Intel Core i9-14900HX (24C/32T), 32 GB RAM（接通电源 `power_plugged=True`）
- **GPU**：NVIDIA GeForce RTX 4060 Laptop GPU (`sm_89`, 8188 MiB VRAM, 80W TGP, Driver `617.71`, CUDA `12.6`)
- **软件栈**：Python `3.10.21` (`D:\26\ana\envs\pytorch`), PyTorch `2.14.0+cu126`, torchvision `0.29.0+cu126`, transformers `5.20.2`, accelerate `1.15.0`, `qwen-vl-utils==0.0.14`, PyAV `17.1.0`
- **实测显存带宽基线（Roofline 基准）**：1.87 GB BF16 张量连续读取实测有效带宽 **198.7 GB/s**（`clk_g = 2610 MHz`, `clk_m = 8001 MHz`，达理论 256 GB/s 的 77.6%）
- **主模型**：`Qwen/Qwen3-VL-2B-Instruct`（HF Revision `89644892e4d85e24eaac8bacfd4f463576704203`, Apache-2.0, 磁盘权重 `4058.02 MiB`, 全 GPU 加载 `all_on_cuda=True`, `alloc=4058.96 MiB`）

---

## 阶段 2：BF16 原生基线（`baseline_bf16_sdpa`）

- **复现命令**：
  ```bash
  python benchmarks/rtx4060_vl_opt/src/runner_hf.py \
    --model-path ../artifacts/models/Qwen3-VL-2B-Instruct \
    --run-name baseline_bf16_sdpa \
    --output-dir benchmarks/rtx4060_vl_opt/results/baseline_bf16_sdpa \
    --dtype bf16 --attn-impl sdpa --sdpa-backend auto \
    --video-num-frames 8 --max-new-tokens 128 --warmup 1 --repeats 3
  ```
- **结构化产物**：`results/stage2_baseline/baseline_bf16_sdpa/{summary.json, samples.csv, report.md}`

### 分类别与总计指标汇总

| 类别 | 样本数 | 平均视觉 Token | 视觉编码 (ms) | LLM Prefill (ms) | TTFT (ms) | 加权解码吞吐 (tok/s) | 加权 TPOT (ms) | 模型 E2E (ms) | PyTorch 净峰值 (MiB) | PyTorch 缓存峰值 (MiB) | NVML 整卡峰值 (MiB) | 质量得分 (通过率) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `image_understanding` | 3 | 796.7 | 371.15 | 245.22 | 616.37 | 5.662 | 176.60 | 3559.74 | 4528.88 | 4582.00 | 7409.26 | 100.0% (3/3) |
| `document_ocr` | 3 | 2460.3 | 1325.69 | 449.74 | 1775.43 | 5.763 | 173.52 | 13112.25 | 5175.73 | 5310.00 | 7887.57 | 100.0% (3/3) |
| `short_video` | 3 | 533.3 | 382.10 | 203.06 | 585.16 | 5.711 | 175.10 | 2161.09 | 4198.49 | 4214.00 | 6722.01 | 100.0% (3/3) |
| **OVERALL** | **9** | **1263.4** | **692.98** | **299.34** | **992.32** | **5.739** | **174.24** | **6277.69** | **5175.73** | **5310.00** | **7887.57** | **100.0% (9/9)** |

### 逐样本拆解

| Sample ID | 类别 | 视觉 Token | 生成 Token | 视觉编码 (ms) | TTFT (ms) | Decode TPS | TPOT (ms) | 模型 E2E (ms) | Alloc 峰值 (MiB) | 质量 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `img_01_birds` | image | 2040 | 36 | 855.28 | 1183.70 | 5.694 | 175.64 | 7331.07 | 4528.88 | 100% |
| `img_02_food` | image | 260 | 12 | 157.79 | 359.83 | 5.554 | 180.08 | 2340.73 | 4131.92 | 100% |
| `img_03_chart` | image | 90 | 5 | 100.37 | 305.57 | 5.705 | 175.46 | 1007.41 | 4092.00 | 100% |
| `doc_01_receipt` | doc | 925 | 68 | 489.59 | 689.30 | 5.743 | 174.11 | 12354.77 | 4282.55 | 100% |
| `doc_02_tech_report` | doc | 1536 | 55 | 693.90 | 953.11 | 5.725 | 174.67 | 10385.04 | 4417.58 | 100% |
| `doc_03_math_zh` | doc | 4920 | 76 | 2793.57 | 3683.87 | 5.808 | 172.17 | 16596.94 | 5175.73 | 100% |
| `vid_01_carwash` | video | 520 | 24 | 372.60 | 582.32 | 5.678 | 176.15 | 4633.85 | 4194.96 | 100% |
| `vid_02_lake` | video | 540 | 3 | 344.16 | 540.19 | 5.904 | 169.41 | 879.02 | 4198.49 | 100% |
| `vid_03_polevault` | video | 540 | 3 | 429.54 | 632.96 | 5.927 | 168.73 | 970.41 | 4198.19 | 100% |

### 基线关键性能瓶颈诊断（指导阶段 3 优化）

1. **高分辨率文档的视觉编码与显存瓶颈**：在 507 万像素的 `doc_03_math_zh` 上，视觉 Token 飙升至 **4,920**，Vision Encoder 单独耗时 **2,793.6 ms**（占 TTFT `3,683.9 ms` 的 **75.8%**），NVML 整卡峰值显存冲至 **7,887.6 MiB / 8,188 MiB（96.3%）**，已紧贴 8GB OOM 红线 → **阶段 3.1 动态像素预算（`max_pixels`）控制直击此瓶颈**。
2. **自回归解码的宿主机调度（Host-Dispatch）瓶颈**：
   - 理论带宽 Roofline：LLM 解码权重约 3.44 GB，按实测 198.7 GB/s 显存带宽，理论带宽下界 `TPOT ≈ 17.3 ms`（~57.8 tok/s）。
   - 实测 PyTorch Eager 解码：所有样本稳定在 **5.74 tok/s（TPOT ≈ 174.2 ms）**，纯文本微测亦仅 **6.15 tok/s**，且解码期间 GPU 功耗仅 **12.4 W**（核心频率降频至 `315 MHz`，远低于 80W / `2610 MHz`），表明 Windows WDDM 下 PyTorch Eager 逐层发射大量小核存在严重的 **Host Launch Bound** 瓶颈 → **阶段 3.3/3.4 的量化 + 编译/CUDA Graph + 批处理 + C++ 推理引擎（`llama.cpp`）具备数倍至近 10 倍的实测加速空间**。
3. **长视频 CPU 解码开销**：`short_video` 类别的 `avg_preprocess_ms = 8,617.7 ms`（源于 PyAV 逐帧解码整段 144–200s 视频以做等间隔精确抽帧），远高于 GPU 推理时间（`2,161.1 ms`），已与 `model_e2e_ms` 严格隔离，后续报告可单独讨论 I/O 与帧解码优化。
