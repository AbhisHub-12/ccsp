# 01 · Governance 🏛️

> **CAS-005 mapping:** Domain 1, Objective 1.1 · **Level:** Capstone
> The management layer that sets direction: who decides, on what authority,
> written down as policy, and steered by a chosen framework.

Governance is the "who's in charge and how do we decide" layer that sits above
every control and tool. Before you can manage risk, meet compliance, or pass an
audit, someone has to set the rules, assign accountability, and pick the
frameworks everything else hangs off. This sub-domain builds that foundation.

## Modules

1. [Security & Enterprise Governance](module-01-security-and-enterprise-governance.md) — governance vs management, boards & steering committees, the Three Lines of Defense, the GRC operating model, roles & board reporting.
2. [Policies, Standards, Procedures & Guidelines](module-02-policies-standards-procedures-guidelines.md) — the document hierarchy, mandatory vs discretionary, the policy lifecycle, exceptions & enforcement.
3. [Governance Frameworks — COSO, COBIT, NIST CSF & ISO](module-03-governance-frameworks-cobit-coso-nist-iso.md) — why frameworks exist, the big four, framework selection, tailoring, and crosswalking.
4. [Data Governance, Roles & AI Governance](module-04-data-governance-roles-and-ai-governance.md) — data owner/custodian/controller/processor, classification & lifecycle, and governing AI/emerging tech.

## How this sub-domain fits

```mermaid
flowchart TD
    B[Board & committees<br/>set direction] --> P[Policies, standards,<br/>procedures, guidelines]
    B --> F[Governance frameworks<br/>COSO / COBIT / CSF / ISO]
    P --> D[Data & AI governance<br/>roles + classification]
    F --> D
    D --> R[feeds → Risk Management]
```

➡️ Next: [02 · Risk Management](../02-risk-management/)
