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

Picture everything a company knows as a big stack of papers. Customer credit cards. A secret recipe. Employee salaries. A marketing flyer. A court document.

Some of those papers you'd happily pin to a public notice board. Others you'd lock in a drawer. A few you'd shred before a competitor ever saw them.

**Data protection** (deciding how each piece of data should be guarded, and then actually guarding it) is just working out *which paper goes where*. It's the difference between the notice board, the filing cabinet, and the safe.

To get it right, you ask three simple questions about any piece of data.

1. **What kind of data is it?** A credit-card number is controlled by law. A company logo is intellectual property. Different kinds, different rules.
2. **How sensitive is it?** Public, private, confidential, restricted — a ranking from "share freely" to "guard with everything."
3. **Where is it right now?** Sitting on a disk, flying across the network, or open in someone's app.

Only after you know those three things can you pick the right lock. A safe is overkill for a flyer. And a safe is useless for a bank transfer that's already mid-flight.

There's a fourth twist the modern world adds: **where on the planet** the data physically sits. Different countries have very different laws about data. A German customer's records may be legally required to *stay* in Germany. That's **data sovereignty** (the idea that data must follow the laws of the country it lives in), and it turns a tech problem into a legal one.

> 🖼️ *Suggested image: three containers side by side — an open notice board (public), a locked filing cabinet (private/confidential), and a fireproof safe (restricted) — with sample documents slotted into each.*

> 🔑 **Key idea:** Protection is never one-size-fits-all. You **classify** the data, note its **state**, honour its **sovereignty**, and *then* apply a method that fits. Objective 3.3 is basically "match the data to the right control."

Why should a beginner care? Because most headline breaches aren't the work of a genius hacker. They come from *sensitive data left unprotected, in the wrong state, in the wrong place.* An unencrypted backup. A test database no one masked. Customer data copied onto a laptop that crosses a border. Learn to spot those three and you stop most real incidents before they start.

---

## 2. Core Concepts 📚

### Data types (what the data *is*)

> 📺 **Watch this topic —** [Data Types and Classifications (Professor Messer 3.3)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/data-types-and-classifications-sy0-701/)

Before you can protect data, you have to recognize what category it falls into. Think of sorting mail: a tax form, a love letter, and a store flyer all get handled differently. CompTIA lists several types. And here's the catch — one record can belong to more than one type at the same time.

The mind map groups the types. Skim it first, then read the short descriptions below.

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

- **Regulated data** — data whose handling is dictated by a law or industry rule. Examples: **PII** (Personally Identifiable Information — anything that points to a specific person), **PHI** (Protected Health Information, protected under the HIPAA health-privacy law), and cardholder data under **PCI DSS** (the payment-card security standard). If a rule says "you *must* do X with this," it's regulated.
- **Trade secret** — private business info that gives you an edge *because* it's secret (the Coca-Cola formula, a special manufacturing process). Its protection comes from staying hidden.
- **Intellectual property (IP)** — creations of the mind that someone legally owns: patents, copyrights, trademarks, source code, designs. Unlike a trade secret, IP is often *registered and public*, yet still legally protected from copying.
- **Legal information** — records tied to legal matters: contracts, litigation files, e-discovery holds (data preserved for a lawsuit), court records. Often has rules about how long you must keep it.
- **Financial information** — accounting records, bank details, invoices, tax filings, salary data. Often overlaps with regulated data (for example, SOX rules for public-company financials).
- **Human-readable vs. non-human-readable** — this is about *format*, not sensitivity. **Human-readable** data a person can just read (a plain CSV, a Word doc). **Non-human-readable** data needs a machine or a key to make sense of it (encrypted blobs, binary files, barcodes/QR codes, packet captures).

> 🔑 **In simple terms:** "Type" answers *what* the data is (a card number, a patent). "Sensitivity" answers *how scary* it would be if it leaked. They're two separate labels. A flyer is IP but still public. A card number is regulated *and* financial *and* restricted — one record, several labels.

> 📝 **Exam tip:** "Human-readable / non-human-readable" is about *whether a person can read it as-is*, not whether it's protected. Encryption produces non-human-readable output — but so does a barcode, which isn't encrypted at all. That's a classic trap.

