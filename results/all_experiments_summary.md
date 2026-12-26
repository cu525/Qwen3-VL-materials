# All Experiments Master Summary (Auto-Generated from JSON)

| Stage | Run Name | Engine | N | Avg VisTok | Vision (ms) | TTFT/Prompt (ms) | Decode TPS | TPOT (ms) | E2E (ms) | Alloc Peak (MiB) | NVML Peak (MiB) | Quality |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Stage 2 Baseline | `baseline_bf16_sdpa` | hf-transformers | 9 | 1263.4 | 692.978 | 992.318 | 5.739 | 174.243 | 6277.692 | 5175.73 | 7887.57 | 100.0% |
| Stage 3.1 Vision | `opt_3_1_img_maxpix_1024` | hf-transformers | 6 | 716 | 327.219 | 509.396 | 6.498 | 153.902 | 6921.981 | 4302.66 | 7020.06 | 100.0% |
| Stage 3.1 Vision | `opt_3_1_img_maxpix_512` | hf-transformers | 6 | 382.7 | 250.178 | 455.385 | 5.656 | 176.793 | 9766.494 | 4187.33 | 6779.72 | 100.0% |
| Stage 3.1 Vision | `opt_3_1_img_maxpix_256` | hf-transformers | 6 | 219.5 | 193.863 | 403.3 | 5.651 | 176.961 | 7924.154 | 4130.93 | 7121.86 | 87.8% |
| Stage 3.1 Video | `opt_3_1_video_4f` | hf-transformers | 3 | 266.7 | 317.534 | 531.383 | 5.642 | 177.237 | 2362.828 | 4136.76 | 7076.76 | 100.0% |
| Stage 3.1 Video | `opt_3_1_video_16f` | hf-transformers | 3 | 1066.7 | 501.311 | 724.339 | 5.624 | 177.822 | 2502.563 | 4327.75 | 7201.93 | 100.0% |
| Stage 3.2 Quant | `opt_3_2_fp16` | hf-transformers | 9 | 1263.4 | 703.841 | 1017.099 | 5.7 | 175.444 | 6455.86 | 5175.73 | 7885.84 | 100.0% |
| Stage 3.2 Quant | `opt_3_2_torchao_fp8` | hf-transformers | 9 | 1263.4 | 633.401 | 1010.159 | 4.881 | 204.882 | 6837.905 | 3472.76 | 6204.25 | 100.0% |
| Stage 3.2 Quant | `opt_3_2_bnb_int8` | hf-transformers | 9 | 1263.4 | 986.684 | 1778.519 | 1.618 | 617.886 | 20383.756 | 3585.55 | 6663.62 | 100.0% |
| Stage 3.2 Quant | `opt_3_2_bnb_nf4` | hf-transformers | 9 | 1263.4 | 695.984 | 1067.125 | 5.356 | 186.709 | 5963.04 | 2621.82 | 5760.16 | 100.0% |
| Stage 3.3 Attn | `opt_3_3_attn_eager_p512` | hf-transformers | 6 | 382.7 | 370.763 | 594.2 | 5.14 | 194.558 | 10484.216 | 4725.35 | 6774.91 | 100.0% |
| Stage 3.3 Attn | `opt_3_3_sdpa_math_p512` | hf-transformers | 6 | 382.7 | 458.881 | 702.399 | 4.985 | 200.601 | 10899.62 | 4696.25 | 6508.83 | 100.0% |
| Stage 3.3 Attn | `opt_3_3_sdpa_memeff_p512` | hf-transformers | 6 | 382.7 | 261.814 | 460.564 | 5.829 | 171.564 | 9496.276 | 4187.33 | 6494.8 | 100.0% |
| Stage 3.3 Attn | `opt_3_3_sdpa_memeff_full` | hf-transformers | 6 | 1628.5 | 823.982 | 1168.67 | 6.594 | 151.651 | 7386.342 | 5175.73 | 7443.68 | 100.0% |
| Stage 3.4 Engine | `opt_3_4_llamacpp_q8_full` | llama.cpp-cuda | 6 | - | - | 632.913 | 102.914 | 9.717 | 1102.103 | - | 6033.51 | 100.0% |
| Stage 3.4 Engine | `opt_3_4_llamacpp_q4_full` | llama.cpp-cuda | 6 | - | - | 637.313 | 144.694 | 6.911 | 1016.912 | - | 5318.95 | 100.0% |
| Stage 3.4 Engine | `opt_3_4_llamacpp_q4_p512` | llama.cpp-cuda | 6 | - | - | 166.543 | 155.151 | 6.445 | 518.076 | - | 4998.95 | 94.5% |
