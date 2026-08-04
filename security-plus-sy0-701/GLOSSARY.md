# Glossary — CompTIA Security+ (SY0-701)

A quick-reference glossary of core terms across all five SY0-701 domains, written in plain English for beginners.

## A

**ABAC (Attribute-Based Access Control)** — An access model that grants or denies access by evaluating attributes of the user, resource, action, and environment (e.g., department, time of day, device). It allows highly granular, policy-driven decisions beyond simple role membership.

**Access Control** — The set of mechanisms that decide who or what is allowed to view or use resources in a system. It combines authentication (proving identity) with authorization (granting the right level of access).

**Air Gap** — A physical isolation technique where a system or network has no connection to unsecured networks like the internet. It protects critical systems by making remote attacks nearly impossible without physical access.

**Asymmetric Encryption** — Encryption that uses a mathematically linked key pair: a public key to encrypt (or verify) and a private key to decrypt (or sign). It enables secure communication between parties who have never shared a secret in advance.

**AAA (Authentication, Authorization, and Accounting)** — A framework describing three security functions: verifying identity, granting appropriate permissions, and logging what users do. Protocols like RADIUS and TACACS+ implement AAA.

**ALE (Annualized Loss Expectancy)** — The expected cost of a specific risk over one year, calculated as SLE multiplied by ARO. It helps prioritize which risks are worth spending money to mitigate.

**ARO (Annualized Rate of Occurrence)** — The estimated number of times a specific incident is expected to happen in a single year. It is a key input for calculating annualized loss expectancy.

## B

**BEC (Business Email Compromise)** — A scam where attackers impersonate an executive or trusted partner via email to trick employees into transferring money or sensitive data. It relies on social engineering rather than malware.

**BPA (Business Partners Agreement)** — A contract between two companies entering a business partnership that defines responsibilities, profit sharing, and expectations. It sets the legal and operational ground rules for the relationship.

**Botnet** — A network of compromised devices controlled remotely by an attacker, often used to launch DDoS attacks or send spam. Each infected device, called a bot, follows commands from a command-and-control server.

**Brute Force Attack** — An attack that tries many possible passwords or keys until the correct one is found. It can be slowed by account lockouts, rate limiting, and strong password policies.

## C

**CA (Certificate Authority)** — A trusted entity that issues and signs digital certificates, vouching that a public key belongs to a named subject. Browsers and systems trust certificates that chain up to a recognized CA.

**Certificate** — A digital document that binds a public key to an identity (such as a website or person) and is signed by a Certificate Authority. It enables encrypted, authenticated communication like HTTPS.

**Chain of Custody** — The documented, unbroken record of who handled a piece of evidence, when, and why. It ensures digital evidence remains trustworthy and admissible in legal proceedings.

**CIA Triad (Confidentiality, Integrity, Availability)** — The three core goals of information security: keeping data secret, keeping it accurate and unaltered, and keeping it accessible when needed. Nearly every security control supports at least one of these.

**Compensating Control** — An alternative safeguard used when a primary control is not feasible, providing a similar level of protection. For example, extra monitoring might compensate when a required patch cannot be applied.

**Control Category** — A grouping of security controls by how they are implemented: technical, managerial, operational, or physical. Categories help organizations balance the different means of protecting assets.

**Control Type** — A classification of security controls by the function they perform, such as preventive, detective, corrective, deterrent, compensating, and directive. Knowing the type clarifies whether a control stops, spots, or fixes a problem.

**Containerization** — Packaging an application with its dependencies into a lightweight, isolated unit that runs consistently across environments. Containers share the host operating system kernel, making them faster and smaller than full virtual machines.

**CRL (Certificate Revocation List)** — A published list of certificates that a Certificate Authority has revoked before their expiration. Clients check it to avoid trusting certificates that are no longer valid.

**CSR (Certificate Signing Request)** — A file containing a public key and identity details that an applicant sends to a Certificate Authority to request a signed certificate. The private key stays with the requester and is never included.

**CVE (Common Vulnerabilities and Exposures)** — A standardized identifier assigned to a publicly known security flaw, such as CVE-2021-44228. It gives everyone a common reference to discuss and track a specific vulnerability.

**CVSS (Common Vulnerability Scoring System)** — A standardized scoring method that rates the severity of a vulnerability from 0 to 10. It helps organizations prioritize which flaws to fix first.

## D

**DAC (Discretionary Access Control)** — An access model where the owner of a resource decides who can access it and what they can do. It is flexible but can lead to inconsistent or overly permissive permissions.

**Data at Rest** — Data stored on a device or medium, such as a hard drive, database, or backup tape. It is typically protected with encryption and access controls.

