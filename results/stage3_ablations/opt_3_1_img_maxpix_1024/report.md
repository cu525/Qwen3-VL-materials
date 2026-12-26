# Benchmark Summary: `opt_3_1_img_maxpix_1024`

- **Timestamp (UTC)**: 2026-12-26T10:47:18.992218+00:00
- **Model**: `D:\26\三上\计组\期末项目\project\artifacts\models\Qwen3-VL-2B-Instruct` (all_on_cuda=True, dtypes=['torch.bfloat16'])
- **Config**: dtype=`bf16`, quant=`none`, attn=`sdpa`, sdpa_backend=`auto`, min_pixels=`65536`, max_pixels=`1048576`, video_frames=`8`, max_new_tokens=`128`, ignore_eos=`False`, warmup=`1`, repeats=`3`

## Category & Overall Summary

| Scope | Samples | Avg VisTok | Vision (ms) | LLM Prefill (ms) | TTFT (ms) | Decode TPS | TPOT (ms) | Model E2E (ms) | Peak Alloc (MiB) | Peak Res (MiB) | NVML Peak (MiB) | Quality Score |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| document_ocr | 3 | 979.3 | 454.19 | 186.71 | 640.899 | 6.493 | 154.002 | 11369.701 | 4302.66 | 4324.0 | 7020.06 | 100.00% (100%) |
| image_understanding | 3 | 452.7 | 200.248 | 177.644 | 377.892 | 6.519 | 153.393 | 2474.261 | 4300.27 | 4324.0 | 6977.41 | 100.00% (100%) |
| OVERALL | 6 | 716 | 327.219 | 182.177 | 509.396 | 6.498 | 153.902 | 6921.981 | 4302.66 | 4324.0 | 7020.06 | 100.00% (100%) |

## Per-Sample Breakdown

| Sample ID | Category | VisTok | GenTok | Vision (ms) | TTFT (ms) | Decode TPS | TPOT (ms) | Model E2E (ms) | Alloc Peak (MiB) | Pass |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| img_01_birds | image_understanding | 1008 | 27 | 408.936 | 591.21 | 6.461 | 155.137 | 4624.781 | 4300.27 | PASS (100%) |
| img_02_food | image_understanding | 260 | 12 | 96.344 | 266.913 | 6.666 | 150.397 | 1921.278 | 4131.6 | PASS (100%) |
| img_03_chart | image_understanding | 90 | 5 | 95.464 | 275.553 | 6.677 | 150.293 | 876.725 | 4092.38 | PASS (100%) |
| doc_01_receipt | document_ocr | 925 | 68 | 421.265 | 600.553 | 6.853 | 146.073 | 10387.45 | 4281.62 | PASS (100%) |
| doc_02_tech_report | document_ocr | 1014 | 65 | 482.405 | 669.543 | 6.238 | 160.314 | 10929.67 | 4302.66 | PASS (100%) |
| doc_03_math_zh | document_ocr | 999 | 79 | 458.9 | 652.602 | 6.426 | 155.633 | 12791.983 | 4300.05 | PASS (100%) |
