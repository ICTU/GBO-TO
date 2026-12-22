# ADR-0051: One OAuth client per consumer and integrator, a proof per source, and one status list

- Status: accepted
- Date: 2026-12-22 (split from [ADR-0047](0047-consent-proof-lifetime.md))
- Satisfies: [S01](https://ictu.github.io/GBO-PSA/main/capabilities/#s01-toestemmingsregistratie), [S04](https://ictu.github.io/GBO-PSA/main/capabilities/#s04-organisatie-authenticatie-vertrouwensstelsel), [S05](https://ictu.github.io/GBO-PSA/main/capabilities/#s05-autorisatie)
- Amends: [ADR-0032](0032-consent-proof.md) (the claims and the audience of the proof, and the status check), [ADR-0034](0034-integrator-delegation.md) (the mandate check at each request), and [ADR-0015](0015-contract-acceptance-by-policy.md) (the data for contract acceptance)
- Deliberation: [ADR-0032](0032-consent-proof.md) (option 3), [R10](../risks.md#r10), [Q-46](../traceability/open-questions.md#q-46), [Q-69](../traceability/answered-questions.md#q-69), [Q-102](../traceability/open-questions.md#q-102)

## Context and problem statement

[ADR-0032](0032-consent-proof.md) has one proof for all sources of a
consent, and the PDP asks the register for the status at every request.
[ADR-0034](0034-integrator-delegation.md) checks the mandate of an
integrator at every request too. This has four effects:

- The register is a dependency of every DvTP decision
  ([R10](../risks.md#r10)), and it sees every use of a consent.
- Every source sees the scopes of the other sources.
- The proof names no service and no integrator. So the PDP cannot check
  the purpose, and any integrator of the consumer can use the proof.
- Every source needs the admission register for its decisions.

A proof that lives for minutes does not remove the load. Every consent in
use then needs a refresh every few minutes, at the register and at BSNk.

## Decision

### Client and parties

- An OAuth client is one combination of a consumer and an integrator, if
  there is one. The `client_id` stays the same if services change. It is a
  UUID version 7 (RFC 9562) without a meaning, because the browser of the
  citizen shows it.
- The registration links the client to one or more services. A service is a
  use case with its purpose, for example the purchase of a house. Each
  service resolves into data sets, and these are the OAuth scopes.
- A scope names a data set at a source, in the form
  `<source>:<data set>:<part>` ([glossary](../glossary.md)). Examples are
  `bd:ib:2025` and `duo:studieschuld`, which has no part. One service can
  hold scopes of more than one source, as FR-38 asks. The citizen gives one
  consent for them.
- The source publishes its scopes
  ([ADR-0016](0016-source-owned-metadata.md)). A scope for a year is
  published as the pattern `bd:ib:<year>` with the allowed years.
- Who owns a service with scopes of several sources is not decided yet. The
  working assumption is that the management organization registers the
  services.
- The registration of a service holds its maximum validity period
  ([Q-13](../traceability/open-questions.md#q-13)).
- A request names one service, in `authorization_details`
  ([ADR-0045](0045-pushed-consent-request.md)). The consent facility
  refuses a service or a data set that is not registered for the client.
- The consent facility takes the parties from the FSC grant. The delegator
  is the consumer, and the delegatee is the integrator. Without a
  delegation, the calling peer is the consumer.
- The proof names the client (`client_id`, and `azp` for the NL GOV
  profile), the consumer (`dienstverlener_oin`), the integrator
  (`act.sub`), and the service. The service and the scopes are in
  `authorization_details`, with only the part for that source (RFC 9396,
  section 9.1). The claim `sub` of an access token stands for the citizen
  (RFC 9068), so it does not hold the consumer.
- The PDP compares the consumer and the integrator with the parties of the
  FSC call. If they differ, the PDP denies with `CONSENT_ACTOR_MISMATCH`.

Thus the PDP can tell the service, and with it the purpose, from the proof.

### One proof for each source

- A consent can cover more than one source. The citizen gives one consent,
  and the consumer gets one refresh token for it
  ([ADR-0047](0047-consent-proof-lifetime.md)).
- The consumer gets a separate proof for each source. It names the source
  in the `resource` parameter of a token request (RFC 8707). The code gives
  the proof for one source, and the refresh token gives the others.
- The proof has that source as `aud`. It holds the scopes and the encrypted
  values of that source only. So a source does not see which other sources
  the consent covers.
- The consent facility makes the first proof for every source at the
  decision, while the citizen is logged in. It holds these proofs until the
  consumer fetches them, for a set maximum of some minutes. After that, the
  consumer gets the proof with a refresh. This is a limited exception to
  [REQ-69](../requirements/pseudonymization.md#req-69).
- The value of `resource` is a URI with the OIN of the source. Its form is
  open.

RFC 9700 recommends an access token for one resource server (section 2.3).
[ADR-0038](0038-asi-data-service-per-source.md) makes the same choice for
the ASI. FR-38 speaks of one proof for all sources. This design has one
consent and one refresh token, and differs on the proof.

### Status list

- The register publishes one signed status list for all sources (Token
  Status List, `draft-ietf-oauth-status-list`). The proof refers to its
  place in the list.
- The list names nobody. It holds one status for each position, and no
  citizen, consumer, or consent. The register chooses the positions at
  random. Apart from the register, only a party that has seen the proof
  knows its position.
- Only the PDP of a source can fetch the list.
  [REQ-76](../requirements/consent.md#req-76) limits a status to a source
  that offers the service of the consent. With one list, every PDP gets the
  status of all positions. Whether REQ-76 must change for this is not
  decided yet.
- The PDP fetches the list over FSC at a set interval, through the FSC
  service `consent-status`. It checks every request against its own copy.
- The PDP fetches the public keys of the register together with the list. It
  keeps them as long as its copy of the list is usable. On an unknown `kid`,
  it fetches the keys again.
- A change takes effect within the propagation time of
  [REQ-75](../requirements/consent.md#req-75). Its value is open
  ([Q-47](../traceability/open-questions.md#q-47)).

The list gives the status of the proof. The consent facility derives that
status from everything that the proof depends on:

| Event | Status of the proof | Refresh |
|---|---|---|
| The citizen revokes the consent | invalid | refused |
| The consumer or the integrator is suspended | suspended | refused until the suspension ends |
| The mandate of the integrator ends | invalid | refused |
| The admission of the consumer or the integrator ends | invalid | refused |
| A service ends for the client | invalid, only for that service | refused |
| BSNk revokes a key version of a source | invalid, only for that source | gives a new proof with new values |

What happens if only a data set leaves a service is open
([Q-95](../traceability/open-questions.md#q-95)).

The PDP uses these reason codes:

| Situation at the PDP | Reason code |
|---|---|
| The position is invalid | `CONSENT_WITHDRAWN` |
| The position is suspended | `PARTY_NOT_ACTIVE` |
| There is no list, or the copy is too old | `CONSENT_STATUS_UNAVAILABLE` |

The list does not say why a proof is invalid or suspended. The register
holds the reason.

A suspension changes the status of the proof. The consent does not change,
as [REQ-110](../requirements/admission.md#req-110) asks.

For a data request, the PDP does not read the admission register. Only the
consent facility reads it. This works because the proof names the
integrator.

### Contract acceptance

A source accepts an FSC contract before the first proof exists, so the
status list does not cover it. The consent facility publishes a second
signed list for each source, the client list. It holds every client that
has, or had, a scope at that source. Each entry has the consumer, the
integrator if there is one, the current scopes, and the status: active or
suspended. The PDP fetches it in the same way as the status list.

The FSC Manager gives the contract policy the peer IDs and the grant types
([ADR-0015](0015-contract-acceptance-by-policy.md)). The policy accepts the
contract if the list holds a client with the same parties. The reason codes
stay the same:

| Reason code | Refuses when |
|---|---|
| `PARTY_NOT_IN_REGISTRY` | No client names this party |
| `PARTY_NOT_ACTIVE` | The client is suspended |
| `SOURCE_NOT_ALLOWED` | The client has no scope at this source any more |
| `DELEGATION_NOT_REGISTERED` | No client combines this consumer and this integrator |

A contract belongs to the parties and one FSC service of a source. So a
client needs one contract for each source that its services use.

The client list covers DvTP only. The issuance facility and the ASIP have
an agreement with the source outside FSC, and the FSC contract follows
from that agreement. The contract policy checks these parties on a
separate route, against the actor lists of the EUDI rules
(`designated_issuers` and `asip`). Their data requests already use these
lists ([ADR-0031](0031-regime-from-evidence.md)). No party can be on an
actor list and on the client list
([REQ-74](../requirements/authorization.md#req-74)). The source holds both
lists, so its policy can check this.

### Change of integrator

A consent belongs to the consumer, so it survives a change of integrator.
A proof and a refresh token belong to the client, so the new integrator
needs its own. The citizen does not consent again. A migration has these
steps:

1. The consumer registers the new integrator for the same services, with the
   end date of the old one. This creates a new client.
2. The consumer, the new integrator, and each source sign new FSC
   contracts. The consent facility does the same.
3. The consumer gives the new integrator the `consent_id` of each running
   consent.
4. The new integrator requests a refresh token and a proof for each
   consent. The consent facility checks the consumer, the service, and the
   status of the consent. It then has BSNk transform the values.
5. Until the end date, both clients work. After it, the proofs of the old
   client are invalid, and the facility refuses its refresh tokens.

The consent facility records the migration
([REQ-123](../requirements/admission.md#req-123)). The consumer must keep
each `consent_id` itself, so that it does not depend on the old integrator.
If the old integrator is suspended, there is no overlap. The access then
stops until step 4 is complete.

## Considered options

1. A client for each combination of consumer and integrator, a proof for
   each source, and one status list (chosen).
2. The status online at every request, as in ADR-0032. A revocation then
   works at the next request. But the register is a dependency of every
   request, and it sees every use.
3. A status list for each source. This fits
   [REQ-76](../requirements/consent.md#req-76) as it is, but the register
   must publish and sign many lists.
4. One proof for all sources of the consent. Each source then sees the
   scopes of the others, and a revoked key at one source stops the proof
   at every source.
5. A proof that lives for minutes, with a refresh and without a status
   list. The lifetime then limits the delay of a revocation. Every consent
   in use needs a refresh and a transformation every few minutes.
6. The PDP reads the admission register for every request, as in ADR-0034.
   Every source then depends on two registers.

## Consequences

- The consent register is not in the query path. If the register does not answer,
  the PDP continues with its copy of the status list until that copy is
  too old.
- The register does not see which source uses which consent. This helps
  privacy, and it removes information from the audit
  ([F-68](../traceability/findings.md#f-68)).
- The status list has a delay. The PDP denies within the propagation time
  ([REQ-14](../requirements/consent.md#req-14)). The GO says that a
  revocation has direct effect, and FR-17 criterion 4 asks the same. PSA S01
  asks for the current status at the time of the request. This is a
  deviation, and those texts need other words.
- The refresh token belongs to one client, and the consent belongs to the
  consumer. A change of integrator needs a migration
  ([Q-46](../traceability/open-questions.md#q-46)).

These points are open:

- Which wording do the GO, the PSA, and FR-DvTP get for the delay?
- Which grant does the new integrator use in a migration, and who writes
  the migration playbook ([Q-46](../traceability/open-questions.md#q-46))?
- What is the propagation time of the status list
  ([Q-47](../traceability/open-questions.md#q-47))?

## Traceability

- Requirements: [REQ-14](../requirements/consent.md#req-14), [REQ-68](../requirements/consent.md#req-68), [REQ-74](../requirements/authorization.md#req-74), [REQ-75](../requirements/consent.md#req-75), [REQ-76](../requirements/consent.md#req-76), [REQ-106](../requirements/consent.md#req-106), [REQ-110](../requirements/admission.md#req-110), [REQ-123](../requirements/admission.md#req-123)
- Findings: [F-68](../traceability/findings.md#f-68) (open)
- Open questions: [Q-13](../traceability/open-questions.md#q-13) (open), [Q-46](../traceability/open-questions.md#q-46) (partly answered), [Q-47](../traceability/open-questions.md#q-47) (open), [Q-69](../traceability/answered-questions.md#q-69) (answered), [Q-95](../traceability/open-questions.md#q-95) (open), [Q-102](../traceability/open-questions.md#q-102) (open)
