# 02 · Risk Management 🎯

> **CAS-005 mapping:** Domain 1, Objective 1.2 · **Level:** Capstone
> Finding, sizing, and deciding what to do about risk — including the money
> math that turns "scary" into a budget decision.

Governance sets the rules; risk management is where you apply them to real
threats. This sub-domain covers the vocabulary and process (ISO 31000, NIST
RMF), the analysis methods (qualitative, quantitative, FAIR), how you respond
and track risk in a register, and how a Business Impact Analysis sets your
recovery targets.

## Modules

1. [Risk Management Fundamentals & ISO 31000](module-01-risk-management-fundamentals-iso-31000.md) — threat/vuln/impact vocabulary, ISO 31000 process, appetite vs tolerance, inherent vs residual risk.
2. [NIST Risk Management Framework (SP 800-37)](module-02-nist-risk-management-framework.md) — the seven RMF steps, FIPS 199 categorization, control baselines, ATO, continuous monitoring.
3. [Risk Assessment — Qualitative, Quantitative & FAIR](module-03-risk-assessment-qualitative-quantitative-fair.md) — heat maps, the SLE/ARO/ALE money math, cost-benefit of controls, the FAIR model.
4. [Risk Response, Register & Reporting](module-04-risk-response-register-and-reporting.md) — the four treatments, documented acceptance, the risk register, KRIs vs KPIs, reporting to leadership.
5. [Business Impact Analysis & Resilience](module-05-business-impact-analysis-and-resilience.md) — the BIA, RTO/RPO/MTD/MTTR/MTBF, criticality, and how it feeds BCP/DR.

## How this sub-domain fits

```mermaid
flowchart LR
    F[Fundamentals<br/>ISO 31000] --> RMF[NIST RMF<br/>800-37]
    F --> A[Assess<br/>qual / quant / FAIR]
    A --> RES[Respond<br/>register + report]
    F --> BIA[BIA &<br/>resilience]
    RES --> TP[feeds → Third-Party Risk]
```

⬅️ Prev: [01 · Governance](../01-governance/) · ➡️ Next: [03 · Third-Party Risk](../03-third-party-risk/)
