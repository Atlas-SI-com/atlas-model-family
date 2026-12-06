# Atlas Model Family

**Official model catalogue and provenance record for Atlas-SI.com.**

Atlas Model Family documents the models that Atlas evaluates, adapts, develops, integrates, and distributes. This repository is the public source of record for model identity, lifecycle status, provenance, evaluation evidence, licensing review, and release references.

> A model is not an Atlas-developed model merely because Atlas hosts, serves, quantizes, wraps, fine-tunes, or integrates it. Every claim must match documented evidence.

## Scope

- **Upstream models** — third-party models evaluated or integrated by Atlas. Ownership and licensing remain with their respective publishers.
- **Atlas-derived models** — models modified by Atlas through documented fine-tuning, adapters, quantization, distillation, or other transformations.
- **Atlas-developed models** — models for which Atlas can demonstrate original development or training provenance.

## Current catalogue

See [MODEL_CATALOG.md](MODEL_CATALOG.md). Entries are explicitly marked as proposed, under evaluation, validated, or released. No model is considered production-ready without recorded evaluation evidence and an approved deployment profile.

## Repository map

- `MODEL_CATALOG.md` — index of model candidates and lifecycle status.
- `GOVERNANCE.md` — classification, evidence, approval, and release rules.
- `docs/model-cards/` — model-specific technical records.
- `evaluations/` — reproducible evaluation plans and results.

## Distribution

Public model artifacts and model cards may be published under the [Atlas-SI Hugging Face organization](https://huggingface.co/Atlas-SI). This GitHub repository remains the catalogue and governance record; it is not a model-weight hosting location.

## Non-goals

This repository is not an inference gateway, model-serving runtime, orchestration engine, or claim of ownership over upstream models. Those are separate engineering systems.

## Contributing

All model entries must include publisher/source, exact model identifier and revision, license, provenance class, hardware/runtime requirements, evaluation evidence, and known limitations. See the organization-wide [contribution guidelines](https://github.com/Atlas-SI-com/.github/blob/main/CONTRIBUTING.md).

---

**Atlas-SI.com · Superintelligence · Research · Engineering · Deployment**
