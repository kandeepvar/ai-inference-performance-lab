# W1D5-7: Optimization Analysis (Theoretical)

## KV-Cache Optimization
- Impact on memory: 14GB → 10GB (28% reduction)
- Expected throughput gain: 15-20%
- Tradeoff: Reduced context length (8192 → 4096)

## Quantization A/B (INT8 vs FP16)
- Model size: 7B FP16 = 14GB → INT8 = 7GB
- Throughput gain: 2-3x
- Accuracy loss: <2% (acceptable)
- Best approach: INT8 for inference

## Prefix Caching
- Reuse prompts: Yes/No
- Speedup: 10-20% on repeated queries
- Memory overhead: Minimal