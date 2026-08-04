# Incident Response Management 🚨

> **What you'll learn:** how organizations prepare for, detect, contain, and recover from security incidents using the 7-step incident response (IR) lifecycle — plus training, testing, root cause analysis, threat hunting, and digital forensics.
> **Prerequisites:** the earlier modules; basic computer literacy.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Security Operations (Domain 4.0) | 4.8 | Module 08 — Incident Response Management | Level 2 |

---

> 📺 **Watch — Professor Messer's free SY0-701 videos for objective 4.8** [![Watch on YouTube](https://img.shields.io/badge/%E2%96%B6_Watch_on_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/incident-response-sy0-701/)
>
> - [Incident Response — 4.8](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/incident-response-sy0-701/)
> - [Incident Planning — 4.8](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/incident-planning-sy0-701/)
> - [Digital Forensics — 4.8](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/digital-forensics-sy0-701/)

---

## 1. In Plain English 🗣️

Picture a fire in a building. Nobody stands around arguing over who to call. There's a plan. Alarms catch the smoke. People follow the marked exits. Firefighters contain the blaze. The mess gets cleaned up. And afterward, everyone asks the same two questions: *how did this start, and how do we stop it happening again?*

That whole choreographed response is **incident response** — except the "fire" is a security event. It might be malware, a data breach, a hijacked account, or a ransomware outbreak. The building is your network, and the fire drill is a rehearsed playbook.

So what counts as a fire? An **incident** is any event that actually harms — or seriously threatens to harm — the confidentiality, integrity, or availability of your systems or data. Not every alert is an incident. A single blocked login is just an *event*, like one smoke detector chirping. When events add up to real damage or a real threat, you have an incident, and the response machine kicks in.

> 🖼️ *Suggested image: a fire-drill evacuation map next to a network diagram, showing the same "detect → contain → recover → review" arrows over both.*

Here's the insight a beginner should hold onto: **the response is planned before anything goes wrong.** You do not want to be figuring out who has the authority to unplug a server *while* attackers are stealing data. Good IR is mostly preparation — think 80% before, 20% during. When the moment comes, the team calmly runs a rehearsed script instead of panicking.

> 🔑 **Key idea:** Incident response is a repeatable *lifecycle*, not a one-off scramble. The same 7 steps run for every incident, and the last step feeds improvements back into the first. Each incident makes the organization a little stronger.

Why care? Because breaches are a matter of "when," not "if." The companies that survive a breach with their reputation intact are almost never the ones that dodged every attack. They're the ones that detected fast, contained cleanly, and communicated honestly. That capability is what this module teaches.

---

## 2. Core Concepts 📚

### The Incident Response Lifecycle (the 7 steps)

> 📺 **Watch this topic —** [Incident Response (Professor Messer 4.8)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/incident-response-sy0-701/)

CompTIA teaches a **7-phase IR process**. Learn them in order. The exam loves to hand you a scenario and ask "which phase is this?" Think of it as the life of a house fire, from smoke detector to insurance review.

| # | Phase | Plain-English goal | Example activity |
|---|-------|--------------------|------------------|
| 1 | **Preparation** | Get ready *before* anything happens | Write the IR plan, build the team, buy tools, run training |
| 2 | **Detection** | Notice something is wrong | SIEM alert fires, user reports a phishing email |
| 3 | **Analysis** | Confirm it's real and understand its scope | Triage the alert, decide it's a true incident, assess impact |
| 4 | **Containment** | Stop the bleeding — limit the spread | Isolate the infected host from the network |
| 5 | **Eradication** | Remove the threat entirely | Delete malware, close the exploited vulnerability, reset creds |
| 6 | **Recovery** | Return to normal, safely | Restore from clean backups, monitor for reinfection |
| 7 | **Lessons Learned** | Improve so it doesn't recur | Post-incident review, update the plan and controls |

In other words, the first three phases are about *knowing* (get ready, spot it, understand it), the middle three are about *acting* (stop it, remove it, restore), and the last is about *learning*. The thing to remember: it loops. Lessons Learned pours straight back into Preparation.

> 📝 **Exam tip:** Some texts (like the older NIST SP 800-61) group these into **4 phases** — Preparation; Detection & Analysis; Containment, Eradication & Recovery; Post-Incident Activity. CompTIA SY0-701 expands them to **7** by splitting the combined phases. Know both framings and how they map.

