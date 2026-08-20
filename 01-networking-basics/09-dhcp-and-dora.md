# DHCP & the DORA Process 🪪

> **In one line:** DHCP (Dynamic Host Configuration Protocol) is the service that automatically hands a device its IP address and the rest of its network settings, using a four-message conversation nicknamed **DORA** — Discover, Offer, Request, Acknowledge.
> **Where it fits:** Learn before → IP addressing & subnetting, TCP vs UDP, broadcast vs unicast, ports & protocols. Learn next → DNS, NAT, ARP, network security (Layer 2 attacks). Related → default gateway, DHCP snooping, rogue devices.

| For exams | Difficulty | Prerequisites |
|-----------|-----------|---------------|
| Security+, Network+, CCNA | Beginner/Intermediate | IP addressing, subnet mask, gateway, DNS, broadcast vs unicast |

---

## 1. Why was this introduced? 🤔

Imagine you're the admin of an office with 300 laptops, plus phones and printers, and people constantly joining and leaving. Every device on an IP network needs at least four things to work:

1. an **IP address** (its identity on the network),
2. a **subnet mask** (which part of that address is the network),
3. a **default gateway** (the router that lets it reach other networks), and
4. one or more **DNS servers** (so names like `google.com` turn into IP addresses).

Doing this by hand — walking to each machine and typing settings — is slow, and it's dangerous. Two people fat-finger the same address and you get a **duplicate IP** (an address conflict), which knocks both devices offline. Someone typos the gateway and that machine can't reach the Internet. In a network of any real size, manual configuration simply doesn't scale.

**DHCP** was created to make this automatic. A device connects, asks the network "who am I and how do I get out of here?", and a central server answers with a complete, conflict-free configuration in under a second.

> 🔑 **Key idea:** DHCP turns "manually configure every device" into "device connects, gets everything it needs, done." One central server, zero human typos.

---

## 2. What is it? 📖

> **DHCP stands for Dynamic Host Configuration Protocol, and it is used to automatically assign IP addresses and other network configuration settings (such as subnet masks, gateways, and DNS servers) to client devices on a network. This helps avoid the need for manual configuration and reduces the risk of human errors, such as duplicate IP addresses or incorrect addresses.**

DHCP is a **client/server** protocol that runs over **UDP**. The client listens on **UDP port 68**; the server listens on **UDP port 67**. It works at the application layer but is fundamental "plumbing" — most users never see it, yet almost every device that joins a network today (laptop, phone, IoT gadget) gets its address this way.

### The role of the DHCP server

> **The DHCP Server plays a crucial role in automating the process of assigning IP addresses to devices (clients) on a network. Instead of manually configuring each device, the DHCP server handles this process automatically, saving time and preventing configuration errors. It ensures that each device gets a unique IP address and other necessary configuration settings.**

The server owns a pool of addresses, tracks who has what, hands out addresses that aren't already in use, and takes them back when they're no longer needed. In a home, the DHCP server is usually built into your Wi-Fi router. In an office or data center, it's a dedicated server (Windows Server, a Linux `dhcpd`/`kea`, or the router/firewall itself).

> 📝 **Note:** "Client" here just means *the device asking for an address* — a laptop, phone, or printer. It has nothing to do with the person using it.

---

## 3. Why is it important? 🎯

- **It's everywhere.** Nearly every network you'll ever touch uses DHCP. If it breaks, devices can't get addresses and "the network is down" for everyone — even though the cables and switches are fine.
- **It's a favorite attack surface.** Because DHCP happens automatically and trusts whoever answers first, attackers abuse it (rogue DHCP servers, DHCP starvation). Security pros must understand it to defend it — see the Security Perspective.
- **Exams love it.** Security+, Network+, and CCNA all test the DORA steps, the ports (67/68), leases, scopes, and relay. It's one of the most reliably-asked "core services" topics.

---

## 4. How does it work? — the DORA process ⚙️

When a device joins a network with no IP address yet, it and the server exchange **four messages**. The nickname **DORA** captures them in order:

> 1. **Discover:** The client device, when connecting to the network, broadcasts a **DHCP Discover** message. This message is sent to all DHCP servers on the network, searching for available IP addresses.
> 2. **Offer:** The DHCP server responds with a **DHCP Offer** message, offering an available IP address to the client. This message is sent directly (unicast) to the client that requested the IP.
> 3. **Request:** The client, upon receiving an offer, sends a **DHCP Request** message to the server to formally accept the offered IP address.
> 4. **Acknowledge:** Finally, the DHCP server responds with a **DHCP Acknowledge** message, confirming that the IP address has been assigned to the client. At this point, the client can start using the assigned IP address to communicate on the network.

The offer includes far more than just an address — it typically carries the **subnet mask, default gateway, DNS servers, lease time**, and often extras like domain name or NTP (time) servers, all delivered as **DHCP options**.

> 💡 **Tip:** Remember the order with **D-O-R-A**: **D**iscover → **O**ffer → **R**equest → **A**cknowledge. The client speaks first (Discover) and last-but-one (Request); the server offers and confirms.

---

## 5. Internal Working — what's on the wire 🔬

The subtle part is **broadcast vs unicast**, because at Discover time the client has *no IP address yet*, so it can't have a normal one-to-one conversation.

- **Discover (client → everyone):** A **broadcast**. The client's source IP is `0.0.0.0` (it has none yet) and the destination is the broadcast address `255.255.255.255`. Every device on the local segment hears it, but only DHCP servers respond.
- **Offer (server → client):** Because the client still has no confirmed address, the server sends the offer to the client's **MAC address**, effectively reaching that one device. (Some implementations broadcast the offer; either way it's aimed at the client via its MAC.)
- **Request (client → everyone):** Also a **broadcast**. This matters when multiple servers made offers — the broadcast Request names *which* server's offer the client accepted, so the other servers see they were declined and can free the addresses they'd tentatively reserved.
- **Acknowledge / ACK (server → client):** The chosen server confirms. The client now applies the IP, mask, gateway, and DNS, and starts communicating.

> 📝 **Note:** If something's wrong (say the offered address is no longer available), the server sends a **DHCP NAK** (negative acknowledgment) instead of ACK, and the client restarts DORA from Discover.

### The lease lifecycle (after DORA)

The address isn't given forever — it's a **lease** with a time limit. The client tries to keep it alive:

- At about **50%** of the lease (called **T1**), the client quietly **renews** by unicasting a Request straight to the server that gave it the address. Normal answer: ACK, timer resets. No Discover/Offer needed.
- If the original server doesn't answer, at about **87.5%** of the lease (**T2**) the client **rebinds** — it broadcasts a Request to reach *any* server that can extend the lease.
- If the lease fully expires with no renewal, the client must give the address up and start over with a fresh Discover.

> 🔑 **Key idea:** Renewal is a shortcut. A device that already has a valid lease skips straight to Request (the "R" and "A" of DORA), which is why you rarely see full DORA except on first connect.

---

## 6. Components 🧩

| Component | What it is | Why it matters |
|-----------|-----------|----------------|
| **DHCP client** | The device requesting configuration (laptop, phone, printer). Runs a small DHCP client program. | Kicks off DORA; applies whatever it's given. |
| **DHCP server** | Service that owns address pools and answers requests. | The brain — decides who gets which address. |
| **Scope** | The range of addresses a server can hand out for a given subnet (e.g. `192.168.1.100`–`192.168.1.200`), plus its options (mask, gateway, DNS, lease time). | Defines *what pool* is available and the settings that ride along. |
| **Address pool** | The still-available addresses inside a scope. | Shrinks as leases are given out; empty pool = new devices can't get online. |
| **Lease** | A time-limited assignment of one address to one client. | Lets addresses be reclaimed and reused as devices come and go. |
| **Reservation** | A fixed address tied to a specific device (usually by MAC) so it always gets the same IP. | Servers, printers, cameras that need a stable address but still via DHCP. |
| **Exclusion / reserved range** | Addresses inside the subnet the server must *not* hand out (e.g. the gateway, static servers). | Prevents DHCP from colliding with manually-set devices. |
| **DHCP options** | The extra settings delivered with the address (gateway = option 3, DNS = option 6, etc.). | This is *how* mask/gateway/DNS actually reach the client. |
| **DHCP relay agent (IP helper)** | A router/switch feature that forwards DHCP broadcasts to a server on another subnet. | Lets one central server serve many subnets — see below. |

