# Identity and Access Management (IAM) 🔐

> **What you'll learn:** how organizations figure out **who you are** (identity), make you **prove it** (authentication), and **control what you can touch** (authorization) — plus the account lifecycle, access-control models, MFA, password practices, SSO/federation, and privileged access management.
> **Prerequisites:** the earlier modules; basic computer literacy.

| Domain | Objective | Module | Level |
|--------|-----------|--------|-------|
| Security Operations (Domain 4.0) | 4.6 | Module 06 — Identity and Access Management (IAM) | Level 2 |

---

> 📺 **Watch — Professor Messer's free SY0-701 videos for objective 4.6** [![Watch on YouTube](https://img.shields.io/badge/%E2%96%B6_Watch_on_YouTube-FF0000?logo=youtube&logoColor=white)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/identity-and-access-management-sy0-701/)
>
> - [Identity and Access Management — 4.6](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/identity-and-access-management-sy0-701/)
> - [Access Controls — 4.6](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/access-controls-sy0-701/)
> - [Multifactor Authentication — 4.6](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/multifactor-authentication-sy0-701/)
> - [Password Security — 4.6](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/password-security-sy0-701/)

---

## 1. In Plain English 🗣️

Every secure system asks you three questions, and always in the same order:

1. **Who are you?**
2. **Can you prove it?**
3. **What are you allowed to do?**

That trio is the whole point of **Identity and Access Management (IAM)** — the rules and plumbing that answer those three questions the same way for every person, device, and service in an organization.

Picture a big office building.

- Before your first day, HR makes your badge and adds your name to the directory. That's **provisioning** (setting you up).
- Each morning you tap the badge at the door and it confirms you're really you. That's **authentication** (proving it).
- The badge opens *some* doors but not others. You get onto the marketing floor, but the server room stays locked. That's **authorization** (what you're allowed to do).
- The day you quit, security kills the badge so you can never walk back in. That's **de-provisioning** (shutting you off).
- And if someone needs one-time access to the vault, they sign out a temporary key from the front desk and hand it back an hour later. That's **privileged access management** (extra-careful control of the powerful keys).

IAM is that same badge system, just for computers, apps, and cloud services instead of doors.

Why care so much? Because most modern break-ins aren't clever hacks. Attackers usually "log in" instead of "breaking in" — they use a stolen password, a forgotten admin account, or permissions that were way too broad. Get IAM right and you close the door most attackers actually walk through.

> 🔑 **Key idea:** IAM stands on three pillars — **Identification** (claiming who you are), **Authentication** (proving it), and **Authorization** (what you may do once proven). Keep the three separate in your head. The exam constantly asks which pillar a given control belongs to.

> 🖼️ *Suggested image: an office door with a badge reader, showing the flow badge → reader → "access granted to some floors, denied to others."*

---

## 2. Core Concepts 📚

> 📺 **Watch this topic —** [Identity and Access Management (Professor Messer 4.6)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/identity-and-access-management-sy0-701/)

### Provisioning and de-provisioning user accounts

**Provisioning** means creating an identity and giving it the access it needs. A new hire gets an account, an email box, group memberships, and app permissions.

**De-provisioning** is the reverse — turning off or deleting the account and pulling back access when someone leaves or changes roles.

The whole birth-to-death process is called the **account lifecycle**. You'll also hear it called **Joiner–Mover–Leaver (JML)** — someone joins, moves to a new role, then leaves.

> 🔑 **In simple terms:** provisioning is handing out the badge; de-provisioning is taking it back.

The most common IAM mistake is the **stale account** — a leftover account for an ex-employee that nobody ever shut off. These are perfect targets because no one is watching them. The fix: tie provisioning and de-provisioning to a single trusted source (usually the HR system), so accounts turn on and off automatically. Don't rely on a person *remembering* to close an account by hand.

> ⚠️ **Warning:** On termination, **disable first, delete later**. Disabling cuts access instantly, but keeps the account around for audits, encrypted-file recovery, and investigations.

### Identity proofing

