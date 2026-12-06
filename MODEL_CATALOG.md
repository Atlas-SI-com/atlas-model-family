# Model Catalogue

This catalogue is an engineering register, not a marketing list. Status must reflect evidence.

## Lifecycle states

| State | Meaning |
|---|---|
| Proposed | Candidate identified; no technical validation claimed. |
| Under evaluation | Reproducible tests or license review are in progress. |
| Validated | Evaluation criteria passed for a defined workload and hardware profile. |
| Released | Versioned artifact, model card, license notices, checksums, and release record are published. |
| Deprecated | No longer recommended for new deployments. |

## Provenance classes

- **UPSTREAM** — publisher's original model; Atlas uses or evaluates it without claiming ownership.
- **ATLAS-DERIVED** — Atlas modification with documented base revision, method, training/adaptation data rights, and resulting artifact.
- **ATLAS-DEVELOPED** — original Atlas model development with documented training/development provenance.

## Candidate register

| Model / family | Provenance | Status | Intended workload | Notes |
|---|---|---|---|---|
| Liquid AI LFM3 family (Omni) | UPSTREAM | Under evaluation | Multimodal interaction; speech/voice streaming research | LFM3-Omni-2B GGUF Q4_K_M loaded on AtlasBot-AWS; authenticated local text smoke test passed. Vision, audio, realtime voice, and performance evaluation remain pending. See [evaluation record](evaluations/LFM3-Omni-2B/2026-12-06.md). |
| Qwen family (candidate checkpoint TBD) | UPSTREAM | Proposed | Development and asynchronous workloads | Select exact model/revision only after workload and hardware evaluation. |

No Atlas ownership is claimed for upstream models. A successful download or a single smoke test is not sufficient for validation or release.

## Required fields for every model entry

1. Publisher and canonical source URL.
2. Exact model ID, immutable revision/commit, and artifact format.
3. Provenance class and evidence.
4. License identifier, applicable terms, attribution and redistribution obligations.
5. Intended workload and excluded workloads.
6. Runtime, quantization, hardware profile, memory footprint, and measured throughput/latency.
7. Evaluation methodology, dataset provenance, metrics, results, and date.
8. Safety limitations, known issues, and operational constraints.
9. Artifact location, checksums, version, and release date (for released models).
10. Approval owner and lifecycle decision.

## Release rule

Do not mark a model **Validated** or **Released** based only on vendor claims, model-card claims, a successful download, or a single smoke test. Record the exact environment and reproducible evidence.
