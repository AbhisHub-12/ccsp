# Continuous Monitoring & Supply-Chain Risk 🔗

> **What you'll learn:** why signing a vendor contract is the *start* of risk management, not the end — and how to keep watching vendors, their vendors, and the software they ship to you over time.
> **Prerequisites:** the earlier TPRM modules (vendor tiering, due-diligence questionnaires, contracts and SLAs, and risk assessment).

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Governance, Risk & Compliance (CAS-005 Domain 1.0) | 1.4 | Module 04 — Continuous Monitoring & Supply-Chain Risk | Capstone |

---

> 📺 **Watch — top video on this topic:** [![YouTube](https://img.shields.io/badge/▶_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=lkx-DI5CV_0) [Software Supply Chain Security Explained | Why SBOM Matters](https://www.youtube.com/watch?v=lkx-DI5CV_0)

---

## 1. In Plain English 🗣️

Imagine you hire a catering company for a wedding. Before the big day, you check their reviews, their food-safety certificate, and their insurance. That is a **point-in-time assessment** — a snapshot of how safe they looked *on the day you checked*.

Now fast-forward six months. The caterer's food-safety certificate has expired. Their head chef quit. They quietly started buying ingredients from a cheaper, unregulated supplier. And they're now catering so many weddings that if they have one bad week, dozens of events fail at once. None of this shows up in the report you filed six months ago. Your snapshot is stale, but you're still trusting it.

That is exactly the problem with vendors in the digital world. When you sign up a cloud provider, a payroll processor, or a software library, you assess them *once*. But their security, their finances, their legal standing, and the software they ship all keep changing. **Continuous monitoring** means you keep watching — automatically and repeatedly — so you notice trouble as it happens instead of at the next annual review.

And there's a twist that makes it harder: your vendors have vendors, and those vendors have vendors. The software you install is itself built from hundreds of pieces written by strangers. Your risk doesn't stop at the companies you signed contracts with. This module is about seeing that whole chain — and reacting when a link breaks.

---

## 2. Core Concepts 📚

### 2.1 Why point-in-time assessments aren't enough

A traditional third-party review happens on a fixed cadence — often once a year at contract renewal. Between those reviews, a lot can go wrong: a vendor gets breached, loses a key certification, has layoffs, gets acquired, or lets a TLS certificate expire. If your only view is the annual questionnaire, you're flying blind for the other 364 days.

> 💡 **Key idea:** Risk is not a state you measure once. It's a moving target. Continuous monitoring converts a yearly *photo* into a live *video feed*.

Continuous monitoring doesn't replace deep periodic assessments — it fills the gaps between them with lighter-weight, automated signals.

### 2.2 Security ratings services (external scan-based scores)

A **security ratings service** is an outside company that continuously scans a vendor's *internet-facing* footprint — public web servers, mail servers, DNS records, exposed services, leaked credentials, botnet chatter — and turns what it finds into a score, often on a letter grade (A–F) or numeric scale, much like a credit score.

Crucially, these ratings are built from the *outside*, without the vendor's cooperation. They can spot things like: expired or misconfigured certificates, open ports that shouldn't be open, unpatched public software, and evidence the vendor appears in breach data. Because the scanning runs continuously, a rating drop can be an early warning that something changed.

> ⚠️ **Caveat:** An external score only sees the *outside*. A vendor can have a great external rating and still have terrible internal controls. Treat ratings as one signal, not the whole truth.

### 2.3 What to monitor: breaches, financial/legal changes, certificate expiry

Continuous vendor monitoring watches several independent streams:

| Signal | Why it matters | Example source |
|--------|----------------|----------------|
| **Breach / incident news** | A breach at your vendor may expose *your* data | Breach databases, news feeds, threat intel |
| **Financial health** | A vendor going bankrupt can drop your service overnight | Credit reports, market filings |
| **Legal / regulatory** | Lawsuits, sanctions, or lost certifications change your risk | Court records, sanctions lists |
| **Certificate expiry** | An expired TLS certificate breaks trust and can halt integrations | Automated certificate scanning |
| **Certification lapse** | A vendor's SOC 2 or ISO 27001 attestation expiring means you no longer have assurance | Attestation renewal tracking |

> 📌 **SOC 2** and **ISO 27001** are independent audit reports/certifications that give assurance about a vendor's security controls. They expire and must be renewed — monitoring their validity is part of continuous oversight.

### 2.4 Fourth-party and Nth-party risk

Your **third parties** are the vendors *you* contract with directly. A **fourth party** is a vendor *your* vendor relies on — a party you did *not* contract with but who still touches your data or your service's availability. **Nth-party risk** is the general case: the whole chain of vendors-of-vendors-of-vendors stretching out behind your direct suppliers.

> 💡 **Concrete example:** You use a payroll SaaS (third party). That SaaS runs on a cloud provider and uses a separate email-delivery service (both fourth parties). If the email service is breached, your employees' pay stubs could leak — even though you never signed anything with that email service.

The hard part: you often can't see past your direct vendor. Managing Nth-party risk means asking your third parties to disclose *their* critical subcontractors, and flowing your security requirements down the chain through contracts.

### 2.5 Concentration risk

**Concentration risk** is the danger of over-relying on a single provider, product, region, or component so that one failure takes down a disproportionate amount of what you depend on.

Forms it takes:
- **Vendor concentration:** most of your critical services ride on one cloud provider — one outage, one billing dispute, or one breach hits everything.
- **Geographic concentration:** all your capacity sits in one region, vulnerable to one natural disaster or one regional outage.
- **Fourth-party concentration:** many of *your* different vendors secretly depend on the *same* underlying provider, so a single hidden failure cascades across suppliers you thought were independent.

> ⚠️ **The illusion of diversity:** Using five different SaaS vendors feels resilient — until you learn all five run on the same cloud region. Concentration risk often hides in the fourth-party layer.

### 2.6 Software supply chain risk

**Software supply chain risk** is the risk that comes from the code you *didn't write* but ship anyway. Modern applications are assembled from many open-source and commercial components: libraries, frameworks, container base images, and build tools. Each is a link in a chain, and each can carry a vulnerability or a malicious change straight into your product.

Key sub-risks:
- **Dependency / library risk:** a flaw in a widely used open-source library becomes a flaw in every app that includes it.
- **Transitive dependencies:** a library you chose pulls in *other* libraries automatically — you may run code you never explicitly selected.
- **Build/pipeline compromise:** an attacker who tampers with your build system can insert malicious code into a legitimately signed release.

### 2.7 SBOM — Software Bill of Materials

An **SBOM (Software Bill of Materials)** is a formal, machine-readable inventory of every component inside a piece of software — like a nutrition label listing every ingredient. It records each component's name, version, supplier, and relationships to other components.

Why it matters: when a new vulnerability is announced in some library, the first question is *"are we running it, and where?"* Without an SBOM, that answer takes days of frantic searching. With an SBOM, it's a lookup. Common standard formats are **SPDX** and **CycloneDX**.

> 📌 **SBOM = Software Bill of Materials** — a list of ingredients for software. Standards: SPDX, CycloneDX.

### 2.8 Code-signing and provenance

**Code-signing** attaches a cryptographic signature to software so a recipient can verify it came from the claimed author and wasn't altered in transit. **Provenance** is verifiable evidence of *where a piece of software came from and how it was built* — which source commit, which build system, which steps.

Signing proves *who* produced an artifact; provenance proves *how* it was produced. Together they let you reject a component that appeared out of nowhere or was built by an untrusted pipeline. (Note: the SolarWinds case is a reminder that signing alone isn't enough — if the build system itself is compromised, the malicious code gets a *valid* signature.)

---

## 3. How It Works (Step by Step) ⚙️

Continuous monitoring and supply-chain risk detection combine two loops running in parallel: one watching the *companies* you depend on, one watching the *software* you ship.

**Vendor monitoring loop:**
1. **Inventory & tier** — maintain a live list of vendors, each tagged with criticality (from your earlier tiering work) and the data it touches.
2. **Subscribe to signals** — feed each vendor into security-ratings, breach-intel, financial, legal, and certificate-monitoring sources.
3. **Set thresholds** — define what "bad" looks like (rating drops below B, certificate expires in <30 days, breach reported).
4. **Detect & alert** — when a signal crosses a threshold, generate an alert routed to the vendor owner.
5. **Triage & escalate** — assess impact; escalate high-severity items to risk committees and, if warranted, invoke contract clauses.
6. **Remediate or offboard** — require the vendor to fix, add compensating controls, or begin offboarding.

**Software supply-chain loop:**
1. **Generate an SBOM** at build time for every release.
2. **Scan components** against vulnerability databases (this is **SCA** — Software Composition Analysis).
3. **Verify signatures & provenance** before promoting an artifact.
4. **Continuously re-check** stored SBOMs when *new* vulnerabilities are published — yesterday's clean build can be today's exposure.
5. **Alert & remediate** — bump the vulnerable dependency, rebuild, redeploy.

```mermaid
flowchart TD
    A[Vendor & Software Inventory] --> B{Two Monitoring Loops}
    B -->|Vendor signals| C[Ratings / Breach / Financial / Legal / Cert feeds]
    B -->|Software| D[Generate SBOM at build]
    C --> E{Threshold crossed?}
    D --> F[SCA scan + verify signature/provenance]
    F --> G{Known vulnerability or bad provenance?}
    E -->|Yes| H[Alert vendor owner]
    G -->|Yes| H
    E -->|No| I[Keep watching]
    G -->|No| I
    H --> J{Severity?}
    J -->|High| K[Escalate to risk committee / invoke contract]
    J -->|Low-Med| L[Remediate or add compensating control]
    K --> M[Remediate, offboard, or accept]
    L --> I
    M --> I
    I --> B
```

---

## 4. Real-World Examples 🌍

### SolarWinds (disclosed December 2020)

SolarWinds makes Orion, a widely used IT network-monitoring product. Attackers compromised SolarWinds' **software build pipeline** and inserted malicious code into a legitimate Orion update. Because the tampered update was built and **digitally signed by SolarWinds' own systems**, it looked completely genuine to customers, who installed it as a routine patch. Thousands of organizations — including government agencies and large enterprises — pulled the trojanized update, giving the attackers a foothold inside their networks.

> 💡 **The lesson:** trust in a supplier's signed software is not enough if the supplier's *build environment* can be subverted. This is why provenance (how was it built?) matters alongside signing (who signed it?), and why the compromise of one trusted vendor cascaded to its entire customer base — a textbook supply-chain and concentration risk.

### Log4j / "Log4Shell" (disclosed December 2021)

Log4j is an extremely common open-source Java logging library. A serious vulnerability (nicknamed Log4Shell) allowed remote attackers to run code on affected systems. Because Log4j was embedded — often as a *transitive dependency* — in a vast number of applications and appliances, countless organizations suddenly needed to answer one urgent question: *"Do we use Log4j, and where?"*

> 💡 **The lesson:** many teams couldn't answer quickly because they had no inventory of their components. This event became the canonical argument for **SBOMs** and continuous dependency scanning — you can't fix what you don't know you have.

*(These summaries stay at a high level; specific technical details, exact scope, and attribution are documented in official incident reports.)*

---

## 5. Tools of the Trade 🧰

> The examples below are illustrative command patterns. Always confirm current syntax with each tool's official documentation.

### Security ratings platforms
**What they do:** continuously scan a vendor's external footprint and produce a comparable risk score plus findings you can share with the vendor. Examples in the market include SecurityScorecard and Bitsight.
**Usage pattern:** typically consumed via a web portal and API — you register a vendor by domain, subscribe to alerts, and pull scores into a GRC dashboard.
```text
# conceptual API call
GET /v1/companies/{vendor-domain}/score
# -> returns letter grade + factor breakdown (network, patching, DNS health, ...)
```

### Syft — SBOM generation
**What it does:** inspects a container image or filesystem and produces an SBOM listing every detected package.
```bash
# generate a CycloneDX SBOM from a container image
syft myapp:1.4.0 -o cyclonedx-json > sbom.json
```

### Grype — vulnerability scanning of components
**What it does:** takes an image or an SBOM and reports known vulnerabilities in the components.
```bash
# scan the SBOM we just produced
grype sbom:./sbom.json
```

### Dependency-Track — continuous SBOM monitoring
**What it does:** ingests SBOMs and *continuously* re-evaluates them as new vulnerabilities are published, so a component that was clean last week gets flagged today.
```bash
# upload an SBOM to Dependency-Track via its API
curl -X POST "$DT_URL/api/v1/bom" \
  -H "X-Api-Key: $DT_KEY" \
  -F "project=$PROJECT_UUID" \
  -F "bom=@sbom.json"
```

### SCA scanners (Software Composition Analysis)
**What they do:** scan your project's declared dependencies for known-vulnerable versions and license issues. Many ecosystems ship a built-in one.
```bash
# built-in Node.js dependency audit
npm audit --production
```

### Code-signing / provenance verification
**What it does:** signs build artifacts and lets you verify signature and build provenance before deployment. Cosign (from the Sigstore project) is a common open-source choice.
```bash
# verify a signed container image
cosign verify --key cosign.pub myregistry/myapp:1.4.0
```

---

## 6. Hands-On / Practice 🧪

**Capstone scenario:** You are the third-party risk lead for a mid-size fintech. Your single most critical vendor is **"CloudLedger"**, a SaaS that processes customer payment records. It is your highest tier. Design the ongoing oversight.

### Deliverable A — Continuous-Monitoring Plan for CloudLedger

Produce a one-page plan with these sections. A worked skeleton:

| Element | Your entry |
|---------|-----------|
| **Vendor & tier** | CloudLedger — Tier 1 (critical, processes cardholder + PII) |
| **Data at risk** | Payment records, customer PII |
| **Signals to monitor** | External security rating; breach intel; certificate expiry on their API endpoints; SOC 2 renewal date; financial health; ownership changes |
| **Thresholds / triggers** | Rating drops one letter grade; any confirmed breach; cert <30 days to expiry; SOC 2 lapses; acquisition announced |
| **Cadence** | Automated signals continuous; deep questionnaire annually; live review quarterly for Tier 1 |
| **Fourth-party disclosure** | Contractually require CloudLedger to list critical subprocessors and notify on change |
| **Escalation path** | Vendor owner → TPRM lead → Risk Committee for High severity |
| **Contract levers** | Breach-notification clause (e.g. 72h), audit rights, right to terminate on rating collapse |
| **Offboarding trigger** | Sustained rating collapse, unremediated breach, or bankruptcy filing |

### Deliverable B — Software Supply-Chain Risk Checklist

Tick these for any release that includes CloudLedger's SDK or your own code:

- [ ] SBOM generated at build for every release (SPDX or CycloneDX)
- [ ] SBOM stored and *continuously* re-scanned as new CVEs publish
- [ ] All direct **and transitive** dependencies inventoried
- [ ] SCA scan passes gate before deploy (no unremediated Critical/High)
- [ ] Artifacts are code-signed; signatures verified before promotion
- [ ] Build provenance recorded and checked
- [ ] Base container images pinned to digests, not floating tags
- [ ] Known-critical library watchlist (e.g. logging libs) with fast-patch playbook
- [ ] Fourth-party components in vendor SDKs identified

### Deliverable C — Offboarding data-return/destruction verification

When CloudLedger is retired, don't just stop paying. Verify closure:
1. Request **return** of your data in a usable format.
2. Request **certified destruction** of remaining copies (including backups).
3. Obtain a signed **certificate of destruction** and confirm the destruction date.
4. Revoke API keys, tokens, SSO federation, and network allow-lists.
5. Confirm the vendor removed access for *its* subprocessors too.
6. Record all of the above in your risk register and close the vendor file.

> 🎯 **Success criteria:** if a Critical CVE dropped in a CloudLedger dependency tomorrow, your plan tells you within hours whether you're exposed, who owns the fix, and when you'd offboard if it isn't fixed.

---

## 7. Pitfalls & Best Practices ⚠️

| Pitfall | Best practice |
|---------|---------------|
| Treating the annual review as the whole program | Layer continuous automated signals *between* deep reviews |
| Trusting a security rating as ground truth | Use ratings as one input; corroborate with attestations and questionnaires |
| Ignoring fourth/Nth parties | Require subprocessor disclosure and flow requirements down via contract |
| Hidden concentration risk | Map which vendors share underlying providers/regions before assuming diversity |
| No software inventory | Generate SBOMs and store them; treat them as living records, not one-offs |
| Scanning only at build time | Continuously re-scan stored SBOMs against new vulnerabilities |
| Trusting a signature alone | Verify provenance too — SolarWinds shipped *validly signed* malware |
| Alert fatigue | Tune thresholds by vendor tier so critical vendors get attention, not noise |
| Sloppy offboarding | Get certified data destruction and revoke every access path |

> ✅ **Golden rule:** monitor the whole chain continuously, tie every alert to an owner and an action, and prove closure at offboarding.

---

## 8. Key Terms 🔑

| Term | Meaning |
|------|---------|
| **Point-in-time assessment** | A one-time snapshot of a vendor's posture; goes stale quickly |
| **Continuous monitoring** | Ongoing, automated watching of vendor and software risk signals |
| **Security ratings service** | Third party that scores a vendor from external scans |
| **Third party** | A vendor you contract with directly |
| **Fourth party** | Your vendor's vendor — you didn't contract with them |
| **Nth-party risk** | Risk across the whole extended chain of vendors-of-vendors |
| **Concentration risk** | Over-reliance on one provider, region, or component |
| **Software supply chain risk** | Risk from third-party code, libraries, and build tooling you ship |
| **Transitive dependency** | A component pulled in indirectly by another dependency |
| **SBOM** | Software Bill of Materials — machine-readable inventory of software components (SPDX, CycloneDX) |
| **SCA** | Software Composition Analysis — scanning components for known vulnerabilities/licenses |
| **Code-signing** | Cryptographic signature proving authorship and integrity of software |
| **Provenance** | Verifiable record of where software came from and how it was built |
| **Offboarding** | Ending a vendor relationship, including data return and certified destruction |

---

## 9. Summary & Takeaways ✅

- **Point-in-time reviews go stale.** Continuous monitoring keeps a live view of vendor risk between deep assessments.
- **Security ratings** give an external, credit-score-like view — useful as one signal, never the whole picture.
- **Watch multiple streams:** breaches, financial and legal changes, and certificate/attestation expiry.
- **Risk doesn't stop at your direct vendors** — fourth-party and Nth-party dependencies extend the chain, and hidden **concentration risk** can undo apparent diversity.
- **Software is assembled, not written from scratch** — dependency and build-pipeline risk are first-class threats.
- **An SBOM is your ingredient list**; combined with SCA, signing, and provenance, it lets you answer "are we exposed?" in minutes, not days.
- **SolarWinds** shows signing alone isn't enough; **Log4j** shows why you need a component inventory.
- **Offboard properly:** verify data return and certified destruction, and revoke every access path.

**Further reading:**
- **NIST SP 800-161** — Cybersecurity Supply Chain Risk Management Practices for Systems and Organizations
- **CISA — Information and Communications Technology (ICT) Supply Chain Security** guidance
- **NTIA — The Minimum Elements for a Software Bill of Materials (SBOM)**
- **NIST SP 800-137** — Information Security Continuous Monitoring (ISCM)

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What does SBOM stand for?
- A. Secure Baseline Of Modules
- B. Software Bill of Materials
- C. System Boundary Operations Manual
- D. Standard Build Output Metadata

<details><summary>Answer</summary>

**B.** SBOM = Software Bill of Materials — a machine-readable inventory of every component inside a piece of software.

</details>

**Q2.** A point-in-time vendor assessment is best described as:
- A. A continuous live feed of vendor risk
- B. A snapshot of a vendor's posture at one moment
- C. A cryptographic signature on software
- D. A list of your vendor's subprocessors

<details><summary>Answer</summary>

**B.** It captures the vendor's state at one moment and becomes stale as conditions change.

</details>

**Q3.** A **fourth party** is:
- A. A vendor you contract with directly
- B. Your internal security team
- C. A vendor that your vendor relies on
- D. A government regulator

<details><summary>Answer</summary>

**C.** A fourth party is your vendor's vendor — you did not contract with them directly.

</details>

**Q4.** A security ratings service primarily scores a vendor based on:
- A. Internal interviews with the vendor's staff
- B. The vendor's externally observable/internet-facing footprint
- C. Your own internal audit logs
- D. The vendor's marketing materials

<details><summary>Answer</summary>

**B.** Ratings services scan the vendor's external footprint from the outside, without needing the vendor's cooperation.

</details>

**Q5.** Which activity belongs to proper vendor **offboarding**?
- A. Signing the initial contract
- B. Running the first due-diligence questionnaire
- C. Verifying certified data return and destruction
- D. Generating the first SBOM

<details><summary>Answer</summary>

**C.** Offboarding includes returning your data, verifying certified destruction, and revoking access.

</details>

### 🟡 Medium

**Q6.** Why is continuous monitoring needed *in addition to* annual assessments?
- A. Annual reviews are illegal in most jurisdictions
- B. Vendor risk changes between reviews (breaches, cert expiry, financial trouble)
- C. Continuous monitoring replaces the need for any contracts
- D. It eliminates the need to tier vendors

<details><summary>Answer</summary>

**B.** Breaches, expired certificates, financial decline, and legal changes can all occur between scheduled reviews, leaving you blind if you only check once a year.

</details>

**Q7.** Log4j / Log4Shell is most often cited as an argument for:
- A. Abandoning all open-source software
- B. Maintaining SBOMs and continuous dependency scanning
- C. Using longer passwords
- D. Removing code-signing from build pipelines

<details><summary>Answer</summary>

**B.** Many organizations couldn't quickly answer "do we use Log4j, and where?" — the case for a component inventory (SBOM) and ongoing scanning.

</details>

**Q8.** The SolarWinds incident showed that:
- A. Code-signing is useless and should be removed
- B. A compromised build pipeline can produce validly signed malicious software
- C. Open-source is always safer than commercial software
- D. Concentration risk is a myth

<details><summary>Answer</summary>

**B.** Malicious code inserted into the build was signed by legitimate systems, so it looked genuine — proving signing alone doesn't guarantee integrity, and provenance matters.

</details>

**Q9.** What is a **transitive dependency**?
- A. A dependency you declared directly in your project
- B. A dependency pulled in indirectly by another dependency
- C. A vendor's financial statement
- D. A type of TLS certificate

<details><summary>Answer</summary>

**B.** It's a component your chosen library brings along automatically — you may run code you never explicitly selected.

</details>

**Q10.** Using five different SaaS vendors that all run in the same cloud region is an example of:
- A. Strong vendor diversity
- B. Hidden concentration risk at the fourth-party layer
- C. A code-signing failure
- D. A point-in-time assessment

<details><summary>Answer</summary>

**B.** Apparent diversity hides a shared underlying dependency — one regional failure can cascade across all five.

</details>

### 🔴 Difficult

**Q11.** Your Tier 1 payment vendor's external security rating drops from A to C over two weeks, but their last SOC 2 is still valid. What is the *best* first action?
- A. Immediately terminate the contract
- B. Ignore it — the SOC 2 is still valid
- C. Trigger your escalation path: investigate the cause, notify the vendor owner, and assess impact
- D. Wait for the annual review

<details><summary>Answer</summary>

**C.** A sharp rating drop is a threshold-crossing signal. Escalate and investigate the cause and impact before deciding on remediation, compensating controls, or offboarding. Neither knee-jerk termination nor ignoring it is appropriate, and a valid SOC 2 doesn't cancel a live external warning.

</details>

**Q12.** A new Critical CVE is announced in a logging library at 2 a.m. Which capability lets you determine your exposure within hours rather than days?
- A. A signed contract with the library's maintainers
- B. A stored, continuously re-scanned SBOM inventory
- C. A higher external security rating
- D. A certificate of destruction

<details><summary>Answer</summary>

**B.** Continuously re-scanned SBOMs let you look up instantly whether and where the vulnerable component runs, instead of manually hunting through every system.

</details>

**Q13.** You require your critical SaaS vendor to disclose its subprocessors and flow your security requirements down to them via contract. This directly addresses:
- A. Code-signing weaknesses
- B. Nth-party (fourth-party and beyond) risk
- C. Certificate expiry
- D. Alert fatigue

<details><summary>Answer</summary>

**B.** Disclosing subprocessors and flowing requirements down the chain via contract is how you gain visibility into and control over fourth-party and Nth-party risk you can't see directly.

</details>

**Q14.** A vendor ships you a container image with a valid code signature, but your pipeline rejects it because the recorded build provenance points to an unknown, untrusted build system. Rejecting it is justified because:
- A. Signatures always mean the software is malicious
- B. Provenance verification catches artifacts built by untrusted pipelines even when signed
- C. Provenance replaces the need for SBOMs
- D. The container tag was floating instead of pinned

<details><summary>Answer</summary>

**B.** Signing proves *who* signed; provenance proves *how* it was built. A valid signature over an artifact from an untrusted build system is exactly the SolarWinds-style risk — provenance verification is the additional guard.

</details>

**Q15.** During offboarding of a critical vendor, which combination gives the strongest assurance your data is no longer exposed?
- A. Stop paying the invoice and delete your bookmark to their portal
- B. Certified data destruction (including backups), revocation of all access paths, and confirmation their subprocessors' access is removed
- C. Downgrade the vendor's tier in your register
- D. Ask them to lower their security rating

<details><summary>Answer</summary>

**B.** Real closure requires certified destruction of all copies (backups included), revoking every access path (keys, tokens, SSO, allow-lists), and confirming the vendor removed *its* subprocessors' access — then recording it in your register.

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
