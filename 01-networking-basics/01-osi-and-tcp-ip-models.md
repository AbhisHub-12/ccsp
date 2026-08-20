# OSI Model & TCP/IP Model 📚

> **In one line:** Two layered blueprints for how network communication works — the OSI model is the 7-layer teaching reference, and the TCP/IP model is the 4-layer stack the real Internet actually runs on.
> **Where it fits:** Learn before → basic networking terms (host, IP, MAC, protocol). Learn next → IP addressing & subnetting, TCP vs UDP, Ethernet & switching, routing. Related → encapsulation, ports & protocols, attack-by-layer map.

| For exams | Difficulty | Prerequisites |
|-----------|-----------|---------------|
| Security+, Network+, CCNA | Beginner/Intermediate | Basic networking terms |

---

## 1. Why was this introduced? 🤔

Before standard layered models, every vendor built networking its own way. A machine from one company often couldn't talk cleanly to a machine from another, because there was no agreed-upon way to split up the *job* of communication. If something broke, engineers had no shared vocabulary to describe **where** it broke.

The **OSI (Open Systems Interconnection) model**, created by the **ISO (International Organization for Standardization)**, solved this. It's a conceptual framework that standardizes network communication between different systems by breaking one big, messy problem — "get this data from app A on one machine to app B on another" — into **seven layers**, each with a single, well-defined function.

The **TCP/IP model** came from the practical engineering of the actual Internet. It solves the same problem but with **four layers**, mapping directly onto the protocols networks really use. OSI is how we *teach and troubleshoot*; TCP/IP is how the Internet *is built*.

> 🔑 **Key idea:** A layered model lets each layer do one job and trust the others to do theirs — like an assembly line where each station specializes.

---

## 2. What is it? 📖

> **The OSI (Open Systems Interconnection) model, created by ISO, is a conceptual framework used to understand and standardize network communication between different systems. It breaks down communication into seven layers, each with a specific function.**

Think of the seven layers as an assembly line: each station does **one job**, hands the work to the next, and trusts every other station to do its own. Read the table top (Layer 7, closest to you) to bottom (Layer 1, the physical wire).

| # | Layer | Purpose | Key Functions | Key Protocols / Examples |
|---|-------|---------|---------------|--------------------------|
| 7 | 🖥️ **Application** | Provides services for applications to access network services and interact with the network | Network services to applications | HTTP, FTP, Telnet, SMTP |
| 6 | 🔐 **Presentation** | Prepares data for the application layer, handling tasks like data translation, encryption, and compression | Data formatting, encryption/decryption, and compression | JPEG, GIF, MPEG, ASCII |
| 5 | 🤝 **Session** | Establishes, manages, and terminates sessions between two communicating devices | Session setup, session maintenance, and session termination | A remote desktop connection |
| 4 | 🚚 **Transport** | Provides reliable or unreliable data transmission through segmentation, flow control, and error correction | Segmentation, flow control, and error correction | TCP (reliable, connection-oriented) and UDP (unreliable, connectionless) |
| 3 | 🗺️ **Network** | Handles logical addressing (IP addressing) and routing of data packets from source to destination across multiple networks | Path determination, logical addressing, routing | IP, ARP, ICMP, RIP |
| 2 | 🔗 **Data Link** | Handles node-to-node data transfer, error detection, and physical addressing using MAC addresses | Framing, error detection, and MAC addressing | Ethernet, PPP |
| 1 | 📡 **Physical** | Manages the physical connection between devices, converting data into electrical or optical signals for transmission | Transmission of bits over physical media (cables, fiber optics, wireless) | Cables (COAX, fiber), hubs, repeaters |

> 💡 **Memory aid (Layer 7 → 1):** **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing.

### The TCP/IP model

> **The TCP/IP model is a simplified framework used in modern networking, consisting of four layers. It is closely related to the OSI model but is more practical for real-world implementation.**

