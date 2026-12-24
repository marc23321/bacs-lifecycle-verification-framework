# Gate 1: Commissioning Verification Record (CVR)

**CVR ID:** `CVR-YYYY-NNN`
**Framework Version:** BACS Lifecycle Verification Framework v0.1.3
**Facility / Site:** [Facility Name / Site ID]
**Component / Subsystem:** [e.g., Chiller Plant Controller #2 / BMS Supervisory Server / PDU-A EPMS]
**Asset / CMMS ID:** [Asset Tag / CMMS ID]
**Manufacturer / Model / Serial:** [Vendor / Model / S/N]
**Criticality Tier:** `[ ] High (90-day Gate 3)` · `[ ] Medium (180-day Gate 3)` · `[ ] Low (365-day Gate 3)`
**Gate 1 Trigger:** `[ ] New Install` · `[ ] New Integration` · `[ ] Replacement` · `[ ] New Vendor Access` · `[ ] Platform Migration` · `[ ] Gate 2 Invalidation`
**Work Order / Project Ref:** [CMMS WO # or Commissioning Project ID]
**Verification Date:** `YYYY-MM-DD`
**Next Scheduled Review (Gate 3 Due Date):** `YYYY-MM-DD`

> **Life-Safety Boundary Note:** Where fire detection or suppression systems interface with BMS/DCIM, this record covers **read-only supervisory monitoring interfaces only**. Life-safety actuation and testing remain governed by NFPA 72/25, UL listings, and the local Authority Having Jurisdiction (AHJ).

---

## A. Credential Configuration

| ID | Verification Check | Result (`Pass` / `Fail` / `Excep` / `N/A`) | Evidence Reference / Location | Verifier Notes |
|----|--------------------|:------------------------------------------:|-------------------------------|----------------|
| G1-A1 | All factory/default credentials changed | | | |
| G1-A2 | Service & maintenance accounts inventoried (purpose, owner, expiration) | | | |
| G1-A3 | Remote access credentials (if any) scoped and time-limited | | | |
| G1-A4 | Shared credentials eliminated, or formally justified and documented | | | |

---

## B. Protocol and Communications Security

> **OT Safety Note:** Do not run intrusive active vulnerability scans against live legacy BACS field controllers. Perform exposure checks via perimeter firewall rule audits, passive discovery, or external boundary checks conducted by IT/OT specialists.

| ID | Verification Check | Result (`Pass` / `Fail` / `Excep` / `N/A`) | Evidence Reference / Location | Verifier Notes |
|----|--------------------|:------------------------------------------:|-------------------------------|----------------|
| G1-B1 | Communication protocols documented (BACnet, Modbus, SNMPv, OPC UA, etc.) | | | |
| G1-B2 | Unencrypted protocols identified and mitigated or formally risk-accepted | | | |
| G1-B3 | Network segmentation verified (VLAN / firewall boundary / diagram attached) | | | |
| G1-B4 | Unintended internet-facing exposure assessed via boundary/passive check | | | |

---

## C. Baseline Behavior and Offline Backup

| ID | Verification Check | Result (`Pass` / `Fail` / `Excep` / `N/A`) | Evidence Reference / Location | Verifier Notes |
|----|--------------------|:------------------------------------------:|-------------------------------|----------------|
| G1-C1 | Normal operating parameters, setpoints, and alarm thresholds documented | | | |
| G1-C2 | Fail-safe / degraded-mode behavior specified upon loss of supervisory link | | | |
| G1-C3 | Fail-safe behavior physically verified through functional testing | | | |
| G1-C4 | Upstream and downstream system dependencies mapped | | | |
| G1-C5 | Known-good offline backup captured (controller logic, setpoints, station config) | | | |

---

## D. Supply Chain and Integrator Verification

| ID | Verification Check | Result (`Pass` / `Fail` / `Excep` / `N/A`) | Evidence Reference / Location | Verifier Notes |
|----|--------------------|:------------------------------------------:|-------------------------------|----------------|
| G1-D1 | Firmware/software version documented and confirmed against vendor release | | | |
| G1-D2 | Known vulnerabilities checked against CISA ICS advisories with disposition | | | |
| G1-D3 | Integrator/subcontractor access logs and commissioning summary filed | | | |
| G1-D4 | Temporary commissioning accounts/tunnels removed prior to handover | | | |

---

## E. Exceptions and Corrective Action Register

*(Complete for every check marked `Excep` or `Fail` above. Any `Conditional Accept` requires a hard due date per Section 4.5.)*

| Exception ID | Check ID | Deficiency Summary | Compensating Control | Hard Remediation Due Date | Residual Risk Owner |
|--------------|----------|--------------------|----------------------|---------------------------|---------------------|
| `EX-01` | | | | `YYYY-MM-DD` | |
| `EX-02` | | | | `YYYY-MM-DD` | |
| `EX-03` | | | | `YYYY-MM-DD` | |

---

## F. Gate 1 Decision and Sign-Off

**Outcome:**
- `[ ] ACCEPT` — All critical checks passed; component enters operational service.
- `[ ] CONDITIONAL ACCEPT` — Critical checks passed; non-critical exceptions logged in Section E with bounded remediation dates. *(Requires Risk Owner / Approver signature below per Section 4.5.)*
- `[ ] REJECT` — One or more critical checks failed; component **held from operational service** until remediated and re-verified.

| Role | Name & Title / Qualifications | Signature | Date |
|------|-------------------------------|-----------|------|
| **Verifier** | | | |
| **Operations Owner** | | | |
| **Risk Owner / Approver** *(Required for Conditional Accept or Risk Acceptance)* | | | |

---

*Template from BACS Lifecycle Verification Framework v0.1.3 · CC BY 4.0*
