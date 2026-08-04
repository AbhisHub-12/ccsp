# Identity and Access Management (IAM) 🔐

> **What you'll learn:** how organizations decide **who you are** (identity), **prove it** (authentication), and **control what you can touch** (authorization) — covering the account lifecycle, access-control models, MFA, password practices, SSO/federation, and privileged access management.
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

Every secure system asks you three questions, always in the same order. **Who are you? Can you prove it? What are you allowed to do?** That trio is the whole of **Identity and Access Management (IAM)** — the plumbing and rules that answer those questions the same way for every person, device, and service in an organization.

Picture a big office building. Before your first day, HR makes your badge and adds your name to the directory. That's **provisioning**. Each morning you tap the badge at the door and it confirms you're really you. That's **authentication**. The badge opens *some* doors but not others — you get onto the marketing floor, but the server room stays locked. That's **authorization**. The day you quit, security kills the badge so you can never walk back in. That's **de-provisioning**. And if someone needs one-time access to the vault, they sign out a temporary key from the front desk and hand it back an hour later. That's **privileged access management**.

IAM is that same badge system, only for computers, applications, and cloud services. And it matters more than almost anything else in security. Most modern breaches don't crack encryption. They use a stolen password, a forgotten admin account, or permissions that were far too broad. Attackers "log in" far more often than they "break in."

> 🔑 **Key idea:** IAM rests on three pillars — **Identification** (claiming who you are), **Authentication** (proving it), and **Authorization** (what you may do once proven). Keep the three separate in your head. The exam constantly asks which pillar a given control belongs to.

> 🖼️ *Suggested image: an office door with a badge reader, showing the flow badge → reader → "access granted to some floors, denied to others."*

---

## 2. Core Concepts 📚

> 📺 **Watch this topic —** [Identity and Access Management (Professor Messer 4.6)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/identity-and-access-management-sy0-701/)

### Provisioning and de-provisioning user accounts

**Provisioning** means creating an identity and handing it the access it needs. A new hire gets an account, an email box, group memberships, and application entitlements. **De-provisioning** is the reverse — disabling or deleting the account and pulling back access when someone leaves or changes roles. The whole cradle-to-grave process is the **account lifecycle**, sometimes called **Joiner–Mover–Leaver (JML)**.

The single most common IAM failure is the **stale account** — an orphaned account of an ex-employee that nobody ever de-provisioned. These are prime targets because no one is watching them. The fix is to tie provisioning and de-provisioning to an authoritative source (usually the HR system), so accounts are born and killed automatically. In other words: don't rely on someone remembering to close the account by hand.

> ⚠️ **Warning:** On termination, **disable first, delete later**. Disabling instantly cuts access while keeping the account around for audits, encrypted-file recovery, and forensics.

### Identity proofing

**Identity proofing** is verifying that a person really is who they claim to be *before* you ever issue them an identity. It happens once, at enrollment — not at every login. Think of checking a government ID during onboarding, a bank matching your SSN and address, or a video verification call.

Here's the thing to remember: weak proofing means an attacker can get a legitimate identity issued to them. No amount of strong authentication later can fix a bad enrollment at the start.

### Authentication factors

Authentication proves a claimed identity using one or more **factors**. There are three classic factor *types*, plus two extra attributes. The table below sorts them out.

| Factor | Meaning | Examples |
|--------|---------|----------|
| **Something you know** | Knowledge | Password, PIN, security question |
| **Something you have** | Possession | Phone, smart card, security key, token |
| **Something you are** | Inherence (biometric) | Fingerprint, face, iris, voice |
| *Somewhere you are* | Location attribute | GPS/IP geolocation, geofencing |
| *Something you do* | Behavior attribute | Typing rhythm, gait, signature dynamics |

The trick is that the three main types are genuinely *different kinds* of proof — a secret in your head, an object in your pocket, and a trait of your body. That difference is what makes combining them strong.

