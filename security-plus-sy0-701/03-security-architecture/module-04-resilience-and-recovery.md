# Resilience and Recovery 🔁

> **What you'll learn:** how to build systems that keep running when parts of them break (high availability, geographic dispersion, multi-cloud), and how to get them back fast when they fail completely (backups, alternate sites, power, and testing) — the core of SY0-701 Objective 3.4.
> **Prerequisites:** the earlier modules; basic computer literacy.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Security Architecture (Domain 3.0) | 3.4 | Module 04 — Resilience and Recovery | Level 2 |

---

> 📺 **Watch — Professor Messer's free SY0-701 videos for objective 3.4** [![Watch on YouTube](https://img.shields.io/badge/%E2%96%B6_Watch_on_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/resiliency-sy0-701/)
>
> - [Resiliency — 3.4](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/resiliency-sy0-701/)
> - [Capacity Planning — 3.4](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/capacity-planning-sy0-701/)
> - [Recovery Testing — 3.4](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/recovery-testing-sy0-701/)
> - [Backups — 3.4](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/backups-sy0-701/)
> - [Power Resiliency — 3.4](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/power-resiliency-sy0-701/)

---

## 1. In Plain English 🗣️

This module answers two simple questions.

1. *How do I keep my system running even when a part of it breaks?* The answer is **resilience**.
2. *When something breaks so badly the system stops, how do I get it back?* The answer is **recovery**.

Availability — the "A" in the CIA triad — needs both.

Think about your own home. You keep a spare key so a lost one doesn't lock you out. That spare key is **resilience** — a backup part standing by, ready to step in. You also keep a locksmith's number and copies of your documents in a fireproof box. That's **recovery** — a plan and a backup for when things really go wrong.

A well-built organization does the same thing, just bigger. It gets rid of **single points of failure** (any one piece that, if it breaks, takes everything down with it). And it prepares **backups, alternate locations, and backup power** so that a fire, flood, or ransomware attack becomes an annoyance instead of the end of the company.

Why should a beginner care? "The site is down" is one of the most expensive sentences in business. Attackers know this too. A ransomware crew's whole business model is to make your data unavailable until you pay. The controls in this module are exactly what turn a disaster into a calm, controlled restore.

They're also tested heavily. Expect the exam to give you a scenario — "a data center loses power," "a whole region goes offline," "an admin deletes a database" — and ask which resilience or recovery control fits.

> 🔑 **Key idea:** **Resilience** keeps you running *through* a failure. **Recovery** gets you running again *after* one. You need both, because no system stays up forever.

> 🖼️ *Suggested image: a split panel — left, a house with a spare key on a hook (resilience); right, a fireproof document box and a locksmith van (recovery).*

---

## 2. Core Concepts 📚

This objective has a lot of vocabulary. The mind map below groups it all up front, so you can see how the pieces fit together instead of meeting them as a wall of acronyms.

```mermaid
mindmap
  root((Resilience &<br/>Recovery))
    Stay up
      High Availability
        Redundancy
        Active/Active
        Active/Passive
        Clustering
        Load balancing
      Dispersion
        Geographic dispersion
        Platform diversity
        Multi-cloud
      Power
        UPS
        Generator
    Bounce back
      Recovery sites
        Hot
        Warm
        Cold
      Backups
        Snapshots
        Replication
        Journaling
        3-2-1 rule
    Plan & prove
      COOP / BCP / DRP
      Capacity planning
      Testing
```

Three simple buckets:

- The **"stay up"** branch is resilience.
- The **"bounce back"** branch is recovery.
- The **"plan & prove"** branch is the planning that ties them together.

Keep that three-way split in mind and the rest of this section clicks into place.

### High Availability (HA)

> 📺 **Watch this topic —** [Resiliency (Professor Messer 3.4)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/resiliency-sy0-701/)

**High availability** means building a system so it stays up almost all the time. We measure "almost all the time" in **nines**:

- 99.9% is "three nines" — about 8.7 hours of downtime a year.
- 99.999% is "five nines" — about 5 minutes a year.

