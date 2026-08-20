# Data Sources for Incident Investigation 🔎

> **What you'll learn:** the log types and other data sources you pull together to investigate a security incident — firewall, application, endpoint, OS security, IPS/IDS, and network logs plus metadata, and the non-log sources (vulnerability scans, automated reports, dashboards, packet captures) — and exactly which investigative question each one answers.
> **Prerequisites:** the earlier modules; basic computer literacy.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Security Operations (Domain 4.0) | 4.9 | Module 09 — Data Sources for Incident Investigation | Level 2 |

---

> 📺 **Watch — Professor Messer (free, official SY0-701 video):** [![Watch on YouTube](https://img.shields.io/badge/%E2%96%B6_Watch_on_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/log-data-sy0-701/) **[Log Data — 4.9](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/log-data-sy0-701/)**

---

## 1. In Plain English 🗣️

Picture a break-in at an office. Nobody saw it happen. But the building still remembers.

The badge reader logged who swiped in. The hallway cameras recorded movement. The alarm panel noted the exact second a sensor tripped. The visitor book has a scribbled name.

No single record tells the whole story. But line them all up on a timeline, and the picture snaps into focus: *this person, entered here, at this time, went there, took this.*

A computer security investigation works the same way. When something goes wrong — a ransomware note pops up, an account acts weird, data leaves the building — the machines have been quietly recording evidence the whole time.

That evidence lives in **data sources** (any place a system stores information you can use later as evidence): logs, scan results, dashboards, and captured network traffic. Your job is to know *which source remembers which fact*, gather them, and stitch them into one timeline.

Here's the beginner insight that makes it all click: **different sources answer different questions.**

- A firewall knows *what connection was attempted*.
- An endpoint log knows *what program ran on a laptop*.
- An authentication log knows *who logged in*.

Look at only one source and you get only one slice of the story. Investigation means **correlation** (pulling the slices together until a single story emerges).

> 🔑 **In simple terms:** No single log tells you "what happened." You piece together many sources on a shared clock. Objective 4.9 tests one thing: for a given question, do you know *which* source to grab?

Why care? In a real Security Operations Center (SOC — the team that watches for and responds to attacks), the difference between a small, contained incident and a headline breach is often just knowing where to look. Analysts who fumble for the right source hand attackers the hours they need to spread.

> 🖼️ *Suggested image: a "digital crime scene" split-screen — an office break-in (badge reader, camera, alarm) beside its computer equivalent (firewall log, endpoint log, auth log) — with arrows converging on a single timeline.*

---

## 2. Core Concepts 📚

A **data source** is any place a system records information you can later use as evidence. The exam splits them into two groups:

- **Log data** — running records of events, one line per event.
- **Other data sources** — scans, reports, dashboards, and captures.

We'll define each term the first time it shows up.

### Log data — the running record

A **log** is a timestamped list of events a system writes as it runs. One line per event, usually capturing *when*, *who or what*, and *what happened*.

> 🔑 **In simple terms:** a log is a diary the computer keeps automatically and never stops writing.

Think of the different logs as different witnesses standing at different doors of the building. Each one saw a different part of what happened.

#### Firewall logs
A **firewall** is a device or software that allows or blocks network traffic based on rules — the guard at the building's main gate. Its logs record each decision: **source IP, destination IP, port, protocol, and whether the traffic was allowed or denied**, with a timestamp.

They answer: *"Did this machine try to talk to that address, and did we let it?"*

That's great for catching an infected computer secretly phoning home to a **C2 server** (command-and-control — the attacker's remote control server), or an attacker scanning your network.

#### Application logs
An **application log** is written by one specific piece of software (a web server, database, payment app) about *its own* activity — errors, transactions, logins to that app, config changes.

They answer: *"What did users do inside this app, and did it error or get abused?"*

Example: a web app log full of repeated `500` errors and odd `../../` strings can reveal an injection or path-traversal attack.

#### Endpoint logs
An **endpoint** is any user device or server — laptop, desktop, phone, VM. **Endpoint logs** (often from **EDR**, Endpoint Detection and Response — software that watches how an endpoint behaves) record what programs ran, files changed, registry edits, and USB sticks plugged in on that one machine.

They answer: *"What actually ran on this device?"*

> 🔑 **In simple terms:** think of it as the black-box flight recorder for a single computer.

#### OS-specific security logs
Every operating system keeps its own **security log** of security events — above all **authentication** (proving who a user is) and **authorization** (what that user is allowed to do).

- On **Windows** it's the **Security event log** (opened in **Event Viewer**), with codes like `4624` (successful logon) and `4625` (failed logon).
- On **Linux** it's files like `/var/log/auth.log` or `/var/log/secure`.

They answer: *"Who logged in (or tried to), from where and when — and did anyone's privileges change?"*

> 💡 **Tip:** "OS-specific security log" is just CompTIA's phrase for *the operating system's own login/audit trail*. Windows Security log and Linux auth.log do the same job — different platforms.

#### IPS/IDS logs
An **IDS** (Intrusion Detection System) watches traffic and **alerts** on suspicious patterns. An **IPS** (Intrusion Prevention System) does the same but can also **block** the traffic on the spot.

> 🔑 **In simple terms:** IDS is a smoke alarm (it warns). IPS is a smoke alarm wired to a sprinkler (it warns *and* acts).

Their logs record **signature or anomaly matches** — "this traffic looked like exploit X." So these logs are pre-chewed alerts, not raw records.

They answer: *"Did known-bad or unusual activity cross the wire, and did we stop it?"*

#### Network logs
**Network logs** come from the plumbing — routers, switches, load balancers, VPNs, DNS servers, DHCP servers, and proxies. Here are the key kinds. The table shows what each one tells you:

| Network log | What it tells you |
|-------------|-------------------|
| **DNS logs** | What domain names were looked up |
| **DHCP logs** | Which device got which IP address, and when |
| **Proxy / web logs** | What URLs users visited |
| **NetFlow / flow records** | Who talked to whom, how much, for how long — *without* the actual content |

Together they answer: *"How did traffic move through the network, which device had which IP at the time, and what got contacted?"*

> 📝 **Exam tip:** Know the split between **flow data** (a summary of a connection — NetFlow) and a **packet capture** (the full contents). Flow tells you *that* A talked to B. A capture can tell you *what they said*.

#### Metadata
**Metadata** is "data about data" — descriptive info *around* a file, message, or event, not the content itself.

- Email metadata = the **headers** (sender, recipient, routing servers, timestamps, originating IP).
- File metadata = created/modified/accessed times, author, permissions.
- Phone and photo metadata can even include GPS location.

It answers: *"Where did this thing come from, and what are its properties?"*

> 🔑 **In simple terms:** it's the postmark and return address on an envelope — often enough to trace a phishing email's true source without ever opening the letter.

### Other data sources — not logs, but essential

These four aren't running event records. They're summaries and snapshots that fill gaps the logs can't.

#### Vulnerability scans
A **vulnerability scan** is an automated check that lists your systems and flags known weaknesses (missing patches, weak settings) against a database like the **CVE** list (Common Vulnerabilities and Exposures — the public catalog of known flaws).

During an incident they answer: *"Was the exploited weakness present on the victim — i.e., how did they get in?"*

A scan from *before* the incident is gold: it may name the exact unpatched hole the attacker used.

#### Automated reports
**Automated reports** are scheduled, machine-generated summaries — from a **SIEM** (Security Information and Event Management — a system that gathers and correlates logs from everywhere), a vulnerability scanner, or compliance tools.

They answer: *"What's the rolled-up picture over time?"* and give you a paper trail (say, a weekly report proving a control was in place).

#### Dashboards
A **dashboard** is a live visual summary — charts, counters, maps — usually driven by a SIEM.

It answers: *"What's happening right now, and what looks abnormal at a glance?"*

> 💡 **Tip:** dashboards are for quick triage, not deep digging. They point you at *where* to look, then you go to the underlying logs.

#### Packet captures
A **packet capture** (**PCAP**) is a byte-for-byte recording of network traffic, grabbed by a **packet sniffer** (like Wireshark or tcpdump). It's the most detailed network source — you can see the actual payloads (unless they're encrypted).

