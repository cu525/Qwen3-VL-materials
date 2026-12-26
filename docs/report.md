# 《计算机组成与体系结构》课程项目报告

**题目编号与名称**：题目（二）多模态与语音 —— Qwen3-VL 小模型多模态推理优化

## 队员信息与仓库信息

- **组长**：刘奕彤（2024141530098）
- **上游原始仓库（fork 来源）**：`https://github.com/QwenLM/Qwen3-VL`（Apache-2.0，基准 commit `9658872`）
- **核心仓库（代码 + commit 历史）**：`https://github.com/cu525/Qwen3-VL`（分支：`feat/stage4-repro-and-report` 等分阶段功能分支）
- **资料仓库（文档 / 资料 / 日志 / PPT）**：`https://github.com/cu525/Qwen3-VL-materials`
- **向上游 PR**：`https://github.com/QwenLM/Qwen3-VL/pull/2164`（`fix(web_demo): load HF model with dtype='auto' to avoid FP32 OOM`，状态：OPEN / MERGEABLE）

---

## 一、背景与选题

多模态大语言模型（Vision-Language Model, VLM）已在自然图像理解、高分辨率文档解析/OCR 与短视频问答等端侧场景广泛落地。与纯文本 LLM 不同，VLM 推理呈现典型的**异构两阶段计算特征**：

1. **视觉编码与预填充阶段（Vision Encoder + LLM Prefill）**：高分辨率图像或视频帧首先被切分为视觉 Patch，经 24 层 ViT（Vision Transformer）执行全局/窗口自注意力与 DeepStack 特征融合，再拼接文本 Token 送入 LLM 完成 Prefill。该阶段属于**计算密集型 + 显存二次方敏感型（$O(N^2)$）**，直接决定首字延迟（TTFT）与峰值激活显存。
2. **自回归解码阶段（LLM Decode）**：每生成一个输出 Token 都需遍历全部 LLM 层权重并读取 KV Cache，算术强度极低，理论上属于**显存带宽受限（Memory-Bandwidth Bound）**；但在 Windows 消费级 PC 的 Python Eager 框架下，还极易受到**宿主机核函数发射开销（Host-Dispatch Bound）**的制约。

本项目选择课程题目（二）中的 **Qwen3-VL** 方向，以 **`Qwen/Qwen3-VL-2B-Instruct`**（~2.13B 参数）为统一评测对象，在单机消费级 **NVIDIA RTX 4060 Laptop GPU（8 GB VRAM，Ada Lovelace `sm_89`）** 上，系统开展从视觉输入、权重表示、注意力算子到批处理与 C++ 推理引擎的全栈推理优化。

- **基础版范围**：单机 8 GB 显存内构建统一标准测试集（覆盖看图、读文档、短帧视频），完成精确到模块的 BF16 原生基线剖析，并实施动态像素预算、权重量化（FP8/INT8/NF4）与注意力后端优化。
- **进阶版范围**：结合计算机组成原理 Roofline 带宽模型诊断宿主机调度瓶颈，扩展多图左填充 Batching（`bs=1, 2, 4`）与 `llama.cpp` CUDA（`Q8_0`/`Q4_K_M`）统一真实请求级跨后端对照，并向上游提交经实测验证的 Bug 修复 PR。

---

## 二、方法与系统结构

### 2.1 目标模型与硬件数据流架构

`Qwen/Qwen3-VL-2B-Instruct` 由两大部分构成：
- **Vision Encoder**：24 层 ViT（`hidden_size=1024`, `16 heads`, `patch_size=16`, `spatial_merge_size=2`，即每 $32\times 32$ 像素合并为 1 个视觉 Token，视频额外含 $2\times$ 时间压缩，第 5/11/17 层 DeepStack 特征融合，约 0.41B 参数）。
- **LLM Decoder**：28 层 Qwen3 架构（`hidden_size=2048`, GQA `16 Q-heads / 8 KV-heads`, `head_dim=128`, 词表 `151,936`，约 1.72B 参数）。在 BF16 下，每个 Token 的 KV Cache 占用为：
  $$\text{KV}_{\text{token}} = 28 \times 2 \times 8 \times 128 \times 2\text{ B} = 114{,}688\text{ B} = 112\text{ KiB/token}$$

