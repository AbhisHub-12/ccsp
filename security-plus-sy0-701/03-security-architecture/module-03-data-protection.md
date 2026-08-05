# Data Protection Concepts 🔐

> **What you'll learn:** how to classify data by **type** and **sensitivity**, recognize the three **data states** (at rest, in transit, in use), respect **data sovereignty**, and pick the right protection method (encryption, hashing, masking, tokenization, obfuscation, segmentation, permission restrictions) for each situation.
> **Prerequisites:** the earlier modules; basic computer literacy.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Security Architecture (Domain 3.0) | 3.3 | Module 03 — Data Protection Concepts | Level 2 |

---

> 📺 **Watch — Professor Messer's free SY0-701 videos for objective 3.3** [![Watch on YouTube](https://img.shields.io/badge/%E2%96%B6_Watch_on_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/data-types-and-classifications-sy0-701/)
>
> - [Data Types and Classifications — 3.3](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/data-types-and-classifications-sy0-701/)
> - [States of Data — 3.3](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/states-of-data-sy0-701/)
> - [Protecting Data — 3.3](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/protecting-data-sy0-701/)

---

## 1. In Plain English 🗣️

Think of everything an organization knows as a stack of papers. Customer credit cards. A secret recipe. Employee salaries. A marketing brochure. A court filing. Some of those papers you'd happily pin to a public notice board. Others you'd lock in a fireproof safe. A few you'd shred before letting a competitor read them.

**Data protection** is the discipline of deciding *which paper goes where* — and then actually enforcing it. It's the difference between the notice board, the filing cabinet, and the safe.

To do that well, you ask three simple questions about any piece of data.

1. **What kind of data is it?** A credit-card number is regulated by law; a company logo is intellectual property. Different kinds, different rules.
2. **How sensitive is it?** Public, private, confidential, restricted — a ranking from "share freely" to "guard with everything."
3. **Where is it right now?** Sitting on a disk, flying across the network, or open in someone's app.

Only once you know those three things can you choose the right lock. A safe is overkill for a brochure and useless for a bank transfer already in mid-flight.

There's a fourth twist the modern world adds: **where on the planet** the data physically lives. Different countries have very different laws about it. A German customer's records may be legally required to *stay* in Germany. That is **data sovereignty**, and it turns a technical problem into a legal one.

> 🖼️ *Suggested image: three containers side by side — an open notice board (public), a locked filing cabinet (private/confidential), and a fireproof safe (restricted) — with sample documents slotted into each.*

> 🔑 **Key idea:** Protection is never one-size-fits-all. You **classify** the data, note its **state**, honour its **sovereignty**, and *then* apply a method that fits. Objective 3.3 is essentially "match the data to the right control."

Why should a beginner care? Because the most common cause of a headline breach isn't a clever hacker. It's *unprotected sensitive data left in the wrong state in the wrong place*. An unencrypted backup. A test database with no masking. Customer data copied to a laptop that crosses a border. Learn to spot those three and you prevent most real incidents.

---

## 2. Core Concepts 📚

### Data types (what the data *is*)

> 📺 **Watch this topic —** [Data Types and Classifications (Professor Messer 3.3)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/data-types-and-classifications-sy0-701/)

Before you can protect data you have to recognize what category it falls into. Think of it like sorting mail: a tax form, a love letter, and a store flyer all get handled differently. CompTIA lists several types, and — importantly — the same record can belong to more than one.

The mind map below groups the types. Skim it first, then read the descriptions.

```mermaid
mindmap
  root((Data types))
    Regulated
      PII
      PHI (HIPAA)
      Cardholder data (PCI DSS)
    Trade secret
      Coca-Cola formula
      Manufacturing process
    Intellectual property
      Patents
      Copyrights
      Trademarks
      Source code
    Legal information
      Contracts
      Litigation files
      e-discovery holds
    Financial information
      Accounting records
      Bank details
      Salary data
    By format
      Human-readable
      Non-human-readable
```

