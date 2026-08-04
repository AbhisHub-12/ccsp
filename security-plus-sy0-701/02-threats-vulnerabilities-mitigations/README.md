# Domain 2 · Threats, Vulnerabilities & Mitigations ⚔️

> **Exam weight:** 22% (second-largest) · **Level:** Intermediate (guided)
> Who attacks you, how they get in, what weaknesses they exploit, the malware
> and attacks they use — and how you shut all of it down.

This is the "offense so you can play defense" domain. You'll learn to name
every threat actor, every attack vector, every vulnerability class, and then
map each one to the mitigation that stops it. All offensive content is framed
for **authorized, lab, and educational** use only.

## Modules

1. [Threat Actors and Motivations](module-01-threat-actors-and-motivations.md) — nation-state, hacktivist, insider, organized crime, shadow IT; attributes & motivations.
2. [Threat Vectors and Attack Surfaces](module-02-threat-vectors-and-attack-surfaces.md) — message/file/voice vectors, unsecure networks, supply chain, social engineering.
3. [Vulnerability Types](module-03-vulnerability-types.md) — application, OS, web (SQLi/XSS), hardware, virtualization, cloud, cryptographic, mobile, zero-day.
4. [Malware Types and Attacks](module-04-malware-and-attacks.md) — ransomware/trojan/worm/rootkit, DDoS, on-path, password & crypto attacks, indicators.
5. [Mitigation Techniques](module-05-mitigation-techniques.md) — segmentation, least privilege, patching, hardening, and the rest of the defender's toolkit.

## How this domain fits

```mermaid
flowchart LR
    TA[Threat Actor<br/>who] --> TV[Threat Vector<br/>how they reach you]
    TV --> V[Vulnerability<br/>the weakness]
    V --> M[Malware / Attack<br/>the payload]
    M --> MIT[Mitigation & Hardening<br/>how you stop it]
    style MIT fill:#d4edda
```

**Next →** [Domain 3 · Security Architecture](../03-security-architecture/)
