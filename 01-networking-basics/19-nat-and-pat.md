# NAT & PAT — Network Address Translation 🔁

> **In one line:** NAT rewrites the IP addresses (and, for PAT, the ports) in a packet so devices with *private* addresses can talk to the *public* Internet through a shared, routable address.
> **Where it fits:** Learn before → IPv4 addressing, private vs public IP ranges, TCP/UDP ports. Learn next → Port forwarding, firewalls & stateful inspection, IPv6 (which reduces the need for NAT). Related → DHCP, subnetting, default gateway.

| For exams | Difficulty | Prerequisites |
|-----------|-----------|---------------|
| Security+, Network+, CCNA | Beginner/Intermediate | IPv4 addressing, private/public IPs, TCP/UDP ports |

---

## 1. 🧩 Why was this introduced?

The Internet uses **IPv4**, which has only about 4.3 billion addresses. That sounded like plenty in the 1980s. It isn't — there are far more devices than that today (phones, laptops, TVs, cameras, servers).

Two problems needed solving:

1. **IPv4 address exhaustion.** We can't give every device its own globally unique public IP. There simply aren't enough.
2. **Private networks still need Internet access.** Homes and offices use *private* IP ranges (like `192.168.x.x`, `10.x.x.x`, `172.16–31.x.x`) internally. Those addresses are **not routable** on the public Internet — no ISP will forward a packet whose destination is `192.168.1.10`, because millions of networks reuse the same private ranges.

**NAT (Network Address Translation)** was introduced to bridge that gap. It lets a whole private network share one (or a few) public IP addresses, and it translates between the private world and the public world at the border router.

> 🔑 **Key idea:** NAT is the reason your home has ~30 devices but your ISP gave you *one* public IP.

---

## 2. 📖 What is it?

> **NAT (Network Address Translation) is the process that allows devices in a private network to access externally addressable resources (e.g., the Internet) by converting private IP addresses to public IP addresses — and vice versa on the way back. NAT also provides a layer of security by masking internal IP addresses.**

NAT runs on the **border device** — usually a router or firewall — that sits between the private LAN and the public Internet. As packets cross that border, NAT rewrites address fields so the outside world only ever sees the public IP, never the internal private ones.

### Types of NAT

| # | Type | Mapping | Plain-English |
|---|------|---------|---------------|
| 1 | **Static NAT** | One private IP → **one** fixed public IP (1:1) | A permanent, dedicated public address for one internal host (e.g., a web server). |
| 2 | **Dynamic NAT** | One private IP → **one** public IP from a **pool** | Internal hosts borrow a public IP from a shared pool for the duration of a session. Still 1:1, just not fixed. |
| 3 | **PAT (Port Address Translation)** | **Many** private IPs → **one** public IP, distinguished by **port number** | Many hosts share a single public IP. Also called **NAT overload**. This is what home/office routers use. |

> 📝 **Note:** PAT is a *type* of NAT, not something separate from it. "NAT overload" and "PAT" are the same thing — the two terms are used interchangeably, especially in Cisco material.

### What is PAT (Port Address Translation)?

> **PAT (Port Address Translation) is a type of NAT that lets multiple devices on a LAN map to a single public IP address, each distinguished by a different port number. By assigning a unique port per connection, one public IP can serve many devices at once. Key points:**
>
> - **Converts multiple private IPs to one public IP.**
> - **Uses port numbers to differentiate between devices/connections.**
> - **Commonly used in home and office networks to conserve IP addresses.**

---

## 3. ⭐ Why is it important?

- **It's everywhere.** Almost every home and small-office Internet connection runs PAT. If you understand NAT, you understand how your traffic actually reaches the Internet.
- **It saved IPv4.** NAT (specifically PAT) is the single biggest reason we didn't run completely out of usable IPv4 space years ago.
- **It's a security boundary.** Because inside hosts aren't directly reachable from outside, NAT acts as an implicit filter — outsiders can't just connect to your laptop.
- **It shows up constantly in troubleshooting.** "Why can't the outside reach my server?" is very often a NAT/port-forwarding question.

> 🎯 **Exam:** Know the three types (static, dynamic, PAT/overload), which one conserves the most addresses (**PAT**), and that PAT uses **ports** to tell connections apart.

---

## 4. ⚙️ How does it work?

