# Security Middle Interview Questions

Secure systems end to end: identity between services, secrets, supply chain, cloud configuration, and incident readiness.

## Question 001

### Question
How should services authenticate to each other?

### Answer
Use workload identities rather than shared static secrets: managed identities in the cloud, mTLS with automatically issued certificates, or OAuth client credentials with short-lived tokens. Scope each identity to the specific APIs it needs, and make tokens audience-restricted.

## Question 002

### Question
What is a managed identity, and why is it better than a connection string with a password?

### Answer
The cloud platform provides the workload an identity and issues short-lived tokens automatically, so no secret is stored in configuration. There is nothing to leak in code or files and no manual rotation. Access is granted with role assignments that can be audited.

## Question 003

### Question
How do you manage secrets in a production system?

### Answer
Store them in a dedicated secrets manager with access control and audit logs, inject them at runtime, rotate regularly and automatically, and prefer short-lived dynamic credentials. Separate secrets per environment and service, and alert on access anomalies.

## Question 004

### Question
What is a software supply chain attack?

### Answer
Attackers compromise something you depend on: a package (typosquatting, dependency confusion, hijacked maintainer accounts), a build system, or an update channel. Defenses include lock files, private feeds with upstream controls, signature verification, SBOMs, pinned CI actions, and least-privilege build pipelines.

## Question 005

### Question
What is dependency confusion?

### Answer
A build resolves an internal package name from a public registry where an attacker published a higher version with the same name. Prevent it with package source mapping, scoped or reserved package names, and configuring the package manager to fetch internal names only from the private feed.

## Question 006

### Question
What is an SBOM, and how is it used?

### Answer
A Software Bill of Materials lists all components and versions in a build, in formats like SPDX or CycloneDX. When a new vulnerability is disclosed, you can quickly find affected products. Some regulations and customers now require SBOMs.

## Question 007

### Question
How do you secure a CI/CD pipeline?

### Answer
Run builds in ephemeral isolated runners, restrict who can modify pipeline definitions, use short-lived OIDC federation instead of stored cloud keys, protect production deployments with approvals, pin third-party actions by commit SHA, and sign build artifacts. Treat the pipeline as production infrastructure.

## Question 008

### Question
What is the confused deputy problem?

### Answer
A privileged component is tricked into using its authority on behalf of a less privileged caller. SSRF against cloud metadata and cross-account role assumption without an external ID are examples. Pass the original caller's identity and authorize against it, rather than relying on the deputy's own privileges.

## Question 009

### Question
How do you prevent privilege escalation in a multi-tenant application?

### Answer
Enforce tenant isolation in every data access path, ideally with database-level mechanisms like row-level security, include tenant ID in authorization checks and cache keys, and test cross-tenant access explicitly. Admin features must also check tenant scope.

## Question 010

### Question
What are common cloud misconfigurations that lead to breaches?

### Answer
Publicly accessible storage buckets, overly permissive IAM roles, management ports open to the internet, disabled logging, unencrypted snapshots shared publicly, and long-lived access keys. Use policy-as-code checks, cloud security posture management tools, and guardrails at the organization level.

## Question 011

### Question
What is defense in depth?

### Answer
Layering independent controls so a single failure does not cause a breach: network segmentation, authentication, authorization, input validation, encryption, monitoring, and backups. When the WAF misses an injection, parameterized queries still prevent it.

## Question 012

### Question
How do you design audit logging that holds up in an investigation?

### Answer
Record who did what, to which resource, when, from where, and with what result. Use synchronized clocks, centralize logs in append-only or write-once storage separate from the application's permissions, and retain them per policy. Ensure logs cannot be altered by the accounts they audit.

## Question 013

### Question
How do you handle a leaked credential?

### Answer
Revoke or rotate it immediately, then investigate its use in access logs from the time of exposure, assess what it could reach, and remediate any misuse. Fix the cause, such as committed secrets, and add detection like secret scanning on push.

## Question 014

### Question
What is the difference between vulnerability scanning and penetration testing?

### Answer
Scanning is automated and broad, finding known issues like missing patches and misconfigurations. Penetration testing is manual, creative, and goal-oriented, chaining weaknesses and finding logic flaws scanners miss. Both are needed; neither proves absence of vulnerabilities.

## Question 015

### Question
What is a business logic vulnerability?

### Answer
A flaw in how the application implements rules rather than a technical injection, such as applying a discount code multiple times, negative quantities giving refunds, or skipping a step in a workflow. Find them through threat modeling of workflows and tests of abuse cases.

## Question 016

### Question
How does certificate pinning work, and what are its risks?

### Answer
The client accepts only specific certificates or public keys for a server, defending against compromised or rogue CAs. If keys rotate unexpectedly, pinned clients fail completely. Pin to public keys with backup pins, or rely on Certificate Transparency monitoring instead.

## Question 017

### Question
What is the security role of Certificate Transparency?

### Answer
Public CAs log issued certificates in append-only public logs, and browsers require proof of logging. Domain owners can monitor logs to detect certificates issued for their domains without authorization.

## Question 018

### Question
How do you protect personal data beyond encryption?

### Answer
Minimize collection, restrict access by purpose, pseudonymize or tokenize identifiers, mask data in logs and non-production environments, define retention and deletion, and document processing for regulations such as GDPR. Most breaches expose data that did not need to be kept.

## Question 019

### Question
What is key management, and why is it hard?

### Answer
Managing the lifecycle of cryptographic keys: generation, storage, access control, rotation, backup, and destruction. Hardware security modules and cloud KMS keep keys non-exportable. Envelope encryption uses a KMS key to encrypt data keys, enabling rotation without re-encrypting everything.

## Question 020

### Question
How do you protect APIs against abuse beyond authentication?

### Answer
Apply rate limits and quotas per client, validate request sizes and complexity, paginate results, protect expensive endpoints, detect anomalies such as scraping, and avoid exposing internal identifiers or excessive data. Authorization must be checked per object and per field where needed.

## Question 021

### Question
What security risks are specific to GraphQL APIs?

### Answer
Clients can craft deeply nested or very broad queries causing heavy load, and introspection reveals the schema. Limit query depth and complexity, use persisted queries for public clients, apply authorization per field or resolver, and batch data loading safely.

## Question 022

### Question
What are container security basics?

### Answer
Use minimal, regularly rebuilt base images, scan images, run as non-root with a read-only filesystem, drop Linux capabilities, avoid mounting the Docker socket, set resource limits, and never bake secrets into images. Sign images and admit only trusted ones into clusters.

## Question 023

### Question
How do you secure Kubernetes workloads?

### Answer
Enforce Pod Security Standards, use RBAC with least privilege, isolate namespaces with network policies, avoid privileged pods and host mounts, use workload identity for cloud access, keep the API server private, and audit cluster changes.

## Question 024

### Question
What should an incident response plan include?

### Answer
Roles and contact paths, severity definitions, steps for detection, containment, eradication, and recovery, evidence preservation, communication templates, and legal and regulatory notification requirements such as the GDPR 72-hour rule. Practice it with tabletop exercises.

## Question 025

### Question
How do you integrate security into the development process?

### Answer
Shift left with threat modeling during design, secure coding guidelines, automated SAST, SCA, and secret scanning in CI, security-focused code review for sensitive changes, and security champions within teams. Measure time to fix findings rather than just their count.
