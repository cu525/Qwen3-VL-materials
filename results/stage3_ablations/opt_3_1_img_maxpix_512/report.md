# Benchmark Summary: `opt_3_1_img_maxpix_512`

- **Timestamp (UTC)**: 2026-12-26T10:51:18.023942+00:00
- **Model**: `D:\26\三上\计组\期末项目\project\artifacts\models\Qwen3-VL-2B-Instruct` (all_on_cuda=True, dtypes=['torch.bfloat16'])
- **Config**: dtype=`bf16`, quant=`none`, attn=`sdpa`, sdpa_backend=`auto`, min_pixels=`65536`, max_pixels=`524288`, video_frames=`8`, max_new_tokens=`128`, ignore_eos=`False`, warmup=`1`, repeats=`3`

## Category & Overall Summary

| Scope | Samples | Avg VisTok | Vision (ms) | LLM Prefill (ms) | TTFT (ms) | Decode TPS | TPOT (ms) | Model E2E (ms) | Peak Alloc (MiB) | Peak Res (MiB) | NVML Peak (MiB) | Quality Score |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| document_ocr | 3 | 488.7 | 325.166 | 203.942 | 529.109 | 5.7 | 175.431 | 16025.479 | 4187.33 | 4200.0 | 6779.72 | 100.00% (100%) |
| image_understanding | 3 | 276.7 | 175.19 | 206.472 | 381.662 | 5.439 | 183.873 | 3507.509 | 4183.62 | 4198.0 | 6695.82 | 100.00% (100%) |
| OVERALL | 6 | 382.7 | 250.178 | 205.207 | 455.385 | 5.656 | 176.793 | 9766.494 | 4187.33 | 4200.0 | 6779.72 | 100.00% (100%) |

## Per-Sample Breakdown

| Sample ID | Category | VisTok | GenTok | Vision (ms) | TTFT (ms) | Decode TPS | TPOT (ms) | Model E2E (ms) | Alloc Peak (MiB) | Pass |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| img_01_birds | image_understanding | 480 | 37 | 287.332 | 500.243 | 5.45 | 183.722 | 7114.237 | 4183.62 | PASS (100%) |
| img_02_food | image_understanding | 260 | 12 | 137.346 | 336.119 | 5.448 | 184.826 | 2369.21 | 4133.71 | PASS (100%) |
| img_03_chart | image_understanding | 90 | 5 | 100.893 | 308.625 | 5.477 | 182.613 | 1039.079 | 4092.0 | PASS (100%) |
| doc_01_receipt | document_ocr | 486 | 68 | 277.504 | 474.567 | 5.733 | 174.445 | 12162.401 | 4185.33 | PASS (100%) |
| doc_02_tech_report | document_ocr | 486 | 128 | 342.257 | 554.143 | 5.713 | 175.087 | 22790.111 | 4185.96 | PASS (100%) |
| doc_03_math_zh | document_ocr | 494 | 72 | 355.738 | 558.616 | 5.66 | 176.976 | 13123.926 | 4187.33 | PASS (100%) |
