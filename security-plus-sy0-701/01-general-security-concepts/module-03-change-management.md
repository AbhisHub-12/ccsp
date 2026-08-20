# Change Management & Its Impact on Security 🔧

> **What you'll learn:** how organizations plan, approve, test, and safely roll out changes to IT systems — and why disciplined change management is a core security control.
> **Prerequisites:** the earlier modules; basic computer literacy.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| General Security Concepts (Domain 1.0) | 1.3 | Module 03 — Change Management & Its Impact on Security | Foundation |

---

> 📺 **Watch — Professor Messer's free SY0-701 videos for objective 1.3** [![Watch on YouTube](https://img.shields.io/badge/%E2%96%B6_Watch_on_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/change-management-sy0-701/)
>
> - [Change Management — 1.3](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/change-management-sy0-701/)
> - [Technical Change Management — 1.3](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/technical-change-management-sy0-701/)

---

## 1. In Plain English 🗣️

Picture a house shared by five roommates. One afternoon you decide to rewire the electrical panel — alone, without telling anyone. The lights die during a video call. A wire sparks. And now nobody knows what you changed or how to undo it.

Now picture the calm version. You write down what you want to change. You get everyone to agree. You test it on one outlet first. You do the work while nobody's home. And you keep the old parts nearby, just in case you need to put things back.

That second, careful approach is **change management**.

In IT, a "change" is any tweak to systems, software, settings, or infrastructure. Patching a server. Opening a firewall port. Upgrading a database. Even restarting a service counts. Each one can close a security hole — or accidentally open a new one. A rushed firewall rule can expose your whole network to the internet. A "quick" update can knock a critical app offline.

> 🔑 **In simple terms:** Change management is a written game plan for making changes — propose it, review it, approve it, test it, do it, and write down what happened — so nothing surprises you and you can always undo it.

Why should a security beginner care? Because most real-world breaches and outages don't come from clever hackers. They come from **changes nobody managed** — a bad setting, a skipped test, a patch that broke something, a change nobody wrote down. Change management is one of the least flashy, yet most protective, controls in all of security.

> 🖼️ *Suggested image: split "before/after" illustration — a panicked person yanking wires in the dark vs. a calm person following a written checklist with a helper standing by.*

---

## 2. Core Concepts 📚

Change management has two halves.

- The **business/process** side is about **people and permission** — who decides, and how.
- The **technical** side is about **machines and side effects** — what actually shifts or breaks when you flip the switch.

Sitting under both is the **glue**: documentation and version control, which keep an honest record of everything.

The mind map below is the whole module at a glance. Skim it now, then read the details underneath.

```mermaid
mindmap
  root((Change<br/>Management))
    Business / Process
      Approval process
      Ownership
      Stakeholders
      Impact analysis
      Test results
      Backout plan
      Maintenance window
      SOP
    Technical implications
      Allow / deny list
      Restricted activities
      Downtime
      Service restart
      Application restart
      Legacy applications
      Dependencies
    Glue
      Documentation
      Version control
```

### The business / process side

**Approval process.**

> 📺 **Watch this topic —** [Change Management (Professor Messer 1.3)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/change-management-sy0-701/)

Before any change happens, someone with authority must say "yes." The approval process decides who reviews a proposed change and grants that permission.

> 🔑 **In simple terms:** It's the bouncer at a nightclub door — nobody gets in without a nod.

Many organizations send changes through a **CAB (Change Advisory Board)** — a group that meets to weigh the risk and approve or reject each request. Approval stops any one person from quietly changing the live system on their own.

> 📝 **Exam tip:** The formal request that kicks off the whole process is an **RFC (Request for Change)**. Approval is a security *control*, not just paperwork.

**Ownership.** Every change needs a clear owner — the person or team responsible for it from start to finish. Ownership answers "who's on the hook if this goes wrong, and who sees it through?" Without a named owner, changes stall, get half-finished, or leave nobody to clean up. The owner of the affected system must also sign off, because they know the business impact.

**Stakeholders.** These are everyone affected by or interested in the change: system owners, the security team, end users, management, and sometimes customers or vendors. Spotting them early means the right people get consulted, warned about downtime, and given a chance to object before it's too late.

