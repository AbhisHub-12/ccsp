# Error Detection & CRC 🧮

> **In one line:** Error detection is how a receiver figures out that bits got flipped in transit, and CRC is the workhorse method that catches those flips using binary division and a small check value attached to the data.
> **Where it fits:** Learn before → bits, bytes, binary, the Data Link layer (Layer 2), and frames. Learn next → error correction (Hamming code, FEC), flow control, and how Ethernet/Wi-Fi frames are built. Related → checksums (TCP/IP/UDP), parity bits, TCP retransmission.

| For exams | Difficulty | Prerequisites |
|-----------|-----------|---------------|
| Security+, Network+, CCNA | Beginner/Intermediate | Binary numbers, OSI model (esp. Layer 2), framing |

---

## 🧭 Why was this introduced?

Data doesn't travel through a perfect, silent wire. Real transmission media — copper, fiber, radio — pick up electrical noise, crosstalk, signal attenuation, and interference. A bit that left the sender as a `1` can arrive as a `0`. If nobody checks, corrupted data gets accepted as if it were real: a bank balance changes, a config file breaks, a packet routes to the wrong place.

Error detection exists so the receiver can answer one question before trusting anything: **"Did this data arrive exactly as it was sent?"** If the answer is no, the frame is dropped (and, depending on the protocol, retransmitted). This is a foundational safety net that sits under almost every network you'll ever touch.

> 🔑 **Key idea:** Detection ≠ correction. Most link-layer schemes (including CRC) only *detect* that something is wrong. Recovering the correct data is a separate job handled by retransmission or by error-*correcting* codes.

---

## 📖 What is it?

**Error detection** is a set of techniques that let a receiver decide whether the bits it received match the bits that were sent, without having the original to compare against. The trick in every scheme is the same: the sender computes some extra "redundant" bits from the data and sends them alongside it. The receiver recomputes those bits from the data it actually got and checks whether they agree.

The three techniques you must know, from weakest to strongest:

- **Parity bit** — a single extra bit that makes the total number of `1`s even (even parity) or odd (odd parity). Cheapest possible check.
- **Checksum** — the data is treated as a series of numbers, added up, and a summary value is sent along. Used by IP, TCP, and UDP headers.
- **CRC (Cyclic Redundancy Check)** — a robust error-detection technique based on **binary division**. The sender computes a remainder, appends it to the data, and the receiver repeats the same division to detect any discrepancy. If the receiver's calculated value matches (remainder is zero), the data is deemed error-free. This is the strongest of the three and the one used in Ethernet, Wi-Fi, and many storage systems.

### What are the types of errors?

Before you can detect an error, it helps to know the two shapes an error takes:

- **Single-Bit Error:** Only **one** bit in the data has changed (e.g., `0` flips to `1`). Rare on typical serial links because they'd need a very short noise burst hitting exactly one bit.
- **Burst Error:** **Two or more consecutive bits** in the data have changed. Far more common in the real world, because real noise (a spike of interference, a scratch on a disk) tends to corrupt a run of adjacent bits, not a single lonely one.

> 📝 **Note:** "Burst error" is defined by the *span* from the first flipped bit to the last flipped bit. Not every bit in between has to be wrong — the error is still called a burst of that length. CRC is specifically strong at catching bursts.

---

## ⭐ Why is it important?

- **Data integrity is non-negotiable.** A network that silently delivers corrupted data is worse than useless — it's dangerous. Error detection is the mechanism that keeps "the data you got is the data I sent" honest.
- **It's everywhere.** Every Ethernet frame carries a CRC (the FCS — Frame Check Sequence). Every Wi-Fi frame does too. So do TCP/IP/UDP (via checksums), USB, SATA, ZIP files, and countless storage systems.
- **It's a common exam and interview topic.** Security+, Network+, and CCNA all expect you to explain error types, know that Ethernet uses a CRC/FCS, and understand the difference between detection and correction.
- **Security relevance.** Error detection guards against *accidental* corruption, not malicious tampering — and knowing that boundary is itself an important security lesson (covered below).

