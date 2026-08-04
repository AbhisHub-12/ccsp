# Security Governance 🏛️

> **What you'll learn:** how organizations *govern* security — the ladder of **guidelines → policies → standards → procedures**, the specific policy/standard/procedure documents SY0-701 names, the outside forces (regulatory, legal, industry, geographic) that shape them, how governance is structured (boards, committees, centralized vs. decentralized), and who owns systems and data (owners, controllers, processors, custodians/stewards).
> **Prerequisites:** the earlier modules; basic computer literacy.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Security Program Management & Oversight (Domain 5.0) | 5.1 | Module 01 — Security Governance | Capstone |

---

> 📺 **Watch — Professor Messer's free SY0-701 videos for objective 5.1** [![Watch on YouTube](https://img.shields.io/badge/%E2%96%B6_Watch_on_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/security-policies-sy0-701/)
>
> - [Security Policies — 5.1](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/security-policies-sy0-701/)
> - [Security Standards — 5.1](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/security-standards-sy0-701/)
> - [Security Procedures — 5.1](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/security-procedures-sy0-701/)
> - [Security Considerations — 5.1](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/security-considerations-sy0-701/)
> - [Data Roles and Responsibilities — 5.1](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/data-roles-and-responsibilities-sy0-701/)

---

## 1. In Plain English 🗣️

Every organization needs a way to decide *what "being secure" means for us*, write those decisions down, and make sure people actually follow them. That system of decision-making and oversight is **security governance**. Governance is the "who decides, and how do we hold everyone to it?" layer that sits on top of all the technical controls you've learned so far.

Think of running a household with kids. You have a big-picture **value** ("we keep each other safe"). You turn that into a **house rule** ("everyone's home by 10 p.m."). You get specific ("the front door is locked with the deadbolt, not just the handle"). You explain the exact steps ("here's how to arm the alarm: enter code, press ARM, wait for the beep"). And sometimes you give friendly advice that isn't strictly mandatory ("it's a good idea to text me when you leave a friend's house"). Notice these four things are *different in force and detail* — one is a rule you must obey, one is a precise required setting, one is a step-by-step recipe, and one is optional best-effort advice.

Security governance uses the exact same ladder, with formal names: **policy** (the mandatory rule), **standard** (the specific required setting), **procedure** (the step-by-step recipe), and **guideline** (the optional advice). Getting these four straight is the single most important skill in Objective 5.1.

> 🔑 **Key idea:** Governance answers *who has the authority to make security decisions, how those decisions get written down at four levels of specificity, what outside forces constrain them, and who is accountable for each system and dataset.* Beginners care because in the real world you rarely "hack" your way out of a breach — you get breached because a policy was missing, a standard was ignored, or nobody *owned* the data.

---

## 2. Core Concepts 📚

### The governance document ladder: policy vs. standard vs. procedure vs. guideline

This is the heart of the objective. All four are "governance documents," but they differ in **who writes them, how mandatory they are, and how specific they get.** The relationship flows top-down: guidelines and standards and procedures all exist to *implement* policies.

| Document | What it is | Mandatory? | Specificity | Who owns it | Example |
|----------|-----------|-----------|-------------|-------------|---------|
| **Policy** | A high-level statement of management's intent and rules | **Yes** — required | Low (the "what" and "why") | Senior leadership / board | "All company data must be protected against unauthorized access." |
| **Standard** | A specific, mandatory requirement that supports a policy | **Yes** — required | Medium (the "how much / which") | Security team / architects | "Passwords must be at least 14 characters." |
| **Procedure** | Exact step-by-step instructions to accomplish a task | **Yes** — required (as written) | High (the "exact steps") | Operational teams | "To onboard a user: 1) create AD account, 2) assign role group, 3) …" |
| **Guideline** | Recommended, optional best-practice advice | **No** — advisory | Varies | Anyone (SMEs) | "Consider using a passphrase for easier recall." |

