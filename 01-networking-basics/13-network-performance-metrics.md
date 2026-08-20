# Network Performance Metrics & Diagnostics 📊

> **In one line:** The numbers that tell you *how well* a network is actually moving data — how fast a packet's round trip is, how steady that timing is, how much capacity the link has, and how many packets go missing — plus the tools (`ping`, `traceroute`) you use to measure them.
> **Where it fits:** Learn before → OSI/TCP-IP model, IP addressing, ICMP, ports. Learn next → QoS, routing & routers, firewalls, network troubleshooting. Related → RTT, PING/ICMP, bandwidth, MTU.

| For exams | Difficulty | Prerequisites |
|-----------|-----------|---------------|
| Security+, Network+, CCNA | Beginner/Intermediate | OSI model, IP addressing, ICMP basics |

---

## 🧩 Why was this introduced?

"The internet is slow" is a complaint, not a diagnosis. To actually fix a network you need to turn vague feelings into measurable numbers.

A video call freezes. A file download crawls. A game "lags." All three feel the same to a user, but they can have completely different causes — one might be high delay, another might be an overloaded link running out of capacity, and the third might be packets getting dropped along the way. If you can't tell those apart, you're guessing.

Network performance metrics exist to give each of those problems its own number. Once you can say "latency is 240 ms and jitter is 90 ms," you know exactly which knob to turn. Diagnostic tools like **PING** and **traceroute** exist to *collect* those numbers on demand, from any machine, without special hardware.

> 🔑 **Key idea:** A metric turns "it feels slow" into "here's the number, and here's what it means."

---

## 📖 What is it?

Network performance is described by a small set of standard metrics. The source guide defines several of these directly, and they're preserved here word-for-fact:

> **Understanding the following metrics is crucial for evaluating network performance:**

| Metric | Definition (as taught) |
|--------|------------------------|
| **Bandwidth** | The maximum rate at which data can be transferred over a network link, typically measured in bits per second (bps). It represents the capacity of the connection. |
| **Delay (Latency)** | The time taken for a signal to travel from the source to the destination across a network. High latency can result in slow network responses. |
| **Reliability** | The consistency and dependability of a network path, indicating the likelihood of successful data transmission without errors. |
| **Load** | The amount of data being carried by a network path at any given time. High load can lead to congestion and increased latency. |
| **MTU (Maximum Transmission Unit)** | The largest size of a packet that can be transmitted over a network medium. Understanding MTU is important for optimizing data transfer and avoiding fragmentation. |
| **Bandwidth-Delay product** | Refers to the amount of data that can be transferred over a network connection in a given period. Higher bandwidth allows more data to be transmitted, enabling faster downloads and uploads. |
| **Latency** | Refers to the time taken for data to travel from the source to the destination. Lower latency indicates faster transmission. Factors affecting latency include network congestion, physical distance, and the type of transmission medium. |

Two tools sit alongside these metrics because they're how you measure them:

- **PING** — a network utility that uses the **Internet Control Message Protocol (ICMP)** to test the reachability of a host on an IP network. It sends an echo-request packet to the target host and waits for an echo reply, measuring the time it takes for the round trip. This helps determine the **latency** and **availability** of the host.
- **RTT (Round Trip Time)** — the time it takes for a packet to travel from the source to the destination *and back*. It's a key metric to measure network performance and latency. Ping reports RTT, not one-way delay.

We'll also introduce two metrics the source implies but doesn't name explicitly, because you'll meet them in every real troubleshooting session:

- **Jitter** — the *variation* in latency over time. If packets arrive 20 ms, 22 ms, 19 ms apart, jitter is low; if it's 20 ms, 120 ms, 15 ms, jitter is high.
- **Packet loss** — the percentage of packets sent that never arrive (or whose reply never comes back). Even 1–2% loss can wreck a voice or video call.
- **Throughput** — the *actual* data rate you get in practice, as opposed to bandwidth, which is the *maximum* the link could theoretically carry.

