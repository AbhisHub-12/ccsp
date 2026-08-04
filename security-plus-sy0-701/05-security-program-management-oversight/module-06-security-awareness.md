# Security Awareness Practices 🧠

> **What you'll learn:** how to build and run a security awareness program — phishing campaigns, spotting risky/anomalous behavior, user training topics, and the reporting/monitoring loop that keeps humans from becoming the weakest link.
> **Prerequisites:** the earlier modules; basic computer literacy.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Security Program Management & Oversight (Domain 5.0) | 5.6 | Module 06 — Security Awareness Practices | Capstone |

---

> 📺 **Watch — Professor Messer's free SY0-701 videos for objective 5.6** [![Watch on YouTube](https://img.shields.io/badge/%E2%96%B6_Watch_on_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/security-awareness-sy0-701/)
>
> - [Security Awareness — 5.6](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/security-awareness-sy0-701/)
> - [User Training — 5.6](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/user-training-sy0-701/)

---

## 1. In Plain English 🗣️

You can spend millions on firewalls, encryption, and fancy detection tools. One employee clicking one bad link can undo all of it. Attackers know this. The most reliable way into most organizations isn't hacking a server — it's tricking a *person*. **Security awareness** is the discipline that turns your workforce from the easiest target into an active layer of defense.

Think of it like **fire safety** in a building. There are sprinklers and alarms — those are the technical controls. But the building *also* teaches people the plan: don't prop the fire door, don't overload the outlet, and when the alarm sounds, walk — don't run — to the exit. It even runs surprise **fire drills** so the response is muscle memory when a real fire hits. Security awareness is exactly that, but for cyber threats. Teach the rules, practice the response, and drill people with fake attacks so the real one doesn't catch them cold.

The "fake attack" part is the **phishing campaign**. You send your own staff realistic-but-harmless bait emails to see who clicks, then coach the ones who fall for it. Around that sits ongoing **training** (what a phishing email looks like, how to handle a USB stick you found in the parking lot, how to work safely from home) and a **reporting and monitoring** loop that measures whether people are actually getting better over time.

> 🔑 **Key idea:** Awareness is a **managerial/operational control** that reduces *human* risk. It doesn't replace technical controls — it completes them. A program is a continuous cycle (**develop → execute → report → refine**), not a one-time slide deck everyone clicks through and forgets.

Why a beginner should care: this is the highest-leverage, lowest-cost security investment most organizations can make. On the exam, Objective 5.6 shows up as scenario questions ("a user reports a suspicious email — what happens next?"). You need the vocabulary and the workflow.

> 🖼️ *Suggested image: a "human firewall" illustration — a row of employees standing between phishing emails on the left and protected servers on the right.*

---

## 2. Core Concepts 📚

This objective has five buckets: **phishing**, **anomalous behavior recognition**, **user guidance and training**, **reporting and monitoring**, and the program lifecycle (**development** and **execution**). Before we dig into each one, here is the whole territory on a single map — everything below hangs off one of these branches.

```mermaid
mindmap
  root((Security<br/>Awareness))
    Phishing
      Simulated campaigns
      Red flags
      Report + respond
    Anomalous behavior
      Risky
      Unexpected
      Unintentional
    User training
      Policy / handbooks
      Situational awareness
      Insider threat
      Passwords / MFA
      Removable media
      Social engineering
      OPSEC
      Hybrid / remote work
    Reporting + monitoring
      Initial baseline
      Recurring trend
    Lifecycle
      Development
      Execution
```

> 💡 **Tip:** If you can redraw that mindmap from memory, you can answer most of the objective. The five branches *are* the exam blueprint.

### Phishing (the flagship threat awareness targets)

> 📺 **Watch this topic —** [Security Awareness (Professor Messer 5.6)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/security-awareness-sy0-701/)

**Phishing** is a social-engineering attack that uses fraudulent messages — usually email — to trick a victim into clicking a malicious link, opening a weaponized attachment, entering credentials on a fake page, or performing an action like wiring money. It is the single most common initial-access technique. That's why awareness programs revolve around it.