**Identity proofing** means checking that a person really is who they claim to be *before* you ever give them an identity. It happens once, at sign-up — not at every login. Think of checking a government ID during onboarding, a bank matching your SSN and address, or a video verification call.

> 🔑 **In simple terms:** it's the ID check at the door before they print your badge. If you fake your way past this once, every login afterward looks perfectly legit — so weak proofing at the start can't be fixed by strong authentication later.

### Authentication factors

Authentication proves a claimed identity using one or more **factors** (types of proof). There are three classic factor *types*, plus two extra attributes. The table sorts them out.

| Factor | Meaning | Examples |
|--------|---------|----------|
| **Something you know** | A secret in your head | Password, PIN, security question |
| **Something you have** | An object you carry | Phone, smart card, security key, token |
| **Something you are** | A trait of your body (biometric) | Fingerprint, face, iris, voice |
| *Somewhere you are* | Your location | GPS/IP geolocation, geofencing |
| *Something you do* | Your behavior | Typing rhythm, gait, signature dynamics |

The three main types are genuinely *different kinds* of proof — a secret in your head, an object in your pocket, and a trait of your body. That difference is exactly what makes combining them strong. Stealing one type doesn't get you the others.

> 📝 **Exam tip:** A password + a PIN is **NOT** multifactor — both are "something you know." True **MFA** combines factors from *different* categories.

### Multifactor authentication (MFA)

> 📺 **Watch this topic —** [Multifactor Authentication (Professor Messer 4.6)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/multifactor-authentication-sy0-701/)

**MFA (Multifactor Authentication)** requires two or more factors from **different** categories, so a stolen password alone is useless. Think of an ATM: the card is *something you have*, the PIN is *something you know*. Steal one and you're still stuck.

Here are the common types, from weakest to strongest:

- **Biometrics** — fingerprint, facial, retina/iris, voice. Convenient, but not really secret (you leave fingerprints everywhere), and you can't change your fingerprint if it's ever copied.
- **Hard authentication tokens** — dedicated physical gadgets, like a key-fob showing a rotating 6-digit code, or a smart card.
- **Soft authentication tokens** — an app like Google Authenticator or Microsoft Authenticator that generates a **TOTP (Time-based One-Time Password)** on your phone. No extra hardware to carry.
- **Security keys** — physical USB/NFC keys using **FIDO2/WebAuthn** (the standard behind these keys), like a YubiKey. These are the strongest common factor because they're **phishing-resistant**: the key locks onto the real website and simply won't respond to a fake one.

> 🔑 **In simple terms:** MFA is "two locks of different kinds." A thief who picks one still can't open the other.

### Password concepts

> 📺 **Watch this topic —** [Password Security (Professor Messer 4.6)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/password-security-sy0-701/)

- **Best practices** — modern guidance (from NIST SP 800-63B, a US standards document) favors **length over complexity**, checking new passwords against **breach/blocklists** (lists of already-leaked passwords), and *not* forcing regular password changes unless there's a sign of compromise. The old "change every 90 days and add three symbols" rules just push people toward weak, predictable patterns like `Password1!` → `Password2!`.
- **Password managers** — apps that generate and store a unique strong password for every site, all behind one master password. This ends password reuse, which is the root cause of **credential stuffing** (attackers trying a leaked password everywhere).
- **Passwordless authentication** — dropping the password entirely and replacing it with biometrics, security keys, or passkeys (FIDO2). Nothing to phish, reuse, or steal from a database.

> 🔑 **In simple terms:** a long passphrase beats a short "complex" one, and the best password is no password at all.

### Access controls (authorization models)

> 📺 **Watch this topic —** [Access Controls (Professor Messer 4.6)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/access-controls-sy0-701/)

Once you're authenticated, **authorization** decides what you're actually allowed to do. There are several models, and the exam loves to test which is which. Each row below has a plain-English hook.