- **Regulated data** — data whose handling is dictated by a law or industry standard. Examples: **PII** (Personally Identifiable Information), **PHI** (Protected Health Information under HIPAA), and cardholder data under **PCI DSS**. If a regulation says "you *must* do X with this," it's regulated.
- **Trade secret** — proprietary information that gives a business an edge *specifically because it is secret* (the Coca-Cola formula, a manufacturing process). Its protection comes from keeping it hidden, not from a patent.
- **Intellectual property (IP)** — creations of the mind that are legally owned: patents, copyrights, trademarks, source code, designs. Unlike a trade secret, IP is often *registered and public* but still legally protected from copying.
- **Legal information** — records tied to legal matters: contracts, litigation files, e-discovery holds, court records. Often subject to retention rules and legal holds.
- **Financial information** — accounting records, bank details, invoices, tax filings, salary data. Frequently overlaps with regulated data (e.g., SOX for public-company financials).
- **Human-readable vs. non-human-readable** — this describes *format*, not sensitivity. **Human-readable** data can be understood directly by a person (a plaintext CSV, a Word document). **Non-human-readable** data needs a machine or a key to interpret (encrypted blobs, binary files, barcodes/QR codes, packet captures). A common exam trap: encrypting data makes it non-human-readable, but a *barcode* is also non-human-readable while not being encrypted at all.

The thing to remember: type and sensitivity are two separate axes. A brochure is IP but it's still public. A card number is both regulated *and* financial *and* restricted. One record, several labels.

> 📝 **Exam tip:** "Human-readable / non-human-readable" is about *whether a person can read it as-is*, not whether it's protected. Encryption produces non-human-readable output; so does a photo of a document (arguably) or a compiled binary.

### Data classifications (how sensitive it is)

Classification assigns a **sensitivity label** so everyone treats the data consistently. Governments and businesses use slightly different words, but the *idea* is a ladder from "share freely" at the bottom to "guard with everything" at the top.

| Classification | Meaning | Typical example | Impact if exposed |
|----------------|---------|-----------------|-------------------|
| **Public** | Approved for anyone to see | Marketing site, press release | None / negligible |
| **Private** | Internal to individuals or the org; not for the public | Internal phone directory, some PII | Moderate |
| **Sensitive** | General term for data needing protection | HR records, customer lists | Moderate–high |
| **Confidential** | Serious harm if disclosed | Trade secrets, contracts, financials | High |
| **Restricted** | Highest tier; disclosure is severe/legal | Encryption keys, PHI, classified data | Severe |
| **Critical** | So important the *business cannot function* without it | Core transaction database, master customer records | Business-ending |

In other words, read the table bottom-to-top as a rising alarm level. The higher you go, the worse the day if that data leaks — and the stronger the lock it deserves.

> 💡 **Tip:** "Sensitive" is an umbrella word; "confidential," "restricted," and "critical" are steps of increasing severity. **Private** usually means "belongs to a person / internal," while **confidential** means "would cause real damage if leaked." Different orgs order these differently — the exam tests that you understand the *concept of tiering*, not one company's exact ladder.

### General data considerations — the three data states

> 📺 **Watch this topic —** [States of Data (Professor Messer 3.3)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/states-of-data-sy0-701/)

Every byte of data is, at any instant, in exactly one of **three states**. This is one of the most important frames in all of security, because *the state dictates the tool*. A useful analogy: money is either in your safe (at rest), being carried in an armored van (in transit), or out on the counter being counted (in use). Each situation needs a different kind of guard.

- **Data at rest** — stored somewhere and not moving: files on a disk, rows in a database, objects in cloud storage, data on a backup tape or USB stick. Protected primarily with **encryption** (full-disk, file-level, database, or storage-bucket encryption) plus access controls.
- **Data in transit** (a.k.a. data in motion) — moving across a network: a web request, an email in flight, a file upload, database replication. Protected with **transport encryption** — TLS/HTTPS, VPNs, SSH, IPsec.
- **Data in use** — actively being processed in memory or by an application: a decrypted record open on screen, values in RAM or CPU registers, a query executing. This is the *hardest* to protect, because the data has to be usable to be useful. Techniques include **masking**, **tokenization**, memory protection, and emerging **confidential computing** (hardware enclaves like Intel SGX / AMD SEV).

The takeaway: don't think "is this data protected?" Think "in *which state* is this data, and is *that state* protected?" Most breaches happen because one state was left uncovered.

