# Benchmark Summary: `opt_3_2_fp16`

- **Timestamp (UTC)**: 2026-12-26T11:08:04.153923+00:00
- **Model**: `D:\26\三上\计组\期末项目\project\artifacts\models\Qwen3-VL-2B-Instruct` (all_on_cuda=True, dtypes=['torch.float16'])
- **Config**: dtype=`fp16`, quant=`none`, attn=`sdpa`, sdpa_backend=`auto`, min_pixels=`None`, max_pixels=`None`, video_frames=`8`, max_new_tokens=`128`, ignore_eos=`False`, warmup=`1`, repeats=`3`

## Category & Overall Summary

| Scope | Samples | Avg VisTok | Vision (ms) | LLM Prefill (ms) | TTFT (ms) | Decode TPS | TPOT (ms) | Model E2E (ms) | Peak Alloc (MiB) | Peak Res (MiB) | NVML Peak (MiB) | Quality Score |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| document_ocr | 3 | 2460.3 | 1322.596 | 477.281 | 1799.877 | 5.735 | 174.366 | 13540.514 | 5175.73 | 5310.0 | 7885.84 | 100.00% (100%) |
| image_understanding | 3 | 796.7 | 376.534 | 249.271 | 625.806 | 5.571 | 179.512 | 3617.678 | 4528.88 | 4582.0 | 7554.73 | 100.00% (100%) |
| short_video | 3 | 533.3 | 412.394 | 213.222 | 625.615 | 5.683 | 175.975 | 2209.389 | 4198.49 | 4214.0 | 6784.93 | 100.00% (100%) |
| OVERALL | 9 | 1263.4 | 703.841 | 313.258 | 1017.099 | 5.7 | 175.444 | 6455.86 | 5175.73 | 5310.0 | 7885.84 | 100.00% (100%) |

## Per-Sample Breakdown

| Sample ID | Category | VisTok | GenTok | Vision (ms) | TTFT (ms) | Decode TPS | TPOT (ms) | Model E2E (ms) | Alloc Peak (MiB) | Pass |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| img_01_birds | image_understanding | 2040 | 36 | 862.07 | 1199.06 | 5.549 | 180.21 | 7506.403 | 4528.88 | PASS (100%) |
| img_02_food | image_understanding | 260 | 12 | 161.13 | 362.594 | 5.526 | 181.035 | 2353.973 | 4131.92 | PASS (100%) |
| img_03_chart | image_understanding | 90 | 5 | 106.401 | 315.763 | 5.91 | 169.224 | 992.659 | 4092.0 | PASS (100%) |
| doc_01_receipt | document_ocr | 925 | 68 | 464.513 | 675.858 | 5.674 | 176.26 | 12485.298 | 4282.55 | PASS (100%) |
| doc_02_tech_report | document_ocr | 1536 | 61 | 655.785 | 914.381 | 5.684 | 175.969 | 11472.534 | 4417.58 | PASS (100%) |
| doc_03_math_zh | document_ocr | 4920 | 76 | 2847.491 | 3809.392 | 5.836 | 171.391 | 16663.71 | 5175.73 | PASS (100%) |
| vid_01_carwash | short_video | 520 | 24 | 444.789 | 655.477 | 5.707 | 175.255 | 4686.345 | 4194.96 | PASS (100%) |
| vid_02_lake | short_video | 540 | 3 | 385.164 | 598.435 | 5.731 | 174.742 | 947.92 | 4198.49 | PASS (100%) |
| vid_03_polevault | short_video | 540 | 3 | 407.228 | 622.934 | 5.391 | 185.484 | 993.902 | 4198.19 | PASS (100%) |
