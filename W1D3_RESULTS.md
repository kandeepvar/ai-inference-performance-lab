# W1D3: Concurrency Benchmarking Results

## Setup
- GPU: NVIDIA L4
- Model: Qwen/Qwen2.5-7B-Instruct
- Server: vLLM on port 8000
- Date: 2026-12-09

## Sequential Benchmark (1-120 concurrency)
- Concurrency 1-120: ~0.63s per request
- Conclusion: NO saturation at sequential level

## Parallel Benchmark (60 concurrent requests)
- 60 parallel requests: 1.21 seconds total
- Throughput: 49.7 requests/second
- Speedup vs sequential: 31x faster
- Conclusion: L4 GPU handles 60 concurrent requests with ZERO saturation

## Findings
✅ L4 GPU can process ~50 req/s
✅ No saturation at concurrency 60
✅ Ready to test higher concurrency levels