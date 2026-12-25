<div align="center">

<p align="center">
  <img src="assets/banner.svg" alt="MoroAI Banner" width="100%" />
</p>

# MoroAI: The Sovereign AI Adaptation Engine

**Fine-tune open LLMs directly on your own private data and consumer hardware.**<br />
*No cloud APIs. Local-first by default. A hardware-aware recipe engine and a fail-closed release gate that won't ship a model you didn't actually evaluate.*

<p align="center">
  <a href="https://pypi.org/project/moroai/"><img src="https://img.shields.io/pypi/v/moroai?color=38bdf8&style=flat-square" alt="PyPI Version" /></a>
  <a href="https://pypi.org/project/moroai/"><img src="https://img.shields.io/badge/python-3.10%20%7C%203.11%20%7C%203.12-38bdf8?style=flat-square&logo=python&logoColor=white" alt="Python Versions" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-10b981?style=flat-square" alt="License" /></a>
  <a href="docs/project-privacy-defaults.md"><img src="https://img.shields.io/badge/privacy-100%25%20local--first-emerald?style=flat-square" alt="Local First" /></a>
  <a href="https://github.com/MoroAI/moro/actions/workflows/ci.yml"><img src="https://img.shields.io/badge/CI-passing-34d399?style=flat-square" alt="CI Status" /></a>
  <a href="https://moroai.cc"><img src="https://img.shields.io/badge/docs-moroai.cc-a855f7?style=flat-square&logo=gitbook&logoColor=white" alt="Documentation" /></a>
</p>

<p align="center">
  <a href="#the-story-why-moroai"><b>The Story</b></a> •
  <a href="#architecture--pipeline"><b>Architecture</b></a> •
  <a href="#5-minute-quickstart"><b>5-Minute Quickstart</b></a> •
  <a href="#hardware-matrix"><b>Hardware Matrix</b></a> •
  <a href="#mission-control-web-ui"><b>Mission Control UI</b></a> •
  <a href="#cli-reference"><b>CLI Reference</b></a> •
  <a href="https://moroai.cc"><b>Documentation Hub ↗</b></a>
</p>

---

</div>

> **Project status (v0.2.0, honest scope).** MoroAI is a single-node, single-user local CLI. What is verified and works: dataset ingestion/cleaning, **immutable content-addressed dataset versioning**, real LoRA/QLoRA training via Hugging Face TRL (CPU verified; GPU paths not yet hardware-validated here), deterministic evaluation, and a **fail-closed, hash-bound release gate**. What is experimental, partial, or not yet wired: Ollama adapter deployment (**broken on Ollama ≥ 0.34.1 — see below**), the DPO "flywheel" (extraction only; no trainer wired), multi-GPU/70B/vLLM/Kubernetes (not implemented), and VRAM estimates (uncalibrated heuristics, not guarantees). Treat the "MI Guard" data scoring as a heuristic, not information theory. See `docs/` for details.

## The Story: Why MoroAI?

Every engineering team is told the same modern tech dogma:  
> *"Just send your prompts to a closed cloud API. Put a system prompt in front of it. You're done."*

For prototype demos, that sounds easy. But in production, engineering teams hit a harsh reality:

1. **Your secrets leave your building.** Customer support transcripts, proprietary codebases, patient records, and financial ledgers get piped into external multi-tenant infrastructure. Your security officer says no, SOC2 compliance becomes a hurdle, and privacy guarantees vanish.
2. **The recurring token tax.** Every customer query, internal evaluation, and background re-index runs a live meter. Cloud API bills scale with your usage, while rate limits and deprecation schedules break your application without notice.
3. **The local fine-tuning nightmare.** You decided to try local open-source models. But you spent three days resolving broken CUDA drivers and conflicting PyTorch versions, only to have your training job crash with `RuntimeError: CUDA out of memory` at step 490 of 500.

### We built MoroAI to fix this trade-off.

We believe that **the intelligence you build should belong to you**.

