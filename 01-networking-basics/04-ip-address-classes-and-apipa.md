# IP Address Classes (A–E), Private Ranges & APIPA 🏷️

> **In one line:** the classful scheme that split the IPv4 address space into fixed-size blocks (A, B, C, D, E) by looking at the first octet, plus the special "private" ranges you reuse behind a router and the "APIPA" address a host gives itself when DHCP fails.
> **Where it fits:** Learn before → binary/decimal, IPv4 addressing basics, subnet masks. Learn next → subnetting & CIDR, DHCP, NAT. Related → loopback (127.0.0.0), broadcast, multicast.

| For exams | Difficulty | Prerequisites |
|-----------|-----------|---------------|
| Security+, Network+, CCNA | Beginner/Intermediate | IPv4 addressing, subnet masks, binary |

---

## 1. Why was this introduced? 🤔

In the early days of the Internet (the 1980s), engineers needed a simple way to tell how big a network was just by reading the address. There were no flexible subnet masks yet, so the designers split the whole IPv4 space into a few fixed sizes. Look at the **first octet** (the leading number) and you instantly know whether the address belongs to a huge network, a medium one, or a small one. That's **classful addressing**.

It solved a real problem — quick, mask-free classification — but it was wasteful. A company that needed 300 hosts had to take a whole Class B (65,534 hosts) because a Class C (254 hosts) was too small. That waste is exactly why **CIDR** and modern subnetting later replaced strict classes. You still need to know the classes, though: certifications test them, older docs assume them, and the "class" idea still shapes how private ranges are described.

> 🔑 **Key idea:** the class is decided by the value of the **first octet** alone.

---

## 2. What is it? 📖

An IPv4 address is 32 bits, written as four decimal octets (e.g. `192.168.1.10`). **Classful addressing** divides that space into five classes based on the leading bits of the first octet:

- **Class A, B, C** — used for normal host (unicast) addressing, for large, medium, and small networks respectively.
- **Class D** — reserved for **multicast** (one-to-many delivery), not host addressing.
- **Class E** — reserved for **experimental/research** use, not normal host addressing.

Each of A, B, and C has a **default subnet mask** that decides how much of the address is the **network ID** and how much is the **host ID**.

> 📝 **Note:** classes D and E exist but you don't assign them to ordinary hosts. Remember them for exams; you won't configure a PC with a Class E address.

---

## 3. Why is it important? ⭐

- **Reading any address fast:** one glance at the first octet tells you the class, the default mask, and roughly how many hosts fit.
- **Foundation for subnetting/CIDR:** you can't understand "borrowing bits" or `/24` until you know what the *default* network/host split was.
- **Private ranges are described by class:** the RFC 1918 private blocks are still commonly labelled "Class A/B/C private", so this vocabulary shows up in real network design.
- **Troubleshooting:** spotting a `169.254.x.x` address on a machine (APIPA) is one of the fastest ways to diagnose "my DHCP isn't working."
- **Exams love it:** Network+, Security+, and CCNA all test class ranges, private ranges, loopback, and APIPA.

---

## 4. How does it work? 🔧

The class comes from the **high-order bits** of the first octet. The pattern of leading `0`s and `1`s draws a fixed boundary:

| Leading bits | Class | First-octet range |
|--------------|-------|-------------------|
| `0…`   | A | 1–126 |
| `10…`  | B | 128–191 |
| `110…` | C | 192–223 |
| `1110…`| D (multicast) | 224–239 |
| `1111…`| E (experimental) | 240–255 |

Once you know the class, you know the **default mask**, which tells you which octets are the network part (fixed) and which are the host part (assignable):

- **Class A:** first octet = network, last three = hosts → mask `255.0.0.0` (`/8`).
- **Class B:** first two octets = network, last two = hosts → mask `255.255.0.0` (`/16`).
- **Class C:** first three octets = network, last octet = hosts → mask `255.255.255.0` (`/24`).

> ⚠️ **Warning:** the number **127** (Class A range technically goes to 127) is carved out for **loopback**. `127.0.0.0` is not a usable Class A network for hosts — see the class table below.

---

## 5. Internal Working 🧠

Under the hood, an address split into **network** and **host** portions drives two things: routing and the special addresses inside each network.