**Phishing campaigns (simulated).** Inside an awareness program, a "campaign" is a *simulated* phishing exercise. The security team sends realistic fake phishing emails to their own employees. Anyone who clicks the link or enters credentials is safely redirected to a short training page rather than harmed. This gives you a **click rate** — a hard number for how susceptible the workforce is — and lets you aim extra coaching where it's needed. Campaigns must be authorized by management. They are for education, never punishment.

**Recognizing a phishing attempt.** Awareness training drills a checklist of red flags. Read the table as "if you see this, slow down":

| Red flag | What it looks like |
|----------|--------------------|
| Urgency / fear / threats | "Your account will be closed in 24 hours!" |
| Mismatched or spoofed sender | Display name "IT Helpdesk," address `it@paypa1-support.ru` |
| Generic or wrong greeting | "Dear Customer" instead of your name |
| Suspicious links | Hover shows a URL that doesn't match the real domain |
| Unexpected attachments | Invoices, ZIPs, or "enable macros" documents you didn't request |
| Requests for credentials / money | Asking for your password, MFA code, or a gift-card purchase |
| Spelling & grammar errors | Odd phrasing, off-brand logos |

The thing to remember: no single flag proves it's phishing, but two or three together almost always do. Urgency plus a request to log in or pay is the classic combination.

> 💡 **Tip:** The single best habit is **hover before you click** and check the *actual* domain. Add one rule on top: "when in doubt, verify through a second channel" — call the person on a known number, don't reply to the email.

**Responding to reported suspicious messages.** When a user hits the report button, a defined process kicks in. The security team **triages** it (is it a real threat?), **contains** it if malicious (block the sender/domain, hunt for the same message in other inboxes and delete it, reset any credentials the user typed), and **communicates** back — thanking the reporter and, if it was real, warning the wider organization. Reporting is a *good* thing to encourage, even when the report turns out to be harmless.

### Anomalous behavior recognition

Awareness also trains people — and detection tooling — to notice **anomalous behavior**, meaning activity that deviates from a normal baseline. SY0-701 splits this into three flavors. Think of them as *bad on purpose*, *weird*, and *oops*:

| Type | Meaning | Example |
|------|---------|---------|
| **Risky behavior** | Knowingly doing something dangerous | Reusing one password everywhere, disabling antivirus, using unapproved "shadow IT" apps |
| **Unexpected behavior** | Activity that's out of the ordinary pattern | A login from another country at 3 a.m., a finance clerk suddenly downloading the entire customer database |
| **Unintentional behavior** | Honest mistakes with security impact | Emailing a spreadsheet to the wrong "John," misconfiguring a share to "public," leaving a laptop on a train |

The goal is to make each employee a *human sensor*. If something feels off — a colleague asking for data they'd never normally need, a system behaving strangely — they should recognize it and report it, not shrug it off.

### User guidance and training (the curriculum)

> 📺 **Watch this topic —** [User Training (Professor Messer 5.6)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/user-training-sy0-701/)

This is the content you actually teach. SY0-701 lists specific topics you must recognize — treat the table as your syllabus:

| Training topic | What it covers |
|----------------|----------------|
| **Policy / handbooks** | The acceptable use policy (AUP), employee handbook, and security policies — the written rules everyone agrees to follow |
| **Situational awareness** | Staying alert to your surroundings and current threats (shoulder surfers, tailgaters, a "found" USB drive, a stranger in a restricted area) |
| **Insider threat** | Recognizing and reporting malicious or negligent behavior by people *inside* the org; who to contact and how to do it safely |
| **Password management** | Strong, unique passphrases; using a password manager; never reusing or sharing passwords; enabling MFA |
| **Removable media and cables** | The danger of unknown USB drives (malware, "USB drop" attacks) and malicious charging cables/O.MG-style implants; use only approved media |
| **Social engineering** | The human-manipulation playbook — phishing, vishing (voice), smishing (SMS), pretexting, tailgating, baiting — and how to resist it |
| **Operational security (OPSEC)** | Not leaking sensitive details that adversaries can piece together (oversharing on social media, discussing projects in public, posting badge photos) |
| **Hybrid / remote work** | Securing home networks, using the VPN, avoiding public Wi-Fi for sensitive work, physical security of devices, and locking screens outside the office |

