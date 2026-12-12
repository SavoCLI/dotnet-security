# Dependency vulnerabilities and supply chain

Load when: NuGet audit, vulnerable packages, typosquatting, lock files, SBOM, dependency updates, compromised packages.

## Rule

Your dependencies are remote code with your credentials. Pin them,
audit them continuously, and treat package acquisition like vendor
selection: known publisher, reviewed necessity, monitored advisories,
and a tested update path.

## Audit and pinning mechanics

- Enable **NuGet Audit** (`<NuGetAudit>true</NuGetAudit>` in the project
  or `Directory.Build.props`) so known-vulnerability advisories surface
  at restore/build, and triage warnings in CI rather than suppressing
  them wholesale. `dotnet list package --vulnerable --include-transitive`
  gives the full transitive picture for reviews.
- **Lock files** (`RestorePackagesWithLockFile` + committed
  `packages.lock.json`) pin the resolved graph including transitives,
  so restores are reproducible and reviewable. Update lock files
  deliberately in PRs; a lock diff nobody reads is a rubber stamp.
- Prefer packages you can name a publisher and maintainer for.
  Typosquatting targets NuGet too: `Newtonsoft.Json.XXL` is not
  `Newtonsoft.Json`. Verify package IDs character by character for new
  dependencies, and be suspicious of abandoned packages with sudden new
  owners.

## Update discipline

- Update on a cadence (weekly automation is fine) with the test suite
  as the gate; emergency CVE updates jump the queue.
- Major updates get the same review as feature code: changelog skim,
  API surface changes, transitive additions. A dependency that silently
  doubles your transitive graph is a supply-chain event even when benign.
- Keep an SBOM (CycloneDX) for shipped artifacts so "are we exposed to
  CVE-XXXX" is a query, not an archaeology project. Incident response
  starts from the SBOM.
- License compliance is part of selection: record licence obligations
  when adding packages, especially copyleft in distributed products.

## Build and publish integrity

- CI pulling from a single configured feed (nuget.org or your private
  proxy) with lock files prevents feed-confusion; private packages
  should not be shadowing public IDs in the same restore.
- Signing where the ecosystem supports it (package signing, signed
  containers) raises the bar; verify producers for critical deps when
  available.

## Boundaries

Auditing finds known-bad; it cannot prove unknown-good. Minimising
dependency count, preferring framework inbox substitutes
(`System.*` over third-party equivalents), and vendoring tiny utilities
instead of adopting frameworks for one function are all legitimate
risk reductions.

## Check before merging

- NuGet Audit is on; new vulnerability warnings are triaged or fixed.
- Lock file diffs are present and skimmed for graph growth.
- New package publisher/ID verified; necessity argued in the PR.
- SBOM/regeneration step exists for shipped artifacts.
