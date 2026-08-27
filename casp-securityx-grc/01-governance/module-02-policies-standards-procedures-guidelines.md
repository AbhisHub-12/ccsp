# Policies, Standards, Procedures & Guidelines 📜

> **What you'll learn:** how the four tiers of governance documents interlock, and how to write, approve, enforce, and retire them across a full policy lifecycle.
> **Prerequisites:** basic security literacy.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Governance, Risk & Compliance (CAS-005 Domain 1.0) | 1.1 | Module 02 — Policies, Standards, Procedures & Guidelines | Capstone |

---

> 📺 **Watch — top video on this topic:** [![YouTube](https://img.shields.io/badge/▶_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=9uyqD5aNets) [CISSP | Domain 1.6 | Policies, Standards, Baselines, Procedures, Guidelines](https://www.youtube.com/watch?v=9uyqD5aNets)

---

## 1. In Plain English 🗣️

Imagine a company is a country. Somebody has to decide the **rules of the land** — what's allowed, what's forbidden, who's responsible when something goes wrong. In security, those rules aren't scribbled on a whiteboard and forgotten. They live in a stack of official documents, and each document sits at a different level of detail.

At the top is a **policy** — a short, high-level statement of intent from leadership. Think of it as the constitution: "We will protect customer data." It says *what* and *why*, almost never *how*.

Below that sit **standards** — the mandatory, specific rules that make the policy real. "All customer data must be encrypted using AES-256." Standards turn a vague promise into a measurable requirement.

Then come **procedures** — step-by-step instructions that a person actually follows. "To encrypt a database, do steps 1 through 9." A procedure is a recipe. Anyone with the recipe should get the same result.

Finally there are **guidelines** — friendly *recommendations*, not commands. "We suggest you rotate your password manager's master key twice a year." Nice to do, but nobody gets fired for skipping it.

> 🔑 **Key idea:** Policy says *what and why*. Standard says *how much / what exactly* (mandatory). Procedure says *how, step by step* (mandatory). Guideline says *here's some advice* (optional). Each tier gets more detailed as you go down.

The reason security professionals care so much about this hierarchy is **enforceability and consistency**. If everyone interprets "keep data safe" their own way, you get chaos. A well-built document set removes ambiguity, survives staff turnover, and gives auditors something concrete to check against.

---

## 2. Core Concepts 📚

### The governance document hierarchy

**Governance** is the system by which an organization directs and controls itself — how decisions get made and who is accountable. Security governance produces a layered set of documents. The four core tiers, from most abstract to most concrete, are **policy → standard → procedure**, with **guidelines** sitting alongside as optional advice. Many organizations add **baselines** as a fifth artifact.

They interlock like Russian dolls. A single policy spawns several standards; each standard may be implemented by one or more procedures; guidelines wrap around any tier to soften and explain it. Trace any procedure upward and you should always land on a policy that authorizes it. If you can't, either the procedure is orphaned or the policy is missing — both are audit findings.

| Tier | Answers | Mandatory? | Typical author | Length |
|------|---------|-----------|----------------|--------|
| Policy | What & why | Yes | Senior leadership / CISO | Short (1–3 pages) |
| Standard | What exactly / how much | Yes | Subject-matter experts | Medium |
| Baseline | Minimum acceptable config | Yes | Engineers / SecOps | Medium |
| Procedure | How, step by step | Yes | Operators / process owners | Long, detailed |
| Guideline | Suggested approach | No | Anyone with expertise | Variable |

### Policies

A **policy** is a formal, high-level statement of management's intent and direction, approved by senior leadership. It is mandatory and broad. It deliberately avoids technical detail so it stays stable — you don't want to reapprove your entire policy every time a product version changes. Three common scopes:

- **Master / organizational (program) policy** — the umbrella document that establishes the security program itself, assigns overall responsibility (e.g., to a CISO), and sets the tone. Sometimes called the *information security policy*.
- **Issue-specific policy** — addresses one particular topic that needs its own treatment, such as remote work, email use, or data classification. The **Acceptable Use Policy (AUP)** is the classic example: it tells users what they may and may not do with company systems and accounts. A **code of conduct** is a related document covering expected ethical and professional behavior.
- **System-specific policy** — narrowly scoped to one system or class of systems, e.g., "the payment gateway must log every transaction." These are the most technical policies and often blur into standards.

> 💡 **Tip:** If you're unsure whether something is a policy or a standard, ask: *"Would this change when we swap vendors or upgrade software?"* If yes, it's probably a standard. Policies should outlive individual technologies.

### Standards

A **standard** is a mandatory requirement that specifies the uniform, measurable rules needed to satisfy a policy. Standards are where "protect data" becomes "AES-256, TLS 1.2 or higher, 14-character minimum passwords." Because they're specific, they change more often than policies. Standards create **consistency**: every team encrypts the same way, so the environment is predictable and auditable. Standards can be internal (written by you) or external (adopted from a body like NIST or ISO).

### Baselines

A **baseline** is a documented minimum acceptable level of security for a specific system, platform, or configuration — the floor nobody may fall below. A **configuration baseline** (also called a hardening baseline) might say: "Every Windows Server disables SMBv1, enforces the local firewall, and applies the CIS Level 1 benchmark." Baselines are consistency-enforcers for technology: deploy 500 servers and every one starts from the same known-good state. They're closely tied to standards but focus on the *as-configured* state of assets.

### Procedures

A **procedure** is a mandatory, detailed, step-by-step set of instructions to accomplish a specific task in a repeatable way. Two flavors you'll hear about constantly:

- **Standard Operating Procedure (SOP)** — the routine "how we do X here" document: onboarding a user, patching a server, provisioning access.
- **Playbook / runbook** — a procedure tuned for a scenario, especially incident response: "if we detect ransomware, do these steps in this order." Playbooks reduce panic and human error during a crisis by pre-deciding the moves.

Procedures are mandatory because their whole point is repeatability — if people improvise, you lose consistency and auditability.

### Guidelines

A **guideline** is a recommended, **non-mandatory** practice that offers advice and flexibility where a hard rule isn't appropriate or possible. Guidelines fill the gaps standards can't — situations too varied to force one rule. "When choosing a strong passphrase, consider a memorable four-word phrase." You *should* follow them; you won't be penalized if a good reason exists to deviate.

### Mandatory vs. discretionary

This is the single most tested distinction. **Policies, standards, baselines, and procedures are mandatory** — compliance is required and non-compliance has consequences. **Guidelines are discretionary (advisory)** — they inform judgment but don't compel it. On an exam, the word "recommended," "suggested," or "should consider" almost always signals a *guideline*; "must," "shall," or "required" signals a mandatory document.

### The policy lifecycle

Documents are living things. A mature program moves every document through a repeatable lifecycle:

1. **Draft** — an owner writes the initial version against an identified need or gap.
2. **Review** — stakeholders (legal, HR, IT, business units) review for accuracy, feasibility, and conflicts.
3. **Approve** — an authorized approver (often senior leadership or a governance committee) formally signs off. This is what gives the document authority.
4. **Publish** — the approved version is placed in the official, controlled repository as the single source of truth.
5. **Communicate** — affected staff are notified, trained, and (for key policies like the AUP) asked to acknowledge/attest they've read it.
6. **Periodic review** — on a set cadence (commonly annual) or after a trigger event (breach, reorg, new regulation), the document is re-examined and updated.
7. **Retire (decommission)** — when a document is obsolete, it's formally withdrawn and archived, not just deleted, so history is preserved.

> ⚠️ **Warning:** A policy nobody has read or acknowledged is nearly worthless in a dispute. The *communicate* and *attest* steps are what let you hold someone accountable. Skipping them is a governance failure, not a paperwork detail.

### Exceptions and exemptions

Reality doesn't always fit the rules. An **exception** (or **exemption**) is a formally approved, documented, time-bound deviation from a mandatory requirement. The gold-standard process: the requester states the business justification, names any **compensating controls** (alternative safeguards that reduce the resulting risk), gets **risk-owner sign-off**, and receives an **expiry date** so the exception is revisited rather than becoming permanent. Undocumented deviations are just violations; documented, approved ones are managed risk.

### Enforcement and consequences

A rule with no teeth is a suggestion. **Enforcement** is the set of mechanisms — technical (blocking non-compliant actions), procedural (audits, reviews), and human (disciplinary action) — that make mandatory documents stick. Effective policies state the **consequences** of violation up front, tied to HR's disciplinary process, so enforcement is fair and defensible.

### Document ownership and version control

Every document needs a named **owner** accountable for keeping it accurate and shepherding it through the lifecycle. **Version control** tracks each revision with a version number, date, author, approver, and change summary, so you always know which version is authoritative and can prove what the rule was at any point in time — critical for audits and legal defense.

---

## 3. How It Works (Step by Step) ⚙️

Here's how a real requirement flows from a business need all the way down to a checkbox an engineer completes:

1. **A need appears.** A regulator, a breach lesson, or leadership decides customer data must be protected. Leadership drafts a one-paragraph **policy**: "All confidential data must be protected from unauthorized disclosure."
2. **Experts write the standard.** Security engineers translate intent into a mandatory, measurable **standard**: "Confidential data at rest must be encrypted with AES-256; in transit with TLS 1.2+."
3. **Engineers set the baseline.** A **configuration baseline** defines the known-good state for the database platform that satisfies the standard.
4. **Operators write the procedure.** An **SOP** lays out steps 1–9 to enable encryption on a new database and verify it.
5. **Someone writes a guideline.** Optional advice: "When key rotation is possible without downtime, prefer quarterly rotation."
6. **The document set goes through the lifecycle** — draft, review, approve, publish, communicate, and schedule its periodic review.
7. **Exceptions are handled.** A legacy system that can't do AES-256 gets a documented, time-boxed **exception** with compensating controls and risk-owner sign-off.
8. **Enforcement runs continuously.** Automated scans flag non-compliant databases; audits confirm procedures were followed; violations trigger consequences.

```mermaid
flowchart TD
    A[Business / regulatory need] --> B[Policy<br/>what & why · mandatory]
    B --> C[Standard<br/>exact rule · mandatory]
    C --> D[Baseline<br/>min config · mandatory]
    C --> E[Procedure / SOP<br/>step by step · mandatory]
    C --> F[Guideline<br/>advice · optional]
    B --> G{Lifecycle}
    G --> H[Draft] --> I[Review] --> J[Approve] --> K[Publish] --> L[Communicate] --> M[Periodic review]
    M -->|still valid| L
    M -->|obsolete| N[Retire / archive]
    E --> O{Can't comply?}
    O -->|yes| P[Exception:<br/>justify + compensating control + sign-off + expiry]
    O -->|no| Q[Comply + enforce]
```

---

## 4. Real-World Examples 🌍

**Acceptable Use Policy at onboarding.** A new hire's first day includes reading the company **AUP** and clicking "I acknowledge." That single attest step means that if they later leak data through personal cloud storage, the organization can point to a signed acknowledgment — turning a fuzzy expectation into an enforceable rule.

**Password requirements.** The organizational policy says "authentication must be strong." The **standard** says "minimum 14 characters, MFA on all remote access." The **guideline** suggests using a passphrase and a password manager. The **procedure** tells the help desk exactly how to reset a locked account. Same topic, four documents, four levels of detail.

**Incident response playbook.** When alerts fire at 2 a.m., the on-call analyst doesn't invent a response — they open the ransomware **playbook** and follow pre-approved steps: isolate host, preserve evidence, notify the IR lead. The playbook is a procedure written for a scenario, and it turns a chaotic night into a controlled process.

**A time-boxed exception.** An old manufacturing system runs software that can't support TLS 1.2. Instead of ignoring the standard, the plant manager files an **exception**: justification (no vendor patch exists), compensating control (the system is isolated on its own network segment), risk-owner sign-off, and a six-month expiry that forces a re-review. Risk is now managed and documented, not hidden.

---

## 5. Tools of the Trade 🧰

**GRC / policy management platforms** (e.g., Archer, ServiceNow GRC, OneTrust, Hyperproof). These centralize the whole document set, run the approval workflow, schedule periodic reviews, track attestations, and map each document to the controls and regulations it satisfies.

```text
Typical workflow in a GRC tool:
  New Policy → assign Owner → route for Review → collect e-signature Approval
             → Publish to portal → push acknowledgment task to all staff
             → auto-set next review date (+12 months)
```

**Document control / DMS with version control** (e.g., Confluence, SharePoint, Git for text-based policies). These provide the single source of truth, enforce check-in/check-out so only one authoritative version exists, and keep a full revision history.

```text
Version history block placed at the top of every document:
  v1.0  2026-01-10  J. Rivera   Initial approval (CISO)
  v1.1  2026-06-02  J. Rivera   Updated cipher to AES-256; approved by GRC board
```

**Policy templates** from reputable bodies — the **SANS security policy templates** library and **NIST / ISO** control catalogs give you battle-tested starting text so you're not writing from a blank page. You adapt the template to your organization rather than reinventing structure.

```text
Adopt-and-adapt pattern:
  1. Download SANS/NIST template for the issue (e.g., Acceptable Use)
  2. Strip placeholders, insert org name, scope, and roles
  3. Reconcile with your existing standards
  4. Run it through your own approval lifecycle
```

**Configuration/compliance scanners** (e.g., CIS-CAT, OpenSCAP) check live systems against a **baseline** and report drift, closing the loop between the written standard and the actual configuration.

---

## 6. Hands-On / Practice 🧪

**Capstone exercise:** Build a complete, interlocking document set for a single issue — *removable media (USB drives)* — that spans all four tiers plus an exception process. Fill in the skeleton below. The goal is to feel how each tier gets more specific while all tracing back to one policy.

```markdown
# ISSUE-SPECIFIC POLICY — Removable Media Use
Owner: __________   Approver: __________   Version: 1.0   Review: annual
Purpose: Protect confidential data from loss/malware via removable media.
Scope: All employees, contractors, and company-owned devices.
Statement (what & why):
  - Removable media MUST NOT be used to store or transfer confidential data
    except where explicitly authorized. [mandatory]
Enforcement & consequences: Violations handled under the HR disciplinary policy.

## SUPPORTING STANDARD — Removable Media Controls   [mandatory]
  - All USB storage ports are disabled by default via endpoint policy.
  - Any authorized USB device MUST use hardware AES-256 encryption.
  - Media MUST be scanned by endpoint AV before any read.

## SUPPORTING BASELINE — Endpoint Configuration   [mandatory]
  - Endpoint agent: USB mass-storage class = blocked; exceptions by AD group.

## SUPPORTING PROCEDURE (SOP) — Requesting USB Access   [mandatory]
  1. Employee opens a ticket stating business need.
  2. Manager approves in the ticket.
  3. SecOps issues an encrypted, asset-tagged USB device.
  4. SecOps adds the user to the "USB-Allowed" AD group.
  5. SecOps logs the issuance in the asset register.

## GUIDELINE — Handling Removable Media   [recommended / optional]
  - Prefer approved cloud transfer over physical media when available.
  - Physically secure devices; report loss within 1 hour.

## EXCEPTION PROCESS
  Requester: ____  Justification: ____  Compensating control: ____
  Risk-owner sign-off: ____  Expiry date: ____ (max 6 months, then re-review)
```

**Deliverable & self-check:**
- [ ] Can you trace the procedure and the standard *upward* to the policy? (No orphans.)
- [ ] Is every mandatory tier labeled mandatory, and the guideline labeled optional?
- [ ] Does the policy name an owner, approver, version, and review cadence?
- [ ] Does the exception include justification, compensating control, sign-off, and expiry?

---

## 7. Pitfalls & Best Practices ⚠️

| Pitfall | Better practice |
|---------|-----------------|
| Putting technical detail (versions, cipher names) in a *policy* | Keep policies stable and high-level; push specifics into standards |
| Writing a guideline but wording it like a rule ("must") | Reserve "must/shall" for mandatory tiers; use "should/consider" for guidelines |
| Policies that are approved but never communicated or attested | Track acknowledgments; unread policies are hard to enforce |
| Documents with no owner and no version history | Assign an owner and maintain a version-control block on every document |
| "Shelfware" — write once, never review | Set a review cadence (e.g., annual) and trigger-based reviews after incidents |
| Undocumented deviations from standards | Route every deviation through a formal exception with expiry and sign-off |
| Permanent exceptions that never expire | Time-box exceptions and force re-review at expiry |
| Deleting retired documents | Archive them; you may need to prove what the rule was at a past date |

> 💡 **Tip:** A quick sanity test for any document: *Who owns it? Is it mandatory or advisory? Which policy does it trace to? When is it next reviewed?* If you can't answer all four, the document isn't governance-ready.

> 🔗 Related Security+ intro: [Security Governance](../../security-plus-sy0-701/05-security-program-management-oversight/module-01-security-governance.md)

---

## 8. Key Terms 🔑

**Policy** — a mandatory, high-level statement of management intent (what & why), approved by leadership.
**Master/organizational policy** — the umbrella policy that establishes the security program and assigns responsibility.
**Issue-specific policy** — a policy addressing one topic, e.g., an Acceptable Use Policy.
**System-specific policy** — a policy scoped to one system or class of systems.
**Acceptable Use Policy (AUP)** — issue-specific policy defining permitted and prohibited use of company systems.
**Code of conduct** — document defining expected ethical and professional behavior.
**Standard** — a mandatory, specific, measurable requirement that implements a policy.
**Baseline** — a documented minimum acceptable security configuration for a system or platform.
**Procedure** — a mandatory, detailed, step-by-step set of instructions for a task.
**SOP (Standard Operating Procedure)** — a procedure for a routine repeatable task.
**Playbook / runbook** — a procedure written for a specific scenario, e.g., incident response.
**Guideline** — a recommended, non-mandatory practice offering advice and flexibility.
**Mandatory vs. discretionary** — mandatory documents (policy/standard/baseline/procedure) require compliance; guidelines are advisory.
**Policy lifecycle** — draft → review → approve → publish → communicate → periodic review → retire.
**Exception / exemption** — a formally approved, time-bound, documented deviation from a mandatory requirement.
**Compensating control** — an alternative safeguard that reduces risk when a primary control can't be met.
**Enforcement** — the technical, procedural, and human mechanisms that make mandatory documents stick.
**Document owner** — the named person accountable for a document's accuracy and lifecycle.
**Version control** — tracking each revision (version, date, author, approver, change summary) to keep one authoritative source.

---

## 9. Summary & Takeaways ✅

- The governance stack goes **policy → standard → baseline → procedure**, each more specific than the last, with **guidelines** as optional advice alongside.
- **Policies** say *what & why* and stay stable; **standards** say *exactly how much* and change more often; **procedures** give repeatable step-by-step *how*; **guidelines** are non-binding recommendations.
- **Mandatory vs. discretionary** is the key distinction: everything except guidelines is mandatory. Watch for "must/shall" (mandatory) vs. "should/consider" (advisory).
- Every document flows through a **lifecycle** — draft, review, approve, publish, communicate, periodic review, retire — and the *communicate/attest* step is what makes enforcement defensible.
- **Exceptions** turn unavoidable deviations into managed risk: justification + compensating control + risk-owner sign-off + expiry.
- **Enforcement with stated consequences**, a named **owner**, and **version control** are what separate real governance from shelfware.
- Trace any procedure upward and it must land on an authorizing policy — no orphans.

**Further reading:**
- **SANS Security Policy Templates** — free, adaptable starting-point policies.
- **NIST SP 800-series** (e.g., SP 800-53 controls, SP 800-12 program guidance) — control and program-management references.
- **ISO/IEC 27002** — code of practice for information security controls, useful for standards.
- **CIS Benchmarks** — configuration baselines for hardening common platforms.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy
**Q1.** Which document type is **high-level, mandatory, and states management's intent (what and why)** without technical detail?
- A. Guideline
- B. Procedure
- C. Policy
- D. Baseline

<details><summary>Answer</summary>

**C.** A policy is the top-tier, mandatory, high-level statement of intent. It deliberately avoids technical specifics so it stays stable over time.

</details>

**Q2.** Which of the following is the **only non-mandatory** document type in the governance hierarchy?
- A. Standard
- B. Guideline
- C. Procedure
- D. Baseline

<details><summary>Answer</summary>

**B.** Guidelines are recommendations (discretionary). Policies, standards, baselines, and procedures are all mandatory.

</details>

**Q3.** A detailed, step-by-step set of instructions for onboarding a new user is best described as a:
- A. Policy
- B. Standard
- C. Procedure (SOP)
- D. Guideline

<details><summary>Answer</summary>

**C.** A step-by-step, repeatable set of instructions is a procedure; a routine one is often called a Standard Operating Procedure (SOP).

</details>

**Q4.** What does an **Acceptable Use Policy (AUP)** primarily define?
- A. The minimum server configuration
- B. Permitted and prohibited use of company systems by users
- C. The exact encryption cipher to use
- D. Step-by-step recovery instructions

<details><summary>Answer</summary>

**B.** The AUP is an issue-specific policy that tells users what they may and may not do with company systems and accounts.

</details>

**Q5.** A documented **minimum acceptable configuration** for all company servers is called a:
- A. Guideline
- B. Baseline
- C. Playbook
- D. Code of conduct

<details><summary>Answer</summary>

**B.** A baseline defines the known-good minimum configuration — the floor no system may fall below.

</details>

### 🟡 Medium
**Q6.** "All data at rest must be encrypted with AES-256." Which tier is this, and why?
- A. Policy, because it protects data
- B. Guideline, because it's a recommendation
- C. Standard, because it's a specific, mandatory, measurable requirement
- D. Procedure, because it involves encryption

<details><summary>Answer</summary>

**C.** Naming a specific algorithm as a mandatory, measurable rule is a standard. The policy behind it would simply say data must be protected.

</details>

**Q7.** In the policy lifecycle, which step most directly enables you to **hold an employee accountable** for a violation?
- A. Draft
- B. Approve
- C. Communicate / attest
- D. Retire

<details><summary>Answer</summary>

**C.** Communicating the policy and collecting acknowledgment/attestation is what makes enforcement defensible — you can prove the person was informed.

</details>

**Q8.** Why do **policies change less often than standards**?
- A. Policies are less important
- B. Policies are high-level and technology-independent, so specifics (which change) live in standards
- C. Standards are optional
- D. Policies are never reviewed

<details><summary>Answer</summary>

**B.** Policies stay abstract and technology-independent so they remain stable; the volatile specifics (versions, ciphers, settings) live in standards and baselines.

</details>

**Q9.** An incident-response document that says "if ransomware is detected, isolate the host, preserve evidence, notify the IR lead" is best called a:
- A. Guideline
- B. Playbook (scenario-specific procedure)
- C. Policy
- D. Baseline

<details><summary>Answer</summary>

**B.** A procedure written for a specific scenario is a playbook (runbook). It pre-decides the response so the team acts consistently under pressure.

</details>

**Q10.** A properly managed **exception** to a mandatory standard should include all of the following EXCEPT:
- A. A business justification
- B. A compensating control
- C. Risk-owner sign-off and an expiry date
- D. Permission to remain in effect indefinitely without review

<details><summary>Answer</summary>

**D.** Exceptions must be time-boxed and re-reviewed at expiry. An indefinite, unreviewed exception defeats the purpose and becomes hidden risk.

</details>

### 🔴 Difficult
**Q11.** An auditor finds a procedure for wiping decommissioned drives, but no policy or standard references data disposal anywhere. What is the MOST accurate finding?
- A. Everything is fine; the procedure covers it
- B. The procedure is orphaned — it lacks an authorizing policy/standard, a governance gap
- C. The procedure should be deleted immediately
- D. A guideline is missing

<details><summary>Answer</summary>

**B.** Every procedure must trace upward to an authorizing policy/standard. An orphaned procedure signals a missing higher-tier document — a governance gap the auditor should flag.

</details>

**Q12.** A legacy PLC on the factory floor cannot support the mandatory TLS 1.2 standard, and no vendor patch exists. Production cannot stop. What is the BEST governance response?
- A. Ignore the standard for that device silently
- B. Rewrite the standard to allow older TLS for everyone
- C. File a documented, time-boxed exception with a compensating control (network isolation) and risk-owner sign-off
- D. Immediately disconnect the PLC regardless of production impact

<details><summary>Answer</summary>

**C.** The correct path is a formal exception: justification, a compensating control such as isolating the device on its own segment, risk-owner sign-off, and an expiry that forces re-review. Silent non-compliance (A) and weakening the standard for all (B) both increase risk.

</details>

**Q13.** Leadership wants password length raised from 12 to 14 characters. To minimize governance overhead while keeping documents accurate, you should primarily update the:
- A. Master policy, then reapprove the entire program
- B. Standard, since the specific value lives there
- C. Guideline, since length is advisory
- D. Procedure only

<details><summary>Answer</summary>

**B.** Specific values belong in standards. Updating the standard (and any dependent baseline/procedure) is enough; the high-level policy needn't change, avoiding a full reapproval.

</details>

**Q14.** During litigation, the company must prove exactly what its data-retention rule was 18 months ago. Which practice makes this possible?
- A. Deleting old policies once superseded
- B. Storing only the current version
- C. Version control with archived, dated, approved revisions
- D. Relying on staff memory

<details><summary>Answer</summary>

**C.** Version control with dated, approved, archived revisions lets you prove which rule was authoritative at any past point — which is why retired documents are archived, not deleted.

</details>

**Q15.** A manager circulates a document titled "Guideline for MFA" that uses the word "must" throughout and disciplines staff who don't comply. What is the core governance problem?
- A. Nothing; guidelines can be enforced
- B. The document is mislabeled — mandatory, enforced content should be a standard/policy, not a guideline
- C. MFA should never be mandatory
- D. Guidelines don't need an owner

<details><summary>Answer</summary>

**B.** Enforcing "must" requirements with consequences makes the content mandatory, which belongs in a standard or policy. Labeling mandatory, enforced rules as a "guideline" creates ambiguity and undermines fair enforcement.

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