```mermaid
flowchart LR
    Disk["磁盘介质 (JPG/PNG/MP4)"] -->|CPU PyAV / PIL Resize| HostRAM["主机内存 (32GB DDR5)"]
    HostRAM -->|PCIe 4.0 H2D| ViT["RTX 4060 GPU: 24L ViT + DeepStack\n(Compute & O(N^2) Attn Bound)"]
    ViT -->|Visual Tokens| Prefill["28L Qwen3 LLM Prefill\n(写入 KV Cache: 112 KiB/tok)"]
    Prefill -->|1st Token -> TTFT| Decode["28L Autoregressive Decode\n(受 Host Dispatch / GDDR6 带宽约束)"]
    Decode -->|KV Cache 读写| VRAM["8GB GDDR6 VRAM\n(实测有效带宽 198.7 GB/s)"]
    VRAM --> Decode
```

### 2.2 四维递进优化思路（单变量受控消融）

1. **视觉输入侧动态分辨率与帧数控制（3.1）**：利用 Qwen3-VL 原生动态分辨率接口扫描 `max_pixels`（默认不裁剪 / $1024\times 32^2$ / $512\times 32^2$ / $256\times 32^2$）与短视频抽帧数（4 / 8 / 16 帧），压缩进入 ViT 与 Prefill 的视觉 Token 数量，寻找速度–显存–准确率 Pareto 拐点。
2. **权重量化与显存压缩（3.2）**：以同一份 HF Revision 权重为起点，对比 BF16、FP16、`TorchAO FP8 Weight-Only`、`BitsAndBytes INT8 (LLM.int8)`、`BitsAndBytes NF4 (4-bit Double Quant)`，并验证官方 `Qwen3-VL-2B-Instruct-FP8` 在 Windows 环境的加载与核函数边界。
3. **注意力算子融合与图编译评估（3.3）**：通过 `eager`、`SDPA-Math`、`SDPA-MemEfficient` 与 `SDPA-Auto` 对比验证 Flash/Memory-Efficient Attention 对消除 $O(N^2)$ 注意力矩阵显存爆炸的作用，并系统实测 `torch.compile`（`aot_eager` / `cudagraphs` / `inductor`）在 Windows 宿主上的兼容性边界。
4. **多图批处理与 C++ CUDA 推理引擎（3.4）**：针对基线阶段诊断出的 Windows WDDM Python Host-Dispatch 瓶颈，一方面在 PyTorch 中引入左填充多图 Batching（`bs=1, 2, 4`）摊销发射开销；另一方面引入本地预编译 `llama.cpp` CUDA（`b13543`, `-ngl 99 -fa on`）在**完全一致的真实图像请求与贪心解码口径**下对比 `Q8_0`、`Q4_K_M` 及 `Q4_K_M + max_pixels=512×32²` 组合栈，迫近硬件 GDDR6 带宽 Roofline。

---

## 三、实验设置

### 3.1 软硬件环境与带宽基线

| 项目 | 规格与版本 |
|---|---|
| CPU / 内存 | Intel Core i9-14900HX（24 核 32 线程），32 GB RAM（接通电源） |
| GPU | NVIDIA GeForce RTX 4060 Laptop GPU（8188 MiB GDDR6，Ada Lovelace `sm_89`，TGP 80 W，Driver `617.71`） |
| 实测显存带宽 | 1.87 GB BF16 张量连续读取实测 **198.7 GB/s**（`clk_g=2610 MHz`, `clk_m=8001 MHz`，达理论 256 GB/s 的 77.6%） |
| 操作系统与 Python | Windows 11 (`10.0.26300`)，Anaconda `pytorch`（Python `3.10.21`） |
| 核心软件栈 | PyTorch `2.14.0+cu126`, torchvision `0.29.0+cu126`, transformers `5.20.2`, accelerate `1.15.0`, `qwen-vl-utils==0.0.14`, PyAV `17.1.0`, bitsandbytes `0.51.0`, torchao `0.18.0`, `llama.cpp` CUDA `b13543` |