> 📝 **Exam tip:** A password + a PIN is **NOT** multifactor — both are "something you know." True **MFA** combines factors from *different* categories.

### Multifactor authentication (MFA)

> 📺 **Watch this topic —** [Multifactor Authentication (Professor Messer 4.6)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/multifactor-authentication-sy0-701/)

**MFA** requires two or more factors from **different** categories, so a stolen password on its own is useless. Think of an ATM: the card is *something you have*, the PIN is *something you know*. Steal one and you're still stuck.

Common implementations, from weakest to strongest:

- **Biometrics** — fingerprint, facial, retina/iris, voice. Convenient, but not secret (you leave fingerprints everywhere) and impossible to change if compromised.
- **Hard authentication tokens** — dedicated physical devices, like a key-fob showing a rotating 6-digit code or a smart card.
- **Soft authentication tokens** — an app such as Google Authenticator or Microsoft Authenticator that generates **TOTP** (Time-based One-Time Passwords) on your phone. No extra hardware to carry.
- **Security keys** — physical USB/NFC keys using **FIDO2/WebAuthn**, like a YubiKey. These are the strongest common factor because they're **phishing-resistant**: the key cryptographically binds to the real site and simply won't respond to a fake one.

### Password concepts

> 📺 **Watch this topic —** [Password Security (Professor Messer 4.6)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/password-security-sy0-701/)

- **Best practices** — modern guidance (aligned with NIST SP 800-63B) favors **length over complexity**, screening new passwords against **breach/blocklists**, and *not* forcing periodic rotation unless there's evidence of compromise. The old "change every 90 days plus three symbols" rules just push people toward weak, predictable patterns like `Password1!` → `Password2!`.
- **Password managers** — software vaults that generate and store a unique strong password per site behind one master password. This kills password reuse, which is the root cause of credential-stuffing.
- **Passwordless authentication** — removing the password entirely and replacing it with biometrics, security keys, or passkeys (FIDO2). Nothing to phish, reuse, or steal from a database.

### Access controls (authorization models)

> 📺 **Watch this topic —** [Access Controls (Professor Messer 4.6)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/access-controls-sy0-701/)

Once you're authenticated, **authorization** decides what you may actually do. There are several models, and the exam loves to test which is which. Here they are, each with a plain-English hook.

| Model | Who decides | Everyday analogy |
|-------|-------------|------------------|
| **MAC** — Mandatory Access Control | The *system/OS*, via security **labels/clearances** set by a central authority; users can't change permissions | A classified vault: only a "Top Secret" clearance opens "Top Secret" material (e.g., SELinux, military/government) |
| **DAC** — Discretionary Access Control | The **resource owner** ("Share this file with Bob") | You deciding who gets a key to your house; standard Windows/Linux file permissions |
| **RBAC** — Role-Based Access Control | Your assigned **role/job function** ("Accountant," "HR Admin") | A uniform: whoever wears the "cashier" role can open the till |
| **Rule-Based Access Control** | Global **rules/conditions** applied to everyone, often ACLs on a firewall | A "no entry after 6pm" sign that applies to all visitors alike |
| **ABAC** — Attribute-Based Access Control | A mix of **attributes** of user, resource, action, and environment | A bouncer checking age *and* dress code *and* whether it's a members-only night |

In other words: MAC and Rule-based treat everyone by the same central logic; DAC hands the decision to owners; RBAC keys off your role; and ABAC is the most granular, combining context like "Allow if department=Finance AND device=managed AND time=business hours." Two more ideas round this out:

- **Time-of-day restrictions** — access only during permitted windows (e.g., no logins between 10pm and 6am).
- **Least privilege** — the principle over all of them: every subject gets the **minimum** access needed to do its job, and nothing more.

> 🔑 **Key idea — the memory hook:** MAC = **labels** (system decides), DAC = **owner decides**, RBAC = **your role**, Rule-based = **conditions for everyone**, ABAC = **attributes/context**.

### Permission assignments and implications

