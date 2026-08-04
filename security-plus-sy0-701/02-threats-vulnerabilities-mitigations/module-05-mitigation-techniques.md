# Mitigation Techniques 🧱

> **What you'll learn:** the enterprise mitigation techniques and host-hardening methods used to *shrink your attack surface* and *stop attacks from spreading* — and, for each one, exactly which threat or vulnerability it addresses (SY0-701 Objective 2.5).
> **Prerequisites:** the earlier modules (especially threat actors, attack surfaces, and vulnerabilities); basic computer literacy.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Threats, Vulnerabilities & Mitigations (Domain 2.0) | 2.5 | Module 05 — Mitigation Techniques | Level 1 |

---

> 📺 **Watch — Professor Messer's free SY0-701 videos for objective 2.5** [![Watch on YouTube](https://img.shields.io/badge/%E2%96%B6_Watch_on_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/segmentation-and-access-control-sy0-701/)
>
> - [Segmentation and Access Control — 2.5](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/segmentation-and-access-control-sy0-701/)
> - [Mitigation Techniques — 2.5](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/mitigation-techniques-sy0-701/)
> - [Hardening Techniques — 2.5](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/hardening-techniques-sy0-701/)

---

## 1. In Plain English 🗣️

The earlier modules taught you what can go *wrong*: attackers, malware, vulnerabilities, and the many ways a system can be broken into. A **mitigation** is simply *anything you do to make an attack less likely to succeed, or less damaging when it does*. This module is the "so what do we do about it?" chapter.

Think about protecting a large building. You don't rely on a single front-door lock. You add **interior doors** so a thief in the lobby can't reach the vault (segmentation). You give the cleaning crew a key that opens the closet but *not* the vault (least privilege). You keep an **approved list** of who may enter each room and turn everyone else away (allow listing). You **fix the broken window** the day you notice it (patching). You put valuables in a **safe** so even a thief who gets in can't read them (encryption). And you install **cameras** so you notice a break-in immediately (monitoring).

Enterprise security works exactly the same way, just applied to networks, servers, and laptops. There is no single magic control. Instead you *stack* many mitigations so that when one fails, another still stands — this is **defense in depth**. Objective 2.5 asks you to know each technique, what it does, and — crucially — *what problem it solves*.

> 🔑 **Key idea:** Two big families live in this objective. **Enterprise mitigation techniques** protect the whole network and organization. **Hardening techniques** lock down a single host (a laptop, server, or device). The exam mixes them freely, so learn both.

Why should a beginner care? Because on the job, "we got breached" is almost always followed by "which control *should* have stopped this?" Knowing which mitigation maps to which threat is how you both pass the exam and design a defense that actually holds.

---

## 2. Core Concepts 📚

> 📺 **Watch this topic —** [Mitigation Techniques (Professor Messer 2.5)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/mitigation-techniques-sy0-701/)

Objective 2.5 splits into two lists. First the **enterprise-wide** mitigations, then the host **hardening** techniques. Each term is defined on first use.

### Segmentation

> 📺 **Watch this topic —** [Segmentation and Access Control (Professor Messer 2.5)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/segmentation-and-access-control-sy0-701/)

**Segmentation** means dividing a network into smaller, isolated zones so traffic can't flow freely between them. Instead of one flat network where any device can talk to any other, you carve it into segments — for example, a *user* segment, a *server* segment, a *guest Wi-Fi* segment, and a *payment (PCI)* segment. Firewalls or VLANs (virtual LANs) enforce which segments may talk to which.

*What it addresses:* **lateral movement**. If an attacker compromises one laptop, segmentation stops them from reaching the crown-jewel servers. It also limits the **blast radius** of malware like worms and ransomware. **Microsegmentation** takes this to the extreme — isolating individual workloads from each other — and is a pillar of **Zero Trust**.

### Access control

**Access control** decides *who* (or *what*) may do *what* to *which* resource. It combines authentication (proving identity), authorization (granting permissions), and enforcement (actually blocking unauthorized actions). Mechanisms include **ACLs** (Access Control Lists — rules on a resource listing who may access it), **RBAC** (Role-Based Access Control — permissions attached to job roles), and file/folder permissions.