### DHCP relay — why one server can serve many subnets

DHCP Discover is a **broadcast**, and broadcasts don't cross routers. So a client in the Sales subnet can't directly reach a DHCP server sitting in the Server subnet. The fix is a **DHCP relay agent** (on Cisco gear, configured with the **`ip helper-address`** command on the router interface).

The relay listens for DHCP broadcasts on the local subnet, **converts them to unicast**, and forwards them to the known DHCP server's IP on another network. It also stamps in which subnet the request came from, so the server knows *which scope* to draw an address from. Replies flow back through the relay to the client. This is what lets a big organization run **one central DHCP server** for dozens of subnets instead of one server per VLAN.

---

## 7. Real-World Example 🏢

You bring a new laptop into the office and connect to Wi-Fi:

1. The laptop has no IP, so it **broadcasts a Discover**: "Any DHCP server out there? I need an address."
2. The office DHCP server (say `10.10.0.5`) hears it and **Offers** `10.10.5.87`, mask `255.255.255.0`, gateway `10.10.5.1`, DNS `10.10.0.10`, lease 8 hours.
3. The laptop likes it and **broadcasts a Request** naming that server's offer.
4. The server sends **ACK**. The laptop applies the settings and is instantly on the network.

The Wi-Fi and Sales laptops are on different subnets than the DHCP server, so a **relay agent** on the router (`ip helper-address 10.10.0.5`) forwards their broadcasts to it. At home it's simpler: your router *is* the DHCP server, so DORA happens entirely inside the router and your phone gets an address like `192.168.1.42` in a blink.

---

## 8. Step-by-Step Workflow 🪜

1. Device connects to the network with **no IP**.
2. Device **broadcasts DHCP Discover** (`0.0.0.0` → `255.255.255.255`, UDP 68 → 67).
3. If the server is on another subnet, a **relay agent** unicasts the Discover to it.
4. Server picks a free address from the matching **scope** and **Offers** it (with mask, gateway, DNS, lease time).
5. Device **broadcasts a Request** accepting one specific offer (declining any others).
6. Server records the **lease** and sends **ACK** (or **NAK** if the address is no longer valid → back to step 2).
7. Device applies IP + options and starts communicating.
8. At **T1 (~50%)** the device **renews** by unicasting a Request; server ACKs and the timer resets.
9. If renewal fails, at **T2 (~87.5%)** the device **rebinds** (broadcast Request to any server).
10. If the lease expires with no renewal, the device **releases** the address and restarts DORA.

---

## 9. Diagram 🗺️

**DORA — the four-message exchange (first connect):**

```mermaid
sequenceDiagram
    participant C as Client (new device)
    participant R as Relay agent (if server is remote)
    participant S as DHCP Server
    C->>R: D — DHCP Discover (broadcast: "any IP for me?")
    R->>S: forwards Discover as unicast (ip helper-address)
    S->>C: O — DHCP Offer (IP + mask + gateway + DNS + lease)
    C->>S: R — DHCP Request (broadcast: I accept THAT offer)
    S->>C: A — DHCP Acknowledge (confirmed, it's yours)
    Note over C,S: Client applies IP, mask, gateway, DNS
    Note over C,S: Later, at ~50% lease → unicast Request to renew
```

**Lease lifecycle (states over time):**

```mermaid
stateDiagram-v2
    [*] --> Discovering: device joins, no IP
    Discovering --> Bound: DORA completes (ACK)
    Bound --> Renewing: T1 (~50% of lease)
    Renewing --> Bound: server ACKs renewal
    Renewing --> Rebinding: T2 (~87.5%), no answer
    Rebinding --> Bound: any server ACKs
    Rebinding --> Discovering: lease expired
    Bound --> [*]: client releases address
```

---

## 10. Comparison tables 📊

**Static IP vs DHCP (dynamic):**

| | Static IP | DHCP (dynamic) |
|---|-----------|----------------|
| How set | Typed in by hand on each device | Assigned automatically by a server |
| Scales to many devices | Painful | Effortless |
| Duplicate-IP risk | High (human error) | Low (server tracks usage) |
| Address stays the same | Yes | Usually changes over time (unless reserved) |
| Best for | Servers, printers, gateways, routers | Laptops, phones, general clients |

