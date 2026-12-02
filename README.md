# LLM-Based Anomaly Detection in Encrypted Network Traffic

## Objective
Detect anomalous encrypted network flows using observable traffic metadata without decrypting payloads. Compare traditional machine learning against an LLM-based approach and evaluate whether combining them improves detection.

## Team workflow
| Workstream | Branch | Directory |
| --- | --- | --- |
| LLM and integration | `sarvesh-llm` | `llm/` |
| Data preparation | `shashwat-data` | `preprocessing/` |
| ML baselines | `shikhar-ml` | `models/` |
| Dashboard and evaluation | `shashank-dashboard` | `dashboard/`, `evaluation/` |

Use a separate branch, open a pull request into `main`, and request review before merging. Track work in GitHub Issues.

## Data and evaluation
Inspect the dataset schema and labels before selecting features. Split by capture/session or time where appropriate to avoid leakage. Fit preprocessing on training data only. Report precision, recall, F1, false-positive rate, and inference cost/latency on a held-out test set when labels are available.

Do not commit raw traffic captures, sensitive data, credentials, API keys or model weights. Use approved anonymized metadata only; do not transmit sensitive metadata to external LLM services without permission.

## Status
Planning and repository setup. No trained models or experimental results yet.
