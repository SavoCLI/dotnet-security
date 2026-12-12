# SSRF and outbound request safety

Load when: SSRF, server-side request forgery, URL fetching, webhooks, metadata endpoint, redirects, outbound HttpClient with user URLs.

## Rule

A URL the user can influence is a network position you are lending
them. Fetching it server-side needs allow-listing by scheme/host/port,
resolution checks against private address space, redirect
re-validation, and size/time bounds, or it is an internal network
scanner with your credentials.

## The failure shape

"Preview this link" / "import from URL" / webhook testers fetch
arbitrary URLs from inside your network perimeter: cloud metadata
(`169.254.169.254`), internal admin services, localhost databases'
HTTP interfaces, and other tenants' reachable endpoints. The response
body (or its error shape) usually leaks back to the caller.

## Defenses that hold

- **Allow-list** destinations: scheme (`https` only where possible),
  host, and port from server-side configuration or a validated
  allow-list, matched after URL parsing, never by string prefix on the
  raw input (`https://trusted.example@evil.com` and
  `https://trusted.example%2520@evil` are why).
- **Resolve, then check, then connect to the checked answer.**
  DNS rebinding (TOCTOU between check and connect) requires pinning:
  resolve, verify every returned IP is outside private/link-local/
  loopback/reserved ranges (`IPAddress.IsIPv4Private` helpers and
  equivalents), and connect to the validated IP with the original host
  name for TLS/SNI. Frameworks do not do this for you out of the box;
  an egress proxy that does is a legitimate architecture.
- **Redirects re-enter validation.** Following 30x to an arbitrary
  `Location` re-opens the hole; either disable automatic redirects and
  validate each hop, or bound the chain and re-run checks per hop.
- **Bound the blast radius**: connect/read timeouts, response size caps,
  content-type allow-lists, and no ambient credentials on outbound
  requests (strip `Authorization`/cookies; never forward the caller's
  headers wholesale).
- **Egress by default-deny** at the network layer for workloads that
  fetch user URLs: a dedicated fetcher service with only approved
  egress routes is a stronger boundary than code checks alone.

## Boundaries

Partner/webhook URLs you configured (not user-supplied) still get
allow-listing and redirect discipline; "our integration partner" URLs
change contents without changing trust in your network position. URL
shorteners and image proxies are SSRF multipliers: treat their targets
as attacker-chosen.

## Check before merging

- User-influenced URLs are allow-listed post-parse; no string-prefix
  host checks.
- Resolved IPs are range-checked and the connection uses the checked
  resolution (or an egress proxy enforces it).
- Redirects are disabled or re-validated per hop.
- Timeouts, size caps, and stripped ambient headers on every fetch.
