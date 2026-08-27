# SOC 1, SOC 2 & SOC 3 Reports 🧾

> **What you'll learn:** how to tell SOC 1, SOC 2, and SOC 3 reports apart, read a SOC 2 Type II end to end, and use one to make a defensible vendor-risk decision.
> **Prerequisites:** Compliance Fundamentals; helpful: the TPRM modules.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Governance, Risk & Compliance (CAS-005 Domain 1.0) | 1.3 | Module 04 — SOC 1, SOC 2 & SOC 3 Reports | Capstone |

---

> 📺 **Watch — top video on this topic:** [![YouTube](https://img.shields.io/badge/▶_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=rn27xSu2NI4) [SOC Compliance EXPLAINED: What SOC 1, 2, & 3 Really Mean (And Why It Matters!)](https://www.youtube.com/watch?v=rn27xSu2NI4)

---

## 1. In Plain English 🗣️

Imagine your company hands a critical job to an outside vendor — payroll, cloud hosting, a data warehouse. You are now trusting *their* controls with *your* data or *your* customers' money. How do you know they actually do what they claim? You can't audit every vendor yourself, and they can't let hundreds of customers roam their data center.

The solution is a **trust shortcut**: the vendor hires one independent auditor (a licensed CPA firm), gets examined once, and produces a report you can read. That report is a **SOC report** — **System and Organization Controls** — a standardized attestation defined by the **AICPA** (American Institute of Certified Public Accountants, the US body that sets accounting and auditing standards).

Think of it like a restaurant health inspection. The city sends one inspector; every diner reads the same posted grade instead of inspecting the kitchen themselves. A SOC report is that grade — but far more detailed, and written *for other businesses*.

There are three flavors:

- **SOC 1** answers: *"Could this vendor mess up my financial statements?"* (money and accounting).
- **SOC 2** answers: *"Is my data safe with this vendor?"* (security and operations).
- **SOC 3** is the **public, marketing-safe summary** of a SOC 2 — a badge for the website, no sensitive detail.

And each SOC 1 or SOC 2 comes as **Type I** (are the controls *designed* right, on one day?) or **Type II** (did the controls *actually work* over many months?). Type II is the one security teams want, because a promise is cheap but sustained evidence is not.

---

## 2. Core Concepts 📚

### 2.1 What a SOC report actually is

A **SOC report** is the output of an **attestation engagement** — an independent CPA firm examines a **service organization** (the vendor being audited) and issues a formal opinion about that vendor's controls. A **control** is any safeguard, process, or activity that reduces risk (e.g., "all admin access requires MFA"). The report is written under AICPA professional standards (SOC 1 under **SSAE 18 / AT-C 320**; SOC 2 under the **Trust Services Criteria** and **AT-C 105/205**). You don't need to memorize the standard numbers — just know the AICPA governs them.

Key players you'll see named in every report:
- **Service organization** — the vendor being audited.
- **Service auditor** — the independent CPA firm issuing the opinion.
- **User entity** — you, the customer relying on the report.
- **User auditor** — your own auditor, who may lean on the SOC report.

> **Callout:** A SOC report is an *attestation*, not a *certification*. There is no pass/fail badge like ISO 27001. The auditor gives an **opinion**, and you must read it and decide.

### 2.2 SOC 1 vs SOC 2 vs SOC 3

| | **SOC 1** | **SOC 2** | **SOC 3** |
|---|---|---|---|
| **Focus** | Internal Control over Financial Reporting (**ICFR**) | Security & operations (Trust Services Criteria) | Same subject as SOC 2 |
| **Question it answers** | Could the vendor affect my financial statements? | Is my data secure, available, private, etc.? | Can I trust them (high-level)? |
| **Framework** | SSAE 18 (AT-C 320) | Trust Services Criteria (TSC) | Trust Services Criteria (summary) |
| **Audience** | Customer's finance/audit teams (restricted) | Customer's security/risk/procurement (restricted, under NDA) | **General public** — freely shareable |
| **Detail level** | Full controls & tests | Full controls, tests, results, exceptions | Auditor opinion + short system overview only |
| **Typical use** | Payroll, payment processing, loan servicing | SaaS, cloud, MSPs, data processors | Website trust badge, prospect handout |

> **Common misconception:** the numbers are *not* a ranking. SOC 3 is not "better" than SOC 2 — it's a **stripped-down public version** of a SOC 2. And you don't need SOC 1 before SOC 2; they cover different subjects.

### 2.3 Type I vs Type II

A **Type** describes *what the auditor tested about time*:

| | **Type I** | **Type II** |
|---|---|---|
| **What's evaluated** | **Design** of controls | **Design + operating effectiveness** |
| **Time frame** | A single point in time ("as of" a date) | A **period** (usually 3–12 months) |
| **Plain meaning** | "Controls are *set up* correctly" | "Controls *actually worked*, consistently, for months" |
| **Evidence** | Descriptions, walkthroughs | Sampling & testing across the whole period |
| **Assurance** | Lower — a snapshot | Higher — the gold standard for vendor assurance |
| **Effort/cost** | Faster, cheaper | Longer, more expensive |

> **Callout:** For third-party risk, **always ask for Type II.** A Type I only proves the vendor *had a plan* on one day. A Type II proves they *executed* it — e.g., they didn't just say "we review access quarterly," but the auditor confirmed they actually did it in Q1, Q2, and Q3.

### 2.4 The five Trust Services Criteria (TSC)

SOC 2 controls are organized around the **Trust Services Criteria** — five categories the vendor *chooses* to be examined against. The vendor and auditor decide the **scope** (which criteria apply), so two SOC 2 reports can cover very different ground.

| # | Criterion | Plain-English meaning | Required? |
|---|-----------|-----------------------|-----------|
| 1 | **Security** (the **Common Criteria**, "CC") | Protection against unauthorized access — access control, MFA, firewalls, monitoring, change management | **Always required** — the baseline of every SOC 2 |
| 2 | **Availability** | The system is up and reachable per SLA — redundancy, backups, DR, capacity monitoring | Optional |
| 3 | **Processing Integrity** | The system processes data completely, accurately, and on time — no silent corruption of transactions | Optional |
| 4 | **Confidentiality** | Data designated confidential (contracts, IP) is protected — encryption, retention/disposal, need-to-know | Optional |
| 5 | **Privacy** | **Personal information** (PII) is collected, used, retained, and disposed of per the vendor's privacy notice and applicable law | Optional |

> **Callout — the #1 scoping trap:** *Security* is the only mandatory criterion. If you need proof of uptime, **Availability** must be in scope. If you're handing over personal data, **Privacy** and/or **Confidentiality** must be in scope. A SOC 2 that only covers Security tells you *nothing* about privacy.

### 2.5 How a SOC 2 report is structured

Every SOC 2 report has the same skeleton. Learn these five sections and you can read any report:

1. **Independent Service Auditor's Report (the opinion)** — the CPA firm's verdict. Types of opinion:
   - **Unqualified** = clean, no material problems (this is *good*).
   - **Qualified** = mostly fine, but one or more meaningful issues ("except for…").
   - **Adverse** = controls are *not* effective (rare, red flag).
   - **Disclaimer** = auditor couldn't form an opinion (red flag).
2. **Management's Assertion** — a signed statement by the vendor's management claiming the system description is accurate and controls were suitably designed/operating. (Management makes the claim; the auditor tests it.)
3. **System Description** — the vendor's own narrative of what the system does, boundaries/scope, infrastructure, and the controls in place.
4. **Controls, Tests of Controls, and Results** — the meat. Each control is listed alongside the **test the auditor performed** and the **result**. Any **exception** (a control that failed a test) is noted here, plus management's response.
5. **Complementary User Entity Controls (CUECs)** — controls the vendor assumes *you* will operate on your side for the system to be secure end to end (e.g., "the user entity is responsible for provisioning/deprovisioning its own user accounts"). Ignoring CUECs is how customers get breached even when the vendor's report is clean.

> **Key term — exception:** an instance where the auditor tested a control and it did **not** operate as intended. Exceptions are *not* automatically disqualifying, but you must read the description and management's response.

### 2.6 Bridge (gap) letters

A SOC 2 Type II covers a **historical period** (say, Oct 1 – Sep 30). But you might be reviewing the vendor in December — after the period ended but before the next report exists. That gap is covered by a **bridge letter** (a.k.a. **gap letter**): a short, vendor-signed statement asserting that *no material changes* to controls occurred between the report's end date and today. It is written by the vendor, **not** the auditor — so it carries **less weight** than the audited report and typically shouldn't stretch more than ~3 months.

---

## 3. How It Works (Step by Step) ⚙️

**Part A — a service organization earns a SOC 2 Type II:**

1. **Scope it.** The vendor decides which **TSC** apply (always Security; plus, say, Availability + Confidentiality) and which systems are in bounds.
2. **Readiness assessment.** Often a lighter pre-audit (or a Type I first) to find gaps before the real exam.
3. **Remediate gaps.** Implement or fix controls — MFA everywhere, logging, access reviews, change management, vendor management.
4. **Define the audit period.** Pick the observation window (commonly 6–12 months) over which controls must operate.
5. **Run controls and collect evidence** throughout the period — access-review records, change tickets, monitoring alerts, incident logs.
6. **Auditor tests.** The independent CPA firm **samples** evidence across the whole period, performs walkthroughs, and documents results and any **exceptions**.
7. **Report issued.** The auditor writes the opinion; management signs its assertion; the report is published (under NDA to customers).

**Part B — a customer (you) reads it for vendor assurance:**

1. **Check the opinion first** — unqualified? qualified? Anything less than clean, read *why*.
2. **Confirm Type II** and check the **audit period dates** — is it recent, and does it cover a full period, not one day?
3. **Verify the TSC scope** matches your risk — data privacy handled? uptime covered?
4. **Confirm the in-scope systems** are the *actual products* you use (not a different subsidiary or region).
5. **Read every exception**, plus management's response and any remediation.
6. **Extract the CUECs** — and assign each one an owner on *your* side.
7. **Handle the time gap** with a **bridge letter** if the report period has ended.
8. **Decide:** accept, accept-with-conditions, or remediate/reject — and record the rationale in your TPRM system.

```mermaid
flowchart TD
    A[Service org defines scope: TSC + systems] --> B[Readiness assessment / Type I]
    B --> C[Remediate gaps]
    C --> D[Operate controls over audit period 6-12 mo]
    D --> E[Independent CPA firm samples & tests]
    E --> F{Exceptions found?}
    F -->|No| G[Unqualified opinion]
    F -->|Yes| H[Qualified opinion + mgmt response]
    G --> I[SOC 2 Type II report issued]
    H --> I
    I --> J[Customer requests report under NDA]
    J --> K[Read opinion, period, TSC scope, systems]
    K --> L[Review exceptions + assign CUEC owners]
    L --> M{Acceptable?}
    M -->|Yes| N[Accept vendor, file in TPRM, set review date]
    M -->|No| O[Remediation plan / risk acceptance / reject]
```

---

## 4. Real-World Examples 🌍

- **Cloud hosting (SOC 2 Type II, Security + Availability + Confidentiality).** Your SaaS runs on a major cloud provider. You pull their SOC 2, confirm Availability is in scope to back their uptime SLA, and note the CUEC that *you* must configure encryption and IAM correctly on your side.
- **Payroll processor (SOC 1 Type II).** A payroll vendor's errors flow straight into your financial statements, so your finance team and external auditor rely on the vendor's **SOC 1** — not a SOC 2 — to sign off on your books.
- **Data-analytics SaaS handling PII (SOC 2 Type II, Security + Privacy + Confidentiality).** Because you send personal data, you insist the **Privacy** criterion is in scope; a Security-only report would be rejected by your privacy team.
- **Public trust badge (SOC 3).** A startup posts a **SOC 3** on its website so prospects see third-party assurance without an NDA — while the full **SOC 2** is shared only with signed customers during procurement.
- **The bridge-letter gap.** You're onboarding a vendor in January; their Type II covered Jan–Dec last year. You request a **bridge letter** confirming no material control changes since December before finalizing.

---

## 5. Tools of the Trade 🧰

### Compliance automation (Vanta / Drata-style)
**What it does:** continuously connects to a vendor's cloud, identity provider, and HR system to auto-collect control evidence, monitor for drift, and manage the SOC 2 audit end to end. Turns "gather evidence in a panic before the audit" into "always-on monitoring."
```text
# Conceptual: a monitoring platform flags a failing control in real time
CONTROL CC6.1 "MFA enforced for all admins"
  status: FAILING
  finding: user "svc-deploy" has console access without MFA
  action:  auto-ticket to security team, block from evidence set until fixed
```

### Report repositories / trust centers
**What it does:** a portal (vendor-hosted "Trust Center," or a TPRM platform like OneTrust/Whistic-style) that stores SOC 2 reports, NDAs, and questionnaires so customers can self-serve current documents.
```text
# Conceptual: request the current report + bridge letter
GET /trust-center/vendor/acme/documents
  -> soc2-type2-2025.pdf        (period 2025-01-01 .. 2025-12-31)
  -> bridge-letter-2026-02.pdf  (covers 2026-01-01 .. 2026-02-15)
  requires: signed NDA
```

### CUEC tracking checklist
**What it does:** extracts every Complementary User Entity Control from the report and assigns an owner, so the vendor's assumptions about *your* side don't fall through the cracks.
```text
# cuec-tracker.csv
cuec_id, description,                              owner,        status
CUEC-1,  "Provision/deprovision own user accounts", IT-Ops,      IMPLEMENTED
CUEC-2,  "Configure encryption for data at rest",    Platform,    IN PROGRESS
CUEC-3,  "Review audit logs monthly",                SecOps,      NOT STARTED
```

> **Callout:** automation platforms make it *easier* to earn a SOC 2, but they don't change how *you* review one. A report from a heavily-automated shop still needs the opinion, scope, exceptions, and CUECs checked by hand.

---

## 6. Hands-On / Practice 🧪

**Capstone exercise — Review a vendor's SOC 2 report and decide: accept or remediate.**

**Scenario:** Your company is about to store customer PII in **"CloudLedger,"** a SaaS analytics vendor. Procurement hands you their SOC 2 report. Work through the checklist below and produce a **decision memo** as your deliverable.

**Deliverable: SOC 2 Review & Decision Memo.** Complete every row, then write a 3–5 sentence recommendation.

| # | Check | What to confirm | Your finding | Pass/Flag |
|---|-------|-----------------|--------------|-----------|
| 1 | Report type | Is it **Type II** (not Type I)? | | |
| 2 | Opinion | Is the auditor's opinion **unqualified**? | | |
| 3 | Period & recency | Full period, ending ≤12 months ago? | | |
| 4 | Auditor | Named, independent, licensed CPA firm? | | |
| 5 | TSC scope | Are **Security + Privacy + Confidentiality** in scope (we handle PII)? | | |
| 6 | In-scope systems | Does it cover the *actual* product/region we'll use? | | |
| 7 | Exceptions | List each exception + management's response + remediation | | |
| 8 | CUECs | List every CUEC and assign an owner on our side | | |
| 9 | Time gap | Is a **bridge letter** needed and present? | | |

**Sample data to react to (use this to fill the memo):**
- It's a **Type II**, period **Jan 1 – Dec 31, 2025**; you're reviewing in **March 2026**.
- Opinion: **qualified** — "except for" one exception under **CC6.1 (logical access)**: during Q2, three terminated employees' accounts were not disabled within the 24-hour policy; management states the offboarding workflow was automated in Q3.
- TSC in scope: **Security + Availability**. (Privacy and Confidentiality are **not** in scope.)
- CUECs include: customer must configure SSO/MFA, manage its own user provisioning, and classify data before upload.

**Decision guidance (how to reason):**
- The **missing Privacy/Confidentiality** criteria is the biggest problem — you're storing PII and the report gives *zero* assurance on it. That alone is grounds to **remediate before accepting**.
- The **CC6.1 exception** is meaningful (terminated users kept access) but management remediated and automated it; treat as **accept-with-follow-up**, verify in next report.
- A **bridge letter** is needed to cover Jan–Mar 2026.
- **Model recommendation:** *Do not accept as-is.* Require (a) a scope expansion to include **Privacy + Confidentiality** in the next audit, (b) written confirmation the CC6.1 offboarding fix is operating, (c) a current bridge letter, and (d) owners assigned to all CUECs. Re-review at next report issuance.

---

## 7. Pitfalls & Best Practices ⚠️

- **Skipping the opinion.** People flip to the controls and miss that the opinion was **qualified** or **adverse**. Read the opinion *first*.
- **Ignoring exceptions.** A single unread exception ("access reviews weren't performed for 6 months") can matter more than 200 passing controls. Read every exception *and* management's response.
- **Accepting a Type I as if it were Type II.** Type I is a one-day snapshot of *design* only. For assurance, insist on **Type II**.
- **Out-of-scope TSC.** A Security-only SOC 2 says nothing about uptime or privacy. Match the **TSC scope** to *your* risk before trusting it.
- **Wrong system in scope.** The report may cover a different product, subsidiary, or region than the one you use. Confirm the in-scope boundary.
- **Ignoring CUECs.** The vendor assumes *you* run certain controls. Assign every CUEC an owner or you inherit the risk.
- **Expired reports / stale bridge letters.** A 2-year-old report or a bridge letter stretched past ~3 months is weak evidence. Track expiry and re-collect.
- **Treating SOC as a certification.** There's no pass/fail seal — it's an opinion you must interpret. Don't outsource your judgment to the word "SOC 2."
- **Best practice:** file every report in your TPRM system with the audit period, opinion, exceptions, CUEC owners, and a **next-review date**; re-collect at each new report cycle.

---

## 8. Key Terms 🔑

- **AICPA** — American Institute of Certified Public Accountants; the US body that defines SOC reports.
- **SOC report** — System and Organization Controls report; an independent attestation of a service organization's controls.
- **Service organization** — the vendor being audited. **Service auditor** — the independent CPA firm. **User entity** — the customer relying on the report.
- **SOC 1** — reports on Internal Control over Financial Reporting (**ICFR**).
- **SOC 2** — reports on the **Trust Services Criteria**; restricted-use.
- **SOC 3** — public, general-use summary of a SOC 2.
- **Type I** — design of controls at a **point in time**.
- **Type II** — design **and operating effectiveness** over a **period**.
- **Trust Services Criteria (TSC)** — Security, Availability, Processing Integrity, Confidentiality, Privacy.
- **Common Criteria (CC)** — the **Security** category; the mandatory baseline of every SOC 2.
- **Auditor's opinion** — unqualified (clean), qualified, adverse, or disclaimer.
- **Management's assertion** — the vendor's signed claim that its description and controls are accurate/effective.
- **Exception** — a control that failed the auditor's test.
- **CUEC** — Complementary User Entity Control; a control the vendor expects *the customer* to operate.
- **Bridge/gap letter** — vendor-signed statement that controls didn't materially change since the report period ended.
- **TPRM** — Third-Party Risk Management.

---

## 9. Summary & Takeaways ✅

- **SOC = System and Organization Controls**, an AICPA attestation letting one audit serve many customers.
- **SOC 1 = financial reporting · SOC 2 = security/operations · SOC 3 = public summary.** The numbers are categories, not a ranking.
- **Type I = design at a point in time; Type II = operating effectiveness over a period.** For vendor assurance, demand **Type II**.
- **Five Trust Services Criteria:** Security (mandatory Common Criteria), Availability, Processing Integrity, Confidentiality, Privacy — match the scope to your risk.
- **Read a SOC 2 in order:** opinion → Type & period → TSC scope → in-scope systems → exceptions → **CUECs**.
- **CUECs are your controls.** A clean vendor report still fails you if you don't operate your side.
- **Bridge letters** cover the gap after the report period — vendor-signed, so weaker; keep them short.
- **A SOC report is an opinion, not a certification** — your judgment and your TPRM record are what make the decision defensible.

**Further reading:**
- AICPA — *Trust Services Criteria for Security, Availability, Processing Integrity, Confidentiality, and Privacy*
- AICPA — *SOC 2 Reporting on Controls at a Service Organization* (guide)
- AICPA — *SOC 1 (SSAE No. 18) Reporting on Controls Relevant to User Entities' ICFR* (guide)

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy
**Q1.** What does "SOC" stand for in a SOC 2 report?
- A. Security Operations Center
- B. System and Organization Controls
- C. Standard of Compliance
- D. Statement of Controls

<details><summary>Answer</summary>

**B.** SOC = System and Organization Controls, an attestation framework defined by the AICPA. (A "Security Operations Center" is a different, unrelated use of the acronym.)

</details>

**Q2.** Which SOC report focuses on internal control over **financial reporting**?
- A. SOC 1
- B. SOC 2
- C. SOC 3
- D. SOC 0

<details><summary>Answer</summary>

**A.** SOC 1 addresses Internal Control over Financial Reporting (ICFR) — relevant to vendors like payroll or payment processors that can affect a customer's financial statements.

</details>

**Q3.** Which SOC report is designed to be **freely shared with the public**?
- A. SOC 1
- B. SOC 2
- C. SOC 3
- D. None — all are restricted

<details><summary>Answer</summary>

**C.** SOC 3 is a general-use, public summary of a SOC 2, suitable for a website badge. SOC 1 and SOC 2 are restricted-use and typically shared only under NDA.

</details>

**Q4.** Which Trust Services Criterion is **always required** in every SOC 2?
- A. Availability
- B. Privacy
- C. Security (Common Criteria)
- D. Processing Integrity

<details><summary>Answer</summary>

**C.** Security — the Common Criteria (CC) — is the mandatory baseline of every SOC 2. Availability, Processing Integrity, Confidentiality, and Privacy are optional and chosen based on scope.

</details>

**Q5.** A SOC 2 **Type II** report evaluates controls over what?
- A. A single point in time
- B. A period of time (e.g., 3–12 months)
- C. The vendor's marketing claims
- D. Only the design, never operation

<details><summary>Answer</summary>

**B.** Type II examines both the design and the operating effectiveness of controls across a period. Type I is the point-in-time (design-only) snapshot.

</details>

### 🟡 Medium
**Q6.** Your finance team's external auditor needs assurance over a vendor whose errors would flow into your financial statements. Which report do you request?
- A. SOC 2 Type I
- B. SOC 3
- C. SOC 1
- D. ISO 27001 certificate

<details><summary>Answer</summary>

**C.** SOC 1 covers Internal Control over Financial Reporting, exactly what a financial-statement auditor relies on for a service organization.

</details>

**Q7.** You need proof a cloud vendor meets its uptime SLA. What must you check in their SOC 2?
- A. That the Availability criterion is in scope
- B. That it's a SOC 3
- C. That the opinion is a disclaimer
- D. That it's Type I

<details><summary>Answer</summary>

**A.** Availability is optional in a SOC 2. If it isn't in the report's TSC scope, the report gives you no assurance about uptime — regardless of how clean it is.

</details>

**Q8.** What is a **Complementary User Entity Control (CUEC)**?
- A. A control the auditor performs
- B. A control the vendor operates on the customer's behalf
- C. A control the customer must operate for the system to be secure end to end
- D. An exception noted by the auditor

<details><summary>Answer</summary>

**C.** CUECs are controls the vendor assumes *you*, the user entity, will run (e.g., managing your own user accounts). Ignoring them leaves gaps even when the vendor's report is clean.

</details>

**Q9.** An auditor issues a **qualified** opinion. What does that mean?
- A. The vendor is fully certified with no issues
- B. Controls are effective **except for** one or more meaningful issues
- C. The auditor could not form an opinion
- D. All controls failed

<details><summary>Answer</summary>

**B.** A qualified opinion is clean "except for" specific noted problems. "Could not form an opinion" is a disclaimer; "all controls failed" is closer to an adverse opinion.

</details>

**Q10.** A vendor's Type II report period ended three months ago and the next report isn't out. What do you request to cover the gap?
- A. A new Type I
- B. A bridge (gap) letter
- C. A SOC 3
- D. Management's assertion only

<details><summary>Answer</summary>

**B.** A bridge letter is a vendor-signed statement that no material control changes occurred since the report period ended. It's weaker than the audited report and shouldn't stretch much beyond ~3 months.

</details>

### 🔴 Difficult
**Q11.** A vendor sends a SOC 2 **Type I** dated last week, with an unqualified opinion, covering Security + Privacy. You're storing PII long-term. What's the strongest objection?
- A. The opinion is qualified
- B. Privacy isn't in scope
- C. Type I only proves design at one point in time, not that controls operated over a period
- D. SOC 2 doesn't apply to PII at all

<details><summary>Answer</summary>

**C.** The scope (Privacy in scope) and opinion (unqualified) are fine. The weakness is **Type I** — a one-day design snapshot. For ongoing PII storage you need Type II proving controls *operated* over a period.

</details>

**Q12.** A SOC 2 Type II is unqualified, but the controls section lists an exception: quarterly access reviews were not performed in two of four quarters. Management gives no remediation. Best action?
- A. Accept — the opinion is unqualified, so exceptions don't matter
- B. Reject the report as invalid
- C. Treat the exception as a live risk, demand remediation evidence, and condition acceptance on it
- D. Ignore it since access reviews are a CUEC

<details><summary>Answer</summary>

**C.** An unqualified opinion can still contain exceptions. A recurring access-review failure with no remediation is a real risk; require remediation evidence and condition acceptance — don't wave it through on the opinion alone.

</details>

**Q13.** During review you notice the report's in-scope system is the vendor's *EU* platform, but your contract uses their *US* platform. Why does this matter most?
- A. It doesn't — SOC 2 covers the whole company
- B. The report provides no assurance over the system you actually use
- C. It only affects the bridge letter
- D. It changes Type II to Type I

<details><summary>Answer</summary>

**B.** SOC 2 scope is defined by the system boundary, not the legal entity. If the audited system isn't the one you consume, the assurance doesn't apply to you — confirm the in-scope systems match your usage.

</details>

**Q14.** A prospect asks your company for its full SOC 2 report before signing an NDA. What's the appropriate response, and what could you share freely?
- A. Send the SOC 2 immediately; it's public
- B. Refuse everything until contract signature
- C. Share the SOC 3 (public) now; provide the SOC 2 after an NDA is signed
- D. Share only the bridge letter

<details><summary>Answer</summary>

**C.** SOC 2 is restricted-use and normally shared under NDA. SOC 3 is the general-use public summary designed exactly for pre-NDA prospects.

</details>

**Q15.** You're building a vendor-assurance decision for a data processor handling PII. The SOC 2 Type II is unqualified but scoped to **Security only**, with no exceptions. What's the correct GRC decision?
- A. Accept — no exceptions means low risk
- B. Accept — Security covers everything
- C. Do not accept as-is; require Privacy (and likely Confidentiality) added to scope before relying on it for PII
- D. Downgrade to a SOC 1 review

<details><summary>Answer</summary>

**C.** No exceptions is good, but a Security-only scope gives *zero* assurance over how PII is handled. For a data processor you need Privacy (and typically Confidentiality) in scope — require a scope expansion before accepting.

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