### 3.2 输入数据来源、版本与开源许可

- **模型权重**：主模型 `Qwen/Qwen3-VL-2B-Instruct`（HF Revision `89644892e4d85e24eaac8bacfd4f463576704203`，Apache-2.0）；官方对照权重 `Qwen/Qwen3-VL-2B-Instruct-FP8`（`46485250d885`）与 `Qwen/Qwen3-VL-2B-Instruct-GGUF`（`52d6c8ffea26`，`mmproj-F16` + `Q8_0` + `Q4_K_M`），均为 Apache-2.0。
- **9 样本标准测试集**（`configs/testset_manifest.json`）：全部取自上游仓库 `QwenLM/Qwen3-VL`（commit `9658872`，Apache-2.0），加载时自动做全量 SHA256 校验，100% 离线可复现：
  - **看图理解（3 条）**：`img_01_birds`（1920×1080）、`img_02_food`（640×428）、`img_03_chart`（314×281）。
  - **文档解析/OCR（3 条）**：`doc_01_receipt`（800×1180 英文小票）、`doc_02_tech_report`（1014×1532 英文论文首页+图表）、`doc_03_math_zh`（1920×2640 高分辨率中文数学解析，507 万像素压力样本）。
  - **短帧视频理解（3 条）**：`vid_01_carwash`、`vid_02_lake`、`vid_03_polevault`（PyAV 确定性均匀采样 `num_frames=8`，规避 `torchvision 0.29` 移除 `read_video` 的问题）。

### 3.3 统一测法与指标口径

- **解码控制**：所有单请求实验统一贪心解码（`do_sample=False` / `temperature=0`）、`use_cache=True`、`max_new_tokens=128`、1 次全局 Warmup + 3 次正式重复取均值与标准差。
- **阶段耗时拆解**：
  - `Vision Encoder Latency`：通过 `torch.cuda.Event(enable_timing=True)` 挂接于 `model.model.visual` 前后 hook 精确采集 GPU 执行时间；
  - `TTFT`：自定义 `TTFTStreamer` 仅在第 1 个生成 Token 处执行一次 `torch.cuda.synchronize()`，后续解码零同步开销；
  - `Decode TPS / TPOT`：严格按 `generated_tokens - 1` 与 `(t_end - t_first_token)` 计算；
  - **三口径显存**：分别记录 PyTorch `max_memory_allocated`、`max_memory_reserved`、NVML 20 ms 轮询整卡峰值（注明 Windows WDDM 桌面共享基线约 1.0–2.3 GiB）及进程 RSS，不以磁盘文件体积替代显存峰值。
- **质量回归验证**：每条样本配备多别名客观关键词组（`src/quality.py`），自动计算得分与通过率，并完整落盘原始生成文本。

---

## 四、结果与分析

### 4.1 阶段 2 原生基线与系统瓶颈诊断

在 9 条标准样本上，`Qwen3-VL-2B-Instruct` 原生 BF16 + SDPA 基线全 GPU 驻留（`all_on_cuda=True`, 静态权重 `4,059.0 MiB`）实现 **100% 质量通过（9/9）**，关键数据如下：
- **总计（9 样本）**：平均视觉 Token `1,263.4`，平均 Vision `693.0 ms`，平均 TTFT `992.3 ms`，加权解码吞吐 **`5.74 tok/s`（TPOT `174.2 ms`）**，平均模型 E2E `6,277.7 ms`，PyTorch 净峰值 `5,175.7 MiB`（NVML 整卡峰值 **`7,887.6 / 8,188 MiB`，达 96.3%**）。
- **核心瓶颈 1（高分文档视觉与显存崖）**：`doc_03_math_zh` 产生 `4,920` 个视觉 Token，仅 Vision Encoder 耗时 **`2,793.6 ms`（占 TTFT `3,683.9 ms` 的 75.8%）**，整卡显存紧贴 8 GB 红线。
- **核心瓶颈 2（解码端 Host-Dispatch 受限）**：1.72B BF16 权重约 `3.44 GB`，按实测显存带宽 `198.7 GB/s`，理论带宽下界为 $198.7 / 3.44 \approx 57.8\text{ tok/s}$（TPOT `17.3 ms`）。实测仅 `5.74 tok/s`（带宽利用率仅 **9.9%**），且纯文本微测期间 GPU 功耗仅 `12.4 W`、频率降至 `315 MHz`，证明 Windows WDDM + Python Eager 逐层发射小 CUDA 核导致严重的宿主机调度瓶颈。

