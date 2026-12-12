# Secret scanning in CI and pre-commit

Load when: secret scanning, gitleaks, trufflehog, leaked keys, push protection, scanning artifacts, CI credentials.

## Rule

Secrets leak through commits, logs, build artifacts, and tickets, in
that order of frequency. Scan at commit time (fast feedback), at push
(push protection where available), and in CI over the full history and
artifacts, and treat every finding as compromised until rotated.

## Layers

- **Pre-commit hooks** (gitleaks-style): catch the fat-fingered
  connection string before it leaves the laptop. Fast, local, bypassable
  with `--no-verify`; that is fine, later layers exist.
- **Push protection / server-side scanning**: provider-side blocking of
  known credential formats on push. Set it to block, not just alert,
  for high-entropy formats you can afford the false-positive cost on.
- **CI history scans**: scheduled full-history scans catch what hooks
  missed and what arrived via forks, vendored files, generated output,
  and test fixtures. `--redact` output in logs; a scanner that prints
  the secret it found has created a second leak.
- **Artifact and IaC scanning**: container images, build outputs, and
  Terraform/key files leak credentials the same way source does; scan
  what you ship, not only what you commit.

## Handling a finding

1. **Rotate/revoke first.** History rewrite is second. A purged commit
   is still in every clone, fork, and CI cache that fetched it.
2. Scope the blast radius: which environments did this credential open,
   what did audit logs show it doing? (See
   `../operations/security-logging-and-audit.md`.)
3. Purge history/artifacts, force-push cleaned refs where policy
   allows, and invalidate caches.
4. Add a regression: the scanner rule or allow-list entry that would
   have caught it, with false-positive allow-list entries carrying an
   expiry and an owner.

## False positives without blindness

Allow-lists are for documented fixtures (example keys, test literals
with no live value). Each entry needs a reason and an expiry date;
blanket path ignores for whole directories are how real keys sail
through. Prefer entropy-plus-context rules tuned with the scanners'
baselines committed to the repo.

## Boundaries

Scanning finds known shapes of secrets. Low-entropy passwords in code,
database exports with PII, and business-confidential data need other
controls (reviews, DLP, access control). Scanning is a tripwire, not a
vault design: see `keys-and-secrets-management.md` for where secrets
belong in the first place.

## Check before merging

- Pre-commit and CI scans run on every change; findings block merge.
- No scanner output prints secret values into logs/tickets verbatim.
- Allow-list entries have owners and expiry dates.
- Rotation runbook exists and names who can revoke what, how fast.