---

## ⚙️ How does it work?

The whole family of techniques follows one shared pattern. CRC is the concrete, powerful version of it.

1. **Sender computes redundancy.** From the data bits, the sender calculates some extra bits — a parity bit, a checksum, or (for CRC) a remainder from binary division.
2. **Sender appends and transmits.** The redundant bits ride along with the data as one combined message.
3. **Receiver recomputes.** The receiver runs the *same* calculation on the data it received.
4. **Receiver compares.** If the recomputed value matches what's expected, the data is accepted. If not, the receiver knows corruption happened and drops the frame.

For CRC specifically, the "calculation" is **binary division by a fixed divisor** (called the *generator polynomial*). Here's the elegant part: the sender crafts the appended bits so that the *combined* message is exactly divisible by the divisor. So the receiver just divides the whole thing again — **a remainder of zero means "no error detected."** Any non-zero remainder means the bits changed in transit.

> 🔑 **Key idea:** CRC isn't ordinary decimal division. It uses **modulo-2 arithmetic**, where addition and subtraction are both just XOR (exclusive OR), with no carries or borrows. That's why it's cheap to build in hardware — it's a shift register and some XOR gates.

---

## 🔬 Internal Working

Let's open up CRC, because that's the topic's centerpiece.

**The pieces:**
- **Data (M):** the message bits you want to protect.
- **Generator / divisor (G):** an agreed-upon bit pattern of length `n+1`. Both sender and receiver use the *same* one. It's chosen mathematically to catch as many error patterns as possible.
- **CRC / FCS:** the `n`-bit remainder that gets appended.

**Modulo-2 division** works exactly like the long division you learned in school, but every subtraction step is replaced by **XOR**:
- `0 XOR 0 = 0`
- `1 XOR 1 = 0`
- `0 XOR 1 = 1`
- `1 XOR 0 = 1`

No carries, no borrows. At each step you XOR the divisor against the current bits and bring down the next bit, just like normal long division.

**At the sender:**
1. Take the data `M` and append `n` zero bits (where `n` = length of the divisor minus 1). Call this the *augmented* message.
2. Divide the augmented message by the divisor `G` using modulo-2 (XOR) division.
3. The **remainder** is the CRC. It's exactly `n` bits long.
4. Replace those appended zeros with the CRC. Now the transmitted frame = original data + CRC.

**At the receiver:**
1. Take the whole received frame (data + CRC) and divide it by the *same* divisor `G`.
2. **Remainder = 0 → no error detected**, accept the frame.
3. **Remainder ≠ 0 → error detected**, discard the frame.

Why does zero mean "clean"? Because the sender deliberately built the frame to be perfectly divisible by `G`. If even one bit flipped in transit, the frame is (almost always) no longer divisible, and the leftover remainder gives it away.

> 💡 **Tip:** In real hardware and standards, CRC is described by a **generator polynomial**. The bit pattern `1011` corresponds to the polynomial `x³ + x + 1`. Ethernet uses **CRC-32**, a 32-bit CRC whose 32-bit result is stored in the frame's **FCS (Frame Check Sequence)** field.

### A clear worked example

Let's make CRC concrete with small numbers.

- **Data (M):** `1101011011`
- **Divisor (G):** `10011` (5 bits, so `n = 4` → we append 4 zeros)

**Step 1 — Augment.** Append 4 zeros to the data:
`11010110110000`

**Step 2 — Divide by `10011` using XOR** (modulo-2 long division). You XOR the divisor into the message wherever the leading bit is `1`, bring down the next bit, and repeat until you run out of bits. Working it through gives a 4-bit **remainder of `1110`** (this is the classic textbook example).

**Step 3 — Build the frame.** Replace the 4 appended zeros with the remainder:
`11010110111110` ← this is what actually gets transmitted.

