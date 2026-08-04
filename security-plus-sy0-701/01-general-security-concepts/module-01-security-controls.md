# Security Controls 🛡️

> **What you'll learn:** how to classify any security control by its **category** (Technical, Managerial, Operational, Physical) and its **type** (Preventive, Deterrent, Detective, Corrective, Compensating, Directive) — the single most-tested skill in SY0-701 Objective 1.1.
> **Prerequisites:** the earlier modules; basic computer literacy.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| General Security Concepts (Domain 1.0) | 1.1 | Module 01 — Security Controls | Foundation |

---

> 📺 **Watch — top videos on this topic:** [![YouTube](https://img.shields.io/badge/▶_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/results?search_query=Security%2B+SY0-701+1.1+security+controls) [Search "Security+ SY0-701 1.1 security controls" on YouTube](https://www.youtube.com/results?search_query=Security%2B+SY0-701+1.1+security+controls) · free canonical course: **[Professor Messer's SY0-701 Training Course](https://www.youtube.com/results?search_query=Professor+Messer+SY0-701)**

---

## 1. In Plain English 🗣️

A **security control** is simply *anything you put in place to reduce risk* — to stop bad things from happening, notice them when they do, or clean up afterward. That's it. A lock on a door, a company policy that says "don't share your password," a firewall, a backup, a security camera, a warning sign, a security guard — every one of these is a security control.

Think about protecting your house. You have a **lock** (stops intruders), a **"Beware of Dog" sign** (scares them off before they try), a **doorbell camera** (records who came), and **insurance** (fixes the loss if they still get in). Notice that these do *different jobs* even though they're all "security." Some prevent, some scare, some detect, some recover. And they come in different *forms* — a physical lock versus a written house-rule versus a technology gadget.

Security+ takes exactly this everyday intuition and gives it two labels for every control:
- **What FORM does it take?** → its **category** (is it technology, a management decision, a day-to-day practice, or a physical object?).
- **What JOB does it do?** → its **type** (does it prevent, deter, detect, correct, compensate, or direct?).

> 🔑 **Key idea:** Every control has **exactly one category AND exactly one type**. On the exam you will be handed a control ("a firewall," "a security guard," "a data backup") and asked to slot it into this two-axis grid. Master the grid and you've mastered a large chunk of Objective 1.1.

Why should a beginner care? Because "layered security" (defense in depth) only works when your controls cover *all* the jobs. A company with ten preventive controls and zero detective controls will get breached and never even know. Learning the categories and types is how you spot those gaps.

---

## 2. Core Concepts 📚

There are two independent classification systems. Learn them separately first, then combine them.

### The four control CATEGORIES (the FORM a control takes)

CompTIA defines **four** categories. This answers: *what kind of thing is this control?*

#### Technical controls
Controls implemented using **technology** — hardware or software that enforces security automatically. Also historically called *logical* controls. If it's configured in a system, an appliance, or code, it's technical.
*Examples:* firewalls, antivirus/EDR, encryption, access control lists (ACLs), intrusion prevention systems (IPS), multifactor authentication (MFA), password complexity enforced by the system.

#### Managerial controls
Controls that involve **management planning, oversight, and risk decisions** — the "paperwork and process" layer set by leadership. Also called *administrative* controls. These are about *governing* security rather than doing it directly.
*Examples:* security policies, risk assessments, security awareness *program* design, background-check requirements, vendor/third-party risk management, change-management approval processes.

#### Operational controls
Controls **carried out by people** as part of day-to-day operations — the human activities and procedures that run the security program. If a person performs it as a routine, it's usually operational.
*Examples:* security awareness *training sessions*, incident-response handling by the SOC team, configuration management performed by admins, guard patrols and log reviews, media disposal procedures, user account provisioning done by staff.

> 💡 **Tip:** Managerial vs. Operational trips up beginners. A quick heuristic: **Managerial = the decision/plan written down by management** ("we *require* annual training"). **Operational = the humans *doing* the routine** ("staff *deliver* the training / review the logs"). Both involve people/process; managerial is the governance, operational is the execution.

#### Physical controls
Controls you can **physically touch** that protect the tangible world — buildings, hardware, and people's safety.
*Examples:* fences, door locks, badge readers, security guards, bollards, mantraps/access-control vestibules, CCTV cameras, lighting, and warning signs.

| Category | Nature | Beginner cue | Examples |
|----------|--------|--------------|----------|
| **Technical** | Enforced by tech/software | "A computer enforces it" | Firewall, encryption, MFA, ACL, antivirus |
| **Managerial** | Management/planning/oversight | "It's a decision or policy" | Security policy, risk assessment, background-check rule |
| **Operational** | Done by people day-to-day | "A person performs it routinely" | Training delivery, log review, guard patrols, IR handling |
| **Physical** | Tangible, real-world | "You can touch it / it protects the physical space" | Fence, lock, guard, CCTV, bollard, sign |

### The six control TYPES (the JOB a control does)

CompTIA defines **six** types. This answers: *when in the timeline of an incident, and how, does this control act?* A useful mental timeline: **before → during → after** an incident.

#### Preventive
**Stops** an incident from happening in the first place — blocks the action. *Examples:* firewall rules, encryption, MFA, door locks, ACLs.

#### Deterrent
**Discourages** an attacker from trying — it doesn't physically block, it changes their *decision* by raising perceived risk or effort. *Examples:* "Beware of Dog" sign, warning banner on login, visible CCTV, splash-screen legal notice, fences that look imposing.

> 🔑 **Key idea:** Preventive vs. Deterrent = *block vs. discourage*. A lock **prevents** entry (physically stops you). A warning sign **deters** (makes you think twice, but doesn't physically stop anyone).

#### Detective
**Detects and records** that something happened — it doesn't stop it, it tells you about it. *Examples:* IDS (intrusion *detection* system), CCTV footage review, log monitoring/SIEM alerts, motion sensors, audit trails.

#### Corrective
**Fixes or reverses** the damage *after* an incident, restoring normal operation. *Examples:* restoring from backup, applying a patch to close the exploited hole, re-imaging an infected machine, an IPS that terminates a malicious session.

#### Compensating
An **alternative** control used when the primary/ideal control isn't feasible right now — it "compensates" for the gap and provides similar protection. *Examples:* a legacy app can't do MFA, so you place it behind a jump host and restrict network access; or you add extra monitoring because you can't yet patch a system.

#### Directive
**Directs, instructs, or mandates** the correct behavior — it points people toward the right action. Often policy- or procedure-driven. *Examples:* an acceptable-use policy, a sign that says "Authorized personnel only," a procedure telling staff to escalate suspicious emails, compliance requirements.

| Type | Job (when/how it acts) | Beginner cue | Examples |
|------|------------------------|--------------|----------|
| **Preventive** | Blocks it before it happens | "Stops it" | Firewall, lock, MFA, encryption, ACL |
| **Deterrent** | Discourages the attempt | "Scares/warns off" | Warning sign, visible camera, login banner |
| **Detective** | Notices & records it | "Catches it in the act / after" | IDS, CCTV review, logs/SIEM, motion sensor |
| **Corrective** | Fixes/reverses damage after | "Cleans up & restores" | Backup restore, patch, re-image, IPS session kill |
| **Compensating** | Alternative when primary won't work | "Plan B that fills the gap" | Jump host instead of MFA, extra monitoring |
| **Directive** | Instructs the correct behavior | "Tells you what to do" | AUP, procedure, "Authorized personnel only" |

> 📝 **Exam tip:** SY0-701 expects **four categories** and **six types**. If you only remember five types (the old CISSP set), you'll miss **Directive** — it's new-ish to this exam and heavily tested. Memorize all six.

### How categories and TYPES combine

The two axes are **independent**. A single control has **one category** (its form) *and* **one type** (its job). This produces a 4 × 6 matrix, and the exam loves to place controls in it.

- A **firewall** is **Technical** (it's software/hardware) **+ Preventive** (it blocks traffic).
- A **CCTV camera** you *review footage from* is **Physical + Detective**. But a **visible** CCTV camera whose *purpose is to scare attackers* is **Physical + Deterrent**. Same device, different type depending on intent!
- A **backup** is **Technical + Corrective** (it restores after loss).
- A **security policy** is **Managerial + Directive** (management sets it; it directs behavior).

> ⚠️ **Warning:** The **same physical object can map to different types depending on how it's used**. This is the classic trap. CCTV = detective (you review recordings) *or* deterrent (its visible presence discourages). Read the question's *intent* carefully.

---

## 3. How It Works (Step by Step) ⚙️

Classifying a control is a two-question decision procedure. Do it in this order every time:

1. **Read the control and its stated purpose.** The purpose (the *why*) usually decides the type, so don't skip it.
2. **Ask "what FORM is it?" → pick the CATEGORY.**
   - Enforced by technology/software? → **Technical**
   - A management plan, policy, or risk decision? → **Managerial**
   - A routine performed by people? → **Operational**
   - A tangible, real-world thing? → **Physical**
3. **Ask "what JOB does it do, and WHEN?" → pick the TYPE.**
   - Blocks it *before* → **Preventive**
   - Discourages the attempt → **Deterrent**
   - Notices/records it → **Detective**
   - Fixes/restores *after* → **Corrective**
   - Alternative because the ideal control isn't feasible → **Compensating**
   - Instructs the correct behavior → **Directive**
4. **Write it as `Category + Type`.** Every control gets exactly one of each.
5. **Sanity-check with intent.** If the answer depends on *how it's used* (e.g., a camera), re-read the scenario's purpose and choose accordingly.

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

The **timeline view** helps distinguish the four action-oriented types:

```mermaid
flowchart LR
    subgraph Before["Before the incident"]
        D1["Deterrent: discourage"]
        P1["Preventive: block"]
        DR["Directive: instruct behavior"]
    end
    subgraph During["During the incident"]
        DET["Detective: notice & record"]
    end
    subgraph After["After the incident"]
        COR["Corrective: fix & restore"]
    end
    Before --> During --> After
    CMP["Compensating: alternative, any time the ideal control can't be used"]
```

---

## 4. Real-World Examples 🌍

**Example 1 — A retail company's front door.** The store has a **badge-reader lock** on the stockroom (**Physical + Preventive** — physically blocks entry), a **"Smile, you're on camera" decal** (**Physical + Deterrent** — discourages shoplifters), and **CCTV footage the manager reviews nightly** (**Physical + Detective** — records and reveals what happened). Same physical space, three different types working together — that's defense in depth.

**Example 2 — Recovering from ransomware.** An organization is hit by ransomware. The attack got in despite the **firewall** (**Technical + Preventive**) because a user clicked a phishing link. The **SIEM** flagged unusual file encryption (**Technical + Detective**). The team **restored systems from offline backups** (**Technical + Corrective**) and later **patched the vulnerability** (**Technical + Corrective**). Afterward, management updated the **security-awareness policy requiring quarterly phishing training** (**Managerial + Directive**), and the SOC now **runs the training sessions and reviews click-rates** (**Operational + Detective/Directive execution**). Notice how one incident touches every category and multiple types.

**Example 3 — The compensating control.** A hospital runs a 15-year-old medical device that **cannot support encryption or MFA** — the ideal preventive controls are impossible. Instead they isolate it on a **dedicated, tightly firewalled network segment with heavy monitoring**. That isolation-plus-monitoring package is a **Compensating** control: it isn't the preferred fix, but it provides comparable risk reduction until the device is replaced. Auditors accept documented compensating controls exactly like this.

---

## 5. Tools of the Trade 🧰

For a governance/classification topic, the "tools" are the **frameworks, catalogs, and reference documents** that define and organize controls. You won't run a command, but you must know these names for the exam.

### NIST SP 800-53 — the master control catalog
The U.S. government's definitive catalog of security and privacy controls, organized into *families* (e.g., Access Control, Audit and Accountability, Incident Response). It's where the idea of standardized, classifiable controls is most fully developed.
```text
Example control-family identifiers from NIST SP 800-53:
  AC  -> Access Control
  AU  -> Audit and Accountability
  IR  -> Incident Response
  CM  -> Configuration Management
  PE  -> Physical and Environmental Protection
```
Each family groups controls by function — a real-world mirror of the categories/types you're learning.

### NIST Cybersecurity Framework (CSF) — the lifecycle lens
Organizes security activity into functions: **Identify, Protect, Detect, Respond, Recover** (CSF 2.0 adds **Govern**). Map this to types: *Protect* ≈ preventive, *Detect* ≈ detective, *Respond/Recover* ≈ corrective, *Govern* ≈ directive/managerial.
```text
CSF functions  ->  control-type intuition
  Govern   -> managerial / directive
  Protect  -> preventive
  Detect   -> detective
  Respond  -> corrective (contain/handle)
  Recover  -> corrective (restore)
```

### CIS Controls — a prioritized starter checklist
A ranked, practical set of safeguards (Implementation Groups IG1–IG3) that smaller teams adopt first. Useful as a real-world example of controls being selected and layered.

> 💡 **Tip:** You don't need to memorize every SP 800-53 control. For SY0-701 you *do* need to recognize NIST 800-53 as "the control catalog," the CSF functions, and the CIS Controls by name.

---

## 6. Hands-On / Practice 🧪

*No lab setup needed — this is a pen-and-paper classification drill, the exact skill the exam tests.* For each control, name its **category** and **type**, then check against the solution. Cover the answers and try first!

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
| 3 | Acceptable-use policy | Managerial | Directive | Management-set; *instructs* correct behavior |
| 4 | Data backup | Technical | Corrective | Technology that *restores* after loss |
| 5 | Warning sign | Physical | Deterrent | Tangible; *discourages* the attempt |
| 6 | CCTV (reviewed) | Physical | Detective | Tangible; *records/reveals* what happened |
| 7 | MFA | Technical | Preventive | System-enforced; *blocks* unauthorized login |
| 8 | Risk assessment | Managerial | Detective | Management oversight that *identifies* risk (governance activity) |
| 9 | VLAN isolation for a legacy box | Technical | Compensating | Alternative *filling the gap* where AV isn't possible |
| 10 | Re-imaging a laptop | Operational | Corrective | People performing a *restore* routine |

> ⚠️ **Warning (item 2):** A security guard is a favorite trick question because a guard can be **deterrent** (visible presence discourages), **preventive** (physically stops entry), *or* **detective** (spots and reports intruders) depending on the scenario's emphasis. Always classify by the **stated purpose** in the question. Its *category* is unambiguous: **Physical**.

> 📝 **Exam tip:** If two type answers seem right, choose the one matching the control's *primary stated intent*. And remember a control can appear under different categories depending on *who/what* enforces it — "training" delivered by staff is **operational**, while the *requirement* to train is **managerial**.

---

## 7. Pitfalls & Best Practices ⚠️

**Common mistakes**
- **Confusing category with type.** They are independent axes. "Preventive" is not a category; "Technical" is not a type. Always give one of each.
- **Forgetting Directive.** SY0-701 has **six** types. Beginners coming from older material list only five and miss directive.
- **Managerial vs. Operational mix-ups.** The *policy/decision* is managerial; the *human doing the routine* is operational.
- **Assuming a device has only one type.** CCTV and guards are context-dependent (deterrent vs. detective vs. preventive). Read the intent.
- **Calling everything "preventive."** Detective and corrective controls are essential; a plan that's all-preventive has no way to catch or recover from what slips through.
- **Mislabeling compensating controls.** A compensating control isn't just "any extra control" — it's specifically an *alternative* used *because the ideal/required control can't be implemented*, and it should give comparable protection.

**Best practices**
- **Layer across types** (defense in depth): pair preventive with detective *and* corrective so you can block, notice, and recover.
- **Cover all four categories.** Great technical controls won't save you if managerial policy and physical security are weak.
- **Document compensating controls** with the reason the primary control is infeasible and the residual risk — auditors require this.
- **Match controls to real risks** from a risk assessment; don't buy tools for their own sake.
- **Revisit classifications when usage changes.** A camera repurposed from "review after the fact" to "monitored live to stop intruders" shifts type.

---

## 8. Key Terms 🔑

**Security control** — any safeguard or countermeasure put in place to reduce risk.
**Control category** — the *form* a control takes: Technical, Managerial, Operational, or Physical.
**Control type** — the *job* a control does: Preventive, Deterrent, Detective, Corrective, Compensating, or Directive.
**Technical control** — enforced by technology/software (a.k.a. logical). e.g., firewall, encryption, MFA.
**Managerial control** — management planning, policy, and oversight (a.k.a. administrative). e.g., risk assessment, security policy.
**Operational control** — security tasks performed by people day-to-day. e.g., training delivery, log review, IR handling.
**Physical control** — tangible protection of facilities, hardware, and people. e.g., locks, fences, guards, CCTV.
**Preventive control** — blocks an incident before it occurs.
**Deterrent control** — discourages an attacker from attempting.
**Detective control** — identifies and records an incident.
**Corrective control** — fixes or reverses damage and restores operation after an incident.
**Compensating control** — an alternative safeguard used when the primary/required control is not feasible.
**Directive control** — instructs or mandates the correct behavior (often policy-based).
**Defense in depth** — layering multiple controls across categories and types so no single failure is catastrophic.
**MFA (Multifactor Authentication)** — requiring two or more independent authentication factors; a technical, preventive control.
**IDS/IPS** — Intrusion Detection System (detective) / Intrusion Prevention System (can act corrective/preventive) — technical controls.
**AUP (Acceptable Use Policy)** — a document defining permitted use of systems; a managerial, directive control.
**SIEM (Security Information and Event Management)** — collects and correlates logs/alerts; a technical, detective control.
**NIST SP 800-53** — the U.S. federal catalog of security and privacy controls, grouped into families.

---

## 9. Summary & Takeaways ✅

- Every security control has **exactly one category** (its form) and **exactly one type** (its job) — classify along both axes.
- The **four categories** are **Technical, Managerial, Operational, Physical**. Cue words: *tech enforces / management decides / people do / you can touch*.
- The **six types** are **Preventive, Deterrent, Detective, Corrective, Compensating, Directive**. Don't forget **Directive** — it's the one beginners miss.
- A useful timeline: **deter & prevent (before) → detect (during) → correct (after)**, with **compensating** as the fallback when the ideal control can't be used and **directive** setting the expected behavior.
- The **same object can be a different type** depending on intent (CCTV/guard = deterrent vs. detective vs. preventive) — classify by the scenario's stated purpose.
- **Compensating** = an *alternative* control chosen *because the required one is infeasible*, providing comparable protection; always document it.
- Strong programs **layer across all categories and multiple types** — defense in depth.

**Further reading:** CompTIA Security+ SY0-701 Exam Objectives (Objective 1.1); NIST SP 800-53 Rev. 5 (Security and Privacy Controls); NIST Cybersecurity Framework 2.0 (Govern/Identify/Protect/Detect/Respond/Recover); CIS Controls v8.

> 📝 **Exam tip:** When a question hands you a control, silently answer two questions in order — "what form?" (category) then "what job, and when?" (type) — and let the control's *stated intent* break any tie. That single habit will earn you most of the control-classification points on the SY0-701.
