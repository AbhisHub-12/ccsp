# Subnetting & CIDR 🧮

> **In one line:** Subnetting slices one IP network into smaller networks by borrowing host bits, and CIDR is the modern `/prefix` notation that says exactly how many bits belong to the network.
> **Where it fits:** Learn before → IP routing, VLANs, NAT, ACLs, DHCP scoping. Learn next → routing tables, route summarization, IPv6 addressing. Related → IPv4 address classes, subnet masks, VLSM.

| For exams | Difficulty | Prerequisites |
|-----------|-----------|---------------|
| Security+, Network+, CCNA | Beginner/Intermediate | Binary basics, IPv4 addressing, address classes |

---

## 🧩 Why was this introduced?

Early IPv4 used **classful addressing**. Every address fell into a fixed class:

- **Class A** — `/8` mask (`255.0.0.0`), ~16.7 million hosts per network.
- **Class B** — `/16` mask (`255.255.0.0`), ~65,000 hosts per network.
- **Class C** — `/24` mask (`255.255.255.0`), 254 usable hosts per network.

That rigidity wasted address space on a massive scale. If a company needed 300 hosts, one Class C (254 hosts) wasn't enough, so they'd get a whole Class B — over 65,000 addresses — and use 300. The rest were burned. Meanwhile the global IPv4 pool (about 4.3 billion addresses) was draining fast, and routing tables on the Internet backbone were exploding because every classful network needed its own route.

Two related ideas fixed this:

1. **Subnetting** (1980s, RFC 950) — take one network and split it into smaller **subnets** by borrowing bits from the host part. Now one Class B could be carved into many right-sized networks.
2. **CIDR — Classless Inter-Domain Routing** (1993, RFCs 1518/1519) — throw out the fixed A/B/C boundaries entirely. An address is just "network bits + host bits," and a `/prefix` tells you where the split is. CIDR also enables **route summarization** (aggregation): many small networks advertised as one larger prefix, which shrank backbone routing tables.

> 🔑 **Key idea:** Subnetting divides a network into smaller pieces; CIDR is the flexible notation and routing model that lets the network/host boundary sit *anywhere*, not just on class limits.

---

## 📖 What is it?

An IPv4 address is 32 bits, written as four **octets** (8 bits each), e.g. `192.168.10.0`. Those 32 bits are divided into two parts:

- **Network portion** — identifies which network the address belongs to. Shared by every host on that subnet.
- **Host portion** — identifies a specific device *within* that network.

The **subnet mask** marks the boundary. In binary it's a run of `1`s (network) followed by a run of `0`s (host). The number of leading `1`s is the **prefix length**, written in **CIDR notation** as `/n`.

Example: `192.168.10.0/24`

```
IP    : 11000000.10101000.00001010.00000000  = 192.168.10.0
Mask  : 11111111.11111111.11111111.00000000  = 255.255.255.0  (/24)
        └────── network (24 bits) ──────┘└host(8)┘
```

- **/24** means 24 network bits, so `8` host bits remain → `2^8 = 256` addresses in the block.
- **CIDR** just means we can pick any prefix from `/0` to `/32`, unbound by class.

> 📝 **Note:** The mask, the `/prefix`, and the host count are three views of the same fact. `/24` ⇔ `255.255.255.0` ⇔ 256 total addresses.

---

## ⭐ Why is it important?

- **IP conservation** — hand out exactly as many addresses as a segment needs, instead of a whole class.
- **Smaller broadcast domains** — a broadcast (e.g. ARP) floods only within its subnet. Splitting a big flat network reduces broadcast noise and contains failures.
- **Segmentation & security** — subnets are natural boundaries for firewall rules, ACLs, and VLANs. Isolating servers, users, and guests onto separate subnets limits lateral movement.
- **Routing efficiency** — CIDR summarization keeps routing tables small and route lookups fast.
- **It's on every exam and every network job.** Reading `10.0.5.64/26` and instantly knowing its range, broadcast, and usable hosts is a baseline skill.

---

## ⚙️ How does it work?

The whole game is: **where does the mask's line between `1`s and `0`s fall?** From the prefix you can derive everything.

For a given prefix `/n` on IPv4:

- **Host bits** `h = 32 − n`.
- **Total addresses in the block** = `2^h`.
- **Usable hosts** = `2^h − 2` (subtract the network address and broadcast address). *(Special cases below.)*
- **Block size** (the "count by" step in the interesting octet) = `256 − mask_value_of_that_octet`, or equivalently `2^(bits left in that octet)`.
- **Network address** — the first address of the block; host bits all `0`.
- **Broadcast address** — the last address of the block; host bits all `1`.
- **Usable range** — everything between network+1 and broadcast−1.

**The two reserved addresses:**

- **Network address** (all host bits `0`) names the subnet itself. You don't assign it to a device.
- **Broadcast address** (all host bits `1`) reaches every host on the subnet at once. Also not assignable.

> ⚠️ **Warning — the "−2" exceptions:**
> - A **/31** has 2 addresses and **0** by the classic formula, but RFC 3021 allows `/31` on point-to-point links to use **both** addresses (no broadcast needed). So a `/31` gives **2 usable**.
> - A **/32** is a single host address (a "host route"), 1 address, used for loopbacks and specific host rules.

### The magic number ("block size") method

You rarely need full binary. Find the **interesting octet** — the one where the mask isn't `255` or `0` — and its block size:

| Mask octet | 255 | 254 | 252 | 248 | 240 | 224 | 192 | 128 | 0 |
|-----------|-----|-----|-----|-----|-----|-----|-----|-----|---|
| **Block size** | 1 | 2 | 4 | 8 | 16 | 32 | 64 | 128 | 256 |

Block size = `256 − mask octet`. Subnets in the interesting octet start at multiples of the block size (0, block, 2×block, …). Your address falls into whichever block it lands in.

---

## 🔬 Internal Working

Subnetting is a **bitwise AND** operation. To find the network address, AND the IP with the mask bit-by-bit:

```
IP        : 192 . 168 . 10 . 130   = 11000000.10101000.00001010.10000010
Mask /26  : 255 . 255 . 255 . 192  = 11111111.11111111.11111111.11000000
AND       ---------------------------------------------------------------
Network   : 192 . 168 . 10 . 128   = 11000000.10101000.00001010.10000000
```

Wherever the mask bit is `1`, the IP bit passes through; wherever it's `0`, the result is forced to `0`. The `0`-forced tail *is* the network address.

**How a host uses this.** When a device sends a packet, it ANDs its **own** IP with its mask, and ANDs the **destination** IP with the same mask. If both results match, the destination is on the **same subnet** → deliver directly (resolve MAC via ARP, send on the local link). If they differ, the destination is **remote** → send the frame to the **default gateway (router)**, which repeats the logic hop by hop.

**How a router uses this.** A routing table is a list of `prefix → next-hop` entries. On each incoming packet the router does a **longest-prefix match**: it finds the most specific prefix that contains the destination and forwards accordingly. `/26` beats `/24` if both match, because more network bits = more specific = wins.

> 💡 **Tip:** "Same subnet or not?" is literally an AND-and-compare. That single decision drives whether traffic stays local or goes to the router.

---

## 🧱 Components

- **IP address (32 bits)** — the device's Layer-3 identity.
- **Subnet mask** — the run of `1`s then `0`s that marks the network/host split. Dotted-decimal form, e.g. `255.255.255.192`.
- **Prefix length `/n`** — the CIDR count of network bits; same info as the mask.
- **Network (subnet) ID** — first address, host bits all `0`.
- **Broadcast address** — last address, host bits all `1`.
- **Usable host range** — the assignable addresses between them.
- **Block size / magic number** — the increment between consecutive subnets in the interesting octet.
- **Default gateway** — a router interface (usually the first or last usable host) that forwards off-subnet traffic.

---

## 🏢 Real-World Example

An office is assigned `192.168.10.0/24` — one Class-C-sized block, 254 usable hosts. Leadership wants three isolated segments:

| Segment | Need | Subnet | Usable range | Gateway |
|--------|------|--------|--------------|---------|
| Staff LAN | up to ~120 hosts | `192.168.10.0/25` | `.1 – .126` (126 hosts) | `192.168.10.1` |
| VoIP phones | up to ~60 hosts | `192.168.10.128/26` | `.129 – .190` (62 hosts) | `192.168.10.129` |
| Guest Wi-Fi | up to ~30 hosts | `192.168.10.192/27` | `.193 – .222` (30 hosts) | `192.168.10.193` |