**Impact analysis.** This asks one question: "If we make this change, what could it affect — and what happens if it breaks?" It weighs the benefit against the risk, maps which systems and users get touched, and estimates the **blast radius** (how far the damage could spread). A good impact analysis catches hidden **dependencies** (explained below) before they cause an outage.

**Test results.** Changes should be tried out in a non-production environment first — a **staging** or **sandbox** system (a safe copy that mirrors the real thing) — before going live. Test results are the recorded proof that the change works and breaks nothing. Approvers use them to make an informed go / no-go call.

**Backout plan.** Also called a rollback plan. It's the pre-written recipe for undoing a change if it fails — restoring the old settings, reverting to the previous software version, or recovering from backup. Every change gets one *before* the work starts.

> ⚠️ **Warning:** "We'll figure out how to undo it if it breaks" is not a backout plan. The plan must be written down and proven to work in advance, ideally during testing.

**Maintenance window.** A scheduled, agreed-on block of time — usually during quiet hours, like 2 AM Sunday — when changes are allowed. It squeezes any disruption into a predictable slot, so users are warned, staff are on hand, and nothing unrelated gets disturbed.

**SOP (Standard Operating Procedure).** A written, step-by-step instruction for doing a repeated task the same correct way every time. SOPs make changes repeatable and cut down human error — anyone who follows the SOP gets the same safe result.

### The technical side

Now the **technical implications** — the concrete effects a change has on live, running systems.

**Allow list / deny list.**

> 📺 **Watch this topic —** [Technical Change Management (Professor Messer 1.3)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/technical-change-management-sy0-701/)

An **allow list** (older name: "whitelist") permits only the items you've explicitly approved — apps, IPs, domains — and blocks everything else. That's a **default-deny** stance (blocked unless you say otherwise). A **deny list** (older name: "blacklist") blocks specific known-bad items and permits everything else — a **default-allow** stance. A change might add or remove entries in either list, and getting it wrong can lock out real users or let attackers in.

Here's the trade-off side by side:

| Approach | Default behavior | Security posture | Risk if misconfigured |
|----------|------------------|------------------|-----------------------|
| Allow list | Block everything not listed | More secure (default-deny) | Locks out legitimate access |
| Deny list | Allow everything not listed | Less secure (default-allow) | Misses unknown threats |

> 🔑 **In simple terms:** An allow list is the guest list at a private party — only named people get in. A deny list is the "banned" list at a public bar — everyone's welcome except the troublemakers you already know about.

**Restricted activities.** A change should be *scoped* — whoever does the work only does what the approved change allows, nothing more. Restricted activities are the boundary lines: don't touch systems outside the change, and don't sneak in undocumented "while I'm in here" tweaks. Staying in scope keeps the impact analysis and the backout plan valid.

**Downtime.** Any stretch of time a system or service is unavailable to users. Some changes need planned downtime; the goal is to keep it short and schedule it inside the maintenance window. *Unexpected* downtime is a warning sign that a change went wrong.

**Service restart & application restart.** Many changes only kick in after a **service restart** (restarting a background system process, like the web-server service) or an **application restart** (relaunching the app itself). Both cause a short interruption, so both must be planned. A config edit that isn't followed by the right restart often silently does nothing — a classic beginner mistake.

**Legacy applications.** Old systems that are still in use but no longer well supported — hard to patch, and often leaning on outdated parts. They make change management harder because they can break in unpredictable ways, resist testing, or have no vendor help for rollback. They need extra caution and stronger backout plans.

**Dependencies.** A dependency is when one thing relies on another. A web app depends on a database, which depends on a network share, which depends on a specific library version. Change one link and you can break everything that leans on it. Mapping dependencies is the heart of impact analysis — and it's exactly where "harmless-looking" changes trigger surprise outages.

### The glue

**Documentation.** The written record of the change: what changed, why, by whom, when, plus the approval, test results, and outcome. Keeping diagrams, config records, and asset inventories up to date keeps the organization's knowledge accurate. Undocumented changes cause **configuration drift** — where reality no longer matches the records, which is a real security and troubleshooting headache.

**Version control.** A system (like Git) that tracks every change to files — code, scripts, and more and more, infrastructure settings — over time. It records who changed what, when, and why, and lets you jump back to any earlier version. For security, version control is two things at once: a **built-in backout mechanism** and an **audit trail** (a tamper-evident history of who did what).

---

