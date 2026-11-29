---
slug: myterms/offerings
version: "0.1"
typeUri: https://picolabs.io/tasks/myterms/offerings/0.1
targetFrameworkVersion: 0.5.0   # confirm current framework version before submission
maturity: draft
parties:
  issuer:    { role: person-agent, vidSchemes: [did], required: true }
  recipient: { role: entity-agent, vidSchemes: [did], required: recommended }
  identifierScope: any
outcome: The person's agent learns which MyTerms agreements the entity will accept, overall or for one scope.
proof: { request: recommended, response: recommended, rationale: "Read-only and advisory; sign when the response will be relied on to build a proffer over a transport without end-to-end authentication." }
errors: [unknownScope]
jsonLdContext: none
bearer: false
sideEffects: { level: none, rationale: "Read-only." }
exposure: { discloses: metadata, actsAsSubject: false, ingests: none }
freshness: { issuedAtRequired: false, acceptanceWindow: PT5M }
retention: { class: transient, rationale: "Advisory; nothing needs keeping after the exchange." }
uses: [https://picolabs.io/tasks/components/mcnp-artifacts/0.1]
---

# `myterms/offerings` 0.1

**Status:** draft, private namespace (2026-11-28). Design: [rationale §3.1](../docs/rationale.md).

## Outcome

The person's agent learns which MyTerms agreements the entity will accept: overall, or for one scope (an activity such as forum posts). It uses the answer to build a `myterms/proffer` the entity can accept.

## Semantics

- The response is **advisory**, like `trust-task-discovery`: an offering is not an acceptance, and the entity may decline a later proffer.
- A responder SHOULD answer for the channel or relationship the request arrived on; offerings MAY differ between relationships and scopes.
- Groups use MCNP's formats and rank semantics (component `offeringGroup`).
- A responder that treats its offerings as sensitive SHOULD authenticate the requester first and MAY filter the response.

## Request payload

| Member | Required | Meaning |
|---|---|---|
| `scope` | no | A scope `id` from a previous response. Absent = the relationship as a whole, plus the list of scopes |

## Response payload (`#response`)

| Member | Required | Meaning |
|---|---|---|
| `groups` | yes | Offering groups for the requested scope (or the relationship) |
| `scopes` | no | Scopes the entity distinguishes, each with `id`, `title`, `description` |
| `asOf` | yes | RFC 3339 time the offerings were last changed |

## Errors

| Code | Meaning | `retryable` | `details` |
|---|---|---|---|
| `unknownScope` | `scope` isn't one the entity offers | false | `{ "scopes": [ids] }` |

## Schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://picolabs.io/tasks/myterms/offerings/0.1",
  "type": "object",
  "properties": {
    "scope": { "type": "string", "maxLength": 128 },
    "ext": { "type": "object" }
  },
  "additionalProperties": false,
  "$defs": {
    "response": {
      "$anchor": "response",
      "type": "object",
      "required": ["groups", "asOf"],
      "properties": {
        "groups": {
          "type": "array",
          "items": { "$ref": "https://picolabs.io/tasks/components/mcnp-artifacts/0.1#/$defs/offeringGroup" }
        },
        "scopes": {
          "type": "array",
          "items": {
            "type": "object",
            "required": ["id"],
            "properties": {
              "id": { "type": "string", "maxLength": 128 },
              "title": { "type": "string", "maxLength": 200 },
              "description": { "type": "string", "maxLength": 1000 }
            },
            "additionalProperties": false
          }
        },
        "asOf": { "type": "string", "format": "date-time" },
        "ext": { "type": "object" }
      },
      "additionalProperties": false
    }
  }
}
```

## Example

```json
{
  "id": "urn:uuid:0b6e…",
  "type": "https://picolabs.io/tasks/myterms/offerings/0.1#response",
  "threadId": "urn:uuid:77c2…",
  "issuer": "did:peer:4…org-alice",
  "recipient": "did:peer:4…alice-org",
  "issuedAt": "2026-11-28T17:14:02Z",
  "payload": {
    "asOf": "2026-11-20T00:00:00Z",
    "scopes": [{ "id": "forum-posts", "title": "Forum posts" }],
    "groups": [{
      "type": "relationship",
      "format": "ranked",
      "agreements": [
        { "type": "relationship", "code": "sd-base-dp", "rank": 1,
          "references": [{ "url": "https://<roster>/agreements/sd-base-dp/v1", "digestMultibase": "uEiB…", "role": "agreement" }] },
        { "type": "relationship", "code": "sd-base", "rank": 2,
          "references": [{ "url": "https://<roster>/agreements/sd-base/v1", "digestMultibase": "uEiD…", "role": "agreement" }] }
      ]
    }, {
      "type": "pdc",
      "format": "multiple",
      "agreements": [
        { "type": "pdc", "code": "pdc-ai", "requirement": "optional",
          "references": [{ "url": "https://<roster>/agreements/pdc-ai/v1", "digestMultibase": "uEiC…", "role": "agreement" }] }
      ]
    }]
  }
}
```

In this example the entity ranks `sd-base-dp` as more restrictive for itself than `sd-base` (it adds a data-portability obligation). Ranks are the entity's judgment; the codes themselves carry no order.
