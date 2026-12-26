# Benchmark Summary: `opt_3_1_video_4f`

- **Timestamp (UTC)**: 2026-12-26T10:57:37.069966+00:00
- **Model**: `D:\26\三上\计组\期末项目\project\artifacts\models\Qwen3-VL-2B-Instruct` (all_on_cuda=True, dtypes=['torch.bfloat16'])
- **Config**: dtype=`bf16`, quant=`none`, attn=`sdpa`, sdpa_backend=`auto`, min_pixels=`None`, max_pixels=`None`, video_frames=`4`, max_new_tokens=`128`, ignore_eos=`False`, warmup=`1`, repeats=`3`

## Category & Overall Summary

| Scope | Samples | Avg VisTok | Vision (ms) | LLM Prefill (ms) | TTFT (ms) | Decode TPS | TPOT (ms) | Model E2E (ms) | Peak Alloc (MiB) | Peak Res (MiB) | NVML Peak (MiB) | Quality Score |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| short_video | 3 | 266.7 | 317.534 | 213.849 | 531.383 | 5.642 | 177.237 | 2362.828 | 4136.76 | 4178.0 | 7076.76 | 100.00% (100%) |
| OVERALL | 3 | 266.7 | 317.534 | 213.849 | 531.383 | 5.642 | 177.237 | 2362.828 | 4136.76 | 4178.0 | 7076.76 | 100.00% (100%) |

## Per-Sample Breakdown

| Sample ID | Category | VisTok | GenTok | Vision (ms) | TTFT (ms) | Decode TPS | TPOT (ms) | Model E2E (ms) | Alloc Peak (MiB) | Pass |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| vid_01_carwash | short_video | 260 | 28 | 313.485 | 517.001 | 5.635 | 177.507 | 5309.698 | 4134.42 | PASS (100%) |
| vid_02_lake | short_video | 270 | 3 | 283.372 | 504.135 | 5.877 | 170.674 | 845.483 | 4136.76 | PASS (100%) |
| vid_03_polevault | short_video | 270 | 3 | 355.745 | 573.014 | 5.554 | 180.144 | 933.303 | 4136.51 | PASS (100%) |
