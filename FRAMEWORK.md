# BACS Lifecycle Verification Framework

**Version:** 0.1.3 (Scope and Claims Update)  
**Date:** December 2026  
**License:** CC BY 4.0  
**Status:** Draft for community review — open for comment for 60 days

---

## How to cite this document

> Elendu, M. (2026). *BACS Lifecycle Verification Framework* (v0.1.3). Zenodo. https://doi.org/10.5281/zenodo.25614483. Available at https://github.com/marc23321/bacs-lifecycle-verification-framework. Licensed under CC BY 4.0.

---

## 1. Purpose

This document proposes a vendor-neutral governance framework for the operational verification of building automation and control systems (BACS) in data centers and other critical facilities. It defines three lifecycle verification gates. At each gate, facility operators decide whether to accept a BACS component or subsystem, reverify it, or escalate the decision.

Existing operational guidance is largely vendor-authored, written primarily for large operators and equipment vendors, or organized as a catalog of controls without operator-level verification procedures (Section 7). In the guidance reviewed for this draft, no vendor-neutral document answers three questions for the operator of a multi-vendor BACS deployment:

1. What evidence do I need to accept this component into service?
2. After a change, does my existing evidence still justify acceptance?
3. When evidence ages or exceptions accumulate, who conducts the review, when does it take place, and how are issues escalated?

A companion article [10] models attack pathways against data-center facility-management (FM) systems and finds that the US, EU, and UK instruments it examines do not specify how safeguards on these systems are verified. This framework proposes an operator-level procedure for that verification. Appendix A maps the two documents to each other.

This framework is a starting point for a research and standardization program. It is not a finished compliance product. It is intended to be tested, adapted, and refined through field experience and community contributions.

---

## 2. Scope and applicability

### 2.1 In scope

This framework applies to building automation and control systems that manage or supervise the following:

- **Thermal management:** Cooling systems, chilled-water plants, computer room air handlers (CRAHs), computer room air conditioners (CRACs), and hot- and cold-aisle containment controls.
- **Power distribution monitoring:** Uninterruptible power supplies (UPSs), power distribution units (PDUs), automatic transfer switches (ATSs), generators, and battery management systems.
- **Environmental monitoring:** Temperature, humidity, airflow, water leak, and particulate sensors.
- **Fire suppression monitoring interfaces:** Read-only supervisory integration with building management systems (BMS) or data center infrastructure management (DCIM) systems. Life-safety detection, suppression actuation, and preaction testing remain governed by NFPA 72 and NFPA 25, UL listings, and the local authority having jurisdiction.
- **Building management systems (BMS):** Supervisory platforms, DCIM, energy management systems, and alarm management.
- **Remote and cloud connectivity:** Vendor cloud platforms, remote monitoring services, cellular gateways, and any other connection through which a party outside the facility can read from or write to BACS.
- **Physical access to BACS equipment:** Access to controller panels, network cabinets, and engineering workstations that serve BACS.

### 2.2 Out of scope

- IT infrastructure (servers, networks, storage), including server out-of-band management (baseboard management controllers), except where it is integrated with BACS
- Physical security systems (access control, video surveillance) as a whole, which are governed by separate security programs, except where integrated with the BMS or where they control access to BACS equipment (Section 2.1)
- Enterprise IT cybersecurity controls (covered by NIST SP 800-53 and ISO/IEC 27001)
- Detailed product-specific configuration guides (the framework is vendor-neutral by design)

### 2.3 Intended audience

The framework is intended for facility operators, facility managers, critical facilities engineers, and operational technology (OT) governance teams responsible for BACS in the following settings:

- **Primary audience:** Colocation, enterprise, and mission-critical data centers.
- **Other potential applications:** Financial trading floors, healthcare facilities with critical environmental controls, telecommunications nodes, government or defense facilities, and other facilities where a BACS failure creates cascading operational risk.

### 2.4 Assumed capability

The framework is written for organizations that manage BACS at one or more critical facilities and have a facilities management team but no dedicated OT security engineering staff. Scope is set by this capability, not by facility size. Operators with in-house OT security engineering can use the framework, but it is not written for them, and they may already run equivalent governance arrangements.

---

## 3. Definitions

