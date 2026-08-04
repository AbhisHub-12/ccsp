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

Imagine sending a private letter through the mail, but you worry a nosy postal worker might open it. So you put the letter inside a locked box. Only the person with the right key can open it and read the letter. That locked box is **encryption**, and the key is — well, a **key**.

**Cryptography** is the science of scrambling information so only the right people can unscramble it. When you buy something online and see the padlock in your browser, cryptography is at work: it hides your card number from anyone snooping on the network, and proves the website really is your bank and not a fake.

But cryptography does more than hide secrets. It answers three practical questions: *Has this been tampered with?* (integrity), *Is this really who they claim to be?* (authentication), and *Can the sender later deny it?* (non-repudiation). Different tools — encryption, hashing, digital signatures, certificates — each solve a piece of that puzzle.

> 💡 **Tip:** You don't need to be a mathematician to pass Security+. You need to know *what each tool does*, *when to use it*, and *the vocabulary*. That's exactly what this module teaches.

---

## 2. Core Concepts 📚

### Symmetric vs. Asymmetric Encryption

> 📺 **Watch this topic —** [Encrypting Data (Professor Messer 1.4)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/encrypting-data-sy0-701/)

**Encryption** turns readable data (**plaintext**) into scrambled data (**ciphertext**) using an algorithm and a key. There are two families.

**Symmetric encryption** uses *one shared secret key* for both encrypting and decrypting — like a house key you copy for a friend. It is very fast, so it encrypts large amounts of data (files, disks, video streams). The catch: how do you get that shared key to the other person securely in the first place?

**Asymmetric encryption** (**public-key cryptography**) solves that with a *pair* of mathematically linked keys: a **public key** and a **private key**. What one key locks, only the *other* can unlock. You publish your public key freely and keep your private key secret. It's slower, so it's used for small jobs like exchanging a symmetric key or signing.

> 🔑 **Key idea:** In asymmetric crypto, **encrypt with the recipient's public key** so only their private key can decrypt (confidentiality). **Sign with your own private key** so anyone with your public key can verify it came from you (authentication/non-repudiation).

### Public Key Infrastructure (PKI)

> 📺 **Watch this topic —** [Public Key Infrastructure (Professor Messer 1.4)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/public-key-infrastructure-sy0-701/)

**PKI** is the whole system — policies, hardware, software, and trusted organizations — that creates, distributes, and manages the public/private key pairs and the **digital certificates** that vouch for them. PKI is what makes public keys trustworthy at internet scale.

- **Public key usage:** shared openly; used to encrypt data *to* you and to verify signatures *from* you.
- **Private key usage:** kept secret; used to decrypt data sent to you and to create your signatures. If your private key leaks, an attacker can impersonate you and read your secrets — so protecting it is priority #1.

### Key Exchange, Algorithms, and Key Length

> 📺 **Watch this topic —** [Key Exchange (Professor Messer 1.4)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/key-exchange-sy0-701/)

**Key exchange** is how two parties agree on a shared symmetric key over an untrusted network without an eavesdropper learning it. A classic method is **Diffie-Hellman**, which lets both sides derive the same secret without ever transmitting it directly.

Common **algorithms** you should recognize:

| Type | Algorithm | Notes |
|------|-----------|-------|
| Symmetric | **AES** | Modern standard; 128/192/256-bit keys; fast and secure |
| Symmetric | **3DES** | Legacy, being retired |
| Asymmetric | **RSA** | Widely used for signing and key exchange; needs long keys (2048+ bits) |
| Asymmetric | **ECC** (Elliptic Curve) | Same security as RSA with much shorter keys — efficient for mobile/IoT |
| Key exchange | **Diffie-Hellman (DH / ECDHE)** | Agrees a shared key; ECDHE adds forward secrecy |

**Key length** is how many bits are in the key. Longer keys are exponentially harder to brute-force. But you *cannot* compare lengths across families: a 256-bit AES key and a 3072-bit RSA key offer roughly comparable strength because the underlying math differs.

> 📝 **Exam tip:** Symmetric uses one key and is fast; asymmetric uses a key *pair* and is slow. AES = symmetric. RSA/ECC/DH = asymmetric.

### Encryption Levels (What You Can Encrypt)

> 📺 **Watch this topic —** [Encryption Technologies (Professor Messer 1.4)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/encryption-technologies-sy0-701/)

You can apply encryption at many "levels," from an entire drive down to a single field.

