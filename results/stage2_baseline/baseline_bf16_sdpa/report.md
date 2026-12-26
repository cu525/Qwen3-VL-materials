# Benchmark Summary: `baseline_bf16_sdpa`

- **Timestamp (UTC)**: 2026-12-26T05:03:22.650439+00:00
- **Model**: `D:\26\三上\计组\期末项目\project\artifacts\models\Qwen3-VL-2B-Instruct` (all_on_cuda=True, dtypes=['torch.bfloat16'])
- **Config**: dtype=`bf16`, quant=`none`, attn=`sdpa`, sdpa_backend=`auto`, min_pixels=`None`, max_pixels=`None`, video_frames=`8`, max_new_tokens=`128`, ignore_eos=`False`, warmup=`1`, repeats=`3`

## Category & Overall Summary

| Scope | Samples | Avg VisTok | Vision (ms) | LLM Prefill (ms) | TTFT (ms) | Decode TPS | TPOT (ms) | Model E2E (ms) | Peak Alloc (MiB) | Peak Res (MiB) | NVML Peak (MiB) | Quality Score |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| document_ocr | 3 | 2460.3 | 1325.688 | 449.739 | 1775.428 | 5.763 | 173.523 | 13112.249 | 5175.73 | 5310.0 | 7887.57 | 100.00% (100%) |
| image_understanding | 3 | 796.7 | 371.147 | 245.219 | 616.366 | 5.662 | 176.602 | 3559.736 | 4528.88 | 4582.0 | 7409.26 | 100.00% (100%) |
| short_video | 3 | 533.3 | 382.099 | 203.06 | 585.159 | 5.711 | 175.104 | 2161.091 | 4198.49 | 4214.0 | 6722.01 | 100.00% (100%) |
| OVERALL | 9 | 1263.4 | 692.978 | 299.34 | 992.318 | 5.739 | 174.243 | 6277.692 | 5175.73 | 5310.0 | 7887.57 | 100.00% (100%) |

## Per-Sample Breakdown

| Sample ID | Category | VisTok | GenTok | Vision (ms) | TTFT (ms) | Decode TPS | TPOT (ms) | Model E2E (ms) | Alloc Peak (MiB) | Pass |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| img_01_birds | image_understanding | 2040 | 36 | 855.282 | 1183.699 | 5.694 | 175.639 | 7331.07 | 4528.88 | PASS (100%) |
| img_02_food | image_understanding | 260 | 12 | 157.792 | 359.83 | 5.554 | 180.082 | 2340.73 | 4131.92 | PASS (100%) |
| img_03_chart | image_understanding | 90 | 5 | 100.368 | 305.57 | 5.705 | 175.46 | 1007.409 | 4092.0 | PASS (100%) |
| doc_01_receipt | document_ocr | 925 | 68 | 489.591 | 689.301 | 5.743 | 174.111 | 12354.767 | 4282.55 | PASS (100%) |
| doc_02_tech_report | document_ocr | 1536 | 55 | 693.902 | 953.112 | 5.725 | 174.665 | 10385.038 | 4417.58 | PASS (100%) |
| doc_03_math_zh | document_ocr | 4920 | 76 | 2793.571 | 3683.87 | 5.808 | 172.174 | 16596.942 | 5175.73 | PASS (100%) |
| vid_01_carwash | short_video | 520 | 24 | 372.604 | 582.324 | 5.678 | 176.153 | 4633.849 | 4194.96 | PASS (100%) |
| vid_02_lake | short_video | 540 | 3 | 344.157 | 540.193 | 5.904 | 169.412 | 879.016 | 4198.49 | PASS (100%) |
| vid_03_polevault | short_video | 540 | 3 | 429.537 | 632.961 | 5.927 | 168.725 | 970.409 | 4198.19 | PASS (100%) |
