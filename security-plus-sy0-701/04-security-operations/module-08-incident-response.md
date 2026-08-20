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

Picture a fire in a building. Nobody argues over who to call. There's a plan. Alarms catch the smoke. People follow the marked exits. Firefighters put out the blaze. The mess gets cleaned up. Afterward, everyone asks two questions: *how did this start, and how do we stop it happening again?*

That whole planned response is **incident response** (IR). The only difference is that the "fire" is a security problem — malware, a data breach, a hijacked account, or a ransomware outbreak. The building is your network. The fire drill is a rehearsed playbook.

So what counts as a fire? An **incident** is any event that actually harms — or seriously threatens to harm — your systems or data.

> 🔑 **In simple terms:** an incident is real trouble. A single blocked login is just an *event*, like one smoke detector chirping. When events add up to real damage, you have an incident, and the response team springs into action.

> 🖼️ *Suggested image: a fire-drill evacuation map next to a network diagram, showing the same "detect → contain → recover → review" arrows over both.*

Here's the one idea to hold onto: **you plan the response before anything goes wrong.** You don't want to be figuring out who's allowed to unplug a server *while* attackers are stealing data. Good IR is mostly preparation — think 80% before, 20% during. When trouble hits, the team calmly runs a script it has practiced instead of panicking.

> 🔑 **Key idea:** IR is a repeatable *lifecycle* (a set of steps that runs the same way every time and then loops back to the start), not a one-off scramble. The same 7 steps run for every incident, and the last step feeds improvements back into the first. Each incident makes the organization a little stronger.

Why care? Because a breach is a matter of "when," not "if." The companies that survive one with their reputation intact aren't the ones that dodged every attack. They're the ones that detected fast, contained cleanly, and communicated honestly. That's what this module teaches.

---

## 2. Core Concepts 📚

### The Incident Response Lifecycle (the 7 steps)

> 📺 **Watch this topic —** [Incident Response (Professor Messer 4.8)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/incident-response-sy0-701/)

CompTIA teaches a **7-phase IR process**. Learn them in order — the exam loves to give you a scenario and ask "which phase is this?" Think of it as the life of a house fire, from the first wisp of smoke to the insurance review.

Here's each phase, what it's for, and an example:

| # | Phase | Plain-English goal | Example activity |
|---|-------|--------------------|------------------|
| 1 | **Preparation** | Get ready *before* anything happens | Write the IR plan, build the team, buy tools, run training |
| 2 | **Detection** | Notice something is wrong | SIEM alert fires, user reports a phishing email |
| 3 | **Analysis** | Confirm it's real and understand how big it is | Triage the alert, decide it's a true incident, assess impact |
| 4 | **Containment** | Stop the bleeding — limit the spread | Isolate the infected computer from the network |
| 5 | **Eradication** | Remove the threat entirely | Delete malware, fix the hole that let it in, reset passwords |
| 6 | **Recovery** | Return to normal, safely | Restore from clean backups, watch for the threat coming back |
| 7 | **Lessons Learned** | Improve so it doesn't recur | Review what happened, update the plan and defenses |

The one thing to remember: the first three phases are about *knowing* (get ready, spot it, understand it), the middle three are about *acting* (stop it, remove it, restore), and the last is about *learning*. And it loops — Lessons Learned pours straight back into Preparation.

> 📝 **Exam tip:** Older texts (like NIST SP 800-61) group these into **4 phases** — Preparation; Detection & Analysis; Containment, Eradication & Recovery; Post-Incident Activity. CompTIA SY0-701 expands them to **7** by splitting those combined phases apart. Know both framings and how they line up.

Now walk through each phase a little more slowly.