> 📝 **Note:** The source guide lists "Latency" twice (once as "Delay (Latency)" and once on its own). That's intentional in the original and kept here — treat *delay* and *latency* as the same idea: time for data to travel source → destination.

---

## ⭐ Why is it important?

For a networking or security professional, these metrics are the vocabulary of the job:

- **Troubleshooting:** You can't fix what you can't measure. Ping + traceroute + the right metric tells you *where* and *what kind* of problem you have.
- **SLAs and contracts:** Internet and cloud providers promise specific latency, uptime, and loss figures. You verify those with exactly these numbers.
- **Application design:** A voice-over-IP app tolerates some loss but hates jitter; a file transfer tolerates jitter but hates loss. Knowing the metrics shapes how you build and tune.
- **Security signal:** A sudden spike in latency and packet loss can be the fingerprint of a denial-of-service attack or a saturated link. ICMP echo behavior is also a scanning/mapping technique attackers use.

---

## ⚙️ How does it work?

Measuring a network breaks into two questions: *is the host reachable, and how long is the round trip?* (ping), and *what path does traffic take, and where does it slow down?* (traceroute).

**PING** works like sonar:

1. Your machine builds an **ICMP echo-request** packet addressed to the target's IP.
2. It stamps the send time and puts the packet on the wire.
3. The target, if reachable and configured to reply, sends back an **ICMP echo-reply**.
4. Your machine records the arrival time. The difference is the **RTT** for that packet.
5. Ping repeats this several times, then summarizes: min / average / max RTT, and the percentage of replies lost (**packet loss**). The spread between those RTT values hints at **jitter**.

**TRACEROUTE** maps the path hop by hop by abusing the **TTL (Time To Live)** field in the IP header:

1. It sends a probe with **TTL = 1**. The first router decrements TTL to 0, drops the packet, and returns an ICMP "Time Exceeded" message — revealing router #1.
2. It sends another probe with **TTL = 2**, learning router #2. Then TTL = 3, and so on.
3. Each hop is probed a few times so you see per-hop RTT.
4. It stops when a probe reaches the destination (which replies differently) or hits a maximum hop count.

> 💡 **Tip:** Ping answers "can I reach it, and how fast?" Traceroute answers "*which hop* is the problem?" Use ping first, traceroute when ping looks bad.

---

## 🔬 Internal Working

**ICMP inside the packet.** PING rides on ICMP, which sits directly on top of IP (it is not TCP or UDP). An ICMP echo-request carries a **type** field (8 for request, 0 for reply), a **code**, a **checksum**, an **identifier**, and a **sequence number**. The sequence number is what lets ping notice a *missing* reply — if it sends sequence 1–5 and only 1, 2, 4, 5 come back, sequence 3 was lost, and that's 20% packet loss.

**How RTT is really measured.** The sender records a timestamp when the echo-request leaves and compares it to when the matching reply arrives. Because the same identifier + sequence number appear in the reply, the sender can pair each reply to its request even when many are in flight. RTT includes *everything* in between: propagation delay over distance, queuing delay in busy routers, processing delay, and transmission delay.

**Where the delay comes from (the four components of latency):**

| Delay type | Cause |
|------------|-------|
| Propagation delay | Physical distance ÷ speed of signal in the medium (fiber, copper, radio). Sydney to London simply *takes time*. |
| Transmission delay | Time to push all the bits of a packet onto the link — depends on packet size and link speed. |
| Queuing delay | Time a packet waits in a router's buffer behind other packets. This is what **load** turns into felt latency. |
| Processing delay | Time a device spends inspecting headers and deciding where to forward. |

**Jitter, mechanically.** If every packet took the same route through empty routers, RTT would be nearly constant. In the real world, queuing delay changes moment to moment as **load** rises and falls, so successive packets experience different delays. That variation *is* jitter.

**MTU and fragmentation.** The **MTU** caps how big one packet can be on a given link. If a packet is larger than the next link's MTU, it must be fragmented (split) or dropped — both hurt performance, which is why MTU matters for tuning.