It answers: *"Exactly what data crossed the wire?"* — proving data theft, extracting downloaded malware, or replaying an attacker's session.

The trade-off: captures are huge, so you usually only have them for short windows or on targeted taps.

### The master mapping: source → question it answers

Everything above rolls up into one table. This is *the* table to memorize for Objective 4.9. Read it as: *when the question is on the right, reach for the source on the left.*

| Data source | What it records | Investigative question it answers |
|-------------|-----------------|-----------------------------------|
| **Firewall logs** | Allowed/denied connections (src/dst IP, port, protocol) | *Did host X try to reach address Y — and did we permit it?* (scanning, C2 beaconing) |
| **Application logs** | An app's own errors, transactions, logins, config changes | *What happened inside this application — was it misused or did it error?* |
| **Endpoint logs (EDR)** | Process/file/registry/USB activity on one device | *What actually ran on this machine?* |
| **OS security logs** | Authentication and authorization events (Win Security log / Linux auth.log) | *Who logged in or tried to, from where, and did privileges change?* |
| **IPS/IDS logs** | Signature/anomaly alerts on traffic | *Did known-bad or unusual activity cross the wire — and was it blocked?* |
| **Network logs** | DNS, DHCP, proxy, flow records from network gear | *How did traffic move; which device held which IP; what domains/URLs were contacted?* |
| **Metadata** | Properties/origins of files, emails, events (headers, timestamps) | *Where did this object come from and when was it created/changed?* |
| **Vulnerability scans** | Known weaknesses/missing patches per host | *Was the exploited weakness present — how did they get in?* |
| **Automated reports** | Scheduled SIEM/scanner/compliance summaries | *What's the rolled-up trend and the paper trail over time?* |
| **Dashboards** | Live visual metrics/alerts | *What is abnormal right now — where should I look first?* |
| **Packet captures (PCAP)** | Full byte-level traffic content | *Exactly what data crossed the wire?* (exfiltration, malware payloads) |

