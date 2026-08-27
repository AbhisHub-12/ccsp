# ISO/IEC 27001 & the ISMS 🛡️

> **What you'll learn:** how to build, run, and certify an Information Security Management System (ISMS) using ISO/IEC 27001 — its clauses, the PDCA cycle, risk treatment, the Statement of Applicability, and the audit/certification path.
> **Prerequisites:** Control Frameworks (previous module).

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Governance, Risk & Compliance (CAS-005 Domain 1.0) | 1.3 | Module 03 — ISO/IEC 27001 & the ISMS | Capstone |

---

> 📺 **Watch — top video on this topic:** [![YouTube](https://img.shields.io/badge/▶_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=SHp41xcK0Bg) [What is ISO 27001? Explained](https://www.youtube.com/watch?v=SHp41xcK0Bg)

---

> 🔗 Related Security+ intro: [Security Compliance](../../security-plus-sy0-701/05-security-program-management-oversight/module-04-compliance.md)

## 1. In Plain English 🗣️

Imagine a hospital that keeps patient records. It needs a *system* — not just a locked cabinet, but a set of agreed rules, responsibilities, and routines — to make sure those records stay confidential, accurate, and available. That "system for managing information security" is exactly what an **ISMS (Information Security Management System)** is.

An ISMS is not software you install. It's a **management framework**: policies, procedures, roles, and repeatable activities that an organization uses to protect its information in a deliberate, measurable way. Think of it like a quality program for security — you decide what to protect, assess what could go wrong, apply controls, and keep checking that it all still works.

**ISO/IEC 27001** is the international standard that tells you *how to build and run* an ISMS. "ISO" is the International Organization for Standardization; "IEC" is the International Electrotechnical Commission — the two bodies jointly publish it. The standard is important because it's the only one in the ISO 27000 family you can be formally **certified** against. Certification means an independent auditor has checked your ISMS and confirmed it meets the standard — a badge that customers, regulators, and partners trust.

> 💡 **The one-sentence version:** ISO/IEC 27001 is a recipe for a *never-finished* security program — you plan controls, run them, check they work, and improve, forever.

The "forever" part matters. Security is not a project with an end date; threats change, the business changes, so the ISMS is designed to loop and improve continuously. That loop has a name: **PDCA — Plan-Do-Check-Act** — and we'll meet it throughout this module.

## 2. Core Concepts 📚

### The ISMS itself

An **ISMS** is the organized set of policies, processes, people, and technology an organization uses to manage information security risk. Its goal is to protect the **CIA triad** — **Confidentiality** (only authorized people see data), **Integrity** (data isn't altered improperly), and **Availability** (data is there when needed).

ISO/IEC 27001 is a **management-system standard**, meaning it defines *how you manage* security, not a checklist of technical fixes. This is why it shares a common backbone (called **Annex SL** / the "Harmonized Structure") with other ISO management standards like ISO 9001 (quality) — the same clause layout appears across them.

### The structure of ISO/IEC 27001 — clauses 4 to 10

The standard has clauses 0–3 (introduction, scope, references, terms) that are informational, and clauses **4 through 10** that contain the actual **requirements** you must meet. A requirement written with "shall" is mandatory. Here they are:

| Clause | Name | What it requires (plain English) |
|--------|------|----------------------------------|
| **4** | Context of the organization | Understand internal/external issues, identify **interested parties** (customers, regulators, staff) and their needs, and define the **ISMS scope**. |
| **5** | Leadership | Top management must own the ISMS, publish an information security **policy**, and assign roles and responsibilities. |
| **6** | Planning | Perform **risk assessment**, decide **risk treatment**, produce the **Statement of Applicability (SoA)**, and set measurable security objectives. |
| **7** | Support | Provide resources, ensure staff **competence**, run **awareness** training, manage communication, and control **documented information**. |
| **8** | Operation | Actually *do* the plan — operate the processes and controls, run the risk assessment on schedule, and implement the **risk treatment plan**. |
| **9** | Performance evaluation | Monitor and measure, conduct **internal audits**, and hold a **management review**. |
| **10** | Improvement | Handle **nonconformities** (things that don't meet requirements), take **corrective action**, and continually improve the ISMS. |

> 📌 **Exam anchor:** the management-system requirements are **clauses 4–10**. If a question implies the "requirements" live in Annex A, that's wrong — Annex A is a *reference list of controls*, not the management requirements.

**Annex A** is a normative annex at the back of ISO/IEC 27001 that lists security **controls** (specific safeguards, like access control or encryption). In the **2022 revision**, Annex A was reorganized into **4 themes — Organizational, People, Physical, and Technological — totaling 93 controls** (down from 114 controls in 14 domains in the 2013 version). The detailed *how-to* guidance for each control lives in a companion standard, **ISO/IEC 27002**.

### Plan-Do-Check-Act (PDCA)

**PDCA** is the continual-improvement cycle the ISMS runs on:

- **Plan** — establish context, scope, policy, objectives, and the risk treatment plan (clauses 4–6).
- **Do** — implement and operate the controls and processes (clauses 7–8).
- **Check** — monitor, measure, internally audit, and review performance (clause 9).
- **Act** — correct problems and improve (clause 10).

> 📝 The 2013/2022 text no longer names "PDCA" explicitly, but the clause structure maps cleanly onto it, and it remains the standard mental model. Use it to remember which clause does what.

### The ISMS scope

The **scope** is a written statement of exactly which parts of the organization the ISMS covers — which business units, locations, systems, and information. A tight, honest scope keeps the effort manageable; a vague or overbroad scope makes certification painful. Scope is a required, documented output of clause 4.

### Risk assessment and the risk treatment plan

- **Risk assessment** — identify risks to information (asset-based or scenario-based), then analyze and evaluate them against **risk acceptance criteria** the organization sets. A **risk** is the effect of uncertainty on objectives — roughly, *likelihood × impact* of a threat exploiting a vulnerability.
- **Risk treatment** — for each significant risk, choose an option: **mitigate/modify** (apply controls), **avoid** (stop the risky activity), **transfer/share** (e.g., insurance or outsourcing), or **accept/retain** (live with it, with sign-off).
- **Risk treatment plan (RTP)** — the documented plan of *which* treatments and controls you'll apply, *who* owns them, and *by when*. **Risk owners** must approve the RTP and formally accept any **residual risk** (the risk left over after controls).

### The Statement of Applicability (SoA)

The **Statement of Applicability (SoA)** is arguably the single most important ISMS document. It lists **every** Annex A control and states, for each: whether it is **applicable**, the **justification** for including or excluding it, and its **implementation status**. Auditors live in the SoA — it's the bridge between your risk assessment (which controls you *need*) and Annex A (the reference list of controls that *exist*).

### Internal audit and management review

- **Internal audit** (clause 9.2) — the organization audits *itself* on a planned schedule to confirm the ISMS conforms to both ISO 27001 and its own policies, and is effectively implemented. Auditors must be **objective and impartial** (not auditing their own work).
- **Management review** (clause 9.3) — top management periodically reviews ISMS performance (audit results, incidents, objectives, changes) and decides on improvements and resources.

### The ISO 27000 family

ISO/IEC 27001 doesn't stand alone. Key relatives:

| Standard | Certifiable? | Purpose |
|----------|--------------|---------|
| **ISO/IEC 27000** | No | Overview and vocabulary for the whole family — free to download. |
| **ISO/IEC 27001** | **Yes** | The ISMS **requirements** — the only one you certify against. |
| **ISO/IEC 27002** | No | Implementation **guidance** for the Annex A controls (a "how-to" companion). |
| **ISO/IEC 27005** | No | Guidance on **information security risk management** (how to do risk assessment/treatment). |
| **ISO/IEC 27017** | No (extends 27001) | Cloud-specific security controls / code of practice for **cloud services**. |
| **ISO/IEC 27018** | No (extends 27001) | Protection of **PII (personally identifiable information)** in public clouds acting as processors. |

> 💡 **Memory hook:** **27001 = rules you certify against**, **27002 = how to implement the controls**, **27005 = how to do risk**, **27017/27018 = cloud add-ons** (17 = cloud security, 18 = cloud privacy/PII).

## 3. How It Works (Step by Step) ⚙️

Here's the journey from "we have no ISMS" to "we're certified," mapped to PDCA.

**PLAN**

1. **Get leadership buy-in (Clause 5).** Top management commits, appoints an ISMS lead, and approves resources. Without this, the program stalls.
2. **Define context and scope (Clause 4).** List interested parties and their requirements; write the scope statement (which units, sites, systems, data).
3. **Write the information security policy and objectives (Clauses 5–6).** High-level intent plus measurable targets.
4. **Assess risk (Clause 6 / ISO 27005).** Identify risks, analyze likelihood and impact, evaluate against acceptance criteria.
5. **Plan treatment and build the SoA (Clause 6).** Choose treatments, select Annex A controls, write the risk treatment plan, and produce the Statement of Applicability. Risk owners sign off.

**DO**

6. **Implement controls and operate processes (Clauses 7–8).** Provide resources, train staff (awareness), run the controls day to day, and execute the RTP. Keep records — documented evidence is what auditors check.

**CHECK**

7. **Monitor, measure, internally audit (Clause 9).** Track metrics, run the internal audit program, and hold a management review.

**ACT**

8. **Correct and improve (Clause 10).** Log nonconformities, perform root-cause analysis, take corrective action, and feed improvements back into the next cycle.

**CERTIFY (external, by an accredited certification body)**

9. **Stage 1 audit — documentation review.** The auditor checks that your ISMS documentation (scope, policy, risk assessment, SoA, RTP, records) exists and is ready. Findings here are usually "gaps to fix before Stage 2."
10. **Stage 2 audit — the main / certification audit.** The auditor tests whether the ISMS is actually implemented and effective — interviews, evidence sampling, walkthroughs. Pass → you receive a **certificate valid for three years**.
11. **Surveillance audits.** Typically **annually** (years 1 and 2), the certification body checks that the ISMS is still operating and improving.
12. **Recertification audit.** At the end of the **three-year** cycle, a full reassessment renews the certificate for another three years.

```mermaid
flowchart TD
    subgraph PLAN["PLAN (Clauses 4-6)"]
        A[Leadership commitment] --> B[Define context & scope]
        B --> C[Policy & objectives]
        C --> D[Risk assessment]
        D --> E[Risk treatment plan + SoA]
    end
    subgraph DO["DO (Clauses 7-8)"]
        F[Implement controls & operate]
    end
    subgraph CHECK["CHECK (Clause 9)"]
        G[Monitor / internal audit / mgmt review]
    end
    subgraph ACT["ACT (Clause 10)"]
        H[Corrective action & improvement]
    end
    E --> F --> G --> H
    H -->|loop forever| B
    G --> S1[Stage 1: documentation review]
    S1 --> S2[Stage 2: certification audit]
    S2 -->|pass = 3-yr certificate| SV[Annual surveillance audits]
    SV -->|end of 3 years| RC[Recertification]
    RC --> SV
```

## 4. Real-World Examples 🌍

**A SaaS startup wins enterprise deals.** A 40-person B2B software company keeps losing large customers who demand "ISO 27001 certification" in procurement. They scope the ISMS to their production platform and corporate systems, run a risk assessment, and select Annex A controls for access management, cryptography, logging, and supplier security. Nine months later they pass Stage 2. The certificate becomes a sales asset — it shortens security questionnaires from weeks to hours.

**A hospital protects patient data.** A regional hospital scopes its ISMS around clinical record systems. Risk assessment flags ransomware and insider access as top risks. Treatment includes physical controls (badge access to server rooms — a **People/Physical** theme control), technical controls (backups, MFA), and organizational controls (an incident response policy). Internal audit later finds nurses sharing logins — a nonconformity that triggers corrective action and retraining.

**A cloud provider stacks 27017/27018.** A cloud hosting firm is already 27001-certified. Enterprise clients ask, "How do you protect *our* data in *your* cloud?" The provider adopts **ISO/IEC 27017** (cloud security controls) and **ISO/IEC 27018** (PII protection as a processor) on top of its ISMS, giving customers a clear, standards-based answer about shared responsibility and privacy.

## 5. Tools of the Trade 🧰

> ⚠️ Tool names are used generically to illustrate categories; verify current features before adopting anything.

**Compliance automation platforms (Vanta / Drata style).**
These continuously collect evidence from your cloud, HR, and identity systems, map it to ISO 27001 (and SOC 2, etc.), and flag gaps — replacing spreadsheets of screenshots.
```text
Usage snippet (conceptual):
1. Connect integrations: AWS, Okta, GitHub, HR system
2. Select framework: "ISO/IEC 27001:2022"
3. Platform auto-maps controls → shows a % readiness dashboard
4. Fails a check: "MFA not enforced for 3 users" → assign owner + due date
```

**GRC platforms (e.g., Eramba, OneTrust, Archer).**
Broader governance-risk-compliance suites that host your risk register, control library, policies, and audit workflow in one place.
```text
Usage snippet:
- Risk register entry: "Ransomware on file servers"
  likelihood: High  impact: High  → treatment: Mitigate
  linked controls: A.8.7 (malware protection), A.8.13 (backup)
  risk owner: Head of IT   review date: quarterly
```

**Statement of Applicability (SoA) template (spreadsheet).**
The workhorse deliverable — one row per Annex A control.
```text
| Control ID | Control name        | Applicable? | Justification         | Status      |
|------------|---------------------|-------------|-----------------------|-------------|
| A.5.15     | Access control      | Yes         | Req'd by risk R-04    | Implemented |
| A.7.4      | Physical monitoring | No          | No owned data centers | N/A         |
```

**Risk-treatment tracker.**
A simple table (or Jira/ClickUp board) linking each risk to its chosen treatment, controls, owner, and deadline, plus the residual-risk sign-off.
```text
Risk ID | Treatment | Controls | Owner | Due | Residual accepted by
R-04    | Mitigate  | A.5.15   | CISO  | Q3  | Risk owner (signed)
```

## 6. Hands-On / Practice 🧪

**Capstone exercise — scope an ISMS and draft a mini SoA.**

*Scenario:* **BrightPay**, a 25-person startup, runs a payroll SaaS on AWS. It stores customer employee salary data (PII). Sales are stalling because prospects demand ISO 27001. You're the new security lead.

**Deliverable 1 — write an ISMS scope statement (2–3 sentences).** A model answer:

> *The ISMS covers the design, development, and operation of the BrightPay payroll SaaS platform hosted on AWS (eu-west-1), including the customer PII it processes, the supporting corporate laptops and Google Workspace, and all BrightPay staff. Physically excluded: the co-working space, which hosts no in-scope systems.*

**Deliverable 2 — draft a mini Statement of Applicability for 5 Annex A controls.** Pick controls that a payroll SaaS obviously needs and justify each from a risk. (Control IDs below follow the 2022 numbering; the exact number matters less than the reasoning.)

| Control ID | Control (2022) | Applicable? | Justification (tie to a risk) | Status |
|------------|----------------|-------------|-------------------------------|--------|
| A.5.15 | Access control | Yes | Unauthorized access to salary PII is the top risk; least-privilege required. | Implemented |
| A.5.23 | Information security for use of cloud services | Yes | Entire platform runs on AWS; shared-responsibility must be governed. | In progress |
| A.6.3 | Information security awareness, education & training | Yes | Phishing/social engineering of staff is a high-likelihood risk. | Implemented |
| A.8.13 | Information backup | Yes | Ransomware/data-loss would breach availability for customers. | Implemented |
| A.8.24 | Use of cryptography | Yes | PII must be encrypted in transit and at rest to meet privacy obligations. | Implemented |

**Stretch task:** add one **excluded** control with an honest justification (e.g., *A.7.4 Physical security monitoring — N/A: no owned premises host in-scope systems; AWS handles data-center physical security under its 27001 certification*). Excluding a control is fine **if** you justify it — auditors accept "not applicable," not "we forgot."

**Self-check:** Every "Yes" row should trace back to a risk in your risk assessment. If you can't name the risk, the control probably shouldn't be there — or your risk assessment is incomplete.

## 7. Pitfalls & Best Practices ⚠️

> ❌ **Confusing Annex A controls with the clause 4–10 requirements.** You get certified against the *requirements* (clauses 4–10). Annex A controls are selected *because of your risk assessment*, and you can exclude ones you justify. Treating Annex A as a mandatory checklist is the classic beginner error.

> ❌ **A scope that's too broad or dishonestly narrow.** Overbroad scope drowns you in work; a scope drawn to dodge your riskiest systems fools no one and erodes trust. Scope to reality.

> ❌ **A "shelf-ware" ISMS.** Beautiful policies nobody follows fail Stage 2. Auditors sample evidence that controls actually *operate*.

> ❌ **Skipping the risk assessment and picking controls first.** Controls must flow *from* risk. Reverse-engineering risks to justify pre-chosen controls is fragile and obvious to auditors.

> ✅ **Best practices:**
> - Get genuine **top-management** ownership early (clause 5) — it's the #1 predictor of success.
> - Keep the **SoA** current — it's the auditor's map; stale SoAs create findings.
> - Treat **internal audit** as free rehearsal for the real audit; fix findings before the certification body arrives.
> - Assign a **risk owner** to every risk and control — accountability beats good intentions.
> - Remember it's a **loop**: after certification, surveillance audits expect *evidence of improvement*, not a frozen system.

## 8. Key Terms 🔑

- **ISMS (Information Security Management System):** the organized set of policies, processes, people, and technology used to manage information security risk.
- **ISO/IEC 27001:** the certifiable international standard defining ISMS *requirements* (clauses 4–10).
- **Annex A:** the normative list of reference controls (2022: 4 themes, 93 controls).
- **ISO/IEC 27002:** implementation *guidance* for the Annex A controls.
- **ISO/IEC 27005:** guidance for information security *risk management*.
- **ISO/IEC 27017 / 27018:** cloud security / cloud PII-privacy extensions.
- **PDCA (Plan-Do-Check-Act):** the continual-improvement cycle underpinning the ISMS.
- **Scope:** the documented boundary of what the ISMS covers.
- **Risk treatment plan (RTP):** the plan of chosen treatments, controls, owners, and deadlines.
- **Statement of Applicability (SoA):** the document listing every Annex A control with applicability, justification, and status.
- **Residual risk:** the risk remaining after controls are applied; accepted by the risk owner.
- **Nonconformity:** a failure to meet a requirement; triggers corrective action.
- **Internal audit:** the organization's own impartial check of ISMS conformity.
- **Management review:** top management's periodic evaluation of ISMS performance.
- **Stage 1 / Stage 2 audit:** the certification body's documentation review, then implementation/effectiveness audit.
- **Surveillance audit:** periodic (usually annual) check during the three-year certificate cycle.
- **Certification body:** the accredited external organization that audits and issues the certificate.

## 9. Summary & Takeaways ✅

- An **ISMS** is a management framework — policies, processes, people, tech — for managing information security risk; ISO/IEC 27001 tells you how to build and run one.
- The **requirements** live in **clauses 4–10** (context, leadership, planning, support, operation, performance evaluation, improvement) and map onto the **PDCA** loop.
- **Annex A** is a *reference list* of controls (2022: **4 themes / 93 controls**); you select controls based on your **risk assessment**, not as a mandatory checklist.
- The **Statement of Applicability (SoA)** ties risk to controls — every control marked applicable/excluded with justification and status. It's the auditor's primary map.
- **Risk assessment → risk treatment plan → SoA** is the core chain; risk owners approve treatments and accept residual risk.
- Certification runs **Stage 1 (docs) → Stage 2 (implementation)** → **annual surveillance** → **three-year recertification**. Certification bodies (not ISO) issue certificates.
- Know the family: **27001** (certify), **27002** (control guidance), **27005** (risk), **27017/27018** (cloud/PII).
- The ISMS never "finishes" — leadership ownership, honest scope, and evidence that controls actually operate are what pass audits.

**Further reading:**
- ISO/IEC 27001:2022 — *Information security, cybersecurity and privacy protection — Information security management systems — Requirements* (the standard itself).
- ISO/IEC 27002:2022 — *Information security controls* (implementation guidance for Annex A).
- ISO/IEC 27005 — *Guidance on managing information security risks*.
- ISO/IEC 27000 — *Overview and vocabulary* (free from ISO).

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What does ISMS stand for?
- A. Information Systems Monitoring Service
- B. Information Security Management System
- C. Integrated Security Maintenance Standard
- D. International Security Management Statute

<details><summary>Answer</summary>

**B.** ISMS = Information Security Management System — the management framework of policies, processes, people, and technology for managing information security risk.

</details>

**Q2.** Which standard in the ISO 27000 family can an organization be *certified* against?
- A. ISO/IEC 27002
- B. ISO/IEC 27005
- C. ISO/IEC 27001
- D. ISO/IEC 27000

<details><summary>Answer</summary>

**C.** ISO/IEC 27001 contains the certifiable *requirements*. 27002 (guidance), 27005 (risk), and 27000 (vocabulary) are not certifiable.

</details>

**Q3.** The management-system requirements of ISO/IEC 27001 are found in which clauses?
- A. Clauses 0–3
- B. Clauses 4–10
- C. Annex A only
- D. Clauses 1–5

<details><summary>Answer</summary>

**B.** Clauses 4–10 hold the requirements (context, leadership, planning, support, operation, performance evaluation, improvement). Clauses 0–3 are informational; Annex A is a control reference.

</details>

**Q4.** What does the acronym PDCA stand for?
- A. Plan-Deploy-Control-Assess
- B. Prepare-Do-Certify-Audit
- C. Plan-Do-Check-Act
- D. Policy-Document-Comply-Attest

<details><summary>Answer</summary>

**C.** Plan-Do-Check-Act — the continual-improvement cycle the ISMS runs on.

</details>

**Q5.** What is the Statement of Applicability (SoA)?
- A. A legal contract with the certification body
- B. A document listing every Annex A control with applicability, justification, and status
- C. The organization's incident response plan
- D. A summary of the company's financial risk

<details><summary>Answer</summary>

**B.** The SoA lists each Annex A control and records whether it applies, why, and its implementation status — the bridge between risk assessment and Annex A.

</details>

### 🟡 Medium

**Q6.** Which ISO standard provides *implementation guidance* for the Annex A controls?
- A. ISO/IEC 27001
- B. ISO/IEC 27002
- C. ISO/IEC 27005
- D. ISO/IEC 27018

<details><summary>Answer</summary>

**B.** ISO/IEC 27002 is the companion "how-to" for the controls. 27001 states requirements, 27005 covers risk, 27018 covers cloud PII.

</details>

**Q7.** In the certification process, what happens during the **Stage 1** audit?
- A. The auditor tests whether controls are effectively implemented
- B. The auditor reviews ISMS documentation and readiness
- C. The certificate is issued
- D. A surveillance check of an existing certificate

<details><summary>Answer</summary>

**B.** Stage 1 is the documentation/readiness review. Stage 2 tests actual implementation and effectiveness, and a pass leads to the certificate.

</details>

**Q8.** Which pairing correctly maps ISO standards to purpose?
- A. 27017 = risk management; 27005 = cloud security
- B. 27018 = cloud PII protection; 27017 = cloud security controls
- C. 27002 = requirements; 27001 = control guidance
- D. 27000 = certifiable requirements; 27001 = vocabulary

<details><summary>Answer</summary>

**B.** 27017 = cloud security controls, 27018 = protection of PII in public clouds. (17 = cloud security, 18 = cloud privacy.)

</details>

**Q9.** After controls are applied, the risk that remains and must be formally accepted by the risk owner is called:
- A. Inherent risk
- B. Residual risk
- C. Transferred risk
- D. Systemic risk

<details><summary>Answer</summary>

**B.** Residual risk is what's left after treatment; the risk owner signs off on accepting it.

</details>

**Q10.** How long is an ISO/IEC 27001 certificate typically valid before a full recertification is required?
- A. One year
- B. Two years
- C. Three years
- D. Five years

<details><summary>Answer</summary>

**C.** The cycle is three years — with (usually annual) surveillance audits in between, then a recertification audit at the end.

</details>

### 🔴 Difficult

**Q11.** An auditor asks why control A.7.4 (physical security monitoring) is marked "Not Applicable" in a cloud-only startup's SoA. Which response is *acceptable* under ISO 27001?
- A. "We didn't have time to implement it."
- B. "Annex A controls are optional, so we skipped some."
- C. "We own no premises hosting in-scope systems; physical security is handled by our IaaS provider under its own certification."
- D. "Physical controls aren't part of ISO 27001."

<details><summary>Answer</summary>

**C.** Exclusions are allowed *when justified* and tied to scope/risk. "No time" (A) and "controls are optional" (B) are not valid justifications; (D) is false — physical controls are in Annex A.

</details>

**Q12.** A company selects Annex A controls first, then writes risks to match them. Why is this a problem?
- A. It's the required ISO 27001 order
- B. Controls must flow *from* the risk assessment; reverse-engineering produces a fragile, auditor-obvious ISMS with poor coverage
- C. Annex A forbids selecting controls
- D. It makes the SoA unnecessary

<details><summary>Answer</summary>

**B.** Risk assessment drives control selection. Picking controls first and back-filling risks creates gaps and is a red flag to auditors — the risk-to-control traceability breaks.

</details>

**Q13.** During an internal audit, staff are found sharing a single admin login for a production system. Under ISO 27001, this is best classified and handled as a:
- A. Management review agenda item only
- B. Nonconformity requiring root-cause analysis and corrective action (clause 10)
- C. Change to the ISMS scope
- D. New interested party

<details><summary>Answer</summary>

**B.** A failure to meet a requirement/control is a **nonconformity**; clause 10 requires correcting it and addressing the root cause (e.g., enforce individual accounts, retrain).

</details>

**Q14.** A startup wants certification fast, so it writes its scope to *exclude* the very system that processes customer PII. What is the most likely consequence?
- A. Faster, cleaner certification with full customer trust
- B. The certificate would still cover the PII system implicitly
- C. Auditors and customers see the scope excludes the riskiest, most relevant system — undermining the certificate's value and trust
- D. ISO 27001 forbids defining scope at all

<details><summary>Answer</summary>

**C.** Scope is public on the certificate. Carving out your riskiest, most relevant system is transparent to auditors and customers and destroys the certificate's credibility, even if it technically "passes."

</details>

**Q15.** Two years into certification, a surveillance audit finds the ISMS unchanged since certification — same risks, same controls, no logged improvements. Why is this a finding even if no incident occurred?
- A. Surveillance audits only check for incidents
- B. ISO 27001 requires evidence of monitoring, review, and *continual improvement* (clauses 9–10); a static ISMS shows the improvement loop isn't operating
- C. Certificates expire after two years, so change is mandatory
- D. Annex A must be fully re-implemented every year

<details><summary>Answer</summary>

**B.** The ISMS is a PDCA loop. Clauses 9–10 require ongoing monitoring, management review, and continual improvement. A frozen ISMS is evidence the "Check/Act" phases aren't happening, regardless of incidents.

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
