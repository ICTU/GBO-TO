# DvTP: the consumer queries a source under consent

A consumer (afnemer) asks a source for data about a citizen who gave
consent. The consumer sends a GraphQL query and the consent proof through
FSC. The PDP of the source decides before any data reaches the source.
After an allow, the source fills in the citizen. Besides the direct call,
the flow has two variants: a call by an integrator, and a call by the
Installatie Register to LVG.

For the concepts, see [Authorization](../concepts/authorization.md),
[Consent](../concepts/consent.md#verification-and-status), and
[Pseudonymization](../concepts/pseudonymization.md#where-the-boundary-is-enforced).
For the components, see
[Level 2: authorization chain](../building-blocks/components.md#level-2-authorization-chain)
and [Level 2: bronhouder](../building-blocks/components.md#level-2-bronhouder). The main
decisions are [ADR-0031](../decisions/0031-regime-from-evidence.md),
[ADR-0032](../decisions/0032-consent-proof.md),
[ADR-0033](../decisions/0033-gateway-decrypts-after-allow.md), and
[ADR-0051](../decisions/0051-client-proof-per-source-status-list.md).

The precondition is that the consumer has an FSC contract with the source.
The Manager of the source signed the contract after a positive admission
decision of the same PDP
([REQ-61](../requirements/admission.md#req-61),
[REQ-62](../requirements/admission.md#req-62)). For that scenario, see
[Admission and activation](admission.md). The consumer also holds a
consent proof for this source, and the PDP holds a copy of the
[status list](#status-list).

The sequence uses the
[example sources](../building-blocks/gbo-basis/source-access.md#example-sources)
of this TO: the Belastingdienst (BD) as source with service `bri`, and
Hypotheek-BV (HV) as consumer.

## Sequence

```mermaid
sequenceDiagram
    autonumber
    box rgb(241,239,232) Consumer
      participant DV as Consumer backend
    end
    box rgb(220,252,231) GBO Basis: FSC and PDP
      participant HVO as HV Outway
      participant BDM as BD Manager
      participant BDI as BD Inway (PEP)
      participant PDP as OpenFTV PDP<br/>mapper and Rego policy
    end
    box rgb(254,220,216) DvTP
      participant CR as Consent register
    end
    box rgb(220,252,231) GBO Basis at the source
      participant SC as Source gateway
      participant DEC as Decryption component
    end
    box rgb(221,235,247) Source
      participant SRC as Source API
    end

    Note over DV: Holds the consent proof for BD.<br/>Holds no identifier of the citizen.
    DV->>HVO: POST /bri/graphql with variables.bsn = consent:identity<br/>Authorization: Bearer (consent proof), Fsc-Transaction-Id, traceparent
    HVO->>BDM: Request an access token for the bri grant (mTLS)
    BDM-->>HVO: Access token without grant properties
    HVO->>BDI: Body and headers unchanged, Fsc-Authorization (mTLS)
    BDI->>PDP: AuthZEN evaluation<br/>subject = HV peer, body, headers
    PDP->>PDP: Mapper builds the FTV field list.<br/>A consent token is present, so the consent regime applies.
    opt no usable JWKS, or unknown kid
        PDP->>CR: GET /.well-known/jwks.json
        CR-->>PDP: ES256 public keys
    end
    PDP->>PDP: Verify the signature, then the claims (30 s skew)
    PDP->>PDP: Take the position in the status list from the proof
    PDP->>PDP: Check the age of the own copy of the status list
    PDP->>PDP: Read the status at that position
    PDP->>PDP: Compare the consumer and the integrator in the proof<br/>with the parties of the FSC call
    PDP->>PDP: Rules: placeholder, scope, years, fields
    PDP-->>BDI: Allow with the granted fields
    BDI->>SC: POST /graphql, body and Authorization unchanged
    SC->>SC: Take the VI for its own OIN from the proof
    SC->>DEC: POST /signed-encrypted-identity (VI, own keys)
    DEC-->>SC: BSN and recipient OIN
    SC->>SC: Recipient is the own OIN, so replace the placeholder with the BSN
    SC->>SRC: POST /graphql with variables.bsn = BSN
    SRC-->>SC: Data, selected fields only
    SC-->>BDI: Data
    BDI-->>HVO: Data
    HVO-->>DV: Data
```

## Data per hop

The tags (for example Medium and Low) are the data classes of
[What travels where](../concepts/consent.md#what-travels-where). The hop
numbers refer to the steps of the sequence:

| # | From → to | Endpoint | In | Out | Data and notes |
|---|---|---|---|---|---|
| 1 | Consumer backend → HV Outway | `POST /bri/graphql` | Body `{query, variables}` with `variables.bsn = "consent:identity"`. Headers `Authorization: Bearer` (the consent proof), `Fsc-Transaction-Id`, and `traceparent` | — | Plain GraphQL, no envelope. The placeholder names the citizen ([REQ-79](../requirements/pseudonymization.md#req-79)). The consumer reads only `consent_id` and the scopes from the proof. It sends the proof unchanged ([AV-05](../requirements/admission.md#av-05)). The year filter travels inside the query |
| 2 | HV Outway → BD Manager | Token request | Grant hash of the `bri` contract | — | The Manager of the providing peer issues the access token |
| 3 | BD Manager → HV Outway | — | — | Access token (certificate-bound JWT) | Medium. The token carries `sub`, `service_name`, `grant_hash`, and `service_peer_id`. It has no grant properties, so `flow` and `subject_id_type` are not in it ([REQ-74](../requirements/authorization.md#req-74)) |
| 4 | HV Outway → BD Inway | FSC transport | Body 1:1, `Fsc-Authorization`, `Authorization`, and `Fsc-Transaction-Id` | — | FSC native transport over mTLS ([ADR-0003](../decisions/0003-fsc-connectivity.md)) |
| 5 | BD Inway → PDP | `POST /authzen/v1/evaluation` | `subject` (HV peer, token attributes), `action.properties.body`, `resource`, and `context.headers` | — | The AuthZEN plugin of the Inway is the PEP. It passes the request unchanged ([REQ-42](../requirements/authorization.md#req-42)). The Inway sends no `traceparent`. It correlates with `X-Request-ID` = `Fsc-Transaction-Id` |
| 6 | PDP (internal) | Mapper, then policy | AuthZEN request | FTV field list | The mapper only maps ([Query mapping](../concepts/authorization.md#query-mapping-ftv-graphql-profile)). The policy reads the token from the headers and selects the regime ([Regime selection](../concepts/authorization.md#regime-selection)) |
| 7 | PDP → register | `GET /.well-known/jwks.json` | — | — | Direct, without FSC. The PDP normally gets the keys together with the status list. This call is only for an unknown `kid`, or if the PDP has no usable keys |
| 8 | Register → PDP | — | — | ES256 public keys | Low. The PDP keeps the keys as long as its copy of the status list |
| 9 | PDP (internal) | Proof verification | The Bearer token in `Authorization` | `consent_id`, `client_id`, `dienstverlener_oin`, `act.sub`, `authorization_details`, `valid_until`, and the position in the status list | The policy verifies the proof. The mapper does not ([REQ-68](../requirements/consent.md#req-68), [REQ-18](../requirements/authorization.md#req-18)). The audience must be this source. The policy does not read `encrypted_subject`. It only requires a pseudonym for its own source |
| 10 | PDP (internal) | Status check | The verified proof | Position in the status list | The PDP does not ask the register for the status during a request ([ADR-0051](../decisions/0051-client-proof-per-source-status-list.md)) |
| 11 | PDP (internal) | Status check | Own copy of the status list | Usable or not | If there is no copy, or the copy is too old, the PDP denies. For how the copy gets there, see [Status list](#status-list) |
| 12 | PDP (internal) | Status check | Own copy, position | Valid, invalid, or suspended | The list gives no reason for a status ([REQ-14](../requirements/consent.md#req-14)) |
| 13 | PDP (internal) | Actor binding | `dienstverlener_oin` and `act.sub` of the proof, parties of the FSC call | Match or not | On a direct call, the calling peer must be the consumer, and the proof names no integrator |
| 14 | PDP (internal) | Rules | Resolved consent, field list, and `subject` | Decision per field | DVT0001 binds the fields of service `bri`. It checks placeholder, scope, years, and fields ([REQ-48](../requirements/authorization.md#req-48), [REQ-97](../requirements/authorization.md#req-97)). The PDP input holds no BSN and no pseudonym |
| 15 | PDP → BD Inway | AuthZEN decision | — | `decision: true`, granted fields | The engine adds the resolved consent to its response for the console log. The ADL records the request and the decision ([ADR-0036](../decisions/0036-adl-decision-record.md)) |
| 16 | BD Inway → source gateway | `POST /graphql` | Body 1:1, `Authorization`, and `Fsc-Authorization` | — | The Inway forwards only after the allow. Only the source Inways reach the source gateway ([REQ-81](../requirements/pseudonymization.md#req-81), [Network isolation](../concepts/pseudonymization.md#network-isolation-is-the-control)) |
| 17 | Source gateway (internal) | Substitution | Proof, body | VI for the own OIN | If the request carries a consent token, the source gateway takes the subject from that token. The source gateway does not verify the token again |
| 18 | Source gateway → decryption component | `POST /signed-encrypted-identity` | VI, own decryption keys, and scheme keys | — | For `consent:pseudonym`, the source gateway sends the VP to `/signed-encrypted-pseudonym`. No BSNk call in the query path ([REQ-21](../requirements/pseudonymization.md#req-21), [BSNK-09](../requirements/pseudonymization.md#bsnk-09)) |
| 19 | Decryption component → source gateway | — | — | BSN, recipient OIN | **BSN**, inside the source boundary. Each source has its own decryption component and its own OIN |
| 20 | Source gateway (internal) | Recipient check and substitution | BSN, recipient | Body with the BSN | The value must name the own OIN as recipient ([REQ-80](../requirements/pseudonymization.md#req-80)). The source gateway logs the decryption in the LDV logbook of the source |
| 21 | Source gateway → source | `POST /graphql` | `variables.bsn` = BSN | — | **BSN** only at the source. The query and `operationName` stay the same |
| 22 | Source → source gateway | — | — | `{data}` | Only the selected fields ([REQ-08](../requirements/authorization.md#req-08)). The source gateway logs the forward |
| 23 to 25 | Source gateway → BD Inway → HV Outway → consumer | — | — | `{data}` | No BSN in the response. The consumer logs its processing under the `consent_id` ([F-76](../traceability/findings.md#f-76), [Q-27](../traceability/open-questions.md#q-27)) |

## Status list

The consent register publishes one signed status list for all sources
([ADR-0051](../decisions/0051-client-proof-per-source-status-list.md)). The
PDP fetches it at a set interval, apart from any request:

```mermaid
sequenceDiagram
    autonumber
    box rgb(220,252,231) GBO Basis: FSC and PDP
      participant PDP as OpenFTV PDP
      participant POUT as PDP Outway
      participant CRIN as Register Inway
    end
    box rgb(254,220,216) DvTP
      participant CR as Consent register
    end

    loop At a set interval
        PDP->>POUT: Get the status list<br/>(FSC service consent-status)
        POUT->>CRIN: FSC (mTLS and access token)
        CRIN->>CR: Get the status list (status listener)
        CR-->>PDP: One signed list for all sources, back over FSC
        PDP->>PDP: Verify the signature and replace the own copy
    end
```

Each hop of the fetch carries the following data:

| # | From → to | Data | Notes |
|---|---|---|---|
| 1 to 2 | PDP → PDP Outway → Register Inway | No consent and no citizen | From the peer of the PDP to the peer of the register, over FSC ([REQ-76](../requirements/consent.md#req-76)) |
| 3 | Register Inway → register | The calling FSC peer | The listener serves only the status. If the request has no FSC peer, the listener answers 401. The register logs the fetch with the calling peer |
| 4 | Register → PDP | One status for each position: valid, invalid, or suspended | Low. The list names no citizen, no consumer, and no consent. Only a party that saw the proof knows its position, apart from the register |
| 5 | PDP (internal) | The signed list | If a fetch fails, the PDP continues with its copy until that copy is too old |

A change of a status reaches the PDP at the next fetch. The deny starts
within the propagation time of
[REQ-75](../requirements/consent.md#req-75). Its value is open
([Q-47](../traceability/open-questions.md#q-47)).

## Variant: an integrator calls for the consumer

An integrator is a software party that calls the source for a consumer
under FSC delegation ([ADR-0034](../decisions/0034-integrator-delegation.md)).
The consent stays a consent to the consumer (Hypotheek-BV). The proof
belongs to the combination of Hypotheek-BV and this integrator
([ADR-0051](../decisions/0051-client-proof-per-source-status-list.md)).
The scope of the mandate is in
[Q-94](../traceability/open-questions.md#q-94).

```mermaid
sequenceDiagram
    autonumber
    box rgb(241,239,232) Integrator
      participant INT as Integrator backend
    end
    box rgb(220,252,231) GBO Basis
      participant IO as Integrator Outway
      participant BDM as BD Manager
      participant BDI as BD Inway (PEP)
      participant PDP as OpenFTV PDP
    end

    INT->>IO: POST /bri/graphql with the proof<br/>for Hypotheek-BV and this integrator
    IO->>BDM: Request an access token for the delegated grant
    BDM-->>IO: Access token, sub = Hypotheek-BV, act.sub = integrator
    IO->>BDI: Body, headers and token
    BDI->>PDP: AuthZEN, subject.id = integrator,<br/>outway_delegator_peer_id = Hypotheek-BV
    PDP->>PDP: Position valid in the own copy of the status list?<br/>Proof names Hypotheek-BV and this integrator?
    PDP-->>BDI: Allow or deny
    Note over BDI: After an allow, hops 16 to 25 of the main sequence follow
```

The integrator variant differs from the direct call in these hops:

| # | What differs from the direct call |
|---|---|
| 1 | The integrator backend is behind the own Outway of the integrator. The proof is the one that the consent facility gave to the client of Hypotheek-BV and this integrator |
| 2 to 3 | The contract is a `DelegatedServiceConnectionGrant` between the integrator, Hypotheek-BV, and the source. The OpenFSC Manager (v2.9.1 and later) puts the delegator in `sub` and the integrator in `act.sub`, as RFC 8693 does |
| 5 | The Inway maps the delegator to `subject.attributes.outway_delegator_peer_id`. The policy reads that field and does not read the claim |
| 6 | The policy compares `dienstverlener_oin` with the delegator, and `act.sub` of the proof with `subject.id`. If one of them differs, the PDP denies with `CONSENT_ACTOR_MISMATCH` |

The PDP does not read the admission register for this request. The consent
facility checks the mandate and the service at the pushed request and at
each refresh ([REQ-106](../requirements/consent.md#req-106),
[AV-06](../requirements/admission.md#av-06)). If the mandate ends, or a
party is suspended, the facility changes the status of the proof. The PDP
then denies within the propagation time.

At the source, the source gateway and the source log the integrator as
`foreignOperation.processor`. The LDV record has no field for "on behalf
of". The FSC transaction log of the source records both peers.
If the consumer changes its integrator, the new integrator needs its own
proofs ([Q-46](../traceability/open-questions.md#q-46)).

## Variant: the Installatie Register asks LVG about ownership

The LVG pilot uses the same consent pattern with a different consumer and
a different source.
The Installatie Register (IR) asks the national buildings facility (LVG)
whether a building unit belongs to the citizen. The citizen gives two
consents:

- One consent to IR in the consent portal (toestemmingsportaal), with
  scope `lvg:vbo:eigendom`.
  This consent is in GBO.
- One consent to the installer inside IR. This consent is not in GBO.

```mermaid
sequenceDiagram
    autonumber
    box rgb(221,235,247) Citizen
      actor B as Citizen
    end
    box rgb(241,239,232) IR
      participant K as IR app
      participant IRB as IR backend
    end
    box rgb(220,252,231) GBO Basis
      participant IRO as IR Outway
      participant LI as LVG Inway (PEP)
      participant PDP as PDP of LVG
      participant LS as LVG source gateway
    end
    box rgb(221,235,247) Source
      participant LVG as LVG source API
    end

    Note over K: Holds the proof of the consent<br/>citizen to IR, scope lvg:vbo:eigendom
    B->>K: Approve the installer (IR consent, outside GBO)
    K->>IRB: Ownership check for a vboId, with the proof
    IRB->>IRO: POST /lvg/graphql<br/>vbo(bsn = consent:identity, vboId)
    IRO->>LI: FSC, service lvg
    LI->>PDP: AuthZEN evaluation
    PDP->>PDP: LVG0001 with the consent checks of DVT0001,<br/>scope pinned to lvg:vbo:eigendom
    PDP-->>LI: Allow
    LI->>LS: Body and proof unchanged
    LS->>LS: Decrypt the VI, replace the placeholder with the BSN
    LS->>LVG: vbo(bsn, vboId)
    LVG-->>IRB: vboId or null, back through LS, LI and IRO
    IRB-->>K: Ownership confirmed or not
```

The LVG variant differs from the direct call in these hops:

| # | What differs from the direct call |
|---|---|
| 2 to 3 | The IR backend is the consumer backend. The query is `vbo(bsn: $bsn, vboId: $vboId) { vboId }` with the placeholder in `$bsn` |
| 4 | IR has its own peer, so the actor binding tells IR apart from Hypotheek-BV. LVG has its own Inway and its own PDP |
| 5 to 6 | Hops 6 to 14 of the main sequence apply. The proof is for LVG, and the PDP of LVG has its own copy of the status list. If the proof does not have the LVG scope, LVG0001 denies with `SCOPE_NOT_ALLOWED` |
| 9 | The LVG source gateway logs `lvg-identiteit-ontsleuteling` and `lvg-bronquery-doorgifte` in the LVG logbook. The LVG source API logs `lvg-vbo-eigendom`, also for `null` |
| 11 to 12 | Three outcomes are possible: the `vboId` (the citizen is the owner), `null` (not the owner), or a deny (no valid consent). Only if the citizen is the owner does IR record the access of the installer |

IR keeps the proof and refreshes it before it ends. At every access of an installer, IR asks again under
the same consent. After a revocation, the questions fail within the
propagation time ([Repeated use](../concepts/consent.md#repeated-use-not-single-use)). With
one consent, IR can ask about any `vboId`. The pilot must answer whether
the `vboId` belongs in the consent.

## Error paths

A deny carries two layers of reason
([Reason codes](../concepts/authorization.md#reason-codes-two-layers),
[REQ-06](../requirements/authorization.md#req-06)):

- Consumer code: the PDP puts this code in `reason_user`, and the ADL
  stores it. It never names the field or the failed check.
- Administrator codes: these codes are per field. They reach only the OPA
  console decision log. For a server fault, the request code is
  `PIP_UNAVAILABLE`, and the trace keeps the cause.

The design relies on the FSC Inway to pass the coarse reason code to the
consumer. The Inway and the PDP must agree on the field name of that code
(`reason_user`).

On every PDP deny, no request reaches the source gateway or the source. If one
field has more than one reason, the administrator code is the first reason
in a fixed order.
The error paths have these triggers and codes:

| Trigger | Consumer code | Administrator code |
|---|---|---|
| The position of the proof is invalid. The citizen revoked the consent, the mandate or the service ended, or BSNk revoked the key version of the source | `FIELD_NOT_PERMITTED` | `CONSENT_WITHDRAWN` |
| The position of the proof is suspended, because the consumer or the integrator is suspended | `FIELD_NOT_PERMITTED` | `PARTY_NOT_ACTIVE` |
| `valid_until` passed, within the 30-second skew | `FIELD_NOT_PERMITTED` | `CONSENT_EXPIRED` |
| `exp` passed by more than 30 seconds. If the consent still runs, the consumer needs a [refresh](dvtp-consent.md#refresh) | `FIELD_NOT_PERMITTED` | `CONSENT_TOKEN_EXPIRED` |
| Forged or tampered proof, unknown `kid`, an algorithm other than ES256, no signature, or no JWT | `FIELD_NOT_PERMITTED` | `CONSENT_SIGNATURE_INVALID` |
| The request has two tokens. Or the token has a wrong type or issuer, is for another source, or misses a claim. Or it has no `encrypted_subject`, no pseudonym for this source, or an `exp` after `valid_until` | `FIELD_NOT_PERMITTED` | `CONSENT_CONTEXT_INVALID` |
| The PDP cannot fetch the JWKS | `ACCESS_DENIED` | `PIP_UNAVAILABLE`, trace `CONSENT_KEYS_UNAVAILABLE` |
| The PDP has no status list, or its copy is too old | `ACCESS_DENIED` | `PIP_UNAVAILABLE`, trace `CONSENT_STATUS_UNAVAILABLE` |
| The proof names another consumer than the represented party of the call | `FIELD_NOT_PERMITTED` | `CONSENT_ACTOR_MISMATCH` |
| The proof names another integrator than the one that calls, or only one of the two has an integrator | `FIELD_NOT_PERMITTED` | `CONSENT_ACTOR_MISMATCH` |
| The proof has no scope of this rule, for example a proof for another data set of this source | `FIELD_NOT_PERMITTED` | `SCOPE_NOT_ALLOWED` |
| A year without `bd:ib:<year>` in the proof, or no year filter in the query | `FIELD_NOT_PERMITTED` | `YEAR_NOT_COVERED` |
| The subject is a literal BSN, `consent:pseudonym`, a different string, or a schema default | `FIELD_NOT_PERMITTED` | `CONSTRAINT_MISMATCH` |
| A field that no consent rule covers, for example `box2Inkomen` | `FIELD_NOT_PERMITTED` | `NO_APPLICABLE_RULE` |
| The consumer omits the proof | `FIELD_NOT_PERMITTED` | PID regime: `PID_NOT_PRESENT` (placeholder) or `ACTOR_NOT_ALLOWED` (literal BSN) |
| The mapper cannot build a complete field list | `COVERAGE_UNVERIFIABLE <subcode>` (`INVALID_QUERY` gives `FIELD_NOT_PERMITTED`) | The same code and subcode |
| A mutation or a subscription | `OPERATION_NOT_SUPPORTED` | `OPERATION_NOT_SUPPORTED` |
| After the allow: the proof has no value of the asked form for this source (a source not on the BSN authorization list has no VI) | Refused by the source gateway | No value of the asked form. LDV decryption record with an error status |
| After the allow: BSNk made the value for a different party | Refused by the source gateway | Value for another recipient |
| A request with a literal subject under a proof reaches the source gateway (so it did not pass the PDP) | Refused by the source gateway | Literal subject under a proof |
| The source gateway cannot log the decryption | Refused by the source gateway | Decryption not logged |
| A request outside the transport subset reaches the source gateway | HTTP 404, 405, 400, or 415, before any decryption | The transport reason |

The code `CONSENT_NOT_FOUND` does not occur at the PDP, because a proof
refers to a position in the status list. The code
`CONSENT_SCOPE_MISMATCH` does not exist. A consent without a
matching scope gives `SCOPE_NOT_ALLOWED`. A year outside the consent gives
`YEAR_NOT_COVERED`.

## Properties and open points

The DvTP query has these properties and open points:

- The evidence selects the regime. A consent token, verified or not, puts
  the request in the consent regime. If the request has no consent token,
  only PID-regime rules apply. No header, grant property, or default
  decides the regime ([REQ-74](../requirements/authorization.md#req-74),
  [ADR-0031](../decisions/0031-regime-from-evidence.md)). The PID regime
  starts when a proof is absent. As a result, its actor lists must stay
  disjoint from consent consumers ([F-70](../traceability/findings.md#f-70)).
- The legal basis travels as a proof, and the status comes from a list. The
  PDP verifies the proof locally and checks the status in its own copy. If
  the copy is too old, it denies
  ([REQ-68](../requirements/consent.md#req-68),
  [ADR-0051](../decisions/0051-client-proof-per-source-status-list.md)). As
  a result, the register does not see which source uses which consent
  ([F-68](../traceability/findings.md#f-68)). A revocation works within the
  propagation time ([REQ-75](../requirements/consent.md#req-75)). The
  status is not in the PDP input, so the ADL cannot replay the decision
  ([F-72](../traceability/findings.md#f-72)).
- The proof names the service, and with it the purpose. As a result, the
  PDP can check the purpose
  ([Q-69](../traceability/answered-questions.md#q-69), answered).
- The subject comes from the proof. The consumer names the citizen only
  with a placeholder ([REQ-79](../requirements/pseudonymization.md#req-79),
  [Subject binding](../concepts/pseudonymization.md#subject-binding)). The
  PDP does not check who the subject is. It checks only that the subject
  comes from the proof. One request is about one citizen
  ([F-77](../traceability/findings.md#f-77)).
- The rule "after the decision" depends on network isolation. The source gateway
  does not verify the token again. A consumer holds real proofs, so a
  second verification gives no protection. Only the source Inways reach
  the source gateway ([REQ-81](../requirements/pseudonymization.md#req-81),
  [F-79](../traceability/findings.md#f-79),
  [ADR-0033](../decisions/0033-gateway-decrypts-after-allow.md)). In
  Kubernetes, this isolation needs a NetworkPolicy
  ([Deployment units and network zones](../deployment.md#deployment-units-and-network-zones)).
- BSNk is not in the query path. The source reads its own value with its
  own keys ([REQ-21](../requirements/pseudonymization.md#req-21),
  [BSNK-04](../requirements/pseudonymization.md#bsnk-04)). A source keeps
  older keys while proofs for that key version are valid
  ([AV-09](../requirements/admission.md#av-09)). A source API that answers
  on a pseudonym is open ([Q-01](../traceability/open-questions.md#q-01)).
- The PDP gives a clean deny instead of an HTTP error. If its status list
  is missing or too old, the PDP makes a policy decision with
  a reason in the decision record. The consumer does not get an upstream
  error ([F-24](../traceability/findings-closed.md#f-24)).
- The records correlate. The consumer sends `traceparent` and
  `Fsc-Transaction-Id` ([REQ-55](../requirements/logging-audit.md#req-55),
  [AV-01](../requirements/admission.md#av-01),
  [ADR-0035](../decisions/0035-w3c-trace-context.md)). The Inway does not
  pass `traceparent` to the PDP. The fetch of the status list belongs to no
  request, so it has its own trace. For how the records join, see
  [Logging](../concepts/logging.md#correlation-trace-id-and-transaction-id).
- A suspended consumer gets no data. The consent facility sets its proofs to
  suspended, and the PDP denies with `PARTY_NOT_ACTIVE`. The consents do
  not change ([REQ-110](../requirements/admission.md#req-110)). The time
  within which this works is open
  ([Q-53](../traceability/open-questions.md#q-53)).

## Traceability

- Requirements: [REQ-06](../requirements/authorization.md#req-06), [REQ-08](../requirements/authorization.md#req-08), [REQ-14](../requirements/consent.md#req-14), [REQ-18](../requirements/authorization.md#req-18), [REQ-21](../requirements/pseudonymization.md#req-21), [REQ-42](../requirements/authorization.md#req-42), [REQ-48](../requirements/authorization.md#req-48), [REQ-55](../requirements/logging-audit.md#req-55), [REQ-61](../requirements/admission.md#req-61), [REQ-62](../requirements/admission.md#req-62), [REQ-68](../requirements/consent.md#req-68), [REQ-74](../requirements/authorization.md#req-74), [REQ-75](../requirements/consent.md#req-75), [REQ-76](../requirements/consent.md#req-76), [REQ-79](../requirements/pseudonymization.md#req-79), [REQ-80](../requirements/pseudonymization.md#req-80), [REQ-81](../requirements/pseudonymization.md#req-81), [REQ-97](../requirements/authorization.md#req-97), [REQ-106](../requirements/consent.md#req-106), [REQ-110](../requirements/admission.md#req-110), [AV-01](../requirements/admission.md#av-01), [AV-05](../requirements/admission.md#av-05), [AV-06](../requirements/admission.md#av-06), [AV-09](../requirements/admission.md#av-09), [BSNK-04](../requirements/pseudonymization.md#bsnk-04), [BSNK-09](../requirements/pseudonymization.md#bsnk-09)
- Findings: [F-24](../traceability/findings-closed.md#f-24) (closed), [F-68](../traceability/findings.md#f-68) (open), [F-70](../traceability/findings.md#f-70) (open), [F-72](../traceability/findings.md#f-72) (open), [F-76](../traceability/findings.md#f-76) (open), [F-77](../traceability/findings.md#f-77) (open), [F-79](../traceability/findings.md#f-79) (open)
- Open questions: [Q-01](../traceability/open-questions.md#q-01) (partly answered), [Q-27](../traceability/open-questions.md#q-27) (open), [Q-46](../traceability/open-questions.md#q-46) (partly answered), [Q-47](../traceability/open-questions.md#q-47) (open), [Q-53](../traceability/open-questions.md#q-53) (open), [Q-69](../traceability/answered-questions.md#q-69) (answered), [Q-94](../traceability/open-questions.md#q-94) (open)
