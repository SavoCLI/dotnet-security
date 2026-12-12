# CSRF, CORS and clickjacking

Load when: CSRF, CORS, clickjacking, SameSite, antiforgery, cross-origin, frame ancestors.

## Rule

Cross-origin is not a vibe; each mechanism guards a different boundary.
Antiforgery tokens stop browsers being ridden by other sites, CORS
governs which origins may read responses, and frame policies stop your
pages being framed. Confusing these three is how all three end up
misconfigured.

## CSRF

- Applies where the browser automatically sends credentials (cookies).
  Bearer-token APIs called by non-browser clients are not CSRF-shaped;
  cookie-authenticated browser apps are, even with `SameSite=Lax`.
- ASP.NET Core antiforgery (`[AutoValidateAntiforgeryToken]` /
  `RequireAntiforgeryToken()`) validates the token on unsafe methods.
  APIs consumed by SPAs need the token issued and echoed
  (`XSRF-TOKEN` cookie pattern) deliberately, not skipped because
  "it's an API".
- `SameSite=Lax` (default) blocks most cross-site POST cookie sending;
  `Strict` is stronger where flows tolerate it. `SameSite=None` requires
  `Secure` and reopens the CSRF question the token must then answer.
- GET requests never change state. A state-changing GET bypasses every
  cookie defence above.

## CORS

- Allow-list exact origins (scheme + host + port). Reflecting
  `Origin` back or `AllowAnyOrigin` with credentials broadcasts
  authenticated reads to whoever shows up.
- Credentialed CORS (`AllowCredentials`) additionally forbids wildcard
  origins by construction; pick origins as carefully as redirect URIs.
- Preflight success implies nothing about authorization; CORS is a
  browser read-governance feature, auth is endpoint metadata (see the
  authentication guide in the dotnet-http pack).

## Clickjacking

- `X-Frame-Options: DENY` or CSP `frame-ancestors` (preferred, finer)
  controls embedding. Page-embedding partners get explicit ancestor
  allow-lists, never `*`.
- Frame-busting scripts are not a control; headers enforced by the
  browser are.

## Boundaries

SameSite, antiforgery, and CORS compose; none substitutes for another.
Server-side clients (non-browser) ignore all three, which is why
authorization checks stay server-side regardless.

## Check before merging

- Cookie-authenticated mutations require antiforgery tokens.
- CORS origins are exact strings in configuration, reviewed like code.
- `frame-ancestors`/CSP present on authenticated pages.
- No state-changing GET endpoints.