**Data Classification** — The practice of labeling data by sensitivity level (e.g., public, internal, confidential, restricted) to determine how it must be handled. Classification drives which security controls apply to each type of data.

**Data in Transit** — Data actively moving across a network, such as an email being sent or a web request. It is protected with encryption protocols like TLS to prevent interception.

**Data in Use** — Data currently being processed in memory or by an application. It is the hardest state to protect and may use techniques like memory encryption or confidential computing.

**DDoS (Distributed Denial-of-Service)** — An attack that overwhelms a target with traffic from many compromised systems at once, making it unavailable to legitimate users. The distributed nature makes it hard to block by simply filtering one source.

**Digital Signature** — A value created by encrypting a message's hash with the sender's private key, proving who sent it and that it was not altered. Recipients verify it using the sender's public key.

**DLP (Data Loss Prevention)** — Technology that detects and blocks sensitive data from leaving an organization through channels like email, USB drives, or cloud uploads. It enforces policies based on data content and classification.

**Due Care** — The ongoing effort an organization makes to protect its assets and act responsibly, like maintaining controls and monitoring systems. It shows the organization is exercising reasonable, continuous prudence.

**Due Diligence** — The investigation and research done before making a decision, such as vetting a vendor's security posture before signing a contract. It is the homework that informs responsible action.

## E

**EDR (Endpoint Detection and Response)** — Security software on endpoints that continuously monitors for suspicious activity, records it, and enables investigation and automated response. It goes beyond traditional antivirus by focusing on behavior and threat hunting.

**Encryption** — The process of converting readable data into an unreadable form using an algorithm and a key, so only authorized parties can decrypt it. It protects confidentiality of data at rest and in transit.

## F

**Firewall** — A device or software that filters network traffic based on rules, allowing or blocking connections to protect a network segment. It is a foundational control for separating trusted and untrusted networks.

## G

**GDPR (General Data Protection Regulation)** — A European Union regulation that governs how organizations collect, process, and protect the personal data of EU residents. It imposes strict consent, transparency, and breach-notification requirements with large fines for violations.

**Governance** — The framework of policies, roles, and oversight that directs and controls how an organization manages security and risk. It ensures security efforts align with business goals and legal obligations.

## H

**Hashing** — A one-way function that turns input data into a fixed-length string (a hash) that cannot be reversed back to the original. It is used to verify integrity and to store passwords safely.

**HIPAA (Health Insurance Portability and Accountability Act)** — A U.S. law that sets standards for protecting sensitive patient health information. Healthcare organizations must safeguard this data and report breaches.

**HSM (Hardware Security Module)** — A dedicated, tamper-resistant hardware device that generates, stores, and manages cryptographic keys. It offloads sensitive crypto operations so keys never leave the secure hardware.

**Honeypot** — A decoy system deliberately made to look attractive to attackers so their activity can be observed and studied. It helps detect threats and divert attention from real assets.

## I

**IaC (Infrastructure as Code)** — Managing and provisioning infrastructure using machine-readable configuration files instead of manual setup. It makes deployments repeatable, version-controlled, and easier to audit.

**Incident Response Lifecycle** — The structured process for handling security incidents, commonly defined as preparation, detection and analysis, containment, eradication, recovery, and lessons learned. Following it helps organizations respond consistently and improve over time.

**Integrity** — The assurance that data has not been altered or tampered with, whether accidentally or maliciously. It is verified using techniques like hashing and digital signatures.

**IPS (Intrusion Prevention System)** — A security tool that monitors network or system activity for malicious behavior and actively blocks it in real time. Unlike a passive detection system, it can stop an attack in progress.

## J

**Jump Server** — A hardened, monitored host that administrators connect to first before accessing sensitive systems in a protected network segment. It creates a single controlled entry point that is easier to secure and audit.

## L

**LDAP (Lightweight Directory Access Protocol)** — A protocol for querying and modifying directory services that store users, groups, and resources, such as Active Directory. It is commonly used for centralized authentication and lookups.

**Least Privilege** — The principle that users, processes, and systems should have only the minimum access needed to do their job. Limiting privileges reduces the damage a compromised account or insider can cause.

## M

**MAC (Mandatory Access Control)** — An access model where the system enforces access based on security labels and clearances, and users cannot override the rules. It is common in high-security environments like military and government systems.

**Malware** — Malicious software designed to harm, exploit, or gain unauthorized access to systems. Common types include viruses, worms, trojans, ransomware, spyware, and rootkits.

**MDM (Mobile Device Management)** — Software that lets an organization enforce security policies, deploy apps, and remotely wipe or lock mobile devices. It is central to securing smartphones and tablets, especially in BYOD environments.