**Preparation** is everything you do in advance. Write the plan. Decide who does what (Who's in charge during an incident? Who talks to the press?). Stock a **jump kit** (a ready-to-go bag of forensic tools). Set up ways to talk that don't rely on the possibly-hacked network — this is called **out-of-band** communication (using a separate channel, like personal phones, so attackers can't listen in). Train people. This phase never really stops; you're always getting more ready.

**Detection** is how you first find out. It might come from a SIEM alert, an IDS/IPS, antivirus/EDR, odd patterns in the logs, threat intelligence, or — very often — a person reporting something weird.

**Analysis** (sometimes called *identification*) is triage (sorting to decide what's urgent). Is this a false alarm or a real incident? Which systems are hit? How bad is it? You classify and rank it here so the response fits the problem. A house fire and a burnt slice of toast get very different reactions.

**Containment** stops the damage from spreading. It comes in two flavors:
- **Short-term containment** is the quick isolation — pull the network cable, block an IP address.
- **Long-term containment** is a temporary patch that keeps the business running while you plan the full cleanup.

**Eradication** removes the root of the problem. Wipe the malware. Patch the flaw that got exploited. Disable hacked accounts. Rebuild systems from a clean image.

**Recovery** carefully puts systems back into service, checks they're clean, and watches closely in case the attacker returns.

**Lessons Learned** is the look-back. It's a **blameless** review (no finger-pointing) that answers: *what happened, how well did we respond, and what do we change?* Its output loops back into Preparation.

This whole picture — the 7 phases plus the supporting practices around them — fits together like this:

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

Plans are worthless if nobody knows them. A fire-escape map means nothing if no one has walked the route. **IR training** makes sure responders know their roles, their tools, and their playbooks. It ranges from onboarding new team members, to specialized courses (forensics, malware analysis), all the way to company-wide **security awareness training** so ordinary employees can *report* incidents quickly. That human report is often the fastest way an incident gets caught.

### Testing

> 📺 **Watch this topic —** [Incident Planning (Professor Messer 4.8)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/incident-planning-sy0-701/)

You test the plan *before* a real incident, because a plan that's never rehearsed always has hidden gaps. This table shows the two main ways to test it:

| Method | What it is | Disruption | Realism |
|--------|-----------|-----------|---------|
| **Tabletop exercise** | Talk-through only; the team walks a made-up scenario "on paper" around a table | Very low | Moderate — no real systems touched |
| **Simulation** | Hands-on; a real (but safe) event is set off — e.g. a fake phishing campaign or a red-team drill | Higher | High — tests real reactions and tools |

The trade-off is realism versus cost and risk. A **tabletop** is a fire drill you talk through in a meeting room. A **simulation** is a fire drill where the alarm actually goes off.

> 💡 **Tip:** A tabletop is cheap, safe, and great for checking roles and communication. A simulation (a full hands-on drill) costs more but shows whether the tools and the team's muscle memory really work under pressure. Mature programs use both.

### Root Cause Analysis (RCA)

**RCA** is the disciplined hunt for the *underlying* reason an incident happened — not just what you saw on the surface.

> 🔑 **In simple terms:** don't just mop the floor, find the leaking pipe. If ransomware got in, the symptom is "encrypted files." The root cause might be "an unpatched VPN box." Fix only the symptom and it comes back. Fix the root cause and it's gone.

Common techniques include the **5 Whys** (keep asking "why?" until you reach the origin) and fishbone/Ishikawa diagrams (a chart that fans out possible causes). RCA usually happens during Lessons Learned.

### Threat Hunting

**Threat hunting** is *proactive* — you go looking for trouble instead of waiting for it. Normal detection is *reactive*: you wait for an alert. Hunters instead assume an attacker may already be inside and go searching. They form a hunch — "if an attacker were here, I'd see X" — then dig through logs and endpoints to prove or disprove it.

Hunting leans on **threat intelligence** (up-to-date info on how attackers operate) and frameworks like **MITRE ATT&CK** to know which attacker behaviors to look for. Think of a night guard walking the halls instead of waiting for an alarm. A good hunt often *feeds* detection: what you find becomes a new automatic alert rule.

### Digital Forensics

> 📺 **Watch this topic —** [Digital Forensics (Professor Messer 4.8)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/digital-forensics-sy0-701/)

**Digital forensics** is the careful collection, preservation, and analysis of digital evidence so it stays trustworthy — possibly for a court of law. Because evidence can be challenged, forensics is strictly procedural. Treat every incident like a crime scene: don't touch anything without writing down what you did.

Here are the key concepts:

| Concept | Meaning |
|---------|---------|
| **Legal hold** | A formal order to *preserve* all relevant data (stop deleting or overwriting it) once a lawsuit looks likely |
| **Chain of custody** | A written, unbroken log of who handled the evidence, when, and why — proves it wasn't tampered with |
| **Acquisition** | Making a forensic *copy* of the evidence (a bit-for-bit image), following **order of volatility** |
| **Preservation** | Keeping the original evidence unchanged (write-blockers, secure storage, hashing) |
| **Reporting** | Writing up findings, methods, and conclusions clearly and defensibly |
| **E-discovery** | The legal process of finding, collecting, and handing over electronic data for a lawsuit or investigation |

The thread running through all six: **prove nothing changed.** Every hash, signature, and logged handoff exists so a lawyer can't argue the evidence was tampered with.

> 🔑 **In simple terms: order of volatility** means collect the evidence that disappears fastest *first*. The order is: CPU registers/cache → RAM (memory) → network state → disk → logs/archives → physical backups. RAM vanishes the instant you cut power, so you copy it *before* pulling the plug.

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

Read the diagram left to right: most fleeting on the left (red), most durable on the right (blue). Collect in that order.

---

## 3. How It Works (Step by Step) ⚙️

Let's walk a real flow: a user clicks a phishing link and their computer gets infected.

1. **Preparation** (already done): the org has an IR plan, a trained CSIRT (the response team), EDR on every computer, and out-of-band Slack/phone contacts.
2. **Detection**: the EDR flags a suspicious program launching from the browser, and a SIEM alert fires. The user *also* emails the help desk saying their machine is "acting weird."
3. **Analysis**: an analyst triages the alert, confirms it's real malware (not a false alarm), finds the affected machine, and rates it *high severity* because it's phoning home to an external IP. The incident is declared.
4. **Containment**: the analyst isolates the machine using EDR (network-quarantines it) so the malware can't spread or steal data — but leaves it *powered on* to preserve the RAM for forensics.
5. **Eradication**: the RAM is copied for forensics, then the machine is wiped and rebuilt from a clean "golden image"; the malicious sender is blocked; the phishing email is deleted from all mailboxes.
6. **Recovery**: the rebuilt machine goes back on the network, the user's password is reset, and monitoring is tightened for 30 days to catch any reinfection.
7. **Lessons Learned**: a blameless review runs RCA (root cause: no email-attachment sandboxing + gaps in awareness training), updates the plan, and adds a new detection rule. That improvement flows back into Preparation.

Here's that same lifecycle as a diagram. Notice the two loops.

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

The first loop is the important one: **Lessons Learned feeds back into Preparation**, so the program gets better after every incident. The second loop is a safety valve: if Analysis decides it was a **false positive** (a false alarm), you drop back to normal monitoring instead of escalating.

To see how the phases play out as a *back-and-forth* between the attacker and the defenders, here's the same phishing incident over time:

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

The timing becomes obvious: the attacker moves first, detection is the moment the defenders catch up, and everything after containment is the defenders taking back control.

---

## 4. Real-World Examples 🌍

**Ransomware at a hospital (realistic composite).** A nurse opens a malicious invoice attachment. Within minutes, files start encrypting. *Detection*: EDR and file-integrity monitoring alert. *Analysis*: confirmed ransomware, spreading via SMB (a file-sharing protocol). *Containment*: the affected network segment (VLAN) is cut off from the rest, and backups are taken offline so they can't be encrypted too. *Eradication*: infected machines are wiped. *Recovery*: systems restored from the offline backups — exactly why offline, tested backups matter. *Lessons Learned*: RCA finds that macros weren't disabled and awareness training was stale. Both get fixed.

**The Equifax breach (2017).** Attackers exploited an unpatched Apache Struts vulnerability, exposing roughly 147 million people's data. The failures were mostly in **Preparation** (patch management) and **Detection** (an expired certificate blinded a monitoring device for months, delaying discovery). It's a textbook case of how weak early phases make later phases much harder — and how RCA points to systemic fixes (patch governance, monitoring hygiene) instead of blaming one engineer.

**Insider data theft with forensics.** An employee is suspected of copying customer lists before resigning. Legal issues a **legal hold**. Forensics **acquires** a bit-for-bit image of the laptop with a write-blocker, hashes it to prove integrity, keeps a **chain of custody** form for every handoff, and writes a **report** for HR/legal. Because the procedure was airtight, the evidence holds up.

> 💡 **Tip:** Notice how the same phases show up in every story, just with different details. That's the whole point of a lifecycle — one mental model fits ransomware, breaches, and insider theft alike.

---

## 5. Tools of the Trade 🧰

> ⚠️ **Scope note:** Every command below is for **authorized responders on systems you own or are permitted to investigate** — in a lab, or under an approved IR engagement only.

**SIEM (e.g., Splunk, Elastic, Microsoft Sentinel)** — gathers and connects logs to help you *detect* and *analyze*. Think of it as the building's central alarm panel: every sensor reports here. Example Splunk search to spot a machine "phoning home" (beaconing):
```spl
index=firewall dest_ip=203.0.113.10 | stats count by src_ip _time
| where count > 100
```
This finds internal machines talking to a known-bad IP more than 100 times — a sign of beaconing.

**EDR/XDR (e.g., CrowdStrike, Microsoft Defender for Endpoint)** — spots bad behavior on individual computers and lets you *isolate* one from the network with a single click, for containment. It's the button that "quarantines" a machine without turning it off.

**Memory capture — Volatility + a capture tool.** Analyze a copy of RAM, respecting order of volatility (grab memory *before* powering down):
```bash
# Identify the OS profile of a captured memory image, then list running processes
volatility -f memory.raw imageinfo
volatility -f memory.raw --profile=Win10x64 pslist
```
`pslist` reveals the programs that were running in memory — including malware that never wrote itself to disk.

**Disk imaging — `dd` with a write-blocker.** Make a bit-for-bit forensic copy and hash it to prove it's identical:
```bash
# Bit-for-bit image of a source disk to an image file
sudo dd if=/dev/sda of=/evidence/case42.img bs=4M conv=noerror,sync
# Hash both original and copy — they MUST match to prove nothing changed
sha256sum /dev/sda /evidence/case42.img
```
Matching hashes mean the copy is faithful and the evidence will hold up.

**Threat-hunting frameworks and standards:**
- **MITRE ATT&CK** — a big library of real attacker tactics and techniques; hunters use it to form their hunches.
- **NIST SP 800-61** — the *Computer Security Incident Handling Guide*, the go-to IR reference.
- **NIST SP 800-86** — the guide to folding forensics into IR.
- **Playbooks / SOAR** — written (and sometimes automated) step-by-step response procedures. SOAR = Security Orchestration, Automation, and Response.

---

## 6. Hands-On / Practice 🧪

> **Level 2 — advanced.** Chain the phases together and adapt. Do this only in a lab you own (e.g., an isolated VM). **Safety:** never run live malware outside an isolated, snapshot-protected virtual network.

**Scenario:** You're the on-call analyst. Your SIEM fires: an internal host `10.0.5.44` keeps making outbound connections to an unfamiliar IP, and EDR flags a process `svch0st.exe` (note the zero) running from a user's temp folder.

Work the incident end to end. For each step, decide your action *and* your reason:

1. **Analysis** — Is this a true incident? What tips you off?
2. **Containment** — What do you do first, and what must you *not* do yet?
3. **Evidence** — In what order do you collect evidence, and why?
4. **Eradication & Recovery** — How do you clean and safely restore the host?
5. **Validation (required check)** — How do you *prove* the host is clean and the evidence is intact?
6. **Lessons Learned** — Run a 5 Whys RCA down to the root cause.

<details>
<summary>Solutions</summary>

1. **True incident.** `svch0st.exe` is pretending to be the real Windows `svchost.exe` (swapped an "o" for a zero) and runs from a temp folder — the real `svchost.exe` lives in `C:\Windows\System32`. Combined with repeated outbound beaconing, this is malware, not a false alarm.
2. **Containment first move:** isolate `10.0.5.44` from the network using EDR quarantine (stops spread and data theft) — but **do not power it off**, because that destroys the RAM you need for forensics.
3. **Evidence order = order of volatility:** capture RAM (`volatility`/memory dump) → network connections/state → then image the disk (`dd`) → collect logs. Hash every image (`sha256sum`) and start a chain-of-custody record right away.
4. **Eradication & Recovery:** don't try to "clean" a compromised host — wipe it and rebuild from a golden image; reset the user's password; block the malicious IP/domain at the firewall; delete any related phishing email. Only put it back on the network after the rebuild, then monitor it closely.
5. **Validation:** re-scan the rebuilt host with EDR (expect zero detections), confirm no beaconing to the bad IP comes back over a monitoring window, and check evidence integrity by re-hashing the disk image and confirming it matches the hash you took at acquisition time. Chain of custody must be unbroken.
6. **5 Whys RCA (example):** Files were compromised → *why?* malware ran → *why?* user launched a temp-folder executable → *why?* it arrived via phishing → *why?* the email slipped past filtering with no attachment sandboxing → **root cause:** missing email sandboxing + gaps in awareness training. Fix both, and add an EDR rule for executables launching from temp folders.

</details>

---

## 7. Pitfalls & Best Practices ⚠️

**Preparation & process:**
- ❌ Having a plan nobody has read or rehearsed. ✅ Test it with tabletops *and* simulations regularly.
- ❌ No defined roles — everyone assumes someone else is handling communications. ✅ Name an incident commander and a communications lead in advance.
- ❌ Using compromised systems (or their email) to coordinate the response. ✅ Use **out-of-band** channels.

**Containment & eradication:**
- ❌ Powering off a machine before capturing RAM — you destroy volatile evidence. ✅ Follow **order of volatility**.
- ❌ Containing too slowly and letting malware spread. ✅ Isolate fast, then investigate.
- ❌ "Cleaning" malware in place and hoping. ✅ Wipe and rebuild from a known-good image; patch the *root cause*.

**Forensics & legal:**
- ❌ Working on the *original* evidence. ✅ Work on a hashed *copy*; protect the original (preservation, write-blockers).
- ❌ Sloppy chain of custody — one undocumented handoff can make evidence useless in court. ✅ Log every access.
- ❌ Ignoring a legal hold and letting logs rotate away. ✅ Preserve relevant data the moment a lawsuit looks likely.

**Lessons learned:**
- ❌ A "blame the intern" review. ✅ Keep it **blameless** so people speak honestly; fix systems, not scapegoats.
- ❌ Writing a report nobody acts on. ✅ Turn RCA findings into concrete changes that loop back into Preparation.

> ⚠️ **Warning:** Telling regulators/customers about a breach is often a *legal requirement* with strict deadlines (e.g., breach-notification laws). Loop in legal and compliance early — don't let responders decide disclosure on their own.

---

## 8. Key Terms 🔑

These are the must-know terms for this module:

| Term | Definition |
|------|------------|
| **Incident** | An event that harms, or seriously threatens, the confidentiality, integrity, or availability of systems/data. |
| **CSIRT / IRT** | Computer Security Incident Response Team; the group that carries out the IR plan. |
| **Preparation** | Phase 1: readiness work (plan, team, tools, training) done before any incident. |
| **Detection** | Phase 2: becoming aware that something is wrong. |
| **Analysis** | Phase 3: triaging and confirming an incident and its scope. |
| **Containment** | Phase 4: limiting the spread/damage (short-term and long-term). |
| **Eradication** | Phase 5: fully removing the threat and its cause. |
| **Recovery** | Phase 6: safely returning systems to normal operation. |
| **Lessons Learned** | Phase 7: blameless post-incident review that improves future readiness. |
| **Tabletop exercise** | A talk-through, no-systems-touched IR rehearsal. |
| **Simulation** | A hands-on test using a realistic (safe) event to exercise real tools and reactions. |
| **RCA (Root Cause Analysis)** | Finding the underlying cause of an incident, not just the symptom. |
| **5 Whys** | An RCA technique of repeatedly asking "why?" to reach the origin. |
| **Threat hunting** | Proactively searching for hidden attackers rather than waiting for alerts. |
| **MITRE ATT&CK** | A library of attacker tactics and techniques used to guide detection and hunting. |
| **Digital forensics** | Collecting, preserving, and analyzing digital evidence in a defensible way. |
| **Legal hold** | A formal order to preserve possibly relevant data once a lawsuit looks likely. |
| **Chain of custody** | The written, unbroken record of who handled evidence, when, and why. |
| **Acquisition** | Making a bit-for-bit forensic copy of evidence. |
| **Preservation** | Keeping the original evidence unchanged (write-blockers, hashing, secure storage). |
| **Order of volatility** | The rule to collect the most fleeting evidence (RAM) before the most durable (disk). |
| **E-discovery** | The legal process of finding, collecting, and producing electronic data for legal matters. |
| **SIEM** | Security Information and Event Management; connects logs for detection and analysis. |
| **EDR/XDR** | Endpoint (Extended) Detection and Response; spots endpoint threats and enables isolation. |

---

## 9. Summary & Takeaways ✅

- **IR is a 7-step lifecycle:** Preparation → Detection → Analysis → Containment → Eradication → Recovery → Lessons Learned — and it's a loop, feeding improvements back to the start.
- **Preparation wins incidents.** The plan, team, tools, and training must exist *before* the crisis.
- **Contain fast, but preserve evidence** — isolate the host, yet copy the volatile memory before powering off (order of volatility).
- **Test the plan** with cheap **tabletop exercises** and higher-fidelity **simulations**; each reveals different gaps.
- **RCA fixes causes, not symptoms;** the 5 Whys drives you to the real origin, and findings loop back into Preparation.
- **Threat hunting is proactive** — assume compromise and go looking, guided by threat intel and MITRE ATT&CK.
- **Forensics is procedural:** legal hold, acquisition of a hashed copy, unbroken chain of custody, preservation of originals, clear reporting, and e-discovery for legal matters.
- **Keep reviews blameless** so the whole program keeps improving.

**Further reading:** CompTIA SY0-701 Objective 4.8; NIST SP 800-61 (Computer Security Incident Handling Guide); NIST SP 800-86 (Guide to Integrating Forensic Techniques into Incident Response); MITRE ATT&CK framework; SANS Incident Handler's Handbook.

> 📝 **Exam tip:** Given a scenario, first work out **which IR phase** it describes, then pick the *phase-appropriate* action — e.g., "isolate the host" is **Containment**, "restore from backup" is **Recovery**, "wipe and patch" is **Eradication**.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What are the 7 phases of the CompTIA IR lifecycle, in order?

- A. Detection, Preparation, Analysis, Recovery, Containment, Eradication, Review
- B. Preparation, Detection, Analysis, Containment, Eradication, Recovery, Lessons Learned
- C. Preparation, Containment, Detection, Eradication, Analysis, Recovery, Lessons Learned
- D. Analysis, Detection, Preparation, Containment, Recovery, Eradication, Lessons Learned

<details><summary>Answer</summary>

**B.** The order is Preparation → Detection → Analysis → Containment → Eradication → Recovery → Lessons Learned.

</details>

**Q2.** What is a "jump kit"?

- A. A backup power supply for servers
- B. A ready-to-go bag of forensic tools prepared in advance
- C. A cloud storage bucket for logs
- D. A list of on-call phone numbers

<details><summary>Answer</summary>

**B.** A jump kit is a ready-to-go set of forensic tools stocked during Preparation.

</details>

**Q3.** What does "out-of-band" communication mean during IR?

- A. Communicating only by email
- B. Using a separate channel (like personal phones) so attackers on the network can't listen in
- C. Encrypting all internal chat
- D. Shutting down all communications

<details><summary>Answer</summary>

**B.** Out-of-band uses a channel independent of the possibly-hacked network.

</details>

**Q4.** What is the order of volatility, from most to least fleeting?

- A. Disk → RAM → CPU registers → logs → backups
- B. CPU registers/cache → RAM → network state → disk → logs/archives → physical backups
- C. Logs → RAM → disk → network state → backups
- D. Physical backups → disk → RAM → CPU cache

<details><summary>Answer</summary>

**B.** Collect the most fleeting first: registers/cache → RAM → network state → disk → logs → physical backups.

</details>

**Q5.** What is chain of custody?

- A. A backup rotation schedule
- B. A written, unbroken log of who handled evidence, when, and why
- C. The order in which systems are recovered
- D. A list of approved forensic tools

<details><summary>Answer</summary>

**B.** Chain of custody documents every handoff to prove evidence wasn't tampered with.

</details>

### 🟡 Medium

**Q6.** How do the older NIST SP 800-61 4 phases map to CompTIA's 7?

- A. They are unrelated frameworks
- B. NIST's combined phases (Detection & Analysis; Containment, Eradication & Recovery) are split apart into 7 by CompTIA
- C. CompTIA merges NIST's phases into fewer steps
- D. NIST has 7 and CompTIA has 4

<details><summary>Answer</summary>

**B.** SY0-701 expands NIST's 4 combined phases into 7 by splitting the grouped ones.

</details>

**Q7.** What is the difference between short-term and long-term containment?

- A. Short-term rebuilds systems; long-term isolates them
- B. Short-term is quick isolation (pull the cable, block an IP); long-term is a temporary patch that keeps the business running during cleanup
- C. They are the same thing
- D. Long-term happens before short-term

<details><summary>Answer</summary>

**B.** Short-term is immediate isolation; long-term is a stopgap fix that sustains operations while planning full cleanup.

</details>

**Q8.** Why is a Lessons Learned review kept "blameless"?

- A. So the report can be skipped
- B. So people speak honestly and the fix targets systems, not scapegoats
- C. Because regulations forbid naming individuals
- D. To make it faster

<details><summary>Answer</summary>

**B.** Blameless reviews encourage honest input and drive systemic fixes rather than finger-pointing.

</details>

**Q9.** How does threat hunting differ from normal detection?

- A. Hunting waits for alerts; detection goes looking
- B. Hunting is proactive — it assumes an attacker may already be inside and searches; detection is reactive, waiting for an alert
- C. They are identical
- D. Hunting only uses dashboards

<details><summary>Answer</summary>

**B.** Threat hunting proactively searches (guided by threat intel and MITRE ATT&CK); detection reacts to alerts.

</details>

**Q10.** Why does the module contrast a tabletop exercise with a simulation?

- A. Tabletops touch real systems; simulations are talk-only
- B. A tabletop is a low-disruption talk-through; a simulation is a hands-on drill that tests real tools and muscle memory
- C. Only simulations check communication roles
- D. Tabletops are more realistic than simulations

<details><summary>Answer</summary>

**B.** Tabletop = cheap talk-through of a scenario; simulation = higher-fidelity hands-on drill. Mature programs use both.

</details>

### 🔴 Difficult

**Q11.** During containment of an infected laptop, why does the module say to network-quarantine it but leave it powered on?

- A. To let the malware finish so it can be studied
- B. To preserve the volatile RAM for forensics before it's lost at power-off (order of volatility)
- C. Because EDR can't isolate a powered-off machine
- D. To keep the user working

<details><summary>Answer</summary>

**B.** Powering off destroys RAM; you image memory first, so the host stays on while isolated.

</details>

**Q12.** In the Equifax breach (2017), which IR phases does the module say failed, and what does RCA point to?

- A. Recovery and Lessons Learned; blame one engineer
- B. Preparation (patch management) and Detection (an expired certificate blinded monitoring); RCA points to systemic fixes like patch governance and monitoring hygiene
- C. Containment and Eradication; the fix was faster backups
- D. Analysis only; the fix was more staff

<details><summary>Answer</summary>

**B.** Weak Preparation (unpatched Struts) and Detection (expired cert) failed; RCA drives systemic fixes, not scapegoating.

</details>

**Q13.** You find `svch0st.exe` (with a zero) running from a temp folder and beaconing out. What is your first containment move and what must you NOT do?

- A. Power off immediately to stop the malware
- B. Delete the file and clean the host in place
- C. Isolate the host via EDR quarantine, but do NOT power it off (preserve RAM)
- D. Reset the user's password and leave the host online

<details><summary>Answer</summary>

**C.** Isolate to stop spread/exfil, but keep it powered so RAM can be captured for forensics.

</details>

**Q14.** For an insider suspected of stealing customer lists, what sequence keeps the evidence defensible?

- A. Image the disk, then issue a legal hold afterward
- B. Legal hold → acquire a bit-for-bit image with a write-blocker → hash it → maintain chain of custody → report
- C. Analyze the original disk directly, then hash it
- D. Delete non-relevant files first to reduce data volume

<details><summary>Answer</summary>

**B.** Preserve first (legal hold), image a hashed copy with a write-blocker, log chain of custody, and report — never work the original.

</details>

**Q15.** A validation step after recovery should confirm what two things, per the lab solution?

- A. That the user is happy and the ticket is closed
- B. That the rebuilt host shows zero EDR detections and no beaconing returns, AND that the disk image re-hash still matches the acquisition hash with unbroken chain of custody
- C. That backups are offline and macros are disabled
- D. That the firewall blocked the IP and the report was emailed

<details><summary>Answer</summary>

**B.** Validation proves the host is clean (no detections/beaconing) and the evidence is intact (matching hashes, unbroken custody).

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
