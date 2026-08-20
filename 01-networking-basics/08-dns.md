# DNS — The Domain Name System 🌐

> **In one line:** DNS is the Internet's phone book — it translates human-friendly domain names like `hotmail.com` into the numerical IP addresses computers actually use to find each other.
> **Where it fits:** Learn before → IP addressing (IPv4/IPv6), ports & sockets, the OSI/TCP-IP models. Learn next → HTTP/HTTPS, DHCP, load balancing & CDNs. Related → ARP (name→address at Layer 2), DHCP (which hands you a DNS server), NAT.

| For exams | Difficulty | Prerequisites |
|-----------|-----------|---------------|
| Security+, Network+, CCNA | Beginner/Intermediate | IP addressing, ports, UDP/TCP basics |

> 🔑 **Key idea:** DNS is a **hierarchical, distributed naming system** that maps domain names to IP addresses so people can use names instead of memorizing numbers. No single server holds the whole Internet — the work is split across a tree of servers, and answers are cached along the way.

---

## 1. 🧩 Why was this introduced?

Every device on a network is reached by an **IP address** — a number like `104.18.32.7`. Numbers are perfect for machines and terrible for humans. Nobody wants to type `142.250.190.78` to reach Google, and those numbers change over time as sites move between servers and data centers.

In the earliest days of the Internet, a single file called `HOSTS.TXT` listed every host name and its address. One master copy was maintained and everyone downloaded it. That worked for a few hundred machines. It completely fell apart as the network grew — the file got huge, it went stale instantly, and one central maintainer became a bottleneck and a single point of failure.

DNS was created to fix exactly that. Instead of one flat file, it spreads the naming data across a worldwide hierarchy of servers, each responsible for its own slice. It scales to billions of names, updates locally without a global rebuild, and keeps working even when parts of it are down.

---

## 2. 📖 What is it?

> **The Domain Name System (DNS) is a hierarchical and distributed naming system that translates human-readable domain names (like `hotmail.com`) into numerical IP addresses that computers use to identify each other on the network.** This process allows users to access websites using familiar names rather than complex IP addresses.

Two ideas make DNS work:

- **Hierarchical** — names are read right-to-left as a tree. In `mail.google.com.`, the trailing dot is the invisible **root**, then `.com` (a top-level domain), then `google` (a domain), then `mail` (a host/subdomain). Each level delegates authority to the level below it.
- **Distributed** — no server stores everything. Different servers are *authoritative* for different parts of the tree, and the answer to any query is assembled by asking the right servers in order.

DNS mostly runs over **UDP on port 53** for regular queries (fast, connectionless). It switches to **TCP on port 53** for large responses (over the classic 512-byte limit) and for **zone transfers** between servers.

> 📝 **Note:** A **domain name** is the readable label. A **zone** is the administrative chunk of the tree a given server is responsible for. A **record** is one entry inside a zone (name → value).

---

## 3. ⭐ Why is it important?

- **Almost nothing works without it.** Web, email, apps, updates, APIs — they all start with a name lookup. If DNS is down, users see "site can't be reached" even though the servers are perfectly healthy.
- **It's a control point.** Because every connection begins with a DNS query, DNS is where you can filter malware domains, enforce policy, and observe what a network is talking to.
- **It's a prime attack target.** Poison a resolver's cache or hijack a domain's records and you can silently send users to a server you control. That's why DNS security (covered below) is a core Security+ / interview topic.

---

## 4. ⚙️ How does it work?

At a high level, resolving a name is a chain of questions. Your computer doesn't walk the tree itself — it hands the job to a **resolver**, which does the legwork and caches the result.

The players:

1. **Stub resolver** — the tiny DNS client built into your OS. It knows one thing: "ask my configured DNS server." That server is usually learned via **DHCP** (e.g. your router, `8.8.8.8`, or `1.1.1.1`).
2. **Recursive resolver** (also called a *recursive/caching name server*) — the workhorse. It accepts your request and promises to come back with a final answer, doing all the intermediate lookups for you.
3. **Root name servers** — the top of the tree. They don't know `google.com`, but they know who runs `.com`. There are 13 root server *identities* (`a` through `m`), each backed by many machines worldwide via anycast.
4. **TLD name servers** — responsible for a top-level domain such as `.com`, `.org`, or `.in`. They don't know the final IP either, but they know which servers are authoritative for `google.com`.
5. **Authoritative name servers** — the servers that actually hold the real records for a specific domain. Their answer is the source of truth.

