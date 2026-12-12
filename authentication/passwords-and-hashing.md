# Password storage and hashing

Load when: password hashing, PasswordHasher, PBKDF2, Argon2, bcrypt, password policy, credential storage.

## Rule

Store passwords only as salted, slow, memory-hard-or-iterated hashes
from a maintained implementation. Fast hashes (SHA-256, MD5, SHA-1) are
for checksums; against stolen databases they turn password guesses into
a bulk commodity.

## ASP.NET Core Identity default

`PasswordHasher<TUser>` (PBKDF2 HMAC-SHA256, per-password random salt,
work factor iteration count, verification with constant-time compare and
transparent rehash-on-login when parameters upgrade) is correct by
default. Use it, or a vetted Argon2id/bcrypt library configured to
current parameters; do not hand-roll the format.

```csharp
var hasher = new PasswordHasher<ApplicationUser>();
var hash = hasher.HashPassword(user, password);
var result = hasher.VerifyHashedPassword(user, hash, candidate);
if (result == PasswordVerificationResult.SuccessRehashNeeded)
{
    // persist an upgraded hash produced by HashPassword
}
```

## Parameter and policy choices

- Tune cost so one verification takes a few hundred milliseconds on
  production hardware: noticeable to an attacker with billions of
  guesses, invisible to a user logging in. Re-tune as hardware moves;
  `SuccessRehashNeeded` exists so upgrades ride along on logins.
- Length over composition rules: favour long passphrases, screen
  against breached-password corpora, and skip forced periodic rotation
  (it produces `Summer2024!`-style increments, not security).
- Rate-limit and monitor attempts (see
  `../operations/rate-limiting-and-abuse.md`); hashing slows guessing,
  throttling shapes it, neither replaces the other.
- Passwords in transit are TLS's job; passwords at rest are the
  hasher's. Logging either is a firing offense for the log line, not a
  tuning issue.

## Boundaries

If you must verify passwords against an external system you do not
control (legacy import), import hashes only when the format is known
and strong, force resets for weak/unknown formats, and rehash on first
successful login. Pepper (a server-side secret mixed into hashing) helps
only if the pepper lives outside the database *and* is managed like a
key; half-deployed peppers become permanent lockouts.

## Check before merging

- No SHA/MD5/custom hashing of passwords anywhere in the diff.
- Salts are per-password random from the hasher, never derived from
  username/email.
- Verification uses the hasher's constant-time path and honours
  rehash-on-login.
- Login endpoints are rate-limited and alert-monitored.
