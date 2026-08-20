# Mitigation Techniques 🧱

> **What you'll learn:** the ways companies *shrink what an attacker can reach* and *stop an attack from spreading* — and, for each one, exactly which threat it fixes (SY0-701 Objective 2.5).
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

The earlier modules showed you what can go *wrong*: attackers, malware, and all the ways a system gets broken into. This is the "okay, so what do we *do* about it?" chapter.

A **mitigation** is anything you do to make an attack less likely to work, or less painful when it does.

> 🔑 **In simple terms:** a mitigation is any move that makes life harder for the attacker.

Think about protecting a big building. You'd never trust the front-door lock alone. You'd do all of this:

| In the building… | In security terms… |
|------------------|--------------------|
| Interior doors so a thief in the lobby can't reach the vault | **Segmentation** |
| A cleaner's key that opens the closet but not the vault | **Least privilege** |
| An approved guest list — everyone else is turned away | **Application allow listing** |
| Fixing the broken window the day you spot it | **Patching** |
| A safe, so even a thief who gets in can't read the contents | **Encryption** |
| Cameras that flag a break-in immediately | **Monitoring** |

Company security works the exact same way — just applied to networks, servers, and laptops instead of hallways and vaults. There's no single magic control. Instead you *stack* lots of them, so when one fails another still holds. That stacking has a name: **defense in depth**.

> 🔑 **In simple terms:** defense in depth = many layers, so no single failure is fatal.

There are **two families** of techniques in this objective:

- **Enterprise mitigations** — protect the *whole network and organization*.
- **Hardening techniques** — lock down *one machine* (a laptop, server, or device).

The exam mixes the two freely, so learn both.

Why care? On the job, "we got breached" is almost always followed by "which control *should* have stopped this?" Matching a mitigation to a threat is how you pass the exam *and* build a defense that actually holds.

---

## 2. Core Concepts 📚

> 📺 **Watch this topic —** [Mitigation Techniques (Professor Messer 2.5)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/mitigation-techniques-sy0-701/)

Objective 2.5 has two lists: the **enterprise-wide** mitigations, then the host **hardening** techniques. This mindmap is your map of the whole objective — glance back at it whenever the list of terms feels long.

```mermaid
mindmap
  root((Objective 2.5))
    Enterprise mitigations
      Segmentation
      Access control
      Allow / deny listing
      Isolation
      Patching
      Encryption
      Monitoring
      Least privilege
      Config enforcement
      Decommissioning
    Host hardening
      Full-disk encryption
      Endpoint protection / EDR
      Host-based firewall
      HIPS
      Disable ports / protocols
      Change default passwords
      Remove unneeded software
```

Now the terms, each defined the first time it appears. For every one, read the *"what it fixes"* line — that mapping is exactly what the exam tests.

### Segmentation

> 📺 **Watch this topic —** [Segmentation and Access Control (Professor Messer 2.5)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/segmentation-and-access-control-sy0-701/)

**Segmentation** means splitting a network into smaller, walled-off zones so traffic can't flow freely between them. Instead of one flat network where any device can talk to any other, you carve out zones: a *user* zone, a *server* zone, a *guest Wi-Fi* zone, a *payment (PCI)* zone. Firewalls or VLANs (Virtual LANs — a way to split one physical network into separate logical ones) decide which zones may talk to which.

> 🔑 **In simple terms:** put walls inside the network so a break-in stays in one room.

*What it fixes:* **lateral movement** (an attacker hopping from one machine to the next). If they take over one laptop, segmentation stops them reaching the crown-jewel servers. It also shrinks the **blast radius** (how far the damage spreads) of worms and ransomware. **Microsegmentation** takes this to the extreme — isolating individual workloads from each other — and is a pillar of **Zero Trust**.

> 💡 **Tip:** Think of segmentation as fire doors in a building. A fire (or attacker) in one wing gets contained instead of taking down the whole structure.

### Access control