### Data classifications (how sensitive it is)

A **classification** is just a **sensitivity label** you stick on data so everyone handles it the same way. Governments and businesses use slightly different words, but the idea is always a ladder — from "share freely" at the bottom to "guard with everything" at the top.

The table lists the common labels, low to high. Read it bottom-to-top as a rising alarm level.

| Classification | Meaning | Typical example | Impact if exposed |
|----------------|---------|-----------------|-------------------|
| **Public** | Approved for anyone to see | Marketing site, press release | None / negligible |
| **Private** | Internal to a person or the org; not for the public | Internal phone directory, some PII | Moderate |
| **Sensitive** | General term for data that needs protection | HR records, customer lists | Moderate–high |
| **Confidential** | Serious harm if it gets out | Trade secrets, contracts, financials | High |
| **Restricted** | Top tier; leaking it is severe/legal trouble | Encryption keys, PHI, classified data | Severe |
| **Critical** | So important the *business can't run* without it | Core transaction database, master records | Business-ending |

The higher you climb, the worse the day if that data leaks — and the stronger the lock it deserves.

> 💡 **Tip:** "Sensitive" is the umbrella word; "confidential," "restricted," and "critical" are steps of rising severity. **Private** usually means "belongs to a person / internal." **Confidential** means "real damage if leaked." Different orgs order these differently — the exam tests that you get the *idea of tiering*, not one company's exact ladder.

### General data considerations — the three data states

> 📺 **Watch this topic —** [States of Data (Professor Messer 3.3)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/states-of-data-sy0-701/)

At any single moment, every byte of data is in exactly one of **three states**. This is one of the most important ideas in all of security, because *the state decides the tool.*

Think of money. It's either locked in your safe (**at rest**), riding in an armored van (**in transit**), or out on the counter being counted (**in use**). Each situation needs a different kind of guard.

- **Data at rest** — stored and not moving: files on a disk, rows in a database, objects in cloud storage, a backup tape, a USB stick. Guarded mainly with **encryption** (full-disk, file-level, database, or storage-bucket) plus access controls.
- **Data in transit** (also called data in motion) — moving across a network: a web request, an email in flight, a file upload, database copying. Guarded with **transport encryption** — TLS/HTTPS, VPNs, SSH, IPsec.
- **Data in use** — actively being worked on in memory or by an app: a decrypted record open on screen, values in RAM or CPU registers, a query running. This is the *hardest* to protect, because the data has to be readable to be useful. Tools include **masking**, **tokenization**, memory protection, and newer **confidential computing** (special protected areas inside the chip, like Intel SGX / AMD SEV).

> 🔑 **In simple terms:** Don't ask "is this data protected?" Ask "*which state* is it in, and is *that state* protected?" Most breaches happen because one state got left uncovered.

> ⚠️ **Warning:** People remember to encrypt disks (at rest) and websites (in transit) but forget **data in use** — the plaintext an attacker reads after landing on a running server, or a malicious insider reads through normal app access. Screen masking, least privilege, and enclaves cover it.

### Data sovereignty and geolocation

**Data sovereignty** is the rule that data must obey the **laws of the country where it's physically stored**. Keep EU citizens' data on a server in Ireland, and EU law (like the GDPR privacy law) governs it — even if your company is American. So *where you keep the bytes* is a legal decision, not just a technical one.

**Geolocation** is the practical lever: knowing and controlling the *physical location* of data, and often restricting who can reach it *from* which places. Cloud providers offer "regions" exactly so you can pin data to one country's jurisdiction. Rules like the GDPR limit sending personal data outside approved regions, and some countries demand **data residency** — the data must never leave the country at all.

> 🔑 **In simple terms:** Sovereignty is the *law* ("this data must follow EU rules"). Geolocation is the *lever* you pull to obey it ("so I'll store it in the Frankfurt region and block access from elsewhere").

> 📝 **Exam tip:** If a scenario says "customer data must stay within the EU" or "the German subsidiary's records can't be stored in the US," the answer is **data sovereignty / geographic restrictions** — usually enforced by picking the cloud **region** and adding **geolocation-based access controls**.

### Methods to secure data

> 📺 **Watch this topic —** [Protecting Data (Professor Messer 3.3)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/protecting-data-sy0-701/)

