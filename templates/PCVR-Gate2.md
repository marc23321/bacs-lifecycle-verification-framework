# Gate 2: Post-Change Verification Record (PCVR)

**PCVR ID:** `PCVR-YYYY-NNN`
**Linked CVR ID:** `CVR-YYYY-NNN`
**Facility / Site:** [Facility Name / Site ID]
**Component / Subsystem:** [Asset Name / CMMS ID]
**CMMS / Change Ticket ID:** [Change Ticket #]
**Change Execution Mode:** `[ ] Standard Planned Change` · `[ ] Emergency Change (Retroactive PCVR — Due within 5 business days of restoration)`
**Change Trigger:** `[ ] Firmware/Software Update` · `[ ] Config/Setpoint Change` · `[ ] Network Change` · `[ ] Vendor Maintenance Visit` · `[ ] New Integration` · `[ ] Security Patch` · `[ ] Facility Use/Criticality Change`
**Change Date:** `YYYY-MM-DD`
**Verification Date:** `YYYY-MM-DD`

---

## A. Change Impact Assessment

| ID | Assessment Check | Result (`Yes` / `No` / `N/A`) | Evidence Reference / Notes |
|----|------------------|:-----------------------------:|----------------------------|
| G2-A1 | Change documented in CMMS (what, when, by whom, why, authorized by whom) | | |
| G2-A2 | Affected CVR sections identified below | | |
| G2-A3 | Vendor / third-party maintenance access revoked or rotated; session logs reviewed | | |

**Affected CVR Sections (check all impacted):**
`[ ] A. Credentials` · `[ ] B. Protocols & Network` · `[ ] C. Baseline Behavior & Backup` · `[ ] D. Supply Chain / Firmware`

---

## B. Targeted Re-Verification

*(Execute only for affected sections based on Change Type per Section 5.2.2.B of the framework.)*

| CVR Check ID Re-Tested | Re-Verification Activity Performed | Result (`Pass` / `Fail` / `Excep`) | Updated Evidence / Baseline Ref |
|------------------------|------------------------------------|:----------------------------------:|---------------------------------|
| | | | |
| | | | |
| | | | |
| | | | |

---

## C. Regression and Anti-Absorption Check

| ID | Check | Result (`Pass` / `Fail` / `Excep`) | Evidence Reference / Notes |
|----|-------|:----------------------------------:|----------------------------|
| G2-C1 | Key operational parameters spot-checked and confirmed unaffected | | |
| G2-C2 | Alarm generation and operator alerting pathways verified functional | | |
| G2-C3 | Fail-safe behavior re-tested (or written engineering justification that fail-safe is unaffected) | | |
| G2-C4 | **Anti-Absorption Check:** Zero temporary manual overrides, bypassed interlocks, or silenced/disabled alarms left active post-work | | |
| G2-C5 | Offline configuration backup updated (if logic, firmware, or setpoints changed) | | |

---

## D. New or Modified Exceptions

*(Complete for any check marked `Fail` or `Excep` above. Hard due dates required per Section 4.5.)*

| Exception ID | Check ID | Summary | Compensating Control | Hard Due Date | Risk Owner |
|--------------|----------|---------|----------------------|---------------|------------|
| | | | | `YYYY-MM-DD` | |
| | | | | `YYYY-MM-DD` | |

---

## E. Gate 2 Decision and Sign-Off

**Outcome:**
- `[ ] CVR SUSTAINED` — Verification baseline unchanged; file PCVR as supplement to original CVR.
- `[ ] CVR UPDATED` — Baseline modified; updated CVR sections and offline backup filed. New Gate 3 due date (if adjusted): `YYYY-MM-DD`.
- `[ ] CVR INVALIDATED` — Change fundamentally alters the verification envelope; component returns to **Gate 1** for full re-commissioning. *(Requires Risk Owner / Approver signature below per Section 4.5.)*

| Role | Name & Title | Signature | Date |
|------|--------------|-----------|------|
| **Verifier** | | | |
| **Operations Owner** | | | |
| **Risk Owner / Approver** *(Required if Exception logged or CVR Invalidated)* | | | |

---

*Template from BACS Lifecycle Verification Framework v0.1.1 · CC BY 4.0*
