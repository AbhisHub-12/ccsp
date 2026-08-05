# Risk Management Process 🎯

> **What you'll learn:** how organizations find, measure, prioritize, and decide what to do about risk — including the money math (SLE, ARO, ALE) that turns "scary" into a budget decision.
> **Prerequisites:** the earlier modules; basic computer literacy.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Security Program Management & Oversight (Domain 5.0) | 5.2 | Module 02 — Risk Management Process | Capstone |

---

> 📺 **Watch — Professor Messer's free SY0-701 videos for objective 5.2** [![Watch on YouTube](https://img.shields.io/badge/%E2%96%B6_Watch_on_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/risk-management-sy0-701/)
>
> - [Risk Management — 5.2](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/risk-management-sy0-701/)
> - [Risk Analysis — 5.2](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/risk-analysis-sy0-701/)
> - [Risk Management Strategies — 5.2](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/risk-management-strategies-sy0-701/)
> - [Business Impact Analysis — 5.2](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/business-impact-analysis-sy0-701/)

---

## 1. In Plain English 🗣️

Imagine you own a small bakery. A hundred things *could* go wrong. The oven could break. A pipe could burst. An employee could slip on a wet floor. Someone could steal the day's cash. The town could flood.

You can't defend against all of them equally. You have limited money and limited time. So you sit down and ask three questions about each threat: *How likely is it? How bad would it be? What's the smartest, cheapest thing I can do about it?* That is the whole discipline of **risk management** in one breath.

In security, a **risk** is the chance that something bad (a *threat*) exploits a weakness (a *vulnerability*) and causes harm (an *impact*). Risk management is the ongoing, organized job of listing those risks, sizing them up, and deciding — deliberately, on paper — how to handle each one.

> 🔑 **Key idea:** You can never eliminate all risk. The goal is not zero risk. It's *informed decisions* about which risks to reduce, which to shift to someone else, which to dodge entirely, and which to simply live with.

Why should a beginner care? Because security teams have finite budgets, and executives don't fund "fear" — they fund numbers. Risk management is how you translate "hackers are scary" into "this specific risk costs us an expected \$40,000 a year, and a \$10,000 control cuts it in half." That's a conversation a CFO will actually have with you.

> 🖼️ *Suggested image: a simple 2×2 risk matrix (likelihood on one axis, impact on the other) with a bakery oven fire in the high/high corner and a paper-jam in the low/low corner.*

---

## 2. Core Concepts 📚