In short: the list runs from paper (policies) to people (social engineering) to places (remote work). The exam wants you to match a scenario to the right row.

> 📝 **Exam tip:** Expect a question that hands you a scenario and asks *which training topic* addresses it. "An employee plugs in a USB stick found in the lot" → **removable media**. "A caller pretends to be the CEO demanding a wire transfer" → **social engineering** (specifically pretexting/vishing).

### Reporting and monitoring

A program only improves if you measure it. SY0-701 distinguishes two phases — think of them as the *starting line* and the *lap times*:

- **Initial** — the *baseline*. Before much training, you measure where people stand (baseline phishing click rate, quiz scores, completion rates). This is your starting line.
- **Recurring** — *ongoing* measurement over time. You repeat campaigns and track whether metrics trend the right way (click rate falling, report rate rising), feeding results back into what you teach next.

**Monitoring** watches user behavior and program participation continuously. **Reporting** rolls those metrics up to management for oversight and decision-making. One is the raw feed; the other is the summary leadership reads.

### Development and execution (the program lifecycle)

- **Development** — *building* the program: defining objectives, choosing topics based on your actual risks (the threats and roles that matter to your org), creating content, setting a schedule and metrics, and getting management sign-off. Training should be **role-based** — finance sees wire-fraud content; developers see secure-coding content.
- **Execution** — *running* it: delivering the training, launching phishing campaigns, onboarding new hires, running annual refreshers, and coaching people who fail simulations. Execution is continuous, not a single event.

---

## 3. How It Works (Step by Step) ⚙️

Here's the end-to-end lifecycle of a security awareness program, using a phishing campaign as the concrete example. First the timeline, top to bottom:

```mermaid
timeline
    title Security Awareness Program Lifecycle
    Develop : Set objectives : Build content : Get management approval
    Baseline : Send initial simulated phish : Measure starting click rate (~28%)
    Train : Deliver role-based training : Teach red flags + how to report
    Simulate : Run recurring campaigns : Users face fresh fake phish
    Respond : Handle real reports (triage, contain, warn)
    Report : Roll up metrics : Compare to baseline (click rate now ~9%)
    Refine : Feed findings back : New topics for weak areas : Loop forever
```

Walking through it:

1. **Develop.** Management defines objectives ("cut phishing susceptibility"). The team builds training modules, drafts a simulated phishing template, and gets authorization.
2. **Baseline (initial reporting).** Send an initial simulated phish to measure the starting **click rate** — say 28% of staff click. This is the "initial" measurement.
3. **Execute — train.** Deliver role-based training covering the red flags, password hygiene, removable media, remote-work safety, and the *how to report* button.
4. **Execute — simulate again.** Run recurring campaigns. Users now face a fresh fake phish.
5. **Branch on behavior.** A user either **reports** it (great — reinforce), **ignores** it (neutral), or **clicks** (gets an instant just-in-time coaching page).
6. **Respond to real reports.** If a *genuine* malicious email is reported, the SOC triages, contains, and warns the organization.
7. **Report — recurring.** Roll metrics up: click rate now 9%, report rate up. Compare against baseline.
8. **Refine & repeat.** Feed findings back into development — new topics for weak areas — and loop forever.

The timeline shows the happy path. The real value is the loop: each campaign feeds the next. This flowchart makes the branching and the feedback loop explicit:

```mermaid
flowchart TD
    A["Develop program<br/>(objectives, content, approval)"] --> B["Initial baseline<br/>(measure click rate)"]
    B --> C["Execute: deliver training"]
    C --> D["Execute: run phishing simulation"]
    D --> E{"User response?"}
    E -->|"Reports it"| F["Reinforce + thank"]
    E -->|"Clicks it"| G["Just-in-time coaching page"]
    E -->|"Ignores"| H["No action"]
    F --> I["Recurring reporting<br/>& monitoring"]
    G --> I
    H --> I
    I --> J{"Metrics improving?"}
    J -->|"Yes"| K["Maintain + refresh"]
    J -->|"No"| L["Refine content"]
    K --> D
    L --> C
```

And here is the incident path when a report turns out to be a *real* attack — who talks to whom, in order:

```mermaid
sequenceDiagram
    participant U as User
    participant B as Report Button
    participant SOC as Security Team
    participant Org as Organization
    U->>B: Click "Report Phishing"
    B->>SOC: Forward suspicious email
    SOC->>SOC: Triage (real threat?)
    SOC->>Org: Block sender, purge copies, reset creds
    SOC->>U: Thank you + feedback
    SOC->>Org: Broadcast warning if widespread
```

> 🔑 **Key idea:** notice the user only ever presses *one button*. Everything after that is the security team's job. That's by design — the easier reporting is, the more of it you get.

---

## 4. Real-World Examples 🌍

**1. Business Email Compromise (BEC).** An attacker spoofs or compromises an executive's email and messages the finance team: "I'm in a meeting, wire $48,000 to this new vendor today, keep it confidential." No malware, no link — pure social engineering exploiting urgency and authority. The FBI's IC3 reports BEC as one of the costliest cybercrimes, with cumulative losses in the tens of billions of dollars. **Awareness defense:** a policy that *any* payment or vendor change requires out-of-band verification (call a known number), plus training that flags "urgency + confidentiality + payment change" as the classic BEC pattern.

**2. The USB drop.** In authorized red-team tests, security researchers have scattered USB drives in parking lots. A large share of found drives get plugged in by curious employees — one well-known study saw roughly half picked up and plugged in. A malicious drive can auto-run malware or emulate a keyboard to type commands. **Awareness defense:** the *removable media* topic — never plug in unknown media; hand it to IT.

**3. Simulated phishing that pays off.** A typical enterprise starts with a baseline click rate around 25–30%. After a year of monthly simulations plus targeted coaching, published industry benchmarks show click rates commonly dropping into the low single digits and *report* rates climbing. That measurable drop — baseline vs. recurring — is exactly the "initial and recurring reporting" the objective describes.

> 🖼️ *Suggested image: a before/after bar chart — month-0 baseline click rate ~28% shrinking to ~5% by month 12, with report rate rising alongside.*

---

## 5. Frameworks & Building Blocks 🧰

Awareness is a governance topic, so the "tools" are frameworks, document types, and metrics rather than commands.

**NIST SP 800-50 / SP 800-16** — the canonical guidance for building an IT security awareness and training program (SP 800-50 was revised and consolidated with 800-16 in newer drafts). It defines the awareness → training → education continuum. Use it as your program blueprint.

**Acceptable Use Policy (AUP)** — the signed document that tells users what they may and may not do with company assets. A sample clause:

```text
Section 4.2 — Email & Reporting
Users must NOT click links or open attachments from unverified senders.
Any suspicious message MUST be reported via the "Report Phishing" button
within Outlook, or forwarded to phishing@company.example, and then deleted.
Users will NOT be penalized for reporting messages that turn out to be safe.
```

That last line is load-bearing. "No penalty for good-faith reports" is what actually drives report rates up.

**Phishing simulation platforms** (e.g., GoPhish, or commercial suites) — send simulated phish, track opens/clicks/reports, and auto-assign coaching. Conceptual campaign config:

```yaml
# Simulated phishing campaign (authorized internal exercise only)
campaign:
  name: "Q3 Invoice Lure"
  audience: "finance-team"
  landing_page: "just-in-time-training"   # safe coaching, no real harm
  metrics: [sent, opened, clicked, submitted_creds, reported]
  schedule: "recurring-monthly"
```