| Term | Definition |
|---|---|
| **BACS** | Building automation and control systems. The integrated hardware, software, and communications that monitor and control a facility's environmental, electrical, and safety functions. |
| **Verification record** | A dated, attributable record confirming which verification activity was performed, who performed it, the criteria used, and the result. |
| **Verification envelope** | The set of conditions (configuration, firmware, credentials, network topology, remote connections, and operating parameters) under which a BACS component or subsystem was verified as acceptable. |
| **Lifecycle gate** | A structured decision point requiring operator verification before a BACS component may enter or remain in operational service. |
| **Operational absorption** | The process by which degradation or deviation from a verified state is accommodated in routine operation, through overrides, suppressed alarms, workarounds, or automated compensation, so that the system operates outside its verified envelope without generating alerts or visible failures. The concept draws on the normalization of deviance [11] and drift into failure [12]. |
| **Multi-vendor environment** | A facility where BACS components from two or more manufacturers must interoperate and no single vendor's guidance covers the entire operational system. |
| **Evidence aging** | The process by which a verification record becomes less reliable over time because of unreviewed changes, software updates, missed credential rotations, personnel changes, or changes in the threat landscape. |

---

## 4. Framework principles

### 4.1 Vendor-neutral

Every verification requirement is independent of any particular product, protocol, or manufacturer's ecosystem. An operator using one manufacturer's BMS, a second manufacturer's power monitoring, and a third manufacturer's chillers should be able to apply every gate without relying on a single vendor's guidance.

### 4.2 Evidence-based

Each gate produces a verification record. Pass/fail thresholds vary with the facility's risk profile. The framework requires operators to define, document, and apply their own acceptance criteria and to produce auditable evidence.

### 4.3 Appropriate to the scale of operations

Facilities operations teams should be able to carry out verification activities without dedicated OT security engineering staff. Where specialized expertise is necessary, the framework identifies the activity and specifies what the operator should require from the specialist.

### 4.4 Compatible with standards

The framework is designed to complement existing standards and guidance (Section 7):

- **NIST SP 800-82r4** (initial public draft) provides OT security guidance and controls. This framework provides the operator's verification model.
- **IEC 62443** provides the industrial automation security lifecycle. This framework provides building-specific verification procedures.
- **NIST Cybersecurity Framework 2.0:** This framework puts the *Govern* function into practice for BACS.
- **ASHRAE Guideline 0 / Standard 202 / Guideline 0.2** provide functional and ongoing commissioning processes. This framework adds cyber-physical verification.
- **ANSI/ISA-18.2 / IEC 62682** provide alarm management practices, including audits of shelved and suppressed alarms. Gate 3 draws on these practices.

### 4.5 Governance roles and decision authority

Operational absorption often persists because responsibility for verification is unclear across facilities operations, IT/OT security, and third-party integrators. Operators adopting the framework must assign four functional roles. In smaller teams, one person may hold several roles, subject to the separation-of-duties rule below.

| Role | Typical titles | Primary responsibility |
|---|---|---|
| **Verifier** | Critical facilities engineer, commissioning authority (CxA), controls technician | Performs verification checks, collects evidence, documents findings, and prepares verification records (CVR, PCVR, SRR). |
| **Operations Owner** | Facility manager, chief engineer, site operations manager | Owns day-to-day operating status, applies Gate 2 triggers through the computerized maintenance management system (CMMS), tracks open corrective actions, and initiates Gate 3 reviews. |
| **Risk Owner / Approver** | Director of critical facilities, VP of operations, designated IT/OT risk owner | Has sole authority to approve **Conditional Acceptance**, sign formal **Risk Acceptances**, and decide issues escalated at Gate 3. |
| **Specialist / Integrator** | BMS or electrical power monitoring system (EPMS) vendor, systems integrator, external OT security engineer | Provides product-specific evidence (firmware fingerprints, protocol inventories, access logs) and performs specialized perimeter checks defined by the operator. |

#### Decision authority matrix (RACI)

*R = Responsible (performs the work) · A = Accountable (final approval) · C = Consulted · I = Informed*

| Governance activity | Verifier | Operations Owner | Risk Owner / Approver | Specialist / Integrator |
|---|:---:|:---:|:---:|:---:|
| **Gate 1: Commissioning verification and acceptance** | R | A | I | C |
| **Gate 1: Conditional acceptance / risk acceptance** | R | C | A | I |
| **Gate 1: Rejection (keep out of service)** | R | A | I | I |
| **Gate 2: Standard post-change verification** | R | A | I | C |
| **Gate 2: Retrospective review of an emergency change** | R | A | C | C |
| **Gate 2: Invalidate the CVR (return to Gate 1)** | C | R | A | I |
| **Gate 3: Scheduled review and absorption audit** | R | A | I | C |
| **Gate 3: Escalated exception / absorption finding** | C | R | A | I |

#### Mandatory decision safeguards

1. **Separation of duties for risk acceptance.** Neither an external vendor or integrator nor the technician who performed an installation or modification may approve **Risk Acceptance** or **Conditional Acceptance** for that work. The approver must be organizationally independent of the work being accepted.
2. **Conditions on conditional acceptance.** Every **Conditional Acceptance** must specify a compensating measure and a firm remediation deadline (recommended default: 30–60 days). Missed deadlines are automatically escalated to the Risk Owner without waiting for the next Gate 3 review.
3. **Emergency change rule.** During an active incident threatening life safety or availability, restoration takes precedence over pre-change documentation. Any emergency BACS modification, controller replacement, or temporary override automatically requires a **retrospective Gate 2 PCVR within 5 business days** of incident closure.