| Model | Who decides | Everyday analogy |
|-------|-------------|------------------|
| **MAC** — Mandatory Access Control | The *system/OS*, using security **labels/clearances** set by a central authority; users can't change permissions | A classified vault: only a "Top Secret" clearance opens "Top Secret" material (e.g., SELinux, military/government) |
| **DAC** — Discretionary Access Control | The **owner** of the resource ("Share this file with Bob") | You deciding who gets a key to your house; standard Windows/Linux file permissions |
| **RBAC** — Role-Based Access Control | Your assigned **role/job** ("Accountant," "HR Admin") | A uniform: whoever wears the "cashier" role can open the till |
| **Rule-Based Access Control** | Global **rules/conditions** that apply to everyone, often ACLs on a firewall | A "no entry after 6pm" sign that applies to all visitors alike |
| **ABAC** — Attribute-Based Access Control | A mix of **attributes** — of the user, the resource, the action, and the environment | A bouncer checking your age *and* dress code *and* whether it's a members-only night |

Here's the one thing to remember for each: **MAC** and **Rule-based** apply the same central logic to everyone; **DAC** lets owners decide; **RBAC** keys off your job role; and **ABAC** is the most fine-grained, mixing context like "Allow if department=Finance AND device=managed AND time=business hours."

Two more ideas round this out:

- **Time-of-day restrictions** — access only during allowed hours (e.g., no logins between 10pm and 6am).
- **Least privilege** — the principle sitting above all of them: give every user or service the **minimum** access it needs to do its job, and nothing more.

> 🔑 **Key idea — the memory hook:** MAC = **labels** (system decides), DAC = **owner decides**, RBAC = **your role**, Rule-based = **conditions for everyone**, ABAC = **attributes/context**.

### Permission assignments and implications

You *can* hand permissions straight to individual users, but the better habit is to assign them to **groups/roles** instead — far easier to audit and to revoke.

Get this wrong and you invite **privilege creep**: as people switch jobs over the years, they pile up access that nobody ever removes. That quietly breaks least privilege and means a hacked account can reach far more than it should. Regular **access reviews** are how you catch it.

> 🔑 **In simple terms:** attach keys to roles, not to people — and check periodically that nobody's carrying keys they no longer need.

### Single sign-on (SSO)

**SSO (Single Sign-On)** lets a user log in **once** and then reach many apps without logging in again. It's nicer for users and, done right, safer too — one strong, well-guarded login instead of dozens of weak ones. The common technologies behind it:

- **LDAP (Lightweight Directory Access Protocol)** — a protocol for looking up and authenticating against a central **directory** of users and groups. Active Directory speaks LDAP. Think of it as the on-prem "phone book" that stores identities.
- **SAML (Security Assertion Markup Language)** — an **XML-based** standard for passing authentication and authorization info between an **Identity Provider (IdP)** — the trusted party that vouches for you — and a **Service Provider (SP)** — the app you're trying to use. It's the workhorse of enterprise web SSO.
- **OAuth 2.0** — an **authorization** framework that lets an app get limited access to your stuff *without* your password ("Allow this app to see your calendar"). Key point: OAuth is about **granting access**, not proving identity. **OpenID Connect (OIDC)** is the identity layer built on top of OAuth to handle the actual authentication.

> 📝 **Exam tip:** SAML = enterprise SSO (IdP↔SP, XML). OAuth = delegated **authorization** (API access; "log in with Google" adds OIDC on top). Don't confuse OAuth's *authorization* job with authentication.

### Federation

**Federation** stretches SSO **across organizational boundaries** using a trust relationship. Your company (the IdP) vouches for your identity to an outside service (the SP), so you can log into a partner's or vendor's app with *your own* corporate credentials — no separate account to create. SAML and OIDC are the usual federation protocols.

> 🔑 **In simple terms:** federation is your home building's badge working at a partner company's door, because the two buildings agreed to trust each other.

### Interoperability

**Interoperability** is the ability of different IAM systems, vendors, and platforms to work together through open standards — LDAP, SAML, OAuth/OIDC, and **SCIM** (a standard for automatically syncing accounts between systems). Sticking to standards avoids getting locked into one vendor and lets a single identity work smoothly across cloud, on-prem, and partner systems.

### Attestation

