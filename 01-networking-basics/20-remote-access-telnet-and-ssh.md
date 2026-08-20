# Remote Access: Telnet and SSH 🔐

> **In one line:** Telnet and SSH both let you log into a remote device over the network and run commands as if you were sitting at its console — but Telnet sends everything (including your password) in plain text, while SSH encrypts the whole session.
> **Where it fits:** Learn before → TCP/IP basics, TCP ports, the client-server model. Learn next → Public-key cryptography, VPNs, secure file transfer (SFTP/SCP). Related → HTTP vs HTTPS, FTP vs FTPS.

| For exams | Difficulty | Prerequisites |
|-----------|-----------|---------------|
| Security+, Network+, CCNA | Beginner/Intermediate | TCP/IP, ports, client-server model |

---

## 🧩 1. Why was this introduced?

Servers, routers, and switches often live somewhere you can't physically reach — a data center rack, a branch office, a cloud region. You still need to log in, check status, and change configuration. Walking to the device and plugging in a console cable doesn't scale.

**Remote access** protocols solve this: they let an administrator open a text session to a remote machine over a TCP/IP network and type commands as if they were at the local keyboard.

- **Telnet** was the early answer. It's a network protocol used to remotely access and manage devices over a TCP/IP network. It lets an administrator log into a device and issue commands. It works, and it's simple — but it was designed for trusted networks in an era when packet sniffing wasn't a daily threat.
- **SSH (Secure Shell)** was introduced to fix Telnet's fatal flaw: Telnet transmits *all* data, **including login credentials, in plain text.** SSH does the same job but encrypts the connection.

> 🔑 **Key idea:** Same purpose (remote command-line access), completely different security. That difference is the entire reason SSH exists.

---

## 📖 2. What is it?

### Telnet

> **Telnet is a network protocol used to remotely access and manage devices over a TCP/IP network. It operates on port 23. Telnet allows an administrator to log into a device and issue commands, but it transmits all data, including login credentials, in plain text.**
>
> - **Uses TCP on port 23.**
> - **Insecure:** Sends data, including credentials, in plain text.

Telnet gives you an interactive terminal (a "virtual terminal") on the remote host. Whatever you type is sent to the server; whatever the server prints comes back to your screen. There is no built-in encryption and, in practice, weak authentication.

### SSH (Secure Shell)

> **SSH (Secure Shell) is a protocol used to securely access and manage devices remotely over a TCP/IP network. SSH encrypts data and protects against attacks like IP spoofing, DNS spoofing, and IP source routing. It operates on port 22 and provides a secure remote administration.**
>
> - **Uses TCP on port 22.**
> - **Secure:** Encrypts data, protecting against various network attacks.
> - **Replacement for Telnet:** SSH is preferred over Telnet due to its encryption and security.

SSH does everything Telnet does, then wraps the session in strong encryption and mutual authentication. It also became a secure transport for other things — remote file copy (SCP), secure file transfer (SFTP), and port forwarding ("SSH tunneling").

> 📝 **Note:** "Secure Shell" describes the goal — a *shell* (command-line session) that is *secure*. It's a protocol, not a single program; OpenSSH is the most common implementation.

---

## ⭐ 3. Why is it important?

Remote administration is a daily task for anyone who runs networks or servers, so a security pro must know exactly what crosses the wire.

- **It's a top exam topic.** Security+, Network+, and CCNA all test the port numbers (23 vs 22) and the plaintext-vs-encrypted distinction.
- **It's a real attack surface.** A single Telnet login on an untrusted network can hand an attacker admin credentials. Knowing why is core security literacy.
- **It shapes hardening standards.** "Disable Telnet, use SSH" is one of the most common device-hardening recommendations you'll ever give or follow.

---

## ⚙️ 4. How does it work?

Both protocols follow the **client-server model** over **TCP**:

1. The device you want to manage runs a **server** (a Telnet daemon on TCP 23, or an SSH daemon on TCP 22) that listens for connections.
2. You run a **client** on your machine and connect to the server's IP and port.
3. TCP establishes a reliable connection (the three-way handshake).
4. You authenticate (username/password, or with SSH, optionally keys).
5. You get an interactive shell: keystrokes go to the server, output comes back.

The crucial difference happens between steps 3 and 5.

- **Telnet** sends your username, password, commands, and the server's responses **as readable text**. Anyone who can capture the traffic reads all of it.
- **SSH** first negotiates encryption keys, then verifies the server's identity, then authenticates you — and everything after that is **encrypted**. A sniffer sees only ciphertext.

---

## 🔬 5. Internal Working

### Telnet session (simplified)