Now walk through each phase a little more slowly.

**Preparation** is everything you do in advance. Write the plan. Define roles (who is the incident commander? who talks to the press?). Stock a "jump kit" of forensic tools. Arrange communication channels — often *out-of-band*, meaning not on the possibly-compromised network. Train people. This phase never really stops; you're always improving readiness.

**Detection** is how you become aware. Sources include SIEM correlation alerts, IDS/IPS, antivirus/EDR, log anomalies, threat intelligence, and — very commonly — a human reporting something odd.

**Analysis** (sometimes called *identification*) is triage. Is this a false positive or a genuine incident? What's the scope, the affected systems, the likely severity? You classify and prioritize here so the response is proportionate. A house fire and a burnt piece of toast get very different responses.

**Containment** stops the damage from spreading. It comes in two flavors. **Short-term containment** is the quick isolation — pull the network cable, block an IP. **Long-term containment** is a temporary fix that lets the business keep running while you plan full eradication.

**Eradication** removes the root of the problem. Wipe the malware. Patch the exploited flaw. Disable compromised accounts. Rebuild systems from known-good images.

**Recovery** carefully returns systems to production, validates they're clean, and watches closely in case the attacker comes back.

**Lessons Learned** is the retrospective. It's a blameless review that answers *what happened, how well did we respond, and what do we change?* Its output loops back into Preparation.

This whole taxonomy — the phases plus the supporting practices that surround them — fits together like this:

```mermaid
mindmap
  root(("Incident<br/>Response"))
    Lifecycle
      Preparation
      Detection
      Analysis
      Containment
      Eradication
      Recovery
      Lessons Learned
    People readiness
      IR training
      Awareness training
    Testing the plan
      Tabletop exercise
      Simulation
    Learning
      Root Cause Analysis
      5 Whys
    Proactive
      Threat hunting
      MITRE ATT&CK
    Forensics
      Legal hold
      Chain of custody
      Acquisition
      Order of volatility
      E-discovery
```

### Training

Plans are worthless if people don't know them. A fire escape map means nothing if no one has walked the route. **IR training** ensures responders understand their roles, the tools, and the playbooks. It ranges from onboarding new team members to specialized courses (forensics, malware analysis) all the way to organization-wide **security awareness training** so ordinary employees can *report* incidents quickly. That human report is often the fastest detection channel there is.

### Testing

> 📺 **Watch this topic —** [Incident Planning (Professor Messer 4.8)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/incident-planning-sy0-701/)

You test the plan *before* a real incident, because a plan that's never rehearsed always has hidden gaps. There are two main testing methods.

| Method | What it is | Disruption | Realism |
|--------|-----------|-----------|---------|
| **Tabletop exercise** | Discussion-based; the team walks through a hypothetical scenario "on paper" around a table | Very low | Moderate — no real systems touched |
| **Simulation** | Hands-on; an actual (safe) event is injected — e.g. a fake phishing campaign or a red-team exercise | Higher | High — tests real reactions and tools |

The trade-off is realism versus cost and risk. A tabletop is a fire drill you talk through in a meeting room. A simulation is a fire drill where the alarm actually goes off.

> 💡 **Tip:** A **tabletop** is cheap, safe, and great for validating roles and communication. A **simulation** (or full functional drill) is more expensive but reveals whether tools and muscle memory actually work under pressure. Mature programs use both.

### Root Cause Analysis (RCA)

**RCA** is the disciplined hunt for the *underlying* reason an incident happened — not just the surface symptom. If ransomware got in, the symptom is "encrypted files." The root cause might be "an unpatched VPN appliance." Fix the symptom and it recurs. Fix the root cause and it's gone. Common techniques include the **5 Whys** (keep asking "why?" until you reach the origin) and fishbone/Ishikawa diagrams. RCA usually happens during Lessons Learned.

### Threat Hunting

**Threat hunting** is *proactive*. Instead of waiting for an alert (reactive), hunters assume an attacker may already be inside and go looking. They form a hypothesis — "if an attacker were here, I'd see X" — then query logs and endpoints to prove or disprove it. It leans on **threat intelligence** and frameworks like **MITRE ATT&CK** to know which attacker behaviors to search for. Think of it as a security guard walking the halls at night instead of waiting for an alarm. Hunting often *feeds* detection: a successful hunt becomes a new automated alert rule.