> 🔑 **Key idea:** **Policy = the mandatory *rule* (what/why). Standard = the mandatory *specific requirement* (how much/which). Procedure = the mandatory *step-by-step* (exact how). Guideline = the *optional* recommendation.** A pattern that always works: *policy says "protect passwords," a standard pins the exact length, a procedure lists the steps to enforce/reset them, and a guideline suggests a nice-to-have.*

> 📝 **Exam tip:** If the question stem contains "must / required / mandatory" it's a **policy or standard**; if it says "recommended / suggested / optional / should consider," it's a **guideline**; if it's a numbered list of exact steps, it's a **procedure**. This single cue answers most 5.1 questions.

### Policies

> 📺 **Watch this topic —** [Security Policies (Professor Messer 5.1)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/security-policies-sy0-701/)

A **policy** is a formal, high-level statement, approved by senior management, that states the organization's *intent* and *rules*. Policies are broad and change slowly. SY0-701 names these specific policy types:

- **Acceptable Use Policy (AUP)** — defines how employees may and may not use company systems, networks, and data (e.g., no personal torrents, no storing customer data on personal drives). Users typically sign it. It is a *managerial, directive* control.
- **Information security policies** — the umbrella set of policies governing confidentiality, integrity, and availability of data (data classification, access, remote work, encryption expectations, etc.).
- **Business continuity (BC) policy** — governs how the organization keeps *critical business functions* running during and after a disruption. Focus: keep the business operating.
- **Disaster recovery (DR) policy** — governs how *IT systems and data* are restored after a disaster. DR is the IT-recovery subset that supports BC. Focus: restore technology.
- **Incident response (IR) policy** — defines how the organization detects, responds to, contains, and recovers from security incidents, and who does what.
- **Software development life cycle (SDLC) policy** — governs how software is built securely from requirements through design, coding, testing, deployment, and maintenance (secure coding, code review, testing gates).
- **Change management policy** — governs how changes to systems are requested, reviewed, approved, tested, and rolled back so changes don't cause outages or introduce risk.

> 💡 **Tip:** BC vs. DR trips beginners up. **BC = keep the *business* running** (people, processes, alternate sites, phone trees). **DR = restore the *IT/technology*** (servers, data, backups). DR lives *inside* BC.

### Standards

> 📺 **Watch this topic —** [Security Standards (Professor Messer 5.1)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/security-standards-sy0-701/)

A **standard** is a mandatory, specific requirement that makes a policy concrete and measurable. SY0-701 names these standard areas:

- **Password standard** — exact rules: minimum length, complexity, rotation/history, MFA requirements, lockout thresholds.
- **Access control standard** — how access is granted and reviewed: least privilege, role-based access control (RBAC), joiner/mover/leaver rules, periodic access reviews.
- **Physical security standard** — required badge readers, visitor logging, camera coverage, server-room access rules.
- **Encryption standard** — approved algorithms and key lengths (e.g., "data at rest must use AES-256"), where encryption is required (at rest, in transit), and key-management rules.

### Procedures

> 📺 **Watch this topic —** [Security Procedures (Professor Messer 5.1)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/security-procedures-sy0-701/)

A **procedure** is the exact, repeatable set of steps to carry out a task consistently. SY0-701 names these procedure types:

- **Change management procedure** — the concrete steps to submit, review, approve, implement, and back out a change (ties to the change management policy).
- **Onboarding / offboarding procedures** — the step lists for bringing a new employee in (create accounts, assign least-privilege access, issue equipment, deliver security training) and removing a leaver (disable accounts *promptly*, revoke badges, recover devices, transfer data ownership). Offboarding gaps are a top insider-risk source.
- **Playbooks** — pre-written, step-by-step response guides for a *specific* scenario (e.g., a "ransomware playbook" or "phishing playbook"). Playbooks make incident response fast and consistent and are often automated in a SOAR platform.

### External considerations

> 📺 **Watch this topic —** [Security Considerations (Professor Messer 5.1)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/security-considerations-sy0-701/)

Governance is not created in a vacuum — outside forces constrain what your policies and standards *must* contain. SY0-701 groups these as:

| Consideration | What it means | Example |
|---------------|---------------|---------|
| **Regulatory** | Rules from government regulators you must obey | HIPAA (health data), PCI DSS-driven regulation |
| **Legal** | Laws, contracts, and liability | Breach-notification laws, contractual security clauses |
| **Industry** | Sector-specific requirements/standards | PCI DSS for anyone handling card data |
| **Local / regional / national / global** | Geographic scope of the rules | GDPR (EU/global reach), a state privacy law (regional), a national data-sovereignty law |

> 📝 **Exam tip:** "Local/regional/national/global" is really about *jurisdiction and reach*. GDPR is the classic "global reach" example because it applies to anyone handling EU residents' data, no matter where the company sits.

### Monitoring and revision

Governance documents are living. **Monitoring** means continuously checking whether policies and standards are actually being followed (audits, metrics, compliance scans). **Revision** means updating documents on a schedule and after triggers — new threats, new laws, audit findings, org changes, or incidents. A policy nobody reviews for five years is nearly as bad as no policy.

### Types of governance structures

**Governance structure** = *who holds decision-making authority and how it's organized.* SY0-701 names:

- **Boards** — a board of directors provides top-level oversight and accountability for the whole organization, including security risk.
- **Committees** — smaller focused groups (e.g., a security steering committee) that make or recommend decisions on specific areas.
- **Government entities** — regulators/agencies that impose external governance (they govern *you* from outside).
- **Centralized governance** — one central authority sets policy for the entire organization. *Pros:* consistency, easier compliance. *Cons:* less local flexibility, slower.
- **Decentralized governance** — individual units/regions set their own policies. *Pros:* flexible, fast, locally tuned. *Cons:* inconsistency, harder to audit.

| Structure | Authority sits… | Best when |
|-----------|-----------------|-----------|
| **Centralized** | One central team/authority | You need uniform compliance & control |
| **Decentralized** | Distributed to units/regions | Units differ a lot and need autonomy |

### Roles and responsibilities for systems and data

> 📺 **Watch this topic —** [Data Roles and Responsibilities (Professor Messer 5.1)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/data-roles-and-responsibilities-sy0-701/)

Governance assigns **accountability** for each system and dataset. Confusing these roles is a favorite exam trap — learn them precisely.

| Role | Responsibility | Analogy |
|------|----------------|---------|
| **Data owner** | Senior person **accountable** for a dataset — sets classification and who may access it | The homeowner who decides the rules |
| **Data controller** | The entity that **decides *why and how*** personal data is processed (a GDPR term) | The one giving instructions |
| **Data processor** | The entity that **processes data on the controller's behalf**, following its instructions (often a vendor/cloud provider) | The contractor doing the work |
| **Data custodian / steward** | Handles **day-to-day** protection, storage, backups, and enforcing the owner's rules | The property manager maintaining the house |
| **System owner** | Accountable for a specific **system/application** and its security posture | Owner of a specific machine |

> ⚠️ **Warning:** **Controller vs. processor** and **owner vs. custodian/steward** are the two most-tested distinctions. Controller = *decides the purpose*; processor = *acts on instructions*. Owner = *sets the rules & is accountable*; custodian/steward = *does the hands-on protecting*.

> 💡 **Tip:** Some frameworks split "custodian" (hands-on technical caretaker, e.g., a DBA) from "steward" (ensures data quality/proper use). SY0-701 groups them together; treat both as the *hands-on, day-to-day* protectors implementing the owner's decisions.

---

## 3. How It Works (Step by Step) ⚙️

Here is how governance flows from the top of the organization down to a running control, and how it loops back for improvement:

