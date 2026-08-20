# Routing & Routers 🧭

> **In one line:** Routing is how a device decides which path a packet should take to reach a network it isn't directly connected to, and a **router** is the Layer 3 device that makes and executes that decision.
> **Where it fits:** Learn before → IP addressing, subnetting, the OSI/TCP-IP model, switches & LANs. Learn next → NAT, ACLs, VLAN inter-routing, firewalls, WAN technologies. Related → default gateway, ARP, DNS.

| For exams | Difficulty | Prerequisites |
|-----------|-----------|---------------|
| Security+, Network+, CCNA | Beginner/Intermediate | IP addressing & subnetting, OSI model, switching basics |

---

## 🧩 Why was this introduced?

A single switched network (one broadcast domain) works fine until you need two things: **scale** and **separation**. As you add hosts, a flat network floods with broadcasts and becomes fragile. And on the Internet, no single LAN could ever hold billions of devices.

The problem: **how does a packet get from one network to a completely different network that isn't locally attached?** A switch can only move frames *within* a network using MAC addresses. It has no idea what lives beyond its own segment.

Routing solves this. It lets us split the world into many separate logical networks (subnets, campuses, ISPs, entire countries) and still move data between them, choosing a sensible path along the way. Without routing, the Internet — a "network of networks" — literally couldn't exist.

---

## 📖 What is it?

Two definitions to anchor on (these are the facts we build on):

> **🔑 Routing** is the process of determining the best path to forward packets between networks that are **not locally attached**. It involves making decisions on how to forward packets toward their destination based on **routing tables** and **network topology**.

> **🔑 A router** is a **Layer 3 (Network Layer)** device that forwards data packets between different **logical networks**. It enables communication between two or more networks and determines the best path for data transmission based on the **destination IP address**.

And because routers talk to each other using rules:

> **🔑 A protocol** is a set of rules and procedures that define how data is transmitted and received across a network. It governs communication between devices, ensuring proper data exchange. Examples include TCP, UDP, HTTP, and ICMP.

So: **routing = the decision**, **router = the device that makes it**, **routing protocol = the language routers use to learn paths from each other.**

> 📝 **Note:** "Routing" (choosing the path) and "forwarding" (actually moving the packet out an interface) are related but distinct. We'll separate them clearly below.

---

## ⭐ Why is it important?

- **It's what makes internetworking possible.** Every time you reach a website, a server in the cloud, or a printer on another floor, packets crossed at least one router.
- **It defines your network's shape and security boundaries.** Routers are natural chokepoints, so they're where you enforce access control, NAT, and inspection.
- **It's core to every major cert.** Network+ and CCNA test routing tables, static vs dynamic, and the RIP/OSPF/BGP families heavily. Security+ expects you to understand routers as segmentation and control points.
- **Misconfigured routing = outages and breaches.** A wrong static route black-holes traffic; a hijacked BGP route can redirect an entire company's traffic to an attacker.

---

## ⚙️ How does it work?

At the highest level, a router repeats one loop for every packet:

1. **Receive** a packet on an interface.
2. **Read the destination IP** from the IP header.
3. **Look up** that destination in the **routing table**.
4. **Match** the destination against the routes, picking the **most specific** one (longest prefix match).
5. **Forward** the packet out the interface toward the **next hop** — or **drop** it if no route matches.
6. **Decrement TTL** and update the header, then repeat at the next router.

This continues **hop by hop**. No single router knows the whole path; each one only needs to know the *next* correct step. That's the elegance of routing — a global journey built from many small, local decisions.

> 🔑 **Key idea:** Routing is destination-based and hop-by-hop. Each router answers only one question — *"given this destination IP, where do I send it next?"*

### The routing table

The routing table is the router's map. Each entry (route) typically has:

| Field | Meaning |
|-------|---------|
| **Destination network / prefix** | The network being described, e.g. `192.168.10.0/24` |
| **Next hop** | The IP of the next router to hand the packet to |
| **Exit interface** | The local port the packet leaves through |
| **Metric** | "Cost" of the route within a protocol (lower = better) |
| **Administrative Distance (AD)** | Trust level of the *source* of the route when multiple protocols compete |

### Longest prefix match

When several routes could match a destination, the router picks the **most specific** one — the one with the longest matching subnet mask.

Example: a packet to `10.1.1.5` could match both `10.0.0.0/8` and `10.1.1.0/24`. The `/24` wins because it's more specific.

