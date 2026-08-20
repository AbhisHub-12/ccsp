# Fundamental Security Concepts 🛡️

> **What you'll learn:** the bedrock ideas of information security — CIA + non-repudiation, AAA, gap analysis, Zero Trust, physical security, and deception technology.
> **Prerequisites:** the earlier modules; basic computer literacy.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| General Security Concepts (Domain 1.0) | 1.2 | Module 02 — Fundamental Security Concepts | Foundation |

---

> 📺 **Watch — Professor Messer's free SY0-701 videos for objective 1.2** [![Watch on YouTube](https://img.shields.io/badge/%E2%96%B6_Watch_on_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/the-cia-triad-sy0-701/)
>
> - [The CIA Triad — 1.2](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/the-cia-triad-sy0-701/)
> - [Non-repudiation — 1.2](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/non-repudiation-sy0-701/)
> - [Authentication, Authorization, and Accounting — 1.2](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/authentication-authorization-and-accounting-sy0-701/)
> - [Gap Analysis — 1.2](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/gap-analysis-sy0-701/)
> - [Zero Trust — 1.2](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/zero-trust-sy0-701/)
> - [Physical Security — 1.2](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/physical-security-sy0-701/)
> - [Deception and Disruption — 1.2](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/deception-and-disruption-sy0-701/)

---

## 1. In Plain English 🗣️

Imagine you own a small shop. You want three things to be true about it.

1. Only the right people can peek inside the safe. That's **confidentiality**.
2. Nobody swaps your real cash for fake bills. That's **integrity**.
3. The shop is actually *open* when customers arrive. That's **availability**.

Kept secret, kept correct, kept reachable. Those three wishes are the foundation of every security decision ever made. Pros shorten them to the **CIA triad**.

The rest of this module grows out of that foundation. Each new topic answers a simple question:

- How do you *prove* who someone is before you open the safe? That's **AAA**.
- How far is your shop from "secure enough"? That's **gap analysis**.
- What if you stop trusting people just because they're already inside? That's **Zero Trust**.
- How do you protect the actual building — doors, fences, cameras? That's **physical security**.
- What if you leave out a fake safe full of marked bills to catch the thief? That's **deception technology**.

You don't need a technical background yet. Every term gets defined the first time it appears. Take it slowly. These ideas show up on nearly every page of the exam and in every real security job.

> 🔑 **Key idea:** Almost every control, policy, and tool exists to protect *confidentiality, integrity,* or *availability*. When in doubt, ask "which letter of CIA does this defend?"

> 🖼️ *Suggested image: a simple shop illustration with three labeled callouts — a locked safe (Confidentiality), a cash drawer with a tamper seal (Integrity), and an OPEN sign on the door (Availability).*

Here's the whole module at a glance. Each branch is a topic we'll unpack.

```mermaid
mindmap
  root((Fundamental<br/>Security<br/>Concepts))
    CIA + Non-repudiation
      Confidentiality
      Integrity
      Availability
      Non-repudiation
    AAA
      Authentication
      Authorization
      Accounting
    Gap Analysis
      Current state
      Target standard
    Zero Trust
      Control plane -decide-
      Data plane -enforce-
    Physical Security
      Barriers
      Sensors
    Deception Tech
      Honeypot
      Honeynet
      Honeyfile
      Honeytoken
```

---

## 2. Core Concepts 📚

### The CIA Triad