---

## 5. The three lifecycle verification gates

Fillable verification record templates for each gate are provided in the `templates/` directory:

- **CVR-Gate1.md** — Commissioning Verification Record
- **PCVR-Gate2.md** — Post-Change Verification Record
- **SRR-Gate3.md** — Scheduled Review Record

### 5.1 Gate 1: Commissioning acceptance

**Question:** *What evidence does the operator need to accept a BACS component or subsystem into service?*

#### 5.1.1 Triggers

Gate 1 is triggered by any event that introduces a new or substantially modified BACS component into the operating environment:

- Installation of a new system
- New integration between existing systems
- Component replacement (like-for-like or upgrade)
- Granting new vendor or integrator access
- Connecting BACS to a new vendor cloud platform or remote monitoring service
- Migration from one supervisory platform to another
- Invalidation of a CVR at Gate 2 requiring recommissioning

#### 5.1.2 Verification requirements

Before a BACS component enters operational service, the operator must verify and document the following.

**A. Credential configuration**

| Check | Required evidence |
|---|---|
| All default credentials have been changed | Dated written confirmation identifying the person who made the change |
| Service and maintenance accounts are documented | Account inventory with purpose, owner, and expiration date |
| Remote access credentials, where applicable, are limited in scope and duration | Documented access scope and expiration date |
| Shared credentials have been removed or justified and documented | Written justification for any operationally necessary shared credentials |

**B. Protocol and communications security**

> **OT safety note:** Do not run intrusive active vulnerability scans on legacy BACS field controllers in production. Verify exposure through perimeter firewall rule audits, passive discovery, or external boundary checks performed by IT/OT specialists.

| Check | Required evidence |
|---|---|
| Communications protocols are identified and documented | Protocol inventory (BACnet, Modbus, SNMP version, OPC UA, proprietary protocols) |
| Unencrypted or unauthenticated protocols are identified and their risks accepted or mitigated | Risk acceptance record signed by the Risk Owner if such a protocol is used |
| Network segmentation is verified | Network diagram showing BACS segment boundaries, firewall rules, or VLAN configuration |
| Write access to field controllers is limited to named hosts | Device or gateway configuration showing permitted writers |
| Internet exposure is assessed | Perimeter or passive check results confirming no unintended internet-facing services |

**C. Baseline behavior documentation**

| Check | Required evidence |
|---|---|
| Normal operating parameters are defined | Documented setpoints, ranges, and alarm thresholds for each monitored parameter |
| Fail-safe / degraded-mode behavior is specified | Written specification describing how the component behaves if it loses connectivity to the supervisory system |
| Fail-safe behavior is verified through testing | Test report confirming behavior matches the specification |
| Dependencies are documented | Map showing what the component depends on and what depends on it |
| A known-good offline backup has been made | Archived controller logic, setpoints, and station configuration |
| The backup can be restored | Restore test record (to a spare controller or test environment), or written justification where no test environment exists |

**D. Supply chain verification**

| Check | Required evidence |
|---|---|
| Firmware version is documented and checked against the vendor's version | Firmware version record with the date of verification against vendor information |
| Known vulnerabilities are assessed against CISA ICS advisories | Advisory review record showing disposition (patched, mitigated, risk accepted) |
| Integrator or contractor access and activities are documented | Access log and integrator service report |
| Temporary commissioning accounts and tunnels are removed | Confirmation that all temporary access was closed before handover |
| The vendor or integrator contract supports verification | Contract clause references for access to session logs, notification of vulnerabilities, and the operator's right to audit remote access |

**E. Remote and cloud connectivity**

| Check | Required evidence |
|---|---|
| Every remote or cloud connection to BACS is identified | Connection inventory showing the provider, purpose, owner, direction of data flow, and whether the connection permits writes |
| Write or command capability through remote or cloud connections is disabled or approved | Configuration record; Risk Owner approval where write capability is retained |
| Access to vendor cloud platforms uses named accounts and multi-factor authentication | Account list and authentication settings for each platform |
| Data shared with vendor platforms is documented | Record of the data categories shared and the applicable contract terms |

#### 5.1.3 Gate deliverable

A **Commissioning Verification Record (CVR)** documenting:

- Component or subsystem identification (asset tag, CMMS ID, manufacturer, model, serial number)
- Assigned criticality (High / Medium / Low)
- Verification date
- Verifier's identity and qualifications
- Each verification check: performed (yes/no), result, and location of evidence
- Exceptions: any check not performed or not passed, with its compensating measure, firm remediation deadline, and residual risk owner
- Next scheduled review date (triggers Gate 3)

