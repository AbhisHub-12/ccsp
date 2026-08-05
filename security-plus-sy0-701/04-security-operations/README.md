# Domain 4 · Security Operations 🛰️

> **Exam weight:** 28% (largest — the most points on the exam) · **Level:** Advanced
> The day-to-day work of a security team: hardening systems, managing assets
> and vulnerabilities, watching the logs, running identity and access, and
> responding to incidents when prevention fails.

This is the biggest domain, so give it the most study time. It's where all the
concepts from Domains 1–3 turn into operational practice — baselines, SIEM,
IAM, automation, and the incident-response lifecycle.

## Modules

1. [Securing Computing Resources](module-01-securing-computing-resources.md) — secure baselines, hardening targets, wireless/WPA3, MDM, application security.
2. [Hardware, Software & Data Asset Management](module-02-asset-management.md) — procurement, inventory, ownership, sanitization & destruction.
3. [Vulnerability Management](module-03-vulnerability-management.md) — scanning, CVSS/CVE, prioritization, remediation, validation, reporting.
4. [Security Alerting and Monitoring](module-04-alerting-and-monitoring.md) — log aggregation, SIEM, SCAP, DLP, NetFlow, alert tuning.
5. [Modifying Enterprise Security Capabilities](module-05-modifying-security-capabilities.md) — firewalls, IDS/IPS, web/DNS filtering, email security (SPF/DKIM/DMARC), EDR/XDR, NAC.
6. [Identity and Access Management](module-06-identity-and-access-management.md) — provisioning, SSO (SAML/OAuth/LDAP), MAC/DAC/RBAC/ABAC, MFA, PAM.
7. [Automation and Orchestration](module-07-automation-and-orchestration.md) — SOAR use cases, guard rails, secure APIs, benefits & trade-offs.
8. [Incident Response Management](module-08-incident-response.md) — the 7-step IR lifecycle, threat hunting, digital forensics, chain of custody.
9. [Data Sources for Incident Investigation](module-09-ir-data-sources.md) — firewall/app/endpoint/OS/network logs, metadata, packet captures.

## How this domain fits

```mermaid
flowchart LR
    H[Harden & manage<br/>4.1–4.2] --> M[Detect<br/>Vuln mgmt · SIEM · 4.3–4.5]
    M --> IAM[Control access<br/>IAM · 4.6]
    IAM --> AU[Automate<br/>4.7]
    M --> IR[Respond<br/>IR + data sources · 4.8–4.9]
    style IR fill:#f8d7da
```

**Next →** [Domain 5 · Security Program Management & Oversight](../05-security-program-management-oversight/)
