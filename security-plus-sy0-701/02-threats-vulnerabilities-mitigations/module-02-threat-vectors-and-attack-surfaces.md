# Threat Vectors and Attack Surfaces 🎯

> **What you'll learn:** the difference between an **attack surface** (everything an attacker *could* target) and a **threat vector** (the specific *route* they use to get in), plus every common vector on SY0-701 Objective 2.2 — from phishing emails to USB drops to supply-chain compromise.
> **Prerequisites:** the earlier modules; basic computer literacy.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Threats, Vulnerabilities & Mitigations (Domain 2.0) | 2.2 | Module 02 — Threat Vectors and Attack Surfaces | Level 1 |

---

> 📺 **Watch — Professor Messer's free SY0-701 videos for objective 2.2** [![Watch on YouTube](https://img.shields.io/badge/%E2%96%B6_Watch_on_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/common-threat-vectors-sy0-701/)
>
> - [Common Threat Vectors — 2.2](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/common-threat-vectors-sy0-701/)
> - [Phishing — 2.2](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/phishing-sy0-701/)
> - [Impersonation — 2.2](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/impersonation-sy0-701/)
> - [Watering Hole Attacks — 2.2](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/watering-hole-attacks-sy0-701/)
> - [Other Social Engineering Attacks — 2.2](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/other-social-engineering-attacks-sy0-701/)

---

## 1. In Plain English 🗣️

Picture your house.

The **attack surface** is every possible way a burglar could get in. The front door. The back door. Every window. The garage, the chimney, the doggie flap, even the spare key under the mat. Add them all up and that's your attack surface. A tiny cabin with one door has a small one. A mansion with fifty windows has a huge one.

A **threat vector** (also called an *attack vector*) is narrower. It's the one route the burglar actually used — "they climbed in through the unlocked kitchen window." That window was part of your attack surface all along. The vector is just the fact that a real intruder picked it as their way in.

So the two ideas connect like this. Your attack surface is *all* your exposures. A threat vector is *one* of them being used as a door. Shrink the surface — board up windows you don't need — and you cut the number of doors an attacker can choose from. That's why security teams talk endlessly about "reducing the attack surface." Fewer doors, fewer ways in.

> 🖼️ *Suggested image: a simple house cutaway with every door, window, chimney, and vent labeled "attack surface," and one glowing arrow through an open window labeled "threat vector."*

> 🔑 **Key idea:** *Attack surface = everything that could be targeted. Threat vector = how they actually got in.* The exam loves testing whether you can tell these two apart, so lock it in now.

Why care as a beginner? Because almost every breach you'll ever read about started with *one vector* — a clicked email link, a plugged-in USB stick, a forgotten open port. Learn to name the vectors, and you can start defending against them.

---

## 2. Core Concepts 📚

### Attack surface vs. threat vector (the master distinction)

