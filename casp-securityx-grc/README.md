# CompTIA SecurityX (CAS-005) — GRC Deep Notes 🏛️

> Beginner-friendly, in-depth notes for **Governance, Risk & Compliance** —
> the management layer of **CompTIA SecurityX / CASP+ (CAS-005) Domain 1**,
> built out to practitioner depth. Written so someone brand-new to GRC can read
> a module and genuinely *understand* it: what it is, how it works, real-world
> examples, the tools, a hands-on capstone, pitfalls, key terms, and a readiness
> self-test.
>
> Follows the same 9-section template as the rest of this repo. This section
> goes **deeper than the Security+ (SY0-701) governance modules** — where a
> topic overlaps, each module links back to its lighter Security+ counterpart.

---

## 📌 Where this fits

CompTIA SecurityX (CAS-005) is CompTIA's advanced, master-level certification.
Its **Domain 1 — Governance, Risk, and Compliance** is the most thorough GRC
coverage in the CompTIA track. These 21 modules expand that domain into a
self-contained study section covering **governance, risk management,
third-party risk, compliance, and the audit workflow**.

> 💡 **Not exam cram.** These are practitioner-grade notes anchored to the
> CAS-005 objectives — useful for the exam, but written to teach the actual job
> of a GRC analyst, not just to pass a test.

---

## How to use these notes

- Work through **sub-domain 01 → 05 in order** — each builds on the last:
  governance sets the rules, risk decides what matters, third-party extends it
  outward, compliance meets the law, and audit proves it all.
- Every module is a self-contained file with the same structure:
  **In Plain English → Core Concepts → How It Works (+ diagram) → Real-World
  Examples → Tools of the Trade → Hands-On/Practice → Pitfalls & Best Practices
  → Key Terms → Summary & Takeaways.**
- Diagrams are written in **Mermaid** and render automatically on GitHub.
- Each module opens with a 📺 **video callout** linking a real explainer, and
  ends with a **15-question self-test** (5 easy / 5 medium / 5 difficult) with
  collapsible answers and a readiness score card.
- New terms are explained inline and collected in [GLOSSARY.md](GLOSSARY.md).

---

## Section at a glance

| # | Sub-domain | Objective | Modules | Focus |
|---|-----------|-----------|---------|-------|
| 01 | [Governance](01-governance/) | 1.1 | 4 | Who decides, on what authority, steered by which framework |
| 02 | [Risk Management](02-risk-management/) | 1.2 | 5 | Find, size, and decide what to do about risk |
| 03 | [Third-Party Risk](03-third-party-risk/) | 1.4 | 4 | Extend risk management to vendors and the supply chain |
| 04 | [Compliance & Frameworks](04-compliance-and-frameworks/) | 1.3 | 5 | Meet the law and standards — and prove control coverage |
| 05 | [Audit Workflow](05-audit-workflow/) | 1.3 | 3 | Independently verify the controls actually work |

**Total:** 21 modules · 315 self-test questions · one connected GRC story.

```mermaid
flowchart LR
    G[01 · Governance<br/>set the rules] --> R[02 · Risk<br/>decide what matters]
    R --> T[03 · Third-Party<br/>extend outward]
    R --> C[04 · Compliance<br/>meet the law]
    T --> C
    C --> A[05 · Audit<br/>prove it works]
    A -.improve.-> G
```

---

## Full module index

### 01 · Governance (`Objective 1.1`)
1. [Security & Enterprise Governance](01-governance/module-01-security-and-enterprise-governance.md)
2. [Policies, Standards, Procedures & Guidelines](01-governance/module-02-policies-standards-procedures-guidelines.md)
3. [Governance Frameworks — COSO, COBIT, NIST CSF & ISO](01-governance/module-03-governance-frameworks-cobit-coso-nist-iso.md)
4. [Data Governance, Roles & AI Governance](01-governance/module-04-data-governance-roles-and-ai-governance.md)

### 02 · Risk Management (`Objective 1.2`)
1. [Risk Management Fundamentals & ISO 31000](02-risk-management/module-01-risk-management-fundamentals-iso-31000.md)
2. [NIST Risk Management Framework (SP 800-37)](02-risk-management/module-02-nist-risk-management-framework.md)
3. [Risk Assessment — Qualitative, Quantitative & FAIR](02-risk-management/module-03-risk-assessment-qualitative-quantitative-fair.md)
4. [Risk Response, Register & Reporting](02-risk-management/module-04-risk-response-register-and-reporting.md)
5. [Business Impact Analysis & Resilience](02-risk-management/module-05-business-impact-analysis-and-resilience.md)

### 03 · Third-Party Risk Management (`Objective 1.4`)
1. [Vendor Risk Lifecycle & Tiering](03-third-party-risk/module-01-vendor-risk-lifecycle-and-tiering.md)
2. [Due Diligence & Vendor Assessments](03-third-party-risk/module-02-due-diligence-and-assessments.md)
3. [Contracts, SLAs & Legal Instruments](03-third-party-risk/module-03-contracts-slas-and-legal-instruments.md)
4. [Continuous Monitoring & Supply-Chain Risk](03-third-party-risk/module-04-continuous-monitoring-and-supply-chain-risk.md)

### 04 · Compliance & Frameworks (`Objective 1.3`)
1. [Compliance Fundamentals](04-compliance-and-frameworks/module-01-compliance-fundamentals.md)
2. [Control Frameworks — NIST 800-53, ISO 27002 & CIS](04-compliance-and-frameworks/module-02-control-frameworks-nist-iso-cis.md)
3. [ISO/IEC 27001 & the ISMS](04-compliance-and-frameworks/module-03-iso-27001-and-the-isms.md)
4. [SOC 1, SOC 2 & SOC 3 Reports](04-compliance-and-frameworks/module-04-soc-1-soc-2-soc-3-reports.md)
5. [Privacy & Regulatory Regimes](04-compliance-and-frameworks/module-05-privacy-and-regulatory-regimes.md)

### 05 · Audit Workflow (`Objective 1.3`)
1. [Audit Fundamentals & Types](05-audit-workflow/module-01-audit-fundamentals-and-types.md)
2. [The Audit Lifecycle & Evidence](05-audit-workflow/module-02-audit-lifecycle-and-evidence.md)
3. [Gap Assessment, Audit Readiness & Continuous Auditing](05-audit-workflow/module-03-gap-assessment-audit-readiness-continuous-auditing.md)

---

⬅️ Back to the [main repo index](../README.md) · 📚 Related: [CompTIA Security+ (SY0-701)](../security-plus-sy0-701/) — the lighter, exam-objective version of these governance topics.