### 4.2 视觉输入侧优化（阶段 3.1）

| 配置（6 图像/文档样本） | 平均 VisTok | `doc_03` Vision (ms) | `doc_03` TTFT (ms) | 6 样本平均 TTFT (ms) | Peak Alloc (MiB) | NVML Peak (MiB) | 质量得分 |
|---|---:|---:|---:|---:|---:|---:|---:|
| 基线（不裁剪） | 1628.5 | 2793.6 | 3683.9 | 1195.9 | 5175.7 | 7887.6 | 100.0% (6/6) |
| `max_pixels=1024×32²` | 716.0 (-56%) | 458.9 (**6.09×**) | 652.6 (**5.64×**) | 509.4 (2.35×) | 4302.7 (-873) | 7020.1 | 100.0% (6/6) |
| **`max_pixels=512×32²`** | **382.7 (-76%)** | **355.7 (7.85×)** | **558.6 (6.59×)** | **455.4 (2.63×)** | **4187.3 (-988)** | **6779.7** | **100.0% (6/6)** |
| `max_pixels=256×32²` | 219.5 (-87%) | 246.3 (11.34×) | 452.7 (8.14×) | 403.3 (2.97×) | 4130.9 (-1045) | 7121.9 | 87.8% (4/6) |

![视觉分辨率 Pareto 曲线与视频帧数扩展](../figures/fig1_vision_pareto.png)

**分析**：`max_pixels = 512×32²`（524,288 px）是明确的 **Pareto 最优拐点**：高分文档视觉 Token 削减 90%，Vision 加速 **7.85×**、TTFT 加速 **6.59×**、峰值显存直降近 1 GiB，且 6/6 样本保持 100% 准确；继续压至 `256×32²` 后，密集数学公式与小字 OCR（`doc_02`, `doc_03`）出现明显退化（87.8%），而自然场景看图仍为 100%。短视频在 4 / 8 / 16 帧下视觉 Token 线性倍增（267 → 533 → 1067），Vision 耗时亚线性增长（317.5 → 382.1 → 501.3 ms），8 帧兼顾覆盖率与开销。

### 4.3 显存与权重量化优化（阶段 3.2）

| 量化方案（9 样本全量） | 静态加载 Alloc (MiB) | 峰值 Alloc (MiB) | NVML Peak (MiB) | 平均 Vision (ms) | 加权 Decode (tok/s) | 质量得分 |
|---|---:|---:|---:|---:|---:|---:|
| BF16 基线 | 4059.0 | 5175.7 | 7887.6 | 693.0 | 5.74 | 100.0% |
| FP16 | 4059.0 | 5175.7 | 7885.8 | 703.8 | 5.70 | 100.0% |
| **TorchAO FP8 Weight-Only** | ~2360 | **3472.8 (-32.9%)** | **6204.3** | **633.4 (-8.6%)** | 4.88 | **100.0%** |
| BitsAndBytes INT8 (`LLM.int8`) | ~2400 | 3585.6 (-30.7%) | 6663.6 | 986.7 | 1.62 | 100.0% |
| **BitsAndBytes NF4 (4-bit DQ)** | **1505.5 (-62.9%)** | **2621.8 (-49.3%)** | ~5000 | 696.0 | 5.36 | **100.0%** |

![同源量化显存与吞吐对比](../figures/fig2_quantization_vram_speed.png)

