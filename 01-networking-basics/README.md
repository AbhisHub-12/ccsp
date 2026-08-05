# Networking — Deep Study Guide 🌐

> A beginner-friendly-but-deep networking guide built for **CompTIA Security+,
> Network+, CCNA fundamentals**, cybersecurity beginners, interview prep, and
> revision. Each topic is its own file using a consistent instructor-style
> template — explained in plain language **without** cutting technical depth.

Every topic file follows the same structure: **Why it was introduced → What it
is → Why it matters → How it works → Internal working → Components → Real-world
example → Step-by-step → Mermaid diagram(s) → Comparison tables → Security
perspective → Advantages / Limitations → Common misconceptions → Interview
questions → Certification notes → Memory trick → Summary → Learning path →
Hindi + English video references + official docs.**

> 💡 Diagrams are **Mermaid** (render on GitHub). Each topic links a **Hindi**
> and an **English** video plus official docs (Cisco / Cloudflare / Microsoft
> Learn / RFCs).

---

## Recommended learning path

```mermaid
flowchart TD
    A[1-2 Models & Transport<br/>OSI/TCP-IP · TCP vs UDP] --> B[3-5 Addressing<br/>IPv4/IPv6 · Classes/APIPA · Subnetting]
    B --> C[6-9 Identity & Core Services<br/>MAC/cast · ARP · DNS · DHCP]
    C --> D[10-12 Devices & Ports<br/>Routing · Switching · Ports]
    D --> E[13-15 Quality & Layout<br/>Metrics · CRC · Topologies]
    E --> F[16-20 Segmentation & Security<br/>VLAN · VPN · Firewall · NAT · SSH]
```

## Topics

| # | Topic | Covers |
|---|-------|--------|
| 01 | [OSI & TCP/IP Models](01-osi-and-tcp-ip-models.md) | 7 layers, mapping, encapsulation & PDUs |
| 02 | [TCP vs UDP & the Three-Way Handshake](02-tcp-vs-udp-and-handshake.md) | reliability, SYN/SYN-ACK/ACK |
| 03 | [IP Addressing: IPv4 vs IPv6](03-ip-addressing-ipv4-vs-ipv6.md) | structure, notation, address space |
| 04 | [IP Address Classes & APIPA](04-ip-address-classes-and-apipa.md) | classes A–E, private ranges, 169.254.x.x |
| 05 | [Subnetting & CIDR](05-subnetting-and-cidr.md) | masks, /prefix, hosts, worked examples |
| 06 | [MAC Addressing & Cast Types](06-mac-addressing-and-cast-types.md) | 48-bit MAC, unicast/multicast/anycast/broadcast |
| 07 | [ARP](07-arp.md) | MAC↔IP resolution, ARP cache, ARP spoofing |
| 08 | [DNS](08-dns.md) | resolvers, record types, caching, DNS attacks |
| 09 | [DHCP & the DORA Process](09-dhcp-and-dora.md) | Discover/Offer/Request/Ack, leases, snooping |
| 10 | [Routing & Routers](10-routing-and-routers.md) | routing tables, static/dynamic, gateways |
| 11 | [Switching, Hubs & Domains](11-switching-hubs-and-domains.md) | MAC learning, collision vs broadcast domains |
| 12 | [Ports & Common Protocols](12-ports-and-common-protocols.md) | physical/logical ports, common-ports table |
| 13 | [Network Performance Metrics](13-network-performance-metrics.md) | ping/RTT, latency, jitter, bandwidth, loss |
| 14 | [Error Detection & CRC](14-error-detection-and-crc.md) | error types, CRC, checksums |
| 15 | [Network Topologies](15-network-topologies.md) | bus, star, ring, mesh, tree, hybrid |
| 16 | [VLANs & Trunk/Access Ports](16-vlans-and-trunk-access-ports.md) | 802.1Q, segmentation, VLAN hopping |
| 17 | [VPN](17-vpn.md) | tunneling, IPsec/SSL, site-to-site vs remote |
| 18 | [Firewalls](18-firewalls.md) | packet-filter/stateful/proxy/NGFW, rules |
| 19 | [NAT & PAT](19-nat-and-pat.md) | static/dynamic NAT, PAT overload |
| 20 | [Remote Access: Telnet & SSH](20-remote-access-telnet-and-ssh.md) | plaintext vs encrypted, keys |

**Total:** 20 topic files. Fundamentals added beyond the original notes:
**subnetting & CIDR**, a **common-ports/protocols** reference, and
**encapsulation/PDU** detail.

---

## Related
- [Course 1 · Module 06 — Network Basics: OSI & TCP/IP Models](../02-ethical-hacking-foundation/module-06-network-basics-osi-and-tcp-models.md)
- [GLOSSARY.md](../GLOSSARY.md)

> 📄 **Legacy single-page version:** the original all-in-one handbook is kept at
> [networking-basics.md](networking-basics.md) for quick reference. The numbered
> files above are the expanded, per-topic deep guide.
