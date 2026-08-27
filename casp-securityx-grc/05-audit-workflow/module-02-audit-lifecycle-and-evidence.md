# The Audit Lifecycle & Evidence 🔍

> **What you'll learn:** how an audit moves from a blank page to a signed report — every phase, the evidence auditors gather, how they test controls, and how findings get written up and remediated.
> **Prerequisites:** Audit Fundamentals & Types (previous module).

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Governance, Risk & Compliance (CAS-005 Domain 1.0) | 1.3 | Module 02 — The Audit Lifecycle & Evidence | Capstone |

---

> 📺 **Watch — top video on this topic:** [![YouTube](https://img.shields.io/badge/▶_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=fxScAV_e_SU) [Internal Audit Lifecycle | Fundamentals of Internal Auditing](https://www.youtube.com/watch?v=fxScAV_e_SU)

---

> 🔗 Related Security+ intro: [Audits and Assessments](../../security-plus-sy0-701/05-security-program-management-oversight/module-05-audits-and-assessments.md)

---

## 1. In Plain English 🗣️

Imagine your school promises parents that "every child wears a seatbelt on the bus." An **audit** is when an independent person shows up, asks how you make sure that happens, watches a few buses leave, checks the sign-in sheets, and then writes an honest report saying whether the promise is actually kept — not just whether it *sounds* good on paper.

That's the whole game. A company claims it protects data, controls access, and backs up systems. An **auditor** — a person whose job is to check claims against reality — gathers proof, tests whether the safeguards work, and reports the truth to the people who need it (management, the board, customers, regulators).

The work follows a repeatable **lifecycle**: a start-to-finish sequence of phases. You *plan* what to look at, you go *do the checking* (called **fieldwork**), you *gather proof* (**evidence**), you *test the controls*, you write up what's broken (**findings**), you deliver a **report**, and finally you *follow up* to confirm the problems got fixed. This module walks that whole loop, then zooms in on the two things auditors argue about most: **what counts as good evidence**, and **how you test a control properly**.

---

## 2. Core Concepts 📚

### The Audit and the Control

An **audit** is an independent, evidence-based examination of whether something (a process, a system, a set of financial records) meets a stated standard. The thing being examined is the **auditee** or **audit subject**.

A **control** is a safeguard put in place to reduce a **risk** (the chance that something bad happens). "All terminated employees lose system access within 24 hours" is a control. It exists because of the risk that an angry ex-employee could still log in. Almost everything an auditor tests is a control.

### Materiality and Risk

**Materiality** is the threshold at which a problem is big enough to matter. A missing $2 receipt is immaterial in a $50 million budget; a missing $2 million is material. In IT and security audits, materiality is often about *impact* — a gap in a control protecting customer credit-card data is material even if it's "just one server," because the consequences are severe.

Audits are **risk-based**: you spend your limited time where the risk is highest. You don't test every control equally — you test the ones that, if they failed, would hurt the most. This is called **risk-based audit planning**, and it's the single most important idea in modern auditing.

### Types of Audit Evidence

**Evidence** is the proof an auditor collects to support a conclusion. Not all evidence is equally trustworthy. Evidence from an independent source is stronger than the auditee's word; a system-generated log is stronger than a hand-written note. Auditors gather evidence using four classic techniques:

| Technique | What it means | Example | Strength |
|-----------|---------------|---------|----------|
| **Inquiry / Interview** | Asking people questions | "Walk me through how you approve new user accounts." | Weakest alone — must be corroborated |
| **Observation** | Watching a process happen | Watching an admin provision an account and seeing the approval step | Moderate — only proves it happened *while you watched* |
| **Inspection / Examination** | Reviewing documents, records, configs | Reading the access-request ticket, the approval email, the firewall config export | Strong — tangible and re-checkable |
| **Reperformance** | Independently redoing the control | Auditor re-runs the access-review query themselves to confirm the reported result | Strongest — auditor proves it directly |

> 💡 A single interview is never enough. "The employee *said* they review logs weekly" is a claim. "Here are 52 signed weekly log-review records, and I re-ran two of them myself" is evidence. Good auditors **corroborate** — confirm a claim through a second, independent source.

**Corroborating** evidence (multiple sources agreeing) beats a single source. **Sufficient** and **appropriate** evidence is the goal: *sufficient* means enough of it; *appropriate* means it's relevant and reliable.

### Sampling

Auditors rarely test *every* item — a control might run 10,000 times a year. Instead they test a **sample**: a subset chosen to represent the whole **population** (the full set of items the control acted on).

- **Statistical sampling** uses probability math to pick items randomly and lets the auditor project results to the whole population with a measurable confidence level. It's defensible and unbiased but needs a well-defined population.
- **Judgmental (non-statistical) sampling** relies on the auditor's expertise to pick items — e.g., deliberately choosing the highest-dollar transactions or the riskiest accounts. It's efficient but can't be statistically projected.

**Sample size** grows as risk grows and as the control runs more frequently. A common rule-of-thumb table for control frequency:

| Control frequency | Typical sample size |
|-------------------|---------------------|
| Annual | 1 |
| Quarterly | 2 |
| Monthly | 2–5 |
| Weekly | 5–15 |
| Daily | 15–40 |
| Many times per day | 25–60 |

> ⚠️ If even one sampled item fails, the auditor can't just ignore it — a single **exception** (a case where the control didn't work) may require expanding the sample or raising a finding.

### Control Testing: Test of Design vs Test of Operating Effectiveness

This is the heart of control testing, and the distinction is a frequent exam trap.

- A **Test of Design (ToD)** asks: *"If this control operated as described, would it actually prevent or detect the risk?"* It's a point-in-time check of whether the control is **well designed**. You typically do a **walkthrough** — trace one transaction end-to-end — using inquiry, observation, and inspection.
- A **Test of Operating Effectiveness (ToE)** asks: *"Did this control actually work, consistently, over a period of time?"* It's a check that the control **operated** as designed across many instances, using sampling and reperformance over a defined window (often 6–12 months).

| | Test of Design (ToD) | Test of Operating Effectiveness (ToE) |
|---|---|---|
| **Question answered** | Is the control *capable* of working? | Did the control *actually* work, repeatedly? |
| **Time frame** | Point in time | Over a period (e.g., 6–12 months) |
| **Typical technique** | Walkthrough (inquiry + observation + inspection) | Sampling + reperformance across the period |
| **Sample size** | Usually 1 (a walkthrough) | Multiple items sized to control frequency |
| **If it fails** | Design deficiency — control couldn't work even if run perfectly | Operating deficiency — control exists but didn't run reliably |
| **Analogy** | Is the smoke detector wired correctly? | Did it beep every time there was smoke this year? |

A control can pass ToD and fail ToE (well designed on paper, but people skipped it), or fail ToD outright (even if run perfectly it wouldn't catch the risk). ToE is only meaningful *after* ToD passes — there's no point testing whether a broken design "operated."

### Workpapers and Documentation

**Workpapers** (or "working papers") are the auditor's records: what was tested, how, what evidence supported the conclusion, and who reviewed it. The professional standard is **"if it isn't documented, it wasn't done."** Workpapers must let a competent reviewer who wasn't there re-trace the auditor's logic and reach the same conclusion. They're also the auditor's defense if a conclusion is ever challenged.

### Findings and Severity

A **finding** (also called an **observation** or **exception**) is a documented gap between what should be and what is. A well-formed finding has five parts, often called the **5 C's**:

1. **Condition** — what the auditor found (the problem).
2. **Criteria** — the standard or requirement it's measured against.
3. **Cause** — why the gap exists (root cause).
4. **Consequence / Effect** — the risk or impact of the gap.
5. **Corrective action** — the recommendation (and the auditee's response).

Findings are **rated** by severity so management knows what to fix first:

| Rating | Meaning |
|--------|---------|
| **Critical / High** | Serious risk, likely material impact; fix urgently |
| **Medium / Moderate** | Real weakness; fix on a defined timeline |
| **Low / Minor** | Housekeeping or improvement opportunity |

### The Audit Report and Management Responses

The **audit report** communicates the results. A typical structure: an **executive summary** (for leadership), the **scope and objectives**, the **methodology**, the detailed **findings** (each with its 5 C's and rating), and an **opinion or conclusion**. Each finding carries a **management response**: the auditee's written agreement (or disagreement), an **owner** accountable for the fix, and a **target remediation date**. The report is only "done" when it moves into **follow-up**, where the auditor confirms the fixes actually happened.

---

## 3. How It Works (Step by Step) ⚙️

Here is the end-to-end lifecycle in order.

1. **Planning.** Decide *why* this audit is happening (regulatory requirement, annual cycle, incident, management request) and allocate people, time, and budget.
2. **Scope & objectives.** Define the boundary precisely: which systems, processes, locations, and time period are *in scope* — and, just as important, what's *out of scope*. Write clear objectives ("determine whether access to the payroll system is appropriately restricted and reviewed").
3. **Risk-based audit planning.** Assess where the risk is highest and design the test procedures to focus there. Identify the specific controls to test and the evidence you'll need.
4. **Notification & kickoff.** Formally notify the auditee (often an **engagement letter**), then hold a **kickoff meeting** to explain scope, timeline, points of contact, and the **PBC list** — the list of evidence to be **P**rovided **B**y **C**lient.
5. **Fieldwork.** The active examination. Auditors interview staff, observe processes, and collect the requested evidence.
6. **Evidence collection.** Gather and organize proof for each control, tracking every PBC item as received or outstanding.
7. **Control testing.** Perform **Test of Design** (walkthroughs) and **Test of Operating Effectiveness** (sampling + reperformance) on each in-scope control. Record results in workpapers.
8. **Findings & observations.** For each control that failed or had exceptions, write a 5-C finding and assign a severity rating.
9. **Reporting.** Draft the report, discuss findings with management, collect **management responses**, and issue the final report with an overall opinion.
10. **Remediation & follow-up.** Management fixes the findings; the auditor verifies each fix and closes it. Open items roll into the next cycle — and the loop begins again.

```mermaid
flowchart TD
    A[Planning] --> B[Scope & Objectives]
    B --> C[Risk-Based Audit Planning]
    C --> D[Notification & Kickoff<br/>engagement letter + PBC list]
    D --> E[Fieldwork]
    E --> F[Evidence Collection]
    F --> G[Control Testing<br/>ToD then ToE]
    G --> H{Exceptions found?}
    H -- Yes --> I[Findings & Observations<br/>5 Cs + severity rating]
    H -- No --> J[Reporting]
    I --> J[Reporting<br/>+ management responses]
    J --> K[Remediation & Follow-Up]
    K -.->|open items feed next cycle| A
```

---

## 4. Real-World Examples 🌍

**SOC 2 Type II fieldwork walkthrough.** A **SOC 2** report is an independent audit of how a service provider protects customer data, performed by a licensed CPA firm against the AICPA's **Trust Services Criteria** (Security, Availability, Confidentiality, and more). A **Type II** report covers a *period* (say, Jan 1 – Dec 31), so it requires operating-effectiveness testing — not just a snapshot.

Here's how the "terminated users lose access within 24 hours" control might get audited:

1. **Planning & scope.** The audit period is set (12 months) and the in-scope systems are named (the production AWS accounts, the HR system, the identity provider).
2. **PBC request.** The auditor asks the client for: the offboarding policy, an HR list of all terminations in the period, and access-removal logs from the identity provider.
3. **Test of Design (walkthrough).** The auditor picks one recent termination and traces it end-to-end: HR ticket → automated deprovisioning job → access-removed timestamp. Using inquiry, observation, and inspection, they confirm the control *is designed* to remove access within 24 hours. ToD passes.
4. **Test of Operating Effectiveness (sampling).** The population is 43 terminations in the period. The auditor pulls a **judgmental + random sample** of 15. For each, they inspect the termination date and the access-removal timestamp, and for two they **reperform** the log query themselves.
5. **Exception.** One of the 15 shows access removed after 40 hours. That's an **exception**.
6. **Finding.** The auditor writes it up: *Condition* — one terminated user retained access for 40 hours; *Criteria* — policy requires removal within 24 hours; *Cause* — a manual step was missed during a system outage; *Consequence* — window for unauthorized access; *Corrective action* — add an automated alert for deprovisioning jobs that don't complete. Rated **Medium**.
7. **Management response.** Management agrees, names the IT security lead as owner, and commits to a fix by next quarter.
8. **Report & follow-up.** The exception appears in the SOC 2 report. At the next audit, the auditor verifies the alert now exists and the control ran clean.

---

## 5. Tools of the Trade 🧰

- **Audit management / GRC platforms (AuditBoard, Workiva, Hyperproof, Vanta, Drata)** — track the whole engagement: controls, tests, evidence, findings, and remediation status in one place. They automate evidence collection by connecting directly to cloud accounts. *Usage snippet — a control-test record:*
  ```yaml
  control_id: AC-02
  description: "Terminated users lose access within 24h"
  test_of_design: PASS   # walkthrough 2026-02-10
  test_of_operating_effectiveness:
    population: 43
    sample_size: 15
    exceptions: 1
    result: DEFICIENCY
  finding_id: F-2026-004
  ```

- **PBC / evidence-request lists** — the "Provided By Client" checklist that drives fieldwork. Kept in a shared tracker so both sides see what's outstanding. *Usage snippet:*
  ```
  | # | Evidence requested             | Owner | Due    | Status   |
  |---|--------------------------------|-------|--------|----------|
  | 1 | Offboarding policy (current)   | HR    | Mar 03 | Received |
  | 2 | Termination list (Jan–Dec)     | HR    | Mar 03 | Received |
  | 3 | IdP access-removal logs        | IT    | Mar 05 | Pending  |
  ```

- **Sampling calculators** — compute a defensible sample size from population size, expected error rate, confidence level, and tolerable deviation. Built into most GRC tools, or a standalone spreadsheet. *Usage snippet:* `sample_size = f(population=43, confidence=90%, tolerable_deviation=10%) → 15`.

- **Workpaper repositories (secure shared drives, TeamMate+, CaseWare)** — store the indexed, reviewer-signed working papers that back every conclusion, with version history and access control.

- **Spreadsheets & scripting (Excel, Python/SQL)** — still the workhorse for **reperformance**: re-running an access-review query or recalculating a control result independently to confirm the client's numbers.

---

## 6. Hands-On / Practice 🧪

**Capstone exercise.** You're auditing one control: *"Administrator access to the production database is reviewed and re-approved quarterly."* Produce three deliverables.

**Deliverable 1 — mini audit plan**

| Field | Your entry |
|-------|-----------|
| Objective | Determine whether admin access to the prod DB is reviewed and re-approved every quarter, per policy SEC-12 |
| Scope | Production PostgreSQL cluster; period Jan 1 – Dec 31 2026; excludes staging/dev |
| Risk basis | High — admin access is a top privilege-escalation risk |
| Controls to test | Quarterly access review + re-approval control |
| Test approach | ToD walkthrough of one quarter, then ToE sample across all 4 quarters |

**Deliverable 2 — evidence-request (PBC) list**

```
| # | Evidence requested                          | Owner   | Status  |
|---|---------------------------------------------|---------|---------|
| 1 | Access-review policy SEC-12 (current)       | Sec Eng | ______  |
| 2 | List of admin accounts on prod DB (per Q)   | DBA     | ______  |
| 3 | Signed/approved review records for Q1–Q4    | Sec Eng | ______  |
| 4 | Ticket or email evidence of any revocations | DBA     | ______  |
```

**Deliverable 3 — sample finding write-up** (fill in the 5 C's for a realistic failure):

```
Finding F-2026-011  —  Severity: HIGH
Condition:   The Q3 admin-access review was never performed; no signed
             record exists for Q3.
Criteria:    Policy SEC-12 requires a documented quarterly review and
             re-approval of production DB admin access.
Cause:       The reviewer left the company in July and the task was not
             reassigned.
Consequence: Unauthorized or stale admin access could persist undetected
             for a full quarter, raising privilege-escalation risk.
Corrective:  Assign a backup reviewer; add a calendar-driven ticket that
             auto-reassigns; complete a catch-up review for Q3 now.
Mgmt response: Agreed. Owner: Head of Security. Target date: 30 days.
```

**Stretch goal:** state which test (ToD or ToE) *caught* this finding. (Answer: ToE — the design was fine; the control simply didn't operate in Q3.)

---

## 7. Pitfalls & Best Practices ⚠️

- **Relying on inquiry alone.** "They told me they do it" is not evidence. **Best practice:** always corroborate an interview with inspection or reperformance.
- **Confusing ToD with ToE.** Concluding a control "works" after only a walkthrough. A walkthrough proves *design*, not *operation over time*. **Best practice:** pass ToD first, then run ToE across the period.
- **Fuzzy scope.** If "in scope" isn't written down precisely, scope creep or gaps follow. **Best practice:** state both what's in *and* what's out.
- **Sampling from the wrong population.** If the population list is incomplete, the whole test is invalid — you can't sample terminations from a list that's missing half of them. **Best practice:** first prove the population is **complete and accurate**, *then* sample.
- **Thin workpapers.** If a reviewer can't re-trace your conclusion, the work is unsupportable. **Best practice:** document the "what, how, and why" for every test — "not documented = not done."
- **Findings with no root cause.** "Fix the Q3 review" treats the symptom; the *cause* was an unassigned task. **Best practice:** always identify the true root cause so the fix is durable.
- **No follow-up.** A report with no verification means findings may never actually get fixed. **Best practice:** track every finding to closure with an owner and a date.
- **Auditor independence slips.** Testing controls you helped build compromises objectivity. **Best practice:** keep the auditor independent of the process being audited.

---

## 8. Key Terms 🔑

- **Audit** — independent, evidence-based examination of whether something meets a stated standard.
- **Control** — a safeguard put in place to reduce a specific risk.
- **Materiality** — the threshold at which a problem is significant enough to matter.
- **Risk-based audit planning** — focusing audit effort where potential impact is highest.
- **Evidence** — proof collected to support an audit conclusion; must be *sufficient* and *appropriate*.
- **Inquiry / Observation / Inspection / Reperformance** — the four evidence-gathering techniques, weakest to strongest.
- **Corroboration** — confirming a claim through a second, independent source.
- **Population** — the complete set of items a control acted on.
- **Sample** — a subset of the population chosen for testing.
- **Statistical vs judgmental sampling** — probability-based (projectable) vs expertise-based (not projectable) selection.
- **Exception** — an instance where a control did not operate as intended.
- **Test of Design (ToD)** — checks whether a control is *designed* well enough to work (point in time).
- **Test of Operating Effectiveness (ToE)** — checks whether a control *actually operated* consistently over a period.
- **Walkthrough** — tracing one transaction end-to-end to evaluate control design.
- **Workpapers** — the auditor's documented records supporting every conclusion.
- **Finding / Observation** — a documented gap between the criteria and the condition.
- **5 C's** — Condition, Criteria, Cause, Consequence, Corrective action.
- **PBC list** — "Provided By Client" evidence-request checklist.
- **Engagement letter** — formal notification defining the audit's terms, scope, and timing.
- **Management response** — the auditee's written commitment (owner + date) to address a finding.
- **SOC 2 Type II** — an AICPA audit of a service provider's controls *over a period of time*.

---

## 9. Summary & Takeaways ✅

- The audit **lifecycle** is a repeatable loop: plan → scope & objectives → risk-based planning → notification/kickoff → fieldwork → evidence collection → control testing → findings → reporting → remediation & follow-up.
- Auditing is **risk-based** — limited time goes where a failure would hurt most, gauged against **materiality**.
- The four **evidence techniques** run weakest to strongest: inquiry, observation, inspection, reperformance. Never rely on inquiry alone; **corroborate**.
- **Sampling** tests a representative subset of a defined **population**; statistical sampling is projectable, judgmental sampling is expertise-driven and is not.
- **ToD** asks whether a control *could* work (design, point-in-time, walkthrough); **ToE** asks whether it *did* work consistently (operation, over a period, sampling + reperformance). Pass ToD before running ToE.
- Every conclusion lives or dies by its **workpapers** — "not documented = not done."
- A strong **finding** has all 5 C's, a **severity rating**, a **management response** with an owner and date, and gets verified in **follow-up**.

**Further reading:**
- ISACA **ITAF** (Information Technology Assurance Framework) — IT audit and assurance standards.
- IIA **IPPF** (International Professional Practices Framework) — the Global Internal Audit Standards.
- AICPA **SSAE 18 / AT-C 205** and the **Trust Services Criteria** — the basis for SOC 2 examinations.
- AICPA **AU-C 500 (Audit Evidence)** and **AU-C 530 (Audit Sampling)** — professional guidance on evidence and sampling.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What does PBC stand for in an audit?
- A. Prior Basis of Control
- B. Provided By Client
- C. Point-in-time Baseline Check
- D. Population-Based Criteria

<details><summary>Answer</summary>

**B.** PBC means "Provided By Client" — the list of evidence the auditee must supply to the auditor.

</details>

**Q2.** Which evidence-gathering technique is generally considered the *strongest*?
- A. Inquiry
- B. Observation
- C. Reperformance
- D. Reading a policy

<details><summary>Answer</summary>

**C.** Reperformance — the auditor independently redoes the control and proves the result directly, rather than relying on someone's word.

</details>

**Q3.** In sampling terms, the complete set of items a control acted on is called the:
- A. Sample
- B. Exception
- C. Population
- D. Workpaper

<details><summary>Answer</summary>

**C.** The population is the full set; the sample is the subset drawn from it for testing.

</details>

**Q4.** What is the final phase of the audit lifecycle?
- A. Fieldwork
- B. Scope definition
- C. Remediation & follow-up
- D. Kickoff

<details><summary>Answer</summary>

**C.** Remediation & follow-up — the auditor verifies findings were actually fixed and closes them.

</details>

**Q5.** A Test of Design (ToD) is performed at:
- A. A point in time
- B. Over a 12-month period
- C. Only after the report is issued
- D. Never — design isn't tested

<details><summary>Answer</summary>

**A.** ToD is a point-in-time check (typically a walkthrough) of whether the control is designed to work.

</details>

### 🟡 Medium

**Q6.** An auditor interviews staff who say access reviews happen monthly, then inspects 12 signed review records confirming it. This is an example of:
- A. Sampling error
- B. Corroboration
- C. A design deficiency
- D. Reperformance only

<details><summary>Answer</summary>

**B.** Corroboration — the inquiry (interview) is confirmed by a second, independent source (the inspected records), which makes the evidence far stronger.

</details>

**Q7.** Which statement about ToD vs ToE is correct?
- A. ToE is meaningful even if ToD fails
- B. ToD tests operation over a period; ToE tests a single point
- C. ToE tests whether the control operated consistently over a period; ToD tests whether it's designed to work
- D. Both are point-in-time tests

<details><summary>Answer</summary>

**C.** ToD = designed to work (point in time); ToE = actually operated over a period. ToE is only meaningful after ToD passes.

</details>

**Q8.** Why does an auditor verify the population is complete and accurate *before* sampling?
- A. To reduce the report length
- B. Because a sample from an incomplete population invalidates the test
- C. Because completeness sets the materiality threshold
- D. It's only needed for judgmental sampling

<details><summary>Answer</summary>

**B.** If the population list is missing items, any sample drawn from it can't represent the true population, so the conclusion is unsupportable.

</details>

**Q9.** A finding states the condition and the recommendation but never explains *why* the gap occurred. Which of the 5 C's is missing?
- A. Criteria
- B. Consequence
- C. Cause
- D. Condition

<details><summary>Answer</summary>

**C.** Cause (root cause) is missing. Without it, the fix treats the symptom, not the underlying reason.

</details>

**Q10.** Statistical sampling differs from judgmental sampling primarily because statistical sampling:
- A. Uses fewer items
- B. Can project results to the whole population with a measurable confidence level
- C. Requires no defined population
- D. Is always faster

<details><summary>Answer</summary>

**B.** Statistical sampling is probability-based and projectable to the population; judgmental sampling relies on the auditor's expertise and cannot be statistically projected.

</details>

### 🔴 Difficult

**Q11.** During a SOC 2 Type II audit, the walkthrough of the deprovisioning control passes cleanly, but 1 of 15 sampled terminations shows access removed after 40 hours (policy: 24 hours). The most accurate conclusion is:
- A. Design deficiency — the control couldn't work
- B. Operating deficiency — an exception in ToE; write a finding and consider expanding the sample
- C. No issue — one exception is immaterial
- D. Re-run the ToD

<details><summary>Answer</summary>

**B.** ToD passed, so the design is sound; the failure is in *operation*. One exception is still an exception — document a finding and consider expanding the sample to gauge how widespread the problem is.

</details>

**Q12.** An internal auditor is asked to audit an access-provisioning process they personally designed and still maintain. The primary concern is:
- A. Materiality
- B. Sample size
- C. Loss of independence/objectivity
- D. Workpaper indexing

<details><summary>Answer</summary>

**C.** Auditing your own work compromises independence and objectivity. A different, independent auditor should perform the test.

</details>

**Q13.** A control runs *daily* and is high-risk. Compared with a *quarterly*, lower-risk control, the ToE sample for the daily control should generally be:
- A. Smaller, because daily controls are simpler
- B. The same, because sample size is fixed
- C. Larger, because higher frequency and higher risk both increase sample size
- D. Zero, because daily controls are automated

<details><summary>Answer</summary>

**C.** Sample size rises with both control frequency and risk, so a high-risk daily control needs a substantially larger sample than a low-risk quarterly one.

</details>

**Q14.** An auditor concludes a control is effective but leaves workpapers so sparse that a reviewer can't retrace how the conclusion was reached. Under professional standards, the correct view is:
- A. Fine, since the auditor was there and knows what happened
- B. The work is effectively unsupportable — "not documented = not done"
- C. Acceptable if the finding was Low severity
- D. Only a concern for external audits

<details><summary>Answer</summary>

**B.** Workpapers must let an independent reviewer re-trace the logic and reach the same conclusion. If it isn't documented, it's treated as not done.

</details>

**Q15.** A finding is rated High, but the report is issued with no named owner and no target date for the fix. The most significant risk of this omission is:
- A. The report will be too short
- B. The finding may never be remediated because no one is accountable and follow-up has nothing to track
- C. Materiality will be miscalculated
- D. The population will be incomplete

<details><summary>Answer</summary>

**B.** Without an owner and a target date, the management response is toothless and the follow-up phase has nothing to verify, so the finding can drift unresolved.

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
