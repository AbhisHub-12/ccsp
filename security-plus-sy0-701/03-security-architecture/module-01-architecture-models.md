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

An **architecture model** is just the big-picture *shape* of how a system is built and where it runs. Do you own the servers and keep them in a locked room down the hall? Do you rent them from Amazon or Google over the internet? Do you chop one big application into dozens of tiny pieces? Do you run code on a coffee machine, a factory robot, or a pacemaker? Each of those is a different architecture model, and each one changes *what you have to secure and who is responsible for securing it*.

Think of housing. You can **own a house** (you fix the roof, you buy the locks, you pay for everything — but it's totally yours). You can **rent an apartment** (the landlord handles the building's plumbing and roof, but *you* still lock your own door). You can **stay in a hotel** (they do almost everything; you just don't leave your laptop in the lobby). Cloud computing works exactly like this: depending on the service, the provider handles more or less of the security, and *you* handle the rest. Getting that split wrong is one of the most common ways real companies get breached.

Security+ Objective 3.1 asks you to compare these models and reason about their **security implications**. Nobody expects you to configure them all — the exam wants you to know *why* one model is more resilient, cheaper, easier to patch, or riskier than another.

> 🔑 **Key idea:** There is no "most secure" architecture. Every model trades one property for another — cheaper often means less control; more scalable often means a bigger attack surface. Security architecture is the art of choosing trade-offs on purpose.

---

## 2. Core Concepts 📚

### Cloud computing

> 📺 **Watch this topic —** [Cloud Infrastructures (Professor Messer 3.1)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/cloud-infrastructures-sy0-701/)

**Cloud** means renting computing (servers, storage, databases, software) from a provider over the internet, paying only for what you use. Instead of buying hardware, you spin resources up on demand.

The single most important security concept here is the **shared responsibility model**: the cloud provider secures *some* layers, and you (the customer) secure the rest. The split depends on the service tier:

| Model | You manage | Provider manages | Everyday analogy |
|-------|-----------|------------------|------------------|
| **IaaS** (Infrastructure as a Service) | OS, patches, apps, data, access | Physical hardware, virtualization, network, facility | Renting an empty apartment — you furnish it |
| **PaaS** (Platform as a Service) | Your app code, your data, access | Everything up to the runtime/OS | Renting a furnished apartment |
| **SaaS** (Software as a Service) | Your data, your user accounts/access | Almost everything else | Staying in a hotel room |

> 📝 **Exam tip:** No matter the model, **the customer is ALWAYS responsible for their own data and identity/access management**. "The cloud provider handles all my security" is a classic wrong answer.

**Hybrid considerations.** A **hybrid** deployment mixes on-premises systems with cloud (or mixes multiple clouds — "multicloud"). It's flexible, but the *seams* between environments are dangerous: inconsistent policies, extra data-in-transit crossing the public internet, duplicated identity systems, and confusion over which side owns a control. Secure the connection (VPN or dedicated private link) and enforce **consistent** policy on both sides.

**Third-party vendors.** Using the cloud means trusting the provider *and* the chain of vendors behind it. This is **supply-chain / third-party risk**: their breach can become your breach. Manage it with contracts, **SLAs** (service-level agreements), the provider's audit reports (e.g., **SOC 2**, ISO 27001), and clear data-ownership and exit terms.

### Infrastructure as Code (IaC)

> 📺 **Watch this topic —** [Other Infrastructure Concepts (Professor Messer 3.1)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/other-infrastructure-concepts-sy0-701/)

**IaC** means defining your infrastructure in *machine-readable files* (e.g., Terraform, CloudFormation) instead of clicking buttons in a console. Running the file builds identical servers, networks, and firewall rules every time.

- **Security wins:** consistency (no "snowflake" servers that drift out of policy), version control, peer review, and repeatable, auditable changes.
- **Security risks:** a mistake in the template is *replicated everywhere*, and secrets accidentally hard-coded into a file (then pushed to Git) are a very common leak.

### Serverless

**Serverless** (a.k.a. Function as a Service, FaaS — e.g., AWS Lambda) lets you run small chunks of code that spin up only when triggered, then vanish. There are still servers; *you* just don't manage them.

- **Wins:** the provider handles OS patching and scaling; you pay only per execution; the tiny lifespan reduces the attack window.
- **Risks:** you lose visibility (no host to run an agent on), functions can be misconfigured with excessive IAM permissions, and dependencies in the function's code still need vetting.

### Microservices

**Microservices** break one large ("monolithic") application into many small, independent services that talk to each other over the network (usually via **APIs**).

- **Wins:** you can update, scale, and secure one service without touching the rest; a failure can be isolated.
- **Risks:** far more network traffic *between* services (a bigger internal attack surface), every API is a new front door to secure and authenticate, and complexity makes it harder to see the whole picture.

### Network infrastructure choices

> 📺 **Watch this topic —** [Network Infrastructure Concepts (Professor Messer 3.1)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/network-infrastructure-concepts-sy0-701/)

- **Physical isolation / air-gapped.** An **air-gapped** system has *no* network connection to untrusted networks at all — physically separate. It's the strongest isolation (used for classified or critical systems) but painful to patch and update, and still defeatable via infected USB drives or insiders.
- **Logical segmentation.** Dividing one physical network into isolated zones using **VLANs**, subnets, and firewall rules. It contains breaches (an attacker in one zone can't freely reach another) at far lower cost than physical separation.
- **Software-Defined Networking (SDN).** Separates the network's **control plane** (decisions about where traffic goes) from the **data plane** (the traffic itself), managing everything centrally in software. It enables fast, programmable, policy-driven networks — but that central controller becomes a high-value single point of attack.

### On-premises

**On-prem** means you own and run the hardware in your own facility.

- **Wins:** total control and full visibility; data never leaves your walls (great for strict compliance).
- **Risks/costs:** *you* buy, power, cool, patch, and physically guard everything; scaling is slow and expensive; and disaster recovery is on you.

### Centralized vs. decentralized

- **Centralized:** all control/data sits in one place (one data center, one management console). Easy to manage and monitor consistently, but it's a **single point of failure** and a concentrated target.
- **Decentralized:** control/data is spread across many locations. More resilient (no single kill-switch) and can be faster for local users, but harder to keep consistent, patch uniformly, and monitor.

### Virtualization

**Virtualization** runs multiple **virtual machines (VMs)** — each a full guest OS — on one physical host, managed by a **hypervisor**.

- **Wins:** efficient hardware use, easy snapshots/backups, quick recovery, and isolation between VMs.
- **Risks:** **VM escape** (breaking out of a guest to attack the host or other VMs), **VM sprawl** (forgotten, unpatched VMs), and the hypervisor itself as a critical target.

### Containerization

**Containers** (e.g., Docker) package an app with just its dependencies and share the *host's* OS kernel — lighter and faster to start than full VMs.

- **Wins:** portable, fast, resource-efficient, and consistent across environments.
- **Risks:** weaker isolation than VMs (they share one kernel — a kernel exploit can affect all containers), insecure or outdated base images, and orchestration (e.g., Kubernetes) misconfiguration.

### Internet of Things (IoT)

**IoT** is everyday devices with network connectivity — cameras, thermostats, doorbells, sensors, smart TVs.

- **Risks:** notoriously weak security — default passwords, rare or no patches, and often no encryption. Compromised IoT devices have been herded into massive **botnets** (see Mirai in Section 4). Segment them onto their own network.

### Industrial Control Systems (ICS) / SCADA

**ICS** systems monitor and control physical industrial processes (power grids, water treatment, factories, oil pipelines). **SCADA** (Supervisory Control and Data Acquisition) is a common type of ICS used to supervise geographically spread equipment. **OT** (Operational Technology) is the umbrella term for this world.

- **Why special:** they prioritize **availability and safety** above all (you can't reboot a power plant for a patch mid-shift), they run for *decades* on legacy, often-unpatchable equipment, and a breach can cause physical damage or endanger lives. Historically air-gapped, now increasingly (and riskily) networked.

### Real-Time Operating System (RTOS)

An **RTOS** is an OS built to respond within a *guaranteed*, tiny time window — used where late is as bad as wrong (car airbags, medical devices, aircraft, industrial controllers). Security features often take a back seat to timing determinism and small size, so they can be hard to harden or patch.

### Embedded systems

An **embedded system** is a computer built into a larger device to do one dedicated job — the chip in a printer, router, smart meter, or car. They're purpose-built, resource-constrained, long-lived, and frequently ship with firmware that's rarely (if ever) updated, making them a persistent risk.

### Architecture considerations (the trade-off checklist)

> 📺 **Watch this topic —** [Infrastructure Considerations (Professor Messer 3.1)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/infrastructure-considerations-sy0-701/)

CompTIA lists a set of **considerations** you weigh when choosing a model. Learn these — they're prime exam material.

| Consideration | What it means | Example trade-off |
|---------------|---------------|-------------------|
| **Availability** | Is it up when needed? | Cloud offers high uptime SLAs; air-gapped may be hard to reach |
| **Resilience** | Does it survive failures/attacks? | Decentralized/multicloud survives an outage better than one data center |
| **Cost** | Capital + operating expense | Cloud = pay-as-you-go (OpEx); on-prem = big upfront (CapEx) |
| **Responsiveness** | Speed/latency to users | Edge/decentralized reduces latency; distant cloud region adds it |
| **Scalability** | Can it grow (or shrink) with demand? | Serverless/cloud scale instantly; on-prem needs new hardware |
| **Ease of deployment** | How fast to stand up? | IaC/cloud deploy in minutes; physical servers take weeks |
| **Risk transference** | Shifting risk to another party | Cloud shifts some risk to the provider; insurance transfers financial risk |
| **Ease of recovery** | How fast to restore after failure | VM snapshots/cloud backups recover fast; ICS may not |
| **Patch availability** | Are fixes released and installable? | Mainstream OS patched constantly; abandoned IoT firmware isn't |
| **Inability to patch** | Systems that *can't* be updated | ICS/embedded/RTOS often can't be patched without downtime — use compensating controls |
| **Power** | Electrical needs/resilience | On-prem needs UPS + generators; IoT sensors may be battery-limited |
| **Compute** | Processing capacity available | Cloud = near-unlimited; embedded/IoT = tiny, so heavy crypto may be impossible |

> 💡 **Tip:** "**Inability to patch**" is the recurring nightmare of ICS/SCADA, embedded, and RTOS devices. When you *can't* patch, you fall back to **compensating controls**: network segmentation, air-gapping, and strict monitoring.

---

## 3. How It Works (Step by Step) ⚙️

Let's walk the **cloud shared responsibility model** — the mechanism the exam cares about most — from top to bottom.

1. **Pick a service model.** IaaS, PaaS, or SaaS. This choice sets the "responsibility line."
2. **Provider secures below the line.** No matter the model, the provider always owns the **physical facility, hardware, and core network** ("security *of* the cloud").
3. **The line moves up as you move IaaS → PaaS → SaaS.** With IaaS you still own the OS and up; with SaaS the provider owns nearly everything except your data and accounts.
4. **You secure above the line** ("security *in* the cloud"): configure it correctly, apply patches you still own, and lock down access.
5. **Two things are ALWAYS yours:** your **data** (classification, encryption, backups) and your **identity & access management** (who can log in and do what).
6. **Verify the seam.** Misconfiguration at your layer — a public S3 bucket, an over-permissive IAM role — is the #1 cause of cloud breaches, and it's on *your* side of the line.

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

> 🔑 **Key idea:** Read the model top-down. The higher the service tier (SaaS), the more the provider covers — but **data and access never leave the customer's hands**.

---

## 4. Real-World Examples 🌍

**1. The Mirai botnet (IoT, 2016).** Attackers scanned the internet for IoT devices — cameras, DVRs, routers — still using factory-default usernames and passwords. They enslaved hundreds of thousands of them into the **Mirai** botnet and launched one of the largest DDoS attacks ever seen, knocking major websites offline. *Lesson:* IoT's weak defaults and missing patches make it a mass-scale liability. Change defaults, segment IoT, and disable unused services.

**2. Stuxnet (ICS/SCADA, ~2010).** A highly sophisticated worm targeted the **SCADA/PLC** systems controlling uranium centrifuges, spreading via infected USB drives to cross the **air gap**. It subtly sped up and slowed the centrifuges while showing operators normal readings, causing real physical damage. *Lesson:* air-gapping is not invincible; ICS breaches can cause kinetic, real-world harm.

**3. Cloud misconfiguration breaches (ongoing).** Countless data leaks trace back to a single **misconfigured cloud storage bucket** left publicly readable, or an over-permissive access role. The provider's infrastructure was never breached — the *customer's* side of the shared responsibility line was. *Lesson:* most cloud breaches are configuration mistakes on the customer's layer, not provider failures.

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
The whole team can peer-review this diff *before* it touches production — that's the security value of IaC.

**Docker (containerization).** Packages an app with its dependencies.
```bash
# Scan an image for known vulnerabilities BEFORE running it
docker scout cves nginx:latest
```
Always pull from trusted registries and scan images — a vulnerable base image compromises every container built on it.

**VLAN configuration (logical segmentation).** Isolates traffic on shared hardware.
```
switch(config)# vlan 40
switch(config-vlan)# name IOT_DEVICES        ! quarantine IoT on its own VLAN
switch(config)# interface gig0/5
switch(config-if)# switchport access vlan 40
```
Putting IoT on its own VLAN means a compromised camera can't reach your servers.

**Cloud IAM policy (access management — always your job).** Enforces least privilege.
```json
{
  "Effect": "Allow",
  "Action": ["s3:GetObject"],
  "Resource": "arn:aws:s3:::reports-bucket/*"
}
```
This role can *read* one bucket and nothing else — the opposite of the over-permissive roles behind so many breaches.

---

## 6. Hands-On / Practice 🧪

> 🔒 **Scope note:** This is a paper/design exercise — no live systems required. If you do build anything, use a personal free-tier cloud account or a local lab only.

**Level-2 challenge — design and defend an architecture.** You've been asked to host a new customer-facing web app for a retail startup. Chain these steps, adapting as you go, and finish with a validation check.

**Step 1 — Choose a hosting model.** The startup has no data center and needs to launch fast and scale for holiday spikes. *Pick a model and justify it against the considerations.*
> *Sample answer:* **Cloud (IaaS or PaaS)** — wins on ease of deployment, scalability, and cost (OpEx, no upfront hardware). Trade-off: you accept shared responsibility and must lock down your own layer.

**Step 2 — Split the app.** Should this be a monolith or microservices? *Decide and note one security cost.*
> *Sample answer:* **Microservices** for independent scaling of the checkout vs. catalog. Security cost: more internal APIs to authenticate and more east-west traffic to monitor.

**Step 3 — Segment the network.** The app also uses in-store IoT sensors. *Where do they go?*
> *Sample answer:* Put IoT on a **separate VLAN/subnet** with firewall rules blocking it from the app and payment systems — logical segmentation to contain a weak device.

**Step 4 — Assign responsibility.** For your chosen cloud model, *list two things that are still YOUR job.*
> *Sample answer:* **Data** (encrypt at rest, classify, back up) and **identity/access** (least-privilege IAM). Always the customer's, in every model.

**Step 5 — Validation check (the level-2 requirement).** Review your design against three considerations and confirm each is met. *Which single misconfiguration would most likely breach you?*
> *Sample answer:* A **publicly exposed storage bucket** or over-permissive IAM role — a customer-side mistake. Validate by auditing bucket/ACL permissions and running least-privilege checks *before* go-live.

**Self-check:** Could you now defend *why* you rejected on-prem (slow to scale, high CapEx, DR burden) and air-gapping (impossible for a public web app)? If yes, you've hit the level-2 bar.

---

## 7. Pitfalls & Best Practices ⚠️

**Cloud**
- ❌ Assuming the provider secures everything — misreading the shared responsibility line.
- ✅ Always own your **data** and **IAM**; audit configurations continuously; demand SOC 2 / SLAs from vendors.

**Hybrid & third-party**
- ❌ Inconsistent policy across on-prem and cloud; ignoring the vendor supply chain.
- ✅ Enforce uniform policy both sides; secure the link (private connection/VPN); vet vendors contractually.

**IaC & serverless**
- ❌ Hard-coding secrets into templates and pushing them to Git; giving functions excessive permissions.
- ✅ Use a secrets manager; peer-review templates; apply least privilege to every function.

**Containers & virtualization**
- ❌ Running unscanned/outdated base images; forgotten unpatched VMs (sprawl); trusting container isolation like a VM.
- ✅ Scan images, patch hosts and hypervisors, decommission unused VMs, harden the orchestrator.

**IoT / ICS / embedded / RTOS**
- ❌ Leaving default credentials; connecting unpatchable OT straight to the corporate network.
- ✅ Change defaults, **segment or air-gap**, monitor heavily, and use **compensating controls** where patching is impossible.

**General architecture**
- ❌ Optimizing for cost or scalability while ignoring resilience and recoverability.
- ✅ Balance the full considerations list; avoid single points of failure; design recovery in from day one.

---

## 8. Key Terms 🔑

**Shared responsibility model** — the division of security duties between a cloud provider and its customer; the split shifts with IaaS/PaaS/SaaS.
**IaaS / PaaS / SaaS** — Infrastructure / Platform / Software as a Service; ascending tiers where the provider handles progressively more.
**Hybrid cloud** — a mix of on-premises and cloud (or multiple clouds) resources working together.
**IaC (Infrastructure as Code)** — defining infrastructure in machine-readable files for repeatable, reviewable deployment.
**Serverless / FaaS** — running event-triggered code without managing the underlying servers.
**Microservices** — an app built as many small, independently deployable services communicating via APIs.
**Air-gapped** — physically isolated from untrusted networks; no network path in or out.
**Logical segmentation** — dividing one physical network into isolated zones with VLANs/subnets/firewalls.
**SDN (Software-Defined Networking)** — separating the network control plane from the data plane, managed centrally in software.
**On-premises** — infrastructure owned and operated in your own facility.
**Virtualization / hypervisor** — running multiple guest VMs on one physical host via a hypervisor.
**VM escape** — breaking out of a guest VM to attack the host or neighboring VMs.
**Containerization** — packaging apps with dependencies sharing the host OS kernel (e.g., Docker).
**IoT (Internet of Things)** — everyday networked devices, often with weak, rarely-patched security.
**ICS / SCADA** — Industrial Control Systems / Supervisory Control and Data Acquisition; systems running physical industrial processes.
**OT (Operational Technology)** — the umbrella term for hardware/software that controls physical processes.
**RTOS (Real-Time Operating System)** — an OS guaranteeing responses within strict time limits.
**Embedded system** — a dedicated-purpose computer built into a larger device.
**Risk transference** — shifting risk to another party (e.g., a cloud provider or insurer).
**Compensating control** — an alternative safeguard used when the primary control (like patching) isn't possible.

---

## 9. Summary & Takeaways ✅

- **Architecture model = the shape of a system**; each model trades security properties (availability, resilience, cost, patchability, scalability) against each other — there's no universally "best" one.
- In the **cloud**, the **shared responsibility model** rules everything; the responsibility line rises IaaS → PaaS → SaaS, but **data and identity/access are ALWAYS the customer's**.
- **IaC, serverless, microservices, and containers** boost speed and scalability but each add distinct risks — replicated mistakes, lost visibility, more APIs, and weaker isolation.
- **Segmentation** matters: air-gapping is strongest but hard to maintain; logical segmentation (VLANs/SDN) contains breaches affordably; SDN centralizes control at the cost of a prime target.
- **ICS/SCADA, IoT, embedded, and RTOS** share a core problem — the **inability to patch** — so lean on segmentation, air-gapping, and compensating controls.
- Memorize the **considerations checklist** (availability, resilience, cost, responsiveness, scalability, ease of deployment, risk transference, ease of recovery, patch availability, inability to patch, power, compute) — the exam frames scenarios around them.
- Most cloud breaches are **customer-side misconfigurations**, not provider failures.

**Further reading:** CompTIA Security+ SY0-701 Objective 3.1; NIST SP 800-145 (*The NIST Definition of Cloud Computing*); NIST SP 800-82 (*Guide to Operational Technology / ICS Security*); NIST SP 800-190 (*Application Container Security Guide*).

> 📝 **Exam tip:** When a question describes an unpatchable device (ICS, medical, embedded, legacy OT), the right answer is almost always **isolate/segment it and add monitoring (compensating controls)** — not "patch it."
