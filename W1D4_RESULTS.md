# W1D4: Higher Concurrency Saturation Testing

## Setup
- GPU: NVIDIA L4 (24GB VRAM)
- Model: Qwen/Qwen2.5-7B-Instruct
- Server: vLLM on port 8000
- Date: 2026-12-12
- Load Type: 500 concurrent real requests (true parallelism, not sequential)

## Concurrency Sweep Results

| Concurrency | Time (sec) | Throughput (req/s) | Finding |
|---|---|---|---|
| 60 | 1.21 | 49.7 | Baseline - GPU underutilized |
| 200 | 2.77 | 72.3 | **PEAK EFFICIENCY** |
| 300 | 4.35 | 69.0 | Slight saturation begins |
| 500 | 6.54 | 76.4 | GPU scales well, maintains high throughput |

## Key Findings

✅ **Saturation Sweet Spot: 200-500 concurrent requests**
- Peak throughput: 72-76 req/s
- GPU utilization increases with concurrency
- NO severe degradation (graceful saturation curve)

✅ **Concurrency Model: TRUE PARALLELISM**
- 500 concurrent = 500 customers at 500 ATMs withdrawing simultaneously
- NOT sequential (curl 1 → curl 2 → curl 3)
- All 500 requests hit vLLM at the same time
- GPU processes all 500 in parallel (6.544 seconds total)

✅ **GPU Efficiency Insight**
- 60 concurrent: GPU has idle cycles (49.7 req/s)
- 200+ concurrent: GPU fully loaded with better batching (72-76 req/s)
- Higher concurrency = Better GPU utilization = Higher throughput

## Conclusions
- L4 GPU can sustain 70+ req/s at 200-500 concurrent requests
- Optimal operating point: 200-500 concurrent
- Ready for Week 2: Optimization (KV-cache tuning, quantization)