**Bandwidth-Delay Product (BDP).** BDP = bandwidth × round-trip delay. It's the amount of data "in flight" on the link at any instant — a long, fat pipe (high bandwidth, high latency, like a satellite link) can hold a lot of unacknowledged data, which is why TCP window sizing depends on it.

> 🔑 **Key idea:** Bandwidth is the *width* of the pipe; latency is the *length* of the pipe. BDP is how much water is inside the pipe right now.

---

## 🧱 Components

- **PING / ICMP echo:** reachability + RTT + loss on a single path (there-and-back).
- **Traceroute / TTL probing:** per-hop path discovery and per-hop RTT.
- **RTT (Round Trip Time):** the there-and-back time; what ping actually reports.
- **Latency (one-way delay):** source → destination time; roughly half of RTT on a symmetric path, but paths are often *asymmetric* so it's not always exactly half.
- **Jitter:** variation in latency between packets.
- **Bandwidth:** maximum theoretical capacity of the link (bps).
- **Throughput:** actual achieved data rate.
- **Packet loss:** percentage of packets that never make it.
- **Load:** how much traffic the path is carrying now — the driver of queuing delay.
- **Reliability:** how consistently the path delivers without errors.
- **MTU:** largest packet a medium can carry without fragmentation.
- **Bandwidth-Delay Product:** data in flight = bandwidth × delay.

---

## 🌐 Real-World Example

You're on a video call from a home office in Bangalore to a colleague in London, and your video keeps freezing while your audio stays clear-ish. You open a terminal.

**Ping the meeting server:**

```
$ ping meet.example.com
PING meet.example.com (203.0.113.45): 56 data bytes
64 bytes from 203.0.113.45: icmp_seq=0 ttl=54 time=142 ms
64 bytes from 203.0.113.45: icmp_seq=1 ttl=54 time=139 ms
64 bytes from 203.0.113.45: icmp_seq=2 ttl=54 time=310 ms
request timeout for icmp_seq=3
64 bytes from 203.0.113.45: icmp_seq=4 ttl=54 time=155 ms

--- meet.example.com ping statistics ---
5 packets transmitted, 4 packets received, 20.0% packet loss
round-trip min/avg/max/stddev = 139/186/310/71 ms
```

**How to read this:**

- **Latency (RTT):** average 186 ms. Over 150 ms starts to feel laggy on a live call.
- **Jitter:** look at the spread — 142, 139, **310**, 155 ms. The `stddev = 71 ms` is high; that jumpiness is jitter, and it's exactly what makes video stutter.
- **Packet loss:** `20.0% packet loss` (seq 3 timed out). That's severe — one in five packets gone.
- **Verdict:** high jitter + real loss = a congested or unstable path. Audio survives (it buffers and tolerates loss better); video doesn't.

**Now find *where* it breaks:**

```
$ traceroute meet.example.com
traceroute to meet.example.com (203.0.113.45), 30 hops max
 1  192.168.1.1        1.2 ms   1.1 ms   1.3 ms      <- home router, fine
 2  100.64.0.1        11 ms    10 ms    12 ms        <- ISP edge, fine
 3  10.20.30.1        14 ms    13 ms    15 ms
 4  * * *                                            <- hop not responding (may just not reply)
 5  198.51.100.9     185 ms   290 ms   140 ms        <- jump + wild swings start HERE
 6  198.51.100.20    188 ms   305 ms   150 ms
 7  203.0.113.45     190 ms   142 ms   300 ms        <- destination
```

**How to read this:** hops 1–3 are clean and fast. The latency and the wild per-hop variation appear at **hop 5**, and everything after it inherits the problem. That congested link (likely a saturated international transit hop) is your culprit — not your home Wi-Fi, and not the destination server.

> ⚠️ **Warning:** A `* * *` hop does **not** always mean a problem. Many routers are configured to *not* reply to the TTL-expired probes (or rate-limit ICMP) yet still forward your real traffic. Only worry when high latency/loss *persists* from a hop onward to the destination.

---

## 🪜 Step-by-Step Workflow (diagnosing a slow connection)