1. **External forces set the boundaries.** Regulatory, legal, industry, and geographic requirements define what the organization *must* achieve. These are inputs you cannot ignore.
2. **A governance structure takes authority.** The board and/or a security committee accept accountability and decide the org will be centralized or decentralized.
3. **Management writes policies.** High-level, mandatory statements of intent (AUP, information security, BC, DR, IR, SDLC, change management).
4. **Standards make policies specific.** Each policy spawns measurable standards (password length, encryption algorithm, access rules, physical security).
5. **Procedures make standards executable.** Step-by-step instructions (onboarding/offboarding, change management steps, playbooks) tell people exactly what to do.
6. **Guidelines offer optional help.** Non-mandatory best-practice advice supports the above.
7. **Roles assign accountability.** Owners, controllers, processors, and custodians/stewards are named for every system and dataset.
8. **Monitoring checks compliance.** Audits, metrics, and reviews verify reality matches the documents.
9. **Revision closes the loop.** Findings, incidents, and new laws feed updates back into the policies — governance is a cycle, not a one-time event.

```mermaid
flowchart TD
    EXT["External considerations<br/>(regulatory, legal, industry, geographic)"] --> GOV["Governance structure<br/>(board / committee, centralized or decentralized)"]
    GOV --> POL["Policies<br/>(AUP, InfoSec, BC, DR, IR, SDLC, change mgmt)"]
    POL --> STD["Standards<br/>(password, access control, physical, encryption)"]
    STD --> PROC["Procedures<br/>(onboarding/offboarding, change mgmt, playbooks)"]
    POL -.optional.-> GUI["Guidelines<br/>(recommended best practices)"]
    PROC --> ROLES["Roles assigned<br/>(owner, controller, processor, custodian/steward)"]
    ROLES --> MON["Monitoring<br/>(audits, metrics, compliance checks)"]
    MON --> REV["Revision<br/>(update after incidents, audits, new laws)"]
    REV -->|"feedback loop"| POL
```

The specificity increases as you go down the ladder:

```mermaid
flowchart LR
    P["POLICY<br/>'Protect passwords'<br/>(what/why · mandatory)"] --> S["STANDARD<br/>'≥ 14 chars + MFA'<br/>(how much · mandatory)"]
    S --> PR["PROCEDURE<br/>'Steps to set/reset'<br/>(exact steps · mandatory)"]
    P -.-> G["GUIDELINE<br/>'Use a passphrase'<br/>(advice · optional)"]
```

---

## 4. Real-World Examples 🌍

**Example 1 — GDPR controller vs. processor (a real, everyday split).** An online retailer collects customer names and addresses to fulfill orders. The retailer decides *why* and *how* that personal data is used, so it is the **data controller**. It uses a cloud email service to send shipping notifications; that email vendor only handles the data on the retailer's instructions, so the vendor is a **data processor**. Under GDPR (a *global-reach regulatory + legal* consideration), the controller is primarily accountable and must have a contract binding the processor. This exact controller/processor relationship is why almost every SaaS contract now includes a "Data Processing Agreement."

**Example 2 — An offboarding gap becomes a breach.** A company had a solid access-control *standard* and a written offboarding *procedure*, but no one *monitored* whether it was followed. A departing engineer's cloud accounts were never disabled. Weeks later those credentials were used to exfiltrate data. The failure wasn't a missing document — it was missing **monitoring and enforcement** of an existing procedure, and an unclear **data owner** who should have triggered the access removal. Governance is only as strong as its follow-through.

**Example 3 — Centralized governance meeting a regional law.** A U.S. company runs *centralized* governance: one policy set for everyone. When it expands into the EU, GDPR (regional/global) forces additions its U.S. policies never needed — a lawful-basis requirement, breach-notification timelines, and data-subject rights. The security **committee** revises the central policies rather than letting the EU office go *decentralized*, keeping one auditable standard while satisfying the new **regulatory/legal** consideration. This shows external forces driving **revision**.

---

## 5. Tools of the Trade 🧰

For a governance topic, the "tools" are **frameworks, document templates, and reference standards**. You won't run a shell command, but you must recognize these names for the exam.