You *can* assign permissions straight to individual users, but the better practice is to assign them to **groups/roles** instead — far easier to audit and revoke. Get this wrong and you invite **privilege creep**: as people change jobs over the years, they pile up access nobody ever removes. That quietly breaks least privilege and widens the blast radius if their account is ever compromised. Periodic **access reviews** are how you catch it.

### Single sign-on (SSO)

**SSO** lets a user authenticate **once** and then reach many applications without logging in again. It improves the user experience and, done well, security too — one strong, well-guarded login instead of dozens of weak ones. The common technologies behind it:

- **LDAP (Lightweight Directory Access Protocol)** — a protocol for querying and authenticating against a central **directory** of users and groups. Active Directory speaks LDAP. Think of it as the on-prem "phone book" that stores identities.
- **SAML (Security Assertion Markup Language)** — an **XML-based** standard for exchanging authentication and authorization data between an **Identity Provider (IdP)** and a **Service Provider (SP)**. It's the workhorse of enterprise web SSO.
- **OAuth 2.0** — an **authorization** framework that lets an app get delegated access to your resources *without* your password ("Allow this app to see your calendar"). Note the key point: OAuth is about **authorization/access delegation**, not identity. **OpenID Connect (OIDC)** is the identity layer built on top of OAuth to handle authentication.

> 📝 **Exam tip:** SAML = enterprise SSO (IdP↔SP, XML). OAuth = delegated **authorization** (API access; "log in with Google" adds OIDC on top). Don't confuse OAuth's *authorization* purpose with authentication.

### Federation

**Federation** extends SSO **across organizational boundaries** using a trust relationship. Your company (the IdP) vouches for your identity to a third-party service (the SP), so you log into a partner's or vendor's app with *your own* corporate credentials — no separate account to create. SAML and OIDC are the usual federation protocols.

### Interoperability

**Interoperability** is the ability of different IAM systems, vendors, and platforms to work together through open standards — LDAP, SAML, OAuth/OIDC, and SCIM for provisioning. Sticking to standards avoids vendor lock-in and lets a single identity work seamlessly across cloud, on-prem, and partner systems.

### Attestation

**Attestation** is the periodic **review and formal sign-off** that access rights are still correct. Managers "attest" that each of their people still needs the access they hold. It's the audit control that catches privilege creep and stale accounts, and it's often required for compliance (SOX, and others).

### Privileged Access Management (PAM)

**PAM** is specialized control over **high-power accounts** — admin, root, domain admin, service accounts. These are exactly the accounts attackers want most, so PAM tooling adds extra guardrails:

- **Just-in-time (JIT) permissions** — no standing admin rights. Access is elevated only for a short, approved window, then automatically revoked.
- **Password vaulting** — privileged passwords live in a secure vault and are **checked out** on demand. Admins never know or type the real password, and it's rotated after use.
- **Ephemeral credentials** — short-lived, single-use credentials (temporary tokens or certificates) that expire fast, so a stolen credential is worthless minutes later.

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

Here's the end-to-end flow for a federated SSO login using MFA — the pattern behind every "Log in with your company account" button.

