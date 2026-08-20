# Cryptographic Solutions 🔐

> **What you'll learn:** how cryptography protects data using keys, hashing, certificates, and PKI — and the hardware and techniques that make it trustworthy.
> **Prerequisites:** the earlier modules; basic computer literacy.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| General Security Concepts (Domain 1.0) | 1.4 | Module 04 — Cryptographic Solutions | Foundation |

---

> 📺 **Watch — Professor Messer's free SY0-701 videos for objective 1.4** [![Watch on YouTube](https://img.shields.io/badge/%E2%96%B6_Watch_on_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/public-key-infrastructure-sy0-701/)
>
> - [Public Key Infrastructure — 1.4](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/public-key-infrastructure-sy0-701/)
> - [Encrypting Data — 1.4](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/encrypting-data-sy0-701/)
> - [Key Exchange — 1.4](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/key-exchange-sy0-701/)
> - [Encryption Technologies — 1.4](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/encryption-technologies-sy0-701/)
> - [Obfuscation — 1.4](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/obfuscation-sy0-701/)
> - [Hashing and Digital Signatures — 1.4](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/hashing-and-digital-signatures-sy0-701/)
> - [Blockchain Technology — 1.4](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/blockchain-technology-sy0-701/)
> - [Certificates — 1.4](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/certificates-sy0-701/)

---

## 1. In Plain English 🗣️

Imagine you want to mail a private letter. You're worried a nosy postal worker might open it and read it. So you put the letter inside a locked box before you send it. Only the person who has the right key can open the box.

