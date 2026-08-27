# Contracts, SLAs & Legal Instruments 📜

> **What you'll learn:** how the different vendor agreements (SLA, MOU/MOA, MSA, NDA, BPA, ISA, DPA) work, the security clauses that make them enforceable, and how contracts turn security *expectations* into binding *obligations*.
> **Prerequisites:** the earlier TPRM modules (vendor assessment and ongoing monitoring).

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Governance, Risk & Compliance (CAS-005 Domain 1.0) | 1.4 | Module 03 — Contracts, SLAs & Legal Instruments | Capstone |

---

> 📺 **Watch — top video on this topic:** [![YouTube](https://img.shields.io/badge/▶_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=HSZxjj1YAh8) [Agreement Types - CompTIA Security+ SY0-701 - 5.3](https://www.youtube.com/watch?v=HSZxjj1YAh8)

---

## 1. In Plain English 🗣️

Imagine you hire a company to store all of your customer records in their cloud. You trust them — but trust is not a control. If they leak your data, lose it, or quietly hand it to a subcontractor in another country, "I trusted you" won't protect your customers or save you from a regulator's fine.

A **contract** is how trust gets teeth. It is a written, legally binding promise: *you will do these specific things, to this standard, or there will be consequences.* When you buy a service, the security promises the salesperson made mean nothing until they are written into the paperwork you both sign. Everything in this module is about that paperwork.

Here's the mental model. Different agreements do different jobs, like different tools in a toolbox:

- Some just say **"we intend to work together"** (a handshake in writing — an MOU).
- Some set the **big master rules** for a long relationship (an MSA).
- Some promise **how good the service will be** — 99.9% uptime, a 4-hour response — and pay you back if they miss (an SLA).
- Some keep your **secrets secret** (an NDA).
- Some specifically govern **who may touch your personal data and how** (a DPA).
- Some let two networks **plug into each other safely** (an ISA).

> 💡 **The one idea to hold onto:** a security control you cannot *enforce* is a wish. Contracts are the instrument that converts a security wish ("please encrypt our data") into an enforceable duty ("Vendor shall encrypt all data at rest with AES-256; failure is a material breach"). If it isn't in the contract, you probably can't make them do it.

> 🔗 Related Security+ intro: [Third-Party Risk](../../security-plus-sy0-701/05-security-program-management-oversight/module-03-third-party-risk.md)

---

## 2. Core Concepts 📚

Let's define each agreement type from scratch. First, some plumbing: an agreement is **binding** when a court could force a party to honor it (or pay for breaking it); it's **non-binding** when it only records intent and carries no legal penalty. A **party** is simply a person or organization that signed. A **clause** is a numbered paragraph in the contract that governs one topic.

### SLA — Service Level Agreement

An **SLA (Service Level Agreement)** is the part of an agreement that defines *how good* a service must be, in measurable numbers. It doesn't describe *what* the service is — it describes the promised **service levels**: uptime, response time, resolution time. Crucially, an SLA states what happens when the vendor *misses* a target, usually a **service credit** (money back). SLAs are how availability and support quality become enforceable rather than aspirational.

### MOU / MOA — Memorandum of Understanding / Agreement

A **MOU (Memorandum of Understanding)** is a **non-binding** document that records two parties' shared intent to cooperate. Think of it as a formal handshake: "we plan to work together on X, here's roughly how." It carries no real legal penalty if someone walks away. A **MOA (Memorandum of Agreement)** is a slightly more formal, more specific cousin — it spells out each party's roles and responsibilities in more detail, and can edge toward being binding. Both are common between government agencies, business units, or partners *before* a full contract exists.

### MSA — Master Service Agreement

A **MSA (Master Service Agreement)** is the **master rulebook** for an ongoing relationship. It sets the terms that apply to *all* future work — liability, confidentiality, intellectual property, dispute resolution, security requirements — so you negotiate the hard stuff once. Each specific piece of work is then ordered under it with a short **SOW (Statement of Work)** — a document describing one project's scope, deliverables, and price — without re-negotiating everything. Most enterprise vendor security clauses live in the MSA.

### NDA — Non-Disclosure Agreement

A **NDA (Non-Disclosure Agreement)**, also called a **confidentiality agreement**, legally binds a party not to disclose or misuse **confidential information** shared with them. It's **unilateral** when only one side must keep secrets, or **bilateral/mutual** when both must. NDAs protect things a vendor learns during the engagement — your architecture, source code, customer lists, and especially the results of security assessments and penetration tests.

### BPA — Business Partners Agreement

A **BPA (Business Partners Agreement)** governs a long-term **partnership** where two organizations share risk and reward — for example, a manufacturer and a reseller, or two firms forming a joint venture. It covers ownership stakes, profit/loss sharing, decision rights, and how the partnership can be dissolved. (Note: in US healthcare, "BAA" — Business *Associate* Agreement — is a different HIPAA-specific instrument; don't confuse the two.)

### ISA — Interconnection Security Agreement

An **ISA (Interconnection Security Agreement)** governs the **technical security of a direct connection** between two organizations' systems or networks. When your network plugs into a partner's — a VPN tunnel, a leased line, an API bridge — the ISA specifies the security requirements for that link: encryption, allowed ports, authentication, monitoring, and incident handling for the connection itself. It is the network-level companion to a business MOU/MOA.

### DPA — Data Processing Agreement / Addendum

A **DPA (Data Processing Agreement/Addendum)** is a contract (often attached as an addendum to an MSA) that governs how a vendor processes **personal data** on your behalf. Under privacy law your organization is the **data controller** (you decide why and how data is used) and the vendor is the **data processor** (they act on your instructions). Regulations like the EU's **GDPR (General Data Protection Regulation)** legally *require* a DPA. It fixes what the processor may do with the data, security measures, breach notification, sub-processor rules, and deletion at the end.

#### Summary table

| Agreement | Binding? | Primary purpose | You reach for it when… |
|-----------|----------|-----------------|------------------------|
| **SLA** | Yes (part of a contract) | Guarantee measurable service quality | You need enforceable uptime/response targets |
| **MOU** | No (intent only) | Record shared intent to cooperate | Two parties agree to collaborate, pre-contract |
| **MOA** | Sometimes | Detail each party's roles/responsibilities | You need more specificity than an MOU |
| **MSA** | Yes | Set master terms for an ongoing relationship | You'll do repeated work with one vendor |
| **NDA** | Yes | Protect confidential information | Anyone will see sensitive/proprietary data |
| **BPA** | Yes | Govern a shared-risk business partnership | Two firms form a long-term partnership/venture |
| **ISA** | Yes | Secure a direct system/network interconnection | You physically/logically link networks |
| **DPA** | Yes | Govern processing of personal data | A vendor handles personal data (GDPR, etc.) |

> ⚠️ **Exam trap:** the MOU is the only one on this list that is fundamentally *non-binding*. If a question stresses "no legal enforceability" or "expression of intent," the answer is almost always MOU.

### Key security clauses (the parts that actually protect you)

These clauses appear inside the binding agreements above (usually the MSA/DPA). Learn them — they're the enforcement machinery:

- **Right-to-audit:** grants you the contractual right to inspect the vendor's controls — review evidence, receive their SOC 2 report, or (rarely) conduct an on-site assessment. Without it, the vendor can simply refuse.
- **Breach / incident notification:** obligates the vendor to tell you within a fixed window (e.g., **within 24–72 hours** of discovery) when they suffer a security incident affecting your data. GDPR's own 72-hour clock makes tight notification timelines essential.
- **Security control requirements:** names the specific controls the vendor must maintain — encryption standards, MFA, patching timelines, certifications like **ISO 27001** or **SOC 2**. This is where vague "we take security seriously" becomes concrete obligations.
- **Data ownership, return & destruction:** confirms *your* data stays *yours*, and that on exit the vendor must return it in a usable format and then securely destroy all copies (often with a certificate of destruction).
- **Subcontractor / sub-processor flow-down:** requires the vendor to impose the *same* security obligations on any subcontractor they use — so protections don't evaporate down the chain (the "fourth-party" risk).
- **Compliance obligations:** requires the vendor to maintain and prove compliance with the laws and standards that apply to your data (GDPR, HIPAA, PCI DSS).

### SLA metrics and penalties

SLA promises are only real if they're **measurable** and have **teeth**. Common metrics:

| Metric | Meaning | Typical target |
|--------|---------|----------------|
| **Uptime / availability** | % of time the service is usable | 99.9% ("three nines") |
| **RTO (Recovery Time Objective)** | Max time to restore after an outage | ≤ 4 hours |
| **RPO (Recovery Point Objective)** | Max acceptable data loss, in time | ≤ 15 minutes |
| **MTTR (Mean Time To Repair)** | Average time to fix an incident | ≤ 2 hours |
| **Response time** | Time to acknowledge a ticket | 15 min (Critical) |

When the vendor misses a target, the penalty is usually a **service credit** — a refund of part of the fee — that grows as performance drops (e.g., 10% credit below 99.9% uptime, 25% below 99.0%). For repeated or severe misses, a **termination-for-cause** right lets you exit without penalty.

### Termination and exit clauses

Every contract must plan for the ending. **Termination for convenience** lets either party leave with notice (say, 90 days). **Termination for cause** lets you leave immediately when the other side materially breaches. The **exit clause** (or "off-boarding" / transition-assistance clause) forces the vendor to cooperate during the handoff: return your data, help migrate to a new provider, and destroy their copies. Skipping this is how organizations get held hostage by a vendor at renewal time.

---

## 3. How It Works (Step by Step) ⚙️

Agreements aren't signed once and forgotten — they map onto the **vendor lifecycle**. Here's how a contract slots in and how one security clause is actually enforced end-to-end.

1. **Selection (pre-contract).** You've shortlisted a vendor. Before sharing anything sensitive, both sides sign an **NDA** so the assessment can happen safely. Early cooperation might start with an **MOU**.
2. **Negotiation.** Legal, security, and procurement negotiate the **MSA** (master terms) and attach the **SLA**, **DPA**, and — if networks will connect — the **ISA**. Security's job here is to insert the security clauses (right-to-audit, notification timelines, control requirements, flow-down).
3. **Onboarding.** The signed contract becomes the baseline. Its security control requirements feed your vendor risk register and monitoring plan.
4. **Ongoing management.** You continuously check the vendor against the contract: are SLAs being met? Do quarterly SOC 2 reports arrive? Is notification happening on time?
5. **Enforcement (the moment it matters).** Suppose the vendor is breached. The **incident-notification clause** requires them to notify you within 72 hours. If they notify late, you have documented evidence of a **material breach**, which activates penalties or your **termination-for-cause** right. That is the clause doing its job.
6. **Termination / exit.** When the relationship ends, the **exit clause** forces data return and the **destruction clause** forces secure deletion — verified by a certificate.

```mermaid
flowchart TD
    A[Vendor selected] --> B[Sign NDA<br/>protect info during assessment]
    B --> C[Negotiate MSA + SLA + DPA + ISA<br/>insert security clauses]
    C --> D[Contract signed<br/>obligations become binding]
    D --> E[Onboarding<br/>controls feed risk register]
    E --> F[Ongoing monitoring<br/>SLA met? SOC 2 received?]
    F -->|Vendor breach occurs| G[Incident-notification clause<br/>72-hour timeline triggers]
    G -->|Notified on time| H[Coordinated response<br/>relationship continues]
    G -->|Notified late = material breach| I[Penalties / service credits]
    I --> J[Termination for cause]
    F -->|Relationship ends normally| K[Exit clause<br/>data return + secure destruction]
    J --> K
    H --> F
```

---

## 4. Real-World Examples 🌍

**Example 1 — The cloud SLA that paid out.** A SaaS provider promised 99.9% uptime. A regional outage dropped them to 99.4% for the month. Because the SLA defined the metric *and* the penalty, the customer automatically received a 25% service credit — no argument, no lawyers. The number in the contract did the work.

**Example 2 — GDPR forces a DPA.** A European retailer uses a US analytics vendor to process customer emails and purchase history. Under **GDPR Article 28**, the retailer (controller) *must* have a **DPA** with the vendor (processor). The DPA fixes 72-hour breach notification, forbids using the data for the vendor's own purposes, and requires deletion at contract end. Without it, the retailer itself is non-compliant — regardless of how good the vendor's security is.

**Example 3 — Flow-down catches fourth-party risk.** A payment company vetted its primary vendor thoroughly, but that vendor quietly used an offshore subcontractor with weak controls, and the subcontractor was breached. Because the MSA contained a **subcontractor flow-down** clause requiring identical security obligations on any sub-processor, the primary vendor was contractually liable and had to cover remediation. The clause turned an invisible fourth-party into an accountable one.

**Example 4 — The NDA before the pentest.** A bank commissioned a penetration test of a vendor's platform. A **mutual NDA** was signed first so the vendor could share sensitive architecture and the bank could share the (embarrassing) findings — with both sides legally bound not to leak them.

---

## 5. Tools of the Trade 🧰

Real programs don't manage contracts in email attachments. These are the categories you'll meet.

**Contract Lifecycle Management (CLM) systems** — software that stores contracts, tracks renewal/expiry dates, routes approvals, and flags obligations (like "SOC 2 report due"). Examples: Ironclad, DocuSign CLM, Icertis.

```text
# Conceptual: a CLM tracks obligations and alerts owners
Contract: MSA-2026-ACME
  Renewal date:        2026-12-01   -> alert Procurement 90d prior
  Obligation:          SOC 2 report -> alert Security every quarter
  SLA target:          99.9% uptime -> auto-check against monitoring feed
```

**Clause libraries** — a curated, pre-approved catalog of standard clauses (right-to-audit, notification-timeline, encryption-standard) that legal and security teams drop into new contracts so nothing critical is forgotten and wording stays consistent.

```text
# Conceptual: pull a vetted clause into a draft
> clause insert "incident-notification-72h"
Inserted §9.2: "Vendor shall notify Customer of any Security Incident
affecting Customer Data within seventy-two (72) hours of discovery."
```

**DPA templates** — standardized Data Processing Agreements aligned to GDPR Article 28, often bundled with the **SCCs (Standard Contractual Clauses)** — EU-approved wording that legalizes transferring personal data to countries without an EU adequacy decision.

```text
# Conceptual: a DPA template's required sections
[ ] Roles: Controller = Customer, Processor = Vendor
[ ] Purpose & scope of processing
[ ] Security measures (Art. 32)
[ ] Sub-processor authorization + flow-down
[ ] Breach notification timeline
[ ] Data return & deletion on termination
[ ] Standard Contractual Clauses (for cross-border transfer)
```

**GRC / vendor-risk platforms** — tools like OneTrust, ServiceNow VRM, or Archer that link the signed contract's obligations to your risk register and monitoring so contractual promises and actual control evidence live in one place.

---

## 6. Hands-On / Practice 🧪

**Capstone exercise.** You are the security lead approving a **cloud vendor MSA** for a SaaS that will store customer PII. Produce two deliverables.

### Deliverable A — Security-clause checklist for the cloud vendor MSA

Confirm each clause is present and adequate before you sign:

| # | Clause | Must require | Present? |
|---|--------|--------------|:---:|
| 1 | Right-to-audit | Annual SOC 2 Type II report + on-site audit right on breach | ☐ |
| 2 | Incident notification | Written notice within **72 hours** of discovery | ☐ |
| 3 | Security controls | Encryption at rest (AES-256) & in transit (TLS 1.2+), MFA, ISO 27001 | ☐ |
| 4 | Data ownership | Customer retains full ownership of all data | ☐ |
| 5 | Data return & destruction | Return in usable format + certified destruction within 30 days of exit | ☐ |
| 6 | Sub-processor flow-down | Same obligations on all sub-processors; prior notice of new ones | ☐ |
| 7 | Compliance | Maintain GDPR + applicable regulatory compliance; evidence on request | ☐ |
| 8 | DPA attached | GDPR Art. 28 DPA with SCCs for any cross-border transfer | ☐ |
| 9 | SLA attached | Measurable uptime + response targets with service credits | ☐ |
| 10 | Termination & exit | Termination for cause on material breach + transition assistance | ☐ |

### Deliverable B — Sample SLA with metrics and penalties

```text
SERVICE LEVEL AGREEMENT — Exhibit B to MSA-2026-ACME

1. Availability
   Target: 99.9% monthly uptime (measured at the load balancer).

2. Support Response (time to acknowledge)
   Critical: 15 min | High: 1 hr | Medium: 4 hr | Low: 1 business day

3. Recovery Objectives
   RTO <= 4 hours   RPO <= 15 minutes

4. Security Incident Notification
   Vendor notifies Customer within 72 hours of discovering any incident
   affecting Customer Data.

5. Service Credits (penalties)
   Monthly uptime 99.0%–99.89% ....... 10% of monthly fee
   Monthly uptime 95.0%–98.99% ....... 25% of monthly fee
   Monthly uptime below 95.0% ........ 50% of monthly fee + right to
                                        terminate for cause

6. Measurement & Reporting
   Vendor provides a monthly SLA report by the 5th business day.
   Sustained breach (3 consecutive months) = material breach.
```

**Success criteria:** every checklist row is "present," each SLA metric is *measurable*, and every miss maps to a *defined* penalty. If a metric has no number or a promise has no consequence, it isn't enforceable — fix it before signing.

---

## 7. Pitfalls & Best Practices ⚠️

- **Pitfall: an SLA target with no penalty.** "99.9% uptime" with no service credit is a wish. **Best practice:** every metric gets a defined, escalating consequence.
- **Pitfall: no right-to-audit.** You can't verify controls you have no contractual right to inspect. **Best practice:** always secure at least a right to SOC 2 evidence, and an on-site right triggered by a breach.
- **Pitfall: ignoring the fourth party.** You vetted the vendor but not *their* subcontractors. **Best practice:** mandate subcontractor flow-down and prior notice of new sub-processors.
- **Pitfall: vague notification wording.** "Promptly notify" is unenforceable. **Best practice:** state a hard clock — "within 72 hours of discovery."
- **Pitfall: treating an MOU as a contract.** Relying on a non-binding MOU for a critical dependency leaves you with no legal recourse. **Best practice:** upgrade to an MSA/SLA before you depend on the service.
- **Pitfall: no exit clause.** At renewal the vendor holds your data hostage. **Best practice:** contract data return, transition assistance, and certified destruction *before* you sign.
- **Best practice: match the instrument to the need.** NDA to protect info, DPA for personal data, ISA for network links, MSA for master terms, SLA for measurable quality. Using the wrong one leaves a gap.
- **Best practice: involve security *before* signing.** Security clauses are cheap to add during negotiation and nearly impossible to add after.

---

## 8. Key Terms 🔑

| Term | Definition |
|------|------------|
| **SLA** | Service Level Agreement — defines measurable service quality and penalties for missing it. |
| **MOU** | Memorandum of Understanding — non-binding record of intent to cooperate. |
| **MOA** | Memorandum of Agreement — more formal/specific than an MOU; details each party's roles. |
| **MSA** | Master Service Agreement — master terms governing an ongoing relationship. |
| **SOW** | Statement of Work — describes one project's scope/deliverables under an MSA. |
| **NDA** | Non-Disclosure Agreement — legally binds a party to protect confidential information. |
| **BPA** | Business Partners Agreement — governs a shared-risk business partnership. |
| **ISA** | Interconnection Security Agreement — secures a direct system/network connection. |
| **DPA** | Data Processing Agreement/Addendum — governs a processor's handling of personal data. |
| **Controller / Processor** | The org that decides how personal data is used / the vendor that acts on its instructions. |
| **Right-to-audit** | Contractual right to inspect a vendor's security controls and evidence. |
| **Service credit** | A refund of part of the fee, paid when a vendor misses an SLA target. |
| **Flow-down** | Requiring subcontractors to accept the same obligations as the prime vendor. |
| **RTO / RPO** | Max time to restore service / max acceptable data loss (in time). |
| **SCCs** | Standard Contractual Clauses — EU-approved wording legalizing cross-border data transfer. |
| **Termination for cause** | Right to exit immediately when the other party materially breaches. |

---

## 9. Summary & Takeaways ✅

- A contract is the instrument that converts a security **expectation** into an enforceable **obligation** — if it isn't written, you probably can't enforce it.
- **Match the instrument to the need:** NDA (confidentiality), MOU (non-binding intent), MSA (master terms), SLA (measurable quality), BPA (partnership), ISA (network interconnection), DPA (personal-data processing).
- The **MOU is the odd one out** — it's non-binding; everything else can be enforced.
- **Security clauses are the teeth:** right-to-audit, breach-notification timelines, control requirements, data ownership/return/destruction, subcontractor flow-down, and compliance obligations.
- An **SLA is only real when metrics are measurable and misses carry penalties** (service credits, escalating to termination for cause).
- **Flow-down** closes fourth-party gaps; **exit/destruction clauses** stop vendors from holding your data hostage.
- **GDPR Article 28 legally requires a DPA** when a vendor processes personal data on your behalf.
- **Involve security before signing** — clauses are cheap to add during negotiation and nearly impossible after.

**Further reading:**
- NIST SP 800-161 — *Cybersecurity Supply Chain Risk Management Practices for Systems and Organizations*
- NIST SP 800-35 — *Guide to Information Technology Security Services*
- ISO/IEC 27036 — *Information security for supplier relationships*
- GDPR Article 28 — obligations of the processor and required processor contracts

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** Which agreement defines measurable service quality such as uptime and response time?
- A. NDA
- B. SLA
- C. MOU
- D. BPA

<details><summary>Answer</summary>

**B.** An SLA (Service Level Agreement) defines measurable service levels — uptime, response, resolution — and the penalties for missing them.

</details>

**Q2.** Which agreement is fundamentally **non-binding**, recording only an intent to cooperate?
- A. MSA
- B. DPA
- C. MOU
- D. ISA

<details><summary>Answer</summary>

**C.** An MOU (Memorandum of Understanding) is a non-binding expression of intent; it carries no real legal penalty.

</details>

**Q3.** What is the purpose of an NDA?
- A. Guarantee uptime
- B. Protect confidential information from disclosure
- C. Govern a network interconnection
- D. Set master terms for repeated work

<details><summary>Answer</summary>

**B.** An NDA (Non-Disclosure Agreement) legally binds a party not to disclose or misuse confidential information.

</details>

**Q4.** In an SLA, what is typically paid when the vendor misses a target?
- A. A service credit
- B. A criminal fine
- C. A bonus
- D. Nothing

<details><summary>Answer</summary>

**A.** A service credit refunds part of the fee when the vendor fails to meet an agreed metric.

</details>

**Q5.** Which agreement sets the master terms for an ongoing relationship, under which specific projects are ordered via SOWs?
- A. MOU
- B. MSA
- C. NDA
- D. ISA

<details><summary>Answer</summary>

**B.** The MSA (Master Service Agreement) sets master terms once; each project is ordered under it with a Statement of Work.

</details>

### 🟡 Medium

**Q6.** Which clause forces a vendor to impose the same security obligations on any subcontractor it uses?
- A. Right-to-audit
- B. Subcontractor flow-down
- C. Termination for convenience
- D. Service credit

<details><summary>Answer</summary>

**B.** Flow-down requires subcontractors (fourth parties) to accept the same obligations, so protections don't evaporate down the chain.

</details>

**Q7.** Under GDPR, when a vendor processes personal data on your behalf, which document is legally required?
- A. MOU
- B. BPA
- C. DPA
- D. SLA

<details><summary>Answer</summary>

**C.** GDPR Article 28 requires a DPA (Data Processing Agreement) between the controller and the processor.

</details>

**Q8.** Which clause gives you the contractual right to review a vendor's SOC 2 report or inspect their controls?
- A. Right-to-audit
- B. Exit clause
- C. Force majeure
- D. Indemnification

<details><summary>Answer</summary>

**A.** The right-to-audit clause grants inspection rights; without it the vendor can simply refuse to show evidence.

</details>

**Q9.** What does an ISA specifically govern?
- A. The confidentiality of shared secrets
- B. The security of a direct system/network interconnection
- C. Profit-sharing between partners
- D. Non-binding intent to collaborate

<details><summary>Answer</summary>

**B.** An ISA (Interconnection Security Agreement) governs the technical security of a direct connection between two organizations' systems.

</details>

**Q10.** Why must an SLA metric include a defined penalty to be effective?
- A. Regulators require exactly three penalties
- B. Without a consequence the target is an unenforceable wish
- C. Penalties reduce the vendor's taxes
- D. It converts the SLA into an MOU

<details><summary>Answer</summary>

**B.** A measurable target with no consequence for missing it cannot be enforced — the penalty (service credit, termination for cause) is what gives it teeth.

</details>

### 🔴 Difficult

**Q11.** Scenario: Before sharing sensitive architecture diagrams with a prospective vendor for a security assessment — but before any contract exists — which agreement should you sign first?
- A. SLA
- B. NDA
- C. MSA
- D. BPA

<details><summary>Answer</summary>

**B.** An NDA protects the confidential information exchanged during pre-contract due diligence, before the full MSA is negotiated.

</details>

**Q12.** Scenario: Your EU retailer uses a US vendor to process customer purchase history, and the data will physically leave the EU. Beyond a DPA, which additional instrument legalizes the cross-border transfer?
- A. MOU
- B. Standard Contractual Clauses (SCCs)
- C. SOW
- D. ISA

<details><summary>Answer</summary>

**B.** Standard Contractual Clauses (SCCs) are EU-approved wording that legalizes transferring personal data to a country without an EU adequacy decision; they are attached alongside the DPA.

</details>

**Q13.** Scenario: A vendor suffers a breach affecting your customer data but only tells you 10 days later. Your contract required notice "within 72 hours of discovery." What has occurred and what does it enable?
- A. Nothing — notification timing is advisory
- B. A material breach, enabling penalties and possible termination for cause
- C. An automatic SLA credit with no other effect
- D. A conversion of the MSA into an MOU

<details><summary>Answer</summary>

**B.** Late notification violates the notification clause, constituting a material breach that documents grounds for penalties and your termination-for-cause right.

</details>

**Q14.** Scenario: Two firms want a manufacturer-reseller partnership sharing profit, loss, and decision rights over several years. Which agreement fits best?
- A. NDA
- B. SLA
- C. BPA
- D. ISA

<details><summary>Answer</summary>

**C.** A BPA (Business Partners Agreement) governs a long-term shared-risk partnership, including ownership stakes and profit/loss sharing.

</details>

**Q15.** Scenario: You are ending a contract with a cloud provider that still holds your data. Which combination of clauses ensures you get your data back and that their copies are destroyed?
- A. Right-to-audit and force majeure
- B. Exit/transition clause and data return-and-destruction clause
- C. SLA service credits and MOU
- D. Flow-down and indemnification

<details><summary>Answer</summary>

**B.** The exit/transition clause forces cooperation and data return in a usable format; the return-and-destruction clause forces secure deletion of the vendor's copies (with a certificate).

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