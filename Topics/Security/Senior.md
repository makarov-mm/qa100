# Security Senior Interview Questions

Lead security architecture and risk decisions, balance controls with delivery, and prepare an organization for incidents.

## Question 001

### Question
How do you prioritize security work with limited resources?

### Answer
Identify the most valuable assets and the most likely attack paths, then rank findings by exploitability, exposure, and impact rather than raw severity scores. Fix systemic issues that remove whole classes of bugs, such as secure defaults in shared libraries, before chasing individual findings.

## Question 002

### Question
How do you design an identity architecture for a growing company?

### Answer
Centralize workforce identity in one identity provider with SSO and phishing-resistant MFA, automate joiner-mover-leaver provisioning with SCIM, use OIDC for applications, separate customer identity from workforce identity, and use workload identities for services. Review privileged access regularly.

## Question 003

### Question
What is privileged access management?

### Answer
Controls for administrative access: just-in-time elevation with approvals and expiry, separate admin accounts, session recording for critical systems, break-glass accounts with monitoring, and no standing production access. It limits the impact of compromised administrator credentials.

## Question 004

### Question
How would you approach security for a legacy system you cannot rewrite?

### Answer
Map its exposure and data, isolate it behind network segmentation and an authenticating reverse proxy, add a WAF for virtual patching, restrict accounts and monitor activity closely. Plan incremental replacement with the strangler pattern, prioritizing the most exposed functions.

## Question 005

### Question
How do you measure an organization's security posture?

### Answer
Track meaningful metrics: patch latency for critical vulnerabilities, MFA coverage, percentage of services with threat models, mean time to detect and respond, secrets found in code, and results of red team exercises. Avoid vanity counts such as number of scans run.

## Question 006

### Question
How do you handle a disagreement where product wants to ship despite a security risk?

### Answer
Explain the risk in business terms: likelihood, impact, and affected customers. Offer alternatives such as mitigating controls, feature flags, or limited rollout. If the business accepts the risk, document it with an owner, expiry date, and compensating controls rather than blocking silently or approving silently.

## Question 007

### Question
What is a secure software development lifecycle at scale?

### Answer
Security requirements in planning, threat modeling for significant changes, secure defaults in frameworks and templates, automated checks in CI, security review gates proportional to risk, vulnerability management with SLAs, and feedback from incidents into training and tooling.

## Question 008

### Question
How do you design for detection, not just prevention?

### Answer
Assume some attacks will succeed. Collect authentication, authorization, data access, and infrastructure logs centrally, write detections for attacker behaviors such as unusual privilege grants or data exports, add canary tokens, and test detections with purple team exercises.

## Question 009

### Question
What is the role of a red team versus a blue team?

### Answer
A red team emulates real adversaries to test defenses end to end, including people and processes. A blue team defends, detects, and responds. Purple teaming combines them to improve detections collaboratively. Red team findings are most valuable when they reveal detection gaps.

## Question 010

### Question
How do you contain a compromised production environment?

### Answer
Isolate affected systems without destroying evidence, revoke and rotate credentials the attacker may hold, block known attacker infrastructure, and preserve logs and disk images. Rebuild from trusted sources rather than cleaning in place. Coordinate legal, communications, and leadership early.

## Question 011

### Question
How do you assess third-party vendor risk?

### Answer
Classify vendors by the data and access they receive, review their security certifications and questionnaire answers for high-risk vendors, define contractual security and breach notification terms, limit integration permissions, and monitor for vendor incidents. Plan for vendor compromise in your architecture.

## Question 012

### Question
What cryptographic decisions require senior attention?

### Answer
Algorithm and protocol choices, key management architecture, data classification for encryption, crypto agility for future migration, and post-quantum readiness for long-lived secrets. Standards bodies have published ML-KEM and ML-DSA, so inventory where public-key cryptography is used to plan migration.

## Question 013

### Question
What is crypto agility?