*What it addresses:* **unauthorized access**, privilege abuse, and data theft. It is the gate on every door.

### Application allow listing (and deny listing)

An **application allow list** (formerly "whitelist") is a list of the *only* programs permitted to run; everything not on the list is blocked by default. Its opposite, a **deny list** (formerly "blacklist"), blocks specific known-bad programs and allows everything else.

*What it addresses:* **malware, ransomware, and unauthorized/unknown executables**. Allow listing is far stronger than deny listing because it defends against brand-new (zero-day) malware that no blacklist has ever seen — if it isn't explicitly approved, it simply can't run.

> 💡 **Tip:** Deny listing is easier to manage but weaker (it only stops what you already know is bad). Allow listing is stronger but higher-maintenance (every legitimate app must be approved). The exam favors allow listing for high-security environments.

### Isolation

**Isolation** means keeping a system, process, or user completely separated from others so a compromise can't spread. Examples: **sandboxing** untrusted code, running a suspicious file in an isolated VM, air-gapping a critical system, or quarantining an infected host by cutting it off the network.

*What it addresses:* **containment of malware and compromised hosts**, and safe **analysis of untrusted files**. Isolation is stricter than segmentation — segmentation limits communication between zones; isolation removes it entirely.

### Patching

**Patching** is applying vendor updates that fix security flaws (and bugs) in software, firmware, and operating systems. A structured **patch-management** program tests patches, schedules them, and tracks which systems are up to date.

*What it addresses:* **known vulnerabilities and exploits**. The overwhelming majority of real breaches exploit flaws that already had a patch available — the victim just hadn't applied it. Patching closes those holes.

### Encryption

**Encryption** scrambles data using a key so that only someone with the correct key can read it. Encrypt **data at rest** (files, disks, databases — e.g., full-disk encryption), **data in transit** (network traffic — e.g., TLS/HTTPS, VPNs), and where possible **data in use**.

*What it addresses:* **confidentiality breaches** — data theft, eavesdropping (sniffing), and loss of physical media. A stolen encrypted laptop is a lost asset; a stolen *unencrypted* laptop is a data breach.

### Monitoring

**Monitoring** is the continuous collection and review of logs, alerts, and behavior to detect malicious or abnormal activity. Tools include **SIEM** (Security Information and Event Management — aggregates and correlates logs) and IDS sensors.

*What it addresses:* **undetected attacks and slow detection**. Prevention will eventually fail; monitoring is how you *notice* and respond. It provides the detective and forensic capability the other controls lack.

### Least privilege

The **principle of least privilege (PoLP)** grants every user, service, and process the *minimum* access needed to do its job — and nothing more. A payroll clerk can open payroll files but not domain-admin tools; a web server's service account can read its config but not the whole disk.

*What it addresses:* **privilege escalation, insider threat, and blast radius**. If a least-privileged account is compromised, the attacker inherits only its tiny set of rights.

### Configuration enforcement

**Configuration enforcement** means defining a secure **baseline** (a known-good, approved configuration) and continuously making sure every system stays on it — automatically re-applying settings that drift or are tampered with. Often driven by frameworks like **CIS Benchmarks** or **DISA STIGs** and tools that check compliance (**posture assessment**) at login.

*What it addresses:* **configuration drift, insecure defaults, and non-compliant/rogue devices**. It ensures the hardening you did on day one is still in place on day 300.

### Decommissioning

**Decommissioning** is the secure retirement of a system, application, or piece of data at end of life: revoke its access and accounts, remove it from inventory, and **sanitize or destroy** its storage (wipe, degauss, shred) so no residual data leaks.

*What it addresses:* **data remnants and forgotten/orphaned systems**. Old servers left running and unpatched are a favorite attacker target; disks sold or trashed without wiping leak sensitive data.

---

### Hardening techniques (locking down a single host)

