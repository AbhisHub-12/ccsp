# Cyber Security Introduction & Kali Setup 🛡️

> **What you'll learn:** the big-picture ideas behind cyber security and ethical hacking, how to install and configure Kali Linux in a virtual machine, and the essential Linux command-line skills every beginner needs.
>
> **Prerequisites:** a computer with virtualization support (Intel VT-x / AMD-V), 8 GB+ RAM, ~40 GB free disk, and basic keyboard comfort — no prior security or Linux experience required.

| Field | Value |
|-------|-------|
| 📘 Course | Skillogic Cyber Security Professional |
| 🔖 Course code | SKL-CSP1-710 |
| 📦 Module | Cyber Security Introduction & Kali Setup |
| 🎯 Level | Professional Level 1 (level1) |

---

> 📺 **Watch — top video on this topic:** [![YouTube](https://img.shields.io/badge/▶_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=z5nc9MDbvkw) [Introduction To Cyber Security — Training For Beginners (Simplilearn)](https://www.youtube.com/watch?v=z5nc9MDbvkw)

---

## 1. In Plain English

Think of your **house**: doors with locks, a fence, a porch camera, the habit of checking the windows before bed. **Cyber security** is the same idea — but the "house" is your data and the systems holding it (email, bank account, a company's customer database, a hospital's patient records). The "burglars" are people or automated programs trying to steal, damage, or ransom what's inside.

Now imagine hiring a locksmith to break into your *own* house — not to rob you, but to find weak spots before a real burglar does. That's **ethical hacking** (a.k.a. penetration testing / "pentesting"): attacking systems *with permission* to find vulnerabilities so they get fixed.

> 🔑 **Key idea:** The only difference between an ethical hacker and a criminal is **authorization** and **intent**. The skills are identical.

To do the job you need a toolbox. **Kali Linux** is the most popular one — a free OS pre-loaded with hundreds of security tools, like a mechanic's tool chest that arrives already stocked. We run it inside a **virtual machine (VM)** — a fully working computer that exists only as software, safely sandboxed inside your real machine.

**Why a beginner should care:** almost everything you value lives on a network, and demand for defenders far outstrips supply. Learning to think like an attacker — safely and legally — is the fastest path to defending. This module is the foundation: by the end you'll have a working lab and the command-line fluency to use it.

---

## 2. Core Concepts

### 🎯 What Security Protects: the CIA Triad

Security has three goals, the **CIA triad** (no relation to the spy agency). Every attack violates at least one; every defense protects at least one — keep it as a mental checklist.

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/c5/CIAJMK1209-en.svg/960px-CIAJMK1209-en.svg.png" alt="CIA triad of confidentiality, integrity and availability" width="380">
*The CIA triad: Confidentiality, Integrity, and Availability (Wikimedia Commons).*

| Goal | Means | Example |
|------|-------|---------|
| 🔒 **Confidentiality** | Keep info secret from those who shouldn't see it | Encrypting a password file so a thief who copies it still can't read it |
| ✅ **Integrity** | Ensure data isn't tampered with | Detecting a bank balance changed from $100 to $100,000 |
| 🟢 **Availability** | Keep systems up for legitimate users | Defending against a traffic flood that knocks a site offline |

### Vulnerability, Threat, Exploit, Risk

These four are often confused. Define them once, use them precisely.

| Term | Plain meaning | Burglar analogy |
|------|---------------|-----------------|
| **Vulnerability** | A weakness in a system | An unlocked window |
| **Threat** | Anything that *could* exploit it | A burglar walking down the street |
| **Exploit** | The technique/code that takes advantage | The crowbar prying the window open |
| **Risk** | Likelihood × impact if it happens | Roughly: *Threat × Vulnerability × Impact* |

### Ethical vs. Malicious Hacking

Hackers are grouped by "hat color." An ethical hacker always operates under a defined **scope** (what's allowed) and a **rules of engagement** document, backed by a signed contract or — for learning — an intentionally vulnerable target.

| Hat | Authorization | Intent |
|-----|---------------|--------|
| ⚪ White hat | Yes — explicit permission | Improve security |
| ⚫ Black hat | No | Personal gain / harm |
| 🩶 Grey hat | Often none, but no malice | Mixed; legally risky |

> ⚠️ **Warning:** Testing a system you don't own or lack written permission to test is a crime in most countries — e.g., the **Computer Fraud and Abuse Act** (US) and the **Computer Misuse Act** (UK).

### The Penetration Testing Phases

Professional pentesting follows a repeatable lifecycle (aligned with EC-Council and PTES, the Penetration Testing Execution Standard).

```mermaid
timeline
    title Penetration Testing Lifecycle
    Reconnaissance : Gather info — domains, IPs, employees
                   : Passive (no contact) or Active (probing)
    Scanning / Enumeration : Find live hosts, open ports
                           : Identify services and versions
    Gaining Access : Use a vulnerability for a foothold
    Maintaining Access : Keep the foothold like a real attacker would
    Covering Tracks / Reporting : Ethical hackers DOCUMENT
                                : Clear report so defenders can fix
```

> 💡 **Tip:** Criminals *cover tracks*; ethical hackers *document*. The report is the deliverable that justifies the whole engagement.

### What Kali Linux Is

**Kali Linux** is a Debian-based distribution maintained by Offensive Security, purpose-built for penetration testing and digital forensics. "Debian-based" means it shares Debian/Ubuntu's package system and command structure, so skills transfer. It ships with **600+ pre-installed tools** (Nmap, Metasploit, Wireshark, Burp Suite, and more), saving days of setup.

### What a Virtual Machine Is

A **VM** is a software emulation of a physical computer. A **hypervisor** (VirtualBox or VMware) carves out a slice of your real CPU, RAM, and disk and presents it to a "guest" OS as if it were real hardware.

| Benefit | What it gives you |
|---------|-------------------|
| 🧱 **Isolation** | Malware or mistakes stay inside the sandbox |
| 📸 **Snapshots** | Save exact state, roll back instantly |
| 🗑️ **Disposability** | Delete and recreate freely |

### NAT vs. Host-Only Networking

When creating a VM you choose how it talks to the network.

| Mode | Internet access | Reachable from LAN | Best for |
|------|-----------------|--------------------|----------|
| **NAT** | ✅ Yes (shares host's) | ❌ Hidden behind host | General use / updates |
| **Host-only** | ❌ No | Host + other VMs only | 🧪 Attack labs |

> 🔑 **Key idea:** For a lab full of intentionally vulnerable machines, use **host-only** (or an internal network) so you never expose a deliberately broken machine to the internet.

---

## 3. How It Works (Step by Step)

The end-to-end flow of building the lab and running a first authorized assessment:

1. **Install a hypervisor** (VirtualBox or VMware) on your host OS.
2. **Download the Kali image** from the official `kali.org` site (pre-built VM image is fastest).
3. **Verify the SHA-256 checksum** against Kali's published value — proves the file wasn't corrupted or tampered with (an *integrity* check — the CIA triad in action).
4. **Create / import the VM**, allocating CPU cores, RAM (4 GB+), and disk.
5. **Set networking** to host-only or internal so the lab is isolated.
6. **Boot, update, snapshot** — take a clean snapshot you can always return to.
7. **Add a vulnerable target VM** (e.g., Metasploitable 2) on the same isolated network.
8. **Run the pentest lifecycle**: recon → scan → enumerate → exploit → report.

```mermaid
flowchart TD
    A[Host OS] --> B[Install Hypervisor<br/>VirtualBox / VMware]
    B --> C[Download Kali image<br/>from kali.org]
    C --> D{Verify SHA-256<br/>checksum?}
    D -- match --> E[Create / Import VM<br/>CPU, RAM, Disk]
    D -- mismatch --> C
    E --> F[Set host-only / internal<br/>network for isolation]
    F --> G[Boot Kali<br/>apt update and upgrade]
    G --> H[Take clean snapshot]
    H --> I[Add vulnerable target VM<br/>e.g. Metasploitable 2]
    I --> J[Recon]
    J --> K[Scan and Enumerate]
    K --> L[Exploit / Gain Access]
    L --> M[Document and Report]
    M --> H
```

> 🖼️ *Suggested image: VirtualBox "New VM" wizard showing Kali Linux name, type Linux, and Debian 64-bit selected.*

---

## 4. Real-World Examples

| Breach | What went wrong | CIA goal violated | Lesson |
|--------|-----------------|-------------------|--------|
| 🦠 **WannaCry (2017)** | Ransomware worm hit 200,000+ machines in 150 countries via a known Windows SMB flaw that *already had a patch* | Availability (+ Integrity) | The gap between "vulnerability known" and "vulnerability patched" is where attackers live |
| 🗂️ **Equifax (2017)** | Unpatched Apache Struts flaw exposed personal data of ~147 million people | Confidentiality | A routine vulnerability scan + patch — exactly what this course teaches — would have flagged it |

**Authorized scenario — a small-business engagement.** A 50-person company hires a pentester who signs a scope document limiting testing to two public IPs. They spin up Kali in a VM, run recon and a port scan, find an outdated web server, confirm (without disrupting service) it's exploitable, and deliver a report recommending an upgrade. Nothing is stolen, nothing breaks, and the hole is fixed before a black hat finds it. **This is the entire job in miniature — and it starts from the lab you build here.**

---

## 5. Tools of the Trade

These ship with Kali. Here's a first taste; you'll use them all course long.

| Tool | Role | One-liner to launch |
|------|------|---------------------|
| 🗺️ **Nmap** | Discover hosts, ports, services/versions — the scanning workhorse | `nmap -sV -O <ip>` |
| 💥 **Metasploit** | Ready-made exploits/payloads to validate a vulnerability | `msfconsole` |
| 🦈 **Wireshark** | Graphical packet capture & analysis | `wireshark &` |
| 📦 **apt** | Install / update / remove software | `sudo apt update && sudo apt full-upgrade -y` |

**Flag reference:**

| Flag | Tool | Effect |
|------|------|--------|
| `-sV` | Nmap | Probe open ports for service versions |
| `-O` | Nmap | Attempt OS detection |
| `-sn` | Nmap | Ping sweep (find hosts, no port scan) |
| `-oN` | Nmap | Write a clean "normal" report to a file |
| `&` | shell | Run a command in the background |
| `-y` | apt | Auto-confirm prompts |

> 💡 **Tip:** Inside `msfconsole` you `search` for an exploit, `use` it, `set` options like `RHOSTS` (target), then `run`. Detailed exploitation comes in later modules.

> 🖼️ *Suggested image: Wireshark capturing live traffic, with the packet list, detail pane, and hex view visible.*

---

## 6. Hands-On Lab (Authorized / Lab-Only) 🧪

> ⚠️ **Warning:** Perform these steps **only** against systems you own or are explicitly authorized to test — here, your own isolated lab VMs. Never point these tools at machines or networks you don't control.

**Goal:** Build the lab, then perform recon and scanning against **Metasploitable 2** (a deliberately broken Linux VM made for practice).

**Setup:** Two VMs on the same **host-only** network — Kali (attacker) and Metasploitable 2 (target), both on `192.168.56.0/24` (your numbers may differ).

```mermaid
graph LR
    subgraph HostOnly["Host-only network 192.168.56.0/24 — isolated"]
        K["Kali Linux<br/>attacker<br/>.102"]
        M["Metasploitable 2<br/>target<br/>.101"]
    end
    K -->|"nmap -sn / -sV"| M
    M -.->|open ports & versions| K
```

### Step 1 — Confirm Kali's network details
```bash
ip addr show
```
Look for an interface (often `eth0`) with an `inet` line like `192.168.56.102/24`. That's Kali's address; note the network — you'll scan the rest of it.

### Step 2 — Discover live hosts
```bash
nmap -sn 192.168.56.0/24
```
`-sn` does a "ping sweep" — finds which hosts are up without scanning ports. You'll get a short list of `Host is up`. One of them (not Kali's IP, not the gateway `.1` or `.100`) is Metasploitable — suppose `192.168.56.101`.

### Step 3 — Scan ports and service versions
```bash
nmap -sV 192.168.56.101
```
Expected output (Metasploitable 2 is famously wide open):
```
PORT     STATE SERVICE     VERSION
21/tcp   open  ftp         vsftpd 2.3.4
22/tcp   open  ssh         OpenSSH 4.7p1 Debian
23/tcp   open  telnet      Linux telnetd
80/tcp   open  http        Apache httpd 2.2.8
3306/tcp open  mysql       MySQL 5.0.51a
...
```

> 🔑 **Key idea:** The `VERSION` column is gold — old versions (like `vsftpd 2.3.4`) are publicly documented as vulnerable. You've just completed *enumeration*: you know what's running and how old it is.

> 🖼️ *Suggested image: Terminal showing `nmap -sV` output against Metasploitable 2 with the open-port table highlighted.*

### Step 4 — Identify which findings matter

| Finding | Port | Concern | CIA goal |
|---------|------|---------|----------|
| Telnet (plaintext creds) | 23 | Credentials sent unencrypted | Confidentiality |
| FTP (plaintext creds) | 21 | Credentials sent unencrypted | Confidentiality |
| Aged Apache | 80 | Known web vulns | Integrity / Availability |
| Aged MySQL | 3306 | Known DB vulns | Integrity / Availability |

Write these down — this list *is* the start of a pentest report.

### Step 5 — Cross-confirm the web service (read-only)
```bash
curl -I http://192.168.56.101
```
`-I` fetches only HTTP headers; you'll see `Server: Apache/2.2.8`, confirming Nmap's finding. Cross-confirming with a second tool is good practice.

### Step 6 — Save your evidence
```bash
nmap -sV -oN ~/lab/metasploitable_scan.txt 192.168.56.101
```
`-oN` writes a clean report to a file. Real engagements live or die by good notes — build the habit now.

**Lab takeaway:** in six commands you found the target, mapped its attack surface, identified concrete weaknesses, and saved evidence — the recon-and-scan core of every assessment, performed safely inside an isolated lab.

---

## 7. Countermeasures & Defenses

The blue team (defenders) counters exactly what you just did. Each defense maps back to a step in the attack.

```mermaid
mindmap
  root((Blue Team Defenses))
    Reduce attack surface
      Close unused ports
      SSH over Telnet
      SFTP/FTPS over FTP
      Least privilege
    Patch and harden
      Keep OS/software updated
      Scheduled vuln scans
      OpenVAS / Nessus
      Remove default creds
    Detect
      IDS/IPS Snort, Suricata
      SIEM log aggregation
      Watch for noisy recon
    Contain and respond
      Network segmentation
      Firewalls
      Incident response plan
      Tested backups
```

| Goal | Key actions | Counters which attack step |
|------|-------------|----------------------------|
| 🚪 **Reduce attack surface** | Close unused ports; replace Telnet→SSH, FTP→SFTP/FTPS; least privilege | Scanning / Enumeration |
| 🩹 **Patch & harden** | Update everything; scheduled scans (OpenVAS/Nessus); remove default creds | Exploitation (WannaCry & Equifax were unpatched-software failures) |
| 🔍 **Detect** | IDS/IPS (Snort/Suricata); SIEM log aggregation; watch for noisy recon | Reconnaissance / Scanning |
| 🧯 **Contain & respond** | Network segmentation; firewalls; incident response plan; tested backups | Maintaining Access / impact |

> 💡 **Tip:** Your host-only lab network is **segmentation in miniature** — a breach in one segment can't reach everything else.

---

## 8. Key Terms

| Term | Definition |
|------|------------|
| **Cyber security** | Protecting systems and data from unauthorized access, alteration, or disruption |
| **Ethical hacking / pentesting** | Authorized simulated attacks to find and fix vulnerabilities |
| **CIA triad** | Confidentiality, Integrity, Availability — the three goals of security |
| **Vulnerability** | A weakness that can be exploited |
| **Threat** | A potential cause of an unwanted incident |
| **Exploit** | A technique or code that takes advantage of a vulnerability |
| **Risk** | The likelihood and impact of a threat exploiting a vulnerability |
| **Scope / Rules of Engagement** | The agreed boundaries and rules for an authorized test |
| **Kali Linux** | A Debian-based distro pre-loaded with security tools |
| **Virtual machine (VM)** | A software-emulated computer running on a host |
| **Hypervisor** | Software (VirtualBox/VMware) that creates and runs VMs |
| **Snapshot** | A saved VM state you can roll back to |
| **NAT / Host-only** | VM network modes; host-only isolates the VM from the internet |
| **Reconnaissance** | The information-gathering phase of an attack |
| **Enumeration** | Listing services, versions, and details of a target |
| **Metasploitable 2** | An intentionally vulnerable Linux VM for practice |

## 9. Summary & Takeaways

- 🎯 Cyber security protects **Confidentiality, Integrity, Availability** — use the CIA triad as your checklist for every attack and defense.
- ⚖️ **Ethical hacking is defined by authorization and intent**; the same skills protect when legal and are crimes when not. Always have a documented scope.
- 🔁 Learn the **pentest lifecycle** — recon → scanning/enumeration → exploitation → maintaining access → reporting — every engagement follows it.
- 🧰 **Kali Linux** gives a pre-stocked toolbox; running it in a **VM** keeps experiments isolated, snapshot-able, and disposable.
- 🧱 Use **host-only networking** and **snapshots** for safety and recovery, and always **verify downloads** by checksum.
- 🦠 Real breaches like **WannaCry** and **Equifax** stemmed from unpatched, known vulnerabilities — proactive scanning and patching is the core defense.
- 🛡️ The blue team counters recon by **reducing attack surface, patching, detecting (IDS/SIEM), and segmenting** networks.
- 💻 Basic **Linux command-line fluency** (`nmap`, `apt`, `ip addr`, `curl`, file navigation) is the prerequisite that makes every later module possible.

> 📚 **Further reading:** OWASP Testing Guide • NIST SP 800-115 (Technical Guide to Information Security Testing and Assessment) • MITRE ATT&CK framework • official Kali docs (kali.org/docs) • Penetration Testing Execution Standard (PTES).

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What are the three goals of the CIA triad?

- A. Control, Integrity, Authorization
- B. Confidentiality, Integrity, Availability
- C. Confidentiality, Isolation, Authentication
- D. Cryptography, Integrity, Access

<details><summary>Answer</summary>

**B.** The CIA triad is Confidentiality, Integrity, and Availability — the three goals of security.

</details>

**Q2.** According to the notes, what distribution is Kali Linux based on?

- A. Red Hat
- B. Arch
- C. Debian
- D. Gentoo

<details><summary>Answer</summary>

**C.** Kali Linux is a Debian-based distribution maintained by Offensive Security, so it shares Debian/Ubuntu's package system.

</details>

**Q3.** Which Nmap flag performs a ping sweep (find hosts, no port scan)?

- A. `-sV`
- B. `-O`
- C. `-oN`
- D. `-sn`

<details><summary>Answer</summary>

**D.** `-sn` does a ping sweep to find live hosts without scanning ports; `-sV` probes versions and `-O` attempts OS detection.

</details>

**Q4.** What is a hypervisor?

- A. A pre-installed security tool in Kali
- B. Software (VirtualBox/VMware) that creates and runs VMs
- C. A saved state of a VM you can roll back to
- D. A network mode that isolates a VM from the internet

<details><summary>Answer</summary>

**B.** A hypervisor is the software (VirtualBox or VMware) that carves out CPU/RAM/disk and runs guest VMs.

</details>

**Q5.** In the burglar analogy, which term is defined as "a weakness in a system"?

- A. Threat
- B. Exploit
- C. Vulnerability
- D. Risk

<details><summary>Answer</summary>

**C.** A vulnerability is the weakness (the unlocked window); a threat is what could exploit it and an exploit is the technique used.

</details>

### 🟡 Medium

**Q6.** According to the notes, what is the ONLY difference between an ethical hacker and a criminal?

- A. The tools they use
- B. The operating system they run
- C. Authorization and intent
- D. The skill level involved

<details><summary>Answer</summary>

**C.** The notes stress the skills are identical; only authorization and intent differ.

</details>

**Q7.** Why does the module recommend host-only networking for an attack lab?

- A. It gives the fastest internet access for updates
- B. It isolates deliberately vulnerable machines so they aren't exposed to the internet
- C. It makes the VMs reachable from the LAN for team testing
- D. It automatically encrypts all lab traffic

<details><summary>Answer</summary>

**B.** Host-only (or internal) networking keeps a lab of intentionally vulnerable machines isolated from the internet.

</details>

**Q8.** What distinguishes how a criminal versus an ethical hacker ends an engagement, per the notes?

- A. Criminals report; ethical hackers exploit
- B. Criminals cover tracks; ethical hackers document in a clear report
- C. Both cover their tracks identically
- D. Ethical hackers skip the reporting phase

<details><summary>Answer</summary>

**B.** Criminals *cover tracks*; ethical hackers *document* — the report is the deliverable that justifies the engagement.

</details>

**Q9.** Verifying a Kali download's SHA-256 checksum is an example of protecting which CIA goal?

- A. Confidentiality
- B. Availability
- C. Integrity
- D. Authorization

<details><summary>Answer</summary>

**C.** The checksum proves the file wasn't corrupted or tampered with — an integrity check.

</details>

**Q10.** Both WannaCry and Equifax breaches share what root cause according to the real-world examples?

- A. Zero-day vulnerabilities with no available fix
- B. Insider threats leaking credentials
- C. Known vulnerabilities that already had patches but were unpatched
- D. Physical break-ins at data centers

<details><summary>Answer</summary>

**C.** Both stemmed from known, patchable vulnerabilities (Windows SMB flaw and Apache Struts) that were left unpatched.

</details>

### 🔴 Difficult

**Q11.** In the lab, `nmap -sV` on Metasploitable 2 returns `21/tcp open ftp vsftpd 2.3.4`. Why is the VERSION column called "gold"?

- A. It confirms the port is filtered by a firewall
- B. Old versions are publicly documented as vulnerable, revealing exploitability
- C. It proves the service is encrypted
- D. It shows the host's MAC address

<details><summary>Answer</summary>

**B.** The version detail (like vsftpd 2.3.4) maps to publicly documented vulnerabilities — that's what makes it valuable.

</details>

**Q12.** You find Telnet open on port 23 during a lab scan. Which CIA goal is most directly at risk and why?

- A. Availability — Telnet floods the network
- B. Integrity — Telnet corrupts files
- C. Confidentiality — Telnet sends credentials unencrypted
- D. Authorization — Telnet bypasses login

<details><summary>Answer</summary>

**C.** Telnet transmits credentials in plaintext, so the concern is confidentiality of those credentials.

</details>

**Q13.** After building your lab you boot Kali, update it, and want a point you can always return to before experimenting. What should you do, per the workflow?

- A. Switch networking to NAT
- B. Re-download the Kali image
- C. Take a clean snapshot
- D. Delete the vulnerable target VM

<details><summary>Answer</summary>

**C.** Step 6 of the workflow is "Boot, update, snapshot" — take a clean snapshot you can always roll back to.

</details>

**Q14.** In the flowchart, if the SHA-256 checksum does NOT match Kali's published value, what happens next?

- A. Create/import the VM anyway
- B. Return to downloading the Kali image
- C. Set host-only networking
- D. Take a snapshot and continue

<details><summary>Answer</summary>

**B.** A mismatch loops back to re-download the image; only a match proceeds to creating the VM.

</details>

**Q15.** A defender wants to counter the *reconnaissance/scanning* step specifically. Which blue-team action from the notes fits best?

- A. Tested backups
- B. IDS/IPS (Snort/Suricata) watching for noisy recon
- C. Salted password hashing
- D. Removing default credentials

<details><summary>Answer</summary>

**B.** Detection via IDS/IPS and watching for noisy recon counters the reconnaissance/scanning step; backups and default-cred removal counter other phases.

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
