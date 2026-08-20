# IP Addressing — IPv4 vs IPv6 🔢

> **In one line:** An IP address is the logical number that identifies a device on a network so packets can find their way to it — IPv4 is the older 32-bit scheme (about 4.3 billion addresses), and IPv6 is the newer 128-bit scheme built to never run out.
> **Where it fits:** Learn before → OSI/TCP-IP model, MAC vs IP addressing. Learn next → Subnetting & CIDR, NAT, DHCP, routing. Related → IP address classes, IPsec, DNS.

| For exams | Difficulty | Prerequisites |
|-----------|-----------|---------------|
| Security+, Network+, CCNA | Beginner/Intermediate | OSI model, binary/hex basics, MAC vs IP |

---

## 1. Why was this introduced? 🤔

Every device that talks on a network needs a way to be found. A MAC address identifies a network card, but it doesn't tell you *where* that card is in the wider Internet — it can't be routed across networks. We needed a **logical, hierarchical address** that routers can use to forward traffic hop by hop toward a destination. That's the job of the IP address.

**IPv4** was designed in the early Internet era with a **32-bit** address. That gives roughly **4.3 billion** addresses — a huge number in the 1980s, but tiny once phones, laptops, servers, IoT sensors, and cameras all wanted to be online at once. The Internet ran out of fresh IPv4 blocks. Workarounds like **NAT** (letting many devices share one public address) bought time, but they added complexity and broke end-to-end connectivity.

**IPv6** was created to fix the shortage for good. Its **128-bit** address gives about **340 undecillion** (2¹²⁸) addresses — enough that we effectively never have to ration them again. Along the way, its designers also cleaned up the header, baked in security support, and dropped features (like broadcast) that caused problems at scale.

> 🔑 **Key idea:** IPv4 didn't fail — it ran out of room. IPv6 is the same job (identify and route to a device) with a vastly bigger address space and a modernized design.

---

## 2. What is it? 📘

An **IP address** is a numeric identifier assigned to a device's network interface at **Layer 3 (the Network layer)** of the OSI model. It has two logical parts: a **network portion** (which network the device is on) and a **host portion** (which device on that network). Routers use the network portion to decide where to forward a packet.

- **IPv4** — a **32-bit** address written as **four decimal octets** separated by dots, e.g. `192.168.0.1`. Each octet is 8 bits (0–255).
- **IPv6** — a **128-bit** address written as **eight groups of hexadecimal** separated by colons, e.g. `2001:0db8:85a3::8a2e:0370:7334`. The `::` is shorthand for one run of all-zero groups (used once per address).

> 📝 **Note:** "IPv4 vs IPv6" isn't a fight where one wins. Both run on the Internet today, side by side, using **dual-stack** and **tunneling** transition mechanisms.

---

## 3. Why is it important? ⭐

- **It's the foundation of routing.** No IP addressing, no Internet. Understanding it is prerequisite to subnetting, NAT, DHCP, firewalls, and ACLs.
- **Security work depends on it.** Firewall rules, allow/deny lists, log analysis, and threat hunting all key off IP addresses. You can't read a packet capture or a firewall log without knowing IPv4 and IPv6 notation.
- **IPv6 is no longer optional.** Mobile carriers, cloud providers, and large networks run IPv6 in production. If you only know IPv4, you're blind to half the traffic on a modern network — including attacks that hide in the IPv6 stack.

> 🎯 **Exam:** Security+, Network+, and CCNA all expect you to state address lengths (32 vs 128 bits), notation (dotted decimal vs hex colon), and the headline IPv6 advantages (address space, no NAT needed, built-in IPsec support, simplified header, no broadcast).

---

## 4. How does it work? ⚙️

1. A device gets an IP address — **manually**, via **DHCP** (IPv4/DHCPv6), or via **SLAAC** (IPv6 stateless auto-configuration).
2. When it wants to send data, it compares the destination IP against its own network (using the subnet mask/prefix) to decide: *is this local, or does it go through the gateway?*
3. Local traffic is delivered directly on the LAN (using MAC addresses, resolved by **ARP** in IPv4 or **NDP** in IPv6).
4. Remote traffic is sent to the **default gateway** (a router), which reads the destination IP's network portion and forwards the packet toward the next hop.
5. This repeats router by router until the packet reaches the destination network, where it's delivered to the host.

