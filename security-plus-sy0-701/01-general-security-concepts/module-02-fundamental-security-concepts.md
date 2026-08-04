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

Imagine you own a small shop. You want three things to be true about it. First, only the right people can see what's inside the safe (that's **confidentiality**). Second, nobody sneaks in and swaps your real cash for fake bills (that's **integrity**). Third, the shop is actually *open* when customers show up (that's **availability**). Those three wishes — kept secret, kept correct, kept reachable — are the foundation of every security decision ever made. Security professionals shorten them to the **CIA triad**.

The rest of this module is about the ideas that grow out of that foundation. How do you *prove* who someone is before letting them into the safe (AAA)? How do you figure out how far your shop is from being "secure enough" (gap analysis)? What if you stop trusting anyone by default, even people already inside (Zero Trust)? And how do you protect the physical building — the doors, fences, and cameras (physical security)? Finally, what if you leave out a fake safe full of marked bills just to catch the thief (deception technology)?

None of this requires a technical background yet. Every term below is defined the first time it appears. Take it slowly — these concepts show up on nearly every page of the exam and in every real security job. Getting them solid now makes everything later much easier.

> 🔑 **Key idea:** Almost every control, policy, and tool you'll ever meet exists to protect one or more of *confidentiality, integrity,* and *availability*. When in doubt, ask "which letter of CIA does this defend?"

---

## 2. Core Concepts 📚

### The CIA Triad

