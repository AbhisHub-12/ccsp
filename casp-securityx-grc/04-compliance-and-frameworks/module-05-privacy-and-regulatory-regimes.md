# Privacy & Regulatory Regimes 🛡️

> **What you'll learn:** the major privacy and compliance regulations — GDPR, HIPAA, PCI-DSS, SOX, CCPA/CPRA, GLBA — what each one demands, and how to figure out which ones apply to your organization and map their overlapping obligations to a single set of controls.
> **Prerequisites:** Compliance Fundamentals.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Governance, Risk & Compliance (CAS-005 Domain 1.0) | 1.3 | Module 05 — Privacy & Regulatory Regimes | Capstone |

---

> 📺 **Watch — top video on this topic:** [![YouTube](https://img.shields.io/badge/▶_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=RablEF5OYqY) [GDPR, explained (Vox)](https://www.youtube.com/watch?v=RablEF5OYqY)

---

## 1. In Plain English 🗣️

Imagine every piece of information a company knows about you: your name, your home address, your health conditions, your credit card number, your browsing habits. That information is valuable, and it's also *dangerous* — if it leaks, you can be defrauded, embarrassed, denied insurance, or worse. Left alone, many companies would happily collect, sell, and hoard all of it, because data is money.

**Regulations exist to force organizations to handle your data responsibly, whether they want to or not.** A regulation is a rule with the force of law (or, in the case of PCI-DSS, the force of a binding contract) that says: *if you collect this kind of data, you must protect it, use it only for agreed purposes, tell people what you're doing, and face penalties if you fail.*

The catch for a security professional is that there is no single global rulebook. Different regulations cover different **kinds of data** and different **industries**, and they often overlap. A single online pharmacy in California might be subject to **HIPAA** (because it handles health data), **PCI-DSS** (because it takes card payments), **CCPA/CPRA** (because it serves California consumers), and **GDPR** (because it ships to Europe) — all at once.

> 🔑 **Key idea:** You don't get to pick one regulation. You inherit *every* regulation that touches the data you hold and the people you serve. The job is to map them, find the overlaps, and satisfy them all with one coherent control set.

This module walks through the big regimes one by one, then shows the disciplined process an organization uses to decide which ones apply and how to comply efficiently.

> 🔗 Related Security+ intro: [Security Compliance](../../security-plus-sy0-701/05-security-program-management-oversight/module-04-compliance.md)

---

## 2. Core Concepts 📚

Before the regulations, learn three privacy principles that show up in almost all of them. **Data minimization** means collecting only the data you actually need for a stated task — not "everything, just in case." **Purpose limitation** means using data only for the reason you originally collected it; you can't quietly repurpose your customers' emails to sell to advertisers. **Consent** means the person has freely and clearly agreed to what you're doing (a pre-ticked box or a buried clause is not real consent). Keep these three in mind — they are the moral spine of modern privacy law.

Now the key roles. A **controller** (GDPR's term) is the organization that *decides why and how* personal data is processed — it's the boss of the data. A **processor** acts on the controller's behalf (for example, a cloud vendor that stores the data). In US privacy law the rough equivalents are **business** and **service provider**. Getting these labels right matters, because the law assigns different duties to each.

### GDPR — General Data Protection Regulation (EU)

The **GDPR** is the European Union's flagship privacy law, in force since 2018. **Personal data** under GDPR is any information relating to an identifiable person — names, IDs, location, even an IP address.

- **Scope / territorial reach:** GDPR is famous for its **extraterritorial** reach — it applies to any organization anywhere in the world that offers goods/services to, or monitors, people in the EU. A US-only startup with EU customers is still bound by it.
- **Lawful basis:** you may only process personal data if you have one of six **lawful bases** — the best-known being **consent**, but also contract, legal obligation, vital interests, public task, and legitimate interests. No lawful basis, no processing.
- **Data-subject rights:** individuals (called **data subjects**) get strong rights: access ("show me what you hold"), rectification (fix errors), **erasure** (the "right to be forgotten"), portability (get your data in a reusable format), and objection.
- **Breach notification:** a personal-data breach must be reported to the supervisory authority **within 72 hours** of becoming aware of it, where feasible.
- **DPO:** many organizations must appoint a **Data Protection Officer (DPO)** — an independent internal expert who oversees compliance.
- **Fines:** GDPR uses **tiered administrative fines**, with the top tier reaching up to a percentage of global annual turnover (the higher band is up to 4% of worldwide annual revenue). The exact figure scales to the offense.

### HIPAA — Health Insurance Portability and Accountability Act (US healthcare)

**HIPAA** protects health information in the United States. Its protected data is **PHI (Protected Health Information)** — individually identifiable health data such as diagnoses, treatments, and payment records; when it's electronic it's **ePHI**.

- **Who it binds:** **covered entities** (health plans, healthcare providers, clearinghouses) and their **business associates** (vendors that handle PHI on their behalf).
- **Privacy Rule:** governs *who may use and disclose PHI* and gives patients rights over their records (including the right to access their own data).
- **Security Rule:** sets safeguards specifically for **ePHI**, grouped into **administrative, physical, and technical** safeguards (e.g., access controls, encryption, audit logs).
- **Business Associate Agreement (BAA):** a mandatory contract between a covered entity and a business associate that legally binds the vendor to protect PHI. No BAA, no lawful sharing.
- **Breach Notification Rule:** requires notifying affected individuals and the government when unsecured PHI is breached (notification to individuals without unreasonable delay, and to regulators, with large breaches reported promptly).

### PCI-DSS — Payment Card Industry Data Security Standard (payment cards)

**PCI-DSS** is not a government law — it's a **contractual standard** created by the major card brands and maintained by the **PCI Security Standards Council**. Anyone who stores, processes, or transmits **cardholder data** must comply, or risk losing the ability to accept cards.

- **Cardholder Data Environment (CDE):** the people, processes, and systems that touch cardholder data. Shrinking the CDE (through **scope reduction** and **network segmentation**) is a core strategy — less scope means less to secure and audit.
- **The 12 requirements** (high level): (1) install/maintain firewalls, (2) don't use vendor-default passwords, (3) protect stored cardholder data, (4) encrypt cardholder data in transit, (5) use and update anti-malware, (6) develop secure systems and apps, (7) restrict access on a need-to-know basis, (8) identify and authenticate access, (9) restrict physical access, (10) log and monitor all access, (11) regularly test security, and (12) maintain an information-security policy.
- **SAQ vs. ROC:** smaller merchants may **self-assess** with a **Self-Assessment Questionnaire (SAQ)**; larger merchants must undergo a formal audit producing a **Report on Compliance (ROC)** signed by a **Qualified Security Assessor (QSA)**.
- **Merchant levels:** merchants are graded into levels (roughly Level 1 through Level 4) by annual transaction volume — the more cards you process, the stricter the validation.

### SOX — Sarbanes-Oxley Act (US public-company financial reporting)

**SOX** is a US law aimed at the *accuracy of financial reporting* for publicly traded companies, passed after major accounting scandals. It's not a privacy law, but it drives huge amounts of IT security work.

- **Section 302:** senior officers (CEO/CFO) must personally **certify** that financial reports are accurate and that internal controls are in place.
- **Section 404:** management must **assess and report on the effectiveness of internal controls** over financial reporting, and external auditors attest to it.
- **IT General Controls (ITGCs):** because financial numbers live in IT systems, SOX drives controls over **access management, change management, and operations** — proving that only authorized people can alter financial data and that changes are tracked.

### CCPA / CPRA — California consumer privacy (US state law)

The **CCPA (California Consumer Privacy Act)**, strengthened by the **CPRA (California Privacy Rights Act)**, gives California residents GDPR-like rights: to **know** what data a business collects, to **delete** it, to **opt out of the sale/sharing** of their personal information, and to **correct** it. It applies to for-profit businesses meeting size/revenue thresholds. The CPRA also added the concept of **sensitive personal information** and created a dedicated enforcement agency.

### GLBA — Gramm-Leach-Bliley Act (US financial privacy)

The **GLBA** governs how **financial institutions** handle customers' **nonpublic personal information (NPI)**. Its two headline pieces: the **Privacy Rule** (institutions must give customers privacy notices and let them opt out of certain data sharing) and the **Safeguards Rule** (institutions must maintain a written information-security program to protect that data).

### Data localization / data sovereignty

**Data sovereignty** is the principle that data is subject to the laws of the country where it is physically stored. **Data localization** (or **data residency**) laws go further and *require* certain data to be stored or processed within national borders. This shapes cloud architecture: an organization may be forced to keep EU citizens' data in EU data centers, driving multi-region designs.

### Comparison table

| Regulation | Who it covers | Data type | Key duties | Penalties |
|------------|---------------|-----------|------------|-----------|
| **GDPR** | Any org processing EU residents' data (extraterritorial) | Personal data | Lawful basis, data-subject rights, 72-hr breach notice, DPO | Tiered fines up to a % of global turnover |
| **HIPAA** | US covered entities + business associates | PHI / ePHI | Privacy Rule, Security Rule, BAAs, breach notification | Tiered civil penalties; criminal penalties possible |
| **PCI-DSS** | Anyone handling cardholder data | Cardholder data | 12 requirements, protect the CDE, SAQ/ROC | Contractual fines; loss of card-processing ability |
| **SOX** | US public companies | Financial reporting data | §302 certification, §404 controls assessment, ITGCs | Fines; criminal liability for executives |
| **CCPA/CPRA** | For-profit businesses serving California residents (thresholds) | Personal information | Right to know/delete/correct/opt-out | Per-violation statutory penalties |
| **GLBA** | US financial institutions | Nonpublic personal info (NPI) | Privacy Rule + Safeguards Rule | Regulatory fines and enforcement |

---

## 3. How It Works (Step by Step) ⚙️

An organization doesn't guess which regulations apply — it works through a repeatable process:

1. **Inventory the data.** Build a **data inventory** (also called a **data map** or **Record of Processing Activities, RoPA**): what data you hold, where it lives, who touches it, and why. You cannot protect what you can't see.
2. **Classify the data.** Tag each data set by type — personal data, PHI, cardholder data, financial-reporting data — because *the data type is what triggers a regulation*.
3. **Identify the people and geographies.** Whose data is it (EU residents? Californians?) and where do you operate? This triggers territorial rules like GDPR's extraterritorial reach and data-localization laws.
4. **Determine the applicable regimes.** Cross the data types and geographies against each regulation's trigger. Cardholder data → PCI-DSS. EU residents' personal data → GDPR. Public-company financials → SOX.
5. **Extract each regime's obligations.** List what each one demands (e.g., GDPR breach notice in 72 hours; HIPAA requires BAAs).
6. **Map obligations to controls.** Many obligations overlap — "encrypt data at rest" satisfies HIPAA, PCI-DSS, *and* GDPR at once. Build a **control mapping** so one control answers to many rules. This avoids duplicate work.
7. **Assign ownership and monitor.** Give each control an owner, evidence, and a review cadence. Compliance is continuous, not a one-time project.

```mermaid
flowchart TD
    A[Inventory & map all data] --> B[Classify by data type]
    B --> C[Identify data subjects & geographies]
    C --> D{Which regulations are triggered?}
    D -->|Cardholder data| E[PCI-DSS]
    D -->|EU personal data| F[GDPR]
    D -->|US PHI| G[HIPAA]
    D -->|Public-company financials| H[SOX]
    E --> I[Extract obligations per regime]
    F --> I
    G --> I
    H --> I
    I --> J[Map overlapping obligations to shared controls]
    J --> K[Assign owners, collect evidence, monitor continuously]
```

---

## 4. Real-World Examples 🌍

**GDPR enforcement against big tech.** Since 2018, EU data-protection authorities have issued numerous fines under GDPR against large technology and social-media companies for issues such as processing personal data without a valid lawful basis, inadequate transparency, and failing to protect data transferred out of the EU. The largest of these have reached the hundreds of millions to over a billion euros, illustrating the "percentage of global turnover" model in action — the penalty scales to the size of the company, so a giant faces a giant fine. (Consult the relevant authority's published decisions for exact, current figures rather than relying on memory.)

**HIPAA breach settlements.** The US Department of Health and Human Services' Office for Civil Rights (OCR) regularly settles cases with healthcare organizations that suffered breaches of ePHI — often tied to unencrypted laptops, missing risk analyses, or absent Business Associate Agreements. The recurring lesson is that regulators penalize not just the breach itself but the *absence of basic safeguards and paperwork* that HIPAA required beforehand.

> ⚠️ These examples are directional. Never cite a specific fine figure in an exam or report unless you can verify it against the regulator's own published decision.

---

## 5. Tools of the Trade 🧰

- **Privacy-management platforms (e.g., OneTrust-style suites):** centralize consent records, data mapping, DSAR workflows, and vendor risk in one place.
  *Usage snippet:* a privacy team configures the platform to auto-generate a **RoPA** by pulling from connected systems, then routes each new data-processing activity through an approval workflow.

- **Data-mapping / RoPA tools:** scan and catalog where personal data lives across databases, SaaS apps, and file stores.
  *Usage snippet:* run a discovery scan across the cloud estate → the tool tags stores containing PII/PHI/cardholder data → export the map as the evidence base for GDPR Article-30 records.

- **DSAR (Data Subject Access Request) handling tools:** intake, verify, and fulfill individuals' requests to access or delete their data within legal deadlines.
  *Usage snippet:* a customer submits a "delete my data" request → the tool verifies identity, fans the request out to every connected system, collects confirmations, and produces an auditable closure record before the statutory clock expires.

- **GRC platforms (Governance, Risk & Compliance):** map controls to multiple frameworks and track evidence.
  *Usage snippet:* tag a single "encryption at rest" control so it simultaneously reports against GDPR, HIPAA, and PCI-DSS in one dashboard.

---

## 6. Hands-On / Practice 🧪

**Capstone exercise.** You are the security lead at **MedShopEU**, a US-based online store (headquartered in California) that sells prescription health products, takes credit-card payments, and ships to customers in both the US and the EU. It is privately held (not publicly traded).

**Your deliverable:** a one-page **applicability-and-mapping table**. Produce it in two steps.

**Step 1 — identify applicable regulations** (and justify each):

| Regulation | Applies? | Why |
|------------|----------|-----|
| HIPAA | Likely (if it's a covered entity/BA handling PHI) | Handles individually identifiable health data |
| PCI-DSS | Yes | Processes credit-card payments |
| GDPR | Yes | Ships to and serves EU residents (extraterritorial) |
| CCPA/CPRA | Yes (if thresholds met) | Serves California residents |
| GLBA | No | Not a financial institution |
| SOX | No | Not a publicly traded company |

**Step 2 — map the top obligations to controls** (note where one control covers many):

| Obligation | Source(s) | Control |
|------------|-----------|---------|
| Encrypt sensitive data at rest & in transit | HIPAA, PCI-DSS, GDPR | AES-256 at rest, TLS in transit (one control, three regimes) |
| Restrict access to need-to-know | HIPAA, PCI-DSS | Role-based access control + least privilege |
| Notify on breach | GDPR (72 hr), HIPAA | Incident-response plan with regulator-notification playbook |
| Honor individual data rights | GDPR, CCPA/CPRA | DSAR intake-and-fulfillment workflow |
| Bind vendors handling regulated data | HIPAA (BAA), GDPR (processor terms) | Standard data-processing / BAA contract clauses |

**Success criterion:** every applicable regulation appears, every obligation traces to at least one control, and you have explicitly noted at least two places where a *single* control satisfies *multiple* regulations.

---

## 7. Pitfalls & Best Practices ⚠️

- **Pitfall — assuming "we're US-only, GDPR doesn't apply."** GDPR is extraterritorial. If you serve EU residents, it applies regardless of where you sit.
- **Pitfall — treating PCI-DSS as optional because "it's not a law."** It's contractual, and non-compliance can cost you the ability to accept cards — often more painful than a fine.
- **Pitfall — sharing regulated data with a vendor without a contract.** No BAA (HIPAA) or processor agreement (GDPR) means *you* are liable for the vendor's mistakes.
- **Pitfall — collecting data "just in case."** This violates data minimization and purpose limitation, and it enlarges your breach blast radius.
- **Best practice — map once, satisfy many.** Build a unified control set mapped to all applicable regimes so overlapping requirements are met by shared controls.
- **Best practice — keep a living data map.** A stale inventory is the root cause of most compliance failures; automate discovery.
- **Best practice — reduce PCI scope aggressively.** Segment and tokenize so fewer systems ever touch cardholder data.
- **Best practice — rehearse breach notification.** The GDPR 72-hour clock is unforgiving; practice the playbook before you need it.

---

## 8. Key Terms 🔑

- **Personal data / PII** — information relating to an identifiable individual.
- **PHI / ePHI** — Protected Health Information (electronic form is ePHI).
- **Cardholder data** — the payment-card information PCI-DSS protects.
- **Controller / Processor** — decides why/how data is processed vs. acts on the controller's behalf.
- **Lawful basis** — one of six legal justifications GDPR requires before processing.
- **Data subject** — the individual a piece of personal data is about.
- **DPO (Data Protection Officer)** — independent internal privacy-compliance overseer under GDPR.
- **BAA (Business Associate Agreement)** — HIPAA contract binding a vendor to protect PHI.
- **CDE (Cardholder Data Environment)** — the systems in scope for PCI-DSS.
- **SAQ / ROC** — Self-Assessment Questionnaire vs. Report on Compliance (PCI validation methods).
- **ITGC (IT General Controls)** — access/change/operations controls that SOX relies on.
- **DSAR** — Data Subject Access Request (a person exercising their data rights).
- **RoPA** — Record of Processing Activities (the data map GDPR expects).
- **Data minimization / purpose limitation / consent** — core privacy principles.
- **Data sovereignty / localization** — data is governed by, or must stay within, a country's borders.

---

## 9. Summary & Takeaways ✅

- There is no single global privacy law — you inherit **every** regulation triggered by your data types and the people you serve.
- **GDPR** (EU, extraterritorial): lawful basis, strong data-subject rights, 72-hour breach notice, DPO, tiered fines.
- **HIPAA** (US health): protects PHI via the Privacy Rule and Security Rule, requires BAAs, and mandates breach notification.
- **PCI-DSS** (payment cards): a contractual standard with 12 requirements; protect and shrink the CDE; validate via SAQ or ROC by merchant level.
- **SOX** (US public companies): §302 executive certification and §404 internal-controls assessment, backed by ITGCs.
- **CCPA/CPRA** (California) and **GLBA** (US financial) add consumer-privacy and financial-privacy duties respectively.
- Privacy principles — **data minimization, purpose limitation, consent** — underpin nearly all of these regimes.
- The winning strategy is to inventory and map data, determine applicable regimes, and **map overlapping obligations to a single shared control set**.

**Further reading:**
- Official EU GDPR text (EUR-Lex, Regulation 2016/679).
- U.S. Department of Health & Human Services (HHS) HIPAA guidance pages.
- PCI Security Standards Council (PCI SSC) — official PCI-DSS standard and documentation.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy
**Q1.** Within how long must a personal-data breach be reported to the supervisory authority under GDPR?
- A. 24 hours
- B. 72 hours
- C. 7 days
- D. 30 days

<details><summary>Answer</summary>

**B.** GDPR requires notification to the supervisory authority within 72 hours of becoming aware of the breach, where feasible.

</details>

**Q2.** What type of data does HIPAA primarily protect?
- A. Cardholder data
- B. Financial-reporting data
- C. Protected Health Information (PHI)
- D. Publicly available marketing data

<details><summary>Answer</summary>

**C.** HIPAA protects PHI — individually identifiable health information.

</details>

**Q3.** How many core requirements does PCI-DSS define?
- A. 6
- B. 10
- C. 12
- D. 20

<details><summary>Answer</summary>

**C.** PCI-DSS is built around 12 requirements (grouped into six control objectives).

</details>

**Q4.** Which SOX section requires management to assess the effectiveness of internal controls over financial reporting?
- A. Section 101
- B. Section 302
- C. Section 404
- D. Section 906

<details><summary>Answer</summary>

**C.** Section 404 covers management's assessment of internal controls. (Section 302 is executive certification.)

</details>

**Q5.** Which privacy principle means collecting only the data you actually need?
- A. Purpose limitation
- B. Data minimization
- C. Data portability
- D. Accountability

<details><summary>Answer</summary>

**B.** Data minimization means collecting only what is necessary for the stated purpose.

</details>

### 🟡 Medium
**Q6.** Under GDPR, an organization that *decides why and how* personal data is processed is the:
- A. Processor
- B. Data subject
- C. Controller
- D. Supervisory authority

<details><summary>Answer</summary>

**C.** The controller determines the purposes and means of processing; a processor acts on the controller's behalf.

</details>

**Q7.** A HIPAA covered entity wants a cloud vendor to store ePHI. What must be in place first?
- A. A Report on Compliance (ROC)
- B. A Business Associate Agreement (BAA)
- C. A Self-Assessment Questionnaire (SAQ)
- D. A Data Protection Officer (DPO)

<details><summary>Answer</summary>

**B.** A BAA is the mandatory contract binding the vendor (business associate) to protect PHI.

</details>

**Q8.** In PCI-DSS, what is the difference between an SAQ and a ROC?
- A. SAQ is for laws; ROC is for contracts
- B. SAQ is a self-assessment for smaller merchants; ROC is a formal audit for larger merchants
- C. SAQ covers cardholder data; ROC covers PHI
- D. They are two names for the same document

<details><summary>Answer</summary>

**B.** Smaller merchants self-assess via an SAQ; larger merchants undergo a QSA-led audit producing a ROC.

</details>

**Q9.** Why is GDPR described as "extraterritorial"?
- A. It only applies inside EU data centers
- B. It applies to any organization worldwide that offers goods/services to or monitors people in the EU
- C. It applies only to European-headquartered companies
- D. It overrides all national laws globally

<details><summary>Answer</summary>

**B.** GDPR reaches organizations anywhere in the world if they target or monitor EU residents.

</details>

**Q10.** What is the purpose of building a data map / RoPA?
- A. To market data to third parties
- B. To know what data you hold and where, which drives all other compliance decisions
- C. To satisfy SOX Section 302 only
- D. To eliminate the need for encryption

<details><summary>Answer</summary>

**B.** You can't classify, protect, or determine regulatory scope for data you can't see; the data map is the foundation.

</details>

### 🔴 Difficult
**Q11.** A US-based, privately held online store handling credit cards ships to EU customers and serves California residents. Which set of regulations most likely applies?
- A. SOX and GLBA
- B. PCI-DSS, GDPR, and CCPA/CPRA
- C. HIPAA and SOX only
- D. GDPR only

<details><summary>Answer</summary>

**B.** Cards → PCI-DSS; EU residents → GDPR; California residents → CCPA/CPRA. It's private (no SOX) and not a financial institution (no GLBA).

</details>

**Q12.** Your team implements AES-256 encryption at rest and wants this single control to reduce audit duplication. Which regulations can it help satisfy simultaneously?
- A. Only PCI-DSS
- B. Only GDPR
- C. HIPAA, PCI-DSS, and GDPR
- D. SOX only

<details><summary>Answer</summary>

**C.** Encryption of sensitive data at rest maps to HIPAA's Security Rule, PCI-DSS's protect-stored-data requirement, and GDPR's security-of-processing obligation — one control, three regimes.

</details>

**Q13.** A European regulator plans to fine a large tech firm a sum tied to a percentage of its global annual revenue. Which regulation's penalty model is this?
- A. HIPAA
- B. PCI-DSS
- C. GDPR
- D. SOX

<details><summary>Answer</summary>

**C.** GDPR's top-tier administrative fines are calculated as a percentage of worldwide annual turnover (up to 4% in the higher band).

</details>

**Q14.** A publicly traded US bank must ensure only authorized staff can change figures in its financial-reporting system, and that every change is logged. Which combination is most directly at play?
- A. PCI-DSS and CCPA
- B. SOX (ITGCs for change/access) and GLBA (financial privacy)
- C. GDPR and HIPAA
- D. HIPAA only

<details><summary>Answer</summary>

**B.** SOX drives ITGCs over access and change management for financial-reporting systems; GLBA governs the bank's handling of customer financial privacy.

</details>

**Q15.** A German customer emails your company demanding you erase all personal data you hold about them. Which right are they exercising, and under which regulation?
- A. Right to portability under HIPAA
- B. Right to erasure ("right to be forgotten") under GDPR
- C. Right to opt out of sale under SOX
- D. Right to access under PCI-DSS

<details><summary>Answer</summary>

**B.** This is GDPR's right to erasure (the "right to be forgotten"), a core data-subject right for individuals in the EU.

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