That locked box is **encryption** (scrambling data so outsiders can't read it). The key that opens it is — well, a **key**.

**Cryptography** is just the science of scrambling information so only the right people can unscramble it. You use it every day without noticing. When you shop online and see the little padlock in your browser, cryptography is quietly doing two jobs:

1. It hides your card number from anyone snooping on the network.
2. It proves the website really is your bank, and not a lookalike fake.

But cryptography does more than hide secrets. It also answers three simple questions:

- *Has this been tampered with?* → that's **integrity**.
- *Is this really who they claim to be?* → that's **authentication**.
- *Can the sender later deny they sent it?* → stopping that is **non-repudiation**.

Different tools solve different pieces. Encryption hides. Hashing detects tampering. Digital signatures prove identity. Certificates and PKI make all of that trustworthy on the open internet.

> 🔑 **In simple terms:** Cryptography answers "keep it secret," "prove it wasn't changed," and "prove who sent it." Each tool in this module handles one of those jobs.

> 🖼️ *Suggested image: a padlock icon over a browser address bar showing `https://`, with a callout arrow to "your data is scrambled in transit."*

> 💡 **Tip:** You don't need to be a mathematician to pass Security+. You need to know *what each tool does*, *when to use it*, and *the vocabulary*. That's exactly what this module teaches.

---

## 2. Core Concepts 📚

Before the details, here's the whole toolbox on one page. Think of it like a workshop: each tool has one job, and you pick the right one for the goal in front of you.

```mermaid
mindmap
  root((Cryptographic Solutions))
    Encryption
      Symmetric (AES)
      Asymmetric (RSA / ECC)
      Levels
        Full-disk
        File
        Database
        Transport
    Hashing
      SHA-256 / SHA-3
      Salting
      Key stretching
    Trust
      PKI
      Certificates
      Digital signatures
    Obfuscation
      Steganography
      Tokenization
      Masking
    Hardware
      TPM
      HSM
      KMS
      Secure enclave
```

> 🔑 **In simple terms:** encryption keeps secrets, hashing proves nothing was changed, signatures and PKI prove *who* you are, and hardware keeps the keys safe. Everything below is just a variation on those four ideas.

### Symmetric vs. Asymmetric Encryption

> 📺 **Watch this topic —** [Encrypting Data (Professor Messer 1.4)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/encrypting-data-sy0-701/)

**Encryption** turns readable data (**plaintext**) into scrambled data (**ciphertext**) using a math recipe (an **algorithm**) and a key. There are two families of encryption. Telling them apart is worth easy exam points.

**Symmetric encryption** uses *one shared secret key* for both locking and unlocking. Picture a house key you copy and hand to a friend — the same key locks and unlocks the same door. It's very fast, so we use it for big jobs: whole files, entire disks, video streams. The catch is delivery: how do you get that one shared key to the other person safely in the first place, without anyone intercepting it?

> 🔑 **In simple terms:** Symmetric = one key does both. Fast, but you have a "how do I hand over the key" problem.

**Asymmetric encryption** (also called **public-key cryptography**) solves that delivery problem. Instead of one key, it uses a *pair* of keys that are mathematically linked: a **public key** and a **private key**. What one key locks, only the *other* one can unlock. You share your public key with the whole world — like a mail slot in your front door that anyone can drop a letter through. You keep your private key secret, because only it can open what came through the slot. It's slower than symmetric, so we save it for small jobs like handing over a symmetric key or signing something.

> 🔑 **In simple terms:** Asymmetric = a pair of keys. One's public (share it), one's private (guard it). Lock with one, and only the other can open it.

> 🔑 **Key idea:** In asymmetric crypto, **encrypt with the recipient's public key** so only their private key can open it (that gives you confidentiality). **Sign with your own private key** so anyone with your public key can confirm it came from you (that gives you authentication and non-repudiation).

### Public Key Infrastructure (PKI)

> 📺 **Watch this topic —** [Public Key Infrastructure (Professor Messer 1.4)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/public-key-infrastructure-sy0-701/)

Public keys are only useful if you can trust that a key really belongs to who it claims. Anyone can *say* "here's my public key" — how do you know they're telling the truth?

**PKI (Public Key Infrastructure)** is the whole system that answers that. It's the policies, hardware, software, and trusted organizations that create, hand out, and manage key pairs — plus the **digital certificates** that vouch for them. Think of it like the system behind passports: your passport is trusted because a recognized government issued it, using a known process. PKI is that trust system for public keys, at internet scale.

> 🔑 **In simple terms:** PKI is the "passport office" for public keys. It's what lets you trust that a key really belongs to who it says.

- **Public key usage:** shared openly. People use it to encrypt data *to* you, and to verify signatures *from* you.
- **Private key usage:** kept secret. You use it to decrypt data sent to you, and to create your signatures. If your private key leaks, an attacker can pretend to be you and read your secrets — so protecting it is priority number one.

### Key Exchange, Algorithms, and Key Length

> 📺 **Watch this topic —** [Key Exchange (Professor Messer 1.4)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/key-exchange-sy0-701/)

**Key exchange** is how two strangers agree on a shared symmetric key over an untrusted network — without an eavesdropper learning it. It sounds impossible. But a classic method called **Diffie-Hellman** lets both sides end up with the *same* secret without ever actually sending it.

Here's the analogy: two people each pick a secret paint color and mix it with a shared public color, out in the open. They swap the mixtures, then each stirs in their own secret color again. Both end up with the identical final shade — but anyone watching the swap can't reproduce it, because they never saw the secret colors.

> 🔑 **In simple terms:** Key exchange lets two people agree on a secret key in public, without ever mailing the key itself.

Here are the **algorithms** (the specific math recipes) you should recognize on exam day. The table below groups each one by what it's for.

| Type | Algorithm | Notes |
|------|-----------|-------|
| Symmetric | **AES** | Modern standard; 128/192/256-bit keys; fast and secure |
| Symmetric | **3DES** | Legacy, being retired |
| Asymmetric | **RSA** | Widely used for signing and key exchange; needs long keys (2048+ bits) |
| Asymmetric | **ECC** (Elliptic Curve) | Same security as RSA with much shorter keys — efficient for mobile/IoT |
| Key exchange | **Diffie-Hellman (DH / ECDHE)** | Agrees a shared key; ECDHE adds forward secrecy |

The one thing to remember: **AES** for bulk data, **RSA** and **ECC** for the public/private key math, and **Diffie-Hellman** for handing over the shared key. That's the cast of characters your browser uses every day.

**Key length** is simply how many bits are in the key. Longer keys are much harder to crack by brute force (trying every possible key) — each extra bit roughly doubles the effort. But here's the trap: you *cannot* compare lengths across the two families. A 256-bit AES key and a 3072-bit RSA key are roughly equal in strength, even though the numbers look wildly different, because the underlying math is completely different.

> 📝 **Exam tip:** Symmetric uses one key and is fast. Asymmetric uses a key *pair* and is slow. AES = symmetric. RSA / ECC / DH = asymmetric.

### Encryption Levels (What You Can Encrypt)

> 📺 **Watch this topic —** [Encryption Technologies (Professor Messer 1.4)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/encryption-technologies-sy0-701/)

Encryption isn't all-or-nothing. You can apply it at different "levels" — from an entire hard drive down to a single field in a database. The table below shows each level, from biggest to smallest.

| Level | What it protects | Example |
|-------|------------------|---------|
| **Full-disk (FDE)** | Everything on the drive, including the OS | BitLocker, FileVault |
| **Partition** | A single partition (section) of a disk | An encrypted `/home` partition |
| **Volume** | A logical storage volume (may span disks) | LUKS volume |
| **File** | Individual files/folders | EFS, encrypted `.zip` |
| **Database** | An entire database's stored data | Transparent Data Encryption (TDE) |
| **Record** | A single row/entry in a database | Encrypting only the "SSN" rows |
| **Transport / communication** | Data *in transit* over a network | TLS, VPN, HTTPS |

The one pattern to remember: the first six protect **data at rest** (data that's sitting stored somewhere), while transport encryption protects **data in transit** (data that's moving across a network). A good security design uses both.

> 🔑 **In simple terms:** You can encrypt a whole disk, or just one partition, one volume, one file, one database, or one record — and separately, you encrypt data while it's traveling (transport).

### Obfuscation

> 📺 **Watch this topic —** [Obfuscation (Professor Messer 1.4)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/obfuscation-sy0-701/)

**Obfuscation** means making data hard to understand. It sounds like encryption, but there's a key difference: obfuscation isn't always reversible with a key — and that difference is the whole point. There are three techniques to know.

- **Steganography** — hiding a message *inside* something else, like tucking secret text into the pixels of an ordinary-looking photo. The secret isn't scrambled; it's just concealed in plain sight. Think of writing a note in invisible ink on a normal postcard.
- **Tokenization** — swapping sensitive data for a meaningless stand-in called a **token**. The real value is locked away in a secure vault, and the token just points back to it. This is common with credit card numbers — the store keeps a token, not your actual card number.
- **Data masking** — hiding part of a value while leaving it usable, like showing `****-****-****-1234`. You can still tell it's your card, but the full number is hidden.

> ⚠️ **Warning:** Obfuscation is *not* a substitute for encryption. A masked or obfuscated value can sometimes be reversed or guessed. It lowers exposure, but it does not give you real cryptographic protection.

### Hashing, Salting, and Key Stretching

> 📺 **Watch this topic —** [Hashing and Digital Signatures (Professor Messer 1.4)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/hashing-and-digital-signatures-sy0-701/)

**Hashing** runs data through a one-way function to produce a fixed-length fingerprint called a **hash** (also called a digest). Two things are true about it:

1. The same input *always* produces the same hash.
2. You *cannot* run it backward to recover the original input.

That one-way property is why hashing is perfect for checking **integrity**: if even a single bit of the input changes, the hash changes completely. So if the fingerprint still matches, you know nothing was altered. Common hash algorithms are **SHA-256** and **SHA-3**. Older ones, **MD5** and **SHA-1**, are broken — don't use them.

> 🔑 **In simple terms:** A hash is a fingerprint of data. Same data, same fingerprint. Change anything, and the fingerprint changes — so you can tell if something was tampered with.

A **collision** is when two *different* inputs happen to produce the *same* hash. A secure hash makes this practically impossible to find on purpose.

**Salting** adds a random value (called a **salt**) to a password *before* it gets hashed. Why bother? Because without it, two users who both picked "password" would get the identical stored hash — and attackers could look those up in a giant precomputed table (a **rainbow table**). Adding a unique salt to each one makes their hashes different, so rainbow tables stop working.

**Key stretching** deliberately makes password hashing *slow and repeated* — running it thousands of times. That's barely noticeable when you log in once, but it makes brute-forcing millions of guesses far too expensive to be worth it. The algorithms to know are **PBKDF2**, **bcrypt**, **scrypt**, and **Argon2**.

> 🔑 **In simple terms:** Salt = add random text so identical passwords don't look identical. Key stretching = make each hash slow on purpose, so guessing is painfully expensive.

### Digital Signatures

A **digital signature** proves *who* sent a message and that it *wasn't altered along the way*. Here's how it works: the sender hashes the message (makes a fingerprint), then encrypts that fingerprint with their own **private key**. Anyone can then decrypt it using the sender's **public key** and compare it to a fresh fingerprint of the message. If the two match, the message is both genuine and untampered.

That single step delivers three guarantees at once: **integrity** (it wasn't changed), **authentication** (it really came from the sender), and **non-repudiation** (the sender can't deny it, since only they hold the private key).

> 🔑 **In simple terms:** A digital signature is like signing a document with a pen only you own, in a way that also proves not one word was changed afterward.

### Blockchain / Open Public Ledger

> 📺 **Watch this topic —** [Blockchain Technology (Professor Messer 1.4)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/blockchain-technology-sy0-701/)

A **blockchain** is a shared record book that only ever gets added to, never erased (an append-only ledger). Each "block" of records is linked to the one before it using a hash — like a chain where every link is stamped with a fingerprint of the previous link. If someone changes any past record, its fingerprint changes, which breaks every link after it, so tampering gets spotted instantly.

And because many participants each hold a copy of the whole book (an **open public ledger**), no single person can quietly rewrite history — everyone else's copy would disagree. Cryptocurrencies use blockchains, but so do supply-chain tracking and audit-trail systems.

> 🔑 **In simple terms:** A blockchain is a shared notebook where each page is stamped with the previous page's fingerprint, and lots of people hold copies — so no one can secretly change the past.

---

## 3. How It Works (Step by Step) ⚙️

> 📺 **Watch this topic —** [Certificates (Professor Messer 1.4)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/certificates-sy0-701/)

Let's walk through exactly what happens when you visit `https://yourbank.com`. This one story ties together certificates, asymmetric crypto, key exchange, and symmetric encryption — the whole PKI picture in a couple of seconds of browsing.

Think of it like arriving at an airport. First you prove who you are at the checkpoint (that's the certificate). Once you're cleared, you're waved through to move around freely (that's the fast encrypted session).

1. **You connect.** Your browser asks the bank's server to prove its identity.
2. **Server sends its certificate.** The certificate holds the bank's **public key** and is **digitally signed** by a trusted **Certificate Authority (CA)** — the passport office of the internet.
3. **Your browser verifies it.** It checks the CA's signature against the trusted **root** CAs already built into your OS and browser (this trusted starting point is the **root of trust**). It confirms the name matches, and checks the certificate hasn't been revoked (cancelled), using **CRL** or **OCSP**.
4. **Key exchange.** Using the server's public key and a Diffie-Hellman exchange, both sides agree on a shared **symmetric session key** — without ever sending it in the clear.
5. **Fast bulk encryption.** From here on, all your traffic is protected with that fast symmetric key.

> 🔑 **In simple terms:** Your browser first uses slow public-key trust to check the bank is real and to agree on a secret key. Then it switches to fast symmetric encryption for the actual conversation.

Here's that whole lifecycle as a flow, so you can see the hand-off from slow asymmetric trust to fast symmetric traffic.

```mermaid
flowchart TD
    A["Browser connects to yourbank.com"] --> B["Server sends signed certificate<br/>(contains public key)"]
    B --> C{"Certificate valid?<br/>signature + name + expiry + revocation"}
    C -- "No" --> X["Show security warning<br/>and stop"]
    C -- "Yes" --> D["Diffie-Hellman key exchange<br/>derive shared symmetric key"]
    D --> E["All traffic encrypted<br/>with fast symmetric key"]
```

Now zoom in on the trust check itself. The diagram below shows the two parts: the one-time certificate setup, and the verification that runs on every single connection.

```mermaid
sequenceDiagram
    participant CA as Certificate Authority
    participant S as Bank Server
    participant B as Your Browser
    Note over CA,S: Setup (once)
    S->>CA: Send CSR (public key + identity)
    CA->>S: Return signed certificate
    Note over S,B: Every HTTPS connection
    B->>S: Hello, prove who you are
    S->>B: Here is my signed certificate
    B->>B: Verify CA signature using<br/>trusted root public key
    B->>B: Check name + expiry + revocation (OCSP)
    B->>S: Trusted! Begin key exchange
    S-->>B: Shared symmetric session key established
    Note over B,S: All traffic now symmetrically encrypted
```

If any check fails — wrong name, expired, revoked, or an untrusted CA — the browser throws a security warning, and ideally you stop right there.

> 🖼️ *Suggested image: a side-by-side of a valid green-padlock certificate vs. a browser "Your connection is not private" warning screen.*

---

## 4. Real-World Examples 🌍

**HTTPS and the padlock.** Every time you log into a site over `https://`, TLS runs the exact flow above. The certificate proves identity; symmetric encryption protects the session. This is the single most common real-world use of PKI — you rely on it dozens of times a day without even noticing.

**Full-disk encryption on stolen laptops.** A hospital laptop full of patient records gets stolen from a car. Because the disk was encrypted with **BitLocker** backed by a **TPM**, the thief sees only ciphertext — useless scrambled data. Under many breach-notification laws, encrypted-and-lost data isn't even a reportable breach. Encryption saved the hospital from fines and headlines.

**Ransomware (the dark side).** Attackers use the *same* strong algorithms to encrypt a victim's files, then demand payment for the key. It's a good reminder that cryptography is a neutral tool — the outcome depends on who's using it. (For awareness only.)

> 💡 **Tip:** In 2011, a major CA called DigiNotar was breached, letting attackers issue fake certificates for Google. It's the textbook example of why the **root of trust** and prompt **revocation** matter so much — one bad CA can undermine trust for millions.

---

## 5. Tools of the Trade 🧰

These are the standards, hardware, and utilities behind cryptographic solutions. Notice a theme: most of them exist to keep *keys* safe, because a leaked key undoes all the clever math.

**TPM (Trusted Platform Module)** — a small chip built into the motherboard that securely stores keys and helps run full-disk encryption. It's tied to *that one specific machine*.

**HSM (Hardware Security Module)** — a dedicated, tamper-resistant box built just for generating and storing keys at scale. Banks, CAs, and data centers use them. The keys never leave the HSM.

> 🔑 **In simple terms:** A TPM is a tiny built-in key safe for one computer. An HSM is a big, heavy-duty key safe for whole organizations.

**Key Management System (KMS)** — software or a cloud service that handles a key's entire life: creating it, handing it out, rotating it, storing it, and destroying it. Cloud examples include AWS KMS and Azure Key Vault.

**Secure enclave** — a walled-off, protected area *inside* a processor, used for sensitive operations and keys. Apple's Secure Enclave — which stores your fingerprint and Face ID data — is the familiar example.

**OpenSSL** — the everyday command-line Swiss-army knife for crypto. Here's how you generate a key and a Certificate Signing Request (CSR):

```bash
# Generate a 2048-bit RSA private key
openssl genrsa -out server.key 2048

# Create a Certificate Signing Request from that key
openssl req -new -key server.key -out server.csr
```

The first command creates your **private key** — keep it secret. The second bundles your **public key** plus your identity details into a **CSR** (Certificate Signing Request), which you send to a CA to be signed into a real certificate.

You can also compute a file's hash to check it wasn't altered:

```bash
sha256sum downloaded-installer.iso
```

Compare the output to the hash the vendor published on their site. If they match, the file wasn't tampered with or corrupted on its way to you.

---

## 6. Hands-On / Practice 🧪

> **Scope note:** Everything below is safe, local, and runs on your own computer — no networks or targets involved.

**Goal:** *see* hashing and salting with your own eyes. Take it slowly; every step is explained.

**Step 1 — Hash a word.** In a terminal, run:

```bash
echo -n "password" | sha256sum
```

`echo -n` prints the word with no newline, and the pipe (`|`) feeds it into the hasher. You'll get back a long string of hex characters. That's the SHA-256 hash (fingerprint) of "password."

**Step 2 — Change one letter.** Now try:

```bash
echo -n "Password" | sha256sum
```

Notice the hash is *completely different*, even though you only changed one letter to uppercase. This is called the **avalanche effect** — a tiny change avalanches into a totally different hash. It's proof that hashing catches even the smallest change. That's integrity in action.

**Step 3 — Add a salt.** Salting means adding random text before hashing:

```bash
echo -n "password:x9f2Qz" | sha256sum
```

The `x9f2Qz` is a pretend **salt**. See how the hash changes again? Now two users who both chose "password" would still get different stored hashes — which is exactly why salting defeats rainbow tables.

**Step 4 — Confirm it's one-way.** Try to turn a hash *back* into the original word. You can't — there's no `un-sha256sum` command. That's what "one-way function" really means: easy to go forward, impossible to reverse.

> 💡 **Reassurance:** If `sha256sum` isn't found, use `shasum -a 256` on macOS. You can't break anything here. In four commands you just demonstrated integrity checking and salting — two exam favorites.

---

## 7. Pitfalls & Best Practices ⚠️

**Key management mistakes**
- **Losing or leaking the private key** — the single worst crypto failure. Protect it with a TPM/HSM and strict access control.
- **No key rotation** — a key used forever is more likely to eventually be compromised. Swap in fresh keys on a schedule.
- **Hardcoding keys in source code** — attackers actively scan public code repos for exactly this. Use a KMS instead.

**Algorithm & hashing mistakes**
- **Using broken algorithms** — MD5, SHA-1, DES, and 3DES are outdated and unsafe. Prefer AES, SHA-256/SHA-3, and modern key exchange (ECDHE).
- **Hashing passwords with a plain fast hash** — always use salting *plus* key stretching (bcrypt, Argon2, PBKDF2).
- **Confusing encryption with hashing** — encryption is reversible with a key; hashing is one-way. Never "encrypt" a password when you actually mean "hash" it.

**Certificate mistakes**
- **Expired certificates** — cause outages and scary browser warnings. Automate renewal so they never lapse.
- **Trusting self-signed certificates in production** — fine for internal testing, but real users can't verify who issued them.
- **Ignoring revocation** — always support CRL/OCSP so compromised certs stop being trusted right away.

**Best practices**
- Use **symmetric** for bulk data and **asymmetric** for key exchange and signing — that's exactly how TLS does it.
- Encrypt data **at rest and in transit** — both, not just one.
- Keep your OS and browser updated so the **root of trust** (the trusted CA list) stays current.

---

## 8. Key Terms 🔑

This table collects every term from the module in one place — use it for last-minute review.

| Term | Definition |
|------|------------|
| **Plaintext / Ciphertext** | Readable data / its encrypted, scrambled form. |
| **Symmetric encryption** | One shared key for encrypt and decrypt; fast (e.g., AES). |
| **Asymmetric encryption** | A public/private key pair; slower (e.g., RSA, ECC). |
| **PKI (Public Key Infrastructure)** | The system of CAs, certificates, and policies that makes public keys trustworthy. |
| **Public key / Private key** | The freely shared / secretly held halves of a key pair. |
| **Key exchange** | Securely agreeing on a shared symmetric key (e.g., Diffie-Hellman). |
| **Hashing** | One-way function producing a fixed-length digest for integrity. |
| **Salt** | Random data added before hashing to defeat rainbow tables. |
| **Key stretching** | Slow, repeated hashing to resist brute force (bcrypt, Argon2, PBKDF2). |
| **Digital signature** | Hash encrypted with a private key; proves authenticity, integrity, non-repudiation. |
| **Blockchain / open public ledger** | Tamper-evident, distributed chain of hashed records. |
| **TPM (Trusted Platform Module)** | Motherboard chip storing keys for one machine. |
| **HSM (Hardware Security Module)** | Dedicated tamper-resistant key appliance. |
| **KMS (Key Management System)** | Manages the full key lifecycle. |
| **Secure enclave** | Isolated processor region protecting sensitive data/keys. |
| **Steganography** | Hiding a message inside other data (e.g., an image). |
| **Tokenization** | Swapping sensitive data for a placeholder token stored in a vault. |
| **Data masking** | Hiding part of a value (e.g., `****1234`) while keeping it usable. |
| **CA (Certificate Authority)** | Trusted organization that signs/issues certificates. |
| **CRL (Certificate Revocation List)** | List of certificates no longer trusted. |
| **OCSP (Online Certificate Status Protocol)** | Real-time check of a certificate's status. |
| **CSR (Certificate Signing Request)** | Request (public key + identity) sent to a CA to get a certificate. |
| **Self-signed certificate** | A certificate signed by its own key, not a trusted CA. |
| **Third-party certificate** | Issued by a recognized public CA and trusted by browsers. |
| **Root of trust** | The trusted root CAs your system relies on to validate all other certificates. |
| **Wildcard certificate** | One certificate covering all subdomains (e.g., `*.example.com`). |

---

## 9. Summary & Takeaways ✅

- **Symmetric = one key, fast** (AES); **asymmetric = key pair, slow** (RSA/ECC). Real systems combine both: asymmetric to exchange a key, symmetric for bulk data.
- **Encrypt with the recipient's public key** for confidentiality; **sign with your own private key** for authentication and non-repudiation.
- **Hashing is one-way** and verifies integrity; strengthen password hashes with **salting** and **key stretching**.
- **PKI + certificates** let strangers trust each other online, anchored by a **root of trust** and maintained via **CSR → CA → CRL/OCSP**. Certificate types include **self-signed**, **third-party**, and **wildcard**.
- **Encryption levels** run from full-disk, partition, volume, file, database, and record (all data at rest) plus transport encryption for data in transit.
- **Obfuscation** (steganography, tokenization, masking) hides data but is *not* a replacement for encryption.
- **Hardware** — TPM, HSM, KMS, and secure enclaves — keeps keys safe throughout their lifecycle.
- Protect the **private key** above all else, and never use deprecated algorithms (MD5, SHA-1, DES).

**Further reading:** CompTIA SY0-701 Objective 1.4; NIST SP 800-57 (key management); NIST SP 800-175B (guideline for using cryptographic standards); RFC 8446 (TLS 1.3); RFC 5280 (X.509 certificates / PKI).

> 📝 **Exam tip:** Match the tool to the goal — confidentiality = encryption, integrity = hashing, authenticity/non-repudiation = digital signatures, and trust at scale = PKI/certificates.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** Which algorithm is the modern symmetric encryption standard?

- A. RSA
- B. AES
- C. ECC
- D. Diffie-Hellman

<details><summary>Answer</summary>

**B.** AES is the modern symmetric standard (128/192/256-bit keys). RSA and ECC are asymmetric; Diffie-Hellman is key exchange.

</details>

**Q2.** What does hashing produce?

- A. A reversible ciphertext
- B. A shared symmetric key
- C. A fixed-length one-way digest (fingerprint)
- D. A public/private key pair

<details><summary>Answer</summary>

**C.** Hashing runs data through a one-way function to produce a fixed-length digest; it can't be reversed.

</details>

**Q3.** Which two hash algorithms does the module say are broken and should not be used?

- A. SHA-256 and SHA-3
- B. AES and RSA
- C. MD5 and SHA-1
- D. bcrypt and Argon2

<details><summary>Answer</summary>

**C.** MD5 and SHA-1 are broken. SHA-256 and SHA-3 are the recommended hashes; bcrypt/Argon2 are key-stretching algorithms.

</details>

**Q4.** What is a CSR?

- A. Certificate Signing Request — public key plus identity sent to a CA
- B. Certificate Status Report
- C. Cryptographic Salt Register
- D. Certificate Storage Repository

<details><summary>Answer</summary>

**A.** A CSR (Certificate Signing Request) bundles your public key and identity and is sent to a CA to be signed into a certificate.

</details>

**Q5.** What does a TPM do?

- A. Manages the full lifecycle of keys in the cloud
- B. A motherboard chip that securely stores keys for one specific machine
- C. Signs certificates as a trusted authority
- D. Hides a message inside an image

<details><summary>Answer</summary>

**B.** A TPM (Trusted Platform Module) is a chip on the motherboard that stores keys and is tied to that one machine.

</details>

### 🟡 Medium

**Q6.** In asymmetric cryptography, which key do you encrypt with to give the recipient confidentiality?

- A. Your own private key
- B. Your own public key
- C. The recipient's public key
- D. A shared symmetric key

<details><summary>Answer</summary>

**C.** Encrypt with the recipient's public key so only their private key can open it. You sign with your own private key.

</details>

**Q7.** Why does salting defeat rainbow tables?

- A. It makes the hash reversible
- B. It adds unique random data so identical passwords produce different hashes
- C. It repeats the hash thousands of times
- D. It encrypts the password with AES first

<details><summary>Answer</summary>

**B.** A unique salt makes two identical passwords hash differently, so precomputed lookup tables no longer match.

</details>

**Q8.** How can a 256-bit AES key and a 3072-bit RSA key be "roughly equal in strength" despite the very different numbers?

- A. Both use the same underlying math
- B. Key length is meaningless
- C. The underlying math differs between families, so lengths can't be compared directly across them
- D. RSA keys are always weaker

<details><summary>Answer</summary>

**C.** You can't compare key lengths across symmetric and asymmetric families because the underlying math is completely different.

</details>

**Q9.** How does obfuscation differ from encryption?

- A. Obfuscation always uses a longer key
- B. Obfuscation isn't always reversible with a key and doesn't provide real cryptographic protection
- C. Obfuscation is stronger than encryption
- D. Obfuscation only works on databases

<details><summary>Answer</summary>

**B.** Obfuscation (steganography, tokenization, masking) hides data but isn't a substitute for encryption; a masked value can sometimes be reversed or guessed.

</details>

**Q10.** What is the purpose of key stretching (e.g. bcrypt, Argon2, PBKDF2)?

- A. To make each password hash slow and repeated so brute-forcing is too expensive
- B. To exchange a symmetric key over an untrusted network
- C. To hide data inside an image
- D. To revoke a certificate quickly

<details><summary>Answer</summary>

**A.** Key stretching deliberately makes hashing slow/repeated, barely noticeable at one login but far too costly for millions of guesses.

</details>

### 🔴 Difficult

**Q11.** When you visit `https://yourbank.com`, in what order does the cryptography operate?

- A. Symmetric session first, then certificate check
- B. Certificate check + asymmetric key exchange, then fast symmetric encryption for the session
- C. Hashing the whole session, then asymmetric encryption
- D. Only symmetric encryption throughout

<details><summary>Answer</summary>

**B.** The browser uses slow public-key trust to verify the cert and agree a key, then switches to fast symmetric encryption for the actual traffic.

</details>

**Q12.** A hospital laptop encrypted with BitLocker backed by a TPM is stolen from a car. Why might this not be a reportable breach?

- A. The laptop had no data on it
- B. The thief sees only ciphertext, so under many breach-notification laws encrypted-and-lost data isn't reportable
- C. The TPM erased the disk remotely
- D. BitLocker notified the CA to revoke access

<details><summary>Answer</summary>

**B.** Full-disk encryption renders the data unreadable, and many laws treat encrypted-and-lost data as not a reportable breach.

</details>

**Q13.** The 2011 DigiNotar breach let attackers issue fake Google certificates. What two crypto concepts does the module say this illustrates the importance of?

- A. Salting and key stretching
- B. Steganography and tokenization
- C. The root of trust and prompt revocation
- D. Symmetric and asymmetric key length

<details><summary>Answer</summary>

**C.** One compromised CA undermines trust for millions, showing why the root of trust and prompt revocation (CRL/OCSP) matter.

</details>

**Q14.** A developer needs to protect a large video stream in real time and also securely hand the decryption key to a remote partner. Which combination fits?

- A. RSA for the stream, AES for the key
- B. AES (symmetric) for the bulk stream, asymmetric/Diffie-Hellman to exchange the key
- C. Hashing for the stream, salting for the key
- D. Steganography for both

<details><summary>Answer</summary>

**B.** Symmetric (AES) is fast for bulk data; asymmetric/DH handles the key exchange — exactly how TLS combines them.

</details>

**Q15.** A blockchain participant secretly edits a record in an old block. What happens, per the module?

- A. Nothing — old blocks are freely editable
- B. Only that block changes and no one notices
- C. The block's hash changes, breaking every link after it, and other participants' copies disagree
- D. The whole chain is deleted automatically

<details><summary>Answer</summary>

**C.** Each block is stamped with the previous block's hash, so a change breaks all following links, and the distributed copies expose the tampering.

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
