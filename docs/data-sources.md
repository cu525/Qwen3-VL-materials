# 数据来源、版本与开源许可清单

本文档记录本项目所使用的上游代码仓库、模型权重与全部标准测试样本的准确出处、版本哈希（Commit / Revision / SHA256）及开源许可协议，确保实验 100% 可追溯与可复现。

## 1. 核心代码仓库

| 名称 | 来源地址 | 基准版本 | 开源许可 |
|---|---|---|---|
| 上游核心仓库 | `https://github.com/QwenLM/Qwen3-VL` | commit `9658872` | Apache License 2.0 |
| 个人 Fork 仓库 | `https://github.com/cu525/Qwen3-VL` | 基于 `9658872` 派生 | Apache License 2.0 |

## 2. 模型权重

| 模型 ID | 来源平台 | Revision (Commit SHA) | 精度 / 架构 | 开源许可 | 本地存放路径（不入库） |
|---|---|---|---|---|---|
| `Qwen/Qwen3-VL-2B-Instruct` | Hugging Face (`https://huggingface.co/Qwen/Qwen3-VL-2B-Instruct`) | `89644892e4d85e24eaac8bacfd4f463576704203` | BF16 (~2.13B: 24L ViT + 28L Qwen3 GQA) | Apache-2.0 | `project/artifacts/models/Qwen3-VL-2B-Instruct` |
| `Qwen/Qwen3-VL-2B-Instruct-FP8` | Hugging Face (`https://huggingface.co/Qwen/Qwen3-VL-2B-Instruct-FP8`) | `46485250d8854c0a9be4f1adbc67ca47e5bb6fa5` | FineGrained FP8 (blockwise, 3,307.9 MB) | Apache-2.0 | `project/artifacts/models/Qwen3-VL-2B-Instruct-FP8` |
| `Qwen/Qwen3-VL-2B-Instruct-GGUF` | Hugging Face (`https://huggingface.co/Qwen/Qwen3-VL-2B-Instruct-GGUF`) | `52d6c8ffea261c3d3f7510b1993e8f02849e1687` | `mmproj-F16` (781.4 MB), `Q8_0` (1,749.4 MB), `Q4_K_M` (1,056.1 MB) | Apache-2.0 | `project/artifacts/models/Qwen3-VL-2B-Instruct-GGUF` |

> 上述全部权重均采用官方 Apache-2.0 许可，文件本体存放在仓库外 `project/artifacts/models/` 目录并受 `.gitignore` 屏蔽，不提交至 Git。

## 3. 标准测试集（9 样本，100% 本地离线可复现）

全部 9 条样本均取自上游仓库 `QwenLM/Qwen3-VL`（commit `9658872`），遵循仓库根目录 **Apache License 2.0** 协议，清单文件位于核心仓库 `benchmarks/rtx4060_vl_opt/configs/testset_manifest.json`：

| Sample ID | 任务类别 | 模态 | 仓库相对路径 | 分辨率 / 时长 | SHA256（前 16 位） | 许可 |
|---|---|---|---|---|---|---|
| `img_01_birds` | `image_understanding` | Image | `cookbooks/assets/omni_recognition/sample-bird.jpg` | 1920×1080 | `e9169d89acd7be67` | Apache-2.0 |
| `img_02_food` | `image_understanding` | Image | `qwen-vl-finetune/demo/images/COCO_train2014_000000580957.jpg` | 640×428 | `fc1b835f2950a754` | Apache-2.0 |
| `img_03_chart` | `image_understanding` | Image | `qwen-vl-finetune/demo/images/10149.png` | 314×281 | `2833fc744dc91933` | Apache-2.0 |
| `doc_01_receipt` | `document_ocr` | Image | `cookbooks/assets/ocr/ocr_example2.jpg` | 800×1180 | `d4ea692727ba38ff` | Apache-2.0 |
| `doc_02_tech_report` | `document_ocr` | Image | `cookbooks/assets/document_parsing/docparsing_example6.png` | 1014×1532 | `8166d1df34d070ab` | Apache-2.0 |
| `doc_03_math_zh` | `document_ocr` | Image | `cookbooks/assets/document_parsing/docparsing_example2.jpg` | 1920×2640 | `f60221f9acee04a7` | Apache-2.0 |
| `vid_01_carwash` | `short_video` | Video | `qwen-vl-finetune/demo/videos/v_7bUu05RIksU.mp4` | 298×224 / 199.7s | `49cfd6d7ca2fe2c0` | Apache-2.0 |
| `vid_02_lake` | `short_video` | Video | `qwen-vl-finetune/demo/videos/v_TpB_zMG3XBA.mp4` | 398×224 / 163.7s | `0d3b93ce9899ff4a` | Apache-2.0 |
| `vid_03_polevault` | `short_video` | Video | `qwen-vl-finetune/demo/videos/v_rBMQFpHspmo.mp4` | 398×224 / 144.7s | `44874ba387eeb438` | Apache-2.0 |