> 🔑 **Key idea:** Root and TLD servers are like a receptionist who doesn't know your friend's phone number but knows exactly which floor to send you to. The authoritative server is the friend who finally gives you the number.

---

## 5. 🔬 Internal Working

### Recursive vs. iterative queries

This is the detail exams love, and it's where beginners get confused. DNS uses **both** query styles, in different parts of the chain:

- **Recursive query** — "Give me the final answer; do all the work yourself." Your stub resolver sends a *recursive* query to the recursive resolver. The resolver is obligated to return a complete answer (the IP) or an error — never a "go ask someone else."
- **Iterative query** — "Tell me the best you know, and I'll ask the next server myself." The recursive resolver uses *iterative* queries when talking to the root, TLD, and authoritative servers. Each of those replies with a **referral** ("I don't have it, but here's who does") until the resolver reaches the authoritative server.

> 💡 **Tip:** Client → resolver = **recursive**. Resolver → root/TLD/authoritative = **iterative**. The client makes one request; the resolver makes several.

### The packet flow (cache miss, nothing cached anywhere)

For `www.example.com`, assuming empty caches:

1. Stub resolver → recursive resolver: *recursive* query "A record for `www.example.com`?"
2. Resolver → **root** server: *iterative* "Who handles `.com`?" → referral to the `.com` TLD servers.
3. Resolver → **`.com` TLD** server: *iterative* "Who's authoritative for `example.com`?" → referral to `example.com`'s authoritative servers (NS records + their addresses).
4. Resolver → **authoritative** server for `example.com`: *iterative* "A record for `www.example.com`?" → the real answer, e.g. `93.184.216.34`.
5. Resolver caches the answer (per its TTL) and returns it to the stub resolver.
6. Your browser opens a connection to `93.184.216.34`.

Most real lookups skip steps 2–4 entirely because the resolver already has the `.com` referral and often the answer itself cached. A fully cold lookup is the exception, not the rule.

### Transport details

- Queries and answers travel over **UDP/53** — one small packet each way, no handshake, fast.
- If a response is too big to fit (large record sets, or **DNSSEC**-signed answers), the server sets a "truncated" flag and the resolver **retries over TCP/53**.
- **Zone transfers** (a secondary server copying a full zone from a primary) always use **TCP/53** for reliability.

---

## 6. 🧱 Components

| Component | What it is | What it does |
|-----------|-----------|--------------|
| **Stub resolver** | DNS client in your OS/app | Sends one recursive query to the configured resolver |
| **Recursive resolver** | Caching name server (ISP, `8.8.8.8`, `1.1.1.1`) | Walks the hierarchy iteratively, caches, returns the final answer |
| **Root servers** | Top of the tree (`a`–`m`) | Refer queries to the correct TLD servers |
| **TLD servers** | Own a top-level domain (`.com`, `.in`) | Refer queries to the domain's authoritative servers |
| **Authoritative servers** | Hold a domain's real records | Give the definitive answer for their zone |
| **Zone file** | The data a server is authoritative for | Contains the records for one part of the tree |
| **Resource record** | One entry (name, type, TTL, value) | The actual mapping DNS returns |

### DNS record types (know these cold)

| Record | Maps / holds | Plain meaning | Example |
|--------|--------------|---------------|---------|
| **A** | Name → **IPv4** address | The classic name-to-IPv4 mapping | `example.com → 93.184.216.34` |
| **AAAA** | Name → **IPv6** address | Same idea for IPv6 ("quad-A") | `example.com → 2606:2800:220:1::` |
| **CNAME** | Name → **another name** | Alias; "this name is really that name, go resolve it" | `www.example.com → example.com` |
| **MX** | Domain → **mail server** | Where email for the domain should be delivered (has a priority) | `example.com → mail.example.com (10)` |
| **NS** | Domain → **name server** | Which servers are authoritative for the zone (used in delegation) | `example.com → ns1.example.com` |
| **PTR** | IP → **name** | **Reverse** lookup: address back to a name | `34.216.184.93.in-addr.arpa → example.com` |
| **TXT** | Name → **free text** | Arbitrary text; used for **SPF/DKIM/DMARC** email auth and domain verification | `"v=spf1 include:_spf.google.com ~all"` |

