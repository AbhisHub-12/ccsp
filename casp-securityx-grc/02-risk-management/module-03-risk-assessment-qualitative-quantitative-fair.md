# Risk Assessment — Qualitative, Quantitative & FAIR 📊

> **What you'll learn:** How to size up risk with words, with money math (SLE, ALE, ARO), and with the FAIR model — and how to know which method to reach for.
> **Prerequisites:** Risk Management Fundamentals.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Governance, Risk & Compliance (CAS-005 Domain 1.0) | 1.2 | Module 03 — Risk Assessment: Qualitative, Quantitative & FAIR | Capstone |

---

> 📺 **Watch — top video on this topic:** [![YouTube](https://img.shields.io/badge/▶_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=Sb8GVD-QDM8) [CertMike Explains Quantitative Risk Assessment](https://www.youtube.com/watch?v=Sb8GVD-QDM8)

---

> 🔗 Related Security+ intro: [Risk Management Process](../../security-plus-sy0-701/05-security-program-management-oversight/module-02-risk-management.md)

## 1. In Plain English 🗣️

Imagine you own a small coffee shop. You know *bad things could happen* — a pipe could burst, a laptop could get stolen, ransomware could lock your point-of-sale system. **Risk assessment** is simply the disciplined act of asking two questions about each of those bad things:

1. **How likely is it to happen?** (frequency / probability)
2. **How much would it hurt if it did?** (impact / loss)

Multiply "how likely" by "how much it hurts" and you get **risk** — a rough measure of how worried you should be, and how much money it's worth spending to prevent it.

There are three broad ways to answer those two questions:

- **Qualitative** — use *words and colors*. "Likelihood is High, impact is Medium, so this is an Orange risk." Fast, cheap, subjective.
- **Quantitative** — use *dollars and probabilities*. "This risk costs us \$12,000 per year on average." Slower, needs data, but speaks the language of executives and budgets.
- **FAIR** — a rigorous, standardized *quantitative* framework that breaks risk into a tree of measurable factors so your dollar figure isn't just a guess dressed up as a number.

That's the whole module in a paragraph. The rest teaches you the vocabulary and the arithmetic so you can do each one for real.

## 2. Core Concepts 📚

### Threat, Vulnerability, Asset, and Risk

Before we measure anything, four terms must be crisp:

- **Asset** — anything of value you're protecting (a server, a database of customer records, a laptop, a reputation).
- **Threat** — a potential cause of harm (a hacker, a flood, a careless employee, ransomware).
- **Vulnerability** — a weakness a threat can exploit (an unpatched system, no backups, a propped-open door).
- **Risk** — the *combination*: the chance a threat exploits a vulnerability against an asset, and the resulting loss. Risk only exists when threat, vulnerability, and asset value all meet.

> 💡 **Mnemonic:** Risk ≈ Likelihood × Impact. Every method in this module is just a different way of measuring those two factors.

### Qualitative Analysis — likelihood and impact scales

**Qualitative analysis** rates risk using *descriptive categories* instead of numbers. You define two scales:

- **Likelihood scale** — e.g., Rare / Unlikely / Possible / Likely / Almost Certain.
- **Impact scale** — e.g., Negligible / Minor / Moderate / Major / Severe.

You then plot each risk on a **risk matrix** (also called a **heat map**): a grid with likelihood on one axis and impact on the other. Each cell is colored green (low), yellow (medium), orange (high), or red (critical). This gives everyone an instant visual sense of what to worry about first.

| Likelihood ↓ / Impact → | Negligible | Minor | Moderate | Major | Severe |
|---|---|---|---|---|---|
| **Almost Certain** | 🟡 | 🟠 | 🔴 | 🔴 | 🔴 |
| **Likely** | 🟡 | 🟡 | 🟠 | 🔴 | 🔴 |
| **Possible** | 🟢 | 🟡 | 🟠 | 🟠 | 🔴 |
| **Unlikely** | 🟢 | 🟢 | 🟡 | 🟠 | 🟠 |
| **Rare** | 🟢 | 🟢 | 🟢 | 🟡 | 🟠 |

Strengths: fast, cheap, no hard data needed, easy to communicate. Weakness: it's **subjective** — my "Likely" may be your "Possible," and you can't add colors together or feed them into a budget.

### Semi-Quantitative Scoring

**Semi-quantitative** analysis is the bridge between words and dollars. You assign *numbers to the categories* — say, Likelihood 1–5 and Impact 1–5 — and multiply them to get a **risk score** (1–25). A risk scored 5 × 4 = 20 clearly outranks one scored 2 × 2 = 4.

The numbers *look* precise but are still ordinal (rankings, not true measurements). A score of 20 is not literally "five times worse" than 4. Semi-quantitative scoring is great for prioritizing a long list of risks without gathering financial data.

### Quantitative Analysis — the money math

**Quantitative analysis** expresses risk in *real currency and real probabilities*. Five terms drive the whole calculation. Learn these cold — they are the heart of Objective 1.2.

- **Asset Value (AV)** — the total dollar worth of the asset. A laptop worth \$2,000; a customer database worth \$500,000.
- **Exposure Factor (EF)** — the *percentage* of the asset's value that would be lost in a **single** incident, expressed as a decimal. If a fire destroys half a building, EF = 0.50 (50%). If theft takes the whole laptop, EF = 1.0 (100%).
- **Single Loss Expectancy (SLE)** — the dollar loss from **one** occurrence of the risk.

> **SLE = AV × EF**

- **Annualized Rate of Occurrence (ARO)** — how many times per **year** you expect the event to happen. Once every two years = 0.5. Three times a year = 3. Once every ten years = 0.1.
- **Annualized Loss Expectancy (ALE)** — the expected dollar loss **per year** from this risk.

> **ALE = SLE × ARO**
>
> …which expands to **ALE = AV × EF × ARO**.

The ALE is the payoff figure: it tells you, in plain money, what a risk costs you every year on average. That number is what you compare against the cost of a control.

### Cost-Benefit Analysis of Controls

A **control** (safeguard) is anything you put in place to reduce risk — a firewall, backups, encryption, a locked cabinet. Controls cost money, so you must prove they're worth it. The test:

> **Annual benefit of a control = ALE(before) − ALE(after)**
> **Worth it if:** ALE(before) − ALE(after) > annual cost of the control.

Or as a single value figure:

> **Net benefit = ALE(before) − ALE(after) − Annual Cost of Control**

If the net benefit is positive, the control pays for itself. If negative, you're spending more on the safeguard than the risk was costing you — a classic mistake.

### The FAIR Model

**FAIR — Factor Analysis of Information Risk** — is an international standard (maintained by The Open Group) for doing quantitative risk analysis *rigorously*. Its core insight: don't guess a single ALE number — decompose risk into measurable sub-factors, estimate each as a **range** (min / most-likely / max), and let the math combine them.

FAIR defines **Risk = Loss Event Frequency × Loss Magnitude**.

- **Loss Event Frequency (LEF)** — how often a loss event happens in a year. It decomposes into:
  - **Threat Event Frequency (TEF)** — how often a threat *attempts* to act against the asset.
  - **Vulnerability** — the probability that a given attempt *succeeds*. (In turn: Threat Capability vs. Resistance Strength.)
  - So **LEF = TEF × Vulnerability**.
- **Loss Magnitude (LM)** — the total dollar loss when an event occurs. It decomposes into:
  - **Primary Loss** — direct, immediate costs (incident response, replacement, downtime).
  - **Secondary Loss** — fallout costs (fines, legal, reputation, lost customers), which have their own frequency and magnitude.

Because inputs are ranges, FAIR is typically run through **Monte Carlo simulation** (next section) to produce a *distribution* of possible annual losses rather than one brittle number.

> 📖 **Term box — FAIR factor tree.** Risk → { Loss Event Frequency → (Threat Event Frequency, Vulnerability) } × { Loss Magnitude → (Primary Loss, Secondary Loss) }. Estimate the leaves, roll up the branches.

### A Note on Monte Carlo Simulation

**Monte Carlo simulation** runs a model thousands of times, each time drawing random values from your input ranges (e.g., "loss is between \$50k and \$400k, most likely \$120k"). The result is a *probability distribution*: "there's a 90% chance annual loss is under \$300k, a 10% chance it exceeds \$450k." This honestly represents uncertainty instead of pretending you know the exact number — which is why FAIR tools rely on it.

### When to Use Qualitative vs. Quantitative

| Use **Qualitative** when… | Use **Quantitative / FAIR** when… |
|---|---|
| You need a fast, cheap first pass | You need to justify a budget in dollars |
| You lack reliable financial/frequency data | You have (or can estimate) loss and frequency data |
| Screening a large list to find the "reds" | Comparing specific controls by ROI |
| Communicating to a mixed audience quickly | Reporting to a board/CFO who thinks in money |

In practice mature programs do **both**: qualitative to triage, quantitative/FAIR to deep-dive the top risks.

## 3. How It Works (Step by Step) ⚙️

Let's assess one risk end to end: **theft of an unencrypted company laptop**.

1. **Identify the asset and its value (AV).** The laptop hardware plus the sensitive data and productivity it represents: **AV = \$5,000**.
2. **Estimate the Exposure Factor (EF).** A stolen unencrypted laptop is a total loss of that asset instance: **EF = 1.0 (100%)**.
3. **Compute Single Loss Expectancy.** SLE = AV × EF = \$5,000 × 1.0 = **\$5,000**.
4. **Estimate Annualized Rate of Occurrence (ARO).** History shows the company loses about **3 laptops per year**: **ARO = 3**.
5. **Compute Annualized Loss Expectancy.** ALE = SLE × ARO = \$5,000 × 3 = **\$15,000/year**. This is ALE(before).
6. **Propose a control.** Full-disk encryption + a tracking/remote-wipe service. It doesn't stop theft, but it slashes the *loss* per stolen laptop because the data is protected — new EF drops to **0.2** (you still lose \$1,000 of hardware/productivity, but not the data).
7. **Compute ALE after the control.** New SLE = \$5,000 × 0.2 = \$1,000. New ALE = \$1,000 × 3 = **\$3,000/year**. This is ALE(after).
8. **Cost-benefit test.** The control costs **\$4,000/year** (licenses + service).
   - Annual benefit = ALE(before) − ALE(after) = \$15,000 − \$3,000 = **\$12,000 saved**.
   - Net benefit = \$12,000 − \$4,000 = **+\$8,000/year**.
9. **Decide.** Net benefit is positive → **implement the control** (a form of risk *mitigation/reduction*).

```mermaid
flowchart TD
    A[Identify Asset<br/>AV = $5,000] --> B[Estimate Exposure Factor<br/>EF = 1.0]
    B --> C["SLE = AV × EF = $5,000"]
    C --> D[Estimate ARO = 3 per year]
    D --> E["ALE before = SLE × ARO = $15,000/yr"]
    E --> F[Apply Control: encryption + remote wipe]
    F --> G["New EF = 0.2, new SLE = $1,000, ALE after = $3,000/yr"]
    G --> H{"Benefit $12,000 greater than Cost $4,000?"}
    H -- Yes --> I[Mitigate: implement control]
    H -- No --> J[Accept / re-evaluate risk]
```

## 4. Real-World Examples 🌍

**Ransomware against a mid-size retailer's order-management system.**

Step 1 — Asset value. The order-management platform (servers, data, and the revenue it enables) is valued at **AV = \$800,000**.

Step 2 — Exposure factor. A successful ransomware hit causes encrypted data, downtime, recovery labor, and lost sales — analysts estimate a **60% loss** of the asset's value per event: **EF = 0.6**.

Step 3 — SLE. SLE = AV × EF = \$800,000 × 0.6 = **\$480,000**.

Step 4 — ARO. Given the industry and current controls, the team expects a successful ransomware event about **once every four years**: **ARO = 0.25**.

Step 5 — ALE(before). ALE = SLE × ARO = \$480,000 × 0.25 = **\$120,000/year**.

Step 6 — Control. Deploy immutable, tested backups + EDR (endpoint detection and response) + email filtering. This mainly reduces *impact* (fast restore, less data lost) and *frequency*. New estimates: **EF drops to 0.15** and **ARO drops to 0.1** (once per decade).

Step 7 — ALE(after). New SLE = \$800,000 × 0.15 = \$120,000. New ALE = \$120,000 × 0.1 = **\$12,000/year**.

Step 8 — Cost-benefit. The control program costs **\$60,000/year**.
- Annual benefit = \$120,000 − \$12,000 = **\$108,000**.
- Net benefit = \$108,000 − \$60,000 = **+\$48,000/year**.

**Verdict:** the safeguard returns \$48,000 of net value annually → strongly justified. Notice how ransomware controls attack *both* EF (backups limit damage) and ARO (EDR/filtering block attempts) — the two levers you can always pull.

## 5. Tools of the Trade 🧰

### Risk matrix / heat-map template (qualitative)

**What it does:** a reusable grid to place risks by likelihood × impact so stakeholders instantly see priorities.

*Usage snippet — a 5×5 scoring key you can drop into a spreadsheet:*
```text
Likelihood: 1 Rare · 2 Unlikely · 3 Possible · 4 Likely · 5 Almost Certain
Impact:     1 Negligible · 2 Minor · 3 Moderate · 4 Major · 5 Severe
Score = Likelihood × Impact  (1–25)
Bands:  1–4 Low(green) · 5–9 Medium(yellow) · 10–15 High(orange) · 16–25 Critical(red)
```

### Quantitative ALE calculator (spreadsheet)

**What it does:** turns AV/EF/ARO inputs into SLE and ALE automatically, and computes control ROI.

*Usage snippet — spreadsheet formulas (row 2 holds inputs):*
```text
A2 = Asset Value (AV)          e.g. 5000
B2 = Exposure Factor (EF)      e.g. 1.0
C2 = ARO                       e.g. 3
D2 = SLE   -> =A2*B2
E2 = ALE   -> =D2*C2
F2 = ALE_after (new EF/ARO)    -> =A2*B2_new*C2_new
G2 = Net benefit               -> =(E2 - F2) - AnnualControlCost
```

### FAIR tooling — FAIR-U and RiskLens-style platforms

**What it does:** implements the FAIR factor tree, lets you enter min/most-likely/max ranges for each factor, and runs **Monte Carlo** to output a loss-exceedance curve in dollars.

- **FAIR-U** — a free training/education tool from the FAIR Institute for learning the model with sample scenarios.
- **RiskLens / Safe Security (commercial, FAIR-based)** — enterprise platforms that scale FAIR across a portfolio and produce board-ready dollar reporting.

*Usage snippet — the inputs a FAIR tool asks for:*
```text
Loss Event Frequency:
  Threat Event Frequency (per yr): min 2  | likely 6  | max 12
  Vulnerability (% attempts succeed): min 5% | likely 15% | max 30%
Loss Magnitude ($ per event):
  Primary Loss:   min 50k | likely 120k | max 300k
  Secondary Loss: min 20k | likely  80k | max 500k
-> Tool runs 10,000 simulations -> distribution of Annual Loss
   (e.g., "90% chance annual loss < $210k")
```

### Open-source Monte Carlo (Python)

**What it does:** a few lines to simulate ALE ranges when you don't have a commercial tool.

*Usage snippet:*
```python
import numpy as np
lef = np.random.triangular(2, 6, 12, 10000)          # events/yr
lm  = np.random.triangular(50_000, 120_000, 300_000, 10000)  # $/event
annual_loss = lef * lm
print(f"Mean ALE: ${annual_loss.mean():,.0f}")
print(f"90th percentile: ${np.percentile(annual_loss, 90):,.0f}")
```

## 6. Hands-On / Practice 🧪

**Capstone exercise — build a defensible mitigate/accept recommendation.**

*Scenario:* Your company runs a customer web portal on a database valued at **AV = \$250,000**. A SQL-injection breach would expose records, triggering notification, legal, and cleanup costs estimated at **40% of asset value (EF = 0.4)**. Based on peer data and current (weak) controls, you expect a successful breach **once every two years (ARO = 0.5)**.

A proposed control — a **web application firewall (WAF) + secure-coding program + quarterly pentests** — is expected to cut both impact and frequency: new **EF = 0.25** and new **ARO = 0.1**. The program costs **\$20,000/year**.

**Your deliverable:** compute ALE before and after, run the cost-benefit test, and write a one-line recommendation.

<details><summary>Worked solution</summary>

**Before the control**
- SLE = AV × EF = \$250,000 × 0.4 = **\$100,000**
- ALE(before) = SLE × ARO = \$100,000 × 0.5 = **\$50,000/year**

**After the control**
- New SLE = \$250,000 × 0.25 = **\$62,500**
- ALE(after) = \$62,500 × 0.1 = **\$6,250/year**

**Cost-benefit**
- Annual benefit = ALE(before) − ALE(after) = \$50,000 − \$6,250 = **\$43,750**
- Net benefit = \$43,750 − \$20,000 (control cost) = **+\$23,750/year**

**Recommendation:** *Mitigate.* The WAF/secure-coding/pentest program returns \$23,750 of net annual value (benefit \$43,750 far exceeds the \$20,000 cost), so implement it rather than accept the \$50,000/year exposure.

</details>

## 7. Pitfalls & Best Practices ⚠️

- **Don't fake precision.** A quantitative ALE built on invented AV/ARO numbers is *worse* than an honest qualitative rating — it launders a guess into a number people trust. Document your assumptions and data sources.
- **EF is a percentage, ARO is a count.** A frequent slip: plugging a percentage where a rate belongs. EF ∈ 0–1 (or 0–100%); ARO can be 0.1, 1, or 12. "Once every 5 years" = ARO 0.2, not 5.
- **Controls change both EF and ARO.** Backups mostly cut EF (less damage per event); a firewall mostly cuts ARO (fewer successful events). Ask which lever a control actually pulls.
- **ALE is an average, not a forecast.** An ALE of \$12,000/year doesn't mean you lose \$12k every year — it may mean \$120k once a decade. Use FAIR/Monte Carlo distributions when the "lumpiness" matters (rare, catastrophic events).
- **Qualitative scales drift.** Without written definitions, "High likelihood" means different things to different assessors. Anchor each scale level to concrete criteria.
- **Don't over-invest.** If a control costs more than the risk it removes (negative net benefit), you're destroying value. The cost-benefit test protects you.
- **Best practice:** triage with qualitative/heat maps, then run quantitative or FAIR only on the top-tier risks — it's the efficient use of scarce analyst time.
- **Best practice:** re-assess periodically. AV, ARO, and the threat landscape all change; last year's ALE goes stale.

## 8. Key Terms 🔑

| Term | Meaning |
|------|---------|
| **Asset Value (AV)** | Total dollar worth of the asset being protected |
| **Exposure Factor (EF)** | % of asset value lost in a single event (decimal 0–1) |
| **Single Loss Expectancy (SLE)** | Loss from one event; **SLE = AV × EF** |
| **Annualized Rate of Occurrence (ARO)** | Expected number of events per year |
| **Annualized Loss Expectancy (ALE)** | Expected loss per year; **ALE = SLE × ARO** |
| **Qualitative analysis** | Rating risk with descriptive scales (Low/Med/High) |
| **Semi-quantitative** | Assigning numbers to categories to rank risks |
| **Risk matrix / heat map** | Grid of likelihood × impact, color-coded by severity |
| **Cost-benefit analysis** | ALE(before) − ALE(after) − control cost |
| **FAIR** | Factor Analysis of Information Risk; standard quantitative model |
| **Loss Event Frequency (LEF)** | How often a loss event occurs/year; TEF × Vulnerability |
| **Loss Magnitude (LM)** | Total dollar loss per event; Primary + Secondary loss |
| **Monte Carlo simulation** | Repeated random sampling to produce a loss distribution |

## 9. Summary & Takeaways ✅

- **Risk ≈ Likelihood × Impact.** Every method measures those two factors differently.
- **Qualitative** uses words/colors on a heat map — fast, cheap, subjective; great for triage.
- **Semi-quantitative** puts numbers on categories to rank risks without needing dollars.
- **Quantitative** speaks money: **SLE = AV × EF**, and **ALE = SLE × ARO = AV × EF × ARO**.
- **Cost-benefit:** a control is worth it when **ALE(before) − ALE(after) > control cost**.
- **FAIR** rigorously decomposes risk into **Loss Event Frequency × Loss Magnitude**, estimates ranges, and uses **Monte Carlo** to output a loss distribution instead of a fragile single number.
- **Controls pull two levers:** EF (damage per event) and ARO/LEF (how often events succeed).
- **Choose the method by need:** qualitative to screen quickly, quantitative/FAIR to justify budgets and compare controls in dollars.

**Further reading:**
- NIST SP 800-30 Rev. 1, *Guide for Conducting Risk Assessments*
- The Open Group, *Risk Analysis (O-RA)* and *Risk Taxonomy (O-RT)* — the FAIR standard
- ISACA, *Risk IT Framework* and CRISC review materials

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy
**Q1.** Which formula correctly defines Single Loss Expectancy?
- A. SLE = SLE × ARO
- B. SLE = AV × EF
- C. SLE = ALE ÷ ARO only
- D. SLE = AV × ARO

<details><summary>Answer</summary>

**B.** SLE = Asset Value × Exposure Factor. It's the dollar loss from a single event, before considering how often it happens.

</details>

**Q2.** What does the Annualized Rate of Occurrence (ARO) represent?
- A. The percentage of an asset lost per event
- B. The total value of the asset
- C. The number of times an event is expected per year
- D. The cost of a control

<details><summary>Answer</summary>

**C.** ARO is how many times per year you expect the event. "Once every two years" = 0.5.

</details>

**Q3.** A risk matrix (heat map) is primarily a tool of which analysis type?
- A. Quantitative
- B. FAIR
- C. Monte Carlo
- D. Qualitative

<details><summary>Answer</summary>

**D.** The heat map plots descriptive likelihood × impact and color-codes severity — a qualitative technique.

</details>

**Q4.** Exposure Factor (EF) is best described as…
- A. Events per year
- B. The percentage of an asset's value lost in a single event
- C. The annual loss in dollars
- D. The cost of the safeguard

<details><summary>Answer</summary>

**B.** EF is the fraction (0–1 or 0–100%) of asset value destroyed by one occurrence.

</details>

**Q5.** In the FAIR model, risk is defined as…
- A. AV × EF
- B. Loss Event Frequency × Loss Magnitude
- C. Likelihood × Color
- D. SLE ÷ ARO

<details><summary>Answer</summary>

**B.** FAIR: Risk = Loss Event Frequency (LEF) × Loss Magnitude (LM).

</details>

### 🟡 Medium
**Q6.** Why is semi-quantitative scoring considered a "bridge" between qualitative and quantitative methods?
- A. It reports results only in dollars
- B. It assigns numbers to descriptive categories to rank risks, without claiming true monetary measurement
- C. It uses Monte Carlo simulation
- D. It ignores likelihood entirely

<details><summary>Answer</summary>

**B.** Semi-quantitative multiplies numeric ratings (e.g., 4 × 3) to prioritize, but those numbers are ordinal — not real currency — so it sits between the two approaches.

</details>

**Q7.** A control reduces the *damage per incident* but not how often incidents occur. Which variable does it most directly lower?
- A. ARO
- B. EF
- C. Asset Value
- D. Threat Event Frequency

<details><summary>Answer</summary>

**B.** Reducing damage per event lowers the Exposure Factor (and thus SLE). Frequency-focused controls lower ARO/LEF instead.

</details>

**Q8.** In the FAIR factor tree, Loss Event Frequency decomposes into which two sub-factors?
- A. Primary Loss and Secondary Loss
- B. Asset Value and Exposure Factor
- C. Threat Event Frequency and Vulnerability
- D. SLE and ARO

<details><summary>Answer</summary>

**C.** LEF = Threat Event Frequency (how often threats act) × Vulnerability (probability an action succeeds). Primary/Secondary Loss belong under Loss Magnitude.

</details>

**Q9.** Which situation most favors a *qualitative* assessment over a quantitative one?
- A. The board demands a dollar-based ROI for a specific control
- B. You must quickly triage 200 newly identified risks with little financial data
- C. You are comparing two safeguards purely on cost savings
- D. You need a loss-exceedance distribution

<details><summary>Answer</summary>

**B.** Qualitative/heat-map screening is the fast, low-data way to triage a large list and surface the "reds" for deeper analysis.

</details>

**Q10.** Why does FAIR use Monte Carlo simulation instead of a single ALE number?
- A. To avoid doing any arithmetic
- B. Because inputs are estimated as ranges, and simulation produces a probability distribution of outcomes that reflects uncertainty
- C. Because it eliminates the need for data
- D. Because regulators require it

<details><summary>Answer</summary>

**B.** FAIR inputs are min/most-likely/max ranges; running thousands of samples yields a distribution ("90% chance loss < \$X"), honestly representing uncertainty rather than faking one exact figure.

</details>

### 🔴 Difficult
**Q11.** A server is valued at **AV = \$120,000**. A flood would cause a **75% loss (EF = 0.75)** and is expected **once every 10 years**. What is the ALE?
- A. \$9,000/year
- B. \$90,000/year
- C. \$12,000/year
- D. \$900/year

<details><summary>Answer</summary>

**A.** SLE = AV × EF = \$120,000 × 0.75 = \$90,000. ARO = 1/10 = 0.1. ALE = SLE × ARO = \$90,000 × 0.1 = **\$9,000/year**.

</details>

**Q12.** A risk has **ALE(before) = \$40,000/year**. A proposed control reduces it to **ALE(after) = \$10,000/year** and costs **\$25,000/year**. What is the net benefit, and what should you do?
- A. −\$5,000/year → accept the risk
- B. +\$5,000/year → mitigate
- C. +\$30,000/year → mitigate
- D. +\$15,000/year → mitigate

<details><summary>Answer</summary>

**B.** Benefit = \$40,000 − \$10,000 = \$30,000. Net = \$30,000 − \$25,000 = **+\$5,000/year**. Positive net benefit → **mitigate** (implement the control).

</details>

**Q13.** Using FAIR, a threat acts **6 times per year (TEF = 6)** and each attempt succeeds **20% of the time (Vulnerability = 0.2)**. Each successful loss event costs **\$50,000 (Loss Magnitude)**. What is the annualized risk (expected loss per year)?
- A. \$600,000
- B. \$60,000
- C. \$10,000
- D. \$300,000

<details><summary>Answer</summary>

**B.** LEF = TEF × Vulnerability = 6 × 0.2 = 1.2 loss events/year. Risk = LEF × LM = 1.2 × \$50,000 = **\$60,000/year**.

</details>

**Q14.** Two controls address the same \$100,000/year ALE. Control A cuts ALE to \$30,000 and costs \$40,000/yr. Control B cuts ALE to \$50,000 and costs \$15,000/yr. Which has the higher net benefit?
- A. Control A (+\$30,000) vs Control B (+\$35,000) → B is higher
- B. Control A (+\$70,000) vs Control B (+\$50,000) → A is higher
- C. Both are equal
- D. Neither is worth it

<details><summary>Answer</summary>

**A.** A: benefit \$70,000 − cost \$40,000 = **+\$30,000**. B: benefit \$50,000 − cost \$15,000 = **+\$35,000**. **Control B** delivers the higher net benefit despite removing less raw risk — cost efficiency matters, not just risk reduction.

</details>

**Q15.** An assessor reports a laptop-theft risk as ARO = 12 because "we lose about one laptop a month." The AV is \$2,000 and EF = 1.0. A colleague argues the ALE is being overstated. Where is the likely error, and what is the correct ALE if losses are truly monthly?
- A. ARO should be 0.12; ALE = \$240
- B. The math is correct; ALE = \$24,000/year
- C. EF should be 12; ALE = \$288,000
- D. SLE should be annual; ALE = \$2,000

<details><summary>Answer</summary>

**B.** "One per month" genuinely is 12/year, so ARO = 12 is correct. SLE = \$2,000 × 1.0 = \$2,000; ALE = \$2,000 × 12 = **\$24,000/year**. The colleague is mistaken — the figure is high because the frequency is genuinely high, not because of a units error. (Contrast with "once every 12 years," which would be ARO = 0.083.)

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
