# Domain 1 · General Security Concepts 🛡️

> **Exam weight:** 12% · **Level:** Foundation
> The vocabulary and mental model the rest of the exam is built on — how we
> classify controls, the core goals of security (CIA), how we prove identity
> (AAA), the Zero Trust model, physical security, and cryptography.

Start here. Nothing else on the exam makes sense until you can classify a
control, recite the CIA triad, and explain why we encrypt, hash, and sign
things. These four modules are gentle and assume zero background.

## Modules

1. [Security Controls](module-01-security-controls.md) — control **categories** (technical, managerial, operational, physical) × **types** (preventive, deterrent, detective, corrective, compensating, directive).
2. [Fundamental Security Concepts](module-02-fundamental-security-concepts.md) — CIA triad, non-repudiation, AAA, Zero Trust (control/data plane), physical security, deception tech.
3. [Change Management & Its Impact on Security](module-03-change-management.md) — approval, impact analysis, backout plans, maintenance windows, version control.
4. [Cryptographic Solutions](module-04-cryptographic-solutions.md) — PKI, symmetric vs asymmetric, hashing, salting, digital signatures, TPM/HSM, certificates.

## How this domain fits

```mermaid
flowchart LR
    A[Controls<br/>categories × types] --> B[Core goals<br/>CIA + AAA + Zero Trust]
    B --> C[Change Management<br/>governing changes safely]
    B --> D[Cryptography<br/>the math that enforces CIA]
    C --> E[Everything in Domains 2–5]
    D --> E
```

**Next →** [Domain 2 · Threats, Vulnerabilities & Mitigations](../02-threats-vulnerabilities-mitigations/)
