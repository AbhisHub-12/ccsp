# Penetration Testing Fundamentals

> **What you'll learn:** What a penetration test ("pentest") really is, the types and engagement models, and the step-by-step phases professionals follow to safely simulate a real attack — plus the tools, defenses, and reporting that make it useful.
> **Prerequisites:** Basic computer literacy, a rough idea of what a network and a web application are, and comfort using a command line. No prior security knowledge required.

| | |
|---|---|
| **Course** | Penetration Testing |
| **Course code** | SKL-PEN-712 |
| **Module** | Module 01 — Penetration Testing Fundamentals |
| **Level** | pentest |

---

> 📺 **Watch — top video on this topic:** [![YouTube](https://img.shields.io/badge/▶_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=B7tTQ272OHE) [Simple Penetration Testing Tutorial for Beginners](https://www.youtube.com/watch?v=B7tTQ272OHE)

---

## 1. In Plain English

You just installed a new home security system — locks, cameras, an alarm. You *think* it's secure, but you don't really know until someone tries to break in. So you hire a trusted locksmith: "Try to get in using any trick you can, then tell me exactly how you did it." That friendly burglar is a **penetration tester**, and the controlled break-in is a **penetration test**.

A penetration test is an **authorized, simulated cyberattack** against a system, network, or application. The goal isn't harm — it's to find weak spots *before* a real criminal does, and to prove which ones can actually be exploited.

> 🔑 **Key idea:** "Authorized" is the most important word. Doing the exact same thing *without* written permission is a crime in almost every country.

Why care as a beginner? Almost everything we rely on — banking apps, hospital records, the power grid, your email — runs on software, and software has bugs. Some bugs are doors an attacker can walk through. A pentest finds those doors on purpose so they can be locked. The skill pays well, and it teaches you to *think like an attacker* — the single best way to get good at defending systems.

> ⚠️ **Warning:** The golden rule for this entire module — everything offensive here is for systems you **own** or have **explicit written permission** to test. Pentesting is a profession built on trust, scope, and paperwork as much as technical skill.

---

## 2. Core Concepts

### 2.1 What Penetration Testing Is (and Isn't) 🎯

A **penetration test** is a structured, goal-driven exercise where a security professional (the **tester** or "ethical hacker") attempts to breach a system's defenses using real attacker techniques, then documents the findings and how to fix them.

It helps to distinguish it from two neighbours:

| Activity | What it does | What it proves |
|---|---|---|
| 🔍 **Vulnerability assessment** | Automated scan producing a *list* of potential weaknesses (outdated software, open port) | What *might* be wrong — not that it's exploitable |
| 💥 **Penetration test** | *Exploits* selected weaknesses to show real impact (used outdated software → got admin password → read customer DB) | What an attacker could *actually achieve* |
| 🥷 **Red teaming** | Broad, stealthy, objective-based simulation over a long period; tests people, process, and physical security too, while the **blue team** tries to catch them | Whether the whole organization can detect and respond |

> 💡 **Tip:** A pentest is usually **narrower and noisier** than a red-team engagement. Red teaming is about evading detection; a pentest is about thorough coverage.

### 2.2 Benefits of Penetration Testing ✅

- **Finds real, exploitable risk** — separates "scary-sounding but harmless" from "actually dangerous."
- **Validates defenses** — confirms firewalls, monitoring, and patching actually work.
- **Prioritizes remediation** — a ranked list so teams fix the most dangerous problems first.
- **Supports compliance** — PCI DSS (payment cards), HIPAA (healthcare), ISO 27001, and SOC 2 all expect regular testing.
- **Reduces breach cost** — finding a flaw is far cheaper than recovering from a breach, fines, and reputational damage.
- **Trains the defenders** — the blue team sees what real attacks look like in their own environment.

### 2.3 Engagement Models: How Much Does the Tester Know? 📦

The "box" terminology describes how much information the tester gets up front.

| Model | Tester's knowledge | Simulates | Trade-offs |
|---|---|---|---|
| ⬛ **Black box** | None — only a name or IP range | Outside attacker with no insider info | Realistic but slow; may miss deep flaws |
| 🔲 **Grey box** | Partial — e.g., a normal user login or basic architecture | A malicious user, or an attacker with a foothold | Balanced; efficient and still realistic |
| ⬜ **White box** | Full — source code, credentials, network diagrams | An insider, or a thorough audit | Most complete coverage; least realistic about "discovery" |

> 💡 **Tip:** Black box = a burglar who knows nothing about your house. Grey box = a guest who's seen your living room. White box = the architect with the full blueprints.

### 2.4 Types of Penetration Testing (by Target) 🗺️

The *target* determines the skills and tools used.

```mermaid
mindmap
  root((Pentest<br/>Types))
    Network
      External from internet
      Internal inside the LAN
      Ports, protocols, misconfig
    Web Application
      Injection
      Broken auth
      Broken access control
      OWASP Top 10
    Wireless
      Weak encryption WEP WPA2
      Rogue access points
      Evil twin networks
    Social Engineering
      Phishing emails
      Pretexting on phone
      Tailgating
    Mobile
      Android and iOS apps
      App backends
    Cloud
      Permissive storage buckets
      IAM roles
      Provider rules of engagement
    Physical
      Facility access
      Server rooms
      Unattended workstations
```

- **Network pentest** — servers, routers, switches, firewalls, and their services (open ports, weak protocols, misconfigurations). Split into **external** (from the internet) and **internal** (as if already inside the LAN — a malicious employee or compromised laptop).
- **Web application pentest** — websites and web APIs: injection flaws, broken authentication, broken access control. The **OWASP Top 10** is the industry reference list of common web risks.
- **Wireless pentest** — Wi-Fi and other radio networks: weak encryption (outdated WEP, weak WPA2 pre-shared keys), rogue access points, and "evil twin" networks that impersonate a legitimate hotspot.
- **Social engineering** — targets *people*: phishing emails, phone **pretexting** (a convincing invented story), and physical **tailgating** (following an employee through a secure door). Humans are often the easiest path in.
- **Mobile application testing** — Android/iOS apps and their backends.
- **Cloud pentest** — cloud configurations (overly permissive storage buckets, IAM roles). Providers impose **rules of engagement**, so authorization extends to the provider too.
- **Physical pentest** — physically accessing facilities, server rooms, or unattended workstations.

### 2.5 Key Supporting Concepts 🧩

| Term | Meaning |
|---|---|
| **Scope** | The explicit list of what may (and may not) be tested. Staying in scope is a legal and ethical requirement. |
| **Rules of Engagement (RoE)** | Agreed conditions: which targets, what times, which techniques (is DoS allowed?), and who to contact in an emergency. |
| **Vulnerability** | A weakness. |
| **Exploit** | The technique or code that takes advantage of a vulnerability. |
| **Payload** | What runs after exploitation (e.g., a remote shell). |
| **Privilege escalation** | Going from a low-privilege account to admin/root. |
| **Pivoting** | Using one compromised machine as a stepping-stone to reach others. |

---

## 3. How It Works (Step by Step)

Professionals follow a repeatable methodology aligned with frameworks like **PTES (Penetration Testing Execution Standard)** and **NIST SP 800-115**.

1. **Pre-engagement / Scoping.** Define goals, scope, rules of engagement, timing, and emergency contacts. Get **written authorization** (the "get-out-of-jail" letter). Nothing technical happens until this is signed.
2. **Reconnaissance.** Collect information about the target. **Passive recon** uses public sources (website, DNS records, employee names) without touching the target. **Active recon** interacts directly (e.g., querying servers).
3. **Scanning & Enumeration.** Identify live hosts, open ports, running services and versions, and map the attack surface — turning raw recon into a concrete list of entry points.
4. **Vulnerability Analysis.** Match discovered services and configurations to known weaknesses, decide which are worth attempting, and filter out false positives.
5. **Exploitation.** Actually breach a selected weakness to confirm it's real — only within scope and agreed rules.
6. **Post-Exploitation.** Determine *impact*: what data is reachable, can privileges be escalated, can you pivot, can access be maintained? This answers "so what?" — the business risk.
7. **Reporting.** Document findings, evidence, business impact, severity, and clear remediation. The report is the actual *product* the client pays for.
8. **Remediation & Re-test.** The client fixes the issues; the tester verifies the fixes worked.

```mermaid
flowchart TD
    A[Pre-engagement & Scoping<br/>Written authorization + RoE] --> B[Reconnaissance<br/>Passive + Active]
    B --> C[Scanning & Enumeration<br/>Ports, services, versions]
    C --> D[Vulnerability Analysis<br/>Match & validate weaknesses]
    D --> E[Exploitation<br/>Prove the weakness is real]
    E --> F[Post-Exploitation<br/>Impact, privesc, pivot]
    F --> G[Reporting<br/>Evidence + remediation]
    G --> H[Remediation & Re-test]
    F -.->|new foothold found| C
    H -.->|fixes verified| G
```

> 🔑 **Key idea:** The dotted line from Post-Exploitation back to Scanning reflects a real truth — once you compromise one machine, you often restart the cycle from that new vantage point (**pivoting**), as long as it stays inside the agreed scope.

---

## 4. Real-World Examples

> 🖼️ *Suggested image: a simple breach-chain diagram for the TJX case — store Wi-Fi (WEP) → corporate network → payment database.*

**1. TJX / TJ Maxx breach (disclosed 2007).** Attackers exploited weak **wireless** security (outdated WEP encryption) at store locations to reach the corporate network, eventually exposing tens of millions of payment card records. A textbook reason wireless testing matters: a weak Wi-Fi network in a single store became a doorway to the entire company.

**2. Equifax (2017).** A widely reported breach traced to an unpatched vulnerability in a web application framework (Apache Struts) exposed sensitive data of roughly 147 million people. The flaw was *known* and a patch existed — a reminder that web-app testing plus timely patching prevent exactly this class of incident.

**3. A realistic phishing scenario (social engineering).** With permission, a tester emails the finance team a fake internal "IT password-reset" notice. A few employees click and enter credentials on a tester-controlled page. No real harm is done, but the engagement proves staff training and MFA are needed — and quantifies the click rate so leadership can act.

```mermaid
timeline
    title Notable Breaches and Their Lessons
    2007 : TJX / TJ Maxx : Weak WEP Wi-Fi reached corporate network : Lesson - test wireless
    2017 : Equifax : Unpatched Apache Struts web flaw : Lesson - patch and test web apps
    Ongoing : Phishing campaigns : Humans tricked into giving credentials : Lesson - training plus MFA
```

---

## 5. Tools of the Trade

> ⚠️ **Warning:** These are standard, openly documented tools used in authorized testing. Use them only against systems you own or are authorized to test.

| Tool | Category | Primary use |
|---|---|---|
| **Nmap** | Network scanner | Discover hosts, ports, service versions |
| **Nikto** | Web server scanner | Find common server misconfigurations |
| **Burp Suite** | Web proxy (GUI) | Intercept and modify web requests |
| **Metasploit** | Exploitation framework | Library of exploits and payloads |
| **Wireshark** | Packet analyzer (GUI) | Inspect traffic, spot cleartext data |
| **Hydra** | Login brute-forcer | Demonstrate weak-password risk |
| **Kali / Parrot OS** | Linux distro | Bundles all the above and hundreds more |

### Nmap — network mapping and port scanning
Discovers live hosts, open ports, and service versions.
```bash
nmap -sV -p- 192.168.56.101
```
Scans **all** TCP ports (`-p-`) and attempts version detection (`-sV`) to identify what software is listening.

### Nikto — web server scanner
Checks a web server for common misconfigurations and outdated components.
```bash
nikto -h http://192.168.56.101
```
Runs a battery of checks against the target host (`-h`) and reports potential issues.

### Burp Suite — web application proxy
An intercepting proxy that sits between your browser and a web app so you can inspect and modify requests. Used through its GUI: configure your browser to route traffic through Burp's listener (commonly `127.0.0.1:8080`), then explore requests and responses interactively.

> 🖼️ *Suggested image: screenshot of Burp Suite's Proxy → Intercept tab showing a captured HTTP request.*

### Metasploit Framework — exploitation framework
A library of exploits and payloads with a console interface.
```bash
msfconsole
# inside the console:
search type:exploit name:vsftpd
```
Launches the Metasploit console, then searches its module database for exploits matching a name — letting you study and (in a lab) safely run known exploit modules.

### Wireshark — packet analyzer
Captures and inspects network traffic to understand protocols and spot cleartext data. Used through its GUI; a capture filter such as `host 192.168.56.101` limits captured packets to traffic involving one host.

### Hydra — login brute-forcing (lab use)
Tests authentication strength against a service.
```bash
hydra -l admin -P wordlist.txt ssh://192.168.56.101
```
Tries each password in `wordlist.txt` for the user `admin` against the SSH service — used to demonstrate weak-password risk on systems you control.

### Kali Linux / Parrot OS
Linux distributions that bundle the tools above and hundreds more, giving testers a ready-made working environment.

---

## 6. Hands-On Lab (Authorized / Lab-Only)

> ⚠️ **Warning:** Perform these steps only on systems you own or have explicit written authorization to test (e.g., a personal home lab or an intentionally vulnerable VM).

Rather than focusing on a single tool, this lab practices the *professional engagement workflow* in a self-contained lab — for example, a deliberately vulnerable VM (Metasploitable, or OWASP practice VMs) on an isolated **host-only** network on your own computer. The point is to rehearse **methodology, evidence collection, and reporting** — not just to "pop a box."

```mermaid
sequenceDiagram
    participant T as Tester
    participant R as RoE Doc
    participant V as Lab VM
    participant E as Evidence Store
    T->>R: Step A - define scope & RoE, get sign-off
    R-->>T: Authorization on file
    T->>V: Step B - recon -> scan -> analyze -> exploit -> post-exploit
    V-->>T: Outputs & responses
    T->>E: Step C - timestamp, command, raw output, screenshot
    T->>T: Step D - write the report from evidence
```

### Step A — Define scope and rules of engagement
Write them down *before* touching anything. A minimal RoE checklist:

- [ ] **Targets** — exact IPs/hostnames in scope, and anything explicitly out of scope.
- [ ] **Authorization** — written, signed approval from the asset owner on file.
- [ ] **Window** — permitted dates/times for testing.
- [ ] **Allowed techniques** — e.g., scanning and exploitation permitted; denial-of-service and data destruction **not** permitted.
- [ ] **Data handling** — how sensitive findings are stored, encrypted, and deleted.
- [ ] **Emergency contact** — who to call if something breaks or a real attacker is spotted.
- [ ] **Stop conditions** — events that immediately halt the test.

### Step B — Execute the phases on the lab VM
Walk through reconnaissance → scanning → vulnerability analysis → controlled exploitation → post-exploitation, exactly as in Section 3, but contained to your isolated lab. Keep the network host-only so nothing escapes.

### Step C — Collect evidence as you go
For each finding, record: the timestamp, the exact command/request, the raw output/response, and a screenshot. Evidence must let someone else **reproduce** the finding. Store it securely; never keep real credentials or sensitive data in plaintext where it isn't needed.

### Step D — Write the report
A clear report is the deliverable. A solid skeleton:

1. **Executive Summary** — plain-language overview and overall risk, for non-technical leaders.
2. **Scope & Methodology** — what was tested, when, and how (reference PTES / NIST 800-115).
3. **Findings** — one entry per issue: title, **severity** (e.g., CVSS-based), affected asset, description, **evidence/proof-of-concept**, business impact, and **remediation**.
4. **Risk Summary Table** — all findings ranked by severity.
5. **Remediation Roadmap** — prioritized fixes and suggested timelines.
6. **Appendices** — tool output, methodology details, and a glossary.

> 💡 **Tip:** Practising this end-to-end — even against one lab VM — is what separates a hobbyist from an employable tester.

---

## 7. Countermeasures & Defenses

Strong programs layer **prevention**, **detection**, and **response**. Map each defense to the attack phase it disrupts:

| Defense | Layer | Disrupts |
|---|---|---|
| Patch promptly + asset/version inventory | 🛡️ Prevent | Vulnerability analysis & exploitation |
| Harden configs: close ports, disable defaults, least privilege | 🛡️ Prevent | Scanning & exploitation |
| Strong auth + **MFA** everywhere | 🛡️ Prevent | Exploitation & credential abuse |
| Encrypt in transit/at rest; retire WEP, plain HTTP, SSLv3 | 🛡️ Prevent | Recon & data capture |
| Network segmentation | 🛡️ Prevent | Pivoting |
| Validate/sanitize all input | 🛡️ Prevent | Injection & access-control flaws |
| Centralized logging + **SIEM** | 🔎 Detect | All active phases |
| **IDS/IPS** and endpoint detection (**EDR**) | 🔎 Detect | Scanning, exploitation, post-exploitation |
| Alert on port scans, failed logins, privilege changes | 🔎 Detect | Recon, brute force, privesc |
| Rehearsed **incident response** plan | 🚑 Respond | Limits breach impact |
| Security-awareness & phishing training | 🚑 Respond | Social engineering |
| Periodic pentests + **fix findings** + re-test | 🚑 Respond | Closes the loop |

> 🔑 **Key idea:** Prevention shrinks the attack surface, detection catches what slips through, and response limits the damage. No single layer is enough.

---

## 8. Key Terms

| Term | Definition |
|---|---|
| **Penetration test** | An authorized, simulated attack to find and prove exploitable weaknesses. |
| **Vulnerability** | A weakness in a system that could be exploited. |
| **Exploit** | A technique or piece of code that takes advantage of a vulnerability. |
| **Payload** | The action/code executed after a successful exploit (e.g., a remote shell). |
| **Scope** | The explicitly authorized list of what may be tested. |
| **Rules of Engagement (RoE)** | The agreed conditions, limits, and contacts for a test. |
| **Black/Grey/White box** | Engagement models defined by how much the tester knows up front. |
| **Reconnaissance** | Gathering information about a target (passive or active). |
| **Enumeration** | Extracting detailed info (users, services, shares) from discovered systems. |
| **Privilege escalation** | Gaining higher access rights than originally granted. |
| **Pivoting** | Using a compromised system to reach other systems. |
| **Social engineering** | Manipulating people (e.g., phishing) to gain access. |
| **Red team / Blue team** | The simulated attackers vs. the defenders. |
| **Vulnerability assessment** | Listing potential weaknesses without exploiting them. |

---

## 9. Summary & Takeaways

- A penetration test is an **authorized** simulated attack to find and *prove* exploitable weaknesses — written permission and scope come first, always.
- It goes beyond a vulnerability scan by demonstrating real-world impact, and it is narrower than a full red-team engagement.
- **Engagement models** (black/grey/white box) define tester knowledge; **target types** (network, web, wireless, social, mobile, cloud, physical) define the focus.
- Professionals follow repeatable **phases**: scoping → recon → scanning/enumeration → vuln analysis → exploitation → post-exploitation → reporting → re-test.
- The **report**, not the exploit, is the real deliverable — clear evidence and prioritized, actionable remediation.
- Common tools include Nmap, Burp Suite, Metasploit, Wireshark, Nikto, and Hydra, bundled in distros like Kali Linux.
- Strong defenses combine **prevention** (patching, MFA, segmentation, least privilege), **detection** (SIEM, IDS/IPS, EDR), and **response** (incident plans, training, re-testing).

**Further reading:** OWASP Top 10 and the OWASP Web Security Testing Guide; NIST SP 800-115 ("Technical Guide to Information Security Testing and Assessment"); the Penetration Testing Execution Standard (PTES); and the MITRE ATT&CK knowledge base of adversary tactics and techniques.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** According to the notes, what is the single most important word in the definition of a penetration test?

- A. Simulated
- B. Authorized
- C. Exploit
- D. Reconnaissance

<details><summary>Answer</summary>

**B.** "Authorized" is highlighted as the most important word — doing the same thing without written permission is a crime in almost every country.

</details>

**Q2.** In the "box" engagement models, how much does a **black box** tester know up front?

- A. Full source code and credentials
- B. A normal user login and basic architecture
- C. Nothing — only a name or IP range
- D. Network diagrams but no credentials

<details><summary>Answer</summary>

**C.** Black box gives the tester no insider info (only a name or IP range), simulating an outside attacker. Full knowledge is white box; partial is grey box.

</details>

**Q3.** Which tool is described as a login brute-forcer used to demonstrate weak-password risk?

- A. Nikto
- B. Wireshark
- C. Hydra
- D. Burp Suite

<details><summary>Answer</summary>

**C.** Hydra tests authentication strength by trying passwords from a wordlist. Nikto scans web servers, Wireshark analyzes packets, Burp is a web proxy.

</details>

**Q4.** In the notes, what is a **payload**?

- A. A weakness in a system
- B. The technique or code that takes advantage of a vulnerability
- C. What runs after exploitation (e.g., a remote shell)
- D. The explicit list of what may be tested

<details><summary>Answer</summary>

**C.** A payload is what runs after exploitation, such as a remote shell. Option B describes an exploit; option D describes scope.

</details>

**Q5.** Which two frameworks does the module say professionals align their methodology with?

- A. PTES and NIST SP 800-115
- B. ISO 27001 and SOC 2
- C. PCI DSS and HIPAA
- D. OWASP ZAP and Metasploit

<details><summary>Answer</summary>

**A.** The methodology is aligned with PTES and NIST SP 800-115. ISO 27001, SOC 2, PCI DSS, and HIPAA are compliance regimes, not testing methodologies.

</details>

### 🟡 Medium

**Q6.** How does a penetration test differ from a vulnerability assessment, per the notes?

- A. A pentest only produces a list of potential weaknesses
- B. A pentest exploits selected weaknesses to show real impact
- C. A vulnerability assessment always tests physical security
- D. A vulnerability assessment is stealthier and objective-based

<details><summary>Answer</summary>

**B.** A pentest exploits weaknesses to prove real impact, while a vulnerability assessment only lists what *might* be wrong without proving exploitability.

</details>

**Q7.** Why is a pentest described as usually "narrower and noisier" than a red-team engagement?

- A. Red teaming only tests web applications
- B. A pentest aims for thorough coverage, while red teaming is about evading detection over a long period
- C. A pentest never involves exploitation
- D. Red teaming excludes people and physical security

<details><summary>Answer</summary>

**B.** Red teaming is broad, stealthy, and objective-based (evading detection); a pentest focuses on thorough coverage and is comparatively noisier.

</details>

**Q8.** In the phase diagram, what does the dotted line from Post-Exploitation back to Scanning represent?

- A. Re-writing the final report
- B. Pivoting — restarting the cycle from a newly compromised vantage point
- C. Getting written authorization again
- D. Deleting all collected evidence

<details><summary>Answer</summary>

**B.** Once you compromise one machine you often restart the cycle from it — pivoting — as long as it stays inside the agreed scope.

</details>

**Q9.** Why does the TJX/TJ Maxx breach appear as the textbook reason wireless testing matters?

- A. An unpatched web framework exposed 147 million records
- B. Employees clicked a phishing email and gave up credentials
- C. Weak WEP Wi-Fi at a store became a doorway to the entire corporate network
- D. A permissive cloud storage bucket leaked payment data

<details><summary>Answer</summary>

**C.** Attackers exploited outdated WEP wireless security at store locations to reach the corporate network. The 147-million-record unpatched-framework case is Equifax.

</details>

**Q10.** In the defense table, centralized logging plus a **SIEM** is mapped to which layer?

- A. Prevent
- B. Detect
- C. Respond
- D. Remediate

<details><summary>Answer</summary>

**B.** SIEM/centralized logging is a Detect-layer control that catches all active phases. Patching and MFA are Prevent; incident response is Respond.

</details>

### 🔴 Difficult

**Q11.** A client authorizes a test but the RoE explicitly prohibits denial-of-service and data destruction. During scanning you find a fragile service likely to crash under an exploit. What should you do?

- A. Run the exploit anyway since scanning was allowed
- B. Respect the RoE, avoid the destructive action, and escalate to the emergency contact if unsure
- C. Silently note it and move on without telling anyone
- D. Expand scope to include a DoS test to confirm the risk

<details><summary>Answer</summary>

**B.** RoE defines allowed techniques and stop conditions; a likely-destructive action outside those limits must be avoided and escalated to the named emergency contact.

</details>

**Q12.** You are hired to test a company's application hosted on a third-party cloud provider. Beyond the client's sign-off, what does the module say you must also consider?

- A. Nothing — the client's authorization covers everything they use
- B. The cloud provider's rules of engagement, since authorization extends to the provider too
- C. Only the OWASP Top 10 list
- D. Whether the tester owns a Kali license

<details><summary>Answer</summary>

**B.** For cloud pentests, providers impose rules of engagement, so authorization extends to the provider — you can only authorize what you own/control.

</details>

**Q13.** During an engagement you gain a low-privilege shell on one server, then use it to reach and compromise a database server that was not directly reachable from outside. Which two concepts does this illustrate?

- A. Reconnaissance and enumeration
- B. Privilege escalation only
- C. Pivoting (and the value assessment done in post-exploitation)
- D. Vulnerability assessment and reporting

<details><summary>Answer</summary>

**C.** Using one compromised machine as a stepping-stone to reach others is pivoting; determining what further access/data is reachable is post-exploitation.

</details>

**Q14.** A model scan reports an "outdated software" finding but you cannot show it leads to any real access. In pentest terms, how should this be characterized?

- A. A confirmed exploit with a working payload
- B. A vulnerability-assessment-style finding — a potential weakness not proven exploitable
- C. Successful privilege escalation
- D. A red-team objective achieved

<details><summary>Answer</summary>

**B.** A list of potential weaknesses without proven exploitation is what a vulnerability assessment produces; a pentest would need to exploit it to prove impact.

</details>

**Q15.** Your lab work is done and you must decide what the client actually pays for. According to the notes, what is the real deliverable?

- A. The remote shell you obtained
- B. The Metasploit module you ran
- C. The report — clear evidence, business impact, severity, and prioritized remediation
- D. A copy of the compromised database

<details><summary>Answer</summary>

**C.** The report is repeatedly called the actual product the client pays for; the exploit itself is not the deliverable.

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
