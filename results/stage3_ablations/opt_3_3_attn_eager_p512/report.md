# Benchmark Summary: `opt_3_3_attn_eager_p512`

- **Timestamp (UTC)**: 2026-12-26T11:57:47.492433+00:00
- **Model**: `D:\26\三上\计组\期末项目\project\artifacts\models\Qwen3-VL-2B-Instruct` (all_on_cuda=True, dtypes=['torch.bfloat16'])
- **Config**: dtype=`bf16`, quant=`none`, attn=`eager`, sdpa_backend=`auto`, min_pixels=`65536`, max_pixels=`524288`, video_frames=`8`, max_new_tokens=`128`, ignore_eos=`False`, warmup=`1`, repeats=`3`

## Category & Overall Summary

| Scope | Samples | Avg VisTok | Vision (ms) | LLM Prefill (ms) | TTFT (ms) | Decode TPS | TPOT (ms) | Model E2E (ms) | Peak Alloc (MiB) | Peak Res (MiB) | NVML Peak (MiB) | Quality Score |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| document_ocr | 3 | 488.7 | 469.237 | 225.317 | 694.554 | 5.151 | 194.142 | 17131.904 | 4725.35 | 4900.0 | 6774.91 | 100.00% (100%) |
| image_understanding | 3 | 276.7 | 272.289 | 221.558 | 493.846 | 5.086 | 196.628 | 3836.528 | 4689.67 | 4858.0 | 6488.75 | 100.00% (100%) |
| OVERALL | 6 | 382.7 | 370.763 | 223.437 | 594.2 | 5.14 | 194.558 | 10484.216 | 4725.35 | 4900.0 | 6774.91 | 100.00% (100%) |

## Per-Sample Breakdown

| Sample ID | Category | VisTok | GenTok | Vision (ms) | TTFT (ms) | Decode TPS | TPOT (ms) | Model E2E (ms) | Alloc Peak (MiB) | Pass |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| img_01_birds | image_understanding | 480 | 37 | 479.286 | 707.095 | 5.103 | 195.984 | 7762.509 | 4689.67 | PASS (100%) |
| img_02_food | image_understanding | 260 | 12 | 227.752 | 479.705 | 5.009 | 199.629 | 2675.621 | 4265.46 | PASS (100%) |
| img_03_chart | image_understanding | 90 | 5 | 109.828 | 294.739 | 5.155 | 194.179 | 1071.454 | 4097.62 | PASS (100%) |
| doc_01_receipt | document_ocr | 486 | 68 | 472.923 | 700.456 | 5.148 | 194.322 | 13720.019 | 4704.06 | PASS (100%) |
| doc_02_tech_report | document_ocr | 486 | 128 | 440.075 | 664.184 | 5.156 | 194.023 | 25305.111 | 4704.06 | PASS (100%) |
| doc_03_math_zh | document_ocr | 494 | 61 | 494.713 | 719.022 | 5.15 | 194.192 | 12370.583 | 4725.35 | PASS (100%) |
