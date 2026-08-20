# Architecture Models 🏛️

> **What you'll learn:** the main ways we build and host computing systems — cloud, on-prem, virtualization, containers, serverless, microservices, IoT, ICS/SCADA, embedded/RTOS — and the security trade-offs (availability, resilience, cost, patchability, and more) that make each model safer or riskier.
> **Prerequisites:** the earlier modules; basic computer literacy.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Security Architecture (Domain 3.0) | 3.1 | Module 01 — Architecture Models | Level 2 |

---

> 📺 **Watch — Professor Messer's free SY0-701 videos for objective 3.1** [![Watch on YouTube](https://img.shields.io/badge/%E2%96%B6_Watch_on_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/cloud-infrastructures-sy0-701/)
>
> - [Cloud Infrastructures — 3.1](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/cloud-infrastructures-sy0-701/)
> - [Network Infrastructure Concepts — 3.1](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/network-infrastructure-concepts-sy0-701/)
> - [Other Infrastructure Concepts — 3.1](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/other-infrastructure-concepts-sy0-701/)
> - [Infrastructure Considerations — 3.1](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/infrastructure-considerations-sy0-701/)

---

## 1. In Plain English 🗣️

An **architecture model** is just the big-picture *shape* of a system — how it's built and where it runs.

You can figure out the model by asking simple questions:

- Do you own the servers and keep them in a locked room down the hall?
- Or do you rent them from Amazon or Google over the internet?
- Do you run one big program, or chop it into dozens of tiny pieces?
- Is the "computer" a laptop, or a factory robot, a coffee machine, a pacemaker?

Each answer points to a different model. And each model changes *what you have to protect* and *who's responsible for protecting it*.

> 🔑 **In simple terms:** the architecture model is the shape of your system. Change the shape and you change your security to-do list.

Here's the easiest way to feel it — think about where you live.

- **Own a house.** You fix the roof, buy the locks, pay for everything. It's all yours, and it's all your job.
- **Rent an apartment.** The landlord handles the building's plumbing and roof. But *you* still lock your own door.
- **Stay in a hotel.** They do almost everything. You just don't leave your laptop in the lobby.

Cloud computing works exactly like this. Depending on what you rent, the provider handles more or less of the security, and *you* handle the rest. Getting that split wrong is one of the most common ways real companies get hacked.

> 🖼️ *Suggested image: a three-panel cartoon — "own a house" vs "rent an apartment" vs "stay in a hotel" — with a lock icon shifting from the tenant to the provider across the panels.*

Objective 3.1 asks you to compare these models and reason about their **security implications** (what each one makes safer or riskier). Nobody expects you to build them all. The exam just wants you to know *why* one model is more resilient, cheaper, easier to patch, or riskier than another.

> 🔑 **Key idea:** There is no "most secure" architecture. Every model trades one good thing for another — cheaper usually means less control; more scalable usually means a bigger target. Security architecture is about picking your trade-offs on purpose.

---

## 2. Core Concepts 📚

This section is a big menu of models. Don't try to memorize them cold. First get the map below in your head, then read the details underneath.

```mermaid
mindmap
  root((Architecture<br/>Models))
    Cloud
      IaaS / PaaS / SaaS
      Hybrid / Multicloud
      Third-party risk
    Automation
      IaC
      Serverless / FaaS
      Microservices
    Network shape
      Air-gapped
      Logical segmentation
      SDN
    Ownership
      On-premises
      Centralized vs decentralized
    Packaging
      Virtualization / VMs
      Containers
    Devices / OT
      IoT
      ICS / SCADA
      RTOS
      Embedded
```

> 💡 **Tip:** Every model below is really answering one of four questions — *who owns it, how it's packaged, how the network is shaped, and how automated it is.* Keep those four in mind and the acronyms stop feeling random.

### Cloud computing

> 📺 **Watch this topic —** [Cloud Infrastructures (Professor Messer 3.1)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/cloud-infrastructures-sy0-701/)

**Cloud** means renting computing — servers, storage, databases, software — from a provider over the internet, and paying only for what you use. You don't buy hardware. You spin up what you need, when you need it.

The single most important security idea here is the **shared responsibility model**. The provider secures *some* layers, and you (the customer) secure the rest.

> 🔑 **In simple terms:** in the cloud, security is a shared job. The provider guards part of it; you guard the rest. Knowing exactly where their part ends and yours begins is the whole game.

How much you guard depends on *which tier* you rent. Here's the split. Read it top to bottom — the further down you go, the more the provider takes over:

| Model | You manage | Provider manages | Everyday analogy |
|-------|-----------|------------------|------------------|
| **IaaS** (Infrastructure as a Service) | OS, patches, apps, data, access | Physical hardware, virtualization, network, facility | Renting an empty apartment — you furnish it |
| **PaaS** (Platform as a Service) | Your app code, your data, access | Everything up to the runtime/OS | Renting a furnished apartment |
| **SaaS** (Software as a Service) | Your data, your user accounts/access | Almost everything else | Staying in a hotel room |

The one thing to remember: as you go IaaS → PaaS → SaaS, the provider does more and more. But your **data** and your **accounts** never leave *your* hands.

> 📝 **Exam tip:** No matter the model, **the customer is ALWAYS responsible for their own data and identity/access management**. "The cloud provider handles all my security" is a classic wrong answer.

**Hybrid considerations.** A **hybrid** setup mixes your own on-premises systems with cloud (or mixes several clouds together — that's **multicloud**). It's flexible. But the *seams* — where the two worlds join — are the dangerous part. Picture a house with a badly-sealed extension: the weak spot is where old meets new. Common problems: rules that don't match on both sides, extra data crossing the public internet, two separate login systems, and confusion over who owns a given control. Fix it by securing the connection with a VPN or a dedicated private link, and enforcing the *same* policy on both sides.

**Third-party vendors.** Using the cloud means trusting the provider *and* every vendor behind them. That's **supply-chain / third-party risk** — their breach can become your breach. You manage it with contracts, **SLAs** (service-level agreements — written promises about uptime and service), the provider's audit reports (like **SOC 2** or ISO 27001), and clear terms about who owns the data and how you get it back if you leave.

### Infrastructure as Code (IaC)

> 📺 **Watch this topic —** [Other Infrastructure Concepts (Professor Messer 3.1)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/other-infrastructure-concepts-sy0-701/)

**IaC** means writing your infrastructure down as *files a machine can read* (using tools like Terraform or CloudFormation) instead of clicking buttons in a console. Run the file and it builds the same servers, networks, and firewall rules every time.

> 🔑 **In simple terms:** instead of hand-building each house, you print them all from one blueprint. Same blueprint, same house, every time.

- **Security wins:** everything comes out identical (no oddball "snowflake" servers drifting out of policy), changes are saved in version control, teammates can review them, and every change is repeatable and auditable.
- **Security risks:** a mistake in the blueprint gets copied *everywhere*, and secrets accidentally typed into a file (then pushed to Git) are a very common leak.

### Serverless

**Serverless** (also called Function as a Service, or **FaaS** — for example, AWS Lambda) lets you run small chunks of code that wake up only when something triggers them, do their job, then vanish. There are still servers underneath. *You* just don't manage them.

> 🔑 **In simple terms:** it's a motion-sensor light. It switches on when someone walks past, then goes dark again. You don't leave it running.

- **Wins:** the provider handles the OS patching and the scaling; you pay only when a function runs; and because each run is so short-lived, there's a smaller window for an attacker.
- **Risks:** you lose visibility (there's no permanent host to install a monitoring agent on), a function can be handed way too many permissions by mistake, and any code libraries it pulls in still need checking.

### Microservices

**Microservices** break one big program (a "monolith") into many small, independent services that talk to each other over the network — usually through **APIs** (Application Programming Interfaces — the "doors" services use to call each other).

> 🔑 **In simple terms:** instead of one giant department store, you've got a street of small specialist shops. Each shop runs on its own.

- **Wins:** you can update, scale, or secure one service without touching the others; and if one fails, you can keep the failure contained.
- **Risks:** far more traffic flowing *between* services (a bigger internal target), every API is a new front door to lock and check IDs at, and all those moving parts make the whole system harder to see at a glance.

### Network infrastructure choices

> 📺 **Watch this topic —** [Network Infrastructure Concepts (Professor Messer 3.1)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/network-infrastructure-concepts-sy0-701/)

- **Physical isolation / air-gapped.** An **air-gapped** system has *no* network cable or wireless link to untrusted networks at all — it's physically cut off. It's the strongest isolation, used for classified or critical systems. The downside: it's a pain to patch and update, and it can still be defeated by an infected USB stick or an insider. Think of a vault with no doors — but someone can still smuggle things in by hand.
- **Logical segmentation.** This splits one physical network into separate zones using **VLANs** (Virtual LANs — network zones created in software), subnets, and firewall rules. Think of fire doors inside a building: a fire (or an attacker) in one zone can't spread freely to the next — and it's far cheaper than physically separate networks.
- **Software-Defined Networking (SDN).** SDN splits the network's **control plane** (the brain that decides where traffic should go) from the **data plane** (the traffic actually moving), and runs all the decisions centrally in software. That makes the network fast to reprogram and easy to apply policy to. The catch: that central brain becomes one very tempting target to attack.

### On-premises

**On-prem** means you own and run the hardware in your own building. This is the "own a house" option.

- **Wins:** total control and full visibility; your data never leaves your walls (great when strict compliance rules apply).
- **Risks/costs:** *you* buy, power, cool, patch, and physically guard everything; growing capacity is slow and expensive; and if disaster strikes, recovery is entirely on you.

### Centralized vs. decentralized

- **Centralized:** all your control and data sit in one place — one data center, one management console. Easy to manage and watch consistently, but it's a **single point of failure** and one concentrated target. All the eggs in one basket.
- **Decentralized:** control and data are spread across many locations. More resilient (no single switch can kill it all) and often faster for local users, but harder to keep consistent, patch evenly, and monitor.

### Virtualization

**Virtualization** runs several **virtual machines (VMs)** — each one a full, separate operating system — on a single physical computer. A piece of software called a **hypervisor** manages them.

> 🔑 **In simple terms:** one building, divided into many self-contained apartments. Each apartment has its own walls, and one big landlord (the hypervisor) manages them all.

- **Wins:** you get more out of your hardware, snapshots and backups are easy, recovery is quick, and each VM is walled off from the others.
- **Risks:** **VM escape** (an attacker breaks out of one VM to attack the host or the neighboring VMs), **VM sprawl** (forgotten VMs pile up unpatched), and the hypervisor itself being a critical target — break it, and every VM on it is exposed.

### Containerization

**Containers** (for example, Docker) package an app together with *just* the bits it needs to run, and share the *host's* operating system underneath instead of each carrying their own. That makes them much lighter and faster to start than full VMs.

> 🔑 **In simple terms:** VMs are separate apartments, each with its own everything. Containers are more like cabins in a shared hostel — quicker and cheaper, but they share the building's plumbing (the host OS).

- **Wins:** portable, fast, resource-efficient, and they behave the same everywhere you run them.
- **Risks:** weaker isolation than VMs — since they share one OS kernel, a single kernel exploit can hit *all* of them — plus insecure or outdated base images, and misconfigured orchestration (the system that manages lots of containers, like Kubernetes).

> 🖼️ *Suggested image: side-by-side diagram — VMs (each with its own OS box on top of a hypervisor) vs containers (thin app boxes sharing one host OS kernel).*

### Internet of Things (IoT)

**IoT** means everyday objects with a network connection — cameras, thermostats, doorbells, sensors, smart TVs.

- **Risks:** their security is notoriously weak — default passwords, rare or nonexistent patches, and often no encryption. Hacked IoT devices have been rounded up into massive **botnets** (armies of remotely-controlled devices — see Mirai in Section 4). Best move: put them on their own separate network.

### Industrial Control Systems (ICS) / SCADA

**ICS** are systems that monitor and control physical industrial processes — power grids, water treatment, factories, oil pipelines. **SCADA** (Supervisory Control and Data Acquisition) is a common kind of ICS used to supervise equipment spread across large distances. **OT** (Operational Technology) is the umbrella term for this whole world of physical-process tech.

- **Why they're special:** they put **availability and safety** above everything — you can't just reboot a power plant to install a patch mid-shift. They run for *decades* on old, often-unpatchable equipment, and a breach can cause real physical damage or put lives at risk. They used to be air-gapped; now they're increasingly (and riskily) connected to networks.

### Real-Time Operating System (RTOS)

An **RTOS** is an operating system built to respond within a *guaranteed*, tiny time window — used where being "late" is as bad as being "wrong": car airbags, medical devices, aircraft, industrial controllers. Because hitting that timing (and staying small) comes first, security features often take a back seat — so an RTOS can be hard to harden or patch.

### Embedded systems

An **embedded system** is a computer built into a bigger device to do one specific job — the chip inside a printer, a router, a smart meter, or a car. They're purpose-built, low on resources, long-lived, and often ship with firmware (the built-in software) that's rarely — if ever — updated. That combination makes them a lasting risk.

### Architecture considerations (the trade-off checklist)

> 📺 **Watch this topic —** [Infrastructure Considerations (Professor Messer 3.1)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/infrastructure-considerations-sy0-701/)

CompTIA lists a set of **considerations** — the factors you weigh when choosing a model. This is prime exam material. Don't just skim the table; for each row, picture *why* the trade-off is there.

| Consideration | What it means | Example trade-off |
|---------------|---------------|-------------------|
| **Availability** | Is it up when needed? | Cloud offers high uptime SLAs; air-gapped may be hard to reach |
| **Resilience** | Does it survive failures/attacks? | Decentralized/multicloud survives an outage better than one data center |
| **Cost** | Upfront + ongoing expense | Cloud = pay-as-you-go (OpEx); on-prem = big upfront (CapEx) |
| **Responsiveness** | Speed/delay to users | Edge/decentralized reduces delay; a distant cloud region adds it |
| **Scalability** | Can it grow (or shrink) with demand? | Serverless/cloud scale instantly; on-prem needs new hardware |
| **Ease of deployment** | How fast to stand up? | IaC/cloud deploy in minutes; physical servers take weeks |
| **Risk transference** | Handing risk to another party | Cloud shifts some risk to the provider; insurance transfers financial risk |
| **Ease of recovery** | How fast to restore after failure | VM snapshots/cloud backups recover fast; ICS may not |
| **Patch availability** | Are fixes released and installable? | Mainstream OS patched constantly; abandoned IoT firmware isn't |
| **Inability to patch** | Systems that *can't* be updated | ICS/embedded/RTOS often can't be patched without downtime — use compensating controls |
| **Power** | Electrical needs/backup | On-prem needs UPS + generators; IoT sensors may be battery-limited |
| **Compute** | Processing power available | Cloud = near-unlimited; embedded/IoT = tiny, so heavy encryption may be impossible |

The takeaway: no single model wins every row. A model that's cheap and scalable (cloud) may cost you control; a model that's rock-solid and isolated (air-gapped ICS) may be nearly impossible to patch.

> 💡 **Tip:** "**Inability to patch**" is the recurring nightmare of ICS/SCADA, embedded, and RTOS devices. When you *can't* patch, you fall back to **compensating controls** — alternative protections like network segmentation, air-gapping, and heavy monitoring.

---

## 3. How It Works (Step by Step) ⚙️

Let's walk through the **cloud shared responsibility model** — the mechanism the exam cares about most — from top to bottom.

1. **Pick a service model.** IaaS, PaaS, or SaaS. This choice sets where the "responsibility line" sits.
2. **Provider secures below the line.** In every model, the provider always owns the **physical facility, hardware, and core network**. Call this "security *of* the cloud."
3. **The line moves up as you go IaaS → PaaS → SaaS.** With IaaS you still own the OS and everything above it. With SaaS the provider owns nearly everything — except your data and your accounts.
4. **You secure above the line.** Call this "security *in* the cloud": configure things correctly, apply the patches you still own, and lock down who has access.
5. **Two things are ALWAYS yours:** your **data** (classifying it, encrypting it, backing it up) and your **identity & access management** (who can log in and what they're allowed to do).
6. **Check the seam.** A misconfiguration on *your* layer — a storage bucket left public, an access role with too many permissions — is the #1 cause of cloud breaches, and it's squarely on your side of the line.

The diagram below stacks those layers. Read it top-down: the higher your service tier, the more layers the provider quietly takes off your plate.

```mermaid
flowchart TB
    subgraph CUST["CUSTOMER responsibility (varies by model)"]
        D["Data & information"]
        IAM["Identity & access management"]
        APP["Applications"]
        OS["Operating system & patches"]
    end
    subgraph PROV["PROVIDER responsibility (always)"]
        VIRT["Virtualization / hypervisor"]
        NET["Networking"]
        HW["Physical hardware"]
        FAC["Physical facility & datacenter"]
    end
    IaaS["IaaS: customer owns OS and up"] --> OS
    PaaS["PaaS: customer owns app and up"] --> APP
    SaaS["SaaS: customer owns data and access only"] --> D
    D --> IAM --> APP --> OS --> VIRT --> NET --> HW --> FAC
```

It also helps to see the *decision* as a flow. Given a new system, you answer a short set of questions to land on a model and its headline risk:

```mermaid
flowchart TD
    Start["New system to host"] --> Q1{"Own the hardware<br/>yourself?"}
    Q1 -->|Yes| OnPrem["On-prem — full control,<br/>you patch & guard everything"]
    Q1 -->|No| Q2{"How much do you<br/>want to manage?"}
    Q2 -->|"OS & up"| IaaS["IaaS — you own OS, apps, data"]
    Q2 -->|"Just the app"| PaaS["PaaS — you own app + data"]
    Q2 -->|"Nothing but data/accounts"| SaaS["SaaS — you own data + IAM only"]
    OnPrem --> Seam["Always yours: data + identity/access"]
    IaaS --> Seam
    PaaS --> Seam
    SaaS --> Seam
    Seam --> Verify["Audit config & permissions<br/>before go-live"]
```

> 🔑 **Key idea:** Read the responsibility model top-down. The higher the service tier (SaaS), the more the provider covers — but **data and access never leave the customer's hands**.

---

## 4. Real-World Examples 🌍

Before the stories, here's a timeline of how the headline incidents in this objective actually unfolded. Each one is a lesson in a different model's weak spot.

```mermaid
timeline
    title Architecture-model incidents & lessons
    2010 : Stuxnet crosses an air gap via USB : ICS/SCADA breaches can cause physical harm
    2016 : Mirai enslaves default-password IoT : Weak IoT defaults scale into huge botnets
    Ongoing : Public cloud buckets left open : Most cloud breaches are customer misconfig
```

**1. The Mirai botnet (IoT, 2016).** Attackers scanned the internet for IoT devices — cameras, DVRs, routers — still using their factory-default usernames and passwords. They took over hundreds of thousands of them, herded them into the **Mirai** botnet, and used that army to launch one of the largest DDoS attacks ever, knocking major websites offline. *Lesson:* IoT's weak defaults and missing patches turn it into a mass-scale liability. Change the defaults, put IoT on its own network, and switch off any services you don't use.

**2. Stuxnet (ICS/SCADA, ~2010).** A highly sophisticated worm targeted the **SCADA/PLC** systems controlling uranium centrifuges. It spread on infected USB drives to jump the **air gap**. Once inside, it quietly sped the centrifuges up and slowed them down while showing operators normal readings — causing real physical damage. *Lesson:* an air gap is not invincible, and an ICS breach can cause real-world, physical harm.

**3. Cloud misconfiguration breaches (ongoing).** Countless data leaks trace back to a single **misconfigured cloud storage bucket** left readable by the public, or an access role with far too many permissions. The provider's own infrastructure was never breached — the *customer's* side of the shared responsibility line was. *Lesson:* most cloud breaches are configuration mistakes on the customer's layer, not provider failures.

---

## 5. Tools of the Trade 🧰

**Terraform (IaC).** Declares infrastructure in code so it's consistent and reviewable.
```hcl
# A tightly-scoped security group — reviewed before it ever deploys
resource "aws_security_group" "web" {
  name = "web-sg"
  ingress {
    from_port   = 443              # HTTPS only
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  # No port 22 to the world — SSH stays private
}
```
The whole team can peer-review this change *before* it ever touches production. That's the security value of IaC.

**Docker (containerization).** Packages an app with its dependencies.
```bash
# Scan an image for known vulnerabilities BEFORE running it
docker scout cves nginx:latest
```
Always pull images from trusted sources and scan them first. A vulnerable base image compromises every container built on top of it.

**VLAN configuration (logical segmentation).** Isolates traffic on shared hardware.
```
switch(config)# vlan 40
switch(config-vlan)# name IOT_DEVICES        ! quarantine IoT on its own VLAN
switch(config)# interface gig0/5
switch(config-if)# switchport access vlan 40
```
Putting IoT on its own VLAN means a hacked camera can't reach your servers.

**Cloud IAM policy (access management — always your job).** Enforces least privilege (giving each account only the access it truly needs).
```json
{
  "Effect": "Allow",
  "Action": ["s3:GetObject"],
  "Resource": "arn:aws:s3:::reports-bucket/*"
}
```
This role can *read* one bucket and nothing else — the exact opposite of the over-permissive roles behind so many breaches.

---

## 6. Hands-On / Practice 🧪

> 🔒 **Scope note:** This is a paper/design exercise — no live systems required. If you do build anything, use a personal free-tier cloud account or a local lab only.

**Level-2 challenge — design and defend an architecture.** You've been asked to host a new customer-facing web app for a retail startup. Work through these steps in order, adapting as you go, and finish with a validation check.

**Step 1 — Choose a hosting model.** The startup has no data center and needs to launch fast and scale for holiday spikes. *Pick a model and justify it against the considerations.*
> *Sample answer:* **Cloud (IaaS or PaaS)** — wins on ease of deployment, scalability, and cost (pay-as-you-go OpEx, no upfront hardware). Trade-off: you accept shared responsibility and must lock down your own layer.

**Step 2 — Split the app.** Should this be a monolith or microservices? *Decide and note one security cost.*
> *Sample answer:* **Microservices** so checkout and catalog can scale independently. Security cost: more internal APIs to authenticate and more traffic between services to monitor.

**Step 3 — Segment the network.** The app also uses in-store IoT sensors. *Where do they go?*
> *Sample answer:* Put IoT on a **separate VLAN/subnet** with firewall rules blocking it from the app and payment systems — logical segmentation to contain a weak device.

**Step 4 — Assign responsibility.** For your chosen cloud model, *list two things that are still YOUR job.*
> *Sample answer:* **Data** (encrypt at rest, classify, back up) and **identity/access** (least-privilege IAM). Always the customer's, in every model.

**Step 5 — Validation check (the level-2 requirement).** Review your design against three considerations and confirm each is met. *Which single misconfiguration would most likely breach you?*
> *Sample answer:* A **publicly exposed storage bucket** or an over-permissive IAM role — a customer-side mistake. Validate by auditing bucket/ACL permissions and running least-privilege checks *before* go-live.

**Self-check:** Can you now defend *why* you rejected on-prem (slow to scale, high upfront cost, disaster-recovery burden) and air-gapping (impossible for a public web app)? If yes, you've hit the level-2 bar.

---

## 7. Pitfalls & Best Practices ⚠️

**Cloud**
- ❌ Assuming the provider secures everything — misreading the shared responsibility line.
- ✅ Always own your **data** and **IAM**; audit configurations continuously; demand SOC 2 / SLAs from vendors.

**Hybrid & third-party**
- ❌ Rules that don't match across on-prem and cloud; ignoring the vendor supply chain.
- ✅ Enforce the same policy on both sides; secure the link (private connection/VPN); vet vendors in the contract.

**IaC & serverless**
- ❌ Hard-coding secrets into templates and pushing them to Git; giving functions too many permissions.
- ✅ Use a secrets manager; peer-review templates; apply least privilege to every function.

**Containers & virtualization**
- ❌ Running unscanned/outdated base images; forgotten unpatched VMs (sprawl); trusting a container's isolation as if it were a VM.
- ✅ Scan images, patch hosts and hypervisors, retire unused VMs, and harden the orchestrator.

**IoT / ICS / embedded / RTOS**
- ❌ Leaving default credentials in place; wiring unpatchable OT straight into the corporate network.
- ✅ Change defaults, **segment or air-gap**, monitor heavily, and use **compensating controls** wherever patching isn't possible.

**General architecture**
- ❌ Optimizing for cost or scalability while ignoring resilience and recoverability.
- ✅ Balance the whole considerations list; avoid single points of failure; design recovery in from day one.

---

## 8. Key Terms 🔑

These are the terms most likely to show up on the exam. Cover the right column and try to define each from memory.

| Term | Definition |
|------|------------|
| **Shared responsibility model** | The split of security duties between a cloud provider and its customer; the line shifts with IaaS/PaaS/SaaS. |
| **IaaS / PaaS / SaaS** | Infrastructure / Platform / Software as a Service; ascending tiers where the provider handles progressively more. |
| **Hybrid cloud** | A mix of on-premises and cloud (or multiple clouds) resources working together. |
| **IaC (Infrastructure as Code)** | Defining infrastructure in machine-readable files for repeatable, reviewable deployment. |
| **Serverless / FaaS** | Running event-triggered code without managing the underlying servers. |
| **Microservices** | An app built as many small, independently deployable services that talk via APIs. |
| **Air-gapped** | Physically isolated from untrusted networks; no network path in or out. |
| **Logical segmentation** | Dividing one physical network into isolated zones with VLANs/subnets/firewalls. |
| **SDN (Software-Defined Networking)** | Separating the network control plane from the data plane, managed centrally in software. |
| **On-premises** | Infrastructure you own and run in your own facility. |
| **Virtualization / hypervisor** | Running multiple guest VMs on one physical host, managed by a hypervisor. |
| **VM escape** | Breaking out of a guest VM to attack the host or neighboring VMs. |
| **Containerization** | Packaging apps with their dependencies, sharing the host OS kernel (e.g., Docker). |
| **IoT (Internet of Things)** | Everyday networked devices, often with weak, rarely-patched security. |
| **ICS / SCADA** | Industrial Control Systems / Supervisory Control and Data Acquisition; systems running physical industrial processes. |
| **OT (Operational Technology)** | The umbrella term for hardware/software that controls physical processes. |
| **RTOS (Real-Time Operating System)** | An OS that guarantees responses within strict time limits. |
| **Embedded system** | A dedicated-purpose computer built into a larger device. |
| **Risk transference** | Handing risk to another party (e.g., a cloud provider or an insurer). |
| **Compensating control** | An alternative safeguard used when the primary control (like patching) isn't possible. |

---

## 9. Summary & Takeaways ✅

- **Architecture model = the shape of a system.** Each model trades security properties (availability, resilience, cost, patchability, scalability) against each other — there's no universally "best" one.
- In the **cloud**, the **shared responsibility model** rules everything; the responsibility line rises IaaS → PaaS → SaaS, but **data and identity/access are ALWAYS the customer's**.
- **IaC, serverless, microservices, and containers** boost speed and scalability, but each adds its own risk — copied mistakes, lost visibility, more APIs, and weaker isolation.
- **Segmentation** matters: air-gapping is strongest but hard to maintain; logical segmentation (VLANs/SDN) contains breaches affordably; SDN centralizes control at the cost of a prime target.
- **ICS/SCADA, IoT, embedded, and RTOS** share one core problem — the **inability to patch** — so lean on segmentation, air-gapping, and compensating controls.
- Memorize the **considerations checklist** (availability, resilience, cost, responsiveness, scalability, ease of deployment, risk transference, ease of recovery, patch availability, inability to patch, power, compute) — the exam builds scenarios around them.
- Most cloud breaches are **customer-side misconfigurations**, not provider failures.

**Further reading:** CompTIA Security+ SY0-701 Objective 3.1; NIST SP 800-145 (*The NIST Definition of Cloud Computing*); NIST SP 800-82 (*Guide to Operational Technology / ICS Security*); NIST SP 800-190 (*Application Container Security Guide*).

> 📝 **Exam tip:** When a question describes an unpatchable device (ICS, medical, embedded, legacy OT), the right answer is almost always **isolate/segment it and add monitoring (compensating controls)** — not "patch it."

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** In the cloud shared responsibility model, which two things are ALWAYS the customer's responsibility no matter the service tier?

- A. Physical hardware and networking
- B. Data and identity/access management
- C. Virtualization and the facility
- D. The hypervisor and core network

<details><summary>Answer</summary>

**B.** The notes stress that data and identity/access management never leave the customer's hands; the other options are always provider-owned.

</details>

**Q2.** What does an air-gapped system have?

- A. A dedicated encrypted VPN link to untrusted networks
- B. No network cable or wireless link to untrusted networks at all
- C. A Layer 7 firewall between it and the internet
- D. A hypervisor isolating it from other VMs

<details><summary>Answer</summary>

**B.** Air-gapped means physically cut off with no network path in or out; it is the strongest isolation.

</details>

**Q3.** Which tool is given as an example of serverless / Function as a Service?

- A. Docker
- B. Terraform
- C. AWS Lambda
- D. Kubernetes

<details><summary>Answer</summary>

**C.** The notes name AWS Lambda as the FaaS/serverless example; Docker and Terraform are containerization and IaC.

</details>

**Q4.** In virtualization, what software manages the multiple virtual machines on one physical host?

- A. The orchestrator
- B. The hypervisor
- C. The supplicant
- D. The reverse proxy

<details><summary>Answer</summary>

**B.** A hypervisor manages the guest VMs, each a full separate OS, on a single physical computer.

</details>

**Q5.** According to the notes, what is the umbrella term (OT) for the whole world of physical-process technology like ICS and SCADA?

- A. Internet of Things
- B. Operational Technology
- C. Real-Time Operating System
- D. Embedded systems

<details><summary>Answer</summary>

**B.** OT stands for Operational Technology, the umbrella term covering ICS/SCADA and related physical-process tech.

</details>

### 🟡 Medium

**Q6.** As you move from IaaS to PaaS to SaaS, how does the responsibility line shift?

- A. The customer takes over progressively more layers
- B. The provider takes over progressively more layers
- C. The line stays fixed regardless of tier
- D. Only the networking layer changes hands

<details><summary>Answer</summary>

**B.** The further down the tiers you go, the more the provider manages; only data and access always stay with the customer.

</details>

**Q7.** Why are containers described as having weaker isolation than VMs?

- A. They each carry their own full operating system
- B. They share the host's OS kernel, so one kernel exploit can hit all of them
- C. They require a hypervisor that is a single point of failure
- D. They cannot be scanned for vulnerabilities

<details><summary>Answer</summary>

**B.** Containers share the host OS kernel, so a single kernel exploit can affect all of them, unlike fully-walled-off VMs.

</details>

**Q8.** What is the security trade-off of Software-Defined Networking (SDN)?

- A. It cannot apply policy consistently
- B. It is slow to reprogram the network
- C. The central control-plane brain becomes one very tempting target
- D. It requires physically separate networks per zone

<details><summary>Answer</summary>

**C.** SDN centralizes decisions in software, making the network fast to reprogram but concentrating risk in that central control plane.

</details>

**Q9.** Why do ICS/SCADA systems prioritize availability and safety over patching?

- A. They have unlimited compute for encryption
- B. You cannot just reboot a power plant to install a patch mid-shift, and a breach can cause physical harm
- C. They are always air-gapped and immune to attack
- D. They use serverless architecture that patches itself

<details><summary>Answer</summary>

**B.** ICS run critical physical processes for decades on often-unpatchable gear, so availability/safety comes first and breaches can cause real physical damage.

</details>

**Q10.** In a hybrid cloud setup, where does the notes say the dangerous part usually is?

- A. Inside the provider's data center
- B. At the seams where the two worlds join
- C. In the customer's IAM policies only
- D. In the version-control system

<details><summary>Answer</summary>

**B.** The seams — where on-prem meets cloud — are where mismatched rules, dual logins, and control-ownership confusion create weakness.

</details>

### 🔴 Difficult

**Q11.** A company suffers a data leak. Investigation shows the provider's infrastructure was never breached — a storage bucket was left publicly readable. Under the shared responsibility model, whose failure is this?

- A. The provider's, for not securing the facility
- B. The customer's, because configuration of their layer is their responsibility
- C. Shared equally, so neither is at fault
- D. The network carrier's

<details><summary>Answer</summary>

**B.** A misconfigured bucket is on the customer's side of the line; the notes call customer-side misconfiguration the #1 cause of cloud breaches.

</details>

**Q12.** You must host a legacy medical device with an RTOS that the vendor no longer patches. What is the recommended approach?

- A. Replace it immediately with a patched cloud service
- B. Apply a modern OS patch to the RTOS
- C. Isolate/segment it and add heavy monitoring as compensating controls
- D. Expose it to the internet so it can auto-update

<details><summary>Answer</summary>

**C.** When you can't patch, fall back to compensating controls — segmentation, air-gapping, and heavy monitoring.

</details>

**Q13.** A retail startup with no data center needs to launch fast and scale for holiday spikes. Which model best fits, and what is the main trade-off?

- A. On-prem — total control, but slow to scale
- B. Air-gapped — strongest isolation, but impossible for a public web app
- C. Cloud (IaaS/PaaS) — fast deployment and scalability, but you accept shared responsibility
- D. Decentralized on-prem — resilient, but high upfront CapEx

<details><summary>Answer</summary>

**C.** Cloud wins on ease of deployment, scalability, and pay-as-you-go cost; the trade-off is accepting the shared responsibility model and locking down your own layer.

</details>

**Q14.** The Stuxnet incident is used to teach which specific lesson about architecture?

- A. Weak IoT defaults scale into huge botnets
- B. An air gap is not invincible and an ICS breach can cause real physical harm
- C. Most cloud breaches are provider failures
- D. Containers share a kernel and spread exploits

<details><summary>Answer</summary>

**B.** Stuxnet crossed an air gap via infected USB drives and physically damaged centrifuges, showing air gaps aren't invincible and ICS breaches can cause physical harm.

</details>

**Q15.** From the considerations checklist, which pairing correctly matches a consideration to its example trade-off?

- A. Cost → cloud is a big upfront CapEx expense
- B. Resilience → decentralized/multicloud survives an outage better than one data center
- C. Scalability → on-prem scales instantly
- D. Ease of recovery → ICS recovers fastest of all

<details><summary>Answer</summary>

**B.** The notes pair resilience with decentralized/multicloud surviving outages; cloud is OpEx (not upfront CapEx), on-prem needs new hardware to scale, and ICS may not recover fast.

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
