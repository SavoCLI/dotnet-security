# Secrets and key management

Load when: secrets management, appsettings secrets, environment variables, Key Vault, connection strings, rotating credentials, leaked secrets.

## Rule

Secrets live in a secret store, are injected at runtime, scoped per
environment and purpose, and rotated on schedule and on suspicion.
Anything in source control is public; anything in a config file shared
by email is public with extra steps.

## Where secrets belong

- **Local development**: user secrets (`dotnet user-secrets`) or local
  secret stores, never `appsettings.json` in git.
- **Deployed**: the platform store (Azure Key Vault, AWS Secrets
  Manager, GCP Secret Manager, Kubernetes sealed secrets/external
  secrets, orchestrator env injection). Workload identity/managed
  identity beats long-lived access keys wherever the platform offers it:
  the app authenticates as itself and fetches short-lived credentials.
- **Build/CI**: OIDC-federated credentials to cloud providers
  (the same pattern NuGet Trusted Publishing uses), short-lived and
  scoped to one repo/workflow. Long-lived cloud keys in CI secrets are
  standing invitations.

## Handling rules

- Scope each secret to one purpose and environment. One god connection
  string shared by dev, staging, and prod makes revocation an
  all-hands event.
- Rotate on schedule *and* on suspicion (leaked log, departed
  contractor, compromised laptop). Rotation that has never been
  rehearsed is a storage facility for surprises; test that the app
  picks up new values (restart, watcher, or `IOptionsMonitor`).
- Never log configuration dumps, connection strings, or exception
  messages containing them. Redact at the logging layer, not per call.
- Separate duties: the identity that deploys secrets is not the identity
  the app runs as; app identities get read on their namespace only.

## When (not if) one leaks

Assume a committed secret is compromised the moment it is pushed,
including history. Rotate first, then purge history, then find what used
it. `git-secrets`/gitleaks in pre-commit and CI catch the next one;
history rewriting without rotation is theatre.

## Boundaries

Short-lived tokens from identity federation reduce standing secrets but
do not remove the need for rotation of the secrets that remain (database
passwords, signing keys, partner API keys). Partner credentials you
cannot rotate on your side still need contractual rotation paths.

## Check before merging

- Search the diff and history for connection strings, keys, tokens,
  `password=`, and private key material.
- Every secret is referenced, not valued; provenance is documented.
- Rotation path exists and has been exercised in staging.
- CI can obtain cloud access without long-lived static keys.
