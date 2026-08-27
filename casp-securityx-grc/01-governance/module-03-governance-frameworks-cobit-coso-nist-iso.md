# Governance Frameworks — COSO, COBIT, NIST CSF & ISO 🏛️

> **What you'll learn:** how the major governance, control, and risk frameworks (COSO, COBIT 2019, NIST CSF 2.0, ISO/IEC 27001 & 27014) differ, how to pick and tailor one, and how to map controls between them.
> **Prerequisites:** the earlier governance modules.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Governance, Risk & Compliance (CAS-005 Domain 1.0) | 1.1 | Module 03 — Governance Frameworks (COSO, COBIT, NIST CSF, ISO) | Capstone |

---

> 📺 **Watch — top video on this topic:** [![YouTube](https://img.shields.io/badge/▶_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=SOoyI2XLQfs) [Webcast: NIST Cybersecurity Framework v2.0 Explained](https://www.youtube.com/watch?v=SOoyI2XLQfs)

---

## 1. In Plain English 🗣️

Imagine you're opening a restaurant. You *could* invent your own rules for hygiene, cooking temperatures, staff training, and fire safety from scratch. But that would be slow, error-prone, and no health inspector would trust it. Instead, you adopt an established set of best practices that thousands of restaurants already follow. You save time, you avoid obvious mistakes, and outsiders can trust you because they recognize the standard you're using.

A **governance framework** is exactly that, but for how an organization directs and controls itself — especially its technology and security. It's a pre-packaged, expert-vetted structure that answers questions like: *Who decides our security priorities? How do we know our controls actually work? How do we prove it to auditors, customers, and regulators?*

This module walks through the four framework families that dominate the field:

- **COSO** — the granddaddy of *internal control* and *enterprise risk*, born in the accounting/audit world.
- **COBIT 2019** — the framework for *governing and managing enterprise IT*, from ISACA.
- **NIST Cybersecurity Framework (CSF) 2.0** — a flexible, outcome-based framework for *managing cybersecurity risk*, from the U.S. government but used worldwide.
- **ISO/IEC 27001 & 27014** — the international *standard* you can be formally **certified** against for information security management (27001) and its governance companion (27014).

By the end you'll be able to tell them apart, explain why an organization would run several at once, and map one framework's requirements onto another's — a skill the CAS-005 exam expects at the capstone level.

---

## 2. Core Concepts 📚

Before the frameworks, three definitions that people constantly blur together.

> **Governance** = *direction*. The board and senior leaders set objectives, decide risk appetite, and hold management accountable. (Think: the steering wheel and the driver deciding the destination.)
> **Management** = *execution*. Managers plan, build, run, and monitor to hit the objectives leadership set. (Think: the engine and the mechanics.)
> **Control** = a *safeguard*. A policy, process, or technical measure that reduces the chance or impact of something going wrong (e.g., "require MFA").

With those in hand:

### The three *types* of framework

- **Governance framework** — defines *who has authority, how decisions get made, and how accountability flows*. Focuses on direction and oversight. (COBIT and ISO/IEC 27014 lean here.)
- **Control framework** — a *catalog of safeguards* and how to implement/assess them. Focuses on the specific mechanisms. (COSO Internal Control, NIST SP 800-53, CIS Controls, and the Annex A controls of ISO/IEC 27001 lean here.)
- **Risk framework** — a *process for identifying, analyzing, treating, and monitoring risk*. Focuses on decision-making under uncertainty. (COSO ERM, NIST Risk Management Framework, and ISO 31000 lean here.)

> **Key insight:** these categories overlap. NIST CSF, for example, is fundamentally a *risk*-oriented framework whose outcomes are grouped like *controls* and whose new **Govern** function adds *governance*. Frameworks are tools, not rigid boxes.

### COSO — Internal Control & Enterprise Risk Management (ERM)

**COSO** = the *Committee of Sponsoring Organizations of the Treadway Commission*, a private-sector group formed by accounting and auditing bodies. It publishes two flagship frameworks.

**COSO Internal Control–Integrated Framework** organizes internal control into **five components** (a classic memory target): **Control Environment** (the org's integrity, ethics, and "tone at the top"), **Risk Assessment**, **Control Activities** (the actual safeguards), **Information & Communication**, and **Monitoring Activities**. It's the reference model auditors use to judge financial-reporting controls — and it's what U.S. public companies lean on to satisfy **SOX** (the Sarbanes-Oxley Act, a law requiring accurate financial reporting and internal-control attestation).

**COSO ERM (Enterprise Risk Management–Integrated Framework)** widens the lens from "controls over financial reporting" to *risk across the whole enterprise*, tying risk management to strategy and performance. It's principle-based rather than a checklist.

> **Term:** *Internal control* = the processes that give reasonable assurance about the reliability of reporting, effectiveness of operations, and compliance with laws.

### COBIT 2019 — Governance & Management of Enterprise IT

**COBIT** = *Control Objectives for Information and Related Technologies*, from **ISACA**. COBIT 2019 is a framework for the **governance and management of enterprise information and technology (EGIT)**. Its central idea is to keep governance and management *distinct*:

- **Governance objectives** live in a single domain: **EDM** — *Evaluate, Direct, Monitor* (what the board does).
- **Management objectives** live in four domains: **APO** (Align, Plan, Organize), **BAI** (Build, Acquire, Implement), **DSS** (Deliver, Service, Support), and **MEA** (Monitor, Evaluate, Assess).

Together these hold **40 governance and management objectives**, each supported by **components** (processes, organizational structures, information flows, skills, culture, policies, etc.).

A signature feature of COBIT 2019 is **design factors** — inputs such as the enterprise's strategy, goals, risk profile, threat landscape, compliance requirements, IT sourcing model, and size. You feed these into a **design workflow** to *tailor* a governance system rather than adopting COBIT wholesale. COBIT 2019 is built to *govern the IT that runs the business*, sitting above operational frameworks like ITIL.

### NIST Cybersecurity Framework (CSF) 2.0

The **NIST CSF** comes from the U.S. **National Institute of Standards and Technology**. It's **voluntary, outcome-based, and technology-neutral** — it tells you *what* to achieve, not *which product* to buy. Version **2.0 (released 2024)** made two headline changes: it broadened scope beyond critical infrastructure to *all* organizations, and it **added a sixth function, Govern**. The functions are now:

- **Govern (GV)** — establish and monitor the organization's cybersecurity risk-management strategy, expectations, roles, and policy. *(New in 2.0; it wraps around the other five.)*
- **Identify (ID)** — understand assets, risks, and business context.
- **Protect (PR)** — put safeguards in place (access control, training, data security).
- **Detect (DE)** — spot events and anomalies.
- **Respond (RS)** — act on detected incidents.
- **Recover (RC)** — restore capabilities after an incident.

Below the functions sit **Categories** and **Subcategories** — increasingly specific outcome statements. Two more concepts:

- **Tiers (1–4: Partial → Risk Informed → Repeatable → Adaptive)** describe how *rigorous and integrated* your risk management is. They are **not** a maturity score to "max out"; they describe posture.
- **Profiles** — a **Current Profile** ("where we are") and a **Target Profile** ("where we want to be"). The gap between them becomes your action plan.

> **Why this matters:** CSF's Profiles + Tiers make it the natural *lingua franca* for describing security posture to executives and for benchmarking against peers.

### ISO/IEC 27001 & ISO/IEC 27014

**ISO/IEC 27001** is the international **standard for an Information Security Management System (ISMS)** — a systematic, risk-based *management system* for protecting information. Unlike the others, an organization can be formally **audited and certified** against 27001 by an accredited body, producing a certificate customers recognize globally. It requires a documented ISMS, risk assessment and treatment, and a set of controls (catalogued in its **Annex A**; the detailed guidance lives in the companion **ISO/IEC 27002**).

**ISO/IEC 27014** is the standard for the **governance of information security** — it gives the *board and executives* principles and processes to direct and oversee security, complementing 27001's management-system focus. (Think: 27014 is the governance layer sitting above the 27001 ISMS.)

> **Term:** *Certification* = an independent third party attests that you meet a standard. NIST CSF and COBIT have no equivalent formal certificate for the *organization*; ISO/IEC 27001 does.

### Comparison at a glance

| Framework | Origin | Primary focus | Type | Certifiable? | Best for |
|-----------|--------|---------------|------|--------------|----------|
| COSO Internal Control | COSO (US) | Internal control over reporting/ops | Control | No (supports SOX audits) | Financial-reporting controls, SOX |
| COSO ERM | COSO (US) | Enterprise-wide risk vs. strategy | Risk | No | Board-level risk oversight |
| COBIT 2019 | ISACA | Governance & management of enterprise IT | Governance (+mgmt) | No (personal certs exist) | Aligning IT with business goals |
| NIST CSF 2.0 | NIST (US) | Cybersecurity risk outcomes | Risk / hybrid | No | Flexible, outcome-based cyber posture |
| ISO/IEC 27001 | ISO/IEC (intl.) | Information Security Mgmt System | Control + mgmt | **Yes** | Global trust, certification |
| ISO/IEC 27014 | ISO/IEC (intl.) | Governance of information security | Governance | No | Board oversight of security |

> **Regulatory vs. voluntary:** *Voluntary* frameworks (NIST CSF, COBIT, ISO 27001) are chosen freely — though a contract or regulator may *mandate* one. *Regulatory* obligations (SOX, HIPAA, PCI DSS as a contractual mandate, GDPR) are imposed by law or industry and carry penalties. Organizations often adopt a voluntary framework precisely to *demonstrate* they meet regulatory expectations.

---

## 3. How It Works (Step by Step) ⚙️

Selecting and adopting a framework is itself a governance activity. A defensible sequence:

1. **Establish context & drivers.** Why now? Regulatory pressure, a customer demanding ISO 27001, a breach, board concern? Capture the *design factors*: sector, size, risk appetite, compliance obligations, IT sourcing model.
2. **Inventory obligations.** List every law, contract, and standard you must satisfy (SOX, HIPAA, PCI DSS, GDPR). These constrain the choice.
3. **Shortlist candidate frameworks** against those drivers using the comparison table. Need a *certificate* customers recognize? ISO 27001. Need board-to-IT alignment? COBIT. Need flexible cyber outcomes? NIST CSF.
4. **Decide primary + supporting frameworks.** Real programs *layer* them — e.g., NIST CSF as the operating model, ISO 27001 for certification, COBIT for IT governance, COSO for financial-control mapping.
5. **Tailor, don't copy.** Scope the ISMS, select applicable controls, set NIST CSF Target Profile and Tier. Drop what doesn't apply; document *why* (an ISO 27001 **Statement of Applicability** does exactly this).
6. **Assess current state (gap analysis).** Build the NIST CSF Current Profile; score COBIT objectives; test COSO components. The gap is your roadmap.
7. **Implement & assign ownership.** Map each outcome to an owner, a control, and evidence.
8. **Monitor, measure, improve.** Metrics, internal audit, management review — the "Monitor" of EDM, the "Recover/Govern" loop of CSF, the ISMS continual-improvement cycle.

```mermaid
flowchart TD
    A[Establish context & drivers] --> B[Inventory legal/contractual obligations]
    B --> C[Shortlist frameworks vs. drivers]
    C --> D{Certification needed?}
    D -->|Yes| E[ISO/IEC 27001 as primary]
    D -->|No| F[NIST CSF / COBIT as primary]
    E --> G[Tailor: scope, controls, Statement of Applicability]
    F --> G
    G --> H[Gap analysis: Current vs Target]
    H --> I[Implement controls & assign owners]
    I --> J[Monitor, measure, internal audit]
    J --> K{Gaps remain?}
    K -->|Yes| H
    K -->|No| L[Report to board / maintain & improve]
    L --> J
```

---

## 4. Real-World Examples 🌍

- **A SaaS startup selling to enterprises.** Its buyers' procurement teams demand proof of security. It pursues **ISO/IEC 27001 certification** because the certificate is instantly recognized worldwide, and quietly maps its ISMS to **NIST CSF 2.0** so it can answer U.S. customer questionnaires in the same language.

- **A U.S. publicly traded manufacturer.** It *must* satisfy **SOX**, so it uses **COSO Internal Control** as the reference for financial-reporting controls, layers **COSO ERM** for board risk oversight, and runs **COBIT 2019** to govern the ERP and IT systems those financial controls depend on.

- **A hospital network.** Bound by **HIPAA** (a regulatory obligation), it adopts **NIST CSF 2.0** as its flexible operating framework and uses a published **crosswalk** to show auditors how each CSF outcome satisfies specific HIPAA Security Rule requirements — one program, two audiences.

- **A government contractor.** Adopts **NIST CSF** for strategy and reports posture to leadership using **Tiers and Profiles**, while implementing the detailed safeguards from **NIST SP 800-53** underneath.

---

## 5. Tools of the Trade 🧰

**NIST CSF 2.0 Reference & Informative References (OLIR).** The official framework document plus NIST's **OLIR (Online Informative References)** program, which publishes machine-readable *mappings* from CSF Subcategories to other standards (e.g., 800-53, ISO 27001).
- *Usage:* download the CSF 2.0 Core (spreadsheet/JSON) and an OLIR mapping to auto-populate a crosswalk: "GV.OC-01 → ISO 27001 clause X → 800-53 control Y."

**Secure Controls Framework (SCF).** A free "meta-framework" that maps a single set of controls to 100+ authorities (NIST, ISO, PCI, GDPR, HIPAA).
- *Usage:* filter the SCF workbook to your in-scope authorities; implement each SCF control *once* and satisfy every mapped framework at the same time.

**ISO/IEC 27001 toolkit — Statement of Applicability (SoA) & Risk Treatment Plan.** Templates (from ISO or GRC vendors) that document which Annex A controls apply and why.
- *Usage:* one row per control — *Applicable? / Justification / Implementation status / Evidence link*. This document is what a certification auditor opens first.

**COBIT 2019 Design Guide & Toolkit (ISACA).** Spreadsheet-based toolkit that turns *design factors* into a tailored governance system.
- *Usage:* score each design factor (strategy, risk profile, threat landscape), and the toolkit highlights which of the 40 objectives to prioritize.

**GRC platforms (e.g., Archer, ServiceNow GRC, OneTrust, Vanta, Drata).** Software that stores controls, evidence, and mappings and automates assessments.
- *Usage:* import a framework's control set, link evidence, and run a gap assessment; many auto-map controls across frameworks so one piece of evidence answers several.

> **Note:** name-drop tools carefully on the exam — CAS-005 tests *concepts* (crosswalking, SoA, Profiles), not vendor products.

---

## 6. Hands-On / Practice 🧪

**Capstone exercise — Build a mini NIST CSF 2.0 Profile *and* crosswalk it to ISO/IEC 27001.**

*Scenario:* You're the new security lead at a 60-person fintech. The board wants a one-page posture view, and a key customer wants ISO 27001 alignment. Do both in one artifact.

**Step 1 — Pick 5 outcomes** across CSF functions (use generic outcome statements; don't invent exact IDs you're unsure of):
1. *Govern* — cybersecurity roles and responsibilities are established.
2. *Identify* — hardware/software assets are inventoried.
3. *Protect* — MFA enforced on all remote and admin access.
4. *Detect* — logs are collected and monitored for anomalies.
5. *Respond* — an incident response plan exists and is tested.

**Step 2 — Score Current vs. Target** and pick an overall **Tier**.

**Step 3 — Crosswalk** each outcome to the *concept* it maps to in ISO/IEC 27001 (e.g., access control, asset management, logging, incident management). Use an OLIR/SCF mapping to confirm.

**Deliverable skeleton (fill this in):**

| # | CSF Function | Outcome (plain English) | Current (0–4) | Target (0–4) | Gap action | ISO 27001 concept it maps to |
|---|--------------|-------------------------|---------------|--------------|------------|------------------------------|
| 1 | Govern | Roles & responsibilities defined | | | | Organization of information security |
| 2 | Identify | Asset inventory maintained | | | | Asset management |
| 3 | Protect | MFA on remote/admin access | | | | Access control |
| 4 | Detect | Centralized log monitoring | | | | Logging & monitoring |
| 5 | Respond | IR plan documented & tested | | | | Information security incident management |

**Overall Tier (1–4):** ____  **One-line board summary:** ____

*Success criteria:* every row has a current/target score, a concrete gap action, and a defensible ISO mapping. This *is* a Current/Target Profile plus a two-framework crosswalk — the exact deliverable a real GRC program produces.

---

## 7. Pitfalls & Best Practices ⚠️

- **Pitfall — treating a framework as a checklist.** Frameworks describe *outcomes*; slapping "compliant" on a box without a working control is theater. **Best practice:** tie every outcome to a control, an owner, and evidence.
- **Pitfall — "max out the Tier."** NIST CSF Tiers are posture descriptions, not a maturity scoreboard; Tier 4 everywhere is usually wasteful. **Best practice:** set Tiers proportional to risk appetite.
- **Pitfall — adopting a framework wholesale.** COBIT's 40 objectives and ISO's full control set rarely all apply. **Best practice:** *tailor* using design factors / Statement of Applicability and document exclusions.
- **Pitfall — framework sprawl with no mapping.** Running CSF, ISO, and SOX as three disconnected programs triples audit effort. **Best practice:** crosswalk once (OLIR/SCF) so one control and one piece of evidence satisfy many.
- **Pitfall — confusing certification with security.** An ISO 27001 certificate proves you *manage* security systematically, not that you're breach-proof. **Best practice:** keep improving between audits.
- **Pitfall — governance without teeth.** A "Govern" function that never reports to the board is decoration. **Best practice:** wire metrics into management review and board reporting.
- **Best practice — start where the pressure is.** Let obligations and customer demands drive the primary framework; add supporting frameworks by mapping, not by rebuilding.

---

## 8. Key Terms 🔑

- **Governance** — leadership directing and overseeing the organization; setting objectives and risk appetite.
- **Management** — executing to achieve the objectives leadership set.
- **Control** — a policy, process, or technical safeguard that reduces risk.
- **Governance / control / risk framework** — frameworks focused respectively on *direction*, *safeguards*, and *decisions under uncertainty*.
- **COSO** — Committee of Sponsoring Organizations; publisher of the Internal Control and ERM frameworks.
- **Internal Control–Integrated Framework** — COSO's five-component model (Control Environment, Risk Assessment, Control Activities, Information & Communication, Monitoring).
- **COSO ERM** — enterprise-wide risk framework linking risk to strategy and performance.
- **COBIT 2019** — ISACA's framework for governance & management of enterprise IT; 5 domains (EDM, APO, BAI, DSS, MEA), 40 objectives.
- **Design factors** — COBIT inputs (strategy, risk profile, threat landscape, size, etc.) used to tailor a governance system.
- **NIST CSF 2.0** — voluntary, outcome-based cyber framework; six functions **Govern, Identify, Protect, Detect, Respond, Recover**.
- **Tiers** — CSF descriptions of risk-management rigor (1 Partial → 4 Adaptive).
- **Profiles** — CSF Current vs. Target state used for gap analysis.
- **ISO/IEC 27001** — international, certifiable standard for an Information Security Management System (ISMS).
- **ISO/IEC 27002 / Annex A** — the catalog of information-security controls supporting 27001.
- **ISO/IEC 27014** — international standard for the governance of information security.
- **ISMS** — Information Security Management System; the systematic, risk-based program at 27001's core.
- **Statement of Applicability (SoA)** — the 27001 document listing which controls apply and why.
- **Crosswalk / mapping** — a table showing how one framework's requirements correspond to another's.
- **OLIR** — NIST's Online Informative References program publishing machine-readable framework mappings.
- **SOX / HIPAA / PCI DSS / GDPR** — regulatory or contractual obligations often satisfied via a voluntary framework.
- **Voluntary vs. regulatory framework** — freely chosen best practice vs. legally/contractually mandated obligation.

---

## 9. Summary & Takeaways ✅

- **Frameworks save time and build trust** — pre-vetted structures for directing and controlling an organization's security and IT, so you neither reinvent nor go unrecognized.
- **Three lenses, one goal:** governance frameworks set *direction*, control frameworks provide *safeguards*, risk frameworks guide *decisions under uncertainty* — and real frameworks blend the three.
- **Know each family's home turf:** COSO = internal control & enterprise risk (SOX); COBIT 2019 = governance vs. management of enterprise IT (EDM + APO/BAI/DSS/MEA, design factors); NIST CSF 2.0 = outcome-based cyber with the new **Govern** function plus Tiers and Profiles; ISO/IEC 27001 = the *certifiable* ISMS, with 27014 as its governance layer.
- **NIST CSF 2.0 (2024) added Govern** as a sixth function wrapping the other five and broadened scope to all organizations — a likely exam point.
- **Tailor, don't copy** — use design factors and a Statement of Applicability, and set Tiers to match risk appetite rather than maxing them out.
- **Map once, satisfy many** — crosswalks (OLIR, SCF) let one control and one piece of evidence answer several frameworks and regulations.
- **Certification ≠ security** — ISO 27001 proves systematic management, not invulnerability; keep improving between audits.

**Further reading:**
- **NIST** — *Cybersecurity Framework (CSF) 2.0* and the OLIR informative-reference program.
- **ISACA** — *COBIT 2019 Framework: Governance and Management Objectives* and the *COBIT 2019 Design Guide*.
- **COSO** — *Internal Control–Integrated Framework* and *Enterprise Risk Management–Integrating with Strategy and Performance*.
- **ISO/IEC** — *ISO/IEC 27001* (ISMS requirements), *27002* (controls), and *27014* (governance of information security).

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy
**Q1.** Which framework added a new "Govern" function in its 2.0 release?
- A. COBIT 2019
- B. COSO ERM
- C. NIST Cybersecurity Framework
- D. ISO/IEC 27001

<details><summary>Answer</summary>

**C.** NIST CSF 2.0 (2024) added **Govern** as a sixth function alongside Identify, Protect, Detect, Respond, and Recover.

</details>

**Q2.** Which standard can an organization be formally *certified* against?
- A. NIST CSF
- B. COBIT 2019
- C. COSO Internal Control
- D. ISO/IEC 27001

<details><summary>Answer</summary>

**D.** ISO/IEC 27001 is auditable and certifiable by an accredited body; the others have no equivalent organization-level certificate.

</details>

**Q3.** COSO is most associated with which area?
- A. Cloud architecture
- B. Internal control and enterprise risk
- C. Network penetration testing
- D. Software development lifecycle

<details><summary>Answer</summary>

**B.** COSO publishes the Internal Control–Integrated Framework and the ERM framework, rooted in the accounting/audit world.

</details>

**Q4.** In NIST CSF, what do Tiers describe?
- A. The dollar cost of controls
- B. How rigorous and integrated your risk management is
- C. The number of employees
- D. A pass/fail certification result

<details><summary>Answer</summary>

**B.** Tiers (1 Partial → 4 Adaptive) describe risk-management rigor and integration — a posture, not a certification.

</details>

**Q5.** Which organization publishes COBIT?
- A. NIST
- B. ISO
- C. ISACA
- D. COSO

<details><summary>Answer</summary>

**C.** COBIT is published by **ISACA**.

</details>

### 🟡 Medium
**Q6.** A company wants a single artifact showing "where we are now" and "where we want to be" for cybersecurity. Which NIST CSF concept fits?
- A. Tiers
- B. Current and Target Profiles
- C. Annex A
- D. Design factors

<details><summary>Answer</summary>

**B.** A **Current Profile** and **Target Profile** capture present vs. desired state; the gap becomes the action plan.

</details>

**Q7.** In COBIT 2019, which domain contains the *governance* objectives?
- A. APO (Align, Plan, Organize)
- B. DSS (Deliver, Service, Support)
- C. EDM (Evaluate, Direct, Monitor)
- D. MEA (Monitor, Evaluate, Assess)

<details><summary>Answer</summary>

**C.** **EDM** holds the governance objectives (what the board does); APO/BAI/DSS/MEA hold the management objectives.

</details>

**Q8.** What is the primary purpose of an ISO/IEC 27001 Statement of Applicability?
- A. List every employee's password
- B. Document which controls apply, why, and their status
- C. Certify the organization automatically
- D. Replace the risk assessment

<details><summary>Answer</summary>

**B.** The SoA records which Annex A controls apply, the justification for inclusion/exclusion, and implementation status — the first thing an auditor reviews.

</details>

**Q9.** Why would an organization use a crosswalk between NIST CSF and ISO 27001?
- A. To delete controls it dislikes
- B. So one control and one piece of evidence can satisfy multiple frameworks
- C. Because the two frameworks are identical
- D. To avoid doing any risk assessment

<details><summary>Answer</summary>

**B.** A crosswalk maps equivalent requirements so a single control/evidence satisfies both, cutting duplicated audit effort.

</details>

**Q10.** Which best distinguishes *governance* from *management* per COBIT?
- A. Governance builds systems; management sets strategy
- B. Governance evaluates/directs/monitors; management plans/builds/runs/monitors
- C. They are the same thing
- D. Governance is technical; management is legal

<details><summary>Answer</summary>

**B.** Governance (EDM) sets direction and oversees; management (APO/BAI/DSS/MEA) executes to meet those directions.

</details>

### 🔴 Difficult
**Q11.** A U.S. public company must satisfy SOX, govern the IT running its financial systems, and give the board enterprise risk oversight. Which combination best fits?
- A. NIST CSF only
- B. ISO/IEC 27001 only
- C. COSO Internal Control + COBIT 2019 + COSO ERM
- D. PCI DSS only

<details><summary>Answer</summary>

**C.** COSO Internal Control underpins SOX financial-reporting controls, COBIT 2019 governs the enterprise IT those controls depend on, and COSO ERM gives the board enterprise-wide risk oversight. NIST CSF or PCI DSS alone would not cover financial-reporting internal control.

</details>

**Q12.** A hospital bound by HIPAA adopts NIST CSF 2.0 and wants to prove to auditors that its CSF outcomes satisfy HIPAA Security Rule requirements. What should it produce?
- A. A new ISO 27001 certificate
- B. A crosswalk mapping CSF subcategories to HIPAA requirements
- C. A COBIT design-factor workbook
- D. A COSO ERM strategy map

<details><summary>Answer</summary>

**B.** A crosswalk shows how each CSF outcome maps to specific HIPAA requirements, letting one program serve two audiences.

</details>

**Q13.** An organization set every NIST CSF Tier to 4 (Adaptive) regardless of the risk involved. Why is this likely a mistake?
- A. Tier 4 is illegal outside the U.S.
- B. Tiers must always be identical to Profiles
- C. Tiers should be proportional to risk appetite, not maximized blindly
- D. Tier 4 disables the Govern function

<details><summary>Answer</summary>

**C.** Tiers describe posture and should match the organization's risk appetite and resources; maxing them everywhere is usually wasteful, not "best."

</details>

**Q14.** A startup must choose a *primary* framework. Its single biggest driver is that enterprise customers demand internationally recognized proof of a managed security program. Which is the strongest primary choice?
- A. COSO ERM
- B. COBIT 2019
- C. ISO/IEC 27001
- D. NIST CSF Tiers

<details><summary>Answer</summary>

**C.** ISO/IEC 27001 offers a globally recognized *certificate*, directly satisfying the "recognized proof" driver. Others provide structure but no equivalent certification.

</details>

**Q15.** During a COBIT 2019 adoption, the team scores strategy, risk profile, threat landscape, and IT sourcing model, then uses the result to prioritize which of the 40 objectives to implement. What is this activity called?
- A. Statement of Applicability
- B. Using design factors to tailor the governance system
- C. Building a Current Profile
- D. A SOX attestation

<details><summary>Answer</summary>

**B.** Feeding **design factors** into COBIT's design workflow tailors the governance system rather than adopting all 40 objectives wholesale.

</details>

---

### 📊 Readiness Score

| Tier | Score |
|------|-------|
| 🟢 Easy | ___ / 5 |
| 🟡 Medium | ___ / 5 |
| 🔴 Difficult | ___ / 5 |
| **Total** | **___ / 15** |

**How ready are you?** 13–15 = exam-ready · 10–12 = solid, review weak spots · 7–9 = revisit this module · below 7 = re-read before moving on.