**Attestation** is the regular **review and formal sign-off** that access rights are still correct. Managers "attest" (confirm in writing) that each of their people still needs the access they hold. It's the audit control that catches privilege creep and stale accounts, and it's often required for compliance (SOX, and others).

### Privileged Access Management (PAM)

**PAM (Privileged Access Management)** is extra-tight control over **high-power accounts** — admin, root, domain admin, and service accounts. These are exactly the accounts attackers want most, so PAM tools add extra guardrails:

- **Just-in-time (JIT) permissions** — no always-on admin rights. Access is raised only for a short, approved window, then automatically taken away.
- **Password vaulting** — privileged passwords live in a secure vault and are **checked out** on demand. Admins never see or type the real password, and it's changed after each use.
- **Ephemeral credentials** — short-lived, single-use logins (temporary tokens or certificates) that expire fast, so a stolen credential is worthless minutes later.

> 🔑 **In simple terms:** PAM treats admin keys like a vault key at the front desk — you borrow it briefly, someone approves it, and it's swapped for a new one after you hand it back.

The whole IAM landscape fits into one picture:

```mermaid
mindmap
  root((IAM))
    Identity lifecycle
      Provisioning
      De-provisioning<br/>disable first
      Identity proofing
      Attestation
    Authentication
      Factors
        Something you know
        Something you have
        Something you are
      MFA
        TOTP soft tokens
        Hard tokens
        Biometrics
        FIDO2 security keys
      Passwords
        Length over complexity
        Password managers
        Passwordless
    Authorization
      MAC = labels
      DAC = owner
      RBAC = role
      Rule-based = conditions
      ABAC = attributes
      Least privilege
    SSO and Federation
      LDAP directory
      SAML IdP to SP
      OAuth / OIDC
      Interoperability via SCIM
    Privileged access / PAM
      JIT permissions
      Password vaulting
      Ephemeral credentials
```

---

## 3. How It Works (Step by Step) ⚙️

Here's the full flow for a federated SSO login using MFA — the pattern behind every "Log in with your company account" button.

