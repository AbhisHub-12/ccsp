# Audit Fundamentals & Types 🔍

> **What you'll learn:** what a security audit actually is, who is qualified to run one, and how to tell first-, second-, and third-party audits apart.
> **Prerequisites:** the compliance modules.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Governance, Risk & Compliance (CAS-005 Domain 1.0) | 1.3 | Module 01 — Audit Fundamentals & Types | Capstone |

---

> 📺 **Watch — top video on this topic:** [![YouTube](https://img.shields.io/badge/▶_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=1OJYbr7WcCU) [First Party Audit, Second Party Audit and Third Party Audit Explained](https://www.youtube.com/watch?v=1OJYbr7WcCU)

---

> 🔗 Related Security+ intro: [Audits and Assessments](../../security-plus-sy0-701/05-security-program-management-oversight/module-05-audits-and-assessments.md)

---

## 1. In Plain English 🗣️

Imagine you tell everyone your house is safe: the doors lock, the alarm works, and only family has keys. That's a **claim**. Now imagine a stranger with no stake in your household comes over, tries every door, checks the alarm log, and counts exactly how many keys exist and who holds them. That's an **audit** — an independent check that verifies your claim is actually true.

A **security audit** (also called an **IT audit** or **information systems audit**) is a structured, evidence-based examination that verifies whether an organization's security **controls** — the safeguards it says protect its data and systems — genuinely exist and genuinely work. The key word is *independent*. If you check your own homework and give yourself an A, nobody believes you. An audit's whole value comes from being done by someone whose paycheck and reputation don't depend on the answer being "everything's fine."

> 🔑 **Key idea:** An audit is **independent verification** that controls exist *and* operate effectively. Not a promise, not an opinion — evidence.

The rest of this module answers three practical questions: *What* is being verified, *who* is trusted to verify it, and *how much independence* they have. Those three questions are exactly what the "first-party / second-party / third-party" labels describe.

---

## 2. Core Concepts 📚

### What an audit is (and what it produces)

A **control** is any measure — technical, administrative, or physical — designed to reduce risk. Examples: requiring multi-factor authentication (technical), a policy forbidding shared passwords (administrative), a locked server-room door (physical).

An audit does two things for each control in scope:

1. **Tests design** — is the control *capable* of doing its job on paper? (A password policy that allows "1234" is badly designed.)
2. **Tests operating effectiveness** — did it *actually* work over a period of time? (Auditors pull evidence: logs, tickets, screenshots, config exports, sign-off records.)

The output is an **audit report**: a formal document listing what was examined, the **evidence** gathered, any **findings** (gaps where the control failed or was missing), and an overall conclusion or **opinion**.

> 🔑 **Key idea:** Auditors don't fix anything. They *observe, test, and report*. Fixing (remediation) is management's job.

### Audit vs. assessment vs. examination

These three words get used loosely, but the exam expects you to know the difference.

| Term | What it is | Who says whether you "pass" | Formality |
|------|-----------|------------------------------|-----------|
| **Assessment** | A broad, often internal review to *understand* current state and find improvement opportunities. Advisory in tone. | Usually no pass/fail — it's a gap analysis. | Lower; flexible scope |
| **Audit** | A formal comparison of reality against a defined **standard** or set of criteria, producing findings and an opinion. | Yes — findings are pass/fail against criteria. | High; disciplined evidence rules |
| **Examination** | An in-depth, procedures-driven engagement (the term the **AICPA** uses for the highest level of assurance, e.g., a SOC 2 Type II). | Yes — results in a formal attestation. | Highest; strict professional standards |

> 💡 **Tip:** An assessment asks *"where are we?"* An audit asks *"do we conform — yes or no?"* An examination is a rigorous audit performed under a professional attestation standard.

### Assurance audit vs. compliance audit

Two common *purposes* an audit can serve:

- **Compliance audit** — checks whether you meet a *specific external requirement*: a law, a regulation, or a contract. The question is narrow: *"Do we follow PCI DSS?"* Pass/fail against that rulebook.
- **Assurance audit** — provides *confidence to a stakeholder* (a board, a customer, an investor) that controls are sound overall. Broader in intent; the deliverable is trust, not just a compliance checkbox.

> 🔑 **Key idea:** Compliance = "Are we obeying the rule?" Assurance = "Can a third party trust our controls?" A SOC 2 report is assurance; a PCI DSS assessment is compliance. They often overlap.

### Internal vs. external audit

This axis is about *who employs the auditor*.

| | **Internal audit** | **External audit** |
|---|---|---|
| Who performs it | Employees of the organization (the internal audit function) | People from *outside* the organization |
| Primary goal | Improve operations, strengthen controls, advise management | Give an independent opinion to outsiders (regulators, customers, the public) |
| Reports to | The **audit committee** of the board (for independence) | Whoever commissioned them; findings go to external stakeholders |
| Independence | Independent *within* the company, but still on the payroll | Independent of the company entirely |
| Example | Company's own IT-audit team reviewing access controls quarterly | A certification body auditing you for ISO 27001 |

> ⚠️ **Warning:** "Internal" does **not** mean "not independent." A well-run internal audit function reports to the board's audit committee, *not* to the CISO or CIO it audits — precisely so it can raise uncomfortable findings without fear of its own management.

### First-party, second-party, third-party audits

This axis is about *the relationship between the auditor and the audited*. It's the most heavily tested concept in this module.

| Type | Who audits whom | Independence | Typical purpose | Example |
|------|-----------------|--------------|-----------------|---------|
| **First-party (internal / self-audit)** | The organization audits **itself** | Lowest (same entity) | Readiness, self-improvement, pre-check before an external audit | Your internal audit team reviews your own ISO 27001 controls |
| **Second-party (customer audits supplier)** | A **customer** audits its **supplier / vendor** (or a party hired by the customer) | Medium (auditor has a stake — they're the buyer) | Vendor qualification, supply-chain assurance, contract verification | A bank audits a cloud vendor before signing |
| **Third-party (independent / certification body)** | An **independent** body with **no stake** in either side | Highest | Certification, attestation, regulatory sign-off | An accredited registrar audits you for ISO 27001 certification |

> 🔑 **Key idea:** Count the parties. **First** = you and you (self). **Second** = you and your customer (they audit you, or you audit your supplier). **Third** = a neutral outsider who benefits from neither outcome. More parties of separation = more independence = more trust in the result.

Note the overlap: a **first-party audit is an internal audit**. **Second- and third-party audits are both external audits** — the difference between them is whether the auditor has a commercial stake (second) or is fully neutral (third).

### Auditor independence and objectivity

Two related-but-distinct pillars:

- **Independence** — a *structural* condition: the auditor has no financial, personal, or reporting relationship that could bias them. (Example rule: an external audit firm can't also be paid to build the very controls it audits.)
- **Objectivity** — a *mental* attitude: the auditor keeps an unbiased, evidence-first mindset and avoids conflicts of interest.

> 💡 **Tip:** Independence is about your *situation*; objectivity is about your *mindset*. You need both. A structurally independent auditor who has a grudge isn't objective; an honest auditor who reports to the person being audited isn't independent.

### The audit charter and the audit committee

- **Audit charter** — a formal document, approved at board level, that grants the audit function its *authority, scope, responsibility, and right of access* to people, records, and systems. It's what lets auditors demand evidence and go anywhere in the organization. Without a charter, auditors can be stonewalled.
- **Audit committee** — a subcommittee of the **board of directors**, usually made up of independent (non-executive) directors, that oversees the audit function, approves the charter, receives audit reports directly, and shields auditors from management pressure.

> 🔑 **Key idea:** The charter is the *authority*; the audit committee is the *guardian of independence*. Internal audit reporting to the audit committee (not to executive management) is what keeps it honest.

### Standards and professional bodies

- **IIA (The Institute of Internal Auditors)** — the global body for *internal* auditors. Publishes the **IPPF** (International Professional Practices Framework), the authoritative guidance for internal auditing (recently modernized into the *Global Internal Audit Standards*).
- **ISACA** — the global body focused on *IT governance, audit, risk, and security*. Owns the **ITAF** (Information Technology Assurance Framework) and grants the **CISA (Certified Information Systems Auditor)** credential — the gold-standard certification for IT auditors.
- **AICPA (American Institute of CPAs)** — the U.S. body for public accountants. Defines the **attestation standards** behind **SOC 1 / SOC 2 / SOC 3** examination reports and the **Trust Services Criteria** used in SOC 2.

> 💡 **Tip:** Rough mapping — **IIA** = internal auditors generally; **ISACA/CISA** = IT auditors specifically; **AICPA** = the SOC report family.

### Regulatory-mandated vs. voluntary audits

- **Regulatory-mandated (required)** — the law or a regulator forces it. Example: publicly traded U.S. companies must have controls over financial reporting audited under **SOX (Sarbanes-Oxley)**. You don't get to opt out.
- **Voluntary** — the organization chooses it, usually for competitive or trust reasons. Example: pursuing **ISO 27001 certification** or a **SOC 2** report to win enterprise customers who demand proof of good security.

> ⚠️ **Warning:** "Voluntary" audits stop being optional fast — a single big customer's contract can make SOC 2 a hard requirement to close the deal, even though no law demands it.

---

## 3. How It Works (Step by Step) ⚙️

Here's how a typical external (third-party) audit gets commissioned, and where independence comes from at each step:

1. **Trigger.** A driver appears — a regulation (mandated), a customer contract (second-party pressure), or a business goal like certification (voluntary).
2. **Charter & authority.** The board's **audit committee** approves an **audit charter** defining scope and granting the auditor's right of access. This is the source of the auditor's *authority*.
3. **Engage an independent auditor.** For a third-party audit, an **accredited** certification body or CPA firm is hired. Accreditation and professional rules (IIA/ISACA/AICPA) enforce *independence* — the auditor can't have built the controls or hold a stake in the outcome.
4. **Scoping & planning.** Auditor and organization agree on which systems, controls, and time period are in scope, and against which **standard** (ISO 27001, SOC 2 Trust Services Criteria, PCI DSS).
5. **Fieldwork / evidence gathering.** Auditors test control **design** and **operating effectiveness** — pulling logs, configs, tickets, interviewing staff. *Objectivity* lives here: conclusions follow evidence, not assurances.
6. **Findings & report.** Gaps become **findings**; the auditor issues an **opinion** or **attestation**. The report goes to the audit committee / external stakeholders, *not* to the managers who were audited.
7. **Remediation & follow-up.** Management fixes findings; a later audit verifies closure. (Auditors track, but management owns the fix.)

> 🔑 **Key idea:** Independence isn't one thing — it's *layered*: the charter (authority), the reporting line to the audit committee (freedom from pressure), and accreditation/professional standards (structural neutrality).

```mermaid
flowchart TD
    A[Trigger: regulation / customer / certification goal] --> B[Audit committee approves audit charter]
    B --> C{Which audit type?}
    C -->|Self / readiness| D[First-party internal audit]
    C -->|Customer checks supplier| E[Second-party audit]
    C -->|Certification / attestation| F[Third-party independent audit]
    D --> G[Scoping & planning against a standard]
    E --> G
    F --> G
    G --> H[Fieldwork: test control design & operating effectiveness]
    H --> I[Findings + audit opinion/attestation]
    I --> J[Report to audit committee / external stakeholders]
    J --> K[Management remediates]
    K --> L[Follow-up audit verifies closure]
```

---

## 4. Real-World Examples 🌍

- **First-party (internal / self).** A fintech's internal audit team runs a quarterly review of who has admin access to production. They find three ex-contractors still had accounts — a gap they close before any outsider ever sees it. Cheap, fast, low independence, great for catching problems early.
- **Second-party (customer audits supplier).** A hospital is about to store patient data with a SaaS vendor. Its vendor-risk team sends a security questionnaire and then conducts an on-site audit of the vendor's data-center controls. The hospital has a stake (it's the buyer), so this is second-party — real scrutiny, but not neutral.
- **Third-party (independent / certification).** A cloud provider hires an accredited registrar to audit it against **ISO 27001**. Passing earns a certificate that *every* customer can trust — because the auditor benefits from neither a pass nor a fail. One neutral audit replaces hundreds of second-party customer audits.
- **Regulatory-mandated.** A U.S.-listed retailer's financial-reporting controls are audited annually under **SOX**. Skipping it isn't an option.
- **Assurance in action.** A B2B software startup gets a **SOC 2 Type II** examination (AICPA attestation) so it can hand enterprise prospects a report instead of answering 200-line security questionnaires one by one.

---

## 5. Tools of the Trade 🧰

**GRC / audit-management platforms** (e.g., AuditBoard, ServiceNow IRM, Archer, OneTrust) — centralize the audit lifecycle: track scope, controls, evidence requests, findings, and remediation status in one place.
> *Usage:* An auditor opens an evidence request in AuditBoard: "Provide the MFA configuration export for the production VPN, covering Jan–Jun." The control owner attaches the export; the platform timestamps it and links it to the finding, creating a tamper-evident audit trail.

**Evidence-collection / continuous-monitoring tools** (e.g., Vanta, Drata, Secureframe) — automatically pull evidence from cloud accounts, HR systems, and ticketing tools to prove controls run continuously.
> *Usage:* Drata connects to your AWS account and continuously checks that S3 buckets aren't public. If one becomes public, it flags a failing control instantly instead of waiting for the annual audit.

**IIA IPPF / Global Internal Audit Standards** — the authoritative playbook for *how* internal audits must be conducted (independence, competence, evidence, reporting).
> *Usage:* An internal auditor cites the Standards to justify reporting functionally to the audit committee rather than to the CFO, preserving independence.

**ISACA ITAF + the CISA credential** — the IT-audit-specific framework and the certification that proves an auditor's competence.
> *Usage:* A company requires the lead IT auditor to hold **CISA**, and requires fieldwork to follow ITAF's evidence and documentation guidance so the report holds up under scrutiny.

**Audit charter template** — the board-approved document establishing the audit function's authority.
> *Usage:* The charter states, "Internal Audit has unrestricted access to all records, personnel, and physical properties relevant to any engagement," so a manager can't refuse to hand over logs.

---

## 6. Hands-On / Practice 🧪

**Capstone exercise.** You're the new GRC lead. Produce a short written deliverable with two parts.

**Part A — Pick the right audit type for each scenario.** For each, name the type (first- / second- / third-party) *and* whether it's internal or external, and justify in one sentence.

1. Your company wants a certificate it can show *any* customer to prove its ISMS is sound, issued by a neutral accredited body.
2. Before signing a five-year contract, *your company* wants to inspect a payroll-processing vendor's access controls.
3. Your internal audit team wants to check readiness two months before the external certification audit.

**Part B — Draft a short audit-charter outline** (5–7 bullets) covering: purpose, authority & right of access, scope, independence/reporting line, and reporting of results.

<details><summary>Model answer</summary>

**Part A**

1. **Third-party (external).** A neutral, accredited certification body has no stake in the outcome, so its certificate is trusted by all customers.
2. **Second-party (external).** The customer (you) audits its supplier; you have a commercial stake as the buyer, so it isn't neutral/third-party.
3. **First-party (internal / self-audit).** The organization audits itself to gauge readiness and fix gaps before the external auditor arrives.

**Part B — audit-charter outline (example)**

- **Purpose:** Establish an independent internal audit function to provide assurance over security and IT controls.
- **Authority:** Internal Audit has unrestricted access to all records, systems, personnel, and premises relevant to engagements.
- **Independence & reporting line:** Reports functionally to the board's **audit committee**; administratively to the CEO — never to the functions it audits.
- **Scope:** Design and operating effectiveness of security, IT, and compliance controls across in-scope systems and time periods.
- **Standards:** Engagements follow the **IIA IPPF / Global Internal Audit Standards** and, for IT, **ISACA ITAF**.
- **Reporting of results:** Findings and remediation status reported directly to the audit committee at least quarterly.
- **Conflict of interest:** Auditors may not audit areas they operated within the prior 12 months.

</details>

---

## 7. Pitfalls & Best Practices ⚠️

- **Pitfall: treating an assessment as an audit.** A friendly internal gap-analysis is *not* certification. Don't tell customers you "passed an audit" when you ran a self-assessment.
- **Pitfall: internal audit reporting to the audited.** If IT audit reports to the CIO, it can't safely flag the CIO's failures. Route it to the audit committee.
- **Pitfall: the auditor who also built the controls.** An external firm auditing controls it designed has a disqualifying conflict of interest — independence is gone.
- **Pitfall: confusing more parties with more rigor of testing.** Third-party means more *independence*, not automatically deeper testing than a thorough second-party audit. Scope matters too.
- **Best practice: use first-party audits as dress rehearsals.** Run internal readiness audits before every external audit to catch gaps cheaply.
- **Best practice: define scope and criteria up front.** Agree the standard, systems, and time period before fieldwork so "pass/fail" is unambiguous.
- **Best practice: keep evidence tamper-evident and timestamped.** Auditors trust evidence trails, not verbal assurances.
- **Best practice: let one third-party audit replace many second-party audits.** A shared SOC 2 / ISO 27001 report saves everyone from repeated vendor audits.

> 🔑 **Key idea:** The credibility of any audit is capped by the *independence* of the auditor and the *quality of the evidence*. Weaken either and the report is worth little.

---

## 8. Key Terms 🔑

- **Audit** — Independent, evidence-based verification that controls exist and operate effectively against defined criteria.
- **Control** — A safeguard (technical, administrative, or physical) that reduces risk.
- **Finding** — A documented gap where a control is missing or failed.
- **Assessment** — A broad, advisory review of current state; usually no pass/fail.
- **Examination** — A rigorous engagement performed under a professional attestation standard (AICPA term, e.g., SOC 2).
- **Compliance audit** — Verifies conformance to a specific law, regulation, or contract.
- **Assurance audit** — Provides stakeholders confidence that controls are sound overall.
- **Internal audit** — Performed by the organization's own audit function; reports to the audit committee.
- **External audit** — Performed by parties outside the organization (second- or third-party).
- **First-party audit** — Self-audit; the organization audits itself.
- **Second-party audit** — A customer audits its supplier/vendor.
- **Third-party audit** — An independent, neutral body (e.g., certification body) audits; highest independence.
- **Independence** — Structural absence of relationships that could bias the auditor.
- **Objectivity** — Unbiased, evidence-first mindset of the auditor.
- **Audit charter** — Board-approved document granting the audit function authority, scope, and right of access.
- **Audit committee** — Board subcommittee that oversees audit and protects its independence.
- **IIA / IPPF** — Institute of Internal Auditors and its International Professional Practices Framework.
- **ISACA / ITAF / CISA** — IT governance body, its assurance framework, and its flagship IT-auditor credential.
- **AICPA** — U.S. accountancy body behind SOC 1/2/3 attestation standards.
- **Regulatory-mandated audit** — Required by law/regulator (e.g., SOX); non-optional.
- **Voluntary audit** — Chosen by the organization (e.g., ISO 27001, SOC 2) for trust/competitive reasons.

---

## 9. Summary & Takeaways ✅

- An **audit** is *independent verification* — with evidence — that controls both **exist** and **work**; it observes and reports, it doesn't fix.
- Know the trio: **assessment** (where are we?), **audit** (do we conform?), **examination** (rigorous attestation-grade audit).
- **Internal vs. external** = who employs the auditor. **First/second/third-party** = the auditor's relationship to the audited — and thus their independence.
- **First-party** = self; **second-party** = a customer auditing its supplier; **third-party** = a neutral, independent/certification body (highest trust).
- **Independence** (structural) and **objectivity** (mindset) are the twin pillars of credibility; the **audit charter** grants authority and the **audit committee** protects independence.
- Learn the bodies: **IIA/IPPF** (internal audit), **ISACA/ITAF/CISA** (IT audit), **AICPA** (SOC reports).
- Audits are either **regulatory-mandated** (e.g., SOX) or **voluntary** (e.g., ISO 27001, SOC 2) — though "voluntary" often becomes contractually required.

**Further reading:**
- **IIA — International Professional Practices Framework (IPPF) / Global Internal Audit Standards** — authoritative internal-audit guidance.
- **ISACA — ITAF (Information Technology Assurance Framework)** and the **CISA** credential materials.
- **AICPA — SOC 2 attestation guidance and Trust Services Criteria**.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What is the primary purpose of a security audit?
- A. To design new security controls
- B. To independently verify that controls exist and operate effectively
- C. To market the company's security posture
- D. To remediate every discovered vulnerability

<details><summary>Answer</summary>

**B.** An audit provides independent, evidence-based verification. Designing and fixing controls is management's job, not the auditor's.

</details>

**Q2.** A first-party audit is also known as a(n):
- A. Certification audit
- B. Supplier audit
- C. Internal / self-audit
- D. Regulatory audit

<details><summary>Answer</summary>

**C.** First-party = the organization audits itself, i.e., an internal / self-audit.

</details>

**Q3.** Which body grants the CISA credential?
- A. AICPA
- B. IIA
- C. ISO
- D. ISACA

<details><summary>Answer</summary>

**D.** ISACA grants the Certified Information Systems Auditor (CISA) credential.

</details>

**Q4.** An audit performed to check conformance with a specific law or contract is a:
- A. Assurance audit
- B. Compliance audit
- C. Readiness assessment
- D. Vulnerability scan

<details><summary>Answer</summary>

**B.** A compliance audit verifies conformance to a specific external requirement (law, regulation, or contract).

</details>

**Q5.** Which document grants the audit function its authority and right of access?
- A. The audit report
- B. The audit charter
- C. The remediation plan
- D. The vendor contract

<details><summary>Answer</summary>

**B.** The audit charter, approved at board level, grants authority, scope, and unrestricted access.

</details>

### 🟡 Medium

**Q6.** Why should an internal audit function report to the audit committee rather than to the CIO?
- A. The CIO is too busy
- B. To preserve independence from the management it audits
- C. Because regulators forbid CIO involvement in IT
- D. To speed up remediation

<details><summary>Answer</summary>

**B.** Reporting to the audit committee (not the functions being audited) protects the auditor's independence so uncomfortable findings can surface without retaliation.

</details>

**Q7.** What best distinguishes independence from objectivity?
- A. They are synonyms
- B. Independence is a structural condition; objectivity is a mental attitude
- C. Objectivity applies only to external auditors
- D. Independence applies only to internal auditors

<details><summary>Answer</summary>

**B.** Independence is about the auditor's *situation* (no biasing relationships); objectivity is about the auditor's *mindset* (unbiased, evidence-first). You need both.

</details>

**Q8.** A SOC 2 Type II report produced under AICPA standards is best described as a(n):
- A. Informal self-assessment
- B. Examination / attestation providing assurance
- C. Vulnerability assessment
- D. Second-party audit

<details><summary>Answer</summary>

**B.** AICPA uses "examination" for attestation-grade engagements; SOC 2 delivers assurance to stakeholders.

</details>

**Q9.** Which statement about audit types is correct?
- A. Second- and third-party audits are both external audits
- B. A third-party audit is always internal
- C. A first-party audit has the highest independence
- D. A second-party audit is performed by a neutral certification body

<details><summary>Answer</summary>

**A.** Both second- and third-party audits are external. First-party (self) has the *lowest* independence; the neutral certification body performs a *third*-party audit.

</details>

**Q10.** An audit differs from an assessment mainly because an audit:
- A. Is always cheaper
- B. Never produces a report
- C. Compares reality against defined criteria and yields findings/pass-fail
- D. Is always performed internally

<details><summary>Answer</summary>

**C.** An audit is a formal comparison against a standard producing findings; an assessment is a broader, advisory "where are we?" review.

</details>

### 🔴 Difficult

**Q11.** A bank is about to store customer data with a SaaS provider and sends its own risk team to inspect the provider's access controls before signing. This is a:
- A. First-party audit
- B. Second-party audit
- C. Third-party audit
- D. Regulatory-mandated audit

<details><summary>Answer</summary>

**B.** A customer auditing its (prospective) supplier is a second-party audit — the customer has a commercial stake, so it isn't neutral/third-party.

</details>

**Q12.** A cloud vendor wants a single result it can show *all* customers to reduce repeated vendor audits, issued by a neutral accredited body. Which approach fits best?
- A. A first-party readiness audit only
- B. A second-party audit by its largest customer
- C. A third-party certification audit (e.g., ISO 27001)
- D. An internal vulnerability scan

<details><summary>Answer</summary>

**C.** A third-party certification/attestation is trusted by all customers because the auditor benefits from neither outcome, replacing many second-party audits.

</details>

**Q13.** An external firm is hired to audit the very access-control system it was earlier paid to design and implement. The core problem is:
- A. Lack of objectivity only
- B. A conflict of interest that destroys independence
- C. Insufficient CISA holders
- D. Missing audit charter

<details><summary>Answer</summary>

**B.** Auditing controls you built is a disqualifying conflict of interest — structural independence is gone, regardless of good intentions.

</details>

**Q14.** A startup faces no legal requirement to be audited, but its biggest enterprise prospect won't sign without a SOC 2 report. The most accurate characterization is:
- A. A regulatory-mandated audit
- B. A voluntary audit that has become contractually required
- C. A first-party self-assessment
- D. An examination that provides no assurance

<details><summary>Answer</summary>

**B.** No law mandates it (voluntary), but a customer contract effectively makes it required — voluntary audits often become de-facto mandatory via contracts.

</details>

**Q15.** Two months before its ISO 27001 certification audit, a company has its own team run a full mock audit of the ISMS to find gaps. This engagement is:
- A. A third-party certification audit
- B. A second-party audit
- C. A first-party (internal) readiness audit
- D. An external attestation

<details><summary>Answer</summary>

**C.** The organization audits itself for readiness — a first-party / internal audit used as a dress rehearsal before the external certification audit.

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
