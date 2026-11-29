# Rationale: MyTerms as native Trust Tasks

**Status:** draft, 2026-11-28. Companion to the specs in [`../specs/`](../specs/). Where this document and a spec differ, the spec is newer.
**Decision:** use the MyTerms Contract Negotiation Protocol's **artifact definitions** (agreements, codes, hashed hosting, the agreement record, the signed record) so agreements stay compatible with the rest of the MyTerms world, and define the **exchange natively as Trust Tasks**. MCNP's HTTP operations are not carried as a protocol family.

**References:** [Trust Tasks framework spec](https://trusttasks.org/SPEC.md) · [trusttasks.org registry](https://trusttasks.org/) · [MCNP, draft-curtis-myterms-02](https://datatracker.ietf.org/doc/html/draft-curtis-myterms-02) · [IEEE 7012-2025](https://standards.ieee.org/ieee/7012/7192)

---

## Summary

- **MCNP is two things:** artifacts (what an agreement is and how it's signed) and an HTTP exchange (endpoints, headers, flows). We need the first and not the second. Trust Tasks already supplies discovery, messaging, identity, proofs, threading and evidence.
- **Four native tasks:** `myterms/offerings` (what the entity accepts), `myterms/proffer` (the person's acceptable agreements, pre-signed), `myterms/terminate`, and `myterms/records`.
- **One round trip makes an agreement.** The person proffers a set; the entity **accepts one and countersigns**; the countersigned record comes back as outcome evidence. That's 7012's own wording: the first party points to a set, the second party accepts one, both sign.
- **Records are MCNP records.** An agreement made over Trust Tasks is the same kind of signed record as one made through MCNP's HTTP flow, so agents and auditors can treat them alike.
- **Gaps MCNP leaves (termination, activity scope, required countersignature) are ours to define** in the exchange, without waiting on MCNP.

---

## 1. Why native, not carried

| | Carry MCNP as a protocol family | Native exchange, MCNP artifacts (chosen) |
|---|---|---|
| Shape | Five REST-shaped operations (list, prefs set/get, sign, signed get) | One request, one evidence-bearing response |
| Who chooses | Person's agent picks and signs; entity signature optional | Entity accepts one and countersigns, as 7012 says |
| Gaps | Must go into MCNP before we can use them | Defined in our tasks |
| Versioning | Lockstep with a changing individual draft | Only the artifact schemas are pinned |
| Second MyTerms protocol? | No | Only the exchange is ours. The agreement and its signature stay MCNP's |
| Websites | — | Unchanged: agents still speak MCNP over HTTP to sites that offer it |

Carrying an external protocol is something the Trust Tasks framework supports (protocol families, `carries`), but it fits protocols that are already message-shaped. MCNP's operations are shaped by HTTP, and mirroring them would import that shape.

(Observation, not our problem: MCNP would be easier to reuse if its artifact definitions and its HTTP exchange were separate specs.)

## 2. What we take from MCNP

Normative references to draft-curtis-myterms-02, pinned. Published as a Trust Tasks **shared schema component** ([mcnp-artifacts](../specs/mcnp-artifacts.md); framework §6.6: reusable, separately versioned fragments that consumers pin) so every task cites the same definitions.

| Artifact | From MCNP | Used for |
|---|---|---|
| Agreement types | Relationship, Personal Data Contribution (PDC), Legal | Typing offers and records |
| Codes | Whatever the roster publishes. MCNP's Table 1 (`SD-BASE` … `SD-BASE-ATP3`) is an example; the pilot set at myterms.info is `SD-BASE`, `SD-BASE-DP`, `PDC-AI`, `PDC-GOOD`, `PDC-INTENT`. No inherent order | Identifying agreements |
| Hosted agreement texts | MCNP: Markdown with content hash in the URL. Relaxed here: any stable URL plus a digest carried with the reference | `references` in records; tamper evidence |
| Agreement record | `version`, `references`, `agreementId`, `created`, `ids`, `permitted`, `prohibited`, `validRoles` | The thing that gets signed |
| Signed record | The record plus signatures (`version`, `id`, `signedOn`, `type: "JWS/JCS"`, `jws`) and public keys. We use MCNP's `signatures` array form so a record can carry both parties' signatures | Person's signature and entity's countersignature |
| Attestation levels | Level 2 (JWS over JCS, EdDSA) required; level 3 (zero-knowledge audit record) optional | Level 1 (checkbox) doesn't apply between agents |
| Capability delegation | DID `capabilityDelegation` of type `myterms` | An always-on agent (VTA, pico) signing for the person |
| Group formats | ranked, multiple, hidden, with MCNP's rank semantics | Structuring offerings and proffers |

**Roster flexibility.** How the MyTerms roster is published is still open (November 2026): the MyTerms site lists the pilot agreements and describes plain-language, machine-readable and legal formats, but no hosting format or hashes. The component therefore builds in no code list and no code ordering, accepts any stable URL plus digest, and treats which rosters to trust as configuration. See [mcnp-artifacts](../specs/mcnp-artifacts.md#roster-assumptions-deliberately-loose).

What we don't take: `.well-known/myterms-configuration`, the `/agreements`, `/prefs` and `/agreements/signed` endpoints, the `X-MyTerms-Agreements` header, on-demand and continuous modes, and HTTP status codes.

**Validity rule we rely on:** in MCNP, if the entity's DID is in a record's `ids`, the entity must sign before the agreement is valid. Every record in our exchange names both parties in `ids`, and we require a verifying signature from every party listed, so a person's signature alone never makes an agreement. That's what makes pre-signing in a proffer safe (§3.2).

## 3. The tasks

Type URIs in a private namespace until registry acceptance, e.g. `https://picolabs.io/tasks/myterms/proffer/0.1`; registry form would be `https://trusttasks.org/spec/myterms/<name>/<MAJOR.MINOR>`.

| Task | Direction | Purpose | `sideEffects` | Proof (req / resp) | Retention |
|---|---|---|---|---|---|
| `myterms/offerings` | Person → entity | Which agreements the entity accepts, overall or for a scope | `none` | recommended / recommended | `transient` |
| `myterms/proffer` | Person → entity | Offer acceptable agreements; entity accepts one and countersigns | `mutating` | required / **required** | **`durable`** |
| `myterms/terminate` | Either → other | End an agreement | `destructive` | required / required | `durable` |
| `myterms/records` | Either → other | Ask for the counterparty's copies of signed records | `none` | required / required | `exchange` |

### 3.1 `myterms/offerings`

**Request payload:** optional `scope` (an activity identifier from a previous offerings response).

**Response payload:** groups in MCNP's format (type, format: ranked / multiple / hidden, entries with `code`, hashed `url`, `jsonUrl`, `rank`), plus the `scopes` the entity distinguishes (e.g. `forum-posts`, `event-registration`) and any group requirements per scope.

`trust-task-discovery` only says the MyTerms tasks are supported; `offerings` says what the entity will agree to. Responders answer per channel, so offerings can differ by relationship or activity. Advisory like discovery: an offering isn't an acceptance.

### 3.2 `myterms/proffer`

The core task. It implements 7012 directly: the first party points to a set of acceptable agreements, and the second party accepts one.

**Request payload:**

| Member | Meaning |
|---|---|
| `offers` | Array, one per acceptable agreement: `type`, `code`, and the person's **signed record** for it (MCNP format, `ids` naming both parties) |
| `scope` | Optional. Activity the agreement applies to (PDC agreements); absent = the relationship as a whole |
| `replaces` | Optional. `agreementId` of an agreement this one supersedes; on success the old one is terminated atomically |

**Why pre-sign each offer:** the entity can then complete the agreement by countersigning, in one round trip. Unchosen offers stay invalid, because each names the entity in `ids` and the entity never signed them.

**Choosing:** the entity accepts **one** offer that meets its requirements. Where the entity's offerings rank the agreements, MCNP's rank semantics define what "meets" means, using the ranks the entity assigned (codes themselves have no order). Which qualifying offer to accept is the entity's choice, as in 7012. Where qualifying offers are ranked, the spec RECOMMENDS the lowest-ranked one: the one the entity ranked most restrictive for itself (data minimization). Note this differs from MCNP's HTTP negotiation, which signs the most permissive mutual agreement.

**Success response (`#response`):** the accepted signed record **with the entity's countersignature added**. Declared as **outcome evidence** (framework item 20):

- `proof` and `issuedAt` required; `durable` retention;
- bound to the proffer by its `id` and task digest;
- `recipient` required on the request, so the response's proof verifies under the party that was asked.

**Errors (`trust-task-error`, task-specific codes):**

| Code | Meaning | `details` |
|---|---|---|
| `noAcceptableAgreement` | None of the offers meets the entity's requirements | The entity's offerings for this scope, so the person's agent can show the choice and send a new proffer |
| `agreementHashMismatch` | A record's `references` don't match the hosted text | Which offer |
| `unknownCode` | A code the entity doesn't recognize | Which code |
| `invalidOfferSignature` | A person's JWS doesn't verify, or `ids` doesn't name both parties | Which offer |
| `unknownScope` | `scope` isn't one the entity offers | Valid scopes |
| `unknownAgreement` | `replaces` names an agreement the entity doesn't hold | — |

No negotiation: an error ends the exchange, and the person's agent may send a new proffer. 7012 puts party-to-party negotiation out of scope.

**Suspension:** the entity may hold a proffer in `suspended` for legal or human review before countersigning.

### 3.3 `myterms/terminate`

MCNP defines no termination, so this is new. Either party may send it: the person ending the agreement, or the entity (for example, when it stops offering a service).

**Request payload:** `agreementId`, the signed record's digest, optional `effective` time (default now), optional `reason`.

**Success response:** acknowledgment, signed, declared as outcome evidence: proof that the counterparty received the notice. What termination means legally (data deletion, retention periods) is whatever the agreement's text says; the task only establishes that notice was given and acknowledged.

`destructive`: the binding re-checks authority before executing it.

### 3.4 `myterms/records`

**Request payload:** optional `agreementId` (absent = all records for this relationship).
**Response payload:** the signed records the responder holds, with attestation level and status (active, terminated, superseded).

This makes "both sides keep the record" checkable: either party can compare its copy with the other's. The responder returns only records the requester is a party to.

## 4. Spec declarations (framework §7.3)

| Item | Decision |
|---|---|
| 5. Parties | Person agent and entity agent; `identifierScope` pairwise preferred (the relationship's did:peer), public allowed for first contact |
| 8. Proof | Required on everything consequential (`proffer`, `terminate`, `records`) and on their responses: these documents are retained and relied on beyond the consumer, which framework §4.7.2 says requires a proof |
| 9. Errors | As in §3.2, plus standard framework codes |
| 13. Side effects | As in the §3 table |
| 14. Exposure | `proffer`: `ingests: personal` (preferences, signatures). `records`: `discloses: metadata`, since only records the requester is already party to are returned. `offerings`: `discloses: metadata`. `actsAsSubject`: false throughout. (The framework's `discloses` values are none / metadata / secret; `personal` is only an `ingests` value) |
| 15. Authorization evidence | `proffer`: none beyond the relationship. `terminate`: a party to the agreement |
| 17. Freshness | `issuedAt` mandatory on consequential tasks; five-minute acceptance windows in the drafts |
| 18. Retention | `durable` for `proffer` and `terminate`, because both sides must keep the agreement and its ending |
| 20. Outcome evidence | `proffer` and `terminate` success responses |
| 23. `carries` | **Not used** |

## 5. Interop with MCNP over HTTP

- **Same records.** A record countersigned through `myterms/proffer` and one signed through MCNP's HTTP flow are the same artifact, so a person's agent can hold both kinds and an auditor can verify either.
- **Websites.** A person's agent talks MCNP HTTP to websites that offer it, and Trust Tasks to agents that support them.
- **Entity side.** An entity can offer both: an organization's agent could expose MCNP HTTP endpoints for browsers and `myterms/*` tasks for agents, backed by the same records and policies.
- **Termination crosses over** only where both sides speak Trust Tasks, until MCNP defines its own.

## 6. Implementations

**Picos** (Picolabs pico engine), in progress:

- A proffer arrives as `trust_task:received`; the binding validates envelope, proof, audience, freshness and duplicates; the handler checks the offers against the channel's offerings, chooses, and countersigns; the domain fact `myterms:agreement_accepted` lets other rulesets update channel policy.
- **Countersigning needs engine support:** MCNP's JWS/JCS signature must be made with the pico's key, which is engine-held and not KRL-readable. The engine needs a signing primitive for JWS over JCS (alongside the Data Integrity proofs the Trust Task binding already needs).
- `offerings` answers from the channel the request came in on, so per-activity offerings fall out of per-channel schemas.
- Records live in entity state, so they move with the pico.

**OpenVTC VTA** (with Keyring as its UI): proposed. A second, independent implementation is required before the specs can reach `candidate`.

## 7. Process

| Step | With | Notes |
|---|---|---|
| 1. Draft specs in a private namespace | — | **Done (drafts):** this repository. Shared schema component for the MCNP artifacts, pinned to -02 |
| 2. Early heads-ups | Customer Commons / MyTerms Alliance, MCNP author, OpenVTC maintainers, DTGWG Trust Tasks task force | Under way |
| 3. Implement twice | Pico engine; OpenVTC VTA or an independent reference agent | Two interoperable implementations are required for `candidate` |
| 4. Demo | IIW session | Rough consensus with the people involved in the room |
| 5. Submit to the registry | DTGWG Trust Tasks task force | Specs are mirrored in trustoverip/dtgwg-trust-tasks-tf `specs/`. Slug assignment follows a separate registry policy: ask the task force |
| 6. Promote | — | `draft` → `candidate` (two implementations) → `standard` (90-day stability window) |

## 8. Open questions

- How will the roster be published: stable versioned URLs, and which machine-readable format? (Open in MyTerms as of November 2026; the component is deliberately loose until it's settled.)
- How does a signed record **instance** relate to the roster's machine-readable agreement? (Copy `permitted`/`prohibited` from the roster JSON and reference it by hash? Confirm against MCNP's intent.)
- MCNP shows one `signature` on submission and a `signatures` array on retrieval; is the array form right for countersigned records?
- Should the spec RECOMMEND the lowest-ranked qualifying offer (§3.2), or leave the choice entirely to the entity?
- Is MCNP's Table 1 meant to be aligned with the roster's actual agreements?
- How should `scope` identifiers be defined: free-form per entity, or a small shared vocabulary (e.g. DPV purposes)?
- Does a pinned shared schema component for MCNP artifacts need the MCNP author's agreement, or is a normative reference to the draft enough?
- When the entity terminates, should the task carry anything about data already collected, or is that left entirely to the agreement's text?
- The specs' front-matter key names follow the framework's §7.3 items but haven't been checked against an existing registry spec; do that before submission.
