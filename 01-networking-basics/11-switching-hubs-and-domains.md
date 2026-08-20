# Switching, Hubs, and Collision vs Broadcast Domains 🔀

> **In one line:** A switch is a smart Layer 2 device that learns which device lives on which port (using MAC addresses) and forwards frames only where they need to go — unlike a dumb hub, which blindly copies every signal to every port.
> **Where it fits:** Learn before → OSI model, MAC addresses, Ethernet frames. Learn next → VLANs, STP (Spanning Tree), routers and Layer 3 switching. Related → ARP, broadcast domains, network segmentation.

| For exams | Difficulty | Prerequisites |
|-----------|-----------|---------------|
| Security+, Network+, CCNA | Beginner/Intermediate | OSI model, MAC addresses, Ethernet frames |

---

## 🎯 Why was this introduced?

Early Ethernet networks connected computers with a **hub**. A hub is a Layer 1 (Physical Layer) device: it doesn't understand MAC or IP addresses at all. When a signal comes in on one port, the hub simply repeats that electrical signal out to **every** other port — it acts like an electrical signal repeater.

That design has two painful problems:

1. **Everyone hears everything.** If PC-A talks to PC-B, PC-C and PC-D also receive the data. That's wasteful and a privacy nightmare.
2. **Collisions.** Because all ports share one signal path, only one device can transmit at a time. If two devices send at once, their signals crash into each other (a *collision*), both must back off and retry, and the whole network slows down. Every device on a hub sits in the **same collision domain**.

Switching was introduced to fix this. A **switch** operates at Layer 2 (the Data Link Layer) and forwards data *intelligently* based on MAC addresses, sending each frame only to the port where its destination actually lives. This divides the network into smaller, more efficient segments, kills most collisions, and stops needless broadcasting.

---

## 📖 What is it?

**Switching** is the process a switch performs to connect devices within the same network and manage how data is sent. Switches intelligently forward data frames based on **MAC addresses**, which helps divide the network into smaller segments for better efficiency.

**A switch operates at Layer 2 (Data Link Layer)** of the OSI model. It uses MAC addresses to forward data frames to the intended device, avoiding unnecessary broadcasts. It's more efficient than a hub because it reduces network congestion by sending data directly to the intended device rather than everywhere.

Three foundational terms you must keep straight:

- **Hub** — a Layer 1 device. No intelligence, no addressing. It broadcasts every signal to all connected devices.
- **Switch** — a Layer 2 device. It reads frame headers, learns MAC-to-port mappings, and forwards selectively.
- **CAM table** (also called the **MAC address table**) — the switch's internal memory that maps *MAC address → switch port*. CAM stands for **Content-Addressable Memory**, a special type of memory that can be searched by content (the MAC address) rather than by memory location, which is why lookups are extremely fast.

> 🔑 **Key idea:** A hub *repeats*; a switch *forwards*. The difference is intelligence — the switch knows *where* each device is.

---

## ⭐ Why is it important?

- **Performance:** Selective forwarding removes the collisions and shared bandwidth that cripple hubs. Each switch port gets its own dedicated bandwidth and its own collision domain.
- **The backbone of every LAN:** Virtually every modern wired network runs on switches. Hubs are effectively obsolete.
- **Foundation for advanced features:** VLANs, Spanning Tree, port security, and Layer 3 switching all build directly on Layer 2 switching.
- **Security relevance:** Because switching decides *who sees which traffic*, it's a prime target. Attacks like MAC flooding aim to turn a switch back into a "dumb hub" so an attacker can sniff traffic. Understanding switching is understanding an attack surface.

---

## ⚙️ How does it work?

A switch builds and uses its CAM table through a simple, continuous cycle: **learn, look up, forward (or flood), age out.**