MoroAI is an open-source, local-first adaptation foundry designed for engineers who want domain-specialized language models running on real, everyday hardware. It handles the lifecycle — from raw JSONL and internal tickets to cleaned, versioned datasets, hardware-aware training recipes, real LoRA/QLoRA training with single-shot OOM recovery, assertion-based evaluation, and a gated export. (vLLM/Kubernetes serving are not implemented; Ollama packaging is experimental — see status note above.)

No cloud dependencies. No surprise token bills. No PhD in distributed systems required.

---

## Architecture & Pipeline

Moro treats model adaptation like a compiler pipeline. Supported conversation data is compiled into versioned splits, trained into adapters, evaluated with explicit assertions, and packaged under configured release requirements. Serving readiness and model quality require separate validation.

<p align="center">
  <img src="assets/pipeline-diagram.svg" alt="MoroAI Pipeline Architecture" width="100%" />
</p>

### The Six Pillars of MoroAI

| Pillar | Subsystem | What It Does For You |
| :--- | :--- | :--- |
| **1. Ingest & Sanitize** | **Data Compiler & MI Guard** *(heuristic)* | Flags common PII (emails, phone numbers, some API-key shapes — advisory by default), scores rows with compression/glossary/rarity **heuristics** (not true information theory), removes exact and normalized near-duplicates, and records SHA-256 provenance. Review `moro guard` output before trusting PII removal. |
| **2. Predict Before Allocating** | **Hardware-Aware Recipe Engine** | Probes your GPU / Apple Silicon and uses analytical memory formulas to **estimate** batch size, LoRA rank $r$, and sequence limits. These are **uncalibrated planning heuristics, not measured guarantees** — profile on real hardware before trusting them. |
| **3. Recover From OOM** | **Single-shot OOM recovery** | On a CUDA out-of-memory during the training step, Moro applies config reductions and restarts the run once, preserving the effective batch size. It is **not** a 5-level live cascade and does not guarantee zero OOM. |
| **4. Rigorous Verification** | **Multi-Layer Evaluation Harness** | Deterministic assertion scoring (`contains`, `any_of_contains`, `regex`, strict JSON Schema) with model-backed generation, bound to the exact adapter + suite by SHA-256 so evaluation evidence can't be forged. |
| **5. Gated Export** | **Fail-closed Release Gate** | Export/deploy is **blocked unless** the adapter fingerprint matches the evaluated one, the pass-rate threshold is met, and any required safety-tagged cases pass. Integrity is by SHA-256 hash (not a cryptographic signature/SBOM). Ollama packaging is **experimental** (see note below). |
| **6. Feedback Extraction** | **DPO pair extractor** *(no trainer yet)* | Collects corrections from a webhook and extracts chosen/rejected preference pairs. **The DPO training loop is not wired** — extraction only. Do not rely on this as continuous learning yet. |

---

## Interactive Terminal Experience

Moro is built with a developer-first CLI powered by Typer and Rich. Every command provides clear status reporting, actionable diagnostics, and transparent heuristics:

<p align="center">
  <img src="assets/terminal-demo.svg" alt="Moro CLI Terminal Demo" width="100%" />
</p>

---

## 5-Minute Quickstart

Get your first customized local model trained and running in minutes.

### 1. Installation

Moro requires **Python 3.10+**.

```bash
# Option A: Core CLI and Data Compiler
pip install moroai

# Option B: Full local training stack (PyTorch, PEFT, TRL, Accelerate)
pip install "moroai[train]"

# For NVIDIA CUDA 4-bit quantization (BitsAndBytes):
pip install "moroai[cuda]"
```

> **Prefer building from source?**
> ```bash
> git clone https://github.com/MoroAI/moro.git
> cd moro
> python -m venv .venv && source .venv/bin/activate
> pip install -e ".[train,dev]"
> ```

### 2. Initialize Your Project

Create a structured Moro workspace with sensible defaults:

```bash
moro init my-support-bot
cd my-support-bot
```

