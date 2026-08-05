# Third-Party Risk Assessment and Management 🤝

> **What you'll learn:** how organizations evaluate, contract with, and continuously watch the outside vendors and partners they depend on — and how to control the risk those third parties introduce.
> **Prerequisites:** the earlier modules; basic computer literacy.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Security Program Management & Oversight (Domain 5.0) | 5.3 | Module 03 — Third-Party Risk Assessment and Management | Capstone |

---

> 📺 **Watch — Professor Messer's free SY0-701 videos for objective 5.3** [![Watch on YouTube](https://img.shields.io/badge/%E2%96%B6_Watch_on_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/third-party-risk-assessment-sy0-701/)
>
> - [Third-party Risk Assessment — 5.3](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/third-party-risk-assessment-sy0-701/)
> - [Agreement Types — 5.3](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/agreement-types-sy0-701/)

---

## 1. In Plain English 🗣️

Imagine you run a busy restaurant. You don't grow your own vegetables, forge your own knives, or process your own credit card payments. You rely on suppliers for all of it. Now suppose your vegetable supplier lets rats into their warehouse. Or your payment company gets hacked. Your customers get sick, or their card numbers get stolen — and it's *your* name in the news. You outsourced the work. You never outsourced the responsibility.

That is **third-party risk** in a nutshell. A "third party" is any outside organization your company relies on: a cloud provider, a payroll processor, a software vendor, a cleaning contractor with a key to the building, or a tiny startup whose code library sits deep inside your product. Every one of them can become a doorway an attacker uses to reach *you*.

Think of it like your own house. You can lock every door and window, but the moment you hand a spare key to a plumber, a dog-walker, and a house-sitter, your security is only as good as *their* habits. A single careless key-holder can undo all your locks.

> 🔑 **Key idea:** You can delegate a task to a vendor, but you can never delegate the risk. If their weakness lets attackers into your systems or your customers' data, the accountability still lands on you.

Why should a beginner care? Because some of the largest breaches in history didn't start with the victim company at all — they started with a vendor. Managing third-party risk means three simple habits: check who you let in, write the rules down in contracts, and never assume a vendor stays secure just because they looked secure the day you signed.

> 🖼️ *Suggested image: a house with one front door heavily locked, but a side door held open by a labelled "vendor / contractor" key — showing that the weakest key-holder defines your real security.*

---

## 2. Core Concepts 📚

Third-party risk management — often called **TPRM** or **vendor risk management** — is a *lifecycle*, not a one-time check. You assess a vendor before you hire them, select the best one carefully, lock the expectations into signed agreements, and then keep watching them for as long as the relationship lasts. This section walks every subtopic in that order.

The mindmap below groups the whole topic. Everything you need for the exam hangs off one of these four branches.

```mermaid
mindmap
  root(("Third-Party Risk"))
    Assessment
      Penetration testing
      Right-to-audit clause
      Evidence of internal audits
      Independent assessments
      Supply chain analysis
    Selection
      Due diligence
      Conflict of interest
    Agreements
      SLA
      MOA
      MOU
      MSA
      WO / SOW
      NDA
      BPA
    Monitoring
      Questionnaires
      Rules of engagement
```

In other words: **Assess** (get evidence), **Select** (choose wisely), **Agree** (write it down), **Monitor** (keep checking). Hold those four verbs in your head and every term below finds its home.

### Vendor Assessment

> 📺 **Watch this topic —** [Third-party Risk Assessment (Professor Messer 5.3)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/third-party-risk-assessment-sy0-701/)

**Vendor assessment** is the process of examining a vendor's security posture — how good their defenses actually are — before and during the relationship. You don't take their word for it. You gather evidence. The main techniques:

