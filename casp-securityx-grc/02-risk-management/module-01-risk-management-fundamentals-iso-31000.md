# Risk Management Fundamentals & ISO 31000 🎯

> **What you'll learn:** the core vocabulary of risk, the formula risk = likelihood × impact, and how the ISO 31000 standard turns risk into a repeatable, governed process that rolls up into enterprise risk management.
> **Prerequisites:** the governance modules; basic security literacy.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Governance, Risk & Compliance (CAS-005 Domain 1.0) | 1.2 | Module 01 — Risk Management Fundamentals & ISO 31000 | Capstone |

---

> 📺 **Watch — top video on this topic:** [![YouTube](https://img.shields.io/badge/▶_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=wwLyjzw5CBE) [ISO 31000 The Risk Management Process Explained](https://www.youtube.com/watch?v=wwLyjzw5CBE)

---

## 1. In Plain English 🗣️

Imagine you own a small bakery. You keep your recipes, customer list, and daily cash in one back office. Somebody *could* break in and steal them. That "something bad might happen, and if it does it will cost me" feeling is **risk** — and every organization on earth lives with it.

Risk management is not about making risk disappear. You can't. Locking the door, buying insurance, and backing up your recipes all *reduce* risk, but a determined burglar or a flood could still hurt you. What risk management actually does is help you answer three practical questions, on purpose and in writing, instead of by gut feeling:

1. **What could go wrong, and how badly?** (identify and analyze)
2. **Which of those things do we care about enough to spend money on?** (evaluate and prioritize)
3. **What are we going to do about each one?** (treat, then keep watching)

**ISO 31000** is an international rulebook — think of it as a globally agreed recipe — for doing exactly that in a consistent way, whether you're a bakery, a bank, or a hospital. It doesn't tell you *which* risks to accept (that's your call). It tells you *how to have the conversation* so nothing important slips through the cracks.

Security risk (hackers, data breaches, ransomware) is just one flavor of business risk sitting alongside financial risk, legal risk, and safety risk. A mature company manages all of them together — that's **enterprise risk management**. This module gives you the shared language and the standard process that makes that possible.

> 🔗 Related Security+ intro: [Risk Management Process](../../security-plus-sy0-701/05-security-program-management-oversight/module-02-risk-management.md)

---

## 2. Core Concepts 📚

### The vocabulary of risk

Every risk conversation uses the same six building blocks. Get these exact and everything else clicks into place.

- **Asset** — anything of value you want to protect. Not just servers: data, people, reputation, a database of customers, a manufacturing line. If losing it would hurt, it's an asset.
- **Threat** — a *potential* cause of harm to an asset. A flood, a ransomware strain, a disgruntled employee, a power outage. A threat is a possibility, not an event that has happened yet.
- **Threat actor** — the *who* or *what* behind a deliberate threat. Examples: a cybercriminal gang, a nation-state group, a careless insider, a hacktivist. (Natural events like earthquakes are threats but have no threat actor.)
- **Vulnerability** — a *weakness* in an asset or its controls that a threat can exploit. An unpatched server, a weak password policy, an untrained employee, an unlocked door. Threats need vulnerabilities to cause harm.
- **Likelihood** — how *probable* it is that a threat will exploit a vulnerability, over some time window. Expressed as a percentage, a frequency ("once every 5 years"), or a qualitative band (Low/Medium/High).
- **Impact** — how *badly* it hurts if the event happens. Measured in money, downtime, records lost, lives, or reputational damage.

> 💡 **The chain:** a **threat actor** uses a **threat** to exploit a **vulnerability** in an **asset**, and the result — measured as **likelihood** and **impact** — is **risk**. No vulnerability, no exploitable path, so much lower risk.

### Risk = likelihood × impact

**Risk** is the effect of uncertainty on your objectives. In practice we estimate it as:

```
Risk = Likelihood × Impact
```

A cheap way to see why both factors matter:

| Scenario | Likelihood | Impact | Risk (product) |
|----------|-----------|--------|----------------|
| Coffee spill on a laptop | High | Low | Medium |
| Data-center fire | Low | Catastrophic | Medium–High |
| Ransomware on unpatched servers | High | Catastrophic | **Critical** |
| Meteor hits HQ | Negligible | Catastrophic | Low |

A high-impact event that almost never happens (meteor) can be a *lower* priority than a moderate-impact event that happens weekly. Multiplying the two stops you from over-spending on rare disasters while ignoring the death-by-a-thousand-cuts risks.

> ⚠️ This formula is a **prioritization heuristic**, not physics. Likelihood and impact are estimates. Good risk work makes those estimates as evidence-based and consistent as possible, then uses the score to *rank*, not to pretend the number is exact.

### ISO 31000 — principles, framework, and process

**ISO 31000:2018 "Risk management — Guidelines"** is the international standard for managing risk. Crucially, it is *guidance*, not a certifiable requirement — you can't get "ISO 31000 certified" the way you can with ISO/IEC 27001. It gives everyone a common structure built from three parts:

- **Principles** — *why* good risk management looks the way it does. ISO 31000 lists eight: risk management should be **integrated** into the organization, **structured and comprehensive**, **customized** to context, **inclusive** of stakeholders, **dynamic** (adapting as things change), based on the **best available information**, mindful of **human and cultural factors**, and set up for **continual improvement**. All of these serve one purpose the standard calls out: the *creation and protection of value*.
- **Framework** — *how* you embed risk management into the organization so it isn't a one-off project. The framework runs on **leadership and commitment** at its center, and cycles through **Integration → Design → Implementation → Evaluation → Improvement**. Think of the framework as the plumbing that makes the process happen everywhere, repeatedly.
- **Process** — *the actual steps* you apply to a specific risk (covered in detail in Section 3).

> 📌 Mnemonic: **Principles = why, Framework = how it lives in the org, Process = what you do to each risk.**

### Risk appetite vs risk tolerance vs risk capacity

These three sound similar and are constantly confused on exams. Anchor them to a single mental image: a person deciding how much of a spicy dish they'll eat.

- **Risk capacity** — the *maximum* risk you could absorb before you're seriously harmed — a hard, objective ceiling. (How much chili could you physically eat before you're actually ill? A fixed limit set by biology.) For a company, capacity is set by capital, liquidity, and legal survival limits.
- **Risk appetite** — the *broad, strategic* amount and type of risk you're *willing* to take to pursue your goals. A high-level statement set by the board/leadership. (How spicy do you *like* your food in general?) Example: "We accept moderate risk to enter new markets quickly, but near-zero risk to customer safety."
- **Risk tolerance** — the *specific, measurable* variation you'll accept for a *particular* risk before you must act. Tolerance operationalizes appetite into thresholds. (For *this one dish tonight*, you'll tolerate medium heat but not extra-hot.) Example: "System downtime tolerance is ≤ 4 hours/month; beyond that, escalate."

| Term | Scope | Who owns it | Nature |
|------|-------|-------------|--------|
| Risk capacity | Organization-wide hard limit | Board / finance | Objective ceiling you *can* bear |
| Risk appetite | Strategic, qualitative | Board / executives | How much you *want* to take |
| Risk tolerance | Per-risk, quantitative | Risk owners / management | Measurable threshold before action |

Rule of thumb: **appetite ≤ capacity** always (never willingly aim above what you can survive), and **tolerance sits inside appetite** as concrete numbers.

### Inherent vs residual vs current risk

Controls change the size of a risk, so we name the risk at different points:

- **Inherent risk** — the risk *before* any controls are applied. The raw, worst-case exposure. ("How bad is ransomware if we did nothing at all?")
- **Current risk** — the risk *right now*, given the controls you *actually* have in place today (which may be partial or imperfect).
- **Residual risk** — the risk that *remains after* your planned/implemented controls have done their job. This is what you either **accept**, or reduce further.

```
Inherent risk  −  effect of controls  =  Residual risk
```

You never reduce residual risk to zero — that would cost infinite money. You reduce it until it fits inside your **risk appetite/tolerance**, then a named person formally **accepts** the leftover. Accepting residual risk is a legitimate treatment, but it must be a *conscious, documented decision by someone with authority* — not something that happens by neglect.

### Enterprise risk management (ERM) and how security risk rolls up

**Enterprise risk management (ERM)** is the practice of managing *all* categories of risk across the whole organization in one coordinated view, rather than each department guarding its own turf. Categories typically include strategic, financial, operational, compliance/legal, and — the one you care about — **security/cyber** risk.

Security risk **rolls up** into ERM like this: a firewall misconfiguration is a technical finding → it's expressed as a security risk (likelihood × impact in business terms, e.g., "$2M breach exposure") → that lands in the **enterprise risk register** next to financial and legal risks → leadership compares them on the *same scale* and allocates budget accordingly. Translating "unpatched CVE" into "dollars and downtime the board understands" is one of the most valuable skills a security professional has. Common ERM reference frameworks are **COSO ERM** and **ISO 31000**; **NIST SP 800-39** describes the same tiered idea specifically for information-security risk (organization → mission/business → information system tiers).

### Risk governance and risk culture

- **Risk governance** — the *structure of accountability*: who sets appetite, who owns which risk, who approves acceptance, and how risk information flows up to the board. It answers "who is allowed to decide?" A common model is the **three lines**: (1) operational management who own and manage risk day-to-day, (2) risk/compliance functions who oversee, and (3) internal audit who independently assure.
- **Risk culture** — the *shared attitudes and behaviors* toward risk. In a healthy culture people report near-misses without fear, controls aren't bypassed "to hit the deadline," and leaders visibly act on risk information. Governance is the wiring; culture is whether people actually flip the switches. The best-written policy fails in a culture where risk-taking is quietly rewarded and reporting is punished.

### Risk vs issue — a crucial distinction

- A **risk** is something that *might* happen — it's in the future and has a *probability*. ("Our vendor *could* suffer an outage.")
- An **issue** is something that *has already* happened or is *certainly* going to — probability is effectively 100%. ("Our vendor *is* down right now.")

They're managed differently: risks go in a **risk register** and get treated proactively; issues go in an **issue/incident log** and get resolved reactively. When a risk *materializes*, it stops being a risk and becomes an issue. Mixing the two — treating a live incident as a "risk to monitor" — is a classic governance failure.

---

## 3. How It Works (Step by Step) ⚙️

The **ISO 31000 process** is the heart of the standard — the sequence you run for each risk. Two activities run *continuously alongside* every step, so we cover them first.

**Two always-on wrappers:**

- **Communication & consultation** — talk with stakeholders throughout, so estimates use real knowledge and decisions have buy-in.
- **Monitoring & review** — continuously check that controls still work and that the risk picture hasn't changed (new threats, new assets).

**The core steps, in order:**

1. **Establish the scope, context & criteria.** Decide *what* you're assessing (a system, a project, the whole company), understand the internal and external environment, and — critically — define your **risk criteria**: the scales for likelihood and impact, and the appetite/tolerance thresholds you'll judge against. Get this wrong and every later number is meaningless.

2. **Risk assessment**, which has three sub-steps:
   - **Risk identification** — find the risks. List assets, the threats and threat actors against them, and the vulnerabilities that connect them. Techniques: brainstorming, checklists, threat modeling, reviewing past incidents.
   - **Risk analysis** — estimate **likelihood** and **impact** for each identified risk, giving you **inherent** and **current** risk levels. Can be *qualitative* (Low/Med/High), *quantitative* (dollars, ALE), or *semi-quantitative* (1–5 scores).
   - **Risk evaluation** — compare each analyzed risk against your **risk criteria** and appetite to decide priority and whether it needs treatment. This is where risks get ranked and the "do we act?" line is drawn.

3. **Risk treatment.** For each risk you've decided to act on, choose one or more of the classic options — **Avoid** (stop doing the risky activity), **Reduce/Mitigate** (add controls to lower likelihood or impact), **Transfer/Share** (insurance, outsourcing, contracts), or **Accept** (consciously retain the residual risk). Implement controls, then re-estimate to get the **residual risk**, and confirm it fits inside appetite. If not, treat again.

4. **Record & report.** Document everything in the **risk register** and report up the governance chain so leadership has the current risk picture for decisions.

Then you loop back — monitoring feeds new information into the next cycle. Risk management is a *cycle*, never a one-time report that goes in a drawer.

```mermaid
flowchart TD
    A[Scope, Context & Criteria] --> B[Risk Identification]
    B --> C[Risk Analysis]
    C --> D[Risk Evaluation]
    D --> E{Within appetite?}
    E -- No --> F[Risk Treatment]
    F --> G[Residual Risk]
    G --> E
    E -- Yes --> H[Record & Report]
    H --> A

    subgraph AssessmentBlock [Risk Assessment]
        B
        C
        D
    end

    CC[Communication & Consultation]:::wrap -. throughout .- A
    MR[Monitoring & Review]:::wrap -. throughout .- H

    classDef wrap fill:#eef,stroke:#88a,stroke-dasharray: 5 3;
```

---

## 4. Real-World Examples 🌍

**1. Ransomware at a hospital.**
- *Asset:* patient records + imaging systems. *Threat:* ransomware. *Threat actor:* organized cybercrime group. *Vulnerability:* unpatched VPN appliance + no offline backups.
- *Analysis:* likelihood High (actively exploited), impact Catastrophic (care disrupted, lives at risk) → **inherent risk Critical**.
- *Treatment:* patch VPN and enforce MFA (reduce likelihood), add immutable offline backups (reduce impact), buy cyber insurance (transfer part of the financial impact). *Residual risk* drops to Medium, which sits inside the board's appetite for clinical-system risk, and the CISO formally accepts it.

**2. Risk vs issue in a cloud migration.**
A project team lists "the migration might overrun the budget" — that's a **risk** (future, probabilistic), tracked in the register. Three weeks later the cloud bill triples unexpectedly. Now it *has happened*: it's an **issue**, moved to the issue log and escalated for immediate action. Same topic, different management track.

**3. Appetite vs tolerance at a fintech.**
The board's **appetite** statement: "We accept elevated innovation risk but maintain very low tolerance for customer-fund loss and regulatory breach." Operationalized into **tolerances**: "Payment API availability ≥ 99.95%," "zero unremediated critical vulns older than 7 days." When a critical vuln hits day 6 it's within tolerance (monitor); at day 8 it breaches tolerance and *must* be escalated — no debate, because the threshold was set in advance.

**4. Security risk rolling up to ERM.**
The security team scores "third-party SaaS breach" at ~$5M exposure. In the enterprise risk register it sits beside "FX currency risk ($4M)" and "new-regulation compliance risk ($6M)." Because all three use the same dollar scale, the board can rationally decide to fund the compliance program *and* the vendor-security review this quarter, and defer the FX hedge.

---

## 5. Tools of the Trade 🧰

### ISO 31000:2018 (the standard itself)
*What it does:* the authoritative source of the principles, framework, and process. You buy it from ISO or a national body; it's a ~16-page guidance document (deliberately short and readable). Pair it with **IEC 31010** for a catalog of specific assessment *techniques* (bow-tie, FMEA, HAZOP, etc.).
*Usage snippet — mapping your program to the process:*
```
Context   -> "In-scope: customer-facing web platform, criteria = 1-5 L×I matrix"
Identify  -> "R-014: SQLi in checkout API (threat actor: cybercriminal)"
Analyze   -> "L=4, I=5  => inherent score 20 (Critical)"
Evaluate  -> "Above appetite (max acceptable = 8). Treat: YES"
Treat     -> "Parameterized queries + WAF => L=1, I=5 => residual 5 (Accept)"
```

### Risk register
*What it does:* the living spreadsheet or database that holds every identified risk with its scores, owner, treatment, and status. It's the single source of truth for the whole process.
*Usage snippet — a minimal register row:*
```csv
ID,Risk,Asset,Threat_Actor,Vuln,Likelihood,Impact,Inherent,Treatment,Residual,Owner,Status
R-014,SQLi in checkout,Checkout API,Cybercriminal,Unvalidated input,4,5,20,"Param queries + WAF",5,J.Doe (Eng Lead),Treated-Accepted
```

### ERM / GRC platforms
*What it does:* software (e.g., **ServiceNow IRM**, **Archer**, **LogicGate**, **OneTrust**) that turns the register into a workflow: automated scoring, control mapping, evidence collection, dashboards for the board, and links from technical findings up to enterprise risks.
*Usage snippet — how a finding flows in a GRC tool:*
```
Vuln scanner finding  ->  auto-creates risk item  ->  scored vs criteria
   ->  assigned to risk owner  ->  treatment task  ->  residual recalculated
   ->  aggregated into enterprise heatmap on the board dashboard
```

### Reference frameworks to cite alongside ISO 31000
- **NIST SP 800-39** — managing information-security risk across three tiers (organization, mission/business, system). Great for the *security* rollup into ERM.
- **COSO ERM** — the enterprise-risk framework favored in finance/audit circles; ties risk to strategy and performance.

---

## 6. Hands-On / Practice 🧪

**Goal (capstone):** draft a short **risk appetite statement**, then walk one real risk all the way through the ISO 31000 process to a documented residual-risk decision.

**Step 1 — Draft a risk appetite statement.** Fill this skeleton for a fictional online retailer, "ShopFast":
```
RISK APPETITE STATEMENT — ShopFast (draft, board-approved YYYY-MM-DD)

Strategic intent:  We pursue rapid growth in new markets and will accept
                   MODERATE strategic and operational risk to move fast.

Security & privacy: We have LOW appetite for customer-data compromise and
                    NEAR-ZERO appetite for payment-card data loss.

Availability:       We accept MODERATE availability risk on internal tools,
                    LOW risk on the customer storefront.

Compliance:         We have NEAR-ZERO appetite for regulatory breach (PCI DSS, GDPR).

--- Derived tolerances (measurable) ---
- Storefront availability: >= 99.9% monthly (breach => escalate to CTO)
- Critical vulns on internet-facing assets: remediate <= 7 days
- Customer PII records exposed: 0 tolerated
```

**Step 2 — Run one risk through the process.** Use this template and complete every field for the risk *"Ransomware encrypts the storefront database."*
```
CONTEXT / CRITERIA
  Scope: customer storefront + its database
  Scale: Likelihood 1-5, Impact 1-5, Score = L x I, Accept if <= 8

IDENTIFY
  Asset: __________   Threat: __________   Threat actor: __________
  Vulnerability: __________

ANALYZE (inherent)
  Likelihood (1-5): ___   Impact (1-5): ___   Inherent score: ___

EVALUATE
  Within appetite (<=8)?  ___   Treat? ___

TREAT
  Option(s) [Avoid/Reduce/Transfer/Accept]: __________
  Controls added: __________

RESIDUAL
  New Likelihood: ___  New Impact: ___  Residual score: ___
  Within appetite now? ___   Accepted by (name/role): __________   Date: ___
```

**Deliverable:** a one-page document containing (a) the appetite statement and (b) the completed risk row, ending with a named, dated acceptance of the residual risk.

*Self-check example answer (one valid solution):* Asset = storefront DB; Threat = ransomware; Actor = cybercrime group; Vuln = no offline backups + unpatched RDP. Inherent L=4, I=5 → 20 (over appetite, treat). Treatment = Reduce (immutable offline backups, patch/close RDP, EDR) + Transfer (cyber insurance). Residual L=2, I=4 → 8 (at appetite limit, accepted by CISO). Note the score is *at* the threshold — a good prompt to ask whether one more control is cheap enough to buy margin.

---

## 7. Pitfalls & Best Practices ⚠️

- **Pitfall: treating the register as a one-time report.** Risk changes daily. *Best practice:* schedule monitoring/review; date every entry; re-assess after any major change or incident.
- **Pitfall: confusing appetite, tolerance, and capacity.** *Best practice:* remember appetite = strategic *want*, tolerance = per-risk *number*, capacity = hard *ceiling*; and appetite must never exceed capacity.
- **Pitfall: scoring in a vacuum.** Two analysts give the same risk wildly different scores. *Best practice:* define explicit likelihood/impact scales *before* scoring, and calibrate as a group.
- **Pitfall: "accepting" risk by silence.** Residual risk left un-owned is not acceptance — it's negligence. *Best practice:* every accepted risk has a named owner, a rationale, and a review date.
- **Pitfall: chasing zero residual risk.** Infinite cost, impossible outcome, and it starves other risks of budget. *Best practice:* treat down to appetite, then stop and accept.
- **Pitfall: mixing risks and issues.** *Best practice:* the moment probability hits ~100%, move it to the incident/issue track and manage it reactively.
- **Pitfall: security risks stated in tech-speak.** Boards can't act on "CVE-2024-XXXX, CVSS 9.8." *Best practice:* translate to business impact (dollars, downtime, records, reputation) so it competes fairly in ERM.
- **Best practice: lead with culture.** Reward reporting near-misses; never punish the messenger. Governance structures only work if people actually surface risk.

---

## 8. Key Terms 🔑

| Term | Definition |
|------|------------|
| **Asset** | Anything of value worth protecting (data, systems, people, reputation). |
| **Threat** | A potential cause of harm to an asset. |
| **Threat actor** | The entity (person/group) behind a deliberate threat. |
| **Vulnerability** | A weakness a threat can exploit. |
| **Likelihood** | Probability that a threat exploits a vulnerability. |
| **Impact** | Magnitude of harm if the event occurs. |
| **Risk** | Effect of uncertainty on objectives; estimated as likelihood × impact. |
| **ISO 31000** | International guidance standard for risk management (principles, framework, process). |
| **Risk appetite** | Broad, strategic amount of risk an org is willing to take. |
| **Risk tolerance** | Measurable, per-risk threshold before action is required. |
| **Risk capacity** | Maximum risk an org can absorb before serious harm — a hard ceiling. |
| **Inherent risk** | Risk before any controls. |
| **Current risk** | Risk given the controls in place today. |
| **Residual risk** | Risk remaining after controls; what you accept or reduce further. |
| **ERM** | Enterprise risk management — managing all risk categories org-wide. |
| **Risk register** | Living record of all identified risks, scores, owners, and treatments. |
| **Risk governance** | The accountability structure: who decides, owns, and approves risk. |
| **Risk culture** | Shared attitudes and behaviors toward risk across the organization. |
| **Issue** | Something that has already happened (probability ~100%); managed reactively. |
| **Risk treatment** | Choosing to Avoid, Reduce, Transfer, or Accept a risk. |

---

## 9. Summary & Takeaways ✅

- Risk is built from **asset, threat, threat actor, vulnerability, likelihood, and impact**; a threat actor uses a threat to exploit a vulnerability in an asset, and the result is risk.
- **Risk = likelihood × impact** is a prioritization tool — it stops you over-spending on rare disasters and ignoring frequent moderate ones.
- **ISO 31000** = **principles** (why) + **framework** (how it lives in the org) + **process** (what you do to each risk); it's guidance, not a certification.
- **Appetite** (strategic want) sits inside **capacity** (hard ceiling); **tolerance** is the measurable per-risk number that operationalizes appetite.
- **Inherent − controls = residual**; you treat risk down to appetite, then a named owner consciously accepts the residual — you never reach zero.
- Security risk is one category that **rolls up into ERM**; translating tech findings into business impact lets the board compare it fairly against financial and legal risk.
- **Governance** is the wiring (who decides); **culture** is whether people flip the switch. Both are required.
- A **risk** *might* happen (register, proactive); an **issue** *has* happened (incident log, reactive). Never confuse the two.

**Further reading:**
- **ISO 31000:2018 — Risk management: Guidelines** (the standard) and its companion **IEC 31010** (assessment techniques).
- **NIST SP 800-39 — Managing Information Security Risk** (organization / mission / system tiers).
- **ISACA — Risk IT Framework** and CRISC review material for the governance and appetite/tolerance framing.
- **COSO — Enterprise Risk Management: Integrating with Strategy and Performance**.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy
**Q1.** Which formula best expresses how risk is commonly estimated?
- A. Risk = threat + vulnerability
- B. Risk = likelihood × impact
- C. Risk = asset − control
- D. Risk = appetite × tolerance

<details><summary>Answer</summary>

**B.** Risk is estimated as likelihood × impact — both how probable and how damaging.

</details>

**Q2.** A weakness in an asset that a threat can exploit is called a:
- A. Threat actor
- B. Impact
- C. Vulnerability
- D. Residual risk

<details><summary>Answer</summary>

**C.** A vulnerability is the exploitable weakness; the threat needs it to cause harm.

</details>

**Q3.** ISO 31000 is best described as:
- A. A certifiable security control catalog
- B. Guidance providing principles, a framework, and a process for risk management
- C. A law requiring breach notification
- D. A penetration-testing methodology

<details><summary>Answer</summary>

**B.** ISO 31000 is *guidance* (not certifiable) covering principles, framework, and process.

</details>

**Q4.** The risk that remains after controls have been applied is called:
- A. Inherent risk
- B. Residual risk
- C. Threat risk
- D. Capacity risk

<details><summary>Answer</summary>

**B.** Residual risk is what's left after treatment — what you accept or reduce further.

</details>

**Q5.** Something that has already happened (probability ~100%) and is managed reactively is a(n):
- A. Risk
- B. Threat
- C. Issue
- D. Vulnerability

<details><summary>Answer</summary>

**C.** An issue has occurred; a risk only *might* occur. Issues go to the incident log.

</details>

### 🟡 Medium
**Q6.** A board states: "We will accept moderate risk to expand quickly, but near-zero risk to customer safety." This statement is an example of:
- A. Risk tolerance
- B. Risk capacity
- C. Risk appetite
- D. Residual risk

<details><summary>Answer</summary>

**C.** A broad, strategic statement of how much/what type of risk the org wants to take is risk *appetite*. Tolerance would be a specific measurable threshold.

</details>

**Q7.** In the ISO 31000 process, which two activities run *continuously alongside* every step?
- A. Identification and analysis
- B. Communication & consultation, and monitoring & review
- C. Treatment and acceptance
- D. Scoping and reporting

<details><summary>Answer</summary>

**B.** Communication & consultation and monitoring & review wrap the entire process throughout.

</details>

**Q8.** Inherent risk differs from residual risk in that inherent risk is measured:
- A. After all controls are applied
- B. Before any controls are applied
- C. Only in dollar terms
- D. Only by the board

<details><summary>Answer</summary>

**B.** Inherent risk is the raw exposure *before* controls; residual is what remains *after* them.

</details>

**Q9.** Why does risk = likelihood × impact prevent misallocating budget?
- A. It guarantees an exact dollar figure for every risk
- B. It ranks a rare catastrophe below a frequent moderate loss when the product is smaller
- C. It removes the need for risk appetite
- D. It eliminates residual risk entirely

<details><summary>Answer</summary>

**B.** Multiplying both factors lets a frequent moderate risk outrank a rare catastrophic one, guiding spend to where expected harm is greatest.

</details>

**Q10.** A security team reports "CVE-2024-1234, CVSS 9.8" directly to the board with no business context. The main problem is:
- A. The CVE is not severe enough to report
- B. The risk isn't translated into business impact the board can compare against other risks
- C. CVSS scores cannot be used in risk management
- D. Boards should never see security risks

<details><summary>Answer</summary>

**B.** For security risk to roll up into ERM, it must be expressed in business terms (dollars, downtime, records) so it competes fairly with financial and legal risk.

</details>

### 🔴 Difficult
**Q11.** An organization's risk *capacity* is $10M in annual loss before insolvency. Leadership drafts an appetite statement targeting up to $14M of accepted risk to accelerate growth. What is the core governance flaw?
- A. Appetite is stated qualitatively
- B. Appetite exceeds capacity, so accepting it could threaten the org's survival
- C. Tolerance was not converted to appetite
- D. Residual risk was not calculated

<details><summary>Answer</summary>

**B.** Appetite must never exceed capacity. Willingly accepting more risk than you can survive is the flaw — capacity is a hard ceiling.

</details>

**Q12.** A risk "vendor outage may disrupt checkout" is on the register. This morning the vendor went down and checkout is failing. The correct action is to:
- A. Leave it on the risk register and lower its likelihood
- B. Reclassify it as an issue/incident and manage it reactively via the incident process
- C. Delete it because the risk was wrong
- D. Increase its impact score and keep monitoring

<details><summary>Answer</summary>

**B.** The risk has materialized (probability ~100%), so it becomes an issue/incident and moves to the reactive track — it's no longer a future probabilistic risk.

</details>

**Q13.** After treatment, a critical risk's residual score sits exactly *at* the appetite threshold, and adding one more inexpensive control would create comfortable margin. The best-practice decision is to:
- A. Automatically accept, since it's within appetite
- B. Reject the risk entirely and avoid the activity
- C. Consider the cheap control to buy margin, then document the acceptance decision with a named owner
- D. Escalate to the regulator

<details><summary>Answer</summary>

**C.** Being *at* the threshold is a prompt to weigh a cheap extra control; regardless, acceptance must be a conscious, documented decision with a named owner — not automatic.

</details>

**Q14.** Two analysts score the same ransomware risk as "12" and "20." The most effective structural fix is to:
- A. Average the two scores
- B. Let the more senior analyst decide
- C. Define explicit, shared likelihood/impact scales and calibrate scoring as a group before assessing
- D. Switch entirely to qualitative scoring

<details><summary>Answer</summary>

**C.** Divergence usually means undefined criteria. Establishing shared scales and calibrating together (set criteria in the Context step) makes scoring consistent.

</details>

**Q15.** A company has excellent risk governance on paper — clear owners, documented appetite, three-lines model — yet teams routinely bypass controls to hit deadlines and near-misses go unreported. This is primarily a failure of:
- A. Risk capacity
- B. Risk culture
- C. Risk transfer
- D. Inherent risk calculation

<details><summary>Answer</summary>

**B.** Governance is the wiring; culture determines whether people actually use it. Bypassed controls and unreported near-misses are a risk-*culture* failure.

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