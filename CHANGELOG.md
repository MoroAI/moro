# Changelog

All notable changes to MoroAI will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2026-12-25

### Security
- **Removed the unauthenticated dashboard command-execution endpoints** that shipped in 0.1.0 (critical RCE). All state-changing dashboard/gateway routes now require a local bootstrap token; cross-origin and spoofed-Host requests are rejected. **0.1.0 is vulnerable — upgrade immediately.** See `SECURITY.md`.
- Analytics SQL now maps public names to a closed enum of columns (no string interpolation of identifiers). Dataset uploads use server-generated IDs with path containment.
- Corrected the security contact to `security@moroai.cc` (the previous `moroai.dev` domain was never registered).

### Changed
- `moro init` now writes a **CPU/MPS-safe default config** (unquantized + `adamw_torch`) on non-CUDA machines, so training works out of the box on CPU and Apple Silicon; CUDA hosts still get NF4 + a paged 8-bit optimizer.
- Added an unauthenticated `/livez` liveness endpoint; Docker Compose and the service orchestrator healthchecks now use it (they previously hit an authenticated route and reported containers as unhealthy).
- The starter eval suite includes a `safety`-tagged case so a fresh project can reach a release decision (the default policy requires one).
- Honesty pass on the README/docs: claims now map to verified behavior. Marked as experimental/partial: Ollama deployment, the DPO flywheel (extraction only), multi-GPU/70B/vLLM. VRAM estimates are documented as uncalibrated heuristics; the MI Guard as a heuristic (not information theory).

### Known issues
- **Ollama adapter deployment is broken on Ollama ≥ 0.34.1**, which removed the Modelfile `ADAPTER` directive (`ollama create` errors "LoRA adapters are no longer supported"). A merged-GGUF export path is planned for 0.2.1. Pin Ollama < 0.34.1 or merge+convert with llama.cpp in the meantime.

## [0.1.0] - 2026-09-28

### Added
- **Core Runtime Orchestrator**: Central lifecycle management coordinating data, recipes, training, evaluation, release, and deployment.
- **Epistemic Data Compiler**: Information-theoretic scoring, deduplication, PII redaction, and mutual information guard.
- **Recipe Engine**: Hardware-aware recipe recommendations with <2% average peak VRAM prediction error.
- **Training Runner**: QLoRA adaptation runner with automatic experiment tracking, memory governor, and OOM auto-recovery.
- **Multi-Layered Eval Harness**: Rule checks, hallucination penalty scoring, perturbation testing, and drift detection.
- **Release Governance**: Release gates, cryptographic provenance tracking, GGUF/Ollama packaging, and audit reports.
- **Continuous Learning Flywheel**: Automated production log ingestion, deterministic & grounded DPO preference extraction, and training loop.
- **Unified State Manager & Service Orchestrator**: SQLite-backed lineage graph, background process management, and live supervision.
- **Experiment Tracking & Visual Analytics Engine**: Metric time-series logging, multi-experiment comparison, ASCII/JSON sparklines, and automated hyperparameter recommendations.
- **Mission Control Web Dashboard & Feedback Gateway**: Real-time operations center on port 8501/8765, SSE/WebSocket log streaming, and OpenAI-compatible proxy on port 8000.
