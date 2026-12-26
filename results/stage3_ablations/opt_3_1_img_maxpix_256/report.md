# Benchmark Summary: `opt_3_1_img_maxpix_256`

- **Timestamp (UTC)**: 2026-12-26T10:54:44.774657+00:00
- **Model**: `D:\26\三上\计组\期末项目\project\artifacts\models\Qwen3-VL-2B-Instruct` (all_on_cuda=True, dtypes=['torch.bfloat16'])
- **Config**: dtype=`bf16`, quant=`none`, attn=`sdpa`, sdpa_backend=`auto`, min_pixels=`65536`, max_pixels=`262144`, video_frames=`8`, max_new_tokens=`128`, ignore_eos=`False`, warmup=`1`, repeats=`3`

## Category & Overall Summary

| Scope | Samples | Avg VisTok | Vision (ms) | LLM Prefill (ms) | TTFT (ms) | Decode TPS | TPOT (ms) | Model E2E (ms) | Peak Alloc (MiB) | Peak Res (MiB) | NVML Peak (MiB) | Quality Score |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| document_ocr | 3 | 242.7 | 243.221 | 214.44 | 457.661 | 5.668 | 176.434 | 13043.29 | 4130.24 | 4198.0 | 7121.86 | 75.56% (33%) |
| image_understanding | 3 | 196.3 | 144.504 | 204.434 | 348.938 | 5.564 | 179.713 | 2805.019 | 4130.93 | 4180.0 | 7114.29 | 100.00% (100%) |
| OVERALL | 6 | 219.5 | 193.863 | 209.437 | 403.3 | 5.651 | 176.961 | 7924.154 | 4130.93 | 4198.0 | 7121.86 | 87.78% (67%) |

## Per-Sample Breakdown

| Sample ID | Category | VisTok | GenTok | Vision (ms) | TTFT (ms) | Decode TPS | TPOT (ms) | Model E2E (ms) | Alloc Peak (MiB) | Pass |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| img_01_birds | image_understanding | 252 | 27 | 180.082 | 380.464 | 5.595 | 178.743 | 5027.782 | 4130.93 | PASS (100%) |
| img_02_food | image_understanding | 247 | 12 | 149.352 | 365.542 | 5.484 | 182.384 | 2371.765 | 4128.71 | PASS (100%) |
| img_03_chart | image_understanding | 90 | 5 | 104.079 | 300.809 | 5.597 | 178.675 | 1015.51 | 4093.55 | PASS (100%) |
| doc_01_receipt | document_ocr | 247 | 81 | 210.502 | 422.473 | 5.679 | 176.085 | 14509.271 | 4128.28 | PASS (100%) |
| doc_02_tech_report | document_ocr | 247 | 60 | 272.9 | 497.85 | 5.66 | 176.733 | 10925.094 | 4130.24 | PARTIAL (60%) |
| doc_03_math_zh | document_ocr | 234 | 76 | 246.262 | 452.661 | 5.663 | 176.571 | 13695.504 | 4127.99 | PARTIAL (67%) |
