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

You can spend millions on firewalls, encryption, and fancy detection tools. Then one employee clicks one bad link and undoes all of it. Attackers know this. The easiest way into most companies isn't hacking a server — it's tricking a *person*.

**Security awareness** is the practice of teaching your people to spot and stop these tricks. Done well, it turns your workforce from the easiest target into an extra layer of defense.

Think of it like **fire safety** in a building. The sprinklers and alarms are the technical controls. But the building *also* teaches people the plan: don't prop the fire door, don't overload the outlet, and when the alarm sounds, walk — don't run — to the exit. It even runs surprise **fire drills** so the right response becomes muscle memory. Security awareness is the same idea, but for cyber threats. Teach the rules, practice the response, and drill people with fake attacks so a real one doesn't catch them off guard.

The "fake attack" part is the **phishing campaign** — you send your own staff realistic-but-harmless bait emails to see who clicks, then coach the ones who fall for it. Around that sits ongoing **training** (what a phishing email looks like, what to do with a USB stick you found in the parking lot, how to work safely from home) and a **reporting-and-monitoring** loop that checks whether people are actually getting better.

> 🔑 **In simple terms:** Awareness is a *people* control. It doesn't replace firewalls and antivirus — it finishes the job by fixing the human gap. And it's never one-and-done. It runs as a loop: **develop → execute → report → refine**, over and over.

Why should a beginner care? This is the cheapest high-impact security investment most companies can make. On the exam, Objective 5.6 shows up as scenario questions ("a user reports a suspicious email — what happens next?"). You need the vocabulary and the workflow.

> 🖼️ *Suggested image: a "human firewall" illustration — a row of employees standing between phishing emails on the left and protected servers on the right.*

---

## 2. Core Concepts 📚

This objective has five parts: **phishing**, **anomalous behavior recognition**, **user guidance and training**, **reporting and monitoring**, and the program lifecycle (**development** and **execution**). Here's the whole territory on one map — everything below hangs off one of these branches.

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

### Phishing (the main threat awareness targets)

> 📺 **Watch this topic —** [Security Awareness (Professor Messer 5.6)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/security-awareness-sy0-701/)

**Phishing** is a fake message — usually email — that tricks you into doing something harmful: clicking a bad link, opening a booby-trapped attachment, typing your password into a fake login page, or wiring money. It's the number-one way attackers first get in. That's why awareness programs revolve around it.

> 🔑 **In simple terms:** phishing is a con artist in your inbox. Instead of breaking your lock, they trick you into opening the door.

**Phishing campaigns (simulated).** In an awareness program, a "campaign" is a *practice* phishing attack you run on your own people. The security team sends realistic fake phishing emails to employees. Anyone who clicks or types their password is safely sent to a short training page — nobody gets hurt. This gives you a **click rate** (the share of people who fell for it), so you can see how at-risk the workforce is and aim extra coaching where it's needed.

Two rules for campaigns: management must authorize them first, and they're for teaching, never punishing.

**Recognizing a phishing attempt.** Training drills a checklist of warning signs. Read the table as "if you see this, slow down."

| Red flag | What it looks like |
|----------|--------------------|
| Urgency / fear / threats | "Your account will be closed in 24 hours!" |
| Mismatched or spoofed sender | Display name "IT Helpdesk," address `it@paypa1-support.ru` |
| Generic or wrong greeting | "Dear Customer" instead of your name |
| Suspicious links | Hover shows a URL that doesn't match the real domain |
| Unexpected attachments | Invoices, ZIPs, or "enable macros" files you didn't ask for |
| Requests for credentials / money | Asking for your password, MFA code, or a gift-card purchase |
| Spelling & grammar errors | Odd phrasing, off-brand logos |

The one thing to remember: no single flag proves it's phishing, but two or three together almost always do. Urgency *plus* a request to log in or pay is the classic combo.

> 💡 **Tip:** The best single habit is **hover before you click** and check the *real* domain. Add one rule on top: "when in doubt, verify a second way" — call the person on a known number instead of replying to the email.

**Responding to reported suspicious messages.** When a user hits the report button, a set process kicks in. The security team **triages** it (is this a real threat?), **contains** it if it's malicious (block the sender, find and delete the same email in other inboxes, reset any password the user typed), and **communicates** back — thanking the reporter and, if it was real, warning everyone else. Reporting is always a *good* thing to encourage, even when the report turns out to be harmless.