- **Penetration testing** — an authorized simulated attack against a system to find exploitable weaknesses before real attackers do. With a vendor, you either review the results of a pen test they already had done, or you negotiate the right to have one performed against the service they provide you. It answers one question: "if someone attacked this, would it hold?"
- **Right-to-audit clause** — a contract term that gives *you* the legal right to inspect the vendor's security controls, processes, and sometimes their facilities — either yourself or through an appointed auditor. Without this clause in the contract, the vendor can simply refuse to let you look.
- **Evidence of internal audits** — proof that the vendor regularly checks *itself*. A mature vendor has an internal audit function that reviews its own controls and produces reports. Asking to see these tells you whether security is a habit or a one-time show.
- **Independent assessments** — reviews performed by a neutral outside party rather than the vendor's own staff. Because the assessor has no reason to hide problems, these carry more weight. Common examples: a **SOC 2 report** (System and Organization Controls — an independent auditor's report on a service provider's controls) and **ISO/IEC 27001 certification** (an internationally recognized information-security management standard).
- **Supply chain analysis** — examining the *chain* of suppliers behind your vendor, because your vendor has vendors too. Software you buy may contain open-source components, cloud services, and hardware from dozens of other companies. A weakness anywhere in that chain can reach you. Supply chain analysis maps those dependencies and evaluates their risk.

The thing to remember: a confident answer on a form is not evidence. A signed independent report or a pen-test result is.

> 💡 **Tip:** "Trust, but verify" is the whole mindset. Treat every vendor claim like a stranger at your door saying "I'm the electrician" — you still check the ID badge before you let them in.

### Vendor Selection

Before signing, you choose *which* vendor to trust. Two concepts dominate:

- **Due diligence** — the homework you do before committing. It means investigating a vendor's financial stability, reputation, security certifications, legal history, and references, so you make an informed decision rather than a blind one. Skipping due diligence is how organizations end up bound to a vendor that quietly fails an audit six months later.
- **Conflict of interest** — a situation where someone involved in the selection has a competing loyalty that could bias the decision. For example, if the manager choosing the vendor is related to the vendor's owner, or holds shares in the company, their judgment can't be trusted to serve your organization first. Identifying and disclosing conflicts of interest keeps vendor selection fair and defensible.

### Agreement Types

> 📺 **Watch this topic —** [Agreement Types (Professor Messer 5.3)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/agreement-types-sy0-701/)

Once you've picked a vendor, you write the relationship down. Different documents serve different purposes, and Security+ expects you to know each acronym. Here they are in plain language first; the full comparison table is in Section 5.

- **SLA — Service-Level Agreement:** commits the vendor to measurable performance levels (e.g., 99.9% uptime, four-hour response). It defines what "good enough" means, and often the penalties for missing it.
- **MOA — Memorandum of Agreement:** a formal document describing agreed roles and responsibilities between parties. More binding and specific than an MOU.
- **MOU — Memorandum of Understanding:** a document expressing a shared intention to work together. It signals goodwill and general direction, but is usually *not* legally enforceable.
- **MSA — Master Service Agreement:** an overarching contract that sets the standard terms once (payment, liability, confidentiality), so individual projects don't renegotiate them every time.
- **WO/SOW — Work Order / Statement of Work:** a document defining the specific deliverables, timeline, and scope for one piece of work — usually issued *under* an MSA.
- **NDA — Non-Disclosure Agreement:** a legal contract obligating parties to keep shared confidential information secret.
- **BPA — Business Partnership Agreement:** a contract between business partners defining ownership, responsibilities, profit sharing, and how disputes or exits are handled.

A useful mental picture: an **MOU** is a handshake ("let's work together sometime"), an **MSA** is the master rulebook everyone signs once, and each **SOW** is a single game played under that rulebook. The **SLA** is the scoreboard that says exactly what "winning" looks like.

> 📝 **Exam tip:** Remember the enforceability spectrum — **MOU** = intentions (weakest), **MOA** = specific responsibilities, and a signed **SLA/MSA/SOW** = binding and measurable. The exam loves to ask which document *guarantees a performance metric*. The answer is the **SLA**.

### Vendor Monitoring

