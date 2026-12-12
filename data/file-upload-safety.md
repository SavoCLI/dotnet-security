# File upload safety

Load when: file uploads, upload validation, malware scanning, serving uploaded files, image uploads, zip bombs, content types.

## Rule

An uploaded file is hostile until proven inert. Validate by content,
store outside the web root under server-chosen names, scan where the
threat model demands it, and serve back with safe headers. The browser's
declared content type is a rumour.

## Intake checks

- **Size first**: hard caps at the transport layer (request size limits)
  before any parsing; a 2 GB "image" is a denial of service with a
  filename.
- **Type by content**: check magic bytes/signature for the allowed
  formats, not just the extension or client-supplied `Content-Type`.
  An `.png` that is actually HTML or a script is a stored-XSS or
  content-sniffing incident waiting for `X-Content-Type-Options`
  arguments.
- **Allow-list extensions and count**: expected count per request,
  expected extensions per feature. Executables, HTML/SVG-with-scripts,
  and polyglot files get extra scrutiny or outright rejection.
- **Parse defensively**: image decoders, archive extractors, and office
  parsers are attack surface with CVE histories. Decompression bombs
  (zip quines, nested archives) need output-size and nesting caps when
  extraction is a feature; see `../input/path-traversal-and-file-access.md`
  for the extraction path checks.

## Storage and serving

- Server-generated random names in non-web-root storage; the client's
  filename is display metadata, sanitised for headers/logs, never a path.
- Serve user files with `Content-Disposition: attachment` unless inline
  display is the feature, always with `X-Content-Type-Options: nosniff`
  and a restrictive CSP on the serving origin. Stronger: serve from a
  separate cookieless domain so uploaded content cannot inherit your
  app's origin privileges.
- Scan with antimalware where the threat model includes hostile uploads
  from untrusted users (quarantine until verdict, not scan-and-hope).
- SVG is XML with scripts: treat as HTML for serving purposes or
  sanitise/rasterise; never serve raw SVG inline from a trusted origin.

## Boundaries

Signed upload URLs (pre-signed storage links) move bytes off your
servers but not the validation duties: expiry, size, and type
constraints belong in the signing policy where the platform supports
them.

## Check before merging

- Caps enforced before parsing; magic-byte validation implemented.
- Storage is outside web root under generated names; serving headers
  are safe (attachment or controlled inline, nosniff, CSP).
- Archive extraction is bounded and traversal-checked, or absent.
- Quarantine/scan story exists for untrusted upload features.