> ⚠️ **Warning:** A **CNAME can't coexist** with other records for the same exact name, and you can't put a CNAME at the root/apex of a domain (`example.com` itself) in standard DNS. Use an A/AAAA record there. This trips people up constantly.

> 📝 **Note:** **PTR** records live in the special `in-addr.arpa` (IPv4) and `ip6.arpa` (IPv6) zones and are commonly checked by mail servers to reduce spam.

---

## 7. 🏢 Real-World Example

You open a laptop on office Wi-Fi and type `mail.google.com`:

1. **DHCP** already told your laptop to use the office resolver at `10.0.0.1` (or a public one like `1.1.1.1`).
2. Your OS **stub resolver** first checks its own cache and the `hosts` file. Nothing there.
3. It sends a recursive query to `10.0.0.1`.
4. That resolver has recently looked up plenty of Google names, so `.com`'s servers and even `google.com`'s authoritative servers are already cached. It returns the **A record** in a couple of milliseconds.
5. Your browser connects to that IP over HTTPS.

At home it's the same story, but your resolver is usually your router forwarding to your ISP. In the cloud, services like Amazon **Route 53** or Azure DNS *are* the authoritative servers for a company's domain, and internal DNS resolves private service names inside a VPC.

---

## 8. 🪜 Step-by-Step Workflow

1. Application asks the OS to resolve a name.
2. **Stub resolver** checks local cache and `hosts` file. Hit → done.
3. Miss → send a **recursive** query to the configured resolver.
4. Resolver checks **its** cache. Hit and TTL not expired → return it. Done.
5. Miss → resolver sends an **iterative** query to a **root** server → gets a TLD referral.
6. Resolver queries the **TLD** server → gets an authoritative-server referral.
7. Resolver queries the **authoritative** server → gets the real record.
8. Resolver **caches** the answer using the record's **TTL**, then returns it to the stub.
9. Stub caches it too and hands the IP to the application.
10. Application opens the connection to that IP.

---

## 9. 📊 Diagram

**Resolution flow (cache miss — the full walk):**

```mermaid
sequenceDiagram
    participant App as Browser / App
    participant Stub as Stub Resolver (OS)
    participant Rec as Recursive Resolver
    participant Root as Root Server
    participant TLD as .com TLD Server
    participant Auth as Authoritative Server (example.com)

    App->>Stub: resolve www.example.com
    Stub->>Rec: recursive query (A?)
    Note over Rec: cache miss
    Rec->>Root: iterative: who handles .com?
    Root-->>Rec: referral → .com TLD servers
    Rec->>TLD: iterative: who is authoritative for example.com?
    TLD-->>Rec: referral → example.com NS
    Rec->>Auth: iterative: A record for www.example.com?
    Auth-->>Rec: 93.184.216.34
    Note over Rec: cache answer for TTL
    Rec-->>Stub: 93.184.216.34
    Stub-->>App: 93.184.216.34
    App->>App: connect to 93.184.216.34
```

**The name hierarchy:**

```mermaid
graph TD
    Root["(root) ."] --> COM[".com TLD"]
    Root --> ORG[".org TLD"]
    Root --> IN[".in TLD"]
    COM --> G["google.com (authoritative)"]
    COM --> E["example.com (authoritative)"]
    G --> MAIL["mail.google.com (host)"]
    G --> WWW["www.google.com (host)"]
```

---

## 10. 🔁 Comparison tables

**Recursive vs. iterative query**

| | Recursive query | Iterative query |
|--|-----------------|-----------------|
| Who asks | Client (stub) → resolver | Resolver → root/TLD/authoritative |
| Expected reply | The **final** answer or error | The **best referral** ("ask them next") |
| Work done by | The server that received it | The **asker** keeps going |
| Number of hops for the asker | One request | Several requests |

**Recursive resolver vs. authoritative server**

| | Recursive resolver | Authoritative server |
|--|--------------------|----------------------|
| Owns the data? | No — it looks it up and caches | Yes — it holds the real records |
| Answers with | Cached or fetched answers | Definitive answers for its zone |
| Example | `8.8.8.8`, `1.1.1.1`, ISP resolver | Route 53 / your domain's NS |