### NIST SP 800-53 & the NIST Cybersecurity Framework (CSF)
NIST SP 800-53 is the U.S. catalog of controls; CSF 2.0 organizes security into **Govern, Identify, Protect, Detect, Respond, Recover**. The new **Govern** function is exactly this module's subject.
```text
CSF 2.0 functions:
  GOVERN   -> policies, roles, oversight (THIS MODULE)
  IDENTIFY -> know your assets & risk
  PROTECT  -> safeguards (standards/procedures)
  DETECT   -> monitoring
  RESPOND  -> incident response / playbooks
  RECOVER  -> BC/DR
```

### ISO/IEC 27001 & 27002 — the governance-oriented standard
ISO/IEC 27001 defines an **Information Security Management System (ISMS)** — a management framework built on documented policies, roles, monitoring, and continual revision. It is the canonical "governance in a box."

### A policy document skeleton (template you should recognize)
Governance documents follow a predictable structure. Knowing the skeleton helps you tell policy from procedure at a glance.
```text
SECURITY POLICY TEMPLATE
  1. Purpose            -> why this policy exists (intent)
  2. Scope              -> who/what it applies to
  3. Policy statements  -> the mandatory rules (high level)
  4. Roles & responsibilities -> owner, custodian, users
  5. Compliance/enforcement   -> consequences, exceptions
  6. Review cycle       -> revision schedule (e.g., annual)
```
Note there are **no step-by-step instructions** here — those live in the *procedure*. That absence is how you distinguish a policy from a procedure on the exam.

### An incident-response playbook skeleton
```text
PHISHING PLAYBOOK (procedure)
  Step 1: Isolate the affected mailbox/host
  Step 2: Identify recipients & scope
  Step 3: Pull the malicious email org-wide
  Step 4: Reset affected credentials
  Step 5: Document, then revise controls (feedback loop)
```
The presence of numbered, executable steps is the tell-tale sign of a **procedure/playbook**, not a policy.

> 💡 **Tip:** You don't memorize the contents of these frameworks for SY0-701. You *do* need to recognize CSF's **Govern** function, ISO 27001 as the ISMS/governance standard, and the difference between a policy skeleton (no steps) and a procedure skeleton (numbered steps).

---

## 6. Hands-On / Practice 🧪

*No lab needed — governance is a paper discipline. At capstone level, you'll run a mini "governance program review" methodology and produce a deliverable, then check yourself with a classification drill.*

### Part A — Governance program review methodology (the deliverable skeleton)

Imagine you're asked to assess a small company's security governance. Follow this repeatable methodology:

1. **Scope & authority.** Identify the governance structure — is there a board or committee? Is governance centralized or decentralized? *Deliverable line: "Governance is decentralized across 3 regional offices; no central security committee exists."*
2. **External mapping.** List every regulatory/legal/industry/geographic requirement that applies. *Deliverable: a table mapping each requirement to a responsible owner.*
3. **Document inventory.** Confirm each required document exists and find gaps. *Deliverable: a checklist (below).*
4. **Role assignment audit.** For each critical dataset/system, confirm a named owner, custodian/steward, and (for personal data) controller/processor.
5. **Monitoring & revision check.** Confirm each document has a review date and an owner. Flag anything not reviewed in 12+ months.
6. **Findings & recommendations report.** Prioritize gaps (Critical/High/Medium) and recommend fixes.

**Document-inventory checklist (fill in Present/Missing):**

| Governance document | Type | Present? |
|---------------------|------|----------|
| Acceptable Use Policy | Policy | ☐ |
| Information security policy | Policy | ☐ |
| Business continuity plan | Policy | ☐ |
| Disaster recovery plan | Policy | ☐ |
| Incident response policy | Policy | ☐ |
| SDLC policy | Policy | ☐ |
| Change management policy | Policy | ☐ |
| Password standard | Standard | ☐ |
| Access control standard | Standard | ☐ |
| Encryption standard | Standard | ☐ |
| Onboarding/offboarding procedure | Procedure | ☐ |
| Incident playbooks | Procedure | ☐ |

