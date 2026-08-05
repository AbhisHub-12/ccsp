# Firewalls 🧱

> **In one line:** A firewall is a security checkpoint that sits between networks and decides — using rules — which traffic gets through and which gets dropped.
> **Where it fits:** Learn before → OSI model, TCP/IP, IP addressing, ports & protocols. Learn next → IDS/IPS, VPNs, DMZ & network segmentation, NAT. Related → ACLs, proxies, NGFW/UTM.

| For exams | Difficulty | Prerequisites |
|-----------|-----------|---------------|
| Security+, Network+, CCNA | Beginner/Intermediate | OSI model, TCP/UDP, ports, IP addressing |

---

## 1. 🤔 Why was this introduced?

Early networks trusted almost everything. If a machine could reach another machine, it could usually talk to it — no questions asked. The moment those private networks connected to the Internet, that openness became dangerous. Anyone on the outside could probe your servers, exploit an exposed service, or push malware straight into your LAN.

Organizations needed a single, controllable chokepoint where all traffic between the *trusted* inside and the *untrusted* outside had to pass — and where a security policy could be enforced. That chokepoint is the firewall.

> 🔑 **Key idea:** A firewall exists so you can say "only *this* traffic is allowed" at the boundary between trusted and untrusted networks, instead of hoping every internal device defends itself.

---

## 2. 📖 What is it?

A **firewall** is a network security device (hardware, software, or virtual) that filters traffic between trusted (internal) and untrusted (external) networks. It permits or denies traffic based on predefined security rules and policies. Firewalls protect networks from unauthorized access, external attacks, and malware.

Its core functions:

1. **Traffic Filtering** — only allows legitimate traffic based on configured policies.
2. **Network Segmentation** — can isolate parts of the network from each other (for example, keeping a management network separate from the user network).
3. **Protection** — shields the internal network from external threats.

> 📝 **Note:** "Firewall" is a role, not a single product. It can be a dedicated appliance (Palo Alto, Fortinet, Cisco ASA/Firepower), a feature on a router, software on a host (Windows Defender Firewall, `iptables`/`nftables` on Linux), or a virtual/cloud firewall (AWS Security Groups, Azure NSGs).

---

## 3. ⭐ Why is it important?

- It's the **primary enforcement point** for network security policy — one place to allow/deny traffic for many devices.
- It enables **segmentation**, so a breach in one zone doesn't automatically spread everywhere.
- It gives you **logging and visibility** into what's crossing the boundary — essential for detecting attacks and for audits/compliance.
- Almost every security framework (PCI-DSS, HIPAA, ISO 27001) assumes a firewall is protecting boundaries between differently-trusted zones.

---

## 4. ⚙️ How does it work?

A firewall inspects each packet (or connection, or application flow, depending on type) and compares it against an ordered list of **rules**. Each rule matches on attributes like source/destination IP, source/destination port, and protocol, and then specifies an **action** — usually **permit (allow)** or **deny (drop/reject)**.

The general logic:

1. Traffic arrives at a firewall interface.
2. The firewall walks its rule list **top to bottom**.
3. The **first rule that matches wins** — the action is applied and evaluation stops.
4. If no rule matches, the **default policy** decides. Best practice is **default-deny**: anything not explicitly allowed is blocked.

> 🔑 **Key idea:** Rules are evaluated in order, first match wins, and there's always an implicit last rule. Make that last rule *deny all*.

---

## 5. 🔬 Internal Working

What the firewall actually looks at depends on how deep it inspects:

- **Layer 3/4 (headers only):** source/destination IP (from the IP header), source/destination port and protocol flags (from the TCP/UDP header). A **stateless** packet filter stops here and judges each packet on its own.
- **Connection state:** a **stateful** firewall builds a **state table** (also called a connection or session table). When an internal host opens a connection outbound, the firewall records the 5-tuple (src IP, src port, dst IP, dst port, protocol) plus TCP state. Return packets that match an existing entry are allowed automatically; unsolicited inbound packets with no matching state are dropped.
- **Layer 7 (application content):** a **proxy** or **NGFW** reassembles the payload and inspects the actual application data — the HTTP request, the TLS handshake, the file being transferred — not just the headers.

**Stateful TCP example (simplified):**

- Client sends `SYN` outbound → firewall creates a state entry, marks the connection as *SYN-SENT/embryonic*.
- Server replies `SYN-ACK` → matches the pending entry, allowed in, state moves toward *established*.
- Client sends `ACK` → connection is *established*; further packets for this flow pass quickly.
- `FIN`/`RST` or a timeout → the entry is removed.

