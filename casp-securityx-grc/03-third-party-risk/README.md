# 03 · Third-Party Risk Management (TPRM) 🤝

> **CAS-005 mapping:** Domain 1, Objective 1.4 · **Level:** Capstone
> Your risk doesn't stop at your own walls. Vendors, suppliers, and their
> suppliers extend your attack surface — TPRM is how you manage that.

Most breaches now arrive through someone you trusted. This sub-domain extends
risk management outward: how you tier and assess vendors, lock security into
contracts, and keep watching them — plus their vendors — for the life of the
relationship.

## Modules

1. [Vendor Risk Lifecycle & Tiering](module-01-vendor-risk-lifecycle-and-tiering.md) — the TPRM lifecycle end to end, inherent-risk tiering, the vendor inventory, and risk-based effort.
2. [Due Diligence & Vendor Assessments](module-02-due-diligence-and-assessments.md) — SIG and CAIQ questionnaires, reviewing SOC 2 / ISO certificates, validating evidence, reassessment cadence.
3. [Contracts, SLAs & Legal Instruments](module-03-contracts-slas-and-legal-instruments.md) — SLA/MOU/MSA/NDA/BPA/ISA/DPA, right-to-audit, breach-notification and data-handling clauses.
4. [Continuous Monitoring & Supply-Chain Risk](module-04-continuous-monitoring-and-supply-chain-risk.md) — security ratings, fourth-party & concentration risk, software supply chain, SBOM.

## How this sub-domain fits

```mermaid
flowchart LR
    L[Lifecycle &<br/>tiering] --> DD[Due diligence &<br/>assessments]
    DD --> C[Contracts,<br/>SLAs, clauses]
    C --> M[Continuous monitoring<br/>+ supply chain]
    M --> CO[feeds → Compliance & audit evidence]
```

⬅️ Prev: [02 · Risk Management](../02-risk-management/) · ➡️ Next: [04 · Compliance & Frameworks](../04-compliance-and-frameworks/)