### Anomalous behavior recognition

Awareness also trains people — and detection tools — to notice **anomalous behavior** (activity that's different from normal). SY0-701 splits it into three flavors. Think of them as *bad on purpose*, *weird*, and *oops*.

| Type | Meaning | Example |
|------|---------|---------|
| **Risky behavior** | Knowingly doing something dangerous | Reusing one password everywhere, turning off antivirus, using unapproved "shadow IT" apps |
| **Unexpected behavior** | Activity that's out of the ordinary pattern | A login from another country at 3 a.m.; a finance clerk suddenly downloading the whole customer database |
| **Unintentional behavior** | Honest mistakes with security impact | Emailing a spreadsheet to the wrong "John," setting a share to "public," leaving a laptop on a train |

The goal is to make each employee a *human sensor*. If something feels off — a colleague asking for data they'd never normally need, a system acting strangely — they should notice it and report it, not shrug.

### User guidance and training (the curriculum)

> 📺 **Watch this topic —** [User Training (Professor Messer 5.6)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/user-training-sy0-701/)

This is the actual content you teach. SY0-701 names specific topics you must recognize — treat the table as your syllabus.

| Training topic | What it covers |
|----------------|----------------|
| **Policy / handbooks** | The acceptable use policy (AUP), employee handbook, and security policies — the written rules everyone agrees to follow |
| **Situational awareness** | Staying alert to your surroundings and current threats (people peeking over your shoulder, someone tailgating through a door, a "found" USB drive, a stranger in a restricted area) |
| **Insider threat** | Spotting and reporting harmful or careless behavior by people *inside* the org — and knowing who to contact and how to do it safely |
| **Password management** | Strong, unique passphrases; using a password manager; never reusing or sharing passwords; turning on MFA |
| **Removable media and cables** | The danger of unknown USB drives (malware, "USB drop" attacks) and malicious charging cables (O.MG-style implants); use only approved media |
| **Social engineering** | The human-manipulation playbook — phishing, vishing (voice-call scams), smishing (text-message scams), pretexting (a made-up story), tailgating, baiting — and how to resist it |
| **Operational security (OPSEC)** | Not leaking small details an attacker could piece together (oversharing on social media, discussing projects in public, posting badge photos) |
| **Hybrid / remote work** | Securing your home network, using the VPN, avoiding public Wi-Fi for sensitive work, keeping devices physically safe, and locking your screen away from the office |

In short, the list runs from paper (policies) to people (social engineering) to places (remote work). The exam wants you to match a scenario to the right row.

> 📝 **Exam tip:** Expect a question that gives you a scenario and asks *which training topic* fits. "An employee plugs in a USB stick found in the lot" → **removable media**. "A caller pretends to be the CEO demanding a wire transfer" → **social engineering** (specifically pretexting/vishing).

### Reporting and monitoring

A program only improves if you measure it. SY0-701 splits measurement into two phases — think *starting line* and *lap times*.

- **Initial** — the *baseline*. Before much training, you measure where people stand (baseline phishing click rate, quiz scores, completion rates). This is your starting line.
- **Recurring** — *ongoing* measurement. You repeat campaigns and track whether the numbers move the right way (click rate falling, report rate rising), then feed results into what you teach next.

Two related words that people mix up:

- **Monitoring** = continuously *watching* user behavior and who's completing training. It's the raw feed.
- **Reporting** = rolling those numbers up into a summary for management to make decisions. It's what leadership reads.

### Development and execution (the program lifecycle)

- **Development** — *building* the program: setting goals, choosing topics based on your real risks (the threats and roles that matter to your org), creating content, setting a schedule and metrics, and getting management sign-off. Training should be **role-based** — finance sees wire-fraud content; developers see secure-coding content.
- **Execution** — *running* it: delivering the training, launching phishing campaigns, onboarding new hires, running annual refreshers, and coaching people who fail simulations. Execution is continuous, not a one-time event.

---

## 3. How It Works (Step by Step) ⚙️

Here's the full lifecycle of a security awareness program, using a phishing campaign as the concrete example. First, the timeline top to bottom.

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

1. **Develop.** Management sets the goal ("cut phishing susceptibility"). The team builds training modules, drafts a fake-phishing email template, and gets approval.
2. **Baseline (initial reporting).** Send a first simulated phish to measure the starting **click rate** — say 28% of staff click. This is the "initial" measurement.
3. **Execute — train.** Deliver role-based training on the red flags, password habits, removable media, remote-work safety, and *how to report*.
4. **Execute — simulate again.** Run recurring campaigns. Users now face a fresh fake phish.
5. **Branch on behavior.** A user either **reports** it (great — reinforce), **ignores** it (neutral), or **clicks** (gets an instant coaching page).
6. **Respond to real reports.** If a *genuine* malicious email is reported, the security team triages, contains, and warns the org.
7. **Report — recurring.** Roll the numbers up: click rate now 9%, report rate up. Compare against the baseline.
8. **Refine & repeat.** Feed findings back into development — new topics for weak areas — and loop forever.

The timeline shows the smooth path. The real value is the *loop*: each campaign feeds the next. This flowchart makes the branching and the feedback loop explicit.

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

And here's what happens when a report turns out to be a *real* attack — who talks to whom, in order.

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

> 🔑 **In simple terms:** the user only ever presses *one button*. Everything after that is the security team's job. That's on purpose — the easier reporting is, the more of it you get.

---

## 4. Real-World Examples 🌍

**1. Business Email Compromise (BEC).** An attacker takes over (or fakes) an executive's email and messages the finance team: "I'm in a meeting — wire $48,000 to this new vendor today, and keep it quiet." No malware, no link — just social engineering that leans on urgency and authority. The FBI's IC3 reports BEC as one of the costliest cybercrimes, with losses in the tens of billions of dollars. **Awareness defense:** a policy that *any* payment or vendor change needs out-of-band verification (call a known number), plus training that flags "urgency + secrecy + payment change" as the classic BEC pattern.

**2. The USB drop.** In authorized red-team tests, researchers have scattered USB drives in parking lots. A big share of the drives get plugged in by curious employees — one well-known study saw roughly half picked up and plugged in. A malicious drive can auto-run malware or pretend to be a keyboard and type commands on its own. **Awareness defense:** the *removable media* topic — never plug in unknown media; hand it to IT.

**3. Simulated phishing that pays off.** A typical company starts with a baseline click rate around 25–30%. After a year of monthly simulations plus targeted coaching, published industry benchmarks show click rates commonly dropping into the low single digits while *report* rates climb. That measurable drop — baseline vs. recurring — is exactly the "initial and recurring reporting" the objective describes.

> 🖼️ *Suggested image: a before/after bar chart — month-0 baseline click rate ~28% shrinking to ~5% by month 12, with report rate rising alongside.*

---

## 5. Frameworks & Building Blocks 🧰

Awareness is a governance topic, so the "tools" are frameworks, document types, and metrics rather than commands.

**NIST SP 800-50 / SP 800-16** — the go-to guidance for building an IT security awareness and training program (SP 800-50 was revised and merged with 800-16 in newer drafts). It defines the awareness → training → education continuum. Use it as your program blueprint.

**Acceptable Use Policy (AUP)** — the signed document that tells users what they may and may not do with company assets. A sample clause:

```text
Section 4.2 — Email & Reporting
Users must NOT click links or open attachments from unverified senders.
Any suspicious message MUST be reported via the "Report Phishing" button
within Outlook, or forwarded to phishing@company.example, and then deleted.
Users will NOT be penalized for reporting messages that turn out to be safe.
```

That last line is the important one. "No penalty for good-faith reports" is what actually drives report rates up.

**Phishing simulation platforms** (e.g., GoPhish, or commercial suites) — they send simulated phish, track opens/clicks/reports, and auto-assign coaching. A conceptual campaign config:

```yaml
# Simulated phishing campaign (authorized internal exercise only)
campaign:
  name: "Q3 Invoice Lure"
  audience: "finance-team"
  landing_page: "just-in-time-training"   # safe coaching, no real harm
  metrics: [sent, opened, clicked, submitted_creds, reported]
  schedule: "recurring-monthly"
```

> ⚠️ **Warning:** Simulated phishing is a double-edged tool. Run it **only** against your own organization, with written management approval and a defined scope. Never point these tools at outsiders.

**Key program metrics (the "formulas"):**

```text
Click rate       = (users who clicked / users who received)   * 100
Report rate      = (users who reported / users who received)  * 100
Repeat-offender  = users who fail 3+ consecutive campaigns
Completion rate  = (users who finished training / assigned)   * 100
```

Read those four together and the goal is simple: over time you want **click rate ↓**, **report rate ↑**, and **completion rate ↑**.

---

## 6. Hands-On / Practice 🧪 (Capstone: design a full program)

> 🔒 **Scope note:** This is a paper/design exercise. Any real simulated phishing must be authorized in writing and scoped to your own organization.

At capstone level you don't run one command — you produce a **program deliverable**. Here's the method, plus a worked report skeleton and answers.

**Method (the phases to demonstrate):**
1. **Scope & authorize** — get management sponsorship, define the audience, get written approval.
2. **Assess risk & baseline** — identify your top human risks (BEC, credential phishing, USB), then run an *initial* baseline simulation.
3. **Develop content** — map each risk to a training topic (see the §2 table), and make it role-based.
4. **Execute** — schedule delivery, run *recurring* simulations, onboard new hires.
5. **Report & monitor** — track the §5 metrics and report to management.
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
  **A3.** **No.** Encourage good-faith reporting; never penalize it — that habit is what catches real attacks. Thank them and close it out.
- **Q4.** A finance clerk suddenly downloads the entire customer database at 2 a.m. Which anomalous-behavior category is this?
  **A4.** **Unexpected behavior** (it deviates from the baseline) — and a possible **insider threat**; escalate/report.

---

## 7. Pitfalls & Best Practices ⚠️

**Common mistakes**
- **One-and-done training.** An annual slideshow everyone clicks through builds no habits. Awareness has to be *continuous* (recurring), not a checkbox.
- **Punishing clickers.** Naming, shaming, or firing people who fail simulations kills the reporting culture — people hide mistakes instead of reporting them.
- **No baseline.** Skip the *initial* measurement and you can never prove the program worked.
- **Generic, non-role-based content.** Teaching developers about wire-fraud and finance about SQL injection wastes everyone's time.
- **Unrealistic simulations.** Phish that are too easy (or absurdly hard/mean) don't reflect real risk.
- **No easy report path.** If reporting takes ten steps, nobody reports. A one-click button is essential.
- **Ignoring the metrics.** Running campaigns but never analyzing or refining is just noise.

**Best practices**
- Get **management sponsorship** and written authorization — this is the managerial oversight the domain is about.
- Keep it **positive and blame-free** — reward reporters, coach clickers privately.
- Deliver **just-in-time training** right at the moment of failure (the click). It sticks best.
- Use **role-based** content mapped to your real risks.
- Measure **initial** (baseline), then **recurring**, and report the trend to leadership.
- Cover the *full* topic list: passwords/MFA, removable media, social engineering, insider threat, OPSEC, situational awareness, hybrid/remote work.
- **Detection tie-in:** pair awareness with technical controls (email filtering, DMARC/SPF/DKIM, UEBA for anomalous behavior). Humans are a layer, not the only layer.

---

## 8. Key Terms 🔑

| Term | Definition |
|------|------------|
| **Security awareness** | An ongoing program that teaches users to recognize and respond to security threats, reducing human risk. |
| **Phishing** | Fake messages (usually email) designed to trick a victim into clicking, giving up credentials, or acting for the attacker. |
| **Phishing campaign (simulation)** | An authorized, harmless internal exercise that sends fake phishing emails to measure and improve how susceptible the workforce is. |
| **Click rate** | The percentage of recipients who clicked the simulated phish; the main susceptibility metric. |
| **Report rate** | The percentage of recipients who reported the message; a sign of a healthy reporting culture. |
| **Anomalous behavior** | Activity that's different from normal (risky, unexpected, or unintentional). |
| **Insider threat** | A security risk coming from someone inside the organization, whether malicious or just careless. |
| **AUP (Acceptable Use Policy)** | The signed document defining what's allowed and not allowed with company assets. |
| **OPSEC (Operational Security)** | The practice of not exposing small pieces of information an attacker could combine into a bigger picture. |
| **Social engineering** | Manipulating people (rather than technology) to gain access or information. |
| **Situational awareness** | Staying alert to your physical and digital surroundings and current threats. |
| **Removable media** | Portable storage such as USB drives; a common way to deliver malware or steal data. |
| **BEC (Business Email Compromise)** | An attack that impersonates an executive or vendor to trick staff into fraudulent payments. |
| **Just-in-time training** | Coaching delivered immediately, at the moment a user makes a mistake (e.g., right after clicking a simulated phish). |
| **Baseline** | The first measurement, taken before training, used to gauge later improvement. |

---

## 9. Summary & Takeaways ✅

- People are the most-targeted attack surface. **Security awareness** turns them from the weakest link into a defensive layer — a managerial/operational control that *completes* technical controls.
- A program is a **continuous lifecycle**: **develop → execute → report → refine**, not a one-time event.
- **Phishing** is the flagship threat: run authorized **simulated campaigns**, teach the **red flags** (urgency, spoofed sender, bad links, credential/money requests), and give users a **one-click report** path with a clear **response process** (triage → contain → warn → thank).
- Teach people to spot **anomalous behavior** — **risky** (knowingly dangerous), **unexpected** (off-baseline), and **unintentional** (mistakes).
- Cover the full **training curriculum**: policy/handbooks, situational awareness, insider threat, password management, removable media & cables, social engineering, OPSEC, and hybrid/remote work — and make it **role-based**.
- Measure with **initial** (baseline) and **recurring** reporting; watch **click rate ↓** and **report rate ↑**, and report the trend to management for oversight.
- **Never punish** good-faith reporters or coach clickers publicly — a blame-free culture is what makes reporting work.

**Further reading:** CompTIA Security+ SY0-701 Objective 5.6; NIST SP 800-50 (Building an Information Technology Security Awareness and Training Program) and NIST SP 800-16; NIST SP 800-53 control family **AT** (Awareness and Training); SANS "Security Awareness Maturity Model."

> 📝 **Exam tip:** When a scenario says a user *reported* a suspicious email, the correct next step is almost always **security team triage/analysis** — and remember that reporting a false alarm should be **encouraged, not penalized**.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What is a simulated phishing campaign in an awareness program?

- A. A real attack launched at competitors
- B. An authorized, harmless internal exercise sending fake phishing emails to measure and improve susceptibility
- C. A vulnerability scan of the email server
- D. A regulator-required external audit

<details><summary>Answer</summary>

**B.** A campaign is a practice phishing attack on your own people; clickers are sent to a safe training page, and it yields a click rate.

</details>

**Q2.** The percentage of recipients who clicked a simulated phish is called what?

- A. Report rate
- B. Completion rate
- C. Click rate
- D. Repeat-offender rate

<details><summary>Answer</summary>

**C.** The click rate is the main susceptibility metric — the share of people who fell for the simulated phish.

</details>

**Q3.** SY0-701 splits anomalous behavior into which three types?

- A. Malicious, external, accidental
- B. Risky, unexpected, unintentional
- C. Passive, active, integrated
- D. Initial, recurring, baseline

<details><summary>Answer</summary>

**B.** The three flavors are risky (bad on purpose), unexpected (weird/off-baseline), and unintentional (honest mistakes).

</details>

**Q4.** What is OPSEC (operational security) in the training curriculum?

- A. Encrypting data at rest
- B. Not leaking small details an attacker could piece together (oversharing on social media, posting badge photos)
- C. Running phishing simulations
- D. Auditing vendor contracts

<details><summary>Answer</summary>

**B.** OPSEC is about not exposing small pieces of information an attacker could combine into a bigger picture.

</details>

**Q5.** What is the "baseline" in reporting and monitoring?

- A. The final measurement after training ends
- B. The first (initial) measurement taken before much training, used to gauge later improvement
- C. The average click rate across the whole industry
- D. The number of repeat offenders

<details><summary>Answer</summary>

**B.** The baseline is the initial measurement (starting-line click rate/scores) you compare later recurring results against.

</details>

### 🟡 Medium

**Q6.** Why should awareness training be role-based?

- A. It lowers the completion rate
- B. So each group gets relevant content — finance sees wire-fraud/BEC content, developers see secure-coding content
- C. Because regulators require identical training for all
- D. To avoid needing a baseline

<details><summary>Answer</summary>

**B.** Role-based content maps to real risks; teaching devs about wire fraud and finance about SQL injection wastes everyone's time.

</details>

**Q7.** What is the difference between monitoring and reporting in this module?

- A. Monitoring is the management summary; reporting is the raw feed
- B. Monitoring is continuously watching user behavior/completion (the raw feed); reporting rolls those numbers into a summary for management
- C. They are the same activity
- D. Reporting only happens once at baseline

<details><summary>Answer</summary>

**B.** Monitoring is the raw feed of watching behavior; reporting is the rolled-up summary leadership reads to make decisions.

</details>

**Q8.** When a user clicks the report button on a suspicious email, what does the security team do?

- A. Penalize the user for the risk
- B. Triage it, contain it if malicious (block sender, purge copies, reset creds), and communicate back
- C. Immediately notify the regulator
- D. Nothing until the annual audit

<details><summary>Answer</summary>

**B.** The team triages, contains if it's real, and communicates back — thanking the reporter and warning others if needed.

</details>

**Q9.** Which combination of red flags is called the "classic combo" for phishing?

- A. A generic greeting plus a company logo
- B. Urgency plus a request to log in or pay
- C. Correct spelling plus a matching sender
- D. An expected attachment plus a personal greeting

<details><summary>Answer</summary>

**B.** No single flag proves phishing, but urgency plus a request to log in or pay together almost always signals it.

</details>

**Q10.** How do the "development" and "execution" phases of the program lifecycle differ?

- A. Development runs campaigns; execution builds content
- B. Development builds the program (goals, content, schedule, sign-off); execution runs it (delivering training, launching campaigns, onboarding, coaching)
- C. They are the same phase
- D. Execution happens only once; development is continuous

<details><summary>Answer</summary>

**B.** Development is building the program; execution is continuously running it — training, campaigns, onboarding, and coaching.

</details>

### 🔴 Difficult

**Q11.** A baseline campaign sends 500 emails; 140 click and 60 report. What are the click and report rates?

- A. Click 28%, report 12%
- B. Click 12%, report 28%
- C. Click 140%, report 60%
- D. Click 30%, report 10%

<details><summary>Answer</summary>

**A.** Click = 140/500 = 28%; report = 60/500 = 12% — high click and low report, so training is needed.

</details>

**Q12.** An attacker impersonates an executive and emails finance: "wire $48,000 to this new vendor today, keep it quiet." No link or malware. What is this, and what awareness defense applies?

- A. Removable media; ban USB drives
- B. Business Email Compromise (BEC); require out-of-band verification for payment/vendor changes and flag "urgency + secrecy + payment change"
- C. Unintentional behavior; run a scan
- D. OPSEC failure; encrypt email

<details><summary>Answer</summary>

**B.** This is BEC social engineering; the defense is out-of-band verification via a known number plus training on the urgency+secrecy+payment pattern.

</details>

**Q13.** An employee finds a USB drive labeled "Salaries 2026" in the lobby. Which training topic applies and what should they do?

- A. Password management; change all passwords
- B. Removable media (and situational awareness); do NOT plug it in — hand it to IT/security
- C. Insider threat; report the CEO
- D. OPSEC; delete social media posts

<details><summary>Answer</summary>

**B.** This is the removable media topic; never plug in unknown media (USB-drop/keyboard-injection risk) — give it to IT.

</details>

**Q14.** A finance clerk suddenly downloads the entire customer database at 2 a.m. Which anomalous-behavior category is this, and what else might it indicate?

- A. Risky behavior; a policy violation only
- B. Unexpected behavior (off-baseline); a possible insider threat to escalate/report
- C. Unintentional behavior; a harmless mistake
- D. Completion behavior; a training metric

<details><summary>Answer</summary>

**B.** It deviates from the normal pattern (unexpected behavior) and may be an insider threat that should be escalated.

</details>

**Q15.** A user reports an email that turns out to be a legitimate newsletter. According to the module, how should this be handled?

- A. Penalize the user for wasting the team's time
- B. Encourage it — never penalize good-faith reporting; thank them and close it out, because that habit catches real attacks
- C. Remove the report button to prevent false alarms
- D. Require the user to complete remedial training

<details><summary>Answer</summary>

**B.** Reporting is always encouraged even when harmless; the blame-free habit is what catches real attacks, so thank them and close it.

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
