# VLANs & Access vs Trunk Ports 🧬

> **In one line:** A VLAN is a *virtual* LAN that carves one physical switch into several logically separate networks, and switch ports run in one of two modes — **access** (one VLAN, untagged, for end devices) or **trunk** (many VLANs, 802.1Q-tagged, between switches).
> **Where it fits:** Learn before → OSI & TCP/IP models, Ethernet & switching (Layer 2), MAC addresses & broadcast domains. Learn next → Inter-VLAN routing, subnetting, spanning tree. Related → Broadcast domains, 802.1Q, native VLAN, VLAN hopping.

| For exams | Difficulty | Prerequisites |
|-----------|-----------|---------------|
| Security+, Network+, CCNA | Beginner/Intermediate | Ethernet frames, MAC addressing, switches, broadcast domains |

---

## 1. Why was this introduced? 🤔

Imagine a company with one big switch and a hundred devices plugged into it. Every device sits in the same broadcast domain, so any broadcast — an ARP request, a DHCP discover — is flooded to all hundred ports. That's noisy, slow, and insecure: HR laptops, guest phones, and the finance server all share the same flat segment, and anyone can sniff or reach anyone.

The old fix was to buy a separate physical switch for each group. That's expensive, wasteful, and rigid. Move an employee to another floor and you'd have to re-cable them into the "right" switch.

VLANs solve this in software. One physical switch can host many logical networks, and you decide *by port assignment* which VLAN a device belongs to — regardless of where it physically plugs in.

> 🔑 **Key idea:** A VLAN improves **security** by isolating sensitive data and devices, improves **scalability** by grouping devices logically regardless of physical location, and improves **traffic management** by reducing broadcast traffic to a specific VLAN.

---

## 2. What is it? 📘

A **VLAN (Virtual Local Area Network)** is a logical grouping of devices into the same broadcast domain, defined on switches rather than by physical wiring. You configure a VLAN by assigning it a **name or number (VLAN ID)** and then associating specific switch **ports** with it.

Each VLAN is its own broadcast domain. Devices in one VLAN can talk to each other directly at Layer 2, but **devices in different VLANs cannot communicate directly** — that isolation is the whole point.

Two things then matter about how a port behaves:

- An **access port** belongs to and carries traffic for exactly **one VLAN**.
- A **trunk port** carries traffic for **multiple VLANs** at once over a single link.

> 📝 **Note:** To let VLANs talk to each other, you need a **Layer 3 switch or a router** to perform **inter-VLAN routing**. Without that, VLANs stay fully separated.

---

## 3. Why is it important? ⭐

- **Broadcast control.** Splitting one large domain into several small ones means broadcasts stay local. Less flooding, better performance.
- **Security segmentation.** Finance, guest Wi-Fi, IoT cameras, and servers each get their own VLAN. Compromise a guest device and the attacker still can't reach the finance VLAN without crossing a router (where you can filter).
- **Flexibility.** Group people by role or function, not by which closet their cable lands in. Reassigning a port to a different VLAN is a config change, not a re-cabling job.
- **Foundation for real designs.** Trunking, inter-VLAN routing, voice VLANs, and spanning tree all build on VLAN basics. You can't design a modern LAN without them.

---

## 4. How does it work? 🔧

1. **Create VLANs on the switch** — give each a number and (optionally) a name, e.g. VLAN 10 = "Staff", VLAN 20 = "Guest".
2. **Assign access ports** — the port a PC or printer plugs into is set to *access* mode and put in a single VLAN. The device has no idea a VLAN exists; it sends and receives plain, untagged Ethernet frames.
3. **Configure trunks between switches** — the link joining two switches (or a switch to a router) is set to *trunk* mode so it can carry frames from many VLANs at once.
4. **Tagging on the trunk** — because one wire now carries several VLANs, the switch adds a **802.1Q tag** to each frame so the far end knows which VLAN it belongs to.
5. **Untag on the way out** — when a tagged frame reaches the destination switch, it strips the tag and delivers a normal untagged frame out the correct access port to the end device.

> 💡 **Tip:** Remember the rhythm — **tag going onto a trunk, strip coming off to an access port.** End devices should never see a VLAN tag.

---

## 5. Internal Working — 802.1Q tagging & the native VLAN 🧩