**Decision authority:** Under section 4.5, the **Verifier** performs verification (R) and the **Operations Owner** approves (A). **Conditional Acceptance** and **Risk Acceptance** require the **Risk Owner's** approval (A).

#### 5.1.4 Decision

| Outcome | Meaning |
|---|---|
| **Accept** | All checks passed, or risk was formally accepted for noncritical exceptions. Any risk acceptance requires the Risk Owner's signature. The component enters operational service. File the CVR. |
| **Conditionally accept** | Critical checks passed. Noncritical exceptions are documented with compensating measures and firm remediation deadlines (30–60 days). The component enters service with actions open. File the CVR with its conditions. *Requires the Risk Owner's signature.* |
| **Reject** | One or more critical checks failed. The component remains out of service until the failures are corrected and the checks repeated successfully. |

---

### 5.2 Gate 2: Post-change verification

**Question:** *After a change, does the existing Commissioning Verification Record still justify operational acceptance?*

#### 5.2.1 Triggers

Gate 2 is triggered by any event that could alter the conditions under which a BACS component was originally verified:

- Vendor- or operator-initiated software or firmware update
- Configuration change (setpoints, alarm thresholds, communications parameters)
- Network topology change affecting the BACS segment
- Vendor or third-party maintenance visit
- Integration of a new component into an existing subsystem
- Application of a security patch
- Departure or role change of staff, vendor technicians, or integrators holding BACS credentials
- Change of vendor or integrator, or a change to a vendor cloud service's terms or features
- Change in facility use or criticality (e.g., increased density, new tenant)
- Emergency modification, controller replacement, or temporary override during an active incident (requires a retrospective PCVR within 5 business days under section 4.5)

#### 5.2.2 Verification requirements

After a change, the operator must assess and document the following.

**A. Change impact assessment**

| Check | Required evidence |
|---|---|
| The change is documented (what, when, by whom, why, and who authorized it) | Change entry in the work order or CMMS |
| The scope of the change is assessed against the original CVR | Written assessment identifying the affected CVR sections |
| Vendor or third-party access is reviewed and closed | Access review record documenting credential revocation or renewal and review of session logs |

**B. Targeted reverification**

Only the CVR sections affected by the change require reverification. The operator determines the scope from the change impact assessment.

| Change type | Minimum reverification |
|---|---|
| Software or firmware update | Protocol security, baseline behavior, fail-safe behavior, review of known vulnerabilities, backup update |
| Configuration change | Baseline behavior, alarm thresholds, dependencies |
| Network change | Network segmentation, internet exposure, communications protocols, remote and cloud connections |
| Vendor maintenance visit | Credential review, access closure, any components worked on |
| New integration | Complete Gate 1 for the new component and update dependency maps for existing components |
| Security patch | Protocol security, baseline behavior, review of known vulnerabilities |
| Personnel change | Credential revocation, account inventory review, shared credential rotation |
| Vendor or cloud service change | Remote and cloud connectivity (Gate 1, section E), contract terms, credential review |

**C. Regression and operational absorption checks**

| Check | Required evidence |
|---|---|
| Confirm existing functionality is unaffected | Record of post-change spot checks of key operating parameters |
| Verify alarm and supervisory system integrity | Confirmation that alerting paths remain functional |
| Reconfirm fail-safe behavior if the change could affect it | Retest report or engineering justification showing that fail-safe behavior is unaffected |
| **Operational absorption check:** No temporary override, bypassed interlock, or silenced alarm remains in effect after the work | Written confirmation that all temporary measures have been removed |
| Update the offline configuration backup | Updated backup if logic, firmware, or setpoints changed |

#### 5.2.3 Gate deliverable

A **Post-Change Verification Record (PCVR)** documenting:

- Reference to the original CVR
- Change details (what, when, by whom, and who authorized it)
- Change mode (standard planned change / retrospective emergency review)
- Change impact assessment
- Reverification results for the affected CVR sections
- Results of regression and operational absorption checks
- Updated CVR sections if the change materially alters the verification baseline
- New verification expiration date if different from the original CVR

**Decision authority:** Under section 4.5, the **Verifier** performs verification (R) and the **Operations Owner** approves (A). **Invalidating the CVR** (return to Gate 1) requires the **Risk Owner's** approval (A).

#### 5.2.4 Decision

| Outcome | Meaning |
|---|---|
| **CVR retained** | The change does not materially alter the verification baseline. File the PCVR as a supplement to the original CVR. |
| **CVR updated** | The change alters the verification baseline. Update the affected CVR sections and file the PCVR with those sections. |
| **CVR invalidated** | The change fundamentally alters the system. The original CVR no longer justifies acceptance. The component returns to Gate 1 for recommissioning. *Requires the Risk Owner's approval.* |

