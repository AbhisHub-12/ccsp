# MAC Addressing & Cast Types 🏷️

> **In one line:** A MAC address is the hardware-burned 48-bit name of a network card, and "cast types" describe how many devices a single message is aimed at — one, some, all, or the nearest one.
> **Where it fits:** Learn before → OSI/TCP-IP model, Ethernet frames, IP addressing. Learn next → ARP, switching (MAC learning), VLANs, IPv6 addressing. Related → Data Link layer, NICs, DHCP.

| For exams | Difficulty | Prerequisites |
|-----------|-----------|---------------|
| Security+, Network+, CCNA | Beginner/Intermediate | OSI model, Ethernet basics, IP addressing |

---

## 🧩 Why was this introduced?

Every device on a local network needs a name that other devices can reach, and that name has to be **unique** and **available before any IP configuration exists**. When a computer first boots, it may not yet have an IP address (it hasn't asked DHCP yet), but its network card still has to be addressable so the very first frames can flow. That permanent, hardware-level identity is the **MAC address**.

Cast types exist to answer a different question: *how many recipients does this message have?* Some traffic is a private conversation between two hosts. Some has to reach everyone on the segment (like a device shouting "who has this IP?"). Some should reach only a subscribed group (like a video stream). Networks need distinct, well-defined delivery models so switches and routers know exactly how to forward each packet or frame.

> 🔑 **Key idea:** MAC addressing answers *who* on the local link; cast types answer *how many* recipients.

---

## 📖 What is it?

**MAC address (Media Access Control address):** a unique physical address assigned to a network device's interface. It is **48 bits (6 bytes)** long and is usually written in **hexadecimal**, for example `00:1A:2B:3C:4D:5E`. It operates at the **Data Link layer (Layer 2)** of the OSI model and is used to deliver frames within a single local network segment.

The 48 bits are split into two halves:

- The **first 3 bytes (24 bits)** are the manufacturer's ID, assigned by an internet standards body. This is the **OUI (Organizationally Unique Identifier)**.
- The **last 3 bytes (24 bits)** are assigned by the manufacturer to the individual card. This is the **NIC-specific** portion (the device ID).

```
 00:1A:2B : 3C:4D:5E
 └──┬───┘   └──┬───┘
   OUI         NIC-specific
 (24 bits,     (24 bits,
  vendor ID)    device ID)
```

**Cast types** describe the delivery scope of traffic:

- **Unicast:** One-to-one communication — data goes from a source to a **single** recipient.
- **Anycast:** One-to-nearest communication — data goes to the **nearest** node in a group (supported only in IPv6).
- **Multicast:** One-to-many communication — data goes to a **specific group** of devices.
- **Broadcast:** One-to-all communication — data goes to **all** devices on the network (e.g., DHCP requests).

---

## ⭐ Why is it important?

- **Switches depend on MAC addresses.** A switch builds a MAC address table by learning which address lives on which port, then forwards frames only where they need to go. Without MAC addressing, a switch is just a hub.
- **ARP glues Layer 3 to Layer 2.** IP tells you *which host* logically; MAC tells you *which card* physically. ARP resolves an IP to a MAC so the frame can actually be delivered on the wire.
- **Security tooling keys off MACs.** Port security, MAC filtering, DHCP snooping, and NAC (network access control) all reference MAC addresses.
- **Cast types shape traffic and load.** Choosing unicast vs multicast vs broadcast is the difference between a stream that scales to thousands of viewers and one that melts the network.

> 🎯 **Exam:** Expect to identify a broadcast MAC (`FF:FF:FF:FF:FF:FF`), split an address into OUI/NIC halves, and match each cast type to its "one-to-___" description.

---

## ⚙️ How does it work?

A MAC address is normally **burned into the NIC's firmware at the factory** (which is why it's called a *physical* or *burned-in* address), though modern operating systems can override it in software.

When a device sends an Ethernet frame, the frame header carries a **destination MAC** and a **source MAC**:

1. The **source MAC** is always the sending card's own address (always a unicast address).
2. The **destination MAC** decides the cast type:
   - a normal unicast MAC → one specific card,
   - a multicast MAC (starts with prefix `01:00:5E` for IPv4 multicast) → a group,
   - the broadcast MAC `FF:FF:FF:FF:FF:FF` → everyone on the segment.

Cast delivery at Layer 2 works like this:

- **Unicast:** The switch looks up the destination MAC in its table and forwards the frame out the single matching port.
- **Broadcast:** The switch floods the frame out **every** port except the one it arrived on. Every device processes it.
- **Multicast:** Devices that joined the group listen for that group's MAC; switches can be told (via IGMP snooping) to forward only to interested ports instead of flooding.
- **Anycast:** This is an **IPv6/Layer-3 concept**, not a Layer-2 MAC delivery mode. Several servers share one anycast IP, and routing sends the client to the topologically nearest one.