1. **Learning (source MAC).** When a frame arrives on a port, the switch reads the frame's **source MAC address** and records "this MAC lives on this port" in the CAM table. This is how the table gets built dynamically — the switch learns just by watching traffic.
2. **Look up (destination MAC).** The switch then reads the frame's **destination MAC address** and searches the CAM table for it.
3. **Forward (known unicast).** If the destination MAC is in the table, the switch sends the frame out **only** the one port mapped to that MAC. This is the whole point — direct delivery, no wasted copies.
4. **Flood (unknown unicast / broadcast).** If the destination MAC is *not* in the table, the switch doesn't know where it is, so it **floods** the frame — it sends it out every port except the one it arrived on. The real destination replies, the switch learns *its* MAC from that reply, and future frames go directly.
5. **Filter.** If the destination is on the same port the frame came in on, the switch drops it (no need to send it back where it came from).
6. **Age out.** Each CAM entry has a timer (commonly around 5 minutes / 300 seconds on Cisco switches). If a MAC isn't seen for that period, its entry is removed to keep the table fresh and accurate.

> 📝 **Note:** Broadcast frames (destination MAC `FF:FF:FF:FF:FF:FF`) are *always* flooded to every port. A switch does not stop broadcasts — that's a router's job. This is why all ports on a switch share the same **broadcast domain** even though each is its own **collision domain**.

---

## 🔬 Internal Working

**Frame flow through a switch, in order:**

1. Bits arrive on a port and are reassembled into an **Ethernet frame**.
2. The switch reads the frame header: **destination MAC**, then **source MAC**.
3. **Source-MAC learning:** the switch writes/refreshes the CAM entry `{source MAC → ingress port}`.
4. **Destination lookup:** it searches the CAM table for the destination MAC.
   - **Hit** → forward out the single mapped port (known unicast).
   - **Miss** → flood out all ports except ingress (unknown unicast).
   - **Broadcast/multicast** → flood.
5. Optional integrity check (**FCS** — Frame Check Sequence) depending on the switching mode; frames failing the CRC may be dropped.

**Switching methods (how much of the frame the switch reads before forwarding):**

| Method | What it does | Trade-off |
|--------|--------------|-----------|
| **Store-and-forward** | Reads the *entire* frame, checks the FCS/CRC, then forwards | Higher latency, but drops corrupt frames — the common default |
| **Cut-through** | Forwards as soon as it reads the destination MAC | Very low latency, but can forward corrupted frames |
| **Fragment-free** | Reads the first 64 bytes (where most collisions show up) before forwarding | A middle ground |

**State to remember:** the CAM table is the switch's core state. It's stored in fast Content-Addressable Memory, is finite in size, and is entirely dynamic (unless you configure static entries or port security).

---

## 🧩 Components

- **Ports (interfaces):** Physical connection points. On a switch, each port is its own collision domain and gets dedicated bandwidth.
- **CAM / MAC address table:** The MAC-to-port lookup table. The heart of switching.
- **ASIC (switching hardware):** Purpose-built chips that do the lookup-and-forward at wire speed.
- **Backplane / switching fabric:** The internal high-speed path that moves frames between ports.
- **Buffers:** Small memory queues that hold frames briefly during congestion.
- **Frame:** The Layer 2 data unit the switch operates on (contains source + destination MAC, payload, and FCS).

---

## 🏢 Real-World Example

Picture a small office with a switch and four computers plugged into ports 1–4.

- **Cold start:** The CAM table is empty. PC-A (port 1) sends a frame to PC-C. The switch doesn't know where PC-C is, so it **floods** the frame to ports 2, 3, and 4. Meanwhile it learns *PC-A → port 1* from the source MAC.
- **PC-C replies:** The switch now learns *PC-C → port 3*. From here on, A↔C traffic goes **directly** between ports 1 and 3 only. PC-B and PC-D never see it.
- **Contrast with a hub:** Swap the switch for a hub and *every* frame between A and C is copied to B and D too — always. And if PC-B tries to talk at the same instant as PC-A, their signals collide and both retransmit. On the switch, A→C and B→D can happen simultaneously with zero collisions.

---

## 🪜 Step-by-Step Workflow