**MFA (Multifactor Authentication)** — An authentication method requiring two or more different types of evidence, such as a password plus a phone code. It greatly reduces the risk of account compromise from stolen passwords alone.

**MOU (Memorandum of Understanding)** — A non-binding document that outlines a mutual understanding or intent between parties before a formal contract. It signals agreement on goals without creating strict legal obligations.

**MSA (Master Service Agreement)** — An overarching contract that sets general terms and conditions between parties, so future work can be added with shorter statements of work. It streamlines ongoing business relationships.

**MTBF (Mean Time Between Failures)** — The average time a repairable system operates before it fails. A higher value indicates greater reliability.

**MTTR (Mean Time to Repair)** — The average time it takes to fix a failed system and restore it to service. A lower value indicates faster recovery and better operational resilience.

## N

**NAC (Network Access Control)** — Technology that enforces security policies on devices before allowing them onto a network, checking things like patch level and antivirus status. Noncompliant devices can be blocked or placed in a restricted segment.

**NDA (Non-Disclosure Agreement)** — A legal contract in which parties agree to keep specified information confidential. It protects trade secrets and sensitive data shared during a business relationship.

**NGFW (Next-Generation Firewall)** — An advanced firewall that adds deep packet inspection, application awareness, and intrusion prevention on top of traditional port and protocol filtering. It can make security decisions based on the actual application and content, not just addresses.

## O

**OAuth (Open Authorization)** — An open standard that lets an application access resources on a user's behalf without sharing the user's password. It is widely used for "log in with" and API access delegation.

**OCSP (Online Certificate Status Protocol)** — A protocol that lets clients check in real time whether a specific certificate has been revoked. It is a faster, more targeted alternative to downloading a full revocation list.

**On-Path Attack** — An attack where the adversary secretly positions themselves between two communicating parties to intercept or alter traffic. Formerly called a man-in-the-middle attack, it threatens both confidentiality and integrity.

## P

**PAM (Privileged Access Management)** — A set of tools and practices for securing, controlling, and monitoring accounts with elevated permissions. It often includes credential vaulting, session recording, and just-in-time access.

**PCI-DSS (Payment Card Industry Data Security Standard)** — A security standard that organizations handling credit card data must follow to protect cardholder information. It defines requirements for network security, encryption, access control, and monitoring.

**Phishing** — A social engineering attack that uses fraudulent emails or messages to trick people into revealing credentials or clicking malicious links. It is one of the most common initial attack vectors.

**Pharming** — An attack that redirects users from a legitimate website to a fraudulent one, often by poisoning DNS records or a hosts file. Victims can be fooled even when they type the correct address.

**PKI (Public Key Infrastructure)** — The system of hardware, software, policies, and Certificate Authorities that manages digital certificates and public-key encryption. It enables trusted, encrypted communication at scale.

**Policy** — A high-level, mandatory statement of management's intent and rules for security, such as "all data must be encrypted." Policies define the "what" and "why," while standards and procedures fill in the details.

**Procedure** — A detailed, step-by-step set of instructions for carrying out a specific task in a consistent way. Procedures explain exactly "how" to implement what a policy requires.

## R

**Ransomware** — Malware that encrypts a victim's files or systems and demands payment for the decryption key. It can cripple operations and is often spread through phishing or exploited vulnerabilities.

**RBAC (Role-Based Access Control)** — An access model that assigns permissions to roles, and users receive permissions by being placed in the appropriate role. It simplifies administration in organizations where many people share the same job functions.

**Risk Appetite** — The amount and type of risk an organization is willing to accept in pursuit of its objectives. It guides decisions about which risks to mitigate, transfer, avoid, or accept.

**RPO (Recovery Point Objective)** — The maximum amount of data, measured in time, an organization can afford to lose in a disruption. It determines how frequently backups must be taken.

**RTO (Recovery Time Objective)** — The maximum acceptable length of time a system or process can be down before it must be restored. It drives decisions about backup, redundancy, and disaster recovery investments.

## S

**Salting** — Adding a unique random value to each password before hashing it, so identical passwords produce different hashes. It defends against precomputed attacks like rainbow tables.

**SAML (Security Assertion Markup Language)** — An XML-based standard for exchanging authentication and authorization data between an identity provider and a service provider. It is a common enabler of single sign-on for web applications.

**SASE (Secure Access Service Edge)** — A cloud-delivered model that combines networking (like SD-WAN) and security services (like secure web gateway, CASB, and zero trust) into one platform. It secures users and devices wherever they connect from.

**SCAP (Security Content Automation Protocol)** — A set of standards that lets security tools automatically check systems for compliance and known vulnerabilities. It enables consistent, machine-readable security assessments.

