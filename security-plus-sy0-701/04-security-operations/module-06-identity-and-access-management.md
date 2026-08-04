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

Every secure system has to answer three questions about you, in order: **Who are you? Can you prove it? What are you allowed to do?** That is all **Identity and Access Management (IAM)** is — the plumbing and rules that answer those three questions consistently for every person, device, and service in an organization.

Think of a big office building. Before you start, HR creates your badge and puts your name in the directory (**provisioning**). Each morning you tap that badge at the door and it checks you are really you (**authentication**). The badge only opens *certain* doors — you can get into the marketing floor but not the server room (**authorization**). When you quit, security deactivates the badge the same day so you can never walk back in (**de-provisioning**). If someone needs one-time access to the vault, they sign out a temporary key from the front desk and hand it back an hour later (**privileged access management**).

IAM is exactly that badge system, but for computers, applications, and cloud services. And it matters enormously: most modern breaches don't involve breaking encryption — they involve a stolen password, a forgotten admin account, or over-broad permissions. Attackers "log in" far more often than they "break in."

> 🔑 **Key idea:** IAM is built on three pillars — **Identification** (claiming who you are), **Authentication** (proving it), and **Authorization** (what you may do once proven). Keep these three separate in your head; the exam constantly tests which one a given control belongs to.

---

## 2. Core Concepts 📚

> 📺 **Watch this topic —** [Identity and Access Management (Professor Messer 4.6)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/identity-and-access-management-sy0-701/)

### Provisioning and de-provisioning user accounts
**Provisioning** is creating an identity and granting it the access it needs — a new hire gets an account, an email box, group memberships, and application entitlements. **De-provisioning** is the reverse: disabling or deleting the account and revoking access when someone leaves or changes roles. The whole cradle-to-grave process is the **account lifecycle** (Joiner–Mover–Leaver, or JML).

The single most common IAM failure is **stale accounts** — orphaned accounts of ex-employees that were never de-provisioned. They are prime targets because nobody is watching them. Best practice is to tie provisioning/de-provisioning to an authoritative source (the HR system) so accounts are created and killed automatically.

> ⚠️ **Warning:** On termination, **disable first, delete later**. Disabling instantly cuts access while preserving the account for audits, encrypted-file recovery, and forensics.

### Identity proofing
**Identity proofing** is verifying that a person is who they claim to be *before* you ever issue them an identity. It happens at enrollment, not at every login. Examples: checking a government ID during onboarding, a bank matching your SSN and address, or a video verification call. Weak proofing means an attacker can get a legitimate identity issued to them — no amount of strong authentication fixes a bad enrollment.

### Authentication factors
Authentication proves a claimed identity using one or more **factors**. There are three classic factor *types*, plus two attributes:

| Factor | Meaning | Examples |
|--------|---------|----------|
| **Something you know** | Knowledge | Password, PIN, security question |
| **Something you have** | Possession | Phone, smart card, security key, token |
| **Something you are** | Inherence (biometric) | Fingerprint, face, iris, voice |
| *Somewhere you are* | Location attribute | GPS/IP geolocation, geofencing |
| *Something you do* | Behavior attribute | Typing rhythm, gait, signature dynamics |

> 📝 **Exam tip:** A password + a PIN is **NOT** multifactor — both are "something you know." True **MFA** combines factors from *different* categories.

### Multifactor authentication (MFA)

> 📺 **Watch this topic —** [Multifactor Authentication (Professor Messer 4.6)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/multifactor-authentication-sy0-701/)

**MFA** requires two or more factors from **different** categories, so a stolen password alone is useless.

**Implementations:**
- **Biometrics** — fingerprint, facial, retina/iris, voice. Convenient but not secret (you leave fingerprints everywhere) and unchangeable if compromised.
- **Hard authentication tokens** — dedicated physical devices (a key-fob showing a rotating 6-digit code, a smart card).
- **Soft authentication tokens** — an app (Google Authenticator, Microsoft Authenticator) generating **TOTP** (time-based one-time passwords) on your phone; no separate hardware.
- **Security keys** — physical USB/NFC keys using **FIDO2/WebAuthn** (e.g., YubiKey). The strongest common factor because they are phishing-resistant: the key cryptographically binds to the real site and won't respond to a fake one.

### Password concepts

> 📺 **Watch this topic —** [Password Security (Professor Messer 4.6)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/password-security-sy0-701/)