> 💡 **Tip:** The address itself never changes as it crosses routers (barring NAT). What changes at each hop is the Layer-2 (MAC) framing. IP is the end-to-end identity; MAC is the local delivery detail.

---

## 5. Internal Working 🔬

**IPv4 header:** relatively **complex**. It includes optional fields, a header checksum, and fragmentation fields, which routers must process on every packet — extra work.

**IPv6 header:** deliberately **simplified** for faster routing. Rarely used and optional fields were moved out of the main (fixed-size) header into **extension headers** that are only present when needed. The result is that routers process the common case faster and with less load.

**Address resolution:**
- IPv4 maps IP → MAC using **ARP** (broadcast-based).
- IPv6 replaces ARP with **NDP** (Neighbor Discovery Protocol), which uses multicast instead of broadcast — one reason IPv6 has **no broadcast** at all.

**Delivery modes:**
- IPv4 supports **unicast** (one-to-one), **broadcast** (one-to-all), and **multicast** (one-to-group).
- IPv6 supports **unicast**, **multicast**, and **anycast** (one-to-nearest) — but **no broadcast**. Anything IPv4 did with broadcast, IPv6 does with multicast or anycast, more efficiently.

> 🔑 **Key idea:** IPv6 didn't just get bigger — it got *leaner*. Simpler header + no broadcast + multicast/anycast = less wasted traffic and faster forwarding.

---

## 6. Components 🧩

- **Network portion** — identifies the network. Routers forward based on this.
- **Host portion** — identifies the specific device on that network.
- **Subnet mask (IPv4) / prefix length (IPv6, e.g. `/64`)** — the boundary that says how many bits are "network" vs "host."
- **Default gateway** — the router a device sends non-local traffic to.
- **IPv6 extension headers** — optional add-on headers (e.g. for fragmentation or security) that keep the main header small.
- **IPsec** — the security framework: **optional/external** in IPv4, but **built-in support is mandatory** in the IPv6 specification.

---

## 7. Real-World Example 🌍

A home office has a laptop, a phone, and a smart TV behind one router.

- **IPv4 way:** The ISP gives the router **one public IPv4 address**. The router uses **NAT** so all three devices share that single public address, each with a private `192.168.x.x` address internally. Without NAT, IPv4's ~4.3 billion addresses could never cover the billions of devices online.
- **IPv6 way:** The ISP delegates a huge IPv6 prefix. Every device gets its **own globally unique IPv6 address** via **SLAAC** — **no NAT needed**, because there's no address scarcity. End-to-end connectivity is restored.

Most real networks run **both at once (dual-stack)** so they can reach IPv4-only and IPv6-capable destinations.

---

## 8. Step-by-Step Workflow 🪜

1. Device powers on and requests configuration.
2. It receives an address — DHCP (IPv4), or SLAAC/DHCPv6 (IPv6).
3. It learns its **subnet mask/prefix** and **default gateway**.
4. Application wants to reach a destination (e.g., a web server).
5. Device compares destination IP to its own network → local or remote?
6. **Local:** resolve MAC via ARP (v4) / NDP (v6), deliver directly.
7. **Remote:** send to default gateway.
8. Routers forward hop by hop using the destination network portion.
9. Packet arrives at the destination network and is delivered to the host.

---

## 9. Diagram 🗺️

```mermaid
flowchart TD
    A["Device wants to send a packet"] --> B{"Destination on my<br/>own network?"}
    B -->|"Yes - local"| C["Resolve MAC<br/>ARP (IPv4) / NDP (IPv6)"]
    C --> D["Deliver directly on LAN"]
    B -->|"No - remote"| E["Send to default gateway (router)"]
    E --> F["Router reads network portion<br/>of destination IP"]
    F --> G["Forward hop by hop toward<br/>destination network"]
    G --> H["Delivered to destination host"]
```

```mermaid
flowchart LR
    subgraph IPv4["IPv4 — 32-bit"]
        V4["192.168.0.1<br/>~4.3 billion addresses<br/>needs NAT"]
    end
    subgraph IPv6["IPv6 — 128-bit"]
        V6["2001:0db8:85a3::8a2e:0370:7334<br/>~340 undecillion addresses<br/>no NAT needed"]
    end
    IPv4 -->|"dual-stack + tunneling"| IPv6
```

---

## 10. Comparison Table — IPv4 vs IPv6 📊