> 💡 **Tip:** Statefulness is why you don't need to write a matching "allow the reply back in" rule for every outbound rule — the firewall remembers the connection it already let out.

---

## 6. 🧩 Components

- **Interfaces / zones:** every firewall interface belongs to a zone with a trust level — e.g. `outside` (untrusted, the Internet), `inside` (trusted LAN), and `DMZ` (semi-trusted, for public-facing servers).
- **Rulebase / policy (ACLs):** the ordered list of allow/deny rules. On routers these are literally **Access Control Lists (ACLs)**; on firewalls they're "security policy" or "firewall rules."
- **Match criteria:** source/destination IP or subnet, ports, protocol, and (on advanced firewalls) application, user identity, and URL/category.
- **Action:** permit, deny/drop (silently discard), or reject (drop and send an error back), plus log.
- **State table:** the memory of active connections (stateful firewalls).
- **Default policy:** the fall-through action — should be **deny**.
- **Logging/monitoring:** records matches for alerting, forensics, and audits.
- **NGFW add-ons:** IPS engine, deep packet inspection (DPI), TLS/SSL decryption, application awareness, antivirus/malware filtering, threat-intelligence feeds.

---

## 7. 🏢 Real-World Example

A small company connects its office LAN to the Internet through a firewall. The security team wants:

- Employees can browse the web (outbound HTTP/HTTPS) and send/receive email.
- The public can reach the company's web server, which lives in a **DMZ**.
- Nobody on the Internet can reach the internal LAN directly.

They configure the firewall to **block unauthorized access from the Internet while allowing trusted services like web browsing and email**. Inbound TCP/443 is allowed *only* to the DMZ web server. All other unsolicited inbound traffic hits the default-deny rule and is dropped. Because the firewall is stateful, replies to employees' outbound browsing come back automatically without any special inbound rule.

---

## 8. 🪜 Step-by-Step Workflow

1. **Define zones/trust levels** — inside, outside, DMZ.
2. **Start from default-deny** — assume everything is blocked.
3. **Add explicit allow rules** for the services you actually need (e.g. LAN → Internet 80/443; Internet → DMZ 443).
4. **Order rules correctly** — most specific / highest priority first, because first match wins.
5. **Enable logging** on important rules (especially the final deny).
6. **Test** — confirm allowed traffic works and everything else is blocked.
7. **Monitor and tune** — review logs, remove stale rules, tighten anything too broad.

---

## 9. 📊 Diagram

**Rule-evaluation flow (first match wins, default-deny):**

```mermaid
flowchart TD
    A["Packet arrives at firewall"] --> B{"Matches Rule 1?"}
    B -- "Yes" --> R1["Apply Rule 1 action<br/>(permit / deny) + log"]
    B -- "No" --> C{"Matches Rule 2?"}
    C -- "Yes" --> R2["Apply Rule 2 action + log"]
    C -- "No" --> D{"...more rules..."}
    D -- "No match" --> E["Implicit DEFAULT-DENY<br/>drop + log"]
```

**Placement: firewall as the boundary, with a DMZ:**

```mermaid
flowchart LR
    NET["🌐 Internet<br/>(untrusted)"] --- FW["🧱 Firewall"]
    FW --- DMZ["DMZ zone<br/>Web / Mail server<br/>(semi-trusted)"]
    FW --- LAN["🏢 Internal LAN<br/>(trusted)"]
    subgraph Trusted_Boundary["Organization perimeter"]
        FW
        DMZ
        LAN
    end
```

> 📝 **Note:** Public-facing servers go in the **DMZ**, not on the internal LAN. If a DMZ server is compromised, the firewall still stands between the attacker and your trusted network.

---

## 10. 🆚 Comparison table(s)

**The four firewall types:**

| Type | OSI layer | What it inspects | Stateful? | Strengths | Weaknesses |
|------|-----------|------------------|-----------|-----------|------------|
| **Packet-filtering** | L3/L4 | Source/dest IP, port, protocol — each packet in isolation | ❌ Stateless | Very fast, simple, low resource use | No connection context; vulnerable to spoofing; blind to payload |
| **Stateful inspection** | L3/L4 (+ tracks sessions) | Same as above **plus** connection state in a state table | ✅ Yes | Auto-allows valid return traffic; blocks unsolicited inbound; the modern baseline | Still limited application visibility; state table can be a DoS target |
| **Proxy (application-level gateway)** | L7 | Terminates the connection and inspects full application content, then opens a new connection to the server | ✅ Yes | Deep app-layer inspection; hides internal hosts; strong for web-app threats | Slower (adds latency); per-application; more complex |
| **NGFW (Next-Generation)** | L3–L7 | Everything above **plus** DPI, application/user awareness, IPS, TLS decryption, malware/threat filtering | ✅ Yes | All-in-one modern threat defense; policy by app/user, not just port | Expensive; heavier; TLS decryption raises performance/privacy concerns |