> 📺 **Watch this topic —** [The CIA Triad (Professor Messer 1.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/the-cia-triad-sy0-701/)

The **CIA triad** is the three-part goal of all information security. (No relation to the spy agency — it's just an acronym.)

The table below shows the three letters, what each means, when it breaks, and how you protect it.

| Letter | Property | Plain meaning | Broken when… | Example control |
|--------|----------|---------------|--------------|-----------------|
| **C** | **Confidentiality** | Only authorized people can read the data | A hacker reads customer credit cards | Encryption, access control |
| **I** | **Integrity** | Data stays accurate and unaltered | An attacker changes a bank balance | Hashing, digital signatures |
| **A** | **Availability** | Data/systems are reachable when needed | Ransomware locks all files | Backups, redundancy, DDoS protection |

> 🔑 **In simple terms:** C keeps secrets secret, I keeps data honest, A keeps the lights on.

A little more on each:

- **Confidentiality** is keeping secrets secret. The main tools are **encryption** (scrambling data so only someone with the key can read it) and access controls (only letting the right accounts in).
- **Integrity** means data is *trustworthy* — it hasn't been changed by accident or attacker. We check it with **hashing** (a math function that turns any file into a short fixed-length fingerprint). Change one byte and the fingerprint changes completely.
- **Availability** means the system is up and usable. Downtime is a security failure too. A website that's offline gives you zero value. We defend it with backups, spare (redundant) hardware, and load balancing (spreading traffic across many servers).

### Non-repudiation

> 📺 **Watch this topic —** [Non-repudiation (Professor Messer 1.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/non-repudiation-sy0-701/)

**Non-repudiation** means someone *can't credibly deny* that they did something.

Think of signing a contract in front of a witness. You can't later claim "that wasn't me." In the digital world, we get the same guarantee from **digital signatures** — a signature created with a private key that only you hold. Only your key could have produced it, so you can't repudiate (deny) it.

> 🔑 **In simple terms:** Non-repudiation is a receipt that proves *you*, specifically, did it — and you can't take it back.

> 💡 **Tip:** A digital signature actually delivers three things at once — **integrity** (the message wasn't altered), **authentication** (we know who signed), and **non-repudiation** (they can't deny it).

### AAA — Authentication, Authorization, Accounting

> 📺 **Watch this topic —** [Authentication, Authorization, and Accounting (Professor Messer 1.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/authentication-authorization-and-accounting-sy0-701/)

**AAA** is the framework for controlling and tracking access.

Picture going to a concert. You show ID at the door, your ticket says where you may sit, and a log records when you came and went. The three A's happen in that order.

| Step | Question it answers | Everyday analogy |
|------|--------------------|------------------|
| **Authentication** | "Who are you, and can you prove it?" | Showing your ID at the door |
| **Authorization** | "What are you allowed to do?" | Your ticket says balcony, not backstage |
| **Accounting** | "What did you actually do?" | The log of when you entered and left |

**Accounting** (also called *auditing* or *logging*) records activity so you can review it later. It's key for investigations and for non-repudiation.

#### Authenticating people

People prove who they are using one or more **authentication factors**. There are only three families. The trick is remembering the "something you…" phrase for each.

| Factor type | "Something you…" | Examples |
|-------------|------------------|----------|
| Knowledge | know | password, PIN |
| Possession | have | security key, token, phone |
| Inherence | are | fingerprint, face, iris |

> 🔑 **In simple terms:** something in your head, something in your pocket, something on your body.

Here are the devices that carry these factors:

- **Biometrics** authenticate *who you are* physically — fingerprint readers, facial recognition, iris/retina scans, voice recognition. Strength: hard to steal or forget. Weakness: you can't "change" a fingerprint if it leaks, and readers sometimes let the wrong person in (false accept) or block the right one (false reject).
- **Hard authentication tokens** are dedicated physical devices that generate or store a secret — like a keyfob showing a rotating 6-digit code, or a smart card. "Hard" just means dedicated hardware.
- **Soft authentication tokens** do the same job, but in software on a device you already own — like an authenticator app on your phone (a TOTP app with rotating codes). Cheaper and convenient, but only as safe as the phone it runs on.
- **Security keys** are small hardware devices (often USB or NFC) built on standards like **FIDO2/WebAuthn**. You tap or plug in the key to log in. They strongly resist phishing because the key checks the exact website it's talking to.

> 📝 **Exam tip:** **Multifactor authentication (MFA)** means combining factors from *different* categories (e.g. password + phone code). Two passwords are NOT MFA — that's still just "something you know."

#### Authenticating systems

People aren't the only things that log in. Servers, devices, and services must prove *their* identity to each other too. They usually do it with:

- **Digital certificates** — a file, signed by a trusted authority, that vouches for a system's identity (this is the basis of HTTPS).
- **Machine/device accounts** and pre-shared keys (a secret both sides already know).
- **802.1X** — port-based network access control, where a device must authenticate *before* it's allowed onto the network.

> 🔑 **In simple terms:** this stops a rogue laptop or fake server from quietly slipping onto your network.

#### Authorization models

Once identity is proven, an **authorization model** decides *what* that identity may do. Think of it as the rulebook for the ticket you were handed.

| Model | How access is decided | Typical use |
|-------|----------------------|-------------|
| **RBAC** (Role-Based) | By your assigned role (e.g. "Nurse") | Most businesses |
| **ABAC** (Attribute-Based) | By attributes/conditions (time, location, device) | Fine-grained, dynamic access |
| **MAC** (Mandatory) | By system-enforced labels (Secret, Top Secret) | Military/government |
| **DAC** (Discretionary) | The data owner grants access at their discretion | File sharing on a PC |
| **Rule-Based** | By admin-defined rules (e.g. firewall ACLs) | Network devices |

> 🔑 **In simple terms:** RBAC follows your job title, ABAC follows the situation, MAC follows a classification label the system enforces, DAC lets the owner decide, and rule-based follows fixed admin rules.

### Gap Analysis

> 📺 **Watch this topic —** [Gap Analysis (Professor Messer 1.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/gap-analysis-sy0-701/)

A **gap analysis** compares **where you are now** against **where you need to be**.

Your current security state is one point. A target — a compliance standard or security framework — is the other. The distance between them is the **gap**. Closing those gaps becomes your action plan. It's like measuring your current fitness against a goal before writing a training plan.

The four steps:

1. Pick a benchmark (e.g. NIST CSF, ISO 27001, or your own policy).
2. Assess your current controls honestly.
3. List every gap between current and target.
4. Prioritize and fix (remediate) them.

> 💡 **Tip:** Gap analysis is *not* a one-time event. Re-run it as standards evolve and as your systems change.

### Zero Trust

> 📺 **Watch this topic —** [Zero Trust (Professor Messer 1.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/zero-trust-sy0-701/)

Traditional security trusted anyone *inside* the network — like a castle with a strong outer wall but no locks on the inside doors. **Zero Trust** throws that out. Its motto is **"never trust, always verify."** Every request is authenticated and authorized, every time, no matter where it comes from.

Think of an exclusive club with a bouncer for *every* door, not just the front.

Zero Trust splits the work into two "planes." One decides, one enforces.

**Control Plane** — the brains that make the *decision*:

- **Adjudication** — the act of judging whether a request should be allowed, based on policy and context.
- **Policy Engine** — evaluates the request against the rules and produces a grant/deny decision.
- **Policy Administrator** — carries out the engine's decision by opening or shutting down the connection (it issues the "session token" that lets traffic flow).

**Data Plane** — where the traffic actually flows and the decision is *enforced*:

- **Policy Enforcement Point (PEP)** — the gatekeeper sitting in the traffic path. It turns the connection on or off exactly as the control plane decided. Nothing gets through except what the PEP allows.

You'll also meet a few supporting terms:

- The **implicit trust zone** — the limited area a subject can reach *after* being approved.
- The **subject/system** — who or what is making the request.
- **Continuous evaluation** — trust can be revoked mid-session if something changes.

> 🔑 **Key idea:** The **control plane decides**; the **data plane enforces**. Keep those two roles separate in your head and Zero Trust questions become easy.

### Physical Security

> 📺 **Watch this topic —** [Physical Security (Professor Messer 1.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/physical-security-sy0-701/)

Digital controls are useless if someone can walk in and carry the server out the door. **Physical security** protects the building and the hardware — the fences, guards, and cameras you'd expect around a bank vault.

The table below lists the main controls and what each one is really for.

| Control | What it is | Primarily provides |
|---------|-----------|--------------------|
| **Bollards** | Short, strong posts blocking vehicles | Anti-ramming (deterrent/physical barrier) |
| **Access control vestibule** | A two-door "airlock" — the first door must close before the second opens | Prevents *tailgating* (one badge, two people) |
| **Fencing** | Perimeter barrier | Deterrence + delay |
| **Video surveillance** | CCTV cameras, often recorded | Detection + deterrence + evidence |
| **Security guard** | A trained person on site | Deterrence + judgment + response |
| **Access badge** | ID card/RFID for door readers | Authentication of physical entry |
| **Lighting** | Well-lit areas | Deterrence + better camera footage |
| **Sensors** | Devices that detect movement/entry | Detection |

> 🔑 **In simple terms:** some controls *stop* an intruder (bollards, fencing, vestibule), some *spot* them (cameras, sensors, lighting), and some *do both plus think* (a guard).

Sensors deserve their own breakdown. You must know these four:

| Sensor | Detects by… | Note |
|--------|-------------|------|
| **Infrared** | Body heat/IR changes | Common PIR motion sensors |
| **Pressure** | Weight on a surface/floor mat | Detects someone stepping/standing |
| **Microwave** | Reflected microwave energy (movement) | Covers large areas; can see through some materials |
| **Ultrasonic** | Reflected high-frequency sound | Detects motion and can measure distance |

> ⚠️ **Warning:** An access control vestibule (sometimes called a *mantrap*) is specifically the countermeasure for **tailgating/piggybacking**. Expect a scenario question on this.

> 🖼️ *Suggested image: a labeled diagram of a data-center perimeter showing bollards at the driveway, a fence, a lit parking area, a CCTV camera, and a two-door vestibule at the entrance.*

### Deception & Disruption Technology

> 📺 **Watch this topic —** [Deception and Disruption (Professor Messer 1.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/deception-and-disruption-sy0-701/)

These are traps: fake assets with no legitimate use. Because a real user has no reason to touch them, *any* interaction is almost certainly an attacker. They **detect** intruders and **waste their time** (disruption). Think of a decoy wallet left on a park bench with a tracker inside.

| Term | What it is |
|------|-----------|
| **Honeypot** | A single decoy system made to look like a real, tempting target |
| **Honeynet** | A whole fake *network* of honeypots — more realistic, catches more |
| **Honeyfile** | A bait file (e.g. `passwords.xlsx`) that alerts you if opened/exfiltrated |
| **Honeytoken** | A piece of fake data (fake API key, fake DB record) that alerts if ever used |

> 🔑 **In simple terms:** watch the scale — a honeypot is one machine, a honeynet is many, a honeyfile is a single document, and a honeytoken is one piece of bait data.

> 💡 **Tip:** Legitimate users have no reason to touch any of these, so alerts from them are very **low false-positive** — a huge advantage over normal intrusion alerts.

---

## 3. How It Works (Step by Step) ⚙️

Let's walk a **Zero Trust access request** from start to finish. This one story ties AAA, authorization, and enforcement together.

1. **Request** — A user's laptop (the *subject*) tries to reach an internal payroll app.
2. **Interception** — The request hits the **Policy Enforcement Point (PEP)** in the data plane. The PEP decides nothing itself. It pauses the request and asks the control plane.
3. **Evaluation** — The **Policy Engine** gathers context: Is the user authenticated (AAA)? Is their device healthy? Is it a normal time and location? It compares all this to policy and **adjudicates** — reaches a grant/deny decision.
4. **Administration** — The **Policy Administrator** acts on the decision. If granted, it tells the PEP to open the session and issues a token. If denied, it tells the PEP to block.
5. **Enforcement** — Back in the data plane, the **PEP** opens (or refuses) the connection. Only approved traffic flows, into a limited *implicit trust zone*.
6. **Continuous check** — Trust isn't permanent. If the device's health drops mid-session, the control plane can revoke access.

The map below shows those two planes and the request path between them.

```mermaid
flowchart LR
    subgraph DP["Data Plane (enforce)"]
        SUBJ["Subject / System<br/>(user's laptop)"]
        PEP["Policy Enforcement<br/>Point (PEP)"]
        RES["Protected Resource<br/>(payroll app)"]
    end
    subgraph CP["Control Plane (decide)"]
        PE["Policy Engine<br/>(adjudicates: grant/deny)"]
        PA["Policy Administrator<br/>(opens/closes session)"]
    end
    SUBJ -->|"1. request"| PEP
    PEP -->|"2. ask for decision"| PA
    PA -->|"3. evaluate"| PE
    PE -->|"4. decision"| PA
    PA -->|"5. configure PEP"| PEP
    PEP -->|"6. allow approved traffic"| RES
```

Here's the same exchange as a conversation over time. Notice the PEP never decides on its own.

```mermaid
sequenceDiagram
    participant S as Subject (laptop)
    participant PEP as PEP (data plane)
    participant PA as Policy Administrator
    participant PE as Policy Engine
    participant R as Payroll app
    S->>PEP: 1. Request access
    PEP->>PA: 2. Hold — ask for a decision
    PA->>PE: 3. Please evaluate
    PE->>PE: 4. Adjudicate (AAA + device + context)
    PE-->>PA: 5. Grant / deny
    PA-->>PEP: 6. Configure session
    PEP->>R: 7. Allow approved traffic
    Note over PEP,R: Trust re-checked continuously
```

> 🔑 **Key idea:** Follow the arrows. The request enters the **data plane**, the decision is made in the **control plane**, and the data plane enforces it. The PEP is a dumb gate; the policy engine is the smart judge.

---

## 4. Real-World Examples 🌍

**1. Ransomware vs. Availability (CIA in the news).** In 2021 the Colonial Pipeline in the US was hit by ransomware. The attackers didn't necessarily read the fuel data (confidentiality) — they encrypted systems and made them *unavailable*, forcing a shutdown that caused regional fuel shortages. A textbook reminder that **availability** is a security goal, not just an IT convenience.

**2. Phishing-resistant security keys (authentication).** Google reported that after giving hardware **security keys** (FIDO) to all employees, it had **zero** successful phishing account takeovers. A soft token can be phished through a fake login page. A hardware security key cryptographically checks the real site, so the fake page fails. This is why high-security orgs prefer security keys over SMS or app codes.

**3. Zero Trust in practice (BeyondCorp).** Google's *BeyondCorp* initiative moved the company away from "trust the internal network" toward verifying user + device on every request — a real-world Zero Trust architecture. Employees can work from any network because trust rests on identity and device health, checked every time, not on being "inside."

**4. Honeytokens catching a breach.** Security teams commonly plant a fake AWS access key (a **honeytoken**) in an internal document. The key grants nothing, but the moment anyone *tries* to use it, an alert fires — revealing that an attacker has read internal files, often long before other alarms would.

---

## 5. Tools of the Trade 🧰

This objective is concepts-heavy, so the "tools" are the standards, frameworks, and building blocks that put these ideas into practice.

**Hashing (integrity).** A hash produces a fixed fingerprint you can compare before and after a transfer.

```bash
# Compute a SHA-256 hash of a file (Linux/macOS)
sha256sum installer.iso
# Output: e3b0c442...  installer.iso
# Re-run after download; if the hash matches the vendor's published value, integrity holds.
```

If the two fingerprints match, the file wasn't altered in transit.

**GPG digital signatures (integrity + non-repudiation).**

```bash
# Sign a file with your private key
gpg --detach-sign --armor report.pdf     # creates report.pdf.asc
# Anyone can verify it came from you (and is unchanged):
gpg --verify report.pdf.asc report.pdf
```

Only your private key could create that signature, so you can't later deny signing it — that's non-repudiation.

**NIST CSF (gap analysis benchmark).** The NIST Cybersecurity Framework organizes controls into functions (Govern, Identify, Protect, Detect, Respond, Recover). You score your current maturity against each function, and the shortfalls are your gaps. There's no command — it's a document you assess yourself against.

**NIST SP 800-207 (Zero Trust).** The authoritative Zero Trust Architecture document. It defines the *policy engine*, *policy administrator*, and *policy enforcement point* exactly as this objective lists them — worth knowing by name.

**RADIUS/TACACS+ (the "AAA protocols").** The classic protocols that carry Authentication, Authorization, and Accounting for network devices.

```text
# Conceptual RADIUS flow
[User/Device] --creds--> [NAS / switch] --Access-Request--> [RADIUS server]
                                       <--Access-Accept/Reject--
# Accounting-Start / Accounting-Stop packets log the session (the third "A").
```

---

## 6. Hands-On / Practice 🧪

> Safe & offline: everything below is a paper exercise — no systems to attack, nothing to install.

**Exercise: Map controls to the concept they protect.** For each item, name (a) which CIA letter it primarily defends, and/or (b) which fundamental concept it belongs to. Try before peeking.

| # | Control / scenario | Your answer |
|---|--------------------|-------------|
| 1 | Encrypting a laptop's hard drive | ? |
| 2 | A checksum on a downloaded file | ? |
| 3 | Nightly backups | ? |
| 4 | A two-door vestibule at the data-center entrance | ? |
| 5 | A fake `admin_passwords.txt` that alerts when opened | ? |
| 6 | Requiring a password *and* a phone code | ? |
| 7 | A digital signature on an email | ? |
| 8 | Comparing your controls to ISO 27001 | ? |

**Solutions:**

1. **Confidentiality** — encryption keeps data unreadable to thieves.
2. **Integrity** — a checksum/hash proves the file wasn't altered.
3. **Availability** — backups let you restore and stay operational.
4. **Physical security** → access control **vestibule**, preventing tailgating.
5. **Deception technology** → a **honeyfile**.
6. **Authentication** → **MFA** (two different factor types).
7. **Non-repudiation** (plus integrity + authentication) — the signer can't deny it.
8. **Gap analysis** — measuring current state against a target standard.

> 💡 **Tip:** If you got 6/8 or better, you're ready. If not, re-read the matching part of Section 2 and try again — repetition is how these stick.

---

## 7. Pitfalls & Best Practices ⚠️

**Common mistakes**

- **Forgetting availability is security.** Beginners think "security = keeping secrets." Downtime, ransomware, and DDoS all attack the **A** in CIA.
- **Calling two passwords "MFA."** Multiple factors must come from *different* categories (know / have / are).
- **Trusting the internal network.** The classic "hard shell, soft center" mistake — once past the firewall, an attacker roams freely. Zero Trust fixes this.
- **Confusing the Zero Trust planes.** The **policy engine** decides; the **PEP** enforces. Don't swap them.
- **Vestibule vs. fencing confusion.** A vestibule stops *tailgating*; a fence provides perimeter deterrence/delay. Different jobs.
- **Ignoring biometrics' downside.** You can reset a password; you can't reset a leaked fingerprint. Biometrics are convenient but not revocable.

**Best practices**

- Prefer **phishing-resistant** authentication (hardware security keys / FIDO2) over SMS or even app codes for high-value accounts.
- Turn on **accounting/logging** everywhere — it powers investigations *and* non-repudiation.
- Layer physical controls (**defense in depth**): fence + lighting + camera + vestibule + guard, not just one.
- Deploy **honeytokens** in sensitive datasets — cheap, low-false-positive early warning of a breach.
- Re-run **gap analysis** on a schedule, not once, and prioritize gaps by risk.
- Apply **least privilege** in your authorization model — grant only what the role truly needs.

---

## 8. Key Terms 🔑

| Term | Definition |
|------|------------|
| **CIA Triad** | The three core security goals: Confidentiality, Integrity, Availability. |
| **Confidentiality** | Ensuring only authorized parties can read data. |
| **Integrity** | Ensuring data is accurate and unaltered. |
| **Availability** | Ensuring systems and data are accessible when needed. |
| **Non-repudiation** | Inability to credibly deny having performed an action; provided by digital signatures. |
| **AAA** | Authentication, Authorization, and Accounting. |
| **Authentication** | Proving who (or what) you are. |
| **Authorization** | Determining what an authenticated identity is allowed to do. |
| **Accounting** | Recording/auditing what was done (also called logging/auditing). |
| **Biometrics** | Authentication based on physical traits (fingerprint, face, iris). |
| **Hard authentication token** | A dedicated physical device that produces/holds a secret (e.g. keyfob, smart card). |
| **Soft authentication token** | Software (e.g. an authenticator app) performing the same role on a general device. |
| **Security key** | A hardware authenticator (often FIDO2/WebAuthn) that resists phishing. |
| **MFA** | Multifactor Authentication; combining factors from different categories. |
| **RBAC / ABAC / MAC / DAC** | Role-, Attribute-, Mandatory-, and Discretionary-based authorization models. |
| **Gap analysis** | Comparing current security state to a target/standard to find and close gaps. |
| **Zero Trust** | "Never trust, always verify"; authenticate/authorize every request. |
| **Control Plane** | The Zero Trust component set that *decides* access (adjudication). |
| **Policy Engine** | Evaluates a request against policy and produces the grant/deny decision. |
| **Policy Administrator** | Executes the decision by opening/closing the session. |
| **Data Plane** | Where traffic flows and decisions are *enforced*. |
| **Policy Enforcement Point (PEP)** | The gate that allows/blocks traffic per the control plane. |
| **Access control vestibule** | A two-door airlock that stops tailgating. |
| **Bollard** | A post that blocks vehicles. |
| **Honeypot / Honeynet / Honeyfile / Honeytoken** | Decoy system / decoy network / bait file / bait data used to detect and disrupt attackers. |

---

## 9. Summary & Takeaways ✅

- The **CIA triad** — Confidentiality, Integrity, Availability — is the goal behind every security control; **non-repudiation** adds "you can't deny you did it."
- **AAA** runs in order: prove identity (**authentication**), grant access (**authorization**), record activity (**accounting**).
- People authenticate with factors (know/have/are); **security keys** are the most phishing-resistant, **biometrics** are convenient but not revocable, and MFA needs *different* factor categories.
- **Systems** authenticate too — via certificates, machine accounts, and 802.1X — and **authorization models** (RBAC, ABAC, MAC, DAC, rule-based) decide what's allowed.
- **Gap analysis** measures current vs. target state so you know exactly what to fix.
- **Zero Trust** removes implicit trust: the **control plane** (policy engine + administrator, doing adjudication) *decides*, and the **data plane** (PEP) *enforces*.
- **Physical security** layers bollards, vestibules, fencing, lighting, cameras, guards, badges, and sensors (infrared, pressure, microwave, ultrasonic).
- **Deception tech** (honeypot, honeynet, honeyfile, honeytoken) traps attackers with very low false positives.

**Further reading:** CompTIA Security+ SY0-701 Objective 1.2; NIST SP 800-207 (Zero Trust Architecture); NIST Cybersecurity Framework (CSF); NIST SP 800-63 (Digital Identity Guidelines).

> 📝 **Exam tip:** When a Zero Trust question describes a component, decide first whether it *decides* (control plane: policy engine/administrator) or *enforces* (data plane: PEP) — that single distinction answers most of them.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What do the three letters in the CIA triad stand for?

- A. Control, Integrity, Access
- B. Confidentiality, Integrity, Availability
- C. Confidentiality, Identity, Authorization
- D. Cryptography, Integrity, Accounting

<details><summary>Answer</summary>

**B.** The CIA triad is Confidentiality, Integrity, and Availability — the three core goals of information security.

</details>

**Q2.** Which of the three authentication factor families corresponds to "something you are"?

- A. Knowledge
- B. Possession
- C. Inherence
- D. Location

<details><summary>Answer</summary>

**C.** Inherence = something you are (fingerprint, face, iris). Knowledge is "know," possession is "have."

</details>

**Q3.** In AAA, which step answers the question "What did you actually do?"

- A. Authentication
- B. Authorization
- C. Accounting
- D. Adjudication

<details><summary>Answer</summary>

**C.** Accounting (also called auditing/logging) records activity so it can be reviewed later.

</details>

**Q4.** What is a honeytoken?

- A. A whole fake network of decoy systems
- B. A single decoy machine made to look tempting
- C. A piece of fake data (like a fake API key) that alerts if ever used
- D. A bait file that alerts when opened

<details><summary>Answer</summary>

**C.** A honeytoken is fake data (fake API key, fake DB record). A honeynet is a network, a honeypot is one system, and a honeyfile is a bait file.

</details>

**Q5.** What is the motto of Zero Trust?

- A. "Trust but verify"
- B. "Never trust, always verify"
- C. "Defense in depth"
- D. "Least privilege first"

<details><summary>Answer</summary>

**B.** Zero Trust's motto is "never trust, always verify" — every request is authenticated and authorized every time.

</details>

### 🟡 Medium

**Q6.** Why do two passwords NOT count as multifactor authentication?

- A. Passwords are never allowed as a factor
- B. MFA requires factors from different categories, and both passwords are "something you know"
- C. MFA requires at least three factors
- D. Passwords are a possession factor, not knowledge

<details><summary>Answer</summary>

**B.** MFA combines factors from *different* categories; two passwords are both knowledge factors, so it's still single-factor.

</details>

**Q7.** According to the notes, a digital signature delivers which three things at once?

- A. Confidentiality, availability, and accounting
- B. Integrity, authentication, and non-repudiation
- C. Encryption, hashing, and key exchange
- D. Authorization, auditing, and adjudication

<details><summary>Answer</summary>

**B.** A digital signature provides integrity (unaltered), authentication (who signed), and non-repudiation (can't deny it).

</details>

**Q8.** In Zero Trust, what is the role of the Policy Enforcement Point (PEP)?

- A. It evaluates requests against policy and decides grant/deny
- B. It issues the session token
- C. It sits in the traffic path and turns the connection on/off as the control plane decided
- D. It adjudicates based on context

<details><summary>Answer</summary>

**C.** The PEP is the gatekeeper in the data plane; it enforces but does not decide — the control plane makes the decision.

</details>

**Q9.** Which authorization model decides access by system-enforced labels like Secret and Top Secret?

- A. RBAC
- B. DAC
- C. MAC
- D. Rule-Based

<details><summary>Answer</summary>

**C.** MAC (Mandatory Access Control) uses system-enforced classification labels, typically in military/government settings.

</details>

**Q10.** What is the specific countermeasure for tailgating/piggybacking?

- A. Fencing
- B. Bollards
- C. An access control vestibule (mantrap)
- D. Lighting

<details><summary>Answer</summary>

**C.** A two-door access control vestibule (mantrap) is the specific control for tailgating — a fence provides perimeter deterrence/delay, a different job.

</details>

### 🔴 Difficult

**Q11.** A ransomware attack encrypts a company's files and forces a shutdown without the attackers reading any data. Which part of the CIA triad was primarily attacked?

- A. Confidentiality
- B. Integrity
- C. Availability
- D. Non-repudiation

<details><summary>Answer</summary>

**C.** As in the Colonial Pipeline example, the systems were made unavailable; the data wasn't necessarily read (confidentiality) or altered (integrity).

</details>

**Q12.** A user's laptop tries to reach an internal payroll app under Zero Trust. Order the components that act on the request.

- A. PEP intercepts → Policy Engine evaluates/adjudicates → Policy Administrator acts → PEP enforces
- B. Policy Engine intercepts → PEP evaluates → Policy Administrator enforces
- C. Policy Administrator intercepts → PEP evaluates → Policy Engine enforces
- D. PEP evaluates and enforces on its own without the control plane

<details><summary>Answer</summary>

**A.** The PEP pauses and asks the control plane; the Policy Engine adjudicates; the Policy Administrator carries out the decision; the PEP then enforces it.

</details>

**Q13.** Google reported zero successful phishing account takeovers after issuing hardware security keys. Why does a hardware security key beat a soft token against a fake login page?

- A. The key uses a longer password
- B. The key cryptographically checks the exact website it's talking to, so the fake page fails
- C. The key cannot be lost or stolen
- D. Soft tokens don't rotate their codes

<details><summary>Answer</summary>

**B.** A hardware security key (FIDO2/WebAuthn) verifies the real site, so a phishing page can't complete the login; a soft token's code can be relayed through a fake page.

</details>

**Q14.** A security team plants a fake AWS access key inside an internal document and it grants no real access. What is the main advantage the notes highlight for this approach?

- A. It encrypts the document
- B. It provides very low false-positive early warning, since legitimate users have no reason to touch it
- C. It authenticates the user who opens the file
- D. It performs a gap analysis automatically

<details><summary>Answer</summary>

**B.** Because no real user would use the fake key, any use is almost certainly an attacker — a very low false-positive alert (deception/honeytoken advantage).

</details>

**Q15.** An organization wants to measure how far its current controls fall short of ISO 27001 before writing a remediation plan. Which fundamental concept describes this exercise, and is it a one-time task?

- A. Zero Trust; yes, one-time
- B. Gap analysis; no, it should be re-run as standards and systems change
- C. AAA; yes, one-time
- D. Non-repudiation; no, continuous

<details><summary>Answer</summary>

**B.** Comparing current state to a target standard is gap analysis, and the notes stress it is not a one-time event — re-run it as things evolve.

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