**分析**：`NF4 4-bit` 将静态显存压缩 62.9%、峰值显存腰斩 49.3%（仅 `2,621.8 MiB`）且 9/9 样本零质量退化；`TorchAO FP8` 降低峰值显存 32.9% 并缩短 Vision 耗时 8.6%。然而在 Eager PyTorch 下，单请求解码仍由 Python 发射主导，`TorchAO` 的张量子类 `__torch_dispatch__` 与 `LLM.int8()` 的动态离群值拆分反而引入额外 host 开销（INT8 跌至 `1.62 tok/s`）。此外，官方 `Qwen3-VL-2B-Instruct-FP8` 可正常加载至 `2,716.3 MiB`，但 HF `FineGrainedFP8` 核依赖 `kernels==0.17.2` + Triton，在 Windows 无 Triton 环境下无法直接执行前向。

### 4.4 注意力算子与 `torch.compile` 评估（阶段 3.3）

![注意力后端纯 GPU 对比与全分辨率 O(N^2) 显存爆炸](../figures/fig3_attention_scaling.png)

- **全分辨率 $O(N^2)$ 实证**：在 19,680 pre-merge ViT patches 的 `doc_03_math_zh` 上，非融合 `Eager` 注意力单个 $QK^T$ 矩阵即需 $16\times 19680^2\times 2\text{ B} = \mathbf{11.54\text{ GiB}}$，在 8 GB 显卡**直接 OOM**；在 `img_01_birds`（8,160 patches）上 `Eager` 峰值冲至 `14.47 GiB` 触发 WDDM PCIe 换页，耗时 `63,228 ms`（比 SDPA `855.3 ms` 慢 **73.9×**）。而 `SDPA` 分块融合核将注意力显存复杂度降至 $O(N)$，全分辨率仅需 `5,175.7 MiB` 稳定运行。
- **无换页纯 GPU 对照（`p512`）**：`SDPA-MemEfficient`（`261.8 ms`, `4,187 MiB`, `5.83 tok/s`）与 `SDPA-Auto`（`250.2 ms`）相比 `Eager`（`370.8 ms`, `4,725 MiB`, `5.14 tok/s`）实现 **1.42×–1.48×** 视觉加速、**+13.4%** 解码提速并节省 `538 MiB` 显存。
- **`torch.compile` 边界**：Windows 下 `inductor` 因缺 Triton 失败，`cudagraphs` 因 HF `DynamicCache` 张量复写报错，`aot_eager` 无算子融合反降至 `4.77 tok/s`。

### 4.5 批处理与 `llama.cpp` CUDA 统一对照 + Roofline 分析（阶段 3.4）

![多图批处理扩展曲线](../figures/fig4_batching_scaling.png)

- **多图 Batching（`bs=1, 2, 4`）**：由于单批受 Host-Dispatch 约束，将 4 条多模态请求合并为 `bs=4` 几乎线性摊销了 Python 发射开销——BF16 聚合解码吞吐从 `5.86` → **`20.68 tok/s`（3.53×）**，总 Vision 缩短至 `0.48×`；**NF4 + `bs=4`** 实现 **`3.62×`** 吞吐加速且峰值显存仅 **`1,963.6 MiB`**。

| 跨后端统一对照（同 6 条图像/文档请求、贪心解码） | 视觉+Prefill (ms) | 加权 Decode (tok/s) | 加权 TPOT (ms) | 平均 E2E (ms) | NVML Peak (MiB) | 质量 | 相对基线 (Decode / E2E) | 带宽利用率 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| HF BF16 + SDPA 基线 | 1195.9 | 5.74 | 174.16 | 8336.0 | 7887.6 | 100.0% | 1.00× / 1.00× | 9.9% |
| **`llama.cpp` CUDA `Q8_0`（全分辨率）** | 632.9 | **102.91** | **9.72** | **1102.1** | 6033.5 | **100.0%** | **17.9× / 7.56×** | **90.7%** |
| **`llama.cpp` CUDA `Q4_K_M`（全分辨率）** | 637.3 | **144.69** | **6.91** | **1016.9** | 5319.0 | **100.0%** | **25.2× / 8.20×** | **77.2%** |
| **`llama.cpp` CUDA `Q4_K_M` + `p512` 组合栈** | **166.5** | **155.15** | **6.45** | **518.1** | **4999.0** | 94.5% | **27.0× / 16.09×** | **82.7%** |