**Access control** decides *who* (or *what*) may do *what* to *which* resource. It has three parts: authentication (proving who you are), authorization (what you're allowed to do), and enforcement (actually blocking anything not allowed). Common mechanisms:

- **ACLs** (Access Control Lists — a list of rules on a resource saying who may use it)
- **RBAC** (Role-Based Access Control — permissions attached to job roles, not individuals)
- File and folder permissions

> 🔑 **In simple terms:** it's the bouncer that checks your ID and only lets you into rooms you're on the list for.

*What it fixes:* **unauthorized access**, privilege abuse, and data theft. It's the gate on every door.

### Application allow listing (and deny listing)

An **application allow list** (older name: "whitelist") is a list of the *only* programs allowed to run. Anything not on the list is blocked automatically. Its opposite, a **deny list** (older name: "blacklist"), blocks specific known-bad programs and lets everything else run.

> 🔑 **In simple terms:** an allow list is a guest list (approved only); a deny list is a banned list (block a few, let the rest in).

*What it fixes:* **malware, ransomware, and unknown/unapproved programs**. Allow listing is much stronger, because it also stops brand-new (zero-day) malware that no banned list has ever seen. If it isn't explicitly approved, it simply can't run.

This table shows the difference. The one thing to remember: allow listing stops the unknown; deny listing only stops what you already knew was bad.

| | Allow list | Deny list |
|---|-----------|-----------|
| **Default answer** | Block everything | Allow everything |
| **You keep a list of…** | Known-good apps | Known-bad apps |
| **Stops zero-day malware?** | ✅ Yes | ❌ No |
| **Admin effort** | Higher (approve every app) | Lower |
| **Best for** | High-security zones | Convenience / low-risk zones |

> 💡 **Tip:** The exam favors allow listing for high-security environments.

### Isolation

**Isolation** means keeping a system, process, or user completely cut off from others, so a compromise can't spread. Examples: **sandboxing** (running untrusted code in a locked-off space), opening a suspicious file in an isolated VM, air-gapping a critical system (no network at all), or quarantining an infected host by yanking it off the network.

> 🔑 **In simple terms:** isolation is a padded room — nothing gets in or out.

*What it fixes:* **containing malware and compromised hosts**, and safely **analyzing untrusted files**. Isolation is stricter than segmentation: segmentation *limits* communication between zones; isolation *removes* it entirely.

### Patching

**Patching** means applying vendor updates that fix security flaws (and bugs) in software, firmware, and operating systems. A proper **patch-management** program tests patches, schedules them, and tracks which systems are up to date.

> 🔑 **In simple terms:** patching is fixing the broken window as soon as the repair kit arrives.

*What it fixes:* **known vulnerabilities and exploits**. Most real breaches exploit a flaw that *already had a patch available* — the victim just hadn't applied it yet. Patching closes those holes.

### Encryption

**Encryption** scrambles data using a key, so only someone with the correct key can read it. You encrypt data in three states: **data at rest** (files, disks, databases — e.g. full-disk encryption), **data in transit** (network traffic — e.g. TLS/HTTPS, VPNs), and where possible **data in use**.

> 🔑 **In simple terms:** encryption locks your data in a safe; without the key it's just gibberish.

*What it fixes:* **confidentiality breaches** — data theft, eavesdropping (sniffing traffic), and lost or stolen physical media.

> 🔑 **Key idea:** A stolen *encrypted* laptop is a lost asset. A stolen *unencrypted* laptop is a data breach. Encryption is what turns one into the other.

### Monitoring

**Monitoring** is continuously collecting and reviewing logs, alerts, and behavior to spot malicious or abnormal activity. Common tools: **SIEM** (Security Information and Event Management — gathers logs from everywhere and connects the dots) and IDS sensors.

> 🔑 **In simple terms:** monitoring is the security cameras — it doesn't stop the break-in, but it tells you it happened.

*What it fixes:* **attacks that go undetected, or take too long to catch**. Prevention will eventually fail; monitoring is how you *notice* and respond. It's the detective work the other controls can't do.

### Least privilege

The **principle of least privilege (PoLP)** gives every user, service, and process the *minimum* access needed to do its job — and nothing more. A payroll clerk can open payroll files but not admin tools; a web server's account can read its own config but not the whole disk.

> 🔑 **In simple terms:** give everyone the smallest key ring that still lets them work.

*What it fixes:* **privilege escalation, insider threat, and blast radius**. If a least-privileged account gets hacked, the attacker inherits only its tiny set of rights.

### Configuration enforcement

**Configuration enforcement** means defining a secure **baseline** (a known-good, approved setup) and constantly making sure every system stays on it — automatically re-applying any setting that drifts or gets tampered with. It's often driven by ready-made standards like **CIS Benchmarks** or **DISA STIGs**, plus tools that check compliance (a **posture assessment**) when a device logs in.

> 🔑 **In simple terms:** it's the checklist that keeps every machine set up the safe way, and re-fixes it if someone changes it.

*What it fixes:* **configuration drift (settings slowly changing over time), insecure defaults, and non-compliant/rogue devices**. It makes sure the hardening you did on day one is still there on day 300.

### Decommissioning

**Decommissioning** is safely retiring a system, app, or piece of data at end of life: revoke its access and accounts, remove it from inventory, and **sanitize or destroy** its storage (wipe, degauss, or shred) so no leftover data leaks.

> 🔑 **In simple terms:** when you retire a machine, don't just unplug it — erase it and cross it off the list.

*What it fixes:* **data remnants (leftover data) and forgotten/orphaned systems**. Old servers left running and unpatched are a favorite attacker target; disks sold or trashed without wiping leak sensitive data.

---

### Hardening techniques (locking down a single host) 🔒

> 📺 **Watch this topic —** [Hardening Techniques (Professor Messer 2.5)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/hardening-techniques-sy0-701/)

**Hardening** means shrinking a machine's **attack surface** (the total set of ways in) — turning off, removing, or locking down anything that isn't strictly needed. Think of walking through your house before a trip: lock every window, unplug what you're not using, hide the spare key.

> 🔑 **In simple terms:** hardening = close every door and window you don't actually use.

Objective 2.5 lists these specific host-hardening techniques. Here they are at a glance, then explained one by one below.

| Hardening technique | In one line | Fixes |
|---------------------|-------------|-------|
| Full-disk encryption | Scramble the disk so theft can't read it | Device theft, data-at-rest exposure |
| Endpoint protection / EDR | Antivirus that watches behavior and can respond | Malware, ransomware, fileless attacks |
| Host-based firewall | Firewall running *on the device itself* | Unauthorized network access, lateral movement |
| HIPS | Watches the host and **blocks** bad behavior live | Exploit attempts, suspicious behavior |
| Disable ports/protocols | Close doors you don't use | Attack-surface exposure, insecure services |
| Change default passwords | Replace factory `admin/admin` | Trivial access via published defaults |
| Remove unnecessary software | Uninstall bloatware and unused roles | Fewer apps to patch and exploit |

#### Encryption (on the host)
Turn on **full-disk encryption** (e.g. the OS's built-in disk encryption) so a lost or stolen device's data stays unreadable. *Fixes:* device theft and data-at-rest exposure.

#### Installation of endpoint protection
Install **endpoint protection** — antivirus/anti-malware and, better still, **EDR** (Endpoint Detection and Response, which watches behavior and can act on its own). *Fixes:* malware, ransomware, and fileless attacks (malware that runs in memory without a file) on the host.

#### Host-based firewall
A **host-based firewall** runs *on the device itself* and filters that one device's incoming and outgoing traffic — protecting it even from other machines on the same network zone. *Fixes:* unauthorized network access to the host, and lateral movement.

#### Host-based intrusion prevention system (HIPS)
A **HIPS** watches activity on a single host and **blocks** malicious behavior in real time. Its detect-only cousin is a **HIDS** — Host-based Intrusion *Detection* System, which alerts but does *not* block. *Fixes:* exploit attempts and suspicious behavior on the endpoint.

> 🔑 **In simple terms:** HIPS is a guard who *stops* the intruder; HIDS is a camera that only *reports* them.

#### Disabling ports/protocols
Turn off network **ports** (numbered doors that services listen on) and **protocols** (languages devices use to talk) that aren't needed — every open port is a possible door. Close unused listeners and switch off insecure old protocols (e.g. Telnet, SMBv1). *Fixes:* attack-surface exposure and abuse of unnecessary/insecure services.

#### Default password changes
Change all **default credentials** (the manufacturer's built-in username/password) before a device goes live. Default passwords are published online and are the first thing attackers and IoT botnets try. *Fixes:* trivial unauthorized access via well-known defaults.

#### Removal of unnecessary software
Uninstall software, apps, and services the system doesn't need (**bloatware** and unused roles). Less installed software means fewer holes to patch and exploit. *Fixes:* attack-surface reduction and risk from unpatched third-party apps.

> 📝 **Exam tip:** If a question describes locking down a *single computer/server/device*, think **hardening**. If it describes protecting the *network or organization*, think the **enterprise mitigation** list. And remember: HIPS **prevents/blocks**; HIDS only **detects/alerts** — that one-word difference is a classic exam trap.

> 🖼️ *Suggested image: a side-by-side of a "flat network" (all devices on one wire) versus a "segmented network" (zones separated by firewalls), showing an attacker blocked at a zone boundary.*

---

## 3. How It Works (Step by Step) ⚙️

You don't use these one at a time — they stack into layers, so a would-be disaster becomes a contained incident. The timeline below walks through those layers in the order a well-run system applies them, from before it ever touches the internet to the day it's retired.

```mermaid
timeline
    title Layered defense — from build to retirement
    Harden the host : Change defaults, remove software : Disable ports, install EDR + host firewall, encrypt disk
    Enforce baseline : Posture check confirms secure config : Drift auto-corrected, non-compliant devices denied
    Gate every request : Authenticate users and services : Grant least privilege only
    Contain by design : Segment traffic into zones : Isolate/quarantine infected hosts
    Block the unknown : Allow list stops unapproved code : Malware that lands still can't run
    Protect the data : Encrypt at rest and in transit : Anything reached is unreadable
    Watch everything : SIEM correlates logs and alerts : Team responds, patching closes the flaw
    Retire safely : Revoke accounts : Sanitize or destroy storage
```

Each layer assumes the one before it might fail. Hardening shrinks the target. Access control shrinks what a stolen account can do. Segmentation shrinks how far an infection travels. Encryption shrinks the value of stolen data. Monitoring makes sure you *notice*.

Now watch one attacker try to punch through those layers. This flowchart traces a single intruder getting stopped, decision by decision.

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

The key point: the attacker has to beat *every* layer, but the defender only needs *one* layer to hold. That's why we stack them.

Here's the same idea as a live exchange — one request from an infected laptop running into an allow list and a monitoring layer.

```mermaid
sequenceDiagram
    participant M as Malware on laptop
    participant AL as Application allow list
    participant SEG as Segmentation firewall
    participant SIEM as Monitoring (SIEM)
    M->>AL: Try to execute
    AL-->>M: Denied — not on approved list
    M->>SEG: Try to reach server zone
    SEG-->>M: Blocked — different segment
    M->>SIEM: (attempts logged)
    SIEM->>SIEM: Correlate + raise alert
    SIEM-->>M: Host quarantined, then patched
```

---

## 4. Real-World Examples 🌍

**WannaCry ransomware (2017).** This worm spread by exploiting a known SMBv1 flaw that Microsoft had *already patched two months earlier*. Three mitigations from this objective would each have blunted it: **patching** (the fix existed), **disabling the insecure SMBv1 protocol**, and **segmentation** (to stop the worm hopping between machines). Organizations that had done any one of these fared far better.

**Mirai botnet (2016).** Mirai hijacked hundreds of thousands of internet-connected cameras and routers just by trying a short list of **default passwords**. One mitigation would have stopped it cold: **changing default credentials** at install. That's exactly why "default password changes" gets called out in the objective.

**Stolen-laptop scenario (realistic).** A salesperson's laptop is stolen from a car. Because IT enforced **full-disk encryption** as a baseline, the customer data on it is unreadable — a lost asset, not a reportable breach. Unencrypted, the company would owe breach notifications to every affected customer.

> 📝 **Exam tip:** Each story maps to one *specific* mitigation. Exam scenarios do the same — read for the clue ("default password", "spread between machines", "stolen device") and match it to the technique.

---

## 5. Tools of the Trade 🧰

These are common ways each mitigation is actually done. The commands are illustrative and safe to reason about — run them only on systems you own or are authorized to manage.

**Host-based firewall (Linux `ufw`)** — allow only SSH, block the rest by default:
```bash
sudo ufw default deny incoming   # block everything inbound by default
sudo ufw allow 22/tcp            # permit SSH only
sudo ufw enable                  # turn the firewall on
```
Deny-by-default is the hardening mindset: open only what you need.

**Disabling unnecessary ports/protocols (find what's listening)** — take inventory before you close anything:
```bash
ss -tulpn      # list all listening TCP/UDP ports and their processes
```
Anything listening that you don't recognize or need is a candidate to disable or uninstall.

**Application allow listing (Windows AppLocker, PowerShell)** — view the enforced policy:
```powershell
Get-AppLockerPolicy -Effective    # show the active allow-list rules
```
AppLocker (or Windows Defender Application Control) lets only approved publishers/paths run.

**Least privilege / access control (Linux permissions)** — restrict a sensitive file:
```bash
chmod 600 /etc/app/secrets.conf   # owner read/write only; group & others: nothing
```
`600` grants the minimum access — the file's owner, and no one else.

**Configuration enforcement (baseline standards)** — these are key frameworks, not a single command:
- **CIS Benchmarks** — agreed-upon secure-configuration guides, one per OS/app.
- **DISA STIGs** — U.S. government hardening standards.
- **SCAP** — a file format that lets tools *automatically check* systems against a baseline.

**Encryption (data in transit, verify TLS)**:
```bash
openssl s_client -connect example.com:443    # inspect the server's TLS certificate/handshake
```
Confirms that traffic to a host is protected by TLS.

---

## 6. Hands-On / Practice 🧪

> ⚠️ **Warning:** Do this only on a personal lab VM or a machine you own. Hardening changes can lock you out — take a snapshot first.

**Goal (Level 1 guided walk-through):** harden a fresh Linux VM using techniques from this objective, and confirm each one took effect.

**Step 1 — Inventory the attack surface.**
```bash
ss -tulpn
```
*Expected output:* a list of listening ports. *What it means:* note anything unexpected (e.g. an old print or mail service). Each line is a potential door — you'll close what you don't need.

**Step 2 — Remove unnecessary software.**
```bash
sudo apt list --installed | less     # review installed packages
sudo apt remove telnetd              # example: remove an insecure legacy service
```
*What it means:* fewer packages = fewer future vulnerabilities. Telnet sends passwords in clear text, so it should never be installed.

**Step 3 — Disable an insecure protocol / close ports (host firewall).**
```bash
sudo ufw default deny incoming
sudo ufw allow 22/tcp
sudo ufw enable
sudo ufw status verbose
```
*Expected output:* status `active`, with a single `22/tcp ALLOW` rule. *What it means:* you've enforced *deny-by-default* — only SSH is reachable.

**Step 4 — Apply least privilege to a secret file.**
```bash
echo "db_password=example" | sudo tee /root/secret.conf
sudo chmod 600 /root/secret.conf
ls -l /root/secret.conf
```
*Expected output:* `-rw------- 1 root root ...`. *What it means:* only root can read it — least privilege enforced.

**Step 5 — Patch the system.**
```bash
sudo apt update && sudo apt upgrade -y
```
*What it means:* this closes known vulnerabilities. In production you'd *test* patches first via change management.

**Step 6 — Validate.** Re-run `ss -tulpn` and `sudo ufw status`. Confirm only the ports you wanted are open and the firewall is active. You've now applied five distinct 2.5 mitigations: attack-surface reduction, disabling ports/protocols, host firewall, least privilege, and patching.

**Quick self-check (with answers):**
1. *A worm is spreading between machines on one flat network. Which mitigation best stops the spread?* → **Segmentation** (limits lateral movement).
2. *You want to guarantee no unapproved program can execute, even brand-new malware.* → **Application allow listing**.
3. *A device ships with the password `admin/admin`.* → **Change default credentials** (hardening).
4. *Prevention failed and you need to know an attack happened.* → **Monitoring** (SIEM/logging).

---

## 7. Pitfalls & Best Practices ⚠️

**Common mistakes**
- **Relying on one control.** No single mitigation is enough; skipping detection (monitoring) means breaches go unnoticed for months.
- **Deny listing when allow listing is warranted.** Banned lists miss zero-day malware. In high-security zones, prefer allow listing.
- **"Patch later."** Delayed patching is the number-one cause of breached systems. Unpatched, internet-facing systems get found within minutes.
- **Leaving defaults in place.** Default passwords and default-open ports/services are attacker starting points.
- **Confusing HIDS with HIPS.** HIDS only alerts; HIPS blocks. Pick the wrong one and you leave a gap.
- **Segmentation with over-permissive rules.** A zone with an "allow any-to-any" firewall rule isn't really segmented.
- **Forgetting decommissioning.** Orphaned, unpatched systems and un-wiped disks leak data long after "retirement."

**Best practices**
- **Defense in depth:** layer hardening + enterprise mitigations so one failure isn't fatal.
- **Deny by default:** open ports, protocols, and permissions only when there's a reason to.
- **Baseline + enforce:** define a secure config (CIS/STIG) and continuously verify it (configuration enforcement / posture checks).
- **Least privilege everywhere:** for users, services, and processes alike.
- **Patch on a schedule, through change management:** test, then deploy.
- **Encrypt data at rest and in transit** by default.
- **Pair detection with prevention:** every preventive layer should have a monitoring layer behind it, plus a plan to isolate compromised hosts.

---

## 8. Key Terms 🔑

| Term | Definition |
|------|------------|
| **Mitigation** | An action or control that reduces the likelihood or impact of a threat/vulnerability. |
| **Segmentation** | Dividing a network into isolated zones to limit traffic and lateral movement. |
| **Microsegmentation** | Segmentation down to individual workloads; core to Zero Trust. |
| **Access control** | Mechanisms deciding who/what may access which resource (authentication + authorization + enforcement). |
| **ACL (Access Control List)** | Rules on a resource specifying who may access it. |
| **Application allow list** | The list of the *only* programs permitted to run; all else is blocked (deny list is the inverse). |
| **Isolation** | Fully separating a system/process/user to keep a compromise from spreading (e.g. sandboxing, quarantine, air gap). |
| **Patching** | Applying vendor updates that fix security flaws in software/firmware/OS. |
| **Encryption** | Scrambling data with a key so only key-holders can read it (protects data at rest / in transit / in use). |
| **Monitoring** | Continuous log/alert/behavior review to detect malicious activity. |
| **SIEM (Security Information and Event Management)** | A system that aggregates and correlates logs to surface alerts. |
| **Least privilege (PoLP)** | Granting the minimum access necessary and no more. |
| **Configuration enforcement** | Keeping systems on an approved secure baseline and correcting drift. |
| **Baseline** | A known-good, approved configuration standard. |
| **Decommissioning** | Securely retiring a system/data (revoke access, sanitize/destroy storage). |
| **Hardening** | Reducing a host's attack surface by disabling/removing/locking down what isn't needed. |
| **Endpoint protection** | Antivirus/anti-malware, and EDR (Endpoint Detection and Response). |
| **Host-based firewall** | A firewall running on the device itself, filtering its own traffic. |
| **HIPS (Host-based Intrusion Prevention System)** | Monitors one host and **blocks** malicious behavior. |
| **HIDS (Host-based Intrusion Detection System)** | Monitors one host and **alerts** (does not block). |
| **Default credentials** | A device's built-in factory username/password; must be changed at install. |
| **Attack surface** | The total set of points where an attacker could try to get in or pull data out. |

---

### Mitigation → threat/vulnerability mapping table

This is the single most exam-useful table in the module. Exam questions hand you a scenario and ask which mitigation fits, so read it right-to-left: find the threat, pick the mitigation.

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

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What is a mitigation?

- A. A vulnerability in a system
- B. An action or control that reduces the likelihood or impact of a threat/vulnerability
- C. A type of malware
- D. A threat actor's motivation

<details><summary>Answer</summary>

**B.** A mitigation is any move that makes an attack less likely to work or less painful when it does.

</details>

**Q2.** What does segmentation do?

- A. Encrypts data at rest
- B. Divides a network into isolated zones to limit traffic and lateral movement
- C. Removes unnecessary software from a host
- D. Correlates logs into alerts

<details><summary>Answer</summary>

**B.** Segmentation splits a network into walled-off zones so a break-in stays in one room, limiting lateral movement.

</details>

**Q3.** The two families of techniques in Objective 2.5 are enterprise mitigations and…

- A. Cryptographic solutions
- B. Threat modeling
- C. Hardening techniques
- D. Incident response

<details><summary>Answer</summary>

**C.** The objective splits into enterprise mitigations (whole network/org) and hardening techniques (a single host).

</details>

**Q4.** What does the principle of least privilege (PoLP) grant?

- A. Full admin rights to speed up work
- B. The minimum access needed to do the job, and nothing more
- C. Access based on physical location only
- D. Read access to all files

<details><summary>Answer</summary>

**B.** Least privilege gives every user, service, and process the smallest key ring that still lets them work.

</details>

**Q5.** What is the one-word difference between HIPS and HIDS?

- A. HIPS detects; HIDS blocks
- B. HIPS blocks; HIDS only detects/alerts
- C. They are identical
- D. HIPS is network-based; HIDS is host-based

<details><summary>Answer</summary>

**B.** HIPS prevents/blocks malicious behavior; HIDS only detects and alerts — a classic exam trap.

</details>

### 🟡 Medium

**Q6.** Why does allow listing stop zero-day malware while deny listing does not?

- A. Allow listing scans files for signatures
- B. Allow listing blocks anything not explicitly approved, so brand-new malware simply can't run
- C. Deny listing encrypts unknown files
- D. Allow listing requires less admin effort

<details><summary>Answer</summary>

**B.** If it isn't on the approved list it can't run, so even never-before-seen malware is blocked — a deny list only stops what you already knew was bad.

</details>

**Q7.** How is isolation stricter than segmentation?

- A. Isolation only applies to networks
- B. Segmentation limits communication between zones; isolation removes it entirely
- C. Isolation allows any-to-any traffic
- D. There is no difference

<details><summary>Answer</summary>

**B.** Segmentation limits traffic between zones; isolation (sandbox, air gap, quarantine) cuts it off completely.

</details>

**Q8.** The module says "a stolen encrypted laptop is a lost asset; a stolen unencrypted laptop is a ___."

- A. Minor inconvenience
- B. Data breach
- C. Hardening failure
- D. Configuration drift

<details><summary>Answer</summary>

**B.** Encryption is what turns a data breach into merely a lost asset — the stolen unencrypted laptop is a reportable data breach.

</details>

**Q9.** What does configuration enforcement primarily fix?

- A. Lateral movement
- B. Configuration drift, insecure defaults, and non-compliant/rogue devices
- C. Data remnants on retired disks
- D. Phishing emails

<details><summary>Answer</summary>

**B.** It keeps systems on an approved baseline and re-applies drift, fixing insecure defaults and denying non-compliant devices.

</details>

**Q10.** Which frameworks/standards drive configuration enforcement per the module?

- A. CVE and CVSS
- B. MITRE ATT&CK and STRIDE
- C. CIS Benchmarks, DISA STIGs, and SCAP
- D. RADIUS and TACACS+

<details><summary>Answer</summary>

**C.** CIS Benchmarks and DISA STIGs define secure baselines; SCAP is a format that lets tools automatically check systems against a baseline.

</details>

### 🔴 Difficult

**Q11.** A worm is spreading between machines on one flat network. Which single mitigation best stops the spread?

- A. Full-disk encryption
- B. Segmentation (limits lateral movement)
- C. Changing default passwords
- D. Monitoring

<details><summary>Answer</summary>

**B.** Segmentation contains the worm to one zone, stopping lateral movement across a flat network.

</details>

**Q12.** WannaCry (2017) exploited an SMBv1 flaw Microsoft had patched two months earlier. Which THREE mitigations from this objective would each have blunted it?

- A. Encryption, monitoring, and decommissioning
- B. Patching, disabling the insecure SMBv1 protocol, and segmentation
- C. Least privilege, allow listing, and HIDS
- D. Host firewall, access control, and isolation

<details><summary>Answer</summary>

**B.** The patch existed (patching), SMBv1 was insecure (disable ports/protocols), and segmentation would have stopped the worm hopping between machines.

</details>

**Q13.** You must guarantee that no unapproved program can execute, even brand-new malware no scanner has seen. Which mitigation fits?

- A. Deny listing
- B. Application allow listing
- C. Monitoring
- D. Host-based firewall

<details><summary>Answer</summary>

**B.** Allow listing blocks everything not explicitly approved, so even a never-before-seen executable can't run.

</details>

**Q14.** In the layered-defense flowchart, an attacker beats the hardened endpoint but lands on a low-privilege account and then cannot reach the server zone. Which two layers held?

- A. Encryption and monitoring
- B. Least privilege and network segmentation
- C. Allow listing and HIPS
- D. Decommissioning and patching

<details><summary>Answer</summary>

**B.** Least privilege limited the damage on the host, and segmentation blocked lateral movement to the servers — the defender only needs one layer to hold.

</details>

**Q15.** A salesperson's laptop is stolen from a car but the company owes no breach notifications. Which enforced baseline control made the difference, and what does the module say it fixes?

- A. Host-based firewall; unauthorized network access
- B. Full-disk encryption; device theft and data-at-rest exposure
- C. HIPS; exploit attempts
- D. Decommissioning; data remnants

<details><summary>Answer</summary>

**B.** Enforced full-disk encryption made the data unreadable — a lost asset, not a reportable breach — addressing device theft and data-at-rest exposure.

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