### Digital Forensics

> 📺 **Watch this topic —** [Digital Forensics (Professor Messer 4.8)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/digital-forensics-sy0-701/)

**Digital forensics** is the science of collecting, preserving, and analyzing digital evidence so it stays trustworthy — potentially for a court of law. Because evidence can be challenged, forensics is ruthlessly procedural. Treat every incident like a crime scene: don't touch anything without documenting it. Here are the key concepts.

| Concept | Meaning |
|---------|---------|
| **Legal hold** | A formal instruction to *preserve* all relevant data (stop deletion/rotation) once litigation is anticipated |
| **Chain of custody** | A documented, unbroken record of who handled evidence, when, and why — proves it wasn't tampered with |
| **Acquisition** | Making a forensic *copy* of the evidence (a bit-for-bit image), following **order of volatility** |
| **Preservation** | Protecting the original evidence in an unaltered state (write-blockers, secure storage, hashing) |
| **Reporting** | Documenting findings, methods, and conclusions clearly and defensibly |
| **E-discovery** | The legal process of identifying, collecting, and producing electronic data for a lawsuit or investigation |

The common thread across all six: prove nothing changed. Every hash, every signature, every logged handoff exists so a lawyer can't argue the evidence was tampered with.

> 🔑 **Key idea:** **Order of volatility** says collect the most fleeting evidence first. CPU registers/cache → RAM (memory) → network state → disk → logs/archives → physical backups. RAM vanishes on power-off, so you image it *before* pulling the plug.

```mermaid
flowchart LR
    A["CPU registers<br/>& cache"] --> B["RAM<br/>(memory)"]
    B --> C["Network state<br/>(connections)"]
    C --> D["Disk<br/>(files)"]
    D --> E["Logs<br/>& archives"]
    E --> F["Physical<br/>backups"]
    A:::vol
    F:::dur
    classDef vol fill:#ffcccc,stroke:#c00
    classDef dur fill:#cce5ff,stroke:#06c
```

Read that diagram left to right: most fleeting on the left (red), most durable on the right (blue). Collect in that order.

---

## 3. How It Works (Step by Step) ⚙️

Let's walk a real flow: a user clicks a phishing link and their workstation gets infected.

1. **Preparation** (already done): the org has an IR plan, a trained CSIRT, EDR on every endpoint, and out-of-band Slack/phone contacts.
2. **Detection**: the EDR flags a suspicious process spawning from a browser; a SIEM alert fires. The user *also* emails the help desk saying their machine is "acting weird."
3. **Analysis**: an analyst triages the alert, confirms it's real malware (not a false positive), identifies the affected host, and rates it *high severity* because it's beaconing to an external IP. The incident is declared.
4. **Containment**: the analyst isolates the host via EDR (network-quarantine it) so the malware can't spread laterally or exfiltrate data — but the machine stays *on* to preserve volatile memory for forensics.
5. **Eradication**: memory is imaged for forensics, then the host is wiped and rebuilt from a golden image; the malicious sender is blocked; the phishing email is purged from all mailboxes.
6. **Recovery**: the rebuilt machine is restored to the network, the user's password is reset, and monitoring is tightened for 30 days to catch any reinfection.
7. **Lessons Learned**: a blameless review runs RCA (root cause: no email-attachment sandboxing + gaps in awareness training), updates the plan, and adds a new detection rule. That improvement flows back into Preparation.

Here is that same lifecycle as a diagram. Notice the two loops.

```mermaid
flowchart TD
    P["1. Preparation<br/>(plan, team, tools, training)"] --> D["2. Detection<br/>(alert / user report)"]
    D --> A["3. Analysis<br/>(triage, confirm, scope)"]
    A --> C["4. Containment<br/>(isolate, stop spread)"]
    C --> E["5. Eradication<br/>(remove threat, patch)"]
    E --> R["6. Recovery<br/>(restore, validate, monitor)"]
    R --> L["7. Lessons Learned<br/>(RCA, improve controls)"]
    L -. "feed improvements back" .-> P
    A -. "false positive" .-> D
```

