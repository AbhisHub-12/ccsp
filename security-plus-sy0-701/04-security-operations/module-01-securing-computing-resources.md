# Securing Computing Resources 🛡️

> **What you'll learn:** how to harden and secure every kind of computing device — from servers and workstations to phones, Wi-Fi, and industrial controllers — plus how to build and keep secure baselines and secure your applications.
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

Imagine you just moved into a brand-new house. Out of the box, it has a front door, but the door is unlocked, the windows are open, and the previous owner left spare keys under the mat. To make it safe, you install locks, close and latch the windows, take away the spare keys, and maybe add an alarm. You didn't build a new house — you *reduced the ways someone could get in*. That's exactly what **securing computing resources** means: taking a device that ships in a convenient-but-insecure default state and locking it down.

Every device an organization owns — a laptop, a phone, a server in a data center, a Wi-Fi access point, even a thermostat or a factory robot controller — arrives with settings chosen for *easy setup*, not *strong security*. Default passwords, extra services turned on, guest accounts enabled. Attackers know these defaults, so the very first thing security teams do is **harden** each device: turn off what isn't needed, turn on protections, and lock everything down to a known-good configuration.

To do that at scale (thousands of devices), you can't lock each one down by hand every time. So teams write down a **secure baseline** — a documented "this is how a safe laptop/server/phone should be configured" — then push that baseline to every device automatically and keep checking that it stays applied.

> 🔑 **Key idea:** Hardening = reducing the attack surface. The *attack surface* is the total set of ways an attacker could get in. Fewer open doors, fewer keys under the mat.

---

## 2. Core Concepts 📚

This objective is a big list. We'll group it into six themes: **baselines**, **hardening targets**, **wireless installation**, **mobile solutions**, **wireless security settings**, and **application security**.

### Secure baselines (establish, deploy, maintain)

> 📺 **Watch this topic —** [Secure Baselines (Professor Messer 4.1)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/secure-baselines-sy0-701/)

A **secure baseline** is a documented, approved set of security settings that defines the *minimum* acceptable configuration for a type of system. Think of it as the master checklist for "a properly locked-down Windows workstation" or "a hardened Linux web server."

There are three lifecycle stages CompTIA wants you to know:

| Stage | What happens | Example |
|-------|--------------|---------|
| **Establish** | Decide and document the baseline. Often built from an industry benchmark. | Adopt the CIS Benchmark for Windows 11 as your standard. |
| **Deploy** | Push the baseline to devices, ideally automatically. | Use group policy / MDM / a config tool to apply it to all laptops. |
| **Maintain** | Keep it applied over time; update it as threats change; detect and fix drift. | Scan monthly; devices that drift get re-baselined. |

> 💡 **Tip:** **Configuration drift** is when a device slowly diverges from its baseline (someone installs software, changes a setting). Maintaining the baseline means detecting and correcting that drift.

### Hardening targets

> 📺 **Watch this topic —** [Hardening Targets (Professor Messer 4.1)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/hardening-targets-sy0-701/)

**Hardening** means applying security measures to a specific system to reduce its attack surface. *Every* category of device needs it, but the techniques differ:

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

> ⚠️ **Warning:** ICS/SCADA, RTOS, and many IoT/embedded devices often **can't be patched easily or taken offline**. Because you can't harden them directly, you protect them with **network segmentation** — isolating them so a compromise can't spread.

### Wireless installation considerations

> 📺 **Watch this topic —** [Securing Wireless and Mobile (Professor Messer 4.1)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/securing-wireless-and-mobile-sy0-701/)

Before you can *secure* Wi-Fi, you have to *install* it well. Two concepts:

- **Site survey** — a physical walk-through of a location to measure existing signals, sources of interference, and where to place access points (APs) for good coverage.
- **Heat map** — a color-coded map of signal strength (red = strong, blue = weak). It shows dead zones and areas where signal leaks *outside* the building (a security concern, since attackers could connect from the parking lot).

### Mobile solutions