- **Network ID:** all host bits set to `0`. It *names* the network; you never assign it to a device. For a Class C like `192.168.1.0/24`, `192.168.1.0` is the network ID.
- **Broadcast address:** all host bits set to `1`. It reaches every host on that network at once. For `192.168.1.0/24`, that's `192.168.1.255`.
- **Usable hosts:** everything between network ID and broadcast. That's why a Class C `/24` gives `256 − 2 = 254` usable hosts (subtract network + broadcast).

Routers compare a destination address against their routing table using the mask to decide the next hop. Multicast (Class D) is handled differently — those addresses map to group membership (a host "joins" a group) rather than to a single interface.

> 💡 **Tip:** "minus 2" (network + broadcast) is why host counts are 254, 65,534, 16,777,214 — not 256, 65,536, 16,777,216.

---

## 6. Components 🧩

- **First octet** — the class selector.
- **Network portion** — fixed part that identifies the network.
- **Host portion** — variable part that identifies a device on that network.
- **Default subnet mask** — the class's built-in network/host boundary.
- **Loopback (`127.0.0.0`)** — a Class A range reserved for a host to talk to itself (`127.0.0.1` = "localhost").
- **Private ranges (RFC 1918)** — blocks reserved for internal use, not routed on the public Internet.
- **APIPA (`169.254.0.0/16`)** — self-assigned fallback address when DHCP is unreachable.

---

## 7. Class Ranges — the master table 📊

> 🎯 **Exam:** memorize this table. First-octet range + default mask + host count are classic questions.

| Address Class | First Octet (Network ID) | Default Subnet Mask | # Networks | # Hosts per network |
|---------------|--------------------------|---------------------|------------|---------------------|
| **Class A** | 1–126 (0.0.0.0) | 255.0.0.0 (`/8`) | 126 | 16,777,214 |
| **Class B** | 128–191 (10.0.0.0) | 255.255.0.0 (`/16`) | 16,384 | 65,534 |
| **Class C** | 192–223 (0.0.0.0) | 255.255.255.0 (`/24`) | 2,097,152 | 254 |
| **Class D** | 224–239 | — (multicast, no host mask) | — | — |
| **Class E** | 240–255 | — (experimental) | — | — |

> 📝 **Note:** *Class A loopback address: `127.0.0.0`.* This is why the usable Class A first-octet range for real networks stops at **126** — 127 is reserved for loopback.

**How to read the classes:** the leading octet identifies the class — **Class A** for very large networks (few networks, millions of hosts each), **Class B** for medium networks, and **Class C** for many small networks (254 hosts each). **Classes D (multicast) and E (experimental)** exist but aren't used for normal host addressing.

---

## 8. Private IP Addresses (RFC 1918) 🔒

Certain blocks inside A, B, and C are reserved as **private** — free to reuse inside any organization, but never routed on the public Internet. A router with a public address performs **NAT** to let these internal hosts reach the outside world.

```
Class A : 10.0.0.1     – 10.255.255.254
Class B : 172.16.0.1   – 172.31.255.254
Class C : 192.168.0.1  – 192.168.255.254
```

- **10.0.0.0/8** — one enormous private Class A block.
- **172.16.0.0 – 172.31.0.0** — 16 private Class B blocks (`172.16` through `172.31`).
- **192.168.0.0/16** — the private Class C range you see on almost every home router.

> ⚠️ **Warning:** public routers **drop** packets whose source is an RFC 1918 address. Private ranges only work locally; they need NAT to touch the Internet.

---

## 9. APIPA — Automatic Private IP Addressing 🆘

> 🔑 **APIPA assigns a device a temporary IP address in the `169.254.0.0/16` range (not `192.254.0.0`), when it fails to receive an IP address from a DHCP server. This lets the device communicate with other devices on the same local network that also have APIPA addresses, but it won't have Internet access or external network communication.**

Here's the story: a host is set to get its address automatically (DHCP). It broadcasts for a DHCP server. If **no server answers** — server is down, cable unplugged, VLAN misconfigured — the host doesn't just give up. On Windows (and similar behavior elsewhere), it **self-assigns** an address from `169.254.0.1 – 169.254.255.254`, checks that no one else on the wire is using it, and keeps that address until DHCP comes back.

- The whole APIPA block is **`169.254.0.0/16`** with mask `255.255.0.0`.
- APIPA gives you a **link-local** address — good only on the local segment.
- **No default gateway** is set, so there's no Internet and no routing off the local network.

