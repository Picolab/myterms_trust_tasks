---
slug: myterms/records
version: "0.1"
typeUri: https://picolabs.io/tasks/myterms/records/0.1
targetFrameworkVersion: 0.5.0   # confirm current framework version before submission
maturity: draft
parties:
  issuer:    { role: party-to-agreement, vidSchemes: [did], required: true }
  recipient: { role: party-to-agreement, vidSchemes: [did], required: true }
  identifierScope: pairwise
outcome: A party obtains the counterparty's copies of the MyTerms records they share, so the two copies can be compared.
proof: { request: required, response: required, rationale: "The response discloses personal data and may be relied on in a dispute." }
errors: [unknownAgreement]
jsonLdContext: none
bearer: false
sideEffects: { level: none, rationale: "Read-only." }
exposure: { discloses: metadata, actsAsSubject: false, ingests: none }
freshness: { issuedAtRequired: true, acceptanceWindow: PT5M }
retention: { class: exchange, rationale: "The requester keeps what it needs; the responder keeps nothing new." }
uses: [https://picolabs.io/tasks/components/mcnp-artifacts/0.1]
---

# `myterms/records` 0.1

**Status:** draft, private namespace (2026-11-28). Design: [rationale §3.4](../docs/rationale.md).

## Outcome

Either party asks the other for the signed records it holds for the agreements between them. This makes 7012's "each side keeps a matching record" checkable.

## Semantics

- The responder returns only records whose `ids` include the requester (or a DID the requester controls). It MUST NOT disclose records with other parties.
- Records are returned as held, including terminated ones, with their status.
- The requester SHOULD compare each returned record's digest with its own copy and treat a mismatch as a dispute to resolve out of band.
- Exposure is listed as `metadata` because the responder discloses only records the requester is already party to. Implementations may choose to treat it as personal.

## Request payload

| Member | Required | Meaning |
|---|---|---|
| `agreementId` | no | One agreement; absent = all agreements between the two parties |

## Response payload (`#response`)

| Member | Required | Meaning |
|---|---|---|
| `records` | yes | Array of `{ signedRecord, attestationLevel, status, terminatedAt? }` |

`status` is `active`, `terminated` or `superseded`. `attestationLevel` is MCNP's level: 2 or 3.

## Errors

| Code | Meaning | `retryable` | `details` |
|---|---|---|---|
| `unknownAgreement` | `agreementId` given, and the responder holds no such agreement with the requester | false | — |

## Schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://picolabs.io/tasks/myterms/records/0.1",
  "type": "object",
  "properties": {
    "agreementId": { "type": "string", "format": "uuid" },
    "ext": { "type": "object" }
  },
  "additionalProperties": false,
  "$defs": {
    "response": {
      "$anchor": "response",
      "type": "object",
      "required": ["records"],
      "properties": {
        "records": {
          "type": "array",
          "items": {
            "type": "object",
            "required": ["signedRecord", "attestationLevel", "status"],
            "properties": {
              "signedRecord": { "$ref": "https://picolabs.io/tasks/components/mcnp-artifacts/0.1#/$defs/signedRecord" },
              "attestationLevel": { "enum": [2, 3] },
              "status": { "enum": ["active", "terminated", "superseded"] },
              "terminatedAt": { "type": "string", "format": "date-time" }
            },
            "additionalProperties": false
          }
        },
        "ext": { "type": "object" }
      },
      "additionalProperties": false
    }
  }
}
```
