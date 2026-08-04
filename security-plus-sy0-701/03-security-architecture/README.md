# Domain 3 · Security Architecture 🏗️

> **Exam weight:** 18% · **Level:** Advanced
> How to design systems that are secure by default — across cloud, on-prem,
> networks, and specialized environments — and how to protect the data inside
> them and keep everything running when things fail.

Now you design the defenses instead of just naming them. You'll compare
architecture models, place and configure network appliances, classify and
protect data in all three states, and plan for resilience and recovery.

## Modules

1. [Architecture Models](module-01-architecture-models.md) — cloud responsibility matrix, IaC, serverless, microservices, SDN, containerization, IoT/ICS/SCADA, HA trade-offs.
2. [Enterprise Infrastructure Security](module-02-enterprise-infrastructure-security.md) — security zones, fail-open/closed, firewalls (WAF/NGFW/UTM), VPN, SD-WAN, SASE.
3. [Data Protection Concepts](module-03-data-protection.md) — data types & classifications, data states (rest/transit/use), sovereignty, encryption/masking/tokenization.
4. [Resilience and Recovery](module-04-resilience-and-recovery.md) — hot/warm/cold sites, geographic dispersion, backups, replication, power (UPS/generators).

## How this domain fits

```mermaid
flowchart TD
    AM[Architecture Models<br/>where systems live] --> EI[Enterprise Infra Security<br/>how you defend the network]
    AM --> DP[Data Protection<br/>protect the crown jewels]
    EI --> RR[Resilience & Recovery<br/>survive failure]
    DP --> RR
    style DP fill:#fff3cd
```

**Next →** [Domain 4 · Security Operations](../04-security-operations/)