| TCP/IP Layer | Combines OSI layers | Key Functions | Key Protocols |
|--------------|---------------------|---------------|---------------|
| **1. Application Layer** | Combines the OSI Application, Presentation, and Session layers | Application-level services | HTTP, FTP, DNS, SMTP |
| **2. Transport Layer** | Corresponds to the OSI Transport Layer | End-to-end data delivery, flow control, error correction | TCP (reliable) and UDP (unreliable) |
| **3. Internet Layer** | Corresponds to the OSI Network Layer | Routing, logical addressing, packet forwarding | IP, ARP, ICMP |
| **4. Network Access Layer** | Combines the OSI Data Link and Physical Layers | Physical transmission of data, error detection, and MAC addressing | Ethernet, etc. |

---

## 3. Why is it important? ⭐

> 🔑 **Why this matters for security:** almost every attack and defense lives at a *specific layer*. Name the layer and you instantly know what an attack touches, which tools apply, and how to defend it.

For any networking or security professional, these models are the shared map everyone reads:

- **Troubleshooting** — "Is it a Layer 1 problem (cable unplugged) or a Layer 7 problem (the app is misconfigured)?" The model gives you a systematic top-down or bottom-up way to isolate faults.
- **Communication** — Engineers say "that's a Layer 3 issue" and everyone understands it's about IP/routing, not cabling.
- **Security** — Firewalls, IDS/IPS, and attacks are all described by layer. A Layer 2 attack (ARP spoofing) needs a different defense than a Layer 7 attack (SQL injection).
- **Design & tooling** — Wireshark, load balancers ("Layer 4 vs Layer 7 LB"), and device roles (switch = Layer 2, router = Layer 3) all use this vocabulary.

---

## 4. How does it work? ⚙️

Data flows **down** the stack on the sending machine and **up** the stack on the receiving machine. Each layer talks logically to its **peer layer** on the other machine (Layer 4 on your PC "talks to" Layer 4 on the server), even though the actual bits travel all the way down to Layer 1, across the wire, and back up.

The mechanism that makes this work is **encapsulation** going down and **decapsulation** coming up.

### OSI ↔ TCP/IP mapping (with data unit at each layer)

> **Summary:** *The OSI Model: 7 layers, each governing specific functions for network communication. The TCP/IP Model: 4 layers, more practical for real-world applications, focusing on core networking functions.*

| TCP/IP | OSI layers it covers | Data name at every layer |
|--------|----------------------|--------------------------|
| **Application Layer** | Application · Presentation · Session | "Data" |
| **Transport Layer** | Transport | "Segment" |
| **Internet Layer** | Network | "Packet" |
| **Network Access Layer** | Data Link · Physical | "Frame" (Data Link) → "bit" (Physical) |

---

## 5. Internal Working — Encapsulation & PDUs 🔬

This is the heart of *how* the layers actually cooperate. Each layer wraps the data from the layer above it inside its own **header** (and, at Layer 2, a **trailer**) before handing it down. That wrapped-up unit has a specific name at each layer — its **PDU (Protocol Data Unit)**.

> 📝 **Note:** A **PDU (Protocol Data Unit)** is simply the name for the unit of data *at a given layer* — data, segment, packet, frame, or bits. The name changes because each layer adds its own control information.

### Encapsulation (going DOWN the stack, sender side)

Each layer adds its own header (and Layer 2 adds a trailer too). The unit's name changes as it descends:

| OSI Layer(s) | What the layer adds | PDU name at this layer |
|--------------|---------------------|------------------------|
| 7·6·5 Application/Presentation/Session | The raw application content (e.g. an HTTP request), plus any encoding/encryption | **Data** |
| 4 Transport | TCP/UDP header — **source & destination ports**, sequence numbers, flags | **Segment** (TCP) / **Datagram** (UDP) |
| 3 Network | IP header — **source & destination IP addresses**, TTL | **Packet** |
| 2 Data Link | Ethernet header (**source & destination MAC**) + FCS **trailer** for error detection | **Frame** |
| 1 Physical | Nothing new — converts the frame to electrical/optical/radio signals | **Bits** |

