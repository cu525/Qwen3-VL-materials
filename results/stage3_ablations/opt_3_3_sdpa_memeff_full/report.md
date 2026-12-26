# Benchmark Summary: `opt_3_3_sdpa_memeff_full`

- **Timestamp (UTC)**: 2026-12-26T12:10:18.769362+00:00
- **Model**: `D:\26\三上\计组\期末项目\project\artifacts\models\Qwen3-VL-2B-Instruct` (all_on_cuda=True, dtypes=['torch.bfloat16'])
- **Config**: dtype=`bf16`, quant=`none`, attn=`sdpa`, sdpa_backend=`mem_efficient`, min_pixels=`None`, max_pixels=`None`, video_frames=`8`, max_new_tokens=`128`, ignore_eos=`False`, warmup=`1`, repeats=`3`

## Category & Overall Summary

| Scope | Samples | Avg VisTok | Vision (ms) | LLM Prefill (ms) | TTFT (ms) | Decode TPS | TPOT (ms) | Model E2E (ms) | Peak Alloc (MiB) | Peak Res (MiB) | NVML Peak (MiB) | Quality Score |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| document_ocr | 3 | 2460.3 | 1277.362 | 451.607 | 1728.968 | 6.877 | 145.409 | 11229.006 | 5175.73 | 5310.0 | 7443.68 | 100.00% (100%) |
| image_understanding | 3 | 796.7 | 370.603 | 237.77 | 608.373 | 5.678 | 176.118 | 3543.677 | 4528.88 | 4582.0 | 6616.43 | 100.00% (100%) |
| OVERALL | 6 | 1628.5 | 823.982 | 344.689 | 1168.67 | 6.594 | 151.651 | 7386.342 | 5175.73 | 5310.0 | 7443.68 | 100.00% (100%) |

## Per-Sample Breakdown

| Sample ID | Category | VisTok | GenTok | Vision (ms) | TTFT (ms) | Decode TPS | TPOT (ms) | Model E2E (ms) | Alloc Peak (MiB) | Pass |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| img_01_birds | image_understanding | 2040 | 36 | 863.744 | 1195.13 | 5.705 | 175.284 | 7330.068 | 4528.88 | PASS (100%) |
| img_02_food | image_understanding | 260 | 12 | 151.879 | 350.094 | 5.587 | 179.019 | 2319.31 | 4131.92 | PASS (100%) |
| img_03_chart | image_understanding | 90 | 5 | 96.185 | 279.894 | 5.707 | 175.44 | 981.653 | 4092.0 | PASS (100%) |
| doc_01_receipt | document_ocr | 925 | 68 | 314.974 | 507.741 | 10.027 | 112.976 | 8077.133 | 4282.55 | PASS (100%) |
| doc_02_tech_report | document_ocr | 1536 | 55 | 649.235 | 910.596 | 7.728 | 144.491 | 8713.082 | 4417.58 | PASS (100%) |
| doc_03_math_zh | document_ocr | 4920 | 76 | 2867.876 | 3768.568 | 5.713 | 175.043 | 16896.803 | 5175.73 | PASS (100%) |
