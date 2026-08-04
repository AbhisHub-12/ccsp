# CompTIA Security+ (SY0-701) — Deep Study Notes 🛡️

> Beginner-friendly, in-depth notes for the **CompTIA Security+ SY0-701** exam —
> 5 domains, 28 objectives, one module file each. Written so someone brand-new
> to security can read a module and genuinely *understand* the topic: what it
> is, how it works, real-world examples, the tools, hands-on practice, pitfalls,
> and exam tips.
>
> Built from CompTIA's official SY0-701 exam-objectives structure. Follows the
> same 9-section template as the rest of this repo.

---

## ⚠️ Ethics & Legal Notice (read first)

These notes describe offensive and dual-use techniques **for defensive
understanding, authorized testing, and exam preparation only**.

- **Only ever practice on systems you own or are explicitly authorized to
  test** — your own lab, intentionally-vulnerable VMs (Metasploitable, DVWA,
  OWASP Juice Shop), or sanctioned platforms (TryHackMe, Hack The Box).
- Unauthorized access, scanning, or attacks against systems you don't own are
  **illegal** in most jurisdictions (e.g., the US Computer Fraud and Abuse Act,
  the UK Computer Misuse Act, India's IT Act 2000).
- The "Hands-On / Practice" sections are written for **isolated lab
  environments**, never against real or third-party targets.

Knowing how attacks work is what lets you stop them. Use it responsibly.

---

## How to use these notes

- Work through **Domain 1 → 5 in order** — each domain builds on the last.
- Every module is a self-contained file with the same structure:
  **In Plain English → Core Concepts → How It Works (+ diagram) → Real-World
  Examples → Tools → Hands-On/Practice → Pitfalls & Best Practices →
  Key Terms → Summary & Takeaways**.
- Diagrams are written in **Mermaid** and render automatically on GitHub.
- Each module opens with a 📺 **video index** linking every relevant
  **Professor Messer SY0-701 video** for that objective, and each concept
  section has an inline `> 📺 **Watch this topic —**` link to the exact video
  for that subtopic (Professor Messer's free, official course — no ads, no
  search). ~115 direct topic videos across the 28 modules.
- New terms are explained inline and collected in [GLOSSARY.md](GLOSSARY.md).
- Look for `> 📝 **Exam tip:**` callouts — those flag the things SY0-701 loves
  to test.

> 📝 **Exam facts:** SY0-701 is the current live version — up to **90 questions**
> in **90 minutes** (multiple-choice + performance-based), passing score **750**
> on a 100–900 scale. Always verify domain weights and objective wording against
> CompTIA's live objectives PDF before exam day in case of minor revisions.

---

## Program at a glance

| # | Domain | Weight | Level | Modules |
|---|--------|--------|-------|---------|
| 01 | [General Security Concepts](01-general-security-concepts/) | 12% | Foundation | 4 |
| 02 | [Threats, Vulnerabilities & Mitigations](02-threats-vulnerabilities-mitigations/) | 22% | Intermediate | 5 |
| 03 | [Security Architecture](03-security-architecture/) | 18% | Advanced | 4 |
| 04 | [Security Operations](04-security-operations/) | 28% | Advanced | 9 |
| 05 | [Security Program Management & Oversight](05-security-program-management-oversight/) | 20% | Capstone | 6 |

**Total:** 28 modules · one per exam objective.

---

## Full module index

### Domain 1 · General Security Concepts (12%)
- [1.1 Security Controls](01-general-security-concepts/module-01-security-controls.md)
- [1.2 Fundamental Security Concepts](01-general-security-concepts/module-02-fundamental-security-concepts.md)
- [1.3 Change Management & Its Impact on Security](01-general-security-concepts/module-03-change-management.md)
- [1.4 Cryptographic Solutions](01-general-security-concepts/module-04-cryptographic-solutions.md)

### Domain 2 · Threats, Vulnerabilities & Mitigations (22%)
- [2.1 Threat Actors and Motivations](02-threats-vulnerabilities-mitigations/module-01-threat-actors-and-motivations.md)
- [2.2 Threat Vectors and Attack Surfaces](02-threats-vulnerabilities-mitigations/module-02-threat-vectors-and-attack-surfaces.md)
- [2.3 Vulnerability Types](02-threats-vulnerabilities-mitigations/module-03-vulnerability-types.md)
- [2.4 Malware Types and Attacks](02-threats-vulnerabilities-mitigations/module-04-malware-and-attacks.md)
- [2.5 Mitigation Techniques](02-threats-vulnerabilities-mitigations/module-05-mitigation-techniques.md)

### Domain 3 · Security Architecture (18%)
- [3.1 Architecture Models](03-security-architecture/module-01-architecture-models.md)
- [3.2 Enterprise Infrastructure Security](03-security-architecture/module-02-enterprise-infrastructure-security.md)
- [3.3 Data Protection Concepts](03-security-architecture/module-03-data-protection.md)
- [3.4 Resilience and Recovery](03-security-architecture/module-04-resilience-and-recovery.md)

### Domain 4 · Security Operations (28%)
- [4.1 Securing Computing Resources](04-security-operations/module-01-securing-computing-resources.md)
- [4.2 Hardware, Software & Data Asset Management](04-security-operations/module-02-asset-management.md)
- [4.3 Vulnerability Management](04-security-operations/module-03-vulnerability-management.md)
- [4.4 Security Alerting and Monitoring](04-security-operations/module-04-alerting-and-monitoring.md)
- [4.5 Modifying Enterprise Security Capabilities](04-security-operations/module-05-modifying-security-capabilities.md)
- [4.6 Identity and Access Management](04-security-operations/module-06-identity-and-access-management.md)
- [4.7 Automation and Orchestration](04-security-operations/module-07-automation-and-orchestration.md)
- [4.8 Incident Response Management](04-security-operations/module-08-incident-response.md)
- [4.9 Data Sources for Incident Investigation](04-security-operations/module-09-ir-data-sources.md)

### Domain 5 · Security Program Management & Oversight (20%)
- [5.1 Security Governance](05-security-program-management-oversight/module-01-security-governance.md)
- [5.2 Risk Management Process](05-security-program-management-oversight/module-02-risk-management.md)
- [5.3 Third-Party Risk Assessment and Management](05-security-program-management-oversight/module-03-third-party-risk.md)
- [5.4 Elements of Effective Security Compliance](05-security-program-management-oversight/module-04-compliance.md)
- [5.5 Audits and Assessments](05-security-program-management-oversight/module-05-audits-and-assessments.md)
- [5.6 Security Awareness Practices](05-security-program-management-oversight/module-06-security-awareness.md)

---

*Glossary:* [GLOSSARY.md](GLOSSARY.md) · *Exam objectives source:* CompTIA Security+ SY0-701 official objectives.