The one thing to remember: every source is really a *question answered*. Know the question, and the source picks itself.

Here's the whole landscape as one picture — the two families and everything under them:

```mermaid
mindmap
  root((Data<br/>sources))
    Log data
      Firewall logs
      Application logs
      Endpoint logs / EDR
      OS security logs
      IPS/IDS logs
      Network logs
        DNS
        DHCP
        Proxy
        NetFlow / flow
      Metadata
    Other sources
      Vulnerability scans
      Automated reports
      Dashboards
      Packet captures / PCAP
```

---

## 3. How It Works (Step by Step) ⚙️

Here's how these sources come together in a real case — say, a suspected malware infection on a laptop. Notice how each step asks a *narrower* question, and each question hands you to a specific source.

1. **Something trips the alarm.** A **dashboard** counter spikes, or an **IPS/IDS** alert fires. This is your starting point — it just says *something* is wrong and gives you one clue: an IP, a host, a timestamp.
2. **Look at the network.** You check **firewall** and **network logs** (DNS, flow) for that host. Was it contacting a shady external address? DNS logs may show a lookup to a known-bad domain; flow data shows how much data left.
3. **Go to the device.** **Endpoint (EDR) logs** on that laptop reveal *what ran* — a bad process, a dropped file, a new scheduled task.
4. **Find out who.** **OS security logs** show *who was logged in* at that moment, and whether the account gained new privileges.
5. **Explain how they got in.** A **vulnerability scan** (ideally a pre-incident one) shows the unpatched flaw or weak setting the attacker likely used.
6. **Prove the damage.** If a targeted **packet capture** was running, it shows the actual data that left. **Metadata** on a phishing email may reveal the real sender.
7. **Tie it together and report.** A **SIEM** lines up these timestamps into one timeline; an **automated report** and dashboard share the findings with leadership.

The investigation funnels from a broad alert down to a proven story:

```mermaid
flowchart TD
    A["Trigger: Dashboard spike / IDS alert"] --> B["Firewall + Network logs<br/>(DNS, flow): who did the host talk to?"]
    B --> C["Endpoint/EDR logs:<br/>what process ran on the device?"]
    C --> D["OS security logs:<br/>who was logged in? privilege change?"]
    D --> E["Vulnerability scan:<br/>what weakness let them in?"]
    E --> F["Packet capture:<br/>what data actually left?"]
    F --> G["SIEM correlation:<br/>build one timeline"]
    G --> H["Automated report + dashboard:<br/>communicate findings"]
```

And the same story as a conversation between the attacker and your defenses — each attacker move leaves a trace in a different source:

```mermaid
sequenceDiagram
    participant Atk as Attacker
    participant Net as Network / Firewall
    participant Host as Endpoint (laptop)
    participant OS as OS security log
    participant SOC as SOC analyst
    Atk->>Net: Connect out to C2 domain
    Net-->>SOC: DNS + flow log entry
    Atk->>Host: Run malicious process
    Host-->>SOC: EDR log entry
    Atk->>OS: Log in / escalate privilege
    OS-->>SOC: Event 4624 / privilege change
    SOC->>SOC: Correlate all traces on one timeline
```

> 🔑 **In simple terms:** the flow goes *broad alert → network → device → who → how → what damage*. Each step narrows the question, and each question points at one source.

---

## 4. Real-World Examples 🌍

**Example 1 — Centralized logs save an investigation (the SIEM idea).** In many real breaches, attackers hide for weeks because logs sit scattered on individual machines and get deleted before anyone looks. Companies that forward everything into a central **SIEM** can, after detection, run one search across firewall, endpoint, and OS logs and rebuild the whole attack in hours. The lesson from countless breach reports: *the evidence usually existed — nobody had put it together in time.*

**Example 2 — DNS logs catch a beacon.** A finance workstation looks normal. But its **network (DNS) logs** show it looking up a weird, randomly generated domain every 60 seconds — classic C2 beaconing. No firewall block fired, because the traffic used port 443 and "looked like" normal web browsing. DNS logging was the source that caught it. That's why analysts prize DNS logs as high-value and low-noise.

**Example 3 — Metadata unmasks a phishing sender.** A user reports a convincing email "from the CEO." Opening the **email headers (metadata)** shows the `Received:` chain starting from a home IP in another country, and a `Return-Path` that doesn't match the display name. The content was built to fool a human; the metadata told the truth. Investigators use header analysis to trace phishing to its real source and block it.

---

## 5. Tools of the Trade 🧰

Below are common tools with a sample command for each. All commands are for **systems you own or are authorized to investigate**.

**Windows Event Viewer / `wevtutil`** — reads OS-specific security logs.
```powershell
# Pull the 20 most recent failed logons (Event ID 4625) from the Security log
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 20
```
Event ID `4625` = failed logon; `4624` = success. A burst of `4625` from one source = likely brute force (repeated password guessing).

**Linux auth log** — the OS security log on Linux.
```bash
# Show failed SSH login attempts and the source IPs
grep "Failed password" /var/log/auth.log
```
Shows who's hammering SSH and from which IP. Feed those IPs to the firewall logs to see the bigger picture.

**tcpdump** — command-line packet capture.
```bash
# Capture traffic to/from a suspect host, write to a file for later analysis
sudo tcpdump -i eth0 host 203.0.113.50 -w incident.pcap
```
`-i` picks the network interface, `host` filters to one IP, `-w` saves a PCAP you can open in Wireshark.

**Wireshark** — GUI packet analyzer. Open `incident.pcap`, then apply a display filter:
```text
http.request or dns
```
This shows only web requests and DNS lookups — a fast way to spot exfiltration URLs or bad domains inside a capture.

**SIEM query (generic)** — correlate across sources. Most SIEMs use a search language; roughly:
```text
source=firewall dest_ip=203.0.113.50 OR source=endpoint host=LAPTOP-07
| sort by _time
```
Pulls firewall and endpoint events for the same incident onto one timeline.

**Vulnerability scan output** — scanners (e.g., Nessus, OpenVAS) produce a report listing hosts, findings, and **CVE** IDs with severity. During an incident you filter it to the victim host and look for a critical finding matching the exploited service.

---

## 6. Hands-On / Practice 🧪

> ⚠️ **Warning — safety/scope:** Only capture traffic and read logs on machines **you own or are explicitly authorized to investigate**. Capturing other people's traffic can be illegal.

**Level 2 chained exercise — investigate a simulated "beaconing host" on your own lab VM.** You'll chain several sources and finish with a check.

1. **Baseline (network log).** On a Linux lab VM, watch DNS/network activity while browsing normally:
   ```bash
   sudo tcpdump -i any -n port 53
   ```
   Note what *normal* DNS looks like (varied domains, human pace).

