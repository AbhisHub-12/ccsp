# Security Alerting and Monitoring 📡

> **What you'll learn:** how organizations keep an eye on their systems, apps, and network so they catch trouble early. We'll cover the *activities* (log aggregation, alerting, scanning, reporting, archiving, alert response, quarantine, tuning) and the *tools* (SCAP, SIEM, DLP, NetFlow, SNMP traps, vulnerability scanners, and more).
> **Prerequisites:** the earlier modules; basic computer literacy.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Security Operations (Domain 4.0) | 4.4 | Module 04 — Security Alerting and Monitoring | Level 2 |

---

> 📺 **Watch — Professor Messer's free SY0-701 videos for objective 4.4** [![Watch on YouTube](https://img.shields.io/badge/%E2%96%B6_Watch_on_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/security-monitoring-sy0-701/)
>
> - [Security Monitoring — 4.4](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/security-monitoring-sy0-701/)
> - [Security Tools — 4.4](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/security-tools-sy0-701/)

---

## 1. In Plain English 🗣️

Picture a big building — offices, hallways, storage rooms, a loading dock. You can't stand in every corner all day. So you put up **cameras, motion sensors, and smoke detectors**. They watch for you, day and night. When something looks wrong — a door opens at 3 a.m., or smoke appears — a signal fires to the **security desk**. A guard there makes a call: real emergency, or just the cleaning crew?

**Security monitoring** is the same idea, pointed at computers. Your systems, apps, and network are the building. Software "sensors" watch them non-stop, gather what they see into one place, and raise an **alert** (an automatic heads-up) when something looks dangerous. Then a person — or automation — checks it, decides if it's real, and acts.

Here's the tricky part. Collecting data is easy. Modern systems spit out oceans of it. The hard part is turning that flood into a *few* alerts a human can actually act on.

Get the balance wrong in either direction and you lose:

- **Too few alerts** → you miss the break-in.
- **Too many alerts** → your guard tunes out the noise (this is called **alert fatigue**) and sleeps through the one alarm that mattered.

Almost everything in this module exists to hit that balance.

> 🔑 **Key idea:** Monitoring is a loop — **watch → collect → detect → alert → respond → tune**. Do it well and you catch attacks early. Do it badly and you either drown in noise or stay blind.

> 🖼️ *Suggested image: a split picture — left, a wall of security-camera feeds; right, a single flashing alarm — captioned "many feeds, one alert."*

---

## 2. Core Concepts 📚

> 📺 **Watch this topic —** [Security Monitoring (Professor Messer 4.4)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/security-monitoring-sy0-701/)

### What we monitor (the resources)

Before you can watch anything, you have to decide *what* to watch. Monitoring covers three broad **resource types**, and the exam expects all three.

Think of them as three floors of the same building:

- **Ground floor** = the machines
- **The rooms people work in** = the apps
- **The plumbing and wiring behind the walls** = the network

Here's what each floor covers and the kind of signals you'd watch for on it.

| Resource | What it means | Example signals to watch |
|----------|---------------|--------------------------|
| **Systems** | Servers, endpoints, operating systems | Failed logins, new admin accounts, CPU/memory spikes, process launches, file changes |
| **Applications** | The software running on systems (web apps, databases, business apps) | Error rates, unusual API calls, SQL errors, authentication failures, transaction anomalies |
| **Infrastructure** | The network and platform layer — routers, switches, firewalls, cloud services, VMs | Traffic volume, dropped packets, config changes, port scans, bandwidth to unusual destinations |

> 🔑 **The one thing to remember:** a real attack rarely stays on one floor. It leaves footprints across all three — an infrastructure **port scan** (probing for open doors) → an application **login brute-force** (guessing passwords) → a system **privilege escalation** (grabbing admin rights). Watch each floor alone and you see three unrelated blips. Watch them together and the blips become a story.

### Log aggregation

A **log** is a timestamped record of an event. For example: *"user jsmith logged in from 10.0.0.5 at 09:14."*

The problem: every device and app writes its own logs, in its own format, in its own spot. That's like every room keeping its own diary, in its own language.

**Log aggregation** collects all those scattered diaries into one place and *normalizes* them (converts the different formats into one common structure) so you can search and compare them side by side.

> 🔑 **In simple terms:** it's one big searchable diary for the whole building. Without it, investigating an incident means logging into dozens of machines one at a time.

### Alerting