1. **Confirm reachability:** `ping <host>` — do you get replies at all?
2. **Read the RTT:** check min/avg/max. Is average latency acceptable for the app?
3. **Read the loss:** any packets lost? Even a few percent matters for real-time apps.
4. **Read the jitter:** is the RTT spread / stddev large? That's your variation.
5. **If ping is bad, run traceroute:** `traceroute <host>` (or `tracert` on Windows).
6. **Find the first bad hop:** the hop where latency/loss jumps and *stays* bad through the destination.
7. **Classify the problem:** local (hops 1–2), your ISP, or a distant transit/destination network.
8. **Test capacity if needed:** a speed test compares **throughput** against your paid **bandwidth**.
9. **Act:** if it's local, fix Wi-Fi/cabling/load; if it's the ISP or beyond, escalate with your captured numbers as evidence.

---

## 📉 Diagram

**1. Ping — the ICMP echo round trip (this is what RTT measures):**

```mermaid
sequenceDiagram
    participant S as Source (you)
    participant N as Network path
    participant D as Destination host
    Note over S: t0 — stamp send time
    S->>N: ICMP echo-request (type 8, seq=1)
    N->>D: forwarded across hops
    D->>N: ICMP echo-reply (type 0, seq=1)
    N->>S: forwarded back
    Note over S: t1 — reply arrives<br/>RTT = t1 - t0
    Note over S,D: No reply before timeout = packet loss for that seq
```

**2. Traceroute — TTL trick reveals each hop:**

```mermaid
flowchart LR
    A["Source"] -->|"probe TTL=1"| R1["Router 1"]
    R1 -.->|"TTL=0: Time Exceeded"| A
    A -->|"probe TTL=2"| R1b["Router 1"]
    R1b --> R2["Router 2"]
    R2 -.->|"TTL=0: Time Exceeded"| A
    A -->|"probe TTL=3"| R3["... Router 3"]
    R3 --> D["Destination"]
    D -.->|"reaches host: replies"| A
```

**3. How the metrics relate (pipe mental model):**

```mermaid
graph TD
    L["Link"] --> BW["Bandwidth<br/>(max capacity, bps)"]
    L --> LAT["Latency / RTT<br/>(delay, ms)"]
    BW --> TP["Throughput<br/>(actual rate achieved)"]
    LAT --> JIT["Jitter<br/>(variation in latency)"]
    LOAD["Load / congestion"] --> LAT
    LOAD --> LOSS["Packet loss<br/>(dropped packets, %)"]
    BW --> BDP["Bandwidth-Delay Product<br/>= bandwidth x delay"]
    LAT --> BDP
```

---

## 🔀 Comparison table(s)

**The metrics that get confused, side by side:**

| Metric | What it measures | Unit | Good = | Hurts most | Analogy |
|--------|------------------|------|--------|------------|---------|
| **Bandwidth** | Max capacity of the link | bits/sec (Mbps, Gbps) | Higher | Big downloads | Width of the pipe |
| **Throughput** | Actual rate you achieve | bits/sec | Higher (near bandwidth) | Big downloads | Water actually flowing |
| **Latency (RTT)** | Time for a round trip | milliseconds (ms) | Lower | Gaming, VoIP, trading | Length of the pipe |
| **Jitter** | Variation in latency | milliseconds (ms) | Lower | Voice/video calls | Uneven water pressure |
| **Packet loss** | Packets that never arrive | percent (%) | Lower (near 0) | Voice, video, real-time | Leaks in the pipe |
| **Reliability** | Consistency of delivery | qualitative / % | Higher | Everything | Pipe that doesn't randomly break |

**Bandwidth vs Throughput (the single most common mix-up):**

| | Bandwidth | Throughput |
|---|-----------|------------|
| Meaning | Theoretical **maximum** capacity | **Actual** delivered rate |
| Fixed or variable? | Fixed by the link/plan | Varies with load, loss, distance, protocol overhead |
| You buy… | Bandwidth (e.g., "1 Gbps plan") | You *experience* throughput |
| Example | Pipe rated for 1 Gbps | You measure 640 Mbps on a speed test |

