# Path traversal and file access

Load when: path traversal, ../, file download, zip slip, canonicalization, serving files, symlink attacks.

## Rule

User input never becomes a filesystem path by concatenation. Canonicalise
the final absolute path and prove it stays inside the intended root,
every time, on the final target (symlinks included).

## The canonical check

```csharp
var root = Path.GetFullPath(baseDirectory);
var full = Path.GetFullPath(Path.Combine(root, userSuppliedRelativePath));
bool inside = full.Equals(root, StringComparison.OrdinalIgnoreCase)
    || full.StartsWith(root + Path.DirectorySeparatorChar,
        StringComparison.OrdinalIgnoreCase);
if (!inside) { /* reject like a 404 */ }
```

- `Path.GetFullPath` collapses `..` segments and drive-relative tricks
  before you compare. Compare against the root **with** a trailing
  separator; a bare prefix match lets `/data-evil` pass for root `/data`.
- Reject rooted user input (`C:\...`, `/etc/...`, `\\server\share`)
  outright or strip to a relative name; `Path.Combine` silently
  discards the left side when the right side is rooted.
- Compare case-insensitively on Windows (the filesystem does); on Linux
  ordinal is correct. Use the platform's rules, not a fixed one.
- Encoded traversal (`%2e%2e%2f`, double encoding, backslashes on
  Windows) is decoded by layers before you see it; canonicalise after
  the framework has decoded, which `GetFullPath` on the bound string
  does. Alternate separators (`\` on Windows) are separators there:
  normalise, do not hand-split on `/` only.

## Archives and symlinks

- Zip/tar extraction applies the same check per entry before writing
  (zip slip): canonicalise `entryName` against the destination root and
  reject escapes before creating any file.
- Symlinks defeat prefix checks made on the link path. Resolve the
  final target (`FileInfo.ResolveLinkTarget(returnFinalTarget: true)`)
  and re-run the inside-root check on the resolved path when serving
  files from directories users can influence.
- Serving files: map IDs to storage paths server-side (lookup table),
  never derive filesystem paths from client-supplied names. Return
  generic 404s for misses so existence probing learns nothing.

## Boundaries

Allow-listed filenames (a fixed set of report names) are stronger than
any traversal check; use them when the set is closed. Canonicalisation
defends path-shaped inputs; it does not sanitise names for other
grammars (shells, URLs, SQL), which have their own rules.

## Check before merging

- No `Combine(root, userInput)` reaches IO without canonicalisation
  and an inside-root proof.
- Archive extraction checks every entry before writing.
- Downloads resolve IDs server-side; user-supplied filenames never
  reach the filesystem layer.
- Tests include `..`, absolute, encoded, and sibling-prefix cases.