An **alert** is an automatic notification that something worth noticing happened — say, *"5 failed logins, then a success, on an admin account."*

Alerts come from **rules** (also called correlation rules or detections) that watch for patterns in the aggregated data.

A good alert is:

- **Specific** — points to a real concern, not noise.
- **Timely** — fires fast enough to act on.
- **Actionable** — tells the analyst what to look at.

### Scanning

**Scanning** actively pokes at systems to find out their state — what's running, how it's set up, and what weaknesses exist.

> 🔑 **In simple terms:** it's the guard walking the floor and rattling doorknobs, instead of just watching the cameras.

Two kinds matter most for the exam:

- **Vulnerability scanning** — checks systems against a database of known flaws (missing patches, weak configs) and reports what's exposed.
- **Configuration/compliance scanning** — checks whether a system matches a required secure **baseline** (a known-good starting config) or **benchmark** (a published hardening standard).

Unlike log monitoring, which runs continuously, scanning is scheduled and *point-in-time* — a snapshot, not a live feed.

### Reporting

**Reporting** turns raw monitoring data into summaries for a specific audience — trend dashboards for analysts, KPIs for managers, compliance evidence for auditors.

> 🔑 **In simple terms:** reports answer *"how are we doing?"* over time. Alerts answer *"what's happening right now?"*

### Archiving

**Archiving** moves older logs to cheaper long-term storage. They're kept, just not sitting in the fast, expensive "hot" search index.

> 🔑 **In simple terms:** it's the difference between the papers on your desk and the boxes in the basement — both kept, only one instantly reachable.

Organizations archive to meet **retention requirements** (rules for how long you must keep data), which can be legal, regulatory (e.g., PCI DSS, HIPAA), or forensic.

> ⚠️ **Warning:** If you archive or delete logs too soon, you may destroy the only proof of an attacker's activity. When a breach surfaces months later, archived logs are often the *only* evidence of how it started. Retention is a security decision, not just a storage one.

### Alert response and remediation/validation

When an alert fires, the work runs in four steps:

1. **Triage** — is this a real problem, or a false alarm?
2. **Response** — contain and investigate the alert.
3. **Remediation** — fix the underlying issue (patch, remove malware, reset credentials, block an IP).
4. **Validation** — *confirm the fix actually worked* (re-scan, re-check logs) before closing the ticket.

Validation is the step beginners skip. A fix you never check may have failed silently — the malware reinstalls, or the patch never applied. **Always validate.**

### Quarantine

**Quarantine** isolates a suspicious file, email, or device so it can't do harm while you investigate.

> 🔑 **In simple terms:** it's the sick-bay for infected things.

- Antivirus moves a suspect file into a locked quarantine folder.
- **Network quarantine** (often done with NAC — Network Access Control) moves an infected laptop onto a restricted VLAN with no path to production.

Either way, quarantine buys you time to analyze — without deleting evidence or letting the threat spread.

### Alert tuning

**Alert tuning** adjusts your detection rules so they fire on real threats and *stay quiet* on harmless activity.

Two failure modes drive it:

- **False positive** — an alert fires, but there was no attack (noise). Too many of these cause **alert fatigue**.
- **False negative** — a real attack that *didn't* set off an alert (a dangerous blind spot).

Tuning means adding exceptions for known-good behavior, raising thresholds, or writing sharper rules — carefully, so you cut noise without opening blind spots.

> 📝 **Exam tip:** Know the four outcomes cold. **True positive** = correctly alerted on a real event. **True negative** = correctly stayed quiet on harmless activity. **False positive** = false alarm. **False negative** = missed a real attack. Tuning trades *fewer false positives* against *the risk of more false negatives*.

The eight activities above (aggregation, alerting, scanning, reporting, archiving, alert response, quarantine, tuning) are what the exam groups under monitoring. This mindmap shows how they hang together — collecting on one branch, responding on another.

```mermaid
mindmap
  root((Security<br/>Monitoring))
    Collect
      Log aggregation
      Scanning
        Vulnerability
        Compliance/benchmark
    Detect
      Correlation rules
      Alerting
    Respond
      Triage
      Remediation
      Validation
      Quarantine
    Maintain
      Reporting
      Archiving/retention
      Alert tuning
```

---

## 3. How It Works (Step by Step) ⚙️

Let's follow one suspicious event through a modern monitoring pipeline. It's usually built around a **SIEM** (Security Information and Event Management) — the "security desk" that ties everything together.