**The four DORA messages at a glance:**

| Step | Message | Sent by | Broadcast or unicast | Meaning |
|------|---------|---------|----------------------|---------|
| D | Discover | Client | Broadcast | "Any server there? I need an address." |
| O | Offer | Server | To client (via MAC) | "Here's an available address + settings." |
| R | Request | Client | Broadcast | "I accept this specific offer." |
| A | Acknowledge (ACK) | Server | To client | "Confirmed, it's leased to you." |

---

## 11. Security Perspective 🔐

DHCP is built on trust and speed — a client uses **whichever server answers first**, with no built-in authentication. That's exactly what attackers exploit.

### Rogue DHCP server
An attacker (or even a misconfigured home router someone plugs in) runs an **unauthorized DHCP server** on the LAN. If it answers a Discover faster than the real server, the victim accepts *its* configuration — including the attacker's IP as the **default gateway** and/or the attacker's **DNS server**.

- **Impact:** The victim's traffic is silently routed through the attacker (a **man-in-the-middle** position). The attacker can sniff, alter, or redirect traffic, or point DNS at malicious sites. It can also cause outages by handing out wrong or overlapping addresses.

### DHCP starvation
The attacker floods the real server with fake Discover requests, each using a different spoofed MAC, until the **scope's address pool is exhausted**. Legitimate devices then get no address (denial of service). This is often the *first step* — drain the real server, then stand up a rogue one to answer new clients.

### The main defense: DHCP snooping
**DHCP snooping** is a switch security feature that classifies each port as **trusted** or **untrusted**:

- **Trusted ports** — the ports facing your legitimate DHCP server / uplink. DHCP *server* messages (Offer, ACK) are allowed here.
- **Untrusted ports** — normal user/access ports. The switch **drops DHCP server messages** arriving on them. So if an attacker plugs a rogue DHCP server into a regular port, its Offers/ACKs are blocked and never reach victims.
- The switch also builds a **DHCP snooping binding table** (which MAC/IP got which lease on which port), which feeds other protections like **Dynamic ARP Inspection (DAI)** and **IP Source Guard**.
- Pair it with **port security** (limit MACs per port) and rate-limiting DHCP messages to blunt **starvation** attacks.

> ⚠️ **Warning:** By default a switch treats every port as untrusted once snooping is enabled — you must explicitly mark the uplink toward your real DHCP server as **trusted**, or you'll block your *own* server.

**Best practices:** enable DHCP snooping on access switches, mark only real server/uplink ports trusted, rate-limit DHCP, use port security, and monitor for unexpected DHCP servers on the network.

---

## 12. Advantages ✅

- Fully automatic — device connects and is configured in under a second.
- Eliminates duplicate-IP and typo errors that plague manual setup.
- Central management: change the DNS server once, every client picks it up on renewal.
- Efficient address use — leases reclaim addresses from devices that have left.
- Scales from a home router to enterprise networks with **relay agents**.

## 13. Limitations ⚠️

- **Single point of failure** — if the only DHCP server dies, new devices can't get online (mitigate with a backup/failover server).
- **No built-in authentication** — clients trust any server, which enables rogue-DHCP attacks.
- **Broadcast-based Discover** can't cross routers without a **relay agent**.
- Dynamic addresses change over time, which is awkward for services that need a fixed address (use **reservations** instead).

---

## 14. Common Misconceptions 🚫

