# .NET Security

Proper security engineering for .NET systems, one small guide at a time.
This file is the router: keep it lean, load detail only when a topic is
in play. For HTTP endpoint mechanics (auth middleware wiring, TLS
termination) see the sibling `dotnet-http` pack; this pack goes deeper:
threats, credentials, crypto, and abuse resistance.

## When this skill runs

At **initial design/planning**, before the architecture hardens: threat
model first, then credential, crypto, data-classification, and trust
decisions while they are still cheap to change.

And at **review** (`savo stage review` or `savo stage quality-control`),
even if it was not loaded earlier: re-read the guides for the areas that
changed and audit the diff against them. Security reviewed only at
design time rots; security reviewed only at ship time argues with
finished systems. Run it at both.

## Stage discipline

- **Research**: draw the flows and trust boundaries, run STRIDE, and
  load the guides matching the assets in play (credentials, PII, uploads,
  outbound fetches, third-party data).
- **Confirm**: name the security decisions in the plan: auth model,
  token lifetimes, data classes and retention, certificate/key strategy,
  accepted risks. These are user-visible decisions.
- **Execute**: implement controls as designed; when a new asset or
  boundary appears mid-task, return to the threat model before coding
  around it.
- **Quality control / review**: re-run the relevant checks (injection
  search, path checks, header/auth audit, dependency audit, secret scan)
  and verify audit logging covers the new sensitive operations.

## Routing table

| When the task mentions | Load |
| --- | --- |
| threat model, STRIDE, trust boundaries, abuse cases | `threat-modeling/threat-modeling-stride.md` |
| SQL injection, command injection, parameterized queries, raw SQL | `input/injection-defenses.md` |
| deserialization, $type, BinaryFormatter, XML/XXE, polymorphic payloads | `input/deserialization-safety.md` |
| path traversal, ../, zip slip, file downloads, symlinks | `input/path-traversal-and-file-access.md` |
| file uploads, scanning uploads, serving user files, SVG | `data/file-upload-safety.md` |
| passwords, hashing, PBKDF2, Argon2, breached passwords | `authentication/passwords-and-hashing.md` |
| sessions, cookies, JWT, refresh tokens, rotation, revocation | `authentication/sessions-and-refresh-tokens.md` |
| IDOR, BOLA, ownership, tenant isolation, enumeration | `authorization/object-level-authorization.md` |
| encryption, AES-GCM, ChaCha, RandomNumberGenerator, Data Protection, key rotation | `cryptography/applied-cryptography.md` |
| secrets, connection strings, Key Vault, leaked credentials | `cryptography/keys-and-secrets-management.md` |
| XSS, Html.Raw, innerHTML, CSP, output encoding | `web/xss-and-content-security.md` |
| CSRF, CORS, clickjacking, SameSite, antiforgery | `web/csrf-cors-and-clickjacking.md` |
| SSRF, URL fetching, webhooks, metadata endpoint, redirects | `web/ssrf-and-outbound-requests.md` |
| NuGet audit, vulnerable packages, lock files, typosquatting, SBOM | `supply-chain/dependency-vulnerabilities.md` |
| security logging, audit trails, alerting, log injection | `operations/security-logging-and-audit.md` |
| rate limiting, brute force, credential stuffing, lockout abuse | `operations/rate-limiting-and-abuse.md` |
| PII, privacy, GDPR, data retention, erasure, field encryption | `data/privacy-and-pii-protection.md` |
| HSTS, security headers, swagger exposure, secure defaults, environments | `configuration/secure-defaults.md` |
| OAuth, OIDC, authorization code, PKCE, client credentials, device code, token validation | `authentication/oauth-oidc-flows.md` |
| passkeys, WebAuthn, FIDO2, passwordless login, attestation | `authentication/passkeys-webauthn.md` |
| secret scanning, gitleaks, trufflehog, push protection, leaked keys in CI | `supply-chain/ci-secret-scanning.md` |
| prompt injection, LLM security, tool abuse, agent safety, indirect injection | `ai/prompt-injection-and-tool-safety.md` |