> 📺 **Watch this topic —** [Common Threat Vectors (Professor Messer 2.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/common-threat-vectors-sy0-701/)

The **attack surface** is the whole set of points where someone could try to break in, steal data, or cause harm. That includes hardware, software, the network, and *people*. Every open port, every running service, every user account, every third-party connection, and every employee who can be tricked — it all counts.

A **threat vector** is the path or method an attacker uses to reach a target and deliver something malicious. Think of one specific pathway *across* that surface.

> 🔑 **In simple terms:** the surface is *where and what* an attacker could hit. The vector is *how* they actually hit it.

Here's the difference side by side. The table shows the same two ideas in a house analogy and a real IT example.

| Concept | What it is | House analogy | Real-world example |
|---------|-----------|---------------|--------------------|
| **Attack surface** | All the places an attacker *could* strike | Every door and window on a house | 200 open ports + 5,000 employees + 3 vendor APIs |
| **Threat vector** | The one route actually used | The single unlocked window they climbed through | A phishing email carrying malware |

The one thing to remember: a vector is *how*; the surface is *where and what*. "Reducing the attack surface" — turning off unused services, deleting old accounts — *removes vectors before an attacker can ever reach for them*.

> 💡 **Tip:** Every time you disable something you don't need, you don't just fix one problem — you delete a whole future vector.

The rest of this section walks through every vector CompTIA lists for Objective 2.2. There are a lot, so here's the whole family on one map before we dive in:

```mermaid
mindmap
  root((Threat Vectors))
    Message-based
      Email
      SMS
      Instant Messaging
    File-and-media
      Image files
      Malicious files
    Voice calls
      Vishing
    Physical
      Removable USB devices
    Software
      Client-based agent
      Agentless
      Unsupported / EOL
    Network
      Wireless Wi-Fi
      Wired
      Bluetooth
      Open service ports
      Default credentials
    Supply chain
      MSPs
      Vendors
      Suppliers
    Human / social engineering
      Phishing
      Pretexting
      Impersonation
      Watering hole
```

### Message-based vectors (email, SMS, instant messaging)

Messaging is the **most common** way attacks get delivered. It reaches humans directly, and it's cheap.

- **Email** — the classic vector. It carries bad links, weaponized attachments, and social-engineering lures. It's the single most-used entry point in real breaches.
- **SMS (text messaging)** — texts with bad links or urgent lures. Attacks over SMS have their own name: **smishing** (covered below).
- **Instant messaging (IM)** — Slack, Teams, WhatsApp, Signal, and the like. Attackers abuse the trust of a familiar chat app to send links or files — often after taking over a real coworker's account.

### Image-based vectors

Images aren't always just pictures. A specially crafted image file can hide an exploit that fires when a buggy image-viewing program opens it. An image can also carry hidden data through **steganography** (concealing information inside the pixels). A booby-trapped image on a website or inside a document becomes a delivery mechanism.

> 🔑 **In simple terms:** a picture can be a smuggler's suitcase — the harmless-looking image hides something dangerous.

### File-based vectors

Any file type can carry a payload. Examples: Office documents with malicious **macros** (mini-programs that run inside the document), PDFs with embedded scripts, ZIP files hiding a program, and disguised extensions — a file that looks like `invoice.pdf` but is really `invoice.pdf.exe`. Think of the file as an envelope and the payload as the letter bomb inside. Opening it runs the attack.

### Voice call vectors

These are attacks delivered by phone. The attacker calls pretending to be IT support, a bank, or an executive, and talks the victim into handing over a password or doing something risky. Voice-based phishing has its own name: **vishing** (voice + phishing).

### Removable device vectors

USB flash drives, external hard drives, even charging cables. The classic move is the **USB drop**: leave infected drives in a parking lot and wait for a curious employee to plug one in. It can auto-run malware or pretend to be a keyboard and type commands on its own. Removable media walks right past your network defenses — it comes in the front door, in someone's pocket.

### Vulnerable software: client-based vs. agentless

Software with known flaws is a standing invitation. For the exam, two management models matter. Think of it as a security guard *stationed inside each shop* versus one *watching all the shops from a central control room*.

The table compares where the software lives and what that means for keeping it patched.

| Model | How software runs | Attack-surface implication |
|-------|-------------------|---------------------------|
| **Client-based** | A dedicated **agent** (a piece of client software) is installed on each device | Must be patched on *every* device; unpatched agents can be exploited, but you get consistent local control |
| **Agentless** | No installed client; it runs from a browser or is managed remotely | Nothing to patch on the device, but you depend on the central service's security and its network access |

The one thing to remember: client-based puts a guard in every room; agentless watches from one room. Either can be vulnerable — the difference is *where* the software lives and gets patched.

> 📝 **Exam tip:** "Client-based" means an **agent is installed locally**. "Agentless" means **no local agent** (browser-based or remotely managed).

### Unsupported systems and applications

Some software has reached **end-of-life (EOL)** — the vendor has stopped shipping security patches (think of an operating system that's out of support). New flaws keep getting found, but they're **never fixed**. So these systems turn into permanent, growing holes in the attack surface. Old machines that "still work" are a favorite target, precisely because everyone forgets they're there.

### Unsecure networks (wireless, wired, Bluetooth)

- **Wireless (Wi-Fi)** — open or weakly encrypted networks let attackers eavesdrop, set up **rogue / evil-twin access points** (fake Wi-Fi that looks like the real one), and intercept traffic.
- **Wired** — an attacker with physical access to a live network jack can plug in and sit inside your LAN, skipping the perimeter entirely.
- **Bluetooth** — short range, but still exploitable: **bluejacking** (sending unwanted messages to a device), **bluesnarfing** (stealing data off a device), and pairing abuse. Leaving Bluetooth set to "discoverable" widens the surface.

### Open service ports

Every network service listens on a **port** (a numbered channel — HTTP on 80, RDP on 3389, and so on). An **open port** exposed to the internet is a literal doorway. Attackers scan for them nonstop. A forgotten open RDP or database port is one of the most common ways breaches start. Closing unused ports is a direct way to shrink the surface.

> 🔑 **In simple terms:** a port is a numbered door on your computer. An open one that nobody's watching is a door left unlocked.

### Default credentials

Devices and software often ship with a **default username and password**, like `admin`/`admin`. Never changed? Then anyone who knows the defaults — and they're published online — can log straight in. Routers, IoT cameras, and databases are the usual offenders.

> ⚠️ **Warning:** Default credentials are like leaving the key in the front-door lock. Attackers keep public lists of them and try them first.

### Supply chain (MSPs, vendors, suppliers)

You don't just have to secure yourself. You also inherit the risk of everyone you depend on.

- **Managed Service Providers (MSPs)** — outside firms with deep, trusted access to your systems. Compromise the MSP, and the attacker inherits access to *all* of its clients.
- **Vendors** — software and hardware suppliers. A malicious or hacked update pushed through a trusted vendor infects everyone who installs it.
- **Suppliers** — providers of components and parts. Tampered hardware or firmware can arrive already compromised.

The danger has a name: **transitive trust**. You trust your vendor, so their compromise becomes yours.

> 🔑 **In simple terms:** if you trust a friend and that friend gets tricked, the trickster now reaches you too.

### Human vectors / social engineering

> 📺 **Watch this topic —** [Phishing (Professor Messer 2.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/phishing-sy0-701/)

> 📺 **Watch this topic —** [Impersonation (Professor Messer 2.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/impersonation-sy0-701/)

> 📺 **Watch this topic —** [Watering Hole Attacks (Professor Messer 2.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/watering-hole-attacks-sy0-701/)

> 📺 **Watch this topic —** [Other Social Engineering Attacks (Professor Messer 2.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/other-social-engineering-attacks-sy0-701/)

People are often the easiest "system" to hack. **Social engineering** is the art of manipulating people into breaking security rules. The table below looks dense, but here's the trick: they're all variations of the same move — get a person to trust a lie. Read each row as one flavor of that.

| Vector | What it is |
|--------|-----------|
| **Phishing** | Fraudulent email tricking victims into clicking, logging in to a fake site, or opening malware |
| **Vishing** | Phishing over a **voice call** |
| **Smishing** | Phishing over **SMS** text messages |
| **Misinformation / disinformation** | Spreading false info — *misinformation* is false but not necessarily on purpose; *disinformation* is **deliberately** false to manipulate |
| **Impersonation** | Pretending to be someone else (help desk, executive, delivery driver) to gain trust or access |
| **Business Email Compromise (BEC)** | Attacker uses or spoofs a real/executive email account to trick staff into wiring money or sending data |
| **Pretexting** | Inventing a believable **backstory** ("I'm the auditor and need this file") to justify the request |
| **Watering hole** | Compromising a website the target group is known to visit, so victims infect themselves by browsing normally |
| **Brand impersonation** | Faking a trusted brand's look and emails (a fake "Microsoft" or "PayPal" notice) |
| **Typosquatting** | Registering misspelled domains (`gooogle.com`, `paypa1.com`) to catch mistyped web addresses |

So what ties them all together? The emotions they push on.

> 🔑 **Key idea:** Nearly every human-vector attack pulls on the same four levers — **urgency, authority, fear, and trust**. Spot the *feeling* being manufactured, and you've spotted the attack.

---

## 3. How It Works (Step by Step) ⚙️

Most breaches follow the same repeatable pattern. Here's how an attacker moves from *your attack surface* to *a chosen vector* to *impact*:

1. **Reconnaissance** — the attacker studies the target: scans for open ports, harvests names and emails from LinkedIn, lists vendors and technologies. This is them *mapping your attack surface*.
2. **Vector selection** — they pick the easiest, cheapest way in. Usually a *human* vector (phishing) or a *technical* one (an open port, default credentials, an unpatched EOL system).
3. **Delivery** — they push the payload down that vector: a phishing email, a smishing text, a dropped USB, or a direct connection to an open service.
4. **Exploitation** — the victim clicks, plugs in, or logs in — or the vulnerable software is exploited. The attacker gets a foothold.
5. **Impact & expansion** — malware runs, credentials are stolen, and the attacker moves deeper (this spreading is called *lateral movement*), often opening new vectors from the inside.

Notice the split: steps 1–2 are all about the **attack surface** (what's available), while steps 3–4 are the **threat vector** in action (the route actually used).

This flowchart traces one attacker's path from mapping the surface to landing an impact:

```mermaid
flowchart LR
    A["Attacker"] --> B["1. Recon: map the attack surface"]
    B --> C{"2. Pick a threat vector"}
    C -->|Human| D["Phishing / Vishing / Smishing"]
    C -->|Software| E["Unpatched or EOL system"]
    C -->|Network| F["Open port / Unsecure Wi-Fi"]
    C -->|Physical| G["Dropped USB device"]
    C -->|Third party| H["Supply chain / MSP"]
    D --> I["3-4. Deliver + Exploit"]
    E --> I
    F --> I
    G --> I
    H --> I
    I --> J["5. Impact: foothold, theft, spread"]
```

The picture makes the core relationship visual: the **surface** (a whole cloud of possible entry points) narrows down to a **single chosen vector**, which delivers the attack.

Here's the same story as a timeline, so the *order* of events sticks:

```mermaid
timeline
    title Anatomy of a breach
    Recon : Scan ports, harvest emails, list vendors
    Choose vector : Pick the cheapest way in
    Deliver : Send phishing / drop USB / connect to open port
    Exploit : Victim clicks or software is exploited
    Impact : Foothold, data theft, lateral movement
```

---

## 4. Real-World Examples 🌍

**Business Email Compromise (a realistic scenario).** An attacker researches a mid-size company and learns the CFO's name and the finance clerk's email, then spoofs the CFO's address. During a week the CFO is known (from social media) to be traveling, the clerk gets an urgent email: "I'm stuck in meetings — wire $58,000 to this new supplier account today, I'll explain later." The lure stacks three levers: **authority** (the boss), **urgency** (today), and **pretexting** (a plausible story). No malware, no exploit — just a human vector. BEC losses run into the billions each year precisely because they need no technical exploit.

**Supply-chain compromise (SolarWinds, 2020).** Attackers broke into the build system of SolarWinds' Orion network-management software and slipped a backdoor into a legitimate, digitally signed update. Roughly 18,000 organizations installed the poisoned update through their normal, trusted patching process. This is the textbook **supply-chain / vendor** vector: the victims did everything "right" — they patched — yet the trusted update itself was the weapon.

**USB drop (a classic penetration-test technique).** In authorized red-team tests, testers scatter USB drives in a target's parking lot and lobby. Studies and real assessments keep finding that a large share get plugged into work machines out of pure curiosity. A drive set up to pretend it's a keyboard can type commands the moment it's inserted — a pure **removable-device** vector that skips the network entirely.

This exchange shows how quiet a BEC attack can be — no malware, no alarms, just a conversation:

```mermaid
sequenceDiagram
    participant A as Attacker (spoofs CFO)
    participant C as Finance Clerk
    participant B as Bank
    A->>C: "Urgent — wire $58,000 to new supplier today"
    C->>C: Trusts the "boss," feels the urgency
    C->>B: Initiates wire transfer
    B-->>A: Funds land in attacker account
    Note over C,B: No malware. No exploit. Pure human vector.
```

---

## 5. Tools of the Trade 🧰

> ⚠️ **Warning:** These tools are for **authorized testing, lab, and defensive learning only.** Never scan, probe, or send test payloads to systems you don't own or lack written permission to assess.

**Nmap — attack-surface discovery (port/service scanning).** It maps which ports and services are exposed — literally listing out a host's network attack surface.
```bash
# Scan a lab host for open ports and identify the services/versions behind them
nmap -sV 192.168.56.10
```
Each open port in the output is a possible vector. Unexpected ones — an exposed database or RDP — are red flags to close.

**Gophish — phishing simulation (defensive awareness).** An open-source tool to run *authorized* phishing campaigns against your own employees, measure click rates, and train them.
```bash
# Launch the Gophish server; you then build a campaign in its web UI
./gophish
```
The goal here is to *measure and reduce* the human vector — not to attack real people.

**theHarvester — OSINT recon.** OSINT means "open-source intelligence" — info that's publicly available. This tool gathers public emails, subdomains, and hosts for a domain, showing what an attacker would learn about your human and technical attack surface.
```bash
# Enumerate public emails/subdomains for a domain you are authorized to assess
theHarvester -d example.com -b bing
```

**Standards to know:** the **MITRE ATT&CK** framework catalogs real-world attack techniques (its initial-access vectors map directly to this objective), and **NIST SP 800-53** provides the controls used to shrink these attack surfaces.

> 🖼️ *Suggested image: an Nmap terminal screenshot with a few open ports highlighted, captioned "each open port is a possible vector."*

---

## 6. Hands-On / Practice 🧪

> 🧭 **Scope note (level 1):** Do this only against **your own machine or an isolated lab VM** you control. Never scan or probe networks you don't own.

**Goal:** map a host's network attack surface, then identify the vectors it exposes — a realistic, multi-step workflow with expected output and interpretation.

**Step 1 — Set up.** Spin up two VMs on a host-only (isolated) network: your machine and a deliberately vulnerable target (for example, Metasploitable or a fresh test box). Note the target's IP — say `192.168.56.10`.

**Step 2 — Discover the surface.**
```bash
nmap -sV -T4 192.168.56.10
```
*Expected output (shortened):*
```
PORT     STATE SERVICE     VERSION
21/tcp   open  ftp         vsftpd 2.3.4
22/tcp   open  ssh         OpenSSH 4.7
23/tcp   open  telnet      Linux telnetd
3306/tcp open  mysql       MySQL 5.0.51a
```
**Interpret it:** every "open" line is a piece of the attack surface. Ask of each one: *should this really be exposed?*
- Port **23 (Telnet)** — an **unsecure network** protocol (unencrypted); credentials travel in plaintext. A real vector for eavesdropping.
- Port **3306 (MySQL)** exposed to the network — a database that probably still has **default credentials** to test.
- Old versions (`vsftpd 2.3.4`, `OpenSSH 4.7`) — signs of **unsupported / unpatched software** with known flaws.

**Step 3 — Confirm a default-credential vector (lab only).** Try logging in to the exposed service with a known default (for example, `root` / blank password on the lab MySQL). If it works, you've just *demonstrated* the default-credentials vector — the exact thing you'd fix.

**Step 4 — Interpret & shrink the surface.** For each finding, write the fix. The table pairs each problem with its vector type and how you'd close it.

| Finding | Vector class | Mitigation |
|---------|-------------|------------|
| Telnet (23) open | Unsecure network protocol | Disable Telnet; use SSH |
| MySQL (3306) exposed | Open service port | Bind to localhost / firewall it |
| Old service versions | Unsupported software | Patch or upgrade |
| Default DB login works | Default credentials | Set a strong unique password |

**Step 5 — Validate.** Apply one fix (close port 23), then re-run the same `nmap` command. Confirm port 23 no longer shows up. You've just *reduced the attack surface by removing a vector* — the whole point of the module.

> 💡 **Tip:** Rescanning after every fix turns an abstract idea ("shrink the surface") into something you can literally watch disappear from the output.

---

## 7. Pitfalls & Best Practices ⚠️

**Common mistakes (what goes wrong)**
- **Confusing surface with vector on the exam.** If the question asks "how did the attacker get in?" the answer is a *vector* ("phishing email"). "What could be targeted?" is the *surface*.
- **Leaving default credentials.** New IoT devices, routers, and databases shipped with `admin/admin` are trivially exploited.
- **Ignoring EOL systems.** "It still works, so leave it." Unsupported software piles up unpatched holes forever.
- **Forgotten open ports.** A temporary open RDP or database port that outlives its purpose becomes a permanent doorway.
- **Blind trust in vendors/MSPs.** Assuming a signed update or a trusted provider couldn't possibly be the source of a compromise.
- **Treating removable media as harmless.** Plugging in a found USB, or allowing unrestricted USB use on work machines.

**Best practices (detection & prevention)**
- **Reduce the attack surface first:** disable unused services, close unnecessary ports, remove stale accounts, and retire EOL systems.
- **Change every default credential** at deployment; enforce it with policy and scans.
- **Patch continuously** and keep a software inventory so nothing silently drifts out of support.
- **Harden human vectors:** ongoing security-awareness training, phishing simulations, and easy "report" buttons. For BEC, require **out-of-band verification** (call the exec back on a known number) before any wire transfer.
- **Segment networks** so a foothold via one vector can't spread freely; encrypt wireless and turn off Bluetooth you don't need.
- **Vet the supply chain:** vendor risk assessments, least-privilege access for MSPs, and monitoring of third-party integrations.
- **Detect:** watch for port-scan activity, unexpected new open ports, unusual USB insertions (via endpoint tools), and odd logins.

---

## 8. Key Terms 🔑

This table collects every term from the module in one place. Skim it before the exam.

| Term | Definition |
|------|-----------|
| **Attack surface** | The total set of all points (hardware, software, network, human) where an attacker could try to get in or pull out data. |
| **Threat vector (attack vector)** | The specific path or method an attacker uses to reach a target and deliver a payload. |
| **Social engineering** | Manipulating people into breaking security rules or giving up information. |
| **Phishing** | Fraudulent messages (usually email) tricking victims into clicking links, entering credentials, or opening malware. |
| **Vishing** | Phishing done over a **voice call**. |
| **Smishing** | Phishing done over **SMS** text messages. |
| **BEC (Business Email Compromise)** | Fraud using a real or spoofed business/executive email account to trick staff into transferring money or data. |
| **Pretexting** | Using a made-up backstory/scenario to make a malicious request seem legitimate. |
| **Watering hole attack** | Compromising a site the target group visits often, so victims infect themselves. |
| **Typosquatting** | Registering misspelled/look-alike domains to catch mistyped web addresses. |
| **Brand impersonation** | Faking a trusted brand's identity in messages or sites. |
| **Misinformation** | False information (not necessarily on purpose). |
| **Disinformation** | Deliberately false information meant to deceive. |
| **Impersonation** | Pretending to be someone else to gain trust or access. |
| **MSP (Managed Service Provider)** | A third party that manages IT systems with trusted, often deep, access. |
| **Supply chain attack** | Compromising a vendor/supplier/MSP to reach their customers through transitive trust. |
| **Default credentials** | Factory-set usernames/passwords that must be changed. |
| **Open service port** | A network port with a listening service, exposing that service to connection attempts. |
| **EOL (End-of-Life) / unsupported system** | Software that no longer gets vendor security patches. |
| **Client-based** | Software that needs an installed local **agent**. |
| **Agentless** | Software with no local agent (browser-based or remotely managed). |
| **Steganography** | Hiding data inside another file, such as an image. |
| **Removable media** | USB drives and similar devices used as a physical delivery vector. |

---

## 9. Summary & Takeaways ✅

- **Attack surface = everything that could be attacked; threat vector = the specific route used.** Know this distinction cold — it frames the whole objective.
- **Message-based vectors (email, SMS, IM) are the most common** delivery routes; email leads the pack.
- **Files, images, voice calls, and removable devices** are all payload-delivery vectors — anything that reaches a user can carry an attack.
- **Technical exposures** — vulnerable software (client-based vs. agentless), unsupported/EOL systems, unsecure networks (Wi-Fi, wired, Bluetooth), open service ports, and default credentials — all enlarge the surface and should be minimized.
- **Supply-chain vectors (MSPs, vendors, suppliers)** exploit *transitive trust*; a trusted update or provider can be the weapon.
- **Human vectors / social engineering** (phishing, vishing, smishing, BEC, pretexting, impersonation, watering hole, brand impersonation, typosquatting, mis/disinformation) exploit urgency, authority, fear, and trust.
- **The best defense is shrinking the attack surface first** — close ports, patch, retire EOL systems, change defaults, and train people — which removes vectors before attackers can use them.

**Further reading:** CompTIA Security+ SY0-701 Objective 2.2; MITRE ATT&CK (Initial Access tactic); NIST SP 800-53 (security & privacy controls); NIST SP 800-61 (incident handling); OWASP "Attack Surface Analysis" Cheat Sheet.

> 📝 **Exam tip:** When a question describes *how* an attacker got in, it wants a **threat vector**. When it asks *what* could be targeted or *how big* the exposure is, it wants the **attack surface**. And remember: **client-based = installed agent, agentless = no local agent.**

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What is a threat vector (attack vector)?

- A. The total set of all points an attacker could target
- B. The specific path or method an attacker uses to reach a target and deliver a payload
- C. A list of banned IP addresses
- D. A framework for scoring vulnerabilities

<details><summary>Answer</summary>

**B.** A threat vector is the one route actually used; the attack surface is everything that could be targeted.

</details>

**Q2.** Which message-based vector is described as the single most-used entry point in real breaches?

- A. SMS
- B. Instant messaging
- C. Email
- D. Bluetooth

<details><summary>Answer</summary>

**C.** Email is the classic vector and the single most-used entry point in real breaches.

</details>

**Q3.** What is the term for phishing done over SMS text messages?

- A. Vishing
- B. Smishing
- C. Pretexting
- D. Typosquatting

<details><summary>Answer</summary>

**B.** Smishing is phishing over SMS; vishing is over a voice call.

</details>

**Q4.** What does "client-based" software mean for the exam?

- A. No local agent; browser-based or remotely managed
- B. A dedicated agent is installed on each device
- C. Software that only runs in the cloud
- D. Software that is end-of-life

<details><summary>Answer</summary>

**B.** Client-based means an agent is installed locally; agentless means no local agent.

</details>

**Q5.** What is typosquatting?

- A. Faking a trusted brand's emails
- B. Registering misspelled/look-alike domains to catch mistyped addresses
- C. Compromising a website the target visits often
- D. Inventing a backstory to justify a request

<details><summary>Answer</summary>

**B.** Typosquatting registers misspelled domains (like `gooogle.com`, `paypa1.com`) to catch typos.

</details>

### 🟡 Medium

**Q6.** How does "reducing the attack surface" relate to threat vectors?

- A. It creates new vectors for monitoring
- B. It removes vectors before an attacker can ever reach for them
- C. It converts vectors into attack surfaces
- D. It has no effect on vectors

<details><summary>Answer</summary>

**B.** Turning off unused services or deleting old accounts deletes whole future vectors before an attacker can use them.

</details>

**Q7.** What is "transitive trust" in the supply-chain context?

- A. Trusting only certificates from a root CA
- B. You trust a vendor, so their compromise becomes your compromise
- C. Trust that expires after one session
- D. Trusting internal users but not external ones

<details><summary>Answer</summary>

**B.** Transitive trust means if you trust a vendor and they get compromised, the attacker reaches you too.

</details>

**Q8.** What is the difference between misinformation and disinformation?

- A. They are identical terms
- B. Misinformation is deliberately false; disinformation is accidental
- C. Misinformation is false but not necessarily on purpose; disinformation is deliberately false to manipulate
- D. Misinformation only spreads by email

<details><summary>Answer</summary>

**C.** Misinformation isn't necessarily intentional; disinformation is deliberately false and meant to deceive.

</details>

**Q9.** According to the module, nearly every human-vector attack pulls on which four levers?

- A. Speed, stealth, scale, and skill
- B. Urgency, authority, fear, and trust
- C. Money, ideology, revenge, and war
- D. Ports, protocols, patches, and passwords

<details><summary>Answer</summary>

**B.** Social-engineering attacks manufacture urgency, authority, fear, and trust — spot the feeling and you've spotted the attack.

</details>

**Q10.** Why is an EOL (end-of-life) system a growing hole in the attack surface?

- A. It uses too many ports
- B. New flaws keep being found but the vendor never patches them
- C. It cannot run any software
- D. It is always agentless

<details><summary>Answer</summary>

**B.** Once a vendor stops shipping security patches, newly found flaws are never fixed, so the exposure only grows.

</details>

### 🔴 Difficult

**Q11.** A finance clerk gets an urgent email that appears to be from the traveling CFO asking to wire $58,000 to a new supplier "today." No malware is involved. What is this, and which levers does it stack?

- A. Watering hole; scale and speed
- B. Business Email Compromise; authority, urgency, and pretexting
- C. Typosquatting; fear and trust
- D. Vishing; authority and money

<details><summary>Answer</summary>

**B.** This is BEC — a pure human vector stacking authority (the boss), urgency (today), and a plausible pretext.

</details>

**Q12.** In the SolarWinds (2020) attack, ~18,000 organizations were breached even though they "did everything right" by patching. Which vector class does this illustrate?

- A. Removable device
- B. Open service port
- C. Supply-chain / vendor (a trusted signed update was the weapon)
- D. Wireless evil twin

<details><summary>Answer</summary>

**C.** Attackers poisoned a legitimate signed update, so the trusted vendor update itself was the supply-chain vector.

</details>

**Q13.** An Nmap scan shows port 23 open running Telnet. Which vector class does this most directly represent, and what's the fix?

- A. Default credentials; change the password
- B. Unsecure network protocol (credentials in plaintext); disable Telnet and use SSH
- C. Supply chain; vet the vendor
- D. Client-based agent; patch the agent

<details><summary>Answer</summary>

**B.** Telnet is unencrypted so credentials travel in plaintext — an unsecure-network vector; the fix is to disable Telnet and use SSH.

</details>

**Q14.** In authorized red-team tests, testers scatter USB drives in a parking lot and a drive pretends to be a keyboard to type commands on insertion. Which vector is demonstrated, and why is it notable?

- A. Phishing; it needs an email server
- B. Removable device; it skips the network entirely, coming in via a person's pocket
- C. Watering hole; it compromises a shared site
- D. Agentless software; it runs from a browser

<details><summary>Answer</summary>

**B.** This is the removable-device vector, notable because it walks past network defenses physically.

</details>

**Q15.** A question asks "how big is the exposure if we have 200 open ports, 5,000 employees, and 3 vendor APIs?" Is it asking about the attack surface or a threat vector?

- A. A threat vector, because ports are involved
- B. The attack surface, because it describes everything that could be targeted / the size of exposure
- C. Neither — it describes a mitigation
- D. Both equally

<details><summary>Answer</summary>

**B.** Asking *what* could be targeted or *how big* the exposure is means the attack surface; asking *how* an attacker got in means a vector.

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
