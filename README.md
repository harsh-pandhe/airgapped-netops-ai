<div align="center">

# Air-Gapped NetOps AI — Predictive Copilot for Secure MPLS Operations

**Zero-outbound-traffic NOC copilot combining Isolation Forest anomaly detection, SHAP explainability, and local citation-aware RAG.**

<p>
  <img src="https://img.shields.io/badge/Status-Tracks_1%E2%80%933_Complete_%C2%B7_CI_Hardened-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

</div>

---

> **Repository Notice:** This public repository is the official **documentation, release-notes, roadmap, and issue-tracking hub** for `airgapped-netops-ai`. To protect intellectual property, credentials, and production security, the underlying source code is maintained privately in `airgapped-netops-ai-core`.

## Overview

Air-Gapped NetOps AI: fully offline NOC copilot for MPLS operations with Isolation Forest anomaly detection, SHAP explanations, local Ollama RAG, and ChromaDB. Public docs & release notes.

## Key Capabilities

- **Zero Outbound Traffic**: Designed for classified/air-gapped NOC environments with local LLM inference via Ollama and local ChromaDB vectors.
- **Explainable Anomaly Prediction**: Isolation Forest telemetry scoring paired with SHAP feature attributions so operators see *why* degradation is flagged.
- **Citation-Aware Runbook RAG**: Answers operator queries grounded in local network runbooks and SOPs with retraining feedback loops.
- **CI-Hardened Engineering**: Multi-job CI with coverage gates and secret scanning.

## High-Level Architecture

```mermaid
flowchart LR
  Telemetry["MPLS Network Telemetry"] --> ML["Isolation Forest + SHAP Explainer"]
  Runbooks["Local SOPs / Runbooks"] --> RAG["ChromaDB + Ollama Local RAG"]
  ML --> UI["FastAPI + React NOC Copilot"]
  RAG --> UI
```

## Technology Stack

| Component / Technology |
|---|
| `Python` |
| `FastAPI` |
| `React` |
| `Ollama` |
| `ChromaDB` |
| `scikit-learn (Isolation Forest)` |
| `SHAP` |

## Latest Updates

### Tracks 1–3 & CI Hardening (2026-08-06)
- Completed product roadmap alignment, governance standards, flaky ML test stabilization, and CI coverage/badge integration.

See [CHANGELOG.md](./CHANGELOG.md) for the full milestone history and [Releases](../../releases) for tagged announcements.

## Documentation & Governance

- [Changelog & Release History](./CHANGELOG.md)
- [Security & Vulnerability Disclosure](./SECURITY.md)
- [Contributing & Issue Guidelines](./CONTRIBUTING.md)
- [Open an Issue or Feature Request](../../issues/new/choose)

## Contact

- **Author:** Harsh Pandhe
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)
- **LinkedIn:** [linkedin.com/in/harshpandhe](https://www.linkedin.com/in/harshpandhe/)
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
