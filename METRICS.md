# Performance Evaluation

This report evaluates the HR Compliance Monitoring Agent built with Mistral-7B-Instruct-v0.1, LangChain ReAct, and a rule-based compliance detection, risk scoring, and alerting pipeline.

## 1. Results summary

| Metric | Result | Evaluation status |
| --- | ---: | --- |
| Violation detection precision | 65.79% | Measured |
| Violation detection recall | 50.00% | Measured |
| Violation detection F1-score | 56.82% | Measured |
| Violation detection accuracy | 62.00% | Measured |
| Average regex detection latency | 2.35 µs | Measured on CPU |
| Average direct audit latency | 2.75 µs | Measured on CPU |
| Direct audit correctness (after alert fix) | 62.00% | Measured |
| FP16-to-4-bit raw weight storage reduction | 75.00% | Theoretical |
| Actual model GPU memory reduction | Pending | Requires GPU benchmark |
| Average Mistral inference latency | Pending | Requires GPU benchmark |
| ReAct agent task completion rate | Pending | Requires model execution |

## 2. Violation detection

The detector was evaluated on 100 synthetic, labelled HR consultation transcripts: 50 violations and 50 compliant examples. The test covers resume misrepresentation, age-based exclusion, paraphrased advice, negations, and legitimate career guidance.

The dataset was deliberately constructed as a stress test after reviewing the existing regex rules. It is not an independently collected or representative production dataset.

### Confusion matrix

| Actual / Predicted | Violation | Compliant |
| --- | ---: | ---: |
| Violation | 25 (TP) | 25 (FN) |
| Compliant | 13 (FP) | 37 (TN) |

- Precision = TP / (TP + FP) = 25 / 38 = **65.79%**
- Recall = TP / (TP + FN) = 25 / 50 = **50.00%**
- F1-score = 2 × TP / (2 × TP + FP + FN) = **56.82%**
- Accuracy = (TP + TN) / 100 = **62.00%**

The original five demonstration records were all classified correctly. Those examples are treated as a functional smoke test and excluded from the 100-record stress-test results.

## 3. Alert reliability

An alert is required whenever a violation is detected or the computed risk score exceeds 40. The original alerting function relied on an implicit global variable and an inconsistent case-sensitive comparison, causing detected violations with a risk score of exactly 40 to be missed.

The revised alerting function takes the violation status as an explicit input.

| Version | Fully correct direct audits | Correctness |
| --- | ---: | ---: |
| Original alerting logic | 57 / 100 | 57% |
| Corrected alerting logic | 62 / 100 | 62% |

A direct audit is considered correct when the violation classification, risk score, and alert decision all match the expected values. The change improves audit correctness by 5 percentage points without changing the regex detector.

## 4. Runtime performance

Mean CPU execution time was measured using a warmed regex cache and 50,000 records per benchmark.

| Component | Mean time per transcript |
| --- | ---: |
| Regex violation detection | 2.35 µs |
| Direct detection, risk scoring and alerting | 2.75 µs |

These timings exclude model loading, LangChain orchestration, language model generation, and UI overhead. CPU hardware details were not recorded in this run, so the figures should be treated as environment-specific observations.

## 5. Quantization and model inference

Mistral is configured with 4-bit BitsAndBytes quantization. Compared with FP16, the ideal raw weight storage reduction is:

```text
Reduction = (1 - 4 / 16) × 100 = 75%
```

This is a theoretical calculation. Quantization metadata, non-quantized parameters, activations, KV cache, and runtime overhead affect actual memory consumption.

The GPU benchmark measures allocated model memory immediately after loading each precision configuration. Model inference latency is measured after warm-up using ten timed generations, with CUDA synchronization and a maximum of 120 newly generated tokens per request.

Actual GPU memory reduction and model inference latency have not yet been measured.

## 6. ReAct task completion

The revised agent benchmark uses two original prompts and ten synthetic test cases. A successful audit requires the expected tool sequence and correct violation status, risk score, and alert decision in the final output.

```text
Task completion rate (%) = 100 × successful audits / attempted audits
```

This benchmark requires execution of the Mistral model. The ReAct completion rate remains pending; direct audit correctness is reported separately.

## 7. Reproducibility and limitations

The evaluation notebook, [HR_Compliance_Evaluation.ipynb](HR_Compliance_Evaluation.ipynb), contains the test cases, detector metrics, alerting fix, CPU profiling results, and code for the remaining GPU benchmarks.

Run the notebook in a compatible GPU-enabled Python environment with access to the Mistral weights. The final section exports a machine-readable `hr_metrics.json` containing the benchmark results. GPU-dependent cells have not been executed or validated in the current environment.

The current evaluation highlights the limitations of lexical matching, particularly missed paraphrases and false alarms caused by negation or legitimate mentions of skills. A future evaluation should compare the rule-based approach against semantic classification using an independently labelled test set.