### Decapsulation (going UP the stack, receiver side)

The reverse happens. Layer 1 receives bits and rebuilds the frame; Layer 2 checks the FCS and strips the Ethernet header/trailer; Layer 3 strips the IP header; Layer 4 strips the TCP/UDP header and reassembles segments; and the clean application **Data** is delivered to the app. Each layer reads and removes **only its own header**, then passes the rest up.

> 🔑 **Key idea:** Encapsulation adds headers on the way down; decapsulation removes them on the way up. Same headers, opposite direction — that symmetry is why peer layers can "talk" to each other.

> 💡 **Remember the data units descending the stack:** **Data → Segment → Packet → Frame → bits.** Tool output (Wireshark, etc.) uses exactly these names.

---

## 6. Components — the layers, one by one 🧩

- **Layer 7 Application** — Where user-facing protocols live (HTTP, FTP, SMTP, DNS). *Not* the app itself, but the network services the app uses.
- **Layer 6 Presentation** — Translation, encryption/decryption, and compression. Turns app data into a standard on-the-wire format (JPEG, ASCII, TLS-style encryption conceptually sits here).
- **Layer 5 Session** — Sets up, maintains, and tears down the conversation between two devices (e.g. a remote desktop connection).
- **Layer 4 Transport** — Segmentation, flow control, and error correction. **TCP** is reliable/connection-oriented; **UDP** is unreliable/connectionless. Uses **port numbers**.
- **Layer 3 Network** — Logical addressing (**IP**) and routing across multiple networks. Home of routers. Protocols: IP, ARP, ICMP, RIP.
- **Layer 2 Data Link** — Node-to-node delivery, framing, error detection, and **MAC addressing**. Home of switches. Protocols: Ethernet, PPP.
- **Layer 1 Physical** — The raw bits on cables, fiber, or wireless. Hubs and repeaters live here.

---

## 7. Real-World Example 🌐

You open your browser and load `https://example.com`:

1. **Layer 7** builds the HTTP GET request — this is the **Data**.
2. **Layer 4** adds a TCP header with the destination **port 443**, a sequence number, and flags → now it's a **Segment**.
3. **Layer 3** adds an IP header with your **source IP** and the server's **destination IP** → now it's a **Packet**.
4. **Layer 2** adds an Ethernet header (your NIC's **MAC** → the router's MAC) and an FCS trailer → now it's a **Frame**.
5. **Layer 1** turns that frame into electrical/optical/radio signals → **bits** on the wire.

At the web server, the exact reverse (decapsulation) happens, and the server's Layer 7 finally reads your HTTP GET.

---

## 8. Step-by-Step Workflow 📶

1. Application creates data (HTTP GET).
2. Transport segments it and adds ports/sequence info → **Segment**.
3. Network adds source/destination IP → **Packet**.
4. Data Link adds MAC header + FCS trailer → **Frame**.
5. Physical transmits **bits** over the medium.
6. Receiver's Physical rebuilds the frame from bits.
7. Data Link verifies FCS, strips its header/trailer.
8. Network strips IP header, confirms it's the right destination.
9. Transport reassembles segments, strips TCP/UDP header, handles reliability.
10. Application receives clean **Data** and processes the request.

---

## 9. Diagram 🗺️

```mermaid
graph TD
    subgraph OSI["OSI — 7 layers (teaching)"]
        O7["7 Application"]
        O6["6 Presentation"]
        O5["5 Session"]
        O4["4 Transport — Segment"]
        O3["3 Network — Packet"]
        O2["2 Data Link — Frame"]
        O1["1 Physical — bits"]
    end
    subgraph TCPIP["TCP/IP — 4 layers (real internet)"]
        T4["Application — Data"]
        T3["Transport — Segment"]
        T2["Internet — Packet"]
        T1["Network Access — Frame/bits"]
    end
    O7 --- T4
    O6 --- T4
    O5 --- T4
    O4 --- T3
    O3 --- T2
    O2 --- T1
    O1 --- T1
```