You get there by removing **single points of failure (SPOF)** — any one part whose failure takes down the whole system. The fix is **redundancy**: having more than one of everything. More than one server, disk, power supply, and network path.

> 🔑 **In simple terms:** never let one broken thing break everything. Keep spares.

There are two common ways to set up HA. This table sorts them by how they use their spare capacity.

| Mode | Meaning | Trade-off |
|------|---------|-----------|
| **Active/Active** | All nodes serve traffic at the same time; a **load balancer** spreads the work across them | Uses all your capacity, but if one node dies the survivors must carry its full load too |
| **Active/Passive** | One node serves traffic; a standby waits and takes over (**failover**) if the active node dies | Simpler, but the standby sits idle most of the time — wasted capacity |

Think of a shop. **Active/active** is both cashiers open at once. **Active/passive** is one cashier working while a second stands by to jump in.

Two more terms: **clustering** groups several servers so they act as one resilient unit. And a **load balancer** does double duty — it spreads the load *and* stops sending traffic to any node that fails its health check.

### Site Considerations (Hot, Warm, Cold Sites)

A **recovery site** is a backup location you switch to when your main data center is unusable. Think of it as a backup house you can move into. The three classic types trade **cost** against **speed of recovery**:

- **Hot site** — a fully equipped, already-running duplicate with live data that's constantly copied over. You switch in minutes. Most expensive. (Like a furnished second home with the lights already on.)
- **Warm site** — hardware and internet are in place, but the data is old; you restore recent backups before going live. Hours to recover. Mid-cost. (A furnished home, but you still have to unpack.)
- **Cold site** — just space, power, and cooling; an empty room. You have to ship in hardware, install everything, and restore data. Days to recover. Cheapest. (An empty apartment.)

The full side-by-side comparison table is in Section 4.

### Geographic Dispersion

**Geographic dispersion** means putting your backup sites, backups, or cloud regions *far apart* — different cities, regions, even countries. Why? To survive a **regional disaster** — a hurricane, earthquake, flood, or power-grid failure that could wipe out every facility in one area at once. A common rule of thumb: put a backup site far enough away that a single natural disaster can't hit both.

Cloud providers have two words for this:

- **Regions** are widely separated (different geographies).
- **Availability zones** are isolated data centers *within* one region.

> 🔑 **In simple terms:** spreading across zones survives one data center dying; spreading across regions survives a whole area going dark.

### Platform Diversity

**Platform diversity** means deliberately *not* running everything on identical technology — you mix operating systems, vendors, hardware, or software versions. The security payoff: a single vulnerability, bug, or exploit is unlikely to hit *all* platforms at once, so one flaw can't compromise your entire environment.

It's the same reason farmers don't plant a single crop — one disease can't wipe out a mixed field. The cost is complexity: more skills to maintain, more patch streams, more things that behave differently.

### Multi-Cloud Systems

A **multi-cloud** strategy spreads your work across more than one cloud provider — for example AWS *and* Azure *and* Google Cloud.

- **Benefits:** you don't depend on one provider's outage or price hikes (this avoids **vendor lock-in**, being stuck with one supplier), and you stay resilient if one provider has a bad day.
- **Costs:** more complexity, staff who must know multiple platforms, and connections between them that are harder to secure.

> 🔑 **In simple terms:** multi-cloud is just **platform diversity** applied at the provider level.

### Continuity of Operations (COOP)

**Continuity of Operations Planning (COOP)** is the organization's overall plan to keep *essential functions* running during and after a disruption — even when the normal way of working is unavailable. It's broader than just IT. It covers alternate work locations, manual fallback procedures (what to do when the computers are down), who takes charge if leaders are unavailable, and communications.

Three plan acronyms often show up together, and the exam likes to make you tell them apart.

| Plan | Full name | Keeps going… |
|------|-----------|--------------|
| **BCP** | Business Continuity Plan | The *business* — orders still ship, staff still get paid |
| **DRP** | Disaster Recovery Plan | The *IT systems* — servers, data, and apps get restored |
| **COOP** | Continuity of Operations | *Essential functions* overall, IT and non-IT alike |