| Level | What it protects | Example |
|-------|------------------|---------|
| **Full-disk (FDE)** | Everything on the drive, including OS | BitLocker, FileVault |
| **Partition** | A single partition of a disk | An encrypted `/home` partition |
| **Volume** | A logical storage volume (may span disks) | LUKS volume |
| **File** | Individual files/folders | EFS, encrypted `.zip` |
| **Database** | An entire database's data at rest | Transparent Data Encryption (TDE) |
| **Record** | A single row/entry in a database | Encrypting only the "SSN" rows |
| **Transport / communication** | Data *in transit* over a network | TLS, VPN, HTTPS |

**Data at rest** (stored) is protected by the first six; **data in transit** (moving) is protected by transport encryption.

### Obfuscation

> 📺 **Watch this topic —** [Obfuscation (Professor Messer 1.4)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/obfuscation-sy0-701/)

**Obfuscation** makes data hard to understand — but, unlike encryption, it isn't always reversible with a key. Three techniques:

- **Steganography** — hiding a message *inside* something else, like embedding text in the pixels of an image. The secret isn't scrambled; it's concealed.
- **Tokenization** — replacing sensitive data with a meaningless placeholder (**token**). The real value lives in a secure vault; the token maps back to it. Common with credit card numbers.
- **Data masking** — hiding part of a value while keeping it usable, e.g., showing `****-****-****-1234`.

> ⚠️ **Warning:** Obfuscation is *not* a substitute for encryption. A masked or obfuscated value can sometimes be reversed or guessed; it reduces exposure but doesn't provide cryptographic protection.

### Hashing, Salting, and Key Stretching

> 📺 **Watch this topic —** [Hashing and Digital Signatures (Professor Messer 1.4)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/hashing-and-digital-signatures-sy0-701/)