1. **Sources generate events.** A firewall logs a connection, a server logs a failed login, an app logs an error. Each is one raw log line.
2. **Collection/aggregation.** Agents or collectors ship those logs to the SIEM. The SIEM **normalizes** them into a common format (so "src_ip" from three different vendors all becomes one field) and **enriches** them (adds extra context like geolocation, the asset owner, or a threat-intel reputation score).
3. **Correlation.** Rules stitch related events together across time and sources. Example: *port scan from IP X* + *20 failed logins from IP X* + *1 success on an admin account* becomes one story, not 22 unrelated lines.
4. **Alert.** When a correlation rule matches, the SIEM raises a ranked alert (severity, affected asset, matched rule) and routes it to analysts or a ticketing/SOAR system.
5. **Response.** An analyst triages. If it's real: contain (quarantine the host, block the IP), remediate (patch, reset credentials), then **validate** the fix.
6. **Tune & archive.** False positives feed back into rule tuning; raw logs get archived for retention and future forensics.

The flow below traces that whole journey. Notice the two loops back to tuning — both noise and lessons learned make the rules smarter over time.

```mermaid
flowchart LR
    subgraph Sources["1. Sources"]
        S1["Systems<br/>(servers, endpoints)"]
        S2["Applications<br/>(web, DB)"]
        S3["Infrastructure<br/>(firewall, router, cloud)"]
    end
    AGG["2. Aggregation<br/>normalize + enrich"]
    COR["3. Correlation<br/>rules match across sources"]
    ALERT{"4. Alert?<br/>rule matched"}
    RESP["5. Response<br/>triage, contain, remediate, validate"]
    ARCH[("Archive<br/>long-term retention")]
    TUNE["6. Tune<br/>cut false positives"]

    S1 --> AGG
    S2 --> AGG
    S3 --> AGG
    AGG --> COR
    AGG --> ARCH
    COR --> ALERT
    ALERT -->|"yes"| RESP
    ALERT -->|"false positive"| TUNE
    TUNE -.->|"refine rules"| COR
    RESP -->|"lessons learned"| TUNE
```

> 💡 **Tip:** Aggregation feeds *both* correlation (for live detection) and the archive (for retention). The same collected data catches attacks today and becomes forensic evidence next year.

To make correlation concrete, here's the credential-stuffing story as a timed back-and-forth between attacker, SIEM, and analyst — the same events, seen as they happen.

```mermaid
sequenceDiagram
    participant A as Attacker
    participant W as Web app / logs
    participant S as SIEM
    participant An as Analyst
    A->>W: Failed login attempts (thousands)
    W->>S: Raw failed-login events
    A->>W: One login succeeds
    W->>S: Success event on an admin account
    S->>S: Correlation rule matches the pattern
    S->>An: One high-severity alert (not 22 raw lines)
    An->>W: Block source IPs, force password resets
    An->>S: Validate: attacker can no longer log in
```

---

## 4. Real-World Examples 🌍

**Detecting credential stuffing.** An attacker replays millions of stolen username/password pairs against a company's login page. On its own, each failed login looks harmless. But the SIEM's correlation rule spots the *pattern* — thousands of failures across many accounts, all from a small set of IPs — and fires one high-severity alert. Analysts block the source IPs and force password resets on any account that succeeded. Without aggregation and correlation, this would stay invisible, scattered across separate web-server logs.

**DLP stopping a leak.** An employee attaches a spreadsheet full of customer credit-card numbers to a personal webmail message. A **Data Loss Prevention** rule recognizes the card-number pattern heading to an unapproved destination, blocks the send, and alerts the security team. The data never leaves; the incident gets investigated.

**The cost of noise (industry lesson).** Post-mortems of several major breaches — including the 2013 Target retail breach — found that the monitoring tools *did* generate alerts about the intrusion. But those alerts were buried among thousands of others and weren't acted on in time. The lesson the whole industry took away: collecting data isn't enough — you must **tune, prioritize, and actually respond**. That's exactly why alert tuning is an exam objective, not an afterthought.

---

## 5. Tools of the Trade 🧰

> 📺 **Watch this topic —** [Security Tools (Professor Messer 4.4)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/security-tools-sy0-701/)

Here's the whole toolkit at a glance. Skim it once, then read the notes below — each tool gets a plain-English explanation.

