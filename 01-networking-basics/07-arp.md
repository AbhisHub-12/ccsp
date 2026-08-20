# ARP — Address Resolution Protocol 🔗

> **In one line:** ARP is how a device on a local network turns a known IP address into the MAC (hardware) address it needs to actually send a frame to that device.
> **Where it fits:** Learn before → OSI/TCP-IP model, MAC addresses, IP addressing, Ethernet frames, switching. Learn next → DHCP, ICMP, routing, DNS. Related → Data Link vs Network layer, broadcast domains, VLANs.

| For exams | Difficulty | Prerequisites |
|-----------|-----------|---------------|
| Security+, Network+, CCNA | Beginner/Intermediate | OSI model, MAC & IP addressing, Ethernet |

---

## 🎯 Why was this introduced?

Two devices on the same local network don't actually talk to each other using IP addresses. On an Ethernet or Wi-Fi LAN, the real delivery happens at Layer 2 (the Data Link layer) using **MAC addresses** — the burned-in 48-bit hardware addresses on each network card. IP addresses live one layer up, at Layer 3 (the Network layer).

So there's a gap. Your computer knows *"I want to reach 192.168.1.20"* (an IP address), but the switch and the network card can only forward a frame if they know the **destination MAC address**. Something has to translate the IP into a MAC.

That's the problem ARP solves. **ARP maps a known IP address to its matching MAC address on the local network**, so the sender can build a proper Ethernet frame and get the data out the door. Without it, a host would have an IP to aim at but no hardware address to put on the frame, and communication at the Data Link layer would be impossible.

> 🔑 **Key idea:** You *route* by IP, but you *deliver* by MAC. ARP is the bridge between the two on a single LAN.

---

## 📖 What is it?

The **Address Resolution Protocol (ARP)** is a protocol used to map a network device's IP address to its physical MAC address. When a device wants to communicate with another device on the same local network, it uses ARP to find that device's MAC address, which is essential for data transmission at the Data Link layer.

A few precise points:

- ARP resolves **IPv4 → MAC** on a shared local network (a single broadcast domain / subnet).
- It works by **broadcasting a question** to everyone on the LAN and getting a **unicast answer** back from the one device that owns the target IP.
- It sits between Layer 2 and Layer 3. It's carried directly inside Ethernet frames, not inside IP packets, and it exists specifically to make Layer-3-to-Layer-2 delivery work.

> 📝 **Note:** ARP is for IPv4. IPv6 does not use ARP — it uses **Neighbor Discovery Protocol (NDP)** with ICMPv6 messages to do the same MAC↔IP job. Knowing this distinction is common on exams.

---

## ⭐ Why is it important?

- **Nothing on a LAN moves without it.** Every time your machine sends data to another device on the same subnet — or to its default gateway — it first needs that device's MAC. That resolution is ARP.
- **It's constant and invisible.** ARP runs quietly all day. When it breaks or gets abused, connectivity fails or traffic gets silently redirected, and you need to understand ARP to diagnose it.
- **It's a classic attack surface.** ARP has no built-in authentication, which makes **ARP spoofing / poisoning** one of the most common man-in-the-middle techniques on local networks. Security pros must understand exactly how ARP works to detect and defend against this.
- **It's foundational for exams and interviews.** Security+, Network+, and CCNA all expect you to explain request/reply, the ARP cache, and the security risks.

---

## ⚙️ How does it work?

The core exchange is a **request** (broadcast) followed by a **reply** (unicast):

