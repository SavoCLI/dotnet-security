# XSS defenses and Content Security Policy

Load when: XSS, cross-site scripting, Html.Raw, innerHTML, CSP, output encoding, script injection.

## Rule

Encode for the exact output context, every time, by framework defaults.
React/Razor's automatic escaping is the control; reaching for `Html.Raw`,
`dangerouslySetInnerHTML`, or string-built markup on user data removes
it and needs a written justification plus sanitisation.

## Contexts are different languages

Encoding for HTML text does not make a value safe inside a `<script>`
block, an attribute, a URL, or CSS. Use the encoder for the context:
Razor's `@` for HTML/attributes, `JavaScriptEncoder` (or framework JS
encoding) for script contexts, Url encoding for query values, and never
interpolate untrusted data into inline event handlers or `javascript:`
URLs at all.

Client side, the same rule: text nodes over `innerHTML`, framework
escaping on, and third-party "sanitise this HTML" libraries only with
an allow-list of tags/attributes reviewed as a policy decision, not a
default import.

## Content Security Policy

```http
Content-Security-Policy: default-src 'self'; script-src 'self' 'nonce-{random}'; object-src 'none'; base-uri 'self'; frame-ancestors 'self'
```

- Nonces or hashes for inline scripts beat `'unsafe-inline'`; a CSP
  with `unsafe-inline` scripts is a seatbelt made of tissue.
- `object-src 'none'` kills plugin vectors; `base-uri 'self'` stops
  base-tag hijacks; restrict `form-action`, `img-src`, and `connect-src`
  to known origins (your API, your CDN, your telemetry endpoint).
- Start in report-only mode where violation telemetry exists, then
  enforce. A CSP nobody monitors is a sticker.

## Stored vs reflected, same fix

Stored XSS (payload persisted and rendered to others) and reflected XSS
(payload echoed in the current response) share the encoding defence;
reflected variants add URL-parameter hygiene and never echo raw input
into error pages or search reflections unencoded.

## Boundaries

CSP is defense in depth behind encoding, not instead of it: it limits
blast radius when encoding is missed. Rich-text features genuinely
requiring HTML need a vetted sanitiser with an explicit tag/attribute
allow-list and tests with hostile fixtures.

## Check before merging

- Search for `Html.Raw`, `innerHTML`, `outerHTML`, `document.write`,
  and string-built markup containing variables.
- CSP header is present, nonce/hash-based, and monitored.
- User content renders as text by default in every context it appears.
- Sanitiser configuration, if any, is reviewed as policy.