```mermaid
sequenceDiagram
    participant A as Sender (down the stack)
    participant B as Receiver (up the stack)
    A->>A: L7 Data
    A->>A: L4 + TCP header = Segment
    A->>A: L3 + IP header = Packet
    A->>A: L2 + MAC header/FCS = Frame
    A->>B: L1 bits on the wire
    B->>B: L2 strip frame (check FCS)
    B->>B: L3 strip packet (check IP)
    B->>B: L4 strip segment (reassemble)
    B->>B: L7 delivers Data to app
```

---

## 10. Comparison table — OSI vs TCP/IP

| Aspect | OSI Model | TCP/IP Model |
|--------|-----------|--------------|
| Layers | 7 | 4 |
| Origin | ISO, as a reference standard | Practical engineering of the Internet |
| Use in practice | Teaching, troubleshooting, vocabulary | Actually implemented on real networks |
| Application handling | Split into 3 layers (App/Presentation/Session) | Combined into one Application layer |
| Physical + Data Link | Two separate layers | Combined into one Network Access layer |
| Reliability model | Prescribed per layer | Delivered mainly by TCP at Transport |

> 🎯 **Exam:** Know that TCP/IP's **Application** layer = OSI layers **7+6+5**, and TCP/IP's **Network Access** layer = OSI layers **2+1**. Transport↔Transport and Internet↔Network map one-to-one.

---

## 11. Security Perspective 🛡️

Because every attack and defense maps to a layer, the models are a security professional's cheat sheet:

- **Layer 1 Physical** — wiretapping, cable cutting; defend with physical security.
- **Layer 2 Data Link** — ARP spoofing, MAC flooding, VLAN hopping; defend with port security, DHCP snooping.
- **Layer 3 Network** — IP spoofing, ICMP-based recon; defend with ACLs, anti-spoofing filters.
- **Layer 4 Transport** — SYN floods, port scanning; defend with rate limiting, stateful firewalls.
- **Layer 7 Application** — SQL injection, XSS, HTTP floods; defend with WAFs and input validation.

> ⚠️ **Warning:** A **Layer 4 firewall** filters by IP/port only; it *cannot* see application content. Stopping Layer 7 attacks needs a **Layer 7 (application-aware)** firewall or WAF.

---

## 12. Advantages ✅

- Breaks a complex process into understandable, single-purpose layers.
- Standardizes communication so different vendors interoperate.
- Makes troubleshooting systematic (isolate the faulty layer).
- Gives everyone a shared vocabulary for design and security.

## 13. Limitations ⚠️

- OSI is a **conceptual** model — the real Internet runs TCP/IP, so the 7 layers don't map perfectly to real protocols.
- Some functions (like encryption) don't sit cleanly in one layer.
- The strict layering is an idealization; real stacks sometimes blur boundaries for performance.

---

## 14. Common Misconceptions 🧠

- ❌ "The Internet runs on OSI." → It runs on **TCP/IP**; OSI is a teaching/reference model.
- ❌ "The Application layer *is* my browser." → It's the network **services/protocols** the browser uses (HTTP), not the app UI.
- ❌ "Encapsulation changes the data." → It **wraps** the data in headers; the original payload is untouched and recovered by decapsulation.
- ❌ "A packet and a frame are the same." → **Packet** = Layer 3 (IP) unit; **Frame** = Layer 2 (Ethernet/MAC) unit. Different layers, different headers.

---

## 15. Interview Questions 💬

