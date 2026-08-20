# Ports & Common Protocols 🚪

> **In one line:** A port is a numbered software endpoint that lets one device run many network services at once and tells incoming traffic which application it belongs to.
> **Where it fits:** Learn before → IP addressing, TCP vs UDP, the OSI/TCP-IP model. Learn next → firewalls & ACLs, NAT/PAT, network scanning. Related → sockets, DNS, application-layer protocols.

| For exams | Difficulty | Prerequisites |
|-----------|-----------|---------------|
| Security+, Network+, CCNA | Beginner/Intermediate | IP addressing, TCP/UDP, OSI model |

---

## 🧩 Why was this introduced?

A single computer with one IP address usually runs many network services at the same time — a web server, an email service, a remote-login service, and more. If traffic arrived carrying only the destination IP address, the operating system would have no way to know *which* of those services a given packet was meant for.

Ports solve that. A port is a number that acts like an apartment number inside a building. The IP address gets the packet to the right building (the host); the port number gets it to the right apartment (the specific service or application). Without ports, one IP could effectively host only one service at a time.

> 🔑 **Key idea:** IP address = *which machine*. Port number = *which service on that machine*.

---

## 📖 What is it?

The word **port** can mean two very different things, and mixing them up is a classic beginner error.

> **Port:** *can refer to:*
>
> - **Physical Port:** The physical interface on a network device (e.g., an Ethernet port, a USB port, a console port). It's the metal socket you plug a cable into.
> - **Logical Port:** A software-defined endpoint used to identify specific services or applications on a device (e.g., port 80 for HTTP, port 443 for HTTPS). It's a number, not a piece of hardware.

This topic is mostly about **logical ports** — the transport-layer port numbers used by TCP and UDP.

