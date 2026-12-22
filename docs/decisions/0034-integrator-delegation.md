# ADR-0034: An integrator connects under FSC delegation, and the consent binds the represented party

- Status: accepted
- Date: 2026-11-02
- Amended: 2026-11-23. The mandate covers the service provider and its services. It does not name a rule of a source ([REQ-106](../requirements/consent.md#req-106)). 2026-12-22. The consent facility checks the mandate at the pushed request and at each refresh, and the PDP does not read the mandate any more ([ADR-0051](0051-client-proof-per-source-status-list.md)).
- Satisfies: [S04](https://ictu.github.io/GBO-PSA/main/capabilities/#s04-organisatie-authenticatie-vertrouwensstelsel), [S05](https://ictu.github.io/GBO-PSA/main/capabilities/#s05-autorisatie), [P-01](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/), [D-11](https://ictu.github.io/GBO-PSA/main/ontwerpprincipes/)
- Deliberation: [REQ-106](../requirements/consent.md#req-106), [F-20](../traceability/findings-closed.md#f-20), [F-73](../traceability/findings-closed.md#f-73), [Q-12](../traceability/answered-questions.md#q-12), and [Q-94](../traceability/open-questions.md#q-94)

## Context and problem statement

A consumer (afnemer) can let a software party, the integrator,
call the source for it. The consent binds a consumer. The policy
compared the `dienstverlener_oin` of the consent with the FSC peer that
calls. An integrator breaks that assumption
([F-73](../traceability/findings-closed.md#f-73)). The integrator calls, but
the citizen gave consent to the consumer.

The integrator acts as processor for the consumer
([Q-12](../traceability/answered-questions.md#q-12),
[AV-06](../requirements/admission.md#av-06)). The integrator
must not get access of its own. It must act only for the consumers that
registered it ([REQ-106](../requirements/consent.md#req-106)).

## Decision

The decision has five parts:

- Transport. The integrator connects over an FSC
  `DelegatedServiceConnection` grant (grant type 3). The consumer is the
  delegator and signs the contract.
- Contract admission. The contract decision of the source admits a
  delegated grant only if the client list of the consent facility combines
  this consumer and this integrator. If not, the decision refuses with
  `DELEGATION_NOT_REGISTERED`
  ([ADR-0015](0015-contract-acceptance-by-policy.md),
  [ADR-0051](0051-client-proof-per-source-status-list.md)).
- Mandate. The admission register records which consumers an integrator
  represents in `integrations`. The consent facility reads these mandates.
  It checks the mandate at the pushed request and at each refresh.
- Request time. The proof names the consumer and the integrator. The PDP
  compares both with the parties of the FSC call, and it does not read the
  admission register. The engine applies this comparison to every consent
  rule. No rule can leave it out.
- Consent binding. The consent binds the represented party. That is the
  FSC delegator, or the calling peer if there is no delegator. The
  consent gives the integrator no mandate.

The mandate and the status of the parties give these outcomes:

| Situation | Pushed request | Refresh ([ADR-0047](0047-consent-proof-lifetime.md)) | Data request |
|---|---|---|---|
| The mandate is missing, starts later, or is for another service | `INITIATION_MISMATCH` | — | — |
| The mandate ended | `INITIATION_MISMATCH` | `invalid_grant` | `CONSENT_WITHDRAWN` |
| The integrator or the consumer is suspended | `PARTY_NOT_ACTIVE` | `unauthorized_client` | `PARTY_NOT_ACTIVE` |
| Another integrator than the proof names | — | `invalid_grant` | `CONSENT_ACTOR_MISMATCH` |
| The admission register is unavailable | `503` with `ADMISSION_REGISTER_UNAVAILABLE` | `503` | No effect |

At a data request, an ended mandate or a suspension reaches the source
through the status list. It takes effect within the propagation time
([REQ-75](../requirements/consent.md#req-75)).

## Scope of the mandate

The mandate names the service provider and one or more of its services. A
service is a use case, with its purpose and its data sets. The data sets can
come from more than one source. The consent
facility checks the service when it receives a pushed request. It refuses a
data set outside the service. It also checks the service at every refresh
([ADR-0047](0047-consent-proof-lifetime.md)).

Each source defines its own rule IDs, so a rule cannot be the shared
unit. A service and its data sets are in the shared registration.
[Q-94](../traceability/open-questions.md#q-94) stays open until the
management organization and the PSA confirm this scope.

## Considered options

1. FSC delegation plus a mandate in the admission register (chosen).
2. The integrator calls with its own direct grant. The source then sees
   only the integrator. Either the consent binding fails, or the
   integrator gets access of its own.
3. The integrator in the consent proof. With this option, the citizen
   also consents to the integrator. FR-DvTP v0.9 does not ask any more to
   tell the citizen about the integrator.
   [ADR-0051](0051-client-proof-per-source-status-list.md) names the
   integrator in the proof, without a consent to the integrator. A change
   of integrator then needs a migration
   ([Q-46](../traceability/open-questions.md#q-46)).
4. No integrator role (the earlier TO). Real consumers use software
   parties, so the design must say how they connect
   ([F-20](../traceability/findings-closed.md#f-20)).

## Consequences

- The integrator gets a separate admission and acts as processor
  ([AV-06](../requirements/admission.md#av-06)).
- A mandate has a validity period. Outside it, the consent facility refuses
  a pushed request and a refresh as if there is no mandate
  ([REQ-106](../requirements/consent.md#req-106)). At the end of a mandate,
  the proofs of the client become invalid in the status list.
- The admission register is not an input of the PDP at a data request. A
  suspended consumer with a valid contract gets no more data after the
  propagation time ([REQ-110](../requirements/admission.md#req-110)).
- OpenFSC v2.9.1 and later puts the delegator in `sub` and the connecting
  peer in `act.sub`, as RFC 8693 does. Older versions swap the two values.
  A reader of the token must know the version.
- The autosign input has no grant data. For this reason, the contract
  decision admits the pair, but not the direction of the delegation. The
  proof names the role of each party, so the comparison at request time
  closes that gap.
- [Q-68](../traceability/open-questions.md#q-68) asks whether the policy
  can read the FSC Peer ID as the OIN of the consumer.

## Traceability

- Requirements: [REQ-106](../requirements/consent.md#req-106), [REQ-48](../requirements/authorization.md#req-48), [REQ-61](../requirements/admission.md#req-61), [REQ-62](../requirements/admission.md#req-62), [REQ-75](../requirements/consent.md#req-75), [REQ-110](../requirements/admission.md#req-110), [AV-06](../requirements/admission.md#av-06)
- Findings: [F-20](../traceability/findings-closed.md#f-20) (closed), [F-73](../traceability/findings-closed.md#f-73) (closed)
- Open questions: [Q-12](../traceability/answered-questions.md#q-12) (answered), [Q-46](../traceability/open-questions.md#q-46) (partly answered), [Q-68](../traceability/open-questions.md#q-68) (open), [Q-94](../traceability/open-questions.md#q-94) (open)
