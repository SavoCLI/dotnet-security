# Deserialization safety

Load when: deserialization, BinaryFormatter, polymorphic $type, XML DTD, YAML parsing, untrusted payloads, JsonPolymorphic.

## Rule

Deserializing attacker-controlled bytes into rich object graphs is code
execution with extra steps. Deserialize into flat DTOs with a strict
schema, forbid type-driven construction from payload data, and treat
every polymorphic discriminator as an allow-list decision.

## Where it bites

- **Type-named payloads.** JSON `$type` fields (Newtonsoft `TypeNameHandling`
  historically, hand-rolled `System.Text.Json` polymorphism without a
  closed map) let the payload choose the instantiated type, including
  gadget types deeper in the dependency graph. .NET's `BinaryFormatter`
  was the extreme case: serializing graphs triggered arbitrary code
  during deserialization, which is why it is obsolete and now throws for
  nearly all uses. Do not resurrect that class of bug with custom
  `Type.GetType(payloadString)` mappings.
- **XML.** `XmlReader` with DTD processing enabled resolves external
  entities (XXE): file disclosure and SSRF from an uploaded document.
  Prohibit DTDs unless the format truly requires them, and never set an
  `XmlResolver` that fetches external resources.
- **Graph bombs.** Deeply nested or highly aliased payloads (billion
  laughs style entity expansion in XML, stack-deep JSON) exhaust memory
  and stack. Depth and size limits are part of the parser configuration,
  not an afterthought.
- **Yaml/plist/legacy formats** with implicit typing tags carry the same
  risk; parse into schema-bound DTOs with tags ignored or allow-listed.

## The safe shape

- `System.Text.Json` into concrete DTOs with `JsonSerializerOptions`
  caps (`MaxDepth`), unknown members ignored deliberately, and no
  permissive converters that instantiate by name.
- Polymorphism only through `[JsonDerivedType]` maps declared in code:
  the payload may pick among types you enumerated, never new ones.
- For XML you must accept: `DtdProcessing = DtdProcessing.Prohibit`,
  `XmlResolver = null`, schema validation before mapping to objects.
- Length limits at the transport layer (request size caps) bound every
  parser downstream of them.

## Boundaries

Deserializing your own trusted artifacts (signed config, internal cache
entries) is a different risk class, but "trusted" must mean same trust
domain plus integrity protection (signature/HMAC), not merely "our
service wrote it once" if the store is writable by others.

## Check before merging

- Search for `BinaryFormatter`, `TypeNameHandling`, `GetType(` on
  payload data, `DtdProcessing.Parse`, and non-null `XmlResolver`.
- Polymorphic deserialization maps are closed, code-declared lists.
- Parser depth/size limits are set and tested with hostile fixtures.
- Types reachable from payloads are DTOs, never entities with behaviour.