> 🎯 **Exam:** If asked "why is my throughput lower than my bandwidth?" the answer involves overhead, congestion/load, latency limiting TCP windows, and packet loss forcing retransmits.

**Latency vs Jitter (also confused):**

| | Latency | Jitter |
|---|---------|--------|
| Is | The delay itself | The *variation* in that delay |
| Example | Every packet takes 40 ms | Packets take 40, 120, 35, 90 ms |
| Kills | Responsiveness | Smoothness of streams |

---

## 🛡️ Security Perspective

- **ICMP as a mapping tool:** Attackers use `ping` and `ping sweeps` to discover which hosts are alive on a network before attacking them. Traceroute reveals the internal path and device layout. This is why many organizations block or rate-limit inbound ICMP at the perimeter.
- **DoS/DDoS detection:** A sudden, sustained spike in latency and packet loss with no config change is a classic denial-of-service signature — the link or target is being saturated (**load** pushed to the limit).
- **ICMP-based attacks:** Historic examples include the *Ping of Death* (oversized/malformed ICMP packets) and *Smurf* attacks (spoofed broadcast ICMP amplification). Modern stacks are hardened, but ICMP abuse and *ICMP tunneling* (smuggling data inside echo payloads to bypass firewalls) remain real concerns.
- **Best practices:** Rate-limit rather than fully block ICMP (fully blocking breaks Path MTU Discovery and legitimate diagnostics), monitor baseline latency/loss so anomalies stand out, and treat unexplained metric spikes as a security event, not just a performance one.

> ⚠️ **Warning:** Blocking *all* ICMP can silently break MTU discovery and leave you with mysterious hangs on large packets. Rate-limit, don't blanket-drop.

---

## ✅ Advantages

- Turns subjective "it's slow" complaints into hard, comparable numbers.
- `ping` and `traceroute` are built into virtually every OS — no special tooling.
- Lets you pinpoint *where* a fault is (local vs ISP vs remote) and *what kind* it is.
- Enables SLA verification and objective escalation with evidence.

## 🚧 Limitations

- **ICMP can be deprioritized or blocked:** a router may show high ping RTT or `* * *` while forwarding real traffic just fine — ICMP results aren't always representative.
- **Ping gives RTT, not one-way latency:** asymmetric paths mean one-way delay isn't simply half of RTT.
- **Traceroute paths can be misleading:** load balancing means different probes may take different paths; the displayed hops are a snapshot, not a guarantee.
- **A single ping is a poor sample:** you need many probes over time to judge jitter and intermittent loss.

---

## ❓ Common Misconceptions

- **"More bandwidth fixes lag."** No. Lag is *latency/jitter*; adding capacity doesn't shorten distance or empty queues. A 1 Gbps satellite link still has huge latency.
- **"Ping time is one-way latency."** It's the *round trip* (RTT). One-way is roughly half only on symmetric paths.
- **"A `* * *` hop in traceroute means that router is down."** Often it just isn't replying to probes while still forwarding traffic normally.
- **"0% packet loss means a perfect connection."** You can have zero loss and still have crippling latency or jitter.
- **"Throughput equals bandwidth."** Throughput is what you *actually get*; it's almost always below the rated bandwidth.
- **"High latency and low bandwidth are the same problem."** They're independent axes — you can have any combination of the two.

---

## 🎓 Interview Questions

**Beginner**

- *What does `ping` measure?* — Reachability of a host plus RTT (round-trip time) and packet loss, using ICMP echo-request/reply.
- *What protocol does ping use?* — ICMP (not TCP or UDP), riding directly on IP.
- *Difference between bandwidth and latency?* — Bandwidth is capacity (how much per second); latency is delay (how long a packet takes to travel). Pipe width vs pipe length.

**Intermediate**

- *Bandwidth vs throughput?* — Bandwidth is the theoretical max; throughput is the actual achieved rate, lowered by overhead, congestion, loss, and latency.
- *What is jitter and which apps care?* — Variation in latency; VoIP and video conferencing suffer most because they need packets to arrive at steady intervals.
- *How does traceroute work?* — It sends probes with increasing TTL; each router that decrements TTL to 0 returns an ICMP "Time Exceeded," revealing hops one at a time.