> 🔑 **In simple terms:** BCP keeps the *business* going, DRP restores the *IT*, and COOP is the umbrella over both.

### Capacity Planning

> 📺 **Watch this topic —** [Capacity Planning (Professor Messer 3.4)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/capacity-planning-sy0-701/)

**Capacity planning** is making sure you have *enough* of each resource to meet demand — including during a failover, when the surviving systems suddenly have to carry extra load. It covers three areas. The "example gap" column shows what it looks like when you neglect each one.

| Dimension | What you plan for | Example gap |
|-----------|-------------------|-------------|
| **People** | Enough trained staff (plus cross-training / on-call coverage) | Only one person knows how to restore the database, and they're on vacation |
| **Technology** | Enough compute, storage, licenses, bandwidth | Servers sized for average load buckle under a failover surge |
| **Infrastructure** | Enough physical facilities, power, cooling, network | The backup site can't power the extra racks you'd move to it |

The thing to remember: capacity isn't only about servers. A team of one is a single point of failure, just like a lone core switch.

### Testing

> 📺 **Watch this topic —** [Recovery Testing (Professor Messer 3.4)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/recovery-testing-sy0-701/)

A recovery plan you've never tested is just a hopeful document. **Testing** proves the plan actually works — and trains the people who'll run it. The four types below go from "just talk it through" to "actually pull the plug," trading safety for realism as you climb.

| Test type | What happens | Disruption / realism |
|-----------|--------------|----------------------|
| **Tabletop exercise** | The team talks through a scenario around a table — no systems are touched | Lowest disruption, lowest realism |
| **Simulation** | A realistic mock incident (like a phishing drill or an injected fault) is run against people/processes | Medium |
| **Parallel processing** | The recovery site is brought up and runs *alongside* production to prove it works — production is NOT switched off | Higher realism, low risk |
| **Failover** | You actually cut production over to the backup site/system | Highest realism, highest risk |

The pattern to memorize: as realism goes up, so does risk. A tabletop is a fire drill in the meeting room; a failover is setting a small controlled fire to test the sprinklers.

### Backups

> 📺 **Watch this topic —** [Backups (Professor Messer 3.4)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/backups-sy0-701/)

A **backup** is a copy of data you can restore after loss, corruption, or ransomware. SY0-701 expects you to know several attributes:

- **Onsite vs. offsite** — a local copy for fast restores, plus a remote copy so a site disaster (fire, flood, ransomware) doesn't destroy both at once.
- **Frequency** — how often you back up. This sets your **RPO** (Recovery Point Objective: the most data you can afford to lose, measured in time).
- **Encryption** — backups must be encrypted (both stored and while being sent) because they hold the same sensitive data as production and are a prime theft target.
- **Snapshots** — a point-in-time picture of a system, disk, or VM you can roll back to instantly.
- **Recovery** — the restore process itself. An untested backup that won't actually restore is worthless.
- **Replication** — continuously copying data to another location in near-real time (this is what keeps a hot site up to date).
- **Journaling** — logging every change (like a database transaction log) so you can replay those changes and recover to a precise moment, losing as little data as possible.

> 💡 **Tip:** The classic guideline is the **3-2-1 rule** — keep **3** copies of data, on **2** different types of media, with **1** copy offsite.

### Power

> 📺 **Watch this topic —** [Power Resiliency (Professor Messer 3.4)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/power-resiliency-sy0-701/)

Systems need power to stay available, so resilient sites protect power at two different timescales:

- **Uninterruptible Power Supply (UPS)** — a battery that instantly covers *short* outages and dips. It gives equipment clean power for seconds to minutes — long enough for a safe shutdown or for the generator to start.
- **Generator** — an engine (usually diesel or gas) that supplies power for *long* outages, from hours to days, as long as it has fuel. The UPS covers the gap while the generator starts up.

> 🔑 **Key idea:** UPS = *seconds to minutes* (the sprint). Generator = *hours to days* (the marathon). They work like a relay team — the UPS holds the load until the generator takes the baton.

---

## 3. How It Works (Step by Step) ⚙️

Here's how a well-designed resilience-and-recovery flow behaves — from a healthy system, through a disaster, to a verified restore:

1. **Normal operation.** Traffic hits a **load balancer** spread across redundant, clustered servers (active/active). Data is continuously **replicated** to a geographically dispersed **hot site**. **UPS** units sit inline; **generators** are fueled and tested.
2. **A fault occurs.** A server fails a health check. The load balancer stops routing to it — users notice nothing. This is **resilience** absorbing the hit.
3. **A bigger disruption.** Utility power to the main data center drops. The **UPS** instantly carries the load; within seconds the **generator** starts and takes over. Still no outage.
4. **A site disaster.** A regional event takes the entire main site offline. The plan calls a **failover** to the hot site (kept current by replication). The **DRP/COOP** decides who declares the disaster and coordinates the switch.
5. **Recovery to a point in time.** If data was corrupted (say, ransomware), restore from **backups**/**snapshots**, then replay **journals** to reach the last clean moment — bounded by your **RPO**.
6. **Return to normal & validate.** Fail back to the repaired main site, then run a **validation** step (integrity checks, application tests) and a post-incident **test** review to confirm the plan worked and to update it.

The flowchart below shows how the everyday setup (top) hands off to the recovery path (bottom) once a disaster is declared.

```mermaid
flowchart TD
    A["Users"] --> LB["Load Balancer"]
    LB --> S1["Server 1 (active)"]
    LB --> S2["Server 2 (active)"]
    S1 --> REP["Continuous Replication"]
    S2 --> REP
    REP --> HOT["Hot Site (geographically dispersed)"]
    PWR["Utility Power"] --> UPS["UPS (seconds-minutes)"]
    UPS --> GEN["Generator (hours-days)"]
    S2 -. "server fails health check" .-> LB
    HOT -. "site disaster -> failover" .-> DR{"Disaster declared?<br/>Invoke DRP / COOP"}
    DR -->|Yes| RESTORE["Failover + restore from<br/>backups / snapshots / journals"]
    RESTORE --> VAL["Validate integrity, then fail back"]
```

The theme here is **escalation**. Each layer only kicks in when the one before it can't cope:

- a health check handles a single dead server,
- the UPS-plus-generator pair handles power,
- and full failover handles losing the whole site.

The sequence below zooms in on that hand-off between a failing main site and the recovery site.

```mermaid
sequenceDiagram
    participant U as User
    participant P as Primary Site
    participant M as Monitoring / DR Plan
    participant H as Hot Site
    U->>P: Requests (normal operation)
    P-->>H: Continuous replication
    Note over P: Regional disaster hits
    P--xM: Health checks fail
    M->>M: Declare disaster (DRP / COOP)
    M->>H: Trigger failover
    H->>H: Restore + replay journals to RPO
    U->>H: Requests now served here
    Note over H: Validate integrity, then fail back to primary
```

Notice that replication was already running *before* the disaster. That's what makes the switch fast — the hot site was never starting from scratch.

---

## 4. Real-World Examples 🌍

**1. The hot/warm/cold decision (the core exam comparison).** This single table is the most tested comparison in the whole objective. Read it top to bottom as a cost-versus-speed trade.

| Factor | 🔥 Hot Site | 🌤️ Warm Site | 🧊 Cold Site |
|--------|-------------|--------------|--------------|
| **Cost** | Highest (a running duplicate) | Medium | Lowest (empty space) |
| **RTO (time to recover)** | Minutes | Hours | Days |
| **Readiness** | Fully equipped, data live via replication | Hardware + connectivity ready, data stale (restore from backup) | Space, power, cooling only — no hardware/data |
| **Best for** | Mission-critical systems that can't be down | Important systems that tolerate short downtime | Non-critical systems, tight budgets |

In one line: the more you pay up front, the faster you recover. A hot site is expensive because it's already running; a cold site is cheap because it's basically an empty room.

> 📝 **Exam tip:** Memorize by cost/speed — **hot = expensive + fast**, **cold = cheap + slow**, **warm = in between**. Match the scenario's tolerance for downtime (**RTO** — Recovery Time Objective) to the right site.

**2. Ransomware vs. offline backups.** In many real incidents, ransomware encrypted a victim's production data *and* every reachable online backup, forcing a ransom payment. Organizations that kept **offsite, offline (air-gapped or immutable) backups** simply restored and refused to pay. This is exactly why "offsite + encrypted + tested restore" gets drilled so hard.

**3. Cloud availability zones.** Major cloud providers survive individual data-center failures by letting you run across multiple **availability zones** within a region, and survive whole-region failures through **geographic dispersion** across **regions**. A large 2021 provider outage that took popular websites down for hours is the classic lesson in why single-region — and single-provider — designs are risky, and why **multi-cloud** exists.

> 🖼️ *Suggested image: a map showing one cloud region containing three availability zones, with a second region in another country as the geographic-dispersion backup.*

---

## 5. Tools of the Trade 🧰

Resilience is more about architecture and process than any single app, but here are the workhorse tools and standards, with usage examples.

**Point-in-time snapshot (Linux LVM):** freeze a consistent copy of a volume you can roll back to.
```bash
# Create a 5 GB snapshot of the logical volume "data"
lvcreate --size 5G --snapshot --name data_snap /dev/vg0/data
```
This records the volume's exact state at that instant. If `data` later gets corrupted, you restore from `data_snap`.

**Replicating backups offsite:** copy data to a remote location on a schedule.
```bash
# Mirror /srv/data to an offsite backup host over SSH, deleting removed files
rsync -avz --delete /srv/data/ backup@offsite.example.com:/backups/data/
```
Here `-a` preserves permissions and `-z` compresses in transit. Run it from **cron** to set your backup **frequency** — which in turn sets your RPO.

**Encrypting a backup archive:** never store an unencrypted backup.
```bash
tar czf - /srv/data | gpg --symmetric --cipher-algo AES256 -o data-backup.tar.gz.gpg
```
The archive is encrypted with AES-256 before it ever lands on disk, protecting the sensitive data inside it.

**Key frameworks & standards to know.** These are the documents auditors and exam questions point to.

| Standard / doc | What it gives you |
|----------------|-------------------|
| **NIST SP 800-34** | Contingency Planning Guide (BCP/DRP/COOP structure and testing) |
| **NIST SP 800-53** | Contingency Planning (CP) control family |
| **ISO 22301** | Business continuity management systems |
| **RTO / RPO / MTTR / MTBF** | The metrics you design and test against (see Key Terms) |

The takeaway: the tools change, but the metrics (RTO/RPO) and the frameworks (NIST, ISO) are what tie a technical restore back to a business requirement.

---

## 6. Hands-On / Practice 🧪

> Scope note: run everything below only on your own lab VM or a throwaway cloud sandbox you're authorized to use.

**Level-2 challenge — design and validate a mini DR flow.** Chain several steps together and finish with a validation check. Adapt paths and hostnames to your environment.

1. **Baseline & back up.** On a lab VM, create a file tree with test data, then take an encrypted, offsite-style backup:
   ```bash
   mkdir -p /srv/app && echo "v1" > /srv/app/state.txt
   tar czf - /srv/app | gpg --symmetric --cipher-algo AES256 -o /mnt/offsite/app-$(date +%F).tar.gz.gpg
   ```
2. **Snapshot for instant rollback.** Take an LVM (or cloud) snapshot of the volume so you have a point-in-time fallback separate from the file backup.
3. **Simulate a disaster.** Delete or corrupt the data to mimic ransomware or accidental deletion:
   ```bash
   echo "ENCRYPTED_BY_ATTACKER" > /srv/app/state.txt
   ```
4. **Recover.** Decrypt and restore from your offsite backup:
   ```bash
   gpg -d /mnt/offsite/app-$(date +%F).tar.gz.gpg | tar xzf - -C /
   ```
5. **VALIDATE (the level-2 check).** Prove the restore is correct and complete — don't just assume it worked:
   ```bash
   cat /srv/app/state.txt          # expect: v1  (not the attacker string)
   sha256sum /srv/app/state.txt    # compare against a hash you recorded at step 1
   ```
   If the contents and hash match your pre-disaster baseline, your **recovery** works.
6. **Reflect on the metrics.** How long did steps 4–5 take (your practical **RTO**)? How much data would you have lost given your backup **frequency** (your **RPO**)? Write these down — that's capacity and continuity planning in miniature.

**Bonus (parallel test):** spin up a second VM, restore the backup there, and run the app *alongside* the original without cutting over. That's a **parallel processing** test — realistic, but no risk to production.

---

## 7. Pitfalls & Best Practices ⚠️

**Backups**
- ❌ **Never testing restores.** A backup that won't restore is worthless. Best practice: schedule regular **restore drills**, not just backup jobs.
- ❌ **Leaving backups online and reachable.** Ransomware encrypts whatever it can reach. Best practice: keep **offline / immutable / air-gapped** copies (the "1" in 3-2-1).
- ❌ **Unencrypted backups.** They hold the same secrets as production. Always **encrypt** — both stored and in transit.

**Sites & dispersion**
- ❌ **Backup site too close** to the main one — one regional disaster takes both. Ensure real **geographic dispersion**.
- ❌ **Buying a hot site for non-critical systems** — wastes money. Match site type to the system's **RTO**.
- ❌ **Assuming the warm/cold site works** — check hardware, licenses, and network *before* you need them.

**High availability & capacity**
- ❌ **Hidden single points of failure** — one core switch, one power feed, one admin who knows the system. Map and remove SPOFs, including **people** (cross-train them).
- ❌ **Under-sizing for failover** — active/active survivors must absorb the failed node's load. Plan capacity for the *degraded* state, not the happy path.

**Power**
- ❌ **UPS with dead/untested batteries** or a **generator no one starts** — both fail silently. Test the UPS battery and **run the generator under load** on a schedule; keep fuel topped up.

**Process**
- ❌ **A DR/COOP plan no one has read.** Run **tabletop exercises**, **simulations**, and **failover** tests; update the plan after each one and after every real incident.

> ⚠️ **Warning:** Replication is not a backup. Replication faithfully copies *everything* — including a ransomware encryption or an accidental `DROP TABLE` — to the replica within seconds. You still need point-in-time **backups / snapshots / journals** to roll back a bad change.

---

## 8. Key Terms 🔑

Every important term from this module, in one place.

| Term | Definition |
|------|------------|
| **High Availability (HA)** | Designing for a very high uptime percentage by removing single points of failure through redundancy. |
| **Single Point of Failure (SPOF)** | Any one component whose failure takes down the whole system. |
| **Failover** | Automatically switching to a standby system or site when the primary fails. |
| **Load balancer** | A device/service that spreads traffic across multiple servers and skips unhealthy ones. |
| **Hot site** | A fully equipped, data-live alternate site; fastest and most expensive recovery. |
| **Warm site** | An alternate site with hardware/connectivity ready but stale data; medium cost/speed. |
| **Cold site** | Bare space with power and cooling only; cheapest and slowest recovery. |
| **Geographic dispersion** | Placing sites/backups far apart to survive a regional disaster. |
| **Platform diversity** | Mixing OSes/vendors/hardware so one flaw can't compromise everything. |
| **Multi-cloud** | Running workloads across more than one cloud provider to avoid lock-in and single-provider outages. |
| **Continuity of Operations (COOP)** | The plan to keep essential functions running during a disruption. |
| **BCP** | Business Continuity Plan — keep the business operating. |
| **DRP** | Disaster Recovery Plan — restore IT systems after a disaster. |
| **Capacity planning** | Ensuring enough people, technology, and infrastructure to meet demand, including during failover. |
| **Tabletop exercise** | A discussion-based walkthrough of a scenario with no systems touched. |
| **Simulation** | A realistic mock incident run against people/processes. |
| **Parallel processing (test)** | Bringing up recovery systems alongside production to validate them without cutting over. |
| **Snapshot** | A point-in-time image of a system/disk you can roll back to. |
| **Replication** | Near-real-time copying of data to another location. |
| **Journaling** | Logging every change so it can be replayed to recover to a precise moment. |
| **RTO (Recovery Time Objective)** | The maximum acceptable time to restore a system after an outage. |
| **RPO (Recovery Point Objective)** | The maximum acceptable amount of data loss, measured in time. |
| **MTTR (Mean Time To Repair)** | Average time to restore a failed component. |
| **MTBF (Mean Time Between Failures)** | Average time a component runs before failing. |
| **UPS (Uninterruptible Power Supply)** | A battery that bridges short power outages/sags. |
| **Generator** | An engine that supplies power during extended outages. |
| **3-2-1 rule** | 3 copies, 2 media types, 1 offsite. |

---

## 9. Summary & Takeaways ✅

- **Resilience keeps you up through failures; recovery gets you back after them** — availability needs both.
- **High availability** removes single points of failure with **redundancy**, **clustering**, **load balancing**, and **active/active or active/passive** designs.
- **Recovery sites** trade cost for speed: **hot = fast + expensive**, **cold = cheap + slow**, **warm = in between**. Match the site to the system's **RTO**.
- **Geographic dispersion, platform diversity, and multi-cloud** all shrink the blast radius of a single disaster, flaw, or provider outage.
- **Backups** must be **offsite, encrypted, and test-restored**; know **snapshots**, **replication**, and **journaling** — and remember **replication is not a backup**.
- **Power resilience** is a two-part relay: **UPS** bridges seconds-to-minutes, **generators** carry hours-to-days.
- **Capacity planning** covers **people, technology, and infrastructure** — including the surge a failover creates.
- **Test the plan** with **tabletop, simulation, parallel processing, and failover** exercises — an untested plan is just a wish.

**Further reading:** CompTIA SY0-701 Objective 3.4; NIST SP 800-34 (Contingency Planning Guide); NIST SP 800-53 Contingency Planning (CP) control family; ISO 22301 (Business Continuity Management).

> 📝 **Exam tip:** When a scenario gives you a tolerance for downtime (**RTO**) or data loss (**RPO**), map it to the right control — tiny RTO → hot site + failover; tiny RPO → replication/journaling; "regional disaster" → geographic dispersion; "power outage" → UPS then generator.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What does RPO (Recovery Point Objective) measure?

- A. The maximum acceptable time to restore a system
- B. The maximum acceptable amount of data loss, measured in time
- C. The average time between component failures
- D. The number of copies in the 3-2-1 rule

<details><summary>Answer</summary>

**B.** RPO is the most data you can afford to lose, measured in time; RTO is the time-to-restore metric.

</details>

**Q2.** Which recovery site is a fully equipped, already-running duplicate with live replicated data?

- A. Cold site
- B. Warm site
- C. Hot site
- D. Parallel site

<details><summary>Answer</summary>

**C.** A hot site is fully equipped with live data, recovers in minutes, and is the most expensive.

</details>

**Q3.** What is the 3-2-1 backup rule?

- A. 3 copies, 2 media types, 1 offsite
- B. 3 sites, 2 regions, 1 cloud
- C. 3 backups a day, 2 encrypted, 1 tested
- D. 3 nines uptime, 2 UPS units, 1 generator

<details><summary>Answer</summary>

**A.** The 3-2-1 rule keeps 3 copies of data on 2 different media types with 1 copy offsite.

</details>

**Q4.** Which power device bridges short outages of seconds to minutes?

- A. Generator
- B. UPS
- C. Load balancer
- D. Availability zone

<details><summary>Answer</summary>

**B.** A UPS is a battery covering short outages/dips; the generator carries the longer, hours-to-days outages.

</details>

**Q5.** In an active/passive HA setup, what does the standby node do until the active node fails?

- A. Serves half the traffic
- B. Waits idle and takes over via failover when the active node dies
- C. Acts as the load balancer
- D. Runs the backups

<details><summary>Answer</summary>

**B.** In active/passive, one node serves traffic while the standby waits and takes over on failover — simpler but with idle, wasted capacity.

</details>

### 🟡 Medium

**Q6.** How do availability zones differ from regions in cloud dispersion?

- A. Zones are far-apart geographies; regions are data centers within a zone
- B. Availability zones are isolated data centers within one region; regions are widely separated geographies
- C. They are two words for the same thing
- D. Regions survive a data-center failure; zones survive a whole area going dark

<details><summary>Answer</summary>

**B.** Spreading across zones survives one data center dying; spreading across regions survives a whole area going dark.

</details>

**Q7.** Why does the module say "replication is not a backup"?

- A. Replication only copies encrypted data
- B. Replication faithfully copies everything, including a ransomware encryption or an accidental DROP TABLE, within seconds
- C. Replication is too slow to keep a hot site current
- D. Replication cannot cross regions

<details><summary>Answer</summary>

**B.** Because replication mirrors bad changes too, you still need point-in-time backups/snapshots/journals to roll back.

</details>

**Q8.** What is the security payoff of platform diversity?

- A. It reduces licensing costs
- B. A single vulnerability or exploit is unlikely to hit all platforms at once, so one flaw can't compromise everything
- C. It removes the need for backups
- D. It guarantees five-nines uptime

<details><summary>Answer</summary>

**B.** Mixing OSes/vendors/versions means one bug can't take down the whole environment — like a farmer planting mixed crops.

</details>

**Q9.** Which plan is specifically about restoring IT systems after a disaster?

- A. BCP (Business Continuity Plan)
- B. DRP (Disaster Recovery Plan)
- C. COOP (Continuity of Operations)
- D. RPO

<details><summary>Answer</summary>

**B.** DRP restores the IT systems; BCP keeps the business operating; COOP is the umbrella over essential functions overall.

</details>

**Q10.** As recovery test types go from tabletop to failover, what trade-off increases?

- A. Cost decreases while realism decreases
- B. Realism increases and so does risk/disruption
- C. Realism stays flat but cost rises
- D. Risk decreases as realism rises

<details><summary>Answer</summary>

**B.** As realism goes up (tabletop → simulation → parallel → failover), so does the risk and disruption.

</details>

### 🔴 Difficult

**Q11.** A scenario needs a tiny RPO (almost no data loss tolerated). Which controls best fit?

- A. A cold site and weekly backups
- B. Replication and journaling to recover to a precise moment
- C. A UPS and a generator
- D. Platform diversity across vendors

<details><summary>Answer</summary>

**B.** A tiny RPO means near-zero data loss, met by continuous replication plus journaling to replay to the last clean moment.

</details>

**Q12.** Ransomware encrypts a victim's production data AND every reachable online backup. What would have let the organization restore without paying?

- A. A warm site with stale data
- B. Offsite, offline (air-gapped or immutable) backups
- C. Active/active clustering
- D. A Layer 7 firewall

<details><summary>Answer</summary>

**B.** Offline/immutable/air-gapped backups are unreachable by ransomware, so the org can simply restore and refuse to pay.

</details>

**Q13.** In an active/active cluster, why must capacity be planned for the "degraded" state rather than the happy path?

- A. Because the load balancer stops working during failure
- B. Because when one node dies, the surviving nodes must absorb its full load too
- C. Because active/active always wastes half its capacity
- D. Because degraded mode disables replication

<details><summary>Answer</summary>

**B.** Under-sizing fails here because survivors must carry the failed node's share; plan for the degraded state, not the ideal.

</details>

**Q14.** Utility power to the main data center drops. In the escalation flow, what happens in what order?

- A. Generator carries the load instantly, then the UPS starts up
- B. The UPS instantly carries the load; within seconds the generator starts and takes over
- C. Failover to the hot site happens before any power device engages
- D. The load balancer reroutes to another region first

<details><summary>Answer</summary>

**B.** The UPS bridges instantly (the sprint) while the generator starts and takes the baton for the long haul (the marathon).

</details>

**Q15.** You bring up the recovery site alongside production, running both at once without cutting over. Which test type is this, and what is its risk profile?

- A. Failover test — highest realism, highest risk
- B. Parallel processing test — higher realism, low risk to production
- C. Tabletop exercise — lowest realism, lowest disruption
- D. Simulation — medium realism, medium risk

<details><summary>Answer</summary>

**B.** Running the recovery site alongside production without switching over is a parallel processing test: realistic but low risk since production isn't cut off.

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