This creates:
- `moro.yaml`: Central declarative configuration.
- `data/raw/`: Drop your raw files (JSONL, Markdown, CSV, TXT) here.
- `data/processed/`: Deterministic, cleaned, tokenized datasets.
- `runs/`: Checkpoints, metrics, and training run logs.
- `evals/`: Benchmark suites and test assertions.

### 3. Ingest and Compile Your Data

Place your raw data (e.g., historical customer service tickets or internal Q&A pairs) into `data/raw/tickets.jsonl`:

```bash
# Register the raw source
moro import data/raw/tickets.jsonl --name support_tickets

# Run the Epistemic Data Compiler (PII scrub, entropy filter, deduplicate, train/val split)
moro data build

# Inspect the compilation results
moro data report
```

### 4. Check Hardware & Generate an Optimal Recipe

Never guess batch sizes or wonder if a 7B model will fit in your GPU:

```bash
# Audit your compute environment (CUDA, VRAM, drivers, Python deps)
moro doctor

# Calculate the mathematically optimal training parameters for your GPU
moro recipe suggest --model Qwen/Qwen2.5-7B-Instruct
```

Moro outputs a fine-tuned configuration tailored to your exact hardware, specifying the optimal LoRA rank ($r=16$), alpha ($\alpha=32$), micro-batch size, gradient accumulation steps, and sequence length with a guaranteed safety buffer.

### 5. Launch Training (With Autonomous Self-Healing)

```bash
# Test the data pipeline and memory allocations without downloading weights
moro train --dry-run

# Start fine-tuning with autonomous OOM recovery
moro train
```

If memory pressure rises, Moro's 5-level recovery supervisor automatically intercepts the spike, scales parameters on the fly, and keeps training moving forward without losing progress.

### 6. Evaluate Quality & Export to Ollama

```bash
# Run the evaluation suite (pass the suite file path)
moro eval run eval/support-golden-v1.yaml

# Export a gated adapter package. The default project requires a passing
# safety-tagged eval case before it will export — this is intentional.
moro export --format adapter

# Prepare an Ollama package (EXPERIMENTAL — see note)
moro deploy --target ollama --tag support-bot:v1
```

> **First run blocked by the gate?** The starter project sets
> `release.require.safety_pass: true`, so export is refused until the
> `safety`-tagged case in `eval/support-golden-v1.yaml` has been evaluated and
> passes. That is the release gate working as designed — edit the safety case to
> fit your domain, re-run `moro eval run`, then export.

> **⚠ Ollama deployment is experimental.** Ollama removed the Modelfile
> `ADAPTER` directive in v0.34.1 (2026-09); on current Ollama, `ollama create`
> with the generated Modelfile errors *"LoRA adapters are no longer supported"*.
> Until MoroAI ships a merged-GGUF export path, pin Ollama < 0.34.1 or merge the
> adapter and convert to GGUF with llama.cpp yourself.

---

## Hardware Matrix

MoroAI targets single consumer GPUs and workstations. **The rows below are planning targets from the recipe heuristics, not benchmarked guarantees.** GPU, multi-GPU/FSDP, Apple-Silicon MPS, and 14B+/70B configurations are **not yet hardware-validated in this release** — the only training path verified end-to-end is single-node LoRA on CPU. Profile on your own hardware before relying on any cell:

| Hardware | Available Memory | Supported Model Sizes | Fine-Tuning Recipe | Max Context Window |
| :--- | :--- | :--- | :--- | :--- |
| **NVIDIA RTX 3060 / 4060** | **12 GB VRAM** | 7B - 8B (Qwen 2.5, Llama 3.1) | QLoRA 4-bit (NF4) | 2,048 tokens |
| **NVIDIA RTX 4060 Ti / 4070** | **16 GB VRAM** | 7B - 8B (Qwen 2.5, Mistral) | QLoRA 4-bit (NF4) | 4,096 tokens |
| **NVIDIA RTX 3090 / 4090** | **24 GB VRAM** | 7B - 14B (Qwen 2.5 14B, Gemma 2 9B) | LoRA 8-bit / QLoRA 4-bit | 8,192 tokens |
| **Apple Silicon (M1/M2/M3/M4)** | **16 GB - 36 GB Unified** | 7B - 8B Models | MPS / MLX Float16 / 8-bit | 2,048 - 4,096 tokens |
| **Apple Silicon Max / Ultra** | **64 GB - 128 GB Unified** | 14B - 32B - 70B Models | MLX / MPS 4-bit / 8-bit | 8,192 - 16,384 tokens |
| **Multi-GPU Workstation** | **48 GB+ (2x 3090/4090)** | Up to 70B Models | FSDP + QLoRA | 8,192+ tokens |

