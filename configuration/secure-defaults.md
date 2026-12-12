# Secure defaults and environment hardening

Load when: secure configuration, HSTS, security headers, swagger exposure, debug endpoints, error pages, environment hardening.

## Rule

Ship the secure configuration as the default in every environment, and
make insecurity an explicit, reviewed, environment-scoped choice.
Developers get convenience locally; production gets the hardened
posture without anyone remembering to flip a switch.

## Defaults that matter

- HTTPS everywhere: redirection, HSTS (with sensible max-age and
  `includeSubDomains` once every subdomain is HTTPS-ready), and secure
  cookies (see `../authentication/sessions-and-refresh-tokens.md`).
  HSTS is ignored by browsers on insecure origins and localhost is
  special-cased by design; test the real scheme behaviour.
- Security headers on every response class, APIs included:
  `X-Content-Type-Options: nosniff`, conservative
  `Referrer-Policy`, frame restrictions (CSP `frame-ancestors` or
  `X-Frame-Options`), and a CSP appropriate to the surface
  (see `../web/xss-and-content-security.md`).
- Developer exception pages, Swagger UI/OpenAPI documents, health
  details, and diagnostics endpoints are development-only or
  authenticated/internal-only. A publicly reachable `/swagger` in
  production is a free API map for attackers; gate it or disable it.
- Error responses are `ProblemDetails` without internals (see the
  dotnet-http pack's error guide); stack traces belong in logs.
- Server fingerprints (`Server` header and similar) reduced where the
  platform allows without breaking operations tooling that keys on them.

## Environment handling

- One configuration shape across environments, differing only in values
  and secrets. Environment-branch code that changes security posture
  (validation skipped, auth bypassed "for testing") is how staging
  weaknesses get promoted with the deploy.
- Test/dev convenience identities and backdoor accounts are purged by
  build, not by a checklist item in the release notes.
- CORS origins, cookie domains, and redirect/post-logout URIs are
  per-environment allow-lists from configuration, reviewed as code.

## Boundaries

Header scanners and external graders measure the surface; they cannot
see that the auth check behind the header is missing. Hardening pass
plus threat model pass plus auth review are complements, not substitutes.

## Check before merging

- New endpoints inherit the header/auth/error defaults automatically.
- Dev-only surfaces are environment-gated in code, not just config.
- Any `AllowAnyOrigin`, validation-skip, or HTTP-allowed exception is
  scoped, justified in the PR, and ticketed for removal.
- Staging is production-shaped for security-relevant settings.