- **MDM (Mobile Device Management)** — software that centrally manages, secures, and monitors mobile devices. It can enforce encryption, require a PIN, remote-wipe a lost phone, push apps, and separate work data from personal data (**containerization**).
- **Deployment models** — who owns the device and how much control the company has:

| Model | Stands for | Who owns it | Trade-off |
|-------|-----------|-------------|-----------|
| **BYOD** | Bring Your Own Device | Employee | Cheap, popular; hardest to secure/control |
| **COPE** | Corporate-Owned, Personally Enabled | Company | Full control; some personal use allowed |
| **CYOD** | Choose Your Own Device | Company (from an approved list) | Balance of choice and control |

- **Connection methods** — how mobiles reach the network: **cellular** (carrier data, hardest for an org to monitor), **Wi-Fi** (802.11, common on-site), and **Bluetooth** (short-range peripherals; watch for pairing attacks).

### Wireless security settings

> 📺 **Watch this topic —** [Wireless Security Settings (Professor Messer 4.1)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/wireless-security-settings-sy0-701/)

| Setting | What it does |
|---------|--------------|
| **WPA3** | Latest Wi-Fi Protected Access. Uses **SAE** (Simultaneous Authentication of Equals) to replace WPA2's weak 4-way handshake, giving each session forward secrecy and resistance to offline password-guessing. |
| **AAA / RADIUS** | **AAA** = Authentication, Authorization, Accounting. **RADIUS** is the protocol/server that provides it. Used in **WPA3-Enterprise** so each user logs in with their *own* credentials instead of a shared Wi-Fi password. |
| **Cryptographic protocols** | The encryption used to protect the wireless data — WPA3 uses AES via **CCMP/GCMP**. |
| **Authentication protocols** | How users prove identity, typically **EAP** (Extensible Authentication Protocol) variants like **EAP-TLS** (certificate-based) or **PEAP**. |

### Application security

> 📺 **Watch this topic —** [Application Security (Professor Messer 4.1)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/application-security-sy0-701/)

Securing the *software* running on all those devices:

| Control | What it does |
|---------|--------------|
| **Input validation** | Check that user input matches expected format *before* using it — the #1 defense against injection/XSS. |
| **Secure cookies** | Flags on web cookies: `Secure` (only over HTTPS), `HttpOnly` (JavaScript can't read it), `SameSite` (blocks cross-site sending). |
| **Static code analysis (SAST)** | Automated scanning of *source code* (not running) to find vulnerabilities early. |
| **Code signing** | Cryptographically signing software so users can verify it's genuine and unaltered. |
| **Sandboxing** | Running code in an isolated environment so it can't harm the rest of the system. |
| **Monitoring** | Watching apps in production for errors, attacks, and abnormal behavior. |

---

## 3. How It Works (Step by Step) ⚙️

Let's walk through the **secure-baseline lifecycle** as it plays out for a fleet of corporate laptops — the process that ties this whole objective together.

1. **Select a source.** The team adopts an industry benchmark (e.g., a CIS Benchmark) as the starting point rather than inventing settings from scratch.
2. **Establish the baseline.** They tailor the benchmark to their needs and document it: disk encryption on, host firewall on, guest account off, minimum password policy, EDR installed, unused services removed.
3. **Deploy automatically.** The baseline is pushed to every laptop using a management tool — Group Policy / Intune / an MDM. No hand-configuration.
4. **Verify.** A configuration scanner checks each device against the baseline and produces a compliance report.
5. **Monitor for drift.** Over time, someone installs unapproved software or disables the firewall. The scanner flags this **drift**.
6. **Remediate & maintain.** Drifted devices are re-baselined; the baseline itself is updated when new threats or patches appear. Then the loop repeats.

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

Here's how a user authenticates to a hardened **WPA3-Enterprise** wireless network, showing where RADIUS and EAP fit:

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

---

## 4. Real-World Examples 🌍

**Mirai botnet (2016) — why IoT hardening matters.** The Mirai malware scanned the internet for IoT devices (cameras, routers, DVRs) still using factory-default usernames and passwords. It logged in with those defaults, enslaved hundreds of thousands of devices, and used them to launch one of the largest DDoS attacks ever recorded, briefly knocking major websites offline. The fix is basic hardening most owners skipped: change default credentials and update firmware.

**Stuxnet — ICS/SCADA and the case for segmentation.** Stuxnet was malware that targeted industrial control systems running centrifuges. It reached systems that were supposedly isolated, showing why ICS/SCADA environments need strict segmentation, removable-media control, and change management — you can't just install antivirus and patch them like a laptop.

**Wi-Fi leaking to the parking lot.** A retail company ran a site survey and produced a heat map after complaints of a slow connection. The heat map revealed strong Wi-Fi signal bleeding well past the store into the parking lot — an attacker could sit in a car and attempt to attack the network. The fix combined a physical change (lowering AP transmit power / repositioning) with a security upgrade to WPA3-Enterprise so a shared password alone wasn't enough.

---

## 5. Tools of the Trade 🧰

> Use all of the following only on systems you own or are authorized to configure.

**CIS Benchmarks / STIGs** — published, community-vetted secure baselines for operating systems, browsers, and cloud services. You adopt one as your starting baseline instead of guessing.

**OpenSCAP** — scans a system against a baseline and reports compliance. Example evaluation against a profile:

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
Default-deny is the hardening principle: start closed, open only what's required.

**Secure cookie flags (application security)** — set on the web server / app response:

```http
Set-Cookie: session=abc123; Secure; HttpOnly; SameSite=Strict
```
`Secure` = HTTPS only; `HttpOnly` = hidden from JavaScript (blocks cookie theft via XSS); `SameSite=Strict` = not sent on cross-site requests (blocks CSRF).

**Static code analysis (SAST)** — a scanner reads source code for flaws. Conceptual invocation:

```bash
sast-scanner scan ./src --report findings.json
```
It flags issues like missing input validation *before* the app is ever deployed.

---

## 6. Hands-On / Practice 🧪

> Safety/scope: do this only on a **lab VM or a device you own**. Snapshot the VM first so you can roll back.

**Level-2 challenge — establish, deploy, verify, and check a baseline.** Chain the steps; adapt commands to your OS.

1. **Establish.** Download the appropriate CIS Benchmark for your lab OS (or use the matching SCAP content). Pick 5 concrete rules to enforce, e.g.:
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
4. **Induce drift.** Deliberately break one rule — disable the host firewall.
5. **Re-scan and detect.** Run the scan again into `after.xml` and confirm the firewall rule now **fails**. Diff the two reports.
6. **Remediate.** Re-apply the baseline (re-enable the firewall), scan a third time, and confirm it passes again.

**Expected result / how to interpret it:** Step 3 should show 5 passing rules; step 5 should show exactly *one* new failure (the firewall) proving your scanner detects drift; step 6 should return to all-pass. If the failure count in step 5 isn't exactly one, something else drifted too — investigate before continuing. You've now done the full **establish → deploy → verify → detect drift → maintain** loop by hand.

**Bonus:** repeat conceptually for a phone using an MDM trial — enroll a device, push a policy requiring a PIN and encryption, then trigger a test remote-lock.

---

## 7. Pitfalls & Best Practices ⚠️

**Baselines**
- ❌ Setting a baseline once and never re-scanning — drift makes it meaningless. ✅ Scan on a schedule and automate remediation.
- ❌ Building baselines from scratch. ✅ Start from a vetted benchmark (CIS/STIG) and tailor it.

**Hardening targets**
- ❌ Trying to patch/antivirus ICS/SCADA and RTOS like normal PCs — they often can't take it. ✅ Segment and isolate them instead.
- ❌ Leaving default credentials on routers, switches, IoT, and embedded devices. ✅ Change every default and disable unused services/ports.
- ❌ Managing switches/routers over Telnet (plaintext). ✅ Use SSH.

**Wireless**
- ❌ Cranking AP power for coverage without a site survey — signal leaks outside the building. ✅ Survey, build a heat map, tune placement/power.
- ❌ Using WPA2 with a single shared password for a whole company. ✅ Use WPA3-Enterprise with RADIUS so each user has unique credentials.

**Mobile**
- ❌ Allowing BYOD with no MDM and no containerization — company data mixes with personal apps. ✅ Enforce MDM policy and separate work data.

**Application security**
- ❌ Trusting user input, or validating only on the client side (attackers bypass the browser). ✅ Always validate server-side.
- ❌ Cookies without `Secure`/`HttpOnly`/`SameSite`. ✅ Set all three.
- ❌ Shipping unsigned code or running untrusted code directly. ✅ Code-sign releases; sandbox untrusted code.

---

## 8. Key Terms 🔑

**Hardening** — applying security measures to reduce a system's attack surface.
**Attack surface** — the total set of points where an attacker could try to enter or extract data.
**Secure baseline** — documented minimum secure configuration for a class of system.
**Configuration drift** — gradual divergence of a system from its approved baseline.
**MDM (Mobile Device Management)** — software to centrally secure and manage mobile devices.
**BYOD / COPE / CYOD** — mobile deployment models: Bring Your Own Device / Corporate-Owned, Personally Enabled / Choose Your Own Device.
**Containerization (mobile)** — separating corporate and personal data on one device.
**Site survey** — physical assessment of a location for wireless signal and interference.
**Heat map** — color-coded map of wireless signal strength/coverage.
**WPA3** — latest Wi-Fi Protected Access standard; uses SAE for stronger handshakes.
**SAE (Simultaneous Authentication of Equals)** — WPA3 handshake resistant to offline password attacks.
**AAA** — Authentication, Authorization, Accounting.
**RADIUS** — protocol/server that provides AAA for network access.
**EAP** — Extensible Authentication Protocol; framework for authentication methods (e.g., EAP-TLS).
**ICS / SCADA** — Industrial Control Systems / Supervisory Control and Data Acquisition.
**RTOS (Real-Time Operating System)** — OS for time-critical, deterministic tasks.
**IoT** — Internet of Things; internet-connected everyday devices.
**Embedded system** — a purpose-built computer built into a larger product.
**Input validation** — checking input against expected format before use.
**Secure cookie** — web cookie with `Secure`, `HttpOnly`, and/or `SameSite` flags set.
**SAST (static code analysis)** — scanning source code (not running) for vulnerabilities.
**Code signing** — cryptographically signing software to prove authenticity and integrity.
**Sandboxing** — isolating code execution to contain potential harm.

---

## 9. Summary & Takeaways ✅

- **Hardening reduces the attack surface** — turn off what you don't need, turn on protections, remove defaults. Every device class needs it.
- **Secure baselines** follow a lifecycle: **establish → deploy → maintain**, and maintaining means detecting and fixing **configuration drift**.
- **Hardening targets differ:** patch and firewall workstations/servers/mobiles; but for **ICS/SCADA, RTOS, embedded, and IoT** you often rely on **segmentation and isolation** because they can't be patched normally.
- **Wireless installation** starts with a **site survey** and a **heat map** so signal doesn't leak outside your walls.
- **Mobile solutions** = **MDM** to enforce policy, deployment models **BYOD/COPE/CYOD** (control vs. cost trade-off), and connection methods **cellular/Wi-Fi/Bluetooth**.
- **Wireless security** = **WPA3** with strong crypto, and **AAA via RADIUS + EAP** for per-user enterprise logins instead of a shared password.
- **Application security** stacks multiple controls: **input validation, secure cookies, SAST, code signing, sandboxing, and monitoring**.

**Further reading:** CompTIA Security+ SY0-701 Objective 4.1; NIST SP 800-123 (server security) and NIST SP 800-124 (mobile device security); CIS Benchmarks and DISA STIGs; OWASP Secure Coding Practices and OWASP Application Security Verification Standard (ASVS).

> 📝 **Exam tip:** When a question describes a device you *can't* patch or take offline (ICS/SCADA, older IoT, embedded/RTOS), the expected answer is almost always **network segmentation/isolation**, not patching or antivirus.
