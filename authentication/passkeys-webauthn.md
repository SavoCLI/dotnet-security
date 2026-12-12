# Passkeys (WebAuthn/FIDO2) for passwordless auth

Load when: passkeys, WebAuthn, FIDO2, passwordless login, public key credentials, attestation, credentialId.

## Rule

Passkeys replace shared secrets with per-site key pairs: the private key
never leaves the authenticator, the server stores only a public key, and
phishing fails structurally because the credential is bound to your
RP ID (domain). The ceremony still needs server-side discipline:
challenges, origin checks, and recovery design.

## Registration and assertion, server side

1. **Options**: server generates a random challenge, stores it bound to
   the pending session (short expiry, single use), and specifies RP ID
   (the registrable domain suffix), user handle, and acceptable
   authenticator selection criteria.
2. **Registration response**: verify challenge, origin, RP ID hash,
   signature over attested credential data; store credential ID, public
   key, sign count, and transports. Attestation policy (fmt) is a
   decision: accept `none` for broad compatibility, or require a format
   when device posture matters.
3. **Assertion (login)**: verify the signature with the stored public
   key, challenge freshness, origin/RP binding, and user-presence/
   user-verification flags per your assurance requirements. Update the
   stored signature counter; a counter that stalls or goes backwards on
   counters that should increment is a clone signal.

User verification (`UV`) is the difference between "a key is present"
and "the right person proved presence/biometric/PIN". Decide per
operation: login may accept PU, step-up for password reset, payment
approval, and privilege changes should require UV.

## Recovery is the real attack surface

Passkeys move risk to account recovery: the "forgot my passkey" flow
becomes the password-reset flow attackers target. Recovery needs
equivalent strength: verified email plus step-up proof, support-runbook
identity proofing, rate limits, and audit events (see
`../operations/security-logging-and-audit.md`). A weak recovery path
turns strong authentication into decoration.

Synced passkeys (cloud-synced credentials across a user's devices) are
the mainstream deployment model now; treat the sync provider as part of
the trust story and still keep recovery strong.

## Boundaries

Passkeys authenticate; object-level authorization still applies per
operation. Shared/team accounts and headless services are not passkey
shapes: services use client credentials/mTLS (see
`oauth-oidc-flows.md` in this pack). Browser support gaps need a
documented fallback that is not a silently weaker second door.

## Check before merging

- Challenges are server-generated, single-use, expiring, session-bound.
- Origin and RP ID hash verified on every ceremony.
- Stored credential material is public-key only; counters tracked.
- Recovery flow strength matches login strength, with audit events.
- Step-up operations require user verification explicitly.