A **logical port** is a 16-bit number, so its value ranges from **0 to 65535** (that's 2¹⁶ = 65,536 possible values). Both TCP and UDP carry a source port and a destination port in their headers. Together with the IP addresses and the protocol, a port forms part of a **socket** — the unique combination that identifies one end of a network conversation.

A **protocol** is the agreed set of rules two systems follow to communicate. Most well-known application protocols are conventionally reached at a fixed, standard port number so clients know where to knock without being told.

> 📝 **Note:** A port number is *not* fixed by law — it's a convention. HTTP *usually* runs on 80, but a server can be configured to serve HTTP on port 8080 or any other port. The standard numbers exist so clients have a sensible default.

---

## ⭐ Why is it important?

- **Multiplexing:** Ports let one host run and expose many services simultaneously over a single IP.
- **Traffic direction:** The OS uses the destination port to hand each packet to the correct process.
- **Firewalls & security:** Almost every firewall rule, ACL, and NAT/PAT mapping is written in terms of ports. You can't secure or troubleshoot a network without knowing them.
- **Diagnostics:** Tools like `netstat`, `ss`, `nmap`, and Wireshark all report and filter by port. Recognizing that "port 22 is open" means SSH is a core skill.
- **Exams:** The common-ports table below is one of the most heavily tested facts on Security+, Network+, and CCNA.

---

## ⚙️ How does it work?

1. A **server** process starts and **binds** (listens) on a specific well-known port — for example, a web server listens on TCP **80**.
2. A **client** wanting that service sends a packet to `serverIP:80`. The client picks its *own* source port from the high (dynamic/ephemeral) range, e.g. 51000.
3. The packet's transport header carries both **destination port 80** and **source port 51000**.
4. The server's OS sees destination port 80, matches it to the listening web-server process, and delivers the data.
5. The server replies, swapping the ports: its packets go to `clientIP:51000`.
6. That four-part tuple — **client IP + client port + server IP + server port** — uniquely identifies the connection, so thousands of clients can talk to port 80 at once without confusion.

---

## 🔬 Internal Working

Every TCP and UDP header begins with two 16-bit fields: **Source Port** and **Destination Port**.

```
TCP/UDP header (first 32 bits)
+------------------+------------------+
|  Source Port     | Destination Port |
|   (16 bits)      |   (16 bits)      |
+------------------+------------------+
```

- The OS maintains a **socket table** mapping (protocol, local IP, local port, remote IP, remote port) to the owning process.
- When a segment arrives, the kernel looks up that tuple. If a process is listening on the destination port, the data is queued to it; if nothing is listening, TCP typically replies with an **RST** (reset) and UDP replies with an **ICMP port-unreachable** message.
- **TCP ports and UDP ports are independent number spaces.** TCP port 53 and UDP port 53 are different endpoints. DNS actually uses *both* (UDP 53 for normal queries, TCP 53 for large responses/zone transfers).

> 💡 **Tip:** "Open port" simply means a process is listening and accepting connections there. "Closed port" means nothing is listening. "Filtered" (in nmap terms) means a firewall is dropping the probe so you can't tell.

---

## 🗂️ Components — the three port ranges

IANA (the Internet Assigned Numbers Authority) divides the 0–65535 range into three blocks:

| Range | Name | Values | Who uses it |
|-------|------|--------|-------------|
| **Well-known ports** | System ports | **0 – 1023** | Standard, widely used services (HTTP 80, HTTPS 443, SSH 22). Binding to these usually needs admin/root privileges. |
| **Registered ports** | User ports | **1024 – 49151** | Ports registered by software vendors for their applications (e.g. MySQL 3306, RDP 3389). |
| **Dynamic / private ports** | Ephemeral ports | **49152 – 65535** | Temporary source ports the OS hands out to client connections. Not reserved for any service. |

> 🎯 **Exam:** Memorize the two boundaries: **1023** ends well-known, **49151** ends registered. The dynamic/ephemeral range is where a client's *source* port comes from.

---

## 🏢 Real-World Example

You open your laptop at the office and type `https://mail.company.com` into your browser.

1. DNS resolves the name to `203.0.113.10` using **UDP port 53**.
2. Your browser opens a connection to `203.0.113.10:443` (HTTPS). Your laptop picks an ephemeral source port, say `52310`.
3. At the same time your mail client is syncing over **IMAP (143)** and your remote-desktop session to a lab machine is running on **RDP (3389)**.
4. All three conversations share your one IP address. The destination ports (443, 143, 3389) keep them cleanly separated on the servers, and your distinct source ports keep the replies sorted on your laptop.

The company firewall, meanwhile, is configured to *allow outbound* 443/143/53 but *block* inbound 3389 from the Internet — all expressed in port numbers.

---

## 🧭 Step-by-Step Workflow

1. **Server binds** to a well-known/registered port and listens.
2. **Client resolves** the server name to an IP (often via DNS/UDP 53).
3. **Client allocates** an ephemeral source port from 49152–65535.
4. **Client sends** the first packet to `serverIP:<well-known port>`.
5. For TCP: the **three-way handshake** (SYN → SYN-ACK → ACK) establishes the connection on that port pair.
6. **Data flows**, with the OS on each side using the port fields to route bytes to the right process.
7. **Connection closes** (TCP FIN/ACK) and the ephemeral port is freed for reuse.

---

## 📊 Diagram

```mermaid
flowchart LR
  subgraph Client["Client 198.51.100.5"]
    B["Browser<br/>src port 52310"]
    M["Mail client<br/>src port 52311"]
  end
  subgraph Server["Server 203.0.113.10 (one IP, many services)"]
    W["Web service<br/>listens :443"]
    I["IMAP service<br/>listens :143"]
    S["SSH service<br/>listens :22"]
  end
  B -->|"dst :443"| W
  M -->|"dst :143"| I
  W -.reply to :52310.-> B
  I -.reply to :52311.-> M
```

```mermaid
sequenceDiagram
  participant C as Client (ephemeral 52310)
  participant S as Web Server (:443)
  C->>S: SYN  dst=443
  S->>C: SYN-ACK  dst=52310
  C->>S: ACK  dst=443
  Note over C,S: Connection identified by<br/>the 4-tuple (both IPs + both ports)
  C->>S: HTTPS request
  S->>C: HTTPS response
```

---

## 📋 Comparison tables

### Physical vs Logical port

| Aspect | Physical port | Logical port |
|--------|---------------|--------------|
| What it is | Hardware socket (RJ-45, USB, console) | A 16-bit number in a TCP/UDP header |
| You can touch it | Yes | No — it's software only |
| Example | Ethernet port on a switch | Port 80 for HTTP |
| Purpose | Connect a cable/device | Identify a service/application |

### TCP port vs UDP port

| Aspect | TCP port | UDP port |
|--------|----------|----------|
| Connection | Connection-oriented (handshake first) | Connectionless (fire and forget) |
| Same number space? | No — independent from UDP | No — independent from TCP |
| Typical uses | HTTP/HTTPS, SSH, SMTP, RDP | DNS queries, DHCP, SNMP |
| If nothing listens | TCP RST returned | ICMP port-unreachable |

---

## 📌 Common Ports Table (memorize these)

| Port(s) | Protocol | Transport | What it does |
|---------|----------|-----------|--------------|
| **20 / 21** | **FTP** | TCP | File Transfer Protocol — 20 = data, 21 = control |
| **22** | **SSH** | TCP | Secure Shell — encrypted remote login (also SFTP/SCP) |
| **23** | **Telnet** | TCP | Remote login — **plaintext, insecure** |
| **25** | **SMTP** | TCP | Simple Mail Transfer Protocol — sending email |
| **53** | **DNS** | UDP & TCP | Name ↔ IP resolution (UDP for queries, TCP for large/zone transfers) |
| **67 / 68** | **DHCP** | UDP | Dynamic Host Configuration — 67 = server, 68 = client |
| **80** | **HTTP** | TCP | Web traffic — **unencrypted** |
| **110** | **POP3** | TCP | Post Office Protocol v3 — downloads email |
| **143** | **IMAP** | TCP | Internet Message Access Protocol — syncs email on server |
| **161 / 162** | **SNMP** | UDP | Simple Network Management — 161 = queries, 162 = traps |
| **443** | **HTTPS** | TCP | HTTP over TLS — **encrypted** web traffic |
| **3389** | **RDP** | TCP | Remote Desktop Protocol — Windows remote GUI |

> 🎯 **Exam:** Note the secure/insecure pairs: Telnet 23 (insecure) → SSH 22 (secure); HTTP 80 (insecure) → HTTPS 443 (secure). Email trio: SMTP 25 sends, POP3 110 / IMAP 143 receive.

---

## 🛡️ Security Perspective

**Open ports are your attack surface.** Every port that's open and listening is a potential door an attacker can knock on. The core security principle is to **expose as few ports as possible**.

- **Port scanning:** Attackers run tools like `nmap` to find open ports and identify running services (and their versions), then match those to known vulnerabilities. Reconnaissance almost always starts here.
- **Reduce attack surface:** Close unused ports, uninstall unneeded services, and default-deny at the firewall — allow only the ports each host genuinely needs. A web server should expose 443, not 3389 to the world.
- **Prefer secure protocols:** Replace the plaintext ones. Use **SSH (22)** not Telnet (23); **HTTPS (443)** not bare HTTP (80). Telnet, FTP, POP3, and SNMPv1/v2 send data (and sometimes credentials) in the clear.
- **Exposed high-risk ports:** RDP (3389) and SSH (22) open to the whole Internet are constant brute-force and exploit targets. Put them behind a VPN, restrict source IPs, and enable MFA/key-based auth.
- **SNMP:** Ports 161/162 with default community strings (`public`/`private`) leak device info. Use SNMPv3 with authentication and encryption.
- **Well-known port privilege:** On most OSes, binding to ports below 1024 requires elevated privileges — a small barrier that stops unprivileged malware from impersonating standard services.

> ⚠️ **Warning:** A "hidden" service running on a non-standard port (e.g. HTTP on 8080) is **obscurity, not security**. Scanners find it anyway. Harden the service; don't rely on an odd port number.

---

## ✅ Advantages

- Let a single IP host many services at once (multiplexing).
- Standard numbers mean clients connect without configuration.
- Make firewalling, NAT/PAT, and monitoring precise and rule-based.
- Give a clean, universal way to identify and troubleshoot services.

## ⛔ Limitations

- Only 65,536 numbers per protocol per IP — a hard (though rarely hit) ceiling.
- Standard ports are *conventions*, not enforced — services can move, which complicates filtering.
- Open ports advertise what's running, aiding attacker reconnaissance.
- Port-based firewall rules alone can be bypassed by tunneling one protocol inside another (e.g. hiding traffic inside 443).

---

## 🧠 Common Misconceptions

- **"A port is a physical thing."** Logical ports are just numbers in a packet header; nothing physical opens or closes.
- **"TCP 80 and UDP 80 are the same port."** No — TCP and UDP have completely separate port spaces.
- **"HTTP must run on 80."** It's only the default. Any service can run on any free port.
- **"Closing ports on the host is enough."** Host and network firewalls are layers; rely on both, not one.
- **"An open port means I'm hacked."** An open port is just a listening service — expected for the services you actually run. The risk is *unnecessary* or *unpatched* open ports.

---

## 🎤 Interview Questions

**Beginner**
- *What's the difference between a physical and a logical port?* → Physical = hardware socket; logical = a numeric endpoint in a TCP/UDP header identifying a service.
- *What port does HTTPS use?* → TCP 443.
- *What's the range of valid port numbers?* → 0 to 65535 (16-bit).

**Intermediate**
- *Name the three IANA port ranges and their boundaries.* → Well-known 0–1023, registered 1024–49151, dynamic/ephemeral 49152–65535.
- *Why does DNS use both UDP and TCP on 53?* → UDP 53 for normal small queries (fast, low overhead); TCP 53 for responses too large for UDP and for zone transfers.
- *Which port is the secure replacement for Telnet, and why?* → SSH (22), because Telnet (23) sends everything, including credentials, in plaintext.

**Scenario**
- *`nmap` shows TCP 3389 open on a public-facing server. What's the concern and what would you do?* → It's exposed RDP — a prime brute-force/exploit target. Restrict it behind a VPN, limit source IPs, enforce MFA/strong auth, and confirm it's actually needed; otherwise close it.
- *A client can reach a service but the firewall log shows traffic on port 8080 you didn't expect.* → Some service is bound to a non-standard port. Identify the process (`ss`/`netstat`), confirm it's authorized, and decide whether to keep, move, or block it — don't assume an odd port is safe.

---

## 🎓 Certification Notes

- **Security+:** Focus on the common-ports table and secure vs insecure pairs (Telnet/SSH, HTTP/HTTPS). Understand ports as attack surface and least-exposure.
- **Network+:** Expect direct "which port is X" recall across the full common list, plus the three ranges and TCP vs UDP per protocol.
- **CCNA:** Ports appear in ACLs and NAT/PAT — know how a rule permits/denies traffic by port and how PAT uses source ports to multiplex many hosts behind one public IP.

---

## 🧷 Memory Trick

Group them in threes:

- **Files & login:** FTP 20/21, SSH **22**, Telnet **23** — count 21, 22, 23.
- **Mail:** SMTP **25** sends; POP3 **110** and IMAP **143** receive.
- **Web pair:** HTTP **80**, HTTPS **443** (8 → 80, "for-for-three" → 443).
- **Infra services:** DNS **53**, DHCP **67/68**, SNMP **161/162**.
- **Remote GUI:** RDP **3389**.

Ranges: **"0 to 1023, 1024 to 49151, then the rest."** Well-known → Registered → Dynamic.

---

## 📝 Summary

- A **logical port** is a 16-bit number (0–65535) that identifies a service on a host; IP finds the machine, port finds the service.
- **Physical port** = hardware socket; **logical port** = software number — don't confuse them.
- Three ranges: **well-known 0–1023**, **registered 1024–49151**, **dynamic/ephemeral 49152–65535**.
- TCP and UDP have **separate** port spaces; a connection is identified by the **4-tuple** of both IPs + both ports.
- Know the common ports cold; prefer secure protocols; **open ports = attack surface**, so expose the minimum.

---

## 🛤️ Learning Path

```mermaid
flowchart LR
  A["IP addressing"] --> B["TCP vs UDP"]
  B --> C["Ports & Common Protocols<br/>(this topic)"]
  C --> D["Firewalls & ACLs"]
  C --> E["NAT / PAT"]
  C --> F["Network scanning (nmap)"]
```

---

## 📺 Video References & Resources

### Best Hindi Video
- **Title:** Application layer of OSI model in Hindi — Application layer protocols & Port numbers (Lec-80)
- **Channel:** Gate Smashers
- **Link:** https://www.youtube.com/watch?v=8An0dRalJeM
- **Approx duration:** ~10–12 min
- **Why recommended:** Gate Smashers explains application-layer protocols alongside their port numbers in simple Hindi — a clean, exam-focused walkthrough of the common ports. For a ports-only search, also try: https://www.youtube.com/results?search_query=port+numbers+well+known+registered+dynamic+hindi

### Best English Video
- **Title:** Common Ports — CompTIA Network+ N10-007 1.1 (and the A+ 220-1101 "Common Network Ports" video)
- **Channel:** Professor Messer
- **Link:** https://www.professormesser.com/network-plus/n10-006/application-ports-and-protocols/
- **Approx duration:** ~10 min
- **Why recommended:** Professor Messer's port videos are the standard reference for CompTIA exams — concise, accurate, and covering exactly the common ports and ranges tested. YouTube search fallback: https://www.youtube.com/results?search_query=professor+messer+common+ports

### Official Documentation & Deeper Reading
- **IANA Service Name and Transport Protocol Port Number Registry** — the authoritative list of assigned ports: https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml
- **Cloudflare Learning Center — "What is a computer port?"**: https://www.cloudflare.com/learning/network-layer/what-is-a-computer-port/
- **Wireshark docs** — for filtering by port (e.g. `tcp.port == 443`).
- **Hands-on idea:** In **Wireshark**, capture while you load an HTTPS site and filter `tcp.port == 443` and `udp.port == 53` to watch DNS resolution then the TLS handshake. Then run `nmap -sT <your-lab-host>` in a safe lab to see open ports mapped to services.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What is the full range of valid logical port numbers?

- A. 0 to 1023
- B. 1 to 49151
- C. 0 to 65535
- D. 1 to 65536

<details><summary>Answer</summary>

**C.** A logical port is a 16-bit number, so values run from 0 to 65535 (2¹⁶ = 65,536 possible values).

</details>

**Q2.** Which port does HTTPS use?

- A. TCP 80
- B. TCP 443
- C. TCP 8080
- D. UDP 443

<details><summary>Answer</summary>

**B.** HTTPS (HTTP over TLS) runs on TCP 443; port 80 is plaintext HTTP.

</details>

**Q3.** Which port is the plaintext, insecure remote-login protocol?

- A. SSH 22
- B. Telnet 23
- C. RDP 3389
- D. FTP 21

<details><summary>Answer</summary>

**B.** Telnet on TCP 23 sends everything in plaintext; SSH (22) is its secure replacement.

</details>

**Q4.** What transport protocol and port does DNS primarily use for normal queries?

- A. TCP 53
- B. UDP 53
- C. UDP 67
- D. TCP 25

<details><summary>Answer</summary>

**B.** DNS uses UDP 53 for normal queries (TCP 53 is used for large responses and zone transfers).

</details>

**Q5.** Which agency divides the port range into well-known, registered, and dynamic blocks?

- A. IEEE
- B. ICANN
- C. IANA
- D. W3C

<details><summary>Answer</summary>

**C.** IANA (Internet Assigned Numbers Authority) defines the three port ranges.

</details>

### 🟡 Medium

**Q6.** What are the boundaries of the three IANA port ranges?

- A. Well-known 0–1024, registered 1025–50000, dynamic 50001–65535
- B. Well-known 0–1023, registered 1024–49151, dynamic 49152–65535
- C. Well-known 1–1000, registered 1001–40000, dynamic 40001–65535
- D. Well-known 0–512, registered 513–32768, dynamic 32769–65535

<details><summary>Answer</summary>

**B.** Well-known 0–1023, registered 1024–49151, dynamic/ephemeral 49152–65535.

</details>

**Q7.** Why does DNS use both UDP and TCP on port 53?

- A. TCP is used for queries and UDP for replies
- B. UDP 53 handles fast small queries; TCP 53 handles large responses and zone transfers
- C. They are the same number space, so it must use both
- D. UDP is used only when TCP is blocked

<details><summary>Answer</summary>

**B.** UDP 53 is fast/low-overhead for normal queries; TCP 53 carries responses too large for UDP and zone transfers.

</details>

**Q8.** A connection is uniquely identified by which combination?

- A. Destination IP + destination port only
- B. Source port + destination port only
- C. The 4-tuple: both IP addresses and both port numbers
- D. The MAC address plus the port

<details><summary>Answer</summary>

**C.** The 4-tuple (client IP + client port + server IP + server port) uniquely identifies each connection, letting many clients share one server port.

</details>

**Q9.** What happens when a TCP segment arrives at a port where nothing is listening?

- A. An ICMP port-unreachable is returned
- B. A TCP RST (reset) is returned
- C. The segment is silently queued
- D. The OS opens the port automatically

<details><summary>Answer</summary>

**B.** TCP replies with an RST when no process is listening; UDP is what returns an ICMP port-unreachable.

</details>

**Q10.** From which range does a client pick its own source port?

- A. Well-known (0–1023)
- B. Registered (1024–49151)
- C. Dynamic/ephemeral (49152–65535)
- D. Any port below 100

<details><summary>Answer</summary>

**C.** Clients allocate a temporary source port from the dynamic/ephemeral range (49152–65535).

</details>

### 🔴 Difficult

**Q11.** `nmap` shows TCP 3389 open on a public-facing server. What is the concern and best response?

- A. It's DNS; enable DNSSEC
- B. It's exposed RDP, a brute-force target; restrict behind a VPN, limit source IPs, enforce MFA
- C. It's HTTPS; nothing to do
- D. It's an ephemeral port; ignore it

<details><summary>Answer</summary>

**B.** Port 3389 is RDP, a constant brute-force/exploit target when public; put it behind a VPN, restrict source IPs, and enforce strong auth/MFA.

</details>

**Q12.** A firewall log shows unexpected traffic on port 8080. What is the correct interpretation?

- A. HTTP must always run on 80, so this is definitely malware
- B. A service is bound to a non-standard port; identify the process with ss/netstat and verify it's authorized
- C. Port 8080 is invalid and can be ignored
- D. The connection is encrypted because it's above 1024

<details><summary>Answer</summary>

**B.** Standard ports are conventions, not laws; HTTP can run on 8080. Identify the process, confirm authorization, then keep/move/block it.

</details>

**Q13.** Why is running a service on a non-standard port (e.g. HTTP on 8080) considered weak security?

- A. Non-standard ports are always blocked by firewalls
- B. It is obscurity, not security — scanners find it anyway; harden the service instead
- C. Ports above 1024 cannot be scanned
- D. It automatically encrypts the traffic

<details><summary>Answer</summary>

**B.** Moving to an odd port is security by obscurity; scanners discover it regardless, so the service itself must be hardened.

</details>

**Q14.** Three simultaneous conversations (HTTPS, IMAP, RDP) run from one laptop with a single IP. How are they kept separated?

- A. By using three different IP addresses
- B. By distinct destination ports on the servers plus distinct ephemeral source ports on the laptop
- C. By the MAC address of each service
- D. By using TCP for one and UDP for the others

<details><summary>Answer</summary>

**B.** Destination ports (443, 143, 3389) separate them on the servers, and distinct ephemeral source ports keep the replies sorted on the laptop — all over one IP.

</details>

**Q15.** A limitation of port-based firewall rules is that they can be bypassed by which technique?

- A. Using a physical port instead of a logical one
- B. Tunneling one protocol inside another, e.g. hiding traffic inside 443
- C. Lowering the port number below 1024
- D. Switching from TCP to UDP on the same number

<details><summary>Answer</summary>

**B.** Traffic can be tunneled inside an allowed port (like 443), so port rules alone don't guarantee the expected protocol is what's actually flowing.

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
