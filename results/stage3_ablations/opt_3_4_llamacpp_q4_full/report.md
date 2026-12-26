# llama.cpp CUDA Benchmark: `opt_3_4_llamacpp_q4_full`

- **Model**: `Qwen3VL-2B-Instruct-Q4_K_M.gguf` + `mmproj-Qwen3VL-2B-Instruct-F16.gguf` (`ngl=99`, `fa=on`)
- **OVERALL (6 Image/Doc Samples)**: avg_prompt_eval=`637.313 ms`, weighted_decode_tps=`144.694 tok/s`, weighted_tpot=`6.911 ms`, avg_e2e=`1016.912 ms`, max_nvml=`5318.95 MiB`, quality=`100.0%`

| Sample ID | Category | PromptTok | GenTok | Prompt+Vis (ms) | Decode TPS | TPOT (ms) | E2E (ms) | NVML Peak (MiB) | Quality |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| img_01_birds | image_understanding | 2077 | 13 | 1172.05 | 133.482 | 7.492 | 1361.876 | 5312.95 | 100% |
| img_02_food | image_understanding | 294 | 12 | 118.436 | 153.11 | 6.535 | 238.071 | 5312.95 | 100% |
| img_03_chart | image_understanding | 120 | 5 | 56.101 | 150.613 | 6.64 | 110.521 | 5312.95 | 100% |
| doc_01_receipt | document_ocr | 956 | 71 | 425.543 | 147.794 | 6.766 | 954.655 | 5312.95 | 100% |
| doc_02_tech_report | document_ocr | 1580 | 53 | 770.683 | 139.411 | 7.173 | 1277.727 | 5312.95 | 100% |
| doc_03_math_zh | document_ocr | 2111 | 86 | 1281.066 | 136.289 | 7.337 | 2158.62 | 5318.95 | 100% |