> ⚠️ **Warning:** Simulated phishing is a dual-use technique. Run it **only** against your own organization, with documented management authorization and a defined scope. Never point these tools at third parties.

**Key program metrics (the "formulas"):**

```text
Click rate       = (users who clicked / users who received)   * 100
Report rate      = (users who reported / users who received)  * 100
Repeat-offender  = users who fail 3+ consecutive campaigns
Completion rate  = (users who finished training / assigned)   * 100
```

Read those four together and the goal is simple: you want **click rate ↓**, **report rate ↑**, and **completion rate ↑** over time.

---

## 6. Hands-On / Practice 🧪 (Capstone: design a full program)

> 🔒 **Scope note:** This is a paper/design exercise. Any actual simulated phishing must be authorized in writing and scoped to your own organization.

At capstone level you don't run one command — you produce a **program deliverable**. Here is the methodology plus a worked report skeleton and answers.

**Methodology (the phases to demonstrate):**
1. **Scope & authorize** — get management sponsorship, define audience, get written approval.
2. **Assess risk & baseline** — identify top human risks (BEC, credential phishing, USB), run an *initial* baseline simulation.
3. **Develop content** — map each risk to a training topic (see the §2 table), make it role-based.
4. **Execute** — schedule delivery, run *recurring* simulations, onboard new hires.
5. **Report & monitor** — track the §5 metrics, report to management.
6. **Refine** — feed results back into content; repeat.

**Worked deliverable — "Awareness Program Charter" skeleton:**

```text
SECURITY AWARENESS PROGRAM CHARTER
1. Objective:        Reduce phishing susceptibility; build a reporting culture.
2. Sponsor:          CISO (management oversight = managerial control).
3. Audience & roles: All staff (baseline) + Finance (BEC), Devs (secure code).
4. Topics:           Phishing, passwords/MFA, removable media, social eng.,
                     OPSEC, insider threat, remote/hybrid work, situational awareness.
5. Baseline (initial): Simulation #0 -> record click rate & report rate.
6. Cadence (recurring): Monthly simulations + annual training + new-hire onboarding.
7. Metrics:          click rate, report rate, completion rate, repeat offenders.
8. Response process: Report button -> SOC triage -> contain -> warn -> feedback.
9. Success criteria: Click rate < 5%, report rate > 70% within 12 months.
```

**Practice problems (with solutions):**

- **Q1.** Baseline campaign: 500 sent, 140 clicked, 60 reported. Compute click and report rates.
  **A1.** Click = 140/500 = **28%**; Report = 60/500 = **12%**. (High click, low report — training is needed.)
- **Q2.** An employee finds a USB drive labeled "Salaries 2026" in the lobby. Which training topic applies, and what should they do?
  **A2.** **Removable media** (and situational awareness). Do *not* plug it in; hand it to IT/security.
- **Q3.** A user reports an email that turns out to be a legitimate newsletter. Was reporting a waste of time?
  **A3.** **No.** Encourage good-faith reporting; never penalize it — that behavior is what catches real attacks. Thank them and close it out.
- **Q4.** A finance clerk suddenly downloads the entire customer database at 2 a.m. Which anomalous-behavior category is this?
  **A4.** **Unexpected behavior** (deviates from baseline) — and a potential **insider threat**; escalate/report.

---

## 7. Pitfalls & Best Practices ⚠️

**Common mistakes**
- **One-and-done training.** An annual slideshow everyone clicks through builds no habits. Awareness must be *continuous* (recurring), not a checkbox.
- **Punishing clickers.** Naming, shaming, or firing people who fail simulations destroys the reporting culture — people hide mistakes instead of reporting them.
- **No baseline.** Skipping the *initial* measurement means you can never prove the program worked.
- **Generic, non-role-based content.** Teaching developers about wire-fraud and finance about SQL injection wastes everyone's time.
- **Unrealistic simulations.** Phish that are too easy (or absurdly hard/mean) don't reflect real risk.
- **No easy report path.** If reporting takes ten steps, nobody reports. A one-click button is essential.
- **Ignoring the metrics.** Running campaigns but never analyzing or refining is just noise.