| Tool / Protocol | What it does |
|-----------------|--------------|
| **SIEM** | Central platform: aggregates, correlates, alerts, and reports on logs |
| **SCAP** | A standard so scanners and benchmarks all speak a common language |
| **Benchmarks** | Documented secure-config baselines (e.g., CIS Benchmarks) |
| **Vulnerability scanners** | Find known weaknesses and missing patches |
| **Antivirus / EDR** | Detect and quarantine malware on endpoints |
| **DLP** | Detect and block sensitive data leaving the org |
| **SNMP traps** | Device-initiated alerts about status changes |
| **NetFlow** | Flow records summarizing who-talked-to-whom on the network |
| **Agent-based / agentless** | Two ways to collect data from monitored hosts |

> 🔑 **In simple terms:** the SIEM is the desk, scanners and benchmarks check the locks, DLP guards the exits, and NetFlow and SNMP traps watch the plumbing. Now the details.

**SIEM (Security Information and Event Management)** is the central platform that pulls everything together — it aggregates logs, correlates them, raises alerts, and produces reports. When people say "the security desk," this is the software behind it.

**SCAP (Security Content Automation Protocol)** is a set of open standards from NIST that lets security tools express their checks and results in one common, machine-readable format. Because of that shared format, a scanner from one vendor and a benchmark from another can work together — no custom glue needed. A SCAP content file for a compliance check looks, roughly, like this:

```xml
<!-- SCAP/OVAL check: is the OS auto-updating? (conceptual excerpt) -->
<definition class="compliance" id="oval:org.cis:def:1001">
  <metadata><title>Automatic security updates enabled</title></metadata>
  <criteria><criterion test_ref="oval:org.cis:tst:2001"/></criteria>
</definition>
```

A SCAP-capable scanner reads this and reports "pass/fail" against the benchmark — no custom scripting needed.

**Benchmarks** are published secure-configuration guides. The most cited are the **CIS Benchmarks**. You scan a host against a benchmark to measure how far it has drifted from "hardened" (locked-down and secure).

**Agent-based vs agentless** are the two ways to collect data from a host:

```text
Agent-based:  install small software (an "agent") on each host -> it reports continuously
Agentless:    a central scanner reaches out over the network (SSH/WMI/API) -> no install
```

Think of it as a resident nurse versus a visiting doctor:

- **Agent-based** gives deep, continuous data and can work even when a host is offline — but you have to deploy and maintain agents everywhere.
- **Agentless** rolls out faster and can reach unmanaged devices — but gives shallower, point-in-time data, and needs network access plus login credentials.

**SNMP traps** — with SNMP (Simple Network Management Protocol), a device *pushes* an alert (called a "trap") to a manager the moment something changes, instead of waiting to be asked (polled):

```text
# Conceptual: switch sends a linkDown trap the moment a port fails
snmptrap -v2c -c public monitor.example.com '' \
  IF-MIB::linkDown ifIndex i 3
```

Traps give you near-real-time infrastructure alerting — a port dies or a device reboots, and you hear about it instantly.

**NetFlow** captures **flow records** — metadata about network conversations (source IP, destination IP, ports, bytes, duration) *without* the actual contents.

> 🔑 **In simple terms:** it's the phone bill, not the recorded call. You see who talked to whom and how much, but not what they said.

A flow record reads like this:

```text
SrcIP           DstIP           Proto  DstPort  Packets  Bytes
10.0.0.5        203.0.113.9     TCP    443      1200     2.1M
10.0.0.5        198.51.100.7    TCP    4444     50000    900M   <- suspicious volume/port
```

NetFlow is how you catch a machine quietly shipping gigabytes to a strange host on an odd port — even when the traffic itself is encrypted.

**Vulnerability scanner** — a scan run (conceptual) and how to read it:

```text
$ scanner scan --target 10.0.0.0/24 --policy full
[HIGH]   10.0.0.5   CVE database match: outdated OpenSSL (missing patch)
[MEDIUM] 10.0.0.5   TLS 1.0 enabled (deprecated protocol)
[INFO]   10.0.0.9   Open port 22 (SSH)
```

Findings come ranked by severity, so you fix the HIGH items first.

**Antivirus / EDR** detects malware on endpoints and quarantines it. EDR (Endpoint Detection and Response) is the more advanced, monitoring-heavy cousin of classic antivirus.

