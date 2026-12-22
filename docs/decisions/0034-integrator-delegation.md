# ADR-0034: An integrator connects under FSC delegation, and the consent binds the represented party

- Status: accepted
- Date: 2026-11-02
- Amended: 2026-11-23. The mandate covers the service provider and its services. It does not name a rule of a source ([REQ-106](../requirements/consent.md#req-106)).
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

The decision has four parts:

- Transport. The integrator connects over an FSC
  `DelegatedServiceConnection` grant (grant type 3). The consumer is the
  delegator and signs the contract.
- Contract admission. The contract decision of the source admits a
  delegated grant only if the admission register has that integration.
  If not, the decision refuses with `DELEGATION_NOT_REGISTERED`
  ([ADR-0015](0015-contract-acceptance-by-policy.md)).
- Mandate. The admission register records which consumers an integrator
  represents in `integrations`. OpenFTV reads these mandates as
  `acts_for`. At request time, every delegated call needs a mandate for
  the represented party.
    - If the mandate is missing, the engine denies with
      `INTEGRATOR_NOT_REGISTERED`.
    - If the register data is missing, the engine denies with
      `INTEGRATOR_REGISTER_UNAVAILABLE`.
    - The engine applies this check to every rule. No rule can leave it
      out.
- Consent binding. The consent binds the represented party. That is the
  FSC delegator, or the calling peer if there is no delegator. The
  consent gives the integrator no mandate.

## Scope of the mandate

The mandate names the service provider and one or more of its services. A
service is a use case, with its purpose and its data sets. The data sets can
come from more than one source. The consent
facility checks the service when it receives a pushed request. It refuses a
data set outside the service. With [ADR-0047](0047-consent-proof-lifetime.md)
(proposed), it also checks the service at every refresh.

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
   tell the citizen about the integrator. [ADR-0047](0047-consent-proof-lifetime.md)
   (proposed) names the integrator in the proof, without a consent to the
   integrator ([Q-46](../traceability/open-questions.md#q-46)).
4. No integrator role (the earlier TO). Real consumers use software
   parties, so the design must say how they connect
   ([F-20](../traceability/findings-closed.md#f-20)).

## Consequences

- The integrator gets a separate admission and acts as processor
  ([AV-06](../requirements/admission.md#av-06)).
- A mandate has a validity period. Outside it, the engine denies as if
  there is no mandate ([REQ-106](../requirements/consent.md#req-106)).
- The admission register is also a request-time input, in addition to a
  contract-time input. A suspended consumer with a valid contract can
  still query directly. [REQ-110](../requirements/admission.md#req-110)
  covers that gap.
- OpenFSC v2.9.1 and later puts the delegator in `sub` and the connecting
  peer in `act.sub`, as RFC 8693 does. Older versions swap the two values.
  A reader of the token must know the version.
- The autosign input has no grant data. For this reason, the contract
  decision admits the pair, but not the direction of the delegation. The
  mandate check at request time closes that gap.
- [Q-68](../traceability/open-questions.md#q-68) asks whether the policy
  can read the FSC Peer ID as the OIN of the consumer.

## Traceability

- Requirements: [REQ-106](../requirements/consent.md#req-106), [REQ-48](../requirements/authorization.md#req-48), [REQ-61](../requirements/admission.md#req-61), [REQ-62](../requirements/admission.md#req-62), [REQ-110](../requirements/admission.md#req-110), [AV-06](../requirements/admission.md#av-06)
- Findings: [F-20](../traceability/findings-closed.md#f-20) (closed), [F-73](../traceability/findings-closed.md#f-73) (closed)
- Open questions: [Q-12](../traceability/answered-questions.md#q-12) (answered), [Q-46](../traceability/open-questions.md#q-46) (open), [Q-68](../traceability/open-questions.md#q-68) (open), [Q-94](../traceability/open-questions.md#q-94) (open)