> 📝 **Note:** The source MAC in a frame must be a unicast address. Only the *destination* can legitimately be a multicast or broadcast address.

---

## 🔬 Internal Working

An Ethernet II frame lays the addresses out first, before any data:

```
| Dest MAC (6B) | Src MAC (6B) | EtherType (2B) | Payload (46–1500B) | FCS (4B) |
```

- The receiving NIC compares the **destination MAC** against its own address.
- If it matches (unicast), or it's the broadcast address, or it's a joined multicast group — the NIC accepts the frame and passes it up the stack.
- Otherwise the NIC drops it in hardware (unless it's in **promiscuous mode**, which accepts everything — the basis of packet sniffing).

Inside the OUI byte there are two special bits in the first octet:

- **I/G bit (least-significant bit of the first byte):** `0` = unicast, `1` = multicast/broadcast. That single bit is *how the hardware tells a group frame from an individual one.*
- **U/L bit (second-least-significant bit of the first byte):** `0` = universally administered (factory OUI), `1` = locally administered (software-set MAC).

> 💡 **Tip:** The broadcast address `FF:FF:FF:FF:FF:FF` has every bit set to 1 — including the I/G bit — so it reads as the "ultimate multicast": a group of *everyone*.

---

## 🧱 Components

| Component | What it is |
|-----------|-----------|
| **OUI (first 24 bits)** | Vendor prefix assigned by an internet standards body; identifies who made the card. |
| **NIC-specific (last 24 bits)** | Per-device serial portion the manufacturer assigns; makes each card unique. |
| **I/G bit** | Flags whether the address is individual (unicast) or group (multicast/broadcast). |
| **U/L bit** | Flags whether the address is the burned-in factory address or a locally set one. |
| **Frame source/destination MAC fields** | Where the addresses actually travel, in the Ethernet header. |
| **Cast type** | The delivery scope carried by the destination address: unicast, multicast, broadcast (Layer 2) or anycast (IPv6, Layer 3). |

---

## 🌍 Real-World Example

Picture a small office LAN with one switch:

- **Unicast:** Your laptop prints to the office printer. Only the printer's NIC needs the job, so the frame carries the printer's unicast MAC and the switch sends it out one port.
- **Broadcast:** A new phone joins the Wi-Fi and sends a **DHCP Discover**. It has no IP yet and doesn't know the DHCP server's address, so it sends to `FF:FF:FF:FF:FF:FF` — every device hears it, but only the DHCP server answers.
- **Multicast:** The company all-hands is streamed internally. One video source sends a single multicast stream; only employees who "tuned in" (joined the group) receive it, instead of the server sending 200 separate copies.
- **Anycast:** An employee opens a website using a public DNS resolver like an anycast `1.1.1.1`-style address. Their request lands on the *nearest* data center automatically, cutting latency.

---

## 🪜 Step-by-Step Workflow

1. A NIC ships with a factory OUI + NIC-specific MAC burned in.
2. The device powers on; its MAC is active even before it has an IP.
3. An app wants to reach another host by IP.
4. ARP resolves that IP to a destination MAC (or the OS picks the broadcast/multicast MAC for that traffic type).
5. The OS builds an Ethernet frame: source MAC = own card, destination MAC = resolved/target address.
6. The frame hits the switch.
7. The switch inspects the destination MAC and the I/G bit to pick a delivery model: forward to one port (unicast), flood (broadcast), or forward to group ports (multicast).
8. Each receiving NIC checks the destination MAC and accepts or drops the frame.

---

## 📊 Diagram

Cast types side by side (preserving all four):

```mermaid
graph TD
    subgraph UNI["Unicast — one to one"]
        US((Src)) --> U1((Dst))
    end
    subgraph MUL["Multicast — one to group"]
        MS((Src)) --> M1((A))
        MS --> M2((B))
    end
    subgraph BRO["Broadcast — one to all"]
        BS((Src)) --> B1((A))
        BS --> B2((B))
        BS --> B3((C))
    end
    subgraph ANY["Anycast — one to nearest (IPv6)"]
        AS((Src)) --> A1((Nearest node))
    end
```

How a switch decides delivery from the destination MAC:

```mermaid
flowchart TD
    F["Frame arrives at switch"] --> D{"Destination MAC?"}
    D -->|"FF:FF:FF:FF:FF:FF"| B["Broadcast: flood all ports except incoming"]
    D -->|"Group (I/G bit = 1, e.g. 01:00:5E...)"| M["Multicast: forward to group members"]
    D -->|"Individual (I/G bit = 0)"| U["Unicast: forward out the one matching port"]
```

---

## 🔀 Comparison table(s)

**MAC vs IP** — the two addresses beginners most often confuse:

| Aspect | MAC address | IP address |
|--------|-------------|------------|
| OSI layer | Layer 2 (Data Link) | Layer 3 (Network) |
| Length | 48 bits (6 bytes), hex | IPv4: 32 bits; IPv6: 128 bits |
| Assigned by | Manufacturer (OUI) / burned into NIC | Network admin or DHCP; logical |
| Scope of use | Delivery **within** one local segment | Delivery **across** networks (routable) |
| Changes? | Permanent (physical), though software can spoof it | Changes with network/location |
| Example | `00:1A:2B:3C:4D:5E` | `192.168.1.10` / `2001:db8::1` |
| Used by | Switches, ARP, NICs | Routers, end-to-end routing |
| Analogy | The house's fixed serial plate | The mailing address that changes if you move |

**Cast types** — how many recipients:

| Cast type | Pattern | Recipients | Layer / support | Typical example |
|-----------|---------|-----------|-----------------|-----------------|
| **Unicast** | One-to-one | A single specific device | L2 & L3 | Laptop → printer |
| **Multicast** | One-to-many | A specific joined group | L2 (`01:00:5E...`) & L3 | Internal video stream |
| **Broadcast** | One-to-all | Every device on the segment | L2 (`FF:FF:FF:FF:FF:FF`) & IPv4 | DHCP Discover |
| **Anycast** | One-to-nearest | Nearest node in a group | IPv6 only (L3) | Anycast DNS resolver |

> ⚠️ **Warning:** IPv6 has **no broadcast** at all — its all-nodes reach is done with multicast. Anycast is an IPv6/routing concept, not an Ethernet frame delivery mode.

---

## 🛡️ Security Perspective

- **MAC spoofing:** Because the OS can override the burned-in address, an attacker can clone a trusted MAC to bypass **MAC filtering** or impersonate a device. MAC filtering alone is weak security.
- **ARP spoofing / poisoning:** Forging the IP-to-MAC mapping lets an attacker sit in the middle of traffic (man-in-the-middle). Mitigate with **Dynamic ARP Inspection** and **DHCP snooping**.
- **MAC flooding:** Flooding a switch with fake source MACs can overflow its address table and force it to flood frames like a hub, exposing traffic. **Port security** (limiting MACs per port) defends against this.
- **Broadcast storms:** Loops without spanning-tree protection cause broadcast frames to multiply endlessly and saturate the LAN.
- **Best practices:** Enable port security, DHCP snooping, and DAI; segment with VLANs; don't rely on MAC filtering as your only control; monitor for unexpected MACs and promiscuous-mode sniffers.

---

## ✅ Advantages

- Provides a globally unique, ready-at-boot hardware identity.
- Enables efficient Layer-2 switching (forward, don't flood).
- Cast types let networks match delivery to intent — save bandwidth with multicast, reach everyone with broadcast.
- OUI lets you identify a device's vendor from its MAC.

## ⛔ Limitations

- MACs are **not routable** — they only work within a local segment; routers rewrite them at each hop.
- Can be spoofed, so they're a weak identity for security.
- Broadcast doesn't scale; heavy broadcast traffic degrades large flat networks.
- Anycast isn't available in IPv4 as a native cast type; broadcast is gone in IPv6.

---

## 🧠 Common Misconceptions

- **"A MAC address is unique forever and can never change."** The factory (burned-in) address is meant to be unique, but software can override it — so you can't fully trust a MAC as an identity.
- **"MAC and IP are basically the same thing."** No — MAC is Layer 2 and local; IP is Layer 3 and routable across networks.
- **"Broadcast and multicast are the same."** Broadcast hits *everyone*; multicast hits only a *subscribed group*.
- **"Anycast is an Ethernet cast type like the others."** Anycast is an IPv6/routing concept (one-to-nearest), not a Layer-2 frame delivery mode.
- **"IPv6 still uses broadcast."** IPv6 dropped broadcast entirely and uses multicast instead.

---

## 💬 Interview Questions

**Beginner**
- *How long is a MAC address and how is it written?* → 48 bits (6 bytes), in hexadecimal, e.g. `00:1A:2B:3C:4D:5E`.
- *What are the two halves of a MAC address?* → First 24 bits = OUI (vendor ID); last 24 bits = NIC-specific device ID.
- *What is the broadcast MAC address?* → `FF:FF:FF:FF:FF:FF`.

**Intermediate**
- *Difference between MAC and IP address?* → MAC is Layer 2, physical, local, 48-bit hex; IP is Layer 3, logical, routable across networks. (See the comparison table.)
- *Name the four cast types and their "one-to-___" pattern.* → Unicast one-to-one, multicast one-to-many (group), broadcast one-to-all, anycast one-to-nearest (IPv6).
- *How does a switch handle a broadcast frame vs a unicast frame?* → Unicast is forwarded out the single learned port; broadcast is flooded out all ports except the incoming one.

**Scenario**
- *A device just booted and has no IP. How does it get one, and what cast type is used?* → It sends a DHCP Discover as a **broadcast** (`FF:FF:FF:FF:FF:FF`) because it doesn't yet know the server's address.
- *You must stream one video to 500 employees without overloading the server. Which cast type and why?* → **Multicast**: one stream is sent once and delivered only to joined group members, instead of 500 unicast copies.

---

## 🎓 Certification Notes

- **Security+:** Know MAC spoofing, MAC filtering weakness, ARP poisoning, and defenses (port security, DHCP snooping, DAI).
- **Network+:** Recognize the 48-bit hex format, OUI/NIC split, the broadcast address, and all four cast types with their patterns.
- **CCNA:** Understand switch MAC learning, unicast/multicast/broadcast forwarding behavior, the `01:00:5E` multicast prefix, and that IPv6 replaces broadcast with multicast and adds anycast.

---

## 🧷 Memory Trick

- **Cast types = "UMBA":** **U**nicast (one), **M**ulticast (group), **B**roadcast (all), **A**nycast (nearest). Say it as *"You Must Broadcast Anywhere."*
- **MAC halves:** **"OUI first, you last"** — **OUI** (vendor) is the first 3 bytes, your device's serial is the last 3.
- **Broadcast address:** all **F**s = **F**or **e**veryone.

---

## 📝 Summary

- A MAC address is a **48-bit (6-byte) hexadecimal** physical address at **Layer 2**.
- First 24 bits = **OUI** (vendor, assigned by a standards body); last 24 bits = **NIC-specific** device ID.
- **Broadcast MAC = `FF:FF:FF:FF:FF:FF`**; multicast MACs start `01:00:5E` (IPv4).
- Cast types: **unicast** (one-to-one), **multicast** (one-to-group), **broadcast** (one-to-all), **anycast** (one-to-nearest, IPv6 only).
- MAC is local and non-routable; IP is logical and routable — don't confuse them.
- IPv6 has no broadcast; it uses multicast and adds anycast.

---

## 🗺️ Learning Path

```mermaid
flowchart LR
    P1["OSI / TCP-IP model"] --> P2["Ethernet frames"]
    P2 --> T["MAC Addressing & Cast Types"]
    T --> N1["ARP"]
    T --> N2["Switching & MAC tables"]
    T --> N3["VLANs"]
    T --> N4["IPv6 addressing (anycast, multicast)"]
```

---

## 📺 Video References & Resources

### Best Hindi Video
- **Title:** MAC Address kya hai? / Unicast, Multicast, Broadcast explained (Hindi)
- **Channel:** Gate Smashers (well-known Hindi CS/networking teacher)
- **Link (search):** https://www.youtube.com/results?search_query=gate+smashers+MAC+address+unicast+multicast+broadcast+hindi
- **Approx duration:** ~10–15 min
- **Why recommended:** Gate Smashers explains Layer-2 addressing and cast types clearly in Hindi with exam-focused examples. *(Search-fallback link — pick the current top result; a specific video URL could not be verified.)*

### Best English Video
- **Title:** MAC Addresses Explained
- **Channel:** PowerCert Animated Videos ([official channel](https://www.youtube.com/@PowerCertAnimatedVideos))
- **Link (search):** https://www.youtube.com/results?search_query=powercert+MAC+address+explained
- **Approx duration:** ~8 min
- **Why recommended:** PowerCert's animated "MAC Addresses Explained" walks through what a MAC address is, its format, where to find it, and the MAC-vs-IP difference — ideal for beginners. *(Channel verified; exact watch URL is search-fallback.)*

### Official Documentation & Deeper Reading
- **Cisco Press — Ethernet MAC Address:** https://www.ciscopress.com/articles/article.asp?p=3089352&seqNum=5
- **Study-CCNA — Unicast, Multicast, and Broadcast Addresses:** https://study-ccna.com/unicast-multicast-and-broadcast-addresses/
- **Cloudflare Learning Center** — search "anycast" and "what is a MAC address" for concise explainers.
- **Hands-on idea:** In **Wireshark**, capture on your LAN and filter `eth.dst == ff:ff:ff:ff:ff:ff` to watch broadcast frames (like DHCP Discover), then inspect a normal unicast frame's source/destination MAC fields. In **Packet Tracer**, build a 3-PC + switch topology and watch the switch's MAC table populate.