The first loop matters most: **Lessons Learned feeds back into Preparation**, so the program improves after every incident. The second is a safety valve: if Analysis decides it's a **false positive**, you drop back to normal monitoring instead of escalating.

To see how the phases play out as an *exchange* between the attacker and the defenders, here's the same phishing incident as a back-and-forth over time.

```mermaid
sequenceDiagram
    participant Att as Attacker
    participant User as User's Host
    participant EDR as EDR / SIEM
    participant IR as IR Team
    Att->>User: Phishing email + malicious link
    User->>Att: Clicks link, malware runs
    User->>EDR: Suspicious process spawns
    EDR->>IR: Alert fires (Detection)
    IR->>EDR: Triage & confirm (Analysis)
    IR->>User: Network-quarantine host (Containment)
    Note over User,IR: Host stays ON — image RAM first
    IR->>User: Wipe & rebuild (Eradication)
    IR->>User: Restore + monitor 30 days (Recovery)
    IR->>IR: Blameless review + RCA (Lessons Learned)
```

The exchange makes the timing obvious: the attacker moves first, detection is the moment the defenders catch up, and everything after containment is the defenders taking back control.

---

## 4. Real-World Examples 🌍

**Ransomware at a hospital (realistic composite).** A nurse opens a malicious invoice attachment. Within minutes, files begin encrypting. *Detection*: EDR and file-integrity monitoring alert. *Analysis*: confirmed ransomware, spreading via SMB. *Containment*: the affected VLAN is severed from the rest of the network and backups are taken offline so they can't be encrypted too. *Eradication*: infected machines are wiped. *Recovery*: systems restored from the offline backups — this is exactly why offline, tested backups matter. *Lessons Learned*: RCA finds macros weren't disabled and the awareness training was stale. Both get fixed.

**The Equifax breach (2017).** Attackers exploited an unpatched Apache Struts vulnerability, exposing roughly 147 million people's data. The failure was largely in **Preparation** (patch management) and **Detection** (an expired certificate blinded a monitoring device for months, delaying detection). It's a textbook example of how weak early phases make later phases far harder — and how RCA points to systemic fixes (patch governance, monitoring hygiene) rather than blaming one engineer.

**Insider data theft with forensics.** An employee is suspected of copying customer lists before resigning. Legal issues a **legal hold**. Forensics **acquires** a bit-for-bit image of the laptop with a write-blocker, hashes it to prove integrity, maintains a **chain of custody** form for every handoff, and produces a **report** for HR/legal. Because procedure was airtight, the evidence holds up.

> 💡 **Tip:** Notice how the same phases appear in every story, just with different details. That's the point of a lifecycle — one mental model fits ransomware, breaches, and insider theft alike.

---

## 5. Tools of the Trade 🧰

> ⚠️ **Scope note:** All commands below are for **authorized responders on systems you own or are permitted to investigate** — in a lab or under an approved IR engagement only.

**SIEM (e.g., Splunk, Elastic, Microsoft Sentinel)** — aggregates and correlates logs to *detect* and support *analysis*. Think of it as the building's central alarm panel: every sensor reports here. Example Splunk search to spot beaconing:
```spl
index=firewall dest_ip=203.0.113.10 | stats count by src_ip _time
| where count > 100
```
This finds internal hosts talking to a known-bad IP more than 100 times — a beaconing indicator.

**EDR/XDR (e.g., CrowdStrike, Microsoft Defender for Endpoint)** — detects malicious behavior on endpoints and enables one-click *network isolation* for containment. This is the button that "quarantines" a machine without powering it off.

**Memory acquisition — Volatility + a capture tool.** Analyze a RAM image, respecting order of volatility (capture memory *before* powering down):
```bash
# Identify the OS profile of a captured memory image, then list running processes
volatility -f memory.raw imageinfo
volatility -f memory.raw --profile=Win10x64 pslist
```
`pslist` reveals processes that were running in memory — including malware that never touched disk.

**Disk imaging — `dd` with a write-blocker.** Create a bit-for-bit forensic copy and hash it to prove integrity:
```bash
# Bit-for-bit image of a source disk to an image file
sudo dd if=/dev/sda of=/evidence/case42.img bs=4M conv=noerror,sync
# Hash both original and copy — they MUST match to prove nothing changed
sha256sum /dev/sda /evidence/case42.img
```
Matching hashes mean the copy is faithful and the evidence is defensible.

