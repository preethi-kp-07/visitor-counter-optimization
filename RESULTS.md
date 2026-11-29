# Visitor Counter Optimization – Benchmark Results

## 1. Overview

This project optimizes the existing face-based visitor counting pipeline while preserving visitor detection, recognition, tracking, entry/exit events, and output consistency.

The optimization focuses on reusing the ONNX detector inference session instead of creating a new session for every detection call.

## 2. Benchmark Environment

- Execution: CPU only
- Logical CPU cores: 12
- GPU: Not used
- Video: `record_20250620_190324.mp4`
- Video frames: 1502
- Video duration: 60 seconds
- Video frame rate: 25.03 FPS

## 3. Original vs Optimized Results

| Metric | Original | Latest Optimized |
|---|---:|---:|
| Processing speed | 3.50 FPS | 3.90 FPS |
| Real-time factor | 0.14x | 0.16x |
| Wall time | 431.34 s | 389.97 s |
| Peak memory | 908 MB | 894 MB |
| Unique visitors | 3 | 3 |
| Events | 6 | 6 |
| Output validation | PASS | PASS |

### Performance Improvement

- Processing speed improved by approximately 11.4%.
- Total execution time reduced by approximately 9.3%.
- Peak memory usage reduced by 14 MB.
- All 6 baseline events matched in the earlier optimized comparison within 0.25 seconds.

## 4. Optimization Implemented

### ONNX Detector Session Reuse

Previously, the detector created an ONNX Runtime inference session inside every `detect()` call.

The optimized implementation creates the detector session once during model initialization and reuses it for subsequent detections.

This avoids repeatedly initializing the inference session and reduces unnecessary overhead.

## 5. Output Correctness Validation

The latest benchmark passed all output checks:

- 6 events generated.
- 3 unique visitors identified.
- Every entry has a corresponding exit.
- Every event has a valid face crop.
- Every event has a corresponding database row.
- Every event has a corresponding log entry.
- No output validation problems were reported.

## 6. Crash Recovery Validation

The crash recovery test was performed using `--kill-after 30`.

The process was forcibly terminated immediately after a database write, without normal cleanup.

The test passed:

- Database rows remained readable.
- Event records had valid face crops.
- Events had corresponding database records and log entries.
- The application successfully reran into the same output directory.
- Final output validation passed with 6 events and 3 visitors.

## 7. Additional Video Validation

A second video, `record_20250620_184049.mp4`, was tested.

Results:

- 1502 frames processed.
- 2 unique visitors identified.
- 4 events generated.
- Every entry had an exit.
- Face crops, database rows, and log entries were validated.
- Output check: PASS.

## 8. Conclusion

The optimized visitor counting pipeline preserves the original output structure and passes normal output validation, crash recovery validation, and additional video validation.

The latest comparable benchmark shows an approximately 11.4% improvement in processing speed and a reduction in execution time and peak memory usage.

The implementation runs using CPU inference without requiring a GPU.