| Feature | **IPv4** | **IPv6** |
|---------|----------|----------|
| **Address Length** | 32 bits (4 octets) | 128 bits (8 octets) |
| **Address Format** | Decimal, separated by dots (e.g., `192.168.0.1`) | Hexadecimal, separated by colons (e.g., `2001:0db8:85a3::8a2e:0370:7334`) |
| **Number of Addresses** | About 4.3 billion | 2¹²⁸ (≈ 340 undecillion addresses) |
| **NAT (Network Address Translation)** | Requires NAT for expanding address space | NAT not needed due to the vast address space |
| **Security Features** | No built-in security (requires external solutions like IPsec) | Built-in security with mandatory IPsec support |
| **Configuration** | Manual or DHCP | Auto-configuration with stateless address auto-configuration (SLAAC) or DHCPv6 |
| **Header Complexity** | Complex header (options included) | Simplified header for faster routing |
| **Broadcast** | Supports broadcasting (sending to all devices) | No broadcast, but supports Anycast and Multicast |
| **Anycast** | Not supported | Supported |
| **Transition Mechanisms** | Not applicable to IPv6 | Dual-stack and tunneling methods are used to support IPv4 to IPv6 transitions |

### Key Advantages of IPv6 over IPv4

1. **Address availability** — IPv6 offers a vastly larger address space than IPv4's ~4.3 billion. With 2¹²⁸ (~340 undecillion) unique addresses, there's effectively no risk of running out as more devices come online.
2. **128-bit addressing** — IPv6 uses 128-bit addresses vs IPv4's 32-bit, letting far more devices connect globally.
3. **No NAT** — IPv6 eliminates the need for NAT, the IPv4 technique of letting many devices share one public address.
4. **Built-in security** — IPv6 has built-in support for **IPsec**, providing authentication and encryption for secure device-to-device communication.
5. **Simplified header** — a simpler header than IPv4 means faster, more efficient packet processing and less load on routers.
6. **Anycast support** — Anycast sends data to the **nearest** node in a group, improving efficiency for uses like content delivery networks (CDNs).
7. **Transition compatibility** — IPv4 and IPv6 aren't directly compatible, but IPv6 provides transition mechanisms (dual-stack, tunneling) for smooth co-existence.
8. **No broadcast** — IPv6 drops broadcasting entirely, using **Multicast** (one-to-many) and **Anycast** (one-to-nearest) for more efficient distribution.

---

## 11. Security Perspective 🔐

