# Security Junior Interview Questions

Recognize common vulnerabilities and apply basic secure coding practices.

## Question 001

### Question
What are confidentiality, integrity, and availability?

### Answer
The CIA triad. Confidentiality means only authorized parties can read data. Integrity means data cannot be modified without detection. Availability means systems and data are accessible when needed. Most security controls protect one or more of these properties.

## Question 002

### Question
What is the difference between authentication and authorization?

### Answer
Authentication verifies who a user or system is, for example with a password and second factor. Authorization decides what an authenticated identity may do, such as reading or deleting a record. A system can authenticate correctly and still have broken authorization.

## Question 003

### Question
What is the principle of least privilege?

### Answer
Every user, process, and service gets only the permissions it needs, for as long as it needs them. A reporting service should have read-only database access. It limits the damage when credentials are stolen or code is exploited.

## Question 004

### Question
What is the OWASP Top 10?

### Answer
A widely used list of the most critical web application security risk categories, published by the Open Worldwide Application Security Project. It includes broken access control, cryptographic failures, injection, and security misconfiguration. It is an awareness document, not a complete checklist.

## Question 005

### Question
What is SQL injection, and how is it prevented?

### Answer
Untrusted input is concatenated into a SQL query and changes its meaning, letting attackers read or modify data. Use parameterized queries or an ORM that parameterizes, validate input, and give the database account minimal privileges. Never build SQL with string interpolation of user data.

## Question 006

### Question
What is cross-site scripting (XSS)?

### Answer
An attacker injects script into a page viewed by other users, for example through an unescaped comment. The script runs with the victim's session and can steal data or act as the user. Prevent it with context-aware output encoding, which modern templating frameworks do by default, and a Content Security Policy.

## Question 007

### Question
What is cross-site request forgery (CSRF)?

### Answer
A malicious site causes the victim's browser to send an authenticated request, such as a transfer, to another site where the victim is logged in with cookies. Defenses include anti-forgery tokens, `SameSite` cookies, and requiring non-simple requests for state changes.

## Question 008

### Question
How should passwords be stored?

### Answer
Never in plain text or with fast hashes like MD5 or SHA-256 alone. Use a slow, salted password hashing algorithm such as Argon2id, bcrypt, scrypt, or PBKDF2 with a high iteration count. The salt is unique per user and prevents precomputed rainbow table attacks.

## Question 009

### Question
What is the difference between hashing and encryption?

### Answer
Hashing is a one-way function producing a fixed-size digest, used for integrity checks and password storage. Encryption is reversible with a key and protects confidentiality. Encoding such as Base64 provides no security at all.

## Question 010

### Question
What is the difference between symmetric and asymmetric encryption?

### Answer
Symmetric encryption uses one shared key for encryption and decryption, such as AES, and is fast. Asymmetric encryption uses a public and private key pair, such as RSA or elliptic curves, enabling key exchange and digital signatures. TLS uses asymmetric cryptography to agree on symmetric session keys.

## Question 011

### Question
What is multi-factor authentication?

### Answer
Authentication requiring two or more factor types: something you know (password), have (authenticator app, security key), or are (biometrics). It blocks most attacks using stolen passwords. Phishing-resistant factors such as FIDO2 passkeys are stronger than SMS codes.

## Question 012

### Question
Why should secrets not be stored in source code?

### Answer
Repositories are copied, shared, and kept in history, so secrets leak easily and are hard to revoke everywhere. Use environment-specific secret stores such as Azure Key Vault or HashiCorp Vault, and user secrets for local development. If a secret is committed, rotate it immediately.

## Question 013

### Question
What is input validation, and what is its limit?

### Answer
Checking that input matches expected type, length, format, and range, preferably with allowlists. It reduces attack surface and bugs. It does not replace output encoding or parameterized queries, because valid input can still be dangerous in another context.

## Question 014

### Question
What is HTTPS protecting, and what does it not protect?

### Answer
It encrypts and authenticates traffic between client and server, preventing eavesdropping and tampering in transit. It does not protect data on the server, prevent application vulnerabilities, or prove that the site is trustworthy, only that you are talking to the domain in the certificate.

## Question 015

### Question
What is phishing?

### Answer
Social engineering that tricks people into revealing credentials or running malware, often through emails or fake login pages imitating real services. Defenses include user training, phishing-resistant MFA, email authentication (SPF, DKIM, DMARC), and link and attachment scanning.

## Question 016

### Question
What is a session, and how should session cookies be configured?

### Answer
A session links requests from one user after login, usually through a random session ID in a cookie. Set `HttpOnly` to block script access, `Secure` to send it only over HTTPS, and `SameSite` to reduce CSRF. Regenerate the session ID after login.

## Question 017

### Question
What is broken access control?

### Answer
Users can act outside their permissions, such as viewing another user's order by changing an ID in the URL. Enforce authorization on the server for every request and object, deny by default, and never rely on hiding buttons in the UI.

## Question 018

### Question
What is an IDOR vulnerability?

### Answer
Insecure Direct Object Reference: an application uses a user-supplied identifier to access an object without checking ownership. `GET /invoices/1042` returning someone else's invoice is an example. Check that the current user may access each requested object; random IDs alone are not enough.

## Question 019

### Question
Why are error messages a security concern?

### Answer
Detailed errors such as stack traces, SQL statements, or file paths reveal internal structure to attackers. Show users generic messages with a correlation ID and log the details server-side. Login errors should not reveal whether the username exists.

## Question 020

### Question
What is a dependency vulnerability, and how do you manage it?

### Answer
A known security flaw in a third-party library you use. Track dependencies, scan them with tools like `dotnet list package --vulnerable`, Dependabot, or OWASP Dependency-Check, and update promptly. Remove unused packages to reduce exposure.

## Question 021

### Question
What is a digital signature?

### Answer
A value produced with a private key over a message's hash, which anyone with the public key can verify. It proves the message was signed by the key holder and was not modified. Code signing, signed JWTs, and certificates use signatures.

## Question 022

### Question
What is a brute-force attack, and how do you mitigate it?

### Answer
Systematically guessing passwords or keys. Mitigations include rate limiting, progressive delays or temporary lockouts, CAPTCHAs, MFA, and checking passwords against breached password lists. Lockouts must be designed so attackers cannot lock out arbitrary users at will.

## Question 023

### Question
What is security logging, and what must not be logged?

### Answer
Recording security-relevant events such as logins, permission changes, and failures, with timestamps and actor identity, to detect and investigate attacks. Never log passwords, full tokens, secrets, or unnecessary personal data. Protect logs from tampering.

## Question 024

### Question
Why should you use well-known cryptographic libraries instead of writing your own?

### Answer
Cryptography fails in subtle ways: wrong modes, reused nonces, timing leaks, or bad randomness. Vetted libraries and platform APIs encode expert knowledge and receive audits and fixes. Use high-level APIs and recommended defaults rather than combining primitives yourself.

## Question 025

### Question
What is the difference between a vulnerability, a threat, and a risk?

### Answer
A vulnerability is a weakness, such as an unpatched server. A threat is something that could exploit it, such as an attacker scanning for that flaw. Risk combines the likelihood of exploitation with its impact, and guides which issues to fix first.