Three subnets, three broadcast domains, three firewall zones — all carved from one `/24`. Guests can't ARP-scan the staff LAN because a broadcast never crosses a subnet boundary; the router (and its ACLs) decides what's allowed between them. This is **VLSM** — using *different* prefix lengths for each segment so nobody wastes addresses.

---

## 🪜 Step-by-Step Workflow

**Goal:** given an IP and a prefix, find network, broadcast, usable range, and host count.

Take `172.16.20.75/20`.

1. **Write the mask.** `/20` = 20 ones → `11111111.11111111.11110000.00000000` = `255.255.240.0`.
2. **Find the interesting octet.** The 3rd octet holds the boundary (mask = `240`).
3. **Block size** = `256 − 240 = 16`. Subnets step through the 3rd octet as `0, 16, 32, 48, …`.
4. **Locate the block.** The IP's 3rd octet is `20`. Multiples of 16: `16` then `32`. `20` sits in the block starting at `16`. So the **network address = `172.16.16.0`**.
5. **Next network** starts at `172.16.32.0`.
6. **Broadcast** = one address below the next network = **`172.16.31.255`**.
7. **Usable range** = `172.16.16.1` → `172.16.31.254`.
8. **Host count** = `2^(32−20) − 2 = 2^12 − 2 = 4096 − 2 = 4094` usable hosts.

> 🎯 **Exam:** Memorize the mask ↔ block-size row. Given any `/prefix`, you should get the network, broadcast, and host count in under 30 seconds without long division into binary.

---

## 📊 Diagram

**How a host decides local vs remote (the AND test):**

```mermaid
flowchart TD
    A["Host wants to send to a destination IP"] --> B["AND my IP with my mask = my network"]
    A --> C["AND destination IP with my mask = dest network"]
    B --> D{"my network == dest network?"}
    C --> D
    D -- "Yes (same subnet)" --> E["ARP for dest MAC, deliver directly on local link"]
    D -- "No (different subnet)" --> F["Send frame to default gateway (router)"]
    F --> G["Router does longest-prefix match, forwards toward destination"]
```

**Anatomy of a subnet block (a /26 = 64 addresses):**

```mermaid
flowchart LR
    subgraph Block["192.168.10.128/26  (block size 64)"]
        N[".128 = Network address (host bits all 0)"]
        U[".129 – .190 = 62 usable hosts"]
        BC[".191 = Broadcast (host bits all 1)"]
    end
    N --> U --> BC
```

---

## 🔀 Comparison table(s)

**Classful vs CIDR/Classless:**

| Aspect | Classful addressing | CIDR (classless) |
|--------|--------------------|------------------|
| Network/host boundary | Fixed at /8, /16, /24 by class | Any prefix `/0`–`/32` |
| Mask carried in routing? | Implied by class | Carried explicitly (`/n`) |
| Address efficiency | Wasteful | Right-sized to need |
| Route summarization | No | Yes (aggregate many into one prefix) |
| Example | "It's a Class B" | `172.16.0.0/20` |

**Subnetting vs Supernetting (aggregation):**

| | Subnetting | Supernetting / aggregation |
|--|-----------|----------------------------|
| Direction | Split one network into smaller ones | Combine many networks into one bigger prefix |
| Prefix moves | Longer (`/24` → `/26`) | Shorter (`/24`s → `/22`) |
| Purpose | Segmentation, conservation | Smaller routing tables |

**Network address vs Broadcast address:**

| | Network address | Broadcast address |
|--|----------------|-------------------|
| Host bits | All `0` | All `1` |
| Position in block | First address | Last address |
| Assignable to a host? | No | No |
| Meaning | Names the subnet | Reaches all hosts on the subnet |

---

## 🔒 Security Perspective