---

### 5.3 Gate 3: Scheduled review

**Question:** *When evidence ages or operational exceptions persist, who conducts the review, when does it take place, and how are issues escalated?*

#### 5.3.1 Triggers

Gate 3 has both time-based and condition-based triggers.

**Time-based triggers**

- The age of the CVR exceeds the defined review interval. The following are suggested starting points. Operators must adjust them to the facility's risk profile.
  - **High-criticality BACS** (cooling, power distribution): 90-day review cycle
  - **Medium-criticality BACS** (environmental monitoring, BMS supervision): 180-day review cycle
  - **Low-criticality BACS** (noncritical environmental sensors, lighting controls): 365-day review cycle

**Condition-based triggers**

- Publication of a CISA ICS advisory affecting a deployed BACS product
- Vendor announcement of end of life or end of support
- Accumulation of unresolved Gate 1 or Gate 2 exceptions
- Anomaly detection alert, where anomaly monitoring is in place
- Change in facility risk profile (new tenant, increased density, regulatory change)
- Post-incident review identifying BACS governance as a contributing factor

#### 5.3.2 Review requirements

**A. Review of whether evidence is current**

| Check | Required evidence |
|---|---|
| The CVR is current, with no unrecorded changes | Operator attestation or cross-check against CMMS work orders |
| Credentials have been rotated in accordance with policy, and accounts of departed personnel are removed | Credential rotation record; account inventory compared with current staff and vendor lists |
| Firmware and software versions have been assessed for currency | Comparison of installed versions with vendor-supported versions and review of recent CISA ICS advisories |
| Network exposure has been reassessed | Updated perimeter or passive check results, or firewall audit results |
| Remote and cloud connections are unchanged or reverified | Connection inventory compared with the CVR (Gate 1, section E) |
| Dependencies are still accurately documented | Record of dependency map review and confirmation that the offline backup is accurate |
| The backup can still be restored (high-criticality components, at least annually) | Restore test record or written justification |

**B. Exception review**

> **Escalation rule:** Any exception remaining open beyond **two consecutive review cycles** must be escalated to the Risk Owner for formal resolution or management-level risk acceptance.

| Check | Required evidence |
|---|---|
| Review open Gate 1 or Gate 2 exceptions | Updated status of each exception: resolved, still open (reaccepted), or escalated |
| Confirm risk acceptance decisions remain valid | Revalidation by the responsible party or escalation |
| Review conditional acceptances | Conditions met (close) or still open (reaccept or escalate) |

**C. Operational absorption audit**

Alarm management standards (ANSI/ISA-18.2, IEC 62682) already provide for audits of shelved and suppressed alarms, and ongoing commissioning (ASHRAE Guideline 0.2) checks setpoints and sensor calibration. This audit combines these checks within a governance gate and treats undocumented drift as a verification failure rather than a maintenance item. Its purpose is to detect whether the system has drifted outside its verified envelope without visible failures.

**C1. Alarm suppression and override audit**

| Check | Required evidence |
|---|---|
| Alarm suppression audit: Are any alarms suppressed, shelved, acknowledged and ignored, or automatically cleared? | Alarm management report quantifying suppressed or ignored alarms during the review period |
| Setpoint drift review: Have operating setpoints changed from the commissioning baseline without a Gate 2 record? | Comparison of current setpoints with the CVR baseline, flagging every undocumented deviation |
| Override review: Have manual overrides remained in place beyond the period covered by their documented justification? | Override inventory showing justification status and expiration date |

**C2. Independent sensor integrity spot check**

Compare BMS or DCIM readings with an independent calibrated handheld instrument or a physical gauge or indicator.

| Check | Required evidence |
|---|---|
| Temperature sensor spot check | BMS reading, independent measurement, difference, and within tolerance (yes/no) |
| Humidity sensor spot check, where applicable | BMS reading, independent measurement, difference, and within tolerance (yes/no) |
| Electrical meter spot check, where applicable | BMS/EPMS reading, independent measurement, difference, and within tolerance (yes/no) |

#### 5.3.3 Gate deliverable

A **Scheduled Review Record (SRR)** documenting:

- CVR(s) reviewed
- IDs of associated PCVRs since the last review
- Review date and reviewer's identity
- Assessment of evidence currency: each item marked current, outdated, or unknown
- Exception status: each open exception marked resolved, reaccepted, or escalated, with the number of consecutive cycles
- Operational absorption findings: suppressed alarms, sensor discrepancies, setpoint drift, overrides
- Overall assessment of the verification envelope
- Next review date

