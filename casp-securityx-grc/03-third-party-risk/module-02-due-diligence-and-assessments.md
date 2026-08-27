# Due Diligence & Vendor Assessments 🔍

> **What you'll learn:** how to investigate a vendor's security *before* and *during* a relationship — choosing an assessment method, using standardized questionnaires, validating third-party attestations instead of trusting claims, scoring findings, and deciding whether to accept or remediate the residual risk.
> **Prerequisites:** Vendor Risk Lifecycle & Tiering (previous module).

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Governance, Risk & Compliance (CAS-005 Domain 1.0) | 1.4 | Module 02 — Due Diligence & Vendor Assessments | Capstone |

---

> 📺 **Watch — top video on this topic:** [![YouTube](https://img.shields.io/badge/▶_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=Ldneq_BTU0k) [Vendor Risk Assessment Explained](https://www.youtube.com/watch?v=Ldneq_BTU0k)

---

> 🔗 Related Security+ intro: [Third-Party Risk](../../security-plus-sy0-701/05-security-program-management-oversight/module-03-third-party-risk.md)

---

## 1. In Plain English 🗣️

Imagine you're about to hand a stranger the keys to your house so they can water your plants while you're away. You wouldn't just trust a friendly smile. You'd ask questions ("Have you done this before? Will you lock up?"), you'd check references, and maybe you'd watch how they handle the first visit. **Vendor due diligence** is exactly that, but for companies you're about to trust with your data, your customers, or your systems.

**Due diligence** simply means "the reasonable investigation you do before making a decision." A **vendor** (also called a **third party** or **supplier**) is any outside company you rely on — a payroll processor, a cloud host, a marketing SaaS tool, a shredding service. When that vendor touches your sensitive data or connects to your network, *their* weaknesses become *your* problem. A breach at your vendor can leak your customers' records just as surely as a breach in your own building.

So before you sign a contract, and periodically afterward, you run a **vendor assessment**: a structured review of how well the vendor protects the things you care about. The whole point is to answer one question with evidence rather than hope: *"Is the risk of working with this vendor low enough that we're willing to accept it?"*

The beginner's trap is thinking due diligence is a one-time checkbox at signing. It isn't. It's a repeating cycle, and — crucially — it's about **proof, not promises**. Anyone can *say* they encrypt data. Due diligence means asking them to *show you*.

---

## 2. Core Concepts 📚

### 2.1 What vendor due diligence actually is

**Vendor due diligence** is the practice of gathering and verifying information about a vendor's security, privacy, financial, and operational health so your organization can make an informed risk decision. In this module we focus on the **security and compliance** slice, which is what CAS-005 tests.

It has three jobs:
1. **Discover** what controls the vendor claims to have (policies, encryption, access control, incident response).
2. **Validate** whether those claims are actually true.
3. **Decide** what to do about the gaps — accept them, require fixes, or walk away.

### 2.2 Assessment methods

There is no single "the assessment." You pick a method (or blend of methods) proportional to how risky the vendor is. Higher-tier vendors (those handling your most sensitive data — see the previous module on tiering) get deeper, costlier scrutiny.

- **Questionnaire-based assessment** — You send the vendor a structured list of security questions; they answer in writing. Cheap and scalable, but it's **self-attestation** (the vendor grading their own homework), so it's the *weakest* form of evidence on its own.
- **Evidence review** (also called **documentation review**) — You ask for and examine actual artifacts: audit reports, certificates, policy documents, penetration-test summaries, network diagrams. Much stronger, because you're looking at things an independent party produced or that would be hard to fake.
- **Onsite assessment** — Your team physically visits the vendor's facility or data center to observe controls, interview staff, and inspect systems firsthand. The most thorough and most expensive; reserved for your highest-risk, most critical vendors.
- **Remote assessment** — The same interviews and walkthroughs conducted over video conference and screen-share instead of in person. Cheaper and faster than onsite, though you can't physically inspect a badge reader or a locked server cage.

> 💡 **Rule of thumb:** questionnaire for low-tier vendors, questionnaire + evidence review for mid-tier, and add onsite/remote deep-dives for high-tier and critical vendors.

### 2.3 Standardized questionnaires

Rather than every company inventing its own security questionnaire (exhausting for vendors who get hundreds of them), the industry created **standardized questionnaires**. Two dominate the exam:

- **SIG — Standardized Information Gathering questionnaire**, maintained by **Shared Assessments**. A broad, industry-agnostic set of questions organized into risk domains (access control, HR security, incident response, physical security, and more). It comes in two main sizes: **SIG Core** (the full, deep version) and **SIG Lite** (a shorter, high-level subset for lower-risk vendors or a first pass).
- **CAIQ — Consensus Assessments Initiative Questionnaire**, maintained by the **Cloud Security Alliance (CSA)**. Purpose-built for **cloud service providers**. Its questions map directly to the CSA **Cloud Controls Matrix (CCM)**, a control framework for cloud. A lighter variant, **CAIQ Lite**, exists for quicker screens.

> **Term:** *Self-attestation* — a vendor asserting (usually in writing) that they meet a requirement, without independent proof. Questionnaires are self-attestation until you validate them.

| | **SIG (Shared Assessments)** | **CAIQ (Cloud Security Alliance)** |
|---|---|---|
| Full name | Standardized Information Gathering | Consensus Assessments Initiative Questionnaire |
| Maintained by | Shared Assessments | Cloud Security Alliance (CSA) |
| Best for | Any third party (broad, industry-agnostic) | Cloud/SaaS providers specifically |
| Maps to | Its own risk domains; crosswalks to many frameworks | CSA Cloud Controls Matrix (CCM) |
| Sizes | SIG Core (deep) and SIG Lite (high-level) | CAIQ and CAIQ Lite |
| Nature | Self-attestation (vendor answers) | Self-attestation (vendor answers) |

### 2.4 Reviewing third-party attestations

A **third-party attestation** is a statement about a vendor's controls produced or examined by an **independent** party (an auditor or certification body), not the vendor itself. Because someone independent stands behind it, it's far more trustworthy than a self-completed questionnaire. The three you must know:

- **SOC 2 report** — SOC 2 (System and Organization Controls 2) is an audit report produced by a licensed CPA firm under standards from the **AICPA** (American Institute of Certified Public Accountants). It evaluates a service organization's controls against five **Trust Services Criteria**: Security, Availability, Processing Integrity, Confidentiality, and Privacy (Security is always included; the others are optional). There are two flavors:
  - **SOC 2 Type I** — controls are *suitably designed* at a single point in time. ("On this date, the controls looked right on paper.")
  - **SOC 2 Type II** — controls were *designed and operating effectively* over a **period** (typically 3–12 months). Stronger, because it proves the controls actually ran, not just that they existed on paper.
- **ISO/IEC 27001 certificate** — ISO 27001 is an international standard for an **ISMS (Information Security Management System)**. A certificate means an accredited body audited the vendor and confirmed their security *management system* meets the standard. The all-important companion document is the **Statement of Applicability (SoA)**, which lists exactly which controls are in scope — a certificate is meaningless if the scope excludes the service *you* use.
- **Penetration test summary** — A **penetration test (pen test)** is an authorized simulated attack by ethical hackers to find exploitable weaknesses. Vendors rarely share the full report (it's a hacker's roadmap), so they provide a **summary** (also called an **attestation letter** or **executive summary**): who tested, when, scope, and confirmation that findings were remediated.

| | **SOC 2 report** | **ISO/IEC 27001 certificate** |
|---|---|---|
| Produced by | Licensed CPA firm (AICPA standards) | Accredited certification body |
| What it proves | Controls meet chosen Trust Services Criteria | An ISMS meets the ISO 27001 standard |
| Output | A detailed *report* (auditor describes tests + results) | A short *certificate* (+ scope / SoA) |
| Point-in-time vs period | Type I = point-in-time; Type II = over a period | Point-in-time certification (valid ~3 years, with surveillance audits) |
| Detail level | High — you read the actual control tests and any exceptions | Low — pass/fail; you must request the SoA for detail |
| Geography | Common in North America | International |

> ⚠️ A SOC 2 or ISO cert is only as good as its **scope** and **date**. Always confirm the report covers the specific service you're buying and hasn't gone stale.

### 2.5 Validating evidence, not trusting self-attestation

This is the heart of the objective. **Validation** means independently confirming that a claim is true rather than accepting the vendor's word. Ways to validate a questionnaire answer:
- Ask for the **artifact** that proves it (a policy PDF, a screenshot of an MFA setting, a SOC 2 control reference).
- **Cross-check** answers against the SOC 2 report or ISO SoA — do they agree?
- Use **security ratings / external scans** (see Tools) that observe the vendor's internet-facing posture without asking them.
- Note any **exceptions** the auditor recorded in the SOC 2 — these are things that *failed* testing and are gold for finding real gaps.

### 2.6 Scoring findings and residual-risk acceptance

After assessing, you rate each gap by **likelihood × impact** to get an **inherent risk** (risk before your safeguards). Then you factor in **compensating controls** — extra safeguards that reduce a risk you can't eliminate at the source (e.g., you can't force the vendor to encrypt a field, so *you* tokenize it before sending). What remains is the **residual risk**: the risk left over after all controls.

Someone with authority (a **risk owner**, usually a business leader — never the analyst alone) then makes a **risk acceptance** decision: formally agreeing to live with a residual risk, documented and time-bound. The realistic choices per finding: **remediate** (vendor fixes it), **mitigate** (add compensating controls), **transfer** (e.g., contract/insurance), **accept** (sign off on it), or **avoid** (don't use the vendor).

### 2.7 Reassessment cadence tied to tier

Due diligence repeats. How often is driven by the vendor's **tier** (risk level):
- **Critical / Tier 1:** annually, plus continuous monitoring and event-driven checks.
- **High / Tier 2:** annually or every 1–2 years.
- **Moderate / Tier 3:** every 2 years or on a trigger.
- **Low / Tier 4:** at renewal or on a significant change.

**Event-driven ("trigger-based") reassessment** happens regardless of the calendar when something changes: a breach at the vendor, an ownership change, a new data type shared, expiry of a SOC 2, or a downgrade in the vendor's security rating.

### 2.8 Red flags

Signals that should slow you down: refusal to share a SOC 2 or provide any evidence; a **stale** attestation (a SOC 2 more than ~12 months old with no bridge letter); a SOC 2 with **many exceptions** or a **qualified opinion**; an ISO scope that excludes your service; no named security owner; can't produce an incident-response plan; a poor or declining **external security rating**; evasive or copy-pasted questionnaire answers; and any answer that contradicts the audit report.

---

## 3. How It Works (Step by Step) ⚙️

Let's run one real vendor end to end. **Scenario:** "PayFlow", a cloud SaaS that will process your employees' payroll — so it handles PII and salary data. In tiering (previous module) it landed as **Tier 1 / Critical**.

1. **Confirm tier & scope.** PayFlow is Tier 1, handling PII in the cloud. This tier requires questionnaire **plus** evidence review **plus** a remote deep-dive.
2. **Pick the questionnaire.** Because PayFlow is a cloud provider, send the **CAIQ** (cloud-focused). Because it's Tier 1 and broad-risk, also send the **SIG Core** to cover HR, physical, and operational domains.
3. **Request attestations up front.** Ask for their latest **SOC 2 Type II** report, **ISO 27001 certificate + Statement of Applicability**, and their most recent **penetration test summary**.
4. **Review the SOC 2 Type II.** Check: Is the **period** current (covers the last 12 months)? Does the **scope** include the payroll service and the region you'll use? Read the **exceptions** — the auditor noted that MFA wasn't enforced for two admin accounts for part of the period. That's a finding.
5. **Cross-validate the questionnaire.** PayFlow's CAIQ says "MFA enforced for all admins." The SOC 2 exception contradicts that. **Red flag** — you now trust the audit over the self-attestation and log a finding: *MFA gap on privileged accounts.*
6. **Pull an external security rating.** A ratings platform scan shows an expired TLS certificate on a marketing subdomain — low impact, but a hygiene signal. Log it.
7. **Remote deep-dive.** Over video, interview their security lead and screen-share the current MFA policy console. They've since enforced MFA org-wide. Ask for a screenshot as evidence. Partial validation achieved.
8. **Score each finding** by likelihood × impact and apply compensating controls (see the Hands-On section for the actual scoring).
9. **Compute residual risk** and route to the **risk owner** (the HR/Payroll director) for a decision.
10. **Decision & document.** Findings are minor and now remediated or covered; the risk owner **accepts** the residual risk with a condition: PayFlow provides the MFA-enforcement evidence in writing and a fresh SOC 2 next year.
11. **Set reassessment cadence.** Tier 1 → **annual** reassessment + continuous monitoring + event-driven triggers (breach, ownership change, SOC 2 expiry).

```mermaid
flowchart TD
    A[Vendor identified: PayFlow, Tier 1 cloud PII] --> B[Select method: CAIQ + SIG Core + evidence + remote]
    B --> C[Send questionnaires]
    B --> D[Request SOC 2 Type II / ISO 27001 / pen-test summary]
    C --> E[Collect self-attestation answers]
    D --> F[Review attestations: scope, period, exceptions]
    E --> G[Validate: cross-check answers vs SOC 2 + external rating]
    F --> G
    G --> H{Findings found?}
    H -->|Yes| I[Score each: likelihood x impact + compensating controls]
    H -->|No| J[Document clean result]
    I --> K[Compute residual risk]
    K --> L{Risk owner decision}
    L -->|Accept| M[Document acceptance, set conditions]
    L -->|Remediate/Mitigate| N[Track remediation to closure]
    L -->|Avoid| O[Do not onboard vendor]
    M --> P[Set reassessment cadence by tier + triggers]
    N --> P
    J --> P
```

---

## 4. Real-World Examples 🌍

- **The self-attestation that lied.** A retailer's questionnaire from a chat-widget vendor claimed "data encrypted at rest." Because the analyst *validated* by requesting the SOC 2, they found an exception: one legacy database wasn't encrypted. The gap became a contractual remediation before go-live. Trusting the questionnaire alone would have missed it entirely.

- **Scope games with ISO 27001.** A vendor proudly presented an ISO 27001 certificate. Reading the **Statement of Applicability**, the assessor saw the scope covered only the vendor's *corporate office IT*, not the *SaaS product* being purchased. The impressive certificate was irrelevant to the actual risk — a classic scope red flag.

- **Third-party breach cascade.** Large breaches routinely start at a supplier — an HVAC contractor's stolen network credentials, or a file-transfer tool's zero-day — that then pivots into the customer's data. This is *why* due diligence and reassessment exist: your attack surface includes your vendors' weaknesses.

- **Questionnaire fatigue drives standardization.** A cloud vendor receiving 300 custom questionnaires a year now publishes its **CAIQ** in the CSA STAR registry and shares its SOC 2 on request. Buyers validate against those instead of sending bespoke forms — faster for everyone, and the evidence is consistent.

---

## 5. Tools of the Trade 🧰

- **SIG questionnaire (Shared Assessments)** — A spreadsheet/tool of standardized security questions across risk domains. *What it does:* gives you a consistent, framework-mapped question set so you're not reinventing one per vendor. *Usage:* `Choose SIG Lite for a Tier-3 vendor first pass → escalate to SIG Core if answers or tier warrant deeper coverage.`

- **CAIQ (Cloud Security Alliance)** — A cloud-specific questionnaire tied to the Cloud Controls Matrix. *What it does:* asks the cloud-relevant questions (multi-tenancy, virtualization, data location) SIG may treat generically. *Usage:* `For a SaaS/IaaS vendor, request their published CAIQ from the CSA STAR registry before sending your own form.`

- **TPRM / assessment platforms (e.g., OneTrust, Prevalent, ProcessUnity, Archer)** — Workflow tools that send questionnaires, store evidence, track findings, and schedule reassessments. *What it does:* turns a spreadsheet mess into an auditable pipeline with due dates and owners. *Usage:* `Onboard vendor → auto-assign questionnaire by tier → collect + review evidence → log findings → set annual re-review reminder.`

- **Security ratings services (e.g., BitSight, SecurityScorecard, UpGuard) — used as *inputs*** — Continuously scan a vendor's internet-facing posture (patching, TLS, exposed services) and produce a score. *What it does:* gives *outside-in*, self-attestation-free evidence to validate against. *Usage:* `Add each vendor to the ratings platform → alert if score drops below threshold → trigger an event-driven reassessment.` (A rating is an input, never the whole decision.)

- **SOC 2 report + ISO 27001 SoA (evidence artifacts)** — Not "tools" you run, but the primary evidence you review. *Usage:* `Open SOC 2 → verify period + scope → read management assertion → read exceptions → map each exception to a finding.`

---

## 6. Hands-On / Practice 🧪

> **Capstone exercise — assess a vendor end to end.** Deliverable: a one-page **Vendor Assessment Summary** with a method choice, an attestation review, scored findings, a residual-risk rating, and an accept/remediate recommendation.

**Sample vendor — "MailBlast":** a cloud email-marketing SaaS. It will store customer email addresses and names (PII, marketing use only — no payment or health data). Tiering result: **Tier 2 / High** (cloud + PII, but limited data sensitivity).

**Step 1 — Pick the assessment method.**
It's a cloud provider → **CAIQ** is the right questionnaire. Tier 2 → add **evidence review** (SOC 2). No onsite needed at this tier. *Write down: "CAIQ + SOC 2 Type II review; no onsite."*

**Step 2 — Review the SOC 2 (excerpts you're given):**
- Type II, period covers **Jan–Dec** (current). ✅
- Scope: **includes** the email-sending platform and your region. ✅
- Trust Services Criteria: **Security + Availability + Confidentiality**. ✅
- **Exception noted:** "During Q2, 1 of 8 quarterly access reviews was not completed on time." ← a finding.

**Step 3 — Cross-validate the CAIQ.**
CAIQ answer: "Quarterly access reviews performed." The SOC 2 exception shows one was late — a **minor** discrepancy (the process exists but slipped once), not a lie. Log it as **Finding A: access-review timeliness gap.**
CAIQ answer: "Data encrypted in transit and at rest." SOC 2 confirms encryption controls tested with no exception. ✅ Validated — no finding.

**Step 4 — Score the finding(s).** Use a 1–5 scale for likelihood and impact; risk = L × I.
| Finding | Likelihood | Impact | Inherent (L×I) | Compensating control | Residual |
|---|---|---|---|---|---|
| A. Access-review timeliness gap | 2 | 2 | 4 (Low) | Vendor added automated review reminders; you require yearly re-review | **Low (2)** |

**Step 5 — Residual-risk rating.** One Low finding, encryption validated, scope and period current, no red flags. **Overall residual risk: LOW.**

**Step 6 — Recommendation (the deliverable).**
> *Recommendation:* **Accept with condition.** Onboard MailBlast. Residual risk is LOW. Condition: obtain written confirmation that automated access-review reminders are live, and re-review at contract anniversary (Tier 2 = annual/biennial; annual chosen due to PII). Risk owner: Marketing Director. Reassess early if: a breach, an ownership change, or the SOC 2 lapses.

**Self-check — did you:** choose a cloud-appropriate questionnaire? Verify SOC 2 **scope + period + exceptions**? Cross-validate rather than trust the CAIQ? Score with compensating controls to reach *residual* (not inherent) risk? Route the decision to a **risk owner** with a cadence and triggers? If yes to all — you've performed the objective's full workflow.

---

## 7. Pitfalls & Best Practices ⚠️

- **Pitfall: trusting the questionnaire.** Self-attestation is a starting point, not proof. **Best practice:** always validate high-risk answers against an independent artifact (SOC 2, SoA, external scan).
- **Pitfall: ignoring scope and date.** A SOC 2 that excludes your service, or an ISO cert whose SoA carves out the relevant controls, or a two-year-old report — all look reassuring and prove nothing. **Best practice:** confirm scope, region, period, and freshness first.
- **Pitfall: skipping the exceptions section.** The exceptions in a SOC 2 Type II are where the real gaps live. **Best practice:** read them and map each to a finding.
- **Pitfall: one-and-done.** Onboarding due diligence with no reassessment lets risk drift silently. **Best practice:** set a **tier-based cadence** plus **event-driven triggers**.
- **Pitfall: analyst accepts the risk.** Risk acceptance is a *business* decision. **Best practice:** route residual risk to a named **risk owner**, document it, and time-bound it.
- **Pitfall: over-assessing everyone equally.** Sending SIG Core to a low-risk stationery supplier wastes everyone's time. **Best practice:** match depth to tier — SIG Lite/CAIQ Lite for low tiers, deep evidence + onsite for critical.
- **Best practice:** prefer standardized questionnaires (SIG/CAIQ) and published attestations over bespoke forms — faster, comparable, less vendor fatigue.

---

## 8. Key Terms 🔑

- **Vendor due diligence** — Reasonable investigation of a vendor's security/privacy/operations before and during a relationship, to inform a risk decision.
- **Assessment method** — How you gather evidence: questionnaire-based, evidence review, onsite, or remote.
- **Self-attestation** — A vendor's own unproven claim that it meets a requirement.
- **Validation** — Independently confirming a claim is true (artifacts, cross-checks, external scans).
- **SIG (Standardized Information Gathering)** — Broad, industry-agnostic questionnaire from **Shared Assessments**; comes in SIG Core and SIG Lite.
- **CAIQ (Consensus Assessments Initiative Questionnaire)** — Cloud-focused questionnaire from the **Cloud Security Alliance**, mapped to the Cloud Controls Matrix.
- **Third-party attestation** — A control statement produced/examined by an independent party.
- **SOC 2** — AICPA audit report on controls against the Trust Services Criteria; **Type I** = design at a point in time, **Type II** = design + operating effectiveness over a period.
- **ISO/IEC 27001** — International standard for an ISMS; certification includes a **Statement of Applicability (SoA)** defining scope.
- **Penetration test summary** — Executive summary/attestation of an authorized simulated attack and its remediation.
- **Inherent risk** — Risk before your safeguards (likelihood × impact).
- **Compensating control** — An extra safeguard that reduces a risk you can't fix at the source.
- **Residual risk** — Risk remaining after all controls.
- **Risk acceptance** — A risk owner's formal, documented decision to live with a residual risk.
- **Reassessment cadence** — How often you re-examine a vendor, driven by tier and by event triggers.

---

## 9. Summary & Takeaways ✅

- **Due diligence is proof, not promises** — the core skill is *validating* claims, not collecting them.
- **Match method to tier:** questionnaire (low), + evidence review (mid), + onsite/remote (high/critical).
- **Standardized questionnaires** save effort: **SIG** (broad, Shared Assessments) and **CAIQ** (cloud, CSA) — but both are self-attestation until validated.
- **Third-party attestations** are stronger evidence: **SOC 2** (read the *type*, *period*, *scope*, and *exceptions*) and **ISO 27001** (read the *SoA scope*); pen-test summaries confirm testing + remediation.
- **Score findings** by likelihood × impact, apply compensating controls, and land on **residual risk** — then have a **risk owner** decide accept / remediate / mitigate / transfer / avoid.
- **Reassess on a cadence tied to tier**, plus **event-driven triggers** (breach, ownership change, stale attestation, rating drop).
- **Watch the red flags:** no evidence, stale/qualified SOC 2, scope-carved ISO cert, contradictions between questionnaire and audit, declining external ratings.

**Further reading:**
- **Shared Assessments — Standardized Information Gathering (SIG)** questionnaire program.
- **Cloud Security Alliance — Consensus Assessments Initiative Questionnaire (CAIQ)** and the Cloud Controls Matrix / STAR registry.
- **AICPA — SOC 2 (System and Organization Controls)** and the Trust Services Criteria.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What does the "SIG" in the SIG questionnaire stand for, and who maintains it?
- A. Security Information Gateway — the AICPA
- B. Standardized Information Gathering — Shared Assessments
- C. Systematic Inventory Guide — the Cloud Security Alliance
- D. Supplier Integrity Grade — ISO

<details><summary>Answer</summary>

**B.** SIG = Standardized Information Gathering, maintained by Shared Assessments. It's a broad, industry-agnostic questionnaire that comes in SIG Core and SIG Lite.

</details>

**Q2.** Which questionnaire is purpose-built for assessing cloud service providers?
- A. SIG Lite
- B. SOC 2
- C. CAIQ
- D. The Statement of Applicability

<details><summary>Answer</summary>

**C.** The CAIQ (Consensus Assessments Initiative Questionnaire) from the Cloud Security Alliance is cloud-specific and maps to the Cloud Controls Matrix.

</details>

**Q3.** A questionnaire filled out by the vendor about its own controls, with no independent proof, is best described as:
- A. A third-party attestation
- B. Self-attestation
- C. A penetration test
- D. A SOC 2 Type II

<details><summary>Answer</summary>

**B.** That's self-attestation — the vendor grading its own homework. It's a starting point that must be validated.

</details>

**Q4.** Which document tells you the *scope* of an ISO/IEC 27001 certification?
- A. The Trust Services Criteria
- B. The Cloud Controls Matrix
- C. The Statement of Applicability (SoA)
- D. The bridge letter

<details><summary>Answer</summary>

**C.** The Statement of Applicability lists which controls are in scope. A certificate is meaningless if its scope excludes the service you use.

</details>

**Q5.** What most directly determines *how often* you reassess a vendor?
- A. The vendor's headquarters location
- B. The vendor's tier (risk level)
- C. The number of employees the vendor has
- D. Whether the vendor uses CAIQ or SIG

<details><summary>Answer</summary>

**B.** Reassessment cadence is tied to tier — critical vendors annually plus continuous/event-driven checks, lower tiers less often.

</details>

### 🟡 Medium

**Q6.** Why is a SOC 2 **Type II** generally stronger evidence than a SOC 2 **Type I**?
- A. Type II is issued by ISO instead of the AICPA
- B. Type II tests that controls operated effectively over a period, not just were designed at a point in time
- C. Type II covers more Trust Services Criteria by law
- D. Type II never contains exceptions

<details><summary>Answer</summary>

**B.** Type I only confirms controls were *suitably designed* on a single date; Type II confirms they were designed **and operating effectively** over a period (often 3–12 months) — proof they actually ran.

</details>

**Q7.** A vendor's questionnaire says "MFA enforced for all admins," but the SOC 2 Type II lists an exception showing two admin accounts lacked MFA for part of the period. What should you do?
- A. Trust the questionnaire, since it's more recent
- B. Ignore both — exceptions are normal
- C. Treat the contradiction as a finding and trust the independent audit over the self-attestation
- D. Immediately terminate the vendor

<details><summary>Answer</summary>

**C.** The independent audit outweighs the self-attestation. Log the contradiction as a finding, investigate remediation, and factor it into scoring — termination is a last resort, not the automatic response.

</details>

**Q8.** Which situation is a legitimate **red flag** during due diligence?
- A. The vendor provides a current SOC 2 Type II covering your service
- B. The vendor's ISO 27001 SoA excludes the exact product you're buying
- C. The vendor answered every SIG question
- D. The vendor holds both SOC 2 and ISO 27001

<details><summary>Answer</summary>

**B.** A certificate whose scope carves out the service you use proves nothing about your actual risk — a classic red flag. The others are reassuring, not alarming.

</details>

**Q9.** You've scored a finding's inherent risk and then reduced it with a compensating control. The risk that *remains* is called:
- A. Inherent risk
- B. Transferred risk
- C. Residual risk
- D. Accepted risk

<details><summary>Answer</summary>

**C.** Residual risk is what's left after all controls (including compensating ones) are applied. Acceptance is a later decision about that residual risk.

</details>

**Q10.** For a **low-risk, Tier-4** vendor (say, an office-supplies reseller with no data access), which approach is most appropriate?
- A. Full onsite assessment plus SIG Core
- B. A SIG Lite or short questionnaire, reassessed at renewal or on a trigger
- C. Quarterly penetration tests of the vendor
- D. No assessment at all, ever

<details><summary>Answer</summary>

**B.** Match depth to tier. A Tier-4 vendor with no data access warrants a light-touch SIG Lite/short questionnaire, reassessed at renewal or on a trigger — not costly onsite work, and never "no assessment ever."

</details>

### 🔴 Difficult

**Q11.** A Tier-1 cloud payroll vendor gives you a SOC 2 Type II whose period ended **14 months ago** and offers no newer report or bridge letter. The scope and prior results looked clean. What is the most defensible next step?
- A. Accept the risk — the last report was clean
- B. Treat the stale attestation as a red flag; require a current report (or interim evidence) before accepting, and log a finding if unavailable
- C. Ignore SOC 2 and rely only on their CAIQ
- D. Downgrade the vendor to Tier 4 so no reassessment is needed

<details><summary>Answer</summary>

**B.** A ~14-month-old report with no bridge letter is stale evidence — a red flag for a critical vendor. Require a current report or interim/bridge evidence; if they can't produce it, that's a finding feeding into the residual-risk decision. You can't manufacture assurance by re-tiering (D) or leaning on weaker self-attestation (C).

</details>

**Q12.** You assess a mid-tier vendor. Questionnaire answers look strong, the SOC 2 scope fits, but an external **security-ratings** scan shows several critical unpatched internet-facing services and a declining score. How should you weigh these inputs?
- A. The ratings scan is outside-in noise; trust the SOC 2 and questionnaire
- B. Treat the external evidence as a validation signal that contradicts the self-attestation; open findings and dig into patch management before deciding
- C. Immediately terminate — the score dropped
- D. Average the questionnaire, SOC 2, and rating into one number and accept if it's above 50%

<details><summary>Answer</summary>

**B.** External ratings are self-attestation-free, outside-in evidence and here they contradict the vendor's claims. That's exactly what validation is for: open findings, investigate patch management, and let real evidence drive the decision. Ratings are an input (not the whole call, so not C), and you don't blend incomparable signals into a meaningless average (D).

</details>

**Q13.** A vendor cannot fully remediate a gap (a shared field can't be encrypted in their legacy system). Your team decides to **tokenize** the data before sending it, and the business leader signs off on what's left. Match the concepts:
- A. Tokenizing = risk acceptance; sign-off = compensating control
- B. Tokenizing = compensating control; sign-off = residual-risk acceptance by the risk owner
- C. Tokenizing = inherent risk; sign-off = mitigation
- D. Tokenizing = transfer; sign-off = avoidance

<details><summary>Answer</summary>

**B.** Tokenizing is a compensating control (a safeguard you add because you can't fix the source). What remains after that is residual risk, and the business leader's sign-off is the risk owner formally accepting it.

</details>

**Q14.** For a **critical** vendor, you've completed onboarding due diligence and accepted a low residual risk. Which combination best reflects sound ongoing governance?
- A. No further action until the next contract renewal in 3 years
- B. Annual reassessment plus continuous monitoring plus event-driven triggers (breach, ownership change, SOC 2 expiry, rating drop)
- C. Re-send the full SIG Core every month
- D. Rely solely on the vendor to notify you of any changes

<details><summary>Answer</summary>

**B.** Critical vendors get an annual reassessment layered with continuous monitoring and event-driven triggers. Waiting years (A) lets risk drift, monthly SIG Core (C) is wasteful overkill, and depending on the vendor to self-report (D) abandons your own oversight.

</details>

**Q15.** During a remote assessment a vendor is friendly but declines to share their SOC 2 ("internal only"), gives copy-pasted questionnaire answers that don't mention your service, and can't produce an incident-response plan. Business really wants this vendor. What's the most professionally sound recommendation?
- A. Accept — the relationship is strategically important
- B. Recommend against onboarding (or accept only with strong compensating controls and a remediation plan), documenting the evidence-refusal and IR-plan gaps as red flags for the risk owner
- C. Accept because they were cooperative on the call
- D. Silently note the concerns but approve to avoid friction with the business

<details><summary>Answer</summary>

**B.** Refusal to provide any evidence, generic answers, and no incident-response plan are stacking red flags. The analyst's job is to surface them clearly to the **risk owner** with a recommend-against (or accept-only-with-strong-controls-and-remediation) position — not to let business pressure (A, C) or conflict-avoidance (D) override documented risk.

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
