# Privacy and PII protection

Load when: PII, personal data, GDPR, data minimization, encryption at rest, field-level encryption, retention, erasure.

## Rule

Collect the least data, keep it the shortest time, protect it the
strongest, and be able to find and erase a person's data on demand.
Privacy failures are security failures with legal interest charged.

## Minimization and classification

- Inventory data classes per store (identifiers, contact data, financial,
  health, behavioural, credentials) in the threat model
  (see `../threat-modeling/threat-modeling-stride.md`). Controls follow
  classification: field-level encryption and access logging for the
  sensitive classes, baseline controls elsewhere.
- Collect only what the feature needs, in the schema: a newsletter signup
  does not need date of birth, and free-text fields should never become
  shadow stores for data the structured schema refused.
- Derived data inherits classification: analytics exports, support
  tickets, backups, and logs containing PII are in scope, with shorter
  retention than primaries where feasible.

## Protection

- Encryption everywhere at rest (disks, databases, backups) is the
  floor; field-level envelope encryption (per-record keys wrapped by a
  KMS-held key) for high-sensitivity fields limits blast radius and
  enables crypto-shredding erasure. See
  `../cryptography/applied-cryptography.md` for primitive choices.
- Access on a need-to-know basis with per-service identities; bulk
  export endpoints are audited (see
  `../operations/security-logging-and-audit.md`).
- Tokenize or pseudonymise identifiers in analytics/support contexts;
  support staff diagnose with tokens, not raw national ids.

## Retention and erasure

- Retention schedules per data class, enforced by jobs, including
  backups' expiry behaviour (backups age out on rotation; document the
  window honestly instead of promising instant erasure from immutable
  snapshots).
- Erasure/export requests need a data map: every store, queue, index,
  and third party holding the subject. If you cannot enumerate it, the
  inventory step is the bug to fix first.
- Consent withdrawal stops processing prospectively; legal holds and
  fraud-prevention retentions are explicit exceptions with owners.

## Boundaries

Anonymization is hard to claim honestly: quasi-identifiers re-identify
small datasets quickly. Prefer pseudonymisation with separated keys and
honest labels over calling data "anonymous" because names were dropped.

## Check before merging

- New data fields have class, purpose, retention, and protection stated.
- Exports, logs, and analytics copies inherit the classification.
- Erasure path covers all stores including backups' rotation window.
- Access to sensitive classes is least-privilege and audited.