**SD-WAN (Software-Defined Wide Area Network)** — A technology that uses software to intelligently route traffic across multiple network links between sites. It improves performance and reduces cost compared to traditional WAN circuits.

**SDN (Software-Defined Networking)** — An approach that separates the network's control logic from the underlying hardware, letting administrators manage traffic centrally through software. It makes networks more programmable and adaptable.

**SIEM (Security Information and Event Management)** — A platform that collects, correlates, and analyzes log and event data from across an environment to detect and alert on threats. It gives security teams centralized visibility for monitoring and investigation.

**Smishing** — A phishing attack delivered through SMS text messages, tricking recipients into clicking links or revealing information. The name combines "SMS" and "phishing."

**SLA (Service Level Agreement)** — A contract that defines the expected level of service, such as uptime or response time, and the consequences if it is not met. It sets measurable performance commitments between a provider and customer.

**SLE (Single Loss Expectancy)** — The expected monetary loss from a single occurrence of a specific risk, calculated as asset value multiplied by exposure factor. It is a building block for annualized loss calculations.

**SOAR (Security Orchestration, Automation, and Response)** — A platform that automates and coordinates security tasks and incident response using predefined playbooks. It reduces manual work and speeds up responses to common threats.

**Social Engineering** — Manipulating people into revealing information or performing actions that compromise security, rather than attacking technology directly. Phishing, pretexting, and impersonation are common examples.

**SQLi (SQL Injection)** — An attack that inserts malicious SQL code into an application's input to manipulate its database. It can let attackers read, modify, or delete data, and is prevented with parameterized queries.

**SSO (Single Sign-On)** — An authentication scheme that lets a user log in once and access multiple applications without signing in again. It improves user experience and centralizes authentication control.

**Standard** — A mandatory requirement that specifies how a policy must be implemented, such as "use AES-256 for encryption." Standards make policies enforceable and consistent.

**Symmetric Encryption** — Encryption that uses the same secret key to both encrypt and decrypt data. It is fast and efficient but requires a secure way to share the key between parties.

## T

**TACACS+ (Terminal Access Controller Access-Control System Plus)** — A protocol that provides centralized authentication, authorization, and accounting, commonly used for administering network devices. It separates these three functions and encrypts the full session payload.

**Threat Actor** — Any individual or group that carries out or intends to carry out malicious activity against systems or data. Types include nation-states, organized crime, hacktivists, insiders, and script kiddies.

**TOCTOU (Time-of-Check to Time-of-Use)** — A race-condition flaw where the state of a resource changes between when it is checked and when it is used. Attackers exploit this gap to bypass security checks.

**TPM (Trusted Platform Module)** — A dedicated chip on a device's motherboard that securely stores cryptographic keys and supports features like disk encryption and boot integrity checks. Keys generated in the TPM never leave it in plaintext.

**Typosquatting** — Registering domain names that are common misspellings of legitimate sites to trap users who mistype a URL. These lookalike sites are often used for phishing or malware delivery.

## U

**UTM (Unified Threat Management)** — A single appliance or platform that bundles multiple security functions such as firewall, antivirus, intrusion prevention, and content filtering. It simplifies security management, especially for smaller organizations.

## V

**Virtual Machine (VM) Escape** — An attack where malicious code breaks out of a guest virtual machine to access the host or other VMs. It undermines the isolation that virtualization is supposed to provide.

**Vishing** — A phishing attack conducted over voice calls, where the attacker impersonates a trusted party to extract information or money. The name combines "voice" and "phishing."

**Vulnerability** — A weakness in a system, process, or control that a threat could exploit to cause harm. Managing vulnerabilities involves finding, prioritizing, and remediating them.

## W

**WAF (Web Application Firewall)** — A security device or service that inspects and filters HTTP traffic to and from web applications. It protects against attacks like SQL injection and cross-site scripting.

## X

**XDR (Extended Detection and Response)** — A security approach that unifies detection and response across multiple layers such as endpoints, networks, email, and cloud. It correlates data across sources to catch threats that single-layer tools might miss.

**XSS (Cross-Site Scripting)** — A web vulnerability where an attacker injects malicious scripts into pages viewed by other users. It can steal session cookies, deface pages, or redirect victims, and is prevented by proper input validation and output encoding.

## Z

**Zero Trust** — A security model built on the principle "never trust, always verify," requiring continuous authentication and authorization for every access request regardless of network location. It assumes no user or device is trustworthy by default.

**Zero-Day** — A vulnerability that is unknown to the vendor and has no available patch, leaving systems exposed until a fix is released. Attacks exploiting these flaws are especially dangerous because defenders have had no time to prepare.