> ⚠️ **Warning:** People remember to encrypt disks (at rest) and websites (in transit) but forget **data in use** — that's where an attacker who lands on a running server, or a malicious insider with app access, reads the plaintext. Screen masking, least-privilege, and enclaves address it.

### Data sovereignty and geolocation

**Data sovereignty** is the principle that data is subject to the **laws of the country where it is physically stored**. If you store EU citizens' data on a server in Ireland, EU law (like the GDPR) governs it — even if your company is American. So *where you keep the bytes* has legal consequences, not just technical ones.

**Geolocation** is the practical side: knowing and controlling the *physical location* of data and, often, restricting who can access it *from* which locations. Cloud providers expose "regions" precisely so you can pin data to a jurisdiction. Regulations such as GDPR restrict transferring personal data outside approved regions; some countries mandate **data residency** — the data must never leave the country.

Put simply: sovereignty is the *law* ("this data must obey EU rules"), and geolocation is the *lever* you pull to comply ("so I'll store it in the Frankfurt region and geofence access").

> 📝 **Exam tip:** If a scenario mentions "customer data must stay within the EU" or "the German subsidiary's records cannot be stored in the US," the answer involves **data sovereignty / geographic restrictions**, typically enforced by choosing the cloud **region** and adding **geolocation-based access controls**.

### Methods to secure data

> 📺 **Watch this topic —** [Protecting Data (Professor Messer 3.3)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/protecting-data-sy0-701/)

These are the actual controls — the locks themselves. You match them to type, classification, and state. Read the list, then use the callout after it to keep the four easily-confused ones straight.

- **Geographic restrictions** — limiting where data is stored or accessed from (region pinning, geofencing, geolocation-based access rules). Enforces sovereignty.
- **Encryption** — transforms readable **plaintext** into unreadable **ciphertext** using a key. **Reversible** with the correct key. The workhorse for data at rest and in transit.
- **Hashing** — runs data through a **one-way** function (SHA-256, etc.) to produce a fixed-length **digest**. **Not reversible.** Used for integrity checks and storing passwords, *not* for data you need to read back.
- **Masking** — hides part of a value while leaving some visible, e.g. showing `****-****-****-1234`. Often the *displayed* value is masked while the real value stays elsewhere. Great for data in use on screens.
- **Tokenization** — replaces a sensitive value with a meaningless **token**; the real value lives in a separate secure **vault** that maps token ↔ value. The token is useless if stolen. Heavily used for payment cards so systems never touch the real PAN.
- **Obfuscation** — makes data *harder to understand* without necessarily being cryptographically secure (code obfuscation, scrambling, steganography). An umbrella term; masking and tokenization are specific forms of it.
- **Segmentation** — splitting networks/systems so sensitive data lives in an isolated zone (a separate VLAN or subnet for the cardholder-data environment). Limits blast radius and who can even reach the data.
- **Permission restrictions** — access controls and rights (ACLs, RBAC, file permissions, least privilege) that ensure only authorized identities can read or change the data.

An easy way to picture the four confusable ones: **encryption** is a locked box you can open with the key; **hashing** is a paper shredder (goes in, never comes back out whole); **tokenization** is a coat-check ticket (the ticket is worthless — the coat is in the back room); **masking** is a sticker over most of the number so only the last four digits show.

> 🔑 **Key idea:** **Encryption is reversible** (with a key); **hashing is one-way**; **tokenization swaps in a vault-backed placeholder**; **masking hides part of a value for display**. Mixing these up is the classic 3.3 mistake.

---

## 3. How It Works (Step by Step) ⚙️

Here is the end-to-end reasoning a security architect follows to protect a piece of data — say, a customer's credit-card number. Notice how the same three questions from Section 1 drive every decision.

1. **Identify the data type.** A card number is **regulated** (PCI DSS) and **financial**. That immediately raises the bar.
2. **Assign a classification.** PCI cardholder data is **restricted/confidential** — never public.
3. **Locate every state it enters.** It arrives over the web (**in transit**), gets processed at checkout (**in use**), and is stored for refunds (**at rest**).
4. **Check sovereignty/geolocation.** Which regions may store it? Pin storage to the compliant region and add **geographic restrictions**.
5. **Choose a method per state.** In transit → **TLS**. At rest → **encryption** + **tokenization** so the real PAN never sits in the app database. In use → **masking** on screens + strict **permission restrictions**. Put the whole payment system in a **segmented** network zone.
6. **Enforce least privilege.** Only the payment service can detokenize; analysts see masked values only.
7. **Validate.** Confirm ciphertext at rest, TLS on the wire, masked UI, and that no plaintext PAN exists outside the vault.

