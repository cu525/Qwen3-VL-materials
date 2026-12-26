# Benchmark Summary: `opt_3_3_sdpa_math_p512`

- **Timestamp (UTC)**: 2026-12-26T12:02:11.749153+00:00
- **Model**: `D:\26\三上\计组\期末项目\project\artifacts\models\Qwen3-VL-2B-Instruct` (all_on_cuda=True, dtypes=['torch.bfloat16'])
- **Config**: dtype=`bf16`, quant=`none`, attn=`sdpa`, sdpa_backend=`math`, min_pixels=`65536`, max_pixels=`524288`, video_frames=`8`, max_new_tokens=`128`, ignore_eos=`False`, warmup=`1`, repeats=`3`

## Category & Overall Summary

| Scope | Samples | Avg VisTok | Vision (ms) | LLM Prefill (ms) | TTFT (ms) | Decode TPS | TPOT (ms) | Model E2E (ms) | Peak Alloc (MiB) | Peak Res (MiB) | NVML Peak (MiB) | Quality Score |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| document_ocr | 3 | 488.7 | 599.56 | 242.997 | 842.558 | 4.988 | 200.466 | 17815.345 | 4696.25 | 4720.0 | 6508.83 | 100.00% (100%) |
| image_understanding | 3 | 276.7 | 318.201 | 244.038 | 562.239 | 4.968 | 201.274 | 3983.895 | 4663.45 | 4688.0 | 6366.72 | 100.00% (100%) |
| OVERALL | 6 | 382.7 | 458.881 | 243.518 | 702.399 | 4.985 | 200.601 | 10899.62 | 4696.25 | 4720.0 | 6508.83 | 100.00% (100%) |

## Per-Sample Breakdown

| Sample ID | Category | VisTok | GenTok | Vision (ms) | TTFT (ms) | Decode TPS | TPOT (ms) | Model E2E (ms) | Alloc Peak (MiB) | Pass |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| img_01_birds | image_understanding | 480 | 37 | 560.313 | 796.982 | 5.013 | 199.487 | 7978.501 | 4663.45 | PASS (100%) |
| img_02_food | image_understanding | 260 | 12 | 274.159 | 528.528 | 4.823 | 207.349 | 2809.373 | 4264.23 | PASS (100%) |
| img_03_chart | image_understanding | 90 | 5 | 120.132 | 361.208 | 4.988 | 200.651 | 1163.812 | 4101.27 | PASS (100%) |
| doc_01_receipt | document_ocr | 486 | 68 | 608.747 | 855.451 | 4.989 | 200.443 | 14285.162 | 4676.47 | PASS (100%) |
| doc_02_tech_report | document_ocr | 486 | 128 | 573.441 | 813.236 | 4.996 | 200.167 | 26234.467 | 4676.47 | PASS (100%) |
| doc_03_math_zh | document_ocr | 494 | 61 | 616.492 | 858.986 | 4.973 | 201.124 | 12926.407 | 4696.25 | PASS (100%) |
