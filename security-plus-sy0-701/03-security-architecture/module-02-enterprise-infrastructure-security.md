# Enterprise Infrastructure Security 🏛️

> **What you'll learn:** how to design and secure the "plumbing" of an enterprise network — where to place devices, how to split the network into security zones, which appliances (firewalls, proxies, IDS/IPS, load balancers, jump servers) do what, how ports are locked down with 802.1X, and how remote users connect safely with VPNs, TLS/IPSec tunnels, SD-WAN, and SASE.
> **Prerequisites:** the earlier modules; basic computer literacy and a rough idea of what an IP address and a network are.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Security Architecture (Domain 3.0) | 3.2 | Module 02 — Enterprise Infrastructure Security | Level 2 |

---

> 📺 **Watch — Professor Messer's free SY0-701 videos for objective 3.2** [![Watch on YouTube](https://img.shields.io/badge/%E2%96%B6_Watch_on_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/secure-infrastructures-sy0-701/)
>
> - [Secure Infrastructures — 3.2](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/secure-infrastructures-sy0-701/)
> - [Intrusion Prevention — 3.2](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/intrusion-prevention-sy0-701/)
> - [Network Appliances — 3.2](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/network-appliances-sy0-701/)
> - [Port Security — 3.2](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/port-security-sy0-701/)
> - [Firewall Types — 3.2](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/firewall-types-sy0-701/)
> - [Secure Communication — 3.2](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/secure-communication-sy0-701/)

---

## 1. In Plain English 🗣️

Picture a big office building. A random visitor can't just walk from the front door into the server room, then the payroll office, then the CEO's desk. There's a **lobby** anyone can enter. There's a **reception desk** that checks people. And there are **locked interior floors** only staff can reach.

Different areas trust you differently. So you put guards, cameras, and locked doors at the *boundaries* between them.

An **enterprise network** works the same way:

- The **internet** is the wild, untrusted street outside.
- Your **internal network** — employees, databases, file servers — is the locked interior you most want to protect.
- In between sits a controlled buffer, a "lobby" for the servers the public *must* reach, like your website or email gateway.

At every boundary you install network "guards and doors": firewalls, proxies, intrusion detectors, load balancers. And you decide carefully **where** each one goes.

That's this whole module. Not the individual app or password, but the *layout* — the zones, the boundaries, the appliances at those boundaries, and the safe tunnels you build for people working from home.

> 🖼️ *Suggested image: a cutaway of an office building labeled "lobby → reception desk → locked floors" next to a network diagram labeled "internet → DMZ → internal zone," to show they're the same idea.*

> 🔑 **Key idea:** Security architecture is mostly about **placement and boundaries**. The *same* firewall can be far more (or far less) useful depending on *where* you put it and *what* it separates. Objective 3.2 tests whether you know where things go and why.

Why should a beginner care? Because almost every real breach involves an attacker crossing a boundary they should never have crossed:

- A public web server with a straight line to the internal database.
- A home laptop tunneled in with no inspection.
- A management port left open to the whole internet.

Good design closes those paths *before* any single control has to save you.

---

## 2. Core Concepts 📚

### Infrastructure considerations: placement, zones, attack surface, connectivity

