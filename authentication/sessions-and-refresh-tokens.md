# Sessions, cookies and refresh tokens

Load when: sessions, cookies, JWT, refresh tokens, token rotation, Secure HttpOnly SameSite, token theft, revocation.

## Rule

Treat every credential as stolen-presumable: short-lived access tokens,
rotating refresh tokens with reuse detection, hardened cookies, and a
revocation story that works faster than the token's natural expiry.

## Access tokens

- JWTs: pin the algorithm (no `none`, no accepting whatever `alg` the
  header claims), validate issuer, audience, lifetime, and signing keys
  from the JWKS endpoint with caching and rotation tolerance.
  Clock-skew allowance is minutes, not hours.
- Keep payloads minimal: subject, roles/scopes, expiry. No PII, no
  secrets, nothing whose disclosure in a log line is an incident.
- Short access lifetimes (minutes to an hour) bound the replay window;
  long-lived access tokens are refresh tokens with worse properties.

## Refresh tokens

- Long-lived only as opaque random values (256-bit from
  `RandomNumberGenerator`), stored **hashed** server-side, bound to a
  token family per login/device.
- Rotate on every use: present old token → issued new token, old token
  invalidated. If an already-rotated token is presented again, treat it
  as theft: revoke the whole family and force re-authentication.
- Server-side records make logout and admin revocation real. A stateless
  JWT with a 30-day life cannot be un-said.

## Cookies

```csharp
builder.Services.ConfigureApplicationCookie(options =>
{
    options.Cookie.HttpOnly = true;
    options.Cookie.SecurePolicy = CookieSecurePolicy.Always;
    options.Cookie.SameSite = SameSiteMode.Lax;
});
```

- `Secure`, `HttpOnly`, and deliberate `SameSite` on every session/auth
  cookie; `__Host-` prefix when the cookie is host-only and path-scoped.
- Rotate the session identifier at authentication (fixation defence)
  and honour both idle and absolute session lifetimes.
- Cookie-authenticated state-changing requests carry antiforgery
  tokens (see `../web/csrf-cors-and-clickjacking.md`); SameSite is a
  seatbelt, not the brake.

## Boundaries

Sender-constrained tokens (mTLS-bound or DPoP) raise the bar for stolen
bearer tokens where the client ecosystem supports them; they are an
upgrade path, not a prerequisite for the basics above. WebView/mobile
storage of refresh tokens follows platform secure-storage rules, never
plaintext prefs or localStorage for long-lived secrets.

## Check before merging

- JWT validation pins alg/iss/aud/lifetime; no payload secrets.
- Refresh tokens are opaque, hashed at rest, single-use, family-revocable.
- Cookies carry Secure/HttpOnly/SameSite deliberately; session id rotates
  at login.
- Logout actually revokes server-side state.
