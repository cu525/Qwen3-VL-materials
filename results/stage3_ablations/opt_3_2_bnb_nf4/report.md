# Benchmark Summary: `opt_3_2_bnb_nf4`

- **Timestamp (UTC)**: 2026-12-26T11:30:24.314315+00:00
- **Model**: `D:\26\三上\计组\期末项目\project\artifacts\models\Qwen3-VL-2B-Instruct` (all_on_cuda=True, dtypes=['torch.bfloat16', 'torch.uint8'])
- **Config**: dtype=`bf16`, quant=`bnb_nf4`, attn=`sdpa`, sdpa_backend=`auto`, min_pixels=`None`, max_pixels=`None`, video_frames=`8`, max_new_tokens=`128`, ignore_eos=`False`, warmup=`1`, repeats=`3`

## Category & Overall Summary

| Scope | Samples | Avg VisTok | Vision (ms) | LLM Prefill (ms) | TTFT (ms) | Decode TPS | TPOT (ms) | Model E2E (ms) | Peak Alloc (MiB) | Peak Res (MiB) | NVML Peak (MiB) | Quality Score |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| document_ocr | 3 | 2460.3 | 1259.205 | 490.695 | 1749.9 | 5.609 | 178.282 | 11793.122 | 2621.82 | 2782.0 | 5760.16 | 100.00% (100%) |
| image_understanding | 3 | 796.7 | 404.135 | 316.888 | 721.023 | 4.822 | 207.396 | 3831.962 | 1977.92 | 2082.0 | 5020.24 | 100.00% (100%) |
| short_video | 3 | 533.3 | 424.612 | 305.84 | 730.452 | 4.782 | 209.125 | 2264.035 | 1667.09 | 1692.0 | 4559.83 | 100.00% (100%) |
| OVERALL | 9 | 1263.4 | 695.984 | 371.141 | 1067.125 | 5.356 | 186.709 | 5963.04 | 2621.82 | 2782.0 | 5760.16 | 100.00% (100%) |

## Per-Sample Breakdown

| Sample ID | Category | VisTok | GenTok | Vision (ms) | TTFT (ms) | Decode TPS | TPOT (ms) | Model E2E (ms) | Alloc Peak (MiB) | Pass |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| img_01_birds | image_understanding | 2040 | 31 | 857.969 | 1214.447 | 4.848 | 206.262 | 7402.307 | 1977.92 | PASS (100%) |
| img_02_food | image_understanding | 260 | 12 | 201.932 | 514.077 | 4.735 | 211.267 | 2838.018 | 1601.94 | PASS (100%) |
| img_03_chart | image_understanding | 90 | 5 | 152.505 | 434.546 | 4.88 | 205.254 | 1255.56 | 1543.74 | PASS (100%) |
| doc_01_receipt | document_ocr | 925 | 51 | 446.578 | 734.374 | 4.906 | 203.862 | 10927.434 | 1740.6 | PASS (100%) |
| doc_02_tech_report | document_ocr | 1536 | 53 | 510.368 | 781.956 | 13.563 | 118.419 | 6939.763 | 1871.83 | PASS (100%) |
| doc_03_math_zh | document_ocr | 4920 | 68 | 2820.67 | 3733.371 | 4.863 | 205.654 | 17512.17 | 2621.82 | PASS (100%) |
| vid_01_carwash | short_video | 520 | 19 | 399.15 | 708.279 | 4.773 | 209.525 | 4479.729 | 1665.2 | PASS (100%) |
| vid_02_lake | short_video | 540 | 3 | 421.818 | 726.87 | 4.594 | 217.99 | 1162.85 | 1667.09 | PASS (100%) |
| vid_03_polevault | short_video | 540 | 3 | 452.868 | 756.207 | 5.16 | 196.66 | 1149.527 | 1667.06 | PASS (100%) |