Signing a contract is the start, not the end. A vendor secure at onboarding can drift into insecurity. **Vendor monitoring** is the ongoing verification that a vendor still meets expectations.

- **Questionnaires** — structured sets of security questions sent to vendors on a schedule to gauge their current posture (patching cadence, encryption, incident history). They scale well across many vendors but rely on honest self-reporting, so pair them with evidence.
- **Rules of engagement (ROE)** — the agreed boundaries for any active testing (like a pen test) against a vendor's systems: what is in scope, what is off-limits, when testing may occur, and who to contact. ROE keeps authorized testing legal, safe, and non-disruptive.

Put simply: questionnaires are the routine check-up, and rules of engagement are the safety rules before anyone runs an actual test.

---

## 3. How It Works (Step by Step) ⚙️

The third-party risk lifecycle runs in a repeating loop. You don't just walk it once — a healthy program cycles back to monitoring forever, and re-assesses whenever something changes. Here's the mechanism, step by step:

1. **Identify need & candidates** — the business decides it needs an outside service and shortlists vendors.
2. **Due diligence** — investigate each candidate's finances, reputation, and certifications; screen for conflicts of interest.
3. **Assess** — request independent assessments (SOC 2, ISO 27001), evidence of internal audits, and pen-test results; run supply chain analysis on their dependencies.
4. **Select** — choose the best-fit vendor based on assessed risk versus benefit.
5. **Contract** — negotiate agreements: MSA for umbrella terms, SOW for the specific work, SLA for performance, NDA for confidentiality, and a right-to-audit clause so you can inspect later.
6. **Onboard** — grant only the access the vendor needs (least privilege) and record the relationship in a vendor inventory.
7. **Monitor continuously** — send periodic questionnaires, review updated audit reports, and run authorized tests under agreed rules of engagement.
8. **Offboard** — when the relationship ends, revoke access, retrieve or destroy your data, and confirm the NDA survives termination.

The flowchart below shows the loop, including the two decision points where you can bounce a vendor back or exit the relationship entirely.

```mermaid
flowchart TD
    A["Identify need & candidates"] --> B["Due diligence + conflict-of-interest check"]
    B --> C["Assess: independent assessments, internal audit evidence, pen test, supply chain analysis"]
    C --> D{"Acceptable risk?"}
    D -- "No" --> A
    D -- "Yes" --> E["Select vendor"]
    E --> F["Contract: MSA / SOW / SLA / NDA + right-to-audit"]
    F --> G["Onboard: least-privilege access"]
    G --> H["Monitor: questionnaires, audits, tests under ROE"]
    H --> I{"Still meets expectations?"}
    I -- "Yes" --> H
    I -- "No" --> J["Remediate or offboard: revoke access, reclaim data"]
    J --> A
```

The one exchange people find hardest is the *right-to-audit* moment — you asking, the vendor answering. The sequence below shows why that clause matters: without it written into the contract, the vendor can politely say no.

```mermaid
sequenceDiagram
    participant You as Your Organization
    participant V as Vendor
    participant A as Independent Auditor
    You->>V: Request evidence (SOC 2, internal audit, pen-test results)
    V-->>You: Provide latest independent reports
    You->>V: Invoke right-to-audit clause
    V-->>You: Grant inspection (because the contract requires it)
    You->>A: Commission independent assessment
    A-->>You: Report findings + residual risk rating
    Note over You,V: No right-to-audit clause? The vendor can simply refuse.
```

---

## 4. Real-World Examples 🌍

**The retail HVAC breach (2013).** A major U.S. retailer suffered one of the largest card-data breaches on record. Attackers didn't break the retailer's front door — they stole network credentials belonging to a **heating and air-conditioning contractor** that had remote access for maintenance. From that vendor's foothold, they pivoted into the payment systems. Lessons: segment vendor access, apply least privilege, and monitor third-party connections. Proper vendor assessment and network segmentation could have contained it.

