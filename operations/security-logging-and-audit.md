# Security logging and audit trails

Load when: security logging, audit logs, auth events, alerting, log injection, tamper-evident logs, SIEM.

## Rule

Log security-relevant decisions as structured, queryable events, ship
them somewhere the app cannot rewrite them, and alert on the patterns
that precede incidents. Application logs for debugging are not an audit
trail.

## Events worth recording

- Authentication success/failure with actor, source IP, user agent, and
  reason (bad password vs locked vs expired) — enough to spot credential
  stuffing and impossible travel.
- Authorization denials on sensitive operations, privilege changes,
  role/permission grants, and break-glass admin access.
- Data-access anomalies your threat model names: bulk exports, mass
  downloads, cross-tenant probes, token reuse (see
  `../authentication/sessions-and-refresh-tokens.md`).
- Configuration and key changes, deployments, and dependency updates
  touching production.

## Integrity and handling

- Ship logs off-box promptly (SIEM/collector) with access-controlled,
  append-only storage. An audit trail the compromised app account can
  edit or delete proves nothing; where tamper-evidence matters, hash
  chaining or signed batches make edits detectable.
- Structured fields over prose. Querying "all failed logins for user X
  in the last hour" should be a filter, not a grep through sentences.
- User input enters logs as data fields via message templates, never
  concatenated into templates (log injection), and never raw:
  passwords, tokens, auth headers, and card/PII fields are redacted at
  the logging layer.

## Retention and privacy tension

Security logs need enough retention to investigate slow attacks, and
privacy law needs deletion schedules. Both are designed, with retention
periods documented per log class and erasure paths that do not silently
destroy the audit trail for regulated actions (hash/pseudonymise subject
ids where erasure applies).

## Boundaries

Logging is detective, not preventive: it shortens incidents instead of
stopping them. Alert thresholds (failure bursts, new-geo logins,
privilege changes) need owners and runbooks, or the dashboard is décor.

## Check before merging

- New sensitive operations emit structured security events.
- No secrets/PII in log fields (redaction verified by test capture).
- Logs ship off-box; retention documented.
- Alerts exist for the threat model's named detection cases.
