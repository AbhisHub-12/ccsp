# Control Frameworks — NIST 800-53, ISO 27002 & CIS 🧱

> **What you'll learn:** what a security control is, how the three big control frameworks (NIST SP 800-53, ISO/IEC 27002, and CIS Controls v8) are organized, and how to select, tailor, and map controls to your risk.
> **Prerequisites:** Governance Frameworks (Domain 01) and Compliance Fundamentals.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Governance, Risk & Compliance (CAS-005 Domain 1.0) | 1.3 | Module 02 — Control Frameworks (NIST 800-53, ISO 27002, CIS) | Capstone |

---

> 📺 **Watch — top video on this topic:** [![YouTube](https://img.shields.io/badge/▶_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=6W6XDxgvEto) [Security Controls Explained: Preventive, Detective & Corrective Cybersecurity Strategies](https://www.youtube.com/watch?v=6W6XDxgvEto)

---

## 1. In Plain English 🗣️

Imagine you own a shop. You want to keep thieves out and catch them if they get in. You install a lock on the door (stops the theft), a camera (records who came in), an alarm (alerts you), and a backup safe (limits the loss). Each of those is a **control** — a specific safeguard you put in place to reduce a risk.

In cybersecurity, a **security control** is exactly the same idea: a measure — a rule, a tool, a process, or a piece of technology — that you put in place to protect information and systems from something going wrong (a **threat**). Encrypting a laptop, requiring a password, running antivirus, training staff not to click phishing links — all controls.

But a business needs *hundreds* of these controls, and picking them from thin air is a mess. Two companies might forget completely different things. So the security community wrote down organized, vetted **catalogs** of controls that anyone can adopt. A **control framework** is one of those catalogs: a structured, complete list of controls, grouped into sensible categories, that you choose from instead of inventing your own.

This module covers the three most important control catalogs on the CAS-005 exam:

- **NIST SP 800-53** — a huge, detailed U.S. government catalog (the "encyclopedia").
- **ISO/IEC 27002** — an international "code of practice" that explains how to apply the controls listed in ISO 27001 (the "global handbook").
- **CIS Controls v8** — a short, prioritized, action-first list of 18 controls (the "quick-start checklist").

Your job as a security leader is not to memorize every control, but to **select** the right ones for your organization's risk, **tailor** them to fit, and **map** them so one control can satisfy several frameworks at once.

---

## 2. Core Concepts 📚

### What a security control really is

A **security control** is a safeguard or countermeasure designed to protect the **confidentiality** (keeping data secret), **integrity** (keeping data accurate and un-tampered), and **availability** (keeping systems usable) of information — the classic **CIA triad**. A control can be a policy ("all staff must use MFA"), a process (quarterly access reviews), or a technology (a firewall).

A **control framework** is a curated, organized set of such controls published by a standards body so organizations don't have to design protection from scratch. Frameworks give you **completeness** (they cover areas you'd forget) and a **common language** (auditors and vendors know what "AC-2" or "CIS Control 6" means).

### Two ways to classify every control

Controls are described along **two independent axes**. The first is the control's **nature** (what *kind* of thing it is). The second is its **function** (what *job* it does in the timeline of an attack). Every control has one nature and one (or more) function.

**By nature (category):**

| Category | Also called | What it is | Example |
|----------|-------------|------------|---------|
| **Managerial** | Administrative | Policies, procedures, and management decisions that govern security | Risk assessments, security policy, hiring background checks |
| **Operational** | — | Controls run day-to-day by *people* | Security awareness training, incident response, patch management routines |
| **Technical** | Logical | Controls enforced by *hardware/software* | Firewalls, encryption, MFA, access control lists |
| **Physical** | — | Controls that protect the tangible environment | Locks, fences, badge readers, CCTV, guards |

> ⚠️ **Note:** CompTIA groups controls as **managerial, operational, technical, and physical**. Some older material splits them as administrative/technical/physical only. On the exam, use CompTIA's four.

**By function (what job it does):**

| Function | What it does | When it acts | Example |
|----------|--------------|--------------|---------|
| **Preventive** | Stops an incident before it happens | Before | Firewall rule, MFA, door lock, encryption |
| **Detective** | Discovers/records an incident | During/after | IDS, log monitoring, CCTV footage, audit logs |
| **Corrective** | Fixes/reverses damage after an incident | After | Restore from backup, patching a vuln, re-imaging a host |
| **Deterrent** | Discourages an attacker psychologically | Before | Warning banner, "guard dog" sign, visible cameras |
| **Compensating** | An alternative when the primary control isn't feasible | Any | Extra monitoring in place of an unsupported patch |
| **Directive** | Instructs/directs people toward secure behavior | Before | Acceptable-use policy, signage, procedures, training mandates |

> 💡 **Callout:** A single item can wear two hats. A visible CCTV camera is **deterrent** (it scares thieves off) *and* **detective** (it records the crime). Classify by *intent in context*.

### NIST SP 800-53 (Rev. 5)

**NIST SP 800-53** ("Security and Privacy Controls for Information Systems and Organizations") is a U.S. National Institute of Standards and Technology publication. It is the **most detailed** control catalog of the three — think encyclopedia. In Revision 5 the controls are grouped into **control families**, each with a two-letter identifier, for example:

- **AC** – Access Control
- **AU** – Audit and Accountability
- **IR** – Incident Response
- **CP** – Contingency Planning
- **SC** – System and Communications Protection
- **RA** – Risk Assessment

Each control has an ID like **AC-2 (Account Management)**. NIST 800-53 pairs with **NIST SP 800-53B**, which defines **baselines** — pre-selected starter sets of controls for three impact levels:

| Baseline | Use when the impact of a breach is… |
|----------|-------------------------------------|
| **Low** | Limited adverse effect |
| **Moderate** | Serious adverse effect |
| **High** | Severe or catastrophic adverse effect |

**Tailoring** means adjusting a chosen baseline to fit your actual system: adding controls, removing ones that don't apply, or applying **overlays** (pre-built tailoring for a specific community, e.g., cloud or privacy). You start from a baseline, then tailor.

### ISO/IEC 27002 (2022)

**ISO/IEC 27002** is an international standard, jointly published by ISO and IEC, that acts as a **code of practice** — a detailed guide explaining *how* to implement the information-security controls. It is the companion to **ISO/IEC 27001**, the certifiable standard for an **Information Security Management System (ISMS)**. ISO 27001's **Annex A** lists the controls by name; **27002 explains each one**.

The **2022 revision** reorganized the controls into **four themes** (down from the older 14 domains):

| Theme | Covers |
|-------|--------|
| **Organizational** | Policies, roles, supplier and cloud relationships, governance |
| **People** | Screening, awareness, remote working, disciplinary process |
| **Physical** | Secure areas, equipment, clear desk, media handling |
| **Technological** | Access control, cryptography, logging, secure development |

The 2022 set also introduced **attributes** — tags (such as control type, CIA property, and security concept) that let you slice and filter controls in different ways.

### CIS Controls v8

The **CIS Critical Security Controls, version 8**, published by the Center for Internet Security, is the **prioritized, action-first** list — a quick-start checklist. Version 8 has **18 controls** (down from 20 in v7), each broken into concrete **Safeguards** (specific tasks). The first few controls are the highest-payoff "basics," for example:

- **1 – Inventory and Control of Enterprise Assets**
- **2 – Inventory and Control of Software Assets**
- **3 – Data Protection**
- **6 – Access Control Management**

CIS groups Safeguards into three **Implementation Groups (IGs)** so you adopt them in order of maturity:

| Group | For whom | Meaning |
|-------|----------|---------|
| **IG1** | Small orgs, limited resources | Essential "cyber hygiene" — the minimum everyone should do |
| **IG2** | Mid-size orgs with IT staff | IG1 **plus** controls for managing more complex environments |
| **IG3** | Large/regulated orgs, mature security teams | IG2 **plus** controls against advanced, targeted attackers |

IGs are **cumulative**: IG2 includes all of IG1, and IG3 includes all of IG2.

---

## 3. How It Works (Step by Step) ⚙️

Selecting and applying controls is a repeatable loop. Here is the workflow a security team follows.

1. **Understand the context and assets.** Know what you're protecting (data, systems) and how bad a breach would be — its **impact level** (low/moderate/high).
2. **Run a risk assessment.** Identify threats and vulnerabilities, and estimate the likelihood and impact of each risk. Controls exist to reduce these risks.
3. **Pick a framework.** Choose the catalog that fits: NIST 800-53 for U.S. federal or high-assurance needs, ISO 27002 for international/certification goals, CIS v8 for a fast, prioritized start.
4. **Select a baseline / starting set.** In NIST, pick the low/moderate/high baseline. In CIS, pick your **Implementation Group** (IG1→IG3). In ISO, start from Annex A.
5. **Tailor to your reality.** Add controls for unique risks, remove ones that don't apply, and where a required control isn't feasible, add a **compensating control** (an equivalent alternative) with documented justification.
6. **Implement and assign owners.** Deploy each control and name who is responsible.
7. **Assess and monitor.** Test that controls actually work; monitor continuously; feed results back into the next risk assessment.
8. **Map across frameworks.** Record which single control satisfies which requirement in each framework, so one implementation earns credit everywhere (this avoids duplicate work at audit time).

```mermaid
flowchart TD
    A[Identify assets & impact level] --> B[Risk assessment: threats + vulnerabilities]
    B --> C{Choose framework}
    C -->|US / high assurance| D[NIST 800-53 baseline: low/mod/high]
    C -->|Certification / global| E[ISO 27002 / 27001 Annex A]
    C -->|Fast prioritized start| F[CIS v8 Implementation Group IG1-IG3]
    D --> G[Tailor: add / remove / compensating controls]
    E --> G
    F --> G
    G --> H[Implement & assign owners]
    H --> I[Assess, test & monitor]
    I --> J[Map controls across frameworks]
    J --> B
```

---

## 4. Real-World Examples 🌍

**A U.S. federal agency (NIST 800-53).** A government payroll system holds sensitive personal data, so a breach would cause serious harm — it is categorized **moderate impact**. The team selects the **moderate baseline** from 800-53B, then *tailors*: they add extra encryption controls because the data crosses public networks, and apply a **privacy overlay**. Every control ties back to an ID like AC-2, making the annual assessment repeatable.

**A SaaS startup seeking certification (ISO 27002/27001).** A European customer won't sign until the vendor is **ISO 27001 certified**. The startup builds an ISMS, works through Annex A's controls using **ISO 27002:2022** for the "how," and organizes its effort under the four themes (organizational, people, physical, technological). An external auditor certifies the ISMS, unlocking the deal.

**A 40-person manufacturer with no security team (CIS v8).** They can't tackle a 1,000-control catalog. They adopt **CIS v8 IG1**: inventory their assets and software, enforce MFA, patch, back up, and train staff. It's cheap, prioritized, and stops the most common attacks — and they can grow into IG2 later.

**Classifying in practice.** During an incident review, a bank documents: the **firewall** that blocked the attack (technical / preventive), the **SIEM alert** that flagged the attempt (technical / detective), the **backup restore** afterward (technical / corrective), and the **warning banner** on the login page (technical / deterrent). One event, four control functions.

---

## 5. Tools of the Trade 🧰

### NIST 800-53 catalog + OSCAL

**What it does:** NIST publishes the full 800-53 control catalog, and — via **OSCAL (Open Security Controls Assessment Language)** — offers it in machine-readable JSON/XML/YAML so tools can automate control selection, baselines, and assessment evidence.

```text
# Conceptual: pull a control from the OSCAL catalog
Catalog: NIST SP 800-53 Rev 5
  Family: AC (Access Control)
    Control AC-2 "Account Management"
      Baseline membership: LOW, MODERATE, HIGH
```

### CIS-CAT (CIS Configuration Assessment Tool)

**What it does:** Scans systems against CIS Benchmarks and the CIS Controls, then scores how compliant each host is and lists the failing Safeguards.

```text
# Conceptual CIS-CAT run
cis-cat --benchmark "CIS Ubuntu 22.04" --target host01 --report html
# Output: Pass 142 / Fail 18  →  remediate failed Safeguards
```

### Secure Controls Framework (SCF) — control mapping

**What it does:** The **SCF** is a free "meta-framework" that maps one master set of controls to dozens of frameworks (NIST 800-53, ISO 27002, CIS, PCI DSS, and more), so you implement once and see coverage everywhere.

```text
# Conceptual mapping lookup
SCF control "IAC-06 Multi-Factor Authentication"
  → NIST 800-53 : IA-2
  → ISO 27002   : Identity/authentication control (Technological theme)
  → CIS v8      : Control 6 (Access Control Management)
```

> 💡 **Callout:** NIST also publishes official **OLIR mappings** (Online Informative References) between the Cybersecurity Framework, 800-53, and other standards — another reputable source for cross-framework mapping.

---

## 6. Hands-On / Practice 🧪

**Capstone exercise.** You are the security lead at a mid-size online retailer. Produce a one-page **Control Classification & Mapping worksheet**.

**Part A — Classify six controls** by *category* (managerial / operational / technical / physical) and *primary function* (preventive / detective / corrective / deterrent / compensating / directive). Fill this in yourself first, then check.

| # | Control | Category | Function |
|---|---------|----------|----------|
| 1 | Full-disk encryption on laptops | ? | ? |
| 2 | Quarterly security awareness training | ? | ? |
| 3 | CCTV camera at the data-center door | ? | ? |
| 4 | Restoring servers from nightly backup | ? | ? |
| 5 | Acceptable-Use Policy staff must sign | ? | ? |
| 6 | Extra log monitoring because a legacy app can't be patched | ? | ? |

<details><summary>Suggested answer key</summary>

| # | Category | Function | Why |
|---|----------|----------|-----|
| 1 | Technical | Preventive | Software enforces secrecy before loss |
| 2 | Operational | Directive (also deterrent) | People-run; directs secure behavior |
| 3 | Physical | Detective (also deterrent) | Protects the environment; records events |
| 4 | Technical | Corrective | Reverses damage after an incident |
| 5 | Managerial | Directive | A policy that governs and instructs |
| 6 | Technical | Compensating | Alternative when the primary control (patching) isn't feasible |

</details>

**Part B — Map three controls across frameworks.** For MFA, logging, and asset inventory, name the matching control area in each framework.

<details><summary>Suggested mapping</summary>

| Control | NIST 800-53 (family) | ISO 27002:2022 (theme) | CIS v8 (control) |
|---------|----------------------|------------------------|------------------|
| Multi-factor authentication | IA (Identification & Authentication), e.g. IA-2 | Technological | Control 6 – Access Control Management |
| Audit logging & monitoring | AU (Audit & Accountability) | Technological | Control 8 – Audit Log Management |
| Asset inventory | CM (Configuration Management) / PM | Organizational | Control 1 – Inventory & Control of Enterprise Assets |

</details>

**Deliverable:** the completed two-table worksheet, plus one sentence per row justifying each classification. This proves you can both *classify* and *map* — the exact skills Objective 1.3 tests.

---

## 7. Pitfalls & Best Practices ⚠️

- **Pitfall — treating a framework as a checklist to "pass."** Controls exist to reduce *risk*, not to satisfy an auditor. Always start from a risk assessment. **Best practice:** select controls because they address a real, ranked risk.
- **Pitfall — deploying every control ("more is safer").** Over-control wastes money and slows the business. **Best practice:** tailor. Start from the right baseline/IG and remove what doesn't apply.
- **Pitfall — confusing category with function.** Encryption's *category* is technical; its *function* is preventive. They are different axes. **Best practice:** always state both.
- **Pitfall — undocumented compensating controls.** A compensating control without written justification fails an audit. **Best practice:** document what it replaces and why it's equivalent.
- **Pitfall — re-doing work for each framework.** **Best practice:** map controls once (using SCF or NIST OLIR) so a single implementation earns credit across NIST, ISO, and CIS.
- **Best practice — assign an owner to every control** and test it; an unowned, untested control is a paper control.
- **Best practice — start small if immature.** CIS **IG1** is a legitimate, respected starting point; grow into IG2/IG3.

---

## 8. Key Terms 🔑

- **Security control** — a safeguard (policy, process, or technology) that reduces risk to the CIA of information.
- **Control framework** — an organized, published catalog of controls to select from.
- **CIA triad** — Confidentiality, Integrity, Availability; the goals controls protect.
- **Control category (nature)** — managerial, operational, technical, or physical.
- **Control function** — preventive, detective, corrective, deterrent, compensating, or directive.
- **Compensating control** — an alternative safeguard used when the primary one isn't feasible.
- **NIST SP 800-53** — detailed U.S. control catalog organized into families (AC, AU, IR…).
- **Baseline** — a pre-selected control set for a low/moderate/high impact level (defined in 800-53B).
- **Tailoring** — adjusting a baseline (add/remove/overlay) to fit a specific system.
- **ISO/IEC 27002** — international code of practice explaining how to implement ISO 27001 Annex A controls.
- **ISMS** — Information Security Management System (certified via ISO 27001).
- **ISO 27002:2022 themes** — organizational, people, physical, technological.
- **CIS Controls v8** — 18 prioritized controls of Safeguards from the Center for Internet Security.
- **Implementation Group (IG1/IG2/IG3)** — cumulative maturity tiers for adopting CIS Safeguards.
- **OSCAL** — machine-readable format for NIST control catalogs and assessments.
- **Control mapping** — recording which single control satisfies requirements across multiple frameworks.

---

## 9. Summary & Takeaways ✅

- A **security control** is any safeguard that reduces risk; a **control framework** is a vetted catalog you select from instead of inventing controls.
- Classify every control on **two axes**: its **nature** (managerial, operational, technical, physical) and its **function** (preventive, detective, corrective, deterrent, compensating, directive).
- **NIST SP 800-53** is the detailed catalog: **families** of controls plus **low/moderate/high baselines** that you **tailor**.
- **ISO/IEC 27002:2022** is the code of practice behind ISO 27001, now organized into **four themes** with **attributes**.
- **CIS Controls v8** is the prioritized quick-start: **18 controls** grouped into **cumulative IG1/IG2/IG3**.
- Good control work is a **loop**: assess risk → select a baseline/IG → tailor → implement → monitor → map.
- **Map controls across frameworks** so one implementation satisfies many requirements, and always **document compensating controls**.

**Further reading:**
- NIST SP 800-53 Rev. 5 — *Security and Privacy Controls for Information Systems and Organizations* (with SP 800-53B baselines).
- ISO/IEC 27002:2022 — *Information security controls (code of practice)*, companion to ISO/IEC 27001.
- CIS Critical Security Controls v8 — Center for Internet Security.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What is a security control?
- A. A government agency that audits companies
- B. A safeguard put in place to reduce risk to information and systems
- C. A type of malware
- D. A network cable standard

<details><summary>Answer</summary>

**B.** A control is any safeguard (policy, process, or technology) that reduces risk to the confidentiality, integrity, or availability of information.

</details>

**Q2.** How many controls are in CIS Controls v8?
- A. 20
- B. 14
- C. 18
- D. 53

<details><summary>Answer</summary>

**C.** CIS Controls v8 has **18** controls (reduced from 20 in v7), each made of Safeguards.

</details>

**Q3.** Which framework is a detailed U.S. catalog organized into control families like AC and AU?
- A. ISO/IEC 27002
- B. CIS Controls v8
- C. NIST SP 800-53
- D. PCI DSS

<details><summary>Answer</summary>

**C.** NIST SP 800-53 organizes controls into families identified by two-letter codes (AC, AU, IR, etc.).

</details>

**Q4.** Which of these is a *physical* control?
- A. A firewall
- B. A badge reader on a server-room door
- C. An acceptable-use policy
- D. Full-disk encryption

<details><summary>Answer</summary>

**B.** A badge reader protects the tangible environment, so it is a physical control. Firewalls and encryption are technical; the policy is managerial.

</details>

**Q5.** The CIS Implementation Groups are named:
- A. Basic, Foundational, Organizational
- B. IG1, IG2, IG3
- C. Low, Moderate, High
- D. Bronze, Silver, Gold

<details><summary>Answer</summary>

**B.** CIS uses IG1, IG2, and IG3, which are cumulative maturity tiers.

</details>

### 🟡 Medium

**Q6.** In NIST 800-53, what does *tailoring* a baseline mean?
- A. Buying a subscription to the catalog
- B. Adjusting the selected control set — adding, removing, or applying overlays — to fit the system
- C. Encrypting the control documents
- D. Renaming control families

<details><summary>Answer</summary>

**B.** Tailoring means modifying a chosen baseline (add controls, remove ones that don't apply, apply overlays) so it fits the specific system and its risk.

</details>

**Q7.** ISO/IEC 27002:2022 reorganized its controls into how many themes, and what are they?
- A. 14 domains
- B. 3 tiers: low, moderate, high
- C. 4 themes: organizational, people, physical, technological
- D. 18 controls with Implementation Groups

<details><summary>Answer</summary>

**C.** The 2022 revision grouped controls into four themes: organizational, people, physical, and technological.

</details>

**Q8.** What is the relationship between ISO 27001 and ISO 27002?
- A. They are competing frameworks with no connection
- B. 27001 is the certifiable ISMS standard; 27002 is the code of practice explaining how to implement its controls
- C. 27002 replaced 27001
- D. 27001 is for cloud, 27002 is for on-premises

<details><summary>Answer</summary>

**B.** ISO 27001 defines the certifiable ISMS and lists controls in Annex A; ISO 27002 is the code of practice detailing *how* to implement each control.

</details>

**Q9.** A company can't patch a legacy application, so it adds heavy network monitoring around it. What *function* is that monitoring serving?
- A. Preventive
- B. Deterrent
- C. Compensating
- D. Directive

<details><summary>Answer</summary>

**C.** It's a compensating control — an alternative safeguard used because the primary control (patching) isn't feasible.

</details>

**Q10.** Why do organizations map controls across frameworks?
- A. To make the documents longer
- B. So a single control implementation can satisfy requirements in several frameworks, avoiding duplicate work
- C. Because frameworks legally require it
- D. To delete controls they dislike

<details><summary>Answer</summary>

**B.** Mapping (via tools like the Secure Controls Framework or NIST OLIR) lets one implemented control count toward NIST, ISO, and CIS at once.

</details>

### 🔴 Difficult

**Q11.** A visible CCTV camera at a warehouse entrance is best classified as which category and function(s)?
- A. Technical / preventive only
- B. Physical / deterrent and detective
- C. Managerial / directive
- D. Operational / corrective

<details><summary>Answer</summary>

**B.** A camera protects the physical environment (physical category). Its visibility *deters* intruders and its recording *detects* events — so both deterrent and detective functions apply.

</details>

**Q12.** A small 30-person company with no dedicated security staff wants the most practical starting point. What should they adopt?
- A. NIST 800-53 High baseline
- B. Every control in ISO 27002
- C. CIS Controls v8 Implementation Group 1 (IG1)
- D. Only physical controls

<details><summary>Answer</summary>

**C.** IG1 is the essential cyber-hygiene set designed for small, resource-limited organizations, and is a respected minimum they can grow beyond later.

</details>

**Q13.** During an incident, the team lists four items: (1) MFA that blocked reuse of a stolen password, (2) SIEM alert that flagged the attempt, (3) restoring a database from backup, (4) a login-page warning banner. Match them to functions.
- A. 1 detective, 2 preventive, 3 deterrent, 4 corrective
- B. 1 preventive, 2 detective, 3 corrective, 4 deterrent
- C. 1 corrective, 2 preventive, 3 detective, 4 directive
- D. 1 deterrent, 2 corrective, 3 preventive, 4 detective

<details><summary>Answer</summary>

**B.** MFA stops the attack (preventive), the SIEM alert discovers it (detective), the restore reverses damage (corrective), and the warning banner discourages attackers (deterrent).

</details>

**Q14.** A federal system is categorized as **moderate impact**. The team selects the moderate baseline but the system also processes personal data across public networks. What is the correct next step?
- A. Downgrade to the low baseline to save effort
- B. Ignore it — the baseline is fixed and cannot change
- C. Tailor the moderate baseline by adding cryptographic controls and applying a privacy overlay
- D. Switch entirely to CIS IG1

<details><summary>Answer</summary>

**C.** You start from the moderate baseline, then *tailor* it — adding controls for the specific risk (encryption for data over public networks) and applying a privacy overlay.

</details>

**Q15.** You must map "MFA" across frameworks for an audit. Which set of areas is the most accurate match?
- A. NIST PE family / ISO People theme / CIS Control 3
- B. NIST IA family / ISO Technological theme / CIS Control 6 (Access Control Management)
- C. NIST CP family / ISO Physical theme / CIS Control 1
- D. NIST AU family / ISO Organizational theme / CIS Control 8

<details><summary>Answer</summary>

**B.** MFA is an identification/authentication control: NIST **IA** family (e.g., IA-2), ISO 27002 **Technological** theme, and CIS **Control 6 – Access Control Management**.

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
