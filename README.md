# VP of Cybersecurity Architecture — Job Sample & Reference Case Study

**Author:** Cristian Vizcaino  
**Scope:** NovaPay Billing & Admin Service (v2.4 — Sanitized Reference Architecture)

## Overview

A self-contained, interactive cybersecurity architecture case study demonstrating how to connect business-driven risk governance to automated engineering verification across a single scoped service:

1. **Scope, Critical Assets, Trust Boundaries & Data Flows** — Interactive SVG architecture diagram (`TB-0`–`TB-4`, `DF-1`–`DF-6`) and filterable asset register.
2. **15-Minute Team Threat Exercise** — Time-boxed STRIDE + MITRE ATT&CK workshop surfacing the Top 3 ranked risks (`RISK-01`–`RISK-03`).
3. **Incremental, Automatable Control (`CTRL-01`)** — Phishing-resistant FIDO2/WebAuthn MFA gate on `/admin/*` with OPA Rego policy, `pytest` CI negative E2E security gate, and Terraform route guardrail.
4. **Tailored One-Page Summaries** — Print-ready **Engineering One-Pager** and **Executive Decision Brief** stating the problem, proposed control, residual risk, and next steps.
5. **Governance, Verification & Iteration** — Architecture Decision Records (`ADR-SEC-014`–`016`), post-implementation verification checklist, and Cycle 2/3 iteration roadmap.

## Frameworks & Standards Validated

- **SABSA:** 6×6 Matrix (Contextual → Service Management) & Business Attributes Profile (BAP)
- **TOGAF Standard (10th Edition):** ADM Phases Preliminary & A–H, ABBs → SBBs, Transition Architecture
- **MITRE ATT&CK (Enterprise):** `T1078`, `T1078.004`, `T1110.004`, `T1190`, `T1530`, `T1550.004`, `T1552.005`, `T1565`, `T1566`; Mitigations `M1018`, `M1026`, `M1030`, `M1032`
- **NIST Suite:** CSF 2.0 (`GV.RM`, `GV.OV`, `ID.AM`, `ID.RA`, `PR.AA`, `PR.DS`, `DE.CM`), SP 800-53 Rev. 5 (`IA-2(1)`, `IA-2(6)`, `AC-6`, `AC-12`, `AU-2`, `AU-9`, `SC-8`, `CM-3`, `CA-7`), SP 800-63B (AAL3), IETF RFC 8176 (`hwk`, `mfa`)
- **Assurance Crosswalk:** AICPA SOC 2 `CC6.1` · PCI DSS v4.0.1 Requirement `8.4.3`