1. **Host A wants to send to an IP** (say `192.168.1.20`) on its own subnet. It checks its **ARP cache** first — a local table of IP→MAC mappings it already knows.
2. **Cache hit?** If the mapping is already there, A uses it immediately and skips the rest. Fast path.
3. **Cache miss?** A builds an **ARP request**: *"Who has 192.168.1.20? Tell me your MAC."* This request is sent as a **broadcast** (destination MAC `FF:FF:FF:FF:FF:FF`) so every device on the LAN receives it.
4. **Everyone reads it, one device answers.** Each host checks whether the requested IP is its own. All the non-matching hosts ignore it. The device that owns `192.168.1.20` replies.
5. **ARP reply** comes back as a **unicast** straight to Host A: *"192.168.1.20 is at AA:BB:CC:DD:EE:FF."*
6. **Host A caches the answer** in its ARP table (with a timeout) and now frames the actual data to that MAC. Later sends reuse the cache until the entry expires.

> 💡 **Tip:** The ARP request already carries the sender's own IP and MAC. That's deliberate — it lets the target learn Host A's mapping at the same time and reply directly by unicast, instead of broadcasting again.

---

## 🔬 Internal Working

**What layer is this?** ARP is carried **directly in an Ethernet frame** with EtherType `0x0806` (distinct from IPv4's `0x0800`). It is *not* wrapped in an IP packet — ARP has no IP header, no ports, and no TCP/UDP. It's a Layer-2 payload that helps Layer 3.

**Key fields in an ARP message:**

| Field | Meaning |
|-------|---------|
| Hardware type | The Layer-2 network type (Ethernet = 1) |
| Protocol type | The Layer-3 address type being resolved (IPv4 = `0x0800`) |
| Operation (opcode) | **1 = request**, **2 = reply** |
| Sender MAC / Sender IP | The originator's hardware and IP address |
| Target MAC / Target IP | The address being asked about (target MAC is left blank/zero in a request) |

**Frame-level flow of the exchange:**

- **Request frame** — Source MAC = Host A's MAC. Destination MAC = broadcast `FF:FF:FF:FF:FF:FF`. Opcode = 1. Target IP filled in, target MAC unknown. Because it's a broadcast, the switch floods it out every port in that broadcast domain.
- **Reply frame** — Source MAC = Host B's MAC. Destination MAC = Host A's MAC (learned from the request). Opcode = 2. Sent as **unicast**, so the switch forwards it only toward Host A.

**State — the ARP cache:** Each host keeps an **ARP table** of learned IP→MAC pairs. Entries are usually **dynamic** (learned via ARP, expire after a timeout so stale mappings get refreshed) or **static** (manually pinned, don't expire). You can view it with `arp -a` on Windows/macOS or `ip neigh` on Linux.

> 📝 **Note — off-subnet traffic:** If the destination IP is on a *different* subnet, ARP is not used to find the *remote* host's MAC. Instead the sender ARPs for its **default gateway's** MAC and hands the frame to the router. The router then repeats the process on the next network. ARP always resolves the **next hop on the local link**, never a host beyond the router.

---

## 🧩 Components

- **ARP request** — a broadcast frame asking "who owns this IP?"
- **ARP reply** — a unicast frame answering "I do, here's my MAC."
- **ARP cache / ARP table** — the per-device store of learned IP→MAC mappings, dynamic or static.
- **Opcode** — the field that marks a message as request (1) or reply (2).
- **Broadcast MAC (`FF:FF:FF:FF:FF:FF`)** — the destination that makes every host on the LAN receive the request.
- **Gratuitous ARP** — a host announcing its own IP→MAC unprompted (e.g., after boot or an IP change) so others can update their caches; also used to detect duplicate IPs.
- **Proxy ARP** — a router answering ARP requests on behalf of another device, presenting its own MAC so it can relay the traffic.
- **RARP (Reverse ARP)** — the historical reverse operation (map MAC → IP for a diskless host); now obsolete, replaced by BOOTP/DHCP. Good to recognize by name.

---

## 🏢 Real-World Example

You're in an office. Your laptop (`192.168.1.10`) wants to open a file share on a colleague's desktop (`192.168.1.20`) on the same subnet.

1. Your laptop checks its ARP cache for `192.168.1.20`. Nothing there yet.
2. It broadcasts: *"Who has 192.168.1.20? Tell 192.168.1.10."* The office switch floods this to every device in the VLAN.
3. Every machine ignores it except the colleague's desktop, which recognizes its own IP.
4. The desktop unicasts back: *"192.168.1.20 is at AA:BB:CC:DD:EE:FF."*
5. Your laptop caches that mapping and starts sending the file-share traffic framed to `AA:BB:CC:DD:EE:FF`.

Now imagine you instead open a website on the Internet. The destination is off-subnet, so your laptop ARPs for the **router's** MAC (the default gateway), not the web server's, and sends the frame to the router to forward onward.

---

## 🪜 Step-by-Step Workflow

1. Application/OS decides to send data to a destination **IP**.
2. Determine whether that IP is **on the local subnet** or **off-subnet** (compare against the subnet mask).
3. If off-subnet, set the resolution target to the **default gateway's IP**; otherwise use the destination IP directly.
4. Look up that target IP in the **ARP cache**.
5. **Hit** → use the cached MAC, jump to step 9.
6. **Miss** → build and **broadcast an ARP request** (opcode 1, destination MAC `FF:FF:FF:FF:FF:FF`).
7. The owning device sends a **unicast ARP reply** (opcode 2) with its MAC.
8. Sender **stores** the IP→MAC pair in its ARP cache with a timeout.
9. Sender builds the Ethernet frame with that **destination MAC** and transmits the data.
10. Reuse the cache for later frames until the entry **expires**, then re-resolve.

---

## 📊 Diagram

**ARP request/reply sequence:**

```mermaid
sequenceDiagram
    participant H as Host A
    participant N as Local network (broadcast)
    participant B as Host B (target IP)
    H->>N: ARP request — "Who has 192.168.1.20? Tell me your MAC"
    B->>H: ARP reply — "192.168.1.20 is at AA:BB:CC:DD:EE:FF"
    Note over H,B: Host A now frames data to Host B's MAC
```

**Decision flow (cache first, off-subnet uses gateway):**

```mermaid
flowchart TD
    A["Need to send to a destination IP"] --> B{"On local subnet?"}
    B -- "No" --> G["Resolve default gateway's IP instead"]
    B -- "Yes" --> C["Use destination IP as target"]
    G --> C
    C --> D{"In ARP cache?"}
    D -- "Yes (hit)" --> H["Use cached MAC"]
    D -- "No (miss)" --> E["Broadcast ARP request"]
    E --> F["Receive unicast ARP reply, cache it"]
    F --> H
    H --> I["Build frame with dest MAC and send"]
```

---

## 🆚 Comparison table(s)

**MAC address vs IP address** (the two things ARP bridges):

| Aspect | MAC address | IP address |
|--------|-------------|------------|
| Layer | Data Link (Layer 2) | Network (Layer 3) |
| Format | 48-bit hardware address (e.g., `AA:BB:CC:DD:EE:FF`) | 32-bit logical address (IPv4, e.g., `192.168.1.20`) |
| Scope | Local link only | End-to-end across networks |
| Assigned by | Burned in by NIC manufacturer (can be changed/spoofed) | Configured/DHCP, tied to the network |
| Used for | Actual frame delivery on the LAN | Routing between networks |

**ARP request vs ARP reply:**

| Aspect | ARP request | ARP reply |
|--------|-------------|-----------|
| Opcode | 1 | 2 |
| Delivery | Broadcast (all hosts) | Unicast (back to requester) |
| Purpose | "Who has this IP?" | "I do — here's my MAC" |
| Destination MAC | `FF:FF:FF:FF:FF:FF` | Requester's MAC |

**ARP vs DNS** (two different "resolutions" beginners mix up):

| | ARP | DNS |
|--|-----|-----|
| Resolves | IP → MAC | Hostname → IP |
| Layer/scope | Local link | Application, across the Internet |
| Transport | Raw Ethernet frame (EtherType `0x0806`) | UDP/TCP port 53 |

---

## 🛡️ Security Perspective

**The core weakness: ARP has no authentication.** A host trusts any ARP reply it receives and updates its cache — even a reply it never asked for. Nothing verifies that the sender actually owns the claimed IP. That single design gap is the root of ARP attacks.

**ARP spoofing / ARP poisoning (the main threat):**
An attacker on the same LAN sends forged ARP replies that map a legitimate IP (typically the **default gateway**) to the **attacker's** MAC. Victims update their ARP caches with the poisoned mapping and start sending that traffic to the attacker instead of the real device. This is a classic **man-in-the-middle (MITM)** position.

Once in the middle, the attacker can:

- **Intercept / sniff** traffic (read anything not encrypted).
- **Modify** traffic in transit (inject or alter data).
- **Drop** traffic to cause a **denial of service**.
- **Session hijacking** by stealing tokens/cookies from unencrypted flows.

Because ARP is trusted blindly, poisoning is fast and often invisible to the victims — their connectivity still "works," it just flows through the attacker.

**Defenses and best practices:**

- **Dynamic ARP Inspection (DAI)** on managed switches — validates ARP packets against a trusted DHCP snooping binding table and drops forged ones. The primary enterprise defense.
- **DHCP snooping** — builds the trusted IP↔MAC↔port table that DAI relies on.
- **Static ARP entries** for critical hosts (like the gateway) so poisoned replies can't overwrite them — practical only at small scale.
- **Port security** and **802.1X** — limit which devices and MACs can even join the LAN.
- **Segmentation / VLANs** — a smaller broadcast domain means fewer devices an attacker can reach and poison.
- **Encryption everywhere (TLS, HTTPS, SSH, VPN)** — even if an attacker sits in the middle, encrypted traffic stays confidential and tamper-evident.
- **Detection tools** — `arpwatch` and IDS rules that alert when an IP's MAC changes suddenly (a telltale sign of poisoning).

> ⚠️ **Warning:** A gateway MAC that suddenly changes in your ARP table (`arp -a`) is a red flag for ARP poisoning. Investigate before trusting the network.

> 🎯 **Exam:** For Security+, connect **ARP poisoning → MITM → on-path attack**, and remember **Dynamic ARP Inspection + DHCP snooping** as the switch-level mitigations.

---

## ✅ Advantages

- Simple, lightweight, and automatic — no manual configuration for normal use.
- Fast local resolution, and the **ARP cache** avoids re-asking for every packet.
- Universally supported on Ethernet/Wi-Fi networks for IPv4.
- Enables the essential IP→MAC translation that makes LAN communication possible.

---

## ⛔ Limitations

- **No authentication** — trusts any reply, which enables spoofing/poisoning.
- **IPv4 only** — IPv6 uses NDP instead.
- **Local scope only** — cannot resolve MACs beyond the local broadcast domain (that's by design, but it surprises beginners).
- **Broadcast overhead** — heavy ARP activity floods the segment; large flat networks amplify this.
- **Cache staleness** — a mapping can go stale after a device's IP or NIC changes until the entry times out.

---

## ❓ Common Misconceptions

- **"ARP finds a device anywhere on the Internet."** No. ARP only resolves addresses on the **local link**. For remote destinations you ARP for the **gateway**, not the far host.
- **"ARP is part of IP / runs over IP."** No. ARP rides **directly in Ethernet frames** (EtherType `0x0806`), with no IP header and no ports.
- **"ARP and DNS do the same thing."** No. **DNS** maps hostname→IP; **ARP** maps IP→MAC. Different layers, different jobs.
- **"IPv6 uses ARP too."** No — IPv6 uses **NDP (Neighbor Discovery)** over ICMPv6.
- **"A MAC address can never be faked."** It can. MACs can be changed in software, which is exactly what ARP spoofing exploits.

---

## 💬 Interview Questions

**Beginner**
- *What does ARP do?* → Maps a known IPv4 address to its MAC address on the local network so a frame can be delivered at Layer 2.
- *Is an ARP request broadcast or unicast? What about the reply?* → Request is broadcast; reply is unicast.
- *What's the ARP cache?* → A local table of learned IP→MAC mappings, with dynamic entries that time out and optional static entries.

**Intermediate**
- *How does a host reach a device on a different subnet — does it ARP for that host?* → No. It ARPs for the **default gateway's** MAC and lets the router forward it; ARP only resolves the next hop on the local link.
- *Which EtherType identifies ARP, and why does that matter?* → `0x0806`, showing ARP is carried directly in Ethernet, not inside IP.
- *IPv4 uses ARP — what does IPv6 use?* → NDP (Neighbor Discovery Protocol) with ICMPv6.

**Scenario**
- *Users suddenly lose Internet, and everyone's ARP table shows the gateway IP mapped to a new, unexpected MAC. What's happening and how do you stop it?* → Likely **ARP poisoning / MITM**. An attacker is forging ARP replies for the gateway. Mitigate with **Dynamic ARP Inspection + DHCP snooping**, pin a static ARP entry for the gateway short-term, isolate the offending port, and ensure sensitive traffic is encrypted.

---

## 🎓 Certification Notes

- **Security+** — Focus on **ARP poisoning/spoofing** as an on-path (MITM) attack and its mitigations (DAI, DHCP snooping, encryption, detection). Expect it in "identify the attack" questions.
- **Network+** — Know request/reply, broadcast vs unicast, the ARP cache/table, `arp -a`, and that ARP is IPv4 while IPv6 uses NDP. Recognize gratuitous ARP and proxy ARP by name.
- **CCNA** — Understand ARP within the frame-forwarding path, how a host ARPs for the gateway on off-subnet traffic, DAI/DHCP snooping on Cisco switches, and viewing ARP with `show ip arp`.

---

## 🧠 Memory Trick

**"ARP = Address → Real Physical."** You know the *address* (IP); ARP fetches the *Real Physical* one (MAC).

Or: **"Who has? — I do!"** — a shouted question to the whole room (broadcast) and one quiet answer back (unicast).

---

## 📌 Summary

- ARP maps a **known IPv4 address → MAC address** on the local network so frames can be delivered at Layer 2.
- It works by **broadcasting a request** and receiving a **unicast reply**, then caching the result.
- ARP messages ride **directly in Ethernet frames** (EtherType `0x0806`); opcode 1 = request, 2 = reply.
- Off-subnet traffic resolves the **gateway's** MAC, not the remote host's.
- ARP has **no authentication**, enabling **ARP spoofing/poisoning → MITM**. Defend with **DAI, DHCP snooping, static entries, segmentation, and encryption**.
- **IPv4 → ARP; IPv6 → NDP.**

---

## 🗺️ Learning Path

```mermaid
flowchart LR
    P1["OSI / TCP-IP model"] --> P2["MAC & IP addressing"]
    P2 --> P3["Ethernet frames & switching"]
    P3 --> T["ARP (this topic)"]
    T --> N1["DHCP"]
    T --> N2["ICMP & routing"]
    T --> N3["DNS"]
    T --> N4["ARP poisoning / MITM (security)"]
```

---

## 📺 Video References & Resources

### Best Hindi Video
- **Title:** Lec-61: ARP Explained — Address Resolution Protocol | Network Layer
- **Channel:** Gate Smashers
- **Link:** https://www.youtube.com/watch?v=IUSyV2BVh4A
- **Approx duration:** ~10 min
- **Why recommended:** Gate Smashers is a trusted Hindi channel for networking exam prep; this lecture explains ARP clearly for CCNA/university-style study.

> 💡 For the security angle in Hindi, see [What is ARP | ARP Spoofing | ARP Poisoning (Hindi)](https://www.youtube.com/watch?v=3kO6EL5n_dk).

### Best English Video
- **Title:** ARP Explained — Address Resolution Protocol
- **Channel:** PowerCert Animated Videos
- **Link:** https://www.youtube.com/watch?v=cn8Zxh9bPio
- **Approx duration:** ~5 min
- **Why recommended:** PowerCert's short animation makes the IP→MAC request/reply flow visual and easy to remember — ideal for Network+/Security+ beginners.

### Official Documentation & Deeper Reading
- **Practical Networking — Traditional ARP:** https://www.practicalnetworking.net/series/arp/traditional-arp/ (excellent step-by-step with animations of the request/reply)
- **Wikipedia — Address Resolution Protocol:** https://en.wikipedia.org/wiki/Address_Resolution_Protocol (defined in RFC 826; good field/opcode reference)
- **Cisco / Cloudflare Learning Center** — search their docs for "ARP" and "Dynamic ARP Inspection" for the security mitigations.
- **Hands-on idea:** Open **Wireshark**, filter on `arp`, and ping a device on your LAN — you'll see the broadcast request and the unicast reply live. Then run `arp -a` (Windows/macOS) or `ip neigh` (Linux) to view your ARP cache. In **Packet Tracer**, use Simulation mode to watch an ARP frame flood a switch.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What does ARP resolve?

- A. Hostname → IP address
- B. Known IPv4 address → MAC address
- C. MAC address → IP address
- D. Port number → service name

<details><summary>Answer</summary>

**B.** ARP maps a known IPv4 address to its MAC address on the local network.

</details>

**Q2.** Is an ARP request sent as broadcast or unicast, and the reply?

- A. Request unicast, reply broadcast
- B. Both broadcast
- C. Request broadcast, reply unicast
- D. Both unicast

<details><summary>Answer</summary>

**C.** The request is broadcast to everyone; the reply comes back as a unicast to the requester.

</details>

**Q3.** What EtherType identifies an ARP frame?

- A. 0x0800
- B. 0x0806
- C. 0x86DD
- D. 0x8100

<details><summary>Answer</summary>

**B.** ARP uses EtherType 0x0806; 0x0800 is IPv4.

</details>

**Q4.** What ARP opcode marks a request versus a reply?

- A. Request = 2, reply = 1
- B. Request = 0, reply = 1
- C. Request = 1, reply = 2
- D. Request = 6, reply = 8

<details><summary>Answer</summary>

**C.** Opcode 1 = request, opcode 2 = reply.

</details>

**Q5.** What does IPv6 use instead of ARP?

- A. DHCPv6
- B. NDP (Neighbor Discovery Protocol) over ICMPv6
- C. RARP
- D. DNS

<details><summary>Answer</summary>

**B.** IPv6 uses NDP with ICMPv6 messages instead of ARP.

</details>

### 🟡 Medium

**Q6.** Why does an ARP request already include the sender's own IP and MAC?

- A. To pad the frame to minimum size
- B. So the target can learn the sender's mapping and reply directly by unicast without broadcasting
- C. Because IP requires it
- D. To encrypt the exchange

<details><summary>Answer</summary>

**B.** Carrying the sender's IP/MAC lets the target cache the mapping and unicast its reply back directly.

</details>

**Q7.** How does a host reach a device on a different subnet — does it ARP for that remote host?

- A. Yes, it ARPs for the remote host directly
- B. No, it ARPs for the default gateway's MAC and lets the router forward it
- C. It uses DNS to find the MAC
- D. It broadcasts to the remote subnet

<details><summary>Answer</summary>

**B.** ARP only resolves the next hop on the local link, so off-subnet traffic resolves the gateway's MAC.

</details>

**Q8.** What is the difference between a dynamic and a static ARP cache entry?

- A. Dynamic entries never expire; static ones do
- B. Dynamic entries are learned via ARP and time out; static entries are manually pinned and don't expire
- C. Static entries are broadcast; dynamic are unicast
- D. There is no difference

<details><summary>Answer</summary>

**B.** Dynamic entries are learned and expire after a timeout; static entries are manually set and persist.

</details>

**Q9.** Why is ARP said to be carried "directly in an Ethernet frame"?

- A. Because it uses TCP port 53
- B. Because it has no IP header, no ports, and no TCP/UDP — it is a Layer-2 payload
- C. Because it runs inside an IP packet
- D. Because it only works over Wi-Fi

<details><summary>Answer</summary>

**B.** ARP has no IP header or ports; it rides directly in Ethernet (EtherType 0x0806) as a Layer-2 payload.

</details>

**Q10.** What is the fundamental design weakness that enables ARP spoofing?

- A. ARP uses weak encryption
- B. ARP has no authentication — a host trusts any reply, even one it never requested
- C. ARP caches never expire
- D. ARP only works on IPv6

<details><summary>Answer</summary>

**B.** ARP blindly trusts any reply with no authentication, so forged replies poison the cache.

</details>

### 🔴 Difficult

**Q11.** Users suddenly lose Internet, and everyone's ARP table shows the gateway IP mapped to a new, unexpected MAC. What is happening and how do you stop it?

- A. DNS poisoning; fix with DNSSEC
- B. ARP poisoning / MITM; mitigate with Dynamic ARP Inspection + DHCP snooping, pin a static gateway entry, isolate the port, and encrypt sensitive traffic
- C. A broadcast storm; enable spanning tree
- D. DHCP exhaustion; restart the DHCP server

<details><summary>Answer</summary>

**B.** A gateway MAC that suddenly changes is classic ARP poisoning; defend with DAI, DHCP snooping, static entries, port isolation, and encryption.

</details>

**Q12.** Dynamic ARP Inspection (DAI) drops forged ARP packets by validating them against a trusted table. What builds that table?

- A. DNS zone transfers
- B. DHCP snooping (which builds the trusted IP↔MAC↔port binding table)
- C. Gratuitous ARP announcements
- D. Proxy ARP

<details><summary>Answer</summary>

**B.** DHCP snooping builds the trusted binding table that DAI relies on to validate ARP packets.

</details>

**Q13.** An attacker has achieved an ARP-poisoning MITM position but the victim's traffic to a banking site stays confidential and tamper-evident. Why?

- A. ARP poisoning failed
- B. The banking traffic is encrypted (TLS/HTTPS), so even in the middle the attacker can't read or alter it
- C. DAI blocked the attacker
- D. The victim used a static ARP entry

<details><summary>Answer</summary>

**B.** Encryption (TLS/HTTPS) keeps intercepted traffic confidential and tamper-evident even when an attacker is on-path.

</details>

**Q14.** You see a host announcing its own IP→MAC mapping unprompted right after booting. What is this called and what legitimate purposes does it serve?

- A. Proxy ARP; to relay traffic for another host
- B. Gratuitous ARP; to update others' caches and detect duplicate IPs
- C. Reverse ARP; to get an IP from a MAC
- D. Cache poisoning; malicious only

<details><summary>Answer</summary>

**B.** An unprompted self-announcement is gratuitous ARP, used to refresh others' caches (e.g. after an IP change) and detect duplicate IPs.

</details>

**Q15.** A colleague claims "ARP can find a device's MAC anywhere on the Internet." Correct them precisely.

- A. True, ARP works globally
- B. False — ARP only resolves addresses on the local link; for remote destinations you ARP for the gateway, not the far host
- C. False — ARP resolves hostnames, not MACs
- D. True, but only over TCP

<details><summary>Answer</summary>

**B.** ARP is local-link only; remote destinations are reached by resolving the gateway's MAC and letting routers forward onward.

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
