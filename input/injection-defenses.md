# Injection defenses

Load when: SQL injection, command injection, XSS injection, parameterized queries, EF raw SQL, shell commands, LDAP/NoSQL injection.

## Rule

Never build a command, query, or script by concatenating untrusted
strings. Parameterize values, allow-list identifiers, and execute
external processes without a shell. Injection is not a validation
failure mode; it is an architecture failure that validation cannot
 reliably prevent.

## Queries

- ADO.NET, Dapper, EF Core: parameters for every value, always.
  `FromSql($"... WHERE Id = {id}")` (interpolated EF Core form) binds
  values as parameters; `FromSqlRaw` with concatenation does not.
- Identifiers (table/column names, `ORDER BY` fields) cannot be
  parameters. Allow-list them server-side from a fixed map; free-form
  sort fields from clients are injection with extra steps.
- Stored procedures are not a defence if their bodies concatenate.
  Dynamic SQL inside a procedure is the same bug with better hiding.
- NoSQL is not exempt: MongoDB operators (`$where`, object-typed fields
  accepting `{"$gt": ""}` from JSON bodies) inject through the query
  document itself. Bind request bodies to typed DTOs so operator objects
  cannot smuggle through, and validate field types.

## Commands and shells

- Start processes with argument arrays (`ProcessStartInfo.Arguments`
  avoided; use `ArgumentList`) and no shell. `cmd /c` or `/bin/sh -c`
  turns every argument into a mini language to escape.
- Allow-list executables and fixed argument templates; user input fills
  value slots only, never the program or flag positions. A parameter
  starting with `-` is a new flag, not data.
- LDAP filters escape `*`, `(`, `)`, `\`, and NUL; XPath/LDAP string
  building follows the same parameterization-or-allowlist rule.

## Output-side injection (XSS)

Covered in `../web/xss-and-content-security.md`: encode for the exact
output context (HTML, attribute, JavaScript, URL), let Razor encode by
default, and treat `Html.Raw` on user data as a code-review blocker.

## Boundaries

WAFs and input blocklists are detection layers, not controls. They
raise effort for attackers and false positives for users; the fix is
parameterization and encoding. Escaping by hand is the last resort for
contexts with no parameter mechanism, and it must match that context's
grammar exactly.

## Check before merging

- Search the diff for string concatenation/`$""` inside SQL, shell
  strings, LDAP filters, and redirect URLs.
- Every dynamic identifier is selected from a server-side allow-list.
- Processes launch via argument lists, no shell, fixed executables.
- Request bodies bind to typed DTOs before reaching any query API.