**Decision authority:** Under section 4.5, the **Verifier** conducts the review (R) and the **Operations Owner** approves (A). **Escalated exceptions** and **absorption findings** requiring resolution go to the **Risk Owner** (A).

#### 5.3.4 Overall assessment

| Outcome | Meaning |
|---|---|
| **Envelope intact** | Evidence is current, open exceptions remain within approved limits, and the review found no operational absorption. Continue the scheduled Gate 3 review cycle. |
| **Remediation required** | The review identified minor drift, outdated records, or undocumented changes. Initiate corrective action or a retrospective Gate 2 PCVR. |
| **Escalation / recommissioning required** | The review identified significant absorption, a failed sensor integrity check, an unverifiable CVR section, or an exception open beyond two consecutive review cycles. Escalate to the Risk Owner (A), return to Gate 1, or both. |

#### 5.3.5 Escalation criteria

The operator must define escalation thresholds. Suggested starting points follow.

| Condition | Suggested escalation |
|---|---|
| A CVR section cannot be reverified because evidence is unavailable or the system is inaccessible | Escalate to facilities management and schedule recommissioning (Gate 1) |
| An exception remains open beyond two consecutive review cycles | Escalate to the Risk Owner and require resolution or formal management-level risk acceptance |
| A sensor integrity spot check fails because the reading does not reflect physical conditions | Investigate immediately and suspend operational decisions based on the affected sensor |
| Alarm suppression exceeds the defined threshold | Escalate to facilities management and audit alarm management practices |
| Setpoint drift is detected without a Gate 2 record | Treat as an unrecorded change and initiate a retrospective Gate 2 PCVR |
| An undocumented remote or cloud connection is found | Treat as an unrecorded change, restrict the connection pending review, and initiate a retrospective Gate 2 PCVR |
| A vendor product reaches end of life without a migration plan | Escalate to procurement or capital planning and document compensating measures |

---

## 6. Implementation guide

### 6.1 Start small

The framework is designed for incremental adoption. The recommended starting sequence is:

1. **Assign roles.** Map the four governance roles (section 4.5) to specific people or positions. In smaller teams, one person may hold several roles, but the Risk Owner / Approver must be organizationally independent of the Verifier for the same work.
2. **Build an inventory.** Identify all BACS components and all remote and cloud connections at one facility. Classify each component by criticality (high, medium, or low).
3. **Pilot Gate 1.** Select 3–5 high-criticality components. Perform commissioning verification using the CVR template (`templates/CVR-Gate1.md`). Document what works, what does not, and what is missing.
4. **Establish the Gate 3 review cycle.** Set a 90-day cycle for the pilot components. Conduct the first scheduled review using the SRR template (`templates/SRR-Gate3.md`). The operational absorption audit will likely reveal discrepancies. That is its purpose.
5. **Expand.** Once the pilot stabilizes, extend it to the remaining high-criticality components. Add Gate 2 triggers to the change management and personnel processes using the PCVR template (`templates/PCVR-Gate2.md`).
6. **Scale up.** Extend the framework to medium- and low-criticality components at appropriate review intervals.

### 6.2 Integration with existing systems

| Existing system | Integration point |
|---|---|
| CMMS / work order system | Link Gate 2 triggers to work order closure. Attach CVRs, PCVRs, and SRRs to work orders. Schedule Gate 3 as recurring preventive maintenance. |
| Alarm management platform | Use alarm management reports for the Gate 3 alarm suppression audit. |
| Change management process | Include Gate 2 in the change approval workflow. Emergency changes trigger a retrospective PCVR. |
| Vendor management and procurement | Link Gate 1 supply chain checks and Gate 2 vendor access reviews to the process for granting vendor access. Include the contract terms of Gate 1, section D, in new and renewed service contracts. |
| Human resources and contractor offboarding | Notify the Operations Owner when staff or contractors with BACS credentials leave or change roles, triggering Gate 2. |
| Incident management | Post-incident review triggers a condition-based Gate 3 review. |

### 6.3 Recordkeeping

Verification records (CVRs, PCVRs, and SRRs) must be:

- **Dated.** Record the date verification was performed.
- **Attributable.** Identify the person who performed verification and their qualifications or role.
- **Stored** in a searchable, auditable system (CMMS, document management system, or dedicated governance, risk, and compliance platform).
- **Retained** for the component's operational life plus any regulatory retention period.
- **Cross-referenced.** The CVR, PCVR, and SRR for a given component must reference one another by ID (CVR-YYYY-NNN, PCVR-YYYY-NNN, SRR-YYYY-NNN).
- **Protected.** Verification records describe vulnerabilities, exposures, and dependencies. Restrict access to them accordingly.

---

## 7. Relationship to existing standards