**DLP (Data Loss Prevention)** watches for sensitive data (credit-card numbers, customer records) trying to leave the organization, and blocks it — as in the webmail example above.

> 🖼️ *Suggested image: a simple diagram contrasting agent-based (icon inside each host) vs agentless (one central scanner with arrows reaching out to hosts).*

---

## 6. Hands-On / Practice 🧪

> 🔒 **Scope note:** Do this only on systems you own or in a dedicated lab (e.g., a local VM). Scanning or monitoring networks you don't control can be illegal.

**Level-2 challenge — build a mini monitoring pipeline and validate it.** You'll set up local log collection, write a detection, trigger it, respond, then tune. Adapt the steps to whatever SIEM/log tool you have — Splunk Free, Elastic/Wazuh, or Security Onion in a VM all work.

1. **Aggregate.** Point at least two log sources at your tool — e.g., your Linux `auth`/`secure` log (system) plus a web server's `access` log (application). Confirm both are searchable in one place.
2. **Baseline.** Search for normal activity so you know what "quiet" looks like (successful logins, typical request volume). Write it down — you can't tune without a baseline.
3. **Write a detection.** Create a rule for "5+ failed SSH logins from one IP within 1 minute, followed by a success." A classic brute-force correlation.
4. **Trigger it.** From another lab host, attempt several failed SSH logins, then one correct login. Confirm your rule raises exactly one **alert** (correlated), not dozens of raw events.
5. **Respond & quarantine.** Simulate a response: block the source IP in a host firewall (`iptables`/`ufw` or a security-group rule) — that's your "quarantine" step.
6. **Validate (required at Level 2).** Re-attempt the login from the blocked IP and confirm it now fails, *and* that no new way in is left open. Validation = proving the fix actually worked.
7. **Tune.** Add an exception so a known automation/service account doesn't trip the rule, then re-run steps 4 and 6 to confirm you cut false positives *without* creating a false negative for the real attack.

**Expected result:** one clean, high-severity alert on the attack; zero alerts on the whitelisted service account; the blocked IP verifiably unable to reconnect. If step 4 gave you a flood of alerts, your rule wasn't correlating — fix the rule, not just the noise.

---

## 7. Pitfalls & Best Practices ⚠️

**Collection & coverage**
- **Pitfall:** Monitoring only servers and forgetting applications and infrastructure — attacks cross all three layers. Cover systems, applications, *and* infrastructure.
- **Best practice:** Keep clocks in sync (**NTP** — Network Time Protocol) across all sources. Correlation is useless if timestamps disagree.
- **Best practice:** Aggregate centrally, so an attacker who wipes a host's local logs can't erase the copy already sitting in your SIEM.

**Alerting & tuning**
- **Pitfall:** Leaving default rules on and drowning in **false positives** → alert fatigue → analysts ignore the one alert that mattered (the Target lesson).
- **Pitfall:** Over-tuning until rules are so narrow they miss real attacks (**false negatives**). Tune a little at a time and review.
- **Best practice:** Rank alerts by severity and how critical the asset is, so the most important ones surface first.

**Response**
- **Pitfall:** Closing a ticket after remediation *without validation* — the fix may have failed silently. Always re-scan / re-check.
- **Pitfall:** Deleting a malicious file when you should **quarantine** it — you destroy evidence. Isolate first, analyze, then decide.

**Scanning & retention**
- **Best practice:** Use **SCAP-based** benchmark scans for repeatable, standardized compliance checks instead of ad-hoc scripts.
- **Best practice:** Prefer credentialed scans (scans given a login) over uncredentialed ones for accuracy — but protect and rotate those scan credentials carefully.
- **Pitfall:** Archiving/deleting logs before the retention window ends — you may destroy breach evidence or break regulations.

---

## 8. Key Terms 🔑

