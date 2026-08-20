# TCP vs UDP & the Three-Way Handshake 🤝

> **In one line:** TCP and UDP are the two Transport-Layer (Layer 4) protocols that carry your application's data across a network — TCP sets up a connection and guarantees delivery, UDP just fires the data off and hopes it arrives.
> **Where it fits:** Learn before → OSI/TCP-IP model, IP addressing, ports & sockets. Learn next → HTTP/HTTPS, DNS, TLS handshake, congestion control. Related → SYN-flood attacks, firewalls & port filtering, QoS for VoIP/streaming.

| For exams | Difficulty | Prerequisites |
|-----------|-----------|---------------|
| Security+, Network+, CCNA | Beginner/Intermediate | OSI model, ports, IP addressing |

---

## 1. Why was this introduced? 🧩

The Internet Protocol (IP) does one job: it moves packets from one address to another. That's it. IP is "best-effort" — it makes no promise that a packet arrives, that packets arrive **in order**, or that they arrive **uncorrupted**. Packets can be dropped, duplicated, delayed, or reordered along the way.

That's a problem, because different applications want very different things:

- A file download or a web page needs **every byte, in the right order, with no corruption**. One missing chunk breaks the file.
- A live video call or an online game needs data **right now**. A packet that shows up late is useless — it's better to skip it and keep going than to stall the whole stream waiting for a retransmission.

So the Transport Layer (Layer 4) gives us two protocols that sit on top of IP and solve these two needs:

- **TCP (Transmission Control Protocol)** adds reliability and ordering on top of unreliable IP.
- **UDP (User Datagram Protocol)** stays lightweight and fast, adding almost nothing on top of IP.

> 🔑 **Key idea:** IP is the road. TCP and UDP are two different kinds of vehicles that drive on it. TCP is the careful courier that gets a signature for every package; UDP is the motorcycle that just throws the package over the fence.

---

## 2. What is it? 📖

Both TCP and UDP operate at **Layer 4 (the Transport Layer)** of the TCP/IP model, and both are responsible for the **transportation of data** between applications. Think of this layer as the cars carrying your data. The key difference between TCP and UDP is **how they make sure the data reaches its destination**.

- **TCP** is **connection-oriented** and **reliable**. Before sending any application data, it establishes a connection (via the three-way handshake), then numbers every segment, waits for acknowledgements, and retransmits anything that's lost. It delivers a clean, ordered, error-checked byte stream.
- **UDP** is **connectionless** and **unreliable**. It wraps your data in a small header and sends it immediately — no setup, no acknowledgements, no retransmission, no ordering. It's often called "fire and forget."

> 📝 **Note:** "Unreliable" is a technical term, not an insult. It simply means UDP makes no delivery guarantees. For many real-time apps, that's exactly what you want.