**The software supply-chain compromise (2020).** Attackers compromised the build system of a widely used network-management software vendor and slipped malicious code into a routine software update. Thousands of organizations that trusted that update — including government agencies — installed the backdoor themselves. This is **supply chain analysis** made vivid: you inherit the security of everyone whose code runs in your environment, even code you never wrote.

**A realistic SLA scenario.** A hospital signs a cloud vendor with an SLA promising 99.99% uptime and encryption at rest. Six months in, an outage exceeds the SLA. Because the performance target and remedy were written down, the hospital invokes the SLA's service credits and, more importantly, uses the **right-to-audit clause** to inspect the vendor's incident response — turning a vague complaint into an enforceable review.

> 🔑 **Key idea:** Notice the pattern across all three stories. The victim did nothing "wrong" at their own perimeter. The risk walked in through a trusted vendor door. That is exactly why assessment and monitoring exist.

---

## 5. Tools of the Trade 🧰

For governance topics like this, the "tools" are frameworks, report types, and the agreement documents themselves. Don't be intimidated by the acronyms — each one is just a named piece of paper with a specific job.

**Agreement-type acronyms — the must-memorize table.** Read it top to bottom by the "Binding?" column: the further down toward "usually not binding," the closer you are to a handshake rather than a contract.

| Acronym | Full name | Purpose | Binding? |
|---------|-----------|---------|----------|
| **SLA** | Service-Level Agreement | Sets measurable performance targets (uptime, response time) and penalties | Yes, enforceable |
| **MOA** | Memorandum of Agreement | Defines specific agreed roles and responsibilities between parties | Often binding |
| **MOU** | Memorandum of Understanding | States a shared intent to cooperate; general direction | Usually not binding |
| **MSA** | Master Service Agreement | Umbrella contract fixing standard terms reused across projects | Yes, enforceable |
| **WO/SOW** | Work Order / Statement of Work | Defines deliverables, scope, and timeline for one specific job (under an MSA) | Yes, enforceable |
| **NDA** | Non-Disclosure Agreement | Obligates parties to keep shared confidential information secret | Yes, enforceable |
| **BPA** | Business Partnership Agreement | Defines partner ownership, responsibilities, profit sharing, and exit terms | Yes, enforceable |

The one to remember is the odd one out: the **MOU** is the only entry that is usually *not* enforceable. If an exam question describes a "non-binding statement of intent," it's pointing straight at the MOU.

**Independent assessment reports** — request one of these instead of trusting a checkbox:

```text
SOC 2 Type II   -> Independent auditor tests a service provider's controls
                   OVER A PERIOD (e.g., 6-12 months). Strongest common proof.
SOC 2 Type I    -> Controls assessed at a single point in time. Weaker.
ISO/IEC 27001   -> Certification that a formal Information Security
                   Management System (ISMS) exists and is audited.
```

The distinction that trips people up: a **Type II** report watches the controls *work over months*, while a **Type I** just confirms they *existed on one day*. Type II is the stronger proof. Ask for the *latest* report and check its date and scope — an old or narrowly scoped report can hide the systems you actually care about.

**A vendor security questionnaire (excerpt)** — the recurring monitoring tool:

```text
1. Do you encrypt customer data at rest and in transit? (Y/N + method)
2. What is your patch SLA for critical vulnerabilities? (days)
3. Have you had a breach in the last 24 months? (Y/N + summary)
4. Do you hold SOC 2 Type II or ISO 27001? (attach latest report)
5. Do you use subcontractors that process our data? (list them)
```

Question 5 is your **supply chain analysis** hook — it reveals the fourth parties hiding behind your vendor.

**Rules of engagement (ROE) — a scoping snippet** for authorized testing:

```text
In scope:      api.vendor-portal.example.com, staging environment only
Out of scope:  production database, any customer PII, DoS/stress testing
Window:        Sat 02:00-06:00 UTC only
Emergency:     stop testing immediately and call +1-555-0100 on any outage
Authorization: signed by vendor CISO on file  <- required before any test
```