> 🎯 **Exam:** Remember the progression — **packet filter → stateful → NGFW** climbs from "headers only, no memory" up to "full context, sees the application." A **proxy** is the odd one out: it *breaks* the connection into two and inspects the content in the middle.

**Permit vs Deny/Reject:**

| Action | What happens | Sender sees |
|--------|--------------|-------------|
| Permit / Allow | Packet passes | Normal connection |
| **Deny / Drop** | Packet silently discarded | Timeout (no reply) — good for hiding you exist |
| Reject | Packet discarded + error returned (e.g. ICMP unreachable/TCP RST) | Immediate "connection refused" |

---

## 11. 🛡️ Security Perspective

**Why it matters:** the firewall is your policy enforcement point at the boundary — the single most important control for keeping untrusted networks out.

**Best practices:**
- **Default-deny** everywhere; allow only what's explicitly needed (least privilege).
- Put public servers in a **DMZ**, never directly on the trusted LAN.
- Use **stateful** rules; avoid broad `any/any` allow rules.
- **Log** denies and review them; remove stale/shadowed rules regularly.
- Segment internal zones (user vs. server vs. management) so a breach can't move laterally.
- Keep firmware/signatures patched; on NGFWs keep IPS and threat feeds current.

**Common attacks / risks:**
- **IP spoofing** — forging a trusted source IP; a bare packet filter can be fooled. Mitigate with anti-spoofing rules and statefulness.
- **Fragmentation / evasion** — splitting a payload to slip past inspection. Mitigate with reassembly (proxy/NGFW).
- **State-table exhaustion (DoS)** — flooding half-open connections (SYN flood) to fill the state table. Mitigate with SYN cookies / connection limits.
- **Encrypted traffic hiding threats** — malware over TLS. NGFWs can decrypt/inspect, but that has performance and privacy trade-offs.
- **Misconfiguration** — the #1 real-world failure: an overly broad rule or a rule ordered wrong that unintentionally exposes a service.

> ⚠️ **Warning:** A firewall is not a complete defense. It doesn't stop threats that ride *allowed* traffic (phishing over permitted email, malware over permitted HTTPS) or attacks that originate *inside* the network. Pair it with IDS/IPS, endpoint protection, and segmentation.

---

## 12. ✅ Advantages

- Central, enforceable security policy at the network boundary.
- Blocks unauthorized inbound access and many external attacks.
- Enables segmentation and DMZ isolation.
- Provides logging/visibility for detection and compliance.
- Stateful/NGFW types add context and application-level defense.

## 13. ⛔ Limitations

- Doesn't protect against threats inside allowed traffic or from internal users.
- Only as good as its rules — misconfiguration is a leading cause of breaches.
- Can become a **bottleneck** or a **single point of failure** (mitigate with HA pairs).
- Deep inspection (proxy/NGFW, TLS decryption) adds latency and cost.
- Can't inspect encrypted traffic unless it decrypts it.

---

## 14. 🧠 Common Misconceptions

- **"A firewall makes me safe."** No — it's one layer. It won't stop phishing, insider misuse, or malware over an allowed channel.
- **"Firewalls block viruses."** A basic packet filter blocks *connections*, not *content*. Content/malware inspection needs a proxy or NGFW with DPI/antivirus.
- **"Rule order doesn't matter."** It absolutely does — first match wins, so a broad allow placed above a specific deny can silently override it.
- **"Stateless and stateful are the same."** Stateless judges each packet alone; stateful remembers connections and allows valid return traffic automatically.
- **"Default-allow with a few blocks is fine."** That's backwards. Start default-deny and allow only what's needed.

---

## 15. 💬 Interview Questions

**Beginner**
- *What is a firewall and what are its main functions?* → A boundary security device that permits/denies traffic by rules; filters traffic, segments networks, and protects the internal network.
- *What does default-deny mean?* → Anything not explicitly allowed is blocked; the safe fall-through policy.

**Intermediate**
- *Stateless vs. stateful firewall?* → Stateless inspects each packet in isolation (no memory); stateful tracks connection state in a table and auto-allows return traffic while blocking unsolicited inbound.
- *Where do you place a public web server and why?* → In a **DMZ**, so the firewall still separates it from the trusted LAN if it's compromised.
- *How does a proxy firewall differ from a stateful one?* → A proxy terminates the client connection, inspects the full application-layer content, then opens a new connection to the server; a stateful firewall mainly tracks L3/L4 connection state.