**Hashing** runs data through a one-way function to produce a fixed-length **hash** (digest). The same input always gives the same hash, but you cannot reverse the hash back to the input. Hashing verifies **integrity** — if one bit changes, the hash changes completely. Common algorithms: **SHA-256**, **SHA-3**. (MD5 and SHA-1 are broken — don't use them.)

**Collision** — when two different inputs produce the same hash. A secure hash makes this practically impossible.

**Salting** adds a random value (**salt**) to a password *before* hashing. This means two users with the same password get different hashes, and it defeats precomputed **rainbow table** attacks.

**Key stretching** deliberately makes hashing *slow and repeated* (thousands of rounds) so brute-forcing passwords is expensive. Algorithms: **PBKDF2**, **bcrypt**, **scrypt**, **Argon2**.

### Digital Signatures

A **digital signature** proves *who* sent a message and that it *wasn't altered*. The sender hashes the message, then encrypts that hash with their **private key**. Anyone can decrypt it with the sender's **public key** and compare — if it matches, the message is authentic and untampered. This gives **integrity**, **authentication**, and **non-repudiation** (the sender can't deny it, since only they hold the private key).

### Blockchain / Open Public Ledger

> 📺 **Watch this topic —** [Blockchain Technology (Professor Messer 1.4)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/blockchain-technology-sy0-701/)

A **blockchain** is a distributed, append-only ledger where each "block" of records is linked to the previous one by a hash. Changing any past record would break every hash after it, so tampering is instantly detectable. Because copies are held by many participants (an **open public ledger**), no single party can secretly rewrite history. Cryptocurrencies use it, but so do supply-chain and audit-trail systems.

---

## 3. How It Works (Step by Step) ⚙️

> 📺 **Watch this topic —** [Certificates (Professor Messer 1.4)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/certificates-sy0-701/)

Let's walk through what happens when you visit `https://yourbank.com`. This ties together certificates, asymmetric crypto, key exchange, and symmetric encryption — the whole PKI story.

1. **You connect.** Your browser asks the bank's server to prove its identity.
2. **Server sends its certificate.** It contains the bank's **public key** and is **digitally signed** by a trusted **Certificate Authority (CA)**.
3. **Your browser verifies it.** It checks the CA's signature against the trusted **root** CAs built into your OS/browser (the **root of trust**), confirms the name matches, and checks it isn't revoked (via CRL/OCSP).
4. **Key exchange.** Using the server's public key and a Diffie-Hellman exchange, both sides agree on a shared **symmetric session key** — without sending it in the clear.
5. **Fast bulk encryption.** From here, all traffic is encrypted with that symmetric key.

Now the digital-signature verification in step 3, shown as a sequence:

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

If any check fails — wrong name, expired, revoked, or an untrusted CA — the browser throws a security warning and (ideally) you stop.

---

## 4. Real-World Examples 🌍

**HTTPS and the padlock.** Every time you log into a site over `https://`, TLS uses the flow above. The certificate proves identity; symmetric encryption protects the session. This is the single most common real-world use of PKI.

**Full-disk encryption on stolen laptops.** A hospital laptop containing patient records is stolen from a car. Because the disk was encrypted with **BitLocker** backed by a **TPM**, the thief sees only ciphertext. Under many breach-notification laws, encrypted-and-lost data isn't even a reportable breach — encryption saved the organization from fines and headlines.

**Ransomware (the dark side).** Attackers use the *same* strong algorithms to encrypt a victim's files and demand payment for the key — a reminder that cryptography is a neutral tool whose impact depends on who wields it. (For awareness only.)

> 💡 **Tip:** The 2011 breach of a major CA (DigiNotar) let attackers issue fraudulent certificates for Google, showing why the **root of trust** and prompt **revocation** matter so much.

---

## 5. Tools of the Trade 🧰

These are the standards, hardware, and utilities behind cryptographic solutions.

**TPM (Trusted Platform Module)** — a chip on the motherboard that securely stores keys and supports full-disk encryption. It's tied to *that* machine.

**HSM (Hardware Security Module)** — a dedicated, tamper-resistant appliance for generating and storing keys at scale (banks, CAs, data centers). Keys never leave the HSM.

**Key Management System (KMS)** — software/service that handles the key lifecycle: generation, distribution, rotation, storage, and destruction. Cloud examples: AWS KMS, Azure Key Vault.

**Secure enclave** — an isolated, protected region of a processor for sensitive operations and keys (e.g., Apple's Secure Enclave storing your fingerprint/Face ID data).

**OpenSSL** — the everyday command-line Swiss-army knife for crypto. Generate a key and a Certificate Signing Request (CSR):

```bash
# Generate a 2048-bit RSA private key
openssl genrsa -out server.key 2048

# Create a Certificate Signing Request from that key
openssl req -new -key server.key -out server.csr
```
The first command creates your **private key** (keep it secret!). The second bundles your **public key** plus identity info into a **CSR**, which you send to a CA to be signed.

Compute a file's hash to verify integrity:

```bash
sha256sum downloaded-installer.iso
```
Compare the output to the hash the vendor published. If they match, the file wasn't altered or corrupted.

---

## 6. Hands-On / Practice 🧪

> **Scope note:** Everything below is safe, local, and runs on your own computer — no networks or targets involved.

**Goal:** *see* hashing and salting with your own eyes. Take it slowly; every step is explained.

**Step 1 — Hash a word.** In a terminal, run:

```bash
echo -n "password" | sha256sum
```
`echo -n` prints the word with no newline; the pipe (`|`) feeds it into the hasher. You'll get a long hex string. That's the SHA-256 hash of "password."

**Step 2 — Change one letter.** Now try:

```bash
echo -n "Password" | sha256sum
```
Notice the hash is *completely different*, even though you changed only one letter to uppercase. This is the **avalanche effect** — proof that hashing detects even tiny changes (integrity!).

**Step 3 — Add a salt.** Salting means adding random text before hashing:

```bash
echo -n "password:x9f2Qz" | sha256sum
```
The `x9f2Qz` is a pretend **salt**. See how the hash changes again? Now two users who both chose "password" would still get different stored hashes — which is exactly why salting defeats rainbow tables.

**Step 4 — Confirm one-way.** Try to turn a hash *back* into the word. You can't — there's no `un-sha256sum`. That's what "one-way function" means.

> 💡 **Reassurance:** If `sha256sum` isn't found, use `shasum -a 256` on macOS. You can't break anything here — you just demonstrated integrity checking and salting, two exam favorites, in four commands.

---

## 7. Pitfalls & Best Practices ⚠️

**Key management mistakes**
- **Losing or leaking the private key** — the single worst crypto failure. Protect it with a TPM/HSM and strict access control.
- **No key rotation** — keys used forever are more likely to be compromised. Rotate on a schedule.
- **Hardcoding keys in source code** — attackers scan public repos for exactly this. Use a KMS instead.

**Algorithm & hashing mistakes**
- **Using broken algorithms** — MD5, SHA-1, DES, and 3DES are deprecated. Prefer AES, SHA-256/SHA-3, and modern key exchange (ECDHE).
- **Hashing passwords with a plain fast hash** — use salting *plus* key stretching (bcrypt, Argon2, PBKDF2).
- **Confusing encryption with hashing** — encryption is reversible with a key; hashing is one-way. Never "encrypt" a password when you mean "hash."

**Certificate mistakes**
- **Expired certificates** — cause outages and scary browser warnings. Automate renewal.
- **Trusting self-signed certificates in production** — fine for internal testing, but users can't verify the issuer.
- **Ignoring revocation** — always support CRL/OCSP so compromised certs stop being trusted.

**Best practices**
- Prefer **symmetric** for bulk data, **asymmetric** for key exchange and signing — that's how TLS does it.
- Encrypt data **at rest and in transit**.
- Keep your OS/browser updated so the **root of trust** (trusted CA list) stays current.

---

## 8. Key Terms 🔑

- **Plaintext / Ciphertext** — readable data / its encrypted, scrambled form.
- **Symmetric encryption** — one shared key for encrypt and decrypt; fast (e.g., AES).
- **Asymmetric encryption** — a public/private key pair; slower (e.g., RSA, ECC).
- **PKI (Public Key Infrastructure)** — the system of CAs, certificates, and policies that makes public keys trustworthy.
- **Public key / Private key** — the freely shared / secretly held halves of a key pair.
- **Key exchange** — securely agreeing on a shared symmetric key (e.g., Diffie-Hellman).
- **Hashing** — one-way function producing a fixed-length digest for integrity.
- **Salt** — random data added before hashing to defeat rainbow tables.
- **Key stretching** — slow, repeated hashing to resist brute force (bcrypt, Argon2, PBKDF2).
- **Digital signature** — hash encrypted with a private key; proves authenticity, integrity, non-repudiation.
- **Blockchain / open public ledger** — tamper-evident, distributed chain of hashed records.
- **TPM (Trusted Platform Module)** — motherboard chip storing keys for one machine.
- **HSM (Hardware Security Module)** — dedicated tamper-resistant key appliance.
- **KMS (Key Management System)** — manages the full key lifecycle.
- **Secure enclave** — isolated processor region protecting sensitive data/keys.
- **Steganography** — hiding a message inside other data (e.g., an image).
- **Tokenization** — swapping sensitive data for a placeholder token stored in a vault.
- **Data masking** — hiding part of a value (e.g., `****1234`) while keeping it usable.
- **CA (Certificate Authority)** — trusted organization that signs/issues certificates.
- **CRL (Certificate Revocation List)** — list of certificates no longer trusted.
- **OCSP (Online Certificate Status Protocol)** — real-time check of a certificate's status.
- **CSR (Certificate Signing Request)** — request (public key + identity) sent to a CA to get a certificate.
- **Self-signed certificate** — a certificate signed by its own key, not a trusted CA.
- **Third-party certificate** — issued by a recognized public CA and trusted by browsers.
- **Root of trust** — the trusted root CAs your system relies on to validate all other certificates.
- **Wildcard certificate** — one certificate covering all subdomains (e.g., `*.example.com`).

---

## 9. Summary & Takeaways ✅

- **Symmetric = one key, fast** (AES); **asymmetric = key pair, slow** (RSA/ECC). Real systems combine both: asymmetric to exchange a key, symmetric for bulk data.
- **Encrypt with the recipient's public key** for confidentiality; **sign with your own private key** for authentication and non-repudiation.
- **Hashing is one-way** and verifies integrity; strengthen password hashes with **salting** and **key stretching**.
- **PKI + certificates** let strangers trust each other online, anchored by a **root of trust** and maintained via **CSR → CA → CRL/OCSP**.
- **Encryption levels** span full-disk down to a single record, plus transport encryption for data in transit.
- **Obfuscation** (steganography, tokenization, masking) hides data but is *not* a replacement for encryption.
- **Hardware** — TPM, HSM, KMS, and secure enclaves — keeps keys safe throughout their lifecycle.
- Protect the **private key** above all else, and never use deprecated algorithms (MD5, SHA-1, DES).

**Further reading:** CompTIA SY0-701 Objective 1.4; NIST SP 800-57 (key management); NIST SP 800-175B (guideline for using cryptographic standards); RFC 8446 (TLS 1.3); RFC 5280 (X.509 certificates / PKI).

> 📝 **Exam tip:** Match the tool to the goal — confidentiality = encryption, integrity = hashing, authenticity/non-repudiation = digital signatures, and trust at scale = PKI/certificates.