1. **Provisioning (earlier):** HR onboards the user; IAM creates the identity in the directory and adds role-based groups.
2. **Access request:** The user opens a cloud app (the **Service Provider**). The SP sees no active login session.
3. **Redirect to IdP:** The SP sends the browser to the organization's **Identity Provider** with a SAML "please authenticate this person" request.
4. **Authentication:** The IdP asks for the password (**something you know**), then an MFA challenge — approve a push or tap a security key (**something you have**).
5. **Assertion issued:** On success, the IdP builds a signed **SAML assertion** (or OIDC token) that says "this user is authenticated and belongs to these groups."
6. **Authorization:** The SP checks the signature (that's the trust relationship at work), then applies its **access-control model** (RBAC/ABAC) to decide what the user can see and do.
7. **Session + SSO:** A session starts. Other federated apps reuse the same IdP session, so there's no logging in again.
8. **Attestation & de-provisioning (ongoing):** Managers periodically re-confirm the access; on termination the identity is disabled, which kills all sessions.

The diagram below traces that same conversation between the three parties.

```mermaid
sequenceDiagram
    participant U as User (Browser)
    participant SP as Service Provider (App)
    participant IdP as Identity Provider
    U->>SP: 1. Request app
    SP->>U: 2. Redirect (SAML AuthnRequest)
    U->>IdP: 3. Follow redirect
    IdP->>U: 4a. Prompt password (know)
    IdP->>U: 4b. MFA challenge (have)
    U->>IdP: 4c. Approve MFA
    IdP->>U: 5. Signed SAML assertion
    U->>SP: 6. POST assertion
    SP->>SP: 7. Verify signature + apply RBAC/ABAC
    SP->>U: 8. Grant session (SSO active)
```

Notice the SP never sees your password. The IdP does the proving; the SP just trusts its signed word. That single idea is the heart of federation.

Zoom out, and the three IAM pillars line up neatly — with a fourth step (keeping records) closing the loop:

```mermaid
flowchart LR
    A["Identification<br/>(claim identity)"] --> B["Authentication<br/>(prove it: MFA)"]
    B --> C["Authorization<br/>(MAC/DAC/RBAC/ABAC)"]
    C --> D["Accounting/Audit<br/>(logging + attestation)"]
```

---

## 4. Real-World Examples 🌍

**1. The Colonial Pipeline breach (2021).** Attackers got in through a single VPN account that had **no MFA** and a leaked password — and it was a stale/legacy account still left switched on. The result was a fuel-supply shutdown across the US East Coast. It's the textbook case for two IAM controls: **MFA everywhere** and **de-provisioning unused accounts**.

**2. "Log in with Google" on a new app.** When you click that button, the app never sees your Google password. Google (the IdP) authenticates you and hands the app an **OIDC** token. In one click you've used **federation + SSO + delegated authorization** all at once.

**3. A hospital's role-based access.** A nurse's account inherits the "Nurse" **role**, which grants read access to patient charts on their ward but not billing or pharmacy admin. When the nurse transfers to the ER, IAM simply swaps the role — instantly changing access without editing hundreds of individual permissions. That's **RBAC** solving privilege creep.

---

## 5. Tools of the Trade 🧰

**Directory / SSO / Federation platforms:** Microsoft Entra ID (Azure AD) and Active Directory, Okta, Ping Identity, Keycloak (open source). **PAM:** CyberArk, BeyondTrust, HashiCorp Vault. **Provisioning standard:** SCIM.

**LDAP query** — look up a user in a directory:
```bash
ldapsearch -x -H ldap://dc01.example.com -b "dc=example,dc=com" "(sAMAccountName=jdoe)"
# -x simple auth, -H server URL, -b search base, then the filter for the username
```

**Linux DAC file permissions** — the owner grants access at their own discretion:
```bash
chmod 640 report.txt        # owner rw, group r, others none
setfacl -m u:bob:r report.txt   # discretionary ACL: give Bob read
```

**TOTP soft token** — the shared secret both sides use to generate the 6-digit code:
```
otpauth://totp/Example:jdoe?secret=JBSWY3DPEHPK3PXP&issuer=Example&digits=6&period=30
# scanned as a QR code by an authenticator app; code changes every 30s
```

**HashiCorp Vault — ephemeral credentials** (dynamic, short-lived DB logins):
```bash
vault read database/creds/readonly    # returns a username/password that auto-expires (TTL), then Vault revokes it
```

---

## 6. Hands-On / Practice 🧪 (Level 2)

> ⚠️ **Warning — scope:** do this only in a lab tenant/VM you own — a free Microsoft Entra ID / Okta developer tenant, or a local Keycloak container. Never test against production identity systems.

**Goal:** stand up SSO with MFA and least-privilege roles, then prove it works. Chain these steps and adapt them to your chosen IdP.

1. **Provision identities:** In your lab IdP, create two users — `alice` and `bob`. Create two groups/roles: `viewers` and `admins`. Put `alice` in `admins` and `bob` in `viewers`. *(RBAC + provisioning.)*
2. **Enforce MFA:** Create a conditional-access/sign-in policy that requires a second factor (TOTP app or security key). Enroll `alice` with an authenticator app.
3. **Register a Service Provider:** Add a SAML or OIDC application (a Keycloak client, or a sample SP like a test relying-party site). Configure the trust: SP entity ID, ACS/redirect URL, and the IdP signing certificate.
4. **Map authorization:** Configure the app so the `admins` role can do admin actions and `viewers` are read-only. *(This is your RBAC-to-app mapping.)*
5. **Test the happy path:** Log in as `alice` → password → MFA prompt → land in the app with admin rights. Confirm SSO by opening a *second* registered app without logging in again.
6. **Validation / negative test (required for Level 2):**
   - Log in as `bob` and confirm admin actions are **denied** (least privilege works).
   - Start `alice`'s login and **cancel the MFA prompt** — access must be refused (MFA is enforced, not optional).
   - Inspect the assertion/token: decode the SAML response or the JWT (`jwt.io` for OIDC) and check it carries the correct group/role claim and a valid signature.
7. **De-provision:** Disable `bob`, then confirm his existing session is killed and he can't log back in.

**Expected outcome:** `alice` gets seamless SSO plus admin; `bob` is read-only; MFA can't be bypassed; a disabled account loses access. If any negative test *passes* when it should have failed, you've found a misconfiguration to fix — and that's exactly the point of the validation step.

---

## 7. Pitfalls & Best Practices ⚠️

**Account lifecycle**
- ❌ Leaving ex-employee / orphaned accounts switched on. ✅ Automate de-provisioning from the HR source; disable immediately on termination.
- ❌ Privilege creep from role changes. ✅ Run periodic **access reviews / attestation**; assign access to roles, not individuals.

**Authentication & passwords**
- ❌ Treating password + PIN as MFA. ✅ Combine **different** factors.
- ❌ SMS as your only second factor (SIM-swap/interceptable). ✅ Prefer authenticator apps or **phishing-resistant security keys (FIDO2)**.
- ❌ Forced frequent rotation + complexity theater. ✅ Length + breach-list screening (NIST 800-63B); encourage password managers and passwordless.

**Authorization models**
- ❌ Making everyone an admin "to be safe." ✅ **Least privilege** by default; use JIT elevation.
- ❌ DAC sprawl where owners share everything. ✅ Prefer RBAC/ABAC for scale and auditability.

**Federation / SSO**
- ❌ Not checking SAML/OIDC signatures, or overly long-lived tokens → replay/token theft. ✅ Verify signatures, keep token lifetimes short, enforce audience/issuer checks.
- ❌ SSO becomes a single point of failure. ✅ Protect the IdP with the strongest MFA and monitor it heavily.

**Privileged access**
- ❌ Always-on admin rights and shared, never-changed admin passwords. ✅ **PAM** with vaulting, JIT permissions, ephemeral credentials, and session recording.

> 💡 **Tip:** If you fix only two things from this whole module, make them "MFA everywhere" and "disable accounts the moment people leave." Those two closed the door on most of the breaches in Section 4.

---

## 8. Key Terms 🔑

| Term | Definition |
|------|------------|
| **IAM** | Identity and Access Management; the discipline of managing identities, authentication, and authorization. |
| **Provisioning / De-provisioning** | Creating vs. revoking accounts and access across the account lifecycle (JML). |
| **Identity proofing** | Verifying a person's real-world identity before issuing them a digital identity. |
| **Authentication factor** | A category of proof: something you know / have / are (plus somewhere you are, something you do). |
| **MFA** | Multifactor Authentication; two or more factors from *different* categories. |
| **TOTP** | Time-based One-Time Password; the rotating code from a soft-token app. |
| **FIDO2 / WebAuthn** | The standard behind phishing-resistant hardware security keys and passkeys. |
| **Passwordless** | Authentication that removes the password entirely (biometrics, keys, passkeys). |
| **MAC** | Mandatory Access Control; access by system-enforced security labels/clearances. |
| **DAC** | Discretionary Access Control; the resource owner grants access. |
| **RBAC** | Role-Based Access Control; permissions attached to roles/job functions. |
| **Rule-Based Access Control** | Access governed by global conditions/rules applied to everyone. |
| **ABAC** | Attribute-Based Access Control; decisions from user/resource/action/environment attributes. |
| **Least privilege** | Grant only the minimum access needed. |
| **Privilege creep** | Accumulation of unnecessary access over time. |
| **SSO** | Single Sign-On; authenticate once, access many apps. |
| **LDAP** | Protocol for querying/authenticating against a directory (e.g., Active Directory). |
| **SAML** | XML standard for federated SSO between an IdP and SP. |
| **OAuth 2.0** | Delegated *authorization* framework; **OIDC** adds authentication on top. |
| **IdP / SP** | Identity Provider (vouches for identity) / Service Provider (relying app). |
| **Federation** | Extending SSO across organizational trust boundaries. |
| **Interoperability** | Different IAM systems working together via open standards. |
| **Attestation** | Periodic formal review/sign-off that access is still appropriate. |
| **PAM** | Privileged Access Management; controlling high-power accounts. |
| **JIT permissions** | Just-in-time, time-limited privilege elevation. |
| **Password vaulting** | Secure storage and check-out of privileged passwords. |
| **Ephemeral credentials** | Short-lived, auto-expiring credentials. |

---

## 9. Summary & Takeaways ✅

- IAM answers three questions in order: **who are you (identification)**, **prove it (authentication)**, **what may you do (authorization)** — keep them distinct.
- Manage the full **account lifecycle**: provision from a trusted source, and **de-provision (disable) immediately** on departure to kill stale accounts.
- **MFA** = factors from *different* categories; **security keys (FIDO2)** are the phishing-resistant gold standard, and SMS is the weakest common second factor.
- Modern password guidance favors **length + breach screening + password managers/passwordless** over rotation-and-complexity theater.
- Know the access-control models cold: **MAC** (labels), **DAC** (owner), **RBAC** (role), **Rule-based** (conditions), **ABAC** (attributes) — all under **least privilege**.
- **SSO/federation** rely on **SAML** (XML, IdP↔SP) and **OAuth/OIDC** (delegated authorization + identity); **interoperability** comes from these open standards.
- **Attestation** reviews catch privilege creep; **PAM** (JIT, vaulting, ephemeral credentials) protects the admin accounts attackers hunt for.

**Further reading:** CompTIA SY0-701 Objective 4.6; NIST SP 800-63 (Digital Identity Guidelines, especially 800-63B on authentication); NIST SP 800-162 (ABAC); RFC 6749 (OAuth 2.0) and RFC 6750 (Bearer Tokens); OASIS SAML 2.0 specification.

> 📝 **Exam tip:** When a question gives you a scenario, first decide whether it's about **authentication** (proving identity — factors, MFA, SSO login) or **authorization** (what's permitted — MAC/DAC/RBAC/ABAC, least privilege). Sorting it into the right pillar eliminates half the wrong answers instantly.