The decision-tree diagram below shows that same logic — the card number flowing into each state and getting the matching control.

```mermaid
flowchart TD
    A["Customer enters card number"] -->|"TLS / HTTPS"| B["Web server (data in transit protected)"]
    B --> C{"Which data state?"}
    C -->|"Processing (in use)"| D["App sees masked value ****-1234; permissions restricted"]
    C -->|"Store for refunds (at rest)"| E["Tokenize: swap PAN for token"]
    E --> F["Token stored in app DB (encrypted at rest)"]
    E --> G["Real PAN kept in secure vault"]
    D --> H["Segmented payment zone (VLAN)"]
    F --> H
    G --> H
    H --> I["Geographic restriction: region pinned for sovereignty"]
```

To see the same idea from the attacker's side, follow this exchange. It shows *why* tokenization and masking defeat a thief even after they break in.

```mermaid
sequenceDiagram
    participant U as Customer
    participant W as Web app (TLS)
    participant V as Token vault
    participant A as Attacker
    U->>W: Send card over HTTPS (in transit, encrypted)
    W->>V: Store PAN, get back a token
    V-->>W: token_9x8y (PAN kept in vault only)
    Note over W: App DB now holds only the token (at rest, encrypted)
    A->>W: Breach the app database
    W-->>A: Steals tokens + masked ****-1234
    Note over A: Tokens are worthless without the vault. Breach contained.
```

> 🖼️ *Suggested image: a flowchart-style poster of the "classify → state → method" pipeline, with the three states as three colored lanes each pointing to their protection method.*

---

## 4. Real-World Examples 🌍

**Payment processing (tokenization done right).** Modern retailers rarely store raw card numbers. At swipe/tap the PAN is immediately **tokenized** — replaced by a random token, with the real number held by the payment processor's vault. When breaches hit these retailers' app databases, attackers get tokens that are worthless outside the vault. This is exactly why PCI DSS pushes tokenization and network **segmentation** of the cardholder-data environment.

**GDPR and data sovereignty.** After the EU's GDPR took effect, many US cloud customers had to guarantee that EU residents' personal data stayed in EU **regions**. Organizations responded with **geographic restrictions** — selecting EU data-center regions and blocking cross-border replication. It's a direct, real-world application of data sovereignty.

**The unmasked test database (a classic failure).** Here's a very common breach pattern. Production data gets copied into a *test* or *analytics* environment without **masking** or **tokenization**. The test system has weak controls, gets compromised, and real customer PII leaks out. The fix is **data masking** — copy the structure and realistic-looking-but-fake values so developers can work without ever touching real sensitive data.

---

## 5. Tools of the Trade 🧰

These are representative commands/config. Run only against systems you own or are authorized to use.

**OpenSSL — encrypt a file (data at rest).** Symmetric AES encryption; reversible with the key/passphrase.
```bash
# Encrypt (produces non-human-readable ciphertext)
openssl enc -aes-256-cbc -salt -pbkdf2 -in customers.csv -out customers.csv.enc
# Decrypt back to plaintext
openssl enc -d -aes-256-cbc -pbkdf2 -in customers.csv.enc -out customers.csv
```
`enc -aes-256-cbc` selects AES-256; `-pbkdf2` derives a strong key from your passphrase. The output is unreadable without the key — that's encryption's reversibility in action.

**Hashing — a one-way digest for integrity.**
```bash
sha256sum firmware.bin
# 9b74c9897bac770ffc029102a200c5de...   firmware.bin
```
Re-hash the file later; if the digest matches, the file is unchanged. You **cannot** recover the file from the hash — that's the point.

**TLS — protect data in transit.** Verify a site presents a valid certificate and encrypts the channel:
```bash
openssl s_client -connect example.com:443 -servername example.com
# Look for: "Verify return code: 0 (ok)" and a negotiated TLSv1.3 cipher
```

