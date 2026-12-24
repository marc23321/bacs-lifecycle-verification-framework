# BACS Lifecycle Verification Framework

**A vendor-neutral governance framework for the operational security and verification of building automation and control systems (BACS) in data centers and other critical facilities.**

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25614482.svg)](https://doi.org/10.5281/zenodo.25614482)

---

## Request for Comments (60-Day RFC)

**This is v0.1.3 — an initial public draft released for community review.**

We are requesting structured feedback from facility operators, critical environment engineers, OT security practitioners, commissioning authorities, and standards-body participants for a period of **60 days** from initial publication.

**How to submit feedback:**

1. **RFC Feedback** — Use the [RFC Feedback issue template](.github/ISSUE_TEMPLATE/rfc-feedback.md) to comment on specific framework sections, verification requirements, governance roles, or identified gaps.
2. **Pilot Report** — Use the [Pilot Report issue template](.github/ISSUE_TEMPLATE/pilot-report.md) if you test any gate in an operational facility.
3. **General discussion** — Open a standard issue for questions or broader discussion.

---

## The Problem

Existing guidance for BACS operational security addresses parts of the problem in isolation:

- **Vendor-specific** — e.g., Schneider Electric WP216: authoritative for Schneider products, silent on mixed-vendor governance
- **Ecosystem- and supplier-specific** — e.g., OCP OTS v2 and the OCP OT Security Workstream: designed for hyperscaler monitoring and equipment-supplier requirements, explicitly scoping out enterprise-scale operator governance
- **Controls-catalog-oriented** — e.g., NIST SP 800-82r4 and IEC 62443: define what controls and lifecycles to implement, without an operator-level verification workflow for multi-vendor buildings
- **Functional-only commissioning** — e.g., ASHRAE Guideline 0 / Standard 202: verifies whether systems perform mechanically as designed, without cyber-physical security assurance

None integrates these elements into a single, vendor-neutral cyber-physical verification procedure for the enterprise operator of a mixed-vendor BACS deployment. In practice, operators still lack a unified procedure that answers three basic questions:

1. **What cybersecurity and operational resilience evidence do I need to accept this component into service?**
2. **After a material change, does my existing evidence still support acceptance?**
3. **When evidence ages out or exceptions accumulate, who reviews, when, and how do they escalate?**

This framework answers those questions through three lifecycle verification gates.


---

## The Framework

### Three Lifecycle Verification Gates

| Gate | Question | Record |
|------|----------|--------|
| **Gate 1: Commissioning Acceptance** | What cybersecurity and operational resilience evidence does the operator need to accept a BACS component into service? | CVR (Commissioning Verification Record) |
| **Gate 2: Post-Change Verification** | After a material modification, does the existing CVR still support acceptance?| PCVR (Post-Change Verification Record) |
| **Gate 3: Scheduled Review** | When evidence ages out or exceptions persist, who reviews, when, and how do they escalate? | SRR (Scheduled Review Record) |

### Key Concepts

- **Operational absorption** — The process by which degradation or deviation from a verified state is accommodated in routine operation, so that the system operates outside its verified envelope without generating alerts. The concept draws on the normalization of deviance (Vaughan, 1996) and drift into failure (Dekker, 2011). Gate 2's anti-absorption check prevents it after maintenance, and Gate 3's absorption audit detects it over time.
- **Verification envelope** — The set of conditions under which a BACS component has been verified as acceptable. Gates track whether the envelope is intact, updated, or invalidated.
- **Governance roles** — Four functional roles (Verifier, Operations Owner, Risk Owner/Approver, Specialist/Integrator) with a RACI matrix and mandatory decision guardrails.

---

## Repository Structure

```
bacs-lifecycle-verification-framework/
├── README.md              ← You are here
├── FRAMEWORK.md           ← Full v0.1.3 specification
├── CITATION.cff           ← Citation metadata (GitHub "Cite this repository")
├── LICENSE                ← CC BY 4.0 full text
├── templates/
│   ├── CVR-Gate1.md       ← Gate 1 fillable Commissioning Verification Record
│   ├── PCVR-Gate2.md      ← Gate 2 fillable Post-Change Verification Record
│   └── SRR-Gate3.md       ← Gate 3 fillable Scheduled Review Record
└── .github/
    └── ISSUE_TEMPLATE/
        ├── rfc-feedback.md   ← Structured RFC feedback template
        └── pilot-report.md   ← Field pilot report template
```

---

## Quick-Start Pilot Guide

To pilot this framework in your facility:

1. **Read** `FRAMEWORK.md` — especially Sections 4.5 (Governance Roles) and 6.1 (Starting Small).
2. **Assign roles** — Map the four governance roles to specific individuals or positions at your site.
3. **Inventory** — Identify all BACS components in one facility. Classify by criticality (High / Medium / Low).
4. **Pick 3–5 high-criticality components** — Copy `templates/CVR-Gate1.md` and perform Gate 1 commissioning verification for each.
5. **Set a 90-day Gate 3 cadence** — Copy `templates/SRR-Gate3.md` and perform the first scheduled review. The operational absorption audit will likely surface findings — that is the point.
6. **Report back** — Use the Pilot Report issue template to share what worked, what didn't, and what's missing.

---

## Standards Compatibility

This framework complements (does not replace):

| Standard | Relationship |
|----------|-------------|
| NIST SP 800-82r4 | Controls catalog → this framework adds operator verification |
| NIST CSF 2.0 | This framework operationalizes the Govern function for BACS |
| IEC 62443 | Security lifecycle → this framework adds building-specific verification |
| ASHRAE Guideline 0 / Standard 202 | Functional commissioning → this framework adds cyber-physical verification |

---

## License

This work is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

You are free to share and adapt this material for any purpose, including commercial use, provided you give appropriate credit.

---

## Citation

If you use this framework in research, standards development, or operational practice, please cite:

> Elendu, M. (2026). *BACS Lifecycle Verification Framework* (v0.1.3). Zenodo. https://doi.org/10.5281/zenodo.25614482. Licensed under CC BY 4.0.


See `CITATION.cff` for machine-readable citation metadata.
