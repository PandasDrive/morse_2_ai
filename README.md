# Morse 2 AI
Offline-first toolkit for detecting, decoding, and translating live Morse audio.

## Mission
Provide analysts and operators with a reliable, secure, and high-performance decoder that keeps working without network access. The stack must:
- maintain <5 ms latency on the rule-based path and <50 ms with ML augmentation
- operate across wide SNR ranges (100 Hz–10 kHz capture band, −6 dB threshold)
- preserve full auditability of every decoded symbol
- scale from single laptops (Tier 1) to ops centers (Tier 3) when connectivity exists

## Key Capabilities
- **Multi-tier architecture** – C++/Rust real-time core, ONNX-based ML enhancement, Python intelligence layer
- **Offline ready** – zero telemetry requirement, reproducible builds, manual update packs
- **Noise-aware** – adaptive gain, Goertzel detection, spectrogram and MFCC feature pipelines trained on noisy/adversarial datasets
- **Security conscious** – Rust memory-safety layer, dependency audits, sanitizer builds, Prometheus/Loki telemetry for connected sites
- **Testing depth** – unit/integration suites across C++/Python/Rust, benchmark harnesses for latency, throughput, and memory

## System Overview
1. **Signal acquisition**: live audio from SDR, mic, WAV, or network stream.
2. **Real-time core (Tier 1)**: C++17 engine with Liquid-DSP filtering, Goertzel detector, adaptive timing FSM, Morse dictionary.
3. **Confidence gate**: deterministic fallback path; when confidence <95 %, escalate to ML.
4. **ML enhancement (Tier 2)**: PyTorch-trained CNN/LSTM exported via ONNX runtime in C++ for low-latency inference.
5. **Intelligence layer (Tier 3)**: Python FastAPI, Postgres/TimescaleDB, analytics dashboards (Prometheus, Grafana, Loki) – optional for installations that want fleet monitoring.
6. **Output**: live transcript, confidence scores, metadata logs, and optional alerting.

## Component Plan (Directory Roadmap)
- `core/` – C++ decoder (`morse_decoder.cpp`, Goertzel, adaptive thresholds, CLI entry). Includes `include/` headers and CMake modules (FFTW3, Liquid-DSP, PortAudio).
- `ml/` – Python training pipeline (`training/`, `models/`, `export_onnx.py`, preprocessing/evaluation utilities).
- `secure/` – Rust library (`src/secure_decoder.rs`, `crypto.rs`, `audit.rs`, C FFI bindings, benchmarks, examples).
- `integration/` – FastAPI service (`api/routers`, `schemas`, `services`, middleware), database schemas (`database/migrations`), monitoring config (`monitoring/`).
- `tests/` – Multi-language test suites: C++ (`CMakeLists`, `test_decoder.cpp`), Python (`pytest` + dataset checks), Rust (`lib.rs`), integration fixtures (`audio_samples/expected_outputs`).
- `deployment/` – Dockerfiles, ONNX runtime wrappers, Kubernetes manifests (kept for future multi-node use), systemd service, embedded cross-compilation scripts.
- `data/` – Sample corpora (`clean/`, `noisy/`, `adversarial/`), generators, ground truth JSONs.
- `scripts/` – install/uninstall/verification utilities, config generators, dependency audits.

## Technology Choices (Why)
- **Python & PyTorch** – rapid experimentation for DSP and ML, torchaudio integration, easy data augmentation. Training targets export to ONNX for deployment.
- **ONNX Runtime** – framework-neutral format so trained CNN/LSTM models run inside the C++ decoder without the Python stack.
- **C++17 core** – deterministic latency, cross-compilation, direct access to ALSA/PortAudio, SIMD optimizations, static binaries for air-gapped nodes.
- **Liquid-DSP** – proven library for filtering, AGC, resampling, enabling rapid prototyping of signal conditioning steps.
- **Goertzel algorithm** – efficient single/limited-frequency detection ideal for Morse carriers; forms the backbone of the rule-based fallback when ML is unavailable.
- **Rust module** – hardened memory management and crypto/audit logging, callable from C++ via FFI for security-critical paths.
- **Docker** – reproducible offline deployment (image can be side-loaded), isolates dependencies, simplifies updates across heterogeneous Linux machines.
- **Kubernetes (optional)** – reserved for future centralized clusters; not required for the single-node default but manifests remain for ops centers.

## Offline Operation & Growth Loop
1. **Capture & tag** – live sessions log raw audio, spectrograms, decoded tokens, and SNR stats locally.
2. **Curation packs** – difficult samples exported as encrypted archives for sneaker-net transfer to a central training machine or HQ.
3. **Retraining** – aggregated datasets feed the PyTorch pipeline (noise augmentation, adversarial fuzzing). Models validated via unit/integration suites.
4. **Model bundle release** – new ONNX models + configs signed, versioned, and shipped as offline update packs.
5. **Node update** – operators run `verify-install.sh` followed by `offline-update.sh` to swap models/configs with rollback support.
6. **Telemetry for growth** – even offline, stats on speed, tones, failure cases stored locally to guide future improvements.

## Deployment Modes
- **Native install (default)** – `install.sh` builds the C++ core, installs dependencies (FFTW3, Liquid-DSP), deploys `morse-decoder.service` for live audio ingestion.
- **Docker image** – download once, load via `docker load -i morse-decoder.tar`, run with `--device=/dev/snd` and bind-mounted models; ideal for consistent environments.
- **Future live-service hook** – when connectivity exists, optional secure server can distribute pip/model updates; offline nodes continue using cached assets until manually refreshed.

## Data, Training & Testing
- **Datasets** – `data/morse_samples/clean|noisy|adversarial`, plus generator scripts to synthesize new SNR/tempo combinations; `ground_truth.json` captures labels.
- **Training scripts** – `training/train_cnn.py`, `training/train_lstm.py`, `preprocessing/` for feature extraction, `evaluation/metrics.py` for confusion/accuracy tracking.
- **Export & inference** – `export_onnx.py` packages models; `onnx_runtime/` C++ wrapper integrates them into the decoder.
- **Validation** – `tests/unit` (C++, Python, Rust), `tests/integration` (end-to-end pipeline, REST API, CLI), `performance/` benchmarks (latency/throughput/memory), `security/` fuzzing and sanitizer harnesses.

## Roadmap (Next Steps)
- finalize offline installer UX (checksums, rollback artifacts)
- build local tagging UI for captured difficult samples
- automate update-pack creation with dependency manifest + model bundle
- expand adversarial datasets (spectral interference, tonal drift, variable WPM)
- document ops-center (Tier 3) deployment in an appendix once needed

## Contributing
Until public contributions open, internal teams should follow secure coding guidelines, run `verify-install.sh` + full test matrix prior to publishing update packs, and include signed release notes summarizing model/version changes.
