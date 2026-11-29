# Visitor Counter – Performance Optimization Results

## 1. Objective

The objective was to improve the execution speed of the existing face-based visitor counting pipeline while maintaining visitor recognition and event output correctness.

## 2. Optimization Implemented

### Reuse ONNX Runtime Detector Session

In the original implementation, a new ONNX Runtime inference session was created every time the detector's `detect()` method was called.

This caused unnecessary model session initialization overhead.

The implementation was optimized by:
- Creating the detector inference session once during model loading.
- Passing the session to the `Detector` class.
- Reusing the existing session for every detection call.
- Reusing the input name stored during initialization.

The existing detection model, model weights, detection logic, and output schema were retained.

## 3. Benchmark Results

**Test video:** `record_20250620_190324.mp4`

**Video duration:** 60 seconds

**Frames:** 1502

| Metric | Original | Optimized |
|---|---:|---:|
| Processing speed | 3.50 FPS | 4.85 FPS |
| Real-time factor | 0.14x | 0.19x |
| End-to-end time | 431.34 sec | Approximately 310 sec |
| CPU usage | 8.97 cores | 11.46 cores |
| Peak memory | 908 MB | 893 MB |
| Unique visitors | 3 | 3 |
| Events | 6 | 6 |

**Speed improvement:** 1.39x compared with the original implementation (approximately 39% faster).

## 4. Output Correctness

The optimized implementation passed the evaluation output checks.

- All 6 baseline events matched the optimized output within 0.25 seconds.
- 3 unique visitors were identified.
- Every entry event had a corresponding exit event.
- Every event had its crop image, database row, and log entry.
- Output validation passed.

## 5. Conclusion

Reusing the ONNX Runtime detector session reduced repeated model initialization overhead and improved processing speed from 3.50 FPS to 4.85 FPS on the tested video.

The evaluation confirmed that all 6 baseline events matched and the output correctness checks passed.

Further testing on unseen videos is required to evaluate generalization and performance across different recording conditions.