Think of NAT as a translator with a notebook (the **NAT translation table**).

1. A private host (`192.168.1.10`) sends a packet to a public server (`93.184.216.34:443`).
2. The packet hits the NAT router on its way out. The source address is a private IP, which can't survive on the Internet.
3. NAT **rewrites the source**: it swaps `192.168.1.10` for the router's public IP (`203.0.113.5`). For **PAT**, it also picks a unique **source port** and records that too.
4. NAT writes this mapping into its translation table so it can reverse it later.
5. The packet goes out with a fully public, routable source address. The server replies to `203.0.113.5:<port>`.
6. The reply comes back to the NAT router. NAT **looks up the table**, finds which internal host that port belongs to, rewrites the destination back to `192.168.1.10`, and forwards it inside.

The inside host never knows its address was rewritten. The outside server never learns the private address. That's translation in both directions.

---

## 5. 🔬 Internal Working

The magic is in **which header fields get rewritten** and **what the table stores**.

**For plain NAT (static/dynamic)** the router rewrites only the **IP layer**:

- Outbound: source IP `private → public`.
- Inbound: destination IP `public → private`.
- Mapping is **1:1** — one public IP per active internal host at a time.

**For PAT (overload)** the router rewrites the **IP layer *and* the transport (TCP/UDP) port**:

- Outbound: source IP `private → single public IP`, **and** source port `original → unique port`.
- The tuple stored is roughly: `(inside IP, inside port) ↔ (public IP, translated port)`.
- Inbound replies are matched back using the **translated port** as the key, so one public IP can support thousands of simultaneous connections.

Because PAT keys on port numbers, it must track **connection state** — it needs to know a flow exists to translate the return traffic. That's why NAT is almost always **stateful** and lives on stateful firewalls.

> ⚠️ **Warning:** If two inside hosts happen to pick the same source port, PAT quietly assigns a *different* translated port to keep them distinct. The port you see leave the router is often not the port the host chose.

---

## 6. 🧱 Components

- **Inside local address** — the private IP as seen *inside* the LAN (e.g., `192.168.1.10`).
- **Inside global address** — the public IP that the inside host appears as *outside* (e.g., `203.0.113.5`).
- **Outside global address** — the real public IP of the remote server (e.g., `93.184.216.34`).
- **NAT translation table** — the notebook mapping inside ↔ outside entries; for PAT it also stores ports.
- **NAT device** — the router or firewall at the network edge doing the rewriting.
- **Address pool** (dynamic NAT only) — the set of public IPs hosts can borrow from.

> 💡 **Tip:** Cisco's four terms (inside local / inside global / outside local / outside global) confuse everyone. Read them as: *"which side of the border, and which side of the translation."* Inside = your LAN's host; global = the public-facing value.

---

## 7. 🌍 Real-World Example

Your home has a laptop, a phone, and a smart TV, all on `192.168.1.x`. Your ISP gave you **one** public IP: `203.0.113.5`.

- The laptop (`192.168.1.10`) opens YouTube.
- The phone (`192.168.1.11`) loads Instagram.
- The TV (`192.168.1.12`) streams Netflix.

All three leave the router as `203.0.113.5`, but with **different source ports**. When Netflix replies, the router checks the port on the incoming packet, sees it belongs to the TV, and sends it there. Three devices, one public IP — that's **PAT** doing its job.

A **static NAT** example: a company hosts a web server internally at `10.0.0.20` and permanently maps it to public `203.0.113.9`, so customers on the Internet can always reach it at the same address.

---

## 8. 🪜 Step-by-Step Workflow (PAT, outbound + return)