1. A device sends an Ethernet frame into a switch port.
2. Switch reads the **source MAC** → adds/updates the CAM table (`MAC → port`).
3. Switch reads the **destination MAC**.
4. Switch searches the CAM table for that destination.
5. **Found?** Forward out only the matching port.
6. **Not found (or broadcast)?** Flood out all ports except the incoming one.
7. Destination device replies; switch learns *its* MAC/port from that reply.
8. Subsequent frames between the two are switched directly, port-to-port.
9. Idle CAM entries age out after the timeout and are removed.

---

## 📊 Diagram

**Switch forwarding decision:**

```mermaid
flowchart TD
    A["Frame arrives on a port"] --> B["Read SOURCE MAC<br/>learn MAC to port in CAM table"]
    B --> C["Read DESTINATION MAC"]
    C --> D{"Destination MAC<br/>in CAM table?"}
    D -->|"Yes (known unicast)"| E["Forward out ONE mapped port"]
    D -->|"No (unknown unicast)"| F["FLOOD out all ports<br/>except the incoming one"]
    C --> G{"Is destination<br/>a broadcast MAC?"}
    G -->|"Yes"| F
```

**Hub vs Switch topology (domains):**

```mermaid
graph TD
    subgraph HUB["HUB — Layer 1"]
        H(("Hub")) --- H1["PC-A"]
        H --- H2["PC-B"]
        H --- H3["PC-C"]
        HN["ONE collision domain<br/>ONE broadcast domain<br/>all traffic seen by all"]
    end
    subgraph SW["SWITCH — Layer 2"]
        S(("Switch")) --- S1["PC-A"]
        S --- S2["PC-B"]
        S --- S3["PC-C"]
        SN["Each port = own collision domain<br/>ONE broadcast domain<br/>selective forwarding"]
    end
```

**MAC learning sequence:**

```mermaid
sequenceDiagram
    participant A as PC-A (port 1)
    participant SW as Switch (CAM table)
    participant C as PC-C (port 3)
    A->>SW: Frame to PC-C (dest MAC unknown)
    Note over SW: Learn PC-A to port 1<br/>Dest not in table
    SW->>C: FLOOD to all other ports
    C->>SW: Reply to PC-A
    Note over SW: Learn PC-C to port 3
    SW->>A: Forward directly (port 1 only)
```

---

## 📊 Comparison table(s)

### Hub vs Switch

| Aspect | Hub | Switch |
|--------|-----|--------|
| **OSI layer** | Layer 1 (Physical) | Layer 2 (Data Link) |
| **Addressing understood** | None — no MAC/IP awareness | MAC addresses |
| **Forwarding behavior** | Broadcasts every signal to all ports | Forwards selectively to the correct port; floods only when the destination is unknown |
| **Intelligence** | None (electrical signal repeater) | Learns MAC-to-port mappings in a CAM table |
| **Collision domains** | One shared for all ports | One **per port** |
| **Broadcast domains** | One | One (broadcasts still flooded) |
| **Bandwidth** | Shared among all devices | Dedicated per port |
| **Duplex** | Half-duplex (one talker at a time) | Full-duplex per port |
| **Privacy** | Poor — all devices see all traffic | Better — unicast traffic isolated to its port |
| **Efficiency / congestion** | High congestion, frequent collisions | Low congestion, collisions largely eliminated |
| **Status today** | Obsolete | Standard in every LAN |

### Switch vs Router (from the same-network vs different-network angle)

| Aspect | Switch | Router |
|--------|--------|--------|
| **OSI layer** | Layer 2 (Data Link) | Layer 3 (Network) |
| **Forwards based on** | MAC addresses | IP addresses |
| **Scope** | Within the **same** network/LAN | Between **different** networks |
| **Broadcast domains** | Does not separate them | **Separates** broadcast domains |

> ⚠️ **Warning:** You cannot simply swap one for the other. A router routes traffic *between* networks using IP; a switch forwards *within* a network using MAC. A **Layer 3 switch** can do some routing, but it still doesn't fully replace a router.

### Collision Domain vs Broadcast Domain