| Term | Definition |
|------|------------|
| **Log aggregation** | Collecting and normalizing logs from many sources into one central, searchable store. |
| **Alert** | An automatic notification that a rule detected something worth noticing. |
| **Alert tuning** | Refining detection rules to cut false positives without creating false negatives. |
| **False positive / false negative** | A false alarm / a missed real attack, respectively. |
| **Correlation** | Linking related events across time and sources into a single meaningful detection. |
| **Quarantine** | Isolating a suspicious file, email, or device to contain it while investigating. |
| **Remediation / validation** | Fixing the root cause / confirming the fix actually worked. |
| **Archiving** | Moving older logs to long-term storage to meet retention and forensic needs. |
| **SIEM (Security Information and Event Management)** | Platform that aggregates, correlates, alerts, and reports on security data. |
| **SCAP (Security Content Automation Protocol)** | NIST suite of standards letting security tools express checks and results in a common, machine-readable format. |
| **Benchmark** | A published secure-configuration baseline (e.g., CIS Benchmarks) to scan systems against. |
| **Agent-based / agentless** | Collecting via software installed on the host / via remote network access with no install. |
| **DLP (Data Loss Prevention)** | Detects and blocks sensitive data leaving the organization. |
| **SNMP trap** | A device-initiated alert pushed to a manager when a status change occurs. |
| **NetFlow** | Flow records summarizing network conversations (IPs, ports, bytes) without packet contents. |
| **Vulnerability scanner** | A tool that probes systems for known weaknesses and missing patches. |
| **Antivirus** | Software that detects, blocks, and quarantines malware on endpoints. |

---

## 9. Summary & Takeaways ✅