---

## 🧪 Self-Test — Check Your Readiness

> Answer each question, then expand **Answer** to check. Track your score in the card at the bottom.
> **🟢 Easy** = recall · **🟡 Medium** = understanding · **🔴 Difficult** = applied/scenario.

### 🟢 Easy

**Q1.** What are the three pillars of IAM, in order?

- A. Encryption, hashing, signing
- B. Identification, Authentication, Authorization
- C. Provisioning, Monitoring, Disposal
- D. Confidentiality, Integrity, Availability

<details><summary>Answer</summary>

**B.** IAM answers who are you (identification), can you prove it (authentication), and what may you do (authorization).

</details>

**Q2.** Which authentication factor is a fingerprint?

- A. Something you know
- B. Something you have
- C. Something you are
- D. Somewhere you are

<details><summary>Answer</summary>

**C.** A biometric trait of your body is "something you are."

</details>

**Q3.** What does TOTP stand for?

- A. Trusted One-Time Passcode
- B. Time-based One-Time Password
- C. Token-Only Transfer Protocol
- D. Two-factor One-Time Passphrase

<details><summary>Answer</summary>

**B.** TOTP = Time-based One-Time Password, the rotating code from a soft-token app.

</details>

**Q4.** In RBAC, what determines a user's permissions?

