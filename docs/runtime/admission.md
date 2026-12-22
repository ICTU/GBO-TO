# Admission and activation

Two management-plane scenarios come before the first request:

1. Contract admission: a party asks for an FSC contract. The FSC
   Manager of the provider asks the PDP whether that party is admitted.
2. Source activation: the operator of a GBO component takes a source
   into use. The component fetches the service description of the source,
   validates it, and activates it as an immutable release.

Both scenarios carry no citizen data. They share one principle: a valid
contract is necessary, but it is not enough. Admission comes from a
register and does not follow from the contract
([REQ-61](../requirements/admission.md#req-61)). Activation is an
explicit management action and does not follow from the contract either
([REQ-65](../requirements/sources-identity.md#req-65)).

For the concepts, see
[Authorization: admission and contract acceptance](../concepts/authorization.md#admission-and-contract-acceptance)
and [Source onboarding](../concepts/source-onboarding.md). The
decisions are [ADR-0015](../decisions/0015-contract-acceptance-by-policy.md),
[ADR-0016](../decisions/0016-source-owned-metadata.md), and
[ADR-0051](../decisions/0051-client-proof-per-source-status-list.md).

## Scenario 1: contract admission {#contract-admission}

A consumer, an integrator, or a GBO component (the issuance facility, the
ASIP, the PDP itself) wants to connect to an FSC service of a bronhouder. The party creates a contract proposal in its own FSC Manager. The
FSC Manager of the provider does not sign on a flag. It sends every proposal
to the OpenFTV PDP as an AuthZEN evaluation and signs only on allow.
The FSC Manager of every provider uses the same policy, and this includes
the consent register (toestemmingsregister).

The policy checks the parties against a list. The kind of contract decides
which list applies
([ADR-0051](../decisions/0051-client-proof-per-source-status-list.md)):

| Provider | Contract | The policy uses |
|---|---|---|
| Source | DvTP: a consumer, directly or through an integrator | The client list that the consent facility signs for this source |
| Source | EUDI and ASI: the issuance facility or the ASIP | The actor lists of the PID rules (`designated_issuers` and `asip`) |
| Consent facility | A consumer, an integrator, or the PDP of a source | The admission register (toelatingsregister) |

Only the consent facility reads the admission register. No party can be on
an actor list and on the client list
([REQ-74](../requirements/authorization.md#req-74)). The source holds both
lists, so its policy can check this. The following sequence shows a DvTP
contract at a source:

```mermaid
sequenceDiagram
    autonumber
    box rgb(241,239,232) Administrator
      actor ADM as Register administrator
    end
    box rgb(237,233,254) Admission register
      participant REG as Admission register
    end
    box rgb(254,220,216) DvTP
      participant CF as Consent facility
    end
    box rgb(220,252,231) GBO Basis
      participant PDP as OpenFTV PDP<br/>(autosign.rego)
      participant CM as FSC Manager<br/>of the consumer
      participant PM as FSC Manager<br/>of the provider
    end
    box rgb(237,233,254) Records
      participant ADL as ADL
    end

    ADM->>REG: Admit party: Peer ID, name, active, services, mandates
    Note over REG,CF: The consent facility reads the register<br/>and signs a client list for each source.
    loop At a set interval
        PDP->>CF: Get the client list of this source over FSC
        CF-->>PDP: Signed client list
    end
    CM->>CM: POST /v1/contracts (grant), signed by the consumer
    CM->>PM: Contract proposal (FSC, mTLS)
    PM->>PDP: AuthZEN evaluation<br/>context.doelbinding = auto_sign_contract
    PDP->>PDP: Eight ordered checks on the client list
    PDP->>ADL: Decision record
    alt Allow
        PDP-->>PM: decision true, rule FSC_AUTOSIGN_ADMITTED_PARTY
        PM->>PM: Countersign
        PM-->>CM: Signature: the contract becomes valid
    else Deny
        PDP-->>PM: decision false, reason_admin.code
        Note over PM: The proposal stays proposed.<br/>No signature, no rejection.
    end
```

### Data per hop

Each hop of contract admission carries the following data:

| # | From → to | Interface | Data | Notes |
|---|---|---|---|---|
| 1 | Administrator → register | Register management interface | FSC Peer ID (20 characters), display name, `active`, the registered services with their scopes | The register also holds the mandates of integrators ([ADR-0034](../decisions/0034-integrator-delegation.md)). Who can change the register, and how it records changes, is open ([REQ-123](../requirements/admission.md#req-123), [Q-74](../traceability/open-questions.md#q-74)) |
| 2 to 3 | PDP → consent facility | Client list over FSC, at a set interval | Per client with a scope at this source: the consumer, the integrator if there is one, and the scopes | The PDP fetches this list in the same way as the [status list](dvtp-query.md#status-list). It verifies the signature and replaces its copy as a whole. As a result, a withdrawn mandate disappears at the next fetch |
| 4 | Consumer → own FSC Manager | `POST /v1/contracts`, internal API, mTLS | Contract content: grant (type and service), validity, the peers | FSC grants carry no properties ([ADR-0031](../decisions/0031-regime-from-evidence.md)) |
| 5 | Consumer Manager → provider Manager | FSC Manager interface, mTLS with the organization certificate | Signed contract proposal | The contract hash identifies the proposal. A new submission is a new proposal with a new hash |
| 6 | Provider Manager → PDP | AuthZEN evaluation, the Manager pins the PDP CA | `subject` (`self_peer_id`, `peer_ids`), `action` `autosign_contract`, `resource` (contract hash, `grant_types`), `context.doelbinding` = `auto_sign_contract` | The input has no service name and no delegation direction. The PDP judges who connects. It does not judge to which service ([F-56](../traceability/findings-closed.md#f-56)) |
| 7 to 8 | PDP | Package `doelbinding.auto_sign_contract`, separate from the request policy ([REQ-62](../requirements/admission.md#req-62)) | Decision record in the ADL, next to the request decisions | The purpose limitation (doelbinding) selects the package. A renamed package resolves to nothing |
| 9 to 11 | PDP → provider Manager → consumer Manager | AuthZEN response, then FSC signature | Allow: `FSC_AUTOSIGN_ADMITTED_PARTY`, counterparties, source Peer ID. Deny: first failing code, counterparties, grant types | The response holds only Peer IDs and no personal data |

### Ordered refusal codes

The policy runs eight checks in a fixed order. The first check that fails
names the refusal.
Each check defaults to false, so malformed input leads to a refusal
instead of an undefined check. The policy refuses a contract for one of
eight reasons, in this order:

| # | Code | Refuses when |
|---|---|---|
| 1 | `NOT_AN_AUTOSIGN_REQUEST` | The action is not `autosign_contract`, the resource is not a contract, or attributes are missing |
| 2 | `GRANT_TYPE_NOT_ALLOWED` | The grants are not all type 2 (service connection) and not all type 3 (delegated service connection): a publication, a mix, or no grant |
| 3 | `NO_COUNTERPARTY` | The contract names no party other than the provider |
| 4 | `ADMISSION_REGISTER_UNAVAILABLE` | The PDP has no client list, or its copy is too old |
| 5 | `PARTY_NOT_IN_REGISTRY` | No client names this counterparty. This also applies when the list is empty |
| 6 | `PARTY_NOT_ACTIVE` | The client is suspended |
| 7 | `SOURCE_NOT_ALLOWED` | The client has no scope at this source any more |
| 8 | `DELEGATION_NOT_REGISTERED` | The contract has a delegated grant, but no client combines this consumer and this integrator |

If the consent facility is the provider, checks 4 to 8 use the admission
register instead of a client list.
A party of an EUDI or ASI contract has an agreement with the source outside
FSC. The policy checks this party against the actor lists. If the party is
on no list, the code is `PARTY_NOT_IN_REGISTRY`.

If the policy refuses one party among several, it
refuses the whole contract.

A refusal leaves the proposal at *proposed*. The party can correct its
admission and submit again. The new submission gets a new assessment
([REQ-63](../requirements/admission.md#req-63)). This behavior is product
behavior of the FSC Manager. If a setup configures an automatic refusal,
the setup breaks the requirement.

### Delegated grant (integrator) {#delegated-grant}

An integrator connects on behalf of a consumer (the represented party).
The integrator uses one contract that holds a delegated service
connection grant (type 3). The contract has three signatures:

```mermaid
sequenceDiagram
    autonumber
    box rgb(220,252,231) GBO Basis: FSC and PDP
      participant IM as FSC Manager<br/>of the integrator
      participant DM as FSC Manager<br/>of the represented party
      participant PM as FSC Manager<br/>of the provider
      participant PDP as OpenFTV PDP
    end

    IM->>IM: Create contract: delegated grant,<br/>integrator, represented party, service
    IM->>DM: Contract proposal
    DM->>DM: Accept (operator action)
    IM->>PM: Contract proposal
    PM->>PDP: AuthZEN evaluation, grant_types [3]
    Note over PDP: Checks 1–7 for both counterparties,<br/>then check 8: one client combines the two
    PDP-->>PM: Allow, or DELEGATION_NOT_REGISTERED
    PM-->>IM: Countersignature: contract valid
```

Each hop of the delegated grant carries the following data:

| # | Data | Notes |
|---|---|---|
| 1 to 2 | Delegated grant with the Peer IDs of the integrator, the represented party, and the provider | The FSC Manager of the represented party has no autosign. Its operator accepts the proposal |
| 4 to 6 | `peer_ids` with the two counterparties, `grant_types` `[3]` | The integrator must be admitted in its own right. A mandate does not replace the admission of either party |

The contract check admits the pair of counterparties. It does not check
the direction.
The input does not say which party delegates. The check refuses a third
counterparty. A contract that is signed the wrong way round passes this
check, but the request policy denies it on every call.

The mandate names the service provider and one or more of its services
([ADR-0034](../decisions/0034-integrator-delegation.md),
[Q-94](../traceability/open-questions.md#q-94)). The consent facility
checks it at the pushed request and at each refresh. It answers a pushed
request as follows:

| Situation at the pushed request | Code |
|---|---|
| Mandate in force for this consumer and this service | The request continues |
| No mandate, a mandate that ended or is not valid yet, or a mandate for another service | `INITIATION_MISMATCH` |
| The consumer or the integrator is suspended | `PARTY_NOT_ACTIVE` |
| The consent facility cannot read the admission register | HTTP 503 with `ADMISSION_REGISTER_UNAVAILABLE` |

For a data request, the provider Manager puts the represented party in the
`sub` claim of the access token, and the integrator in `act.sub`. The PDP
compares both with the consent proof, and reads the status in its own copy
of the status list. It does not read the admission register. The PDP
decides as follows:

| Situation at the data request | Code |
|---|---|
| The proof names this consumer and this integrator, and its position is valid | allow |
| The proof names another consumer, another integrator, or no integrator | `CONSENT_ACTOR_MISMATCH` |
| The mandate or the service ended, so the position is invalid | `CONSENT_WITHDRAWN` |
| The consumer or the integrator is suspended | `PARTY_NOT_ACTIVE` |
| The PDP has no status list, or its copy is too old | `CONSENT_STATUS_UNAVAILABLE` in the trace, request code `PIP_UNAVAILABLE`. The consumer sees `ACCESS_DENIED` |

The consent binds the represented party
([REQ-106](../requirements/consent.md#req-106)). The proof also names the
integrator. For the DvTP query with
an integrator, see [DvTP query](dvtp-query.md).

### List missing against list empty

The client list at the PDP can be in two states that look the same but have
a different meaning:

| Client list at the PDP | Meaning | Code |
|---|---|---|
| No list, or a copy that is too old | The fetch failed: an outage or a wrong configuration | `ADMISSION_REGISTER_UNAVAILABLE` |
| A list without clients | The list is available and admits nobody at this source | `PARTY_NOT_IN_REGISTRY` |

Both states lead to a refusal. The two codes tell the operator whether
the fetch or the admission needs a repair.

The PDP of the consent facility pulls the admission register itself. The
OpenFTV pull adds and replaces entities. If an entity disappears
from a later response, the pull does not remove it. For this reason, the
register deactivates a participant and never deletes it. A deleted
record leaves the old admission in that PDP
([REQ-61](../requirements/admission.md#req-61)).

### Properties and open points

Contract admission has these properties and open points:

- **Admission is register data**
  ([F-55](../traceability/findings-closed.md#f-55)). No policy rule holds the
  admission. Adding, suspending, or withdrawing a party changes register
  data. The consent facility then signs new client lists. A source sees the
  change at its next fetch, without a policy change or a restart.
- **Contract and request rules are separate**
  ([REQ-62](../requirements/admission.md#req-62)). The two rule sets
  share no rules and no reason codes. They do share one policy set and
  one availability object. As a result, one broken module stops both
  ([F-52](../traceability/findings.md#f-52)).
- **Admission opens a peer, not a service.** The Manager sends the
  contract decision no service name. A party admitted to a peer can get a
  contract for every service of that peer
  ([F-100](../traceability/findings.md#f-100)).
- **A suspension stops new contracts and data requests.** An existing
  contract stays in force. The consent facility sets the proofs of the
  suspended party to suspended in the status list, and the PDP denies with
  `PARTY_NOT_ACTIVE`. The consents do not change
  ([REQ-110](../requirements/admission.md#req-110)). The time within which
  this works is open ([Q-53](../traceability/open-questions.md#q-53)).
- **A revoked contract stays usable until the token expires.** The
  Manager issues no new token for a revoked contract. The Inway does not
  check the contract of a token. A token that the Manager issued before
  the revocation stays valid until its expiry time (`exp`).
- **Traceable register changes are open.** REQ-123 asks for a record of
  who changed which admission
  ([REQ-123](../requirements/admission.md#req-123)). The task
  to run the register is assigned to the management organization
  ([Q-22](../traceability/answered-questions.md#q-22)). It is open who builds
  the facility ([Q-74](../traceability/open-questions.md#q-74)).
- **The register key is the FSC Peer ID.** It is open whether policy can
  read the Peer ID as the OIN of the consumer
  ([Q-68](../traceability/open-questions.md#q-68)).

## Scenario 2: source activation {#source-activation}

For each source, the issuance facility and the ASIP need to know the data
service, the query, the mapping, and the offer. The source publishes that
description itself ([REQ-64](../requirements/sources-identity.md#req-64),
[F-57](../traceability/findings.md#f-57)). The source reconciler of the
EUDI adapter fetches the description, validates it, and writes it to the
Source Registry. The runtime readers read only activated releases.

First, the metadata contract and the data contract of the source must be
valid. They pass [contract admission](#contract-admission) like every
other contract, because the issuance facility is on the actor list
`designated_issuers` of the source.

```mermaid
sequenceDiagram
    autonumber
    box rgb(241,239,232) Operator
      actor OP as Operator
    end
    box rgb(237,233,254) Certificates
      participant CS as Certificate store
    end
    box rgb(255,237,213) Issuance facility
      participant REC as Source reconciler
    end
    box rgb(220,252,231) GBO Basis: FSC
      participant FM as FSC Manager<br/>of the issuance facility
      participant OUT as FSC Outway<br/>of the issuance facility
    end
    box rgb(221,235,247) Source
      participant SRC as Source<br/>(Inway, PDP, /.well-known/gbo)
    end
    box rgb(237,233,254) Source Registry
      participant SR as Source Registry
    end
    box rgb(255,237,213) EUDI channel
      participant AD as EUDI adapter
      participant ASIP as ASIP
      participant ISS as Issuance server
    end

    OP->>REC: Add sources/configured/{source_id}
    OP->>CS: Place the certificate set of source_id
    REC->>CS: Load the certificate set
    Note over REC: OIN from serialNumber,<br/>name from O
    REC->>FM: List contracts (internal API, mTLS)
    FM-->>REC: Valid grants with grant hashes
    alt Transport fsc
        REC->>OUT: GET /.well-known/gbo<br/>Fsc-Grant-Hash, If-None-Match
        OUT->>SRC: FSC request
        Note over SRC: PDP rule SOURCE_METADATA_FSC
        SRC-->>REC: 200 document + ETag, or 304
    else Transport file
        REC->>REC: Read the document from a file
    end
    REC->>REC: Validate, and bind to the data contract
    REC->>SR: Write candidate, state rollout_required
    alt Explicit promotion (default)
        OP->>SR: Promote: immutable release + active_release_id
    else Automatic promotion (off by default)
        REC->>SR: Promote: immutable release + active_release_id
    end
    loop Every 5 s
        AD->>SR: Read the active release (reader role)
        AD->>AD: Swap the in-memory snapshot
    end
    loop Every 5 s
        ASIP->>SR: Read the active release (reader role)
    end
    OP->>ISS: Write the configuration, controlled restart
```

### Data per hop

Each hop of source activation carries the following data:

| # | From → to | Interface | Data | Notes |
|---|---|---|---|---|
| 1 | Operator → reconciler | One file per source in `sources/configured/` | `source_id` (file name), transport per leg, metadata locator, `provider_peer_id` | The file holds no OIN and no organization name. Those values come from the certificate |
| 2 to 4 | Operator → store → reconciler | Public certificate store | Issuer, reader and status-list leaf certificates of the source | The reconciler gets only public leaves. Only the issuance server gets the private keys ([REQ-58](../requirements/eudi-issuance.md#req-58)) |
| 5 to 6 | Reconciler → FSC Manager | Internal Manager API, mTLS | Contract snapshot: per provider Peer ID and service, the grant hash | A contract without a source file activates nothing |
| 7 to 9 | Reconciler → Outway → source | `GET /.well-known/gbo` with `Fsc-Grant-Hash` and `If-None-Match` | Source metadata document (`gbo-source-metadata-v1`, version 1.0 or 1.1), `ETag` | The PDP of the source allows only known peers, on the metadata services, on exactly this path. The document is public and holds no citizen data. A `304` extends only the freshness |
| 10 | Reconciler | Validation | Schema, `source_oin` against the certificate, version, validity window, one read operation, mapping, offers, claims, the `asi` capability | The data service that the document names must have a valid data contract |
| 11 | Reconciler → registry | Writer role | Candidate per source, with state | The registry refuses private key material |
| 12 | Reconciler or operator → registry | One database transaction | Release (identified by the SHA-256 of its content) and the singleton `active_release_id` | A release never changes. Automatic promotion is off by default |
| 13 to 14 | Adapter → registry | Reader role, every 5 s | Source snapshots, Type Metadata, offer catalog | The adapter loads the full material only when the release ID changes |
| 15 | ASIP → registry | Reader role, every 5 s | Per data service: query, attribute mapping, legal name of the authentic source, discovery records | |
| 16 | Operator → issuance server | Configuration of the issuance server | Offers, disclosure, certificates, trust anchors | The issuance server reads its configuration only at start, so a new release needs a controlled restart |

For the document structure, the transports, and the release readers, see
[Source onboarding](../concepts/source-onboarding.md#lifecycle).

### Failure per source

A source that fails gets the state `stale` or `blocked`. The other
sources keep their state
([REQ-66](../requirements/sources-identity.md#req-66)).
Source activation handles each failure as follows:

| Trigger | Result |
|---|---|
| Valid metadata contract, no source file | Nothing is activated |
| Certificate set missing | That source gets `blocked`: `CERTIFICATE_SET_NOT_FOUND`. The reconciler checks this before any network call. The other sources continue |
| Certificate without OIN or organization name | `blocked`: `CERTIFICATE_SET_INVALID` |
| FSC Manager unreachable | FSC sources get `FSC_MANAGER_UNAVAILABLE`, and the candidate stays within grace. Sources without FSC continue |
| Source file, no metadata contract | `blocked`: `METADATA_CONTRACT_NOT_FOUND` |
| Fetch fails, previous candidate within grace | `stale`. Issuance continues on the previous version |
| Fetch fails, no candidate, or file missing | `blocked`: `METADATA_FETCH_FAILED` |
| Document invalid: schema error, OIN differs from the certificate, more or less than one read operation, or valid for less than one hour | `METADATA_INVALID`. The last complete candidate stays |
| `asi` capability invalid, or a document with only `asi` | The whole source gets `METADATA_INVALID` |
| GBO attribute catalogue unreadable | Only sources with `asi` are refused |
| No contract for the data service in the document | `DATA_CONTRACT_NOT_FOUND` |
| Lower version, or the same version with other content | Not activated |
| Registry write fails | `blocked`: `ACTIVATION_FAILED` |
| Promotion fails | The previous release stays active |
| Operator rolls back to a stored release | The stored release becomes active. Automatic promotion keeps the rollback until new content arrives |
| Rollback to a release the adapter cannot load | Refused. The pointer does not change |
| Active version of a source past grace | Issuance for that source answers HTTP 503 |
| Adapter refresh fails | The previous complete snapshot stays in use |
| ASIP reads the release | The ASIP reads per data service from the active release |

### Properties and open points

Source activation has these properties and open points:

- **A valid contract is not activation**
  ([F-58](../traceability/findings-closed.md#f-58)). The source file is the
  management action. Transport and mandate are two decisions with two
  owners. Two parts are open: the rule for who can take the action,
  and the way GBO records the admission decision. These parts are PSA
  B-09 in the
  [decision register](https://ictu.github.io/GBO-PSA/main/vraagstukken/#besluitregister)
  and [REQ-123](../requirements/admission.md#req-123).
- **The source owns its description**
  ([F-57](../traceability/findings.md#f-57)). GBO validates and activates
  the description. Its origin is the authenticated FSC transport plus the
  OIN from the certificate. The document itself has no signature. The
  `file` transport is a visible, temporary exception for a source without
  an endpoint. Recording the agreement of the bronhouder is open
  ([F-71](../traceability/findings.md#f-71),
  [AV-08](../requirements/admission.md#av-08)).
- **Releases have a full lifecycle**
  ([F-59](../traceability/findings-closed.md#f-59)). The lifecycle has
  validation before activation, bounded staleness, atomic promotion, and
  rollback. Policy bundles do not have this lifecycle. For a comparison,
  see [Policy distribution](policy-distribution.md).
- **DvTP is not covered.** For DvTP, the GBO rules hold the offer of a
  source. A publication of the source does not hold it
  ([REQ-64](../requirements/sources-identity.md#req-64)).
  [ADR-0016](../decisions/0016-source-owned-metadata.md) proposes a `dvtp`
  part for it. The question of
  how a source connects to the ASIP is partly answered
  ([Q-38](../traceability/open-questions.md#q-38)).

## Traceability

- Requirements: [REQ-61](../requirements/admission.md#req-61), [REQ-62](../requirements/admission.md#req-62), [REQ-63](../requirements/admission.md#req-63), [REQ-110](../requirements/admission.md#req-110), [REQ-123](../requirements/admission.md#req-123), [REQ-106](../requirements/consent.md#req-106), [REQ-64](../requirements/sources-identity.md#req-64), [REQ-65](../requirements/sources-identity.md#req-65), [REQ-66](../requirements/sources-identity.md#req-66), [REQ-74](../requirements/authorization.md#req-74), [REQ-58](../requirements/eudi-issuance.md#req-58), [AV-06](../requirements/admission.md#av-06), [AV-08](../requirements/admission.md#av-08)
- Findings: [F-55](../traceability/findings-closed.md#f-55) (closed), [F-56](../traceability/findings-closed.md#f-56) (closed), [F-52](../traceability/findings.md#f-52) (open), [F-73](../traceability/findings-closed.md#f-73) (closed), [F-57](../traceability/findings.md#f-57) (open), [F-58](../traceability/findings-closed.md#f-58) (closed), [F-59](../traceability/findings-closed.md#f-59) (closed), [F-71](../traceability/findings.md#f-71) (open), [F-100](../traceability/findings.md#f-100) (open)
- Open questions: [Q-22](../traceability/answered-questions.md#q-22) (answered), [Q-53](../traceability/open-questions.md#q-53) (open), [Q-68](../traceability/open-questions.md#q-68) (open), [Q-74](../traceability/open-questions.md#q-74) (open), [Q-94](../traceability/open-questions.md#q-94) (open), [Q-38](../traceability/open-questions.md#q-38) (partly answered)