| Standard / guidance | Relationship to this framework |
|---|---|
| **NIST SP 800-82r4 (initial public draft)** | The draft provides OT security guidance and controls and, for the first time, covers BACS among OT sectors. This framework provides an operator-level verification model that turns such controls into auditable operating practices. The mapping will be reviewed when the final version is published. |
| **NIST CSF 2.0** | This framework puts the *Govern* (GV) function into practice for BACS, particularly GV.OC (Organizational Context), GV.RM (Risk Management Strategy), and GV.SC (Cybersecurity Supply Chain Risk Management). |
| **IEC 62443** | IEC 62443 defines the industrial automation security lifecycle. This framework provides building-specific verification procedures aligned with the lifecycle phases of IEC 62443-2-1 (security management system). |
| **ASHRAE Guideline 0 / Standard 202 / Guideline 0.2** | ASHRAE addresses functional and ongoing commissioning: Does the system operate as designed, and does it continue to? This framework adds cyber-physical verification: Is the system governed as required? The activities complement each other and should be conducted together. |
| **ANSI/ISA-18.2 / IEC 62682** | These standards define alarm management practices, including monitoring and auditing of shelved and suppressed alarms. The Gate 3 absorption audit uses these practices as inputs and adds governance consequences (Gate 2 records, escalation). |
| **Schneider Electric WP216** | Vendor-authored lifecycle guidance describing what operators should expect from vendors and user best practices for each phase of a site's lifecycle. This framework adds an independent, multi-vendor verification model with verification records and decision authority. |
| **OCP OTS v2.2 / OT Security Working Group** | OTS provides OT security monitoring and logging guidance, and the OCP OT Security Working Group consolidates the security requirements of large operators for physical-infrastructure equipment vendors. Both are written primarily for large operators and equipment vendors. This framework addresses governance for enterprise facility operators. |
| **Companion threat model [10]** | Models attack pathways P1–P5 against data-center FM systems with safeguards S1–S5 and verification checks, and proposes requirement modules M-C, M-E, and M-R. Appendix A maps them to the gates. |

---

## 8. Known limitations and open questions

This document is version 0.1.3. The following limitations and open questions call for community input:

1. **Formal external validation across multiple sites is still needed.** The three gates and verification checks are based on operating practices in enterprise critical facilities. The unified framework has yet to undergo structured external field trials across multiple sites. Community pilots are encouraged to assess operator workload, review intervals, and absorption detection thresholds.
2. **The proposed review intervals have yet to be validated.** The 90-, 180-, and 365-day cycles are starting points based on operational judgment. Field trials will be needed to determine optimal intervals.
3. **Operational absorption detection is an emerging practice.** The Gate 3 absorption audit (section 5.3.2.C) is the least tested element of this framework. It builds on alarm management and ongoing commissioning practices, but how to detect systematically that a BACS has absorbed a failure and is operating outside its verified envelope without raising an alert remains a research question.
4. **Operators set the thresholds.** The framework deliberately leaves pass/fail thresholds to operators because facility risk profiles, regulatory environments, and organizational risk tolerances vary. Future versions may propose reference thresholds by facility type.
5. **Coverage of cloud-connected platforms is preliminary.** Gate 1, section E, sets minimum checks. Shared-responsibility arrangements between operators and vendor cloud platforms need further work.
6. **Metadata and tooling requirements remain undefined.** What BACS metadata is needed to support automated verification checks? How should verification status be integrated with existing building metadata schemas such as Brick and Project Haystack? These remain open research questions.
7. **Multi-site governance is outside the present scope.** Organizations managing BACS across dozens or hundreds of sites face governance challenges, including consistency, centralized oversight, and resource allocation, that this single-site framework does not address.
8. **Governance role assignments depend on the organization.** The four-role model (section 4.5) reflects common enterprise facilities management structures. Organizations with different reporting structures must map the functional responsibilities to their own structure while preserving separation of duties.

---

## 9. Contributing

This framework is released under CC BY 4.0 to encourage adoption, adaptation, and contributions. A **60-day comment period** begins on the initial publication date.

Feedback is welcome on the following questions:

- **Completeness:** Are verification requirements missing from any gate?
- **Feasibility:** Can enterprise facilities operations teams perform these checks without dedicated OT security staff?
- **Governance roles:** Does the four-role model (section 4.5) fit your organization's structure? What adjustments are needed?
- **Integration:** How well do the gates fit into your existing change management and work order processes?
- **Templates:** Are the fillable verification record templates (CVR, PCVR, SRR) practical for field use?
- **Gaps:** Which facility types, BACS configurations, or operating scenarios does this framework inadequately address?

Submit feedback through https://github.com/marc23321/bacs-lifecycle-verification-framework/issues using the templates provided.

---

## Appendix A. Crosswalk to the companion threat model