### Answer
The ability to replace algorithms and keys without redesigning systems: versioned ciphertext formats, configurable algorithms in central libraries, and inventories of cryptographic usage. It matters when algorithms weaken or regulations change, as with the transition to post-quantum cryptography.

## Question 014

### Question
How do you secure machine learning and LLM-based features?

### Answer
Treat model input and output as untrusted. Defend against prompt injection by limiting tool permissions and requiring confirmation for sensitive actions, prevent leakage of training or retrieved data across users, validate outputs before use, and log interactions for abuse detection. Apply normal access control to retrieval sources.

## Question 015

### Question
How do you balance security logging with privacy obligations?

### Answer
Log what is needed for detection and investigation, pseudonymize identifiers where possible, restrict access to logs, define retention aligned with legal requirements, and document the legal basis. Security interest can justify processing, but it does not justify unlimited collection.

## Question 016

### Question
How would you design tenant isolation for a SaaS platform handling sensitive data?

### Answer
Choose isolation per tier: shared infrastructure with strong logical isolation for most customers, dedicated databases or encryption keys for regulated ones. Enforce tenant context in identity tokens and data layers, test isolation continuously, and give customers audit logs and key control options where required.

## Question 017

### Question
How do you plan security for a cloud migration?

### Answer
Establish a landing zone with organization-level guardrails, identity federation, centralized logging, network topology, and policy-as-code before workloads move. Reassess threat models because shared responsibility shifts controls to the provider and adds new risks such as misconfigured IAM.

## Question 018

### Question
What lessons do major supply-chain incidents teach about build security?

### Answer
Incidents such as SolarWinds and the XZ Utils backdoor show that trusted build systems and maintainers can be compromised. Use reproducible or verifiable builds, isolate and monitor build infrastructure, require two-person review for release processes, and follow frameworks like SLSA to raise build integrity levels.

## Question 019

### Question
What is SLSA?

### Answer
Supply-chain Levels for Software Artifacts, a framework defining increasing levels of build integrity: provenance generation, hosted and hardened builds, and tamper-resistant provenance. Consumers verify provenance before deploying artifacts.

## Question 020

### Question
How do you run a vulnerability disclosure and bug bounty program?

### Answer
Publish a clear disclosure policy and `security.txt`, define scope and safe harbor, triage reports quickly, fix according to severity SLAs, and communicate with reporters. A bounty adds incentives but requires capacity to handle volume and duplicates.

## Question 021

### Question
How do you prepare for regulatory requirements such as NIS2 or DORA?

### Answer
Determine applicability, map required controls to existing ones, close gaps in risk management, incident reporting timelines, supplier oversight, and resilience testing. Assign accountability at management level, because these regulations make leadership responsible.

## Question 022

### Question
How do you reduce the risk of insider threats without destroying trust?

### Answer
Apply least privilege and separation of duties, require reviews for sensitive changes, monitor privileged actions transparently with clear policies, and offboard promptly. Most insider incidents are accidental, so good tooling and guardrails help more than surveillance.

## Question 023

### Question
What would you include in a security architecture review of a new system?

### Answer
Data classification and flows, trust boundaries, authentication and authorization model, secrets and key management, input handling, dependency risks, logging and detection, abuse cases, availability threats, and compliance needs. Outcomes are prioritized risks with owners, not a pass-or-fail stamp.

## Question 024

### Question
How do you build a security culture in engineering teams?

### Answer
Make the secure path the easy path through templates and libraries, train with realistic examples from your own codebase, celebrate reported issues, run blameless postmortems, and embed security champions. Security teams should be seen as enablers who help ship safely.

## Question 025

### Question
How do you evaluate whether a security control is worth its cost?

### Answer
Estimate the risk reduction for specific threats, the direct and operational costs, the friction for users and developers, and whether attackers can bypass it easily. Prefer controls that address many threats with low friction, like MFA and secure defaults, over complex niche tools.
