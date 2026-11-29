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

**Status:** draft, private namespace (revised 2026-11-29). Part of the MyTerms Trust Task set; see [rationale](../docs/rationale.md).

## Purpose

Reusable JSON Schema definitions for the **artifacts** defined by the MyTerms Contract Negotiation Protocol (MCNP), [draft-curtis-myterms-02](https://datatracker.ietf.org/doc/html/draft-curtis-myterms-02): agreement references, agreement records, signatures, signed records and offering groups. The MyTerms Trust Tasks cite these so that an agreement made over Trust Tasks is the same kind of artifact as one made through MCNP's HTTP exchange.

This is a **shared schema component** in the sense of the Trust Tasks framework (§6.6): it is not a Type URI, it is versioned on its own, and consumers MUST pin this version. It supplies no defaults for governance values.

MCNP's HTTP exchange (endpoints, headers, on-demand and continuous modes) is **not** part of this component.

## Roster assumptions (deliberately loose)

As of November 2026, how the MyTerms roster is published is still open. This component is written to work with whatever the roster turns out to be, and to tighten later.

| Topic | What we know | What this component assumes |
|---|---|---|
| **Which agreements exist** | MCNP Table 1 (`SD-BASE` … `SD-BASE-ATP3`) is an *example set*. The set published at [myterms.info](https://myterms.info/ieee7012-standards/) for the pilot is `SD-BASE`, `SD-BASE-DP`, `PDC-AI`, `PDC-GOOD`, `PDC-INTENT` | Codes come from the roster an entity offers. **No code list is built in** and codes carry **no inherent order** |
| **Ordering** | MCNP's ranked groups let an entity assign ranks. Real agreements aren't a single permissiveness ladder (`SD-BASE-DP` adds a right for the person, not a permission for the entity) | Order comes **only** from the `rank` an entity assigns in a ranked offering group |
| **Hosting** | MCNP requires Markdown with a content hash in the URL. 7012 specifies no technology. The MyTerms site describes plain-language, machine-readable and legal formats, without naming formats or hashes | References may be MCNP-style hashed URLs **or** any stable URL **plus a digest** of its content. The digest travels with the reference |
| **Code case** | MCNP's JSON uses lowercase (`sd-base`); the MyTerms site uses uppercase (`SD-BASE`) | Codes compare **case-insensitively**. Producers SHOULD use lowercase |
| **Legal text** | MCNP has a `legal` agreement type; the MyTerms site treats legal text as one format of each agreement | `legal` stays a type for MCNP compatibility; a record may instead reference an agreement's legal text with `role: "legal"` |
| **Versions** | The pilot set is expected to be revised | A version is identified by URL + digest. Old versions MUST remain verifiable, so signers SHOULD keep or be able to fetch the exact text they signed |

**Which roster to trust is configuration**, not protocol. An implementation MUST only accept agreements from rosters it is configured to trust. Test rosters are fine for development and MUST NOT be trusted in production.

## Normative references

- MCNP, draft-curtis-myterms-02, §2 (Hosting agreements) and §4 (Signing agreements), except where the roster assumptions above relax MCNP's hosting rules.
- RFC 7515 (JWS), RFC 8785 (JCS), W3C DID Core, W3C DPV, Multiformats (multibase, multihash).

## Definitions

| Definition | MCNP source | Notes |
|---|---|---|
| `agreementType` | §2.1 | `relationship`, `pdc`, `legal` |
| `agreementCode` | §2.2 | A roster code, e.g. `sd-base`, `pdc-ai`. Case-insensitive. No inherent order |
| `reference` | §2.3 (relaxed) | A hosted text: `url`, optional `digestMultibase`, optional `role` and `mediaType`. A bare URL string is allowed when it is an MCNP-style hashed URL |
| `agreementRef` | §2.3, §2.5 | An offered agreement: type, code, references, optional `rank` / `requirement` |
| `agreementRecord` | §2.4 | The agreement instance that gets signed |
| `signature` | §4.1 level 2 | `version`, `id`, `signedOn`, `type: "JWS/JCS"`, `jws` |
| `signedRecord` | §4.1, §4.2 | An agreement record with one or more signatures (see note) |
| `offeringGroup` | §2.5 | A group of agreements of one type in `hidden`, `ranked` or `multiple` format |

**Note on multiple signatures.** MCNP shows a single-signer submission (`agreement.agreement`, `agreement.signature`, `publicKey`) and a `signatures` array on retrieval of signed agreements. A countersigned record needs two signatures, so `signedRecord` uses an array of signer entries. To confirm with the MCNP author.

**Note on record instances.** It is not yet confirmed how a signed agreement record instance relates to the roster's machine-readable agreement. This component assumes `permitted`, `prohibited` and `validRoles` are copied from the roster's machine-readable form when it provides them, with the roster texts in `references`. Because the roster's machine-readable format isn't settled, those three members are optional here.

## Schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://picolabs.io/tasks/components/mcnp-artifacts/0.1",
  "title": "MCNP artifacts (draft-curtis-myterms-02, relaxed hosting)",
  "$defs": {
    "agreementType": {
      "enum": ["relationship", "pdc", "legal"]
    },
    "agreementCode": {
      "type": "string",
      "pattern": "^[A-Za-z0-9]+(-[A-Za-z0-9]+)*$",
      "maxLength": 64,
      "description": "Roster code; compare case-insensitively; no inherent order"
    },
    "did": {
      "type": "string",
      "pattern": "^did:[a-z0-9]+:.+$"
    },
    "reference": {
      "anyOf": [
        {
          "type": "string",
          "format": "uri",
          "description": "MCNP-style hashed URL (.../<code>/<hash>.<ext>); the hash in the URL is the digest"
        },
        {
          "type": "object",
          "required": ["url"],
          "properties": {
            "url": { "type": "string", "format": "uri" },
            "digestMultibase": { "type": "string", "pattern": "^[a-zA-Z0-9]+$", "description": "Multibase-encoded multihash of the content at url; required unless url is an MCNP-style hashed URL" },
            "role": { "enum": ["agreement", "plain", "machine", "legal", "vocabulary", "other"] },
            "mediaType": { "type": "string", "maxLength": 128 }
          },
          "additionalProperties": false
        }
      ]
    },
    "agreementRef": {
      "type": "object",
      "required": ["type", "code", "references"],
      "properties": {
        "type": { "$ref": "#/$defs/agreementType" },
        "code": { "$ref": "#/$defs/agreementCode" },
        "title": { "type": "string", "maxLength": 200 },
        "references": { "type": "array", "minItems": 1, "items": { "$ref": "#/$defs/reference" } },
        "url": { "type": "string", "format": "uri", "description": "MCNP compatibility: HTML version" },
        "jsonUrl": { "type": "string", "format": "uri", "description": "MCNP compatibility: hashed machine-readable version" },
        "rank": { "type": "integer", "minimum": 1, "description": "Ranked groups only; assigned by the entity; lower is more restrictive for the entity" },
        "requirement": { "enum": ["required", "optional"], "description": "Multiple groups only" }
      },
      "additionalProperties": false
    },
    "agreementRecord": {
      "type": "object",
      "required": ["version", "references", "agreementId", "created", "ids"],
      "properties": {
        "version": { "type": "integer", "minimum": 1 },
        "code": { "$ref": "#/$defs/agreementCode" },
        "references": {
          "type": "array",
          "minItems": 1,
          "items": { "$ref": "#/$defs/reference" },
          "description": "The agreement's texts (and any legal text or vocabulary), each with a verifiable digest"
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
3. Every entry in `agreement.references` MUST be verifiable: the content at its URL matches its `digestMultibase`, or, for a bare string, the hash in an MCNP-style hashed URL. A reference with neither is invalid.
4. Every reference MUST come from a roster the verifier is configured to trust.
5. Ordering exists only within a ranked offering group, by the entity's assigned `rank` (MCNP §2.5): a person's acceptance of rank *n* accepts rank *n* and lower; an entity's requirement of rank *n* needs rank *n* or higher. Codes have no order outside a group.

## What would let this tighten

When the roster publishes stable, versioned URLs and a named machine-readable format (MCNP's hashed Markdown/JSON or otherwise), a later version of this component can require that format, make `permitted` / `prohibited` / `validRoles` required again, and list the roster's codes informatively.