**Sample report skeleton (the capstone deliverable):**
```text
GOVERNANCE REVIEW — Acme Corp
  Executive summary: 4 of 12 required documents missing; DR policy 3 yrs stale.
  Findings:
    [CRITICAL] No incident response policy or playbooks.
    [HIGH]     Offboarding procedure exists but not enforced (no monitoring).
    [MEDIUM]   Governance decentralized -> inconsistent password standards.
  Recommendations: adopt central security committee; author IR policy + playbooks;
    set annual revision cycle with named owners.
```

### Part B — Classification drill (cover the answers, then check)

Classify each item as **Policy / Standard / Procedure / Guideline**, and for the role items name the **role**.

1. "All employees must complete annual security training."
2. "AES-256 must be used for data at rest."
3. "To reset a locked account: 1) verify identity, 2) reset in AD, 3) log the ticket."
4. "We recommend using a password manager."
5. The senior manager accountable for classifying the HR dataset.
6. The cloud vendor that processes customer data per the client's instructions.
7. "Company laptops may not be used to mine cryptocurrency."
8. The DBA who runs backups and enforces access on the database.

**Solutions:**

| # | Item | Answer | Why |
|---|------|--------|-----|
| 1 | Annual training required | **Policy** | High-level mandatory rule ("must") |
| 2 | AES-256 at rest | **Standard** | Specific mandatory requirement (encryption standard) |
| 3 | Numbered reset steps | **Procedure** | Exact executable steps |
| 4 | Recommend a password manager | **Guideline** | Optional advice ("recommend") |
| 5 | Accountable for HR data classification | **Data owner** | Sets classification, accountable |
| 6 | Vendor processing on instructions | **Data processor** | Acts on the controller's instructions |
| 7 | No crypto-mining on laptops | **Policy (AUP)** | Governs acceptable use of company systems |
| 8 | DBA runs backups/enforces access | **Data custodian/steward** | Hands-on day-to-day protection |

> 📝 **Exam tip:** Items 5–8 are the classic role trap. Ask *"who decides?"* (owner/controller) vs. *"who does the hands-on work?"* (custodian/steward/processor) to break every tie.

---

## 7. Pitfalls & Best Practices ⚠️

**Common mistakes**
- **Blurring policy/standard/procedure/guideline.** The #1 error. Remember: policy = mandatory *rule*, standard = mandatory *specific requirement*, procedure = mandatory *steps*, guideline = *optional* advice.
- **Treating guidelines as mandatory (or standards as optional).** Guidelines are advisory; standards are enforceable. Swapping them is a frequent trap.
- **Confusing controller and processor.** Controller *decides the purpose*; processor *acts on instructions*. This matters legally under GDPR.
- **Confusing owner and custodian/steward.** Owner is *accountable and sets rules*; custodian/steward *implements them day-to-day*.
- **Mixing up BC and DR.** BC keeps the *business* running; DR restores the *IT/technology*. DR is a subset of BC.
- **Writing documents once and never revising.** A policy without a review cycle drifts out of date and out of compliance.
- **Having policies but no monitoring.** Unenforced governance (like an ignored offboarding procedure) is how insider breaches happen.
- **Assuming centralized is always "better."** Decentralized governance can be the right call when units genuinely differ — the tradeoff is consistency vs. flexibility.

**Best practices**
- **Build the full ladder:** every policy should be backed by standards, which are backed by procedures, with optional guidelines for extra help.
- **Get executive sponsorship.** Policies need board/committee backing to carry authority.
- **Name an owner and a review date on every document.** No orphan documents.
- **Map external requirements explicitly** (regulatory/legal/industry/geographic) to responsible owners so nothing falls through the cracks.
- **Assign clear data roles** for every dataset — owner, custodian/steward, and (for personal data) controller/processor.
- **Monitor and audit** compliance continuously, and **revise** after incidents, audits, and legal changes — close the feedback loop.
- **Enforce offboarding promptly** — disable access on the last day, not "eventually."

---

## 8. Key Terms 🔑

