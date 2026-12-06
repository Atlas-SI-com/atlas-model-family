# Governance

## Principles

1. **Truthful provenance:** distinguish upstream use, Atlas modifications, and original Atlas development.
2. **Evidence before claims:** performance and readiness statements require reproducible measurements.
3. **License before distribution:** review the exact checkpoint license and all upstream notices before redistribution or commercial use.
4. **Immutable references:** record exact model revisions and artifact checksums.
5. **Separation of concerns:** catalogue, artifact hosting, inference serving, and orchestration are distinct systems.

## Approval gates

- **Intake:** source, publisher, exact revision, intended use, and initial license identified.
- **Technical evaluation:** hardware/runtime compatibility, quality, latency, throughput, memory, reliability, and limitations recorded.
- **Legal and provenance review:** license obligations, data rights, attribution, and modification history reviewed.
- **Release approval:** versioned model card, evaluation report, artifact references, checksums, and release notes complete.

## Prohibited claims

Do not describe an upstream model as Atlas-developed. Hosting, routing, prompting, quantization, packaging, or integration alone does not establish Atlas model ownership. Fine-tuning or adapters must be classified as Atlas-derived and document the upstream base and training-data rights.

## Artifact handling

Do not commit model weights, credentials, private datasets, or large binary artifacts to this repository. Use approved artifact storage and publish stable references and checksums here.

## Status ownership

Every status change must be supported by evidence and recorded in the relevant model card or evaluation report. Until approval is documented, entries remain Proposed or Under evaluation.