Read that last line first every time. The signed authorization is what separates a legitimate test from a crime.

> ⚠️ **Warning:** Never run a penetration test against a vendor (or anyone) without written authorization and agreed rules of engagement. Unauthorized testing is illegal, regardless of good intent.

> 🖼️ *Suggested image: a simple hierarchy diagram — "You" at the top, your direct "Vendor" below, and several smaller "Subcontractors / open-source libraries" beneath that, with the whole lower tier circled and labelled "supply chain — you inherit this risk."*

---

## 6. Hands-On / Practice 🧪

*Scope note: this is a paper exercise. No systems are touched; all testing referenced is hypothetical and would require written authorization.*

Because this is a **capstone** governance topic, your practice is to run a small third-party risk *engagement* end to end and produce the deliverables — the same skeleton a real analyst would use.

**Scenario:** Your company wants to adopt "PayFlow," a startup payment-processing SaaS, to handle customer card data.

**Step 1 — Scope the engagement.** Write one sentence stating what you're assessing and why.
> *Assess PayFlow's security posture before granting it access to cardholder data, to keep the risk within our tolerance.*

**Step 2 — Due diligence checklist.** Fill in what you'd verify:

| Item | What you'd check |
|------|------------------|
| Financial stability | Is PayFlow funded enough to survive the contract term? |
| Reputation/references | Two existing customers of similar size |
| Conflict of interest | Does anyone on our selection team have a stake in PayFlow? |
| Certifications | Does PayFlow hold SOC 2 Type II and PCI DSS? |

**Step 3 — Evidence request list.** What you'd demand before signing: latest SOC 2 Type II report, evidence of internal audits, most recent independent pen-test summary, and a subcontractor list (supply chain analysis).

**Step 4 — Contract package.** Match each need to the correct agreement:

| Need | Correct document |
|------|------------------|
| Keep our data secret | **NDA** |
| Guarantee 99.9% uptime | **SLA** |
| Standard reusable terms | **MSA** |
| Define this specific integration project | **SOW** |
| Reserve our right to inspect them later | **right-to-audit clause** |

**Step 5 — Monitoring plan (deliverable skeleton).**
```
Vendor Risk Report — PayFlow
1. Summary & residual risk rating (Low/Med/High)
2. Assessment evidence reviewed (with dates)
3. Open findings + remediation owners + due dates
4. Ongoing monitoring: quarterly questionnaire, annual SOC 2 refresh
5. Re-assessment / offboarding triggers
```

**Practice questions (with solutions):**
1. *Which document guarantees a measurable performance level?* → **SLA.**
2. *A vendor says "we plan to collaborate on security research" with no binding terms — which document?* → **MOU** (intent, not enforceable).
3. *You want to legally inspect a vendor's controls next year — what must be in the contract?* → a **right-to-audit clause.**
4. *A form answer claims strong security; what's stronger evidence?* → an **independent assessment** such as a SOC 2 Type II report.

---

## 7. Pitfalls & Best Practices ⚠️

**Common mistakes**
- **Assessing once, never again.** Vendors drift; a clean report at signing says nothing about today. Re-assess on a schedule.
- **No right-to-audit clause.** Without it in writing, you have no lever to inspect a vendor when something looks wrong.
- **Trusting questionnaires alone.** Self-reported answers can be optimistic or dishonest. Back them with independent evidence.
- **Ignoring the supply chain.** Focusing only on your direct vendor while their subcontractors quietly process your data is a blind spot attackers exploit.
- **Over-provisioning vendor access.** Giving a contractor broad network access "for convenience" is exactly how the HVAC breach happened.
- **Confusing MOU with a binding contract.** An MOU is a handshake in writing, not an enforceable guarantee.
- **Undisclosed conflicts of interest** biasing vendor selection toward a friend's or relative's company.