**Threat-hunting frameworks/standards:**
- **MITRE ATT&CK** — a knowledge base of real attacker tactics and techniques; hunters use it to form hypotheses.
- **NIST SP 800-61** — the *Computer Security Incident Handling Guide*, the canonical IR reference.
- **NIST SP 800-86** — guide to integrating forensics into IR.
- **Playbooks / SOAR** — codified, sometimes automated, step-by-step response procedures.

---

## 6. Hands-On / Practice 🧪

> **Level 2 — advanced.** Chain the phases together and adapt. Do this only in a lab you own (e.g., an isolated VM). **Safety:** never detonate live malware outside an isolated, snapshot-protected virtual network.

**Scenario:** You're the on-call analyst. Your SIEM fires: an internal host `10.0.5.44` is making repeated outbound connections to an unfamiliar IP, and EDR flags a process `svch0st.exe` (note the zero) running from a user's temp folder.

Work the incident end-to-end. For each step, decide your action *and* your justification:

1. **Analysis** — Is this a true incident? What tips you off?
2. **Containment** — What do you do first, and what must you *not* do yet?
3. **Evidence** — In what order do you collect evidence, and why?
4. **Eradication & Recovery** — How do you clean and safely restore the host?
5. **Validation (required check)** — How do you *prove* the host is clean and the evidence is intact?
6. **Lessons Learned** — Run a 5 Whys RCA to the root cause.

<details>
<summary>Solutions</summary>

1. **True incident.** `svch0st.exe` masquerades as the legitimate Windows `svchost.exe` (typosquatted with a zero) and runs from a temp folder — legit `svchost.exe` lives in `C:\Windows\System32`. Combined with repeated outbound beaconing, this is malware, not a false positive.
2. **Containment first move:** isolate `10.0.5.44` from the network using EDR quarantine (stops spread and exfiltration) — but **do not power it off**, because that destroys the volatile RAM you need for forensics.
3. **Evidence order = order of volatility:** capture RAM (`volatility`/memory dump) → network connections/state → then image the disk (`dd`) → collect logs. Hash every image (`sha256sum`) and start a chain-of-custody record immediately.
4. **Eradication & Recovery:** don't try to "clean" a compromised host — wipe it and rebuild from a golden image; reset the user's credentials; block the malicious IP/domain at the firewall; purge any related phishing email. Restore to the network only after it's rebuilt, then monitor closely.
5. **Validation:** re-scan the rebuilt host with EDR (expect zero detections), confirm no beaconing to the bad IP recurs over a monitoring window, and verify evidence integrity by re-hashing the disk image and confirming it matches the acquisition-time hash. Chain of custody must be unbroken.
6. **5 Whys RCA (example):** Files were compromised → *why?* malware ran → *why?* user launched a temp-folder executable → *why?* it arrived via phishing → *why?* the email bypassed filtering with no attachment sandboxing → **root cause:** missing email sandboxing + gaps in awareness training. Fix both, and add an EDR rule for executables launching from temp folders.

</details>

---

## 7. Pitfalls & Best Practices ⚠️

**Preparation & process:**
- ❌ Having a plan nobody has read or rehearsed. ✅ Test it with tabletops *and* simulations regularly.
- ❌ No defined roles — everyone assumes someone else is handling comms. ✅ Name an incident commander and a communications lead in advance.
- ❌ Using compromised systems (or their email) to coordinate the response. ✅ Use **out-of-band** communication channels.

**Containment & eradication:**
- ❌ Powering off a machine before capturing RAM — you destroy volatile evidence. ✅ Follow **order of volatility**.
- ❌ Containing too slowly and letting malware spread laterally. ✅ Isolate fast, then investigate.
- ❌ "Cleaning" malware in place and hoping. ✅ Wipe and rebuild from known-good images; patch the *root cause*.

**Forensics & legal:**
- ❌ Working on the *original* evidence. ✅ Work on a hashed forensic *copy*; protect the original (preservation, write-blockers).
- ❌ Sloppy chain of custody — one undocumented handoff can make evidence inadmissible. ✅ Log every access.
- ❌ Ignoring a legal hold and letting logs rotate away. ✅ Preserve relevant data the moment litigation is anticipated.