- **"DHCP gives out only an IP address."** No — it also delivers subnet mask, default gateway, DNS servers, lease time, and more, all as **options**.
- **"The address is permanent."** No — it's a **lease** with a time limit and gets renewed or reclaimed.
- **"DHCP uses TCP."** No — it runs over **UDP**, ports **67 (server)** and **68 (client)**.
- **"One DHCP server can only serve its own subnet."** With a **relay agent** (`ip helper-address`), one server can serve many subnets.
- **"Reservations are the same as static IPs."** A reservation is still handed out *by DHCP* (so it's centrally managed); a true static IP is typed onto the device and unknown to the server.
- **"169.254.x.x means DHCP worked."** The opposite — that's an **APIPA** self-assigned address, a sign the client got **no** DHCP answer.

---

## 15. Interview Questions 🎤

**Beginner**
- *What does DHCP stand for and what problem does it solve?* → Dynamic Host Configuration Protocol; it automatically assigns IP addresses and settings, removing manual config and duplicate-IP errors.
- *List the four DORA steps.* → Discover, Offer, Request, Acknowledge.
- *Which ports/transport does DHCP use?* → UDP; server 67, client 68.

**Intermediate**
- *Why is DHCP Discover a broadcast?* → The client has no IP yet and doesn't know where any server is, so it must ask everyone on the segment.
- *What is a DHCP lease, and what happens at T1?* → A time-limited address assignment; at ~50% (T1) the client unicasts a Request to renew and reset the timer.
- *How does one central server serve multiple subnets?* → A DHCP relay agent (`ip helper-address`) forwards the broadcast to the server as unicast and tags the source subnet.

**Scenario**
- *Users on one VLAN suddenly get 169.254.x.x addresses while another VLAN is fine. What do you check?* → 169.254 is APIPA = no DHCP reply. Check the DHCP server/scope isn't exhausted, and check the **relay (`ip helper-address`)** on that VLAN's router interface — likely missing or misconfigured, or a full scope.
- *A user reports slow, intercepted browsing right after someone plugged a personal router into a wall port. What's likely, and how do you prevent it?* → A **rogue DHCP server** handing out its own gateway/DNS (man-in-the-middle). Prevent with **DHCP snooping** (untrusted access ports drop server messages) plus port security.

---

## 16. Certification Notes 🎓

- **Security+:** Know rogue DHCP as an on-path/MITM vector and **DHCP snooping** as the mitigation; know APIPA (169.254.x.x) as "no DHCP."
- **Network+:** DORA steps, ports 67/68 (UDP), scopes, leases, reservations/exclusions, relay/`ip helper-address`, and DHCP options (gateway, DNS).
- **CCNA:** Configure a Cisco router/switch as a DHCP server and as a relay (`ip helper-address`); understand DHCP snooping trusted vs untrusted ports and its binding table feeding DAI / IP Source Guard.

---

## 17. Memory Trick 🧠

**DORA the Explorer** goes exploring for an address:
- **D**iscover — "Where's the server?" (shouts to everyone)
- **O**ffer — "Here, take this address."
- **R**equest — "Yes, I'll take *that* one."
- **A**cknowledge — "Deal confirmed."

And the ports: **client 68, server 67** — the smaller device (client) gets the bigger number.

---

## 18. Summary 📌

- **DHCP** automatically assigns IP + mask + gateway + DNS + lease via **UDP 67 (server) / 68 (client)**.
- The exchange is **DORA**: **D**iscover → **O**ffer → **R**equest → **A**cknowledge.
- Discover and Request are **broadcasts**; addresses are given as time-limited **leases** (renew at T1 ~50%, rebind at T2 ~87.5%).
- A **scope** is the address range + options a server hands out; **reservations** pin a fixed IP to a device.
- A **relay agent** (`ip helper-address`) lets one central server serve subnets across routers.
- Security: **rogue DHCP** and **DHCP starvation** are the key attacks; **DHCP snooping** (trusted vs untrusted ports) is the key defense.

---

## 19. Learning Path 🛤️

```mermaid
graph LR
    P["Prereqs: IP addressing, subnet mask, gateway, DNS, broadcast vs unicast"] --> T["THIS TOPIC: DHCP & DORA, leases, scopes, relay"]
    T --> N1["DNS resolution"]
    T --> N2["NAT & private addressing"]
    T --> N3["ARP & Layer 2 security (DAI, IP Source Guard)"]
    T --> N4["Rogue-device & MITM defense"]
```

---

## 📺 Video References & Resources

### Best Hindi Video
- **Title:** DHCP working in Hindi || DORA Process full explained
- **Channel:** (found via search — YouTube)
- **Link:** https://www.youtube.com/watch?v=ZVnpbCO1PP4
- **Approx duration:** ~10–12 min
- **Why recommended:** Walks through DHCP and the complete DORA process in clear Hindi, step by step — good for beginners and exam revision.
- **Also (search fallback):** For a Gate Smashers-style explanation, search: https://www.youtube.com/results?search_query=DHCP+DORA+process+hindi+gate+smashers

### Best English Video
- **Title:** DHCP explained — DORA Process
- **Channel:** (found via search — YouTube)
- **Link:** https://www.youtube.com/watch?v=kS42C3vqFco
- **Approx duration:** ~8–12 min
- **Why recommended:** Clear, beginner-friendly walkthrough of the four DORA messages and how a client obtains its configuration.
- **Also (search fallback):** For animated takes, search PowerCert / Practical Networking / NetworkChuck: https://www.youtube.com/results?search_query=DHCP+DORA+process+explained+PowerCert+Practical+Networking

### Official Documentation & Deeper Reading
- **Cloudflare Learning Center** — "What is DHCP?": https://www.cloudflare.com/learning/network-layer/what-is-dhcp/
- **Microsoft Learn** — DHCP overview (Windows Server): https://learn.microsoft.com/windows-server/networking/technologies/dhcp/dhcp-top
- **Cisco** — DHCP snooping configuration (Layer 2 security): search Cisco docs for "Configuring DHCP Snooping" for your switch platform.
- **RFC 2131** — Dynamic Host Configuration Protocol (the core spec, for the curious): https://www.rfc-editor.org/rfc/rfc2131
- **Hands-on idea:** In **Wireshark**, filter on `bootp` (or `dhcp`) and watch a real device get an address — you'll see the four DORA packets and can expand each to read the options (gateway, DNS, lease time). In **Packet Tracer**, configure a router as a DHCP server, then add `ip helper-address` on another subnet's interface and watch a PC pull an address across the router.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What does DHCP stand for?

- A. Dynamic Host Control Program
- B. Dynamic Host Configuration Protocol
- C. Distributed Host Config Protocol
- D. Domain Host Configuration Process

<details><summary>Answer</summary>

**B.** DHCP is the Dynamic Host Configuration Protocol.

</details>

**Q2.** What do the four DORA steps stand for, in order?

- A. Discover, Offer, Request, Acknowledge
- B. Discover, Offer, Renew, Acknowledge
- C. Detect, Offer, Request, Assign
- D. Discover, Order, Reply, Accept

<details><summary>Answer</summary>

**A.** DORA = Discover, Offer, Request, Acknowledge.

</details>

**Q3.** Which ports and transport does DHCP use?

- A. TCP; server 67, client 68
- B. UDP; server 67, client 68
- C. UDP; server 53, client 68
- D. TCP; server 80, client 8080

<details><summary>Answer</summary>

**B.** DHCP runs over UDP with the server on port 67 and the client on port 68.

</details>

**Q4.** Besides an IP address, what else does a DHCP offer typically include?

- A. Only the IP address
- B. Subnet mask, default gateway, DNS servers, and lease time
- C. The MAC address of the client
- D. A username and password

<details><summary>Answer</summary>

**B.** The offer carries the mask, default gateway, DNS servers, and lease time (and often extras) as DHCP options.

</details>

**Q5.** What does a 169.254.x.x address on a client indicate?

- A. DHCP worked correctly
- B. It's an APIPA self-assigned address — the client got no DHCP answer
- C. The client has a public IP
- D. A reservation was applied

<details><summary>Answer</summary>

**B.** 169.254.x.x is APIPA, signaling the client received no DHCP reply.

</details>

### 🟡 Medium

**Q6.** Why is the DHCP Discover message sent as a broadcast?

- A. Because broadcasts are faster than unicast
- B. The client has no IP yet and doesn't know where any server is, so it must ask everyone on the segment
- C. Because DHCP requires TCP broadcasts
- D. To reach servers on other subnets directly

<details><summary>Answer</summary>

**B.** With no IP and no known server, the client broadcasts (0.0.0.0 → 255.255.255.255) to reach any DHCP server on the segment.

</details>

**Q7.** Why is the DHCP Request also broadcast when multiple servers made offers?

- A. To renew the lease faster
- B. So the accepted server is named publicly and the other servers see they were declined and can free their reserved addresses
- C. Because unicast is not allowed in DHCP
- D. To bypass the relay agent

<details><summary>Answer</summary>

**B.** The broadcast Request names which offer was accepted so declined servers release their tentatively reserved addresses.

</details>

**Q8.** What happens at T1 (~50% of the lease)?

- A. The lease expires and the client releases the address
- B. The client unicasts a Request directly to the original server to renew, resetting the timer
- C. The client broadcasts a fresh Discover
- D. The client rebinds to any server

<details><summary>Answer</summary>

**B.** At T1 (~50%) the client quietly renews by unicasting a Request to the server that gave the lease; no Discover/Offer needed.

</details>

**Q9.** How does one central DHCP server serve multiple subnets across routers?

- A. It broadcasts to all subnets simultaneously
- B. A DHCP relay agent (ip helper-address) converts local broadcasts to unicast and forwards them to the server, tagging the source subnet
- C. Routers forward DHCP broadcasts by default
- D. Each client is manually pointed at the server

<details><summary>Answer</summary>

**B.** A relay agent (ip helper-address) unicasts the broadcast to the server and stamps the source subnet so the right scope is used.

</details>

**Q10.** How does a DHCP reservation differ from a true static IP?

- A. They are identical
- B. A reservation is still handed out by DHCP (centrally managed, pinned by MAC); a static IP is typed on the device and unknown to the server
- C. A reservation is typed on the device; a static IP is from DHCP
- D. A reservation only works on IPv6

<details><summary>Answer</summary>

**B.** A reservation is DHCP-assigned but fixed to a MAC, so it's centrally managed; a static IP is manually configured and invisible to the server.

</details>

### 🔴 Difficult

**Q11.** Users on one VLAN suddenly get 169.254.x.x addresses while another VLAN is fine. What should you check first?

- A. The DNS server records
- B. The DHCP scope isn't exhausted and the relay (ip helper-address) on that VLAN's router interface — likely missing/misconfigured or a full scope
- C. The client's MAC address filter
- D. The default route on the core router

<details><summary>Answer</summary>

**B.** APIPA on only one VLAN points to no DHCP reply there — check for an exhausted scope or a missing/misconfigured ip helper-address relay.

</details>

**Q12.** A user reports slow, intercepted browsing right after someone plugged a personal router into a wall port. What is likely happening and how is it prevented?

- A. DHCP starvation; prevent with a bigger scope
- B. A rogue DHCP server handing out its own gateway/DNS (MITM); prevent with DHCP snooping (untrusted access ports drop server messages) plus port security
- C. ARP timeout; prevent with static ARP
- D. A DNS cache poisoning; prevent with DNSSEC

<details><summary>Answer</summary>

**B.** A personal router answering DORA is a rogue DHCP server enabling MITM; DHCP snooping plus port security block server messages on untrusted ports.

</details>

**Q13.** After enabling DHCP snooping, your legitimate DHCP server's offers stop reaching clients. What was likely missed?

- A. The scope wasn't created
- B. The uplink/port toward the real DHCP server wasn't marked trusted — snooping treats every port as untrusted by default
- C. The lease time was too short
- D. The relay agent was removed

<details><summary>Answer</summary>

**B.** With snooping on, all ports are untrusted by default; you must explicitly mark the real server/uplink port trusted or its Offers/ACKs get dropped.

</details>

**Q14.** An attacker floods the DHCP server with thousands of Discover messages using different spoofed MACs until legitimate devices can't get addresses. What attack is this, and what is it often a precursor to?

- A. ARP poisoning; precursor to DNS spoofing
- B. DHCP starvation (exhausts the scope pool, causing DoS); often a first step before standing up a rogue DHCP server
- C. A broadcast storm; precursor to a loop
- D. BGP hijack; precursor to route leak

<details><summary>Answer</summary>

**B.** Flooding spoofed-MAC Discovers is DHCP starvation, exhausting the pool; it's often followed by a rogue server to answer new clients.

</details>

**Q15.** A device already holding a valid lease reconnects. Why does it usually skip the full DORA and go straight to Request/Acknowledge?

- A. Because the server forces it to
- B. Renewal is a shortcut — a device with a valid lease unicasts a Request (the R and A of DORA) to renew, so full DORA is mostly seen only on first connect
- C. Because Discover is disabled after first use
- D. Because Offers are cached permanently

<details><summary>Answer</summary>

**B.** Renewal skips Discover/Offer; a valid-lease device jumps to Request/Acknowledge, so full DORA typically appears only on first connect.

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
