# llama.cpp CUDA Benchmark: `opt_3_4_llamacpp_q4_p512`

- **Model**: `Qwen3VL-2B-Instruct-Q4_K_M.gguf` + `mmproj-Qwen3VL-2B-Instruct-F16.gguf` (`ngl=99`, `fa=on`)
- **OVERALL (6 Image/Doc Samples)**: avg_prompt_eval=`166.543 ms`, weighted_decode_tps=`155.151 tok/s`, weighted_tpot=`6.445 ms`, avg_e2e=`518.076 ms`, max_nvml=`4998.95 MiB`, quality=`94.5%`

| Sample ID | Category | PromptTok | GenTok | Prompt+Vis (ms) | Decode TPS | TPOT (ms) | E2E (ms) | NVML Peak (MiB) | Quality |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| img_01_birds | image_understanding | 547 | 27 | 203.57 | 154.035 | 6.494 | 411.533 | 4993.51 | 100% |
| img_02_food | image_understanding | 294 | 12 | 110.042 | 153.938 | 6.497 | 214.627 | 4994.01 | 100% |
| img_03_chart | image_understanding | 120 | 5 | 52.052 | 149.136 | 6.705 | 105.448 | 4994.01 | 100% |
| doc_01_receipt | document_ocr | 544 | 68 | 212.926 | 152.645 | 6.551 | 687.094 | 4998.95 | 100% |
| doc_02_tech_report | document_ocr | 548 | 53 | 203.923 | 151.666 | 6.594 | 591.106 | 4998.95 | 100% |
| doc_03_math_zh | document_ocr | 557 | 128 | 216.747 | 151.271 | 6.611 | 1098.648 | 4974.95 | 67% |