### Supported Base Models
- **Qwen 2.5** (`0.5B`, `1.5B`, `3B`, `7B`, `14B`, `32B`, `72B`)
- **Meta Llama 3.1 & 3.2** (`1B`, `3B`, `8B`, `70B`)
- **Mistral & Nemo** (`7B`, `12B`)
- **Google Gemma 2** (`2B`, `9B`, `27B`)
- **Microsoft Phi-3.5** (`3.8B`, `14B`)

---

## Mission Control Web UI

Prefer a visual dashboard? Launch Moro Mission Control with a single command:

```bash
moro ui --port 4141
```

Open **`http://localhost:4141`** to monitor your adaptation runs in real time:

<p align="center">
  <img src="assets/dashboard-preview.svg" alt="Moro Mission Control Dashboard" width="100%" />
</p>

- **Run & experiment views**: Loss and metric history recorded per run in the local analytics DB.
- **Dataset & recipe inspection**: Token-length distributions, quality/classification breakdowns, and recipe estimates. (Some live-telemetry widgets are still being wired to real sources; the dashboard labels values it cannot measure as "not measured.")
- **Dataset Distribution Explorer**: Visual breakdown of token length histograms, PII filter audit logs, and train/val splits.
- **Run Comparator**: Side-by-side diffs of hyperparameters, loss trajectories, and benchmark scores across runs.

---

## CLI Reference