> 💡 **Tip:** "Longest prefix match" is a favourite exam trap. More specific route always beats a more general one, regardless of metric.

### Default gateway

> 🔑 **Default gateway** is the router address a host uses for **any destination outside its own subnet**. It's the host's "exit door." In the routing table this appears as the **default route** `0.0.0.0/0` — the least specific route, used only when nothing else matches.

Your laptop doesn't run routing protocols. It just knows: *"if the destination isn't on my local network, send it to my default gateway and let the router figure it out."*

---

## 🔬 Internal Working

Let's trace what actually happens on the wire, because this is where routing and switching meet.

**Same subnet (no routing needed):** Host A wants to reach Host B on the same subnet. A uses **ARP** to learn B's MAC, then sends the frame directly. A switch forwards it by MAC. No router involved.

**Different subnet (routing needed):**
1. Host A compares the destination IP to its own subnet mask and sees the destination is **remote**.
2. A doesn't ARP for the destination host — it **ARPs for the default gateway's IP** to learn the *router's* MAC.
3. A builds a frame: **destination MAC = router**, but **destination IP = the final server**. The IP header points at the end goal; the frame only points at the next hop.
4. The router receives the frame, strips the Layer 2 header, and reads the **destination IP**.
5. It does a routing-table lookup (longest prefix match), finds the exit interface and next hop.
6. It **rewrites the Layer 2 header** — new source MAC (itself) and new destination MAC (the next hop) — **decrements the TTL**, recomputes the header checksum, and forwards.
7. Every router along the path repeats step 4–6. The **IP addresses stay the same end to end; the MAC addresses change at every hop.**

> 🔑 **Key idea:** Layer 3 (IP) addresses are the *global* identity and don't change. Layer 2 (MAC) addresses are *local* and get rewritten at every router. This "IP constant, MAC changes per hop" behaviour is a classic interview and exam question.

