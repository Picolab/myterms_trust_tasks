---
slug: myterms/proffer
version: "0.1"
typeUri: https://picolabs.io/tasks/myterms/proffer/0.1
targetFrameworkVersion: 0.5.0   # confirm current framework version before submission
maturity: draft
parties:
  issuer:    { role: person-agent, vidSchemes: [did], required: true }
  recipient: { role: entity-agent, vidSchemes: [did], required: true }
  identifierScope: pairwise   # public permitted for first contact
outcome: A MyTerms agreement chosen by the entity from the person's acceptable set, signed by both, held by both.
proof: { request: required, response: required, rationale: "Both documents are retained and relied on beyond the consumer (framework §4.7.2); the response is outcome evidence." }
errors: [noAcceptableAgreement, agreementHashMismatch, untrustedRoster, unknownCode, invalidOfferSignature, unknownScope, unknownAgreement]
jsonLdContext: none
bearer: false
sideEffects: { level: mutating, rationale: "Creates an agreement and, with replaces, terminates the one it supersedes. Recoverable by terminate." }
exposure: { discloses: none, actsAsSubject: false, ingests: personal }
authorizationEvidence: "None beyond the relationship. A proffer presumes no prior authority. With replaces, the issuer must be a party to the replaced agreement."
freshness: { issuedAtRequired: true, acceptanceWindow: PT5M }
retention: { class: durable, rationale: "7012 requires both parties to keep a matching record of the agreement; the proffer and response together are that record." }
freeText: none
outcomeEvidence:
  response: "#response"
  binding: [ "/id", "taskDigest" ]
  requires: [ proof, issuedAt, recipient ]
uses: [https://picolabs.io/tasks/components/mcnp-artifacts/0.1]
---

# `myterms/proffer` 0.1

**Status:** draft, private namespace (2026-11-28). Design: [rationale §3.2](../docs/rationale.md).

## Outcome

A MyTerms agreement between a person (first party) and an entity (second party). The person points to a set of acceptable agreements; the entity accepts one and countersigns; both keep the signed record. This is IEEE 7012's model, in one round trip.

## Semantics

1. **Offers.** Each offer carries the person's signed record for one acceptable agreement, built from the roster's machine-readable agreement, with **both parties' DIDs in `ids`** (the issuer's and the recipient's, or their controllers').
2. **Pre-signing is safe.** Because the entity's DID is in each record's `ids`, no offer is a valid agreement until the entity signs it (component validity rule 1). Unchosen offers never become agreements.
3. **Choosing.** The entity accepts exactly one offer that meets its requirements for the given scope. Codes have no inherent order; where the entity's offerings put the offered agreements in a ranked group, MCNP's rank semantics apply to the ranks the entity assigned. The choice among qualifying offers is the entity's. Where qualifying offers are ranked, the entity SHOULD accept the **lowest-ranked** one, i.e. the one it ranked most restrictive for itself (data minimization). (MCNP's HTTP negotiation instead signs the most permissive mutual agreement.)
4. **Countersigning.** The entity adds its signature entry to the accepted record. The response carries that record, now valid.
5. **Scope.** With `scope`, the agreement applies to that activity only, in addition to (and never loosening) the relationship agreement. Agreement types other than `pdc` SHOULD NOT carry a scope.
6. **Replacement.** With `replaces`, a successful proffer also terminates the named agreement, effective when the new one is countersigned. If the proffer fails, the old agreement stands.
7. **No negotiation.** An error ends the exchange. The person's agent MAY send a new proffer with a fresh `id`. (7012 puts negotiation out of scope.)
8. **Suspension.** The entity MAY hold the task in `suspended` (e.g. for legal or human review) before countersigning.

## Consumer checks (entity), in order

1. Framework checks: envelope, `type`, `recipient` is the consumer, proof, freshness, duplicate `id`.
2. Each offer: `code` known (compared case-insensitively); every entry in the record's `references` comes from a trusted roster, resolves, and matches its digest (component validity rules 3–4); `ids` names both parties; person's signature verifies under a verification method of the issuer (or a `myterms` capability delegation).
3. `scope` (if any) is offered; `replaces` (if any) names an agreement the consumer holds with the issuer.
4. Choose; countersign; record; respond.

## Request payload

| Member | Required | Meaning |
|---|---|---|
| `offers` | yes | 1–16 offers, each `{ type, code, signedRecord }` |
| `scope` | no | Scope `id` from `myterms/offerings` |
| `replaces` | no | `agreementId` of an agreement this supersedes |

## Response payload (`#response`)

| Member | Required | Meaning |
|---|---|---|
| `accepted` | yes | `{ type, code }` of the accepted offer |
| `agreement` | yes | The accepted signed record with the entity's signature added |
| `scope` | if requested | Echo of the request's scope |
| `replaced` | if requested | `agreementId` terminated by this proffer |

