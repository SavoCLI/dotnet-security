# dotnet-security

A Savo skill pack for proper security engineering in .NET systems. It is
a set of small, single-topic guides an LLM loads on demand through Savo,
so only the context a task actually needs enters the conversation:
threat modeling, injection and deserialization defenses, path and
upload safety, password hashing, sessions and refresh tokens,
object-level authorization, applied cryptography, secrets management,
XSS/CSRF/CORS/SSRF, privacy and PII, dependency auditing, security
logging, and abuse resistance.

This pack runs at two moments that matter. At **initial design and
planning**, because threat models, credential and crypto choices, data
classification, and trust boundaries are nearly free before code exists
and painfully expensive after. And again at **review**
(quality-control and final-review stages), where the guides for changed
areas are re-read and the diff is audited against them: injection
searches, path and header checks, auth and tenant predicates, secret
scans, and dependency audits.

For HTTP mechanics (endpoint auth wiring, TLS termination, generated
clients) see the sibling `dotnet-http` pack; this pack goes underneath
it into the threats those mechanics exist to answer.

## Install and use

```bash
savo install github:SavoCLI/dotnet-security
savo install github:SavoCLI/dotnet-security -g   # global
savo get-skills security
savo read dotnet-security input/injection-defenses.md
savo stage review                                # load at review time
```

In a task prompt, ask the LLM to use Savo (`savo introduce`), then let
it route by tag and load guides as topics come up. The guides are small
on purpose: each states a rule, the mechanism that makes violations
exploitable, the shape to use instead, where it stops applying, and the
checks to run before merging.

## Categories

| Category | Guides |
| --- | --- |
| `threat-modeling/` | STRIDE pass, trust boundaries, abuse cases, assets first |
| `input/` | Injection defenses, deserialization safety, path traversal and file access |
| `authentication/` | Password hashing (PBKDF2/Argon2), sessions/cookies/JWT/refresh rotation, OAuth/OIDC flows with PKCE, passkeys (WebAuthn) |
| `authorization/` | Object-level authorization (IDOR/BOLA), tenant isolation |
| `cryptography/` | Applied crypto (AEAD, RNG, Data Protection), keys and secrets management |
| `web/` | XSS/CSP output encoding, CSRF/CORS/clickjacking, SSRF-proof outbound fetching |
| `data/` | File upload safety, privacy/PII minimization, retention and erasure |
| `supply-chain/` | NuGet audit, lock files, typosquatting, SBOM discipline, CI secret scanning |
| `ai/` | Prompt injection, tool abuse, LLM data exfiltration defenses |
| `operations/` | Security logging and audit trails, rate limiting and abuse resistance |
| `configuration/` | Secure defaults: HSTS/headers, dev-surface gating, environment hardening |

## Stance

Security here is engineered, not sprinkled: model the threats, put
controls at boundaries, prefer platform primitives configured correctly
over hand-rolled mechanisms, and verify with tests and audits that run
in CI. Where a guide says a control is defense-in-depth rather than a
boundary, believe it: the boundary controls are the parameterizations,
canonicalizations, allow-lists, and ownership predicates.

Part of the `SavoCLI` skill family. See the `savo-skills` contributor
guide (`Creating-A-Skill.md`) for how guides like these are written and
kept small.