VLAN tagging on trunks uses the **IEEE 802.1Q** standard. When a frame leaves a trunk port, the switch inserts a 4-byte **802.1Q tag** into the Ethernet frame, right after the source MAC address and before the EtherType field.

That tag carries the important piece — the **VLAN ID (VID)**, a 12-bit field. Twelve bits gives **4094 usable VLANs** (IDs 1–4094; 0 and 4095 are reserved). This is why a trunk can theoretically carry VLANs ranging from **1 up to 4094**.

**Access ports send and receive untagged frames.** The switch removes any VLAN tag before forwarding a frame to an access-connected device, which is why that device is completely unaware of VLANs.

**Trunk ports carry both tagged and untagged traffic.** Tagged frames belong to specific VLANs. But a trunk also supports one special **untagged** VLAN — the **native VLAN**.

- The **native VLAN** is the one VLAN whose frames cross the trunk **without** an 802.1Q tag.
- By default this is VLAN 1, and both ends of a trunk must agree on the same native VLAN.
- If a frame arrives on a trunk with no tag, the switch assumes it belongs to the native VLAN.

> ⚠️ **Warning:** A **native VLAN mismatch** (each switch expecting a different native VLAN) merges two VLANs' untagged traffic — a correctness bug and a security hole. See the Security section.

**Frame flow on a trunk (simplified):**

```
End device → [untagged frame] → access port (SW-A)
   SW-A tags it → [ 802.1Q VID=10 ] → trunk → SW-B
   SW-B reads VID=10 → strips tag → [untagged frame] → access port → end device
```

---

## 6. Components 🧱

- **VLAN ID (number/name):** The identifier assigned to a VLAN on the switch; ports are associated with it.
- **Access port:** A switch port in one VLAN, connected to an end device, carrying untagged frames.
- **Trunk port:** A switch port carrying many VLANs' frames simultaneously between switches/routers.
- **802.1Q tag:** The 4-byte field added to frames on a trunk that records the VLAN ID.
- **Native VLAN:** The single VLAN whose frames traverse a trunk untagged (default VLAN 1).
- **Broadcast domain:** The scope a broadcast reaches — one per VLAN.
- **Inter-VLAN routing device:** A Layer 3 switch or router that lets separate VLANs communicate.

---

## 7. Real-World Example 🏢

A small office has one 24-port switch and a second switch upstairs, joined by a single cable.

- **VLAN 10 = Staff**, **VLAN 20 = Guest**, **VLAN 30 = Cameras**.
- Each employee laptop plugs into an **access port** in VLAN 10. Each guest jack is an access port in VLAN 20. Cameras sit on access ports in VLAN 30.
- The cable joining the two switches is a **trunk**, carrying VLANs 10, 20, and 30 with 802.1Q tags so upstairs staff and downstairs staff share VLAN 10 seamlessly.
- Guests can reach the Internet but **can't** reach staff machines — different VLAN, no Layer 2 path. A router with filtering handles any allowed crossing.

Result: one broadcast storm on the camera VLAN never touches staff, and a compromised guest laptop is boxed in.

---

## 8. Step-by-Step Workflow 🪜

1. Define VLANs 10/20/30 on both switches with matching IDs.
2. Set each end-device port to **access** mode and assign its VLAN.
3. Set the inter-switch link to **trunk** mode and allow VLANs 10/20/30.
4. Confirm both trunk ends use the **same native VLAN**.
5. A Staff PC sends a frame → its access port hands it to the switch untagged.
6. To reach an upstairs Staff PC, the switch **tags** it VLAN 10 and sends it over the trunk.
7. The upstairs switch reads the tag, **strips** it, and forwards untagged out the destination access port.
8. For Staff→Guest traffic, the frame must go to the **router / Layer 3 switch** for inter-VLAN routing (and any ACL check).

---

## 9. Diagram 🗺️

VLAN topology — access ports to devices, a trunk between switches:

```mermaid
graph LR
    PC1["PC — VLAN 10 (Staff)"] -->|access, untagged| SWA["Switch A"]
    PC2["PC — VLAN 20 (Guest)"] -->|access, untagged| SWA
    SWA ===|"Trunk: VLAN 10 & 20 tagged (802.1Q)"| SWB["Switch B"]
    SWB -->|access, untagged| PC3["PC — VLAN 10 (Staff)"]
    SWB -->|access, untagged| PC4["PC — VLAN 20 (Guest)"]
    SWB -.->|inter-VLAN routing| R["Router / L3 switch"]
```

*Access ports carry one untagged VLAN to end devices; the trunk carries many tagged VLANs between switches. Crossing VLANs needs the router.*

Frame journey across a trunk:

```mermaid
sequenceDiagram
    participant D1 as Staff PC (VLAN 10)
    participant A as Switch A
    participant B as Switch B
    participant D2 as Staff PC (VLAN 10)
    D1->>A: Untagged frame (access port)
    A->>B: 802.1Q-tagged frame VID=10 (trunk)
    B->>D2: Untagged frame (access port)
```

---

## 10. Comparison table — Access Port vs Trunk Port ⚖️

| Aspect | Access Port | Trunk Port |
|--------|-------------|------------|
| VLANs carried | Exactly **one** VLAN | **Many** VLANs (1–4094) |
| Tagging | Untagged — switch strips the tag before delivery | Tagged with **802.1Q**; native VLAN stays untagged |
| Typical use | Connects **end devices** (PC, printer, phone, camera) | Connects **switches to switches or routers** |
| Device awareness | Device is **unaware** of any VLAN | The far switch/router reads VLAN tags |
| Native VLAN | Not applicable (single VLAN, always untagged) | Has one **native VLAN** carried untagged |
| Inter-VLAN traffic | None directly — needs routing to reach another VLAN | Transports many VLANs, but still needs L3 for VLAN-to-VLAN |
| Practical effect | Isolates that device to its VLAN's broadcast domain | Lets VLAN info travel across the network between devices |

> 🎯 **Exam:** "Access = one VLAN, untagged, for hosts. Trunk = many VLANs, 802.1Q-tagged, between switches, plus one untagged native VLAN." Memorize that sentence.

---

## 11. Security Perspective 🛡️

VLANs are a **segmentation** control: they shrink broadcast domains and keep sensitive devices apart. But segmentation only helps if the trunking is configured correctly — that's where **VLAN hopping** comes in.

**VLAN hopping** is an attack where traffic from one VLAN illegitimately reaches another VLAN, defeating the isolation. Two common techniques:

- **Switch spoofing.** An attacker's port negotiates a trunk (e.g. via automatic trunking / DTP). Once it's a trunk, the attacker receives frames for *all* VLANs. **Defense:** disable automatic trunk negotiation and set host-facing ports statically to access mode.
- **Double tagging.** The attacker crafts a frame with **two** 802.1Q tags. The first switch strips the outer tag (matching the **native VLAN**) and forwards the still-tagged inner frame over the trunk into the victim VLAN. This is exactly why a **native VLAN mismatch** or using a populated native VLAN is dangerous.

**Best practices:**
- Set unused and host ports to **access** mode; never leave them auto-negotiating trunks.
- Change the **native VLAN** to an unused, dedicated VLAN and don't put user devices on it.
- Explicitly prune (allow only needed VLANs) on trunks.
- Shut down unused ports and put them in a "black-hole" VLAN.
- Use a router/L3 switch with ACLs to control any allowed inter-VLAN traffic.

> ⚠️ **Warning:** A VLAN is a *logical* barrier, not a firewall. Treat cross-VLAN access as something you explicitly permit and filter, never as free open routing.

---

## 12. Advantages ✅

- **Performance:** Limits broadcasts to a single VLAN, reducing unnecessary traffic and improving efficiency.
- **Security:** Devices in different VLANs can't communicate directly, isolating sensitive data.
- **Organization:** Logically structures the network into manageable segments.
- **Flexibility:** Group devices by role regardless of physical location.
- **Scalability:** One physical switch fabric serves many logical networks.

## 13. Limitations ⚠️

- No inter-VLAN communication without a **Layer 3 device** — that's extra cost and config.
- Misconfiguration (native VLAN mismatch, accidental trunks) creates real security holes.
- VLAN ID space caps at **4094**; large environments need extensions like VXLAN.
- Broadcasts still exist *within* each VLAN — VLANs shrink domains, they don't remove broadcasts.
- Purely logical isolation; without ACLs/firewalls, a router between VLANs can undo the separation.

