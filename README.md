<div align="center">

# Air-Gapped NetOps AI — Predictive Copilot for Secure MPLS Operations

**Zero-outbound-traffic NOC copilot combining Isolation Forest anomaly detection, SHAP explainability, and local citation-aware RAG.**

<p>
  <img src="https://img.shields.io/badge/Domain-Air--Gapped_AIOps-0f172a?style=for-the-badge" alt="Domain" />
  <img src="https://img.shields.io/badge/Status-Tracks_1%E2%80%933_Complete_%C2%B7_CI_Hardened-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

<sub>
  <a href="#overview">Overview</a> ·
  <a href="#metrics">Metrics &amp; Validation</a> ·
  <a href="#architecture">System Architecture</a> ·
  <a href="#runtime-flow">Runtime Flow</a> ·
  <a href="#lifecycle">Lifecycle</a> ·
  <a href="#subsystems">Subsystems</a> ·
  <a href="#roadmap">Roadmap &amp; Releases</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#contact">Contact</a>
</sub>

</div>

---

> **Dual-Repository Security Notice:** This public repository is the official **product showcase, architecture documentation, changelog, roadmap, and issue-tracking hub** for `airgapped-netops-ai`. To protect proprietary source code, credentials, and production security, the underlying implementation is maintained privately in `airgapped-netops-ai-core`.

<a name="overview"></a>
## 1. Overview & Motivation

### The Problem
Secure MPLS and defense/enterprise NOCs cannot send router telemetry, syslog streams, or internal SOP runbooks to external cloud LLMs—yet operators still need proactive degradation forecasting and plain-English root-cause explanations before customer SLAs breach.

### The Solution
**Air-Gapped NetOps AI** is a completely offline NOC copilot with zero outbound network traffic, pairing **Isolation Forest** anomaly detection and **SHAP** feature explanations with citation-aware local **Ollama + ChromaDB** RAG over internal network runbooks.

### Key Capabilities
- **Zero Outbound Traffic**: Designed for classified/air-gapped NOC environments with local LLM inference via Ollama and local ChromaDB vectors.
- **Explainable Anomaly Prediction**: Isolation Forest telemetry scoring paired with SHAP feature attributions so operators see *why* degradation is flagged.
- **Citation-Aware Runbook RAG**: Answers operator queries grounded in local network runbooks and SOPs with retraining feedback loops.
- **CI-Hardened Engineering**: Multi-job CI with coverage gates and secret scanning.

---

<a name="metrics"></a>
## 2. Verified Metrics & Validation

| Metric / Dimension | Observed Result | Scope & Notes |
|---|---|---|
| **Outbound Network Calls** | `0 (Strict air-gap)` | Local Ollama LLM + local ChromaDB vector store + local telemetry scoring |
| **Explainability** | `SHAP attributions` | Quantifies exact latency, packet-loss, or jitter drivers behind every alert |
| **CI Security & Quality** | `5-job CI pipeline` | Automated pytest suite, coverage gates, and secret scanning |
| **Delivery Tracks** | `Tracks 1–3 complete` | Anomaly pipeline, citation-aware runbook RAG, and operator feedback loop |

---

<a name="architecture"></a>
## 3. System Architecture

```mermaid
flowchart LR
  Telemetry["MPLS Network Telemetry"] --> ML["Isolation Forest + SHAP Explainer"]
  Runbooks["Local SOPs / Runbooks"] --> RAG["ChromaDB + Ollama Local RAG"]
  ML --> UI["FastAPI + React NOC Copilot"]
  RAG --> UI
```

---

<a name="runtime-flow"></a>
## 4. End-to-End Runtime Flow

```mermaid
sequenceDiagram
  autonumber
  participant Net as MPLS Telemetry Stream
  participant ML as Isolation Forest + SHAP
  participant RAG as Local ChromaDB + Ollama
  participant NOC as NOC Operator (React UI)
  Net->>ML: Stream interface & path metrics
  ML-->>NOC: Flag degradation + top SHAP drivers
  NOC->>RAG: Ask remediation steps for flagged symptom
  RAG-->>NOC: Return cited SOP steps (zero outbound traffic)
```

---

<a name="lifecycle"></a>
## 5. Operational State Lifecycle

