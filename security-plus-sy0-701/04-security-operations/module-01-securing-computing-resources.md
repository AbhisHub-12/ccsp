# Securing Computing Resources 🛡️

> **What you'll learn:** how to lock down every kind of computing device — servers, workstations, phones, Wi-Fi, and even industrial controllers — plus how to build and keep secure baselines and how to secure your apps.
> **Prerequisites:** the earlier modules; basic computer literacy.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Security Operations (Domain 4.0) | 4.1 | Module 01 — Securing Computing Resources | Level 2 |

---

> 📺 **Watch — Professor Messer's free SY0-701 videos for objective 4.1** [![Watch on YouTube](https://img.shields.io/badge/%E2%96%B6_Watch_on_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/secure-baselines-sy0-701/)
>
> - [Secure Baselines — 4.1](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/secure-baselines-sy0-701/)
> - [Hardening Targets — 4.1](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/hardening-targets-sy0-701/)
> - [Securing Wireless and Mobile — 4.1](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/securing-wireless-and-mobile-sy0-701/)
> - [Wireless Security Settings — 4.1](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/wireless-security-settings-sy0-701/)
> - [Application Security — 4.1](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/application-security-sy0-701/)

---

## 1. In Plain English 🗣️

Picture moving into a brand-new house. It has a front door — but the door's unlocked, the windows are open, and the last owner left a spare key under the mat. So you add locks, latch the windows, grab that spare key, and turn on an alarm. You didn't build a new house. You just cut down the ways someone could sneak in.

That's what **securing computing resources** means. A device shows up in a convenient-but-insecure default state, and you lock it down.

Every device an organization buys arrives like that unlocked house. A laptop, a phone, a server, a Wi-Fi box, even a thermostat or a factory robot — they all ship with settings picked for *easy setup*, not *strong security*. Default passwords. Extra features switched on. Guest accounts enabled. Attackers know these defaults by heart. So the first job of a security team is to **harden** each device: turn off what isn't needed, turn on the protections, and lock it to a known-good setup.

You can't lock down thousands of devices by hand, one at a time, forever. So the team writes the plan down once. That written plan is a **secure baseline** — a documented "here's how a safe laptop (or server, or phone) should be set up." They push that plan to every device automatically, then keep checking it stays applied.

> 🔑 **Key idea:** Hardening = shrinking the **attack surface** (the total set of ways an attacker could get in). Fewer open doors. No key under the mat.

> 🖼️ *Suggested image: a split "before/after" house — left side wide open (unlocked door, open windows, key under mat), right side locked and alarmed — labelled "default device" vs "hardened device".*

---

## 2. Core Concepts 📚

This objective is a long list of acronyms, and long acronym lists are exactly what make a page feel scary. So before the tables, here's the big picture. Everything in 4.1 fits into six themes. Think of them as six rooms in that house you're securing.

> 🔑 **Key idea:** The six themes are **baselines** (the master plan), **hardening targets** (each type of device), **wireless installation** (where you put the Wi-Fi), **mobile solutions** (managing phones), **wireless security settings** (how Wi-Fi checks who you are), and **application security** (the software on top).

```mermaid
mindmap
  root(("Securing Computing Resources"))
    Secure baselines
      Establish
      Deploy
      Maintain
    Hardening targets
      Workstations / Servers
      Switches / Routers
      Cloud
      ICS / SCADA / RTOS
      Embedded / IoT
    Wireless installation
      Site survey
      Heat map
    Mobile solutions
      MDM
      BYOD / COPE / CYOD
      Connection methods
    Wireless security
      WPA3 / SAE
      AAA / RADIUS
      EAP
    Application security
      Input validation
      Secure cookies
      SAST
      Code signing
      Sandboxing
```

### Secure baselines (establish, deploy, maintain)

> 📺 **Watch this topic —** [Secure Baselines (Professor Messer 4.1)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/secure-baselines-sy0-701/)