**Lessons learned:**
- ❌ A "blame the intern" review. ✅ Keep it **blameless** so people speak honestly; fix systems, not scapegoats.
- ❌ Writing a report nobody acts on. ✅ Turn RCA findings into concrete control changes that loop back into Preparation.

> ⚠️ **Warning:** Notifying regulators/customers is often a *legal requirement* with strict deadlines (e.g., breach-notification laws). Loop in legal and compliance early — don't let responders decide disclosure alone.

---

## 8. Key Terms 🔑

| Term | Definition |
|------|------------|
| **Incident** | An event that harms, or seriously threatens, the confidentiality, integrity, or availability of systems/data. |
| **CSIRT / IRT** | Computer Security Incident Response Team; the group that executes the IR plan. |
| **Preparation** | Phase 1: readiness work (plan, team, tools, training) done before any incident. |
| **Detection** | Phase 2: becoming aware that something is wrong. |
| **Analysis** | Phase 3: triaging and confirming an incident and its scope. |
| **Containment** | Phase 4: limiting the spread/damage (short-term and long-term). |
| **Eradication** | Phase 5: fully removing the threat and its cause. |
| **Recovery** | Phase 6: safely returning systems to normal operation. |
| **Lessons Learned** | Phase 7: blameless post-incident review that improves future readiness. |
| **Tabletop exercise** | A discussion-based, no-systems-touched IR rehearsal. |
| **Simulation** | A hands-on test injecting a realistic (safe) event to exercise real tools and reactions. |
| **RCA (Root Cause Analysis)** | Finding the underlying cause of an incident, not just the symptom. |
| **5 Whys** | An RCA technique of repeatedly asking "why?" to reach the origin. |
| **Threat hunting** | Proactively searching for hidden adversaries rather than waiting for alerts. |
| **MITRE ATT&CK** | A knowledge base of adversary tactics and techniques used to guide detection and hunting. |
| **Digital forensics** | Collecting, preserving, and analyzing digital evidence in a defensible way. |
| **Legal hold** | A formal directive to preserve potentially relevant data once litigation is anticipated. |
| **Chain of custody** | The documented, unbroken record of who handled evidence, when, and why. |
| **Acquisition** | Making a bit-for-bit forensic copy of evidence. |
| **Preservation** | Keeping the original evidence unaltered (write-blockers, hashing, secure storage). |
| **Order of volatility** | The rule to collect the most fleeting evidence (RAM) before the most durable (disk). |
| **E-discovery** | The legal process of identifying, collecting, and producing electronic data for legal matters. |
| **SIEM** | Security Information and Event Management; correlates logs for detection and analysis. |
| **EDR/XDR** | Endpoint (Extended) Detection and Response; detects endpoint threats and enables isolation. |

---

## 9. Summary & Takeaways ✅

- **IR is a 7-step lifecycle:** Preparation → Detection → Analysis → Containment → Eradication → Recovery → Lessons Learned — and it's a loop, feeding improvements back to the start.
- **Preparation wins incidents.** The plan, team, tools, and training must exist *before* the crisis.
- **Contain fast, but preserve evidence** — isolate the host, yet capture volatile memory before powering off (order of volatility).
- **Test the plan** with low-cost **tabletop exercises** and higher-fidelity **simulations**; both reveal different gaps.
- **RCA fixes causes, not symptoms;** the 5 Whys drives you to the real origin, and findings loop back into Preparation.
- **Threat hunting is proactive** — assume compromise and go looking, guided by threat intel and MITRE ATT&CK.
- **Forensics is procedural:** legal hold, acquisition of a hashed copy, unbroken chain of custody, preservation of originals, clear reporting, and e-discovery for legal matters.
- **Keep reviews blameless** so the whole program keeps improving.

**Further reading:** CompTIA SY0-701 Objective 4.8; NIST SP 800-61 (Computer Security Incident Handling Guide); NIST SP 800-86 (Guide to Integrating Forensic Techniques into Incident Response); MITRE ATT&CK framework; SANS Incident Handler's Handbook.

> 📝 **Exam tip:** Given a scenario, first identify **which IR phase** it describes, then pick the *phase-appropriate* action — e.g., "isolate the host" is **Containment**, "restore from backup" is **Recovery**, "wipe and patch" is **Eradication**.