**Scenario-based**

- *A video call is choppy but a download is full-speed. What's wrong?* — Almost certainly jitter and/or packet loss, not bandwidth. Ping to check RTT spread and loss; the link has capacity (download proves it) but unstable timing.
- *Ping shows 2% loss and traceroute shows `* * *` at hop 6, but the destination still replies with good times. Is hop 6 the problem?* — Probably not; that router likely just rate-limits/ignores ICMP probes while forwarding fine. Judge by whether latency/loss *persists to the destination*, which here it doesn't.
- *Users report the internet is "down" but you can ping external IPs successfully. Next step?* — Likely a DNS problem, not connectivity. Ping by IP works, so test name resolution (`nslookup`/`dig`).

---

## 🎓 Certification Notes

- **Security+:** Focus on ICMP's role in reconnaissance (ping sweeps), DoS signatures (latency/loss spikes), and why ICMP is often filtered. Know that performance anomalies can be security indicators.
- **Network+:** Know the metric definitions cold — bandwidth, latency, jitter, throughput, packet loss — and the tools: `ping`, `traceroute`/`tracert`, `pathping`/`mtr`. Understand MTU and fragmentation, and the bandwidth-delay product concept.
- **CCNA:** Emphasis on latency components (propagation, transmission, queuing, processing), how load/congestion creates queuing delay, QoS as the fix for jitter-sensitive traffic, and reading `ping`/`traceroute` output on Cisco IOS.

---

## 🧠 Memory Trick

**"Ping Says Round-Trips Just Lose Bytes, Throttled."** — the metric checklist in one line:

- **P**ing → reachability
- **S**tddev/spread → **Jitter**
- **R**ound-**T**rip → **RTT / latency**
- **L**ose → **packet Loss**
- **B**ytes → **Bandwidth** (capacity)
- **T**hrottled → **Throughput** (actual)

And for the pipe: **Bandwidth = width, Latency = length, Jitter = wobble, Loss = leaks.**

---

## 📌 Summary

- **PING** uses **ICMP** echo-request/reply to test reachability and measure **RTT** (round-trip time) and **packet loss**.
- **RTT** is the there-and-back time; **latency** is the source→destination delay (roughly half of RTT on symmetric paths).
- **Bandwidth** = max capacity; **throughput** = actual achieved rate — they're not the same.
- **Jitter** = variation in latency; the enemy of voice/video.
- **Packet loss** = percentage of packets that never arrive; even small amounts hurt real-time traffic.
- **Load** drives **queuing delay**, which is felt as higher latency and jitter; **MTU** caps packet size; **BDP** = bandwidth × delay = data in flight.
- **Traceroute** uses the **TTL** trick to reveal each hop and find *where* a path degrades.
- Read output as a set: reachability → RTT → loss → jitter → then locate the bad hop.

---

## 🗺️ Learning Path

```mermaid
graph LR
    A["OSI / TCP-IP model"] --> B["IP addressing & ICMP"]
    B --> C["This topic:<br/>Network Performance Metrics & Diagnostics"]
    C --> D["QoS & traffic shaping"]
    C --> E["Routing & routers"]
    C --> F["Network troubleshooting & security monitoring"]
```

---

## 📺 Video References & Resources

