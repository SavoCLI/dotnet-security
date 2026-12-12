# OAuth 2.0 / OIDC flows that are actually safe

Load when: OAuth, OIDC flows, authorization code, PKCE, client credentials, device code, JWT validation, scopes, identity provider.

## Rule

Use the flow the client type dictates, with PKCE wherever a browser or
mobile app is involved, and validate tokens like an adversary authored
them. The implicit flow and password (ROPC) grants are legacy: do not
build new systems on them.

## Flow selection

- **Browser/mobile SPA and native apps**: Authorization Code with PKCE
  (S256, per-request verifier/challenge). The client is public (cannot
  keep a secret), PKCE binds the code exchange to the requester.
- **Confidential server-side web apps**: Authorization Code with PKCE
  plus client authentication at the token endpoint; tokens stay
  server-side where possible (BFF pattern) instead of browser storage.
- **Service-to-service**: Client Credentials with narrow scopes,
  audience-restricted tokens, short lifetimes, mTLS or private-key JWT
  client auth for high-value APIs.
- **Device code**: for input-constrained devices only, with short-lived
  codes, user verification pages that warn clearly what is being
  authorized (phishing bait lives here), and polling backoff per spec.
- **ROPC (username/password direct to IdP) and implicit**: no new
  deployments. They put the password in the client and the token in the
  URL/history respectively; both are audit findings on sight.

## Token validation checklist

- Signature verified against the IdP's JWKS (cached, rotation-tolerant),
  with the algorithm pinned to what the IdP actually signs with.
- `iss`, `aud`, `exp`/`nbf` validated; clock skew is minutes.
- `kid` handling never fetches arbitrary `jwk`/`x5u` URLs from the token
  itself (SSRF into key confusion); keys come from configured metadata.
- Scopes/roles checked server-side per operation; a valid token for
  scope A calling operation B is an authorization failure, not a login
  failure.
- Refresh tokens follow `sessions-and-refresh-tokens.md`: opaque or
  rotating, hashed at rest where opaque, reuse-detected.

## Redirect and consent safety

- Redirect URIs are exact-match allow-listed per client; wildcard or
  prefix matching turns your IdP into an open redirector for token
  theft.
- Consent screens name the scopes being granted in human terms; request
  minimum scopes and split clients per surface instead of one
  mega-client with every scope.

## Boundaries

OIDC proves authentication assertions; authorization (who may touch
which object) remains your service's job (see
`object-level-authorization.md` in this pack and the dotnet-http pack).
CI/cloud federation (GitHub OIDC to cloud roles) is the machine-to-machine
cousin of these flows: short-lived, audience-bound, scoped down.

## Check before merging

- Flow matches client type; PKCE present for public clients.
- Validation pins alg/iss/aud/lifetime; keys from configured metadata.
- Redirect URIs exact-match; scopes minimal per client.
- No credentials in URLs, logs, or browser storage beyond the pattern.
