# Benchmark Summary: `opt_3_3_sdpa_memeff_p512`

- **Timestamp (UTC)**: 2026-12-26T12:06:07.437469+00:00
- **Model**: `D:\26\三上\计组\期末项目\project\artifacts\models\Qwen3-VL-2B-Instruct` (all_on_cuda=True, dtypes=['torch.bfloat16'])
- **Config**: dtype=`bf16`, quant=`none`, attn=`sdpa`, sdpa_backend=`mem_efficient`, min_pixels=`65536`, max_pixels=`524288`, video_frames=`8`, max_new_tokens=`128`, ignore_eos=`False`, warmup=`1`, repeats=`3`

## Category & Overall Summary

| Scope | Samples | Avg VisTok | Vision (ms) | LLM Prefill (ms) | TTFT (ms) | Decode TPS | TPOT (ms) | Model E2E (ms) | Peak Alloc (MiB) | Peak Res (MiB) | NVML Peak (MiB) | Quality Score |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| document_ocr | 3 | 488.7 | 330.004 | 201.176 | 531.18 | 5.84 | 171.236 | 15657.033 | 4187.33 | 4200.0 | 6494.8 | 100.00% (100%) |
| image_understanding | 3 | 276.7 | 193.624 | 196.323 | 389.947 | 5.771 | 173.269 | 3335.52 | 4183.62 | 4198.0 | 6073.74 | 100.00% (100%) |
| OVERALL | 6 | 382.7 | 261.814 | 198.75 | 460.564 | 5.829 | 171.564 | 9496.276 | 4187.33 | 4200.0 | 6494.8 | 100.00% (100%) |

## Per-Sample Breakdown

| Sample ID | Category | VisTok | GenTok | Vision (ms) | TTFT (ms) | Decode TPS | TPOT (ms) | Model E2E (ms) | Alloc Peak (MiB) | Pass |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| img_01_birds | image_understanding | 480 | 37 | 318.108 | 512.93 | 5.765 | 173.474 | 6757.989 | 4183.62 | PASS (100%) |
| img_02_food | image_understanding | 260 | 12 | 159.904 | 353.258 | 5.71 | 175.122 | 2279.599 | 4133.71 | PASS (100%) |
| img_03_chart | image_understanding | 90 | 5 | 102.86 | 303.654 | 6.014 | 166.329 | 968.971 | 4092.0 | PASS (100%) |
| doc_01_receipt | document_ocr | 486 | 68 | 346.849 | 550.396 | 5.828 | 171.594 | 12047.191 | 4185.33 | PASS (100%) |
| doc_02_tech_report | document_ocr | 486 | 128 | 312.747 | 513.726 | 5.791 | 172.685 | 22444.667 | 4185.96 | PASS (100%) |
| doc_03_math_zh | document_ocr | 494 | 72 | 330.416 | 529.418 | 5.942 | 168.307 | 12479.241 | 4187.33 | PASS (100%) |