| | Collision Domain | Broadcast Domain |
|---|------------------|------------------|
| **What it is** | A segment where frames can collide | A group of devices that all receive each other's broadcasts |
| **Hub** | All ports = 1 collision domain | All ports = 1 broadcast domain |
| **Switch** | Each port = its own collision domain | All ports = 1 broadcast domain |
| **Router** | Each interface = its own collision domain | Each interface = its own broadcast domain |
| **How to split it** | Use a **switch** (per-port) | Use a **router** or **VLANs** |

> 🔑 **Key idea:** *Switches break up collision domains. Routers (and VLANs) break up broadcast domains.* This one line answers a huge number of exam questions.

---

## 🛡️ Security Perspective

Because a switch decides *who sees which traffic*, Layer 2 is a rich attack surface.

**MAC Flooding (CAM Table Overflow) — the headline attack:**
The CAM table is **not** unlimited; every switch reserves a fixed amount of memory for it and can hold only a certain number of MAC entries. In a MAC flooding attack, an attacker sends a huge volume of frames with fake (spoofed) source MAC addresses. The switch dutifully learns each one until the table is **full**.

Once the CAM table overflows, the switch can no longer learn or look up legitimate MACs, so it enters a **fail-open** state: it starts flooding *all* traffic out *all* ports. In other words, **it stops behaving like a switch and starts behaving like a hub.** Now the attacker — plugged into any port — can sniff traffic meant for other devices.

**Defenses:**
- **Port security** — limit how many MAC addresses a port will learn, and shut down / restrict the port if the limit is exceeded. This is the primary countermeasure to MAC flooding.
- **Sticky MAC / static CAM entries** — bind known devices to specific ports.
- **DHCP snooping, Dynamic ARP Inspection (DAI)** — defend against related Layer 2 attacks (rogue DHCP, ARP spoofing).
- **802.1X** — authenticate devices before granting port access.
- **Disable unused ports** and place them in an unused VLAN.

> ⚠️ **Warning:** A hub has *no* such protections — everything is always visible to everyone. This is one more reason hubs have no place in a secure network.

---

## ✅ Advantages

- Eliminates most collisions (one collision domain per port).
- Dedicated, full-duplex bandwidth per port.
- Selective forwarding keeps unicast traffic private to its port.
- Fast, hardware-based (ASIC) forwarding at wire speed.
- Foundation for VLANs, port security, QoS, and Layer 3 switching.
- Learns automatically — plug-and-play, no manual MAC configuration needed.

## ⚠️ Limitations

- Does **not** separate broadcast domains — broadcasts still hit every port (need a router or VLANs).
- Finite CAM table size makes it vulnerable to MAC flooding without port security.
- Operates only on MAC (Layer 2); it can't route between IP networks on its own.
- A flat switched network without VLANs is one big broadcast domain — poor segmentation.
- Susceptible to Layer 2 attacks (MAC flooding, ARP spoofing, STP manipulation) if not hardened.

---

## 🚫 Common Misconceptions

- **"A switch stops broadcasts."** No. A switch **floods** broadcasts to every port. Only a router (or a VLAN boundary) contains a broadcast domain.
- **"A hub and a switch are basically the same, just newer."** No. A hub is Layer 1 with zero intelligence; a switch is Layer 2 and forwards based on learned MAC addresses.
- **"A switch always sends unicast to just one port."** Only when it *knows* the destination. For an **unknown** destination it floods, just like for a broadcast — until it learns the mapping.
- **"CAM table and ARP table are the same."** No. The **CAM table** lives on the switch and maps *MAC → port*. The **ARP table** lives on hosts/routers and maps *IP → MAC*.
- **"A Layer 3 switch can replace a router."** It can do *some* routing, but it doesn't fully replace a router's capabilities (WAN interfaces, advanced routing/NAT, etc.).

---

## 💬 Interview Questions

**Beginner**
- *Which OSI layer does a switch operate at?* → Layer 2 (Data Link), using MAC addresses.
- *Which layer is a hub at, and what does it do?* → Layer 1 (Physical); it broadcasts every incoming signal to all connected devices, acting like a signal repeater.
- *What is a CAM table?* → The switch's MAC-address-to-port lookup table (Content-Addressable Memory).