1. Inside host `192.168.1.10:51000` sends a packet to `93.184.216.34:443`.
2. Packet reaches the NAT router (the LAN's default gateway).
3. Router rewrites the **source** to `203.0.113.5:40001` (its public IP + a chosen unique port).
4. Router records the mapping: `192.168.1.10:51000 ↔ 203.0.113.5:40001`.
5. Packet goes out to the Internet with a fully public source address.
6. Server replies to `203.0.113.5:40001`.
7. Reply hits the router; it looks up port `40001` in the table.
8. Router rewrites the **destination** back to `192.168.1.10:51000`.
9. Packet is delivered inside to the original host. Neither side ever saw the other's "hidden" address.

---

## 9. 📊 Diagram

**PAT — many hosts, one public IP, distinguished by port:**

```mermaid
graph LR
    A[192.168.1.10:5001] --> N{NAT/PAT<br/>router}
    B[192.168.1.11:5002] --> N
    C[192.168.1.12:5003] --> N
    N -->|All as 203.0.113.5 with unique ports| I[(Internet)]
```
*PAT lets many private hosts share one public IP, distinguished by port number.*

**Return-traffic lookup (sequence):**

```mermaid
sequenceDiagram
    participant H as Host 192.168.1.10:51000
    participant R as NAT/PAT Router
    participant S as Server 93.184.216.34:443
    H->>R: src=192.168.1.10:51000 dst=server:443
    Note over R: Rewrite src → 203.0.113.5:40001<br/>store mapping in NAT table
    R->>S: src=203.0.113.5:40001 dst=server:443
    S->>R: dst=203.0.113.5:40001
    Note over R: Look up port 40001 → 192.168.1.10:51000
    R->>H: dst=192.168.1.10:51000
```

---

## 10. 🆚 Comparison Table(s)

### NAT vs PAT (the one people confuse)

| Aspect | NAT (static / dynamic) | PAT (overload) |
|--------|------------------------|----------------|
| Mapping | 1 private IP ↔ 1 public IP | Many private IPs ↔ 1 public IP |
| Uses port numbers? | No — translates IP only | **Yes** — ports distinguish connections |
| Public IPs needed | One per active host (or a pool) | Just **one** for the whole LAN |
| Address conservation | Low (static) / medium (dynamic) | **Highest** |
| Typical use | Static: publish an internal server. Dynamic: pooled outbound access | Home/office Internet access (the default) |
| Also known as | — | NAT overload |

### The three NAT types at a glance

| Type | Relationship | Public address source | Example use |
|------|--------------|-----------------------|-------------|
| **Static NAT** | 1:1, fixed | One dedicated public IP | Reachable internal web/mail server |
| **Dynamic NAT** | 1:1, temporary | Borrowed from a pool | Outbound access when you own several public IPs |
| **PAT / overload** | Many:1 | Single shared public IP + ports | Almost every home router |

### Translation table (what a PAT table looks like)

| Inside (local) IP:port | Public (global) IP:port | Remote destination |
|------------------------|--------------------------|--------------------|
| `192.168.1.10:51000`   | `203.0.113.5:40001`      | `93.184.216.34:443` |
| `192.168.1.11:49500`   | `203.0.113.5:40002`      | `31.13.71.36:443`   |
| `192.168.1.12:60000`   | `203.0.113.5:40003`      | `45.57.0.12:443`    |

*Same public IP on every row — the **port** is what keeps the flows apart.*

---

## 11. 🔒 Security Perspective

- **Address hiding.** NAT masks internal IPs, so attackers scanning from the Internet see only the public IP, not your internal topology. This is a real (if incidental) benefit.
- **Implicit inbound filtering.** With PAT, there's no table entry for unsolicited inbound connections, so they're dropped. Outsiders can't just reach an inside host that didn't start the conversation.

> ⚠️ **Warning:** NAT is **not a firewall.** It's not designed as a security control — the filtering is a side effect. Don't rely on NAT alone; use a real stateful firewall with explicit rules.

- **Port forwarding = deliberate holes.** Opening a port through NAT to reach an internal service exposes that service. Each forward is attack surface.
- **NAT and logging/attribution.** Because many users share one public IP, external logs can't tell your users apart. Investigators need the NAT/PAT mapping (with timestamps and ports) to trace an action back to a specific host — important for incident response and legal requests (**CGN/Carrier-Grade NAT** makes this even harder at ISP scale).
- **Breaks end-to-end and some protocols.** Protocols that embed IPs in the payload (older FTP, SIP/VoIP, some VPNs) can break through NAT and need helpers (ALGs) or NAT traversal.

---

## 12. ✅ Advantages

- Conserves scarce IPv4 addresses — one public IP serves a whole network (PAT).
- Hides internal addressing from the outside world.
- Provides implicit protection against unsolicited inbound connections.
- Lets you change ISPs/public IPs without renumbering the internal LAN.
- Simple and universally supported on routers and firewalls.

## 13. ⛔ Limitations

- Breaks true **end-to-end connectivity** — the outside can't directly initiate to an inside host without port forwarding.
- Complicates protocols that carry IPs/ports inside the payload (FTP, SIP, some IPsec VPNs).
- Adds processing and a state table the device must maintain (memory/CPU at scale).
- Complicates logging and attribution — many hosts hide behind one IP.
- Not a real security control; gives a false sense of safety if mistaken for a firewall.

---

## 14. 🧠 Common Misconceptions

- **"NAT is a firewall."** No. It hides and translates addresses; it doesn't inspect or enforce security policy. Filtering is a side effect, not a feature.
- **"PAT and NAT are totally different things."** PAT *is* a type of NAT (NAT overload). PAT rewrites ports in addition to IPs.
- **"NAT gives you privacy on the Internet."** It hides your *internal* IP from servers, but your ISP-assigned public IP is still visible, and cookies/logins identify you regardless.
- **"Static NAT means many-to-one."** No — static NAT is strictly **1:1** and fixed. Many-to-one is PAT.
- **"NAT makes IPv6 unnecessary / IPv6 needs NAT."** NAT was a workaround for IPv4 scarcity. IPv6 has enough addresses that host-level NAT isn't needed for that purpose.

---

## 15. 🎤 Interview Questions

**Beginner**
- *What problem does NAT solve?* → IPv4 exhaustion + letting non-routable private IPs reach the Internet.
- *Name the three types of NAT.* → Static, dynamic, and PAT (overload).
- *What does PAT use to tell connections apart?* → Unique **port numbers**.

**Intermediate**
- *Difference between dynamic NAT and PAT?* → Dynamic NAT is still 1:1 (borrows a public IP per host from a pool); PAT is many:1 using ports.
- *Why is NAT usually stateful?* → It must remember outbound mappings to translate return traffic correctly.
- *Which NAT type would you use to publish an internal web server?* → Static NAT (fixed 1:1 mapping).

**Scenario**
- *A user behind a home router can browse the web fine, but a colleague can't reach their PC from outside. Why?* → PAT has no inbound mapping for unsolicited traffic; you'd need explicit **port forwarding** to expose that host.
- *Two inside hosts both use source port 51000. How does PAT keep them separate?* → It assigns each a **different translated port** on the public IP and tracks both in the table.

---

## 16. 📜 Certification Notes

- **Security+:** Know NAT as an address-hiding/conservation mechanism and its (limited) security role. Know PAT/overload and that NAT ≠ firewall.
- **Network+:** Static vs dynamic NAT vs PAT, port forwarding, and when each applies.
- **CCNA:** Terminology — **inside local, inside global, outside local, outside global** — plus configuring static NAT, dynamic NAT (with a pool), and **PAT (`overload`)**. Expect to read a translation table.

---

## 17. 🎯 Memory Trick

- **"One-to-one, one-to-pool, many-to-one."** = Static → Dynamic → PAT.
- **PAT = Ports Are the Trick.** The port number is what lets many hosts share one public IP.
- Static NAT is like a **reserved parking spot** (always yours). Dynamic NAT is **valet from a lot** (you get *a* spot). PAT is a **shuttle bus** — everyone rides the one vehicle, and your **seat number (port)** is how the driver returns you to the right stop.

---

## 18. 📝 Summary

- NAT converts **private ↔ public** IP addresses at the network edge so private LANs can reach the Internet.
- It exists to fight **IPv4 exhaustion** and because private IPs aren't routable publicly.
- **Static NAT** = 1:1 fixed. **Dynamic NAT** = 1:1 from a pool. **PAT/overload** = many:1 using **ports**.
- PAT is what nearly every home/office router runs — one public IP for the whole network.
- NAT rewrites IP (and, for PAT, port) header fields and tracks mappings in a **stateful translation table**.
- It hides internal addresses and blocks unsolicited inbound traffic — but it is **not** a firewall.

---

## 19. 🧭 Learning Path

```mermaid
graph LR
    P1[IPv4 addressing] --> P2[Private vs public IPs]
    P2 --> P3[TCP/UDP ports]
    P3 --> T((NAT & PAT))
    T --> N1[Port forwarding]
    T --> N2[Firewalls & stateful inspection]
    T --> N3[IPv6]
```

---

## 📺 Video References & Resources

### Best Hindi Video
- **Title:** Lec-66: NAT Explained — Network Address Translation with example (Hindi)
- **Channel:** Gate Smashers
- **Link:** https://www.youtube.com/watch?v=47PUj7OSGkA
- **Approx duration:** ~10 min
- **Why recommended:** Gate Smashers is a trusted Hindi channel for networking/GATE prep; clear, example-driven NAT explanation.
- **Also good (Hindi, NAT + PAT together):** "What is NAT & PAT | how it works | Hindi" — https://www.youtube.com/watch?v=uZU8ArfzNkE

### Best English Video
- **Title:** NAT & PAT Explained in 5 minutes
- **Channel:** (search result — short animated explainer)
- **Link:** https://www.youtube.com/watch?v=VHYgmaEU-lg
- **Approx duration:** ~5 min
- **Why recommended:** Concise, visual, covers NAT and PAT together — ideal for a first pass or quick revision.
- **Deeper (all three types):** "NAT vs PAT, Static vs Dynamic — demystified!" — https://www.youtube.com/watch?v=KA56kj23RPU
- **Hands-on (Wireshark shows every translation):** https://www.youtube.com/watch?v=PscmYeDZhlY

> 📝 **Note:** URLs above come from live search results and were not opened/verified individually. If a link is stale, use this search: https://www.youtube.com/results?search_query=NAT+PAT+static+dynamic+overload+explained

### Official Documentation & Deeper Reading
- **Cisco** — NAT concepts and configuration (inside local/global terminology, static/dynamic/PAT).
- **Cloudflare Learning Center** — "What is NAT?" for a vendor-neutral overview.
- **GeeksforGeeks** — Network Address Translation (NAT): https://www.geeksforgeeks.org/computer-networks/network-address-translation-nat/
- **IPCisco** — "What is NAT? 3 NAT Types Explained": https://ipcisco.com/lesson/nat-network-address-translation/
- **Hands-on idea:** In **Cisco Packet Tracer**, build one router + two PCs, configure PAT (`ip nat inside source list … interface … overload`), then run `show ip nat translations` to watch the table fill as you generate traffic. Or capture in **Wireshark** and compare source IP/port before and after the NAT router.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What does NAT stand for?

- A. Network Access Table
- B. Network Address Translation
- C. Node Address Transfer
- D. Named Address Type

<details><summary>Answer</summary>

**B.** NAT = Network Address Translation, converting private IPs to public IPs and back at the network edge.

</details>

**Q2.** What primarily distinguishes connections in PAT?

- A. MAC addresses
- B. Port numbers
- C. VLAN IDs
- D. TTL values

<details><summary>Answer</summary>

**B.** PAT assigns a unique port per connection so many hosts can share one public IP.

</details>

**Q3.** Which NAT type maps one private IP to one fixed public IP (1:1)?

- A. Static NAT
- B. Dynamic NAT
- C. PAT
- D. NAT overload

<details><summary>Answer</summary>

**A.** Static NAT is a permanent 1:1 mapping, e.g., for publishing an internal server.

</details>

**Q4.** PAT is also commonly known as what?

- A. Static NAT
- B. NAT overload
- C. Port forwarding
- D. Dynamic NAT

<details><summary>Answer</summary>

**B.** PAT and "NAT overload" are the same thing (especially in Cisco material).

</details>

**Q5.** Which core problem was NAT introduced to address?

- A. Slow DNS resolution
- B. IPv4 address exhaustion and non-routable private IPs
- C. Broadcast storms
- D. Weak encryption

<details><summary>Answer</summary>

**B.** NAT bridges the gap caused by IPv4 exhaustion and the fact that private IPs aren't routable on the public Internet.

</details>

### 🟡 Medium

**Q6.** What header fields does PAT rewrite that plain NAT does not?

- A. Only the destination MAC
- B. The transport-layer port in addition to the IP address
- C. The TTL and checksum
- D. The VLAN tag

<details><summary>Answer</summary>

**B.** Plain NAT rewrites only the IP; PAT rewrites the IP and the TCP/UDP source port so one public IP serves many hosts.

</details>

**Q7.** How does dynamic NAT differ from PAT?

- A. Dynamic NAT is many:1; PAT is 1:1
- B. Dynamic NAT is still 1:1 (borrowing a public IP per host from a pool); PAT is many:1 using ports
- C. They are identical
- D. Dynamic NAT uses ports; PAT does not

<details><summary>Answer</summary>

**B.** Dynamic NAT remains a 1:1 mapping drawn from a pool; PAT overloads a single public IP for many hosts via ports.

</details>

**Q8.** Why is NAT almost always stateful?

- A. Because it encrypts traffic
- B. Because it must remember outbound mappings to translate return traffic correctly
- C. Because it operates at Layer 2
- D. Because it assigns IP addresses

<details><summary>Answer</summary>

**B.** NAT must track flows in a translation table so it can reverse the mapping for return packets — hence stateful.

</details>

**Q9.** In Cisco terminology, what is the "inside global" address?

- A. The private IP as seen inside the LAN
- B. The public IP the inside host appears as outside
- C. The remote server's public IP
- D. The default gateway's MAC

<details><summary>Answer</summary>

**B.** Inside global is the public-facing value for an inside host; inside local is its private LAN IP.

</details>

**Q10.** In a PAT translation table, what keeps flows sharing one public IP apart?

- A. The destination IP
- B. The translated port number
- C. The protocol version
- D. The MAC address

<details><summary>Answer</summary>

**B.** Every row can share the same public IP; the translated port is the key that distinguishes the flows.

</details>

### 🔴 Difficult

**Q11.** A user behind a home router browses fine, but a colleague can't reach that user's PC from outside. Why?

- A. The router blocks all outbound traffic
- B. PAT has no inbound mapping for unsolicited traffic; explicit port forwarding is needed to expose the host
- C. The PC has no public IP because IPv6 is disabled
- D. The firewall dropped the DNS request

<details><summary>Answer</summary>

**B.** PAT only creates mappings for connections initiated inside; unsolicited inbound has no entry, so port forwarding is required to expose the host.

</details>

**Q12.** Two inside hosts both choose source port 51000. How does PAT keep them separate?

- A. It drops one connection
- B. It assigns each a different translated port on the public IP and tracks both in the table
- C. It gives each a different public IP
- D. It uses their MAC addresses

<details><summary>Answer</summary>

**B.** PAT quietly assigns distinct translated ports so the flows stay unambiguous — the port leaving the router often isn't the one the host chose.

</details>

**Q13.** Which NAT type would you use to publish an always-reachable internal web server, and why?

- A. Dynamic NAT, because it borrows from a pool
- B. Static NAT, because it's a fixed 1:1 mapping so customers always reach the same address
- C. PAT, because it conserves the most addresses
- D. No NAT; put it on a private IP

<details><summary>Answer</summary>

**B.** A public server needs a permanent, predictable public address — a static 1:1 NAT mapping.

</details>

**Q14.** Why is the claim "NAT is a firewall" a misconception, with what practical implication?

- A. NAT inspects packets like a firewall, so it's true
- B. NAT hides/translates addresses; its inbound filtering is a side effect, not policy enforcement — don't rely on it alone, use a real stateful firewall
- C. NAT encrypts traffic but a firewall doesn't
- D. NAT operates at Layer 7

<details><summary>Answer</summary>

**B.** NAT's blocking of unsolicited inbound is incidental, not a security policy; a real stateful firewall with explicit rules is still required.

</details>

**Q15.** Why do CGN (Carrier-Grade NAT) and PAT complicate incident investigation?

- A. They encrypt all logs
- B. Many users share one public IP, so external logs can't distinguish users without the NAT/PAT mapping (timestamps + ports)
- C. They change the destination server's IP
- D. They disable logging entirely

<details><summary>Answer</summary>

**B.** Since many hosts hide behind one public IP, investigators need the time-stamped NAT/PAT port mapping to attribute an action to a specific host — harder still at ISP-scale CGN.

</details>

---

### 📊 Readiness Score

| Tier | Score |
|------|-------|
| 🟢 Easy | ___ / 5 |
| 🟡 Medium | ___ / 5 |
| 🔴 Difficult | ___ / 5 |
| **Total** | **___ / 15** |

**How ready are you?** 13–15 = exam-ready · 10–12 = solid, review weak spots · 7–9 = revisit this module · below 7 = re-read before moving on.