## 3. How It Works (Step by Step) ⚙️

A well-managed change follows the same journey every time. Read the numbered steps, then trace the same path in the flowchart below.

1. **Request** — Someone submits an RFC describing what they want to change and why. This assigns an initial **owner**.
2. **Impact analysis & review** — Stakeholders assess the risk, map dependencies, and estimate downtime. The change is written up with a **backout plan** and a proposed **maintenance window**.
3. **Approval** — The CAB or an authorized approver reviews the analysis and test plan, then approves or rejects. No approval, no change.
4. **Test** — The change runs in a staging environment. **Test results** are recorded. If tests fail, it goes back for rework.
5. **Implement** — During the maintenance window, the owner does the change by following the **SOP**, staying inside the **restricted activities / scope**. Service or application restarts happen here.
6. **Validate** — Confirm the system works as intended and no dependencies broke. Watch for errors.
7. **Backout (only if needed)** — If validation fails, run the backout plan to restore the previous state, then investigate.
8. **Document & close** — Record what happened, update diagrams and inventories, and commit config changes to version control.

```mermaid
flowchart TD
    A["Change Request (RFC)"] --> B["Impact Analysis & Review"]
    B --> C{"Approval?"}
    C -->|Rejected| A
    C -->|Approved| D["Test in Staging"]
    D --> E{"Tests Pass?"}
    E -->|No| B
    E -->|Yes| F["Implement in Maintenance Window"]
    F --> G["Validate in Production"]
    G --> H{"Working correctly?"}
    H -->|Yes| I["Document & Version Control"]
    H -->|No| J["Execute Backout Plan"]
    J --> B
    I --> K(["Change Closed"])
```

Notice the two loops. A rejected request or a failed test bounces back to review — it never sneaks forward. And if production validation fails, the backout plan pulls you cleanly back to a known-good state instead of leaving you stranded.

The timeline view makes the "when" easier to picture:

```mermaid
timeline
    title Life of one change
    Before  : Request (RFC) : Impact analysis : Approval
    Prep    : Test in staging : Write backout plan : Book maintenance window
    Window  : Implement per SOP : Restart service/app : Validate
    After   : Document : Commit to version control : Close (or back out)
```

---

## 4. Real-World Examples 🌍

**Example 1 — The CrowdStrike outage (July 2024).** A security vendor pushed a broken configuration update to millions of Windows machines worldwide. It wasn't rolled out gradually, and it clashed badly with the operating system — crashing computers into "blue screens" everywhere. Flights were grounded, hospitals stalled, banks went down. It's a textbook lesson in why changes need **staged rollout, testing, and a fast backout plan**. A phased deployment would have caught the problem on a small group before it hit everyone.

**Example 2 — The friendly firewall change.** An admin opens a firewall port at 3 PM to "quickly" let a partner connect, skipping approval and impact analysis. The rule turns out broader than intended and exposes an internal database to the internet. Nobody wrote it down, so when the security team spots suspicious traffic days later, nobody knows who made the change or why — and there's no clean way to undo it. Proper change management (approval, a scoped rule, documentation) would have prevented both the exposure and the confusion.

**Example 3 — The forgotten restart.** A team edits a web server's TLS setting to switch off a weak protocol — but forgets the **service restart** step. The config file looks correct, yet the running server keeps using the old, insecure setting for weeks. A false sense of security, caught only when an auditor tests the live port.

> 💡 **Tip:** These three map to three failures — *no staged rollout* (CrowdStrike), *no approval or documentation* (firewall), and *no restart or validation* (TLS). Each is a single missing step from the Section 3 flowchart.

---

## 5. Tools of the Trade 🧰

Change management is mostly process, so the "tools" are frameworks, ticketing systems, and version-control commands.

**ITIL** — the most widely referenced IT service management framework. It defines the change-management vocabulary (RFC, CAB) that shows up on the exam.

**Ticketing / change systems (ServiceNow, Jira)** — where RFCs get submitted, approvals get recorded, and the audit trail lives. A change ticket looks something like this:

```text
Change ID:        CHG-002391
Owner:            Priya Rao (Platform Team)
Description:      Disable TLS 1.0/1.1 on web-prod-01
Impact analysis:  Affects public site; legacy client "OrderApp" may break
Backout plan:     Restore /etc/nginx/nginx.conf.bak; systemctl reload nginx
Maintenance win:  Sun 02:00–03:00 UTC
Approval:         CAB approved 2026-07-30
```