- Client opens a TCP connection to port 23.
- A short option negotiation happens (terminal type, echo behavior).
- The login prompt, your typed password, every command, and every byte of output travel as **cleartext TCP payloads**.
- Because nothing is encrypted, a packet capture reconstructs the whole session — including the password — trivially.

### SSH session (simplified)

SSH runs in layered phases over one TCP connection to port 22:

1. **Version/protocol exchange** — client and server announce SSH versions.
2. **Key exchange (transport layer)** — using a Diffie-Hellman-style exchange, both sides derive a shared secret **without ever sending it in the clear**. This yields **session keys** used for symmetric encryption.
3. **Server authentication** — the server presents its **host key** so the client can confirm it's talking to the right machine (this is what defeats IP/DNS spoofing — an impostor can't reproduce the real server's key). The client caches the host key (the `known_hosts` file) and warns loudly if it ever changes.
4. **User authentication** — you prove who you are, by password *inside* the encrypted tunnel, or by **public-key authentication** (see below).
5. **Encrypted channels** — the interactive shell, file transfers, and any forwarded ports all ride inside the encrypted session.

> 🔑 **Key idea:** SSH encrypts *before* you ever type your password. Telnet never encrypts at all. That single ordering is why one is safe and the other isn't.

---

## 🧱 6. Components

- **Telnet server / SSH server (daemon):** listens on the device (TCP 23 / TCP 22) and provides the shell.
- **Telnet client / SSH client:** the program you run (`telnet`, `ssh`, PuTTY, etc.) to connect.
- **TCP transport:** both rely on TCP for a reliable, ordered byte stream.
- **Host key (SSH):** the server's identity key — lets the client detect impersonation.
- **Session keys (SSH):** short-lived symmetric keys that encrypt the actual data.
- **User credentials:** a password for both; SSH additionally supports a **key pair** (private + public key).
- **`known_hosts` / `authorized_keys` (SSH):** files that store trusted server host keys and the public keys allowed to log in.

---

## 🌐 7. Real-World Example

You're a network engineer at home, and a switch in a branch office three cities away starts dropping a VLAN. You SSH to the branch router (`ssh admin@203.0.113.10`), your client verifies the router's host key, you authenticate with a private key, and you fix the VLAN — all over the public Internet, fully encrypted. Even though the traffic crosses many untrusted hops, no one along the way can read your password or your config commands.

Now imagine the same device only had **Telnet** enabled. The moment you logged in over the Internet, your admin password would cross those same untrusted hops **in plain text** — one sniffer anywhere on the path captures it. That's exactly why the branch device should have Telnet disabled and SSH required.

---

## 🪜 8. Step-by-Step Workflow (SSH login with a key)

1. Generate a key pair once on your machine (private key stays with you, public key is shared).
2. Copy your **public key** into the server's `authorized_keys` file.
3. Run `ssh user@host`.
4. TCP connects to port 22; SSH negotiates encryption via key exchange.
5. The server presents its host key; your client checks it against `known_hosts`.
6. The server challenges you; your client proves possession of the **private key** — the private key never leaves your machine.
7. You're dropped into an encrypted shell. Every command and response is encrypted end to end.
8. You log out; the session and its keys are torn down.

> 💡 **Tip:** For Telnet the workflow is the same shape but shorter — connect to port 23, type username, type password, get shell — with zero encryption at any step.

---

## 📊 9. Diagram

```mermaid
sequenceDiagram
    participant A as Admin (client)
    participant N as Untrusted Network
    participant S as Server (device)

    Note over A,S: TELNET (port 23) — everything readable
    A->>N: "username: admin" (plaintext)
    N->>S: forwards plaintext
    A->>N: "password: hunter2" (plaintext)
    N-->>N: sniffer reads password!
    N->>S: forwards plaintext

    Note over A,S: SSH (port 22) — encrypted after key exchange
    A->>S: key exchange (derive session keys)
    S->>A: host key (proves identity)
    A->>S: authenticate (encrypted)
    A->>S: commands (encrypted ciphertext)
    N-->>N: sniffer sees only ciphertext
```

```mermaid
flowchart LR
    C["Client"] -->|TCP 23 plaintext| T["Telnet server"]
    C -->|TCP 22 encrypted| K["SSH server"]
    style T fill:#f8d7da,stroke:#c00
    style K fill:#d4edda,stroke:#080
```

---

## 🔁 10. Comparison Table

