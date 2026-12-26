# Benchmark Summary: `opt_3_1_video_16f`

- **Timestamp (UTC)**: 2026-12-26T11:00:28.623801+00:00
- **Model**: `D:\26\三上\计组\期末项目\project\artifacts\models\Qwen3-VL-2B-Instruct` (all_on_cuda=True, dtypes=['torch.bfloat16'])
- **Config**: dtype=`bf16`, quant=`none`, attn=`sdpa`, sdpa_backend=`auto`, min_pixels=`None`, max_pixels=`None`, video_frames=`16`, max_new_tokens=`128`, ignore_eos=`False`, warmup=`1`, repeats=`3`

## Category & Overall Summary

| Scope | Samples | Avg VisTok | Vision (ms) | LLM Prefill (ms) | TTFT (ms) | Decode TPS | TPOT (ms) | Model E2E (ms) | Peak Alloc (MiB) | Peak Res (MiB) | NVML Peak (MiB) | Quality Score |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| short_video | 3 | 1066.7 | 501.311 | 223.029 | 724.339 | 5.624 | 177.822 | 2502.563 | 4327.75 | 4370.0 | 7201.93 | 100.00% (100%) |
| OVERALL | 3 | 1066.7 | 501.311 | 223.029 | 724.339 | 5.624 | 177.822 | 2502.563 | 4327.75 | 4370.0 | 7201.93 | 100.00% (100%) |

## Per-Sample Breakdown

| Sample ID | Category | VisTok | GenTok | Vision (ms) | TTFT (ms) | Decode TPS | TPOT (ms) | Model E2E (ms) | Alloc Peak (MiB) | Pass |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| vid_01_carwash | short_video | 1040 | 27 | 506.571 | 719.509 | 5.635 | 177.499 | 5334.477 | 4317.74 | PASS (100%) |
| vid_02_lake | short_video | 1080 | 3 | 560.662 | 787.332 | 5.559 | 180.136 | 1147.603 | 4327.75 | PASS (100%) |
| vid_03_polevault | short_video | 1080 | 3 | 436.699 | 666.177 | 5.566 | 179.717 | 1025.61 | 4326.49 | PASS (100%) |