**Intermediate**
- *How does a switch build its CAM table?* → By reading the **source MAC** of every incoming frame and recording which port it arrived on; entries age out after a timeout.
- *What does a switch do with a frame whose destination MAC isn't in the CAM table?* → It **floods** the frame out all ports except the incoming one (unknown unicast flooding).
- *Switch vs router — which breaks up collision domains, which breaks up broadcast domains?* → Switches break collision domains (per port); routers (and VLANs) break broadcast domains.

**Scenario**
- *A user reports another machine can suddenly "see" all the traffic on the LAN. What Layer 2 attack fits, and how do you stop it?* → A **MAC flooding / CAM overflow** attack has forced the switch into fail-open (hub-like) mode. Mitigate with **port security** (limit MACs per port), plus DHCP snooping and DAI.
- *You add a hub to extend a busy segment and performance tanks. Why?* → The hub creates a single shared collision domain; collisions and half-duplex operation choke throughput. Replace it with a switch.

---

## 🎓 Certification Notes

- **Security+:** Know the MAC flooding / CAM overflow attack, fail-open behavior, and **port security** as the countermeasure. Understand why a switched network is more secure than a hubbed one.
- **Network+:** Hub (L1) vs switch (L2) vs router (L3); collision vs broadcast domains; MAC learning and flooding; switching methods (store-and-forward vs cut-through).
- **CCNA:** MAC address table learning/aging, unknown-unicast flooding, forward/filter decisions, switching methods, and Layer 2 security (port security, DHCP snooping, DAI). Expect to read `show mac address-table` output.

> 🎯 **Exam:** "Switches break collision domains; routers break broadcast domains" and "unknown destination = flood" are near-guaranteed to appear.

---

## 🧠 Memory Trick

- **Hub = Dumb, Switch = Smart.** A **H**ub **H**ollers to everyone; a **S**witch **S**elects the right port.
- **"Learn Source, Look up Destination."** The switch learns from the *source* MAC and decides using the *destination* MAC.
- **Domains:** **S**witch → **S**plits collisions. **R**outer → **R**estricts broadcasts. (S before R, collision before broadcast.)
- **Flood rule:** *"Don't know? Send it everywhere (except the way it came)."*

---

## 📝 Summary

- A **hub** is a Layer 1 device with no intelligence; it broadcasts every signal to all ports → one collision domain, half-duplex, obsolete.
- A **switch** is a Layer 2 device; it forwards frames by MAC address using a **CAM table** → one collision domain *per port*, full-duplex, efficient.
- Switch logic: **learn** source MAC → **look up** destination MAC → **forward** if known, **flood** if unknown or broadcast → **age out** stale entries.
- **Switches break collision domains; routers (and VLANs) break broadcast domains.** A switch does *not* stop broadcasts.
- A switch forwards within one network (MAC/L2); a router forwards between networks (IP/L3). A **Layer 3 switch** adds limited routing but doesn't fully replace a router.
- **MAC flooding** overflows the finite CAM table, forcing a **fail-open** (hub-like) state so attackers can sniff. **Port security** is the fix.

---

## 🗺️ Learning Path

```mermaid
flowchart LR
    P1["OSI Model"] --> P2["MAC Addresses & Ethernet Frames"]
    P2 --> T["THIS TOPIC:<br/>Switching, Hubs,<br/>Collision vs Broadcast Domains"]
    T --> N1["VLANs"]
    T --> N2["Spanning Tree (STP)"]
    T --> N3["Routers & Layer 3 Switching"]
    T --> N4["Layer 2 Security<br/>(Port Security, DHCP Snooping)"]
```

---

## 📺 Video References & Resources

### Best Hindi Video
- **Title:** Lec-14: Switch, Hub & Bridge Explained — What's the difference?
- **Channel:** Gate Smashers
- **Link:** https://www.youtube.com/watch?v=vdtqEPKYB5M
- **Approx duration:** ~10 min
- **Why recommended:** Gate Smashers is a trusted Hindi channel for computer-networks fundamentals. This lecture clearly contrasts hub, switch, and bridge and the layers each works at — exactly this topic, in exam-friendly language.

