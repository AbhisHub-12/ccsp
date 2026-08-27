# 04 · Compliance & Frameworks 📋

> **CAS-005 mapping:** Domain 1, Objective 1.3 · **Level:** Capstone
> Meeting the law and the standards — and proving it with control frameworks,
> ISMS certification, SOC reports, and privacy regimes.

Governance and risk are internal choices; compliance is where outside rules
apply. This sub-domain covers the control frameworks you build on, the ISO
27001 ISMS you can certify, the SOC reports that prove controls work, and the
privacy laws (GDPR, HIPAA, PCI-DSS, SOX) that carry real penalties.

## Modules

1. [Compliance Fundamentals](module-01-compliance-fundamentals.md) — law vs standard vs framework, attestation vs certification, consequences of non-compliance, and why "compliant ≠ secure".
2. [Control Frameworks — NIST 800-53, ISO 27002 & CIS](module-02-control-frameworks-nist-iso-cis.md) — control families and baselines, CIS Implementation Groups, control categories and functions, tailoring & mapping.
3. [ISO/IEC 27001 & the ISMS](module-03-iso-27001-and-the-isms.md) — the ISMS, clauses 4–10, PDCA, the Statement of Applicability, and the certification cycle.
4. [SOC 1, SOC 2 & SOC 3 Reports](module-04-soc-1-soc-2-soc-3-reports.md) — SOC 1/2/3, Type I vs II, the five Trust Services Criteria, and how to read a SOC 2 report.
5. [Privacy & Regulatory Regimes](module-05-privacy-and-regulatory-regimes.md) — GDPR, HIPAA, PCI-DSS, SOX, CCPA/GLBA — scope, key duties, and penalties.

## How this sub-domain fits

```mermaid
flowchart TD
    CF[Compliance<br/>fundamentals] --> CTRL[Control frameworks<br/>800-53 / 27002 / CIS]
    CTRL --> ISMS[ISO 27001<br/>ISMS + SoA]
    CF --> SOC[SOC 1/2/3<br/>reports]
    CF --> PRIV[Privacy regimes<br/>GDPR / HIPAA / PCI / SOX]
    ISMS --> AU[proven by → Audit]
    SOC --> AU
```

⬅️ Prev: [03 · Third-Party Risk](../03-third-party-risk/) · ➡️ Next: [05 · Audit Workflow](../05-audit-workflow/)