> 📺 **Watch this topic —** [Risk Management (Professor Messer 5.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/risk-management-sy0-701/)

Risk management is a lifecycle, not a one-time chore. You **identify** risks, **assess** and **analyze** them, record them in a **register**, decide how to **treat** them based on your **appetite** and **tolerance**, then **report** and repeat. Think of it like a restaurant health inspection that never really ends. Let's define every piece, one plain step at a time.

### Risk Identification

**Risk identification** is the first step: systematically discovering what could go wrong. You gather inputs from vulnerability scans, threat intelligence, audits, asset inventories, past incidents, and staff interviews. The output is a raw list — no scoring yet, just "these are the things that could hurt us."

> 💡 **Tip:** You cannot manage a risk you never wrote down. At this stage, completeness beats precision. Cast a wide net first; sharpen the numbers later.

### Risk Assessment (and its cadences)

A **risk assessment** is the structured evaluation of identified risks — how likely each is, and how much damage it could do. Assessments differ mainly in *when and how often* they run. The table below lays out the four cadences the exam expects.

| Type | When it runs | Example |
|------|--------------|---------|
| **Ad hoc** | Triggered by an event, on demand | A new critical CVE drops, so you assess your exposure today |
| **One-time** | A single, bounded evaluation | Assessing risk before a one-off cloud migration |
| **Recurring** | On a fixed schedule | An annual or quarterly enterprise risk review |
| **Continuous** | Always on, automated | Real-time scanning and dashboards that re-score risk as conditions change |

In plain terms: **ad hoc** is "something just happened, look now," while **continuous** is "a smoke detector that's always sniffing the air." The two middle rows sit between those extremes.

> 📝 **Exam tip:** Know these four cadences by name. "Continuous" implies automation and real-time updates; "ad hoc" implies event-driven and unscheduled.

### Risk Analysis

> 📺 **Watch this topic —** [Risk Analysis (Professor Messer 5.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/risk-analysis-sy0-701/)

**Risk analysis** is the "how big is it?" math. There are two flavors, and they answer the same question in different currencies.

- **Qualitative analysis** uses descriptive, relative ratings — High/Medium/Low, or a color-coded heat map (red/amber/green). It's fast, intuitive, and admittedly subjective. Great for triaging quickly when you don't have hard numbers.
- **Quantitative analysis** uses hard dollar figures and probabilities. It's objective and comparable, but data-hungry and slow.

Most organizations blend both: qualitative to triage fast, quantitative for the risks that actually reach the budget meeting.

The quantitative model rests on a small set of terms. Read them top to bottom — each one feeds the next, like a recipe.

| Term | Meaning | Notes |
|------|---------|-------|
| **Asset Value (AV)** | What the asset is worth (in \$) | Starting point for the math |
| **Exposure Factor (EF)** | % of the asset's value lost in one incident | A decimal, e.g. 0.5 = 50% |
| **Single Loss Expectancy (SLE)** | \$ lost from **one** occurrence | `SLE = AV × EF` |
| **Annualized Rate of Occurrence (ARO)** | How many times per **year** you expect it | 0.1 = once per decade; 2 = twice a year |
| **Annualized Loss Expectancy (ALE)** | Expected \$ loss **per year** | `ALE = SLE × ARO` |
| **Probability / Likelihood** | The chance the event happens in a period | Feeds the ARO / qualitative rating |
| **Impact** | The severity of harm if it happens | The consequence side of risk |

> 🔑 **Key idea:** Risk is a two-axis idea — **likelihood × impact**. ARO captures likelihood over a year, SLE captures impact in dollars, and ALE multiplies them into a single yearly number.

### Risk Register

A **risk register** (sometimes "risk log") is the master document — usually a spreadsheet or a GRC tool — that records every identified risk and its details. Picture it as the bakery's single notebook where every "what could go wrong" gets a line. Typical columns include the risk description, likelihood, impact, current score, treatment decision, status, and three items worth calling out:

- **Risk owner** — the named person accountable for that specific risk. Not necessarily who fixes it, but who owns the decision and the outcome.
- **Key Risk Indicators (KRIs)** — measurable metrics that act as early-warning signals a risk is growing (e.g. "number of unpatched critical systems" or "failed login attempts per hour"). When a KRI crosses a line, you act.
- **Risk threshold** — the predefined level at which a risk demands escalation or action. Below the threshold you monitor; above it you must respond.

Think of a KRI as the bakery's smoke detector and the threshold as the volume at which it starts screaming.

### Risk Tolerance vs. Risk Appetite

These two are easy to confuse and heavily tested. The table separates the strategic idea from the tactical one.

| Concept | Scope | Plain-English version |
|---------|-------|-----------------------|
| **Risk appetite** | Strategic, broad | How hungry for risk are we *overall*, to chase our goals? Set by leadership. |
| **Risk tolerance** | Tactical, specific | How much wobble around *this one* risk can we stomach before it's unacceptable? |

Risk appetite comes in three postures leadership can adopt:

| Appetite posture | Attitude | Behavior |
|------------------|----------|----------|
| **Expansionary** | Aggressive, growth-seeking | Willing to accept more risk for faster growth / new markets |
| **Conservative** | Cautious, protective | Minimizes risk; prefers proven, safe options |
| **Neutral** | Balanced | Accepts moderate risk; middle of the road |

> 💡 **Tip:** Memory hook — **Appetite** = the *strategic* "how hungry for risk are we overall." **Tolerance** = the *tactical* "how much of *this* risk can we actually stomach."

### Risk Management Strategies (Treatment)

> 📺 **Watch this topic —** [Risk Management Strategies (Professor Messer 5.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/risk-management-strategies-sy0-701/)

Once a risk is sized, you choose *one* primary way to treat it. There are exactly four options, and every treatment on the exam maps to one of them.

| Strategy | What you do | Example |
|----------|-------------|---------|
| **Mitigate** | Reduce likelihood or impact with controls | Patch the server, add a firewall rule, encrypt the data |
| **Transfer** | Shift the financial burden to a third party | Buy cyber-insurance; outsource to a vendor with an SLA |
| **Avoid** | Eliminate the risk by not doing the activity | Cancel a risky feature; retire a vulnerable legacy app |
| **Accept** | Consciously take no further action and live with it | Cost of the control exceeds the expected loss |

The shortcut: **mitigate** = fix it, **transfer** = let someone else pay, **avoid** = don't do it, **accept** = live with it on purpose.

**Accept** has two documented sub-forms you must know:
- **Exemption** — a formally granted, *ongoing* pass from a requirement (e.g. a system permanently allowed to skip a policy because a compensating control exists).
- **Exception** — a *temporary*, time-bound deviation from policy, usually with a plan and deadline to become compliant again.

> ⚠️ **Warning:** Acceptance is a *decision*, not neglect. It must be documented, signed by the risk owner, and revisited. "We forgot" is not risk acceptance.

### Risk Reporting

**Risk reporting** communicates the state of risk to stakeholders — dashboards and KRI trends for operational teams, and concise summaries for executives and the board. Good reporting ties risk to business impact and money, not jargon, so leaders can make funding decisions.

### Business Impact Analysis (BIA)

> 📺 **Watch this topic —** [Business Impact Analysis (Professor Messer 5.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/business-impact-analysis-sy0-701/)

A **Business Impact Analysis** identifies the organization's critical processes and quantifies the effect of a disruption — how much downtime and data loss you can survive. It produces four core metrics. Read them as four separate stopwatches, each timing a different thing.

| Metric | Question it answers | Meaning |
|--------|--------------------|---------|
| **RTO** (Recovery Time Objective) | *How fast must we be back up?* | Max tolerable downtime before serious harm |
| **RPO** (Recovery Point Objective) | *How much data can we afford to lose?* | Max tolerable data loss, measured in time (drives backup frequency) |
| **MTTR** (Mean Time To Repair) | *How long does a fix actually take?* | Average time to repair a failed component |
| **MTBF** (Mean Time Between Failures) | *How often does it break?* | Average uptime between failures (reliability) |

The thing to remember: **RTO and RPO are goals you set**, while **MTTR and MTBF are facts you measure** about how your equipment actually behaves.

> 📝 **Exam tip:** Don't mix up **RTO** (time to *recover*) with **RPO** (acceptable *data loss*). An RPO of 1 hour means you back up at least hourly. Also note **MTTR = repair** vs **MTBF = between failures** (reliability).

---

## 3. How It Works (Step by Step) ⚙️

The risk management process is a loop, not a one-shot task. You keep circling because the world keeps changing — new threats appear, old ones fade, and your KRIs quietly drift.

1. **Identify** — gather inputs (scans, threat intel, audits, asset inventory) and list every plausible risk.
2. **Assess** — for each risk, estimate likelihood and impact using the chosen cadence (ad hoc, one-time, recurring, or continuous).
3. **Analyze** — apply qualitative ratings and/or quantitative math (AV → EF → SLE → ARO → ALE) to size and rank risks.
4. **Record** — enter each risk in the **register** with a risk owner, KRIs, and a threshold.
5. **Evaluate against appetite/tolerance** — compare the risk score to what leadership is willing to accept.
6. **Treat** — pick mitigate, transfer, avoid, or accept (with exemption/exception where relevant).
7. **Report** — communicate residual risk and KRI trends to stakeholders.
8. **Monitor & repeat** — watch KRIs; when a threshold is crossed, loop back and reassess.

The flowchart below shows that loop, including the fork where a risk is either accepted (within tolerance) or actively treated (over tolerance).

```mermaid
flowchart TD
    A["Identify risks"] --> B["Assess (cadence: ad hoc / one-time / recurring / continuous)"]
    B --> C["Analyze (qualitative + quantitative: SLE, ARO, ALE)"]
    C --> D["Record in Risk Register (owner, KRIs, threshold)"]
    D --> E{"Score vs appetite / tolerance?"}
    E -->|Within tolerance| F["Accept (exemption / exception)"]
    E -->|Exceeds tolerance| G["Treat: Mitigate / Transfer / Avoid"]
    F --> H["Report to stakeholders"]
    G --> H
    H --> I["Monitor KRIs"]
    I -->|Threshold crossed| B
```

The four treatment choices in step 6 aren't one big list to memorize randomly — they split cleanly into "do something" versus "accept." This mindmap groups them so the shape sticks.

```mermaid
mindmap
  root((Risk treatment))
    Reduce or remove
      Mitigate
        Patch / firewall / encrypt
      Avoid
        Don't do the activity
      Transfer
        Cyber-insurance
        Vendor SLA
    Live with it
      Accept
        Exemption (ongoing)
        Exception (temporary)
```

Finally, here's the quantitative math as a single left-to-right chain. Each box multiplies into the next, ending in the one number a CFO cares about — dollars per year.

```mermaid
flowchart LR
    AV["Asset Value (AV)<br/>$"] --> SLE
    EF["Exposure Factor (EF)<br/>decimal %"] --> SLE["Single Loss Expectancy<br/>SLE = AV × EF"]
    SLE --> ALE["Annualized Loss Expectancy<br/>ALE = SLE × ARO"]
    ARO["Annualized Rate of<br/>Occurrence (ARO)"] --> ALE
    ALE --> DEC{"ALE > control cost?"}
    DEC -->|Yes| MIT["Mitigate — worth it"]
    DEC -->|No| ACC["Accept — control too pricey"]
```

> 🖼️ *Suggested image: a red/amber/green heat map grid (likelihood 1–5 across, impact 1–5 down) with a few sample risks plotted as dots.*

---

## 4. Real-World Examples 🌍

**Example 1 — Ransomware and the ALE conversation.** A mid-size hospital identifies ransomware as a top risk. Their servers (AV) are worth \$500,000. A successful attack encrypts half of them (EF = 0.5), so the SLE is \$250,000. Based on industry data and their past near-misses, they estimate one successful hit every four years (ARO = 0.25), giving an ALE of \$62,500/year. A \$30,000/year backup-and-EDR mitigation is an easy "yes" — it costs less than half the annual expected loss.

**Example 2 — RPO exposed by a real outage.** In many publicized cloud outages, companies discovered their *actual* recovery capability didn't match their stated RPO. A firm claiming a 15-minute RPO but backing up only nightly learned the hard way that a mid-afternoon failure meant losing a full day of transactions. The BIA metric was aspirational; the backup schedule never enforced it. Lesson: RPO must *drive* backup frequency, not just live in a document.

**Example 3 — Risk transfer via cyber-insurance.** After analysis, a retailer decides the residual risk of a data breach is too large to fully mitigate. They **transfer** part of it by buying cyber-liability insurance to cover breach-notification and legal costs — while still **mitigating** with technical controls. Treatments are often combined: transfer the money, mitigate the mechanism.

---

## 5. Tools of the Trade 🧰

Risk management is a governance discipline, so the "tools" are mostly **frameworks, formulas, and documents** rather than software you install.

**Key frameworks & standards.** These are the recognized playbooks; the exam wants you to recognize the NIST family and its friends.

| Framework | What it provides |
|-----------|-----------------|
| **NIST SP 800-30** | The canonical Guide for Conducting Risk Assessments |
| **NIST SP 800-37 (RMF)** | The Risk Management Framework lifecycle for systems |
| **NIST SP 800-39** | Managing information security risk org-wide |
| **ISO/IEC 27005** | International standard for information security risk management |
| **FAIR** | Factor Analysis of Information Risk — quantitative risk modeling |

**The core formulas — the thing to memorize:**

```text
SLE = AV × EF          # Single Loss Expectancy = Asset Value × Exposure Factor
ALE = SLE × ARO        # Annualized Loss Expectancy = SLE × Annualized Rate of Occurrence
ALE = AV × EF × ARO    # (same thing, expanded)
```

Reading the formulas: `EF` is a decimal fraction (50% → 0.5). `ARO` is a per-year count (once every 5 years → 0.2; twice a year → 2). The whole point is that `ALE` gives you a single **dollars-per-year** number you can compare directly against the annual cost of a control.

**A minimal risk-register skeleton** (as you'd build in a spreadsheet or GRC tool):

```text
| ID | Risk description        | Owner    | Likelihood | Impact | Score | KRI                        | Threshold | Treatment | Status  |
|----|-------------------------|----------|------------|--------|-------|----------------------------|-----------|-----------|---------|
| R1 | Ransomware on servers   | CISO     | Medium     | High   | 15    | # unpatched crit. systems  | > 5       | Mitigate  | Open    |
| R2 | Vendor data breach      | Vendor Mgr | Low      | High   | 10    | vendor SOC2 lapse          | any lapse | Transfer  | Monitor |
```

Each row is one risk. The `Score` is often likelihood × impact on a 1–25 grid, and the `Threshold` says when the KRI forces action.

---

## 6. Hands-On / Practice 🧪 — Capstone Risk Assessment Engagement

At capstone level, the deliverable isn't one command — it's a **methodology plus a worked assessment and a report skeleton**. Below is a scoped, fully worked SLE/ARO/ALE analysis you can reuse.

> 🛡️ **Scope note:** This is a paper/analytical exercise using synthetic figures — no systems are touched.

### Engagement methodology (scoping → evidence → deliverable)

1. **Scope** — define the boundary: which assets, business units, and time window. Here: the customer-database server for FY2026.
2. **Gather evidence** — asset valuation, historical incident data, and threat intel to justify EF and ARO.
3. **Analyze** — compute SLE, ARO, ALE per risk.
4. **Recommend** — compare ALE to control cost; recommend a treatment.
5. **Report** — deliver the register + executive summary.

### Fully worked SLE / ARO / ALE calculation

**Scenario:** A company owns a customer-database server.

- **Asset Value (AV):** the server + data is valued at **\$200,000**.
- **Threat:** a data-breach incident.
- **Exposure Factor (EF):** a single breach is estimated to damage/expose **25%** of the asset's value → **EF = 0.25**.
- **Annualized Rate of Occurrence (ARO):** based on 3 incidents observed across peers over the last 6 years, the estimate is **one breach every 2 years → ARO = 0.5**.

**Step 1 — Single Loss Expectancy (SLE):**
```text
SLE = AV × EF
SLE = $200,000 × 0.25
SLE = $50,000        # loss from ONE breach
```

**Step 2 — Annualized Loss Expectancy (ALE):**
```text
ALE = SLE × ARO
ALE = $50,000 × 0.5
ALE = $25,000        # expected loss PER YEAR
```

**Step 3 — Cost-justify a control (the decision):**
A proposed encryption-plus-DLP control costs **\$8,000/year** and is expected to cut the EF from 0.25 to 0.10.

```text
New SLE  = $200,000 × 0.10 = $20,000
New ALE  = $20,000 × 0.5   = $10,000/year
ALE saved = $25,000 - $10,000 = $15,000/year
Net benefit = $15,000 saved - $8,000 cost = +$7,000/year
```

**Verdict:** The control returns \$7,000/year net — **recommend: Mitigate.** If the control had cost \$20,000/year (more than the \$15,000 it saves), the rational choice would be **Accept** the residual risk.

> 💡 **Tip:** The universal rule: *spend on a control only up to (roughly) the ALE reduction it buys.* Paying more than the risk is worth is bad risk management.

### Practice problems (with solutions)

1. **Q:** A laptop fleet is worth \$300,000. Theft destroys 10% of value per incident; you expect 4 thefts/year. Find SLE and ALE.
   **A:** SLE = \$300,000 × 0.10 = **\$30,000**. ALE = \$30,000 × 4 = **\$120,000/year**.

2. **Q:** A flood would wipe out 80% of a \$1,000,000 data center and is expected once every 25 years. Find ALE.
   **A:** SLE = \$1,000,000 × 0.80 = \$800,000. ARO = 1/25 = 0.04. ALE = \$800,000 × 0.04 = **\$32,000/year**.

3. **Q:** Your ALE for a risk is \$50,000/year. Vendor A's control costs \$60,000/year and eliminates the risk; Vendor B's costs \$20,000/year and halves it. What do you do?
   **A:** Vendor A costs more than the entire risk — reject. Vendor B saves \$25,000/year (half of \$50k) for \$20,000 — **net +\$5,000/year, choose Vendor B.**

### Report skeleton (deliverable)

```text
1. Executive Summary        — top risks, total ALE, recommended spend
2. Scope & Methodology      — assets, timeframe, data sources
3. Risk Register            — full table (owner, KRI, threshold, treatment)
4. Quantitative Analysis    — SLE / ARO / ALE per key risk
5. Treatment Recommendations— mitigate/transfer/avoid/accept + cost-benefit
6. Residual Risk & Appetite — what's left vs. leadership's appetite/tolerance
7. Appendices               — assumptions, EF/ARO justifications
```

---

## 7. Pitfalls & Best Practices ⚠️

**Common mistakes**
- **Treating acceptance as neglect.** Accepting a risk without a signed, dated decision from the risk owner is just an unmanaged risk waiting to become an incident.
- **Fake precision in quantitative analysis.** A slick \$/year number built on a guessed ARO is still a guess. Document your assumptions and label estimates as estimates.
- **Confusing appetite with tolerance**, or **RTO with RPO**, or **MTTR with MTBF** — the classic exam traps.
- **A stale register.** A risk register that isn't reviewed on a cadence rots; new risks go unrecorded and closed risks linger.
- **No named owner.** "The security team" is not an owner. Accountability requires one person.
- **Spending more than the risk is worth** — buying a \$50k control to reduce a \$10k/year ALE.

**Best practices**
- Blend qualitative (to triage fast) and quantitative (to justify spend) analysis.
- Assign a single accountable **risk owner** to every register entry.
- Define **KRIs and thresholds** up front so escalation is automatic, not political.
- Prefer **continuous assessment** where automation allows; supplement with recurring formal reviews.
- Always compute the **cost-benefit** (ALE reduction vs. control cost) before recommending mitigation.
- Report risk to leadership in **business/dollar terms**, tied to appetite and tolerance.
- Combine strategies when sensible (e.g. mitigate the mechanism *and* transfer the residual financial risk via insurance).

---

## 8. Key Terms 🔑

| Term | Definition |
|------|------------|
| **Risk** | The likelihood that a threat exploits a vulnerability, times the impact. |
| **Risk identification** | Systematically discovering and listing potential risks. |
| **Risk assessment** | Structured evaluation of likelihood and impact; runs **ad hoc**, **one-time**, **recurring**, or **continuous**. |
| **Risk analysis** | Sizing risk, either **qualitative** (H/M/L) or **quantitative** (dollars/probabilities). |
| **AV (Asset Value)** | The monetary worth of an asset. |
| **EF (Exposure Factor)** | Percentage of asset value lost per incident (a decimal). |
| **SLE (Single Loss Expectancy)** | Dollars lost in one occurrence; `AV × EF`. |
| **ARO (Annualized Rate of Occurrence)** | Expected occurrences per year. |
| **ALE (Annualized Loss Expectancy)** | Expected dollars lost per year; `SLE × ARO`. |
| **Probability / Likelihood** | Chance an event occurs in a given period. |
| **Impact** | Severity of harm if the event occurs. |
| **Risk register** | Master log of all identified risks and their details. |
| **KRI (Key Risk Indicator)** | A metric that gives early warning a risk is rising. |
| **Risk owner** | The person accountable for a specific risk. |
| **Risk threshold** | The level at which a risk triggers escalation or action. |
| **Risk appetite** | Strategic amount of risk sought/accepted; **expansionary**, **conservative**, or **neutral**. |
| **Risk tolerance** | Tactical acceptable variance around a specific risk. |
| **Mitigate / Transfer / Avoid / Accept** | The four treatment strategies. |
| **Exemption** | A formal, ongoing pass from a requirement. |
| **Exception** | A temporary, time-bound deviation from policy. |
| **Risk reporting** | Communicating risk state to stakeholders. |
| **BIA (Business Impact Analysis)** | Quantifies the effect of disruptions on critical processes. |
| **RTO (Recovery Time Objective)** | Max tolerable downtime. |
| **RPO (Recovery Point Objective)** | Max tolerable data loss (in time). |
| **MTTR (Mean Time To Repair)** | Average time to fix a failed component. |
| **MTBF (Mean Time Between Failures)** | Average uptime between failures. |

---

## 9. Summary & Takeaways ✅

- Risk management is a repeating loop: **identify → assess → analyze → record → treat → report → monitor.**
- Risk = **likelihood × impact**; you never reach zero, you make *informed* decisions.
- Assessments run at four cadences: **ad hoc, one-time, recurring, continuous.**
- Analysis is **qualitative** (fast, relative) or **quantitative** (dollars): memorize **SLE = AV × EF** and **ALE = SLE × ARO**.
- The **risk register** holds every risk with a **risk owner**, **KRIs**, and a **threshold**.
- **Appetite** is strategic (expansionary/conservative/neutral); **tolerance** is tactical variance.
- Four treatments: **mitigate, transfer, avoid, accept** (accept via **exemption** or **exception**).
- A **BIA** yields **RTO, RPO, MTTR, MTBF** — the metrics that drive recovery planning.

**Further reading:** NIST SP 800-30 (Guide for Conducting Risk Assessments); NIST SP 800-37 (Risk Management Framework); NIST SP 800-39 (Managing Information Security Risk); ISO/IEC 27005; CompTIA Security+ SY0-701 Objective 5.2.

> 📝 **Exam tip:** If a question gives you AV, EF, and ARO, the path is always **AV × EF = SLE**, then **SLE × ARO = ALE**. Get the ALE and the "should we buy the control?" answer falls out: buy it only if it costs less than the ALE it removes.