- **Segmentation limits blast radius.** Putting servers, user endpoints, and guests on separate subnets means a compromised guest device can't directly reach server subnets — the router and its ACLs/firewall sit in between. This is the backbone of **network segmentation** and micro-segmentation strategies.
- **Broadcast containment.** Because broadcasts stay inside a subnet, smaller subnets shrink the surface for broadcast-based attacks and reconnaissance (e.g. ARP-based scanning is limited to the local subnet).
- **Directed-broadcast abuse (Smurf attack).** Historically, an attacker could ping a subnet's broadcast address with a spoofed source to flood a victim. Modern routers drop directed broadcasts by default — keep that off.
- **Correct sizing reduces mistakes.** A too-large flat subnet (e.g. a `/16` for a small office) creates a huge, noisy broadcast domain and a wide attack surface. Right-sizing is a security control, not just tidiness.
- **Firewall/ACL rules are written per subnet.** Getting the network/broadcast/range right matters: an off-by-one in a rule can silently permit or block hosts.

> ⚠️ **Warning:** Overlapping subnets (two segments whose ranges intersect) cause unpredictable routing and can bypass intended firewall zones. Always verify blocks don't overlap when doing VLSM.

---

## ✅ Advantages

- Right-sized address allocation → less IPv4 waste.
- Smaller, contained broadcast domains → less noise, easier troubleshooting.
- Clean boundaries for VLANs, ACLs, and firewall zones (security segmentation).
- Route summarization → smaller, faster routing tables.
- Classless flexibility → the network/host line can sit anywhere.

## ⛔ Limitations

- Requires comfort with binary/bitwise thinking; error-prone under pressure.
- Poor planning fragments address space and complicates future growth.
- Every extra subnet "costs" 2 addresses (network + broadcast), so over-subnetting wastes space too.
- Doesn't by itself enforce security — it only creates boundaries; you still need ACLs/firewalls to police them.
- IPv4-centric mindset; IPv6 subnetting follows different conventions (typically `/64` per subnet, no `−2`).

---

## 🤔 Common Misconceptions

- **"The subnet mask and the IP class are the same thing."** No. Under CIDR, class is irrelevant — the `/prefix` alone defines the boundary. `10.0.0.0/24` is a Class-A address used with a `/24` mask; that's perfectly valid.
- **"A /24 gives 256 usable hosts."** It gives 256 *total* addresses but **254 usable** — you always lose the network and broadcast addresses.
- **"The network address is a wasted number for no reason."** It has a job: it *names* the subnet in routing tables and rules.
- **"Bigger prefix number = bigger network."** Opposite. A larger prefix (`/26`) means **more** network bits and **fewer** hosts — a *smaller* network. `/8` is huge; `/30` is tiny.
- **"You can assign the broadcast address to a host if you're careful."** No — hosts and switches treat all-ones as broadcast; assigning it breaks connectivity.
- **"/31 and /32 always lose two addresses."** Special cases: `/31` gives 2 usable on point-to-point links (RFC 3021); `/32` is a single host route.

---

## 💬 Interview Questions

**Beginner**
- *What does `/24` mean?* → 24 network bits; mask `255.255.255.0`; 256 total / 254 usable addresses.
- *How do you find the number of usable hosts from a prefix?* → `2^(32−prefix) − 2`.
- *What are the network and broadcast addresses?* → First (host bits all 0) and last (host bits all 1) addresses of the block; neither is assignable.

**Intermediate**
- *Given `10.1.4.130/26`, what's the network and broadcast?* → Block size 64 in the 4th octet; blocks at .0/.64/.128/.192. `.130` → network `10.1.4.128`, broadcast `10.1.4.191`, usable `.129–.190`.
- *What's the difference between subnetting and CIDR?* → Subnetting splits a network by borrowing host bits; CIDR is the classless notation/model that lets the boundary sit at any prefix and enables aggregation.
- *Why does `/26` win over `/24` in a routing table when both match?* → Longest-prefix match; more specific route wins.

**Scenario**
- *You have `192.168.1.0/24` and need 4 equal subnets. Design them.* → Borrow 2 bits → `/26`, block size 64: `192.168.1.0/26`, `.64/26`, `.128/26`, `.192/26`; 62 usable hosts each.
- *A department needs exactly 2 hosts on a router-to-router link. What prefix?* → `/30` (2 usable) for the classic answer, or `/31` (2 usable, RFC 3021) if the gear supports it — most efficient for point-to-point.