- **IPv4 has no native security.** Confidentiality and authentication rely on add-ons like **IPsec**, which are optional. **IPv6 mandates IPsec support** in the spec (though whether it's *enforced* depends on deployment).
- **NAT was never security.** It hid internal IPv4 addresses as a side effect, but it's not a firewall. IPv6's lack of NAT means every host may be globally reachable — so you must **firewall IPv6 explicitly**, not assume NAT is protecting you.
- **Common risks & attacks:** IP spoofing (forging a source address), ARP spoofing on IPv4 LANs, and NDP-based attacks (rogue router advertisements, neighbor spoofing) on IPv6 LANs.
- **Best practices:** filter/validate source addresses at the edge (anti-spoofing), apply matching firewall rules to *both* stacks, disable IPv6 only if you truly aren't using it (an unmonitored IPv6 stack is an open back door), and use RA Guard / DHCP snooping style protections on switches.

> ⚠️ **Warning:** A very common mistake is securing IPv4 carefully while leaving IPv6 running with no rules. Attackers love the unwatched stack. Secure both or disable the one you don't use.

---

## 12. Advantages ✅

- Logical, routable, hierarchical addressing that scales across the global Internet.
- IPv6 gives an effectively unlimited address space — no more rationing.
- IPv6 removes the need for NAT and restores end-to-end connectivity.
- IPv6's simplified header speeds up routing.
- Built-in IPsec support and efficient multicast/anycast delivery.

## 13. Limitations ⚠️

- **IPv4:** address exhaustion; heavy reliance on NAT (which breaks some protocols); no native security.
- **IPv6:** longer, harder-to-memorize addresses; not directly compatible with IPv4 (needs dual-stack/tunneling); adoption still incomplete, so both stacks must be maintained; misconfigured IPv6 is a real security gap.

---

## 14. Common Misconceptions 🚫

- **"IPv6 replaced IPv4."** No — they run **side by side** today via dual-stack. IPv4 isn't going away soon.
- **"NAT is a security feature."** No. It's an address-conservation trick. A firewall provides security; NAT just happens to hide addresses.
- **"IPv6 is automatically secure because of IPsec."** IPv6 *supports* IPsec by design, but it isn't always turned on or enforced. Don't assume encryption you didn't configure.
- **"More addresses is the only difference."** The bigger address space is the headline, but the simplified header, no broadcast, anycast, and NDP-vs-ARP are just as important.
- **"IPv4 and IPv6 can talk to each other directly."** They can't. You need translation/tunneling/dual-stack.

---

## 15. Interview Questions 💬

**Beginner**
- *How many bits is an IPv4 address? An IPv6 address?* → 32 bits; 128 bits.
- *How is each written?* → IPv4 in dotted decimal (`192.168.0.1`); IPv6 in hex groups separated by colons.
- *Roughly how many IPv4 addresses exist?* → About 4.3 billion.

**Intermediate**
- *Why does IPv4 need NAT but IPv6 doesn't?* → IPv4's address space is too small, so NAT lets many devices share one public address; IPv6's 2¹²⁸ space makes NAT unnecessary.
- *What replaced broadcast and ARP in IPv6?* → No broadcast; multicast/anycast handle that, and **NDP** replaces ARP.
- *What does `::` mean in an IPv6 address?* → A shorthand for one run of consecutive all-zero groups (usable once per address).

**Scenario**
- *Your firewall carefully filters IPv4 but a host is still being reached from outside. What's a likely cause?* → An unfiltered IPv6 stack — IPv6 traffic is bypassing your IPv4-only rules. Apply matching rules to both stacks (or disable IPv6 if unused).
- *A network wants to move to IPv6 without breaking IPv4 services. What approach?* → Run **dual-stack** (both protocols on devices) and use **tunneling** where needed for a gradual transition.

---

## 16. Certification Notes 🎓

- **Security+:** Know the security angle — IPv4 has no built-in security, IPv6 mandates IPsec support, NAT is not a security control, and both stacks must be firewalled.
- **Network+:** Know address lengths, notation, public vs private, NAT's role, and IPv6 features (SLAAC, no broadcast, dual-stack/tunneling).
- **CCNA:** Expect hands-on IPv6 — shortening/expanding addresses, prefix lengths (`/64`), SLAAC vs DHCPv6, dual-stack config, and the header/feature comparison.

---

## 17. Memory Trick 🧠

- **"4 = 4 dots, and about 4.3 billion."** IPv**4** → **4** octets, dotted **decimal**, ~4.3 billion.
- **"6 = big, hex, colons."** IPv**6** → **128** bits, **hex** with **colons**, and a number so big (~340 undecillion) you'll never run out.
- IPv6 wins are **"S.A.N.S."** → **S**implified header, **A**nycast, **N**o NAT/**N**o broadcast, **S**ecurity (IPsec built in).

---

## 18. Summary 📌

- An IP address is a **Layer-3** logical identifier with a **network** part and a **host** part.
- **IPv4:** 32 bits, dotted decimal, ~4.3 billion addresses, needs NAT, no built-in security, supports broadcast.
- **IPv6:** 128 bits, hex with colons, ~340 undecillion addresses, no NAT needed, mandatory IPsec support, simplified header, **no broadcast** (uses multicast + anycast).
- Both run together via **dual-stack** and **tunneling**; they aren't directly compatible.
- Security tip: firewall **both** stacks — NAT is not security, and an unwatched IPv6 stack is a risk.

---

## 19. Learning Path 🛤️

```mermaid
flowchart LR
    A["OSI / TCP-IP model"] --> B["MAC vs IP addressing"]
    B --> C["**IP Addressing: IPv4 vs IPv6** (this topic)"]
    C --> D["Subnetting & CIDR"]
    C --> E["NAT"]
    C --> F["DHCP / SLAAC"]
    D --> G["Routing"]
```

---

## 📺 Video References & Resources

### Best Hindi Video
- **Title:** IPv4 vs IPv6 Explained in Hindi!
- **Channel:** (Hindi networking channel)
- **Link:** https://www.youtube.com/watch?v=NQQgxP_-diw
- **Approx duration:** ~10 min
- **Why recommended:** Clear Hindi walkthrough of the differences with beginner-friendly examples.
- **Also useful (Gate Smashers, Computer Networks series):** Lec-56 IPv6 Header Format in Hindi — https://www.youtube.com/watch?v=U3rGOTxwXAI (~10 min) for header-level depth.

### Best English Video
- **Title:** IPv4 vs IPv6 Explained Simply in 7 MINS! (NAT, IPv6, IPv4, Public vs Private IP)
- **Channel:** animated networking explainer
- **Link:** https://www.youtube.com/watch?v=CXReQUkCZ0w
- **Approx duration:** ~7 min
- **Why recommended:** Fast, animated, covers exactly the exam points — address space, NAT, and the IPv4/IPv6 difference.
- **Also useful:** IPv4 vs IPv6 | IP Address Explained — Simplilearn — https://www.youtube.com/watch?v=JiaL5A3qezg for a slightly longer, structured comparison.

### Official Documentation & Deeper Reading
- **Cloudflare Learning Center** — "What is IPv6? / IPv4 vs IPv6" articles (clear vendor-neutral explanations).
- **AWS** — [IPv4 vs IPv6: Difference Between Internet Protocol Versions](https://aws.amazon.com/compare/the-difference-between-ipv4-and-ipv6/).
- **Cisco Learning Network / Microsoft Learn** — IPv6 addressing fundamentals for CCNA and enterprise deployment.
- **IETF** — IPv6 is defined by the IETF; consult the current IPv6 specification RFCs for authoritative detail.
- 🧪 **Hands-on idea:** In **Cisco Packet Tracer**, build a small topology, assign both IPv4 and IPv6 addresses (dual-stack), and ping across a router. Then open **Wireshark** on a real interface and compare an IPv4 packet header to an IPv6 one.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** How many bits are in an IPv4 address versus an IPv6 address?

- A. IPv4 = 64 bits, IPv6 = 128 bits
- B. IPv4 = 32 bits, IPv6 = 128 bits
- C. IPv4 = 32 bits, IPv6 = 64 bits
- D. IPv4 = 16 bits, IPv6 = 32 bits

<details><summary>Answer</summary>

**B.** IPv4 is 32 bits (four octets) and IPv6 is 128 bits (eight hex groups).

</details>

**Q2.** How is an IPv4 address written?

- A. Eight groups of hexadecimal separated by colons
- B. Four decimal octets separated by dots
- C. A single 32-digit decimal number
- D. Binary with spaces

<details><summary>Answer</summary>

**B.** IPv4 is written in dotted decimal — four octets (0–255) separated by dots, e.g. 192.168.0.1.

</details>

**Q3.** Roughly how many addresses does IPv4 provide?

- A. About 340 undecillion
- B. About 4.3 billion
- C. About 65,534
- D. About 4.3 million

<details><summary>Answer</summary>

**B.** IPv4's 32-bit space yields about 4.3 billion addresses; IPv6's 128-bit space yields about 340 undecillion.

</details>

**Q4.** At which OSI layer is an IP address assigned?

- A. Layer 2 (Data Link)
- B. Layer 4 (Transport)
- C. Layer 3 (Network)
- D. Layer 7 (Application)

<details><summary>Answer</summary>

**C.** An IP address is a Layer 3 (Network layer) logical identifier.

</details>

**Q5.** What does the `::` shorthand mean in an IPv6 address?

- A. A separator between network and host
- B. One run of consecutive all-zero groups, usable once per address
- C. The end of the address
- D. A multicast prefix

<details><summary>Answer</summary>

**B.** `::` replaces one run of consecutive all-zero groups and may be used only once in an address.

</details>

### 🟡 Medium

**Q6.** Why does IPv4 rely on NAT but IPv6 does not?

- A. IPv6 has no host portion
- B. IPv4's address space is too small so NAT lets many devices share one public address; IPv6's 2¹²⁸ space makes NAT unnecessary
- C. NAT is required by the IPv6 spec
- D. IPv6 uses broadcast instead of NAT

<details><summary>Answer</summary>

**B.** NAT stretches IPv4's scarce ~4.3 billion addresses; IPv6's vast space removes address scarcity, so NAT isn't needed.

</details>

**Q7.** What replaced ARP and broadcast in IPv6?

- A. DHCP replaced ARP; IPv6 keeps broadcast
- B. NDP replaces ARP, and IPv6 has no broadcast (uses multicast/anycast)
- C. ICMP replaced ARP; broadcast is unchanged
- D. SLAAC replaced ARP and broadcast both

<details><summary>Answer</summary>

**B.** IPv6 uses NDP (Neighbor Discovery Protocol) instead of ARP and drops broadcast entirely, using multicast and anycast.

</details>

**Q8.** Why is the IPv6 header described as faster to route than IPv4's?

- A. It is larger and carries more data
- B. Rarely used/optional fields were moved into extension headers, keeping the main fixed header simple so routers process the common case faster
- C. It has a header checksum that IPv4 lacks
- D. It uses decimal instead of hex

<details><summary>Answer</summary>

**B.** IPv6 moved optional fields into extension headers, simplifying the main header so routers do less work per packet.

</details>

**Q9.** What is anycast, a delivery mode IPv6 supports but IPv4 does not?

- A. One-to-all delivery
- B. One-to-nearest delivery (data sent to the nearest node in a group)
- C. One-to-one delivery only
- D. Encrypted broadcast

<details><summary>Answer</summary>

**B.** Anycast delivers to the nearest node in a group, useful for CDNs; IPv6 supports it, IPv4 does not.

</details>

**Q10.** How is IPsec treated differently in IPv4 versus IPv6?

- A. IPsec is mandatory in IPv4 and optional in IPv6
- B. IPsec is optional/external in IPv4, but built-in support is mandatory in the IPv6 specification
- C. IPsec does not exist for IPv6
- D. Both stacks always enforce IPsec by default

<details><summary>Answer</summary>

**B.** IPv4 relies on external/optional IPsec; the IPv6 spec mandates IPsec support (though enforcement depends on deployment).

</details>

### 🔴 Difficult

**Q11.** Your firewall carefully filters IPv4, yet an internal host is still reachable from outside. What is the likely cause and fix?

- A. NAT is disabled; re-enable NAT for security
- B. An unfiltered IPv6 stack is bypassing IPv4-only rules; apply matching rules to both stacks or disable IPv6 if unused
- C. The subnet mask is wrong; widen it
- D. IPsec is enabled and must be turned off

<details><summary>Answer</summary>

**B.** IPv6 traffic bypasses IPv4-only rules; the material stresses firewalling both stacks or disabling the unused one.

</details>

**Q12.** A colleague argues "we're safe because NAT hides our internal IPv4 addresses." Why is this reasoning flawed per the notes?

- A. NAT actually exposes addresses
- B. NAT is an address-conservation trick, not a firewall — it doesn't authenticate or inspect traffic, so it isn't security
- C. NAT only works on IPv6
- D. NAT encrypts all traffic

<details><summary>Answer</summary>

**B.** NAT hides addresses as a side effect of conserving them but provides no authentication or inspection; a firewall provides security.

</details>

**Q13.** A network wants to migrate to IPv6 without breaking existing IPv4-only services. What approach do the notes recommend?

- A. Immediately disable IPv4 everywhere
- B. Run dual-stack (both protocols on devices) and use tunneling where needed for a gradual transition
- C. Rely on NAT to translate IPv4 into IPv6 directly
- D. Assign every host a Class E address

<details><summary>Answer</summary>

**B.** Since IPv4 and IPv6 aren't directly compatible, dual-stack plus tunneling enables gradual co-existence.

</details>

**Q14.** On an IPv6 LAN, an attacker sends rogue router advertisements to redirect traffic. Which category of attack is this, and what layer protocol is being abused?

- A. ARP spoofing abusing IPv4 ARP
- B. An NDP-based attack (rogue RAs / neighbor spoofing) abusing IPv6 Neighbor Discovery
- C. A SYN flood abusing TCP
- D. A DNS amplification abusing UDP

<details><summary>Answer</summary>

**B.** Rogue router advertisements and neighbor spoofing are NDP-based attacks specific to IPv6's Neighbor Discovery Protocol.

</details>

**Q15.** You need to explain in one line why a packet's IP address normally stays the same across routers while its MAC framing changes. Which statement is correct?

- A. IP changes at every hop; MAC is end-to-end
- B. IP is the end-to-end identity; MAC is the local delivery detail rewritten at each hop (barring NAT)
- C. Both IP and MAC change at every hop
- D. Neither changes because routers only forward frames

<details><summary>Answer</summary>

**B.** The IP address is the end-to-end identity (unchanged barring NAT), while Layer-2 MAC framing is re-done for each local hop.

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