| | **Telnet** | **SSH (Secure Shell)** |
|---|-----------|------------------------|
| **Port** | TCP 23 | TCP 22 |
| **Encryption** | None — plain text | Encrypted (strong crypto) |
| **Credentials** | Sent in clear text | Protected inside encrypted tunnel |
| **Server identity check** | None | Host key verifies the server (defeats spoofing) |
| **Authentication options** | Password only | Password **or** public-key |
| **Protects against sniffing / spoofing** | No | Yes — resists IP spoofing, DNS spoofing, IP source routing |
| **Extra features** | Just a terminal | Secure file transfer (SFTP/SCP), port forwarding/tunneling |
| **Use today** | Legacy / avoid | Standard for remote admin |

> ⚠️ **Security takeaway:** never use Telnet over an untrusted network — anyone capturing traffic sees your password. **SSH** is the encrypted replacement and the modern default for remote device management.

---

## 🛡️ 11. Security Perspective

**Why Telnet is a security risk:** Telnet sends *everything* in plain text — the username, the password, every command, and every response. On a shared or untrusted network, an attacker running a packet sniffer (or performing a man-in-the-middle attack) can:

- **Capture credentials** directly off the wire and reuse them.
- **Read and modify** commands and output (no integrity protection).
- **Impersonate the server**, because Telnet never verifies the server's identity — leaving it open to **IP spoofing, DNS spoofing, and IP source routing** style attacks.

**How SSH mitigates each of these:**
- **Encryption** hides credentials and data from sniffers.
- **Host keys** verify you're connected to the real device, defeating spoofing/MITM.
- **Public-key authentication** removes the reusable password from the picture entirely.

**Best practices:**
- Disable Telnet on every device; allow only SSH for remote management.
- Prefer **key-based** authentication over passwords; protect private keys with a passphrase.
- Verify the host key fingerprint on first connect; investigate any "host key changed" warning.
- Restrict SSH access by firewall/ACL and, where possible, a bastion/jump host.

> 🎯 **Exam:** If a question shows credentials captured in a packet capture, the culprit is almost always a plaintext protocol like **Telnet** (or FTP/HTTP). The fix is the encrypted equivalent — **SSH**.

---

## ✅ 12. Advantages

**Telnet**
- Simple, lightweight, universally available.
- Handy for quick, non-sensitive port/connectivity testing on a *trusted* LAN.

**SSH**
- Encrypts the entire session — credentials and data are safe from sniffers.
- Verifies server identity, resisting spoofing and man-in-the-middle attacks.
- Supports strong key-based authentication.
- Doubles as a secure transport for file transfer (SFTP/SCP) and tunneling.

## ⛔ 13. Limitations

**Telnet**
- No encryption — credentials and data are exposed.
- No server authentication — vulnerable to spoofing.
- Unsuitable for any untrusted network; effectively deprecated for management.

**SSH**
- Slightly more setup (key management, host-key trust).
- Misconfigured or unpatched SSH servers, or leaked/unprotected private keys, can still be attacked — security depends on good key hygiene.

---

## 🤔 14. Common Misconceptions

- **"Telnet is fine on my internal network."** Internal networks aren't automatically trusted — insider threats and compromised hosts sniff LAN traffic too. Use SSH.
- **"SSH and HTTPS are the same thing."** Both use encryption, but SSH is for remote shell/administration (port 22); HTTPS is for web traffic (port 443). Different protocols, different jobs.
- **"SSH keys mean no password anywhere."** The *private key itself* should be protected with a passphrase; otherwise anyone who steals the key file logs in as you.
- **"Changing Telnet's port makes it safe."** Moving off port 23 hides it slightly but changes nothing — the traffic is still plaintext. Encryption is what matters.

---

## 💬 15. Interview Questions

**Beginner**
- *What ports do Telnet and SSH use?* → Telnet = **TCP 23**, SSH = **TCP 22**.
- *Why is Telnet considered insecure?* → It transmits all data, including credentials, in **plain text**, so anyone sniffing the network can read them.

**Intermediate**
- *How does SSH protect credentials that Telnet exposes?* → SSH negotiates encryption first, so authentication and all traffic ride inside an encrypted tunnel; it also verifies the server via a host key.
- *What's the advantage of key-based over password authentication in SSH?* → The private key never crosses the network and isn't a guessable/reusable password, reducing brute-force and credential-theft risk.

**Scenario**
- *A packet capture on a switch shows a router's admin password in readable text. What happened and how do you fix it?* → The router is being managed over **Telnet** (plaintext). Disable Telnet, enable **SSH**, rotate the exposed credential, and prefer key-based auth.

---

## 🎓 16. Certification Notes