**Protocol numbers** (the value in the IP header's Protocol field that says which Layer 4 protocol is inside): **TCP = 6**, **UDP = 17**. Don't confuse these with port numbers — the protocol number identifies TCP vs UDP itself, while ports (like 80 or 53) identify the application.

---

## 3. Why is it important? ⭐

- **Everything you do online rides on one of these two.** Web, email, file transfer, DNS lookups, video calls, gaming — each picks TCP or UDP deliberately. Knowing which, and why, is core networking literacy.
- **Troubleshooting.** "The page half-loads then hangs" vs "the call is choppy but never freezes" are symptoms that map directly to TCP vs UDP behavior.
- **Security.** Firewalls filter by protocol **and** port (e.g. `TCP/443`, `UDP/53`). The TCP handshake itself is an attack surface (SYN floods). Scanners behave differently against TCP vs UDP ports. You can't reason about network security without this.
- **Exams love it.** TCP vs UDP and the three-way handshake are near-guaranteed questions on Security+, Network+, and CCNA.

---

## 4. How does it work? ⚙️

### TCP's approach — set up, then guarantee

1. **Establish a connection** with the **three-way handshake** (SYN → SYN-ACK → ACK). Both sides agree they're ready and exchange starting sequence numbers.
2. **Send data as numbered segments.** Every segment carries a sequence number so the receiver can reassemble them in order and spot gaps.
3. **Acknowledge received data.** The receiver sends ACKs confirming what it got. If the sender doesn't get an ACK in time, it **retransmits**.
4. **Detect corruption** with a **checksum** on each segment. If the receiver's calculated checksum doesn't match, the segment is discarded and retransmitted.
5. **Tear down** the connection cleanly when done (typically with FIN/ACK exchanges).

### UDP's approach — just send

1. Take the application data, add a tiny header (source port, destination port, length, checksum).
2. Hand it to IP and send it.
3. Done. No handshake, no acknowledgement, no waiting, no retransmission, no reordering.

> 💡 **Tip:** If a UDP packet is lost, UDP itself does nothing about it. If the application cares, the application (or a higher-level protocol like QUIC) has to handle recovery on its own.

---

## 5. Internal Working 🔬

### The TCP Three-Way Handshake

The **TCP Three-Way Handshake** is the process used to establish a connection between a client and a server **before any communication can begin**. It's three packets:

1. **SYN (Synchronize):** The client sends a SYN packet to the server to request a connection. The SYN flag is set, and the client picks a starting sequence number.
2. **SYN-ACK (Synchronize-Acknowledge):** The server responds with a SYN-ACK — it **acknowledges** the client's request and **signals its own readiness**, sending its own starting sequence number too.
3. **ACK (Acknowledge):** The client sends a final ACK back to the server, confirming it received the server's SYN. **The connection is now established** and data can flow.

This handshake ensures **both parties are synchronized** — each knows the other is ready and each knows the other's starting sequence number — before a single byte of application data moves.

> 🔑 **Key idea:** It's "three-way" because both directions must be confirmed. Client says "let's talk," server says "OK, and are you listening?", client says "yes." Now both are certain the other is present and reachable.

### How TCP stays reliable at runtime

- **Sequence numbers** let the receiver put segments back in order and detect a missing one.
- **Acknowledgements + retransmission timers** mean lost data gets resent automatically.
- **Checksums** catch corruption in transit.
- **Flow control** (the receive window) stops a fast sender from overwhelming a slow receiver.

### How UDP works internally

A UDP datagram is essentially your data plus an 8-byte header: **source port, destination port, length, checksum**. There's no connection state on either side, no sequence numbers, and no acknowledgement machinery. That's why UDP is so light — and so fast.

---

## 6. Components 🧱

| Component | Belongs to | What it does |
|-----------|-----------|--------------|
| **SYN flag** | TCP | Requests/opens a connection; carries the initial sequence number |
| **ACK flag** | TCP | Acknowledges data or a SYN that was received |
| **Sequence number** | TCP | Numbers bytes/segments so they can be ordered and gaps detected |
| **Acknowledgement number** | TCP | Tells the sender "I've received everything up to here" |
| **Checksum** | TCP & UDP | Detects corruption of the segment/datagram in transit |
| **Retransmission timer** | TCP | Triggers resend if no ACK arrives in time |
| **Receive window** | TCP | Flow control — how much unacknowledged data the receiver will accept |
| **Ports (src/dst)** | TCP & UDP | Identify which application the data belongs to |

---

## 7. Real-World Example 🌍

**Browsing a website (TCP):** You open `https://example.com`. Your browser first performs a TCP three-way handshake with the server on port 443. Only after the connection is open does the encrypted HTTP data flow. If a packet carrying part of the page is lost, TCP quietly resends it — you might notice a tiny pause, but the page loads **complete and correct**.

**A video call (UDP):** Your voice and video are chopped into UDP datagrams and fired at the other person as fast as possible. If a few packets drop, you get a momentary glitch or a blurred frame — but the call keeps going in real time. Waiting to retransmit a lost packet would just make you talk over each other, so UDP's "skip it and move on" is the right choice.

**A DNS lookup (UDP):** When you resolve a domain name, your device usually sends a single small UDP query to a DNS server and gets a single small reply. No handshake overhead for a one-shot request — speed wins.

---

## 8. Step-by-Step Workflow 🪜

**TCP connection, end to end:**

1. Client sends **SYN** (seq = x).
2. Server replies **SYN-ACK** (seq = y, ack = x+1).
3. Client sends **ACK** (ack = y+1). Connection is **ESTABLISHED**.
4. Data flows as numbered segments; receiver **ACKs** what it gets.
5. Any unacknowledged segment is **retransmitted** after a timeout.
6. Each segment's **checksum** is verified; corrupt ones are dropped and resent.
7. When finished, either side starts an orderly **teardown** (FIN/ACK).

**UDP transfer, end to end:**

1. Application hands data to UDP.
2. UDP adds ports + length + checksum and passes it to IP.
3. Datagram is sent. **No** handshake, ACK, ordering, or retransmission.
4. Receiver's UDP checks the checksum and delivers to the application (or silently drops if corrupt).

---

## 9. Diagram 📊

**The three-way handshake:**

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: 1. SYN (seq=x) — let's connect
    S->>C: 2. SYN-ACK (seq=y, ack=x+1) — ok, and confirm me too
    C->>S: 3. ACK (ack=y+1) — confirmed, connection open
    Note over C,S: Data now flows reliably over the open connection
```

**Choosing between them:**

```mermaid
graph LR
    A["Need every byte, in order, error-free?"] -->|Yes| B["Use TCP<br/>web · email · file transfer"]
    A -->|No, speed matters more| C["Use UDP<br/>streaming · gaming · DNS · VoIP"]
```

> 🖼️ *Suggested image: side-by-side UDP vs TCP delivery — UDP firing packets with no acknowledgement, TCP exchanging an acknowledgement for each segment.*

---

## 10. Comparison Table — TCP vs UDP ⚖️

| Feature | **TCP** (Transmission Control Protocol) | **UDP** (User Datagram Protocol) |
|---------|------------------------------------------|----------------------------------|
| **Connection** | Connection-oriented — requires a stable, established connection | Connectionless — no connection needed |
| **Acknowledgement** | Provides acknowledgements (confirms data was received) | No acknowledgements (never confirms receipt) |
| **Reliability** | Reliable — guarantees data is delivered, in order, error-free | Unreliable — no guarantee of delivery or order |
| **Ordering** | Reorders segments into the correct sequence | No ordering; app receives datagrams as they arrive |
| **Retransmission** | Yes — lost data is resent automatically | No — lost data is gone unless the app handles it |
| **Speed / overhead** | Slower, more overhead (handshake + ACKs + tracking) | Faster, minimal overhead |
| **Header size** | Larger (20+ bytes) | Small (8 bytes) |
| **Protocol number** | 6 | 17 |
| **Used by** | HTTP/HTTPS, FTP, SMTP — apps needing reliable transmission | DNS, DHCP, TFTP, VoIP, streaming, gaming — apps prioritizing speed |

### When to use which

- **Use TCP** when reliable, ordered delivery is essential — web browsing, email, file transfer. Correctness is non-negotiable.
- **Use UDP** when speed matters more than perfect delivery — live streaming, online gaming, DNS lookups, VoIP. A late packet is worse than a lost one.

### Why TCP is reliable (and UDP isn't)

TCP is reliable because of three mechanisms working together:

1. **Acknowledgement** — the receiver confirms it got the data; unacknowledged data is resent.
2. **Sequencing** — data is split into numbered segments, so the receiver can detect anything missing and reassemble in order.
3. **Checksum** — each segment is checksummed so corruption in transit is caught. If the receiver's checksum matches the sender's, the data is accepted.

The **tradeoff**: TCP is slower because of connection setup and retransmission — but that overhead is exactly what buys reliability.

**UDP is unreliable** because it does none of this. It never confirms whether data arrived or arrived correctly — it just sends. The **upside** is speed: skipping connection setup and error-recovery makes UDP much faster, which is ideal for real-time apps like video streaming and online gaming where speed beats perfect accuracy.

---

## 11. Security Perspective 🔒

- **SYN flood (DoS/DDoS).** An attacker sends a flood of SYN packets but never sends the final ACK. The server allocates resources for each **half-open** connection and waits — until its connection table is exhausted and it can't serve real users. **Mitigations:** SYN cookies, connection rate limiting, firewall/IPS protection.
- **TCP vs UDP in firewalls.** Rules are written per protocol **and** port (e.g. allow `TCP/443`, `UDP/53`). Misunderstanding TCP vs UDP leads to rules that either block legitimate traffic or leave holes open.
- **Port scanning.** TCP scans exploit the handshake (a SYN scan watches for SYN-ACK to find open ports). UDP scanning is harder and slower precisely because UDP doesn't respond predictably.
- **UDP amplification/spoofing.** Because UDP is connectionless and easy to spoof, it's abused in reflection/amplification DDoS attacks (e.g. DNS, NTP). TCP's handshake makes spoofing the source address much harder.

> ⚠️ **Warning:** The three-way handshake is both a feature and an attack surface. Any protocol that establishes state before authenticating can be exhausted by flooding that setup step.

---

## 12. Advantages ✅

**TCP**
- Guaranteed, ordered, error-checked delivery.
- Automatic retransmission of lost data.
- Flow control prevents overwhelming the receiver.

**UDP**
- Very low latency and overhead.
- No connection setup delay — great for one-shot requests and real-time streams.
- Small header; efficient for high-volume, loss-tolerant traffic.

## 13. Limitations ⛔

**TCP**
- Slower due to handshake, ACKs, and retransmission.
- Larger header and more state to maintain.
- Head-of-line blocking: one lost segment can stall everything behind it.

**UDP**
- No delivery, ordering, or corruption guarantees.
- Lost data is simply gone unless the application recovers it.
- Easier to spoof and abuse in amplification attacks.

---

## 14. Common Misconceptions 🤔

- **"UDP is broken / TCP is always better."** No. UDP is the *right* choice for real-time traffic where a late packet is useless. Different jobs, different tools.
- **"Protocol number = port number."** No. Protocol number (6/17) identifies TCP vs UDP in the IP header; ports (80, 53, …) identify the application.
- **"UDP has no error checking at all."** UDP has a **checksum** to detect corruption — it just won't *retransmit* or acknowledge. It can drop a corrupt datagram, but it won't fix it.
- **"The handshake transfers data."** No. The three-way handshake only **establishes** the connection. Application data flows *after* the ACK.
- **"Three-way handshake means three round trips."** It's three packets (SYN, SYN-ACK, ACK) — roughly 1.5 round trips before data can be sent.

---

## 15. Interview Questions 🎤

**Beginner**
- *What layer do TCP and UDP operate at?* Layer 4, the Transport Layer.
- *Name the three steps of the TCP handshake.* SYN → SYN-ACK → ACK.
- *Give one protocol that uses TCP and one that uses UDP.* TCP: HTTP/FTP/SMTP. UDP: DNS/DHCP/TFTP.

**Intermediate**
- *Why is TCP reliable but UDP isn't?* TCP uses acknowledgements, sequencing, and checksums (plus retransmission); UDP has only a checksum and no acknowledgement/retransmission.
- *What are TCP's protocol number and UDP's?* 6 and 17.
- *What is the tradeoff for TCP's reliability?* Higher latency/overhead from connection setup and retransmission.

**Scenario**
- *A voice call is choppy but never freezes; a file download hangs midway. Which protocol is each likely using, and why?* The call is UDP — it drops late packets to stay real-time (hence glitches, no freeze). The download is TCP — it stalls while waiting to retransmit lost data (hence a hang, but no corruption).
- *Your server's connection table fills with half-open connections and legit users can't connect. What's happening and how do you defend?* A SYN flood — attackers send SYNs but never the final ACK. Defend with SYN cookies, rate limiting, and firewall/IPS protections.

---

## 16. Certification Notes 🎓

- **Security+:** Know TCP vs UDP, the handshake steps, SYN floods as a DoS, and how firewalls filter by protocol+port.
- **Network+:** Memorize TCP=6, UDP=17, the SYN/SYN-ACK/ACK sequence, and which common protocols use TCP vs UDP.
- **CCNA:** Understand the handshake, sequence/acknowledgement numbers, flow control (windowing), and reliable vs best-effort delivery. Expect Wireshark-style questions about the three packets.

> 🎯 **Exam:** If a question stresses *reliability / order / guaranteed delivery* → TCP. If it stresses *speed / real-time / low overhead* → UDP.

---

## 17. Memory Trick 🧠

- **Handshake order:** **"Sync, Sync-Ack, Ack"** = **S-SA-A**. Or picture a phone call: *"Hi, can you hear me?"* → *"Yes, can you hear me?"* → *"Yes!"* → now you talk.
- **TCP vs UDP:** **TCP = Trusted Careful Postman** (gets a signature). **UDP = Ultra-fast Delivery, no Proof.**
- **Protocol numbers:** TCP **6**, UDP **1**7 — TCP is the smaller number, and it's the one that does the *bigger* job of being careful.

---

## 18. Summary 📌

- Both TCP and UDP live at **Layer 4** and carry application data over IP.
- **TCP:** connection-oriented, reliable, ordered, error-checked. Uses the **SYN → SYN-ACK → ACK** handshake, acknowledgements, sequencing, checksums, and retransmission. Protocol **6**. Used by HTTP, FTP, SMTP.
- **UDP:** connectionless, unreliable, fast, minimal overhead. No handshake or acknowledgements. Protocol **17**. Used by DNS, DHCP, TFTP, streaming, gaming.
- Reliability costs speed; speed costs reliability. Pick per the application's needs.
- The handshake is also an attack surface: the **SYN flood** exhausts a server with half-open connections.

---

## 19. Learning Path 🗺️

```mermaid
graph LR
    P1["OSI / TCP-IP model"] --> P2["Ports & sockets"]
    P2 --> T["TCP vs UDP & 3-way handshake<br/>(this topic)"]
    T --> N1["HTTP / HTTPS"]
    T --> N2["DNS"]
    T --> N3["TLS handshake & congestion control"]
    T --> N4["SYN-flood & firewall filtering"]
```

---

## 📺 Video References & Resources

### Best Hindi Video
- **Title:** Lec-77: TCP vs UDP differences in Hindi
- **Channel:** Gate Smashers
- **Link:** https://www.youtube.com/watch?v=jJyXpMmXJI0
- **Approx duration:** ~10 min
- **Why recommended:** Gate Smashers is one of the most popular Hindi channels for computer networks; this lecture breaks down the TCP vs UDP differences clearly for exam prep. (real result)
- Handshake in Hindi search fallback: https://www.youtube.com/results?search_query=tcp+three+way+handshake+hindi+gate+smashers

### Best English Video
- **Title:** How TCP Really Works // Three-Way Handshake // TCP/IP Deep Dive
- **Channel:** Practical Networking
- **Link:** https://www.youtube.com/watch?v=rmFX1V49K8U
- **Approx duration:** ~15 min
- **Why recommended:** Practical Networking gives a clear, animated, packet-level walkthrough of the handshake — excellent for genuinely understanding what SYN/SYN-ACK/ACK do. (real result)
- **Alternate (security angle):** "Networking for Ethical Hackers — TCP, UDP, and the Three-Way Handshake" — NetworkChuck — https://www.youtube.com/watch?v=4Kho3Eeyx1U (~20 min) — great if you want the attacker's-eye view. (real result)

### Official Documentation & Deeper Reading
- **Cloudflare Learning Center** — What is TCP/IP? and UDP vs TCP explainers: https://www.cloudflare.com/learning/ddos/glossary/tcp-ip/
- **Cisco / learncisco** — TCP/IP Transport Layer & 3-way handshake: https://www.learncisco.net/courses/icnd-1/building-a-network/tcpip-transport-layer.html
- **GeeksforGeeks** — TCP 3-Way Handshake Process: https://www.geeksforgeeks.org/computer-networks/tcp-3-way-handshake-process/
- **Hands-on:** In **Wireshark**, filter with `tcp.flags.syn==1` and watch a real SYN → SYN-ACK → ACK when you open any website. In **Cisco Packet Tracer**, use Simulation mode to step through a TCP session packet by packet.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** At which OSI/TCP-IP layer do both TCP and UDP operate?

- A. Layer 3 (Network)
- B. Layer 4 (Transport)
- C. Layer 7 (Application)
- D. Layer 2 (Data Link)

<details><summary>Answer</summary>

**B.** Both TCP and UDP are Layer 4 (Transport Layer) protocols carrying application data over IP.

</details>

**Q2.** What are the three packets of the TCP three-way handshake, in order?

- A. ACK → SYN → SYN-ACK
- B. SYN → ACK → FIN
- C. SYN → SYN-ACK → ACK
- D. SYN-ACK → SYN → ACK

<details><summary>Answer</summary>

**C.** The handshake is SYN → SYN-ACK → ACK; after the final ACK the connection is established.

</details>

**Q3.** What are the protocol numbers for TCP and UDP in the IP header?

- A. TCP = 17, UDP = 6
- B. TCP = 6, UDP = 17
- C. TCP = 80, UDP = 53
- D. TCP = 1, UDP = 2

<details><summary>Answer</summary>

**B.** TCP is protocol number 6 and UDP is 17; these identify the Layer 4 protocol, not the application port.

</details>

**Q4.** Which of these is a typical UDP-based service?

- A. HTTP
- B. FTP
- C. DNS
- D. SMTP

<details><summary>Answer</summary>

**C.** DNS commonly uses UDP; HTTP, FTP, and SMTP are reliable, TCP-based services.

</details>

**Q5.** How big is the UDP header?

- A. 20+ bytes
- B. 8 bytes
- C. 4 bytes
- D. 40 bytes

<details><summary>Answer</summary>

**B.** UDP has a small 8-byte header (source port, destination port, length, checksum); TCP's is 20+ bytes.

</details>

### 🟡 Medium

**Q6.** Why is TCP considered reliable while UDP is not?

- A. TCP encrypts data and UDP does not
- B. TCP uses acknowledgements, sequencing, and checksums plus retransmission; UDP has only a checksum and no ACK/retransmission
- C. TCP runs at a higher layer than UDP
- D. UDP has no ports so it can't be tracked

<details><summary>Answer</summary>

**B.** TCP's acknowledgements, sequence numbers, checksums, and retransmission guarantee ordered error-checked delivery; UDP has only a checksum and never acknowledges or resends.

</details>

**Q7.** It is said the three-way handshake is "roughly 1.5 round trips." Why?

- A. Because it uses 1.5 packets
- B. Because three packets (SYN, SYN-ACK, ACK) equal about one and a half round trips before data can flow
- C. Because the server responds twice
- D. Because data is sent during the handshake

<details><summary>Answer</summary>

**B.** Three packets — SYN, SYN-ACK, ACK — amount to about 1.5 round trips of setup before any application data moves.

</details>

**Q8.** Why is UDP the right choice for a live video call rather than TCP?

- A. UDP guarantees every frame arrives in order
- B. A late retransmitted packet is useless in real time, so UDP's "skip it and move on" keeps the call live
- C. TCP cannot carry video data
- D. UDP encrypts the call automatically

<details><summary>Answer</summary>

**B.** In real-time media a late packet is worthless; UDP drops it and continues, whereas TCP would stall waiting to retransmit.

</details>

**Q9.** What is the "tradeoff" that TCP's reliability costs?

- A. It cannot use ports
- B. Higher latency/overhead from connection setup and retransmission
- C. It loses ordering
- D. It cannot detect corruption

<details><summary>Answer</summary>

**B.** The handshake, ACKs, and retransmission add latency and overhead — that overhead is exactly what buys reliability.

</details>

**Q10.** Which statement about UDP error handling is correct?

- A. UDP has no error checking at all
- B. UDP has a checksum to detect corruption but does not retransmit or acknowledge
- C. UDP retransmits corrupt datagrams automatically
- D. UDP reorders datagrams before delivery

<details><summary>Answer</summary>

**B.** UDP includes a checksum so it can detect (and drop) a corrupt datagram, but it never acknowledges or retransmits.

</details>

### 🔴 Difficult

**Q11.** A voice call is choppy but never freezes, while a file download hangs midway. Which protocol is each most likely using and why?

- A. Call = TCP (retransmits), download = UDP (drops)
- B. Both are TCP
- C. Call = UDP (drops late packets to stay real-time), download = TCP (stalls waiting to retransmit)
- D. Both are UDP

<details><summary>Answer</summary>

**C.** The call is UDP — it drops late packets so it glitches but never freezes; the download is TCP — it hangs while waiting to retransmit lost data but stays correct.

</details>

**Q12.** A server's connection table fills with half-open connections and legitimate users can't connect. What is happening and how do you defend?

- A. A UDP amplification attack; defend with sequence numbers
- B. A SYN flood — attackers send SYNs but never the final ACK; defend with SYN cookies, rate limiting, and firewall/IPS
- C. A checksum failure; defend with retransmission
- D. Head-of-line blocking; defend with larger windows

<details><summary>Answer</summary>

**B.** Unfinished SYNs leaving half-open connections is a SYN flood; mitigations include SYN cookies, connection rate limiting, and firewall/IPS protection.

</details>

**Q13.** Why are UDP-based services more prone to reflection/amplification DDoS abuse than TCP services?

- A. UDP uses larger headers that carry more payload
- B. UDP is connectionless and easy to spoof, whereas TCP's handshake makes source spoofing much harder
- C. UDP always runs on privileged ports
- D. TCP has no checksum so it drops spoofed packets

<details><summary>Answer</summary>

**B.** Because UDP is connectionless and its source is easy to spoof, it's abused in reflection/amplification attacks; TCP's handshake makes spoofing the source address much harder.

</details>

**Q14.** A firewall admin writes a rule allowing "port 53" without specifying protocol, intending to permit DNS. What subtle risk does the material warn about?

- A. Port 53 doesn't exist
- B. Rules must be written per protocol AND port; misunderstanding TCP vs UDP can block legitimate traffic or leave holes open
- C. DNS never uses port 53
- D. Firewalls cannot filter by port at all

<details><summary>Answer</summary>

**B.** The notes stress rules are per protocol and port (e.g. UDP/53); confusing TCP vs UDP leads to rules that either block legitimate traffic or leave holes.

</details>

**Q15.** During a security scan, TCP ports respond predictably to a SYN (revealing open ports via SYN-ACK), but UDP scanning is slow and unreliable. Why?

- A. UDP ports are always closed
- B. UDP is connectionless and doesn't respond predictably, so open/closed state is harder to infer, unlike the TCP handshake a SYN scan exploits
- C. TCP has no handshake to exploit
- D. UDP requires a full three-way handshake before responding

<details><summary>Answer</summary>

**B.** A TCP SYN scan exploits the handshake by watching for SYN-ACK; UDP is connectionless and doesn't respond predictably, making UDP scanning harder and slower.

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