**Step 4 — Receiver checks.** The receiver divides `11010110111110` by `10011`. If nothing was corrupted, the remainder comes out **`0000`** → frame accepted. If any bit flipped along the way, the division would (almost certainly) leave a non-zero remainder → frame rejected.

> 📝 **Note:** The exact remainder depends on the specific data and divisor. The point isn't to memorize `1110` — it's to see the *shape*: append zeros, divide with XOR, send the remainder, and let the receiver re-divide to a zero remainder.

---

## 🧩 Components

| Component | Role |
|-----------|------|
| **Data bits (M)** | The actual message being protected. |
| **Generator polynomial / divisor (G)** | The agreed bit pattern both sides divide by. Its quality determines how many errors get caught. |
| **Augmented message** | Data with `n` zeros appended, ready for division. |
| **Remainder (CRC / FCS)** | The `n`-bit result of the division; appended to the data and transmitted. |
| **Modulo-2 (XOR) logic** | The arithmetic engine — carry-free, borrow-free, hardware-friendly. |
| **Comparator at receiver** | Checks whether the recomputed remainder is zero. |

---

## 🏢 Real-World Example

You send a file over Wi-Fi in a coffee shop. A microwave two tables away spits out interference right as one of your frames flies through the air, flipping three adjacent bits — a **burst error**.

- Your laptop had already computed a **CRC** over that frame and stuffed it into the frame's **FCS** field before sending.
- The access point receives the noisy frame and runs the *same* CRC division.
- The remainder comes out **non-zero** → the AP knows the frame is corrupt and **silently drops it**.
- No corrupted data reaches the application. Higher layers (like TCP) notice the missing data and **retransmit**.

You never see the error. You just see the file arrive correctly, maybe a hair slower. That invisible drop-and-retransmit dance is CRC doing its job millions of times a second across the Internet.

---

## 🪜 Step-by-Step Workflow

1. **Sender** has data `M` and the agreed divisor `G`.
2. Append `n` zero bits to `M` (n = length of `G` − 1).
3. Perform modulo-2 (XOR) division of the augmented message by `G`.
4. Take the `n`-bit **remainder** — that's the CRC.
5. Replace the appended zeros with the CRC → transmit **data + CRC**.
6. Frame travels across the medium; noise may or may not flip bits.
7. **Receiver** takes the full received frame and divides by the same `G`.
8. **Remainder = 0** → accept the frame and pass it up.
9. **Remainder ≠ 0** → discard the frame; let higher layers retransmit.

---

## 📊 Diagram

```mermaid
flowchart TD
    A["Data M: 1101011011"] --> B["Append n zeros<br/>(n = len(G) - 1)"]
    B --> C["Modulo-2 divide<br/>by divisor G: 10011"]
    C --> D["Remainder = CRC (n bits)"]
    D --> E["Transmit: Data + CRC"]
    E --> F["Noisy medium 📡"]
    F --> G["Receiver divides<br/>whole frame by same G"]
    G --> H{"Remainder<br/>== 0 ?"}
    H -->|Yes| I["✅ No error detected — accept"]
    H -->|No| J["❌ Error detected — discard frame"]
```

```mermaid
sequenceDiagram
    participant S as Sender
    participant M as Medium (noise)
    participant R as Receiver
    S->>S: Compute CRC via modulo-2 division
    S->>M: Send Data + CRC (FCS)
    M->>R: Deliver frame (maybe corrupted)
    R->>R: Re-divide by same divisor G
    alt Remainder = 0
        R->>R: Accept frame ✅
    else Remainder ≠ 0
        R->>R: Drop frame ❌ (higher layer retransmits)
    end
```

---

## 🔀 Comparison table(s)

**The three detection schemes, in practice:**

