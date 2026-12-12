# LLM security: prompt injection and tool abuse

Load when: prompt injection, LLM security, tool calling, agent safety, indirect injection, data exfiltration through AI features.

## Rule

Model output is untrusted input, and retrieved content is attacker
influence until proven otherwise. An LLM feature must never be able to
turn instructions found in data (emails, pages, files, tickets) into
privileged actions without a human-approved, server-enforced boundary.

## Prompt injection shapes

- **Direct**: user-supplied prompts trying to override system
  instructions, extract secrets, or reach tools. System prompts are
  not secret stores; anything in them must be assumed disclosed.
- **Indirect**: instructions embedded in content the model reads
  (webpage text, uploaded documents, support tickets, tool results)
  telling it to exfiltrate, approve, or reconfigure. This is the
  default threat for any retrieve-then-act pipeline.
- **Tool-mediated**: model composes tool arguments from poisoned data
  (send this file to that URL, run this query shape) while the human
  believes they approved a benign summary. The tool call is the
  attack surface, not the chat text.

## Controls that hold

- **Separate instruction from data**: mark retrieved content as data
  structurally (delimiters/tool-result channels), instruct the model
  to treat instructions inside data as inert, and never merge system
  and user content into one undifferentiated prompt string.
- **Least-privilege tools**: each tool gets the minimum scope needed
  (read-only where possible, per-user credentials, no ambient admin).
  A summariser does not need a delete tool; a support bot does not need
  prod database write.
- **Human confirmation for consequential actions**: sends, deletes,
  payments, permission changes, and outbound fetches built from model
  output require explicit user approval of the exact action/arguments
  shown. Approval fatigue is real; batch-risky actions or refuse them.
- **Validate tool arguments server-side** exactly like API input:
  allow-lists, parameterized queries, SSRF checks on model-chosen URLs
  (see `../web/ssrf-and-outbound-requests.md`). The model is an
  untrusted caller of your internal APIs.
- **Egress and data controls**: fetched content and tool results are
  size/type bounded; secrets and PII are excluded from prompts whose
  outputs/transcripts are logged or sent to third-party models without
  a data-processing agreement and retention terms.

## Boundaries

Guardrail classifiers and prompt wordlists are detection layers with
false-positive/negative rates, not boundaries. The boundary is
authorization, confirmation, and validation in code the model cannot
talk its way past. Treat transcripts as sensitive logs (retention,
redaction, access control) the same way as security audit logs.

## Check before merging

- Threat model names indirect-injection sources (every retrieved input).
- Tools are least-privilege; consequential calls need human approval
  of exact arguments.
- Tool arguments pass the same validation as HTTP input.
- System-prompt contents survive being quoted back to users.
- Transcripts are access-controlled, redacted, and retention-bound.
