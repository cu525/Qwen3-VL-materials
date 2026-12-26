# Benchmark Summary: `opt_3_2_torchao_fp8`

- **Timestamp (UTC)**: 2026-12-26T11:13:32.285879+00:00
- **Model**: `D:\26\三上\计组\期末项目\project\artifacts\models\Qwen3-VL-2B-Instruct` (all_on_cuda=True, dtypes=['torch.bfloat16'])
- **Config**: dtype=`bf16`, quant=`torchao_fp8`, attn=`sdpa`, sdpa_backend=`auto`, min_pixels=`None`, max_pixels=`None`, video_frames=`8`, max_new_tokens=`128`, ignore_eos=`False`, warmup=`1`, repeats=`3`

## Category & Overall Summary

| Scope | Samples | Avg VisTok | Vision (ms) | LLM Prefill (ms) | TTFT (ms) | Decode TPS | TPOT (ms) | Model E2E (ms) | Peak Alloc (MiB) | Peak Res (MiB) | NVML Peak (MiB) | Quality Score |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| document_ocr | 3 | 2460.3 | 1153.57 | 554.951 | 1708.521 | 5.08 | 196.848 | 14962.95 | 3472.76 | 3592.0 | 6204.25 | 100.00% (100%) |
| image_understanding | 3 | 796.7 | 296.434 | 279.546 | 575.981 | 4.549 | 219.811 | 2554.284 | 2894.51 | 2996.0 | 5567.67 | 100.00% (100%) |
| short_video | 3 | 533.3 | 450.199 | 295.777 | 745.976 | 3.999 | 250.056 | 2996.483 | 2604.02 | 2670.0 | 5330.07 | 100.00% (100%) |
| OVERALL | 9 | 1263.4 | 633.401 | 376.758 | 1010.159 | 4.881 | 204.882 | 6837.905 | 3472.76 | 3592.0 | 6204.25 | 100.00% (100%) |

## Per-Sample Breakdown

| Sample ID | Category | VisTok | GenTok | Vision (ms) | TTFT (ms) | Decode TPS | TPOT (ms) | Model E2E (ms) | Alloc Peak (MiB) | Pass |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| img_01_birds | image_understanding | 2040 | 13 | 699.579 | 1137.88 | 3.874 | 258.154 | 4235.724 | 2894.51 | PASS (100%) |
| img_02_food | image_understanding | 260 | 12 | 130.623 | 383.091 | 5.315 | 212.039 | 2715.518 | 2545.04 | PASS (100%) |
| img_03_chart | image_understanding | 90 | 5 | 59.099 | 206.971 | 7.937 | 126.16 | 711.61 | 2529.49 | PASS (100%) |
| doc_01_receipt | document_ocr | 925 | 68 | 266.338 | 536.792 | 7.998 | 125.038 | 8914.327 | 2672.67 | PASS (100%) |
| doc_02_tech_report | document_ocr | 1536 | 61 | 500.209 | 881.29 | 5.422 | 200.747 | 12926.124 | 2794.97 | PASS (100%) |
| doc_03_math_zh | document_ocr | 4920 | 76 | 2694.162 | 3707.481 | 3.878 | 257.879 | 23048.398 | 3472.76 | PASS (100%) |
| vid_01_carwash | short_video | 520 | 24 | 425.16 | 723.107 | 4.017 | 249.268 | 6456.274 | 2601.94 | PASS (100%) |
| vid_02_lake | short_video | 540 | 3 | 489.283 | 780.63 | 3.923 | 255.135 | 1290.899 | 2604.02 | PASS (100%) |
| vid_03_polevault | short_video | 540 | 3 | 436.154 | 734.19 | 3.937 | 254.043 | 1242.275 | 2602.98 | PASS (100%) |