**Best practices**
- Get **management sponsorship** and written authorization — this is the managerial oversight the domain is about.
- Make it **positive and blame-free** — reward reporters, coach clickers privately.
- Deliver **just-in-time training** at the moment of failure (the click). It sticks best.
- Use **role-based** content mapped to your real risks.
- Measure **initial** (baseline) then **recurring**, and report trends to leadership.
- Cover the *full* topic list: passwords/MFA, removable media, social engineering, insider threat, OPSEC, situational awareness, hybrid/remote work.
- **Detection tie-in:** pair awareness with technical controls (email filtering, DMARC/SPF/DKIM, UEBA for anomalous behavior). Humans are a layer, not the only layer.

---

## 8. Key Terms 🔑

| Term | Definition |
|------|------------|
| **Security awareness** | An ongoing program that educates users to recognize and respond to security threats, reducing human risk. |
| **Phishing** | Fraudulent messages (usually email) designed to trick a victim into clicking, disclosing credentials, or acting on the attacker's behalf. |
| **Phishing campaign (simulation)** | An authorized, harmless internal exercise that sends fake phishing emails to measure and improve workforce susceptibility. |
| **Click rate** | Percentage of recipients who clicked the simulated phish; the primary susceptibility metric. |
| **Report rate** | Percentage of recipients who reported the message; a sign of a healthy reporting culture. |
| **Anomalous behavior** | Activity that deviates from a normal baseline (risky, unexpected, or unintentional). |
| **Insider threat** | A security risk originating from someone inside the organization, whether malicious or negligent. |
| **AUP (Acceptable Use Policy)** | The signed document defining permitted and prohibited use of company assets. |
| **OPSEC (Operational Security)** | The practice of not exposing small pieces of information an adversary could combine into a bigger picture. |
| **Social engineering** | Manipulating people (rather than technology) to gain access or information. |
| **Situational awareness** | Staying alert to one's physical and digital surroundings and current threats. |
| **Removable media** | Portable storage such as USB drives; a common malware-delivery and data-exfiltration vector. |
| **BEC (Business Email Compromise)** | An attack that impersonates an executive/vendor to trick staff into fraudulent payments. |
| **Just-in-time training** | Immediate coaching delivered at the moment a user makes a mistake (e.g., after clicking a simulated phish). |
| **Baseline** | The initial measurement taken before training, used to gauge later improvement. |

---

## 9. Summary & Takeaways ✅

- People are the most-targeted attack surface. **Security awareness** turns them from the weakest link into a defensive layer — a managerial/operational control that *completes* technical controls.
- A program is a **continuous lifecycle**: **develop → execute → report → refine**, not a one-time event.
- **Phishing** is the flagship threat: run authorized **simulated campaigns**, teach the **red flags** (urgency, spoofed sender, bad links, credential/money requests), and give users a **one-click report** path with a clear **response process** (triage → contain → warn → thank).
- Teach people to spot **anomalous behavior** — **risky** (knowingly dangerous), **unexpected** (off-baseline), and **unintentional** (mistakes).
- Cover the full **training curriculum**: policy/handbooks, situational awareness, insider threat, password management, removable media & cables, social engineering, OPSEC, and hybrid/remote work — and make it **role-based**.
- Measure with **initial** (baseline) and **recurring** reporting; watch **click rate ↓** and **report rate ↑**, and report trends to management for oversight.
- **Never punish** good-faith reporters or coach clickers publicly — a blame-free culture is what makes reporting work.

**Further reading:** CompTIA Security+ SY0-701 Objective 5.6; NIST SP 800-50 (Building an Information Technology Security Awareness and Training Program) and NIST SP 800-16; NIST SP 800-53 control family **AT** (Awareness and Training); SANS "Security Awareness Maturity Model."

> 📝 **Exam tip:** When a scenario says a user *reported* a suspicious email, the correct next step is almost always **security team triage/analysis** — and remember that reporting a false alarm should be **encouraged, not penalized**.