> 💡 **Tip:** see `169.254.x.x` on `ipconfig`/`ifconfig`? That's your #1 clue the machine never reached a DHCP server. Check the cable, switch port, VLAN, and the DHCP service.

---

## 10. Real-World Example 🌍

A small office runs `192.168.1.0/24` (private Class C) behind one router doing NAT.

- Laptops pull `192.168.1.10`, `192.168.1.11`, … from the office DHCP server. Up to 254 usable hosts.
- The router's public interface has one Internet-routable address; NAT translates all the private addresses out through it.
- One morning the DHCP server crashes. A newly booted laptop can't get an address, so it self-assigns `169.254.240.5` (APIPA). It can ping another APIPA laptop on the same switch, but it can't reach the Internet or the file server (which still holds its old `192.168.1.x` lease). The `169.254` address is the giveaway that DHCP is down.

---

## 11. Step-by-Step Workflow 🔢

1. **Read the first octet** of the address.
2. **Classify:** 1–126 → A, 128–191 → B, 192–223 → C, 224–239 → D (multicast), 240–255 → E (experimental). 127 → loopback.
3. **Apply the default mask** (A = `/8`, B = `/16`, C = `/24`).
4. **Split** network vs host portions using the mask.
5. **Compute** network ID (host bits all 0) and broadcast (host bits all 1); usable hosts = total − 2.
6. **Check if private:** is it in `10.0.0.0/8`, `172.16–31.x.x`, or `192.168.x.x`? Then it needs NAT to reach the Internet.
7. **Check for APIPA:** is it `169.254.x.x`? Then DHCP failed — troubleshoot DHCP.

---

## 12. Diagram 🗺️

```mermaid
flowchart TD
    A["Read first octet of IPv4 address"] --> B{"Value?"}
    B -->|"1-126"| CA["Class A - mask /8<br/>127 = loopback"]
    B -->|"128-191"| CB["Class B - mask /16"]
    B -->|"192-223"| CC["Class C - mask /24"]
    B -->|"224-239"| CD["Class D - multicast"]
    B -->|"240-255"| CE["Class E - experimental"]
    CA --> P{"In a private range?<br/>10 / 172.16-31 / 192.168"}
    CB --> P
    CC --> P
    P -->|"Yes"| NAT["Private - needs NAT for Internet"]
    P -->|"No"| PUB["Public - routable on Internet"]
```

```mermaid
sequenceDiagram
    participant H as Host (DHCP client)
    participant D as DHCP server
    H->>D: DHCP Discover (broadcast)
    Note over D: Server down / unreachable
    D--xH: (no DHCP Offer)
    Note over H: Timeout - no lease
    H->>H: Self-assign 169.254.x.x (APIPA)
    H->>H: Check address not already in use
    Note over H: Link-local only - no gateway, no Internet
```

---

## 13. Comparison Tables 🔍

**Private vs Public vs APIPA**

| | Private (RFC 1918) | Public | APIPA (169.254.x.x) |
|--|--------------------|--------|---------------------|
| Routable on Internet? | No (needs NAT) | Yes | No |
| Assigned by | DHCP / manual | ISP / registry | The host itself |
| Reused across orgs? | Yes | No (globally unique) | Yes (link-local) |
| Has a gateway? | Yes | Yes | No |
| Meaning | Internal network | Internet-facing | "DHCP failed" |

**Class A vs B vs C (the ones you assign)**

| | Class A | Class B | Class C |
|--|---------|---------|---------|
| First octet | 1–126 | 128–191 | 192–223 |
| Default mask | 255.0.0.0 (`/8`) | 255.255.0.0 (`/16`) | 255.255.255.0 (`/24`) |
| Networks | 126 | 16,384 | 2,097,152 |
| Hosts/network | 16,777,214 | 65,534 | 254 |
| Typical use | Huge orgs / ISPs | Medium orgs | Small networks |

---

## 14. Security Perspective 🛡️

- **RFC 1918 filtering (anti-spoofing):** border routers and firewalls should drop inbound packets whose source is a private address — those are almost always spoofed. This is standard **bogon/martian filtering**.
- **APIPA as an indicator:** a `169.254.x.x` address can signal a failed or **rogue** DHCP situation. Attackers running a **rogue DHCP server** can hand out bad gateways/DNS; a sudden mix of APIPA and wrong leases is a red flag.
- **Broadcast/multicast abuse:** broadcast addresses have been used in amplification attacks (e.g. historic Smurf attacks). Class D multicast groups should be scoped so they don't leak off-segment.
- **NAT is not a firewall:** private addressing hides internal hosts but doesn't authenticate or inspect traffic. Don't treat "we use private IPs" as security by itself.