**TTL (Time To Live):** each router decrements it by one. Hits zero → packet dropped and an ICMP "time exceeded" is sent back. This prevents packets from looping forever. (It's also exactly how `traceroute`/`tracert` works — it sends packets with increasing TTL to reveal each hop.)

### RIB vs FIB (how modern routers stay fast)

- **RIB (Routing Information Base)** — the full routing table in software, built from all sources (connected, static, dynamic). This is where route *decisions* are computed.
- **FIB (Forwarding Information Base)** — a stripped-down, hardware-optimized copy used to forward packets at line rate.

The **control plane** builds the RIB (running protocols, doing the thinking). The **data plane** uses the FIB to forward at speed. Separating "thinking" from "moving" is why a router can run complex protocols and still forward millions of packets per second.

---

## 🧱 Components

- **Interfaces / ports** — physical or logical connections to different networks; each usually sits in its own subnet.
- **Routing table (RIB)** — the map of known networks and how to reach them.
- **Forwarding table (FIB)** — the fast lookup structure used per-packet.
- **Control plane** — runs routing protocols, maintains the RIB, makes path decisions.
- **Data plane (forwarding plane)** — moves packets according to the FIB.
- **Routing protocols** — RIP, OSPF, BGP, etc.; how routers learn routes from neighbours.
- **Administrative Distance** — decides which protocol's route to trust when two protocols offer a route to the same network.
- **Metric** — decides the best route *within* a single protocol.

---

## 🏢 Real-World Example

Picture a mid-size company:

- **Floor networks** — `10.10.10.0/24` (Sales), `10.10.20.0/24` (Engineering), each its own subnet.
- A **core router** connects those internal subnets to each other and to the Internet edge.
- Employees' laptops all have a **default gateway** pointing at the router interface on their subnet.

When a Sales laptop opens the company wiki hosted on Engineering's subnet, its traffic goes to the Sales default gateway, the router consults its table, and forwards it to the Engineering subnet — **inter-subnet routing inside the building**.

When that same laptop opens `google.com`, the router has no specific route, so it uses its **default route (`0.0.0.0/0`)** toward the ISP. The ISP's routers then use **BGP** to reach Google's network across the Internet. Static routes might pin a couple of special paths; **OSPF** could run internally if the network is large enough to need automatic route learning.

---

## 🪜 Step-by-Step Workflow

End-to-end: laptop `10.10.10.5` reaching a web server `203.0.113.20` on the Internet.

1. Laptop compares `203.0.113.20` to its own subnet → it's remote.
2. Laptop ARPs for its **default gateway** (`10.10.10.1`) and gets the router's MAC.
3. Laptop sends the frame: **dst MAC = router**, **dst IP = 203.0.113.20**.
4. Router reads destination IP, does a **longest-prefix-match** lookup.
5. No specific route → matches the **default route `0.0.0.0/0`** → next hop = ISP router.
6. Router rewrites Layer 2 header, **decrements TTL**, forwards to the ISP.
7. ISP and Internet routers repeat the lookup-and-forward loop, guided by **BGP** between networks.
8. Packet arrives at the server's network; the final router delivers it to the server.
9. The reply travels back the same way, each router independently routing it toward `10.10.10.5`.

---

## 📊 Diagram

**Router forwarding decision (Layer 3 forwarding):**

```mermaid
flowchart TD
    A["Packet arrives on interface"] --> B["Read destination IP<br/>from IP header"]
    B --> C{"Longest-prefix match<br/>in routing table?"}
    C -- "No match" --> D{"Default route<br/>0.0.0.0/0 exists?"}
    D -- "No" --> E["Drop packet<br/>+ ICMP unreachable"]
    D -- "Yes" --> F["Use default route<br/>(next hop = gateway/ISP)"]
    C -- "Match found" --> G["Pick most specific route"]
    F --> H["Rewrite L2 header<br/>decrement TTL"]
    G --> H
    H --> I["Forward out exit interface<br/>to next hop"]
    I --> J["Next router repeats the loop"]
```

**Where routing sits (topology + Layer 3 forwarding path):**

```mermaid
flowchart LR
    subgraph LAN_A["Subnet 10.10.10.0/24 (Sales)"]
        PC["Laptop 10.10.10.5"]
        SW1["Switch (L2)"]
        PC --- SW1
    end
    subgraph CORE["Router (Layer 3)"]
        R["Routing table<br/>+ FIB"]
    end
    subgraph NET["Internet"]
        ISP["ISP router (BGP)"]
        SRV["Server 203.0.113.20"]
        ISP --- SRV
    end
    SW1 -->|"dst MAC = router<br/>dst IP = server"| R
    R -->|"longest-prefix / default route"| ISP
```

> 📝 **Note:** The switch forwards by **MAC within** a subnet; the router forwards by **IP between** subnets. That handoff is the whole point of this topic.

---

## 🔀 Comparison tables

### Router vs Switch (most confused pair)

| Aspect | Switch | Router |
|--------|--------|--------|
| OSI layer | Layer 2 (Data Link) | **Layer 3 (Network)** |
| Addresses used | MAC addresses | **IP addresses** |
| Scope | Moves frames **within** one network/VLAN | Moves packets **between** different networks |
| Table it uses | MAC address table | **Routing table** |
| Broadcast behaviour | Forwards broadcasts within the segment | **Blocks** broadcasts between networks (each interface = separate broadcast domain) |
| Typical decision | "Which port has this MAC?" | "Which next hop reaches this IP network?" |
| Rewrites headers? | No (forwards frame as-is) | Yes — rewrites L2 header, decrements TTL |

> ⚠️ **Warning:** A Layer 3 switch blurs this line (it can route too). But for exams, the clean rule holds: **switch = MAC/intra-network, router = IP/inter-network.**

### Static vs Dynamic routing

| Aspect | Static routing | Dynamic routing |
|--------|----------------|-----------------|
| How routes are created | **Manually** configured by an admin | Learned **automatically** via routing protocols |
| Adapts to failures | No — a broken path stays broken until fixed by hand | Yes — reroutes automatically (convergence) |
| Overhead (CPU/bandwidth) | Minimal — no protocol traffic | Higher — routers exchange updates |
| Scalability | Poor for large/changing networks | Scales to large, changing networks |
| Security | Simpler, predictable, nothing advertised | More attack surface (protocol updates can be spoofed) |
| Best for | Small, stable networks; stub links; a fixed default route | Large or frequently changing networks |

### RIP vs OSPF vs BGP (intro-level)

| Protocol | Type | Metric | Scope | AD (typical) | In one line |
|----------|------|--------|-------|-------------|-------------|
| **RIP** | Interior (IGP), distance-vector | **Hop count** (max **15**; 16 = unreachable) | Small networks | 120 | Oldest and simplest; counts routers between you and the destination |
| **OSPF** | Interior (IGP), link-state | **Cost** (based on bandwidth) | Enterprise LANs | 110 | Each router builds a full map and runs Dijkstra's shortest-path algorithm; fast convergence; scales via **areas** |
| **BGP** | Exterior (EGP), path-vector | Path attributes (AS-path, etc.) | **Between autonomous systems** — the Internet's routing protocol | 20 (eBGP) | How different networks (ISPs, big orgs) exchange reachability across the Internet |

> 🔑 **Key idea:** **IGP vs EGP** — RIP and OSPF route *inside* one organization (an autonomous system). **BGP** routes *between* organizations. Lower **Administrative Distance = more trusted**, so OSPF (110) beats RIP (120) when both offer the same route.

---

## 🔒 Security Perspective

Routers sit at network boundaries, which makes them both a control point and a target.

- **BGP hijacking / route leaks** — because BGP largely trusts what neighbours advertise, a malicious or misconfigured AS can announce routes it shouldn't, pulling in and redirecting traffic. Real Internet outages and interception incidents have happened this way. Mitigations: **route filtering**, **RPKI** (validating that an AS is authorized to originate a prefix), and prefix limits.
- **Spoofed routing updates** — an attacker injecting fake RIP/OSPF updates can black-hole or reroute traffic. Mitigation: **authenticate routing protocol adjacencies** (e.g., message authentication between OSPF neighbours) and use passive interfaces where no neighbours should exist.
- **Router as a chokepoint (good news)** — routers are where you apply **ACLs**, **NAT**, and segmentation between zones. A well-placed router limits blast radius when one segment is compromised.
- **Management-plane hardening** — secure admin access (SSH not Telnet), strong credentials, restrict who can reach the control plane, and keep firmware patched.
- **ICMP redirects & default-gateway trust** — a rogue device advertising itself as a gateway can perform man-in-the-middle attacks; disable unnecessary ICMP redirects and use first-hop security features on switches.

> ⚠️ **Warning:** Static routes are "secure" in that they advertise nothing, but a wrong static route silently drops traffic. Dynamic protocols are flexible but must be **authenticated** — an unauthenticated routing domain is trivial to poison.

---

## ✅ Advantages

- Connects **many separate networks** into one reachable whole (the Internet exists because of this).
- **Isolates broadcast domains**, keeping large networks stable and manageable.
- Provides **path selection and redundancy** — dynamic protocols reroute around failures automatically.
- Natural **security and policy enforcement point** (ACLs, NAT, segmentation).
- Scales from a home network to the global Internet with the same core idea.

## ⚠️ Limitations

- Adds **latency** at each hop (lookup + header rewrite).
- **Complexity** — dynamic protocols need design, tuning, and authentication to be safe.
- **Convergence time** — after a failure there's a brief window before all routers agree on new paths; routing loops or black holes can occur meanwhile.
- **Static routing doesn't self-heal**; **dynamic routing costs CPU/bandwidth** and adds attack surface.
- Misconfiguration has **wide blast radius** — one bad route can break or hijack large swaths of traffic.

---

## 🤯 Common Misconceptions

- **"Switches and routers are the same."** No — switches forward by **MAC within** a network; routers forward by **IP between** networks.
- **"The router changes the destination IP as it forwards."** No — the **IP stays the same end to end**; only the **MAC** (Layer 2) is rewritten at each hop. (NAT is the exception, and it's a separate feature.)
- **"The best route is always the one with the lowest metric."** Not across protocols — **Administrative Distance** decides which protocol to trust first; **metric** only breaks ties *within* the same protocol. And **longest prefix match** overrides both when routes differ in specificity.
- **"BGP finds the fastest path."** BGP picks paths by **policy and path attributes**, not raw speed. It's about reachability and business relationships between networks.
- **"Every device runs routing protocols."** No — your laptop just uses a **default gateway**. Only routers run RIP/OSPF/BGP.

---

## 🎤 Interview Questions

**Beginner**
1. *What's the difference between a router and a switch?* → Switch = Layer 2, forwards by MAC within a network; router = Layer 3, forwards by IP between networks.
2. *What is a default gateway?* → The router address a host sends to for any destination outside its own subnet; it's the default route `0.0.0.0/0`.
3. *Static vs dynamic routing?* → Static = manually set, no self-healing, low overhead; dynamic = learned via protocols, adapts to changes, more overhead.

**Intermediate**
4. *A packet matches both `10.0.0.0/8` and `10.1.1.0/24`. Which wins and why?* → The `/24` — **longest prefix match**, the most specific route wins.
5. *OSPF and RIP both have a route to the same network. Which does the router install?* → OSPF, because its **Administrative Distance (110) is lower/more trusted** than RIP's (120).
6. *What changes and what stays the same as a packet crosses multiple routers?* → **IP addresses stay the same**; **MAC addresses are rewritten** at each hop, and **TTL is decremented**.

**Scenario**
7. *Users can reach servers on their own subnet but nothing on the Internet. Where do you look first?* → Check the **default route / default gateway** — likely missing default route on the router or wrong gateway on the hosts.
8. *A company's traffic suddenly routes through an unexpected ISP for a few hours. What's a likely cause?* → A **BGP route hijack or leak** — someone advertised the company's prefixes; mitigate with filtering/RPKI.

---

## 🎓 Certification Notes

- **Network+**: Know routing table fields, **static vs dynamic**, **default gateway/default route**, longest prefix match, and the RIP/OSPF/BGP families at a conceptual level (IGP vs EGP, distance-vector vs link-state vs path-vector).
- **CCNA**: Deeper — configure static routes and OSPF, understand **Administrative Distance** values, metrics, RIP's **15-hop limit**, OSPF areas and cost, and the difference between the RIB and forwarding. Expect hands-on in **Packet Tracer**.
- **Security+**: Focus on the **router as a segmentation/control point**, routing-based attacks (**BGP hijacking**, spoofed updates), and hardening (authenticated adjacencies, ACLs, secure management).

> 🎯 **Exam:** Memorize the ordering — **AD picks the protocol, metric breaks ties within it, longest prefix match beats both.** And RIP max hop = **15**.

---

## 🧠 Memory Trick

- **Router vs switch:** a **R**outer **R**eaches **R**emote networks (IP); a **S**witch **S**tays on the **S**ame network (MAC).
- **AD order (most → least trusted):** **"Big Companies Order Roses"** → **B**GP (20) < **C**onnected/static (0–1) ... **O**SPF (110) < **R**IP (120). (Lower number = more trusted.)
- **RIP hop limit:** "RIP dies at **16**" — 15 is the max usable, 16 means unreachable.
- **Longest prefix wins:** "The **narrower** the road sign, the more you trust it."

---

## 📝 Summary

- **Routing** = choosing the best path to a network that isn't locally attached, based on **routing tables** and **topology**.
- **Router** = **Layer 3** device that forwards packets **between logical networks** by **destination IP**.
- Forwarding is **hop-by-hop**: **IP stays constant, MAC changes per hop, TTL decrements.**
- **Longest prefix match** picks the route; **Administrative Distance** picks the protocol; **metric** breaks ties within a protocol.
- **Default gateway** = the `0.0.0.0/0` exit for anything off-subnet.
- **Static** (manual, no self-heal) vs **dynamic** (protocol-learned, adaptive).
- **RIP** (hop count, max 15), **OSPF** (link-state, cost, IGP), **BGP** (path-vector, between autonomous systems — the Internet's protocol).
- Routers are prime **security control points** but also targets (**BGP hijacking**, spoofed updates) — authenticate and filter.

---

## 🗺️ Learning Path

```mermaid
flowchart LR
    A["IP addressing & subnetting"] --> B["OSI / TCP-IP model"]
    B --> C["Switching & LANs"]
    C --> D["Routing & Routers ⭐ (this topic)"]
    D --> E["NAT"]
    D --> F["ACLs & segmentation"]
    D --> G["VLAN inter-routing"]
    D --> H["WAN & Internet routing (BGP deep-dive)"]
```

---

## 📺 Video References & Resources

### Best Hindi Video
- **Title:** L45: Routing Information Protocol (RIP) — Protocol, Frame Format, Timers | DCN Lectures in Hindi
- **Channel:** Easy Engineering Classes (DCN lecture series)
- **Link:** https://www.youtube.com/watch?v=PQaetHWUdUE
- **Approx duration:** ~15 min
- **Why recommended:** Clear Hindi explanation of a core dynamic routing protocol (RIP) with frame format and timers — good for cementing the routing-protocol concept in your first language.
- **Broader Hindi search (fallback):** For a full router + routing-table + static/dynamic walkthrough in Hindi, search here: https://www.youtube.com/results?search_query=routing+aur+routers+routing+table+static+dynamic+Hindi+Gate+Smashers (reputable Hindi channels: Gate Smashers, Technical Sagar).

### Best English Video
- **Title:** Routing Protocols explained in simple terms | CCNA 200-301
- **Channel:** (CCNA-focused networking channel, from search results)
- **Link:** https://www.youtube.com/watch?v=O56ru9iaiZY
- **Approx duration:** ~12–15 min
- **Why recommended:** Beginner-friendly, exam-aligned intro to how routing protocols choose paths — maps directly to the RIP/OSPF/BGP intro here.
- **Also great:** "Top 5 Dynamic Routing Protocols You Must Know!" — https://www.youtube.com/watch?v=f8NhqkPBaTk (~10 min) covers RIP, OSPF and more with clear comparisons. And **Practical Networking's** channel (https://www.youtube.com/@PracticalNetworking) has an excellent free routing/ARP/networking-fundamentals series.

### Official Documentation & Deeper Reading
- **Cisco — Dynamic Routing Protocols (OSPF, EIGRP, RIPv2, IS-IS, BGP):** https://community.cisco.com/t5/networking-knowledge-base/dynamic-routing-protocols-ospf-eigrp-ripv2-is-is-bgp/ta-p/4511577
- **Cisco — OSPF Configuration Guide:** https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_ospf/configuration/xe-16/iro-xe-16-book/iro-cfg.html
- **Routing table explained (components, examples, Cisco commands):** https://blog.cloudmylab.com/what-is-a-routing-table
- **Static vs dynamic routing (TechTarget):** https://www.techtarget.com/searchnetworking/answer/Static-and-dynamic-routing
- **Hands-on idea:** In **Cisco Packet Tracer**, build two subnets joined by one router. Configure the hosts' default gateways, ping across, then run `tracert` to watch the hop. Add a second router and configure a **static route**, then swap it for **OSPF** and watch the routing table populate automatically. Use **Wireshark** on a capture to confirm the **destination MAC changes but the destination IP stays constant** across a routed hop.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** At which OSI layer does a router operate?

- A. Layer 2 (Data Link)
- B. Layer 3 (Network)
- C. Layer 4 (Transport)
- D. Layer 1 (Physical)

<details><summary>Answer</summary>

**B.** A router is a Layer 3 (Network layer) device that forwards packets between logical networks by destination IP.

</details>

**Q2.** What is the default route written as in a routing table?

- A. 255.255.255.255/32
- B. 127.0.0.1/8
- C. 0.0.0.0/0
- D. 192.168.0.0/16

<details><summary>Answer</summary>

**C.** The default route is 0.0.0.0/0, the least specific route used when nothing else matches.

</details>

**Q3.** What is RIP's maximum usable hop count?

- A. 16
- B. 15
- C. 32
- D. 255

<details><summary>Answer</summary>

**B.** RIP's max usable hop count is 15; 16 means unreachable.

</details>

**Q4.** What does a default gateway do for a host?

- A. Resolves domain names to IPs
- B. It's the router address a host uses for any destination outside its own subnet
- C. Assigns IP addresses via DHCP
- D. Stores the ARP cache

<details><summary>Answer</summary>

**B.** The default gateway is the host's exit door for any off-subnet destination.

</details>

**Q5.** Which routing protocol is used between autonomous systems (the Internet's routing protocol)?

- A. RIP
- B. OSPF
- C. BGP
- D. ICMP

<details><summary>Answer</summary>

**C.** BGP is the exterior (EGP) path-vector protocol that routes between autonomous systems.

</details>

### 🟡 Medium

**Q6.** As a packet crosses multiple routers, what stays the same and what changes?

- A. Both IP and MAC change at each hop
- B. IP addresses stay the same end to end; MAC addresses are rewritten at each hop and TTL is decremented
- C. IP changes each hop; MAC stays the same
- D. Neither changes

<details><summary>Answer</summary>

**B.** The Layer 3 IP is the global identity and stays constant (barring NAT); the Layer 2 MAC is rewritten per hop and TTL is decremented.

</details>

**Q7.** A packet to 10.1.1.5 could match both 10.0.0.0/8 and 10.1.1.0/24. Which wins and why?

- A. 10.0.0.0/8, because it's listed first
- B. 10.1.1.0/24, because of longest prefix match (most specific route wins)
- C. Whichever has the lower metric
- D. Neither; the packet is dropped

<details><summary>Answer</summary>

**B.** Longest prefix match selects the most specific route, so /24 beats /8 regardless of metric.

</details>

**Q8.** OSPF and RIP both offer a route to the same network. Which does the router install and why?

- A. RIP, because it uses hop count
- B. OSPF, because its Administrative Distance (110) is lower/more trusted than RIP's (120)
- C. Whichever arrives first
- D. Both, load-balanced

<details><summary>Answer</summary>

**B.** Lower Administrative Distance is more trusted; OSPF (110) beats RIP (120).

</details>

**Q9.** What is the difference between the RIB and the FIB?

- A. They are the same table
- B. The RIB is the full software routing table where decisions are computed; the FIB is a hardware-optimized copy used to forward at line rate
- C. The FIB runs routing protocols; the RIB forwards packets
- D. The RIB is for IPv4, the FIB for IPv6

<details><summary>Answer</summary>

**B.** The control plane builds the RIB (decisions); the data plane uses the FIB (fast forwarding).

</details>

**Q10.** What is the key difference between static and dynamic routing regarding failures?

- A. Static routing reroutes automatically; dynamic does not
- B. Static routes don't self-heal (a broken path stays broken until fixed by hand); dynamic routing reroutes automatically via convergence
- C. Both self-heal equally
- D. Neither adapts to failures

<details><summary>Answer</summary>

**B.** Static routing has no self-healing; dynamic routing converges and reroutes around failures automatically.

</details>

### 🔴 Difficult

**Q11.** A host on a different subnet is the destination. Which MAC and IP does the sending host put in the frame it builds?

- A. Destination MAC = final server, destination IP = router
- B. Destination MAC = router (gateway), destination IP = the final server
- C. Both MAC and IP = the router
- D. Both MAC and IP = the final server

<details><summary>Answer</summary>

**B.** The host ARPs for the gateway, so the frame's destination MAC is the router while the IP header points at the final server.

</details>

**Q12.** Users can reach servers on their own subnet but nothing on the Internet. Where do you look first?

- A. The ARP cache timeout
- B. The default route / default gateway — likely a missing default route on the router or a wrong gateway on the hosts
- C. The DNS TTL
- D. The switch MAC table

<details><summary>Answer</summary>

**B.** Local reachability with no Internet points to a missing default route or wrong host gateway.

</details>

**Q13.** A company's traffic suddenly routes through an unexpected ISP for a few hours. What is a likely cause and mitigation?

- A. ARP poisoning; fix with DAI
- B. A BGP route hijack or leak — someone advertised the company's prefixes; mitigate with route filtering and RPKI
- C. DHCP starvation; fix with DHCP snooping
- D. An OSPF area miscount; fix with a new area

<details><summary>Answer</summary>

**B.** Unexpected external rerouting is a BGP hijack/leak; filtering and RPKI (validating prefix origination) mitigate it.

</details>

**Q14.** Three routes to the same destination come from different sources with different specificity and metrics. What is the correct order of tiebreakers?

- A. Metric first, then AD, then prefix length
- B. Longest prefix match beats both; among equal specificity, Administrative Distance picks the protocol; metric breaks ties within a protocol
- C. AD always wins regardless of specificity
- D. Metric always wins regardless of specificity

<details><summary>Answer</summary>

**B.** Longest prefix match is decided first; then AD selects the trusted protocol; metric only breaks ties within the same protocol.

</details>

**Q15.** In a routed network, why does using unauthenticated dynamic routing protocols create a security risk that static routing avoids?

- A. Static routes advertise more information
- B. An attacker can inject spoofed RIP/OSPF updates to black-hole or reroute traffic; static routes advertise nothing, so they can't be poisoned this way (but a wrong static route silently drops traffic)
- C. Dynamic routing encrypts nothing by design and cannot be secured
- D. Static routing is always faster to converge

<details><summary>Answer</summary>

**B.** Unauthenticated dynamic updates can be spoofed to poison routing; static routes advertise nothing (though a wrong one silently black-holes traffic). Authenticate adjacencies to secure dynamic routing.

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
