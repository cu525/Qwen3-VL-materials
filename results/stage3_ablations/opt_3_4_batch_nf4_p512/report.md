# Batching Benchmark: `opt_3_4_batch_nf4_p512`

| Batch Size | 4-Req Total E2E (ms) | Total Vision (ms) | Avg TTFT (ms) | Agg Valid Decode TPS | Agg Step Decode TPS | Agg E2E TPS | Peak Alloc (MiB) | NVML Peak (MiB) | Quality |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 54974.84 | 1256.33 | 611.11 | 3.086 | 4.801 | 3.022 | 1652.13 | 3433.69 | 100.0% |
| 2 | 30723.64 | 850.1 | 757.35 | 5.546 | 8.628 | 5.403 | 1762.56 | 3556.08 | 100.0% |
| 4 | 15443.8 | 585.2 | 947.08 | 11.175 | 17.384 | 10.749 | 1963.58 | 3783.45 | 95.0% |