- **Security+:** Know that Telnet (23) is an insecure, plaintext protocol and SSH (22) is its secure, encrypted replacement — a classic "insecure vs secure protocol pair," alongside FTP/FTPS and HTTP/HTTPS.
- **Network+:** Memorize the well-known ports (23, 22) and that SSH is the standard for secure remote management.
- **CCNA:** Expect to *configure* SSH on Cisco IOS (generate RSA keys, set `transport input ssh`, create a local user) and to **disable Telnet** as a hardening step.

---

## 🧠 17. Memory Trick

**"22 is two locks; 23 is bare."**
- SSH = **22** → the double "2" looks like two closed padlocks → **encrypted**.
- Telnet = **23** → one more, nothing to protect it → **plaintext**.

Or: **S**SH = **S**ecure; Telnet has no "S" — no security.

---

## 📌 18. Summary

- Telnet and SSH both give **remote command-line access** to devices over TCP/IP.
- **Telnet = TCP 23, plaintext** — credentials and data are exposed to anyone sniffing.
- **SSH = TCP 22, encrypted** — protects against sniffing, IP spoofing, DNS spoofing, and IP source routing.
- SSH **verifies the server** (host key) and supports **key-based authentication**, not just passwords.
- **Rule:** disable Telnet, use SSH — the modern default for remote administration.

---

## 🗺️ 19. Learning Path

```mermaid
flowchart LR
    P1["TCP/IP & ports"] --> P2["Client-server model"]
    P2 --> T["Remote Access: Telnet & SSH"]
    T --> N1["Public-key cryptography"]
    T --> N2["VPNs & secure tunnels"]
    T --> N3["Secure file transfer: SFTP / SCP"]
```

---

## 📺 20. Video References & Resources