---

## 🎓 Certification Notes

- **Network+ (N10-00x):** Heavy on subnetting math — masks, CIDR, VLSM, calculating hosts/ranges quickly. Expect "given IP/prefix, find X" and "design N subnets" questions. Know the mask ↔ block-size table cold.
- **CCNA:** Subnetting and VLSM are foundational; you'll subnet by hand under time pressure, then apply it to addressing plans, ACLs, and route summarization. Practice the magic-number method for speed.
- **Security+:** Less raw math, more *why* — network segmentation, broadcast domains, and using subnets as security boundaries. Understand CIDR notation when reading firewall rules and ACLs.

---

## 🧠 Memory Trick

- **"Network low, broadcast high, usables in between."** First address (all 0s) is the network; last (all 1s) is broadcast.
- **Block size = `256 − mask`.** Then count in that step through the interesting octet.
- **"Bigger slash, smaller network."** More network bits = fewer hosts.
- **Mask octet powers (memorize left to right):** `128, 192, 224, 240, 248, 252, 254, 255` — that's `/25…/32` in the last octet, block sizes `128, 64, 32, 16, 8, 4, 2, 1`.

---

## 🧾 CIDR ↔ Mask ↔ Hosts table

Common IPv4 prefixes (host count uses `2^(32−n) − 2`, except the `/31` and `/32` special cases):

| CIDR | Subnet mask | Block size (last non-zero octet) | Total addresses | Usable hosts |
|------|-------------|----------------------------------|-----------------|--------------|
| /8  | 255.0.0.0       | 256 (in 2nd octet) | 16,777,216 | 16,777,214 |
| /16 | 255.255.0.0     | 256 (in 3rd octet) | 65,536     | 65,534     |
| /20 | 255.255.240.0   | 16 (in 3rd octet)  | 4,096      | 4,094      |
| /22 | 255.255.252.0   | 4 (in 3rd octet)   | 1,024      | 1,022      |
| /23 | 255.255.254.0   | 2 (in 3rd octet)   | 512        | 510        |
| /24 | 255.255.255.0   | 256 (4th octet)    | 256        | 254        |
| /25 | 255.255.255.128 | 128                | 128        | 126        |
| /26 | 255.255.255.192 | 64                 | 64         | 62         |
| /27 | 255.255.255.224 | 32                 | 32         | 30         |
| /28 | 255.255.255.240 | 16                 | 16         | 14         |
| /29 | 255.255.255.248 | 8                  | 8          | 6          |
| /30 | 255.255.255.252 | 4                  | 4          | 2          |
| /31 | 255.255.255.254 | 2                  | 2          | 2 (RFC 3021, point-to-point) |
| /32 | 255.255.255.255 | 1                  | 1          | 1 (single host route) |

---

## 🧮 Worked Examples with Solutions

### Worked Example 1 — Read a single subnet

**Question:** For `192.168.1.200/26`, find the subnet mask, network address, broadcast address, usable host range, and number of usable hosts.

**Solution:**

1. **Mask.** `/26` = 26 ones = `11111111.11111111.11111111.11000000` = **`255.255.255.192`**.
2. **Interesting octet** = the 4th (mask `192`). **Block size** = `256 − 192 = 64`.
3. **Blocks in the 4th octet:** `0, 64, 128, 192`. The IP's 4th octet is `200`. It falls in the block starting at **`192`** (since `192 ≤ 200 < 256`).
   → **Network address = `192.168.1.192`.**
4. **Next block** would start at `192 + 64 = 256`, i.e. the block ends the octet. So **broadcast = `192.168.1.255`** (one below the next network).
5. **Usable range** = `192.168.1.193` → `192.168.1.254`.
6. **Usable hosts** = `2^(32−26) − 2 = 2^6 − 2 = 64 − 2 = 62`.

| Field | Value |
|-------|-------|
| Mask | 255.255.255.192 |
| Network | 192.168.1.192 |
| Broadcast | 192.168.1.255 |
| Usable range | 192.168.1.193 – 192.168.1.254 |
| Usable hosts | 62 |

---

### Worked Example 2 — VLSM: split one block for different needs