These are the actual controls — the locks themselves. You match them to the data's type, classification, and state. Read the list, then use the callout after it to keep the four easily-confused ones straight.

- **Geographic restrictions** — limiting where data is stored or accessed from (pinning to a region, geofencing, location-based access rules). This is how you enforce sovereignty.
- **Encryption** — scrambles readable **plaintext** into unreadable **ciphertext** using a key. **Reversible** with the right key. The workhorse for data at rest and in transit.
- **Hashing** — runs data through a **one-way** function (like SHA-256) to make a fixed-length **digest** (a short fingerprint). **Not reversible.** Used to check that data hasn't changed and to store passwords — *not* for data you need to read back.
- **Masking** — hides part of a value while showing some of it, like `****-****-****-1234`. Usually only the *displayed* value is masked while the real one stays elsewhere. Great for data in use on screens.
- **Tokenization** — swaps a sensitive value for a meaningless stand-in called a **token**. The real value lives in a separate secure **vault** that maps token ↔ value. A stolen token is useless on its own. Heavily used for payment cards so systems never touch the real card number (the PAN).
- **Obfuscation** — makes data *harder to understand* without necessarily being truly encrypted (code obfuscation, scrambling, steganography — hiding data inside other data). It's the umbrella term; masking and tokenization are specific forms of it.
- **Segmentation** — splitting networks/systems so sensitive data sits in its own isolated zone (a separate VLAN or subnet just for the cardholder data). Shrinks the blast radius and limits who can even reach the data.
- **Permission restrictions** — access controls and rights (ACLs, RBAC, file permissions, least privilege) that let only authorized people read or change the data.

Picture the four confusable ones like this:

- **Encryption** = a locked box you can open with the key.
- **Hashing** = a paper shredder (goes in, never comes back out whole).
- **Tokenization** = a coat-check ticket (the ticket is worthless — the coat's in the back room).
- **Masking** = a sticker over most of the number, so only the last four digits show.

> 🔑 **Key idea:** **Encryption is reversible** (with a key). **Hashing is one-way.** **Tokenization swaps in a vault-backed placeholder.** **Masking hides part of a value for display.** Mixing these up is the classic 3.3 mistake.

---

## 3. How It Works (Step by Step) ⚙️

Here's the reasoning a security architect follows to protect one piece of data — say, a customer's credit-card number. Watch how the same three questions from Section 1 drive every choice.

1. **Identify the data type.** A card number is **regulated** (PCI DSS) and **financial**. That alone raises the bar.
2. **Assign a classification.** PCI cardholder data is **restricted/confidential** — never public.
3. **Find every state it enters.** It arrives over the web (**in transit**), gets processed at checkout (**in use**), and is stored for refunds (**at rest**).
4. **Check sovereignty/geolocation.** Which regions may store it? Pin storage to a compliant region and add **geographic restrictions**.
5. **Choose a method per state.** In transit → **TLS**. At rest → **encryption** + **tokenization** so the real card number never sits in the app database. In use → **masking** on screens + strict **permission restrictions**. Put the whole payment system in a **segmented** network zone.
6. **Enforce least privilege.** Only the payment service can turn a token back into a card number; analysts see masked values only.
7. **Validate.** Confirm the data is ciphertext at rest, TLS on the wire, masked in the UI, and that no plain card number exists outside the vault.

The diagram shows that same logic — the card number flowing into each state and getting the matching control.

```mermaid
flowchart TD
    A["Customer enters card number"] -->|"TLS / HTTPS"| B["Web server (data in transit protected)"]
    B --> C{"Which data state?"}
    C -->|"Processing (in use)"| D["App sees masked value ****-1234; permissions restricted"]
    C -->|"Store for refunds (at rest)"| E["Tokenize: swap card number for token"]
    E --> F["Token stored in app DB (encrypted at rest)"]
    E --> G["Real card number kept in secure vault"]
    D --> H["Segmented payment zone (VLAN)"]
    F --> H
    G --> H
    H --> I["Geographic restriction: region pinned for sovereignty"]
```

Now look at it from the attacker's side. This shows *why* tokenization and masking still beat a thief even after they break in.

```mermaid
sequenceDiagram
    participant U as Customer
    participant W as Web app (TLS)
    participant V as Token vault
    participant A as Attacker
    U->>W: Send card over HTTPS (in transit, encrypted)
    W->>V: Store card number, get back a token
    V-->>W: token_9x8y (real number kept in vault only)
    Note over W: App DB now holds only the token (at rest, encrypted)
    A->>W: Breach the app database
    W-->>A: Steals tokens + masked ****-1234
    Note over A: Tokens are worthless without the vault. Breach contained.
```

> 🖼️ *Suggested image: a poster of the "classify → state → method" pipeline, with the three states as three colored lanes each pointing to their protection method.*

---

## 4. Real-World Examples 🌍

**Payment processing (tokenization done right).** Modern retailers rarely store raw card numbers. The moment you swipe or tap, the card number is **tokenized** — swapped for a random token, with the real number held in the payment processor's vault. So when a breach hits the retailer's app database, attackers walk away with tokens that are useless outside the vault. This is exactly why PCI DSS pushes tokenization and network **segmentation** of the cardholder-data zone.

**GDPR and data sovereignty.** After the EU's GDPR privacy law took effect, many US cloud customers had to guarantee that EU residents' personal data stayed in EU **regions**. Their fix was **geographic restrictions** — choosing EU data-center regions and blocking cross-border copying. A textbook use of data sovereignty.

**The unmasked test database (a classic failure).** Here's a breach pattern that happens over and over. Someone copies production data into a *test* or *analytics* system without **masking** or **tokenization** first. That test system has weak security, gets compromised, and real customer PII spills out. The fix is **data masking** — copy the shape of the data but with fake-yet-realistic values, so developers can work without ever touching the real thing.

---

## 5. Tools of the Trade 🧰

These are sample commands and config. Run them only against systems you own or are allowed to use.

**OpenSSL — encrypt a file (data at rest).** Symmetric AES encryption; reversible with the key/passphrase.
```bash
# Encrypt (produces non-human-readable ciphertext)
openssl enc -aes-256-cbc -salt -pbkdf2 -in customers.csv -out customers.csv.enc
# Decrypt back to plaintext
openssl enc -d -aes-256-cbc -pbkdf2 -in customers.csv.enc -out customers.csv
```
`enc -aes-256-cbc` picks AES-256. `-pbkdf2` turns your passphrase into a strong key. The output is unreadable without the key — encryption's reversibility in action.

**Hashing — a one-way fingerprint for integrity.**
```bash
sha256sum firmware.bin
# 9b74c9897bac770ffc029102a200c5de...   firmware.bin
```
Re-hash the file later. If the fingerprint matches, the file is unchanged. You **can't** rebuild the file from the hash — that's the whole point.

**TLS — protect data in transit.** Check that a site presents a valid certificate and encrypts the channel:
```bash
openssl s_client -connect example.com:443 -servername example.com
# Look for: "Verify return code: 0 (ok)" and a negotiated TLSv1.3 cipher
```

**Masking in SQL — hide part of a value for display (data in use).**
```sql
SELECT customer_id,
       CONCAT('****-****-****-', RIGHT(card_number, 4)) AS masked_card
FROM   payments;
-- returns ****-****-****-1234, never the full card number
```

> 💡 **Tip:** Many databases (SQL Server, Oracle) offer **Dynamic Data Masking**, which masks on the fly based on the role of whoever's running the query — masking and **permission restrictions** working together.

---

## 6. Hands-On / Practice 🧪 (Level 2)

> Scope note: use only files/systems you own. Everything below runs locally with sample/fake data.

**Goal:** protect one sample dataset across all three states and *prove* each control works. Chain the steps; adapt paths to your machine.

1. **Create fake sensitive data.** Make a `people.csv` with columns `name,email,ssn,card` using obviously fake values (e.g. SSN `000-00-0000`). Classify it: this is **regulated/PII → restricted**.
2. **Protect at rest — encrypt.**
   ```bash
   openssl enc -aes-256-cbc -salt -pbkdf2 -in people.csv -out people.csv.enc
   ```
   **Validate:** run `file people.csv.enc` and `head -c 40 people.csv.enc | xxd` — confirm it's **non-human-readable** binary, not readable text.
3. **Protect integrity — hash.**
   ```bash
   sha256sum people.csv > people.sha256
   ```
   **Validate:** change one byte of `people.csv`, re-run `sha256sum -c people.sha256`, and confirm it reports **FAILED** — proof that hashing catches tampering.
4. **Simulate tokenization.** Write a tiny script (any language) that replaces each `card` value with a random token and stores the token→card map in a *separate* file (`vault.json`). **Validate:** confirm the "app" file holds only tokens, and the vault is the *only* place with real values.
5. **Simulate masking for data in use.** Print the dataset to screen showing `****-****-****-` + the last 4 of each card. **Validate:** confirm no full card number ever appears on screen.
6. **Reason about the missing states.** Write one sentence each: which control protects data *in transit* (answer: TLS/HTTPS or a VPN) and which enforces *sovereignty* (answer: geographic/region restrictions).

**Check step (the Level-2 validation):** produce a 4-row table mapping each artifact you made (`.enc`, `.sha256`, `vault.json`, masked output) to the **data state** and **method** it demonstrates. If any state has no artifact, you've found a gap — fix it before calling the exercise done.

**Solution sketch for step 6:** In transit is protected by **encrypting the channel** (TLS 1.3 over HTTPS, or IPsec/SSH), *not* by encrypting the file. Sovereignty is enforced by **geographic restrictions** — picking a compliant cloud region and geofencing access — not by any per-file control.

---

## 7. Pitfalls & Best Practices ⚠️

**Common mistakes**
- **Confusing encryption with hashing.** Hashing is one-way — there's no "decrypt a hash." Never store data you need back as a hash (passwords are the exception: you *only* verify them, never recover them).
- **Protecting one state and forgetting the others.** HTTPS everywhere but plaintext backups. Encrypted disks but unmasked screens. Cover **all three states**.
- **Copying production data to test without masking/tokenizing.** The number-one cause of "accidental" data exposure.
- **Ignoring data in use.** Assuming "encrypted at rest and in transit" is enough, while decrypted data sits exposed in memory or on screens.
- **Overlooking sovereignty.** Spinning up a cloud bucket in the default (often US) region for EU data — an instant compliance violation.
- **Treating masking or obfuscation as strong security.** Masking only hides a display value; it is **not** encryption. Obfuscation slows attackers but is no cryptographic guarantee.

**Best practices**
- **Classify first.** Label data (public → restricted/critical) so controls attach automatically to the label.
- **Match method to state:** at rest → encryption; in transit → TLS/VPN; in use → masking, tokenization, least privilege, enclaves.
- **Tokenize** high-value identifiers (card numbers, SSNs) so the real value lives only in a hardened vault.
- **Segment** networks so sensitive data sits in an isolated zone with tight access.
- **Least privilege everywhere** via permission restrictions and RBAC; audit who can *detokenize* (turn a token back into a real value) or *decrypt*.
- **Pin regions and geofence** to satisfy sovereignty; document data residency.
- **Manage keys well** — encryption is only as strong as its key management (use an HSM/KMS, and rotate keys).

---

## 8. Key Terms 🔑

| Term | Definition |
|------|------------|
| **PII (Personally Identifiable Information)** | Data that identifies a person (name, SSN, email). Usually regulated. |
| **PHI (Protected Health Information)** | Health data protected under HIPAA; a regulated data type. |
| **PCI DSS** | Payment Card Industry Data Security Standard; governs cardholder data. |
| **Regulated data** | Data whose handling is required by law/standard (PII, PHI, cardholder data). |
| **Trade secret** | Private business info that's valuable *because* it's kept secret. |
| **Intellectual property (IP)** | Legally owned creations (patents, copyrights, trademarks, code). |
| **Human-readable** | A person can read it as-is (plaintext, documents). |
| **Non-human-readable** | Needs a machine/key to interpret (ciphertext, binaries, barcodes). |
| **Data classification** | Sensitivity label (public, private, sensitive, confidential, restricted, critical). |
| **Data at rest** | Stored, not moving (disks, databases, backups). |
| **Data in transit** | Moving across a network (web requests, email, replication). |
| **Data in use** | Actively processed in memory / by an app. |
| **Data sovereignty** | Data is governed by the laws of the country where it's stored. |
| **Geolocation / data residency** | Controlling the physical location of data and who can access it. |
| **Encryption** | Reversible scrambling of plaintext into ciphertext using a key. |
| **Hashing** | One-way transformation into a fixed-length digest (integrity, password storage). |
| **Masking** | Hiding part of a value for display (e.g., `****-1234`). |
| **Tokenization** | Replacing a sensitive value with a vault-backed meaningless token. |
| **Obfuscation** | Making data harder to understand without strong cryptography. |
| **Segmentation** | Isolating sensitive systems/data into separate network zones. |
| **Permission restrictions** | Access controls (ACL/RBAC/least privilege) limiting who can reach data. |

---

## 9. Summary & Takeaways ✅

- Protection starts with **knowing your data**: its **type** (regulated, trade secret, IP, legal, financial; human- vs non-human-readable) and its **classification** (public → private → sensitive → confidential → restricted → critical).
- Every byte is in one of **three states** — **at rest, in transit, in use** — and *the state chooses the tool*.
- **Data sovereignty** makes storage location a legal decision; enforce it with **geographic restrictions** and region pinning.
- **Encryption is reversible; hashing is one-way; tokenization swaps in a vault-backed placeholder; masking hides part of a value.** Don't mix them up.
- **Data in use** is the most-forgotten state — cover it with masking, tokenization, least privilege, and confidential-computing enclaves.
- **Segmentation** and **permission restrictions** shrink who can even reach sensitive data.
- The recurring 3.3 skill is **matching data (type + classification + state) to the right method**.

The diagram is your one-glance revision map — the whole objective on a single page.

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

> 📝 **Exam tip:** When a question hands you a data **state**, jump straight to the method: *at rest → encryption*, *in transit → TLS/VPN*, *in use → masking/tokenization*. And remember **hashing is one-way** while **encryption is reversible** — that one distinction shows up again and again.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** How many data states does the module say every byte is in at any single moment?

- A. Two
- B. Three
- C. Four
- D. Five

<details><summary>Answer</summary>

**B.** The three states are data at rest, data in transit, and data in use.

</details>

**Q2.** What does PHI stand for, and which law protects it?

- A. Personal Health Identifier, protected under PCI DSS
- B. Protected Health Information, protected under HIPAA
- C. Private Health Index, protected under GDPR
- D. Personally Held Information, protected under SOX

<details><summary>Answer</summary>

**B.** PHI is Protected Health Information, a regulated data type protected under the HIPAA health-privacy law.

</details>

**Q3.** Which protection method is described as one-way and NOT reversible?

- A. Encryption
- B. Tokenization
- C. Hashing
- D. Masking

<details><summary>Answer</summary>

**C.** Hashing runs data through a one-way function (like SHA-256) and cannot be reversed; encryption and tokenization are reversible.

</details>

**Q4.** Data sovereignty means data must obey the laws of what?

- A. The company's headquarters country
- B. The country where the data is physically stored
- C. The country the customer is a citizen of
- D. Whichever country has the strictest privacy rules

<details><summary>Answer</summary>

**B.** Data sovereignty ties data to the laws of the country where it is physically stored, so location becomes a legal decision.

</details>

**Q5.** Masking a card number typically produces which of the following?

- A. A vault-stored random token
- B. `****-****-****-1234` with only the last four digits shown
- C. An encrypted ciphertext blob
- D. A SHA-256 digest

<details><summary>Answer</summary>

**B.** Masking hides part of a value for display while showing some of it, such as the last four digits.

</details>

### 🟡 Medium

**Q6.** Why is "data in use" described as the hardest state to protect?

- A. It is always stored on removable media
- B. The data has to be readable to be useful, so it sits as plaintext in memory or on screen
- C. It cannot be encrypted at any layer
- D. It is governed by more laws than the other states

<details><summary>Answer</summary>

**B.** Data in use must be readable to be worked on, so it is exposed as plaintext in memory/registers or on screen — hence masking, tokenization, and enclaves.

</details>

**Q7.** How does tokenization differ from encryption?

- A. Tokenization uses a key to scramble the value in place
- B. Tokenization swaps the value for a meaningless stand-in, with the real value kept in a separate secure vault
- C. Tokenization is a one-way function like hashing
- D. Tokenization only changes the displayed value, not the stored one

<details><summary>Answer</summary>

**B.** A token is a vault-backed placeholder; a stolen token is useless on its own because the real value lives in a separate vault.

</details>

**Q8.** The notes call "human-readable vs non-human-readable" a matter of what?

- A. Sensitivity level
- B. Format, not sensitivity
- C. Whether the data is encrypted
- D. Data state

<details><summary>Answer</summary>

**B.** It is about format — whether a person can read it as-is. A barcode is non-human-readable but not encrypted, which is the classic trap.

</details>

**Q9.** What is the relationship between "type" and "sensitivity" labels for a piece of data?

- A. They are the same label expressed differently
- B. Type answers what the data is; sensitivity answers how scary a leak would be — two separate labels
- C. Sensitivity always determines the type automatically
- D. A record can only have one of each

<details><summary>Answer</summary>

**B.** Type and sensitivity are separate labels; one record (like a card number) can carry several — regulated, financial, and restricted at once.

</details>

**Q10.** How is geolocation related to data sovereignty?

- A. Geolocation is the law; sovereignty is the technical lever
- B. Sovereignty is the law; geolocation is the practical lever (region pinning, geofencing) used to obey it
- C. They are unrelated concepts
- D. Both are forms of encryption

<details><summary>Answer</summary>

**B.** Sovereignty is the legal rule; geolocation (pinning to a region, restricting access by location) is how you enforce it.

</details>

### 🔴 Difficult

**Q11.** An attacker breaches a retailer's app database that used tokenization. What do they get, and why is the breach contained?

- A. Real card numbers, because tokens are reversible without the vault
- B. Only tokens and masked values, which are worthless without the separate vault
- C. Hashed card numbers they can reverse offline
- D. Full plaintext, because tokenization only protects data in transit

<details><summary>Answer</summary>

**B.** The app DB holds only tokens (and masked values); the real numbers stay in the vault, so stolen tokens are useless and the breach is contained.

</details>

**Q12.** A team copies production data into a weakly-secured test system and it gets compromised, spilling real PII. What is the recommended fix?

- A. Encrypt the production database at rest
- B. Mask the data — copy the shape with fake-yet-realistic values so developers never touch the real thing
- C. Add a Layer 7 firewall in front of the test system
- D. Move the test system to a hot site

<details><summary>Answer</summary>

**B.** Data masking (fake-yet-realistic values) lets developers work without exposing real customer data — the fix for the classic unmasked-test-database failure.

</details>

**Q13.** A scenario states "the German subsidiary's records can't be stored in the US." What controls does the exam tip point to?

- A. Full-disk encryption and hashing
- B. Data sovereignty / geographic restrictions — pick the cloud region and add geolocation-based access controls
- C. Tokenization of every field
- D. A jump server plus 802.1X

<details><summary>Answer</summary>

**B.** Keeping data in-country is a sovereignty/geographic-restriction problem, enforced by choosing the region and geofencing access.

</details>

**Q14.** For a credit-card number that arrives over the web, is processed at checkout, and is stored for refunds, which per-state method mapping is correct?

- A. In transit → masking; in use → TLS; at rest → hashing
- B. In transit → TLS; in use → masking + permissions; at rest → encryption + tokenization
- C. In transit → tokenization; in use → encryption; at rest → TLS
- D. All three states → hashing

<details><summary>Answer</summary>

**B.** The step-by-step maps in transit to TLS, in use to masking plus strict permissions, and at rest to encryption plus tokenization (with the whole zone segmented).

</details>

**Q15.** During the hands-on lab, you change one byte of `people.csv` and re-run `sha256sum -c people.sha256`. What result proves the integrity control works, and why?

- A. OK — because hashing is reversible and reconstructs the original
- B. FAILED — because hashing detects that the data changed, since a different input yields a different digest
- C. OK — because the file was encrypted at rest
- D. FAILED — because tokenization removed the real values

<details><summary>Answer</summary>

**B.** Any change to the input changes the one-way digest, so `sha256sum -c` reports FAILED, proving hashing catches tampering.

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
