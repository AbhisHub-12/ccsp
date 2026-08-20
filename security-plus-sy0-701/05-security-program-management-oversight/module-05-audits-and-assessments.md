# Audits and Assessments 🔍

> **What you'll learn:** how organizations *prove* their security actually works — through attestation, internal and external audits, and authorized penetration testing (including known/unknown/partially-known environments) plus the reconnaissance that kicks off a test.
> **Prerequisites:** the earlier modules; basic computer literacy.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Security Program Management & Oversight (Domain 5.0) | 5.5 | Module 05 — Audits and Assessments | Capstone |

---

> 📺 **Watch — Professor Messer's free SY0-701 videos for objective 5.5** [![Watch on YouTube](https://img.shields.io/badge/%E2%96%B6_Watch_on_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/audits-and-assessments-sy0-701/)
>
> - [Audits and Assessments — 5.5](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/audits-and-assessments-sy0-701/)
> - [Penetration Tests — 5.5](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/penetration-tests-sy0-701/)

---

## 1. In Plain English 🗣️

Having security controls is not the same as *proving* they work. A company can buy firewalls, write policies, and run backups. But how does anyone actually know those things are turned on, set up right, and doing their job? That's the whole point of **audits and assessments**. They're the "show me, don't just tell me" part of security.

Think of a restaurant. The owner *says* the kitchen is spotless. Then a **health inspector** walks in and checks the fridge temperatures, the hand-wash sinks, the logs. That inspection is an **audit** — an outside look at whether reality matches the claim.

Now imagine the owner also hires someone to *try to sneak raw ingredients past the line cooks* and see if anyone catches it. That's closer to a **penetration test** — someone actively poking for weak spots so they can be fixed before a real problem shows up.

> 🖼️ *Suggested image: a split scene — a clipboard-carrying inspector reviewing a checklist on one side (audit), a person testing a locked back door on the other (penetration test).*

Two big ideas run through this whole module.

**First: audits and pentests ask different questions.**

- An **audit** mostly asks, *"Do the controls exist, and are people following them?"* It's mostly a paperwork-and-evidence check.
- A **penetration test** asks a sharper question: *"If a real attacker tried, could they actually break in?"* It's hands-on and adversarial.

> 🔑 **In simple terms:** an audit checks the plan. A pentest attacks the plan.

**Second: every penetration test must be authorized in writing before it starts.** This one is non-negotiable.

The exact same actions that make you a helpful tester make you a criminal without permission. Think of a locksmith. Picking your own front door is a skill. Picking your neighbour's door is burglary. The only difference is permission.

> 🔑 **Key idea:** Audits verify *compliance and design*; penetration tests verify *real-world exploitability*. A mature program uses both — and does the offensive work only under a signed, agreed-on (scoped) agreement. This is where security stops being theory: it catches the gap between "we have a policy" and "the policy actually protects us."

---

## 2. Core Concepts 📚

### Attestation

> 📺 **Watch this topic —** [Audits and Assessments (Professor Messer 5.5)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/audits-and-assessments-sy0-701/)

**Attestation** is a formal, often signed statement that something is true. In security, it usually means a person or organization *formally declaring* — and taking personal responsibility for — the fact that certain controls are in place and working.

For example, when a CISO signs "as of this date, our organization complies with our data-protection policy," that signature is an attestation. Auditors attest too: an independent auditor's signed report is itself an attestation that they looked at the evidence and reached a conclusion.

> 🔑 **In simple terms:** attestation is putting your name (and your accountability) behind a claim. Anyone can *say* "we're secure." Signing it is different — a false attestation carries real consequences.

Modern systems also use **remote attestation**, where a device cryptographically proves its own software and firmware haven't been tampered with. Same idea, just done by a machine instead of a person.

> 📝 **Exam tip:** If a question describes someone *formally declaring or certifying that controls are in place*, the answer is **attestation**. Don't confuse it with the audit itself — attestation is the *statement*; the audit is the *examination behind it*.

### Internal audits