**Forward vs. reverse lookup**

| | Forward (A/AAAA) | Reverse (PTR) |
|--|------------------|---------------|
| Direction | Name → IP | IP → name |
| Zone used | Normal domain zone | `in-addr.arpa` / `ip6.arpa` |
| Typical use | Reaching a website | Anti-spam, logging, sanity checks |

---

## 11. 🛡️ Security Perspective

DNS was designed in a trusting era: classic DNS answers are **not authenticated**. Whatever comes back gets believed. That's the root of most DNS attacks.

**Common attacks**

- **DNS spoofing / cache poisoning** — the attacker injects a forged reply so the resolver caches a **wrong** IP. Users who trust the name then get sent to the attacker's server (phishing, malware, credential theft) — while still seeing the correct name in the address bar. Classic poisoning races the real answer or guesses the query's transaction ID/source port.
- **On-path (MITM) interception** — because queries are plaintext UDP, anyone on the path can read or tamper with them.
- **DNS hijacking** — changing a domain's records at the registrar or on a compromised resolver.
- **DNS tunneling** — smuggling data in and out of a network hidden inside DNS queries, often to bypass firewalls or exfiltrate data.
- **DDoS / amplification** — abusing open resolvers to flood a victim with large DNS responses.

**Defenses**

- **DNSSEC (DNS Security Extensions)** — adds **cryptographic signatures** to DNS records. A resolver can verify that an answer really came from the authoritative zone and wasn't altered, forming a **chain of trust** from the root down. DNSSEC provides **authenticity and integrity** — it proves the record is genuine. It does **not** encrypt the data (DNS stays public) and doesn't stop DDoS.
- **DNS over TLS (DoT)** and **DNS over HTTPS (DoH)** — **encrypt** the query between client and resolver so on-path snoops can't read or tamper with it. (Different goal from DNSSEC: privacy/confidentiality vs. record authenticity.)
- **Randomize source port + transaction ID**, use trusted resolvers, and **lock down / disable open recursion** on servers that shouldn't be public.
- **Filtering resolvers** (e.g. block known-malicious domains) as an early line of defense.

> 🎯 **Exam:** **DNSSEC = integrity + authentication, NOT encryption.** **DoH/DoT = encryption/privacy.** Confusing these two is a favorite trick question.

> ⚠️ **Warning:** Cache poisoning is dangerous precisely because the URL still looks correct. Users have no visual cue that the name resolved to a malicious IP — which is why record authenticity (DNSSEC) matters.

---

## 12. ✅ Advantages

- Human-friendly names instead of raw IP addresses.
- Massively **scalable** — hierarchy + delegation, no central master file.
- **Resilient** — anycast + many servers + caching keep it up during failures.
- **Fast** thanks to caching and TTLs; most lookups never leave the resolver.
- **Flexible** — change a server's IP by updating one record; the name stays the same.
- Enables load balancing, failover, and mapping many services to one domain.

## 13. ⛔ Limitations

- Classic DNS is **unauthenticated and unencrypted** by default → spoofing/snooping risk.
- **TTL / caching lag** — after a change, old answers linger until caches expire; DNS is *eventually* consistent, not instant.
- A resolver outage or misconfiguration can break access to healthy services.
- **UDP size limits** force TCP fallback for large or DNSSEC-signed answers.
- Central resolvers (or DoH providers) can see and log everything you look up — a privacy consideration.

---

## 14. 🤔 Common Misconceptions

- **"DNS stores websites / web pages."** No — it only maps names to addresses (and a few other record types). It never serves the actual content.
- **"My computer walks the DNS tree itself."** No — your stub resolver just asks a recursive resolver, which does the walking.
- **"DNS always uses UDP."** Mostly UDP/53, but it uses **TCP/53** for large responses and zone transfers.
- **"DNSSEC encrypts my DNS traffic."** No — DNSSEC **signs** records for integrity/authenticity. Encryption is **DoH/DoT**.
- **"A CNAME can point anywhere, including the domain apex."** No — a CNAME can't be at the apex and can't coexist with other records at the same name.
- **"A record changes take effect immediately everywhere."** No — caches honor the old **TTL** until it expires.
- **"CNAME and A do the same thing."** A gives an IP directly; CNAME is an alias to another *name* that still needs resolving.

