---
slug: myterms/terminate
version: "0.1"
typeUri: https://picolabs.io/tasks/myterms/terminate/0.1
targetFrameworkVersion: 0.5.0   # confirm current framework version before submission
maturity: draft
parties:
  issuer:    { role: party-to-agreement, vidSchemes: [did], required: true }
  recipient: { role: party-to-agreement, vidSchemes: [did], required: true }
  identifierScope: pairwise
outcome: Notice that a MyTerms agreement has ended, given by one party and acknowledged by the other.
proof: { request: required, response: required, rationale: "Destructive and retained; the acknowledgment is outcome evidence." }
errors: [unknownAgreement, recordDigestMismatch, notAParty]
jsonLdContext: none
bearer: false
sideEffects: { level: destructive, rationale: "Ends an agreement; the counterparty's obligations change according to the agreement's text. Cannot be undone; a new proffer creates a new agreement." }
exposure: { discloses: none, actsAsSubject: false, ingests: metadata }
authorizationEvidence: "The issuer is a party to the agreement (its DID, or a DID it controls, is in the agreement's ids)."
freshness: { issuedAtRequired: true, acceptanceWindow: PT5M }
retention: { class: durable, rationale: "Both parties must be able to show when an agreement ended." }
freeText:
  reason: { maxLength: 500, readBy: counterparty, retained: true, trusted: false }
outcomeEvidence:
  response: "#response"
  binding: [ "/id", "taskDigest" ]
  requires: [ proof, issuedAt, recipient ]
uses: [https://picolabs.io/tasks/components/mcnp-artifacts/0.1]
---

# `myterms/terminate` 0.1

**Status:** draft, private namespace (2026-11-28). Design: [rationale §3.3](../docs/rationale.md). MCNP defines no termination; this task fills that gap for agent-to-agent use.

## Outcome

One party to a MyTerms agreement tells the other that it has ended; the other acknowledges. Either party may terminate: the person, or the entity (for example, when it stops offering a service).

## Semantics

- The task establishes **notice and acknowledgment**. What termination means for data already collected (deletion, retention periods) is governed by the agreement's text, not by this task.
- `effective` MAY be in the future; it MUST NOT be in the past relative to `issuedAt` (beyond clock skew).
- After a successful termination, neither party may cite the agreement as in force from `effective` onward.
- The binding SHOULD re-check that the issuer is a party immediately before recording the termination (framework rule for destructive effects).
- To change terms without a gap, use `myterms/proffer` with `replaces` instead.

## Request payload

| Member | Required | Meaning |
|---|---|---|
| `agreementId` | yes | The agreement to end |
| `recordDigest` | yes | Multibase SHA-256 of the JCS-canonicalized signed record the issuer holds, so both sides know they mean the same record |
| `effective` | no | RFC 3339; default `issuedAt` |
| `reason` | no | Free text, ≤500 characters, untrusted |

## Response payload (`#response`)

| Member | Required | Meaning |
|---|---|---|
| `agreementId` | yes | Echo |
| `effective` | yes | The effective time recorded |

## Errors

| Code | Meaning | `retryable` | `details` |
|---|---|---|---|
| `unknownAgreement` | The recipient holds no such agreement with the issuer | false | — |
| `recordDigestMismatch` | The recipient's copy differs from the issuer's | false | `{ "recordDigest": <recipient's digest> }` — compare with `myterms/records` |
| `notAParty` | The issuer isn't named in the agreement's `ids` | false | — |

## Schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://picolabs.io/tasks/myterms/terminate/0.1",
  "type": "object",
  "required": ["agreementId", "recordDigest"],
  "properties": {
    "agreementId": { "type": "string", "format": "uuid" },
    "recordDigest": { "type": "string", "pattern": "^z[1-9A-HJ-NP-Za-km-z]+$" },
    "effective": { "type": "string", "format": "date-time" },
    "reason": { "type": "string", "maxLength": 500 },
    "ext": { "type": "object" }
  },
  "additionalProperties": false,
  "$defs": {
    "response": {
      "$anchor": "response",
      "type": "object",
      "required": ["agreementId", "effective"],
      "properties": {
        "agreementId": { "type": "string", "format": "uuid" },
        "effective": { "type": "string", "format": "date-time" },
        "ext": { "type": "object" }
      },
      "additionalProperties": false
    }
  }
}
```