### Best Hindi Video
- **Title:** Telnet vs SSH // What is Telnet Protocol? // What is Secure Shell Protocol // HINDI
- **Channel:** (Hindi networking tutorial)
- **Link:** https://www.youtube.com/watch?v=4kuLPc0AefA
- **Approx duration:** ~10 min
- **Why recommended:** Explains both protocols and their differences in Hindi with a beginner-friendly walkthrough.
- **Fallback search:** [Telnet vs SSH Hindi on YouTube](https://www.youtube.com/results?search_query=telnet+vs+ssh+hindi+networking)

### Best English Video
- **Title:** Telnet vs SSH Explained
- **Channel:** PowerCert Animated Videos
- **Link:** https://www.youtube.com/watch?v=tZop-zjYkrU
- **Approx duration:** ~5 min
- **Why recommended:** PowerCert's clear animation contrasts plaintext Telnet with encrypted SSH — ideal for Security+/Network+ port and security recall.
- **Also useful:** [SSH vs. Telnet | Network Protocols](https://www.youtube.com/watch?v=PfkUJ6j0oW4)

### Official Documentation & Deeper Reading
- **Cisco:** IOS Secure Shell (SSH) configuration guides — how to enable SSH and disable Telnet on network devices.
- **Cloudflare Learning Center:** "What is SSH?" — accessible protocol overview.
- **OpenSSH manual (`man ssh`, `man sshd`):** authoritative reference for the most common SSH implementation.
- **Hands-on idea (Wireshark):** Capture a Telnet session on a lab network and reassemble the TCP stream — you'll see the password in plain text. Repeat with SSH and confirm you see only encrypted bytes. This one experiment makes the security difference unforgettable.
- **Hands-on idea (Packet Tracer):** Configure SSH on a Cisco router/switch (`crypto key generate rsa`, `transport input ssh`) and verify Telnet is refused.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What TCP port does Telnet use?

- A. TCP 21
- B. TCP 22
- C. TCP 23
- D. TCP 25

<details><summary>Answer</summary>

**C.** Telnet operates on TCP port 23.

</details>

**Q2.** What TCP port does SSH use?

- A. TCP 22
- B. TCP 23
- C. TCP 443
- D. TCP 80

<details><summary>Answer</summary>

**A.** SSH operates on TCP port 22.

</details>

**Q3.** What is Telnet's fatal security flaw?

- A. It uses too much bandwidth
- B. It transmits all data, including credentials, in plain text
- C. It only works on trusted LANs
- D. It requires a private key

<details><summary>Answer</summary>

**B.** Telnet sends everything, including login credentials, in plaintext, so anyone sniffing can read it.

</details>

**Q4.** What does SSH stand for?

- A. Simple Session Handler
- B. Secure Shell
- C. Secure Socket Host
- D. System Shell Host

<details><summary>Answer</summary>

**B.** SSH = Secure Shell — a secure command-line session.

</details>

**Q5.** Which protocol is the recommended replacement for Telnet?

- A. FTP
- B. HTTP
- C. SSH
- D. SNMP

<details><summary>Answer</summary>

**C.** SSH is the encrypted replacement for Telnet and the modern default for remote administration.

</details>

### 🟡 Medium

**Q6.** How does SSH protect the credentials that Telnet exposes?

- A. It sends the password before encryption
- B. It negotiates encryption first, so authentication and all traffic ride inside an encrypted tunnel
- C. It uses a longer password
- D. It changes the port number

<details><summary>Answer</summary>

**B.** SSH encrypts before you type your password; Telnet never encrypts, which is the single ordering difference that makes SSH safe.

</details>

**Q7.** What is the purpose of the SSH host key?

- A. To encrypt file transfers
- B. To let the client verify the server's identity, defeating IP/DNS spoofing
- C. To authenticate the user
- D. To assign the session port

<details><summary>Answer</summary>

**B.** The server presents its host key so the client confirms it's the right machine; an impostor can't reproduce it, defeating spoofing/MITM.

</details>

**Q8.** What is the advantage of key-based authentication over passwords in SSH?

- A. The public key never leaves the server
- B. The private key never crosses the network and isn't a guessable/reusable password
- C. It disables encryption for speed
- D. It removes the need for a host key

<details><summary>Answer</summary>

**B.** With key-based auth the private key stays on your machine and isn't a reusable password, reducing brute-force and credential-theft risk.

</details>

**Q9.** Beyond an interactive shell, what secure services does SSH also provide?

- A. DNS resolution and DHCP
- B. Secure file transfer (SFTP/SCP) and port forwarding/tunneling
- C. Web hosting
- D. VLAN tagging

<details><summary>Answer</summary>

**B.** SSH doubles as a secure transport for SFTP/SCP file transfer and for port forwarding ("SSH tunneling").

</details>

**Q10.** Which files store, respectively, trusted server host keys and the public keys allowed to log in?

- A. `hosts` and `passwd`
- B. `known_hosts` and `authorized_keys`
- C. `resolv.conf` and `sshd_config`
- D. `id_rsa` and `id_rsa.pub`

<details><summary>Answer</summary>

**B.** `known_hosts` caches trusted server host keys; `authorized_keys` lists the public keys permitted to log in.

</details>

### 🔴 Difficult

**Q11.** A packet capture on a switch shows a router's admin password in readable text. What happened and how do you fix it?

- A. The password was too short; lengthen it
- B. The router is managed over Telnet (plaintext); disable Telnet, enable SSH, rotate the exposed credential, prefer key-based auth
- C. The capture tool is faulty
- D. HTTPS was misconfigured

<details><summary>Answer</summary>

**B.** Readable credentials on the wire point to a plaintext protocol like Telnet; the fix is to disable it, require SSH, rotate the exposed password, and use keys.

</details>

**Q12.** Why is "Telnet is fine on my internal network" a misconception?

- A. Internal networks have no bandwidth
- B. Internal networks aren't automatically trusted — insider threats and compromised hosts can sniff LAN traffic too
- C. Telnet only works externally
- D. Internal traffic is always encrypted

<details><summary>Answer</summary>

**B.** LAN traffic can be sniffed by insiders or compromised hosts, so plaintext Telnet is a risk internally as well; use SSH.

</details>

**Q13.** During SSH login with a key, when does the private key leave your machine?

- A. During the key exchange
- B. It never leaves — the client proves possession of the private key without transmitting it
- C. When copied to authorized_keys
- D. During host-key verification

<details><summary>Answer</summary>

**B.** The private key stays on your machine; the client proves possession to the server's challenge without sending the key across the network.

</details>

**Q14.** Why does "changing Telnet's port makes it safe" fail as a security measure?

- A. Ports below 1024 require root
- B. Moving off port 23 only hides it slightly; the traffic is still plaintext, and encryption is what actually matters
- C. Telnet cannot change ports
- D. It breaks the client-server model

<details><summary>Answer</summary>

**B.** A non-standard port is security by obscurity; the data remains unencrypted, so it's still readable — only encryption (SSH) provides real protection.

</details>

**Q15.** Your SSH client shows a "host key changed" warning when connecting to a server you've used before. What does this indicate?

- A. A normal event to ignore
- B. The cached host key no longer matches — possibly a legitimate rebuild, but potentially a spoofing/MITM attack that must be investigated
- C. Your private key expired
- D. The server switched to Telnet

<details><summary>Answer</summary>

**B.** SSH warns loudly when the host key differs from `known_hosts`; it can be legitimate but may signal impersonation/MITM, so investigate before trusting.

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