---

## 15. Advantages ✅

- Instantly readable network size from the first octet.
- Simple default masks — no manual mask math for the basics.
- Private ranges let every organization reuse the same internal space.
- APIPA keeps local communication alive when DHCP dies.

## 16. Limitations ⚠️

- **Wasteful:** fixed sizes leave huge gaps (the 300-host-needs-a-Class-B problem). CIDR fixed this.
- **Inflexible:** you can't size a network between the fixed classes without subnetting.
- **Largely legacy:** modern routing is classless (CIDR); classes survive mostly as vocabulary and exam material.
- **APIPA is local-only:** no gateway, no Internet — it's a symptom, not a solution.

---

## 17. Common Misconceptions ❌

- **"127 is a normal Class A network."** No — `127.0.0.0` is reserved for **loopback**, which is why the usable Class A range stops at 126.
- **"APIPA is `192.254.x.x`."** Wrong — APIPA is **`169.254.0.0/16`**.
- **"Private addresses aren't real IPs."** They're perfectly valid IPv4 addresses; they just aren't routed on the public Internet.
- **"A `/24` has 256 hosts."** It has **254 usable** — subtract network ID and broadcast.
- **"Classes still control routing."** Real routers use CIDR/longest-prefix match, not classes.
- **"172.x.x.x is all private."** Only **172.16.0.0 – 172.31.255.255** is private, not the whole `172` block.

---

## 18. Interview Questions 🎤

**Beginner**
- *What's the first-octet range for Class C?* → 192–223.
- *What address does a host self-assign when DHCP fails, and what range?* → APIPA, `169.254.0.0/16`.
- *Name the three private ranges.* → `10.0.0.0/8`, `172.16.0.0–172.31.255.255`, `192.168.0.0/16`.

**Intermediate**
- *Why is Class A limited to 1–126, not 1–127?* → 127 is reserved for loopback.
- *Default mask for each class?* → A `/8`, B `/16`, C `/24`.
- *Why 254 usable hosts on a `/24`?* → 256 total minus network ID and broadcast.

**Scenario**
- *A user's PC shows `169.254.12.9` and can't reach the Internet. What happened and what do you check?* → DHCP failed (APIPA). Check the cable/switch port, VLAN, and the DHCP server/scope; the PC never got a lease.
- *A firewall logs inbound packets from source `10.5.5.5` on the public interface. Concern?* → Spoofed RFC 1918 source; drop it (anti-spoofing / bogon filter).

---

## 19. Certification Notes 🎓

- **Network+ / CCNA:** know first-octet ranges, default masks, host counts, loopback (127), private ranges, and APIPA cold. Expect to convert a class to its default mask and compute usable hosts.
- **Security+:** focus on private vs public, NAT's role, RFC 1918 anti-spoof filtering, and recognizing APIPA/rogue-DHCP symptoms.
- Remember classes are **legacy** — modern addressing is CIDR/classless, but the class vocabulary is still tested.

---

## 20. Memory Trick 🧠

- **First-octet borders:** A ends at **126**, then **skip 127 (loopback)**, B is **128–191**, C is **192–223**. Each border is a jump of about 64 (128, 192, 224, 240).
- **Private ranges:** "**10, 172-teens-to-thirties, 192-dot-168.**"
- **APIPA:** "**169 = I've-Got-Nothing** (no DHCP)."

---

## 21. Summary 📌

- Class is set by the **first octet**: A 1–126, B 128–191, C 192–223, D 224–239 (multicast), E 240–255 (experimental).
- Default masks: A `/8`, B `/16`, C `/24`. Loopback = `127.0.0.0`.
- Usable hosts = total − 2 (network ID + broadcast) → 16,777,214 / 65,534 / 254.
- Private (RFC 1918): `10.0.0.0/8`, `172.16–31.x.x`, `192.168.x.x` — need NAT for Internet.
- **APIPA = `169.254.0.0/16`**, self-assigned when DHCP fails; local-only, no gateway, no Internet.

---

## 22. Learning Path 🧭

