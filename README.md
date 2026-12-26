# VNAGY Framework

A modular offline‑first security framework for local behavioral correlation, signal analysis, and deterministic anomaly evaluation.  
VNAGY is a non‑reconstructable, isolated, concept‑only public repository. Operational logic is private.

[ORCID](https://orcid.org/0009-0007-7136-4839) | [YouTube](https://www.youtube.com/watch?v=GlcBbqc1LaE&list=PLFgvcbi07oi4&index=15) | [Zenodo](https://zenodo.org/communities/vnagy-framework/records?q=&l=list&p=1&s=10&sort=newest)

---

## Purpose
A modular offline‑first security framework providing structural, conceptual, and non‑operational components for behavioral correlation, signal normalization, and deterministic anomaly evaluation.


## Target Domains & Technical Applicability

VNAGY is engineered for resource-constrained, security-critical Linux environments where external connectivity cannot be assumed and deterministic runtime behavior is mandatory.

* **Industrial Control Systems (ICS) & OT Endpoints:** Provides local syscall-level telemetry (`eBPF`/`auditd`) and deterministic state evaluation on isolated operational nodes without requiring outbound cloud connectivity.
* **Embedded Linux & Yocto-Based Devices:** Operates within strict memory and CPU quotas using sandboxed module isolation, preventing resource exhaustion and lateral propagation across edge hardware.
* **Air-Gapped & High-Assurance Infrastructure:** Supports strictly unidirectional telemetry export to external SIEM systems, eliminating inbound attack vectors and remote management surfaces.
* **Regulatory & Audit-Critical Environments (EU CRA / NIS2):** Enforces reproducible, formally verified (`Z3 SMT`) security invariants and immutable local audit trails required for deterministic compliance verification.

---

## Contents
- structural module layout  
- conceptual architecture  
- non‑reconstructable behavioral models  
- offline‑first design principles  
- coding standards  
- symbolic heuristics  
- module interaction diagrams  
- UI integration structure (Flutter / Kotlin / Tauri)  
- public documentation (non‑operational)

---

## Dependencies
- Flutter  
- Kotlin  
- Tauri  
- zero cloud dependency  
- no external runtime services  
- no operational modules

---

## Constraints
- no operational detection logic  
- no thresholds, weights, or heuristics  
- no executable correlation algorithms  
- no reconstructable behavior models  
- no commercial use  
- no modification or redistribution  
- no derivative works  
- no external integration  
- no removal of author markings  

---

## RD — Repository Description

This repository contains the public, non‑operational components of the VNAGY security framework.  
It serves as a structural reference, documentation hub, and conceptual showcase.

---

## RM — Repository Modules
core/
├─ C-Pack/          # UI interaction signals
├─ L-Pack/          # Log & monitoring events
├─ M-Module/        # Central correlation engine (non-operational)
├─ P-Pack/          # Data alerts
├─ S-Pack/          # Security utilities
└─ X-Pack/          # Behavioral scoring (concept-only)

behavior-engine/
├─ anomaly-subnetting/
├─ cpu-behavior-monitor/
├─ memory-only-process-detection/
└─ pattern-detection/

offline-first/
├─ local-cache/
├─ local-event-bus/
├─ local-exporter/
├─ local-killing-chain/
├─ local-scoring/
└─ zero-cloud-dependency/

rule-export/
├─ adapters/
├─ converters/
├─ heuristics/
├─ siem-integration/
└─ threat-mapping/

ui/
├─ flutter/
├─ kotlin/
└─ tauri/


Each module is structural only and does not contain operational logic.

---

## M‑Module Summary

The M‑Module provides the central correlation layer:

- structural and semantic validation  
- signal normalization  
- deterministic correlation  
- unified output routing to X‑Pack  

Operational logic is private.

---

## License

### VNAGY CC BY‑NC‑ND 4.0 — Code Edition (2026)  
© Viktorija Nađ

#### Allowed
- reading  
- learning  
- academic reference with attribution

#### Prohibited
- commercial use  
- modification  
- redistribution  
- derivative works  
- external integration  
- removal of author markings  
- rebranding  
- operational reconstruction

Full license text:  
https://github.com/VNAGY-sec-ViktorijaN/VNAGY-Framework/tree/main/VNAGY/LICENSE

---

## Documentation

- VNAGY Coding Standard Specification  
- Offline‑First Architecture  
- Behavior‑Engine Model  
- STRIDE & MITRE Mapping  
- Conceptual heuristics (non‑operational)



## Published Technical Specifications & Research Artifacts (Zenodo)

All formal specifications, architectural standards, and verification artifacts are permanently archived on Zenodo under open access (**VNAGY CC BY-NC-ND 4.0**):

| Document Title | Type | Version | Date | Zenodo DOI | Scope |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **VNAGY Framework: Executive Technical Index & Due Diligence Reading Guide (`VNAGY-ETI-001`)** | Index Guide | `v1.0` | Dec 24, 2026 | Zenodo Archive | Structured navigation index, evaluation routing, IP boundaries & OpenPGP provenance |
| **VNAGY Security Architecture and Behavioral Detection Standard (`VNAGY-SABDS-008`)** | Standard | `v1.6` | Dec 23, 2026 | [10.5281/zenodo.25577836](https://doi.org) | Deterministic offline-first detection & architectural baseline |
| **VNAGY Coding Standard Specification (`VNAGY-SE-CS-STD-001`)** | Standard | `v1.6` | Dec 23, 2026 | [10.5281/zenodo.25577136](https://doi.org) | Core coding rules, zero-panic constraints & Rust migration invariants |
| **Formal Verification of the VNAGY Canonical System Architecture and Deterministic Coding Constraints Using TLA+ (`VNAGY-FVE-015`)** | Artifact Pkg | `v1.3` | Dec 19, 2026 | [10.5281/zenodo.25406424](https://doi.org) | TLA+ temporal safety invariants, reproducible builds, fuzzing & resource profiling |
| **Verified Autonomy: Industrial-Grade Formal Verification of the VNAGY Agent Ecosystem via Z3** | Artifact Pkg | `v1.3` | Dec 19, 2026 | [10.5281/zenodo.25405933](https://doi.org) | Symbolic execution & Microsoft Z3 SMT mathematical proofs for edge subsystems |
| **Implementation-Level Verification & Runtime Resilience Assurance for Deterministic Embedded Security Agents (`VNAGY-SBBACEI-026`)** | Technical Spec | `v1.0` | Dec 18, 2026 | [10.5281/zenodo.25387738](https://doi.org) | End-to-end Rust runtime verification via Kani, Miri, LibFuzzer/ASAN, proptest & cargo-mutants |
| **VNAGY: A Secure-by-Design, Offline-First Local Telemetry Agent (`VNAGY-SBBACEI-020`)** | Whitepaper | `v1.2` | Nov 7, 2026 | [10.5281/zenodo.24042109](https://doi.org) | Edge telemetry agent architecture, cryptographic perimeter & boundary isolation |
| **VNAGY-EDGE: Architectural Extension to Yocto-Based Embedded Systems** | Technical Doc | `v1.0` | Nov 4, 2026 | Zenodo Archive | Resource-constrained embedded Linux & Yocto deployment model |
| **VNAGY Security Engineering Handbook: Python & Rust Edition** | Handbook | `v1.1` | Oct 15, 2026 | Zenodo Archive | Engineering manual for modular Python & Rust implementations |
| **VNAGY Canonical System Architecture** | Specification | `v1.3` | Oct 7, 2026 | [10.5281/zenodo.23205765](https://doi.org) | Canonical directory layout & structural module contracts |

* **Zenodo Community / Search:** [VNAGY Offline-First Security Framework on Zenodo](https://zenodo.org)
* **Author ORCID:** [0009-0007-7136-4839](https://orcid.org)

All documentation is symbolic and non‑reconstructable.

---


## Project Status

Active security R&D project.  
Public repository contains structural and conceptual components only.  
Operational modules are private.

---

## Education

### Bachelor of Physics  
Josip Juraj Strossmayer University of Osijek — Department of Physics  
Completed: 2021  
Academic title: University Bachelor of Physics  
[ORCID](https://orcid.org/0009-0007-7136-4839)

### Master of Physics and Computer Science  
Josip Juraj Strossmayer University of Osijek — Department of Physics  
Completed: 2024  
Academic title: University Master of Education in Physics and Computer Science  
[ORCID](https://orcid.org/0009-0007-7136-4839)

---

## README Compliance

This README follows VNAGY README Rules:
- MUST contain: Purpose, Contents, Dependencies, Constraints  
- MUST NOT contain: narrative text, implementation details, personal notes

## Licensing & Intellectual Property Scope Notice

To preserve verification integrity and prevent unauthorized modifications of formal test logic, components of the VNAGY Framework operate under distinct licensing models:

* **Research Paper & Documentation (PDF / Zenodo):**
  Licensed under **CC BY-NC-ND 4.0** (Attribution-NonCommercial-NoDerivatives). Strictly prohibits commercial use and unauthorized modifications or derivative works, permitting academic study, citations, and non-commercial distribution only in its original form.
* **Canonical Structure & Architecture Specifications (GitHub Repository / Docs):**
  Licensed under **CC BY-NC-ND 4.0** (Attribution-NonCommercial-NoDerivatives). Protects the precise architectural layout, module definitions, and system design from unauthorized derivative works and alterations.

* **Test Suites, Simulation Scripts, TLA+ Specifications, & All Supporting Tests (GitHub Repository):**
  Licensed under **CC BY-NC-ND 4.0** (Attribution-NonCommercial-NoDerivatives). Ensures logical consistency, prevents tampering with verification logic, and comprehensively covers all validation components, testing modules, and auxiliary scripts against unauthorized modifications or derivative works.

* **M-Module (Mathematical Model & Scoring Logic):** Licensed under **CC BY-NC-ND 4.0** (Attribution-NonCommercial-NoDerivatives). Specifically protects the core analytical algorithms, behavior scoring logic, and intent mapping structures from unauthorized extraction, isolated implementation, or derivative tampering.
  
### Enforcement Boundary
While research concepts may be studied, **the formal test suite, execution scripts (`vnagy_*.sh`), and TLA+ models must remain intact and unmodified**. Creating derivative test suites, modifying state invariants, or repackaging verification logic is strictly prohibited without explicit written permission from the author (**Viktorija Nađ**).

## Commercial & Research Engagement Policy

- **Whole-System Licensing Only:** The **VNAGY Framework** is licensed exclusively as a complete, unified, standalone deterministic system — never split or unbundled into isolated modules.
- **Engagement Models:** B2B technology licensing, sponsored R&D, and formal verification consulting.
- **IP Ownership & No Source Code Disclosure:** 100% of operational source code, mathematical models (M-Module), and proprietary logic remain the exclusive intellectual property of **Viktorija Nađ**. No source code handover or IP transfer is granted.
- **NDA & Binary Delivery Requirement:** Deep technical walkthroughs, proprietary benchmarks, and evaluation/production access via closed-source compiled installation packages are strictly conditioned upon a signed Non-Disclosure Agreement (NDA).
- **Public Scope:** This repository provides non-operational structural baselines and verification proofs under **CC BY-NC-ND 4.0**.

---

Background in Physics & Applied Science (J. J. Strossmayer University of Osijek) applied to Deterministic, Offline-First Security Architecture.

- **Academic & Physics Background:** Quantum mechanics & low-dimensional nanomaterials research (CroRIS).
- **Cybersecurity R&D:** Creator and Chief Architect of the **VNAGY Security Framework** (`VNAGY-sec`).