**Masking in SQL — hide part of a value for display (data in use).**
```sql
SELECT customer_id,
       CONCAT('****-****-****-', RIGHT(card_number, 4)) AS masked_card
FROM   payments;
-- returns ****-****-****-1234, never the full PAN
```

> 💡 **Tip:** Many databases (SQL Server, Oracle) offer **Dynamic Data Masking**, which masks on-the-fly based on the querying user's role — masking and **permission restrictions** working together.

---

## 6. Hands-On / Practice 🧪 (Level 2)

> Scope note: use only files/systems you own. Everything below runs locally with sample/fake data.

**Goal:** protect one sample dataset across all three states and *validate* each control. Chain the steps; adapt paths to your machine.

1. **Create fake sensitive data.** Make a `people.csv` with columns `name,email,ssn,card` using obviously fake values (e.g. SSN `000-00-0000`). Classify it: this is **regulated/PII → restricted**.
2. **Protect at rest — encrypt.**
   ```bash
   openssl enc -aes-256-cbc -salt -pbkdf2 -in people.csv -out people.csv.enc
   ```
   **Validate:** `file people.csv.enc` and `head -c 40 people.csv.enc | xxd` — confirm it's **non-human-readable** binary, not readable text.
3. **Protect integrity — hash.**
   ```bash
   sha256sum people.csv > people.sha256
   ```
   **Validate:** change one byte of `people.csv`, re-run `sha256sum -c people.sha256`, and confirm it reports **FAILED** — proving hashing detects tampering.
4. **Simulate tokenization.** Write a tiny script (any language) that replaces each `card` value with a random token and stores the token→card map in a *separate* file (`vault.json`). **Validate:** confirm the "app" file contains only tokens and the vault is the *only* place with real values.
5. **Simulate masking for data in use.** Print the dataset to screen showing `****-****-****-` + last 4 of each card. **Validate:** confirm no full card number ever appears in the on-screen output.
6. **Reason about the missing states.** Write one sentence each: which control protects *in transit* (answer: TLS/HTTPS or a VPN) and which enforces *sovereignty* (answer: geographic/region restrictions).

**Check step (the Level-2 validation):** produce a 4-row table mapping each artifact you created (`.enc`, `.sha256`, `vault.json`, masked output) to the **data state** and **method** it demonstrates. If any state has no artifact, you've found a gap — fix it before calling the exercise done.

**Solution sketch for step 6:** In transit is protected by **encryption of the channel** (TLS 1.3 over HTTPS, or IPsec/SSH), *not* by encrypting the file. Sovereignty is enforced by **geographic restrictions** — choosing a compliant cloud region and geofencing access — not by any per-file control.

---

## 7. Pitfalls & Best Practices ⚠️

**Common mistakes**
- **Confusing encryption with hashing.** Hashing is one-way — you can't "decrypt" a hash. Never store data you need back as a hash (passwords are the exception: you *only* verify, never recover).
- **Protecting one state and forgetting the others.** HTTPS everywhere but plaintext backups; encrypted disks but unmasked screens. Cover **all three states**.
- **Copying production data to test without masking/tokenizing.** The number-one cause of "accidental" data exposure.
- **Ignoring data in use.** Assuming "encrypted at rest and in transit" is enough while decrypted data sits exposed in memory or on screens.
- **Overlooking sovereignty.** Spinning up a cloud bucket in the default (often US) region for EU data — an instant compliance violation.
- **Treating masking or obfuscation as strong security.** Masking hides a display value; it is **not** encryption. Obfuscation slows attackers but isn't a cryptographic guarantee.

**Best practices**
- **Classify first.** Label data (public → restricted/critical) so controls attach automatically to the label.
- **Match method to state:** at rest → encryption; in transit → TLS/VPN; in use → masking, tokenization, least privilege, enclaves.
- **Tokenize** high-value identifiers (card/SSN) so the real value lives only in a hardened vault.
- **Segment** networks so sensitive data sits in an isolated zone with tight access.
- **Least privilege everywhere** via permission restrictions and RBAC; audit who can *detokenize* or *decrypt*.
- **Pin regions and geofence** to satisfy sovereignty; document data residency.
- **Manage keys well** — encryption is only as strong as its key management (HSM/KMS, rotation).

---

## 8. Key Terms 🔑