**Question:** You own `192.168.5.0/24`. Design subnets for these segments, using the smallest prefix that fits each (VLSM). Allocate largest-first to avoid overlap.

- **Sales:** 100 hosts
- **Engineering:** 50 hosts
- **Management:** 25 hosts
- **Router link (point-to-point):** 2 hosts

**Solution — pick a prefix per requirement**, using "usable = `2^h − 2`":

| Segment | Hosts needed | Host bits `h` (2^h−2 ≥ need) | Prefix | Block size |
|---------|-------------|------------------------------|--------|-----------|
| Sales | 100 | 7 → 126 usable | /25 | 128 |
| Engineering | 50 | 6 → 62 usable | /26 | 64 |
| Management | 25 | 5 → 30 usable | /27 | 32 |
| Router link | 2 | 2 → 2 usable | /30 | 4 |

Now **assign blocks largest-first**, each starting where the previous one ended:

1. **Sales `/25`** — start at `.0`. Network `192.168.5.0`, broadcast `192.168.5.127`, usable `.1–.126`. Next free = `.128`.
2. **Engineering `/26`** — start at `.128`. Network `192.168.5.128`, broadcast `192.168.5.191`, usable `.129–.190`. Next free = `.192`.
3. **Management `/27`** — start at `.192`. Network `192.168.5.192`, broadcast `192.168.5.223`, usable `.193–.222`. Next free = `.224`.
4. **Router link `/30`** — start at `.224`. Network `192.168.5.224`, broadcast `192.168.5.227`, usable `.225–.226`. Next free = `.228`.

| Segment | CIDR | Network | Broadcast | Usable range | Usable |
|---------|------|---------|-----------|--------------|--------|
| Sales | 192.168.5.0/25 | .0 | .127 | .1 – .126 | 126 |
| Engineering | 192.168.5.128/26 | .128 | .191 | .129 – .190 | 62 |
| Management | 192.168.5.192/27 | .192 | .223 | .193 – .222 | 30 |
| Router link | 192.168.5.224/30 | .224 | .227 | .225 – .226 | 2 |

Everything fits inside the original `/24` with room to spare (`.228–.255` still free), and no ranges overlap. That's the whole point of **VLSM** — different-sized subnets from one block, allocated largest-first so the boundaries line up cleanly.

> 💡 **Tip:** Always subnet **largest requirement first**. If you place small subnets first, you can strand address space and force overlaps.

---

## 🗺️ Learning Path

```mermaid
flowchart LR
    A["Binary basics + IPv4 addressing"] --> B["Address classes & subnet masks"]
    B --> C["Subnetting & CIDR (this topic)"]
    C --> D["VLSM & route summarization"]
    C --> E["VLANs, ACLs, NAT, DHCP scopes"]
    D --> F["IP routing & routing tables"]
    F --> G["IPv6 addressing"]
```

---

## 📺 Video References & Resources

### Best Hindi Video
- **Title:** Lec-51: Subnetting in CIDR Addressing | Classless Inter-Domain Routing in Hindi with Example
- **Channel:** Gate Smashers
- **Link:** https://www.youtube.com/watch?v=wvvoT-dpr8o
- **Approx duration:** ~12 min
- **Why recommended:** Gate Smashers is a trusted Hindi channel for computer networks. This lecture walks through CIDR subnetting with worked numericals — ideal for GATE/CCNA-style practice. Pair it with the same series' *Lec-49: Subnetting in Classful Addressing* (https://www.youtube.com/watch?v=rdb2ki4iGuo) and *Lec-50: VLSM in Hindi with Examples* (https://www.youtube.com/watch?v=mhVATrk0OhU).