Every field there maps back to a Section 2 concept — owner, impact analysis, backout plan, maintenance window, approval. The ticket *is* the process, written down.

**Git (version control)** — tracks configuration and code changes. A typical safe workflow:

```bash
git checkout -b harden-tls          # work on a branch, not directly on main
# ... edit the config file ...
git add nginx.conf
git commit -m "Disable TLS 1.0/1.1 (CHG-002391)"   # message references the change ticket
git log --oneline                    # audit trail: who changed what, when
git revert HEAD                      # backout: cleanly undo the last change
```

The commit message links the change to its approval ticket (traceability), `git log` is your audit trail, and `git revert` is a built-in backout mechanism.

**Configuration management / IaC (Ansible, Terraform)** — IaC means "Infrastructure as Code": you describe your infrastructure in files instead of clicking buttons by hand. That way changes are version-controlled, tested, and repeatable. It's the surest way to keep configuration drift from creeping in.

---

## 6. Hands-On / Practice 🧪

> Safe scope: this is a paper exercise — no systems are touched. It's designed for a beginner with zero experience.

**Your task:** You've been asked to apply a security patch to a production database server. Before touching anything, fill in a simple change plan. Spend a few minutes on each prompt, then compare with the worked solution. No trick questions — the goal is to build the habit of thinking a change through *before* making it.

**Prompts:**
1. Who is the **owner** of this change?
2. Who are the **stakeholders** you should notify?
3. What's your one-line **impact analysis** (what could break)?
4. When is the **maintenance window**?
5. What is your **backout plan**?
6. How will you **validate** success?

**Worked solution (one reasonable answer):**

| Step | Answer |
|------|--------|
| Owner | Me (Database Admin), accountable end to end |
| Stakeholders | App team (their app depends on this DB), security team, on-call ops, affected users |
| Impact analysis | Patch requires a **service restart** → brief **downtime**; the dependent billing app is unreachable during it; a **legacy** reporting tool might not reconnect automatically |
| Maintenance window | Sunday 02:00–03:00 local (lowest usage) |
| Backout plan | Snapshot/backup the DB before patching; if it fails, restore the snapshot and reinstall the previous package version |
| Validation | Confirm the DB service is running, the billing app connects, and no errors appear in logs for 15 minutes |

> 💡 **Tip:** You never ran a single command — yet you already prevented an outage by spotting the dependency and planning the restart and backout. That planning *is* the security control.

---

## 7. Pitfalls & Best Practices ⚠️

**Common pitfalls**
- **Skipping approval** for "small" or "urgent" changes — most incidents start with an unauthorized quick fix.
- **No backout plan**, or one that was never tested and doesn't actually work.
- **Ignoring dependencies** — changing one system and breaking three others you never mapped.
- **Forgetting the restart** — editing a config but never restarting the service, so the change silently doesn't apply.
- **Making changes outside the maintenance window**, surprising users with downtime.
- **Scope creep** — extra "while I'm in here" tweaks that aren't in the approved change, which invalidates the impact analysis.
- **Not documenting**, which causes **configuration drift** where records no longer match reality.
- **Underestimating legacy applications** — assuming they'll behave like modern ones.

**Best practices**
- Route every change through an **approval process** with a named **owner**.
- Do a real **impact analysis** and map **dependencies** first.
- **Test** in staging and record **test results** before touching production.
- Always have a written, validated **backout plan**.
- Use **maintenance windows** and warn stakeholders in advance.
- Follow **SOPs** so changes are consistent and low-error.
- Put configurations under **version control** for an audit trail and easy rollback.
- **Document** everything and update diagrams/inventories right after.
- For high-risk changes, prefer **staged/phased rollouts** over big-bang deployments.

> ⚠️ **Warning:** Nearly every pitfall above is a *skipped step* from the Section 3 flowchart. The best practices are simply that flowchart, followed in order.

---

## 8. Key Terms 🔑