**Beginner**
- *Name the 7 OSI layers top to bottom.* → Application, Presentation, Session, Transport, Network, Data Link, Physical.
- *How many layers does TCP/IP have and what are they?* → 4: Application, Transport, Internet, Network Access.

**Intermediate**
- *What is a PDU, and what's the PDU at each layer?* → Data (L7-5), Segment (L4), Packet (L3), Frame (L2), Bits (L1).
- *Difference between encapsulation and decapsulation?* → Encapsulation adds headers going down the sender's stack; decapsulation strips them going up the receiver's stack.

**Scenario**
- *A user can ping a server by IP but the website won't load. Which layers are likely fine and which is suspect?* → Layers 1-3 work (ping succeeds), so suspect Layer 4 (port blocked) or Layer 7 (web service/app misconfigured).

---

## 16. Certification Notes 🎓

- **Security+** — Know the layers and which attacks/defenses live where (esp. Layer 4 vs Layer 7 filtering).
- **Network+** — Memorize all 7 OSI layers, the OSI↔TCP/IP mapping, PDU names, and encapsulation order.
- **CCNA** — Expect encapsulation/decapsulation questions and the exact PDU-per-layer terminology used in Cisco material.

---

## 17. Memory Trick 🧠

- **Layers 7 → 1:** **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing.
- **Layers 1 → 7:** **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way.
- **PDUs down the stack:** **D**ata → **S**egment → **P**acket → **F**rame → **b**its ("Some People Fear Birthdays" for S-P-F-b, after Data).

---

## 18. Summary 📝

- OSI = **7 layers** (ISO reference); TCP/IP = **4 layers** (real Internet).
- Order (7→1): Application, Presentation, Session, Transport, Network, Data Link, Physical.
- Mapping: TCP/IP App = OSI 7+6+5; Transport = Transport; Internet = Network; Network Access = Data Link + Physical.
- **Encapsulation** adds headers going down; **decapsulation** removes them going up.
- **PDUs:** Data → Segment → Packet → Frame → bits.
- Every attack/defense maps to a layer — that's why security pros live in this model.

---

## 19. Learning Path 🛤️

```mermaid
graph LR
    P["Prereqs: host, IP, MAC, protocol"] --> T["THIS TOPIC: OSI & TCP/IP models + encapsulation"]
    T --> N1["IP addressing & subnetting"]
    T --> N2["TCP vs UDP"]
    T --> N3["Ethernet & switching (L2)"]
    T --> N4["Routing (L3)"]
```

---

## 📺 Video References & Resources

