# Data Governance, Roles & AI Governance 🗂️

> **What you'll learn:** how organizations decide who owns data, how they classify and protect it across its whole life, and how the same governance discipline now extends to artificial intelligence.
> **Prerequisites:** the earlier governance modules.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Governance, Risk & Compliance (CAS-005 Domain 1.0) | 1.1 | Module 04 — Data Governance, Roles & AI Governance | Capstone |

---

> 📺 **Watch — top video on this topic:** [![YouTube](https://img.shields.io/badge/▶_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=uPsUjKLHLAg) [Data Governance Explained in 5 Minutes (IBM Technology)](https://www.youtube.com/watch?v=uPsUjKLHLAg)

---

## 1. In Plain English 🗣️

Imagine your organization is a library and every book is a piece of data. Without any rules, anyone could shelve a book anywhere, scribble in it, take it home forever, or throw it away. Chaos. **Data governance** is the set of rules, roles, and processes that says: *this* book is public and *that* one is locked in a vault, *this* librarian is responsible for the medical section, we keep records for seven years and then shred them, and here is who to call when something goes wrong.

In plain terms, data governance answers four questions for every piece of information a company holds:

- **Who owns it?** (accountability)
- **How sensitive is it?** (classification)
- **How should it be handled at each stage of its life?** (lifecycle + controls)
- **When and how do we get rid of it?** (retention + destruction)

Why it matters: data is simultaneously a company's most valuable asset *and* its biggest liability. Good governance turns a messy pile of files into trustworthy, protected, legally-defensible information. Bad governance shows up as breaches, fines under privacy laws, and decisions made from data nobody trusts.

The newest twist — and a specific emphasis in CompTIA SecurityX (CAS-005) — is that we now feed enormous amounts of data into **artificial intelligence (AI)** systems. So the same discipline has to stretch to cover *AI governance*: making sure the models we build and use are responsible, explainable, and not quietly leaking sensitive data or making biased decisions.

---

## 2. Core Concepts 📚

### What a data governance program is

A **data governance program** is a formal, ongoing organizational function — not a one-time project — that defines policies, assigns roles, sets standards, and measures whether data is accurate, secure, available, and used appropriately. It usually includes a **data governance committee** (senior stakeholders who set direction) and documented **policies** (the rules) backed by **standards** (specific, measurable requirements) and **procedures** (step-by-step how-to). Governance is *what and why*; the technical controls are *how*.

### Data roles

Governance only works when a specific human is **accountable** for each dataset. A useful distinction: **responsibility** can be shared (many people handle data), but **accountability** cannot be delegated (one role answers for it). The key roles below split into two families: internal operational roles, and legal roles defined by privacy regulation.

| Role | What it means (defined on first use) | Core duties |
|------|--------------------------------------|-------------|
| **Data owner** | A senior business leader **accountable** for a specific dataset. | Decides classification, approves who gets access, sets acceptable use and retention. Cannot delegate accountability. |
| **Data custodian** | The technical staff (often IT/DBAs) who **implement and maintain** the controls the owner requires. | Runs backups, applies encryption/access controls, patches systems, enforces retention technically. |
| **Data steward** | A person **responsible** for day-to-day data *quality and meaning* in a business area. | Maintains definitions, fixes data-quality issues, ensures data is used per policy. (Custodian = technical guardian; steward = business quality/meaning.) |
| **Data controller** | A **GDPR** term: the party that **determines the purposes and means** of processing personal data — i.e., *decides why and how*. | Legally accountable to regulators and data subjects; must have a lawful basis and honor individual rights. |
| **Data processor** | A **GDPR** term: a party that **processes personal data on the controller's behalf and under its instructions** (e.g., a SaaS vendor). | Acts only on documented controller instructions; bound by a contract (a Data Processing Agreement). Does *not* decide the purpose. |
| **Data Protection Officer (DPO)** | A role **mandated by GDPR** for certain organizations: an independent expert who **oversees** privacy compliance. | Advises on obligations, monitors compliance, is the contact point for the supervisory authority and data subjects. Must be independent, not penalized for doing the job. |

> 💡 **Controller vs processor — the one that trips people up.** The *controller* decides *why and how* personal data is used and carries primary legal accountability. The *processor* only does what the controller tells it to. A hospital (controller) using a cloud billing vendor (processor) is the classic example. These terms come specifically from the EU **GDPR (General Data Protection Regulation)** and its data-processing-agreement requirements.
>
> See also the roles-and-accountability discussion in **[Module 01 — Governance Foundations](./module-01-governance-foundations.md)**.

### Data classification

**Data classification** is the process of labeling data by sensitivity so that everyone knows how carefully to treat it. The label drives the controls: the more sensitive, the stronger the handling requirements. A four-tier scheme is the CAS-005-friendly baseline (public sector uses Unclassified→Top Secret instead, but the logic is identical).

| Level | Meaning (first use) | Example | Handling expectation |
|-------|---------------------|---------|----------------------|
| **Public** | Approved for anyone; no harm if disclosed. | Press releases, published prices. | No confidentiality controls; still protect **integrity**. |
| **Internal** (a.k.a. Internal Use Only) | For employees; low harm if leaked. | Org charts, internal memos. | Access limited to staff; basic access control. |
| **Confidential** | Sensitive; real harm if disclosed. | Customer PII, contracts. | Encryption, need-to-know access, logging. |
| **Restricted** (a.k.a. Highly Confidential) | Most sensitive; severe/regulated harm. | Payment card data, health records, trade secrets. | Strong encryption, strict least-privilege, DLP, audit, sometimes air-gapping. |

Two related terms defined on first use: **PII (Personally Identifiable Information)** is any data that can identify a person (name, SSN, email). **Labeling** is the act of tagging a file/record with its classification (a header, a metadata tag, a watermark) so that both humans and tools can enforce the right handling.

### The data lifecycle

Every piece of data moves through predictable stages, and each stage has its own risks and controls. Governance applies **from cradle to grave**:

**Create → Store → Use → Share → Archive → Destroy.**

### Retention and secure destruction

**Retention** is *how long* you must keep data — often set by law (e.g., tax records for 7 years) balanced against the principle of **data minimization** (keep only what you need, only as long as you need it). A **retention schedule** documents the required period per data type.

**Secure destruction** is *how* you dispose of data so it can't be recovered. Methods scale with media and sensitivity: **crypto-shredding** (destroying the encryption key so ciphertext is useless — the go-to for cloud), **overwriting/wiping**, **degaussing** (destroying a magnetic field on HDDs/tapes), and **physical destruction** (shredding/incinerating disks). NIST SP 800-88 is the standard reference for media sanitization.

### Data sovereignty and residency

**Data residency** is *where* data is physically stored (which country/region). **Data sovereignty** is the legal principle that data is subject to the **laws of the country where it resides**. They matter because a regulation like GDPR restricts transferring EU personal data abroad, and some governments can compel access to data stored in their borders. Cloud regions and contractual clauses are how organizations control this.

### AI governance

**AI governance** is the extension of data governance to systems that *learn from* data and make or assist decisions. CAS-005 stresses it because AI introduces new, distinctly non-traditional risks. Key concepts, each defined:

- **Responsible / ethical AI use** — using AI in ways that are fair, transparent, accountable, and lawful.
- **AI acceptable-use policy (AUP)** — a policy telling staff *which* AI tools are approved, what data may and may not be entered, and who is accountable for outputs.
- **Model risk** — the risk that a model is wrong, degrades over time (**drift**), or is manipulated (e.g., **prompt injection**, **data poisoning**).
- **Training-data provenance** — a documented record of *where the training data came from*, its licensing, and consent — essential for legal defensibility and reproducibility.
- **Bias** — systematic unfairness in outputs (often inherited from skewed training data). **Explainability** — the degree to which a human can understand *why* a model produced a given output.
- **Shadow AI** — employees using unapproved AI tools (pasting sensitive data into a public chatbot). The AI-era cousin of shadow IT, and a top leakage risk.

### Governance of other emerging technologies

The same playbook — inventory it, assign an owner, classify the data it touches, set an acceptable-use policy, monitor it — applies to other fast-moving tech: **IoT** devices, **quantum-resistant cryptography** planning, **blockchain/distributed ledgers**, and **low-code/no-code** platforms. Governance is technology-agnostic: identify, own, classify, control, monitor.

### Accountability and ownership

The thread tying it all together: **every dataset and every AI system needs a named accountable owner.** Ownership is what converts a policy on paper into enforced behavior. If no one owns it, no one protects it.

---

## 3. How It Works (Step by Step) ⚙️

Classification is the hinge: the label a **data owner** assigns determines the controls the **data custodian** enforces at *every* lifecycle stage.

1. **Create / Collect.** Data is generated or ingested. The data owner assigns a **classification** and confirms a **lawful basis** (for personal data). New AI models are inventoried and their **training-data provenance** recorded here.
2. **Store.** The custodian applies controls matching the label — Restricted data gets encryption at rest, strict access, and a defined **residency** region. A **retention** clock starts.
3. **Use.** Access follows **least privilege** and need-to-know. Activity on Confidential/Restricted data is logged. AI usage is bound by the **AI acceptable-use policy**.
4. **Share.** Before data leaves a boundary, controls verify the recipient is authorized, transfer is encrypted, and cross-border **sovereignty** rules are met. **DLP** blocks unauthorized egress (including paste-to-chatbot **shadow AI**).
5. **Archive.** Data no longer actively used but still under retention moves to cheaper, still-protected storage; classification and access controls persist.
6. **Destroy.** When the retention period ends, the custodian performs **secure destruction** appropriate to the media and label, and records a certificate of destruction.

```mermaid
flowchart LR
    A[Create / Collect<br/>assign classification] --> B[Store<br/>encrypt + set residency]
    B --> C[Use<br/>least privilege + logging]
    C --> D[Share<br/>DLP + sovereignty check]
    D --> E[Archive<br/>retain, keep controls]
    E --> F{Retention<br/>expired?}
    F -- No --> E
    F -- Yes --> G[Destroy<br/>secure sanitization + certificate]
    classDef owner fill:#e3f2fd,stroke:#1565c0;
    class A owner;
```

---

## 4. Real-World Examples 🌍

**Example 1 — Classification saves a hospital.** A hospital labels patient records **Restricted**. That label auto-triggers encryption, need-to-know access, and DLP rules. When a nurse tries to email a spreadsheet of patient names to a personal account, DLP recognizes the Restricted tag and blocks it. The **data owner** (Chief Medical Information Officer) is accountable; the **custodian** (IT security) enforces; the **DPO** confirms the lawful basis. No breach, no fine.

**Example 2 — Controller vs processor in a contract.** A retailer (the **controller**) signs up a marketing-email SaaS (the **processor**). Their Data Processing Agreement says the processor may only send campaigns the retailer configures and must delete the list on request. When the processor later wants to reuse the emails to train its own product, that would make *it* a controller for a new purpose — which the contract forbids. Governance caught a would-be violation.

**Example 3 — Data residency.** A European bank chooses an EU cloud region so EU customer data never leaves the bloc, satisfying **sovereignty** rules and avoiding restricted international transfers.

**Example 4 — AI governance scenario (shadow AI).** An analyst pastes an unreleased quarterly earnings spreadsheet (**Restricted**) into a free public chatbot to "summarize it." That data may now be retained and used to train the vendor's model — a disclosure of material non-public information and a possible legal violation. A mature program would have (a) an **AI acceptable-use policy** naming approved enterprise-tier tools that don't train on inputs, (b) DLP rules detecting Restricted data heading to AI domains, and (c) an inventory eliminating **shadow AI**. Post-incident, the company also audits its own customer-facing model for **bias** and adds **explainability** logging so it can justify automated decisions to regulators.

---

## 5. Tools of the Trade 🧰

- **Data catalog & classification (e.g., Microsoft Purview, Collibra, AWS Macie).** *What it does:* discovers data across the estate, auto-classifies it (e.g., detects PII/PCI), and records ownership/lineage. *Usage snippet:*
  ```
  Purview: create a classification rule → "Credit Card Number" →
  scan data source → auto-label matching columns as "Restricted"
  ```
- **DLP — Data Loss Prevention (e.g., Microsoft Purview DLP, Symantec DLP).** *What it does:* inspects data in motion/at rest/in use and blocks unauthorized handling of sensitive labels. *Usage snippet:*
  ```
  Rule: IF content.label == "Restricted" AND destination in {personal-email, public-AI-domains}
  THEN block + alert
  ```
- **Retention & records tooling (e.g., retention labels in Purview, AWS S3 Object Lock).** *What it does:* enforces retention schedules and legal holds, then triggers disposition. *Usage snippet:*
  ```
  aws s3api put-object-retention --bucket records \
    --key tax-2026.pdf --retention '{"Mode":"COMPLIANCE","RetainUntilDate":"2033-04-15"}'
  ```
- **NIST AI RMF (AI Risk Management Framework).** *What it does:* a voluntary framework organizing AI governance into four functions — **Govern, Map, Measure, Manage** — to identify and reduce AI risk. *Usage snippet:*
  ```
  Govern:  publish AI acceptable-use policy + accountable owner
  Map:     inventory each model, its purpose + training-data provenance
  Measure: test for bias, accuracy, robustness, explainability
  Manage:  monitor drift, respond to incidents, retire risky models
  ```
- **ISO/IEC 42001 & ISO/IEC 23894.** *What it does:* 42001 is a certifiable **AI management system** standard; 23894 gives AI risk-management guidance — the ISO complement to the NIST AI RMF.
- **NIST SP 800-88.** *What it does:* the reference standard for **media sanitization** — choosing Clear vs Purge vs Destroy per media type at the destroy stage.

---

## 6. Hands-On / Practice 🧪

**Capstone exercise.** For a fictional company "Northwind Health," produce two short policies. Fill in every bracket; the value is in the *decisions*, not the length.

**Deliverable A — Data Classification Policy (skeleton):**
```
1. Purpose & scope: [what data, which systems]
2. Classification levels: Public | Internal | Confidential | Restricted
   - Definition + 2 examples per level
3. Labeling: [how each level is tagged — metadata/header/watermark]
4. Handling matrix (per level): storage | access | transmission | destruction
   e.g. Restricted → encrypt at rest+transit | least-privilege+MFA |
        approved channels only | crypto-shred / NIST 800-88 Purge
5. Roles: Data Owner = [title], Custodian = [team], Steward = [team], DPO = [name]
6. Retention schedule reference: [link]
7. Exceptions & review cadence: [approver + annual review]
```

**Deliverable B — AI Acceptable-Use Policy (skeleton):**
```
1. Purpose: responsible AI use at Northwind Health
2. Approved tools: [enterprise-tier tools that do NOT train on inputs]
3. Prohibited: entering Confidential/Restricted data into unapproved/public AI;
   using AI output as sole basis for [regulated decisions] without human review
4. Data rules: no PII/PHI into any tool unless [approved + DPA in place]
5. Provenance & bias: models must record training-data provenance;
   customer-facing models tested for bias + provide explainability logs
6. Shadow AI: unapproved tools prohibited; DLP monitors AI domains
7. Accountability: named AI owner; incidents reported to [security team]
8. Review: [quarterly], mapped to NIST AI RMF Govern/Map/Measure/Manage
```

**Self-check:** Does every classification level map to concrete handling? Does the AI policy name a real accountable owner and forbid Restricted data in public tools? If yes, you've operationalized governance.

---

## 7. Pitfalls & Best Practices ⚠️

> ⚠️ **Pitfall: classification with no enforcement.** Labels that don't drive DLP/access controls are decoration. **Best practice:** wire labels to automated controls.

> ⚠️ **Pitfall: no named owner.** "IT owns all data" means no one does. **Best practice:** assign one accountable business owner per dataset/model.

> ⚠️ **Pitfall: keeping data forever "just in case."** More data = more breach liability and e-discovery cost. **Best practice:** enforce retention + minimization; destroy on schedule.

> ⚠️ **Pitfall: confusing controller and processor.** Getting this wrong misassigns legal liability. **Best practice:** document the role in every DPA.

> ⚠️ **Pitfall: ignoring shadow AI.** Bans without approved alternatives push usage underground. **Best practice:** offer sanctioned enterprise AI + monitor with DLP.

> ✅ **Best practices in one line:** classify early, enforce automatically, assign one accountable owner, minimize and destroy on schedule, and govern AI with the same rigor as any other sensitive data system.

---

## 8. Key Terms 🔑

- **Data governance** — rules, roles, and processes ensuring data is accurate, secure, and used properly.
- **Data owner** — senior role *accountable* for a dataset; sets classification and access.
- **Data custodian** — technical role that *implements* the owner's controls.
- **Data steward** — role responsible for data *quality and meaning* in a business area.
- **Data controller (GDPR)** — party that decides the *purpose and means* of processing personal data.
- **Data processor (GDPR)** — party that processes personal data *on the controller's instructions*.
- **DPO (Data Protection Officer)** — GDPR-mandated independent privacy overseer.
- **Data classification** — labeling data by sensitivity (Public/Internal/Confidential/Restricted).
- **PII** — Personally Identifiable Information.
- **Data lifecycle** — Create → Store → Use → Share → Archive → Destroy.
- **Retention** — required duration to keep data; **minimization** = keep no more than needed.
- **Secure destruction** — irreversible disposal (crypto-shred, wipe, degauss, physical); see NIST SP 800-88.
- **Data residency** — where data is physically stored. **Data sovereignty** — laws of that location govern it.
- **AI governance** — governance discipline applied to AI systems.
- **AI acceptable-use policy** — rules for which AI tools and data are permitted.
- **Model risk / drift / bias / explainability** — the model is wrong / degrades / is systematically unfair / is understandable.
- **Training-data provenance** — documented origin/licensing/consent of training data.
- **Shadow AI** — use of unapproved AI tools.
- **NIST AI RMF** — Govern, Map, Measure, Manage framework for AI risk.

---

## 9. Summary & Takeaways ✅

- **Data governance** assigns accountability, classifies data, and controls it across its entire lifecycle — turning data from a liability into a trusted asset.
- **Roles matter:** the *owner* is accountable, the *custodian* implements, the *steward* guards quality; **controller vs processor** are GDPR legal roles you must not confuse, and a **DPO** independently oversees privacy.
- **Classification is the hinge:** the label (Public → Restricted) drives handling at every stage of Create → Store → Use → Share → Archive → Destroy.
- **Retention + secure destruction + minimization** reduce breach and legal exposure; keep only what you need and destroy it irreversibly on schedule.
- **Residency and sovereignty** decide which laws govern your data based on where it lives.
- **AI governance is core to CAS-005:** apply acceptable-use policies, track training-data provenance, test for bias, demand explainability, and stamp out shadow AI.
- **Frameworks operationalize it:** the **NIST AI RMF** (Govern/Map/Measure/Manage) and **ISO/IEC 42001** give repeatable structure.
- **Above all: name an accountable owner** for every dataset and every model — unowned data is unprotected data.

**Further reading:**
- **NIST AI Risk Management Framework (AI RMF 1.0)** — the Govern/Map/Measure/Manage model for AI risk.
- **DAMA-DMBOK (Data Management Body of Knowledge)** — the reference body of knowledge for data governance and stewardship.
- **ISO/IEC 27001** — information security management system requirements underpinning data controls.
- **EU GDPR (Regulation 2016/679) text** — the source of the controller, processor, and DPO definitions.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy
**Q1.** Which role is ultimately *accountable* for a specific dataset, including its classification and who may access it?
- A. Data custodian
- B. Data owner
- C. Data steward
- D. Network administrator

<details><summary>Answer</summary>

**B.** The data owner is the senior business role accountable for the dataset; accountability cannot be delegated. The custodian merely implements the owner's controls.

</details>

**Q2.** What is the correct order of the data lifecycle?
- A. Store → Create → Destroy → Use → Share → Archive
- B. Create → Store → Use → Share → Archive → Destroy
- C. Use → Create → Store → Archive → Share → Destroy
- D. Create → Use → Store → Destroy → Archive → Share

<details><summary>Answer</summary>

**B.** Data is created, stored, used, shared, archived, and finally destroyed. Governance controls apply at every stage.

</details>

**Q3.** Which classification level is appropriate for a company's published press release?
- A. Public
- B. Confidential
- C. Restricted
- D. Internal

<details><summary>Answer</summary>

**A.** A press release is meant for anyone, so it is Public. You still protect its integrity, but not its confidentiality.

</details>

**Q4.** What does the acronym **DPO** stand for?
- A. Data Processing Operator
- B. Digital Protection Officer
- C. Data Protection Officer
- D. Data Privacy Owner

<details><summary>Answer</summary>

**C.** The Data Protection Officer is a GDPR-mandated, independent role that oversees privacy compliance and acts as the contact point for the supervisory authority.

</details>

**Q5.** "Shadow AI" refers to:
- A. AI models trained only at night
- B. Employees using unapproved AI tools outside governance
- C. A backup copy of an approved model
- D. AI used exclusively for cybersecurity

<details><summary>Answer</summary>

**B.** Shadow AI is the use of unsanctioned AI tools (like pasting sensitive data into a public chatbot) — the AI-era cousin of shadow IT and a major data-leakage risk.

</details>

### 🟡 Medium
**Q6.** A hospital hires a cloud vendor that processes patient data strictly according to the hospital's instructions. Under GDPR, the vendor is the:
- A. Data controller
- B. Data processor
- C. Data owner
- D. Data protection officer

<details><summary>Answer</summary>

**B.** The vendor processes personal data on the hospital's behalf and under its instructions, making it the processor. The hospital, which decides the purpose and means, is the controller.

</details>

**Q7.** Which statement best distinguishes a data custodian from a data steward?
- A. The custodian sets classification; the steward funds the project
- B. The custodian handles technical controls; the steward handles data quality and meaning
- C. They are the same role with different titles
- D. The steward encrypts data; the custodian writes policy

<details><summary>Answer</summary>

**B.** The custodian is the technical guardian (backups, encryption, access enforcement), while the steward is responsible for business data quality, definitions, and correct usage.

</details>

**Q8.** What is the difference between data residency and data sovereignty?
- A. They are identical terms
- B. Residency is where data is stored; sovereignty is the legal principle that local laws govern it
- C. Sovereignty is where data is stored; residency is about encryption
- D. Both refer only to backup locations

<details><summary>Answer</summary>

**B.** Residency = the physical/geographic location of the data. Sovereignty = the principle that data is subject to the laws of the country where it resides.

</details>

**Q9.** Which NIST AI RMF function focuses on testing a model for bias, accuracy, and explainability?
- A. Govern
- B. Map
- C. Measure
- D. Manage

<details><summary>Answer</summary>

**C.** "Measure" is the function where AI risks are analyzed and assessed — including bias, robustness, accuracy, and explainability. Govern sets culture/policy, Map establishes context, Manage prioritizes and responds.

</details>

**Q10.** Why is "crypto-shredding" especially useful for destroying data in cloud environments?
- A. It physically shreds the cloud provider's disks
- B. It destroys the encryption key so the ciphertext becomes permanently unreadable
- C. It degausses the SSD
- D. It only hides the data from search

<details><summary>Answer</summary>

**B.** In shared cloud storage you often cannot physically destroy media, so destroying the key renders the encrypted data unrecoverable — an accepted sanitization method for the destroy stage.

</details>

### 🔴 Difficult
**Q11.** An analyst pastes an unreleased earnings spreadsheet labeled Restricted into a free public chatbot. Which combination of controls would have MOST directly prevented the exposure?
- A. A retention schedule and a degausser
- B. An AI acceptable-use policy plus DLP rules that block Restricted labels going to public AI domains
- C. Data residency clauses and a longer archive period
- D. Assigning a data steward to the earnings data

<details><summary>Answer</summary>

**B.** The exposure is a handling/egress failure. An AI AUP defines the rule (no Restricted data into public tools) and DLP enforces it technically by blocking labeled data heading to AI domains. Retention, residency, and stewardship don't stop this egress.

</details>

**Q12.** A SaaS processor wants to reuse a client's customer email list to train its own product. Under GDPR, this is problematic MAINLY because:
- A. Processors are never allowed to store data
- B. Determining a new purpose for the data would make the SaaS a controller, exceeding its processor role and the DPA
- C. Email addresses are always Restricted
- D. Only the DPO may train models

<details><summary>Answer</summary>

**B.** A processor may only act on the controller's documented instructions. Deciding a new purpose (training its own model) means determining purpose and means — that is controller activity, requiring its own lawful basis and breaching the existing DPA.

</details>

**Q13.** A company classifies data but breaches still occur because staff email Confidential files freely. The BEST governance improvement is to:
- A. Add a fifth classification level
- B. Wire classification labels to automated controls like DLP and access policies so labels actually enforce handling
- C. Delete the classification policy
- D. Move all data to Public to reduce confusion

<details><summary>Answer</summary>

**B.** Classification without enforcement is decoration. Linking labels to DLP, encryption, and access controls turns the label into enforced handling. Adding levels or relabeling everything Public does not solve enforcement.

</details>

**Q14.** During an audit, a regulator asks a bank to justify an automated loan-denial decision. The bank cannot explain why the model denied the applicant. This is primarily a failure of:
- A. Data residency
- B. Retention scheduling
- C. Model explainability (and likely bias controls)
- D. Crypto-shredding

<details><summary>Answer</summary>

**C.** Explainability is the degree to which a human can understand why a model produced an output. Inability to justify an automated decision — especially a regulated one — is an explainability failure, often paired with insufficient bias testing.

</details>

**Q15.** An organization keeps all customer data indefinitely "in case it's useful later." From a governance and risk standpoint, the strongest objection is:
- A. It violates data residency automatically
- B. Retaining unnecessary data increases breach liability and e-discovery burden, conflicting with data minimization and retention limits
- C. It makes the data Public by default
- D. It requires a second DPO

<details><summary>Answer</summary>

**B.** Indefinite retention grows the attack surface, legal-hold/e-discovery cost, and regulatory exposure. Data minimization and enforced retention schedules require keeping data only as long as genuinely needed, then destroying it securely.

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