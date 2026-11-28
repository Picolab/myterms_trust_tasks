---
component: mcnp-artifacts
version: "0.1"
uri: https://picolabs.io/tasks/components/mcnp-artifacts/0.1
maturity: draft
pins: draft-curtis-myterms-02
usedBy:
  - myterms/offerings/0.1
  - myterms/proffer/0.1
  - myterms/terminate/0.1
  - myterms/records/0.1
---

# Shared schema component: MCNP artifacts

**Status:** draft, private namespace (2026-11-28). Part of the MyTerms Trust Task set; see [rationale](../docs/rationale.md).

## Purpose

Reusable JSON Schema definitions for the **artifacts** defined by the MyTerms Contract Negotiation Protocol (MCNP), [draft-curtis-myterms-02](https://datatracker.ietf.org/doc/html/draft-curtis-myterms-02): agreement references, agreement records, signatures, signed records and offering groups. The MyTerms Trust Tasks cite these so that an agreement made over Trust Tasks is the same artifact as one made through MCNP's HTTP exchange.

This is a **shared schema component** in the sense of the Trust Tasks framework (§6.6): it is not a Type URI, it is versioned on its own, and consumers MUST pin this version. It supplies no defaults for governance values.

MCNP's HTTP exchange (endpoints, headers, on-demand and continuous modes) is **not** part of this component.

## Normative references

- MCNP, draft-curtis-myterms-02, §2 (Hosting agreements) and §4 (Signing agreements). Where this component and MCNP differ, MCNP governs the artifact and this component is in error.
- RFC 7515 (JWS), RFC 8785 (JCS), W3C DID Core, W3C DPV.

## Definitions

| Definition | MCNP source | Notes |
|---|---|---|
| `agreementType` | §2.1 | `relationship`, `pdc`, `legal` |
| `agreementCode` | §2.2 | Lowercase code, e.g. `sd-base`, `sd-base-atp3`, `pdc-ai`. Relationship codes are ordered by level (1 = `sd-base` … 5 = `sd-base-atp3`) |
| `agreementRef` | §2.3, §2.5 | A hosted agreement: code, type, HTML `url`, hashed `jsonUrl`, optional `rank` |
| `agreementRecord` | §2.4 | The agreement instance that gets signed |
| `signature` | §4.1 level 2 | `version`, `id`, `signedOn`, `type: "JWS/JCS"`, `jws` |
| `signedRecord` | §4.1, §4.2 | An agreement record with one or more signatures (see note) |
| `offeringGroup` | §2.5 | A group of agreements of one type in `hidden`, `ranked` or `multiple` format |

**Note on multiple signatures.** MCNP shows a single-signer submission (`agreement.agreement`, `agreement.signature`, `publicKey`) and a `signatures` array on retrieval of signed agreements. A countersigned record needs two signatures, so `signedRecord` uses an array of signer entries. To confirm with the MCNP author.

**Note on record instances.** It is not yet confirmed how a signed agreement record instance relates to the roster's machine-readable agreement (whether `permitted`, `prohibited` and `validRoles` are copied from the roster JSON, with the roster texts in `references`). This component assumes they are. To confirm with the MCNP author.

## Schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://picolabs.io/tasks/components/mcnp-artifacts/0.1",
  "title": "MCNP artifacts (draft-curtis-myterms-02)",
  "$defs": {
    "agreementType": {
      "enum": ["relationship", "pdc", "legal"]
    },
    "agreementCode": {
      "type": "string",
      "pattern": "^[a-z0-9]+(-[a-z0-9]+)*$",
      "maxLength": 64
    },
    "did": {
      "type": "string",
      "pattern": "^did:[a-z0-9]+:.+$"
    },
    "agreementRef": {
      "type": "object",
      "required": ["type", "code", "jsonUrl"],
      "properties": {
        "type": { "$ref": "#/$defs/agreementType" },
        "code": { "$ref": "#/$defs/agreementCode" },
        "title": { "type": "string", "maxLength": 200 },
        "url": { "type": "string", "format": "uri" },
        "jsonUrl": { "type": "string", "format": "uri", "description": "Hashed machine-readable agreement, .../<code>/<hash>.json" },
        "rank": { "type": "integer", "minimum": 1, "description": "Ranked groups only; lower is more restrictive for the entity" },
        "requirement": { "enum": ["required", "optional"], "description": "Multiple groups only" }
      },
      "additionalProperties": false
    },
    "agreementRecord": {
      "type": "object",
      "required": ["version", "references", "agreementId", "created", "ids", "permitted", "prohibited", "validRoles"],
      "properties": {
        "version": { "type": "integer", "minimum": 1 },
        "references": {
          "type": "array",
          "minItems": 1,
          "items": { "type": "string", "format": "uri" },
          "description": "Hashed human-readable texts: the agreement, any legal agreement, vocabularies such as DPV"
        },
        "agreementId": { "type": "string", "format": "uuid" },
        "created": { "type": "integer", "description": "Epoch milliseconds" },
        "ids": {
          "type": "array",
          "items": { "$ref": "#/$defs/did" },
          "description": "If the entity's DID is listed, the entity MUST sign before the agreement is valid"
        },
        "permitted": { "type": "array", "items": { "type": "string" } },
        "prohibited": { "type": "array", "items": { "type": "string" } },
        "validRoles": { "type": "array", "items": { "type": "string" } }
      },
      "additionalProperties": true
    },
    "signature": {
      "type": "object",
      "required": ["version", "id", "signedOn", "type", "jws"],
      "properties": {
        "version": { "type": "integer" },
        "id": { "type": "string" },
        "signedOn": { "type": ["integer", "string"] },
        "type": { "const": "JWS/JCS" },
        "jws": { "type": "string" }
      },
      "additionalProperties": false
    },
    "signer": {
      "type": "object",
      "required": ["signature", "publicKey"],
      "properties": {
        "signer": { "$ref": "#/$defs/did", "description": "DID of the signing party (or its delegate)" },
        "signature": { "$ref": "#/$defs/signature" },
        "publicKey": { "type": "string" }
      },
      "additionalProperties": false
    },
    "signedRecord": {
      "type": "object",
      "required": ["agreement", "signatures"],
      "properties": {
        "agreement": { "$ref": "#/$defs/agreementRecord" },
        "signatures": { "type": "array", "minItems": 1, "items": { "$ref": "#/$defs/signer" } },
        "auditRecord": { "type": "object", "description": "MCNP level 3 zero-knowledge audit record, if present" }
      },
      "additionalProperties": false
    },
    "offeringGroup": {
      "type": "object",
      "required": ["type", "format", "agreements"],
      "properties": {
        "type": { "$ref": "#/$defs/agreementType" },
        "format": { "enum": ["hidden", "ranked", "multiple"] },
        "title": { "type": "string", "maxLength": 200 },
        "agreements": { "type": "array", "minItems": 1, "items": { "$ref": "#/$defs/agreementRef" } }
      },
      "additionalProperties": false
    }
  }
}
```

## Validity rules used by the MyTerms tasks

1. A signed record is a valid agreement only when **every party whose DID is in `ids` has a verifying signature** in `signatures`. (Stricter than MCNP, which requires only the entity's signature when listed; in the MyTerms tasks both parties are always listed.)
2. Each signature is a JWS over the JCS canonicalization of `agreement` (MCNP §4.1 level 2), verified with `publicKey`, and `publicKey` MUST be a verification method of `signer` (directly or through a `capabilityDelegation` of type `myterms`).
3. Every URL in `agreement.references` MUST resolve to content whose hash matches the URL.
4. Ranked comparison uses MCNP §2.5: a person's acceptance of rank *n* accepts rank *n* and lower; an entity's requirement of rank *n* needs rank *n* or higher.