**Scenario**
- *Users can browse the web but replies get dropped on a new firewall. Why?* → Likely a stateless config or missing return-traffic handling — with a stateful firewall an outbound allow implicitly permits the matching reply; check that stateful inspection is enabled.
- *A specific "deny" rule seems ignored.* → A broader **allow** rule above it is matching first (first-match-wins) — reorder so the specific rule comes first.

---

## 16. 🎓 Certification Notes

- **Security+:** know firewall types (packet-filtering, stateful, proxy/application, NGFW/UTM), ACLs, implicit deny, DMZ/screened subnet placement, and that a WAF protects web apps specifically.
- **Network+:** stateless vs. stateful, ACL basics, host vs. network firewalls, placement at the network edge and between zones.
- **CCNA:** ACLs (standard vs. extended, order and implicit `deny any`), stateful inspection concept, zone-based ideas, and where the ASA/Firepower sits.

---

## 17. 🎯 Memory Trick

**"PSP-N"** for the four types in increasing depth: **P**acket-filter → **S**tateful → **P**roxy → **N**GFW ("Please Stop Poking my Network").

For the golden rule: **"Deny by default, allow on purpose."** And remember the rulebase reads like a bouncer's list — **top to bottom, first name that matches gets the verdict, everyone else is turned away.**

---

## 18. 📝 Summary

- A firewall filters traffic between trusted and untrusted networks using ordered allow/deny rules (ACLs).
- Functions: traffic filtering, network segmentation, protection from external threats.
- Rules are evaluated **top-to-bottom, first match wins**, with an implicit **default-deny** at the end.
- Types, deepest inspection last: **packet-filtering** (L3/4, stateless) → **stateful** (tracks connections) → **proxy** (L7, terminates & inspects) → **NGFW** (DPI + IPS + app/user awareness).
- Place public servers in a **DMZ**; keep the trusted LAN behind the firewall.
- It's one layer of defense — combine with IDS/IPS, segmentation, and endpoint security.

---

## 19. 🗺️ Learning Path

```mermaid
flowchart LR
    P1["OSI model"] --> P2["TCP/UDP & ports"] --> P3["IP addressing"]
    P3 --> T["🧱 Firewalls (this topic)"]
    T --> N1["IDS / IPS"]
    T --> N2["DMZ & segmentation"]
    T --> N3["VPNs"]
    T --> N4["NAT / proxies"]
```

---

## 20. 📺 Video References & Resources

> 📝 **Note:** A search-verified video from a well-known Hindi/English teaching channel for this exact topic wasn't confirmed at write time, so search links are provided below rather than an unverified URL. Prefer the trusted channels named.

### Best Hindi Video
- **Channel:** Gate Smashers / Sunny Classroom (Hindi) — well-known for firewall & network-security fundamentals.
- **Search link:** https://www.youtube.com/results?search_query=firewall+types+packet+filtering+stateful+proxy+NGFW+hindi (this is a YouTube *search*, not a specific verified video)
- **Why:** These channels explain firewall types clearly for exam prep in Hindi.

### Best English Video
- **Title:** "Understanding Packet Filtering, Stateful, and Next-Generation Firewalls | Cybersecurity Explained"
- **Link:** https://www.youtube.com/watch?v=e6zEvv03qxM
- **Approx duration:** ~10 min
- **Why:** Directly walks through packet-filtering, stateful, and next-gen firewall behavior — matches this topic. (Also excellent, well-known channels for the same material: PowerCert Animated Videos and Professor Messer — search: https://www.youtube.com/results?search_query=types+of+firewalls+explained+PowerCert )

### Official Documentation & Deeper Reading
- **Cisco — What Is a Firewall?** https://www.cisco.com/site/us/en/learn/topics/security/what-is-a-firewall.html
- **Palo Alto Networks — Types of Firewalls Defined and Explained:** https://www.paloaltonetworks.com/cyberpedia/types-of-firewalls
- **Check Point — 5 Types of Firewalls:** https://www.checkpoint.com/cyber-hub/network-security/what-is-firewall/5-types-of-firewalls-which-one-do-you-need/
- **Fortinet — What Is a Stateful Firewall?** https://www.fortinet.com/resources/cyberglossary/stateful-firewall
- **Hands-on idea:** In **Cisco Packet Tracer**, build inside/DMZ/outside zones and configure an extended ACL that permits only TCP/443 to the DMZ web server, with an implicit deny for everything else — then verify with `ping`/browser tests and read the ACL hit counters.
