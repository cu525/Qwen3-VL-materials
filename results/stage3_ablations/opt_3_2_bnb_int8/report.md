# Benchmark Summary: `opt_3_2_bnb_int8`

- **Timestamp (UTC)**: 2026-12-26T11:25:22.399094+00:00
- **Model**: `D:\26\三上\计组\期末项目\project\artifacts\models\Qwen3-VL-2B-Instruct` (all_on_cuda=True, dtypes=['torch.bfloat16', 'torch.int8'])
- **Config**: dtype=`bf16`, quant=`bnb_int8`, attn=`sdpa`, sdpa_backend=`auto`, min_pixels=`None`, max_pixels=`None`, video_frames=`8`, max_new_tokens=`128`, ignore_eos=`False`, warmup=`1`, repeats=`3`

## Category & Overall Summary

| Scope | Samples | Avg VisTok | Vision (ms) | LLM Prefill (ms) | TTFT (ms) | Decode TPS | TPOT (ms) | Model E2E (ms) | Peak Alloc (MiB) | Peak Res (MiB) | NVML Peak (MiB) | Quality Score |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| document_ocr | 3 | 2460.3 | 1678.554 | 933.517 | 2612.071 | 1.562 | 640.211 | 44012.381 | 3585.55 | 3866.0 | 6663.62 | 100.00% (100%) |
| image_understanding | 3 | 796.7 | 660.485 | 789.347 | 1449.833 | 1.529 | 654.002 | 12349.858 | 2875.11 | 2968.0 | 5831.29 | 100.00% (100%) |
| short_video | 3 | 533.3 | 621.012 | 652.64 | 1273.653 | 2.56 | 390.597 | 4789.029 | 2558.78 | 2720.0 | 5701.65 | 100.00% (100%) |
| OVERALL | 9 | 1263.4 | 986.684 | 791.835 | 1778.519 | 1.618 | 617.886 | 20383.756 | 3585.55 | 3866.0 | 6663.62 | 100.00% (100%) |

## Per-Sample Breakdown

| Sample ID | Category | VisTok | GenTok | Vision (ms) | TTFT (ms) | Decode TPS | TPOT (ms) | Model E2E (ms) | Alloc Peak (MiB) | Pass |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| img_01_birds | image_understanding | 2040 | 36 | 1169.006 | 1968.257 | 1.519 | 658.332 | 25009.868 | 2875.11 | PASS (100%) |
| img_02_food | image_understanding | 260 | 12 | 440.801 | 1195.93 | 1.543 | 648.006 | 8323.995 | 2476.18 | PASS (100%) |
| img_03_chart | image_understanding | 90 | 5 | 371.648 | 1185.311 | 1.582 | 632.6 | 3715.712 | 2427.22 | PASS (100%) |
| doc_01_receipt | document_ocr | 925 | 68 | 602.443 | 1321.332 | 1.552 | 644.244 | 44485.674 | 2630.95 | PASS (100%) |
| doc_02_tech_report | document_ocr | 1536 | 53 | 1068.77 | 1830.126 | 1.534 | 651.77 | 35722.151 | 2769.1 | PASS (100%) |
| doc_03_math_zh | document_ocr | 4920 | 76 | 3364.448 | 4684.755 | 1.603 | 628.594 | 51829.317 | 3585.55 | PASS (100%) |
| vid_01_carwash | short_video | 520 | 24 | 541.435 | 1071.037 | 4.026 | 349.205 | 9102.74 | 2558.78 | PASS (100%) |
| vid_02_lake | short_video | 540 | 3 | 647.117 | 1360.893 | 1.579 | 637.251 | 2635.395 | 2556.05 | PASS (100%) |
| vid_03_polevault | short_video | 540 | 3 | 674.485 | 1389.028 | 1.614 | 619.962 | 2628.952 | 2558.09 | PASS (100%) |