```mermaid
stateDiagram-v2
  [*] --> Monitoring: Ingest Local Telemetry
  Monitoring --> AnomalyFlagged: Isolation Forest Score > Threshold
  AnomalyFlagged --> Explained: Compute SHAP Feature Attributions
  Explained --> Remediated: Operator Follows Cited Local SOP
  Remediated --> Monitoring: Feedback Logged for Retraining
```

---

<a name="subsystems"></a>
## 6. Subsystems & Technology Stack

### Core Subsystems

| Subsystem | Role | Technical Summary |
|---|---|---|
| **Anomaly Engine** | Isolation Forest + SHAP | Scores MPLS telemetry streams and surfaces per-metric SHAP explanations before SLA impact. |
| **Runbook RAG** | Ollama + ChromaDB | Retrieves SOP remediation steps with strict source citations—never leaving the enclave. |
| **Feedback Loop** | Operator Triage | Captures confirmed/false-positive labels to tune thresholds and retrain detectors. |
| **Operator UI** | FastAPI + React Console | Live health timeline, SHAP waterfall views, and conversational runbook assistant. |

### Technology Stack
`Python` `FastAPI` `React` `Ollama` `ChromaDB` `scikit-learn (Isolation Forest)` `SHAP`

---

<a name="roadmap"></a>
## 7. Roadmap & Recent Releases

### Milestone Matrix

| Milestone | Status | Summary |
|---|---|---|
| **Tracks 1–3 & Governance** | `Completed` | Anomaly scoring, SHAP explanations, citation-aware RAG, and 5-job CI. |
| **Tagged Appliance Release** | `In Progress` | Cutting versioned offline deployment artifact via CI release workflow. |

### Recent Release Notes

### Public Showcase Split (2026-12-09)
- Moved core ML/RAG implementation to private `airgapped-netops-ai-core`; published public architecture & release documentation.

### Tracks 1–3 & CI Hardening (2026-08-06)
- Completed product roadmap alignment, governance standards, flaky ML test stabilization, and CI coverage/badge integration.

Full milestone history: [CHANGELOG.md](./CHANGELOG.md) · Tagged releases: [GitHub Releases](../../releases)

---

## 8. Governance, Security & Feedback

| Resource | Purpose | Link |
|---|---|---|
| **Changelog** | Chronological milestone & release log | [CHANGELOG.md](./CHANGELOG.md) |
| **Security Policy** | Private vulnerability disclosure (`harshpandhehome@gmail.com`) | [SECURITY.md](./SECURITY.md) |
| **Contributing** | Bug reports, feature requests, and docs PR workflow | [CONTRIBUTING.md](./CONTRIBUTING.md) |
| **License Notice** | Proprietary source protection & public docs terms | [LICENSE](./LICENSE) |
| **Issue Tracker** | Report bugs or request features cleanly | [Open an Issue](../../issues/new/choose) |

---

<a name="faq"></a>
## 9. Frequently Asked Questions

<details>
<summary><strong>Does this require internet access at runtime?</strong></summary>

No — once models and runbooks are loaded locally, zero outbound requests occur.

</details>

<details>
<summary><strong>Where is the private codebase?</strong></summary>

Maintained privately in `airgapped-netops-ai-core`.

</details>

---

<a name="contact"></a>
## Contact & Links

<p align="center">
  <a href="https://harshpandhe.com"><img src="https://img.shields.io/badge/Portfolio-harshpandhe.com-0891b2?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://cal.com/harshpandhe"><img src="https://img.shields.io/badge/Book_a_15--min_chat-Cal.com-7c3aed?style=for-the-badge" alt="Book a call" /></a>
  <a href="https://www.linkedin.com/in/harshpandhe/"><img src="https://img.shields.io/badge/LinkedIn-Harsh_Pandhe-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/HarshPandhe"><img src="https://img.shields.io/badge/X-@HarshPandhe-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://dev.to/harshpandhe"><img src="https://img.shields.io/badge/Dev.to-harshpandhe-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="Dev.to" /></a>
  <a href="mailto:harshpandhehome@gmail.com"><img src="https://img.shields.io/badge/Email-harshpandhehome@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

- **Maintainer:** [Harsh Pandhe](https://github.com/harsh-pandhe) · Navi Mumbai, India
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)

