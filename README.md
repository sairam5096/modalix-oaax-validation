# Modalix OAAX validation

Benchmark and model-support results for SiMa.ai Modalix (SDK 3.0.0) running through the OAAX runtime on a Modalix PCIe card.

**Live page:** https://sairam5096.github.io/modalix-oaax-validation/

- Support matrix for 25 evaluation models (detectors, classifiers, vision-language encoders): FP32 vs. Modalix accuracy, MLA/CPU stage split, conversion-toolchain status.
- On-card benchmarks: mAP decoded from raw card outputs, single-stream sync fps, encoder cosine vs. FP32.
- Every card figure was recomputed from the saved raw card outputs (2026-12-23). 20-stream throughput figures are marked provisional until re-run with output checks.

Ultralytics models (YOLOv5–YOLO26) were evaluated under AGPL-3.0 for evaluation only. No model binaries are included here.