**Security governance** — the system of decision-making, oversight, and accountability that directs an organization's security program.
**Policy** — a high-level, mandatory statement of management intent and rules (the "what/why").
**Standard** — a specific, mandatory requirement that makes a policy measurable (the "how much/which").
**Procedure** — exact, mandatory step-by-step instructions to perform a task (the "exact how").
**Guideline** — optional, recommended best-practice advice (not mandatory).
**AUP (Acceptable Use Policy)** — defines permitted and prohibited use of company systems and data; a directive policy.
**Information security policy** — the umbrella policy set governing confidentiality, integrity, and availability of data.
**Business continuity (BC)** — keeping critical *business functions* running during/after a disruption.
**Disaster recovery (DR)** — restoring *IT systems and data* after a disaster; a subset of BC.
**Incident response (IR)** — the governed process of detecting, containing, and recovering from security incidents.
**SDLC (Software Development Life Cycle)** — the governed process of building software securely from requirements to maintenance.
**Change management** — the governed process for requesting, approving, testing, and rolling back changes.
**Playbook** — a pre-written, step-by-step response guide for a specific scenario (a procedure), often automated via SOAR.
**Onboarding / offboarding** — the procedures for granting a joiner least-privilege access and promptly revoking a leaver's access.
**Regulatory / legal / industry considerations** — external rules from regulators, laws/contracts, and sector standards that governance must satisfy.
**Local / regional / national / global** — the jurisdictional reach of a requirement (e.g., GDPR has global reach).
**Monitoring** — continuously verifying that policies/standards are actually followed.
**Revision** — updating governance documents on a schedule and after triggers (incidents, audits, new laws).
**Governance structure** — how decision authority is organized: boards, committees, government entities, centralized vs. decentralized.
**Centralized governance** — one central authority sets policy for the whole org (consistent but less flexible).
**Decentralized governance** — units/regions set their own policy (flexible but less consistent).
**Data owner** — senior role accountable for a dataset; sets its classification and access rules.
**Data controller** — the entity that decides *why and how* personal data is processed (GDPR term).
**Data processor** — the entity that processes data on the controller's behalf, per instructions.
**Data custodian / steward** — the hands-on role that stores, protects, backs up, and enforces the owner's rules day-to-day.
**System owner** — the role accountable for a specific system/application and its security posture.

---

## 9. Summary & Takeaways ✅

- **Security governance** is the "who decides and how we hold everyone to it" layer that sits above technical controls.
- The document ladder is **Policy → Standard → Procedure**, with **Guidelines** as optional advice. Policy = mandatory *rule*, standard = mandatory *specific requirement*, procedure = mandatory *steps*, guideline = *optional* recommendation.
- Know the named **policies** (AUP, InfoSec, BC, DR, IR, SDLC, change management), **standards** (password, access control, physical, encryption), and **procedures** (change management, onboarding/offboarding, playbooks).
- **BC keeps the business running; DR restores the IT** — DR is a subset of BC.
- **External considerations** — regulatory, legal, industry, and local/regional/national/global — set the boundaries your governance must satisfy; GDPR is the classic global-reach example.
- Governance is a **cycle**: monitor compliance, then revise documents after incidents, audits, and legal changes.
- **Governance structures** range from a board/committee down to **centralized** (consistent) vs. **decentralized** (flexible) authority.
- Assign clear **data roles**: **owner** sets rules and is accountable, **controller** decides the purpose, **processor** acts on instructions, **custodian/steward** does the hands-on protection.

**Further reading:** CompTIA Security+ SY0-701 Exam Objectives (Objective 5.1); NIST Cybersecurity Framework 2.0 (Govern function); NIST SP 800-53 Rev. 5; ISO/IEC 27001 and 27002 (ISMS and controls); EU GDPR (controller/processor roles).

> 📝 **Exam tip:** For any 5.1 question, silently scan for the trigger word — "must/required" (policy or standard), "steps" (procedure), "recommended/optional" (guideline) — and for role questions ask "who *decides*" (owner/controller) vs. "who *does the hands-on work*" (custodian/steward/processor). Those two habits earn most of the governance points.