> 📺 **Watch this topic —** [Hardening Techniques (Professor Messer 2.5)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/hardening-techniques-sy0-701/)

**Hardening** is the process of reducing a system's **attack surface** — turning off, removing, or locking down everything that isn't strictly needed. Objective 2.5 lists these specific host-hardening techniques:

#### Encryption (on the host)
Enable **full-disk encryption** (e.g., using the OS's built-in disk encryption) so a lost or stolen device's data stays unreadable. *Addresses:* device theft and data-at-rest exposure.

#### Installation of endpoint protection
Install **endpoint protection** — antivirus/anti-malware and, better, **EDR** (Endpoint Detection and Response, which watches behavior and can respond automatically). *Addresses:* malware, ransomware, and fileless attacks on the host.

#### Host-based firewall
A **host-based firewall** runs *on the device itself* and filters that device's inbound/outbound traffic — protecting it even from other machines on the same network segment. *Addresses:* unauthorized network access to the host and lateral movement.

#### Host-based intrusion prevention system (HIPS)
A **HIPS** monitors activity on a single host and **blocks** malicious behavior in real time. (Its detect-only cousin is a **HIDS** — Host-based Intrusion *Detection* System, which alerts but does not block.) *Addresses:* exploit attempts and suspicious behavior on the endpoint.

#### Disabling ports/protocols
Turn off network **ports** and **protocols** that aren't needed — every open port is a potential door. Close unused listeners and disable insecure legacy protocols (e.g., Telnet, SMBv1). *Addresses:* attack-surface exposure and exploitation of unnecessary/insecure services.

#### Default password changes
Change all **default credentials** (the manufacturer's built-in username/password) before a device goes live. Default passwords are published online and are the first thing attackers and IoT botnets try. *Addresses:* trivial unauthorized access via well-known defaults.

#### Removal of unnecessary software
Uninstall software, apps, and services the system doesn't need (**bloatware** and unused roles). Less installed software means fewer vulnerabilities to patch and exploit. *Addresses:* attack-surface reduction and unpatched-third-party-app risk.

> 📝 **Exam tip:** When a question describes a *single computer/server/device* being locked down, think **hardening**. When it describes protecting the *network or organization*, think the **enterprise mitigation** list. HIPS **prevents/blocks**; HIDS only **detects/alerts** — that one-word difference is a classic exam trap.

---

## 3. How It Works (Step by Step) ⚙️

Here's how these mitigations combine into a layered defense, and how they turn a would-be catastrophe into a contained incident.

1. **Reduce the attack surface first (hardening).** Before a system ever faces the internet, you harden it: change default passwords, remove unnecessary software, disable unused ports/protocols, install endpoint protection and a host firewall, and enable disk encryption. Fewer doors, fewer locks to pick.
2. **Enforce the baseline (configuration enforcement).** A posture check confirms the host meets the secure baseline; drifting settings are auto-corrected. Non-compliant devices are denied access.
3. **Gate every request (access control + least privilege).** Users and services authenticate and receive only minimal permissions. A compromised account can do very little.
4. **Contain by design (segmentation + isolation).** Even authorized traffic is confined to its zone. If a host is infected, isolation quarantines it before it spreads.
5. **Block the unknown (application allow listing).** Malware that lands on a host still can't execute because it isn't on the approved list.
6. **Protect the data (encryption).** Anything an attacker *does* reach is encrypted and useless without the key.
7. **Watch everything (monitoring).** SIEM correlates logs, raises an alert, and the team responds. Patching then closes the vulnerability that allowed the attempt.
8. **Retire safely (decommissioning).** When the system's life ends, accounts are revoked and storage is sanitized so nothing leaks.

The diagram below shows an attacker's path being stopped, layer by layer.

```mermaid
flowchart TD
    A["Attacker gains foothold<br/>on one user laptop"] --> B{"Host hardened?<br/>allow list + HIPS"}
    B -- "malware blocked" --> STOP1["Attack stopped at endpoint"]
    B -- "bypassed" --> C{"Least privilege?"}
    C -- "low-priv account only" --> D["Limited damage on host"]
    C --> E{"Network segmentation?"}
    E -- "cannot reach servers" --> STOP2["Lateral movement blocked"]
    E -- "reaches server zone" --> F{"Data encrypted?"}
    F -- "yes" --> G["Stolen data unreadable"]
    F --> H["Monitoring / SIEM detects activity"]
    H --> I["Host isolated + patched<br/>incident contained"]
```

---

## 4. Real-World Examples 🌍

**WannaCry ransomware (2017).** This worm spread by exploiting a known SMBv1 vulnerability for which Microsoft had *already released a patch* two months earlier. Three mitigations from this objective would each have blunted it: **patching** (the fix existed), **disabling the insecure SMBv1 protocol**, and **segmentation** (to stop the worm hopping between machines). Organizations that had done any of these fared dramatically better.

**Mirai botnet (2016).** Mirai hijacked hundreds of thousands of internet-connected cameras and routers simply by trying a short list of **default passwords**. The single mitigation that would have stopped it cold: **changing default credentials** at install. This is why "default password changes" is called out explicitly in the objective.

**Stolen-laptop scenario (realistic).** A salesperson's laptop is stolen from a car. Because IT enforced **full-disk encryption** as a hardening baseline, the customer data on it is unreadable — a lost asset, not a reportable breach. Had it been unencrypted, the company would owe breach notifications to every affected customer.

---

## 5. Tools of the Trade 🧰

These are common ways each mitigation is implemented. Commands are illustrative and safe to reason about; run them only on systems you own or are authorized to manage.

**Host-based firewall (Linux `ufw`)** — allow only SSH, deny the rest by default:
```bash
sudo ufw default deny incoming   # block everything inbound by default
sudo ufw allow 22/tcp            # permit SSH only
sudo ufw enable                  # turn the firewall on
```
Deny-by-default is the hardening mindset: open only what you need.

**Disabling unnecessary ports/protocols (find what's listening)** — inventory before you close:
```bash
ss -tulpn      # list all listening TCP/UDP ports and their processes
```
Anything listening that you don't recognize or need is a candidate to disable or uninstall.

**Application allow listing (Windows AppLocker, PowerShell)** — view enforced policy:
```powershell
Get-AppLockerPolicy -Effective    # show the active allow-list rules
```
AppLocker (or Windows Defender Application Control) lets only approved publishers/paths run.

**Least privilege / access control (Linux permissions)** — restrict a sensitive file:
```bash
chmod 600 /etc/app/secrets.conf   # owner read/write only; group & others: nothing
```
`600` grants the minimum access — the file's owner and no one else.

**Configuration enforcement (baseline standards)** — key frameworks rather than a single command:
- **CIS Benchmarks** — consensus secure-configuration guides per OS/app.
- **DISA STIGs** — U.S. government hardening standards.
- **SCAP** — a format that lets tools *automatically check* systems against a baseline.

**Encryption (data in transit, verify TLS)**:
```bash
openssl s_client -connect example.com:443    # inspect the server's TLS certificate/handshake
```
Confirms traffic to a host is protected by TLS.

---

## 6. Hands-On / Practice 🧪

> ⚠️ **Scope note:** Do this only on a personal lab VM or a machine you own. Hardening changes can lock you out — take a snapshot first.

**Goal (level1 guided walk-through):** harden a fresh Linux VM using techniques from this objective, and confirm each one took effect.

**Step 1 — Inventory the attack surface.**
```bash
ss -tulpn
```
*Expected output:* a list of listening ports. *Interpretation:* note anything unexpected (e.g., an old print or mail service). Each line is a potential door — you'll close what you don't need.

**Step 2 — Remove unnecessary software.**
```bash
sudo apt list --installed | less     # review installed packages
sudo apt remove telnetd              # example: remove an insecure legacy service
```
*Interpretation:* fewer packages = fewer future vulnerabilities. Telnet sends passwords in clear text, so it should never be present.

**Step 3 — Disable an insecure protocol / close ports (host firewall).**
```bash
sudo ufw default deny incoming
sudo ufw allow 22/tcp
sudo ufw enable
sudo ufw status verbose
```
*Expected output:* status `active`, with a single `22/tcp ALLOW` rule. *Interpretation:* you've enforced *deny-by-default* — only SSH is reachable.

**Step 4 — Apply least privilege to a secret file.**
```bash
echo "db_password=example" | sudo tee /root/secret.conf
sudo chmod 600 /root/secret.conf
ls -l /root/secret.conf
```
*Expected output:* `-rw------- 1 root root ...`. *Interpretation:* only root can read it — least privilege enforced.

**Step 5 — Patch the system.**
```bash
sudo apt update && sudo apt upgrade -y
```
*Interpretation:* this closes known vulnerabilities. In production you'd *test* patches first via change management.

**Step 6 — Validate.** Re-run `ss -tulpn` and `sudo ufw status`. Confirm only intended ports are open and the firewall is active. You have now applied five distinct 2.5 mitigations: attack-surface reduction, disabling ports/protocols, host firewall, least privilege, and patching.

**Quick self-check (with answers):**
1. *A worm is spreading between machines on one flat network. Which mitigation best stops the spread?* → **Segmentation** (limits lateral movement).
2. *You want to guarantee no unapproved program can execute, even brand-new malware.* → **Application allow listing**.
3. *A device ships with the password `admin/admin`.* → **Change default credentials** (hardening).
4. *Prevention failed and you need to know an attack happened.* → **Monitoring** (SIEM/logging).

---

## 7. Pitfalls & Best Practices ⚠️

**Common mistakes**
- **Relying on one control.** No single mitigation is enough; skipping detection (monitoring) means breaches go unnoticed for months.
- **Deny listing when allow listing is warranted.** Blacklists miss zero-day malware. In high-security zones, prefer allow listing.
- **"Patch later."** Delayed patching is the number-one cause of exploited breaches. Unpatched, internet-facing systems are found within minutes.
- **Leaving defaults in place.** Default passwords and default-open ports/services are attacker starting points.
- **Confusing HIDS with HIPS.** HIDS only alerts; HIPS blocks. Choosing the wrong one leaves a gap.
- **Segmentation with over-permissive rules.** A segment with an "allow any-any" firewall rule isn't really segmented.
- **Forgetting decommissioning.** Orphaned, unpatched systems and un-wiped disks leak data long after "retirement."

**Best practices**
- **Defense in depth:** layer hardening + enterprise mitigations so one failure isn't fatal.
- **Deny by default:** open ports, protocols, and permissions only when justified.
- **Baseline + enforce:** define a secure config (CIS/STIG) and continuously verify it (configuration enforcement / posture checks).
- **Least privilege everywhere:** for users, services, and processes alike.
- **Patch on a schedule, through change management:** test, then deploy.
- **Encrypt data at rest and in transit** by default.
- **Detection & prevention pairing:** every preventive layer should have a monitoring layer behind it, and a plan to isolate compromised hosts.

---

## 8. Key Terms 🔑

**Mitigation** — an action or control that reduces the likelihood or impact of a threat/vulnerability.
**Segmentation** — dividing a network into isolated zones to limit traffic and lateral movement.
**Microsegmentation** — segmentation down to individual workloads; core to Zero Trust.
**Access control** — mechanisms deciding who/what may access which resource (authn + authz + enforcement).
**ACL (Access Control List)** — rules on a resource specifying who may access it.
**Application allow list** — the list of the *only* programs permitted to run; all else is blocked (deny list is the inverse).
**Isolation** — fully separating a system/process/user to prevent a compromise from spreading (e.g., sandboxing, quarantine, air gap).
**Patching** — applying vendor updates that fix security flaws in software/firmware/OS.
**Encryption** — scrambling data with a key so only key-holders can read it (protects data at rest/in transit/in use).
**Monitoring** — continuous log/alert/behavior review to detect malicious activity.
**SIEM (Security Information and Event Management)** — a system that aggregates and correlates logs to surface alerts.
**Least privilege (PoLP)** — granting the minimum access necessary and no more.
**Configuration enforcement** — maintaining systems on an approved secure baseline and correcting drift.
**Baseline** — a known-good, approved configuration standard.
**Decommissioning** — securely retiring a system/data (revoke access, sanitize/destroy storage).
**Hardening** — reducing a host's attack surface by disabling/removing/locking down what isn't needed.
**Endpoint protection** — antivirus/anti-malware, and EDR (Endpoint Detection and Response).
**Host-based firewall** — a firewall running on the device itself, filtering its own traffic.
**HIPS (Host-based Intrusion Prevention System)** — monitors one host and **blocks** malicious behavior.
**HIDS (Host-based Intrusion Detection System)** — monitors one host and **alerts** (does not block).
**Default credentials** — a device's built-in factory username/password; must be changed at install.
**Attack surface** — the total set of points where an attacker could try to enter or extract data.

---

### Mitigation → threat/vulnerability mapping table

| Mitigation technique | Threat / vulnerability it addresses |
|----------------------|--------------------------------------|
| Segmentation / microsegmentation | Lateral movement; worm/ransomware spread; large blast radius |
| Access control (ACL/RBAC) | Unauthorized access; privilege abuse; data theft |
| Application allow listing | Malware, ransomware, unknown/zero-day executables |
| Isolation (sandbox/quarantine/air gap) | Malware spread; unsafe handling of untrusted files; compromised-host containment |
| Patching | Known vulnerabilities and exploits |
| Encryption | Confidentiality breach; eavesdropping/sniffing; lost/stolen media |
| Monitoring (SIEM/logging) | Undetected/slow-to-detect attacks; lack of forensic evidence |
| Least privilege | Privilege escalation; insider threat; excessive blast radius |
| Configuration enforcement | Configuration drift; insecure defaults; non-compliant/rogue devices |
| Decommissioning | Data remnants; orphaned/forgotten unpatched systems |
| Host encryption (full-disk) | Device theft; data-at-rest exposure |
| Endpoint protection / EDR | Malware, ransomware, fileless attacks on the host |
| Host-based firewall | Unauthorized network access to the host; lateral movement |
| HIPS | Real-time exploit attempts / malicious behavior on the endpoint |
| Disabling ports/protocols | Attack-surface exposure; exploitation of unneeded/insecure services |
| Default password changes | Trivial unauthorized access via published default credentials |
| Removal of unnecessary software | Attack-surface expansion; unpatched third-party/bloatware vulnerabilities |

---

## 9. Summary & Takeaways ✅

- **Mitigations reduce likelihood or impact** — you stack many of them (defense in depth) because no single control is enough.
- **Enterprise mitigations protect the network/org:** segmentation, access control, application allow listing, isolation, patching, encryption, monitoring, least privilege, configuration enforcement, and decommissioning.
- **Hardening protects a single host:** encryption, endpoint protection, host-based firewall, HIPS, disabling ports/protocols, changing default passwords, and removing unnecessary software.
- **Allow listing beats deny listing** for stopping unknown malware; **HIPS blocks** while **HIDS only alerts** — memorize both distinctions.
- **Deny by default and least privilege** are the recurring hardening mindset: open and grant only what's justified.
- **Patching and changing default passwords** stop a huge share of real-world attacks (WannaCry, Mirai).
- **Encryption turns "breach" into "lost asset,"** and **monitoring** is how you notice when prevention fails.
- **Know the mapping:** the exam hands you a scenario and asks which mitigation fits — use the table above.

**Further reading:** CompTIA Security+ SY0-701 Objective 2.5; NIST SP 800-53 (security controls catalog); NIST SP 800-123 (Guide to General Server Security); NIST SP 800-88 (Media Sanitization — decommissioning); CIS Benchmarks and DISA STIGs (hardening baselines).

> 📝 **Exam tip:** If the scenario locks down *one device*, answer with a **hardening** technique; if it protects the *whole network/organization*, answer with an **enterprise mitigation** — and remember HIPS prevents while HIDS only detects.