**Best practices**
- Apply **least privilege** to every vendor connection and segment it from critical systems.
- Maintain a **vendor inventory** with each vendor's data access, risk rating, and last assessment date.
- Bake **right-to-audit, SLA, and NDA** terms into contracts by default.
- Require **independent assessments** (SOC 2 Type II / ISO 27001) and check their date and scope.
- Define **rules of engagement** in writing before any authorized testing.
- Plan **offboarding** up front: revoke access, reclaim or destroy data, confirm surviving NDA terms.

> 💡 **Tip:** If you fix only one thing today, make it the **vendor inventory**. You can't monitor, re-assess, or offboard a vendor you forgot you had.

---

## 8. Key Terms 🔑

| Term | Definition |
|------|------------|
| **Third-party risk** | The risk introduced to your organization by outside vendors and partners you depend on. |
| **Vendor assessment** | Evaluating a vendor's security posture using evidence such as audits, assessments, and pen-test results. |
| **Penetration testing** | An authorized simulated attack to find exploitable weaknesses before real attackers do. |
| **Right-to-audit clause** | A contract term granting you the legal right to inspect a vendor's controls. |
| **Internal audit** | A vendor's self-review of its own controls; evidence of it shows security maturity. |
| **Independent assessment** | A security review by a neutral third party (e.g., SOC 2, ISO 27001). |
| **Supply chain analysis** | Examining the chain of suppliers behind your vendor for inherited risk. |
| **Due diligence** | The investigative homework done on a vendor before committing. |
| **Conflict of interest** | A competing loyalty that could bias a decision such as vendor selection. |
| **SLA — Service-Level Agreement** | Commits a vendor to measurable performance levels and penalties. |
| **MOA — Memorandum of Agreement** | A formal document defining specific agreed responsibilities. |
| **MOU — Memorandum of Understanding** | A usually non-binding statement of shared intent to cooperate. |
| **MSA — Master Service Agreement** | An umbrella contract fixing standard terms reused across projects. |
| **WO/SOW — Work Order / Statement of Work** | Defines deliverables, scope, and timeline for one specific job. |
| **NDA — Non-Disclosure Agreement** | Obligates parties to keep shared confidential information secret. |
| **BPA — Business Partnership Agreement** | Defines partner ownership, responsibilities, profit sharing, and exit terms. |
| **Questionnaire** | A recurring structured set of security questions used to monitor a vendor. |
| **Rules of engagement (ROE)** | The agreed scope, timing, and limits for authorized testing. |

---

## 9. Summary & Takeaways ✅

- You can outsource a task to a vendor but never the **risk or accountability** — third-party weaknesses become your breaches.
- **Assess before you trust:** gather evidence (pen tests, independent SOC 2/ISO reports, internal-audit proof) rather than accepting claims.
- **Supply chain analysis** matters because you inherit the security of everyone in your vendor's chain, not just the vendor.
- **Due diligence** and screening for **conflicts of interest** keep vendor selection informed and fair.
- Know the **agreement types cold:** SLA (measurable performance), MOA (responsibilities), MOU (intent, usually non-binding), MSA (umbrella terms), WO/SOW (specific work), NDA (secrecy), BPA (partnership terms).
- Always contract a **right-to-audit clause** so you can inspect the vendor later.
- **Monitor continuously** with questionnaires and refreshed assessments; run any testing only under written **rules of engagement**.
- Enforce **least privilege** on vendor access and plan **offboarding** from day one.

**Further reading:** CompTIA Security+ SY0-701 Objective 5.3; NIST SP 800-161 (Cybersecurity Supply Chain Risk Management); NIST SP 800-53 (control family SA — System and Services Acquisition); ISO/IEC 27001 and 27036 (supplier relationship security); AICPA SOC 2 Trust Services Criteria.

> 📝 **Exam tip:** If a question asks which agreement *guarantees a measurable service level*, the answer is the **SLA**; if it describes a non-binding statement of intent, it's the **MOU**.