- **Best practices** — modern guidance (aligned with NIST SP 800-63B) favors **length over complexity**, screening new passwords against **breach/blocklists**, and *not* forcing periodic rotation unless there's evidence of compromise. Old-school "change every 90 days + 3 symbols" rules push users toward weak, predictable patterns.
- **Password managers** — software vaults that generate and store a unique strong password per site behind one master password, removing password reuse (the root cause of credential-stuffing).
- **Passwordless authentication** — eliminating the password entirely, replacing it with biometrics, security keys, or passkeys (FIDO2). Nothing to phish, reuse, or steal from a database.

### Access controls (authorization models)

> 📺 **Watch this topic —** [Access Controls (Professor Messer 4.6)](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/access-controls-sy0-701/)

Once authenticated, **authorization** decides what you may do. The models:

- **Mandatory Access Control (MAC)** — the *system/OS* enforces access based on **security labels/clearances** set by a central authority. Users cannot change permissions. Rigid and high-assurance; used by military/government (e.g., SELinux). "Top Secret" data is only visible to "Top Secret" clearance.
- **Discretionary Access Control (DAC)** — the **resource owner** decides who gets access (the checkbox "Share this file with Bob"). Flexible but error-prone; standard Windows/Linux file permissions.
- **Role-Based Access Control (RBAC)** — access is granted to **roles/job functions**, and users inherit permissions by being assigned a role ("Accountant," "HR Admin"). Scales well in enterprises.
- **Rule-Based Access Control** — access driven by **global rules/conditions** on the system, often ACLs on a firewall ("block all traffic on port 23"). Applies to everyone the same way, regardless of identity.
- **Attribute-Based Access Control (ABAC)** — the most granular: decisions combine **attributes** of the user, resource, action, and environment ("Allow if department=Finance AND device=managed AND time=business hours"). Powerful for dynamic, context-aware access.
- **Time-of-day restrictions** — access only during permitted windows (e.g., no logins 10pm–6am).
- **Least privilege** — the overarching principle: every subject gets the **minimum** access needed to do its job, and nothing more.

> 🔑 **Key idea — the memory hook:** MAC = **labels** (system decides), DAC = **owner decides**, RBAC = **your role**, Rule-based = **conditions for everyone**, ABAC = **attributes/context**.

### Permission assignments and implications
Permissions can be assigned directly to users, but best practice assigns them to **groups/roles** instead — easier to audit and revoke. The *implication* of sloppy assignment is **privilege creep**: as employees move roles over years, they accumulate access nobody ever removes, quietly violating least privilege and expanding the blast radius of a compromised account. Periodic **access reviews** catch this.

### Single sign-on (SSO)
**SSO** lets a user authenticate **once** and then access many applications without logging in again. It improves user experience and, done right, security (one strong, well-guarded login instead of dozens of weak ones). Common technologies:

- **LDAP (Lightweight Directory Access Protocol)** — a protocol for querying and authenticating against a central **directory** of users/groups (Active Directory speaks LDAP). It's the on-prem "phone book" that stores identities.
- **SAML (Security Assertion Markup Language)** — an **XML-based** standard for exchanging authentication/authorization data between an **Identity Provider (IdP)** and a **Service Provider (SP)**. The workhorse of enterprise web SSO.
- **OAuth 2.0** — an **authorization** framework that lets an app get delegated access to your resources *without* your password ("Allow this app to see your calendar"). Note: OAuth is about **authorization/access delegation**, not identity. **OpenID Connect (OIDC)** is the identity layer built on top of OAuth for authentication.

> 📝 **Exam tip:** SAML = enterprise SSO (IdP↔SP, XML). OAuth = delegated **authorization** (API access, "log in with Google" uses OIDC on top). Don't confuse OAuth's *authorization* purpose with authentication.

### Federation
**Federation** extends SSO **across organizational boundaries** using a trust relationship. Your company (the IdP) vouches for your identity to a third-party service (the SP), so you log into a partner's or vendor's app with *your own* corporate credentials — no separate account. SAML and OIDC are the common federation protocols.

### Interoperability
**Interoperability** is the ability of different IAM systems, vendors, and platforms to work together via open standards (LDAP, SAML, OAuth/OIDC, SCIM for provisioning). Sticking to standards avoids vendor lock-in and lets a single identity work seamlessly across cloud, on-prem, and partner systems.

### Attestation
**Attestation** is the periodic **review and formal sign-off** that access rights are still correct and appropriate — managers "attest" that each of their people still needs the access they have. It's the audit control that catches privilege creep and stale accounts, often required for compliance (SOX, etc.).