## Errors

| Code | Meaning | `retryable` | `details` |
|---|---|---|---|
| `noAcceptableAgreement` | No offer meets the entity's requirements | false | The entity's offerings for this scope (as in `myterms/offerings`) |
| `agreementHashMismatch` | An offer's `references` don't match the hosted text, or carry no verifiable digest | false | `{ "offer": index }` |
| `untrustedRoster` | An offer references a roster the entity doesn't trust | false | `{ "offer": index, "trustedRosters": [urls] }` |
| `unknownCode` | An offer's code isn't recognized | false | `{ "offer": index, "code": … }` |
| `invalidOfferSignature` | A person's signature fails, or `ids` doesn't name both parties | false | `{ "offer": index }` |
| `unknownScope` | `scope` isn't offered | false | `{ "scopes": [ids] }` |
| `unknownAgreement` | `replaces` names an agreement the entity doesn't hold | false | — |

## Outcome evidence

The success response is declared as outcome evidence (framework item 20). A third party (for example a VTC) can verify that the entity agreed by checking:

1. the citation binds the proffer (`id` and task digest);
2. the response is in the proffer's thread;
3. its `type` is `…/proffer/0.1#response`;
4. its proof verifies under the proffer's `recipient`;

and, for the agreement itself, that `agreement` is a valid signed record (component validity rules).

## Schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://picolabs.io/tasks/myterms/proffer/0.1",
  "type": "object",
  "required": ["offers"],
  "properties": {
    "offers": {
      "type": "array",
      "minItems": 1,
      "maxItems": 16,
      "items": {
        "type": "object",
        "required": ["type", "code", "signedRecord"],
        "properties": {
          "type": { "$ref": "https://picolabs.io/tasks/components/mcnp-artifacts/0.1#/$defs/agreementType" },
          "code": { "$ref": "https://picolabs.io/tasks/components/mcnp-artifacts/0.1#/$defs/agreementCode" },
          "signedRecord": { "$ref": "https://picolabs.io/tasks/components/mcnp-artifacts/0.1#/$defs/signedRecord" }
        },
        "additionalProperties": false
      }
    },
    "scope": { "type": "string", "maxLength": 128 },
    "replaces": { "type": "string", "format": "uuid" },
    "ext": { "type": "object" }
  },
  "additionalProperties": false,
  "$defs": {
    "response": {
      "$anchor": "response",
      "type": "object",
      "required": ["accepted", "agreement"],
      "properties": {
        "accepted": {
          "type": "object",
          "required": ["type", "code"],
          "properties": {
            "type": { "$ref": "https://picolabs.io/tasks/components/mcnp-artifacts/0.1#/$defs/agreementType" },
            "code": { "$ref": "https://picolabs.io/tasks/components/mcnp-artifacts/0.1#/$defs/agreementCode" }
          },
          "additionalProperties": false
        },
        "agreement": { "$ref": "https://picolabs.io/tasks/components/mcnp-artifacts/0.1#/$defs/signedRecord" },
        "scope": { "type": "string", "maxLength": 128 },
        "replaced": { "type": "string", "format": "uuid" },
        "ext": { "type": "object" }
      },
      "additionalProperties": false
    }
  }
}
```

## Example

Request (abbreviated):

```json
{
  "id": "urn:uuid:5f0c…",
  "type": "https://picolabs.io/tasks/myterms/proffer/0.1",
  "threadId": "urn:uuid:a9e1…",
  "issuer": "did:peer:4…alice-org",
  "recipient": "did:peer:4…org-alice",
  "issuedAt": "2026-11-28T17:15:00Z",
  "expiresAt": "2026-11-28T17:20:00Z",
  "payload": {
    "offers": [{
      "type": "relationship",
      "code": "sd-base",
      "signedRecord": {
        "agreement": {
          "version": 1,
          "code": "sd-base",
          "references": [{ "url": "https://<roster>/agreements/sd-base/v1", "digestMultibase": "uEiD…", "role": "agreement" }],
          "agreementId": "3c1d…",
          "created": 1764350100000,
          "ids": ["did:peer:4…alice-org", "did:peer:4…org-alice"]
        },
        "signatures": [{
          "signer": "did:peer:4…alice-org",
          "signature": { "version": 1, "id": "…", "signedOn": 1764350100000, "type": "JWS/JCS", "jws": "eyJ…" },
          "publicKey": "z6Mk…"
        }]
      }
    }]
  },
  "proof": { "type": "DataIntegrityProof", "cryptosuite": "eddsa-jcs-2022", "proofPurpose": "authentication", "verificationMethod": "did:peer:4…alice-org#key-1", "proofValue": "z…" }
}
```

The response carries the same record with a second entry in `signatures` (signer `did:peer:4…org-alice`), `accepted: { "type": "relationship", "code": "sd-base" }`, and the organization's document proof.