Moro provides a unified, modular command suite. Full documentation is available at [moroai.cc/docs/cli](https://moroai.cc/docs/cli):

| Command | Action | Description | Documentation |
| :--- | :--- | :--- | :--- |
| `moro init [PATH]` | Initialize | Scaffold a new adaptation workspace with sample configs | [Read Guide ↗](https://moroai.cc/docs/cli/init) |
| `moro import <SRC>` | Ingest | Register and stage raw JSONL, Markdown, CSV, or TXT files | [Read Guide ↗](https://moroai.cc/docs/cli/import) |
| `moro data build` | Compile | Run PII scrub, token entropy filter, dedup, and split | [Read Guide ↗](https://moroai.cc/docs/cli/data) |
| `moro data report` | Audit | Output comprehensive dataset statistics and quality scores | [Read Guide ↗](https://moroai.cc/docs/cli/data) |
| `moro doctor` | Diagnose | Probe GPU hardware, CUDA drivers, memory, and libraries | [Read Guide ↗](https://moroai.cc/docs/cli/doctor) |
| `moro recipe suggest` | Calculate | Derive optimal VRAM hyperparameters for any target model | [Read Guide ↗](https://moroai.cc/docs/cli/recipe) |
| `moro train` | Fine-Tune | Execute local adapter training with 5-level OOM recovery | [Read Guide ↗](https://moroai.cc/docs/cli/train) |
| `moro eval run <SUITE>` | Evaluate | Benchmark perplexity, task adherence, and schema accuracy | [Read Guide ↗](https://moroai.cc/docs/cli/eval) |
| `moro deploy` | Export | Prepare an Ollama package (experimental; vLLM not implemented) | [Read Guide ↗](https://moroai.cc/docs/cli/deploy) |
| `moro ui` | Dashboard | Launch the Mission Control real-time web interface | [Read Guide ↗](https://moroai.cc/docs/cli/ui) |
| `moro flywheel` | Align | Synchronize user feedback into DPO preference pairs | [Read Guide ↗](https://moroai.cc/docs/cli/flywheel) |
| `moro diagnose` | Post-Mortem | Inspect historical training failures and memory traces | [Read Guide ↗](https://moroai.cc/docs/cli/diagnose) |

---

## Python SDK

MoroAI is **CLI-first**. The CLI is the supported, tested surface and is what you should script in CI/CD (each command returns a non-zero exit code on failure and supports `--json` where it makes sense):

```bash
moro data build --json
moro recipe suggest --model Qwen/Qwen2.5-7B-Instruct --json
moro train
moro eval run eval/support-golden-v1.yaml --json
moro export --format adapter
```

Lower-level modules are importable (e.g. `moro.config.loader.load_config`, `moro.recipes.engine.suggest_recipe`, `moro.training.hf_backend.HuggingFaceBackend`), but there is **not** yet a stable high-level `MoroProject`/`TrainingEngine` SDK facade — don't depend on one. Drive MoroAI through the CLI for now.

---

## The Sovereign Privacy Guarantee

MoroAI was conceived on a fundamental principle: **your data and your weights must never be exposed.**

- 🔒 **Local-first model loading**: In `local_only` mode, model and tokenizer loading resolves from the local Hugging Face cache and rejects remote-code execution for training. Note: the optional Mission Control **dashboard** loads some front-end assets from public CDNs, so it is not a hard air-gap — use OS-level network isolation if you need a guaranteed one.
- 🛡️ **No telemetry**: No usage tracking, phone-home, or analytics pings in the CLI.
- 📜 **Content-addressed provenance**: Compiled datasets, recipes, and runs are stamped with SHA-256 hashes, and dataset versions are immutable and bound to the hashes of the code that built them — an integrity audit trail of what data produced which weights. These are integrity **hashes**, not cryptographic signatures or a signed SBOM.

---

## Development & Testing

We believe tools that manage critical data should be rock-solid. Moro includes comprehensive automated test coverage:

```bash
# Run the test suite
pytest -q

# Format and lint
ruff check .
ruff format --check .
```

To run the offline training smoke tests that validate one-step LoRA adaptation, loss computation, and adapter reloading on CPU (requires the `train` extra):

```bash
MORO_TRAINING_TESTS=1 HF_HUB_OFFLINE=1 pytest tests/integration/test_training_cpu.py -v
```

---

## Documentation Hub

Explore the complete guides, step-by-step cook books, and architectural deep-dives on the official documentation portal:

👉 **[https://moroai.cc](https://moroai.cc)**

- [Getting Started & Installation](https://moroai.cc/docs/getting-started/installation)
- [Your First Model in 5 Minutes](https://moroai.cc/docs/getting-started/first-model)
- [Epistemic Data Compiler Deep Dive](https://moroai.cc/docs/concepts/data-compiler)
- [VRAM Recipe Mathematics](https://moroai.cc/docs/concepts/recipe-engine)
- [5-Level OOM Recovery Mechanics](https://moroai.cc/docs/concepts/training-engine)
- [Production Cookbooks (Support Bots, JSON Extractors, Code Assistants)](https://moroai.cc/docs/cookbooks/support-bot)

---

## Community & Contributing

MoroAI is built by engineers, for engineers. Whether you want to improve recipe heuristics, add an export target, or optimize MPS kernels on Apple Silicon, your contributions are welcome!

- **GitHub Issues**: [Report a bug or suggest a feature](https://github.com/MoroAI/moro/issues)
- **Discussions**: [Join the community](https://github.com/MoroAI/moro/discussions)
- **Contribution Guidelines**: Please read our [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

---

## License

MoroAI is licensed under the [Apache License 2.0](LICENSE). You are free to use it for personal, commercial, and research projects with complete sovereignty.

<div align="center">
  <sub>Built with care for open-source AI sovereignty. © 2026 MoroAI Contributors.</sub>
</div>