- Monitoring watches three resource layers — **systems, applications, and infrastructure** — and is most powerful when it correlates all three together.
- The core activities are **aggregation, alerting, scanning, reporting, archiving, alert response (with remediation and validation), quarantine, and tuning** — know each by name.
- A **SIEM** ties it together: sources → aggregation → correlation → alert → response → tune, with archiving branching off for retention.
- **Alert tuning** is the balancing act of the whole field: cut **false positives** (noise/fatigue) without creating **false negatives** (blind spots).
- **Validate** every remediation, and **quarantine** (don't delete) suspicious items to preserve evidence.
- Standard tools: **SCAP + benchmarks** for compliance scanning, **vulnerability scanners** for weaknesses, **DLP** for data leaks, **NetFlow** and **SNMP traps** for infrastructure visibility, **agent-based vs agentless** as the two collection models.

**Further reading:** CompTIA Security+ SY0-701 Objective 4.4; NIST SP 800-92 (*Guide to Computer Security Log Management*); NIST SP 800-137 (*Information Security Continuous Monitoring*); NIST SP 800-126 (the SCAP specification); CIS Benchmarks.

> 📝 **Exam tip:** If a question describes cutting down false alarms without missing real attacks, the answer is **alert tuning**. If it describes isolating a threat while you investigate, it's **quarantine**. If it describes confirming a fix worked, it's **validation**.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What does log aggregation do?

- A. Encrypts logs before they are stored
- B. Collects scattered logs into one place and normalizes them into a common format
- C. Deletes old logs to save space
- D. Blocks sensitive data from leaving the network

<details><summary>Answer</summary>

**B.** Aggregation gathers all the scattered "diaries" into one searchable store and normalizes their formats.

</details>

**Q2.** What is the SIEM's role in the monitoring pipeline?

- A. It physically isolates infected laptops
- B. It is the central platform that aggregates, correlates, alerts, and reports on security data
- C. It signs outgoing email
- D. It overwrites disks before disposal

<details><summary>Answer</summary>

**B.** The SIEM is the "security desk" that ties collection, correlation, alerting, and reporting together.

</details>

**Q3.** What does NetFlow capture?

- A. The full contents of every packet
- B. Flow records (source IP, dest IP, ports, bytes, duration) without packet contents
- C. Encryption keys used in a session
- D. The physical location of each device

<details><summary>Answer</summary>

**B.** NetFlow is "the phone bill, not the recorded call" — metadata about conversations, not their contents.

</details>

**Q4.** What is a false negative?

- A. An alert that fires when there was no attack
- B. A real attack that did not set off an alert
- C. Correctly staying quiet on harmless activity
- D. Correctly alerting on a real event

<details><summary>Answer</summary>

**B.** A false negative is a missed real attack — a dangerous blind spot.

</details>

**Q5.** What does quarantine do?

- A. Permanently deletes a suspicious file
- B. Isolates a suspicious file, email, or device so it can't do harm while you investigate
- C. Encrypts the whole endpoint
- D. Rotates scan credentials

<details><summary>Answer</summary>

**B.** Quarantine is the "sick-bay" that contains a threat without deleting evidence or letting it spread.

</details>

### 🟡 Medium

**Q6.** Why is scanning described as point-in-time while log monitoring is continuous?

- A. Scanning uses more CPU than monitoring
- B. Scanning is scheduled and takes a snapshot of state, whereas monitoring runs as a live feed
- C. Monitoring only works on network devices
- D. Scanning cannot be automated

<details><summary>Answer</summary>

**B.** Scanning actively pokes systems on a schedule (a snapshot); log monitoring is a continuous live feed.

</details>

**Q7.** Why does the module say correlation turns "three unrelated blips" into a story?

- A. Because it deletes duplicate events
- B. Because a real attack leaves footprints across systems, apps, and infrastructure that only make sense when stitched together
- C. Because it only watches one resource layer at a time
- D. Because it archives events for retention

<details><summary>Answer</summary>

**B.** Correlation links related events across layers/time (port scan → brute-force → privilege escalation) into one meaningful detection.

</details>

**Q8.** How do agent-based and agentless collection differ?

- A. Agent-based needs no software; agentless installs software on each host
- B. Agent-based installs software on each host for deep continuous data; agentless reaches out over the network for shallower point-in-time data
- C. They are identical except in name
- D. Agentless only works when the host is offline

<details><summary>Answer</summary>

**B.** Agent = resident nurse (deep, continuous, needs deployment); agentless = visiting doctor (faster rollout, shallower, needs network access + creds).

</details>

**Q9.** What is the trade-off that alert tuning manages?

- A. Storage cost versus scan frequency
- B. Fewer false positives against the risk of more false negatives
- C. Agent-based versus agentless collection
- D. Encryption strength versus performance

<details><summary>Answer</summary>

**B.** Tuning cuts noise (false positives) but, if overdone, risks creating blind spots (false negatives).

</details>

**Q10.** Why does the module warn against archiving or deleting logs too soon?

- A. It wastes hot storage
- B. It may destroy the only proof of an attacker's activity when a breach surfaces months later
- C. It breaks the SIEM's correlation engine
- D. It causes alert fatigue

<details><summary>Answer</summary>

**B.** Retention is a security decision — archived logs are often the only evidence of how a breach started.

</details>

### 🔴 Difficult

**Q11.** An attacker replays millions of stolen credentials; each failed login looks harmless alone. What monitoring capability turns this into one high-severity alert?

- A. DLP pattern matching
- B. SNMP traps
- C. A SIEM correlation rule spotting the pattern across many accounts from a small set of IPs
- D. A benchmark scan

<details><summary>Answer</summary>

**C.** Correlation stitches thousands of scattered failures + a success into one credential-stuffing alert; without it the activity stays invisible.

</details>

**Q12.** In the 2013 Target breach post-mortem, the tools *did* generate alerts about the intrusion. What lesson does the module draw?

- A. More data sources would have prevented it
- B. Collecting data isn't enough — you must tune, prioritize, and actually respond, or alerts get buried
- C. The org should have used agentless collection
- D. Archiving logs longer would have blocked the attack

<details><summary>Answer</summary>

**B.** The alerts existed but were buried among thousands and never acted on — which is why alert tuning is an exam objective.

</details>

**Q13.** You see a flow record showing `10.0.0.5 → 198.51.100.7 TCP 4444 900M` bytes. Why is this suspicious even if the traffic is encrypted?

- A. Encryption always means an attack
- B. NetFlow reveals a machine quietly shipping gigabytes to a strange host on an odd port, regardless of payload encryption
- C. Port 4444 is a standard HTTPS port
- D. The SIEM cannot read encrypted flows

<details><summary>Answer</summary>

**B.** NetFlow shows who-talked-to-whom and how much; large volume to an odd port/host is a data-exfil red flag even when contents are encrypted.

</details>

**Q14.** During the hands-on lab, step 4 raises dozens of raw events instead of one correlated alert. What does the module tell you the problem is?

- A. The archive is full
- B. Your rule wasn't correlating — fix the rule, not just the noise
- C. The blocked IP reconnected
- D. SCAP content is missing

<details><summary>Answer</summary>

**B.** A flood of raw events means the detection failed to correlate; the fix is the rule itself.

</details>

**Q15.** An analyst remediates an incident, then immediately closes the ticket. According to the module, what critical step was skipped and why does it matter?

- A. Archiving, because logs must be kept
- B. Quarantine, because the file should have been deleted
- C. Validation, because the fix may have failed silently (malware reinstalls, patch never applied)
- D. Reporting, because managers need KPIs

<details><summary>Answer</summary>

**C.** Validation confirms the fix actually worked (rescan / re-check); skipping it risks a silent failure.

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
