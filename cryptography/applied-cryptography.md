# Applied cryptography: use the platform, correctly

Load when: encryption, AES-GCM, ChaCha20Poly1305, RandomNumberGenerator, signing, hashing, Data Protection, custom crypto.

## Rule

Never invent cryptography. Use the platform primitives (`System.Security.Cryptography`,
ASP.NET Core Data Protection) with their intended modes, manage keys
outside the data they protect, and get randomness only from the OS
generator. Algorithms are commodities; key management is the product.

## Primitives, chosen correctly

- **Randomness**: `RandomNumberGenerator.Fill` / `GetInt32` for tokens,
  nonces, salts, and keys. `Random` (and time-seeded anything) is a
  simulation colouring book, not a source of secrets, predictability is
  literal.
- **Authenticated encryption**: `AesGcm` or `ChaCha20Poly1305` with a
  fresh, never-repeated nonce per message (96-bit nonces: generate
  randomly, collisions become likely near 2^32 messages per key, so
  rotate keys well before that). Unauthenticated modes (raw CBC without
  a MAC) are padding-oracle invitations; if you are writing CBC by
  hand, stop and use AEAD or Data Protection.
- **Hashing**: SHA-256+ for digests, checksums, and fingerprinting
  integrity. Hashing is not encryption and not password storage (see
  `../authentication/passwords-and-hashing.md`).
- **Signatures/MACs**: ECDSA or RSA-PSS for signatures (`RSASSA-PSS`),
  HMACSHA256 for keyed integrity. RSA PKCS#1 v1.5 signatures and
  home-rolled "encrypt with private key" schemes are legacy; know if
  you are maintaining them and why.
- **Key agreement and transport**: TLS handles it. Do not roll token
  encryption formats when Data Protection exists.

## ASP.NET Core Data Protection

`IDataProtectionProvider.CreateProtector(purpose)` gives authenticated
encryption with automatic key management, rotation, and expiry, scoped
by purpose strings. It is the right answer for cookies, tokens, and
small secrets at rest in-app. Purpose strings are part of the security
boundary: distinct purposes must not share protectors casually, and a
purpose derived from attacker input is a confused-deputy generator.

## Keys are the system

- Generate keys in your KMS/HSM/secret store; distribute by reference,
  unwrap in memory, zero where the platform allows (`CryptographicOperations.ZeroMemory`).
- Version keys and ciphertexts together so rotation reads old and
  writes new. Backups of ciphertext without keys are just expensive
  noise; test restore.
- Rotation cadence and compromise response (revoke, re-encrypt, force
  resets) are written procedures tested before they are needed.

## Boundaries

Encryption at rest provided by disks/databases is a baseline control,
not a substitute for field-level protection of high-value data (keys,
tokens, regulated PII), which needs its own threat decision (see
`../data/privacy-and-pii-protection.md`).

## Check before merging

- Search for `new Random(`, `MD5`, `SHA1`, hard-coded keys/nonces,
  `RijndaelManaged`, and hand-rolled XOR/rolling "encryption".
- AEAD nonces are generated per encryption and never reused under a key.
- Keys live in a store/KMS, are versioned, and rotation is rehearsed.
- Purpose strings for Data Protection are fixed constants reflecting
  the data's use.
