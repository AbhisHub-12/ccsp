# Vendor Risk Lifecycle & Tiering 🤝

> **What you'll learn:** how to manage the risk a vendor brings across its whole life with you — from first thinking about hiring them to shutting them off — and how to size your effort to the risk with tiering.
> **Prerequisites:** the risk-management modules.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Governance, Risk & Compliance (CAS-005 Domain 1.0) | 1.4 | Module 01 — Vendor Risk Lifecycle & Tiering | Capstone |

---

> 📺 **Watch — top video on this topic:** [![YouTube](https://img.shields.io/badge/▶_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=oZtYLDr_6hg) [TPRM - Vendor Tiering Explained: Smart Risk Management for Third-Party Vendors](https://www.youtube.com/watch?v=oZtYLDr_6hg)

---

## 1. In Plain English 🗣️

Almost no organization does everything itself. You pay a **cloud provider** to host your servers, a **payroll company** to pay your staff, a **marketing tool** to email your customers, and a **cleaning firm** to sweep the office at night. Every one of these is a **third party** — an outside company you rely on to run your business.

Here's the uncomfortable truth: **when you hand a third party your data, your systems, or your building keys, you also hand them a piece of your risk.** If your payroll vendor gets hacked, *your* employees' bank details leak. If your cloud host goes down, *your* website goes down. The attacker never had to break through your front door — they walked in through your supplier's.

> 🔑 **Key idea:** You can outsource the *work*, but you can never outsource the *risk* or the *accountability*. Regulators and customers will still blame you.

**Third-Party Risk Management (TPRM)** is the discipline of finding, sizing, and controlling the risk that outside companies bring to you. And because you might have hundreds or thousands of vendors, you can't treat them all the same. A vendor holding millions of customer credit cards deserves far more scrutiny than the company that refills your coffee machine. Sorting vendors by how much risk they carry is called **tiering**, and doing more work on the risky ones and less on the harmless ones is called a **risk-based approach**. This module ties it all together into a repeatable **lifecycle** — a cradle-to-grave process every vendor passes through.

---

## 2. Core Concepts 📚

### Third party (and the supply chain)

A **third party** is any external organization that provides you a product or service. *You* are the first party; your *customer* is the second party; the supplier is the **third party**. If your vendor uses *their own* suppliers who also touch your data, those are **fourth parties**, and the whole chain of who-relies-on-whom is your **supply chain**. Attacks that come in through this chain are called **supply-chain attacks**, and they are one of the fastest-growing threat categories.

> 🔑 **Key idea:** Third parties are a major attack surface because they multiply your exposure. You harden your own network, but every vendor connection is a new door — and you don't control the lock.

### Third-Party Risk Management (TPRM)

**TPRM** is the program of policies, people, and processes for identifying and controlling risk from third parties throughout the relationship. When the third party specifically supplies goods/services under contract, it's often called **Vendor Risk Management (VRM)** — the terms overlap heavily; TPRM is the broader umbrella (it includes partners, agents, and non-contracted parties too).

### The types of risk a vendor introduces

Vendors don't just bring *cyber* risk. Define these on first use:

- **Cybersecurity risk** — the vendor is breached and your data/systems are exposed.
- **Operational risk** — the vendor fails to deliver (outage, bankruptcy) and your business stalls.
- **Compliance/regulatory risk** — the vendor mishandles data and *you* violate a law (e.g., GDPR, PCI DSS).
- **Reputational risk** — the vendor does something embarrassing and your brand takes the hit.
- **Financial/concentration risk** — you depend so heavily on one vendor that losing them is catastrophic. **Concentration risk** is when too many eggs sit in one basket.

### Inherent risk vs. residual risk

- **Inherent risk** — the risk *before* any controls, based purely on what the vendor does for you. A vendor storing your customer database has high inherent risk no matter how good their security is, simply because of what's at stake.
- **Residual risk** — the risk that *remains after* controls (their security program, your contract terms) are applied.

**Tiering is based on inherent risk.** You decide how much attention a vendor needs by asking "how bad could this be?" *before* you even look at how good their security is.

### Inherent-risk tiering

**Tiering** places each vendor into a band (Tier 1 / 2 / 3, or Critical / High / Medium / Low) using a few plain factors:

| Factor | Question you ask | Higher tier if… |
|--------|------------------|-----------------|
| **Data sensitivity** | What data do they access? | They touch PII, PHI, cardholder data, or secrets |
| **Business criticality** | Can we operate without them? | They run a core process (payments, production) |
| **Connectivity / access** | How deep is their access? | Network connection, admin credentials, or they host our systems |
| **Spend / dependency** | How much do we rely on them? | High spend, single-source, hard to replace |
| **Regulatory scope** | Do they put us in scope of a law? | They process regulated data (GDPR/HIPAA/PCI) |

A worked scoring model:

| Tier | Typical vendor | Inherent risk | Diligence effort |
|------|----------------|---------------|------------------|
| **Tier 1 — Critical** | Cloud host, payment processor, EHR system | Accesses sensitive data *and* core to operations | Deep: full security assessment, SOC 2 review, contract clauses, annual reassessment, monitoring |
| **Tier 2 — High/Moderate** | Marketing platform, HR SaaS | Some sensitive data OR moderate operational role | Standard questionnaire, evidence review, biennial reassessment |
| **Tier 3 — Low** | Office supplies, coffee service | No sensitive data, easily replaced | Light-touch: attestation or basic checklist |

> 💡 **Tip:** Data sensitivity + connectivity usually dominate the score. A tiny-spend vendor with admin access to your servers is still Tier 1.

### The vendor inventory (register)

The **vendor inventory** — also called the **vendor register** or third-party register — is the master list of every vendor, what they do, what data they touch, their tier, their owner, and their assessment status. **You cannot manage risk you can't see.** Most breaches involving "forgotten" vendors happen because they were never on the list.

### Risk-based approach

A **risk-based approach** means spending effort *proportional to the tier*. You don't run a 400-question assessment on the coffee vendor; you save that for Tier 1. This keeps the program scalable and keeps the business from grinding to a halt.

### Roles

- **Business owner** — the person inside your org who *wants* and *uses* the vendor. Owns the business justification and accepts residual risk.
- **Vendor / relationship manager** — manages the day-to-day relationship, contract, and performance (SLAs).
- **Security / TPRM team** — runs the assessments, sets the tiering rules, and advises on risk. They *inform*; they don't usually *own* the risk decision.

> 🔑 **Key idea:** The **business owner accepts the risk**; the **TPRM team measures it**. Separating these keeps security from becoming the "department of no."

> 🔗 Related Security+ intro: [Third-Party Risk](../../security-plus-sy0-701/05-security-program-management-oversight/module-03-third-party-risk.md)

---

## 3. How It Works (Step by Step) ⚙️

The **vendor risk lifecycle** is the repeatable path every vendor travels.

1. **Needs / planning.** The business identifies a need. Before shopping, define *what data and access* the vendor will require. This early input drives the eventual tier — decide the tier as soon as you know the data/access, not after signing.

2. **Due diligence.** Investigate the vendor's ability to protect you, scaled to the tier. Tools: a **security questionnaire** (e.g., **SIG** — Standardized Information Gathering), review of their **SOC 2 Type II** report (an independent audit of their controls), certifications (**ISO 27001**), financial health, and past breach history. High tier = deeper diligence.

3. **Contracting.** Bake protections into the legal agreement: a **Data Processing Agreement (DPA)**, security requirements, **right-to-audit** clause, **breach-notification** timelines, **SLAs** (Service-Level Agreements — measurable performance promises), subcontractor (fourth-party) limits, and exit/data-return terms.

4. **Onboarding.** Provision *least-privilege* access, exchange security contacts, register the vendor in the inventory with its tier and owner, and set the reassessment cadence.

5. **Ongoing monitoring.** Risk isn't a one-time snapshot. Reassess on a tier-based schedule, watch **continuous monitoring** feeds (breach news, security-rating services), track SLA performance, and re-tier if their role changes.

6. **Offboarding / termination.** When the relationship ends, **revoke all access**, confirm **data destruction/return** (get it in writing), close network connections, and update the inventory. Forgotten access and orphaned data are classic post-termination breach causes.

> ⚠️ **Warning:** The most-skipped stage is offboarding. A vendor you fired last year may still have live VPN credentials and a copy of your customer list. Always close the loop.

```mermaid
flowchart TD
    A[1 Needs / Planning<br/>define data + access] --> B[2 Due Diligence<br/>scaled to tier]
    B --> C[3 Contracting<br/>DPA, SLAs, right-to-audit]
    C --> D[4 Onboarding<br/>least-privilege, add to register]
    D --> E[5 Ongoing Monitoring<br/>reassess by tier]
    E -->|role or data changes| T[Re-tier]
    T --> E
    E --> F[6 Offboarding / Termination<br/>revoke access, destroy data]
    B -.->|assign inherent-risk tier| E
```

---

## 4. Real-World Examples 🌍

**The Target breach (2013) — the textbook supply-chain compromise.** Attackers did not attack Target directly. They phished **Fazio Mechanical**, a small HVAC (heating/air-conditioning) contractor that had remote access to Target's network for billing and monitoring. Using the contractor's stolen credentials, the attackers pivoted into Target's payment systems and stole roughly **40 million payment cards**. The lessons map straight onto this module: a *low-spend* vendor (an HVAC firm) had *high connectivity* (network access), which should have made it a **high inherent-risk tier** — but it wasn't treated that way. Least-privilege segmentation and proper tiering would have contained the blast.

**The MOVEit / Clop campaign (2023).** Attackers exploited a flaw in **MOVEit**, a file-transfer product used by thousands of organizations to move sensitive data. Because so many companies (and *their* vendors — fourth parties) used it, a single software vulnerability cascaded into data theft affecting **hundreds of organizations and tens of millions of people**. This shows **concentration risk** and **fourth-party risk**: you may have never bought MOVEit, yet a vendor of *yours* did, and your data went out the door.

> 💡 **Tip:** Both cases prove tiering must weigh *access* and *data*, not just *spend*. Cheap vendors can be your biggest risk.

---

## 5. Tools of the Trade 🧰

**TPRM platforms** automate the inventory, questionnaires, scoring, and monitoring. You do *not* need to memorize brands for the exam — know what the category does.

- **OneTrust / Prevalent (Mitratech) / ProcessUnity / Venminder** — end-to-end TPRM suites. They host the vendor register, send questionnaires, auto-score inherent risk into tiers, store evidence (SOC 2 reports), and schedule reassessments.
  - *Usage snippet:* Create vendor → answer 5 inherent-risk questions → platform assigns Tier → auto-sends the tier-appropriate questionnaire.

- **Security-rating services (BitSight, SecurityScorecard, UpGuard)** — continuously scan a vendor's *external* footprint (exposed services, breach signals) and give a letter/number rating for ongoing monitoring.
  - *Usage snippet:* Add vendor domain → receive an A–F rating + alerts when it drops.

- **Standardized questionnaires (Shared Assessments SIG, CAIQ for cloud)** — pre-built control questionnaires so you don't reinvent the wheel and vendors can reuse answers.
  - *Usage snippet:* Send **SIG Lite** to Tier 3, full **SIG** to Tier 1.

- **The humble spreadsheet** — a perfectly valid *starter* vendor inventory. Columns you must have:

```text
Vendor | Service | Data accessed | Connectivity | Annual spend |
Business owner | Tier | Last assessed | Next review | Status
```

> 💡 **Tip:** Start with a spreadsheet inventory. A clean, complete register beats an expensive platform full of gaps.

---

## 6. Hands-On / Practice 🧪

**Capstone exercise — build a vendor inventory and tier three vendors.**

**Deliverable:** a small vendor register plus a one-line tiering justification for each vendor.

**Step 1 — Build the register.** Create a table with these columns: *Vendor, Service, Data accessed, Connectivity, Annual spend, Business owner, Tier, Justification.*

**Step 2 — Score three sample vendors** against the tiering factors (data sensitivity, criticality, connectivity, spend):

| Vendor | Service | Data accessed | Connectivity | Spend |
|--------|---------|---------------|--------------|-------|
| **CloudHost Inc.** | Hosts our production app + customer DB | All customer PII + credentials | Runs our infrastructure | $500k/yr |
| **MailBlast** | Sends marketing emails | Customer names + email addresses | API integration, no network access | $30k/yr |
| **BeanThere Coffee** | Refills office coffee machines | None | None (physical, escorted) | $4k/yr |

**Step 3 — Assign and justify:**

<details><summary>Model answer</summary>

| Vendor | Tier | Justification |
|--------|------|--------------|
| CloudHost Inc. | **Tier 1 — Critical** | Hosts production + all customer PII/credentials; total operational dependency. Highest data sensitivity, criticality, and connectivity. → Full assessment, SOC 2 review, DPA + right-to-audit, annual reassessment, continuous monitoring. |
| MailBlast | **Tier 2 — Moderate** | Holds limited PII (names/emails) via API; recoverable if lost. → Standard questionnaire + DPA, biennial reassessment. |
| BeanThere Coffee | **Tier 3 — Low** | No data, no logical access, trivially replaceable. → Light attestation only. |

**The teaching point:** spend is the *weakest* signal. BeanThere is spend-comparable-order-of-magnitude to nobody critical, and CloudHost's tier is driven by data + access, not its price tag. If a low-spend vendor had *network access* (like Target's HVAC firm), it would jump to Tier 1.

</details>

**Stretch goal:** add a *reassessment cadence* column (Tier 1 = annual, Tier 2 = every 2 years, Tier 3 = at renewal) and an *offboarding checklist* (revoke access, destroy data, close connection).

---

## 7. Pitfalls & Best Practices ⚠️

- ⚠️ **Judging risk by spend alone.** The cheapest vendor can hold your crown jewels (Target's HVAC contractor). Weight *data* and *access* heavily.
- ⚠️ **An incomplete inventory.** "Shadow" vendors bought by a department on a credit card never get assessed. Best practice: route all vendor purchases through the register.
- ⚠️ **Treating diligence as one-and-done.** A clean SOC 2 from two years ago tells you little today. Reassess on a tier-based cadence and monitor continuously.
- ⚠️ **Ignoring fourth parties.** Your vendor's vendors can breach you (MOVEit). Ask about subcontractors in contracts.
- ⚠️ **Forgetting offboarding.** Revoke access and confirm data destruction *in writing* the day the relationship ends.
- ✅ **Best practice: right-size the effort.** A risk-based approach keeps security scalable and keeps the business moving.
- ✅ **Best practice: separate roles.** Business owner accepts risk; TPRM team measures it; relationship manager runs the day-to-day.
- ✅ **Best practice: put teeth in contracts.** Right-to-audit, breach-notification windows, and exit clauses are your leverage once the ink is dry.

---

## 8. Key Terms 🔑

- **Third party** — an external organization supplying you a product/service.
- **Fourth party** — your vendor's vendor; part of your supply chain.
- **TPRM / VRM** — Third-Party (Vendor) Risk Management; the program to control vendor risk.
- **Supply-chain attack** — an attack that reaches you *through* a vendor.
- **Inherent risk** — risk before controls; the basis for tiering.
- **Residual risk** — risk remaining after controls.
- **Tiering** — banding vendors by inherent risk to size the effort.
- **Vendor inventory / register** — the master list of all vendors and their attributes.
- **Risk-based approach** — effort proportional to tier.
- **Due diligence** — investigating a vendor's ability to protect you.
- **SOC 2 Type II** — independent audit report on a vendor's controls over time.
- **SIG** — Standardized Information Gathering questionnaire (Shared Assessments).
- **DPA** — Data Processing Agreement; contractual data-protection terms.
- **SLA** — Service-Level Agreement; measurable performance promise.
- **Right-to-audit** — contract clause letting you inspect the vendor.
- **Concentration risk** — over-reliance on a single vendor.
- **Continuous monitoring** — ongoing watch on a vendor's risk posture.

---

## 9. Summary & Takeaways ✅

- You can outsource work, but **the risk and accountability stay with you** — third parties are a major, growing attack surface.
- **TPRM** manages that risk across a **lifecycle**: needs → due diligence → contracting → onboarding → ongoing monitoring → offboarding.
- **Tier vendors by inherent risk** using data sensitivity, business criticality, connectivity, and spend — with *data and access* weighted most heavily.
- A **vendor inventory** is the foundation: you can't manage what you can't see.
- Take a **risk-based approach** — deep effort on Tier 1, light touch on Tier 3 — so the program scales.
- Split the **roles**: business owner accepts risk, relationship manager runs it, TPRM team measures it.
- **Contracts** (DPA, right-to-audit, breach notice, exit terms) are your enforcement mechanism.
- **Offboarding** is the most-forgotten and most-dangerous stage — always revoke access and confirm data destruction.

**Further reading:**
- **Shared Assessments** — the SIG questionnaire and TPRM best-practice framework.
- **NIST SP 800-161** — Cybersecurity Supply Chain Risk Management Practices for Systems and Organizations.
- **ISO/IEC 27036** — Information security for supplier relationships.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What does TPRM stand for?
- A. Total Product Risk Model
- B. Third-Party Risk Management
- C. Threat Prevention & Response Method
- D. Trusted Partner Registration Mandate

<details><summary>Answer</summary>

**B.** TPRM is Third-Party Risk Management — the discipline of controlling risk from outside vendors.

</details>

**Q2.** Which document is the master list of all your vendors?
- A. The SLA
- B. The DPA
- C. The vendor inventory / register
- D. The SOC 2 report

<details><summary>Answer</summary>

**C.** The vendor inventory (register) records every vendor, its tier, owner, and status. You can't manage what you can't see.

</details>

**Q3.** Tiering a vendor is based primarily on which kind of risk?
- A. Residual risk
- B. Inherent risk
- C. Reputational risk only
- D. Financial audit risk

<details><summary>Answer</summary>

**B.** Tiering uses inherent risk — the risk before controls, based on what the vendor does for you.

</details>

**Q4.** Which is the correct order of the vendor risk lifecycle?
- A. Contracting → planning → monitoring → offboarding
- B. Needs/planning → due diligence → contracting → onboarding → ongoing monitoring → offboarding
- C. Onboarding → due diligence → planning → termination
- D. Monitoring → contracting → planning → onboarding

<details><summary>Answer</summary>

**B.** The lifecycle runs needs/planning → due diligence → contracting → onboarding → ongoing monitoring → offboarding/termination.

</details>

**Q5.** In a risk-based approach, where do you spend the most assessment effort?
- A. On every vendor equally
- B. On the lowest-spend vendors
- C. On the highest-tier (most critical) vendors
- D. Only on new vendors

<details><summary>Answer</summary>

**C.** Effort is proportional to tier — deepest on Tier 1/critical vendors, lightest on Tier 3.

</details>

### 🟡 Medium

**Q6.** A vendor with a spotless, current SOC 2 report still counts as high risk to tier because tiering is based on inherent risk. Which statement best explains this?
- A. SOC 2 reports are unreliable
- B. Inherent risk reflects what's at stake before controls, regardless of how good the vendor's security is
- C. Tiering ignores security entirely
- D. Residual risk is always higher than inherent risk

<details><summary>Answer</summary>

**B.** Inherent risk is "how bad could this be?" before controls. A vendor holding your entire customer database is high inherent risk even with excellent security.

</details>

**Q7.** Which vendor factor did the Target breach most clearly show organizations underweight?
- A. Annual spend
- B. Connectivity / network access
- C. Vendor headcount
- D. Contract length

<details><summary>Answer</summary>

**B.** A low-spend HVAC contractor had deep network connectivity. Connectivity and access — not spend — drove the true risk.

</details>

**Q8.** A department buys a SaaS tool on a corporate card without telling security. What TPRM problem is this?
- A. Concentration risk
- B. An incomplete vendor inventory (shadow vendor)
- C. Residual risk
- D. A fourth-party breach

<details><summary>Answer</summary>

**B.** An unregistered "shadow" vendor never gets assessed. Route all vendor purchases through the register to prevent this.

</details>

**Q9.** Who should formally accept the residual risk of using a vendor?
- A. The security/TPRM team
- B. The vendor
- C. The business owner
- D. The auditor

<details><summary>Answer</summary>

**C.** The business owner accepts the risk; the TPRM team measures and advises but does not own the acceptance decision.

</details>

**Q10.** Which contract clause lets you inspect a vendor's security controls yourself?
- A. SLA
- B. Right-to-audit
- C. DPA
- D. NDA

<details><summary>Answer</summary>

**B.** A right-to-audit clause grants you the ability to inspect the vendor. (A DPA covers data handling; an SLA covers performance.)

</details>

### 🔴 Difficult

**Q11.** A vendor costs only $4k/year but has been granted standing VPN access to your internal network for maintenance. How should you tier it, and why?
- A. Tier 3 — Low, because spend is trivial
- B. Tier 1 — Critical, because deep connectivity is a high-impact access path regardless of spend
- C. Tier 2 — Moderate, averaging low spend with high access
- D. It doesn't need tiering because it holds no data

<details><summary>Answer</summary>

**B.** Connectivity dominates. Standing network access is a Target-style attack path, so this is Tier 1 despite the tiny spend. Also apply least-privilege to reduce that access.

</details>

**Q12.** Your data was stolen through MOVEit, a product you never purchased — one of your vendors used it. Which two risk concepts does this illustrate?
- A. Residual risk and reputational risk
- B. Fourth-party risk and concentration risk
- C. Inherent risk and SLA breach
- D. Onboarding risk and offboarding risk

<details><summary>Answer</summary>

**B.** The breach came through your vendor's vendor (fourth-party risk), and the widespread use of one product magnified impact (concentration risk).

</details>

**Q13.** You are designing reassessment cadences for 2,000 vendors with a small team. Which approach best embodies a risk-based approach?
- A. Reassess all 2,000 annually with the same full questionnaire
- B. Reassess only when a vendor requests it
- C. Annual deep reassessment for Tier 1, biennial standard for Tier 2, at-renewal light-touch for Tier 3, plus continuous monitoring on critical vendors
- D. Reassess only vendors that have already had a breach

<details><summary>Answer</summary>

**C.** Cadence scales with tier — deepest and most frequent on Tier 1, lightest on Tier 3 — which keeps a small team effective without stalling the business.

</details>

**Q14.** Six months after terminating a vendor, an attacker uses that vendor's still-active credentials to reach your systems. Which lifecycle failure is the root cause?
- A. Weak due diligence
- B. Missing right-to-audit clause
- C. Incomplete offboarding (access not revoked, connection not closed)
- D. Wrong tier assignment

<details><summary>Answer</summary>

**C.** Offboarding failed — access and connections must be revoked and data destruction confirmed the day the relationship ends. It's the most-skipped and most-dangerous stage.

</details>

**Q15.** A Tier 2 marketing vendor is given a new role: it will now integrate directly with your production payment system and access cardholder data. What is the correct TPRM action?
- A. No change; it was already assessed
- B. Re-tier the vendor (likely to Tier 1), run tier-appropriate due diligence, update contract clauses (DPA/PCI), and reset the monitoring cadence
- C. Terminate the vendor immediately
- D. Move it to Tier 3 since it's an existing relationship

<details><summary>Answer</summary>

**B.** A change in data/access changes inherent risk, so re-tier and repeat the lifecycle steps proportional to the new tier. Ongoing monitoring exists precisely to catch these role changes.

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