---

## 14. Common Misconceptions ❌

- **"Devices know which VLAN they're in."** No. Access-port devices see only untagged frames and are unaware of VLANs entirely.
- **"VLANs can talk to each other by default."** No. Different VLANs need a router or Layer 3 switch to communicate.
- **"A trunk carries only tagged frames."** No. A trunk carries tagged VLANs *and* one untagged **native VLAN**.
- **"VLANs are a firewall."** No. They segment Layer 2; they don't inspect or filter traffic on their own.
- **"More VLANs = no broadcasts."** No. Each VLAN is still its own broadcast domain with its own broadcasts.

---

## 15. Interview Questions 🎤

**Beginner**
- *What is a VLAN and why use one?* A logical broadcast domain on a switch; used for segmentation, security isolation, and broadcast reduction.
- *Access vs trunk port?* Access carries one untagged VLAN to a host; trunk carries many 802.1Q-tagged VLANs between switches.

**Intermediate**
- *What is the native VLAN?* The single VLAN whose frames cross a trunk untagged (default VLAN 1); both trunk ends must match.
- *How do two VLANs communicate?* Through a router or Layer 3 switch performing inter-VLAN routing — not directly at Layer 2.
- *What does the 802.1Q tag contain and how big is the VLAN ID?* A 4-byte tag with a 12-bit VLAN ID, giving VLANs 1–4094.

**Scenario**
- *Guests on VLAN 20 can suddenly reach the Staff VLAN 10 server. What do you check?* Look for an unexpected trunk (switch spoofing), a native VLAN mismatch enabling double tagging, and any router/ACL that's routing between the two VLANs.

---

## 16. Certification Notes 🎓

- **Security+:** VLANs as network segmentation; **VLAN hopping** (switch spoofing, double tagging) and defenses (disable auto-trunk, dedicated unused native VLAN).
- **Network+:** Access vs trunk ports, **802.1Q** tagging, native VLAN, default VLAN 1, VLAN range 1–4094, need for inter-VLAN routing.
- **CCNA:** Configuring VLANs, access/trunk modes, trunk allowed-VLAN lists, native VLAN, and inter-VLAN routing (router-on-a-stick / L3 switch SVIs).

---

## 17. Memory Trick 🧠

**"A-1, T-many."** **A**ccess = **1** VLAN, untagged, for a host. **T**runk = **many** VLANs, tagged with **802.1Q**, plus one un-tagged **native** VLAN between switches.

For tagging direction: **"Tag ON to the trunk, strip OFF to the host."**

---

## 18. Summary 📌

- A **VLAN** is a logical broadcast domain configured on switches by assigning a VLAN ID and mapping ports to it.
- VLANs give **security isolation**, **broadcast reduction**, and **logical grouping** independent of physical location.
- Different VLANs can't talk directly — they need a **Layer 3 switch or router** for inter-VLAN routing.
- **Access port** = one VLAN, **untagged**, for end devices (device is VLAN-unaware).
- **Trunk port** = many VLANs (1–4094), **802.1Q-tagged**, between switches; supports one **untagged native VLAN**.
- **VLAN hopping** (switch spoofing, double tagging) breaks isolation — defend with static access ports, no auto-trunking, and a dedicated unused native VLAN.

---

## 19. Learning Path 🛤️

```mermaid
graph LR
    P["Prereqs: Ethernet frames, MAC, switches, broadcast domains"] --> T["THIS TOPIC: VLANs + Access vs Trunk ports"]
    T --> N1["802.1Q & trunking deep dive"]
    T --> N2["Inter-VLAN routing (router-on-a-stick / L3 SVI)"]
    T --> N3["Subnetting (one subnet per VLAN)"]
    T --> N4["Spanning Tree Protocol"]
```

---

## 📺 Video References & Resources

