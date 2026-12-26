# Batching Benchmark: `opt_3_4_batch_bf16_p512`

| Batch Size | 4-Req Total E2E (ms) | Total Vision (ms) | Avg TTFT (ms) | Agg Valid Decode TPS | Agg Step Decode TPS | Agg E2E TPS | Peak Alloc (MiB) | NVML Peak (MiB) | Quality |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 45060.6 | 1256.8 | 515.68 | 4.07 | 5.861 | 3.973 | 4185.96 | 6121.95 | 73.8% |
| 2 | 25628.29 | 852.85 | 654.14 | 7.196 | 10.362 | 6.985 | 4301.14 | 6115.89 | 73.8% |
| 4 | 13132.54 | 603.76 | 947.46 | 14.363 | 20.682 | 13.631 | 4517.96 | 6310.11 | 73.8% |