| | Parity bit | Checksum | CRC |
|---|-----------|----------|-----|
| **How it works** | One bit makes the `1`-count even/odd | Add data words together, send the sum | Modulo-2 binary division; send the remainder |
| **Overhead** | 1 bit | Small (e.g. 16 bits in TCP/IP) | Small (e.g. 32 bits in Ethernet) |
| **Catches single-bit errors** | Yes | Yes | Yes |
| **Catches burst errors** | Poorly — misses even-numbered flips | Moderately | **Excellent** — this is CRC's strength |
| **Cost to compute** | Trivial | Cheap (software addition) | Cheap in hardware (XOR + shift) |
| **Typical use** | Memory, simple links | IP / TCP / UDP headers | Ethernet (FCS), Wi-Fi, USB, storage, ZIP |

**Single-bit vs burst error:**

| | Single-Bit Error | Burst Error |
|---|------------------|-------------|
| **Definition** | Exactly one bit flipped | Two or more consecutive bits flipped |
| **How common** | Rare on serial links | Common (noise spikes, media damage) |
| **Easy to catch with parity?** | Yes | Not reliably |
| **CRC handles it?** | Yes | Yes — CRC is designed for this |

> ⚠️ **Warning:** A simple parity bit **fails to detect an even number of bit flips**. If two bits flip, the parity still "looks" correct. That's a big reason CRC exists.

---

## 🛡️ Security Perspective

Here's the crucial distinction every security pro must internalize:

- **CRC detects accidental corruption, NOT malicious tampering.** It is *not* a cryptographic function. An attacker who changes your data can simply recompute a valid CRC for their altered data and reattach it — the receiver's check passes happily. CRC has no secret key, so it offers zero protection against a deliberate adversary.
- **For integrity against attackers, you need a cryptographic MAC/HMAC or a digital signature** — mechanisms that require a secret key or private key the attacker doesn't have. TLS, IPsec, and SSH all use these on top of the network's own CRCs.
- **Don't confuse CRC with a cryptographic hash** (like SHA-256) either. CRC is fast and collision-friendly by design; it's built for noise, not for security.
- **Attack angle to know:** protocols that relied on CRC/checksums for "integrity" (e.g., WEP's use of CRC-32) were broken precisely because an attacker could forge a valid checksum. That's a textbook example of using the wrong tool for integrity.

> 🎯 **Exam:** If a question asks how to protect data *integrity against an attacker*, the answer is a keyed mechanism (HMAC / digital signature), **not** CRC or a checksum.

---

## ✅ Advantages

- **Very strong at catching burst errors** — its headline strength, ideal for real-world noise.
- **Cheap and fast in hardware** — just XOR gates and a shift register; runs at line speed.
- **Low overhead** — a fixed small number of check bits (e.g., 32 for CRC-32) regardless of message size.
- **Standardized and battle-tested** — CRC-32, CRC-16, CRC-CCITT are used across networking and storage.
- **Deterministic** — same data + same divisor always yields the same CRC.

## ⚠️ Limitations

- **Detection only, not correction.** It tells you something's wrong; it doesn't fix it. Recovery needs retransmission or an error-correcting code.
- **Not foolproof.** Some rare error patterns produce a remainder of zero and slip through undetected — no detection scheme catches 100% of errors.
- **No security value.** As above, it does nothing against intentional tampering.
- **Both sides must agree on the divisor** in advance.

---

## 🧠 Common Misconceptions

- **"CRC fixes errors."** No — CRC only *detects* them. Fixing is a separate job (retransmission or a correcting code like Hamming).
- **"CRC is like an encryption/hash for security."** No — it's not cryptographic and can be forged trivially by an attacker.
- **"A parity bit is good enough."** Parity misses any even number of flipped bits, so it's weak against bursts. CRC is far stronger.
- **"A burst error means every bit in the range is wrong."** No — a burst is defined by the span from the first to the last flipped bit; some bits in between may be fine.
- **"If the CRC checks out, the data is definitely perfect."** Almost certainly, but not guaranteed — rare undetectable patterns exist.

---

## 💬 Interview Questions

**Beginner**
- *What's the difference between a single-bit error and a burst error?* → Single-bit = one bit changed; burst = two or more *consecutive* bits changed.
- *Name three error-detection methods.* → Parity bit, checksum, CRC.
- *What does the receiver do if the CRC check fails?* → Discards the frame; higher layers may retransmit.

**Intermediate**
- *Why is CRC better than a parity bit?* → Parity misses even-numbered bit flips and is poor at bursts; CRC uses polynomial (binary) division and reliably catches burst errors.
- *What arithmetic does CRC use, and why?* → Modulo-2 (XOR) — no carries/borrows, which makes it trivial and fast to implement in hardware.
- *Where does Ethernet store its CRC?* → In the frame's **FCS (Frame Check Sequence)** field; Ethernet uses CRC-32.

**Scenario**
- *A file transfer over Wi-Fi occasionally corrupts frames due to interference. Which error type is most likely, and how does the network handle it?* → Most likely **burst errors** from noise spikes. The CRC/FCS on each frame detects them, the corrupt frames are dropped, and a higher-layer protocol (like TCP) retransmits — the user sees correct data, maybe slightly slower.
- *Your team wants to "use CRC to make sure attackers can't modify our data." What's wrong with that plan?* → CRC isn't cryptographic; an attacker can recompute a valid CRC for altered data. Use an HMAC or digital signature for integrity against adversaries.

---

## 🎓 Certification Notes

- **Security+:** Understand integrity concepts — know that CRC/checksums detect accidental change but **hashing/HMAC** protects integrity against tampering. Don't mix them up.
- **Network+:** Know error types (single-bit vs burst), that the **Data Link layer (Layer 2)** handles frame error checking, and that Ethernet frames end with an **FCS/CRC**.
- **CCNA:** Recognize the **FCS** field in the Ethernet frame format and understand that switches/NICs drop frames failing the CRC. Be comfortable saying CRC uses polynomial/binary division.

---

## 🧩 Memory Trick

**"CRC = Check by Remainder Calculation."**
- Sender appends zeros, divides, sends the **remainder**.
- Receiver re-divides → **Remainder Zero = Relax** (clean); **Remainder Nonzero = No good** (drop it).
- And remember the security caveat: **"CRC catches noise, not enemies."**

For error types: **S**ingle = **S**olo bit; **B**urst = **B**unch of consecutive bits.

---

## 📌 Summary

- **Error detection** lets a receiver tell whether bits changed in transit, using redundant bits the sender computes.
- **Two error types:** single-bit (one bit flipped) and burst (two or more consecutive bits flipped — the common case).
- **Three schemes, weak → strong:** parity bit, checksum, **CRC**.
- **CRC** = Cyclic Redundancy Check, based on **modulo-2 (XOR) binary division**. Sender appends a remainder; receiver re-divides; **remainder 0 = no error detected**.
- CRC is **excellent at burst errors**, cheap in hardware, and used in **Ethernet (FCS/CRC-32)**, Wi-Fi, USB, and storage.
- **Detection, not correction** — and **not security**. Use HMAC/signatures against attackers.

---

## 🗺️ Learning Path

```mermaid
flowchart LR
    A["Binary & bits"] --> B["OSI Layer 2 / Framing"]
    B --> C["Error Detection & CRC (this topic)"]
    C --> D["Error Correction (Hamming, FEC)"]
    C --> E["Flow & Error Control (ARQ, retransmission)"]
    C --> F["Ethernet & Wi-Fi frame formats"]
    D --> G["Reliable transport (TCP)"]
```

---

## 📺 Video References & Resources

### Best Hindi Video
- **Title:** Lec-30: Cyclic Redundancy Check (CRC) for Error Detection and Correction | Computer Networks
- **Channel:** Gate Smashers
- **Link:** https://www.youtube.com/watch?v=5Q-Yv6_0Qcw
- **Approx duration:** ~15 min
- **Why recommended:** Gate Smashers explains CRC with a fully worked binary-division example in clear Hindi, ideal for GATE/university and beginner self-study.

### Best English Video
- **Title:** Cyclic Redundancy Check (CRC) — Part 1
- **Channel:** Neso Academy
- **Link:** https://www.youtube.com/watch?v=A9g6rTMblz4
- **Approx duration:** ~12 min
- **Why recommended:** A methodical, step-by-step walk through the sender-side CRC calculation with a solved example — great for actually understanding the modulo-2 division. Pair it with the follow-up solved problem: https://www.youtube.com/watch?v=tEkePtlujSA
- **Bonus (conceptual):** *Cyclic Redundancy Check (CRC)* — **Computerphile** (with Matt Godbolt): https://www.youtube.com/watch?v=_x0vbnUKYSU — a friendly intuition-first take on why CRCs work and where they're used.

### Official Documentation & Deeper Reading
- **Wikipedia — Cyclic redundancy check:** https://en.wikipedia.org/wiki/Cyclic_redundancy_check (solid on generator polynomials and standard CRC variants like CRC-32).
- **GeeksforGeeks — Modulo-2 Binary Division / CRC:** https://www.geeksforgeeks.org/dsa/modulo-2-binary-division/ (clean worked examples).
- **Hands-on idea (Wireshark):** Capture Ethernet traffic and inspect a frame's **Frame Check Sequence (FCS)** field. Enable FCS validation in Wireshark's Ethernet preferences to see real CRC checks pass/fail on live frames.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What does CRC stand for?

- A. Cyclic Redundancy Check
- B. Cyclic Recovery Code
- C. Checksum Remainder Calculation
- D. Corrected Redundant Content

<details><summary>Answer</summary>

**A.** CRC = Cyclic Redundancy Check, an error-detection technique based on binary division.

</details>

**Q2.** What is a single-bit error?

- A. Two or more consecutive bits flipped
- B. Exactly one bit in the data has changed
- C. An entire frame lost
- D. A parity bit that failed

<details><summary>Answer</summary>

**B.** A single-bit error is exactly one flipped bit; a burst error is two or more consecutive bits.

</details>

**Q3.** Which three error-detection methods are listed from weakest to strongest?

- A. Checksum, parity, CRC
- B. Parity bit, checksum, CRC
- C. CRC, checksum, parity
- D. Parity, CRC, checksum

<details><summary>Answer</summary>

**B.** Weakest to strongest: parity bit, checksum, CRC.

</details>

**Q4.** In an Ethernet frame, where is the CRC stored?

- A. In the preamble
- B. In the FCS (Frame Check Sequence) field
- C. In the source MAC field
- D. In the TTL field

<details><summary>Answer</summary>

**B.** Ethernet stores its CRC-32 result in the FCS (Frame Check Sequence) field.

</details>

**Q5.** At the receiver, a CRC remainder of zero means what?

- A. The frame is corrupt and must be dropped
- B. No error was detected — accept the frame
- C. The divisor was wrong
- D. Retransmission is required

<details><summary>Answer</summary>

**B.** A remainder of zero means no error detected, so the frame is accepted; a non-zero remainder means it's discarded.

</details>

### 🟡 Medium

**Q6.** What arithmetic does CRC use, and why?

- A. Decimal division, for accuracy
- B. Modulo-2 (XOR), because it has no carries/borrows and is cheap in hardware
- C. Floating-point math, for precision
- D. Two's-complement addition, for speed

<details><summary>Answer</summary>

**B.** CRC uses modulo-2 (XOR) arithmetic — no carries or borrows — so it maps to simple shift registers and XOR gates in hardware.

</details>

**Q7.** Why is a simple parity bit weak against burst errors?

- A. It requires too many extra bits
- B. It fails to detect an even number of bit flips
- C. It only works on fiber links
- D. It cannot be computed in software

<details><summary>Answer</summary>

**B.** If an even number of bits flip, the parity still looks correct, so parity misses those errors — a key reason CRC exists.

</details>

**Q8.** How does the sender ensure the receiver's division yields a zero remainder on clean data?

- A. By encrypting the data first
- B. By appending the computed remainder so the combined frame is exactly divisible by the divisor
- C. By sending the divisor along with the data
- D. By padding the data to a fixed length

<details><summary>Answer</summary>

**B.** The sender appends the remainder (CRC) so that data + CRC is perfectly divisible by G; the receiver re-dividing gets remainder 0 if nothing changed.

</details>

**Q9.** How many zero bits does the sender append to the data before dividing?

- A. Exactly 32 bits
- B. n bits, where n = length of the divisor minus 1
- C. The same number of bits as the data
- D. One bit

<details><summary>Answer</summary>

**B.** The sender appends n zeros, where n = (length of the generator/divisor) − 1; the remainder is then n bits long.

</details>

**Q10.** Which statement about a burst error is correct?

- A. Every bit within the span must be flipped
- B. It is defined by the span from the first flipped bit to the last flipped bit; some in between may be fine
- C. It always involves exactly two bits
- D. Parity reliably catches all burst errors

<details><summary>Answer</summary>

**B.** A burst error is measured by the span from first to last flipped bit; intermediate bits need not all be wrong.

</details>

### 🔴 Difficult

**Q11.** A team wants to "use CRC so attackers can't modify our data." What's wrong with that plan?

- A. Nothing — CRC is cryptographically secure
- B. CRC isn't cryptographic; an attacker can recompute a valid CRC for altered data — use an HMAC or digital signature
- C. CRC is too slow for real-time use
- D. CRC only works on Ethernet, not the internet

<details><summary>Answer</summary>

**B.** CRC has no secret key, so an attacker forges a valid CRC for tampered data; integrity against adversaries needs a keyed HMAC or a digital signature.

</details>

**Q12.** A Wi-Fi frame gets three adjacent bits flipped by microwave interference. What happens?

- A. The frame is silently accepted with wrong data
- B. The receiver's CRC yields a non-zero remainder, drops the frame, and higher layers (TCP) retransmit
- C. The frame is corrected in place by the CRC
- D. The sender is notified by ICMP

<details><summary>Answer</summary>

**B.** That burst error makes the CRC non-zero, so the receiver drops the frame and a higher-layer protocol like TCP retransmits — the user just sees a slight slowdown.

</details>

**Q13.** Given data `M` and divisor `G = 10011` (5 bits), how long is the appended CRC and what is transmitted?

- A. 5-bit CRC; transmit CRC only
- B. 4-bit CRC; transmit the original data with the appended zeros replaced by the remainder
- C. 8-bit CRC; transmit data plus divisor
- D. 1-bit CRC; transmit data plus parity

<details><summary>Answer</summary>

**B.** With a 5-bit divisor, n = 4, so the CRC is 4 bits; the transmitted frame is the data with the 4 appended zeros replaced by that 4-bit remainder.

</details>

**Q14.** WEP relied on CRC-32 for integrity and was broken. What lesson does this illustrate?

- A. CRC-32 is too short; use CRC-64
- B. Using a non-cryptographic checksum for integrity lets an attacker forge a valid value — the wrong tool for the job
- C. WEP should have used parity instead
- D. CRC works only on wired networks

<details><summary>Answer</summary>

**B.** WEP's CRC-32 offered no protection against a deliberate adversary who could recompute the checksum — a textbook case of using a noise-detection tool for security.

</details>

**Q15.** If a CRC check passes, is the received data guaranteed to be perfect?

- A. Yes, always — CRC catches 100% of errors
- B. Almost certainly, but not guaranteed — rare error patterns produce a zero remainder and slip through
- C. No, CRC only checks the header
- D. Only if parity is also used

<details><summary>Answer</summary>

**B.** No detection scheme is foolproof; some rare error patterns leave a zero remainder and pass undetected, though this is very unlikely.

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