---

## 15. 💬 Interview Questions

**Beginner**
- *What does DNS do?* → Translates human-readable domain names into IP addresses (and back, via PTR).
- *What port and transport does DNS use?* → UDP/53 normally; TCP/53 for large responses and zone transfers.
- *What's the difference between an A and an AAAA record?* → A maps to IPv4, AAAA maps to IPv6.

**Intermediate**
- *Explain recursive vs. iterative queries.* → Client sends a recursive query to the resolver (which must return a final answer); the resolver uses iterative queries to root/TLD/authoritative servers, each returning a referral.
- *What is TTL and why does it matter?* → Time a record may be cached. High TTL = faster/fewer lookups but slow propagation of changes; low TTL = quick updates but more query load.
- *When would DNS fall back to TCP?* → Responses larger than the UDP limit (e.g. big record sets, DNSSEC) and zone transfers.

**Scenario**
- *Users reach a fake login page even though the URL looks right. DNS-wise, what happened and how do you prevent it?* → Likely **cache poisoning / DNS spoofing** — the resolver cached a forged IP. Mitigate with **DNSSEC** (record authenticity), source-port/transaction-ID randomization, and trusted/filtering resolvers; add **DoH/DoT** to stop on-path tampering.
- *You lowered a record's TTL, updated the A record, and some users still hit the old server. Why?* → Resolvers and stubs still hold the **old cached answer** until the previous TTL expires; propagation isn't instant.

---

## 16. 🎓 Certification Notes

- **Security+**: DNS attacks (spoofing/poisoning, hijacking, tunneling, amplification) and defenses — **DNSSEC (integrity/authentication, not encryption)**, DoH/DoT (encryption), secure/filtering resolvers.
- **Network+**: Record types (A, AAAA, CNAME, MX, NS, PTR, TXT, plus SOA), forward vs. reverse (PTR/`in-addr.arpa`), internal vs. external DNS, recursive vs. iterative, TTL/caching, **UDP/TCP 53**.
- **CCNA**: Configure a device as a DNS client and (on IOS) a simple DNS server; understand name resolution in the packet-forwarding path and troubleshooting with `nslookup`/`dig`.

---

## 17. 🧠 Memory Trick

