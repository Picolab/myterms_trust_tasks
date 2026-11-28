# MyTerms Trust Tasks

Draft [Trust Task](https://trusttasks.org/) specifications for making, ending and checking **IEEE 7012 (MyTerms)** agreements between agents.

MyTerms makes the individual the first party: a person proffers privacy terms chosen from a neutral roster of standard agreements, an organization accepts one, both sign, and both keep the record. These specs let agents (personal agents, Verifiable Trust Agents, picos, MCP agents) do that over any Trust Task transport (DIDComm v2, TSP, HTTPS) in one round trip, with the organization's acceptance returned as verifiable evidence.

**Status:** drafts in a private namespace (`https://picolabs.io/tasks/myterms/...`). Not yet submitted to the trusttasks.org registry. Feedback welcome through issues.

## Design in one paragraph

The [MyTerms Contract Negotiation Protocol (MCNP)](https://datatracker.ietf.org/doc/html/draft-curtis-myterms-02) defines both **artifacts** (agreement types and codes, hash-addressed agreement texts, the agreement record, the signed record) and an **HTTP exchange** (endpoints, headers and browser flows). These specs reuse MCNP's artifacts, so an agreement made between agents is the same signed record as one made on a website, and define the exchange natively in Trust Tasks. See [docs/rationale.md](docs/rationale.md).

## Specs

| Spec | Purpose |
|---|---|
| [mcnp-artifacts](specs/mcnp-artifacts.md) | Shared schema component: MCNP's artifacts, pinned to draft-curtis-myterms-02 |
| [myterms/offerings](specs/offerings.md) | Which agreements an organization accepts, overall or for one activity |
| [myterms/proffer](specs/proffer.md) | The person offers pre-signed acceptable agreements; the organization accepts one and countersigns. The response is outcome evidence |
| [myterms/terminate](specs/terminate.md) | Either party ends an agreement; the other acknowledges |
| [myterms/records](specs/records.md) | Either party fetches the other's copies of their shared records |

## Implementations

| Implementation | Status |
|---|---|
| [Pico engine](https://github.com/Picolab/pico-engine) | In progress |
| OpenVTC VTA | Proposed |

Two interoperable implementations are needed before the specs can move to `candidate` in the Trust Tasks registry.

## References

- IEEE 7012-2025, Standard for Machine Readable Personal Privacy Terms: https://standards.ieee.org/ieee/7012/7192
- MCNP, draft-curtis-myterms-02: https://datatracker.ietf.org/doc/html/draft-curtis-myterms-02
- Trust Tasks framework: https://trusttasks.org/SPEC.md

## License

[MIT](LICENSE)