### Best Hindi Video
- **Title:** Bandwidth, Latency, Jitter & Packet Loss (networking metrics) — Hindi
- **Channel:** Gate Smashers / Technical Sagar (well-known Hindi CS teachers)
- **Link (search — no single verified video surfaced):** [YouTube search: network performance metrics Hindi](https://www.youtube.com/results?search_query=bandwidth+latency+jitter+packet+loss+networking+hindi)
- **Approx duration:** ~10–15 min
- **Why recommended:** These channels cover networking metrics clearly in Hindi; use the search link and pick the most-viewed recent result, since no specific matching video was confirmed in search results.

### Best English Video
- **Title:** What is Latency, Packet Loss, and Jitter?
- **Channel:** (YouTube — appears in current search results)
- **Link:** https://www.youtube.com/watch?v=BZFMKvvRkeY
- **Approx duration:** ~5–8 min
- **Why recommended:** Directly covers the three metrics beginners confuse most (latency, packet loss, jitter) with plain explanations. Verified present in search results.
- **Alternative (search):** [YouTube search: bandwidth vs throughput latency explained](https://www.youtube.com/results?search_query=bandwidth+vs+throughput+latency+jitter+explained) — for a bandwidth-vs-throughput focused walkthrough (channels like Practical Networking / PowerCert).

### Official Documentation & Deeper Reading
- **Cloudflare Learning Center** — "What is latency?" and "What is jitter?" — clear vendor-neutral explanations.
- **Cisco** — networking fundamentals docs on latency, bandwidth, throughput, and QoS.
- **Wireshark documentation** — capturing and analyzing round-trip times and retransmissions.
- **Kentik Kentipedia** — [Understanding Latency, Packet Loss, and Jitter](https://www.kentik.com/kentipedia/understanding-latency-packet-loss-and-jitter-in-networking/).
- **Baeldung on Computer Science** — [How to Describe Network Performance](https://www.baeldung.com/cs/bandwidth-packet-loss-latency-jitter).
- **Hands-on idea:** In a terminal, run `ping 8.8.8.8` and `traceroute 8.8.8.8` (`tracert` on Windows). Note the avg RTT, the RTT spread (jitter), and any loss. Then try `mtr 8.8.8.8` (Linux/macOS) which combines ping + traceroute live. In **Wireshark**, filter on `icmp` to watch echo-request/reply pairs and read the time delta yourself.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What protocol does `ping` use?

- A. TCP
- B. UDP
- C. ICMP
- D. ARP

<details><summary>Answer</summary>

**C.** Ping uses ICMP (Internet Control Message Protocol) echo-request/reply, riding directly on IP — not TCP or UDP.

</details>

**Q2.** What does RTT stand for?

- A. Real Transmission Time
- B. Round Trip Time
- C. Route Transit Time
- D. Rate Throttle Threshold

<details><summary>Answer</summary>

**B.** RTT = Round Trip Time, the time for a packet to travel to the destination and back — what ping reports.

</details>

**Q3.** Bandwidth is defined as which of the following?

- A. The actual delivered data rate
- B. The maximum rate at which data can be transferred over a link
- C. The variation in latency
- D. The percentage of packets lost

<details><summary>Answer</summary>

**B.** Bandwidth is the maximum (theoretical) capacity of the link, in bits per second; throughput is the actual achieved rate.

</details>

**Q4.** What is jitter?

- A. The total round-trip delay
- B. The variation in latency over time
- C. The maximum packet size
- D. The number of hops to a destination

<details><summary>Answer</summary>

**B.** Jitter is the variation in latency between packets; steady arrival = low jitter, erratic arrival = high jitter.

</details>

**Q5.** What does MTU stand for and cap?

- A. Maximum Transmission Unit — the largest packet size a medium can carry
- B. Minimum Transfer Utility — the smallest useful packet
- C. Median Transit Uptime — average link availability
- D. Multi-Threaded Uplink — parallel link capacity

<details><summary>Answer</summary>

**A.** MTU (Maximum Transmission Unit) is the largest packet a medium can carry without fragmentation.

</details>

### 🟡 Medium

**Q6.** How does traceroute discover each hop along a path?

- A. By flooding ARP requests
- B. By incrementing the TTL field so each router in turn returns an ICMP Time Exceeded
- C. By reading the CAM table of each switch
- D. By sending TCP SYN packets to port 80

<details><summary>Answer</summary>

**B.** Traceroute increments TTL (1, 2, 3...); each router that decrements TTL to 0 returns an ICMP "Time Exceeded," revealing one hop at a time.

</details>

**Q7.** Why is throughput usually lower than bandwidth?

- A. Because bandwidth is always overstated by ISPs
- B. Because of overhead, congestion/load, latency limiting TCP windows, and packet loss forcing retransmits
- C. Because throughput measures one-way delay
- D. Because MTU is too large

<details><summary>Answer</summary>

**B.** Throughput is the actual delivered rate, dropped below the theoretical bandwidth by protocol overhead, congestion, latency-limited TCP windows, and retransmissions.

</details>

**Q8.** Which application characteristic makes jitter especially harmful?

- A. Applications that download large files in bulk
- B. Applications needing packets to arrive at steady intervals, like VoIP and video
- C. Applications that tolerate any delay
- D. Applications using only UDP for reliability

<details><summary>Answer</summary>

**B.** Real-time streams (VoIP, video conferencing) need steadily-timed packets, so variation in delay (jitter) causes stutter even when average latency is fine.

</details>

**Q9.** Which delay component does high network load most directly increase?

- A. Propagation delay
- B. Transmission delay
- C. Queuing delay
- D. Processing delay

<details><summary>Answer</summary>

**C.** Load fills router buffers, so packets wait longer in queues — queuing delay is what load turns into felt latency (and jitter).

</details>

**Q10.** The Bandwidth-Delay Product (BDP) represents what?

- A. The maximum packet size on a link
- B. The amount of data "in flight" on the link at any instant (bandwidth × round-trip delay)
- C. The percentage of packets lost per second
- D. The number of hops times the latency

<details><summary>Answer</summary>

**B.** BDP = bandwidth × round-trip delay = the data in flight; it's why TCP window sizing depends on long, fat pipes.

</details>

### 🔴 Difficult

**Q11.** A video call is choppy but a file download runs at full speed. What is the most likely cause?

- A. Insufficient bandwidth
- B. Jitter and/or packet loss, not bandwidth
- C. An MTU mismatch
- D. A DNS failure

<details><summary>Answer</summary>

**B.** The full-speed download proves the link has capacity; choppy real-time video points to jitter and/or packet loss (unstable timing), not a bandwidth shortage.

</details>

**Q12.** Ping shows 2% loss and traceroute shows `* * *` at hop 6, yet the destination replies with good times. Is hop 6 the problem?

- A. Yes, hop 6 is clearly down
- B. Probably not — that router likely rate-limits/ignores ICMP probes while forwarding fine; loss doesn't persist to the destination
- C. Yes, because any `* * *` means a dead router
- D. Cannot tell without checking bandwidth

<details><summary>Answer</summary>

**B.** A `* * *` hop often just means the router doesn't reply to probes; judge by whether latency/loss *persists to the destination*, which here it doesn't.

</details>

**Q13.** Users say "the internet is down," but you can ping external IPs successfully. What is the likely issue and next step?

- A. Bandwidth exhaustion; buy more capacity
- B. A DNS problem; test name resolution with nslookup/dig
- C. High MTU; lower it
- D. A routing loop; reboot the router

<details><summary>Answer</summary>

**B.** Pinging IPs works, so connectivity is fine — the failure is likely name resolution (DNS). Test with nslookup/dig.

</details>

**Q14.** Why is fully blocking all ICMP at the perimeter risky?

- A. It stops all TCP traffic
- B. It can silently break Path MTU Discovery and legitimate diagnostics
- C. It increases bandwidth costs
- D. It disables the CAM table

<details><summary>Answer</summary>

**B.** Blanket-dropping ICMP breaks Path MTU Discovery and diagnostics; the guidance is to rate-limit ICMP rather than fully block it.

</details>

**Q15.** A sudden sustained spike in latency and packet loss with no config change is a classic signature of what?

- A. A DNS cache refresh
- B. A denial-of-service attack saturating the link/target (load pushed to the limit)
- C. An MTU renegotiation
- D. Normal diurnal traffic

<details><summary>Answer</summary>

**B.** Unexplained, sustained latency + loss spikes are a classic DoS/DDoS signature as load saturates the link or target; treat it as a security event, not just performance.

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