A **secure baseline** is a written, approved list of security settings. It's the *minimum* safe setup for a type of system.

> 🔑 **In simple terms:** it's the master checklist for "a properly locked-down Windows laptop" or "a hardened Linux web server" — like a hotel's one standard checklist for how every room should look before a guest arrives.

CompTIA wants you to know three lifecycle stages. Here's each stage, what actually happens in it, and an example.

| Stage | What happens | Example |
|-------|--------------|---------|
| **Establish** | Decide and write down the baseline. Usually built from an industry benchmark. | Adopt the CIS Benchmark for Windows 11 as your standard. |
| **Deploy** | Push the baseline to devices, ideally automatically. | Use Group Policy / MDM / a config tool to apply it to all laptops. |
| **Maintain** | Keep it applied over time; update it as threats change; catch and fix drift. | Scan monthly; devices that drift get re-baselined. |

The one thing to remember: these three stages form a *loop*, not a one-time to-do list. You establish once, deploy everywhere, and maintain forever.

> 💡 **Tip:** **Configuration drift** is when a device slowly wanders away from its baseline — someone installs software, someone flips a setting. It's like a hotel room where guests keep moving the furniture. Maintaining the baseline means spotting that drift and putting the furniture back.

### Hardening targets

> 📺 **Watch this topic —** [Hardening Targets (Professor Messer 4.1)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/hardening-targets-sy0-701/)

**Hardening** means locking down one specific system to shrink its attack surface. *Every* kind of device needs it — but the moves differ by device, the way you'd lock a bank vault differently from a garden shed.

The next table is a big one. Don't try to memorize every cell. Read the middle column ("what it is") first to get your bearings, then the right column for the concrete moves.

| Target | What it is | Key hardening moves |
|--------|-----------|---------------------|
| **Mobile devices** | Phones, tablets | Encryption, screen lock, MDM enrollment, disable sideloading |
| **Workstations** | User desktops/laptops | Patching, antivirus/EDR, disable unused ports, least-privilege accounts, host firewall |
| **Switches** | LAN traffic forwarders | Disable unused ports, port security, disable Telnet (use SSH), VLANs |
| **Routers** | Route between networks | Change defaults, ACLs, disable remote admin over WAN, patch firmware |
| **Cloud infrastructure** | IaaS/PaaS resources | Least-privilege IAM, close public storage buckets, security groups, CSPM tooling |
| **Servers** | App/DB/file servers | Remove unused roles/services, patch, hardened OS, host-based firewall |
| **ICS/SCADA** | Industrial control systems / supervisory control | Network segmentation, isolate from internet, strict change control |
| **Embedded systems** | Purpose-built computers inside other products | Firmware updates, disable debug interfaces |
| **RTOS** | Real-Time Operating System (time-critical, e.g. medical, automotive) | Minimal footprint, segmentation, vendor patches |
| **IoT devices** | Internet-connected everyday things (cameras, sensors) | Change default creds, isolate on separate VLAN, update firmware |

Look for the pattern in the right column. Most devices get the same three core moves: **patch, change defaults, turn off what you don't use.** The oddballs are the last four rows — they lean on *segmentation* instead.

> ⚠️ **Warning:** ICS/SCADA, RTOS, and many IoT/embedded devices often **can't be patched easily or taken offline** — a hospital can't reboot a heart monitor mid-surgery for updates. Since you can't harden them directly, you wall them off with **network segmentation** so a break-in can't spread.

### Wireless installation considerations

> 📺 **Watch this topic —** [Securing Wireless and Mobile (Professor Messer 4.1)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/securing-wireless-and-mobile-sy0-701/)

Before you can *secure* Wi-Fi, you have to *install* it well. You wouldn't hang security cameras before figuring out the blind spots. Two ideas:

- **Site survey** — a physical walk-through of a place to measure existing signals, sources of interference, and where to put access points (APs) for good coverage.
- **Heat map** — a color-coded map of signal strength (red = strong, blue = weak). It shows dead zones, and — more important for security — where the signal leaks *outside* the building. That leak is a real risk: an attacker could connect from the parking lot without ever walking in the door.

> 🖼️ *Suggested image: a floor plan overlaid with a red-to-blue Wi-Fi heat map, with the red (strong) signal bleeding past the exterior wall into a parking lot.*

### Mobile solutions

Phones are the trickiest devices to secure — they're personal, portable, and easily lost. Three ideas tie it together: the tool that manages them, the models for who owns them, and the ways they connect.

- **MDM (Mobile Device Management)** — software that centrally manages, secures, and watches mobile devices. It can force encryption, require a PIN, remote-wipe a lost phone, push apps, and keep work data separate from personal data (**containerization**).
  > 🔑 **In simple terms:** MDM is a remote control for every company phone.
- **Deployment models** — these all answer one question: *who owns the device, and how much control does the company get?* More control usually means less employee freedom, and vice versa.

| Model | Stands for | Who owns it | Trade-off |
|-------|-----------|-------------|-----------|
| **BYOD** | Bring Your Own Device | Employee | Cheap, popular; hardest to secure/control |
| **COPE** | Corporate-Owned, Personally Enabled | Company | Full control; some personal use allowed |
| **CYOD** | Choose Your Own Device | Company (from an approved list) | Balance of choice and control |

Short version: BYOD is the employee's phone (cheap, messy to secure), COPE is the company's phone with a little personal leeway, and CYOD splits the difference.

- **Connection methods** — how mobiles reach the network: **cellular** (carrier data, hardest for an org to monitor), **Wi-Fi** (802.11, common on-site), and **Bluetooth** (short-range peripherals; watch for pairing attacks).

### Wireless security settings

> 📺 **Watch this topic —** [Wireless Security Settings (Professor Messer 4.1)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/wireless-security-settings-sy0-701/)

Once the Wi-Fi is installed, these settings decide who's allowed on and how the traffic is scrambled. Read the table as "the modern secure choice for each job."

| Setting | What it does |
|---------|--------------|
| **WPA3** | Latest Wi-Fi Protected Access. Uses **SAE** (Simultaneous Authentication of Equals) to replace WPA2's weak 4-way handshake, giving each session forward secrecy and resistance to offline password-guessing. |
| **AAA / RADIUS** | **AAA** = Authentication, Authorization, Accounting. **RADIUS** is the protocol/server that provides it. Used in **WPA3-Enterprise** so each user logs in with their *own* credentials instead of a shared Wi-Fi password. |
| **Cryptographic protocols** | The encryption that protects the wireless data — WPA3 uses AES via **CCMP/GCMP**. |
| **Authentication protocols** | How users prove identity, usually **EAP** (Extensible Authentication Protocol) variants like **EAP-TLS** (certificate-based) or **PEAP**. |

> 🔑 **In simple terms:** a shared Wi-Fi password (WPA2-Personal) is like giving every employee the same front-door key. WPA3-Enterprise with RADIUS gives each person their own badge — so you can revoke one person without changing everyone's key.

### Application security

> 📺 **Watch this topic —** [Application Security (Professor Messer 4.1)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/application-security-sy0-701/)

Hardening the hardware isn't enough if the *software* on it is sloppy. These controls secure the applications themselves.