| Term | Definition |
|------|------------|
| RFC (Request for Change) | The formal submission that starts the change-management process. |
| CAB (Change Advisory Board) | A group that reviews and approves/rejects proposed changes. |
| Owner | The person or team accountable for a change end to end. |
| Stakeholders | Everyone affected by or interested in a change. |
| Impact analysis | Assessment of what a change affects and the risk if it fails. |
| Test results | Recorded evidence that a change behaves correctly in a non-production environment. |
| Backout plan (rollback plan) | The pre-written procedure to undo a failed change. |
| Maintenance window | A scheduled, agreed time block for performing changes. |
| SOP (Standard Operating Procedure) | Documented step-by-step instructions for a recurring task. |
| Allow list | Permits only explicitly approved items; blocks everything else (default-deny). |
| Deny list | Blocks specific known-bad items; permits everything else (default-allow). |
| Restricted activities | The scope limits on what a change is authorized to touch. |
| Downtime | A period when a system or service is unavailable. |
| Service restart | Restarting a background OS service/daemon so a change takes effect. |
| Application restart | Relaunching an application so a change takes effect. |
| Legacy application | An old, poorly supported system that complicates change and patching. |
| Dependencies | Relationships where one component relies on another. |
| Configuration drift | Divergence between a system's actual state and its documented/intended state. |
| Version control | A system (e.g., Git) that tracks file changes over time and enables rollback and audit. |

---

## 9. Summary & Takeaways ✅

- **Change management** is a structured, security-critical process for making changes safely, predictably, and reversibly.
- The **business side** governs *who decides*: approval process, ownership, stakeholders, impact analysis, test results, backout plan, maintenance window, and SOPs.
- The **technical side** governs *what shifts or breaks*: allow/deny lists, restricted activities (scope), downtime, service/application restarts, legacy applications, and dependencies.
- Always keep a **written, tested backout plan**, and make changes inside a **maintenance window**.
- **Impact analysis + dependency mapping** prevent most surprise outages; a forgotten **restart** is the classic silent failure.
- **Documentation** prevents configuration drift; **version control** gives you both an audit trail and a built-in rollback.
- Most breaches and outages trace back to **unmanaged change**, not sophisticated attacks — which is why this is a Domain 1 core concept.

**Further reading:** CompTIA Security+ SY0-701 Objective 1.3; NIST SP 800-128 (Security-Focused Configuration Management); NIST SP 800-53 control family CM (Configuration Management); ITIL Change Enablement practice.

> 📝 **Exam tip:** For 1.3, memorize the process pieces (approval, ownership, stakeholders, impact analysis, test results, backout plan, maintenance window, SOP) *and* the technical implications (allow/deny list, restricted activities, downtime, service/application restart, legacy apps, dependencies) — the exam tests both lists.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What does the acronym RFC stand for in change management?

- A. Request for Comment
- B. Request for Change
- C. Rollback and Fallback Control
- D. Review for Compliance

<details><summary>Answer</summary>

**B.** An RFC (Request for Change) is the formal request that kicks off the change-management process.

</details>

**Q2.** What is a CAB?

- A. Change Approval Backout
- B. Configuration Audit Baseline
- C. Change Advisory Board
- D. Control Assessment Body

<details><summary>Answer</summary>

**C.** A Change Advisory Board (CAB) is a group that meets to weigh risk and approve or reject each change request.

</details>

**Q3.** Which term refers to the pre-written procedure for undoing a change if it fails?

- A. Impact analysis
- B. Backout (rollback) plan
- C. Maintenance window
- D. SOP

<details><summary>Answer</summary>

**B.** A backout plan (also called a rollback plan) is the pre-written recipe for undoing a failed change.

</details>

**Q4.** What is a maintenance window?

- A. A period when a system is unavailable due to a failed change
- B. A scheduled, agreed-on block of time when changes are allowed
- C. The time it takes to write an SOP
- D. The gap between check and use in a race condition

<details><summary>Answer</summary>

**B.** A maintenance window is a scheduled, agreed time block (often quiet hours) for performing changes.

</details>

**Q5.** An allow list uses which default stance?

- A. Default-allow
- B. Default-deny
- C. Default-audit
- D. Default-restart

<details><summary>Answer</summary>

**B.** An allow list permits only explicitly approved items and blocks everything else — a default-deny stance.

</details>

### 🟡 Medium

**Q6.** Why does the module say a config edit without the right restart is a "classic beginner mistake"?

