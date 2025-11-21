# CipherGrid Decryption Platform

## TL;DR
- Mission-critical, distributed cipher-decryption platform built for Intelligence Community (IC) scale.
- Modular ingestion, candidate generation, GPU/FPGA cracking pools, and analyst tooling tied together by a zero-trust control plane.
- Ships with reproducible local dev experience plus playbooks for SCIF-deployed clusters and air-gapped enclaves.

## Table of Contents
1. Mission & Objectives  
2. System Architecture  
3. Component Responsibilities  
4. Data Lifecycle & Analyst Workflows  
5. Deployment Topologies  
6. Getting Started  
7. Configuration Reference  
8. Operations & Monitoring  
9. Security & Compliance Guardrails  
10. Roadmap  
11. Contributing  
12. License & Contacts

## 1. Mission & Objectives
| Objective | Description |
| --- | --- |
| Accelerate IC decrypt operations | Provide shared infrastructure so teams stop rebuilding bespoke tooling. |
| Operate securely at any classification level | Designed for enclave, SCIF, and cross-domain guard deployments. |
| Scale elastically | Horizontal worker pools for brute-force cracking, ML-assisted heuristics, and knowledge graph lookups. |
| Be auditable | Every job, artifact, and analyst action is signed and traceable. |

## 2. System Architecture
```
┌────────────┐    ┌────────────────┐    ┌──────────────────┐
│ Collection │ →  │ Ingest Broker  │ →  │ Pre-Processing    │
└────────────┘    └────────────────┘    └─────────┬────────┘
                                                  ↓
                                        ┌──────────────────┐
                                        │ Orchestration &  │
                                        │ Control Plane    │
                                        └──────┬───────────┘
                                               │
     ┌───────────────────┬─────────────────────┼───────────────────┬───────────────────┐
     ↓                   ↓                     ↓                   ↓                   ↓
 GPU/FPGA Pools   Heuristic Solvers   ML Scorers / LLMs   Knowledge Graph      Human Analyst UI
     │                   │                     │                   │                   │
     ├─────────────┬─────┴───────┬─────────────┴────────────┬──────┴───────┬───────────┤
     ↓             ↓             ↓                         ↓              ↓           ↓
 Candidate Store  Job Ledger   Artifact Vault          Alert Bus    Reporting API   Audit Sink
```

- Control plane is event-driven (NATS/Redis Streams) with pluggable schedulers.
- Workers expose gRPC + ZeroMQ interfaces for low-latency keyspace assignment.
- All artifacts written to tamper-evident object storage (S3 + KMS or MinIO + Vault).

## 3. Component Responsibilities
- `collector` – adapters for RF, SATCOM, HUMINT dumps, file drops.
- `ingest-broker` – validates metadata, redacts, and publishes jobs.
- `preproc` – normalizes encodings, runs signal enhancement, queues tasks.
- `orchestrator` – assigns workloads, tracks progress, enforces rate limits/quotas.
- `compute-workers` – GPU/FPGA cracking, classical cipher solvers, ML heuristics.
- `ml-insights` – fine-tuned models for crib-dragging, language ID, ranking.
- `knowledge-graph` – correlates outputs with historical decrypts.
- `analyst-portal` – TUI/SPA for triage, approvals, and dissemination.

## 4. Data Lifecycle & Analyst Workflows
1. Source artifact lands in `collector`.
2. Metadata + hashes signed, stored in ledger.
3. Pre-processing derives multiple cipher hypotheses (monoalphabetic, polyalphabetic, OTP, stream, etc.).
4. Orchestrator explodes job into keyspaces, dispatches to compute pools.
5. Intermediate hits flow to ML scorers + knowledge graph for prioritization.
6. Analysts review candidate plaintext, annotate, and push to dissemination systems.
7. Every stage emits audit events to immutable log (Kafka + WORM storage).

## 5. Deployment Topologies
- **Local Dev (docker compose):** All services in containers, mocked HSM, sample datasets.
- **IC Lab Cluster (Kubernetes):** Multi-node GPU/FPGA pools, Vault-integrated secrets, Prometheus/Grafana stack.
- **Air-Gapped/SCIF:** Fully offline bundle with pre-seeded container registry + IaC (Terraform + Ansible) that aligns with RMF controls.

## 6. Getting Started
### Prerequisites
- Docker 26+, Docker Compose v2
- Python 3.11, Node 20 (tooling + portal)
- Optional: Access to GPU runtime (NVIDIA Container Toolkit)

### Quick Start
```bash
git clone https://github.com/your-org/ciphergrid.git
cd ciphergrid
cp env/example.env .env
make compose-up
make seed-data
open http://localhost:8080
```

### First Decryption Job
```bash
# Package artifact + metadata
make submit ARTIFACT=./samples/otp_bundle.zip PRIORITY=high

# Tail job status
make watch JOB_ID=cf9a2b1
```

## 7. Configuration Reference
- `.env` – global service toggles (feature gates, rate limits).
- `configs/policies/*.yaml` – RBAC, approval chains, dissemination rules.
- `configs/pipelines/*.yaml` – cipher-specific DAG definitions.
- `iac/terraform` – cloud / on-prem substrate definitions (VPCs, GPU pools).
- `ansible/` – post-provision hardening + SCAP benchmarks.

## 8. Operations & Monitoring
- **Observability:** Prometheus, Loki, Tempo wired through OpenTelemetry.
- **Alerting:** Alertmanager + PagerDuty integrations, plus STIG-compliant email.
- **Runbooks:** `docs/runbooks/*.md` cover scaling pools, draining workers, rotating HSM keys.
- **Disaster Recovery:** Snapshot candidate store + ledger hourly, replicate off-site via cross-domain guards when authorized.

## 9. Security & Compliance Guardrails
- Supply-chain: SBOM + in-toto attestations published per build.
- Zero-trust mesh (SPIFFE/SPIRE) between services; mutual TLS everywhere.
- Hardware-rooted secrets (HSM, TPM) in production; software Vault in dev.
- Continuous STIG/SCAP scans; RMF artifacts generated via `make rmf-package`.
- Granular auditing with tamper-detect seals; supports FOIA and chain-of-custody.

## 10. Roadmap
- Adaptive keyspace pruning using reinforcement learning.
- Built-in post-quantum cipher modules.
- Native ICD integration with cross-domain guards.
- Portable field kit (Jetson-based) for tactical deployments.

## 11. Contributing
1. Fork + feature branch.
2. Run `make lint test`.
3. Submit PR with threat-model note + test artifacts.
4. Security reviews happen before merge; expect turnaround <5 business days.

## 12. License & Contacts
- License TBD (default: `IC-Internal` placeholder).
- For access, onboarding, or RMF packages email `ciphergrid-pmo@agency.ic`.