### Best Hindi Video
- **Title:** What is VLAN in Hindi | Virtual LAN in Hindi | CCNA 200-301 Video 31
- **Channel:** (found via YouTube search — CCNA 200-301 Hindi series)
- **Link:** https://www.youtube.com/watch?v=KKyVONeu8z0
- **Approx duration:** ~15 min
- **Why recommended:** Explains VLAN concepts and access/trunk port basics in clear Hindi, framed around the CCNA 200-301 syllabus — good for exam prep.
- **Also (Gate Smashers, Hindi):** "Virtual LAN's | Computer Networks Lectures in Hindi" — https://www.youtube.com/watch?v=P3q7NFaoBvQ — same style as their popular networking lectures if you want the theory foundation.

### Best English Video
- **Title:** Overview of VLANs (Trunk Ports, Access Ports, Hybrid Ports) 802.1Q
- **Channel:** (found via YouTube search)
- **Link:** https://www.youtube.com/watch?v=2QOFNTF4nyU
- **Approx duration:** ~15 min
- **Why recommended:** Directly covers access vs trunk ports and 802.1Q tagging — exactly this topic — with clear diagrams.
- **Also (search fallback):** For animated/beginner takes from well-known teachers, search PowerCert / Practical Networking / Professor Messer: https://www.youtube.com/results?search_query=VLAN+access+trunk+802.1Q+PowerCert+Practical+Networking

### Official Documentation & Deeper Reading
- **Cisco Meraki** — "Fundamentals of 802.1Q VLAN Tagging": https://documentation.meraki.com/General_Administration/Tools_and_Troubleshooting/Fundamentals_of_802.1Q_VLAN_Tagging
- **NetworkLessons** — "802.1Q Encapsulation Explained": https://networklessons.com/switching/802-1q-encapsulation-explained
- **Cisco Press** — "VLAN Routing with Router 802.1Q Trunks": https://www.ciscopress.com/articles/article.asp?p=2990405&seqNum=2
- **Hands-on idea:** In **Cisco Packet Tracer**, build two switches + a few PCs, create VLAN 10/20, set host ports to access, set the inter-switch link to trunk, then use **Wireshark**/simulation mode to watch the 802.1Q tag appear only on the trunk.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What does VLAN stand for?

- A. Virtual Local Area Network
- B. Variable Link Access Node
- C. Verified LAN
- D. Virtual Layer Access Network

<details><summary>Answer</summary>

**A.** VLAN = Virtual Local Area Network, a logical grouping of devices into one broadcast domain defined on switches.

</details>

**Q2.** How many VLANs can an access port carry?

- A. Many, up to 4094
- B. Exactly one
- C. Two
- D. None

<details><summary>Answer</summary>

**B.** An access port belongs to and carries traffic for exactly one VLAN, sending untagged frames.

</details>

**Q3.** Which standard is used to tag frames on a trunk?

- A. IEEE 802.11
- B. IEEE 802.3
- C. IEEE 802.1Q
- D. IEEE 802.1X

<details><summary>Answer</summary>

**C.** VLAN tagging on trunks uses the IEEE 802.1Q standard, inserting a 4-byte tag.

</details>

**Q4.** What is the usable VLAN ID range?

- A. 0–4095
- B. 1–4094
- C. 1–1024
- D. 0–65535

<details><summary>Answer</summary>

**B.** The 12-bit VLAN ID field gives usable IDs 1–4094 (0 and 4095 are reserved).

</details>

**Q5.** What is the default native VLAN on a trunk?

- A. VLAN 0
- B. VLAN 1
- C. VLAN 10
- D. VLAN 4094

<details><summary>Answer</summary>

**B.** By default the native VLAN is VLAN 1, and both trunk ends must agree on it.

</details>

### 🟡 Medium

**Q6.** How do devices in two different VLANs communicate?

- A. Directly at Layer 2 over any switch
- B. Through a router or Layer 3 switch performing inter-VLAN routing
- C. By sharing a native VLAN
- D. They cannot communicate under any circumstance

<details><summary>Answer</summary>

**B.** Different VLANs are isolated at Layer 2; a router or Layer 3 switch is required for inter-VLAN routing.

</details>

**Q7.** What happens to a frame's 802.1Q tag when it leaves a trunk toward an access-connected end device?

- A. It is left in place
- B. A second tag is added
- C. The switch strips the tag so the device receives an untagged frame
- D. The device reads and stores the tag

<details><summary>Answer</summary>

**C.** The switch removes the tag before delivering to an access device, which is why end devices are unaware of VLANs ("tag on to the trunk, strip off to the host").