- A. The restart erases the config
- B. Without the restart the running system keeps using the old setting, so the change silently does nothing
- C. Restarts always cause unplanned downtime
- D. The restart invalidates the backout plan

<details><summary>Answer</summary>

**B.** Many changes only take effect after a service or application restart; skip it and the change silently doesn't apply.

</details>

**Q7.** What is the core difference between managerial "ownership" and "stakeholders"?

- A. Owner is accountable end to end; stakeholders are everyone affected by or interested in the change
- B. Owner is external; stakeholders are internal
- C. Owner does the technical work; stakeholders approve it
- D. There is no difference

<details><summary>Answer</summary>

**A.** The owner is the single person/team accountable start to finish; stakeholders are the broader set affected by or interested in the change.

</details>

**Q8.** Why are legacy applications described as making change management harder?

- A. They always require a CAB
- B. They can break unpredictably, resist testing, and may have no vendor help for rollback
- C. They cannot be documented
- D. They use only allow lists

<details><summary>Answer</summary>

**B.** Old, poorly supported systems break in unpredictable ways and often lack vendor support, so they need extra caution and stronger backout plans.

</details>

**Q9.** How does version control serve two security purposes at once?

- A. It encrypts files and hashes them
- B. It is both a built-in backout mechanism and an audit trail of who changed what
- C. It replaces the CAB and the SOP
- D. It prevents all configuration drift automatically

<details><summary>Answer</summary>

**B.** Version control (e.g. Git) gives you rollback (backout) and a tamper-evident history (audit trail) simultaneously.

</details>

**Q10.** What is configuration drift?

- A. When a change is approved but never implemented
- B. When reality no longer matches the documented/intended state
- C. When a maintenance window runs over its scheduled time
- D. When a deny list becomes too long

<details><summary>Answer</summary>

**B.** Configuration drift is divergence between a system's actual state and its documented/intended state, usually from undocumented changes.

</details>

### 🔴 Difficult

**Q11.** An admin edits a web server's TLS setting to disable a weak protocol but forgets one step, and weeks later an auditor finds the server still using the insecure setting. Which step was skipped?

- A. Impact analysis
- B. Approval
- C. Service restart / validation
- D. Backout plan

<details><summary>Answer</summary>

**C.** The config looked correct but the running server kept the old setting because the service restart (and validation) never happened.

</details>

**Q12.** In the Section 3 flowchart, production validation fails after a change is implemented. Where does the process go next?

- A. Straight to "Change Closed"
- B. Back to the RFC to restart from scratch
- C. Execute the backout plan, then return to review
- D. Directly to documentation

<details><summary>Answer</summary>

**C.** A failed validation triggers the backout plan to restore a known-good state, then the change loops back to review/investigation.

</details>

**Q13.** The CrowdStrike outage (July 2024) is cited as a lesson in what specifically?

- A. Leaving default credentials on servers
- B. Staged rollout, testing, and a fast backout plan
- C. Skipping the maintenance window
- D. Failing to change an allow list to a deny list

<details><summary>Answer</summary>

**B.** A broken update pushed to millions at once shows why changes need phased/staged rollout, testing, and a fast backout — a phased deployment would have caught it on a small group.

</details>

**Q14.** While applying an approved firewall change, an admin also makes an extra "while I'm in here" tweak to an unrelated system. Which pitfall is this, and why does it matter?

- A. Configuration drift; it deletes the audit trail
- B. Scope creep / violating restricted activities; it invalidates the impact analysis and backout plan
- C. Missing a maintenance window; it causes downtime
- D. Skipping approval; it bypasses the CAB

<details><summary>Answer</summary>

**B.** Undocumented extra changes break the scope (restricted activities), which invalidates the impact analysis and backout plan for the approved change.

</details>

**Q15.** You must patch a production database whose dependent billing app will be unreachable during a required service restart, and a legacy reporting tool might not reconnect. Which combination best reflects sound change management here?

- A. Skip impact analysis but keep a backout plan
- B. Snapshot before patching, schedule a low-usage maintenance window, and validate the billing app reconnects afterward
- C. Apply the patch immediately at 3 PM to save time, documenting later
- D. Use a deny list to block the legacy tool permanently

<details><summary>Answer</summary>

**B.** The worked solution maps the dependency and restart to a snapshot-based backout, a low-usage window, and post-change validation of the dependent app.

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
