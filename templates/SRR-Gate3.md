# Gate 3: Scheduled Review Record (SRR)

**SRR ID:** `SRR-YYYY-NNN`
**Reviewed CVR ID(s):** `CVR-YYYY-NNN`
**Linked PCVR ID(s) Since Last Review:** [List PCVR IDs or "None"]
**Facility / Site:** [Facility Name / Site ID]
**Component / Subsystem:** [Asset Name / CMMS ID]
**Review Trigger:** `[ ] Scheduled 90-Day (High)` · `[ ] Scheduled 180-Day (Medium)` · `[ ] Scheduled 365-Day (Low)` · `[ ] Condition-Based (CISA Advisory / Vendor EOL / Exception Accumulation / Anomaly / Post-Incident)`
**Review Date:** `YYYY-MM-DD`
**Previous SRR Date:** `YYYY-MM-DD`
**Next Scheduled Review Date:** `YYYY-MM-DD`

---

## A. Evidence Currency Review

| ID | Currency Check | Status (`Current` / `Stale` / `Unknown`) | Evidence Reference / Notes |
|----|----------------|:----------------------------------------:|----------------------------|
| G3-A1 | No unrecorded changes found via CMMS work-order cross-reference | | |
| G3-A2 | Credential rotation completed per facility policy | | |
| G3-A3 | Firmware/software still vendor-supported; recent CISA ICS advisories reviewed | | |
| G3-A4 | Perimeter/boundary network exposure re-assessed (passive/firewall audit) | | |
| G3-A5 | Upstream/downstream dependency map and offline backup still accurate | | |

---

## B. Exception Aging and Re-Validation

> **Escalation Rule:** Any exception remaining open beyond **two consecutive review cycles** triggers mandatory escalation to the Risk Owner for formal resolution or executive risk acceptance (per Section 4.5).

| Exception ID | Origin (`G1` / `G2`) | Consecutive Cycles Open | Current Status (`Resolved` / `Re-Accepted` / `Escalated`) | Updated Action / Justification |
|--------------|:--------------------:|:-----------------------:|:---------------------------------------------------------:|--------------------------------|
| | | | | |
| | | | | |
| | | | | |

---

## C. Operational Absorption Audit

*(Purpose: Detect silent drift outside the verified envelope that is not generating visible alarms or failures.)*

### C1. Alarm Suppression and Override Audit

| ID | Absorption Check | Finding (`Clean` / `Drift Detected`) | Quantified Result (e.g., # suppressed alarms, # expired overrides) | Evidence / Report Ref |
|----|------------------|:------------------------------------:|--------------------------------------------------------------------|-----------------------|
| G3-C1 | Alarm suppression audit (suppressed, shelved, acknowledged-and-ignored, or auto-cleared alarms) | | | |
| G3-C2 | Setpoint drift audit (live operating setpoints compared against CVR baseline; any undocumented delta?) | | | |
| G3-C3 | Manual override audit (any hand-mode/manual overrides active past documented justification?) | | | |

### C2. Independent Sensor Integrity Spot-Check

*(Compare BMS/DCIM displayed values against an independent calibrated handheld instrument or physical gauge.)*

| Point / Sensor ID | Parameter (Temp / RH / Pressure / Power) | BMS Reading | Independent Measurement | Delta | Within Tolerance? (`Yes` / `No`) |
|-------------------|------------------------------------------|-------------|-------------------------|-------|:--------------------------------:|
| | | | | | |
| | | | | | |
| | | | | | |

---

## D. Escalation Routing and Corrective Actions

*(Complete if any Section A item is `Stale`/`Unknown`, any Section B exception exceeds 2 cycles, or any Section C check detects drift or sensor mismatch.)*

| Trigger Condition | Mandatory Action Taken | Assigned Owner | Target Completion Date |
|-------------------|------------------------|----------------|------------------------|
| `[ ] Unverifiable CVR section` | Escalate to Facility Management; schedule Gate 1 re-commissioning | | |
| `[ ] Exception open > 2 cycles` | Escalate to Risk Owner for resolution or executive sign-off | | |
| `[ ] Sensor spot-check failed` | Immediate investigation; suspend operational reliance on sensor | | |
| `[ ] Alarm suppression threshold exceeded` | Audit alarm management practices | | |
| `[ ] Undocumented setpoint drift` | Treat as unrecorded change; initiate retroactive Gate 2 PCVR | | |
| `[ ] Vendor EOL without migration plan` | Escalate to capital planning; document compensating controls | | |

---

## E. Overall Assessment and Sign-Off

**Overall Verification Envelope Status:**
- `[ ] ENVELOPE INTACT` — Evidence current; no unresolved absorption findings. Continue scheduled Gate 3 cadence.
- `[ ] REMEDIATION REQUIRED` — Minor drift or stale items logged in Section D; retroactive Gate 2 or corrective action initiated.
- `[ ] ESCALATED / RE-COMMISSIONING REQUIRED` — Material drift, failed sensor integrity, or aged exceptions escalated to Risk Owner.

| Role | Name & Title | Signature | Date |
|------|--------------|-----------|------|
| **Verifier / Reviewer** | | | |
| **Operations Owner** | | | |
| **Risk Owner / Approver** *(Required if Escalated or Re-Accepting Aged Exceptions)* | | | |

---

*Template from BACS Lifecycle Verification Framework v0.1.1 · CC BY 4.0*