</details>

**Q8.** What distinguishes the native VLAN on a trunk?

- A. It is the only VLAN whose frames cross the trunk untagged
- B. It carries the most traffic
- C. It cannot carry broadcasts
- D. It is always VLAN 4094

<details><summary>Answer</summary>

**A.** The native VLAN's frames traverse the trunk without an 802.1Q tag; untagged frames arriving on a trunk are assumed to belong to it.

</details>

**Q9.** Where in the Ethernet frame is the 802.1Q tag inserted, and how big is it?

- A. Before the destination MAC; 2 bytes
- B. After the source MAC, before the EtherType; 4 bytes
- C. At the end, in the FCS; 4 bytes
- D. In the payload; 12 bytes

<details><summary>Answer</summary>

**B.** The 4-byte 802.1Q tag is inserted right after the source MAC and before the EtherType field.

</details>

**Q10.** Which statement about broadcasts and VLANs is correct?

- A. VLANs eliminate all broadcasts
- B. Each VLAN is its own broadcast domain, so broadcasts still occur within each VLAN
- C. Broadcasts cross VLANs freely
- D. Only trunk ports produce broadcasts

<details><summary>Answer</summary>

**B.** VLANs shrink broadcast domains (one per VLAN) but broadcasts still exist within each VLAN — they don't remove them.

</details>

### 🔴 Difficult

**Q11.** In a double-tagging VLAN-hopping attack, why does a native VLAN mismatch (or populated native VLAN) matter?

- A. The switch encrypts the inner tag
- B. The first switch strips the outer tag matching the native VLAN and forwards the still-tagged inner frame into the victim VLAN
- C. The router blocks the second tag
- D. The frame is dropped for having two tags

<details><summary>Answer</summary>

**B.** The attacker's outer tag matches the native VLAN; the first switch strips it and forwards the inner-tagged frame across the trunk into the victim VLAN — hence use a dedicated unused native VLAN.

</details>

**Q12.** An attacker's host port negotiates a trunk and starts receiving frames for all VLANs. Which attack is this and what is the defense?

- A. Double tagging; enable DTP
- B. Switch spoofing; disable automatic trunk negotiation and set host ports statically to access mode
- C. MAC flooding; enable STP
- D. ARP spoofing; use DHCP snooping

<details><summary>Answer</summary>

**B.** This is switch spoofing (often via automatic trunking/DTP); defend by disabling auto-trunk negotiation and hard-setting host ports to access mode.

</details>

**Q13.** Guests on VLAN 20 can suddenly reach the Staff VLAN 10 server. What should you check first?

- A. Only the DHCP scope
- B. An unexpected trunk (switch spoofing), a native VLAN mismatch enabling double tagging, and any router/ACL routing between the VLANs
- C. The FCS on each frame
- D. The MTU size on the trunk

<details><summary>Answer</summary>

**B.** Cross-VLAN reachability points to an unexpected trunk, native VLAN mismatch, or a router/ACL that is routing between the VLANs.

</details>

**Q14.** A frame travels from a Staff PC on Switch A to a Staff PC on Switch B (same VLAN 10). What is the correct sequence?

- A. Tagged at the PC, untagged on the trunk, tagged at delivery
- B. Untagged from the access port, tagged VID=10 on the trunk, untagged out the destination access port
- C. Tagged the entire path including to both PCs
- D. Routed by a Layer 3 device because it crosses switches

<details><summary>Answer</summary>

**B.** The access port hands an untagged frame to Switch A, which tags it VID=10 over the trunk; Switch B strips the tag and delivers untagged — no routing needed since it's the same VLAN.

</details>

**Q15.** Why is calling a VLAN "a firewall" a misconception, and what is the practical implication?

- A. VLANs inspect packets, so they are firewalls
- B. A VLAN is a logical Layer 2 barrier that doesn't inspect/filter; a router between VLANs without ACLs can undo the separation
- C. VLANs block all traffic by default, so no firewall is needed
- D. VLANs operate at Layer 3 like firewalls

<details><summary>Answer</summary>

**B.** VLANs only segment Layer 2 and don't filter traffic; once a router routes between VLANs, you must apply ACLs/firewalling or the isolation is lost.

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
