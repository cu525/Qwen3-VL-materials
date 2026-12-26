# 技术决策与讨论记录（Decision Log）

## D-001：主评测模型选择 `Qwen/Qwen3-VL-2B-Instruct`（2026-12-26）

- **背景**：实验机 GPU 为 RTX 4060 Laptop (8188 MiB VRAM)，Windows 桌面常驻约 2.0–2.3 GiB 显存占用。
- **备选方案**：`Qwen3-VL-2B-Instruct`（BF16 ~4.26 GB） vs `Qwen3-VL-4B-Instruct`（BF16 ~8.8 GB）。
- **决策**：采用 `Qwen/Qwen3-VL-2B-Instruct` 作为全阶段受控消融的唯一主模型，加载时显式固定 `device_map={"": "cuda:0"}`。
- **理由**：4B 模型在原生 BF16 下必然超过 8GB 显存上限，会触发 OOM 或静默 CPU offload，破坏纯 GPU 基线对比的公平性；2B 模型 BF16 可 100% 驻留 GPU，且为多帧视频与批处理留出安全显存余量。

## D-002：视频解码统一使用 PyAV 确定性均匀采样（2026-12-26）

- **发现**：本机环境 `torchvision 0.29.0+cu126` 已移除 `torchvision.io.read_video` 接口（与上游公开 PR #2144 反映的问题一致）。
- **决策**：在 `dataset.py` 中直接调用 PyAV (`av==17.1.0`) 解码 MP4 并进行确定性等间隔 `num_frames` 采样，作为 RGB `PIL.Image` 列表及 `sample_fps` 传入 `qwen-vl-utils`。
- **理由**：跨 Windows/Linux 一致、不依赖已废弃 API，且保证所有优化实验收到的视频帧索引完全一致。

## D-003：上游 PR 去重检查与拆分决策（2026-12-26）

- **检查方法**：在修改任何代码前，执行 `gh pr list --repo QwenLM/Qwen3-VL --state all` 检索 `pyproject`、`Qwen2-VL`、`urls`、`web_demo`、`dtype`、`ipynb_checkpoints` 等关键词。
- **检查结果**：
  1. `qwen-vl-utils/pyproject.toml` 链接修复：**已存在公开重复 PR `#2119`**（`Use canonical GitHub URLs in qwen-vl-utils metadata`, OPEN, 2026-09-04）及关闭的 `#2114`。**决策：严格避免重复提交，跳过 `fix/pyproject-metadata`。**
  2. `web_demo_mm.py` HF 后端漏传 `dtype="auto"` 与 `torch_dtype` 弃用修复：**上游无重复 PR**（已核查 `#712` 与 `#1977` 的 diff，均未触及 `_load_model_processor` 的 dtype 参数）。**决策：创建极简聚焦分支 `fix/web-demo-fp32-oom`，不混入多余 CLI 参数，后续结合 RTX 4060 实测前后显存对比数据发起高质量 PR。**
  3. `cookbooks/assets/ocr/.ipynb_checkpoints/`：确有 4 个误提交的 checkpoint 图像被 Git 跟踪，且上游暂无清理 PR，留待用户确认是否单开独立清理 PR。

## D-004：无逐 token 同步开销的阶段计时方案（2026-12-26）

- **背景**：手写自回归循环配合逐步 `.item()` 同步会人为放大 Python 调度开销，失真反映 Transformers 原生性能。
- **决策**：使用原生 `model.generate(..., use_cache=True, do_sample=False, streamer=TTFTStreamer)`：
  - Vision Encoder 耗时通过挂载在 `model.model.visual` 的 `torch.cuda.Event(enable_timing=True)` 前后 hook 采集；
  - `TTFTStreamer` 仅在第 1 个生成 token 到达时调用一次 `torch.cuda.synchronize()`，后续解码 token 零同步开销；
  - 显存严格区分 `torch.cuda.max_memory_allocated`、`max_memory_reserved`、NVML 整卡峰值与进程 RSS。