1. **Provisioning (earlier):** HR onboards the user; IAM creates the identity in the directory and assigns role-based groups.
2. **Access request:** The user opens a cloud app (the **Service Provider**). The SP sees no active session.
3. **Redirect to IdP:** The SP redirects the browser to the organization's **Identity Provider** with a SAML authentication request.
4. **Authentication:** The IdP prompts for the password (**something you know**), then an MFA challenge — approve a push or tap a security key (**something you have**).
5. **Assertion issued:** On success, the IdP builds a signed **SAML assertion** (or OIDC token) that says "this user is authenticated and belongs to these groups."
6. **Authorization:** The SP validates the signature (that's the trust relationship at work), then applies its **access-control model** (RBAC/ABAC) to decide what the user can see and do.
7. **Session + SSO:** A session is established. Other federated apps reuse the same IdP session, so there's no re-login.
8. **Attestation & de-provisioning (ongoing):** Managers periodically attest to the access; on termination the identity is disabled, which invalidates all sessions.

The sequence diagram below traces the same conversation between the three parties.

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

Notice that the SP never sees your password. The IdP does the proving; the SP just trusts its signed word. That single idea is the heart of federation.

Zoom out and the three IAM pillars line up neatly, with a fourth step (keeping records) closing the loop:

```mermaid
flowchart LR
    A["Identification<br/>(claim identity)"] --> B["Authentication<br/>(prove it: MFA)"]
    B --> C["Authorization<br/>(MAC/DAC/RBAC/ABAC)"]
    C --> D["Accounting/Audit<br/>(logging + attestation)"]
```

---

## 4. Real-World Examples 🌍

**1. The Colonial Pipeline breach (2021).** Attackers got in through a single VPN account that had **no MFA** and a leaked password — and the account was a stale/legacy one still left enabled. The result was a fuel-supply shutdown across the US East Coast. This is the textbook case for two IAM controls: **MFA everywhere** and **de-provisioning unused accounts**.

**2. "Log in with Google" on a new app.** When you click that button, the app never sees your Google password. Google (the IdP) authenticates you and returns an **OIDC** token to the app. In one click you've used **federation + SSO + delegated authorization** together.

**3. A hospital's role-based access.** A nurse's account inherits the "Nurse" **role**, which grants read access to patient charts on their ward but not billing or pharmacy admin. When the nurse transfers to the ER, IAM simply swaps the role — instantly changing access without editing hundreds of individual permissions. That's **RBAC** solving privilege creep.

---

## 5. Tools of the Trade 🧰

**Directory / SSO / Federation platforms:** Microsoft Entra ID (Azure AD) and Active Directory, Okta, Ping Identity, Keycloak (open source). **PAM:** CyberArk, BeyondTrust, HashiCorp Vault. **Provisioning standard:** SCIM.

**LDAP query** — look up a user in a directory:
```bash
ldapsearch -x -H ldap://dc01.example.com -b "dc=example,dc=com" "(sAMAccountName=jdoe)"
# -x simple auth, -H server URL, -b search base, then the filter for the username
```

**Linux DAC file permissions** — the owner grants access at their discretion:
```bash
chmod 640 report.txt        # owner rw, group r, others none
setfacl -m u:bob:r report.txt   # discretionary ACL: give Bob read
```

**TOTP soft token** — the shared secret both sides use to generate the 6-digit code:
```
otpauth://totp/Example:jdoe?secret=JBSWY3DPEHPK3PXP&issuer=Example&digits=6&period=30
# scanned as a QR code by an authenticator app; code changes every 30s
```

**HashiCorp Vault — ephemeral credentials** (dynamic, short-lived DB creds):
```bash
vault read database/creds/readonly    # returns a username/password that auto-expires (TTL), then Vault revokes it
```

---

## 6. Hands-On / Practice 🧪 (Level 2)

> ⚠️ **Warning — scope:** do this only in a lab tenant/VM you own — a free Microsoft Entra ID / Okta developer tenant, or a local Keycloak container. Never test against production identity systems.

**Goal:** stand up SSO with MFA and least-privilege roles, then validate it. Chain these steps and adapt them to your chosen IdP.

1. **Provision identities:** In your lab IdP, create two users — `alice` and `bob`. Create two groups/roles: `viewers` and `admins`. Put `alice` in `admins` and `bob` in `viewers`. *(RBAC + provisioning.)*
2. **Enforce MFA:** Create a conditional-access/sign-in policy requiring a second factor (TOTP app or security key). Enroll `alice` with an authenticator app.
3. **Register a Service Provider:** Add a SAML or OIDC application (a Keycloak client, or a sample SP like a test relying-party site). Configure the trust: SP entity ID, ACS/redirect URL, and the IdP signing certificate.
4. **Map authorization:** Configure the app so the `admins` role can perform admin actions and `viewers` are read-only. *(This is your RBAC-to-app mapping.)*
5. **Test the happy path:** Log in as `alice` → password → MFA prompt → land in the app with admin rights. Confirm SSO by opening a *second* registered app without re-authenticating.
6. **Validation / negative test (required for Level 2):**
   - Log in as `bob` and confirm admin actions are **denied** (least privilege works).
   - Attempt `alice`'s login and **cancel the MFA prompt** — access must be refused (MFA enforced, not optional).
   - Inspect the assertion/token: decode the SAML response or the JWT (`jwt.io` for OIDC) and verify it carries the correct group/role claim and a valid signature.
7. **De-provision:** Disable `bob`, then confirm his existing session is invalidated and he cannot re-authenticate.

**Expected outcome:** `alice` gets seamless SSO plus admin; `bob` is read-only; MFA cannot be bypassed; a disabled account loses access. If any negative test *passes* when it should fail, you've found a misconfiguration to fix — and that's exactly the point of the validation step.

---

## 7. Pitfalls & Best Practices ⚠️

**Account lifecycle**
- ❌ Leaving ex-employee / orphaned accounts enabled. ✅ Automate de-provisioning from the HR source; disable immediately on termination.
- ❌ Privilege creep from role changes. ✅ Run periodic **access reviews / attestation**; assign access to roles, not individuals.

**Authentication & passwords**
- ❌ Treating password + PIN as MFA. ✅ Combine **different** factors.
- ❌ SMS as your only second factor (SIM-swap/interceptable). ✅ Prefer authenticator apps or **phishing-resistant security keys (FIDO2)**.
- ❌ Forced frequent rotation + complexity theater. ✅ Length + breach-list screening (NIST 800-63B); encourage password managers and passwordless.

**Authorization models**
- ❌ Making everyone an admin "to be safe." ✅ **Least privilege** by default; use JIT elevation.
- ❌ DAC sprawl where owners share everything. ✅ Prefer RBAC/ABAC for scale and auditability.

**Federation / SSO**
- ❌ Not validating SAML/OIDC signatures, or overly long-lived tokens → replay/token theft. ✅ Verify signatures, set short token lifetimes, enforce audience/issuer checks.
- ❌ SSO becomes a single point of failure. ✅ Protect the IdP with the strongest MFA and monitor it heavily.

**Privileged access**
- ❌ Standing admin rights and shared, never-rotated admin passwords. ✅ **PAM** with vaulting, JIT permissions, ephemeral credentials, and session recording.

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
- Manage the full **account lifecycle**: provision from an authoritative source, and **de-provision (disable) immediately** on departure to kill stale accounts.
- **MFA** = factors from *different* categories; **security keys (FIDO2)** are the phishing-resistant gold standard, and SMS is the weakest common second factor.
- Modern password guidance favors **length + breach screening + password managers/passwordless** over rotation-and-complexity theater.
- Know the access-control models cold: **MAC** (labels), **DAC** (owner), **RBAC** (role), **Rule-based** (conditions), **ABAC** (attributes) — all under **least privilege**.
- **SSO/federation** rely on **SAML** (XML, IdP↔SP) and **OAuth/OIDC** (delegated authorization + identity); **interoperability** comes from these open standards.
- **Attestation** reviews catch privilege creep; **PAM** (JIT, vaulting, ephemeral credentials) protects the admin accounts attackers hunt for.

**Further reading:** CompTIA SY0-701 Objective 4.6; NIST SP 800-63 (Digital Identity Guidelines, especially 800-63B on authentication); NIST SP 800-162 (ABAC); RFC 6749 (OAuth 2.0) and RFC 6750 (Bearer Tokens); OASIS SAML 2.0 specification.

> 📝 **Exam tip:** When a question gives you a scenario, first decide whether it's about **authentication** (proving identity — factors, MFA, SSO login) or **authorization** (what's permitted — MAC/DAC/RBAC/ABAC, least privilege). Sorting it into the right pillar eliminates half the wrong answers instantly.