> 📺 **Watch this topic —** [The CIA Triad (Professor Messer 1.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/the-cia-triad-sy0-701/)

The **CIA triad** is the three-part goal of all information security. (No relation to the spy agency — it's an acronym.)

| Letter | Property | Plain meaning | Broken when… | Example control |
|--------|----------|---------------|--------------|-----------------|
| **C** | **Confidentiality** | Only authorized people can read the data | A hacker reads customer credit cards | Encryption, access control |
| **I** | **Integrity** | Data stays accurate and unaltered | An attacker changes a bank balance | Hashing, digital signatures |
| **A** | **Availability** | Data/systems are reachable when needed | A ransomware attack locks all files | Backups, redundancy, DDoS protection |

- **Confidentiality** means keeping secrets secret. The main tools are **encryption** (scrambling data so only someone with the key can read it) and access controls (only letting the right accounts in).
- **Integrity** means data is *trustworthy* — it hasn't been changed by accident or by an attacker. We verify it with **hashing** (a math function that turns any file into a short fixed-length fingerprint; change one byte and the fingerprint changes completely).
- **Availability** means the system is up and usable. Downtime is a security failure too — a website that's offline provides zero value. We defend it with backups, redundant hardware, and load balancing.

### Non-repudiation

> 📺 **Watch this topic —** [Non-repudiation (Professor Messer 1.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/non-repudiation-sy0-701/)

**Non-repudiation** means someone *cannot credibly deny* that they performed an action. If you sign a contract with a witnessed pen signature, you can't later claim "that wasn't me." In the digital world, we get non-repudiation from **digital signatures** — a signature created with a private key that only you hold. Because only your key could have produced it, you can't repudiate (deny) it.

> 💡 **Tip:** Non-repudiation depends on both **integrity** (the message wasn't altered) and **authentication** (we know who signed). A digital signature provides all three at once.

### AAA — Authentication, Authorization, Accounting

> 📺 **Watch this topic —** [Authentication, Authorization, and Accounting (Professor Messer 1.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/authentication-authorization-and-accounting-sy0-701/)

**AAA** is the framework for controlling and tracking access. The three A's happen in order:

| Step | Question it answers | Everyday analogy |
|------|--------------------|------------------|
| **Authentication** | "Who are you, and can you prove it?" | Showing your ID at the door |
| **Authorization** | "What are you allowed to do?" | Your ticket says balcony, not backstage |
| **Accounting** | "What did you actually do?" | The security log of when you entered and left |

**Accounting** (sometimes called *auditing* or *logging*) records activity so you can review it later — critical for investigations and for non-repudiation.

#### Authenticating people

People prove identity using one or more **authentication factors**:

| Factor type | "Something you…" | Examples |
|-------------|------------------|----------|
| Knowledge | know | password, PIN |
| Possession | have | security key, token, phone |
| Inherence | are | fingerprint, face, iris |

- **Biometrics** authenticate *who you are* physically — fingerprint readers, facial recognition, iris/retina scans, voice recognition. Strengths: hard to steal or forget. Weaknesses: you can't "change" your fingerprint if it leaks, and readers can produce false accepts/rejects.
- **Hard authentication tokens** are physical devices that generate or store a secret — for example a keyfob that shows a rotating 6-digit code, or a smart card. "Hard" = dedicated hardware.
- **Soft authentication tokens** are software that does the same job on a general-purpose device — an authenticator app on your phone (e.g. a TOTP app showing rotating codes). Cheaper and convenient, but only as safe as the phone it runs on.
- **Security keys** are small hardware devices (often USB/NFC) built on standards like **FIDO2/WebAuthn**. You tap or plug in the key to log in. They strongly resist phishing because the key checks the exact website it's talking to.

> 📝 **Exam tip:** **Multifactor authentication (MFA)** means combining factors from *different* categories (e.g. password + phone code). Two passwords are NOT MFA — that's still just "something you know."

#### Authenticating systems

People aren't the only things that log in — servers, devices, and services must prove *their* identity to each other too. This is usually done with:

- **Digital certificates** — a file, signed by a trusted authority, that vouches for a system's identity (the basis of HTTPS).
- **Machine/device accounts** and pre-shared keys.
- **802.1X** port-based network access control, where a device authenticates before it's allowed onto the network.

This prevents a rogue laptop or spoofed server from silently joining the environment.

#### Authorization models

Once identity is proven, an **authorization model** decides *what* the identity may do:

| Model | How access is decided | Typical use |
|-------|----------------------|-------------|
| **RBAC** (Role-Based) | By your assigned role (e.g. "Nurse") | Most businesses |
| **ABAC** (Attribute-Based) | By attributes/conditions (time, location, device) | Fine-grained, dynamic access |
| **MAC** (Mandatory) | By system-enforced labels (Secret, Top Secret) | Military/government |
| **DAC** (Discretionary) | The data owner grants access at their discretion | File sharing on a PC |
| **Rule-Based** | By admin-defined rules (e.g. firewall ACLs) | Network devices |

### Gap Analysis

> 📺 **Watch this topic —** [Gap Analysis (Professor Messer 1.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/gap-analysis-sy0-701/)

A **gap analysis** compares **where you are now** (your current security state) against **where you need to be** (a target, such as a compliance standard or a security framework). The difference is the **gap** — and closing those gaps becomes your action plan.

1. Pick a benchmark (e.g. NIST CSF, ISO 27001, or your own policy).
2. Assess your current controls honestly.
3. List every gap between current and target.
4. Prioritize and remediate.

> 💡 **Tip:** Gap analysis is *not* a one-time event. You re-run it as standards evolve and as your systems change.

### Zero Trust

> 📺 **Watch this topic —** [Zero Trust (Professor Messer 1.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/zero-trust-sy0-701/)

Traditional security trusted anyone *inside* the network — like a castle with a strong wall but no locks on the inside doors. **Zero Trust** throws that out. Its motto is **"never trust, always verify."** Every request is authenticated and authorized, every time, regardless of where it comes from. Zero Trust splits the work into two "planes":

**Control Plane** — the brains that make the *decision*:

- **Adjudication** — the act of judging/deciding whether a request should be allowed, based on policy and context.
- **Policy Engine** — the component that evaluates the request against the rules and produces a grant/deny decision.
- **Policy Administrator** — the component that carries out the engine's decision by establishing or shutting down the connection (issuing the "session token" that lets traffic flow).

**Data Plane** — where the traffic actually flows and the decision is *enforced*:

- **Policy Enforcement Point (PEP)** — the gatekeeper sitting in the traffic path that turns the connection on or off according to what the control plane decided. Nothing gets through except what the PEP allows.

Supporting concepts you'll see alongside these: the **implicit trust zone** (the limited area a subject can reach *after* approval), the **subject/system** (who/what is requesting), and continuous evaluation (trust can be revoked mid-session).

> 🔑 **Key idea:** The **control plane decides**; the **data plane enforces**. Keep those two roles separate in your head and Zero Trust questions become easy.

### Physical Security

> 📺 **Watch this topic —** [Physical Security (Professor Messer 1.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/physical-security-sy0-701/)

Digital controls are useless if someone can walk in and steal the server. **Physical security** protects the building and hardware.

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

**Sensor types** you must know:

| Sensor | Detects by… | Note |
|--------|-------------|------|
| **Infrared** | Body heat/IR changes | Common PIR motion sensors |
| **Pressure** | Weight on a surface/floor mat | Detects someone stepping/standing |
| **Microwave** | Reflected microwave energy (movement) | Covers large areas; can see through some materials |
| **Ultrasonic** | Reflected high-frequency sound | Detects motion and can measure distance |

> ⚠️ **Warning:** An access control vestibule (sometimes called a *mantrap*) is specifically the countermeasure for **tailgating/piggybacking**. Expect a scenario question on this.

### Deception & Disruption Technology

> 📺 **Watch this topic —** [Deception and Disruption (Professor Messer 1.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/deception-and-disruption-sy0-701/)

These are traps: fake assets that have no legitimate use, so *any* interaction is almost certainly an attacker. They **detect** intruders and **waste their time** (disruption).

| Term | What it is |
|------|-----------|
| **Honeypot** | A single decoy system made to look like a real, tempting target |
| **Honeynet** | A whole fake *network* of honeypots — more realistic, catches more |
| **Honeyfile** | A bait file (e.g. `passwords.xlsx`) that alerts you if opened/exfiltrated |
| **Honeytoken** | A piece of fake data (fake API key, fake DB record) that alerts if ever used |

> 💡 **Tip:** Because legitimate users have no reason to touch these, alerts from them are very **low false-positive** — a huge advantage over normal intrusion alerts.

---

## 3. How It Works (Step by Step) ⚙️

Let's walk a **Zero Trust access request** from start to finish, because it ties AAA, authorization, and enforcement together.

1. **Request** — A user's laptop (the *subject*) tries to reach an internal payroll app.
2. **Interception** — The request hits the **Policy Enforcement Point (PEP)** in the data plane. The PEP does *not* decide anything itself; it pauses the request and asks the control plane.
3. **Evaluation** — The **Policy Engine** gathers context: Is the user authenticated (AAA)? Is their device healthy? Is it a normal time/location? It compares all this to policy and **adjudicates** — reaches a grant/deny decision.
4. **Administration** — The **Policy Administrator** acts on the decision. If granted, it tells the PEP to open the session and issues a token; if denied, it tells the PEP to block.
5. **Enforcement** — Back in the data plane, the **PEP** opens (or refuses) the connection. Only approved traffic flows, into a limited *implicit trust zone*.
6. **Continuous check** — Trust isn't permanent. If the device's health drops mid-session, the control plane can revoke access.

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

> 🔑 **Key idea:** Follow the arrows: the request enters the **data plane**, the decision is made in the **control plane**, and the data plane enforces it. The PEP is a dumb gate; the policy engine is the smart judge.

---

## 4. Real-World Examples 🌍

**1. Ransomware vs. Availability (CIA in the news).** In 2021 the Colonial Pipeline in the US was hit by ransomware. Attackers didn't necessarily read the fuel data (confidentiality) — they encrypted systems and made them *unavailable*, forcing a shutdown that caused regional fuel shortages. It's a textbook reminder that **availability** is a security goal, not just an IT convenience.

**2. Phishing-resistant security keys (authentication).** Google publicly reported that after issuing hardware **security keys** (FIDO) to all employees, it had **zero** successful account takeovers from phishing. A soft token can be phished via a fake login page; a hardware security key cryptographically checks the real site, so the fake page fails. This is why high-security orgs prefer security keys over SMS or app codes.

**3. Zero Trust in practice (BeyondCorp).** Google's *BeyondCorp* initiative moved the company away from "trust the internal network" toward per-request verification of user + device — a real-world Zero Trust architecture. Employees can work from any network because trust is based on identity and device posture, evaluated every time, not on being "inside."

**4. Honeytokens catching a breach.** Security teams commonly plant a fake AWS access key (a **honeytoken**) in an internal document. The key grants nothing, but the moment anyone *tries* to use it, an alert fires — revealing that an attacker has read internal files, often long before other alarms would.

---

## 5. Tools of the Trade 🧰

For a concepts-heavy objective, the "tools" are the standards, frameworks, and building blocks that implement these ideas.

**Hashing (integrity).** A hash produces a fixed fingerprint you can compare before and after transfer.

```bash
# Compute a SHA-256 hash of a file (Linux/macOS)
sha256sum installer.iso
# Output: e3b0c442...  installer.iso
# Re-run after download; if the hash matches the vendor's published value, integrity holds.
```

The two fingerprints matching means the file wasn't altered in transit.

**GPG digital signatures (integrity + non-repudiation).**

```bash
# Sign a file with your private key
gpg --detach-sign --armor report.pdf     # creates report.pdf.asc
# Anyone can verify it came from you (and is unchanged):
gpg --verify report.pdf.asc report.pdf
```

Because only your private key could create that signature, you can't later deny signing it — that's non-repudiation.

**NIST CSF (gap analysis benchmark).** The NIST Cybersecurity Framework organizes controls into functions (Govern, Identify, Protect, Detect, Respond, Recover). You score your current maturity against each and the shortfalls are your gaps. No command — it's a document/framework you assess against.

**NIST SP 800-207 (Zero Trust).** The authoritative Zero Trust Architecture document. It defines the *policy engine*, *policy administrator*, and *policy enforcement point* exactly as this objective lists them — worth knowing by name.

**RADIUS/TACACS+ (the "AAA protocols").** These are the classic protocols that carry Authentication, Authorization, and Accounting for network devices.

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
- **Calling two passwords "MFA."** Multiple factors must be from *different* categories (know / have / are).
- **Trusting the internal network.** The classic "hard shell, soft center" mistake — once past the firewall, an attacker roams freely. Zero Trust fixes this.
- **Confusing the Zero Trust planes.** The **policy engine** decides; the **PEP** enforces. Don't swap them.
- **Vestibule vs. fencing confusion.** A vestibule stops *tailgating*; a fence provides perimeter deterrence/delay. Different jobs.
- **Ignoring biometrics' downside.** You can reset a password; you can't reset a leaked fingerprint. Biometrics are convenient but not revocable.

**Best practices**

- Prefer **phishing-resistant** authentication (hardware security keys / FIDO2) over SMS or even app codes for high-value accounts.
- Enable **accounting/logging** everywhere — it powers investigations *and* non-repudiation.
- Combine physical controls in layers (**defense in depth**): fence + lighting + camera + vestibule + guard, not just one.
- Deploy **honeytokens** in sensitive datasets — cheap, low-false-positive early warning of a breach.
- Re-run **gap analysis** on a schedule, not once, and prioritize gaps by risk.
- Apply **least privilege** in your authorization model — grant only what the role truly needs.

---

## 8. Key Terms 🔑

**CIA Triad** — the three core security goals: Confidentiality, Integrity, Availability.
**Confidentiality** — ensuring only authorized parties can read data.
**Integrity** — ensuring data is accurate and unaltered.
**Availability** — ensuring systems and data are accessible when needed.
**Non-repudiation** — inability to credibly deny having performed an action; provided by digital signatures.
**AAA** — Authentication, Authorization, and Accounting.
**Authentication** — proving who (or what) you are.
**Authorization** — determining what an authenticated identity is allowed to do.
**Accounting** — recording/auditing what was done (also called logging/auditing).
**Biometrics** — authentication based on physical traits (fingerprint, face, iris).
**Hard authentication token** — a dedicated physical device that produces/holds a secret (e.g. keyfob, smart card).
**Soft authentication token** — software (e.g. an authenticator app) performing the same role on a general device.
**Security key** — a hardware authenticator (often FIDO2/WebAuthn) that resists phishing.
**MFA** — Multifactor Authentication; combining factors from different categories.
**RBAC / ABAC / MAC / DAC** — Role-, Attribute-, Mandatory-, and Discretionary-based authorization models.
**Gap analysis** — comparing current security state to a target/standard to find and close gaps.
**Zero Trust** — "never trust, always verify"; authenticate/authorize every request.
**Control Plane** — the Zero Trust component set that *decides* access (adjudication).
**Policy Engine** — evaluates a request against policy and produces the grant/deny decision.
**Policy Administrator** — executes the decision by opening/closing the session.
**Data Plane** — where traffic flows and decisions are *enforced*.
**Policy Enforcement Point (PEP)** — the gate that allows/blocks traffic per the control plane.
**Access control vestibule** — a two-door airlock that stops tailgating.
**Bollard** — a post that blocks vehicles.
**Honeypot / Honeynet / Honeyfile / Honeytoken** — decoy system / decoy network / bait file / bait data used to detect and disrupt attackers.

---

## 9. Summary & Takeaways ✅

- The **CIA triad** — Confidentiality, Integrity, Availability — is the goal behind every security control; **non-repudiation** adds "you can't deny you did it."
- **AAA** runs in order: prove identity (**authentication**), grant access (**authorization**), and record activity (**accounting**).
- People authenticate with factors (know/have/are); **security keys** are the most phishing-resistant, **biometrics** are convenient but not revocable, and MFA needs *different* factor categories.
- **Systems** authenticate too — via certificates, machine accounts, and 802.1X — and **authorization models** (RBAC, ABAC, MAC, DAC, rule-based) decide what's allowed.
- **Gap analysis** measures current vs. target state so you know exactly what to fix.
- **Zero Trust** removes implicit trust: the **control plane** (policy engine + administrator, doing adjudication) *decides*, and the **data plane** (PEP) *enforces*.
- **Physical security** layers bollards, vestibules, fencing, lighting, cameras, guards, badges, and sensors (infrared, pressure, microwave, ultrasonic).
- **Deception tech** (honeypot, honeynet, honeyfile, honeytoken) traps attackers with very low false positives.

**Further reading:** CompTIA Security+ SY0-701 Objective 1.2; NIST SP 800-207 (Zero Trust Architecture); NIST Cybersecurity Framework (CSF); NIST SP 800-63 (Digital Identity Guidelines).

> 📝 **Exam tip:** When a Zero Trust question describes a component, decide first whether it *decides* (control plane: policy engine/administrator) or *enforces* (data plane: PEP) — that single distinction answers most of them.