| Term | Definition |
|------|------------|
| **PII (Personally Identifiable Information)** | Data that identifies a person (name, SSN, email). Usually regulated. |
| **PHI (Protected Health Information)** | Health data protected under HIPAA; a regulated data type. |
| **PCI DSS** | Payment Card Industry Data Security Standard; governs cardholder data. |
| **Regulated data** | Data whose handling is mandated by law/standard (PII, PHI, cardholder data). |
| **Trade secret** | Proprietary info valuable *because* it is kept secret. |
| **Intellectual property (IP)** | Legally owned creations (patents, copyrights, trademarks, code). |
| **Human-readable** | Understandable by a person as-is (plaintext, documents). |
| **Non-human-readable** | Needs a machine/key to interpret (ciphertext, binaries, barcodes). |
| **Data classification** | Sensitivity label (public, private, sensitive, confidential, restricted, critical). |
| **Data at rest** | Stored, not moving (disks, databases, backups). |
| **Data in transit** | Moving across a network (web requests, email, replication). |
| **Data in use** | Actively processed in memory / by an app. |
| **Data sovereignty** | Data is governed by the laws of the country where it is stored. |
| **Geolocation / data residency** | Controlling the physical location of data and access to it. |
| **Encryption** | Reversible transformation of plaintext to ciphertext using a key. |
| **Hashing** | One-way transformation to a fixed-length digest (integrity, password storage). |
| **Masking** | Hiding part of a value for display (e.g., `****-1234`). |
| **Tokenization** | Replacing a sensitive value with a vault-backed meaningless token. |
| **Obfuscation** | Making data harder to understand without strong cryptography. |
| **Segmentation** | Isolating sensitive systems/data into separate network zones. |
| **Permission restrictions** | Access controls (ACL/RBAC/least privilege) limiting who can access data. |

---

## 9. Summary & Takeaways ✅

- Protection starts with **knowing your data**: its **type** (regulated, trade secret, IP, legal, financial; human- vs non-human-readable) and its **classification** (public → private → sensitive → confidential → restricted → critical).
- Every byte is in one of **three states** — **at rest, in transit, in use** — and *the state chooses the tool*.
- **Data sovereignty** turns storage location into a legal decision; enforce it with **geographic restrictions** and region pinning.
- **Encryption is reversible; hashing is one-way; tokenization swaps in a vault-backed placeholder; masking hides part of a value.** Don't confuse them.
- **Data in use** is the most-forgotten state — cover it with masking, tokenization, least privilege, and confidential-computing enclaves.
- **Segmentation** and **permission restrictions** shrink who can even reach sensitive data.
- The recurring 3.3 skill is **matching data (type + classification + state) to the correct method**.

The diagram below is your one-glance revision map — the whole objective on a single page.

```mermaid
graph LR
    D["A piece of data"] --> T["1. Type<br/>regulated / IP / financial..."]
    D --> C["2. Classification<br/>public - critical"]
    D --> S["3. State"]
    S --> R["At rest"] --> RE["Encryption + tokenization"]
    S --> IT["In transit"] --> TE["TLS / VPN / IPsec"]
    S --> IU["In use"] --> UM["Masking + least privilege + enclaves"]
    D --> SO["4. Sovereignty"] --> GR["Geographic restrictions / region pinning"]
```

**Data states → protection method (memorize this):**

| Data state | Primary protection method(s) | Example control |
|------------|------------------------------|-----------------|
| **At rest** | Encryption; hashing (integrity); tokenization; permission restrictions | AES-256 full-disk / bucket encryption, vault |
| **In transit** | Transport encryption; geographic restrictions | TLS 1.3 / HTTPS, VPN, IPsec, SSH |
| **In use** | Masking; tokenization; least privilege; confidential computing | On-screen `****-1234`, memory enclaves, RBAC |

**Further reading:** CompTIA Security+ SY0-701 Objective 3.3; NIST SP 800-57 (key management); NIST SP 800-122 (protecting PII); PCI DSS (tokenization & segmentation of cardholder data); GDPR (data sovereignty/residency).

> 📝 **Exam tip:** When a question gives you a data **state**, jump straight to the method: *at rest → encryption*, *in transit → TLS/VPN*, *in use → masking/tokenization*. And remember **hashing is one-way** while **encryption is reversible** — that single distinction appears again and again.