- A. The resource owner's discretion
- B. System-enforced security labels
- C. The user's assigned role/job function
- D. A mix of user, resource, and environment attributes

<details><summary>Answer</summary>

**C.** Role-Based Access Control keys permissions off the user's role (e.g., "Accountant," "Nurse").

</details>

**Q5.** What does the module recommend doing to an account immediately on termination?

- A. Delete it right away
- B. Disable it first, delete later
- C. Change its role to "guest"
- D. Leave it active for 30 days

<details><summary>Answer</summary>

**B.** Disable first cuts access instantly while preserving the account for audits and recovery.

</details>

### 🟡 Medium

**Q6.** Why is a password plus a PIN *not* multifactor authentication?

- A. PINs are too short to count
- B. Both are "something you know" — MFA needs factors from *different* categories
- C. A PIN is "something you have"
- D. Passwords don't count as a factor

<details><summary>Answer</summary>

**B.** True MFA combines different categories; two "know" secrets are still one factor type.

</details>

**Q7.** Why does the module say weak identity proofing can't be fixed by strong authentication later?

- A. Proofing and authentication are the same step
- B. If someone fakes their way past proofing once, every later login looks perfectly legit
- C. Authentication happens before proofing
- D. Proofing is only for privileged accounts

<details><summary>Answer</summary>