### Privileged Access Management (PAM)
**PAM** is specialized control over **high-power accounts** (admin, root, domain admin, service accounts) — the accounts attackers want most. PAM tooling adds:
- **Just-in-time (JIT) permissions** — no standing admin rights; access is elevated only for a short, approved window, then automatically revoked.
- **Password vaulting** — privileged passwords are stored in a secure vault and **checked out** on demand; admins never know or type the real password, and it's rotated after use.
- **Ephemeral credentials** — short-lived, single-use credentials (temporary tokens/certificates) that expire quickly, so a stolen credential is worthless minutes later.

---

## 3. How It Works (Step by Step) ⚙️

Here's the end-to-end flow for a federated SSO login using MFA — the pattern behind "Log in with your company account."

1. **Provisioning (earlier):** HR onboards the user; IAM creates the identity in the directory and assigns role-based groups.
2. **Access request:** The user opens a cloud app (the **Service Provider**). The SP sees no active session.
3. **Redirect to IdP:** The SP redirects the browser to the organization's **Identity Provider** with a SAML authentication request.
4. **Authentication:** The IdP prompts for the password (**something you know**), then an MFA challenge — e.g., approve a push or tap a security key (**something you have**).
5. **Assertion issued:** On success, the IdP builds a signed **SAML assertion** (or OIDC token) stating "this user is authenticated and belongs to these groups."
6. **Authorization:** The SP validates the signature (trust relationship), then applies its **access-control model** (RBAC/ABAC) to decide what the user can see/do.
7. **Session + SSO:** A session is established. Other federated apps reuse the same IdP session — no re-login.
8. **Attestation & de-provisioning (ongoing):** Managers periodically attest to the access; on termination the identity is disabled, invalidating all sessions.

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

The three IAM pillars map cleanly onto this flow:

```mermaid
flowchart LR
    A["Identification<br/>(claim identity)"] --> B["Authentication<br/>(prove it: MFA)"]
    B --> C["Authorization<br/>(MAC/DAC/RBAC/ABAC)"]
    C --> D["Accounting/Audit<br/>(logging + attestation)"]
```

---

## 4. Real-World Examples 🌍

**1. The Colonial Pipeline breach (2021).** Attackers got in through a single VPN account that had **no MFA** and a leaked password (the account was also a stale/legacy account still enabled). The result was a fuel-supply shutdown across the US East Coast. This is the textbook case for two IAM controls: **MFA everywhere** and **de-provisioning unused accounts**.

**2. "Log in with Google" on a new app.** When you click that button, the app never sees your Google password. Google (the IdP) authenticates you and returns an **OIDC** token to the app; you've just used **federation + SSO + delegated authorization** in one click.

**3. A hospital's role-based access.** A nurse's account inherits the "Nurse" **role**, granting read access to patient charts on their ward but not billing or pharmacy admin. When the nurse transfers to the ER, IAM swaps the role — instantly changing access without editing hundreds of individual permissions. This is **RBAC** solving privilege creep.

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

> Safety/scope: do this only in a lab tenant/VM you own — a free Microsoft Entra ID / Okta developer tenant, or a local Keycloak container. Never test against production identity systems.

**Goal:** stand up SSO with MFA and least-privilege roles, then validate it. Chain these steps and adapt to your chosen IdP:

1. **Provision identities:** In your lab IdP, create two users — `alice` and `bob`. Create two groups/roles: `viewers` and `admins`. Put `alice` in `admins`, `bob` in `viewers`. *(RBAC + provisioning.)*
2. **Enforce MFA:** Create a conditional-access/sign-in policy requiring a second factor (TOTP app or security key). Enroll `alice` with an authenticator app.
3. **Register a Service Provider:** Add a SAML or OIDC application (Keycloak client, or a sample SP like a test relying-party site). Configure the trust: SP entity ID, ACS/redirect URL, and the IdP signing certificate.
4. **Map authorization:** Configure the app so the `admins` role can perform admin actions and `viewers` are read-only. *(This is your RBAC-to-app mapping.)*
5. **Test the happy path:** Log in as `alice` → password → MFA prompt → land in the app with admin rights. Confirm SSO by opening a *second* registered app without re-authenticating.
6. **Validation / negative test (required for Level 2):**
   - Log in as `bob` and confirm admin actions are **denied** (least privilege works).
   - Attempt `alice`'s login and **cancel the MFA prompt** — access must be refused (MFA enforced, not optional).
   - Inspect the assertion/token: decode the SAML response or the JWT (`jwt.io` for OIDC) and verify it carries the correct group/role claim and a valid signature.
7. **De-provision:** Disable `bob`, then confirm his existing session is invalidated / he cannot re-authenticate.