| Control | What it does |
|---------|--------------|
| **Input validation** | Check that user input matches the expected format *before* using it — the #1 defense against injection/XSS. |
| **Secure cookies** | Flags on web cookies: `Secure` (only over HTTPS), `HttpOnly` (JavaScript can't read it), `SameSite` (blocks cross-site sending). |
| **Static code analysis (SAST)** | Automated scanning of *source code* (while it's not running) to find bugs early. |
| **Code signing** | Cryptographically signing software so users can verify it's genuine and unaltered. |
| **Sandboxing** | Running code in a walled-off environment so it can't harm the rest of the system. |
| **Monitoring** | Watching apps in production for errors, attacks, and weird behavior. |

If you remember one row, make it **input validation**. A shop clerk who checks every ID at the counter (validation) stops most trouble before it starts.

---

## 3. How It Works (Step by Step) ⚙️

Let's walk the **secure-baseline lifecycle** for a fleet of corporate laptops — the process that ties this whole objective together. It's the "how a hotel keeps every room to standard" story, told for computers.

1. **Select a source.** The team adopts an industry benchmark (e.g., a CIS Benchmark) as the starting point instead of inventing settings from scratch.
2. **Establish the baseline.** They tailor the benchmark and write it down: disk encryption on, host firewall on, guest account off, minimum password policy, EDR installed, unused services removed.
3. **Deploy automatically.** The baseline is pushed to every laptop with a management tool — Group Policy / Intune / an MDM. No hand-configuration.
4. **Verify.** A configuration scanner checks each device against the baseline and produces a compliance report.
5. **Monitor for drift.** Over time, someone installs unapproved software or turns off the firewall. The scanner flags this **drift**.
6. **Remediate & maintain.** Drifted devices are re-baselined; the baseline itself gets updated when new threats or patches appear. Then the loop repeats.

The diagram below shows why this is a loop, not a line. Notice the two arrows returning to the top: one re-scans after remediation, one updates the baseline itself as threats change.

```mermaid
flowchart LR
    A["Establish baseline<br/>(from CIS benchmark)"] --> B["Deploy via MDM /<br/>Group Policy"]
    B --> C["Scan & verify<br/>compliance"]
    C --> D{"Drift<br/>detected?"}
    D -- "No" --> E["Continue<br/>monitoring"]
    D -- "Yes" --> F["Remediate<br/>(re-apply baseline)"]
    E --> C
    F --> C
    B --> G["Update baseline<br/>as threats change"]
    G --> B
```

Now zoom in on one piece of the wireless story: how a user actually logs onto a hardened **WPA3-Enterprise** network. This is the "badge at the door" idea in motion. Watch where RADIUS and each letter of AAA fit — Authentication, then Authorization, then Accounting.

```mermaid
sequenceDiagram
    participant U as User device
    participant AP as Access Point
    participant R as RADIUS server
    U->>AP: Connect + start EAP
    AP->>R: Forward credentials (EAP over RADIUS)
    R->>R: Authenticate (check identity)
    R->>R: Authorize (what access is allowed)
    R-->>AP: Accept + session keys
    AP-->>U: Grant access (encrypted session)
    R->>R: Accounting (log the session)
```

> 💡 **Tip:** The access point never checks the password itself — it just relays the conversation to RADIUS. That's the whole point: the "brains" of authentication live on one central server, so you manage every user in one place.

---

## 4. Real-World Examples 🌍

**Mirai botnet (2016) — why IoT hardening matters.** The Mirai malware scanned the internet for IoT devices (cameras, routers, DVRs) still using factory-default usernames and passwords. It logged in with those defaults, took over hundreds of thousands of devices, and used them to launch one of the largest DDoS attacks ever recorded, briefly knocking major websites offline. The fix is basic hardening most owners skipped: change default credentials and update firmware. (Remember the "key under the mat" — Mirai just walked in.)

**Stuxnet — ICS/SCADA and the case for segmentation.** Stuxnet was malware that targeted industrial control systems running centrifuges. It reached systems that were supposedly isolated, showing why ICS/SCADA environments need strict segmentation, removable-media control, and change management. You can't just slap antivirus on them and patch them like a laptop.

**Wi-Fi leaking to the parking lot.** A retail company ran a site survey and produced a heat map after complaints about a slow connection. The heat map showed strong Wi-Fi bleeding well past the store into the parking lot — an attacker could sit in a car and attack the network. The fix combined a physical change (lowering AP transmit power / repositioning) with a security upgrade to WPA3-Enterprise, so a shared password alone wasn't enough.

---

## 5. Tools of the Trade 🧰

> Use all of the following only on systems you own or are authorized to configure.

**CIS Benchmarks / STIGs** — published, community-vetted secure baselines for operating systems, browsers, and cloud services. You adopt one as your starting baseline instead of guessing.

**OpenSCAP** — scans a system against a baseline and reports how compliant it is. Example run against a profile:

```bash
oscap xccdf eval --profile <profile_id> --results scan-results.xml ssg-rhel9-ds.xml
```
This checks the host against the named security profile and writes findings to `scan-results.xml`, so you can see exactly which baseline rules pass or fail.

**Host firewall (built into the OS)** — part of workstation/server hardening; block everything not needed. Example (Linux `ufw`):

```bash
sudo ufw default deny incoming   # block all inbound by default
sudo ufw allow 22/tcp            # allow only SSH
sudo ufw enable
```
Default-deny is the hardening principle in one line: start closed, open only what's required.

**Secure cookie flags (application security)** — set on the web server / app response:

```http
Set-Cookie: session=abc123; Secure; HttpOnly; SameSite=Strict
```
`Secure` = HTTPS only; `HttpOnly` = hidden from JavaScript (blocks cookie theft via XSS); `SameSite=Strict` = not sent on cross-site requests (blocks CSRF).

**Static code analysis (SAST)** — a scanner reads source code for flaws. Conceptual command:

```bash
sast-scanner scan ./src --report findings.json
```
It flags issues like missing input validation *before* the app is ever deployed.

---

## 6. Hands-On / Practice 🧪

> ⚠️ **Warning:** Do this only on a **lab VM or a device you own**. Snapshot the VM first so you can roll back.

**Level-2 challenge — establish, deploy, verify, and check a baseline.** Chain the steps; adapt commands to your OS.

1. **Establish.** Download the right CIS Benchmark for your lab OS (or the matching SCAP content). Pick 5 concrete rules to enforce, e.g.:
   - Disk encryption enabled
   - Host firewall enabled, default-deny inbound
   - Guest account disabled
   - Automatic updates enabled
   - Password minimum length ≥ 14
2. **Deploy.** Apply those 5 settings on the VM (Group Policy / config script / manual). Record what you changed.
3. **Verify (validation step — required at Level 2).** Run a compliance scan and confirm your 5 rules now **pass**:
   ```bash
   oscap xccdf eval --profile <profile_id> --results before.xml <scap_content>
   ```
4. **Induce drift.** Deliberately break one rule — turn off the host firewall.
5. **Re-scan and detect.** Run the scan again into `after.xml` and confirm the firewall rule now **fails**. Diff the two reports.
6. **Remediate.** Re-apply the baseline (re-enable the firewall), scan a third time, and confirm it passes again.

**Expected result / how to read it:** Step 3 should show 5 passing rules; step 5 should show exactly *one* new failure (the firewall), proving your scanner detects drift; step 6 should return to all-pass. If step 5's failure count isn't exactly one, something else drifted too — investigate before continuing. You've now run the full **establish → deploy → verify → detect drift → maintain** loop by hand.

**Bonus:** repeat the idea for a phone using an MDM trial — enroll a device, push a policy requiring a PIN and encryption, then trigger a test remote-lock.

---

## 7. Pitfalls & Best Practices ⚠️

**Baselines**
- ❌ Setting a baseline once and never re-scanning — drift makes it meaningless. ✅ Scan on a schedule and automate remediation.
- ❌ Building baselines from scratch. ✅ Start from a vetted benchmark (CIS/STIG) and tailor it.

**Hardening targets**
- ❌ Trying to patch/antivirus ICS/SCADA and RTOS like normal PCs — they often can't take it. ✅ Segment and isolate them instead.
- ❌ Leaving default credentials on routers, switches, IoT, and embedded devices. ✅ Change every default and turn off unused services/ports.
- ❌ Managing switches/routers over Telnet (plaintext). ✅ Use SSH.

**Wireless**
- ❌ Cranking up AP power for coverage without a site survey — signal leaks outside the building. ✅ Survey, build a heat map, tune placement/power.
- ❌ Using WPA2 with one shared password for a whole company. ✅ Use WPA3-Enterprise with RADIUS so each user has unique credentials.

**Mobile**
- ❌ Allowing BYOD with no MDM and no containerization — company data mixes with personal apps. ✅ Enforce MDM policy and separate work data.

**Application security**
- ❌ Trusting user input, or validating only on the client side (attackers bypass the browser). ✅ Always validate server-side.
- ❌ Cookies without `Secure`/`HttpOnly`/`SameSite`. ✅ Set all three.
- ❌ Shipping unsigned code or running untrusted code directly. ✅ Code-sign releases; sandbox untrusted code.

> 📝 **Exam tip:** Two words solve a surprising number of 4.1 questions. If the device *can't* be patched → **segmentation**. If the setting is a default → **change it**.

---

## 8. Key Terms 🔑

| Term | Definition |
|------|------------|
| **Hardening** | Applying security measures to reduce a system's attack surface. |
| **Attack surface** | The total set of points where an attacker could try to enter or extract data. |
| **Secure baseline** | Documented minimum secure configuration for a class of system. |
| **Configuration drift** | Gradual divergence of a system from its approved baseline. |
| **MDM (Mobile Device Management)** | Software to centrally secure and manage mobile devices. |
| **BYOD / COPE / CYOD** | Mobile deployment models: Bring Your Own Device / Corporate-Owned, Personally Enabled / Choose Your Own Device. |
| **Containerization (mobile)** | Separating corporate and personal data on one device. |
| **Site survey** | Physical assessment of a location for wireless signal and interference. |
| **Heat map** | Color-coded map of wireless signal strength/coverage. |
| **WPA3** | Latest Wi-Fi Protected Access standard; uses SAE for stronger handshakes. |
| **SAE (Simultaneous Authentication of Equals)** | WPA3 handshake resistant to offline password attacks. |
| **AAA** | Authentication, Authorization, Accounting. |
| **RADIUS** | Protocol/server that provides AAA for network access. |
| **EAP** | Extensible Authentication Protocol; framework for authentication methods (e.g., EAP-TLS). |
| **ICS / SCADA** | Industrial Control Systems / Supervisory Control and Data Acquisition. |
| **RTOS (Real-Time Operating System)** | OS for time-critical, deterministic tasks. |
| **IoT** | Internet of Things; internet-connected everyday devices. |
| **Embedded system** | A purpose-built computer built into a larger product. |
| **Input validation** | Checking input against expected format before use. |
| **Secure cookie** | Web cookie with `Secure`, `HttpOnly`, and/or `SameSite` flags set. |
| **SAST (static code analysis)** | Scanning source code (not running) for vulnerabilities. |
| **Code signing** | Cryptographically signing software to prove authenticity and integrity. |
| **Sandboxing** | Isolating code execution to contain potential harm. |

---

## 9. Summary & Takeaways ✅

- **Hardening reduces the attack surface** — turn off what you don't need, turn on protections, remove defaults. Every device class needs it.
- **Secure baselines** follow a lifecycle: **establish → deploy → maintain**, and maintaining means catching and fixing **configuration drift**.
- **Hardening targets differ:** patch and firewall workstations/servers/mobiles; but for **ICS/SCADA, RTOS, embedded, and IoT** you often rely on **segmentation and isolation** because they can't be patched normally.
- **Wireless installation** starts with a **site survey** and a **heat map** so signal doesn't leak outside your walls.
- **Mobile solutions** = **MDM** to enforce policy, deployment models **BYOD/COPE/CYOD** (control vs. cost trade-off), and connection methods **cellular/Wi-Fi/Bluetooth**.
- **Wireless security** = **WPA3** with strong crypto, and **AAA via RADIUS + EAP** for per-user enterprise logins instead of a shared password.
- **Application security** stacks multiple controls: **input validation, secure cookies, SAST, code signing, sandboxing, and monitoring**.

**Further reading:** CompTIA Security+ SY0-701 Objective 4.1; NIST SP 800-123 (server security) and NIST SP 800-124 (mobile device security); CIS Benchmarks and DISA STIGs; OWASP Secure Coding Practices and OWASP Application Security Verification Standard (ASVS).

> 📝 **Exam tip:** When a question describes a device you *can't* patch or take offline (ICS/SCADA, older IoT, embedded/RTOS), the expected answer is almost always **network segmentation/isolation**, not patching or antivirus.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** According to the module, what does "hardening" mean?

- A. Encrypting all data at rest on a device
- B. Applying security measures to reduce a system's attack surface
- C. Backing up a device before it is deployed
- D. Installing every available feature so the device is fully capable

<details><summary>Answer</summary>

**B.** Hardening = shrinking the attack surface by turning off what isn't needed and locking to a known-good setup.

</details>

**Q2.** What are the three lifecycle stages of a secure baseline that CompTIA wants you to know?

- A. Establish, Deploy, Maintain
- B. Plan, Build, Test
- C. Acquire, Assign, Dispose
- D. Identify, Protect, Recover

<details><summary>Answer</summary>

**A.** The baseline lifecycle is Establish → Deploy → Maintain, and it forms a loop, not a one-time task.

</details>

**Q3.** What handshake does WPA3 use to replace WPA2's weak 4-way handshake?

- A. EAP-TLS
- B. RADIUS
- C. SAE (Simultaneous Authentication of Equals)
- D. CCMP

<details><summary>Answer</summary>

**C.** WPA3 uses SAE, which gives forward secrecy and resistance to offline password-guessing.

</details>

**Q4.** What does the acronym AAA stand for in wireless security?

- A. Authentication, Access, Auditing
- B. Authorization, Accounting, Availability
- C. Authentication, Authorization, Accounting
- D. Access, Authentication, Availability

<details><summary>Answer</summary>

**C.** AAA = Authentication, Authorization, Accounting; RADIUS is the protocol/server that provides it.

</details>

**Q5.** Which mobile deployment model means "Bring Your Own Device"?

- A. COPE
- B. CYOD
- C. MDM
- D. BYOD

<details><summary>Answer</summary>

**D.** BYOD is the employee's own device — cheap and popular, but the hardest to secure and control.

</details>

### 🟡 Medium

**Q6.** Why does the module say ICS/SCADA, RTOS, and many IoT/embedded devices rely on segmentation rather than direct hardening?

- A. They are already secure by default and need no hardening
- B. They often can't be patched easily or taken offline, so you wall them off instead
- C. Segmentation is cheaper than patching
- D. They use proprietary operating systems that resist all malware

<details><summary>Answer</summary>

**B.** Since you can't patch or reboot them safely (e.g., a heart monitor mid-surgery), you contain a break-in with network segmentation.

</details>

**Q7.** In a WPA3-Enterprise login, what role does the access point play?

- A. It checks the user's password directly against a local database
- B. It relays the EAP conversation to the RADIUS server, which does the authentication
- C. It generates the session keys and stores all user credentials
- D. It performs accounting but not authentication

<details><summary>Answer</summary>

**B.** The AP never checks the password itself — it forwards credentials to RADIUS, keeping the authentication "brains" on one central server.

</details>

**Q8.** How does a WPA3-Enterprise setup with RADIUS improve on a WPA2-Personal shared password?

- A. It removes the need for any encryption
- B. It lets you revoke one user without changing everyone's key
- C. It makes the Wi-Fi signal reach farther
- D. It eliminates the need for a site survey

<details><summary>Answer</summary>

**B.** Per-user credentials are like personal badges — revoke one without changing the shared "front-door key" for everyone.

</details>

**Q9.** Why is a heat map more than just a coverage tool from a security standpoint?

- A. It encrypts the wireless signal
- B. It shows where the signal leaks outside the building, where an attacker could connect from the parking lot
- C. It authenticates users before they join
- D. It measures CPU load on the access points

<details><summary>Answer</summary>

**B.** The security-relevant insight is signal bleed past exterior walls — a real attack vector from outside.

</details>

**Q10.** What is the relationship between the `HttpOnly` cookie flag and XSS attacks?

- A. It forces the cookie to be sent only over HTTPS
- B. It blocks the cookie from being sent on cross-site requests
- C. It hides the cookie from JavaScript, blocking cookie theft via XSS
- D. It signs the cookie so it can't be tampered with

<details><summary>Answer</summary>

**C.** `HttpOnly` prevents JavaScript from reading the cookie, defeating cookie theft through XSS.

</details>

### 🔴 Difficult

**Q11.** A hospital runs an older heart monitor that cannot be rebooted for patching and has no antivirus support. What is the expected control?

- A. Install EDR and schedule nightly patch windows
- B. Enroll it in MDM and force full-disk encryption
- C. Isolate it with network segmentation so a compromise can't spread
- D. Change its default password and enable a host firewall

<details><summary>Answer</summary>

**C.** When a device can't be patched or taken offline, the module's rule is segmentation/isolation — the "can't patch it → wall it off" pattern.

</details>

**Q12.** A monthly compliance scan shows a laptop that previously passed now fails the host-firewall rule because a user turned it off. What phase of the baseline lifecycle caught this, and what is it called?

- A. Establish caught new-baseline creation
- B. Deploy caught a failed push
- C. Maintain caught configuration drift
- D. Establish caught a false positive

<details><summary>Answer</summary>

**C.** The Maintain stage catches configuration drift — the device wandering from its approved baseline — and triggers re-baselining.

</details>

**Q13.** During the hands-on lab you induce drift by disabling the firewall, rescan, and the report shows three new failures instead of one. What does the module tell you to do?

- A. Accept it, since more failures means a more thorough scan
- B. Investigate before continuing, because something else drifted too
- C. Re-run the establish step from scratch
- D. Ignore the extra two and remediate only the firewall

<details><summary>Answer</summary>

**B.** The expected result is exactly one new failure; more than one means additional drift you must investigate.

</details>

**Q14.** A retail store's Wi-Fi is bleeding into the parking lot and uses one shared WPA2 password company-wide. Which combined fix does the module describe?

- A. Raise AP transmit power and rotate the shared password weekly
- B. Lower/reposition AP power (physical change) plus upgrade to WPA3-Enterprise so a shared password alone isn't enough
- C. Switch to WPA2-Personal with a longer password and add a captive portal
- D. Disable the SSID broadcast and rely on MAC filtering

<details><summary>Answer</summary>

**B.** The real-world fix pairs a physical change (lower power / reposition) with WPA3-Enterprise so per-user credentials replace the shared key.

</details>

**Q15.** The Mirai botnet (2016) took over hundreds of thousands of IoT devices. According to the module, what basic hardening step would have prevented most of those takeovers?

- A. Enabling WPA3 on the devices' Wi-Fi
- B. Running SAST on the device firmware
- C. Changing default credentials (and updating firmware)
- D. Installing MDM on each camera and DVR

<details><summary>Answer</summary>

**C.** Mirai logged in with factory-default usernames/passwords — the fix owners skipped was changing default credentials and updating firmware ("Mirai just walked in").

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
