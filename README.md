# Cipher Decryption Service on the IC

This repository describes the design and implementation plan for a large-scale, distributed cipher decryption platform that runs across the Internet Computer (IC). The goal is to ingest encoded signals (e.g., Morse, substitution ciphers, stream ciphers), prioritize them, and run adaptive decryption workloads in parallel canisters that scale horizontally as traffic increases.

## Vision

- Provide a resilient, autoscaling decryption fabric for mission-critical workloads.
- Support plug-and-play cipher modules so new algorithms can be deployed without redeploying the whole system.
- Offer deterministic, auditable execution backed by the IC’s consensus and replicated state.

## Architecture Overview

1. **Ingress Layer**
   - Gateways expose HTTPS/WebSocket endpoints and push messages into the network.
   - Requests are signed and rate-limited, then normalized into a canonical envelope.

2. **Dispatcher Canister**
   - Parses metadata, classifies cipher type, and fans out work to specific solver canisters.
   - Maintains priority queues (mission, batch, research) with configurable SLAs.

3. **Solver Canister Pool**
   - Horizontal set of canisters specialized for different cipher families (Morse heuristics, Vigenère/brute-force, ML-based stream decoders, etc.).
   - Implements chunk-based workloads with checkpointing so long jobs survive upgrades.

4. **Observation Bus**
   - An event stream (IC Certified Variables + off-chain mirror) that emits progress, metrics, and decrypted payloads for downstream consumers.

5. **Storage & Audit**
   - Encrypted archive canisters store ciphertext, derived plaintext, and provenance.
   - External cold storage (S3/IPFS) is used for oversized artifacts via boundary nodes.

## Data Flow

1. Clients POST encoded payloads with cipher hints.
2. Dispatcher normalizes the request, assigns an ID, and publishes tasks onto solver queues.
3. Solver canisters pick up tasks, execute cipher modules, and emit intermediate results.
4. Completed decryptions are written to the audit store and streamed to subscribers.

## Development Workflow

```mermaid
flowchart LR
    A[Spec Cipher Module] --> B[Implement Module Trait]
    B --> C[Register with Dispatcher]
    C --> D[Test Vector Suite]
    D --> E[Deploy to Canister Pool]
```

## Repository Layout (planned)

- `canisters/dispatcher/` – routing logic, queues, SLA config
- `canisters/solvers/<cipher>/` – pluggable cipher modules
- `crates/common/` – shared types, logging, telemetry
- `scripts/` – build, deploy, benchmarking helpers
- `docs/` – ADRs, threat models, runbooks

## Getting Started

1. Install the IC SDK (`dfx`), Rust toolchain, and Wasmtime.
2. Clone the repo and run `make setup` to install git hooks and toolchains.
3. Launch a local IC replica: `dfx start --clean --background`.
4. Deploy core canisters: `make deploy-core`.
5. Run smoke tests: `make test`.

## Adding a New Cipher Module

1. Scaffold from `scripts/new_solver.sh`.
2. Implement the `CipherSolver` trait (detect, decrypt, confidence scoring).
3. Add deterministic test vectors under `tests/<cipher>.toml`.
4. Register the module with the dispatcher config.
5. Run `make test <cipher>` and open a PR.

## Scaling & Operations

- Auto-scaling uses metrics (queue depth, latency) to spawn new solver canisters.
- On-call runbook stored in `docs/runbooks/solver.md`.
- Observability via OpenTelemetry exporters -> Grafana dashboard.
- Disaster recovery by replaying observation bus events to restore state.

## Security & Compliance

- All payloads encrypted in transit (TLS) and at rest (per-canister key shares).
- Strict access controls: IC Identities, hardware keys for maintainers.
- Full audit trail with tamper-evident logs.
- Continuous pen-testing per release; results archived in `docs/security/`.

## Roadmap

- [ ] Implement baseline Morse and Vigenère solvers.
- [ ] Add ML-assisted frequency analysis module.
- [ ] Integrate GPU-backed worker subnet for high-throughput brute force.
- [ ] Ship Terraform + SNS governance templates for sovereign deployments.

## Contributing

1. Fork and branch from `main`.
2. Keep PRs focused; include diagrams/test evidence.
3. Ensure `cargo fmt`, `cargo clippy`, and `dfx test` pass.
4. Request review from crypto + infrastructure maintainers.

## License

MIT unless otherwise noted in individual subdirectories.