- **DNS = "Do Not Solve" it yourself** — hand the name to a resolver and let it do the walking.
- **Root → TLD → Authoritative** = **"Read The Address"** (top of tree → dot-com → the real owner).
- Records: **"A**ddress, **AAAA** = A four times = IPv6, **C**anonical **NAME** = alias, **M**ail e**X**change, **N**ame **S**erver, **P**oin**T**er = reverse, **T**e**XT** = notes/email auth."
- **DNSSEC S**igns (integrity); **Do**H/**Do**T = **Do** encrypt (privacy).

---

## 18. 📌 Summary

- DNS is a **hierarchical, distributed** system mapping domain names → IP addresses.
- Tree: **root → TLD → authoritative**; your **stub resolver** asks a **recursive resolver** that does the walking.
- **Recursive** query = client→resolver (final answer). **Iterative** = resolver→root/TLD/auth (referrals).
- Records: **A/AAAA** (IPv4/IPv6), **CNAME** (alias), **MX** (mail), **NS** (name servers), **PTR** (reverse), **TXT** (SPF/DKIM/DMARC, verification).
- **Caching + TTL** make it fast but delay changes until the TTL expires.
- Transport: **UDP/53**, **TCP/53** for large responses and zone transfers.
- Security: vulnerable to **spoofing/poisoning**; **DNSSEC** = authenticity/integrity, **DoH/DoT** = encryption.

---

## 19. 🗺️ Learning Path

```mermaid
graph LR
    A["IP addressing IPv4/IPv6"] --> B["Ports & UDP/TCP"]
    B --> C["DNS (this topic)"]
    C --> D["HTTP / HTTPS"]
    C --> E["DHCP"]
    C --> F["Load balancing & CDNs"]
    C --> G["DNS security: DNSSEC, DoH/DoT"]
```

---

## 20. 📺 Video References & Resources

### Best Hindi Video
- **Title:** Lec-81: Domain Name System (DNS) in Computer Networks
- **Channel:** Gate Smashers
- **Link:** https://www.youtube.com/watch?v=vhfRArT11jc
- **Approx duration:** ~10 min
- **Why recommended:** Gate Smashers explains the DNS hierarchy and resolution clearly in Hindi; a go-to for Indian students prepping GATE/university networking.

### Best English Video
- **Title:** An Overview of DNS — CompTIA Network+ (N10-008) 1.6
- **Channel:** Professor Messer
- **Link:** https://www.professormesser.com/network-plus/n10-008/n10-008-video/an-overview-of-dns-n10-008/
- **Approx duration:** ~10 min
- **Why recommended:** Exam-focused, precise, and free — Professor Messer maps DNS directly to Network+/Security+ objectives (record types, resolution, security).
- **Bonus:** "How DNS Works Under the Hood (Packet by Packet)" — https://www.youtube.com/watch?v=3FPaTvCJojQ for a packet-level view.

### Official Documentation & Deeper Reading
- **Cloudflare Learning Center — What is DNS / What is recursive DNS:** https://www.cloudflare.com/learning/dns/what-is-recursive-dns/
- **Amazon Route 53 docs** — authoritative DNS in the cloud: https://docs.aws.amazon.com/route53/
- **IETF** — DNS is defined across the RFC 1034/1035 family and DNSSEC in RFC 4033–4035 (cite by number only if you verify them first).
- **Hands-on idea:** In a terminal, run `nslookup example.com` and `dig +trace example.com` to watch the root → TLD → authoritative walk yourself. In **Wireshark**, filter on `dns` and load a page to see UDP/53 queries and responses live. In **Cisco Packet Tracer**, add a DNS server and a client to see A-record resolution end to end.

---

> 📝 **Note:** Definitions are preserved from the source study material; diagrams, tables, record details, and security content are added in the repo's house style.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What does DNS translate?

- A. MAC addresses into IP addresses
- B. Human-readable domain names into IP addresses
- C. Port numbers into service names
- D. IP addresses into MAC addresses

<details><summary>Answer</summary>

**B.** DNS translates domain names like hotmail.com into numerical IP addresses computers use.

</details>

**Q2.** What port and transport does DNS normally use?

- A. TCP/80
- B. UDP/53 normally (TCP/53 for large responses and zone transfers)
- C. UDP/443
- D. TCP/25

<details><summary>Answer</summary>

**B.** DNS uses UDP/53 for regular queries and falls back to TCP/53 for large responses and zone transfers.

</details>

**Q3.** Which record type maps a name to an IPv6 address?

- A. A
- B. AAAA
- C. CNAME
- D. MX

<details><summary>Answer</summary>

**B.** AAAA ("quad-A") maps a name to an IPv6 address; A maps to IPv4.

</details>

**Q4.** What does an MX record specify?

- A. The IPv4 address of a website
- B. Where email for the domain should be delivered (the mail server, with a priority)
- C. An alias to another name
- D. A reverse lookup

<details><summary>Answer</summary>

**B.** MX records point a domain to its mail server(s), with a priority value.

</details>

**Q5.** What is a PTR record used for?

- A. Forward lookup (name → IP)
- B. Reverse lookup (IP → name)
- C. Storing SPF text
- D. Delegating a zone

<details><summary>Answer</summary>

**B.** PTR records do reverse lookups (IP → name) and live in the in-addr.arpa / ip6.arpa zones.

</details>

### 🟡 Medium

**Q6.** In DNS resolution, which exchange is recursive versus iterative?

- A. Client → resolver is iterative; resolver → root/TLD is recursive
- B. Client → resolver is recursive; resolver → root/TLD/authoritative is iterative
- C. Both are recursive
- D. Both are iterative

<details><summary>Answer</summary>

**B.** The client sends one recursive query to the resolver, which then uses iterative queries (getting referrals) up the hierarchy.

</details>

**Q7.** What is the role of a recursive resolver versus an authoritative server?

- A. The recursive resolver owns the records; the authoritative server just caches
- B. The recursive resolver looks up and caches answers; the authoritative server holds the real records for its zone
- C. Both own the data equally
- D. The authoritative server does the walking for clients

<details><summary>Answer</summary>

**B.** The recursive resolver walks the hierarchy and caches; the authoritative server is the source of truth for its zone.

</details>

**Q8.** What does TTL control, and what is the tradeoff of a high TTL?

- A. TTL sets the packet size; high TTL means bigger packets
- B. TTL is how long a record may be cached; high TTL means fewer lookups but slower propagation of changes
- C. TTL controls encryption strength
- D. TTL sets the port number

<details><summary>Answer</summary>

**B.** TTL is the cache lifetime; a high TTL reduces query load but delays propagation of record changes.

</details>

**Q9.** Why can't a CNAME record be placed at a domain's apex (e.g. example.com itself)?

- A. CNAMEs are IPv6 only
- B. A CNAME can't coexist with other records at the same name and isn't allowed at the apex in standard DNS; use A/AAAA there
- C. Apex records must be MX
- D. CNAMEs require TCP

<details><summary>Answer</summary>

**B.** A CNAME can't share a name with other records or sit at the apex; the apex needs an A/AAAA record.

</details>

**Q10.** What is the key difference between DNSSEC and DoH/DoT?

- A. DNSSEC encrypts; DoH/DoT sign records
- B. DNSSEC provides authenticity/integrity (signs records, does not encrypt); DoH/DoT encrypt the query for privacy
- C. They do the same thing
- D. DNSSEC is for IPv6 only

<details><summary>Answer</summary>

**B.** DNSSEC signs records for authenticity/integrity without encrypting; DoH/DoT encrypt the query between client and resolver.

</details>

### 🔴 Difficult

**Q11.** Users reach a fake login page even though the URL in the address bar looks correct. DNS-wise, what happened and how do you prevent it?

- A. ARP poisoning; fix with DAI
- B. DNS cache poisoning / spoofing — a forged IP was cached; mitigate with DNSSEC, source-port/transaction-ID randomization, trusted/filtering resolvers, and DoH/DoT against on-path tampering
- C. A CNAME loop; remove the alias
- D. TTL expiry; raise the TTL

<details><summary>Answer</summary>

**B.** A correct-looking URL resolving to a malicious IP is cache poisoning; DNSSEC (authenticity) plus randomization and encryption defend against it.

</details>

**Q12.** You lowered a record's TTL, updated the A record, yet some users still hit the old server. Why?

- A. The A record change failed
- B. Resolvers and stubs still hold the old cached answer until the previous TTL expires; propagation isn't instant
- C. DNSSEC blocked the change
- D. The apex needs a CNAME

<details><summary>Answer</summary>

**B.** Caches honor the previously cached answer until its old TTL expires, so DNS is eventually consistent, not instant.

</details>

**Q13.** For a fully cold lookup of www.example.com with empty caches, what is the correct order of iterative referrals the resolver follows?

- A. Authoritative → TLD → root
- B. Root (refers to .com TLD) → .com TLD (refers to example.com authoritative) → authoritative (returns the A record)
- C. TLD → root → authoritative
- D. Stub → root → stub

<details><summary>Answer</summary>

**B.** The resolver asks the root (gets a .com referral), then the .com TLD (gets the authoritative referral), then the authoritative server for the real record.

</details>

**Q14.** A security team notices unusually large volumes of oddly-encoded subdomain queries leaving the network toward one external domain. Which DNS abuse should they suspect?

- A. Zone transfer
- B. DNS tunneling — smuggling data inside DNS queries to bypass firewalls or exfiltrate data
- C. Reverse lookup flood
- D. TTL poisoning

<details><summary>Answer</summary>

**B.** Data smuggled inside DNS queries (often odd-looking subdomains) is DNS tunneling, used to bypass firewalls or exfiltrate data.

</details>

**Q15.** A resolver receives a DNSSEC-signed answer that is too large for a UDP packet. What happens, and does DNSSEC keep the data private?

- A. The query fails; DNSSEC encrypts it
- B. The server sets the truncated flag and the resolver retries over TCP/53; DNSSEC provides integrity/authenticity but does not encrypt (DNS stays public)
- C. It is dropped silently; DNSSEC hides the data
- D. It falls back to UDP/443; DNSSEC encrypts it

<details><summary>Answer</summary>

**B.** Oversized responses trigger a truncated flag and a TCP/53 retry; DNSSEC signs for authenticity/integrity but does not encrypt.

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