### Best Hindi Video
- **Title:** Lec-2: Introduction to Computer Network | OSI MODEL in easiest Way in Hindi | Need of OSI model
- **Channel:** Gate Smashers
- **Link:** https://www.youtube.com/watch?v=4D55Cmj2t-A
- **Approx duration:** ~15 min
- **Why recommended:** Gate Smashers explains the OSI model layer by layer in very simple Hindi, with the reasoning behind *why* each layer exists — ideal for beginners and exam prep. (For the TCP/IP suite specifically, the same channel's "Lec-4: TCP/IP Protocol Suite | OSI vs TCP/IP" — https://www.youtube.com/watch?v=GfaHdjApnhU — is a great follow-up.)

### Best English Video
- **Title:** What is OSI model in networking? 7 OSI layers explained with real examples | OSI vs TCP/IP model
- **Channel:** (found via search — YouTube)
- **Link:** https://www.youtube.com/watch?v=sCYkeo466Qs
- **Approx duration:** ~12 min
- **Why recommended:** Walks through all 7 layers with real-world examples and directly compares OSI vs TCP/IP.
- **Also (search fallback):** For an animated, beginner-friendly take, search PowerCert Animated Videos / NetworkChuck: https://www.youtube.com/results?search_query=OSI+model+encapsulation+explained+PowerCert+NetworkChuck

### Official Documentation & Deeper Reading
- **Cloudflare Learning Center** — "What is the OSI Model?": https://www.cloudflare.com/learning/ddos/glossary/open-systems-interconnection-model-osi/
- **Study-CCNA** — Encapsulation in OSI and TCP/IP models: https://study-ccna.com/encapsulation/
- **Wireshark** — official docs (see how real PDUs/headers look on the wire): https://www.wireshark.org/docs/
- **Hands-on idea:** Open **Wireshark**, capture a single HTTP request, and expand the layers in one packet — you'll literally see the Frame → Packet → Segment → Data headers stacked, one per OSI layer.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** How many layers does the OSI model have, and which organization created it?

- A. 4 layers, created by the IETF
- B. 7 layers, created by the ISO
- C. 5 layers, created by the IEEE
- D. 7 layers, created by the ITU

<details><summary>Answer</summary>

**B.** The OSI model has 7 layers and was created by the ISO (International Organization for Standardization).

</details>

**Q2.** What is the PDU (unit of data) at the Transport layer?

- A. Packet
- B. Frame
- C. Segment
- D. Bits

<details><summary>Answer</summary>

**C.** The Transport layer's PDU is the Segment (for TCP); the Network layer uses Packet and the Data Link layer uses Frame.

</details>

**Q3.** Which OSI layer handles logical addressing (IP) and routing?

- A. Layer 2 Data Link
- B. Layer 4 Transport
- C. Layer 3 Network
- D. Layer 7 Application

<details><summary>Answer</summary>

**C.** Layer 3 (Network) handles logical IP addressing and routing; it is the home of routers.

</details>

**Q4.** Which mnemonic maps to the OSI layers from Layer 7 down to Layer 1?

- A. Please Do Not Throw Sausage Pizza Away
- B. All People Seem To Need Data Processing
- C. Some People Fear Birthdays
- D. Do Segments Pass Frames Backward

<details><summary>Answer</summary>

**B.** "All People Seem To Need Data Processing" runs 7→1; "Please Do Not Throw Sausage Pizza Away" runs 1→7.

</details>

**Q5.** In the TCP/IP model, the Application layer combines which three OSI layers?

- A. Transport, Network, Data Link
- B. Application, Presentation, Session
- C. Session, Transport, Network
- D. Presentation, Session, Transport

<details><summary>Answer</summary>

**B.** The TCP/IP Application layer combines the OSI Application, Presentation, and Session layers.

</details>

### 🟡 Medium

**Q6.** Why does the name of the data unit change as it descends the stack (Data → Segment → Packet → Frame → bits)?

- A. Because the payload is re-encrypted at each layer
- B. Because each layer adds its own header (and L2 a trailer) of control information
- C. Because routers rewrite the data at every hop
- D. Because the application chooses a new name per protocol

<details><summary>Answer</summary>

**B.** Each layer adds its own header (Layer 2 also adds a trailer), so the wrapped unit gets a new PDU name — the original payload itself is untouched.

</details>

**Q7.** A "peer layer talks to peer layer" relationship means:

- A. The bits skip directly from Layer 4 on one host to Layer 4 on the other
- B. Each layer logically communicates with the same layer on the other machine, though bits still travel down to L1 and back up
- C. Only Layer 1 communicates between machines
- D. Layers cannot communicate across machines at all

<details><summary>Answer</summary>

**B.** Layers communicate logically with their peer on the other host, but the actual bits go all the way down to Layer 1, across the wire, and back up.

</details>

**Q8.** Why can a Layer 4 firewall not stop a SQL injection attack?

- A. Layer 4 firewalls only run on switches
- B. SQL injection happens at Layer 1
- C. A Layer 4 firewall filters by IP/port only and cannot see application content
- D. Layer 4 firewalls only inspect MAC addresses

<details><summary>Answer</summary>

**C.** A Layer 4 firewall filters by IP/port and cannot read application content; stopping Layer 7 attacks like SQL injection needs a Layer 7 (application-aware) firewall or WAF.

</details>

**Q9.** What is the key practical difference between the OSI and TCP/IP models?

- A. OSI runs the real Internet; TCP/IP is only theoretical
- B. TCP/IP has more layers than OSI
- C. OSI is the teaching/reference model; TCP/IP is what the real Internet is built on
- D. They use entirely different protocols with no overlap

<details><summary>Answer</summary>

**C.** OSI is the 7-layer teaching and troubleshooting reference; TCP/IP is the 4-layer model the actual Internet runs on.

</details>

**Q10.** During decapsulation on the receiver, what does each layer do?

- A. Adds its own header before passing the data down
- B. Reads and removes only its own header, then passes the rest up
- C. Reassembles the entire message at Layer 1
- D. Encrypts the payload at each step

<details><summary>Answer</summary>

**B.** Going up the stack, each layer reads and strips only its own header (L2 checks FCS), then passes the remainder up — the mirror of encapsulation.

</details>

### 🔴 Difficult

**Q11.** A user can successfully ping a server by IP but the website won't load in the browser. Which layers are most likely fine, and which is suspect?

- A. Layers 1–3 are fine; suspect Layer 4 (port blocked) or Layer 7 (web app misconfigured)
- B. Layer 7 is fine; suspect Layer 1
- C. All layers are broken
- D. Only Layer 2 is fine; suspect Layer 3

<details><summary>Answer</summary>

**A.** A successful ping proves Layers 1–3 work, so the fault is higher up — a blocked port (L4) or a misconfigured web service (L7).

</details>

**Q12.** In Wireshark you expand a single captured HTTP packet and see, from outer to inner, an Ethernet header, then an IP header, then a TCP header, then the HTTP data. What networking concept are you directly observing?

- A. Routing convergence
- B. Encapsulation (nested headers, one per layer)
- C. Flow control
- D. NAT translation

<details><summary>Answer</summary>

**B.** The stacked Ethernet → IP → TCP → HTTP headers in one packet are exactly the result of encapsulation — Frame wrapping Packet wrapping Segment wrapping Data.

</details>

**Q13.** An engineer says "that's a Layer 2 attack" about ARP spoofing. Which defense set is appropriate, and why is it different from a Layer 7 defense?

- A. Use a WAF, because ARP spoofing manipulates HTTP
- B. Use port security and DHCP snooping, because the attack targets the Data Link layer, not application content
- C. Use ACLs and anti-spoofing IP filters, because it is a Network-layer attack
- D. Use rate limiting and stateful firewalls, because it is a Transport-layer attack

<details><summary>Answer</summary>

**B.** ARP spoofing is a Layer 2 (Data Link) attack, defended with port security and DHCP snooping; Layer 7 tools like a WAF operate on application content and would not address it.

</details>

**Q14.** You must decide where TLS encryption conceptually sits and why the layered model calls encryption "messy." Which statement best captures the note in the material?

- A. Encryption sits cleanly at Layer 3 only
- B. Encryption/compression conceptually sit at the Presentation layer, but some functions like encryption don't map cleanly into one layer
- C. Encryption is always a Layer 1 physical function
- D. Encryption only exists in the TCP/IP model, not OSI

<details><summary>Answer</summary>

**B.** Encryption and compression conceptually live at the Presentation layer, but the notes point out some functions like encryption don't sit cleanly in a single layer.

</details>

**Q15.** A packet capture shows a unit with an IP header but no Ethernet header yet. At which layer are you looking, and what is that unit correctly called?

- A. Layer 2, and it is a Frame
- B. Layer 1, and it is bits
- C. Layer 3, and it is a Packet
- D. Layer 4, and it is a Segment

<details><summary>Answer</summary>

**C.** An IP header (source/destination IP) with no Ethernet header yet is the Layer 3 unit, correctly called a Packet; adding the Ethernet header/FCS at Layer 2 turns it into a Frame.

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
