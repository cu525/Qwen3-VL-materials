# llama.cpp CUDA Benchmark: `opt_3_4_llamacpp_q8_full`

- **Model**: `Qwen3VL-2B-Instruct-Q8_0.gguf` + `mmproj-Qwen3VL-2B-Instruct-F16.gguf` (`ngl=99`, `fa=on`)
- **OVERALL (6 Image/Doc Samples)**: avg_prompt_eval=`632.913 ms`, weighted_decode_tps=`102.914 tok/s`, weighted_tpot=`9.717 ms`, avg_e2e=`1102.103 ms`, max_nvml=`6033.51 MiB`, quality=`100.0%`

| Sample ID | Category | PromptTok | GenTok | Prompt+Vis (ms) | Decode TPS | TPOT (ms) | E2E (ms) | NVML Peak (MiB) | Quality |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| img_01_birds | image_understanding | 2077 | 13 | 1163.202 | 96.856 | 10.325 | 1393.224 | 6001.76 | 100% |
| img_02_food | image_understanding | 294 | 12 | 118.66 | 104.778 | 9.545 | 283.776 | 6001.76 | 100% |
| img_03_chart | image_understanding | 120 | 5 | 61.64 | 100.915 | 9.91 | 125.359 | 6003.76 | 100% |
| doc_01_receipt | document_ocr | 956 | 68 | 417.283 | 103.059 | 9.704 | 1126.856 | 6003.76 | 100% |
| doc_02_tech_report | document_ocr | 1580 | 53 | 760.781 | 99.57 | 10.043 | 1407.368 | 6003.76 | 100% |
| doc_03_math_zh | document_ocr | 2111 | 75 | 1275.914 | 98.002 | 10.204 | 2276.033 | 6033.51 | 100% |
