# Threat modeling with STRIDE

Load when: threat model, STRIDE, architecture review, trust boundaries, abuse cases, security design.

## Rule

Model threats before controls. Draw who talks to what, mark trust
boundaries where privilege or data sensitivity changes, then run STRIDE
over every crossing and turn the results into named requirements and
tests. Security bolted on at review is archaeology, not design.

## The pass

1. **Draw the data flow.** Actors, processes, data stores, and the flows
   between them. Mark every trust boundary (internet to edge, app to
   database, service to third party, tenant to tenant) and every place
   credentials or PII move.
2. **Run STRIDE per element and flow:**
   - **Spoofing** identity: who can impersonate whom here?
   - **Tampering** data: what can be altered in transit or at rest?
   - **Repudiation**: can actions be denied later? (audit logging)
   - **Information disclosure**: what leaks via responses, errors, logs?
   - **Denial of service**: what is exhaustible (CPU, connections, quota)?
   - **Elevation of privilege**: where can a caller become more than they are?
3. **Turn threats into requirements.** Each credible threat becomes a
   control (check, encryption, rate limit, audit event) plus a test that
   would fail without it. "Use a dropdown" is not a control for
   tampering with a price field; server-side recomputation is.
4. **Name the abuse cases next to the use cases.** "User views own
   orders" pairs with "User views someone else's order by changing the
   id" (see `../authorization/object-level-authorization.md`). If the
   abuse case has no countermeasure and owner, it is an accepted risk;
   write that down instead of leaving it implicit.

## Assets first

Rank what is being protected before listing threats: credentials,
session tokens, PII, payment data, signing keys, audit trails, service
availability. A threat to a public catalogue page and a threat to the
password table are different projects, and the model should show it.

## Boundaries

A threat model is a living artefact tied to the architecture, revisited
when flows, trust boundaries, or data sensitivity change (new public
endpoint, new third-party webhook, new tenant isolation requirement).
A thirty-line model written at design time and updated at review beats
a hundred-page model nobody reopens.

## Check before merging

- New flows or boundaries appear in the diagram and got a STRIDE pass.
- Every high-value asset has named threats with owners.
- Controls are testable statements, not aspirations.
- Accepted risks are written down with the mitigation that was rejected
  and why.
