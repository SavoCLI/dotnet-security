# Object-level authorization (IDOR/BOLA)

Load when: IDOR, BOLA, broken access control, tenant isolation, ownership checks, enumeration, horizontal privilege escalation.

## Rule

Role membership is not ownership. Every access to an identified object
must prove this caller may touch this object, in the service layer,
against server-side data. Checking the id's format, or that the user is
logged in, answers a different question than the one attackers ask.

## The failure shape

`GET /api/orders/{id}` guarded by "authenticated users only" lets any
logged-in user iterate ids and read everyone's orders. This is the most
common critical API vulnerability class precisely because the code looks
secure at endpoint level: authentication passed, authorization (as
roles) passed, and the object check never existed.

## The pattern

```csharp
var order = await orders.GetByIdAsync(id, cancellationToken);
if (order is null || order.CustomerId != currentUser.Id)
    return NotFound(); // 404, not 403: do not confirm existence
```

- Load by id **and** principal in the query where possible
  (`Where(o => o.Id == id && o.CustomerId == userId)`), so tenancy is
  enforced by the data layer, including every list/search/export path,
  not just the obvious GET-by-id.
- Apply the same predicate to updates, deletes, downloads, and nested
  resources (`/customers/{id}/invoices/{invoiceId}` checks both levels).
- Bulk and batch endpoints re-check per item; batching is not a
 50-item authorisation bypass.
- Admin/support paths get their own policies, audited as 'break-glass'
  access with logging (see `../operations/security-logging-and-audit.md`).

## Enumeration resistance

- Unguessable ids (Guids) slow mass enumeration but are not an
  authorization control; ids leak in logs, URLs, and referrers.
- Rate-limit id-addressed endpoints and alert on sequential probing
  patterns before relying on obscurity.
- Error symmetry: a not-yours resource and a nonexistent resource
  return the same response where existence is sensitive.

## Boundaries

Public-by-design resources (published articles, public profiles) are
opted out explicitly per endpoint, not by the absence of a check.
Shared/collaborative resources need an explicit sharing model consulted
in the predicate, not ad-hoc `||` clauses per handler.

## Check before merging

- Every id-addressed read/write carries an ownership/tenant predicate.
- List, search, export, and batch paths covered, not only detail GETs.
- Tests include cross-user and cross-tenant attempts expecting
  404/403 as designed.
- No authorization decision trusts a client-supplied owner/tenant id.