An **internal audit** is an examination done by people who work *for* the organization being examined. Its job is to catch problems early, on the organization's own terms, before an outsider (or an attacker) does.

Even so, internal auditors should be as independent as possible. They should report up to leadership or the board rather than to the teams they audit — that way nobody can quietly bury an inconvenient finding.

Three internal ideas show up on the exam:

- **Compliance** — checking that the organization actually follows the rules that apply to it: internal policies, contracts, and external regulations (for example, PCI DSS for card data, HIPAA for health data). A compliance audit answers one question: *"are we doing what we said, and what we're required, to do?"*
- **Audit committee** — a group, usually part of the **board of directors**, that provides senior-level oversight of the audit function. The internal audit team often reports to this committee. Its whole reason to exist is *independence*: it keeps auditing out of the hands of the very managers whose work is being reviewed.
- **Self-assessment** — the organization grades *itself* against a standard or checklist, often as a first pass before a formal audit. It's cheap and fast, but only as honest as you want it to be. Self-assessments are great for continuous improvement, but they're the *least independent* form of review, so outsiders trust them the least.

> 💡 **Tip:** Think of a self-assessment as marking your own homework. Useful for catching your own mistakes, but not something a stranger would take at face value.

### External audits

An **external audit** is performed by an independent party from *outside* the organization. Because the examiner has no stake in a flattering result, external audits carry far more weight with regulators, customers, and partners than internal ones do.

The key external terms:

- **Regulatory** — an audit required by law or an industry regulator to prove compliance (for example, a financial regulator verifying controls, or a PCI DSS assessment for payment-card handling). Fail one, and you can face fines or lose the right to operate.
- **Examinations** — a formal, often regulator-driven inspection (common in banking and finance) where an examiner reviews controls, records, and evidence in fine detail. Think of it as a deep, official audit with legal teeth.
- **Assessment** — a broader evaluation of security posture that may go beyond strict pass/fail compliance, spotting gaps and recommending improvements. Assessments are often advisory; audits are often go/no-go.
- **Independent third-party audit** — the gold standard of assurance. A qualified, unaffiliated firm examines the organization and issues an attested report (for example, a **SOC 2** report produced by a licensed CPA firm). Customers often *require* one before trusting a vendor with their data.

> 💡 **Tip:** Internal vs. external is really about *who runs it and how independent they are* — which then drives *how much you can trust the result*. Self-assessment gives the lowest assurance; an independent third-party audit gives the highest.

### Penetration testing (authorized only)

> 📺 **Watch this topic —** [Penetration Tests (Professor Messer 5.5)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/penetration-tests-sy0-701/)

A **penetration test (pentest)** is an **authorized, simulated attack** on a system, network, or facility. You run it to find and demonstrate exploitable weaknesses *before a real attacker does*.

The defining word is **authorized**. A pentest is legal only because the owner gave explicit written permission and agreed on scope. The exact same activity without permission is a crime.

A pentest is also more than a vulnerability scan. A scan *lists potential* weaknesses. A pentest *actually exploits* them — safely, within scope — to prove real impact and chain weaknesses together.

> 🔑 **In simple terms:** a scan is a home inspector noting "this window latch looks weak." A pentest is someone actually opening that window and walking into the living room to prove it works.

CompTIA breaks pentesting into a few flavors:

- **Physical** — testing physical security. Can the tester tailgate through a door, pick a lock, bypass a badge reader, or reach the server room? (Authorized, and carrying a signed "get-out-of-jail" letter to show if they're stopped.)
- **Offensive** — the classic **red team** role: actively attacking to break in and demonstrate impact.
- **Defensive** — the **blue team** role: detecting, responding to, and blocking the attack, often measured *during* an offensive test to see how well the defenses hold.
- **Integrated** — offense and defense working together and learning from each other. When red and blue collaborate closely and share findings in real time, that's often called a **purple team**.

Within a pentest, how much the tester is *told beforehand* defines the **environment**:

- **Known environment** (historically **white box**) — the tester gets full information up front: network diagrams, source code, credentials, architecture. Fast and thorough; simulates a knowledgeable insider or a well-informed attacker.
- **Unknown environment** (historically **black box**) — the tester is given little or nothing and must discover everything, just like an outside attacker with no inside knowledge. Realistic, but slower, and may miss deep issues within the time allowed.
- **Partially known environment** (historically **gray box**) — a middle ground. Some information (maybe a user-level account or a diagram), but not everything. Balances realism with efficiency, and is often the best value.

> ⚠️ **Warning:** "Offensive," "reconnaissance," and "exploitation" are lawful only **inside a signed, scoped engagement**. Every technique in this module is for authorized testing and education only. No scope agreement = no test.

### Reconnaissance

**Reconnaissance (recon)** is the information-gathering phase — the first real step of a pentest, where the tester learns about the target before touching it hard. There are two modes, and the difference is simply whether you touch the target:

- **Passive reconnaissance** — gathering information *without directly interacting* with the target's systems, so it's basically invisible. Sources include public websites, DNS records, WHOIS data, social media, job postings, and search engines. Collectively, this public-data hunting is called **OSINT** (Open-Source Intelligence — info gathered from public sources).
- **Active reconnaissance** — *directly interacting* with the target: port scanning, banner grabbing, ping sweeps, service enumeration. Richer detail, but it *touches* the target, so it can be logged and detected.

> 🔑 **In simple terms:** Passive = look but don't touch (stealthy, public data). Active = touch and probe (detailed, but detectable, and only within an authorized scope). It's the difference between reading someone's public LinkedIn (passive) and knocking on their office door to see who answers (active).

The map below sorts every term in this module into its family. If you can rebuild this from memory, you know the objective.

```mermaid
mindmap
  root((Audits &amp; Assessments 5.5))
    Attestation
      Signed declaration
      Remote attestation
    Audits
      Internal
        Compliance
        Audit committee
        Self-assessment
      External
        Regulatory
        Examinations
        Assessment
        Independent third-party
    Penetration testing
      Flavors
        Physical
        Offensive red
        Defensive blue
        Integrated purple
      Environments
        Known white box
        Unknown black box
        Partially known gray box
    Reconnaissance
      Passive OSINT
      Active scanning
```

---

## 3. How It Works (Step by Step) ⚙️

A well-run **authorized** penetration engagement follows the same repeatable lifecycle every time. The order matters — both for the exam and for doing it safely.

Notice that it starts and ends with paperwork: authorization at the front, a report and retest at the back. The actual "hacking" only lives in the middle, and only inside the fence that scoping draws.

1. **Scoping & authorization** — define exactly *what* is in scope (IPs, apps, buildings), *what's off-limits*, the testing window, the rules of engagement, and — most importantly — get **written authorization** signed by someone with the authority to grant it.
2. **Choose the environment** — pick known / unknown / partially known based on the goal (thoroughness vs. realism vs. budget).
3. **Reconnaissance** — passive first (OSINT, quiet), then active (scanning, enumeration) once permitted, to map the attack surface.
4. **Vulnerability analysis** — turn recon data into a shortlist of likely weaknesses.
5. **Exploitation** — try to exploit weaknesses *within scope* to prove real impact.
6. **Post-exploitation / lateral movement** — see how far a foothold could spread (pivoting, privilege escalation) — still bounded by scope.
7. **Reporting** — the real deliverable: findings, evidence, risk ratings, and prioritized fixes.
8. **Remediation & retest** — the organization fixes the issues; the tester checks the fixes actually worked.

Throughout, the **blue team** may be detecting and responding (defensive), and in an **integrated/purple** setup both sides share notes to improve detection and defenses.

> 🔑 **In simple terms:** the offensive steps (3–6) are sandwiched between authorization and reporting. Skip the front, and you're a criminal. Skip the back, and you've wasted the whole exercise.

```mermaid
flowchart TD
    A["Scoping &amp; Written Authorization"] --> B["Pick Environment: known / unknown / partially known"]
    B --> C["Passive Recon (OSINT)"]
    C --> D["Active Recon (scanning, enumeration)"]
    D --> E["Vulnerability Analysis"]
    E --> F["Exploitation (in scope only)"]
    F --> G["Post-Exploitation / Lateral Movement"]
    G --> H["Reporting &amp; Evidence"]
    H --> I["Remediation"]
    I --> J["Retest / Validate Fixes"]
    subgraph Defense["Blue Team runs in parallel"]
        K["Detect"] --> L["Respond / Contain"]
    end
    D -.observed by.-> K
    F -.observed by.-> K
```

To see recon in action, here's the tester-vs-target exchange for passive then active recon. Passive gathers data from other people, so the target sees nothing. Active pokes the target directly, so the target's logs light up.

```mermaid
sequenceDiagram
    participant T as Tester
    participant P as Public Sources (WHOIS/DNS/OSINT)
    participant X as Target Systems
    Note over T,X: Engagement already authorized & scoped
    T->>P: Passive recon (look up public records)
    P-->>T: Domains, emails, subdomains
    Note right of X: Target sees nothing (invisible)
    T->>X: Active recon (port scan, banner grab)
    X-->>T: Open ports, service versions
    Note right of X: Target logs the scan (detectable)
```

---

## 4. Real-World Examples 🌍

**Example 1 — SOC 2 for a SaaS vendor (independent third-party audit + attestation).** A cloud startup wants to sell to big companies that won't onboard any vendor without proof of security. So it hires an independent CPA firm for a **SOC 2 Type II** audit. The firm examines the controls (access, change management, monitoring) *and* the evidence that they worked over time, then issues a signed report. That report is both an **external independent audit** and an **attestation** the startup can hand to customers — and the deals that were stuck on "prove you're secure" now close.

**Example 2 — Authorized physical + unknown-environment red team.** A regional bank commissions an authorized **offensive** engagement scoped for **physical** testing of one branch plus an **unknown-environment** network test. The tester starts with **passive recon** (LinkedIn, to learn staff names and the badge vendor), then tries to **tailgate** into the branch carrying a signed authorization letter, while the **blue team** watches for the network intrusion happening at the same time. The **report** flags a propped-open side door and missing network segmentation — both fixed within weeks.

**Example 3 — Internal compliance audit catching drift.** A hospital's **internal audit** team runs a quarterly **compliance** check against its HIPAA-aligned policy and finds 12 terminated employees still had active accounts (a skipped offboarding step). Because the finding was reported to the **audit committee** — independent of IT management — it couldn't be quietly buried, and deprovisioning got automated as the fix.

> 🖼️ *Suggested image: a red-team tester tailgating through a badge-controlled door holding a printed authorization letter.*

---

## 5. Tools of the Trade 🧰

Audits and assessments mix *governance artifacts* (documents, standards, reports) with *technical tooling* (for the authorized-testing side). Here are the key ones, each with an example of use.

**Rules of Engagement (RoE) / Authorization letter** — the document that makes a test legal: scope, timing, contacts, and the signed permission (the "get-out-of-jail-free" letter for physical tests). This is the single most important "tool" here — no test starts without it.

```text
AUTHORIZATION TO TEST (excerpt)
In-scope:    10.20.0.0/16, app.example.com, Branch #7 lobby (business hours)
Out-of-scope: production database writes, any customer PII exfiltration
Window:       2026-09-01 to 2026-09-14, 09:00–17:00 local
Approved by:  Jane Doe, VP Security  [signature]  Date: 2026-08-20
```

**Attestation report (e.g., SOC 2 / ISO 27001 certificate)** — the formal signed output an auditor issues. It's the artifact you *hand to a customer* as proof, backing the claim with an independent name.

**Nmap** — an authorized-use network scanner for **active reconnaissance**: discovers live hosts, open ports, and service versions.

```bash
# Active recon: discover services on an IN-SCOPE host (authorized engagement only)
nmap -sV -p- 10.20.30.40
# -sV = probe service/version banners; -p- = all 65535 TCP ports
```

**OSINT tools (WHOIS / theHarvester / search engines)** — for **passive reconnaissance**: gather public data without touching the target.

```bash
# Passive recon: who registered the domain, and public email/subdomain footprint
whois example.com
theHarvester -d example.com -b bing   # collects public emails/subdomains from a source
```

**Vulnerability scanners (e.g., Nessus/OpenVAS)** — enumerate *potential* weaknesses to feed the analysis phase. Note that this *lists* issues rather than *exploiting* them — that's the line between a scan and a pentest.

> 💡 **Tip:** On the exam, remember the assurance ladder of these artifacts: a **self-assessment checklist** < an **internal audit report** < an **independent third-party attested report**.

---

## 6. Hands-On / Practice 🧪 (Capstone — engagement level)

> 🔒 **Scope note:** Run the technical steps only against systems you own or a deliberately vulnerable lab (e.g., a local VM). Any test of someone else's asset requires signed authorization first.

At the capstone level, you don't just run one command — you plan and document a whole **engagement**. Below is a worked methodology plus a reusable report skeleton.

**Worked engagement plan (authorized internal web-app pentest, partially-known environment):**

1. **Scope & authorize.** Target `app.internal.lab` and its `/api`; payments processor out of scope; 5-day window; environment **partially known** (given a low-privilege account, no source). Get the RoE signed.
2. **Passive recon.** Enumerate public data — DNS, subdomains, leaked docs — and record findings.
3. **Active recon.** Run `nmap -sV` on the in-scope hosts; map endpoints; identify the tech stack and versions.
4. **Vulnerability analysis.** Cross-reference discovered versions and config against known weakness classes (auth, access control, injection).
5. **Exploitation (in scope).** Try to escalate from the low-priv account to admin; document each step with evidence.
6. **Validation / check step.** Confirm each finding is *reproducible* and rate it by likelihood × impact; throw out anything you can't reproduce.
7. **Report & retest.** Deliver the report; after fixes, retest each item and mark it resolved.

**Deliverable — report skeleton (fill this in):**

```markdown
# Penetration Test Report — <system>  (AUTHORIZED)
## 1. Executive Summary        (1 page, plain-language risk to leadership)
## 2. Scope & Authorization    (in/out of scope, window, RoE reference, environment type)
## 3. Methodology              (recon → analysis → exploitation → post-exploit)
## 4. Findings                 (each: title, severity, description, evidence, affected asset)
## 5. Risk Ratings             (likelihood × impact matrix)
## 6. Remediation              (prioritized, actionable fixes with owners/dates)
## 7. Retest Results           (status per finding after fixes)
## 8. Appendices               (raw output, tool versions, timeline)
```

**Practice problem (with solution).** *You're told to simulate an external attacker with zero inside knowledge, testing internet-facing systems only, and defenders must NOT be told in advance. Which environment and which recon do you start with — and what's the one thing you must confirm exists before any of it?*

**Solution:** **Unknown environment** (black box), because you're given no inside information. Start with **passive reconnaissance** (OSINT — stealthy, no target interaction) before moving to authorized active recon. And the one thing you must confirm first: a **signed authorization / rules-of-engagement** document defining scope. Without it, the engagement is illegal.

---

## 7. Pitfalls & Best Practices ⚠️

**Authorization & scope**
- ❌ Starting *any* recon or scanning before written authorization exists. Even "just passive" recon on a live target should be inside an agreed engagement.
- ✅ Get a signed RoE with explicit in-scope and out-of-scope lists, a testing window, and emergency contacts. Carry a physical authorization letter for physical tests.
- ❌ Scope creep — testing systems "while you're in there." Stay strictly inside scope.

**Audit independence**
- ❌ Letting the audited team run its own audit and report to itself. That destroys the whole point.
- ✅ Route internal audit findings up to an **audit committee** or board level; use **independent third parties** where high assurance is needed.
- ✅ Treat **self-assessments** as a starting point, not proof for outsiders.

**Reconnaissance discipline**
- ✅ Do **passive** recon first (invisible), then **active** (detectable) only when permitted — this limits noise and early detection, unless being detected is the goal.
- ⚠️ Remember active recon is logged. If defenders shouldn't know (a covert test), noisy scanning can blow the whole operation.

**Reporting (the actual product)**
- ❌ Handing over raw tool output. The value is the *analysis, evidence, risk ranking, and prioritized fixes*.
- ✅ Confirm every finding is reproducible; separate confirmed exploits from unverified or potential issues (that's pentest rigor vs. audit/scan).
- ✅ Always retest after remediation.

**Environment choice**
- ✅ Match the environment to the goal: **known** for depth and efficiency, **unknown** for realism, **partially known** for balance.

---

## 8. Key Terms 🔑

Here's every term from this module in one place. Skim it before the exam.

| Term | Definition |
|------|------------|
| **Attestation** | A formal (often signed) declaration that controls are in place and operating; may also be a device cryptographically proving its integrity (remote attestation). |
| **Audit** | An examination checking whether controls exist and are followed; answers "compliant / designed correctly?" |
| **Assessment** | A broader evaluation of security posture, often advisory and gap-focused rather than pass/fail. |
| **Internal audit** | Examination by the organization's own (ideally independent) staff. |
| **External audit** | Examination by an outside independent party; higher assurance. |
| **Regulatory audit / examination** | Audit or inspection required and often driven by a regulator, with legal weight. |
| **Independent third-party audit** | A qualified, unaffiliated firm's attested audit (e.g., SOC 2); highest assurance. |
| **Audit committee** | Board-level group overseeing the audit function to keep it independent. |
| **Self-assessment** | Organization evaluates itself against a standard; lowest assurance. |
| **Compliance** | Adhering to applicable laws, regulations, contracts, and internal policies. |
| **Penetration test (pentest)** | An authorized simulated attack that *exploits* weaknesses to prove real impact. |
| **Offensive (red team)** | The attacking side of a test. |
| **Defensive (blue team)** | The detecting and defending side of a test. |
| **Integrated (purple team)** | Offense and defense working together and sharing findings. |
| **Physical (pentest)** | Testing physical security (tailgating, locks, badge bypass). |
| **Known / Unknown / Partially known environment** | How much the tester is told beforehand (white / black / gray box). |
| **Reconnaissance** | Information gathering before and early in a test. |
| **Passive recon** | No direct target interaction (OSINT); stealthy. |
| **Active recon** | Direct interaction (scanning, enumeration); detectable. |
| **OSINT** | Open-Source Intelligence — information gathered from public sources. |
| **RoE (Rules of Engagement)** | The document defining scope, timing, and authorization for a test. |

### Known / Unknown / Partially known testing (a.k.a. white/black/gray box)

This is the one distinction examiners love. Read it this way: the more the tester knows up front (left column), the faster and deeper they can go — but the less it looks like a real outside attack.

| Aspect | Known (White box) | Partially known (Gray box) | Unknown (Black box) |
|--------|-------------------|----------------------------|---------------------|
| Info given to tester | Full: diagrams, source, credentials | Partial: some access/docs (e.g., a user account) | None / minimal |
| Simulates | Knowledgeable insider / informed attacker | Compromised regular user | External attacker, no inside knowledge |
| Speed & coverage | Fastest, most thorough | Balanced | Slowest; may miss deep issues in the time limit |
| Realism (outside attack) | Lowest | Medium | Highest |
| Recon burden | Low | Medium | High |
| Typical use | Deep code/config review | Best cost/value general test | "Can a stranger get in?" realism test |

> 🔑 **In simple terms:** white box trades realism for depth, black box trades depth for realism, and gray box splits the difference.

---

## 9. Summary & Takeaways ✅

- **Audits prove compliance and design; penetration tests prove real-world exploitability.** Mature programs use both.
- **Attestation** is a formal signed declaration that controls are in place — it puts accountability behind a claim; the audit is the examination that backs it.
- **Internal audits** (compliance checks, self-assessments, overseen by an **audit committee**) catch issues early; **external audits** (regulatory, examinations, assessments, **independent third-party**) carry higher assurance. Assurance ladder: self-assessment < internal audit < independent third-party.
- **Penetration testing must be authorized in writing.** Flavors: **physical, offensive (red), defensive (blue), integrated (purple)**.
- **Environments** describe prior knowledge: **known/white**, **unknown/black**, **partially known/gray** — pick to match depth vs. realism vs. cost.
- **Reconnaissance** starts a test: **passive** (no interaction, OSINT, stealthy) then **active** (scanning/enumeration, detectable).
- The real deliverable of a pentest is the **report**: reproducible findings, evidence, risk ratings, and prioritized fixes — followed by a **retest**.

**Further reading:** CompTIA Security+ SY0-701 Objective 5.5; NIST SP 800-115 (*Technical Guide to Information Security Testing and Assessment*); NIST SP 800-53A (assessing security controls); the PTES (Penetration Testing Execution Standard); the OWASP Web Security Testing Guide.

> 📝 **Exam tip:** Match the vocabulary fast — *formal signed declaration* = **attestation**; *own staff, lowest assurance* = **self-assessment**; *outside firm, highest assurance* = **independent third-party audit**; *no info given* = **unknown/black box**; *public-data-only gathering* = **passive recon**. And every offensive activity is legal only with signed authorization.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What is attestation?

- A. An authorized simulated attack
- B. A formal, often signed statement that something (like controls being in place) is true
- C. A port scan against a target
- D. A board-level oversight group

<details><summary>Answer</summary>

**B.** Attestation is putting your name and accountability behind a claim that controls are in place; the audit is the examination behind it.

</details>

**Q2.** Which form of review provides the LOWEST assurance to outsiders?

- A. Independent third-party audit
- B. Regulatory examination
- C. Self-assessment
- D. External audit

<details><summary>Answer</summary>

**C.** A self-assessment is marking your own homework — the least independent form, so outsiders trust it least.

</details>

**Q3.** What defines a penetration test as legal?

- A. Using only passive recon
- B. Being authorized in writing with an agreed scope
- C. Being run by the blue team
- D. Producing a SOC 2 report

<details><summary>Answer</summary>

**B.** A pentest is legal only because the owner gave explicit written permission and agreed on scope; the same activity without permission is a crime.

</details>

**Q4.** In an "unknown environment" (black box) test, how much information is the tester given?

- A. Full diagrams, source code, and credentials
- B. Some access such as a user account
- C. Little or nothing — they must discover everything
- D. Only the SOC 2 report

<details><summary>Answer</summary>

**C.** Unknown/black box gives little or nothing, simulating an outside attacker with no inside knowledge.

</details>

**Q5.** What does OSINT stand for, and which recon mode uses it?

- A. Open-Source Intelligence, used in passive reconnaissance
- B. Operational Security Intelligence, used in active reconnaissance
- C. Offensive System Integration Test, used in exploitation
- D. Open Systems Interconnection, used in scanning

<details><summary>Answer</summary>

**A.** OSINT is Open-Source Intelligence — public-data gathering that is part of passive reconnaissance (no target interaction).

</details>

### 🟡 Medium

**Q6.** How does an audit differ from a penetration test in the question each asks?

- A. An audit attacks the plan; a pentest checks paperwork
- B. An audit asks "do the controls exist and are they followed?"; a pentest asks "if a real attacker tried, could they break in?"
- C. Both ask the same question about compliance
- D. A pentest only reviews documents

<details><summary>Answer</summary>

**B.** An audit checks the plan (compliance/design); a pentest attacks the plan to prove real-world exploitability.

</details>

**Q7.** Why should internal auditors report to an audit committee or the board rather than to the teams they audit?

- A. Because the board pays them more
- B. To preserve independence so nobody can quietly bury an inconvenient finding
- C. Because it is legally required for all companies
- D. To speed up the audit

<details><summary>Answer</summary>

**B.** Reporting up to an independent audit committee keeps auditing out of the hands of the managers whose work is reviewed.

</details>

**Q8.** What is the key difference between a vulnerability scan and a penetration test?

- A. A scan exploits weaknesses; a pentest only lists them
- B. A scan lists potential weaknesses; a pentest actually exploits them to prove real impact
- C. They are identical
- D. Only a scan requires authorization

<details><summary>Answer</summary>

**B.** A scan lists potential weaknesses (the inspector noting a weak latch); a pentest exploits them (actually opening the window).

</details>

**Q9.** Why is passive reconnaissance considered stealthy while active recon is detectable?

- A. Passive uses faster tools
- B. Passive gathers info without directly interacting with the target; active directly touches the target, so it can be logged
- C. Active recon is illegal and passive is legal
- D. Passive recon only runs at night

<details><summary>Answer</summary>

**B.** Passive pulls from public sources (target sees nothing); active probes the target directly and lights up its logs.

</details>

**Q10.** What distinguishes a purple team from red and blue teams?

- A. Purple is the physical-security testers only
- B. Purple is offense and defense working together and sharing findings in real time
- C. Purple replaces the need for authorization
- D. Purple only does passive recon

<details><summary>Answer</summary>

**B.** Integrated/purple teaming is red (offense) and blue (defense) collaborating closely and sharing findings.

</details>

### 🔴 Difficult

**Q11.** You must simulate an external attacker with zero inside knowledge, defenders are NOT told in advance, and only internet-facing systems are in scope. Which environment and starting recon fit, and what must exist first?

- A. Known environment, active recon, and a questionnaire
- B. Unknown (black box) environment, start with passive recon, and a signed authorization/RoE must exist first
- C. Partially known environment, exploitation first, no paperwork needed
- D. Known environment, passive recon, and a SOC 2 report

<details><summary>Answer</summary>

**B.** Zero inside knowledge = unknown/black box; start passive (stealthy) recon; and a signed authorization defining scope must exist or the engagement is illegal.

</details>

**Q12.** A hospital's internal audit finds 12 terminated employees still had active accounts, and it could not be quietly buried. Why not, and what was the fix?

- A. Because it was an external audit; the fix was a fine
- B. Because it was reported to the independent audit committee; deprovisioning was automated
- C. Because a pentest exploited the accounts; the fix was encryption
- D. Because HIPAA does not apply to hospitals

<details><summary>Answer</summary>

**B.** Reporting to the audit committee (independent of IT management) prevented burial, and the fix was automating deprovisioning.

</details>

**Q13.** A SaaS startup can't close deals until it "proves it's secure." What single engagement produces both an external independent audit AND an attestation it can hand to customers?

- A. An internal self-assessment
- B. A SOC 2 Type II audit by an independent CPA firm
- C. An unknown-environment pentest
- D. An MOU with each customer

<details><summary>Answer</summary>

**B.** A SOC 2 Type II from an independent CPA firm is both an external independent audit and a signed attestation to give customers.

</details>

**Q14.** In the pentest lifecycle, why are the offensive steps (recon through post-exploitation) described as "sandwiched"?

- A. Because they must be done before authorization
- B. Because authorization/scoping comes first and reporting/retest comes last; skip the front and you're a criminal, skip the back and you wasted the exercise
- C. Because reporting always happens before recon
- D. Because the blue team runs the offensive steps

<details><summary>Answer</summary>

**B.** The engagement starts and ends with paperwork — authorization up front, report/retest at the back — with the hacking only in the middle inside scope.

</details>

**Q15.** A covert test requires that defenders not detect the tester early. Which recon discipline supports this, and what is the risk of the alternative?

- A. Start with active scanning; the risk is it is too slow
- B. Do passive recon first (invisible); noisy active scanning is logged and can blow a covert operation
- C. Skip recon entirely; the risk is missing scope
- D. Use only a SOC 2 report; the risk is cost

<details><summary>Answer</summary>

**B.** Passive recon is invisible; active recon is detectable and logged, so noisy scanning can tip off defenders and blow a covert engagement.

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