### Best English Video
- **Title:** IP Addressing and Subnetting | CIDR | Subnet
- **Channel:** TechTerms
- **Link:** https://www.youtube.com/watch?v=OqsXzkXfwRw
- **Approx duration:** ~15 min
- **Why recommended:** Clear, example-driven walk-through of CIDR notation, subnet masks, and address math. For a longer, hands-on treatment, **NetworkChuck's "You Suck at Subnetting" series** on YouTube drills the pattern until it's muscle memory — search: [NetworkChuck subnetting](https://www.youtube.com/results?search_query=networkchuck+subnetting). (Search link, not a single verified video.)

### Official Documentation & Deeper Reading
- **Cloudflare Learning Center** — "What is a subnet?" / subnet mask explainer: https://www.cloudflare.com/learning/network-layer/what-is-a-subnet/
- **RFC 1518 / RFC 1519** — the CIDR architecture and allocation strategy (IETF).
- **RFC 950** — original subnetting procedure for IPv4.
- **RFC 3021** — using `/31` prefixes on point-to-point links.
- **Cisco / CCNA study guides** — subnetting chapters cover the magic-number method and VLSM.
- **Hands-on idea:** In **Cisco Packet Tracer**, build the Worked Example 2 network — four subnets off `192.168.5.0/24` — assign gateways, and confirm hosts on different subnets can only talk through the router. Or open **Wireshark**, capture ARP traffic, and confirm broadcasts never cross a subnet boundary.

---

## 📌 Summary

- IPv4 addresses = 32 bits split into **network** + **host** by the **subnet mask**; the number of network bits is the **`/prefix`** (CIDR).
- **Subnetting** borrows host bits to make smaller networks; **CIDR** removes the fixed A/B/C boundaries so the split can sit anywhere and routes can be aggregated.
- From a prefix: host bits `= 32 − n`, total `= 2^(32−n)`, **usable `= 2^(32−n) − 2`** (except `/31` and `/32`).
- **Network address** = first (host bits 0); **broadcast** = last (host bits 1); neither is assignable.
- **Magic number** = `256 − interesting-octet mask`; subnets step by that block size.
- **VLSM** = different prefixes per segment; always allocate **largest-first** to avoid overlap.
- Bigger prefix number → **smaller** network. `/24` = 254 usable, `/26` = 62, `/30` = 2.
- Subnets are security and broadcast boundaries — the foundation for VLANs, ACLs, and segmentation.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What does the CIDR abbreviation stand for?

- A. Classful Internet Domain Routing
- B. Classless Inter-Domain Routing
- C. Classified Internal Data Routing
- D. Common Internet Directory Registry

<details><summary>Answer</summary>

**B.** CIDR is Classless Inter-Domain Routing, which removes fixed A/B/C boundaries.

</details>

**Q2.** What subnet mask does `/24` correspond to?

- A. 255.255.0.0
- B. 255.0.0.0
- C. 255.255.255.0
- D. 255.255.255.192

<details><summary>Answer</summary>

**C.** /24 means 24 network bits = 255.255.255.0.

</details>

**Q3.** How is the number of usable hosts calculated from a prefix?

- A. 2^(32−n)
- B. 2^(32−n) − 2
- C. 2^n − 2
- D. 256 − n

<details><summary>Answer</summary>

**B.** Usable hosts = 2^(32−n) − 2 (subtracting the network and broadcast addresses), except the /31 and /32 special cases.

</details>

**Q4.** In a subnet block, which address has all host bits set to 0?

- A. The broadcast address
- B. The default gateway
- C. The network address
- D. The first usable host

<details><summary>Answer</summary>

**C.** The network address has all host bits 0; the broadcast address has all host bits 1.

</details>

**Q5.** What is the block size formula for the interesting octet?

- A. 256 − mask octet value
- B. mask octet value − 256
- C. 32 − prefix
- D. mask octet value / 2

<details><summary>Answer</summary>

**A.** Block size (magic number) = 256 − the mask value of the interesting octet.

</details>

### 🟡 Medium

**Q6.** Why was classful addressing wasteful?

- A. Classes required binary math routers couldn't do
- B. A 300-host need forced a whole Class B (65,000+ addresses) because a Class C (254) was too small
- C. Classes couldn't be summarized into routes
- D. Every class needed its own DHCP server

<details><summary>Answer</summary>

**B.** Fixed class sizes stranded huge blocks — 300 hosts jumped to a Class B — which CIDR/subnetting fixed by right-sizing.

</details>

**Q7.** When a host decides whether a destination is local or remote, what operation does it perform?

- A. It compares MAC addresses directly
- B. It ANDs its own IP and the destination IP with the mask and compares the results
- C. It queries the DHCP server
- D. It checks the broadcast address

<details><summary>Answer</summary>

**B.** The host ANDs both its own and the destination IP with its mask; matching networks mean local delivery, otherwise send to the gateway.

</details>

**Q8.** In a routing table, why does a `/26` route win over a `/24` route when both match a destination?

- A. Lower prefixes always win
- B. Longest-prefix match — more network bits is more specific and wins
- C. /26 routes are added first
- D. /24 routes are only for classful networks

<details><summary>Answer</summary>

**B.** Routers use longest-prefix match; the more specific (longer prefix) route is chosen.

</details>

**Q9.** How does a `/31` prefix differ from the classic "usable = 2^h − 2" rule?

- A. It gives 0 usable addresses always
- B. RFC 3021 allows both addresses on point-to-point links, giving 2 usable
- C. It gives 4 usable addresses
- D. It cannot be used at all

<details><summary>Answer</summary>

**B.** RFC 3021 lets a /31 use both of its two addresses on point-to-point links (no broadcast needed), so it yields 2 usable.

</details>

**Q10.** What is the difference between subnetting and supernetting/aggregation?

- A. They are the same operation
- B. Subnetting splits one network into smaller ones (longer prefix); supernetting combines many into one bigger prefix (shorter prefix)
- C. Subnetting shortens the prefix; supernetting lengthens it
- D. Supernetting only works on IPv6

<details><summary>Answer</summary>

**B.** Subnetting lengthens the prefix to split networks; supernetting shortens it to aggregate many networks and shrink routing tables.

</details>

### 🔴 Difficult

**Q11.** For `192.168.1.200/26`, what are the network and broadcast addresses?

- A. Network 192.168.1.192, broadcast 192.168.1.255
- B. Network 192.168.1.128, broadcast 192.168.1.191
- C. Network 192.168.1.200, broadcast 192.168.1.255
- D. Network 192.168.1.192, broadcast 192.168.1.223

<details><summary>Answer</summary>

**A.** Block size 64 gives blocks 0/64/128/192; .200 falls in the .192 block, so network = .192 and broadcast = .255.

</details>

**Q12.** You own `192.168.5.0/24` and must fit Sales (100), Engineering (50), Management (25), and a router link (2 hosts) using VLSM. What is the correct largest-first prefix choice?

- A. /25, /26, /27, /30
- B. /24, /25, /26, /27
- C. /26, /26, /27, /31
- D. /25, /25, /26, /30

<details><summary>Answer</summary>

**A.** Sales needs /25 (126), Engineering /26 (62), Management /27 (30), router link /30 (2), allocated largest-first.

</details>

**Q13.** For `172.16.20.75/20`, what is the network address and usable host count?

- A. Network 172.16.20.0, 254 hosts
- B. Network 172.16.16.0, 4094 hosts
- C. Network 172.16.0.0, 65534 hosts
- D. Network 172.16.32.0, 4094 hosts

<details><summary>Answer</summary>

**B.** /20 mask 255.255.240.0, block size 16 in the 3rd octet; 20 sits in the 16 block, so network = 172.16.16.0 with 2^12 − 2 = 4094 hosts.

</details>

**Q14.** A guest device on `192.168.10.192/27` tries to ARP-scan the staff LAN on `192.168.10.0/25`. Why does the scan fail, and what actually controls guest-to-staff traffic?

- A. ARP works fine across subnets; nothing controls it
- B. A broadcast (ARP) never crosses a subnet boundary, so the router and its ACLs control inter-subnet traffic
- C. The switch blocks all ARP
- D. The guest subnet has no broadcast address

<details><summary>Answer</summary>

**B.** ARP broadcasts stay within a subnet, so guests can't ARP-scan staff; the router/ACLs decide what's permitted between subnets.

</details>

**Q15.** A department needs exactly 2 hosts on a router-to-router link and wants the most efficient allocation. Which prefix(es) are appropriate?

- A. /24 only
- B. /28, because it rounds up nicely
- C. /30 (2 usable, classic) or /31 (2 usable via RFC 3021 if the gear supports it)
- D. /29, to leave room for growth

<details><summary>Answer</summary>

**C.** A /30 gives exactly 2 usable hosts (classic answer); /31 also gives 2 usable on point-to-point links per RFC 3021 and is the most efficient.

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