> 📺 **Watch this topic —** [Secure Infrastructures (Professor Messer 3.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/secure-infrastructures-sy0-701/)

Four questions drive every infrastructure decision. Read them as: *where* does it sit, *what* boundaries exist, *how exposed* are we, and *how* are things connected?

- **Device placement** — *where* on the network a security device sits. A firewall at the internet edge protects everything behind it. That same firewall placed between two internal departments only protects that one boundary. Placement decides what traffic a device can even *see* — and you can't protect traffic you can't see.
- **Security zones** — a **security zone** is a slice of the network grouped by *trust level* and purpose, separated from other zones by a control (usually a firewall). The classic three:
  - the **untrusted** zone (the internet),
  - a **screened subnet / DMZ** (semi-trusted, for public-facing servers), and
  - the **trusted internal** zone (employees, internal servers).

  You can add more: a *guest Wi-Fi* zone, a *management* zone for admin interfaces, an *OT/ICS* zone for factory gear. Traffic between zones is forced through a chokepoint where it gets filtered.
- **Attack surface** — every point an attacker could try to enter: open ports, exposed services, listening APIs, user accounts, physical jacks, Wi-Fi. The golden rule is **minimize it** — close unused ports, disable unneeded services, delete default accounts. Every zone you separate and every service you shut off makes the attack surface smaller.
- **Connectivity** — *how* devices and sites are linked: wired, wireless, VPN, leased line, cloud interconnect. Each link is a possible way in, so connectivity choices *are* security choices. An unencrypted link exposes data as it travels; a flat (unsegmented) network lets one infection spread everywhere.

> 🔑 **In simple terms:** these four aren't separate checklists — they interlock. Good placement creates zones, zones shrink the attack surface, and safe connectivity keeps the whole thing from leaking.

> 💡 **Tip:** "Segmentation" is the practical act of dividing a network into zones. Think of it as building interior walls so a fire (or an attacker) in one room can't spread to the whole building.

### Failure modes: fail-open vs fail-closed

Every security device eventually crashes, loses power, or gets overwhelmed. Its **failure mode** decides what happens to traffic when it dies. There are only two answers, and picking the wrong one causes either an outage or a silent security hole.

The table below shows both modes and where each fits.

| Failure mode | What happens when the device fails | Prioritizes | Typical use |
|--------------|---------------------------|-------------|-------------|
| **Fail-open** | Traffic keeps flowing (device stops filtering, but doesn't block) | **Availability** | A network tap on a critical link; a spot where an outage must not stop business |
| **Fail-closed** (fail-safe / fail-secure) | Traffic is **blocked** entirely | **Security / confidentiality** | A firewall protecting sensitive data; a door lock that stays locked when power dies |

> 🔑 **In simple terms:** fail-open leaves the doors unlocked when the guard faints; fail-closed slams every door shut. Neither is "right" everywhere — it depends on the boundary.

> ⚠️ **Warning:** Fail-open is convenient but risky — a crashed device that "fails open" quietly turns off your protection. Fail-closed is safer but can cause an outage. Choose based on whether availability or confidentiality matters more for *that* boundary.

### Device attributes: active vs passive, inline vs tap/monitor

> 📺 **Watch this topic —** [Intrusion Prevention (Professor Messer 3.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/intrusion-prevention-sy0-701/)

Two pairs describe **how** a device deals with traffic. Get these straight and half of Domain 3.2 becomes easy.

- **Active vs passive** — an **active** device can *change or block* traffic (it acts). A **passive** device only *watches* and reports; it can't stop anything on its own. Active = a security guard who can grab you. Passive = a camera that just records.
- **Inline vs tap/monitor** — an **inline** device sits *directly in the traffic path*; every packet passes through it, so it can block in real time (but it's also a single point of failure — if it dies, traffic stops). A **tap** or **monitor** (also called port-mirror or SPAN) gets a *copy* of the traffic on a side channel. It sees everything but can't stop anything, and it never slows the live path.

These pair up naturally:

- An **IPS** is *active + inline* — it can drop a bad packet mid-flight.
- An **IDS** is *passive + tap/monitor* — it watches a copy and raises alerts.

Remember that pairing and the exam questions almost answer themselves.

### Network appliances

> 📺 **Watch this topic —** [Network Appliances (Professor Messer 3.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/network-appliances-sy0-701/)

These are the devices you place at zone boundaries and inside zones — the "guards and doors."

- **Jump server** (also called a jump box or bastion host) — a **single, hardened gateway host** that admins log into *first*. Only from there can they reach sensitive internal systems. It funnels all admin access through one heavily watched door, instead of letting admins connect straight to every server.
- **Proxy server** — a middleman that makes requests **on behalf of** someone.
  - A **forward proxy** sits between internal users and the internet (filters and logs their browsing, hides internal IPs).
  - A **reverse proxy** sits in front of your servers (takes requests from the internet and forwards them in — often adding TLS, caching, and filtering).
- **IDS / IPS** — an **Intrusion Detection System** spots suspicious traffic and *alerts* (passive). An **Intrusion Prevention System** spots it *and blocks* it (active, inline). Both match traffic against **signatures** (known-bad patterns) and/or **anomaly** baselines (things that don't match normal behavior).
- **Load balancer** — spreads incoming connections across **multiple back-end servers** so no single one gets overwhelmed. It boosts availability and performance, health-checks servers (routing around dead ones), and often terminates TLS.
- **Sensors** — collection points spread across the network (agents, taps, log forwarders, NetFlow exporters) that gather data and feed a SIEM or detection platform. More sensors = more visibility.

Here's the same set summarized by *how* each one behaves. Scan the "Active/Passive" and "Inline/Tap" columns and you'll see the pattern from the last section repeat.

| Appliance | Active/Passive | Inline/Tap | Primary job |
|-----------|----------------|------------|-------------|
| Jump server | Active (access control) | Inline (for admin sessions) | Single audited admin gateway |
| Forward proxy | Active | Inline (for clients) | Filter/log outbound web traffic |
| Reverse proxy | Active | Inline (for servers) | Front public servers; TLS, caching, WAF |
| IDS | Passive | Tap/monitor | Detect & alert |
| IPS | Active | Inline | Detect & block |
| Load balancer | Active | Inline | Distribute load, health checks |
| Sensor | Passive | Tap/monitor | Collect telemetry for analysis |

> 🔑 **The one thing to remember:** the passive/tap devices *watch*; the active/inline devices *act*.

```mermaid
mindmap
  root((Network<br/>appliances))
    Watch only<br/>passive/tap
      IDS
      Sensors
    Act on traffic<br/>active/inline
      IPS
      Load balancer
      Jump server
    Proxies
      Forward proxy
        filters users to internet
      Reverse proxy
        fronts internal servers
```

### Port security: 802.1X and EAP

> 📺 **Watch this topic —** [Port Security (Professor Messer 3.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/port-security-sy0-701/)

**Port security** controls *which devices may use a physical or wireless network port at all* — before they even get an IP address or reach any zone. It's the bouncer at the door checking IDs before anyone steps inside.

- **IEEE 802.1X** — the standard for **port-based Network Access Control (NAC)**. When a device plugs into a switch port (or joins Wi-Fi), the port stays "closed" — only authentication traffic is allowed — until the device proves who it is. There are three roles:
  - the **supplicant** (the device asking to get in),
  - the **authenticator** (the switch or access point acting as the gatekeeper), and
  - the **authentication server** (usually a RADIUS server that makes the yes/no call).
- **EAP (Extensible Authentication Protocol)** — the *framework* 802.1X uses to carry the authentication conversation. It's "extensible" because it comes in many flavors: **EAP-TLS** (both sides present certificates — strongest), **PEAP** (protects a password inside a TLS tunnel), **EAP-TTLS**, and others.

> 🔑 **In simple terms:** 802.1X is *how we lock the port*; EAP is the *language spoken to unlock it*.

This sequence shows the conversation from plug-in to opened port.

```mermaid
sequenceDiagram
    participant S as Supplicant (device)
    participant A as Authenticator (switch/AP)
    participant R as RADIUS auth server
    S->>A: I want on the network
    A-->>S: Port closed — prove it (EAP request)
    S->>A: EAP identity + credentials (cert or password)
    A->>R: Forward via RADIUS
    R-->>A: Accept / Reject
    A-->>S: Port opens to trusted VLAN (or stays closed)
```

### Firewall types: WAF, UTM, NGFW, Layer 4 vs Layer 7

> 📺 **Watch this topic —** [Firewall Types (Professor Messer 3.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/firewall-types-sy0-701/)

A **firewall** filters traffic between zones based on rules. The types differ by *how deeply* they look and *what* they combine. The simplest ones just read the envelope; the fancier ones open the letter and read what's inside.

- **Layer 4 firewall** — filters at the **transport layer**: source/destination IP, port, and protocol (TCP/UDP). Fast and simple, but blind to the *content* of the traffic. A traditional stateful firewall lives here.
- **Layer 7 firewall** — inspects the **application layer**. It understands HTTP, DNS, SQL, and so on, so it can allow "web browsing" while blocking one specific malicious request *inside* that web traffic.
- **NGFW (Next-Generation Firewall)** — a Layer 7-capable firewall that also adds **deep packet inspection, application awareness, a built-in IPS, identity/user awareness, and threat intelligence**. It decides by *application and user*, not just by port.
- **WAF (Web Application Firewall)** — a specialized Layer 7 firewall that protects **web applications specifically**, filtering HTTP/HTTPS to stop attacks like SQL injection and cross-site scripting (XSS). Often deployed as a reverse proxy in front of web servers.
- **UTM (Unified Threat Management)** — an **all-in-one appliance** bundling firewall, IPS, antivirus, web/content filtering, VPN, and sometimes spam filtering in one box. Handy for smaller orgs; the trade-off is that turning everything on can slow it down and create one big single point of failure.

The table lines them up. In short: reach for **Layer 4** when you just need fast IP/port rules, and **Layer 7 / NGFW / WAF** when you need to understand what the traffic is actually *doing*.

| Firewall | Inspects | Key strength | Watch out for |
|----------|----------|--------------|---------------|
| Layer 4 (stateful) | IP / port / protocol | Fast, simple | Can't see traffic content |
| Layer 7 | Application data | Content-aware decisions | More processing |
| NGFW | L7 + IPS + identity + threat intel | Rich, app/user-aware policy | Cost, complexity |
| WAF | HTTP/HTTPS to web apps | Stops SQLi/XSS | Only protects web apps |
| UTM | Many functions in one box | Simple, consolidated | Single point of failure, perf |

### Secure communication / access: VPN, remote access, tunneling, SD-WAN, SASE

> 📺 **Watch this topic —** [Secure Communication (Professor Messer 3.2)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/secure-communication-sy0-701/)

This is how people and sites connect *safely* across untrusted networks. Think of it as building a private, armored hallway through a public street.

- **VPN (Virtual Private Network)** — an **encrypted tunnel** across an untrusted network (usually the internet), so remote traffic is protected as if it were sitting on the internal LAN. A **remote-access VPN** connects one user's device to the corporate network; a **site-to-site VPN** links two whole offices together.
- **Remote access** — the general ability to reach internal resources from outside. It includes VPNs plus secure admin protocols like SSH and RDP — which should be reached *through a jump server*, never exposed directly.
- **Tunneling: TLS vs IPSec** — the two main ways to encrypt a tunnel.
  - **TLS** (Transport Layer Security) works at the application/transport layer. TLS/SSL VPNs run over HTTPS (port 443), so they slip through firewalls easily and often need only a browser.
  - **IPSec** (Internet Protocol Security) works at the network layer and secures *all* IP traffic. It uses **AH** (Authentication Header — integrity and authentication) and **ESP** (Encapsulating Security Payload — encryption), in either **transport mode** (protects the payload only) or **tunnel mode** (protects the whole packet — the standard for site-to-site).
- **SD-WAN (Software-Defined Wide Area Network)** — uses software to route traffic smartly across multiple links (broadband, LTE, MPLS) between sites, picking the best path for each application. It costs less than expensive dedicated lines and centralizes policy.
- **SASE (Secure Access Service Edge)** — a **cloud-delivered** model that *merges* networking (SD-WAN) with security services (secure web gateway, CASB, firewall-as-a-service, zero-trust access) into one cloud edge. Users connect to the nearest cloud point-of-presence, get inspected and policy-checked there, then reach their apps. Ideal for a remote-first workforce and cloud apps, where dragging everything back to a central data center makes no sense.

> 🔑 **In simple terms:** pick TLS for individual users, IPSec for whole-site links, SD-WAN to knit many branches together cheaply, and SASE when your people *and* your apps have both moved to the cloud.

| Term | Layer / delivery | Best for |
|------|------------------|----------|
| TLS VPN | Application (443) | Individual remote users, easy firewall traversal |
| IPSec VPN | Network layer | Site-to-site, securing all IP traffic |
| SD-WAN | Software-defined routing | Connecting many branch sites cheaply |
| SASE | Cloud-delivered edge | Remote workforce + cloud apps, zero trust |

---

## 3. How It Works (Step by Step) ⚙️

Let's trace two journeys at once: **an internet user visits your public web app, and an employee at home reaches an internal database.** Watch how zones, appliances, and tunnels cooperate — each step hands off to the next like a relay.

1. **Public user hits the edge.** A request from the internet arrives at your **edge firewall** (an NGFW), which allows only ports 80/443 toward the DMZ and drops everything else.
2. **Reverse proxy / WAF inspects it.** In the **screened subnet (DMZ)**, a reverse proxy with a **WAF** terminates TLS and scans the HTTP request for SQL injection or XSS. Clean requests continue; malicious ones die here.
3. **Load balancer distributes it.** The request reaches a **load balancer**, which health-checks the web servers and forwards to a healthy one.
4. **DMZ-to-internal is tightly controlled.** The web server needs data, so it makes a *narrow* connection through the **internal firewall** to the database — only the exact port/host allowed. The database is **never** directly reachable from the internet.
5. **Sensors watch quietly.** Along the way, a **tap/IDS + sensors** copy traffic to a SIEM. If they spot an attack pattern, they alert — and an inline **IPS** at the edge could actively drop it.
6. **The remote employee tunnels in.** Meanwhile a home-based admin starts a **TLS or IPSec VPN**, authenticates, and lands in a controlled segment. To touch a server, they connect to the **jump server** first; from there, fully audited, they reach internal hosts.
7. **Port security gates the office.** When that admin later plugs a laptop into an office jack, **802.1X** holds the port closed until **EAP** authenticates the device against the RADIUS server — only then does the port join the internal zone.

```mermaid
flowchart LR
    U["🌐 Internet user"] --> FW1["Edge NGFW<br/>allow 80/443 only"]
    R["🏠 Remote employee"] -->|"VPN: TLS / IPSec tunnel"| FW1

    subgraph DMZ["Screened Subnet / DMZ (semi-trusted)"]
        RP["Reverse Proxy + WAF"] --> LB["Load Balancer"] --> WEB["Web Servers"]
    end

    subgraph INT["Internal Zone (trusted)"]
        JUMP["Jump Server"] --> DB[("Internal Database")]
        JUMP --> APP["Internal App / File Servers"]
    end

    FW1 --> RP
    WEB -->|"narrow rule via internal firewall"| FW2["Internal Firewall"]
    FW2 --> DB
    FW1 -.->|"admin session"| FW2
    FW2 --> JUMP

    IDS["IDS / Sensors (tap)"] -. "mirrored copy" .-> FW1
```

> 🔑 **Key idea:** Notice the *layers*. Nothing reaches the database without crossing at least two firewalls, and admin access is funneled through the jump server. That's **defense in depth** expressed as architecture.

---

## 4. Real-World Examples 🌍

**Example 1 — The flat-network ransomware spread.** Many ransomware incidents (the 2017 *WannaCry* and *NotPetya* outbreaks, for example) did catastrophic damage because victim networks were **flat** — no internal segmentation. Once one machine was infected, the malware moved sideways to thousands of others with nothing in the way. Organizations that had segmented into zones with internal firewalls kept the damage to a single segment. This is the number-one lesson of infrastructure security: **segment so a breach in one zone can't become a breach of everything.**

**Example 2 — Exposed management/RDP.** A recurring breach pattern is an admin protocol (RDP on port 3389, or a database port) left reachable from the internet. Attackers scan for these constantly, brute-force or exploit them, and walk straight in. The architectural fix is exactly this module's playbook: put those services in a protected zone, expose **nothing** administrative to the internet, and require admins to come in through a **VPN + jump server**.

**Example 3 — Shift to SASE for remote work.** After 2020, many enterprises found the classic "everyone VPNs back to headquarters" model buckling. Routing a remote worker's Microsoft 365 traffic all the way back to a central data center, just to send it right back out to the cloud, was slow and costly — the "trombone" effect. They adopted **SASE**: users connect to a nearby cloud security edge that inspects traffic and applies zero-trust policy, then routes directly to the cloud app. Same security, far better performance, no data-center bottleneck.

---

## 5. Tools of the Trade 🧰

> ⚠️ **All commands below are for systems you own or are authorized to configure — lab/education only.**

**iptables / nftables (Linux firewall)** — enforce Layer-4 zone rules on a host or gateway.
```bash
# Default-deny inbound, then allow only established replies + HTTPS to the web tier
iptables -P INPUT DROP
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -p tcp --dport 443 -j ACCEPT     # allow HTTPS in
```
The `-P INPUT DROP` line is the important one: it's a **fail-closed default** — anything not explicitly allowed is blocked.

**Suricata (open-source IDS/IPS)** — signature + anomaly detection; runs passive (IDS) or inline (IPS).
```bash
# Run passively on a mirrored/tap interface (IDS mode) using the ET Open ruleset
suricata -c /etc/suricata/suricata.yaml -i eth0
```
On `eth0` receiving a SPAN/tap copy, it only alerts; placed inline with the `-q` NFQUEUE option, it can drop.

**hostapd / FreeRADIUS (802.1X + EAP)** — enforce port-based NAC on Wi-Fi/switch ports.
```ini
# hostapd.conf — WPA2-Enterprise: the AP is the 802.1X authenticator,
# FreeRADIUS is the authentication server, EAP does the auth exchange.
ieee8021x=1
auth_server_addr=10.0.0.10
auth_server_port=1812
auth_server_shared_secret=REPLACE_ME
```
A supplicant that can't complete EAP against RADIUS never joins the trusted VLAN.

**OpenVPN / WireGuard (VPN tunneling)** — build the encrypted remote-access tunnel.
```bash
# WireGuard: bring up an encrypted tunnel interface (keys pre-exchanged)
wg-quick up wg0
wg show          # verify the tunnel: peers, last handshake, transfer counts
```
`wg show` reporting a recent handshake confirms the encrypted tunnel is live.

**nmap (attack-surface check)** — verify what your zone *actually* exposes.
```bash
# Confirm ONLY 443 is open on the DMZ web host from the outside
nmap -Pn -p 1-1000 203.0.113.20
```
If anything beyond your intended ports shows `open`, your attack surface is bigger than your design says.

---

## 6. Hands-On / Practice 🧪

> 🔒 **Scope:** Do this entirely in an isolated lab (VirtualBox/VMware or a cloud VPC you own). Never scan or reconfigure networks you don't control.

**Level-2 challenge — build and validate a three-zone network.** Follow the steps, adapt the IPs to your lab, and finish with the validation step. The diagram shows the shape you're aiming for.

```mermaid
flowchart LR
    NET["untrusted<br/>(simulated internet)"] -->|"443 only"| FWv["Firewall VM<br/>default-deny"]
    FWv --> DMZv["DMZ 192.168.10.0/24<br/>Web server"]
    DMZv -->|"3306 only"| INTv["internal 192.168.20.0/24<br/>Database"]
    JS["Jump server<br/>(internal)"] -->|"SSH allowed only from here"| INTv
    IDSs["Suricata IDS<br/>(DMZ mirror)"] -. "watches" .-> DMZv
```

1. **Create three segments.** In your hypervisor/VPC, make three networks: `untrusted` (simulated internet), `dmz` (192.168.10.0/24), and `internal` (192.168.20.0/24).
2. **Place a firewall/router VM** (pfSense or a Linux box with `nftables`) with one interface in each segment. This is your zone chokepoint.
3. **Deploy a web server** in the DMZ and a **database** in internal. Create only the intended path: internet → 443 → web server; web server → 3306 → database.
4. **Write fail-closed rules:** default-deny everywhere, then explicitly allow only (a) internet→DMZ:443, (b) DMZ-web→internal-DB:3306, and **nothing** internet→internal.
5. **Stand up an IDS** (Suricata) on a mirror of the DMZ interface and generate a test alert (for example, request a URL that matches a known ET rule).
6. **Add a jump server** in internal, and configure the firewall so admin SSH to the database is allowed **only** from the jump server's IP.
7. **Validation step (the important part):**
   - From the "internet" segment, run `nmap -Pn 192.168.20.x` at the database. **Expected: all ports filtered/closed** — if the DB is reachable, your zoning failed.
   - From the "internet" segment, run `curl https://<dmz-web>` — **expected: success**.
   - Confirm Suricata logged your test alert in `/var/log/suricata/fast.log`.
   - Try SSH to the DB from a non-jump internal host — **expected: blocked**; from the jump server — **expected: allowed**.

**Solution check / interpretation:** If step 7 gives exactly those four results, you've correctly implemented segmentation, fail-closed defaults, detection, and jump-server-mediated admin access. If the DB answered the internet scan, re-check your default-deny rule ordering — an early `allow` can hide (shadow) a later `deny`.

---

## 7. Pitfalls & Best Practices ⚠️

**Placement & zones**
- ❌ Flat networks with no internal segmentation — one infection reaches everything. ✅ Segment by trust level and function; put an internal firewall between DMZ and internal.
- ❌ Putting a database or admin interface in the DMZ. ✅ The DMZ is for *public-facing* servers only; sensitive data stays deep in the internal zone.
- ✅ Give management interfaces their **own** isolated zone; never expose them to users or the internet.

**Attack surface & connectivity**
- ❌ Leaving default services, ports, and accounts enabled. ✅ Disable/close everything not explicitly needed; re-scan with nmap to confirm.
- ❌ Exposing RDP/SSH/DB ports directly to the internet. ✅ Require VPN + jump server.

**Failure modes & device attributes**
- ❌ Assuming every device fails safely. ✅ Explicitly choose fail-open vs fail-closed per boundary, based on availability-vs-confidentiality; test what happens when the box dies.
- ❌ Expecting an **IDS** to *stop* an attack. ✅ An IDS only alerts (passive); use an **IPS** (active/inline) if you need blocking.

**Firewalls & inspection**
- ❌ Relying on a Layer-4 firewall to catch application attacks. ✅ Use a WAF/NGFW (Layer 7) for web-app and content threats.
- ⚠️ UTM "everything in one box" is convenient but is a single point of failure and can bottleneck throughput — size it correctly and plan for redundancy.

**Access & tunneling**
- ❌ Split-tunnel VPNs that let malware-laden home traffic bypass inspection when it shouldn't. ✅ Decide split vs full tunnel deliberately.
- ❌ Weak EAP methods (for example, unprotected passwords). ✅ Prefer **EAP-TLS** (certificates) or PEAP; back 802.1X with RADIUS.
- ✅ For remote-first orgs, evaluate **SASE/zero-trust** instead of hauling all traffic back to a central VPN concentrator.

---

## 8. Key Terms 🔑

| Term | Definition |
|------|------------|
| **Device placement** | The physical/logical location of a security device, which determines the traffic it can see and protect. |
| **Security zone** | A network segment grouped by trust level and purpose, separated from others by a control. |
| **Screened subnet / DMZ** | A semi-trusted zone between the internet and the internal network, hosting public-facing servers. |
| **Attack surface** | The total set of points where an attacker could attempt entry; minimize it. |
| **Fail-open** | On failure, traffic keeps flowing (prioritizes availability). |
| **Fail-closed** | On failure, traffic is blocked (prioritizes security). |
| **Active device** | One that can modify or block traffic. |
| **Passive device** | One that only observes and reports. |
| **Inline** | Placed directly in the traffic path (can block). |
| **Tap / monitor (SPAN)** | Receives a copy of traffic on a side channel (cannot block). |
| **Jump server (bastion host)** | A hardened, audited gateway host admins connect through to reach sensitive systems. |
| **Proxy server** | An intermediary that makes requests on behalf of clients (forward) or servers (reverse). |
| **IDS** | Intrusion Detection System; detects and alerts (passive). |
| **IPS** | Intrusion Prevention System; detects and blocks (active/inline). |
| **Load balancer** | Distributes connections across multiple back-end servers for availability and performance. |
| **Sensor** | A distributed telemetry collection point feeding a SIEM/detection platform. |
| **802.1X** | IEEE standard for port-based network access control (supplicant, authenticator, authentication server). |
| **EAP (Extensible Authentication Protocol)** | The extensible framework carrying the 802.1X authentication exchange (EAP-TLS, PEAP, etc.). |
| **WAF (Web Application Firewall)** | Layer-7 firewall protecting web apps from attacks like SQLi and XSS. |
| **UTM (Unified Threat Management)** | An all-in-one appliance bundling firewall, IPS, AV, filtering, and VPN. |
| **NGFW (Next-Generation Firewall)** | A Layer-7 firewall adding deep packet inspection, app/user awareness, and integrated IPS. |
| **Layer 4 / Layer 7** | Transport-layer (IP/port) vs application-layer (content-aware) filtering. |
| **VPN (Virtual Private Network)** | An encrypted tunnel across an untrusted network. |
| **TLS (Transport Layer Security)** | Application/transport-layer encryption; basis of SSL VPNs over 443. |
| **IPSec (Internet Protocol Security)** | Network-layer encryption suite (AH, ESP; transport/tunnel modes). |
| **SD-WAN** | Software-defined WAN that intelligently routes traffic across multiple links between sites. |
| **SASE (Secure Access Service Edge)** | Cloud-delivered convergence of SD-WAN networking and security services with zero-trust access. |

---

## 9. Summary & Takeaways ✅

- **Architecture = placement + boundaries.** Where a device sits determines what it can protect; design zones by trust level and force traffic through chokepoints.
- **Segment ruthlessly.** A screened subnet (DMZ) hosts public servers; sensitive data stays in the internal zone behind a second firewall. Segmentation contains breaches.
- **Know the attribute pairs:** active-vs-passive and inline-vs-tap. IPS = active/inline (blocks); IDS = passive/tap (alerts).
- **Choose failure modes on purpose:** fail-open for availability, fail-closed for security — per boundary.
- **Match the firewall to the threat:** Layer 4 for basic filtering, Layer 7 / NGFW for app awareness, WAF for web apps, UTM to consolidate.
- **Lock the ports** with 802.1X + EAP (RADIUS), and funnel admin access through a **jump server** — never expose management directly.
- **Secure remote access** with VPNs (TLS for users, IPSec for site-to-site), and modernize toward **SD-WAN/SASE** for cloud-first, remote workforces.

**Further reading:** CompTIA Security+ SY0-701 Objective 3.2; NIST SP 800-41 (Guidelines on Firewalls and Firewall Policy); NIST SP 800-207 (Zero Trust Architecture); IEEE 802.1X and RFC 3748 (EAP); RFC 4301 (IPSec architecture).

> 📝 **Exam tip:** When a question describes a device that only *watches* or *alerts*, it's an **IDS / passive / tap**; if it *blocks* traffic in the path, it's an **IPS / active / inline**. This active-vs-passive, inline-vs-tap distinction is a favorite SY0-701 trap.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What is a screened subnet (DMZ)?

- A. The trusted internal zone where employee databases live
- B. A semi-trusted zone between the internet and internal network, hosting public-facing servers
- C. The untrusted internet itself
- D. A management-only zone for admin interfaces

<details><summary>Answer</summary>

**B.** The DMZ is the semi-trusted buffer for public-facing servers, sitting between the untrusted internet and the trusted internal zone.

</details>

**Q2.** In 802.1X, which role makes the final yes/no authentication decision?

- A. The supplicant
- B. The authenticator
- C. The authentication server (usually RADIUS)
- D. The reverse proxy

<details><summary>Answer</summary>

**C.** The authentication server (typically RADIUS) makes the accept/reject call; the supplicant asks in and the authenticator is the gatekeeper.

</details>

**Q3.** Which device is described as active and inline, able to drop a bad packet mid-flight?

- A. IDS
- B. Sensor
- C. IPS
- D. Tap

<details><summary>Answer</summary>

**C.** An IPS is active + inline, so it can block in real time; an IDS is passive + tap and only alerts.

</details>

**Q4.** What does a jump server (bastion host) provide?

- A. A single hardened gateway host admins connect through to reach sensitive systems
- B. A pool of back-end servers for load distribution
- C. An encrypted tunnel for site-to-site links
- D. A copy of mirrored traffic for the SIEM

<details><summary>Answer</summary>

**A.** A jump server funnels all admin access through one heavily-watched, audited door instead of connecting straight to every server.

</details>

**Q5.** A WAF is a specialized firewall at which layer, protecting what specifically?

- A. Layer 4, protecting IP/port rules
- B. Layer 7, protecting web applications from SQLi and XSS
- C. Layer 2, protecting switch ports
- D. Layer 3, protecting routing tables

<details><summary>Answer</summary>

**B.** A WAF is a Layer 7 firewall protecting web apps specifically, stopping attacks like SQL injection and cross-site scripting.

</details>

### 🟡 Medium

**Q6.** Why does device placement matter so much for a security appliance?

- A. It determines the appliance's purchase cost
- B. Placement decides what traffic the device can even see, and you can't protect traffic you can't see
- C. It sets the device's failure mode automatically
- D. It changes whether the device is active or passive

<details><summary>Answer</summary>

**B.** A firewall at the internet edge protects everything behind it; the same firewall between two departments only covers that one boundary — placement dictates visibility.

</details>

**Q7.** A boundary must keep business running even if the security device crashes. Which failure mode fits, and what does it prioritize?

- A. Fail-closed, prioritizing confidentiality
- B. Fail-open, prioritizing availability
- C. Fail-closed, prioritizing availability
- D. Fail-open, prioritizing confidentiality

<details><summary>Answer</summary>

**B.** Fail-open keeps traffic flowing when the device dies, prioritizing availability — at the cost of quietly turning off protection.

</details>

**Q8.** How does a Layer 7 firewall differ from a Layer 4 firewall?

- A. Layer 7 is faster but blind to content
- B. Layer 7 inspects application data (HTTP, DNS, SQL) and can block a specific malicious request inside allowed traffic
- C. Layer 7 only reads IP, port, and protocol
- D. Layer 4 understands application-layer content

<details><summary>Answer</summary>

**B.** Layer 4 reads the "envelope" (IP/port/protocol); Layer 7 opens the letter and understands the application content.

</details>

**Q9.** What distinguishes an inline device from a tap/monitor device?

- A. Inline gets only a copy of traffic; a tap sits in the path
- B. Inline sits in the path and can block but is a single point of failure; a tap gets a copy and can't block
- C. Both sit in the path and both can block
- D. Neither can see traffic content

<details><summary>Answer</summary>

**B.** Inline devices sit directly in the traffic path (can block, but if they die traffic stops); taps get a side-channel copy and never slow or stop the live path.

</details>

**Q10.** Why did enterprises adopt SASE over the classic "everyone VPNs back to headquarters" model?

- A. SASE requires all traffic to route through a central data center
- B. SASE merges SD-WAN networking with cloud security so users hit a nearby edge, avoiding the slow "trombone" backhaul
- C. SASE is a Layer 4-only appliance that is cheaper to buy
- D. SASE replaces the need for any authentication

<details><summary>Answer</summary>

**B.** SASE is cloud-delivered, converging SD-WAN and security at a nearby PoP with zero-trust, eliminating the costly trombone effect of backhauling cloud traffic.

</details>

### 🔴 Difficult

**Q11.** WannaCry and NotPetya caused catastrophic damage largely because victim networks shared what architectural weakness?

- A. Over-reliance on Layer 7 firewalls
- B. They were flat with no internal segmentation, letting malware move sideways freely
- C. They used fail-closed firewalls that caused outages
- D. They exposed only port 443 to the internet

<details><summary>Answer</summary>

**B.** Flat networks with no segmentation let the malware spread laterally to thousands of machines; segmented orgs contained the damage to one zone.

</details>

**Q12.** In the step-by-step traffic journey, a public web server needs data from the internal database. How is that connection handled?

- A. The database is placed in the DMZ for direct internet access
- B. A narrow connection through the internal firewall on only the exact port/host; the DB is never directly reachable from the internet
- C. The web server tunnels a VPN straight to the database
- D. The load balancer forwards internet traffic directly to the DB

<details><summary>Answer</summary>

**B.** The web-to-DB link is a tightly-controlled narrow rule through the internal firewall; the database stays deep in the internal zone, never internet-facing.

</details>

**Q13.** During the lab validation, an nmap scan from the "internet" segment reaches the internal database. What is the most likely cause?

- A. The IDS was placed inline instead of on a tap
- B. An early `allow` rule shadows a later `deny` — check default-deny rule ordering
- C. The jump server was misconfigured
- D. TLS was not terminated at the reverse proxy

<details><summary>Answer</summary>

**B.** The notes say if the DB answers the internet scan, re-check default-deny rule ordering — an early allow can shadow a later deny.

</details>

**Q14.** You need to connect two whole office sites and secure ALL IP traffic between them. Which tunneling choice fits, and in which mode?

- A. TLS VPN over port 443
- B. IPSec in tunnel mode (site-to-site standard, protects the whole packet)
- C. IPSec in transport mode (payload only)
- D. SD-WAN with no encryption

<details><summary>Answer</summary>

**B.** IPSec secures all IP traffic at the network layer; tunnel mode protects the whole packet and is the standard for site-to-site links.

</details>

**Q15.** A recurring breach pattern has RDP on port 3389 exposed to the internet. What is the module's architectural fix?

- A. Switch the firewall to fail-open so RDP always works
- B. Put admin services in a protected zone, expose nothing administrative to the internet, and require VPN + jump server
- C. Move the RDP host into the DMZ alongside web servers
- D. Replace RDP with a Layer 4 firewall rule allowing all inbound

<details><summary>Answer</summary>

**B.** Never expose management directly; protect it in an internal zone and require admins to enter via VPN plus a jump server.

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