### Best English Video
- **Title:** Hub vs Switch Explained Simply | Networking Basics for CCNA
- **Channel:** (CCNA-focused networking channel — from YouTube search results)
- **Link:** https://www.youtube.com/watch?v=S8fJ70FxIus
- **Approx duration:** ~8–12 min
- **Why recommended:** A concise, beginner-friendly hub-vs-switch walkthrough aimed at CCNA basics.
- **Search fallback (well-known teachers):** For deeper coverage from top channels, try [PowerCert Animated Videos / Practical Networking on YouTube](https://www.youtube.com/results?search_query=hub+vs+switch+MAC+address+table+CAM+table+explained) — search rather than a single verified link.

### Official Documentation & Deeper Reading
- **Cisco Press — The MAC Address Table (Ethernet Switching):** https://www.ciscopress.com/articles/article.asp?p=3089352&seqNum=6
- **Cisco / GeeksforGeeks — MAC Address Table on Cisco Switches:** https://www.geeksforgeeks.org/computer-networks/mac-address-table-on-a-cisco-switches/
- **CBT Nuggets — CAM Table Overflow Attack Explained:** https://www.cbtnuggets.com/blog/technology/networking/cam-table-overflow-attack-explained
- **Cloudflare Learning Center** and **Cisco documentation** for hubs, switches, and network segmentation.
- **Hands-on idea:** In **Cisco Packet Tracer**, build a 3-PC switch topology, ping between PCs, then run `show mac address-table` to watch entries appear and age out. Add a hub in a second topology and open **Wireshark** on a bystander PC to *see* that it receives traffic not addressed to it — the visual difference between flooding and switching.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** At which OSI layer does a switch operate?

- A. Layer 1 (Physical)
- B. Layer 2 (Data Link)
- C. Layer 3 (Network)
- D. Layer 4 (Transport)

<details><summary>Answer</summary>

**B.** A switch operates at Layer 2 (Data Link) and forwards frames using MAC addresses; a hub is the Layer 1 device.

</details>

**Q2.** What does CAM stand for in "CAM table"?

- A. Central Address Memory
- B. Content-Addressable Memory
- C. Connection Access Map
- D. Cached Address Mapping

<details><summary>Answer</summary>

**B.** CAM = Content-Addressable Memory, searched by content (the MAC address) rather than by memory location, making lookups extremely fast.

</details>

**Q3.** A hub is best described as which type of device?

- A. A Layer 2 forwarding device
- B. A Layer 3 routing device
- C. A Layer 1 electrical signal repeater
- D. A Layer 4 load balancer

<details><summary>Answer</summary>

**C.** A hub is a Layer 1 (Physical) device with no addressing intelligence; it simply repeats every incoming signal to all ports.

</details>

**Q4.** What is the typical CAM entry aging timeout on Cisco switches?

- A. 30 seconds
- B. 60 seconds
- C. About 5 minutes (300 seconds)
- D. 1 hour

<details><summary>Answer</summary>

**C.** CAM entries commonly age out after about 5 minutes (300 seconds) if the MAC isn't seen again.

</details>

**Q5.** Which field does a switch read to *learn* a MAC-to-port mapping?

- A. The destination MAC address
- B. The source MAC address
- C. The destination IP address
- D. The FCS

<details><summary>Answer</summary>

**B.** The switch learns from the source MAC of each incoming frame ("learn source, look up destination").

</details>

### 🟡 Medium

**Q6.** A switch receives a frame whose destination MAC is not in its CAM table. What does it do?

- A. Drops the frame
- B. Sends an ARP request
- C. Floods the frame out all ports except the incoming one
- D. Returns the frame to the sender

<details><summary>Answer</summary>

**C.** For an unknown unicast, the switch floods out all ports except the ingress port until it learns the destination's location.

</details>

**Q7.** Which statement correctly summarizes domain separation?

- A. Switches break broadcast domains; routers break collision domains
- B. Switches break collision domains; routers (and VLANs) break broadcast domains
- C. Both switches and hubs break broadcast domains
- D. Only hubs break collision domains

<details><summary>Answer</summary>

**B.** Switches split collision domains (one per port); routers and VLANs split broadcast domains.

</details>

**Q8.** How do the CAM table and the ARP table differ?

- A. They are the same table with different names
- B. CAM maps MAC→port on a switch; ARP maps IP→MAC on hosts/routers
- C. CAM maps IP→MAC; ARP maps MAC→port
- D. Both map IP→port on routers

<details><summary>Answer</summary>

**B.** The CAM table lives on the switch (MAC→port); the ARP table lives on hosts/routers (IP→MAC).

</details>

**Q9.** In store-and-forward switching, what is the key trade-off versus cut-through?

- A. Lower latency but forwards corrupt frames
- B. Higher latency but drops corrupt frames after checking the FCS
- C. It reads only the first 64 bytes
- D. It never checks integrity

<details><summary>Answer</summary>

**B.** Store-and-forward reads the entire frame and checks the FCS/CRC (higher latency) but drops corrupt frames; cut-through is faster but can forward corrupted frames.

</details>

**Q10.** Why do all ports on a single switch share one broadcast domain?

- A. Because a switch always drops unicast traffic
- B. Because a switch floods broadcast frames (FF:FF:FF:FF:FF:FF) to every port
- C. Because switches operate at Layer 3
- D. Because each port has its own collision domain

<details><summary>Answer</summary>

**B.** A switch does not stop broadcasts; it floods broadcast frames to every port, so all ports remain in one broadcast domain (only a router or VLAN contains it).

</details>

### 🔴 Difficult

**Q11.** A user reports another machine can suddenly see all LAN traffic. Which attack and fix best fit?

- A. ARP timeout; reboot the switch
- B. MAC flooding / CAM overflow forcing fail-open; mitigate with port security
- C. IP spoofing; enable NAT
- D. DNS poisoning; use DNSSEC

<details><summary>Answer</summary>

**B.** MAC flooding overflows the finite CAM table, forcing a fail-open (hub-like) state; port security (limiting MACs per port) is the primary countermeasure.

</details>

**Q12.** At cold start the CAM table is empty. PC-A (port 1) sends to PC-C. What happens first?

- A. The frame is dropped because PC-C is unknown
- B. The switch floods the frame to all other ports and learns PC-A→port 1
- C. The switch forwards only to port 3
- D. The switch broadcasts an ARP for PC-A

<details><summary>Answer</summary>

**B.** With PC-C unknown, the switch floods to the other ports while simultaneously learning PC-A→port 1 from the source MAC.

</details>

**Q13.** You add a hub to extend a busy segment and throughput drops sharply. Why?

- A. The hub creates one shared, half-duplex collision domain, so collisions and back-offs choke throughput
- B. The hub blocks all broadcasts, starving the segment
- C. The hub's CAM table overflowed
- D. The hub routes at Layer 3, adding latency

<details><summary>Answer</summary>

**A.** A hub puts everything in a single half-duplex collision domain; simultaneous transmissions collide and retransmit, crippling performance. Replace it with a switch.

</details>

**Q14.** Which scenario correctly requires a router rather than a switch?

- A. Forwarding frames between two PCs on the same LAN
- B. Learning MAC-to-port mappings dynamically
- C. Routing traffic between two different IP networks
- D. Eliminating collisions on a port

<details><summary>Answer</summary>

**C.** A switch forwards within one network using MAC (L2); routing between different IP networks requires a router (L3). A Layer 3 switch adds only limited routing.

</details>

**Q15.** After MAC flooding succeeds, which switch behavior lets the attacker sniff traffic?

- A. The switch begins encrypting all frames
- B. The switch enters fail-open and floods all traffic out all ports
- C. The switch disables all its ports
- D. The switch routes traffic to the attacker at Layer 3

<details><summary>Answer</summary>

**B.** Once the CAM table is full, the switch can no longer look up legitimate MACs and fails open, flooding all traffic out every port so any connected attacker can capture it.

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