```mermaid
flowchart LR
    P1["Binary & IPv4 basics"] --> P2["Subnet masks"] --> T["IP Classes, Private Ranges & APIPA"]
    T --> N1["Subnetting & CIDR"]
    T --> N2["DHCP"]
    T --> N3["NAT"]
```

---

## 📺 Video References & Resources

### Best Hindi Video
- **Title:** Lec-42: Class A in IP addressing with Example in HINDI | Classful Addressing | Network Layer
- **Channel:** Gate Smashers
- **Link:** https://www.youtube.com/watch?v=iurle2xZrBQ
- **Approx duration:** ~10 min
- **Why recommended:** Gate Smashers is a hugely popular Hindi CS-fundamentals channel; this classful-addressing series walks through Class A/B/C with worked examples, ideal for exam prep.

### Best English Video
- **Title:** IP Address Classes Explained — Class A, B, C [Cisco CCNA, CompTIA A+, Network+]
- **Channel:** PowerCert Animated Videos
- **Link:** https://www.youtube.com/watch?v=qQkeV9cI3KY
- **Approx duration:** ~6 min
- **Why recommended:** PowerCert's clean animations make the class ranges and masks click quickly; aimed directly at CCNA/A+/Network+ learners.

> 📝 If either link is unavailable, search: [IP address classes A B C D E Hindi](https://www.youtube.com/results?search_query=ip+address+classes+A+B+C+D+E+hindi) and [APIPA explained networking](https://www.youtube.com/results?search_query=APIPA+169.254+explained).

### Official Documentation & Deeper Reading
- **RFC 1918** — Address Allocation for Private Internets (the private ranges): https://datatracker.ietf.org/doc/html/rfc1918
- **Cloudflare Learning Center** — What is an IP address? / private vs public: https://www.cloudflare.com/learning/network-layer/what-is-an-ip-address/
- **Microsoft Learn** — DHCP and APIPA behavior on Windows.
- **Hands-on idea:** In **Cisco Packet Tracer**, build a small LAN with a DHCP server, assign a `192.168.1.0/24` scope, then **stop the DHCP service** and watch a PC fall back to a `169.254.x.x` APIPA address in its IP config. Confirm it can ping another APIPA host but not the gateway.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What decides the class of an IPv4 address?

- A. The last octet
- B. The subnet mask only
- C. The value of the first octet
- D. The number of hosts

<details><summary>Answer</summary>

**C.** The class is decided by the value of the first octet alone.

</details>

**Q2.** What is the first-octet range for Class C?

- A. 1–126
- B. 128–191
- C. 192–223
- D. 224–239

<details><summary>Answer</summary>

**C.** Class C spans first-octet values 192–223; 128–191 is Class B and 1–126 is Class A.

</details>

**Q3.** Which address range is used by APIPA?

- A. 192.254.0.0/16
- B. 169.254.0.0/16
- C. 172.16.0.0/12
- D. 127.0.0.0/8

<details><summary>Answer</summary>

**B.** APIPA self-assigns from 169.254.0.0/16 when DHCP fails; 192.254 is a common distractor.

</details>

**Q4.** What is the default subnet mask for a Class A network?

- A. 255.255.255.0 (/24)
- B. 255.255.0.0 (/16)
- C. 255.0.0.0 (/8)
- D. 255.255.255.255 (/32)

<details><summary>Answer</summary>

**C.** Class A uses 255.0.0.0 (/8); B is /16 and C is /24.

</details>

**Q5.** Which class is reserved for multicast?

- A. Class B
- B. Class C
- C. Class D
- D. Class E

<details><summary>Answer</summary>

**C.** Class D (224–239) is reserved for multicast; Class E (240–255) is experimental.

</details>

### 🟡 Medium

**Q6.** Why is the usable Class A first-octet range 1–126 rather than 1–127?

- A. 127 belongs to Class B
- B. 127.0.0.0 is reserved for loopback
- C. 127 is a private range
- D. 127 is the broadcast address

<details><summary>Answer</summary>

**B.** 127.0.0.0 is carved out for loopback, so the usable Class A range stops at 126.

</details>

**Q7.** Why does a /24 network have 254 usable hosts, not 256?

- A. Two addresses are reserved for the gateway
- B. Subtract the network ID (all host bits 0) and the broadcast (all host bits 1)
- C. DHCP always reserves 2 addresses
- D. Class C only allows 254 by law

<details><summary>Answer</summary>

**B.** Usable hosts = total − 2 because the network ID and broadcast address can't be assigned to devices.

</details>

**Q8.** Which of the following correctly lists the three RFC 1918 private ranges?

- A. 10.0.0.0/8, 172.16.0.0–172.31.255.255, 192.168.0.0/16
- B. 10.0.0.0/8, 172.0.0.0–172.255.255.255, 192.168.0.0/16
- C. 11.0.0.0/8, 172.16.0.0/16, 193.168.0.0/16
- D. 10.0.0.0/16, 169.254.0.0/16, 192.168.0.0/24

<details><summary>Answer</summary>

**A.** The private ranges are 10.0.0.0/8, only 172.16–172.31, and 192.168.0.0/16.

</details>

**Q9.** What does an APIPA address indicate about network configuration?

- A. The device has full Internet access
- B. DHCP failed; the address is link-local with no default gateway and no Internet
- C. The device is on a public network
- D. IPsec is misconfigured

<details><summary>Answer</summary>

**B.** APIPA is a self-assigned link-local address (no gateway, no Internet) that signals the host never reached a DHCP server.

</details>

**Q10.** Why was classful addressing considered wasteful?

- A. Classes overlapped and caused collisions
- B. Fixed sizes forced, e.g., a 300-host network to take a whole Class B (65,534 hosts) because Class C (254) was too small
- C. Classes required too much CPU to compute
- D. Classes couldn't be routed

<details><summary>Answer</summary>

**B.** Fixed block sizes left huge gaps — a 300-host need jumped to a Class B — which is why CIDR/subnetting replaced strict classes.

</details>

### 🔴 Difficult

**Q11.** A user's PC shows `169.254.12.9` and can't reach the Internet. What happened and what should you check?

- A. The PC has a public IP; check the ISP
- B. DHCP failed (APIPA); check the cable/switch port, VLAN, and the DHCP server/scope
- C. The subnet mask is /8; change it to /24
- D. IPsec blocked traffic; disable it

<details><summary>Answer</summary>

**B.** A 169.254.x.x address means the PC never got a lease; troubleshoot the DHCP path — cabling, switch port, VLAN, and DHCP service.

</details>

**Q12.** A firewall logs inbound packets on its public interface with source `10.5.5.5`. What is the concern and correct action?

- A. It's a valid public host; allow it
- B. A spoofed RFC 1918 source; drop it via anti-spoofing/bogon filtering
- C. It's a multicast group; join it
- D. It's an APIPA host; assign it a gateway

<details><summary>Answer</summary>

**B.** RFC 1918 addresses are never routed publicly, so an inbound 10.x source is spoofed and should be dropped by anti-spoofing filters.

</details>

**Q13.** You must assign addresses to a network needing exactly 300 hosts. Under strict classful rules, what is the problem, and what modern approach solves it?

- A. Class C works fine; no problem exists
- B. Class C (254) is too small and Class B (65,534) wastes addresses; subnetting/CIDR solves it by sizing the network flexibly
- C. Use Class D multicast to hold 300 hosts
- D. Use APIPA to extend the host count

<details><summary>Answer</summary>

**B.** 300 hosts exceed a Class C but a Class B wastes tens of thousands of addresses; CIDR/subnetting lets you size the block appropriately.

</details>

**Q14.** A network suddenly shows a mix of APIPA addresses and hosts with wrong gateway/DNS settings. What security scenario should you suspect?

- A. IPv6 tunneling is misconfigured
- B. A rogue DHCP server handing out bad leases while the legit server is unreachable
- C. A Class E experimental deployment
- D. Loopback exhaustion

<details><summary>Answer</summary>

**B.** APIPA (legit DHCP failing) mixed with bad gateway/DNS leases is a classic sign of a rogue DHCP server.

</details>

**Q15.** Given the address `172.20.5.10`, is it private, and how do you know?

- A. Public — the whole 172 block is public
- B. Private — it falls within 172.16.0.0–172.31.255.255 (RFC 1918)
- C. Private — because all 172.x.x.x is private
- D. APIPA — 172 is the link-local range

<details><summary>Answer</summary>

**B.** Only 172.16–172.31 is private, and 172.20 falls inside that range, so the address is private and needs NAT to reach the Internet.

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
