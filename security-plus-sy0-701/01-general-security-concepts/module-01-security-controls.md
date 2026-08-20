# Security Controls 🛡️

> **What you'll learn:** how to label any security control two ways — by its **category** (Technical, Managerial, Operational, Physical) and by its **type** (Preventive, Deterrent, Detective, Corrective, Compensating, Directive). This is the single most-tested skill in SY0-701 Objective 1.1.
> **Prerequisites:** the earlier modules; basic computer literacy.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| General Security Concepts (Domain 1.0) | 1.1 | Module 01 — Security Controls | Foundation |

---

> 📺 **Watch — Professor Messer (free, official SY0-701 video):** [![Watch on YouTube](https://img.shields.io/badge/%E2%96%B6_Watch_on_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/security-controls-sy0-701/) **[Security Controls — 1.1](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/security-controls-sy0-701/)**

---

## 1. In Plain English 🗣️

A **security control** is anything you put in place to lower risk. That's it.

Some controls stop bad things from happening. Some notice when they happen. Some clean up afterward. A lock, a "don't share your password" rule, a firewall, a backup, a camera, a warning sign, a guard — each of these is a security control.

> 🔑 **In simple terms:** a security control is any lock, rule, gadget, or guard whose job is to keep you safer.

Think about protecting your house. You have a **lock** (stops intruders), a **"Beware of Dog" sign** (scares them off), a **doorbell camera** (records who showed up), and **insurance** (pays to fix the loss if they still get in). They're all "security," but they do different jobs. One prevents, one scares, one detects, one recovers. They also come in different forms — a physical lock is nothing like a written house rule, which is nothing like a tech gadget.

> 🖼️ *Suggested image: a simple house with four labeled callouts — lock ("prevent"), sign ("deter"), camera ("detect"), insurance ("recover").*

Security+ takes that everyday intuition and asks two simple questions about every control:

- **What FORM is it?** → its **category**. Is it technology, a management decision, a daily human task, or a physical object?
- **What JOB does it do?** → its **type**. Does it prevent, deter, detect, correct, compensate, or direct?

> 🔑 **Key idea:** Every control has **exactly one category AND exactly one type**. On the exam you get handed a control ("a firewall," "a security guard," "a data backup") and asked to drop it into this two-question grid. Nail the grid and you've nailed a big chunk of Objective 1.1.

Why care as a beginner? Because "layered security" (defense in depth) only works when your controls cover *all* the jobs. A company with ten preventive controls and zero detective controls will get breached and never even notice. Learning categories and types is how you spot those gaps.

---

## 2. Core Concepts 📚

There are two separate labeling systems. Learn each one on its own first, then combine them. Here's the whole thing as a mind map — the left branch is FORM, the right branch is JOB.

```mermaid
mindmap
  root((Security Control))
    Category - FORM
      Technical
      Managerial
      Operational
      Physical
    Type - JOB
      Preventive
      Deterrent
      Detective
      Corrective
      Compensating
      Directive
```

The takeaway: **category and type are two different questions, and every control answers both.**

### The four control CATEGORIES (the FORM a control takes)

CompTIA defines **four** categories. This answers one question: *what kind of thing is this?* Read each short description, then use the table to lock them in.

#### Technical controls
A control that a **computer or software** enforces automatically, without a human stepping in. (Older books call these *logical* controls.) If it lives in a system, an appliance, or code, it's technical.

> 🔑 **In simple terms:** the security a *machine* handles for you.

*Examples:* firewalls, antivirus/EDR, encryption, access control lists (ACLs), intrusion prevention systems (IPS), multifactor authentication (MFA), password rules the system enforces.

#### Managerial controls
A control that comes from **management planning and decisions** — the "paperwork and rules" layer that leadership sets. (Also called *administrative* controls.) These *govern* security rather than doing it hands-on.

> 🔑 **In simple terms:** the boss writing the house rules.

*Examples:* security policies, risk assessments, designing a security-awareness *program*, background-check requirements, vendor/third-party risk management, change-management approval processes.

#### Operational controls
A control that **people carry out** as part of day-to-day work. If a person performs it as a routine, it's usually operational.

> 🔑 **In simple terms:** the staff actually *doing* the chores the boss set.

*Examples:* running security-awareness *training sessions*, the SOC team handling an incident, admins doing configuration management, guard patrols and log reviews, media disposal, staff setting up user accounts.

> 💡 **Tip:** Managerial vs. Operational trips up beginners. Quick test: **Managerial = the decision, written down by management** ("we *require* annual training"). **Operational = the humans *doing* the routine** ("staff *deliver* the training / review the logs"). Both involve people. Managerial decides; operational does.

#### Physical controls
A control you can **physically touch** that protects the real world — buildings, hardware, and people's safety.

> 🔑 **In simple terms:** if it works in real physical space, it's physical.

*Examples:* fences, door locks, badge readers, security guards, bollards, mantraps/access-control vestibules, CCTV cameras, lighting, and warning signs.

Here are all four side by side. The "beginner cue" column is the phrase to whisper to yourself on exam day.

| Category | Nature | Beginner cue | Examples |
|----------|--------|--------------|----------|
| **Technical** | Enforced by tech/software | "A computer enforces it" | Firewall, encryption, MFA, ACL, antivirus |
| **Managerial** | Management/planning/oversight | "It's a decision or policy" | Security policy, risk assessment, background-check rule |
| **Operational** | Done by people day-to-day | "A person performs it routinely" | Training delivery, log review, guard patrols, IR handling |
| **Physical** | Tangible, real-world | "You can touch it" | Fence, lock, guard, CCTV, bollard, sign |

**One thing to remember:** technology enforces, management decides, people do, and you can touch it.

### The six control TYPES (the JOB a control does)

CompTIA defines **six** types. This answers a different question: *when and how does this control act?* A handy way to think about it is **before → during → after** an incident.

#### Preventive
**Stops** an incident before it happens — it blocks the action. Like a locked door. *Examples:* firewall rules, encryption, MFA, door locks, ACLs.

#### Deterrent
**Discourages** an attacker from even trying. It doesn't physically block anything; it changes the attacker's *mind* by making the attempt look risky or not worth it. Like a "Beware of Dog" sign. *Examples:* warning sign, warning banner on login, visible CCTV, legal splash-screen notice, imposing fences.

> 🔑 **Key idea:** Preventive vs. Deterrent = *block vs. discourage*. A lock **prevents** entry (physically stops you). A warning sign **deters** (makes you think twice, but doesn't actually stop you).

#### Detective
**Notices and records** that something happened. It doesn't stop the event; it tells you about it. Like a camera recording the break-in. *Examples:* IDS (intrusion *detection* system), reviewing CCTV footage, log monitoring/SIEM alerts, motion sensors, audit trails.

#### Corrective
**Fixes or reverses** the damage *after* an incident and gets you back to normal. Like restoring your files from a backup. *Examples:* restoring from backup, patching the hole that got exploited, re-imaging an infected machine, an IPS that kills a malicious session.

#### Compensating
A **backup plan** — an alternative control you use when the ideal control isn't possible right now. It "compensates" for the gap and gives similar protection. Like putting extra locks on a window that can't take an alarm sensor. *Examples:* a legacy app can't do MFA, so you hide it behind a jump host and lock down network access; or you add extra monitoring because you can't patch a system yet.

#### Directive
**Tells people** the correct thing to do — it points them toward the right action. Usually policy- or procedure-based. Like a sign telling staff which door to use. *Examples:* an acceptable-use policy, an "Authorized personnel only" sign, a procedure telling staff to report suspicious emails, compliance requirements.

Here they are together. Watch the "when" language in the second column — that timing is often the giveaway on tricky questions.

| Type | Job (when/how it acts) | Beginner cue | Examples |
|------|------------------------|--------------|----------|
| **Preventive** | Blocks it before it happens | "Stops it" | Firewall, lock, MFA, encryption, ACL |
| **Deterrent** | Discourages the attempt | "Scares/warns off" | Warning sign, visible camera, login banner |
| **Detective** | Notices & records it | "Catches it in the act / after" | IDS, CCTV review, logs/SIEM, motion sensor |
| **Corrective** | Fixes/reverses damage after | "Cleans up & restores" | Backup restore, patch, re-image, IPS session kill |
| **Compensating** | Alternative when primary won't work | "Plan B that fills the gap" | Jump host instead of MFA, extra monitoring |
| **Directive** | Instructs the correct behavior | "Tells you what to do" | AUP, procedure, "Authorized personnel only" |

**One thing to remember:** deter and prevent act *before*, detective catches it *during*, corrective cleans up *after*. Directive sets expectations up front, and compensating is the fallback that can slot in any time.

> 📝 **Exam tip:** SY0-701 wants **four categories** and **six types**. If you only remember five types (the old CISSP set), you'll miss **Directive** — it's newer to this exam and heavily tested. Memorize all six.

### How categories and TYPES combine

The two labels are **independent**. A control has **one category** (its form) *and* **one type** (its job). Together they make a 4 × 6 grid, and the exam loves to place controls in it. A few worked examples:

- A **firewall** is **Technical** (it's software/hardware) **+ Preventive** (it blocks traffic).
- A **CCTV camera** whose footage you *review* is **Physical + Detective**. But a **visible** CCTV camera whose whole point is to *scare* attackers is **Physical + Deterrent**. Same device, different type depending on why it's there.
- A **backup** is **Technical + Corrective** (it restores after loss).
- A **security policy** is **Managerial + Directive** (management sets it; it directs behavior).

So: pick the box on the FORM axis and the box on the JOB axis, and you've classified the control.

> ⚠️ **Warning:** The **same object can be a different type depending on how it's used.** This is the classic trap. CCTV = detective (you review recordings) *or* deterrent (its visible presence scares people off). Read the question's *intent* carefully.

---

## 3. How It Works (Step by Step) ⚙️

Classifying a control is a two-question routine. Think of it like sorting mail: first you check what kind of package it is (the form), then where it goes (the job). Do it in this order every time:

1. **Read the control and its stated purpose.** The purpose (the *why*) usually decides the type, so don't skip it.
2. **Ask "what FORM is it?" → pick the CATEGORY.**
   - A computer/software enforces it? → **Technical**
   - A management plan, policy, or risk decision? → **Managerial**
   - A routine people perform? → **Operational**
   - A tangible, real-world thing? → **Physical**
3. **Ask "what JOB does it do, and WHEN?" → pick the TYPE.**
   - Blocks it *before* → **Preventive**
   - Discourages the attempt → **Deterrent**
   - Notices/records it → **Detective**
   - Fixes/restores *after* → **Corrective**
   - A backup plan because the ideal control isn't possible → **Compensating**
   - Tells people the correct behavior → **Directive**
4. **Write it as `Category + Type`.** Every control gets exactly one of each.
5. **Sanity-check with intent.** If the answer depends on *how it's used* (like a camera), re-read the scenario's purpose and pick accordingly.

The decision tree below walks that exact routine — form first, then job:

```mermaid
flowchart TD
    A["A control to classify"] --> B{"What FORM is it?"}
    B -->|"Tech/software enforces it"| T["Category: Technical"]
    B -->|"Management plan/policy/risk"| M["Category: Managerial"]
    B -->|"People do it routinely"| O["Category: Operational"]
    B -->|"Tangible / physical space"| P["Category: Physical"]
    T --> C{"What JOB does it do?"}
    M --> C
    O --> C
    P --> C
    C -->|"Blocks before"| PV["Type: Preventive"]
    C -->|"Discourages attempt"| DT["Type: Deterrent"]
    C -->|"Notices/records"| DE["Type: Detective"]
    C -->|"Fixes/restores after"| CO["Type: Corrective"]
    C -->|"Alternative fills a gap"| CM["Type: Compensating"]
    C -->|"Instructs behavior"| DI["Type: Directive"]
    PV --> Z["Answer = Category + Type"]
    DT --> Z
    DE --> Z
    CO --> Z
    CM --> Z
    DI --> Z
```

The **timeline view** below sorts the action-oriented types by *when* they act. Deter and prevent try to stop the incident before it starts, detective catches it as it unfolds, corrective cleans up afterward, and compensating sits off to the side because it can slot in whenever the ideal control isn't available:

```mermaid
timeline
    title When each control type acts on the incident timeline
    Before : Directive - instruct behavior : Deterrent - discourage : Preventive - block
    During : Detective - notice & record
    After  : Corrective - fix & restore
    Any time : Compensating - alternative when the ideal control cannot be used
```

Left to right: you set expectations and try to stop trouble, then you catch what slips through, then you recover — and a compensating control fills any gap along the way.

---

## 4. Real-World Examples 🌍

**Example 1 — A retail store's front door.** The store has a **badge-reader lock** on the stockroom (**Physical + Preventive** — it physically blocks entry), a **"Smile, you're on camera" decal** (**Physical + Deterrent** — it scares off shoplifters), and **CCTV footage the manager reviews nightly** (**Physical + Detective** — it records what happened). Same physical space, three different types working together. That's defense in depth in one storefront.

**Example 2 — Recovering from ransomware.** A company gets hit by ransomware.

- The **firewall** (**Technical + Preventive**) couldn't stop it because a user clicked a phishing link.
- The **SIEM** flagged the strange file encryption (**Technical + Detective**).
- The team **restored systems from offline backups** (**Technical + Corrective**) and **patched the vulnerability** (**Technical + Corrective**).
- Afterward, management updated the **policy to require quarterly phishing training** (**Managerial + Directive**), and the SOC now **runs the training and reviews click-rates** (**Operational** execution — a mix of directive and detective work).

One incident touches every category and multiple types.

The sequence below tells that same ransomware story as an exchange between the attacker and the defenders — watch each control take its turn:

```mermaid
sequenceDiagram
    participant A as Attacker
    participant FW as Firewall (Preventive)
    participant U as User
    participant SIEM as SIEM (Detective)
    participant Ops as SOC / Backups (Corrective)
    A->>FW: Send phishing / probe
    FW-->>A: Blocks direct attack
    A->>U: Phishing email slips through
    U->>A: Clicks link, malware runs
    A->>SIEM: Mass file encryption begins
    SIEM-->>Ops: Alert: unusual encryption!
    Ops->>Ops: Restore from backup + patch hole
    Note over U,Ops: Management then mandates training (Directive)
```

**Example 3 — The compensating control.** A hospital runs a 15-year-old medical device that **can't do encryption or MFA** — the ideal preventive controls are simply impossible. So they isolate it on a **dedicated, tightly firewalled network segment with heavy monitoring**. That isolation-plus-monitoring package is a **Compensating** control: it's not the preferred fix, but it lowers the risk by a comparable amount until the device is replaced. Auditors accept documented compensating controls exactly like this.

---

## 5. Tools of the Trade 🧰

For a topic about *classifying* controls, the "tools" aren't commands — they're the **frameworks and reference documents** that define and organize controls. You won't type anything, but you need to know these names for the exam. Think of them as the industry's official rulebooks.

### NIST SP 800-53 — the master control catalog
The U.S. government's definitive catalog of security and privacy controls, sorted into *families* (for example, Access Control, Audit and Accountability, Incident Response). It's where the idea of standardized, classifiable controls is most fully worked out.
```text
Example control-family identifiers from NIST SP 800-53:
  AC  -> Access Control
  AU  -> Audit and Accountability
  IR  -> Incident Response
  CM  -> Configuration Management
  PE  -> Physical and Environmental Protection
```
Each family groups controls by function — a real-world mirror of the categories and types you're learning.

### NIST Cybersecurity Framework (CSF) — the lifecycle lens
Organizes security work into functions: **Identify, Protect, Detect, Respond, Recover** (CSF 2.0 adds **Govern**). You can map these straight onto the control types: *Protect* ≈ preventive, *Detect* ≈ detective, *Respond/Recover* ≈ corrective, *Govern* ≈ directive/managerial.
```text
CSF functions  ->  control-type intuition
  Govern   -> managerial / directive
  Protect  -> preventive
  Detect   -> detective
  Respond  -> corrective (contain/handle)
  Recover  -> corrective (restore)
```

### CIS Controls — a prioritized starter checklist
A ranked, practical list of safeguards (Implementation Groups IG1–IG3) that smaller teams adopt first. It's a real-world example of controls being picked and layered by priority instead of all at once.

> 💡 **Tip:** You don't need to memorize every SP 800-53 control. For SY0-701 you *do* need to recognize NIST SP 800-53 as "the control catalog," the CSF functions, and the CIS Controls by name.

---

## 6. Hands-On / Practice 🧪

*No lab needed — this is a pen-and-paper classification drill, which is exactly what the exam tests.* For each control, name its **category** and **type**, then check against the solution. Cover the answers and try first!

**Classify these:**

1. A **firewall** filtering inbound traffic.
2. A uniformed **security guard** at the lobby desk.
3. A written **acceptable-use policy (AUP)** all staff must sign.
4. A nightly **data backup** job.
5. A **"Beware of Dog / Authorized Personnel Only" warning sign** at a fence.
6. A **CCTV camera** whose recordings the SOC reviews after an alarm.
7. **MFA** required at login.
8. A quarterly **risk assessment** commissioned by management.
9. **Isolating** a legacy server on a locked-down VLAN because it can't run antivirus.
10. The IT team **re-imaging** an infected laptop.

**Solutions:**

| # | Control | Category | Type | Why |
|---|---------|----------|------|-----|
| 1 | Firewall | Technical | Preventive | Software/appliance that *blocks* traffic |
| 2 | Security guard | Physical | Deterrent* | A tangible presence that *discourages* (also detective/preventive by intent) |
| 3 | Acceptable-use policy | Managerial | Directive | Management-set; *tells* staff the correct behavior |
| 4 | Data backup | Technical | Corrective | Technology that *restores* after loss |
| 5 | Warning sign | Physical | Deterrent | Tangible; *discourages* the attempt |
| 6 | CCTV (reviewed) | Physical | Detective | Tangible; *records/reveals* what happened |
| 7 | MFA | Technical | Preventive | System-enforced; *blocks* unauthorized login |
| 8 | Risk assessment | Managerial | Detective | Management oversight that *identifies* risk |
| 9 | VLAN isolation for a legacy box | Technical | Compensating | Backup plan *filling the gap* where AV isn't possible |
| 10 | Re-imaging a laptop | Operational | Corrective | People performing a *restore* routine |

> ⚠️ **Warning (item 2):** A security guard is a favorite trick question. A guard can be **deterrent** (visible presence discourages), **preventive** (physically stops entry), *or* **detective** (spots and reports intruders), depending on what the scenario stresses. Always classify by the **stated purpose**. The *category* is never in doubt: **Physical**.

> 📝 **Exam tip:** If two type answers seem right, pick the one matching the control's *main stated intent*. And remember a control can land in different categories depending on *who or what* enforces it — "training" delivered by staff is **operational**, while the *requirement* to train is **managerial**.

---

## 7. Pitfalls & Best Practices ⚠️

**Common mistakes**
- **Confusing category with type.** They're independent labels. "Preventive" is not a category; "Technical" is not a type. Always give one of each.
- **Forgetting Directive.** SY0-701 has **six** types. People coming from older material list only five and miss directive.
- **Managerial vs. Operational mix-ups.** The *policy/decision* is managerial; the *human doing the routine* is operational.
- **Assuming a device has only one type.** CCTV and guards depend on context (deterrent vs. detective vs. preventive). Read the intent.
- **Calling everything "preventive."** Detective and corrective controls matter too — a plan that's all-preventive has no way to catch or recover from what slips through.
- **Mislabeling compensating controls.** A compensating control isn't just "any extra control." It's specifically a *backup plan* used *because the ideal/required control can't be put in place*, and it should give comparable protection.

**Best practices**
- **Layer across types** (defense in depth): pair preventive with detective *and* corrective, so you can block, notice, and recover.
- **Cover all four categories.** Great technical controls won't save you if managerial policy and physical security are weak.
- **Document compensating controls** with the reason the primary control isn't feasible and the leftover risk — auditors require this.
- **Match controls to real risks** from a risk assessment; don't buy tools just to have them.
- **Re-check classifications when usage changes.** A camera that goes from "reviewed after the fact" to "watched live to stop intruders" changes type.

---

## 8. Key Terms 🔑

| Term | Definition |
|------|------------|
| **Security control** | Any safeguard or countermeasure put in place to reduce risk. |
| **Control category** | The *form* a control takes: Technical, Managerial, Operational, or Physical. |
| **Control type** | The *job* a control does: Preventive, Deterrent, Detective, Corrective, Compensating, or Directive. |
| **Technical control** | Enforced by technology/software (a.k.a. logical). e.g., firewall, encryption, MFA. |
| **Managerial control** | Management planning, policy, and oversight (a.k.a. administrative). e.g., risk assessment, security policy. |
| **Operational control** | Security tasks people perform day-to-day. e.g., training delivery, log review, IR handling. |
| **Physical control** | Tangible protection of facilities, hardware, and people. e.g., locks, fences, guards, CCTV. |
| **Preventive control** | Blocks an incident before it occurs. |
| **Deterrent control** | Discourages an attacker from attempting. |
| **Detective control** | Identifies and records an incident. |
| **Corrective control** | Fixes or reverses damage and restores operation after an incident. |
| **Compensating control** | A backup safeguard used when the primary/required control isn't feasible. |
| **Directive control** | Tells people the correct behavior (often policy-based). |
| **Defense in depth** | Layering multiple controls across categories and types so no single failure is catastrophic. |
| **MFA (Multifactor Authentication)** | Requiring two or more independent authentication factors; a technical, preventive control. |
| **IDS/IPS** | Intrusion Detection System (detective) / Intrusion Prevention System (can act corrective/preventive) — technical controls. |
| **AUP (Acceptable Use Policy)** | A document defining permitted use of systems; a managerial, directive control. |
| **SIEM (Security Information and Event Management)** | Collects and correlates logs/alerts; a technical, detective control. |
| **NIST SP 800-53** | The U.S. federal catalog of security and privacy controls, grouped into families. |

---

## 9. Summary & Takeaways ✅

- Every security control has **exactly one category** (its form) and **exactly one type** (its job) — label it on both.
- The **four categories** are **Technical, Managerial, Operational, Physical**. Cues: *tech enforces / management decides / people do / you can touch*.
- The **six types** are **Preventive, Deterrent, Detective, Corrective, Compensating, Directive**. Don't forget **Directive** — it's the one beginners miss.
- Handy timeline: **deter & prevent (before) → detect (during) → correct (after)**, with **compensating** as the fallback when the ideal control can't be used and **directive** setting the expected behavior.
- The **same object can be a different type** depending on intent (CCTV/guard = deterrent vs. detective vs. preventive) — classify by the scenario's stated purpose.
- **Compensating** = a *backup* control chosen *because the required one isn't feasible*, giving comparable protection; always document it.
- Strong programs **layer across all categories and multiple types** — that's defense in depth.

**Further reading:** CompTIA Security+ SY0-701 Exam Objectives (Objective 1.1); NIST SP 800-53 Rev. 5 (Security and Privacy Controls); NIST Cybersecurity Framework 2.0 (Govern/Identify/Protect/Detect/Respond/Recover); CIS Controls v8.

> 📝 **Exam tip:** When a question hands you a control, silently answer two questions in order — "what form?" (category), then "what job, and when?" (type) — and let the control's *stated intent* break any tie. That one habit earns you most of the control-classification points on the SY0-701.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** How many control categories and control types does CompTIA define for SY0-701?

- A. Six categories and four types
- B. Four categories and six types
- C. Five categories and five types
- D. Four categories and four types

<details><summary>Answer</summary>

**B.** CompTIA defines four categories (Technical, Managerial, Operational, Physical) and six types (Preventive, Deterrent, Detective, Corrective, Compensating, Directive).

</details>

**Q2.** Which control category is also known by the older term "logical"?

- A. Managerial
- B. Physical
- C. Technical
- D. Operational

<details><summary>Answer</summary>

**C.** Technical controls, enforced by tech/software, were historically called logical controls. Managerial's older name is "administrative."

</details>

**Q3.** A "Beware of Dog" warning sign is an example of which control type?

- A. Preventive
- B. Deterrent
- C. Detective
- D. Corrective

<details><summary>Answer</summary>

**B.** A warning sign discourages the attempt without physically blocking anything, which is the definition of a deterrent.

</details>

**Q4.** According to the notes, which control type is the one beginners coming from older material most often forget?

- A. Compensating
- B. Corrective
- C. Directive
- D. Deterrent

<details><summary>Answer</summary>

**C.** Directive is newer to this exam and heavily tested; people who remember only the old five-type set miss it.

</details>

**Q5.** What is a compensating control?

- A. Any extra control added on top of existing ones
- B. A control that reverses damage after an incident
- C. A backup safeguard used when the primary/required control isn't feasible
- D. A control that instructs the correct behavior

<details><summary>Answer</summary>

**C.** A compensating control is specifically a backup plan used because the ideal/required control can't be put in place, giving comparable protection.

</details>

### 🟡 Medium

**Q6.** What is the key difference between a preventive and a deterrent control?

- A. Preventive acts after an incident; deterrent acts before
- B. Preventive physically blocks the action; deterrent discourages the attempt
- C. Preventive is always technical; deterrent is always physical
- D. Preventive records events; deterrent reverses them

<details><summary>Answer</summary>

**B.** A lock prevents (physically stops) entry, while a warning sign deters (makes you think twice but doesn't actually block).

</details>

**Q7.** A company *requires* annual security-awareness training in a written policy, and staff members *deliver* that training. How are these two things categorized?

- A. Both are operational
- B. Both are managerial
- C. The requirement is operational; the delivery is managerial
- D. The requirement is managerial; the delivery is operational

<details><summary>Answer</summary>

**D.** Managerial is the decision written down by management (the requirement); operational is the humans doing the routine (the delivery).

</details>

**Q8.** In the NIST Cybersecurity Framework, the *Detect* function maps most closely to which control type?

- A. Preventive
- B. Detective
- C. Corrective
- D. Directive

<details><summary>Answer</summary>

**B.** The notes map CSF functions to control-type intuition: Protect ≈ preventive, Detect ≈ detective, Respond/Recover ≈ corrective.

</details>

**Q9.** Why does the module say a CCTV camera can be either detective or deterrent?

- A. Because cameras change category depending on who installed them
- B. Because the same object's type depends on its stated intent/how it's used
- C. Because cameras are both physical and technical at once
- D. Because recorded footage is detective but live footage is corrective

<details><summary>Answer</summary>

**B.** A camera whose footage you review is detective; a visible camera meant to scare attackers is deterrent — same device, different type by intent.

</details>

**Q10.** What is NIST SP 800-53 described as in the module?

- A. The Zero Trust architecture standard
- B. A prioritized starter checklist with Implementation Groups
- C. The U.S. federal catalog of security and privacy controls grouped into families
- D. The lifecycle framework of Identify/Protect/Detect/Respond/Recover

<details><summary>Answer</summary>

**C.** SP 800-53 is the master control catalog sorted into families (AC, AU, IR, etc.). The lifecycle functions describe the CSF, and the prioritized checklist is CIS Controls.

</details>

### 🔴 Difficult

**Q11.** A hospital runs a 15-year-old medical device that cannot support encryption or MFA, so the team isolates it on a tightly firewalled, heavily monitored segment. How is the isolation-plus-monitoring package best classified?

- A. Technical + Preventive
- B. Technical + Compensating
- C. Physical + Detective
- D. Managerial + Directive

<details><summary>Answer</summary>

**B.** The ideal preventive controls are impossible, so this alternative fills the gap with comparable protection — a compensating control, enforced by technology.

</details>

**Q12.** An organization has invested heavily in firewalls, MFA, and encryption but has no logging, SIEM, or camera review. Which weakness does the module warn this creates?

- A. Too many managerial controls and not enough physical ones
- B. An all-preventive posture that can't catch or recover from what slips through
- C. A compensating-control gap that auditors will reject
- D. A directive-control gap that leaves staff without guidance

<details><summary>Answer</summary>

**B.** The notes warn that a program with all preventive controls and zero detective controls will get breached and never notice — detective and corrective controls matter too.

</details>

**Q13.** In the ransomware example, the team restores systems from offline backups and patches the exploited vulnerability. How are both of these actions classified?

- A. Technical + Detective
- B. Technical + Preventive
- C. Technical + Corrective
- D. Operational + Directive

<details><summary>Answer</summary>

**C.** Both restoring from backup and patching the hole fix/reverse damage after the incident, making them corrective controls enforced by technology.

</details>

**Q14.** A security guard is described in a scenario as being posted to "spot and report intruders to the SOC." Given this stated purpose, how should you classify the guard?

- A. Physical + Deterrent
- B. Physical + Detective
- C. Managerial + Detective
- D. Operational + Corrective

<details><summary>Answer</summary>

**B.** The category for a guard is always Physical; because the stated purpose is spotting and reporting, the type here is Detective (not deterrent or preventive).

</details>

**Q15.** A camera that was previously "reviewed after the fact" is switched to being "watched live so staff can stop intruders in real time." What does the module say you should do?

- A. Nothing — a camera is permanently detective
- B. Re-classify it, because its type changes when its usage changes
- C. Change its category from physical to technical
- D. Treat it as a compensating control now

<details><summary>Answer</summary>

**B.** The module's best practice is to re-check classifications when usage changes; live-watching to stop intruders shifts the camera toward a preventive/deterrent role.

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