2. **Generate the "beacon."** In another terminal, simulate periodic outbound contact to a host you control (e.g., your second VM's IP) every 30 seconds using `curl` in a loop. This stands in for C2 traffic — no real malware needed.

3. **Detect via capture (packet capture).** Save 3 minutes of traffic:
   ```bash
   sudo tcpdump -i any -n host <your-second-vm-ip> -w beacon.pcap
   ```
   Open `beacon.pcap` in Wireshark. Use **Statistics → Conversations** to see the repeating connection.

4. **Confirm identity (OS security log).** Check who was logged in while the beacon ran:
   ```bash
   grep "session opened" /var/log/auth.log | tail
   ```

5. **Explain entry (vulnerability scan).** Scan the VM (e.g., OpenVAS or `nmap --script vuln`) and note any finding a "real" attacker could have used:
   ```bash
   nmap --script vuln <your-vm-ip>
   ```

6. **Validation / check step.** Correlate: does the *timestamp* of the beacon in your PCAP line up with the login session and the scan window? Write a two-line timeline: `T0 login → T1 beacon starts → observed in PCAP`. **You've succeeded if all three sources agree on the same host and clock window.** If they don't, your VM clocks are out of sync — a real-world lesson in why **time synchronization (NTP)** across sources is critical for correlation.

**Expected outcome:** you end with one clear timeline built from three different data sources, plus a documented weakness explaining the "entry." That's a miniature incident investigation.

---

## 7. Pitfalls & Best Practices ⚠️

**Common mistakes**
- **Trusting one source.** A clean firewall log doesn't mean nothing happened — the action may live only in endpoint or OS logs. Always cross-check.
- **Unsynchronized clocks.** If sources disagree on time, your timeline is fiction. Use **NTP** (Network Time Protocol — keeps every clock in sync) everywhere so timestamps line up.
- **Logs that expire too soon.** Default retention is often just days. Attackers often hide for weeks. If retention is too short, the evidence is gone before you look.
- **Confusing flow data with packet capture.** Flow/NetFlow answers *who talked to whom*; only a full PCAP shows *what was said*. Grabbing the wrong one wastes time.
- **Treating dashboards as forensics.** Dashboards summarize; they hide detail. Use them to triage, then drop into the raw logs.
- **Ignoring metadata.** Investigators sometimes read the email body and miss the headers that reveal the true source.
- **Local-only logs.** Logs left on a hacked host can be wiped by the attacker. Attackers routinely clear the Windows Security log or edit auth.log.

**Best practices**
- **Centralize into a SIEM.** Forward logs off the endpoints so they survive tampering and can be correlated in one place.
- **Set retention to match your threat model** (commonly 90 days "hot," longer in cold storage — check your compliance rules).
- **Protect log integrity.** Forward in near-real-time and use write-once/immutable storage so attackers can't rewrite the evidence.
- **Log the high-value, low-noise sources first:** authentication (OS security logs), DNS, and endpoint process creation catch most attacks.
- **Baseline "normal."** You can only spot the odd thing (a strange beacon, a new admin account) if you know what normal looks like.
- **Preserve for legal use.** Keep **chain of custody** (a documented record of who handled the evidence and when) and hash captured evidence (e.g., PCAP files) so it holds up in court.

> 📝 **Exam tip:** If a question asks *how the attacker got in*, think **vulnerability scan**. *What ran on the host* → **endpoint log**. *Who logged in* → **OS security log**. *What data left* → **packet capture**. Matching the verb to the source is the whole game.

---

## 8. Key Terms 🔑

Here's the vocabulary from this module in one place.

| Term | Definition |
|------|------------|
| **Data source** | Any place a system records information usable as investigative evidence (logs, scans, dashboards, captures). |
| **Log** | A timestamped, append-only record of events, one entry per event. |
| **Firewall** | Device/software that allows or blocks traffic by rule; its logs record connection decisions. |
| **Application log** | A specific app's record of its own activity (errors, transactions, logins). |
| **Endpoint** | Any user device or server (laptop, desktop, phone, VM). |
| **EDR (Endpoint Detection and Response)** | Software that monitors and logs endpoint behavior (processes, files, registry). |
| **OS-specific security log** | The operating system's own auth/audit trail (Windows Security log; Linux `auth.log`/`secure`). |
| **IDS (Intrusion Detection System)** | Monitors traffic and alerts on suspicious activity. |
| **IPS (Intrusion Prevention System)** | An IDS that can also block the traffic inline. |
| **Network logs** | Records from network gear: DNS, DHCP, proxy, and flow (NetFlow) data. |
| **Flow data / NetFlow** | Metadata summaries of connections (who, how much, how long) without payload content. |
| **Metadata** | "Data about data": headers, timestamps, and properties describing an object rather than its content. |
| **Vulnerability scan** | Automated check for known weaknesses/missing patches, mapped to **CVE** IDs. |
| **CVE (Common Vulnerabilities and Exposures)** | The public catalog of known vulnerabilities. |
| **Automated report** | A scheduled, machine-generated summary (from a SIEM, scanner, or compliance tool). |
| **Dashboard** | A live visual summary of metrics and alerts, used for triage. |
| **Packet capture (PCAP)** | A byte-for-byte recording of network traffic. |
| **SIEM (Security Information and Event Management)** | A system that centralizes, stores, and correlates logs from many sources. |
| **Chain of custody** | Documented handling of evidence to keep it legally admissible. |

---

## 9. Summary & Takeaways ✅

- **No single source tells the whole story** — investigation is **correlation** of many sources across one synchronized timeline.
- Match the **question to the source**: firewall = *connection attempted?*, endpoint = *what ran?*, OS security log = *who logged in?*, IPS/IDS = *known-bad seen/blocked?*, network logs = *how traffic moved / which IP was which*, metadata = *origin & properties*.
- Among the "other" sources: **vulnerability scans** explain *how they got in*, **packet captures** prove *what data left*, **dashboards** triage in real time, and **automated reports** give the rolled-up trend and paper trail.
- Tell **flow data** (connection summary) apart from **packet capture** (full content) — a classic exam trap.
- **Centralize logs in a SIEM**, keep clocks in sync with **NTP**, and set retention longer than typical attacker dwell time.
- **Protect log integrity** and preserve evidence with hashing and chain of custody so it survives both attacker tampering and legal scrutiny.

**Further reading:** CompTIA Security+ SY0-701 Objective 4.9; NIST SP 800-92 (*Guide to Computer Security Log Management*); NIST SP 800-61 (*Computer Security Incident Handling Guide*); MITRE ATT&CK (Defense Evasion → *Indicator Removal: Clear Windows Event Logs*).

> 📝 **Exam tip:** On 4.9 questions, don't overthink the tool — first name the *question being asked* ("how did they get in?", "what left the network?"), then pick the one source that answers it. The mapping table in Section 2 is your answer key.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What is a "data source" as defined in this module?

- A. Only firewall and IDS logs
- B. Any place a system records information usable later as investigative evidence
- C. A database of CVE identifiers
- D. The SIEM's dashboard only

<details><summary>Answer</summary>

**B.** A data source is any place — logs, scans, dashboards, captures — that stores information usable as evidence.

</details>

**Q2.** Which investigative question do OS-specific security logs answer?

- A. What data actually left the network
- B. Who logged in (or tried to), from where and when, and did privileges change
- C. What weakness let the attacker in
- D. What URLs users visited

<details><summary>Answer</summary>

**B.** OS security logs (Windows Security log / Linux auth.log) record authentication and authorization events.

</details>

**Q3.** What does Windows Event ID 4625 indicate?

- A. A successful logon
- B. A failed logon
- C. A privilege escalation
- D. A service start

<details><summary>Answer</summary>

**B.** `4625` = failed logon; `4624` = successful logon.

</details>

**Q4.** What does a packet capture (PCAP) record?

- A. A summary of who talked to whom without contents
- B. A byte-for-byte recording of network traffic, including payloads (unless encrypted)
- C. Only DNS lookups
- D. Known-bad signature alerts

<details><summary>Answer</summary>

**B.** A PCAP is a full byte-level recording that can show the actual data crossing the wire.

</details>

**Q5.** What are the two groups the exam splits data sources into?

- A. Internal and external
- B. Log data and other data sources (scans, reports, dashboards, captures)
- C. Hot and cold storage
- D. Volatile and non-volatile

<details><summary>Answer</summary>

**B.** The two families are log data and "other" sources (vuln scans, automated reports, dashboards, packet captures).

</details>

### 🟡 Medium

**Q6.** What is the key difference between flow data (NetFlow) and a packet capture?

- A. Flow shows contents; PCAP shows only summaries
- B. Flow tells you *that* A talked to B (a summary); a PCAP can tell you *what* they said (full content)
- C. They are identical
- D. Flow is encrypted; PCAP never is

<details><summary>Answer</summary>

**B.** Flow is a connection summary (who/how much/how long); a PCAP holds the actual payloads — a classic exam trap.

</details>

**Q7.** During an incident, what does a vulnerability scan best answer?

- A. What data left the network
- B. Who logged in
- C. Whether the exploited weakness was present — i.e., how the attacker got in
- D. What's abnormal right now at a glance

<details><summary>Answer</summary>

**C.** A scan (especially a pre-incident one) can name the unpatched flaw or weak setting the attacker used.

</details>

**Q8.** Why does the module say dashboards are for triage, not forensics?

- A. Dashboards are always out of date
- B. Dashboards summarize and hide detail — they point you where to look, then you drop into the raw logs
- C. Dashboards can't be driven by a SIEM
- D. Dashboards only work on Windows

<details><summary>Answer</summary>

**B.** Dashboards give a quick "what's abnormal now" view; deep digging happens in the underlying logs.

</details>

**Q9.** Why does the module call DNS logs high-value and low-noise?

- A. They record full packet payloads
- B. They reveal domain lookups (like C2 beaconing) even when traffic blends in as normal web browsing on port 443
- C. They only log successful connections
- D. They replace the need for a firewall

<details><summary>Answer</summary>

**B.** DNS logging catches beacons to weird domains that a firewall may pass because they "look like" normal HTTPS.

</details>

**Q10.** What does email metadata (headers) let an investigator do?

- A. Read the encrypted body
- B. Trace a phishing email's true source via the Received chain, Return-Path, and originating IP without trusting the display name
- C. Block the sender's domain automatically
- D. Recover deleted attachments

<details><summary>Answer</summary>

**B.** Headers are the "postmark and return address" — they reveal true origin even when the content is crafted to fool a human.

</details>

### 🔴 Difficult

**Q11.** A finance workstation looks normal, but its network logs show a lookup to a random domain every 60 seconds, and no firewall block fired because it used port 443. Which source caught it and why?

- A. Endpoint EDR log, because it watches processes
- B. DNS logs, because the beaconing showed as repeated lookups even though the traffic looked like normal web browsing
- C. The dashboard, because it flags all anomalies
- D. Packet capture, because it decrypts HTTPS

<details><summary>Answer</summary>

**B.** DNS logs revealed the periodic random-domain lookups (C2 beaconing) that the port-443 traffic hid from the firewall.

</details>

**Q12.** You need to prove exactly what data an attacker exfiltrated. Which single source is definitive, and what's its main limitation?

- A. NetFlow; it's small but shows only summaries
- B. Firewall logs; they show allow/deny only
- C. Packet capture (PCAP); it shows actual payloads but is huge, so usually only kept for short windows or targeted taps
- D. OS security log; it shows logins only

<details><summary>Answer</summary>

**C.** Only a PCAP shows the actual content that left; its trade-off is size, so captures are limited to short windows/targeted taps.

</details>

**Q13.** In the hands-on lab, your three sources disagree on the timing of the beacon. What does the module say is wrong and why does it matter?

- A. The PCAP was corrupted; re-capture
- B. The VM clocks are out of sync — without NTP time synchronization across sources, the correlated timeline is fiction
- C. The vulnerability scan missed the flaw
- D. The dashboard cached old data

<details><summary>Answer</summary>

**B.** Unsynchronized clocks break correlation; NTP keeps timestamps aligned so a shared timeline is trustworthy.

</details>

**Q14.** An attacker cleared the Windows Security log on a compromised host after breaking in. What best practice would have preserved the evidence anyway?

- A. Longer local retention on the host
- B. Centralizing logs into a SIEM (forwarding off the endpoint in near-real-time to immutable storage) so the copy survives tampering
- C. Running more frequent vulnerability scans
- D. Using a dashboard instead of raw logs

<details><summary>Answer</summary>

**B.** Forwarding logs off the host to a SIEM with write-once storage means the attacker can't erase the already-collected copy.

</details>

**Q15.** For a given question, the module says "the source picks itself." Match each verb to its source: *how they got in* / *what ran on the host* / *who logged in* / *what data left*.

- A. endpoint log / vuln scan / PCAP / OS security log
- B. vulnerability scan / endpoint log / OS security log / packet capture
- C. PCAP / OS security log / vuln scan / endpoint log
- D. OS security log / PCAP / endpoint log / vuln scan

<details><summary>Answer</summary>

**B.** *How they got in* = vulnerability scan; *what ran* = endpoint log; *who logged in* = OS security log; *what data left* = packet capture.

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