**B.** Proofing happens once at sign-up; a faked identity then authenticates cleanly forever after.

</details>

**Q8.** What distinguishes OAuth 2.0 from SAML?

- A. OAuth is XML-based enterprise SSO; SAML is API authorization
- B. OAuth is delegated *authorization* (API access; OIDC adds authentication); SAML is XML-based federated SSO between IdP and SP
- C. They are identical standards
- D. SAML grants API access without a password; OAuth proves identity

<details><summary>Answer</summary>

**B.** SAML = enterprise web SSO (XML, IdP↔SP); OAuth = delegated authorization, with OIDC layered on for authentication.

</details>

**Q9.** Why are FIDO2 security keys considered phishing-resistant?

- A. They generate a longer TOTP code
- B. The key locks onto the real website and won't respond to a fake one
- C. They require a fingerprint every time
- D. They can't be lost or stolen

<details><summary>Answer</summary>

**B.** FIDO2/WebAuthn binds the key to the legitimate site, so a spoofed site gets no response.

</details>

**Q10.** In federated SSO, why doesn't the Service Provider ever see your password?

- A. The password is encrypted in the URL
- B. The IdP does the proving and hands the SP a signed assertion the SP simply trusts
- C. The SP stores a cached copy instead
- D. Passwords are replaced by the user's role name

<details><summary>Answer</summary>

**B.** The IdP authenticates and issues a signed SAML/OIDC assertion; the SP verifies the signature and trusts it — the heart of federation.

</details>

### 🔴 Difficult

**Q11.** The Colonial Pipeline breach (2021) came through a single VPN account. Which two IAM controls does the module say would have prevented it?

- A. RBAC and ABAC
- B. Password vaulting and JIT elevation
- C. MFA everywhere and de-provisioning unused accounts
- D. Identity proofing and attestation

<details><summary>Answer</summary>

**C.** The account had no MFA and was a stale/legacy account still switched on — the textbook case for MFA + de-provisioning.

</details>

**Q12.** You need a rule: "Allow if department=Finance AND device=managed AND time=business hours." Which access-control model is this?

- A. MAC
- B. DAC
- C. RBAC
- D. ABAC

<details><summary>Answer</summary>

**D.** Combining user, device, and environment attributes is Attribute-Based Access Control — the most fine-grained model.

</details>

**Q13.** Over years, employees change jobs and keep piling up access nobody removes. What is this called, and what control catches it?

- A. Stale accounts; caught by identity proofing
- B. Privilege creep; caught by periodic access reviews / attestation
- C. Shadow IT; caught by enumeration
- D. Data remanence; caught by sanitization

<details><summary>Answer</summary>

**B.** Privilege creep breaks least privilege; attestation/access reviews formally re-confirm access is still needed.

</details>

**Q14.** During the lab validation step, you cancel Alice's MFA prompt but she still gets in. What does the module say this means?

- A. SSO is working correctly
- B. A misconfiguration — MFA is enforced only if canceling it refuses access; a passing negative test is a bug to fix
- C. Alice's role was set too high
- D. The SAML signature failed

<details><summary>Answer</summary>

**B.** A negative test that *passes* when it should fail signals a misconfiguration — MFA must be non-bypassable.

</details>

**Q15.** An admin must occasionally perform root actions but should not hold always-on admin rights. Which PAM technique fits best?

- A. Discretionary Access Control
- B. Just-in-time (JIT) permissions raised for a short approved window, then removed
- C. Rule-based access control by time of day
- D. Federation via SAML

<details><summary>Answer</summary>

**B.** JIT elevation grants privilege only for a short, approved window and revokes it automatically — no standing admin rights.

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