The companion article [10] uses a two-layer model of FM systems: the field-and-control layer (L1: plant controllers and sensors) and the supervisory-and-integration layer (L2: BMS, power monitoring, DCIM, gateways, and engineering workstations). In this framework, both layers fall under BACS (Section 2.1). The table maps the article's safeguards and requirement modules to the gates.

| Companion article | Framework |
|---|---|
| **S1** Remove internet exposure; replace default credentials; patch known exploited vulnerabilities (pathway P1) | Gate 1 A (credentials), B (internet exposure), D (vulnerability review); Gate 3 A (exposure reassessed) |
| **S2** Brokered, time-limited, monitored vendor access with individual accounts (P2) | Gate 1 A (remote credentials), D (integrator access, contract terms), E (remote and cloud connectivity); Gate 2 A (vendor access closed) |
| **S3** Zone-and-conduit separation between enterprise IT and FM; separate FM identities (P3) | Gate 1 B (segmentation); Gate 2 B (network change); Gate 3 A (exposure reassessed) |
| **S4** Restrict writes to named hosts; enable authentication where supported; protection independent of the network (P4) | Gate 1 B (protocol security, write access), C (fail-safe behavior verified) |
| **S5** Isolate and harden server management; review DCIM–server-management integrations (P5) | Out of scope except where integrated with BACS (Section 2.2); where integrated, Gate 1 B and E |
| **M-C** Criticality module | Criticality classification at Gate 1 (CVR) and review intervals at Gate 3 |
| **M-E** Exposure module (remote or third-party administration) | Gate 1 triggers (new vendor access, new cloud connection) and sections A, D, and E |
| **M-R** Consequence module (failover and shared failure points) | Gate 1 C (dependencies, fail-safe behavior); Gate 3 A (dependency review) |

---

## References

1. NIST. *Guide to Operational Technology (OT) Security.* SP 800-82 Revision 4, Initial Public Draft. September 2026.
2. NIST. *Cybersecurity Framework 2.0.* February 2024.
3. IEC. *IEC 62443: Industrial Communication Networks — Network and System Security.* Multiple parts.
4. ASHRAE. *Guideline 0-2019: The Commissioning Process.* 2019.
5. ASHRAE. *Standard 202-2018: Commissioning Process for Buildings and Systems.* 2018.
6. Donovan, P., Hargraves, K., Torres Arango, M.A. “Cybersecurity Guidance for Data Center Power and Cooling Infrastructure Systems.” Schneider Electric White Paper 216, v2.1. 2026.
7. Mezu, I., Wong, E., Diefenbach, M., et al. (Eds.). “Operational Technology Security (OTS): Monitoring and Logging.” Open Compute Project White Paper, v2. 2022.
8. Uptime Institute. *Annual Outage Analysis 2025.* 2025.
9. Uptime Institute. *Annual Outage Analysis 2026.* 2026.
10. Elendu, M. "Data-Center Facility-Management Systems in Times of Peace and War: Resilience and Protection." Manuscript under review, 2026.
11. Vaughan, D. *The Challenger Launch Decision: Risky Technology, Culture, and Deviance at NASA.* University of Chicago Press, 1996.
12. Dekker, S. *Drift into Failure: From Hunting Broken Components to Understanding Complex Systems.* Ashgate, 2011.
13. ISA. *ANSI/ISA-18.2-2016: Management of Alarm Systems for the Process Industries.* 2016.
14. IEC. *IEC 62682:2022: Management of Alarm Systems for the Process Industries.* Edition 2.0. December 2022.
15. ASHRAE. *Guideline 0.2-2015: Commissioning Process for Existing Systems and Assemblies.* 2015.

---

*Version history:*

- v0.1.3 (December 2026) — Qualified claims about existing guidance and named the alarm management and ongoing commissioning practices the absorption audit builds on. Corrected the descriptions of WP216 and the OCP initiatives and marked NIST SP 800-82r4 as a draft. Set scope by operator capability rather than size. Added remote and cloud connectivity and physical access to BACS equipment to scope, with Gate 1 section E. Added restore testing, vendor contract terms, and personnel changes as a Gate 2 trigger. Grounded operational absorption in prior work. Added the crosswalk to the companion threat model (Appendix A).
- v0.1.2 (December 2026) — Added citation metadata, ORCID, and the Zenodo DOI.
- v0.1.1 (December 2026) — Added governance roles, the decision authority matrix (RACI), and mandatory decision safeguards (section 4.5). Added fillable verification record templates. Strengthened Gate 1 supply chain checks, the Gate 2 operational absorption check, and the Gate 3 sensor integrity spot check. Added the emergency change rule and retrospective PCVR requirement. Added issue templates for request-for-comments (RFC) feedback and pilot reports.
- v0.1 (December 2026) — First public draft for community review.