**Expected outcome:** `alice` gets seamless SSO + admin; `bob` is read-only; MFA cannot be bypassed; a disabled account loses access. If any negative test *passes* when it should fail, you have a misconfiguration to fix — that's the point of the validation step.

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
- ❌ Everyone an admin "to be safe." ✅ **Least privilege** by default; use JIT elevation.
- ❌ DAC sprawl where owners share everything. ✅ Prefer RBAC/ABAC for scale and auditability.

**Federation / SSO**
- ❌ Not validating SAML/OIDC signatures, or overly long-lived tokens → replay/token theft. ✅ Verify signatures, set short token lifetimes, enforce audience/issuer checks.
- ❌ SSO becomes a single point of failure. ✅ Protect the IdP with the strongest MFA and monitor it heavily.

**Privileged access**
- ❌ Standing admin rights and shared, never-rotated admin passwords. ✅ **PAM** with vaulting, JIT permissions, ephemeral credentials, and session recording.

---

## 8. Key Terms 🔑

**IAM** — Identity and Access Management; the discipline of managing identities, authentication, and authorization.
**Provisioning / De-provisioning** — creating vs. revoking accounts and access across the account lifecycle (JML).
**Identity proofing** — verifying a person's real-world identity before issuing them a digital identity.
**Authentication factor** — a category of proof: something you know / have / are (plus somewhere you are, something you do).
**MFA** — Multifactor Authentication; two or more factors from *different* categories.
**TOTP** — Time-based One-Time Password; the rotating code from a soft token app.
**FIDO2 / WebAuthn** — standard behind phishing-resistant hardware security keys and passkeys.
**Passwordless** — authentication that removes the password entirely (biometrics, keys, passkeys).
**MAC** — Mandatory Access Control; access by system-enforced security labels/clearances.
**DAC** — Discretionary Access Control; the resource owner grants access.
**RBAC** — Role-Based Access Control; permissions attached to roles/job functions.
**Rule-Based Access Control** — access governed by global conditions/rules applied to everyone.
**ABAC** — Attribute-Based Access Control; decisions from user/resource/action/environment attributes.
**Least privilege** — grant only the minimum access needed.
**Privilege creep** — accumulation of unnecessary access over time.
**SSO** — Single Sign-On; authenticate once, access many apps.
**LDAP** — protocol for querying/authenticating against a directory (e.g., Active Directory).
**SAML** — XML standard for federated SSO between an IdP and SP.
**OAuth 2.0** — delegated *authorization* framework; **OIDC** adds authentication on top.
**IdP / SP** — Identity Provider (vouches for identity) / Service Provider (relying app).
**Federation** — extending SSO across organizational trust boundaries.
**Interoperability** — different IAM systems working together via open standards.
**Attestation** — periodic formal review/sign-off that access is still appropriate.
**PAM** — Privileged Access Management; controlling high-power accounts.
**JIT permissions** — just-in-time, time-limited privilege elevation.
**Password vaulting** — secure storage and check-out of privileged passwords.
**Ephemeral credentials** — short-lived, auto-expiring credentials.

---

## 9. Summary & Takeaways ✅

- IAM answers three questions in order: **who are you (identification)**, **prove it (authentication)**, **what may you do (authorization)** — keep them distinct.
- Manage the full **account lifecycle**: provision from an authoritative source, and **de-provision (disable) immediately** on departure to kill stale accounts.
- **MFA** = factors from *different* categories; **security keys (FIDO2)** are the phishing-resistant gold standard, and SMS is the weakest common second factor.
- Modern password guidance favors **length + breach screening + password managers/passwordless** over rotation-and-complexity theater.
- Know the access-control models cold: **MAC** (labels), **DAC** (owner), **RBAC** (role), **Rule-based** (conditions), **ABAC** (attributes) — all under **least privilege**.
- **SSO/federation** rely on **SAML** (XML, IdP↔SP) and **OAuth/OIDC** (delegated authorization + identity); **interoperability** comes from these open standards.
- **Attestation** reviews catch privilege creep; **PAM** (JIT, vaulting, ephemeral credentials) protects the admin accounts attackers hunt for.

**Further reading:** CompTIA SY0-701 Objective 4.6; NIST SP 800-63 (Digital Identity Guidelines, esp. 800-63B on authentication); NIST SP 800-162 (ABAC); RFC 6749 (OAuth 2.0) and RFC 6750 (Bearer Tokens); OASIS SAML 2.0 specification.

> 📝 **Exam tip:** When a question gives you a scenario, first decide whether it's about **authentication** (proving identity — factors, MFA, SSO login) or **authorization** (what's permitted — MAC/DAC/RBAC/ABAC, least privilege). Sorting into the right pillar eliminates half the wrong answers instantly.
