# Risk Response, Register & Reporting 🗂️

> **What you'll learn:** how to turn an assessed risk into a treatment decision, record it in a risk register, monitor it with the right indicators, and report it to leadership.
> **Prerequisites:** Risk Assessment (previous module).

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Governance, Risk & Compliance (CAS-005 Domain 1.0) | 1.2 | Module 04 — Risk Response, Register & Reporting | Capstone |

---

> 📺 **Watch — top video on this topic:** [![YouTube](https://img.shields.io/badge/▶_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=BMuP__lM4CY) [Key Performance Indicator (KPI) and Key Risk Indicator (KRI)](https://www.youtube.com/watch?v=BMuP__lM4CY)

---

## 1. In Plain English 🗣️

Imagine you finished checking your house for dangers (that was the previous module, **risk assessment** — the act of finding risks and rating how likely they are and how bad they'd be). You now have a list: "the front lock is weak," "the roof might leak," "a pipe could burst." Finding the problems is only half the job. Now you have to **decide what to do about each one**, **write down your decisions somewhere you won't lose them**, and **tell the people who pay for the house** what you're doing and why.

That is exactly what this module covers, but for an organisation's security risks instead of a house.

There are only **four things** you can ever do with a risk: make it smaller (**mitigate**), hand it to someone else (**transfer**), stop doing the risky thing entirely (**avoid**), or shrug and live with it on purpose (**accept**). Every decision you'll ever make about a risk is one of those four.

Once you decide, you record it in a **risk register** — a living spreadsheet or database that is the single source of truth for every risk the organisation knows about. Each row is one risk, with columns for who owns it, how bad it is, what you're doing about it, and how much danger is *left over* after your fix.

Finally, you have to **communicate**. Executives don't read spreadsheets with 300 rows. They want a one-page picture: a colour-coded **heat map**, a few trend lines, and a short list of the scariest items. That's **risk reporting**. And because risks change over time, you check the register on a **cadence** (a regular schedule) and watch **early-warning metrics** so you're not surprised.

That's the whole module: **decide → record → watch → report.**

---

## 2. Core Concepts 📚

### The four risk treatment strategies

A **risk treatment** (also called a *risk response*) is the option you choose for handling a risk. There are exactly four, and every real-world action fits into one of them.

| Strategy | Also called | What you actually do | Everyday example | Security example |
|----------|-------------|----------------------|------------------|------------------|
| **Mitigate** | Reduce | Add controls to lower the likelihood and/or the impact of the risk | Install a smoke detector | Deploy MFA, patch servers, encrypt data |
| **Transfer** | Share | Shift the financial or operational burden to a third party | Buy home insurance | Buy **cyber-insurance**; **outsource** a function to a vendor with an SLA |
| **Avoid** | Eliminate | Stop the activity that creates the risk altogether | Don't build the house on a floodplain | Retire a legacy app; don't launch a feature that collects sensitive data |
| **Accept** | Retain / Tolerate | Consciously take no further action and live with the risk | Decide not to insure a $20 umbrella | Accept a low-impact risk when the fix costs more than the potential loss |

Two important clarifications beginners get wrong:

- **Transfer never removes the risk.** If you buy cyber-insurance and get breached, you still get breached — insurance just pays some of the bill. The **operational and reputational** damage stays with you. This is why "we outsourced it" or "we're insured" is not a get-out-of-jail card.
- **Accept must be a *decision*, not an accident.** Ignoring a risk because nobody looked at it is negligence. *Accepting* it means a named person with authority looked at it and signed off.

> 💡 **Memory hook:** think *"Make it smaller (mitigate), Move it out (transfer), Move away from it (avoid), or Make peace with it (accept)."*

### Inherent risk vs residual risk

- **Inherent risk** = how dangerous something is *before* you apply any controls (the "raw" risk).
- **Residual risk** = how dangerous it *still is after* your controls are in place.

You almost never get residual risk to zero. The goal is to push residual risk down to or below your **risk appetite** — the amount of risk leadership has formally said it's willing to live with. Any residual risk *above* appetite needs either more treatment or a formal acceptance.

### Documented and signed risk acceptance

A **risk acceptance** is a formal record that a specific, authorised person agrees to live with a residual risk. To count, it must be:

- **Documented** — written down, not a hallway "yeah, fine."
- **Signed** — by someone with enough authority to own the consequences (a business owner, CISO, or executive — not a junior analyst).
- **Time-bound** — it should have an expiry/review date so it can't quietly live forever.

Signing matters because it creates **accountability**: if the accepted risk later causes harm, there's a clear record of who made the call and on what basis.

### Risk exceptions and exemptions

Sometimes a system can't meet a required control or policy. Two related terms:

- **Exception** — a *temporary, approved* deviation from a policy or standard, usually with a compensating control and an expiry date. Example: "This server can't run the agent yet, so we'll isolate it on a restricted network segment for 90 days."
- **Exemption** — a *longer-term or permanent* carve-out where a requirement simply won't apply. Example: an air-gapped lab machine is exempt from the internet-facing patch SLA.

Both must be **requested, justified, approved, recorded, and reviewed**. An untracked exception is just an unmanaged risk wearing a badge.

### The risk register

The **risk register** is the authoritative, living record of all identified risks and how they're being handled. Here is a standard schema — memorise these fields, as CAS-005 expects you to know them:

| Field | Meaning |
|-------|---------|
| **ID** | Unique identifier for the risk (e.g., `R-001`) |
| **Description** | Plain statement of the risk (threat + vulnerability + consequence) |
| **Category** | Grouping (e.g., operational, financial, compliance, cyber, strategic) |
| **Owner** | The single named person accountable for managing this risk |
| **Inherent likelihood** | Probability *before* controls (e.g., 1–5 or Low/Med/High) |
| **Inherent impact** | Severity *before* controls (same scale) |
| **Score** | Likelihood × Impact — used to rank and prioritise |
| **Treatment** | Chosen strategy: mitigate / transfer / avoid / accept |
| **Controls** | The specific safeguards applied or planned |
| **Residual risk** | Remaining risk *after* controls |
| **Status** | Open / In progress / Mitigated / Accepted / Closed |
| **Due date** | When the treatment action must be completed |

> 📌 The register is **living**, not a one-time artefact. It's reviewed and updated on a cadence, and it feeds every report that goes up the chain.

### KRIs vs KPIs

Two metrics that sound alike but do opposite jobs:

- **Key Performance Indicator (KPI)** — measures how well you're *achieving a goal*. It looks at **outcomes/performance**. Example: "99.9% patch compliance," "mean time to detect = 4 hours." KPIs are largely **lagging** (they tell you what already happened).
- **Key Risk Indicator (KRI)** — an **early-warning** metric that signals *rising risk exposure* before it turns into an incident. KRIs are **leading** indicators. Example: "number of overdue critical patches trending up," "% of privileged accounts without MFA," "failed-login spikes."

> 💡 Simplest distinction: **KPI = "are we hitting our target?"** (performance). **KRI = "is danger increasing?"** (early warning). A KRI is often described as a *leading* signal for a risk the KPI would later confirm.

### Risk reporting: dashboards and heat maps

- A **risk dashboard** is a visual summary of the register for a given audience, showing top risks, trends, overdue treatments, and KRI status.
- A **heat map** (risk matrix) is a grid with **likelihood** on one axis and **impact** on the other, with cells coloured green → yellow → red. Each risk is a dot placed by its score. It lets an executive grasp the whole risk landscape in three seconds.

### Risk communication, escalation, and the risk owner

- **Risk owner** — the single accountable person for a specific risk. They decide (or recommend) the treatment, ensure controls are implemented, and report status. Accountability can't be shared or outsourced.
- **Risk communication** — telling the right people, at the right level of detail, at the right time. Analysts get spreadsheets; executives get heat maps and headlines.
- **Escalation** — the defined path for raising a risk to a higher authority when it exceeds a threshold (e.g., score jumps into "red," residual risk exceeds appetite, or a due date is blown). Escalation criteria should be pre-agreed so nobody has to guess in a crisis.

### Risk monitoring cadence

**Cadence** is simply the regular rhythm of review. A typical layered cadence:

- **Continuous/automated:** KRIs fed from tooling.
- **Monthly:** risk owners update their register entries.
- **Quarterly:** risk committee reviews the register and dashboard.
- **Annually:** full re-assessment and appetite review.

---

## 3. How It Works (Step by Step) ⚙️

From an already-assessed risk to a report on the CISO's desk:

1. **Start with the assessed risk.** From the previous module you have an inherent likelihood, inherent impact, and a score. Say: "Unpatched internet-facing VPN could be exploited → score 20 (5×4), *high*."
2. **Compare to risk appetite.** Is the score within what leadership tolerates? A score of 20 almost certainly is not → it needs treatment.
3. **Choose a treatment.** Weigh cost vs benefit. Patching is cheap and effective → **mitigate**. (If patching were impossible, you might *transfer* via a managed service, *avoid* by decommissioning the VPN, or *accept* with sign-off.)
4. **Define controls and compute residual risk.** Apply the patch + add MFA + monitoring. Recalculate: residual score drops to, say, 6 (*low*). Now it's within appetite.
5. **Assign an owner and a due date.** The VPN service owner gets it, due in 14 days.
6. **Record it in the register.** Fill every field: ID, description, category, owner, inherent L/I, score, treatment, controls, residual, status, due date.
7. **Decide acceptance/exception if needed.** If any residual risk still exceeds appetite, get a **documented, signed, time-bound** acceptance — or a tracked exception with a compensating control.
8. **Monitor with KRIs on a cadence.** Watch "count of overdue critical patches" as a leading indicator; owners update status monthly.
9. **Report to leadership.** Roll the register into a dashboard + heat map; escalate anything red or overdue.

```mermaid
flowchart TD
    A[Assessed risk: likelihood x impact = score] --> B{Score within risk appetite?}
    B -- Yes --> H[Accept with sign-off if needed]
    B -- No --> C[Choose treatment]
    C --> D[Mitigate / Transfer / Avoid / Accept]
    D --> E[Apply controls -> compute residual risk]
    E --> F[Assign owner + due date, record in register]
    F --> G[Monitor via KRIs on a cadence]
    H --> F
    G --> I{Residual > appetite or overdue?}
    I -- Yes --> J[Escalate to leadership]
    I -- No --> K[Report on dashboard + heat map]
    J --> K
    K --> G
```

---

## 4. Real-World Examples 🌍

**Example 1 — Mitigate (SaaS company, ransomware).** A company rates ransomware as inherent score 25 (5×5). They mitigate: immutable offline backups, EDR on every endpoint, MFA everywhere, and phishing training. Residual drops to 8. Owner: Head of IT. They also *transfer* the leftover financial risk by buying cyber-insurance — a good example of **layering treatments**, because one risk can carry more than one response.

**Example 2 — Transfer via outsourcing (payment processing).** A retailer doesn't want to store credit-card numbers, so it outsources payment handling to a PCI-DSS-certified processor. The *technical* handling moves to the vendor (transfer/share), but the retailer still owns the **vendor-management risk** and the customer relationship — proof that transfer never fully offloads accountability.

**Example 3 — Avoid (feature cancellation).** A product team plans a feature that would collect users' precise location history. The privacy team shows it creates severe regulatory and reputational risk with little business upside. Leadership **avoids** the risk entirely by cancelling the feature.

**Example 4 — Documented acceptance (legacy system).** A hospital runs a 12-year-old imaging system that can't be patched without breaking vendor support. Replacing it costs $2M and takes a year. The CIO signs a **documented, time-bound risk acceptance**: the system stays, isolated on a segmented VLAN (a compensating control), reviewed every 6 months until replacement. That signature is what turns a scary situation into a *managed* one.

**Example 5 — KRI in action.** A bank watches "number of failed privileged logins per day" as a KRI. It normally sits around 5. One week it climbs to 60. The KRI trips its threshold, an alert escalates to the security team, and they discover a credential-stuffing attempt in progress — caught *before* it became a breach because the KRI was a **leading** indicator, not a post-mortem KPI.

---

## 5. Tools of the Trade 🧰

**1. Spreadsheet risk register (Excel / Google Sheets).** The universal starting point. Free, flexible, everyone understands it. Great for small teams; painful at scale (no workflow, no audit trail).

*Usage snippet — a formula-driven score and status:*
```text
Column G (Score)   = [Likelihood] * [Impact]
Column K (Status)  = IF(Residual <= Appetite, "Within appetite", "NEEDS ACTION")
Conditional format: Score 1-6 green, 7-14 yellow, 15-25 red
```

**2. GRC platforms (Governance, Risk & Compliance suites — e.g. Archer, ServiceNow IRM, LogicGate, OneTrust).** Purpose-built tools that store the register, run approval workflows for acceptances/exceptions, link risks to controls and frameworks, and auto-generate dashboards. They give you **audit trails** and **role-based access** a spreadsheet can't.

*Usage snippet — conceptual workflow definition:*
```yaml
risk_acceptance_workflow:
  trigger: residual_score > risk_appetite
  approvers: [risk_owner, business_owner, ciso]
  fields_required: [justification, compensating_control, expiry_date]
  auto_action_on_expiry: reopen_for_review
```

**3. KRI / metrics tooling (SIEM + BI dashboards — e.g. Splunk, Elastic, Power BI, Grafana).** These pull live telemetry and turn it into leading indicators. You define a metric, a threshold, and an alert.

*Usage snippet — a KRI threshold (pseudo-query):*
```text
KRI: overdue_critical_patches
  metric: count(patches WHERE severity="critical" AND age_days > 30)
  green:  < 5
  amber:  5-15
  red:    > 15   -> escalate to risk committee
```

**4. Heat-map / matrix generators.** Built into GRC tools or drawn in a spreadsheet/BI tool. Plot each risk's likelihood vs impact on a 5×5 coloured grid so leadership sees the whole landscape at a glance.

---

## 6. Hands-On / Practice 🧪

**Capstone exercise.** You are the risk analyst for *Northwind Retail*. Produce two deliverables: **(A)** a 5-row risk register, and **(B)** a one-page risk report for leadership. Use a 1–5 scale where Score = Likelihood × Impact; risk appetite = score ≤ 8.

**Deliverable A — the risk register:**

| ID | Description | Category | Owner | Inh. L | Inh. I | Score | Treatment | Controls | Residual | Status | Due |
|----|-------------|----------|-------|--------|--------|-------|-----------|----------|----------|--------|-----|
| R-001 | Internet-facing VPN unpatched, exploitable | Cyber | Infra Lead | 5 | 4 | 20 | Mitigate | Patch + MFA + monitoring | 6 | In progress | +14d |
| R-002 | Card data stored in-house could be breached | Compliance | CISO | 4 | 5 | 20 | Transfer | Outsource to PCI-DSS processor | 5 | In progress | +30d |
| R-003 | New geo-location feature creates privacy exposure | Strategic | Product Dir | 3 | 5 | 15 | Avoid | Feature cancelled | 0 | Closed | Done |
| R-004 | Legacy imaging app cannot be patched | Operational | CIO | 3 | 4 | 12 | Accept | Segmented VLAN; signed 6-mo acceptance | 8 | Accepted | Review +180d |
| R-005 | Single admin knows the payroll system (key-person) | Operational | HR Ops Mgr | 2 | 3 | 6 | Accept | Within appetite; document runbook | 6 | Accepted | — |

**Deliverable B — one-page leadership report (template to fill in):**

```text
NORTHWIND RETAIL — RISK REPORT (Q3, prepared by: ____)

TOP RISKS (red zone, score >= 15):
  - R-001 VPN patching       [Mitigate] residual 6  -> ON TRACK, due +14d
  - R-002 Card data          [Transfer] residual 5  -> ON TRACK, due +30d

HEAT MAP (Likelihood x Impact, 5x5):
        Impact ->   1    2    3    4    5
  Likelihood 5                    R001
             4              R002
             3         R005  R004       R003
             2
             1
  (green <=6, amber 7-14, red >=15)

KRI STATUS:
  - Overdue critical patches: 3  (GREEN, threshold <5)
  - Privileged accts w/o MFA:  0  (GREEN)

ESCALATIONS / DECISIONS NEEDED:
  - R-004 acceptance expires in 180 days; approve replacement budget.

TREND: red risks down from 3 last quarter to 2.  Appetite = score <=8.
```

**Success criteria:** every register field populated; each risk uses exactly one of the four treatments (or a justified layering); residual either within appetite or covered by a signed acceptance; the report fits on one page and leads with the red-zone risks.

---

## 7. Pitfalls & Best Practices ⚠️

- **Pitfall: treating "accept" as "ignore."** Acceptance without a documented, signed, time-bound record is negligence, not a decision. **Best practice:** every acceptance gets a signature and an expiry.
- **Pitfall: believing transfer removes the risk.** Insurance and outsourcing shift *cost*, not *accountability*. Reputational and operational damage stay home. **Best practice:** keep a residual entry for the part you still own (vendor-management risk).
- **Pitfall: a stale register.** A register updated once a year is fiction by month two. **Best practice:** enforce a monitoring cadence and assign every risk a live owner.
- **Pitfall: no single owner.** "The team owns it" means nobody owns it. **Best practice:** one named accountable person per risk.
- **Pitfall: confusing KRIs and KPIs.** Reporting only lagging KPIs means you learn about danger after it lands. **Best practice:** pair leading KRIs (early warning) with lagging KPIs (performance).
- **Pitfall: drowning executives in detail.** A 300-row spreadsheet is not a report. **Best practice:** heat map + top-N + escalations on one page; keep the detail in the register.
- **Pitfall: untracked exceptions.** An exception with no expiry becomes permanent unmanaged risk. **Best practice:** every exception/exemption is time-bound and reviewed.
- **Best practice: tie residual risk to a defined risk appetite** so "how much is too much" is a policy, not an opinion.

---

## 8. Key Terms 🔑

| Term | Definition |
|------|-----------|
| **Risk treatment / response** | The chosen way to handle a risk: mitigate, transfer, avoid, or accept |
| **Mitigate (reduce)** | Apply controls to lower a risk's likelihood and/or impact |
| **Transfer (share)** | Shift the financial/operational burden to a third party (insurance, outsourcing) |
| **Avoid** | Eliminate the risk by not doing the activity that creates it |
| **Accept (retain)** | Consciously decide to live with a risk without further action |
| **Inherent risk** | Risk level before any controls are applied |
| **Residual risk** | Risk level remaining after controls are applied |
| **Risk appetite** | The amount of risk leadership formally agrees to tolerate |
| **Risk acceptance** | A documented, signed, time-bound decision to live with a residual risk |
| **Exception** | Temporary approved deviation from a policy, with expiry |
| **Exemption** | Longer-term or permanent carve-out from a requirement |
| **Risk register** | The living authoritative record of all identified risks and their treatment |
| **Risk owner** | The single accountable person for managing a specific risk |
| **KPI** | Key Performance Indicator — measures goal achievement (mostly lagging) |
| **KRI** | Key Risk Indicator — early-warning metric of rising risk (leading) |
| **Heat map / risk matrix** | Likelihood × impact grid, colour-coded, for at-a-glance reporting |
| **Escalation** | Defined path for raising a risk to higher authority when it crosses a threshold |
| **Cadence** | The regular rhythm at which risks are reviewed and reported |

---

## 9. Summary & Takeaways ✅

- Every risk gets exactly **one of four treatments**: mitigate, transfer, avoid, or accept — and you can layer them.
- **Transfer never removes accountability**, and **accept must be a documented, signed, time-bound decision**, not neglect.
- The **risk register** is the living single source of truth; know its fields cold (ID, description, category, owner, inherent L/I, score, treatment, controls, residual, status, due date).
- **Residual risk** is what's left after controls; treat or formally accept anything above **risk appetite**.
- **Exceptions/exemptions** must be requested, justified, approved, recorded, and expiry-dated.
- **KPI = performance/outcome (lagging); KRI = early warning of rising risk (leading).** Use both.
- Leadership gets **heat maps and one-page dashboards**, not raw spreadsheets; **escalate** red or overdue items on a defined **cadence**.
- Every risk needs **one named owner** who is accountable end to end.

**Further reading:**
- **ISO 31000** — Risk Management Guidelines (principles, framework, and process for risk treatment and communication)
- **NIST SP 800-39** — Managing Information Security Risk (organisation-wide risk framing, assessment, response, and monitoring)
- **NIST SP 800-30** — Guide for Conducting Risk Assessments (likelihood/impact and risk scoring that feed the register)
- **ISACA CRISC** — Certified in Risk and Information Systems Control (risk response, ownership, KRIs, and reporting in practice)

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy
**Q1.** Which of the following is NOT one of the four risk treatment strategies?
- A. Mitigate
- B. Transfer
- C. Investigate
- D. Accept

<details><summary>Answer</summary>

**C.** The four treatments are mitigate, transfer, avoid, and accept. "Investigate" is part of assessment, not a treatment.

</details>

**Q2.** In a risk register, what does the "residual risk" field represent?
- A. The risk before any controls are applied
- B. The risk that remains after controls are applied
- C. The total number of risks in the register
- D. The cost of the treatment

<details><summary>Answer</summary>

**B.** Residual risk is what's left after controls are in place. Inherent risk is the level before controls.

</details>

**Q3.** What is the main purpose of a heat map in risk reporting?
- A. To store every field of every risk
- B. To give leadership an at-a-glance colour-coded view of likelihood vs impact
- C. To automatically patch systems
- D. To replace the risk register entirely

<details><summary>Answer</summary>

**B.** A heat map plots likelihood against impact with colour coding so executives grasp the landscape quickly. It summarises the register; it doesn't replace it.

</details>

**Q4.** Who should be assigned as the owner of a specific risk?
- A. The entire security team collectively
- B. A single named, accountable person
- C. Whoever is least busy that week
- D. An external insurance provider

<details><summary>Answer</summary>

**B.** Each risk needs one named, accountable owner. Shared ownership ("the team owns it") means nobody actually owns it.

</details>

**Q5.** Buying cyber-insurance is an example of which treatment strategy?
- A. Mitigate
- B. Avoid
- C. Transfer
- D. Accept

<details><summary>Answer</summary>

**C.** Insurance shifts the financial burden to a third party — that's transfer (share). Note it does not remove the underlying operational or reputational risk.

</details>

### 🟡 Medium
**Q6.** A team decommissions a legacy application entirely rather than trying to secure it. Which treatment is this, and why?
- A. Mitigate, because they reduced the attack surface
- B. Avoid, because they eliminated the activity that created the risk
- C. Transfer, because someone else now runs it
- D. Accept, because they chose to live with it

<details><summary>Answer</summary>

**B.** Removing the risky activity entirely is avoidance. Mitigation would mean keeping the app but adding controls.

</details>

**Q7.** What is the key difference between a KRI and a KPI?
- A. KRIs measure performance; KPIs measure risk
- B. KRIs are lagging outcomes; KPIs are leading warnings
- C. KRIs are leading early-warning signals of rising risk; KPIs are (mostly lagging) measures of goal achievement
- D. They are the same thing with different names

<details><summary>Answer</summary>

**C.** A KRI is a leading indicator that flags rising risk exposure before an incident. A KPI mostly measures how well a goal is being met, after the fact.

</details>

**Q8.** Why must a risk acceptance be documented and signed by someone with authority?
- A. To satisfy the auditors' word-count requirement
- B. To create clear accountability for the decision and its consequences
- C. Because unsigned acceptances lower the score automatically
- D. To transfer the risk to the signer's personal insurance

<details><summary>Answer</summary>

**B.** A documented, signed acceptance records who made the call and why, establishing accountability. Time-bounding it forces periodic review.

</details>

**Q9.** A control can't be applied to a server right now, so the team gets a 90-day approved deviation with a compensating control. What is this called?
- A. An exemption
- B. An exception
- C. A risk transfer
- D. A residual risk

<details><summary>Answer</summary>

**B.** A temporary, approved, time-bound deviation with a compensating control is an exception. An exemption is a longer-term or permanent carve-out.

</details>

**Q10.** Which set of fields is a minimally complete risk-register entry?
- A. Description, colour, salary
- B. ID, description, owner, inherent likelihood/impact, score, treatment, controls, residual risk, status, due date
- C. Owner and score only
- D. Treatment and heat-map coordinates only

<details><summary>Answer</summary>

**B.** A complete entry captures identification, assessment, treatment, remaining exposure, ownership, status, and a deadline.

</details>

### 🔴 Difficult
**Q11.** An organisation outsources its entire email service to a cloud provider and states in its register: "Risk transferred — residual risk = 0." What is the most accurate critique?
- A. Correct; outsourcing eliminates all residual risk
- B. Wrong; outsourcing is actually avoidance, not transfer
- C. Wrong; transfer shifts burden but leaves vendor-management and reputational residual risk, so residual is never truly zero
- D. Wrong; you cannot transfer email risk at all

<details><summary>Answer</summary>

**C.** Transfer/share shifts operational burden to the vendor but the organisation retains accountability and vendor-management risk. Marking residual as zero is a classic error.

</details>

**Q12.** A residual risk of 12 sits above the risk appetite of ≤8, but the fix costs more than any plausible loss. The business owner wants to keep the system. What is the correct governance action?
- A. Silently leave it in the register as "open" and move on
- B. Force mitigation regardless of cost
- C. Record a documented, signed, time-bound risk acceptance with justification, and schedule a review
- D. Delete the risk from the register since it can't be fixed

<details><summary>Answer</summary>

**C.** When treatment isn't cost-justified, the disciplined path is a formal, signed, time-bound acceptance with justification and a review date — not silent inaction or deletion.

</details>

**Q13.** Your patch-compliance KPI reads a healthy 98%, yet a KRI tracking "overdue *critical* patches" has climbed from 2 to 18 over three weeks. What should you conclude?
- A. The KPI is wrong and should be ignored
- B. Everything is fine because the KPI is high
- C. The KRI is giving an early warning that critical exposure is rising even though the aggregate KPI still looks good; investigate and escalate
- D. KRIs and KPIs should always match, so one is broken

<details><summary>Answer</summary>

**C.** A leading KRI can flag concentrated, high-severity exposure that a broad lagging KPI masks. The rising KRI warrants investigation and likely escalation.

</details>

**Q14.** During a quarterly review, three risks have breached their due dates and one has jumped from amber to red. According to good practice, what happens next?
- A. Nothing until the annual re-assessment
- B. The analyst quietly extends all due dates
- C. The items meet pre-agreed escalation criteria and are raised to leadership/the risk committee for decisions
- D. The risks are closed because they are overdue

<details><summary>Answer</summary>

**C.** Blown due dates and a move into the red zone are typical pre-agreed escalation triggers; they should be surfaced to leadership on the reporting cadence, not hidden or auto-extended.

</details>

**Q15.** A company mitigates ransomware down to residual 8, then also buys cyber-insurance for the leftover financial exposure. How should this be represented, and what is the principle?
- A. It's invalid; only one treatment is allowed per risk
- B. Record both — mitigation reduces likelihood/impact and transfer covers residual financial loss; treatments can be layered
- C. Record only the insurance, since it's the last action taken
- D. Record it as avoidance, since backups avoid downtime

<details><summary>Answer</summary>

**B.** A single risk can carry layered treatments: mitigate to lower the exposure, then transfer the remaining financial impact. Both belong in the register entry.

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