![硬件带宽 Roofline 与端到端加速总览](../figures/fig5_roofline_e2e_overview.png)

**Roofline 体系结构验证**：按实测 RTX 4060 显存带宽 `198.7 GB/s` 推导单 Token 访存下界 $\text{TPS}_{\max} = \text{BW} / \text{Bytes}_{\text{weights}}$：
- `Q8_0`（权重 `1.75 GB`）理论上限 `113.5 tok/s`，`llama.cpp` 实测 **`102.91 tok/s`**，**带宽利用率高达 90.7%**；
- `Q4_K_M`（权重 `1.06 GB`）理论上限 `187.5 tok/s`，实测 **`144.7–155.2 tok/s`**（带宽利用率 **77%–83%**），将单请求平均端到端延迟从 `8.34 s` 压缩至 **`0.52 s`（16.09× 加速）**，在严格对齐 `p512` 视觉 Token 预算后亦比同预算 HF BF16（`9.77 s`）快 **18.85×**，完整闭环验证了从 Host-Dispatch Bound 跃迁至 Memory-Bandwidth Roofline 的体系结构优化路径。

---

## 五、结论

### 5.1 面向场景的最终部署推荐（RTX 4060 8GB）
- **交互延迟与零损准确率优先（推荐通用方案）**：`llama.cpp` CUDA `Q4_K_M`（全分辨率，`-ngl 99 -fa on`）——解码 `144.7 tok/s`（**25.2×**）、E2E `1.02 s`（**8.20×**）、NVML 显存降至 `5.32 GiB`、6/6 样本 **100% 准确率**。
- **极致低延迟与高并发优先**：`llama.cpp` CUDA `Q4_K_M` + `max_pixels=512×32²` —— E2E `518 ms`（**16.09×**）、视觉+Prefill 仅 `166.5 ms`、显存 `< 5.0 GiB`（需注意超密集中文公式场景可能轻度掉字）。
- **纯 PyTorch 生态二次开发/微调推理优先**：`SDPA-Auto` + `max_pixels=512×32²` + `BitsAndBytes NF4` + 多图 Batching（`bs=4`），峰值显存压至 **`1.96 GiB`**、视觉编码提速 **7.85×**、聚合解码提速 **3.62×**。

### 5.2 不足与后续工作
1. `llama.cpp` 当前通过 `/v1/chat/completions` 接口完成了 6 条图像/文档真实请求统一对照，视频流的多帧时间戳编码与 `vLLM`（需 Linux/WSL2 环境）将在后续补充。
2. 受限于单机时间，当前质量验证采用 9 样本客观关键词集（已覆盖 3 类任务与中英双语公式）；后续可扩展至全量 DocVQA / RealWorldQA 子集做大样本统计验证。
3. 上游 PR `#2164` 当前处于 `OPEN / MERGEABLE` 状态，将持续跟进维护者 review 意见。

---

## 六、AI 使用说明

本项目在开发与实验整理过程中使用了 AI 编程助手（Antigravity），具体分工与人工核验方式如下：
1. **代码与脚本编写**：辅助编写了 `benchmarks/rtx4060_vl_opt/` 下的环境检查、CUDA Event 视觉编码 Hook Profiler、`TTFTStreamer`、多图批处理与 `llama.cpp` 统一请求脚本、`plot_results.py` 及 11 项 `pytest` 单元测试。
2. **验证与核查方式**：所有核心模块均通过本地 `pytest` 自动化测试（11/11 passed）；全部实验数据均在本机 RTX 4060 Laptop 8 GB 真实硬件上运行落盘为 JSON/CSV（含 SHA256 与模型 Revision 追溯），图表脚本直接读取 JSON 原始日志生成、杜绝手填与硬编码；向上游发起 PR `#2164` 前，已通过 `gh pr list` 人工排查并主动跳过重复 PR `#2119`，并在本机完成语法与加载显存实测验证。
