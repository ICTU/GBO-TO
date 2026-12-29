# Consent

In DvTP, the consent of the citizen is the legal basis for delivery of
source data to a private consumer (afnemer). A consent proof carries the consent to
the source, and the PDP of the source verifies that proof on every
request. A consent has a lifecycle of validity, revocation, and repeated
use.
The consent model realizes capability
[S01](https://ictu.github.io/GBO-PSA/main/capabilities/#s01-toestemmingsregistratie)
for the consent register (toestemmingsregister) and capability
[S02](https://ictu.github.io/GBO-PSA/main/capabilities/#s02-toestemmingsportaal)
for the consent portal (toestemmingsportaal).

Three decisions define the consent proof.
[ADR-0032](../decisions/0032-consent-proof.md) sets its basis:

- The register signs the proof.
- The consumer can name the citizen only with a placeholder.
- The policy verifies the proof.

[ADR-0047](../decisions/0047-consent-proof-lifetime.md) sets the lifetime of
the proof and its refresh.
[ADR-0051](../decisions/0051-client-proof-per-source-status-list.md) sets
one proof for each source, the parties in the proof, and the status list.

For the scenarios, see the runtime view:
[DvTP consent](../runtime/dvtp-consent.md),
[DvTP query](../runtime/dvtp-query.md), and
[DvTP citizen access](../runtime/dvtp-citizen-access.md).

## Roles

Five roles take part in consent:

| Role | Does |
|---|---|
| Consent portal (S02) | Shows the request, logs the citizen in, makes the values per source at BSNk, and lets the citizen view and revoke consents |
| Consent register (S01) | Stores the consent record, signs a proof for each source, and publishes the status list |
| Consumer | Starts the request, receives the proofs and one refresh token, and sends the proof for a source unchanged with every query |
| PDP of the source | Verifies the proof at every request, and checks the status in its own copy of the status list |
| Source gateway | After the allow, decrypts its own value from the proof |

It is an open question whether the register and the portal backend are
one system ([Q-49](../traceability/open-questions.md#q-49)). For the
requirements on the roles, see
[Consent roles](../requirements/consent.md#consent-roles).

## Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Active: citizen gives consent<br/>register signs a proof per source
    Active --> Active: consumer queries<br/>or refreshes a proof
    Active --> Revoked: citizen revokes
    Active --> Expired: valid_until passes
    Revoked --> [*]
    Expired --> [*]
    classDef active fill:#DCFCE7,stroke:#16A34A,color:#0F172A
    classDef stop fill:#FEDCD8,stroke:#E28F80,color:#1E293B
    class Active active
    class Revoked,Expired stop
```

The register stores the status `ACTIVE` or `REVOKED`. The status Expired
follows from `valid_until`. The citizen overview shows Active, Expired,
and Revoked. Two points
are open: when a consent counts as retrieved, and how the register learns
this ([Q-42](../traceability/open-questions.md#q-42)). The FR-DvTP texts
name the statuses with different words
([F-97](../traceability/findings.md#f-97)).

A consent is bound to one consumer, one service, and named data sets
([REQ-12](../requirements/consent.md#req-12)). It covers a whole data set.
Within a set, the citizen does not pick fields
([REQ-10](../requirements/consent.md#req-10)). The portal shows only the
data sets that the consumer asks for. It refuses a data set that it
cannot describe. For the record model, see
[consent register](../requirements/consent.md#consent-register).

## The consent proof

When the citizen gives consent, the consent register signs a JWT for each
source. A refresh gives a new JWT for one source. Each proof has these
parts:

| Part | Content |
|---|---|
| Header | `alg=ES256`, `typ=gbo-consent+jwt`, `kid`. The public keys are in the JWKS of the register |
| `consent_id`, `jti` | The consent and a unique token ID |
| `client_id`, `azp` | The OAuth client: the combination of the consumer and its integrator, if there is one |
| `authorization_details` | The service, and the scopes of that service at this source |
| `dienstverlener_oin` | The consumer. On a delegated call, this is the represented party. Whether this field can hold the FSC Peer ID is open ([Q-68](../traceability/open-questions.md#q-68)) |
| `act.sub` | The integrator, if there is one |
| `valid_until`, `exp` | The end of the consent, and the end of the proof. `exp` is the earlier of the issue time plus the proof lifetime, and `valid_until` |
| `iss`, `aud`, `iat`, `nbf` | Issuer, audience (the source that the proof is for), and times |
| `status` | The position of the proof in the status list |
| `encrypted_subject` | For the OIN of this source: a `pseudonym` (VP) and, only if the source is on the BSN authorization list, an `identity` (VI). Each value has its `key_set_version` |

The proof holds no BSN and no PI
([REQ-20](../requirements/pseudonymization.md#req-20)). Only the source
that a value in `encrypted_subject` was made for can read that value
([REQ-80](../requirements/pseudonymization.md#req-80)). The register
refuses a proof without a pseudonym for its source.
The PDP denies such a proof too, with `CONSENT_CONTEXT_INVALID`. For how
the values are made, see [Pseudonymization](pseudonymization.md).

A source does not see which other sources the consent covers. The proof
names the service, and with it the purpose. As a result, the PDP can check
the purpose ([Q-69](../traceability/answered-questions.md#q-69), answered).

The proof does not pass through the browser. The return carries a
one-time code, and the consumer exchanges it over FSC for the proof
([ADR-0045](../decisions/0045-pushed-consent-request.md),
[Q-44](../traceability/answered-questions.md#q-44)). The code gives the
proof for one source and a refresh token. The refresh token gives the
proofs for the other sources ([Refresh](../runtime/dvtp-consent.md#refresh)).

The consumer sends the proof unchanged as `Authorization: Bearer`
([AV-05](../requirements/admission.md#av-05)). In its query,
the consumer names the citizen only with a placeholder: `consent:identity`
for a BSN API, `consent:pseudonym` for a source-pseudonym API
([REQ-79](../requirements/pseudonymization.md#req-79)). The consumer can
read `consent_id` and the scopes from the proof. It cannot read who the
citizen is ([F-76](../traceability/findings.md#f-76)).

### The integrator in the proof

An integrator calls the source for a consumer under FSC delegation
([ADR-0034](../decisions/0034-integrator-delegation.md)). The consent binds
the represented party, which is the consumer. The proof also names the
integrator, so another integrator of the same consumer cannot use it
([ADR-0051](../decisions/0051-client-proof-per-source-status-list.md)). The
PDP compares both with the parties of the FSC call. If one of them differs,
it denies with `CONSENT_ACTOR_MISMATCH`.

The integrator needs its own mandate for each consumer and service in the
admission register ([REQ-106](../requirements/consent.md#req-106)). The
consent facility checks this mandate at the pushed request and at each
refresh. If the mandate ends, the proofs become invalid in the status list,
and the PDP denies with `CONSENT_WITHDRAWN`. The scope of the
mandate is in [Q-94](../traceability/open-questions.md#q-94).

The consent belongs to the consumer, so it
survives a change of integrator. The new integrator needs its own proofs,
through a migration ([Q-46](../traceability/open-questions.md#q-46)).

### Bearer token

The proof is a bearer token. The actor binding stops use by another
consumer or another integrator. It does not stop replay by the same client.
A leaked proof is usable for one proof lifetime at most. The refresh token
is the long-lived secret of the consumer
([AV-18](../requirements/admission.md#av-18)). A binding of the proof to a
key of the FSC identity is not part of the design
([Risks](../risks.md)).

The location and the rotation of the signing key are open
([Q-55](../traceability/open-questions.md#q-55)). If the register uses a
persistent store, it needs a fixed signing key
(`CONSENT_SIGNING_KEY_PATH`). Then proofs stay valid after a restart.

## Verification and status

The PDP of the source decides only on a consent that it checked itself
([REQ-68](../requirements/consent.md#req-68)). It establishes the origin,
the binding, and the status at evaluation time. The policy does this work.
The request mapper has no part in it.
The PDP fetches the status list apart from the requests, and checks each
request against its own copy:

```mermaid
sequenceDiagram
    box rgb(220,252,231) GBO Basis
      participant IN as Source Inway (PEP)
      participant PDP as PDP policy (consent.rego)
      participant OUT as PDP Outway
      participant CRIN as Register Inway
    end
    box rgb(254,220,216) DvTP
      participant CR as Consent register
    end
    loop At a set interval
        PDP->>OUT: Get the status list (FSC service consent-status)
        OUT->>CRIN: FSC (mTLS + access token)
        CRIN->>CR: status listener
        CR-->>PDP: One signed status list for all sources
        Note over PDP: verify the signature,<br/>replace the own copy
    end
    IN->>PDP: AuthZEN evaluation with the consent token
    opt JWKS not cached, older than 300 s, or unknown kid
        PDP->>CR: GET /.well-known/jwks.json
    end
    Note over PDP: verify ES256 signature,<br/>then claims (30 s skew)
    Note over PDP: status of the position<br/>in the own copy
    Note over PDP: consumer, integrator, scope,<br/>placeholder, years, fields
    PDP-->>IN: allow or deny
```

The policy handles keys, claims, and status as follows:

- Keys: the policy gets the JWKS from the register together with the status
  list, and keeps it as long as its copy of that list. It fetches the JWKS
  again on an unknown `kid`, so a new key works at once. If the policy has no
  usable keys, the PDP denies with `CONSENT_KEYS_UNAVAILABLE`.
- Claims: the policy verifies type, issuer, audience, required claims,
  `nbf`, `iat`, and `exp` at most `valid_until`, with 30 seconds of clock skew.
  The policy reads the claims only after the signature verifies.
- Status: the policy reads the status of the position that the proof names,
  in its own copy of the status list. If there is no copy, or the copy is
  too old, the PDP denies with `CONSENT_STATUS_UNAVAILABLE`.
- Fetch of the list: the call goes over FSC, from the Outway of the PDP to
  the Inway of the register (FSC service `consent-status`). It belongs to
  no request.

The list holds one status for each position. It names no citizen, no
consumer, and no consent. The PDP maps the status to a reason code:

| Status of the position | Cause | Reason code |
|---|---|---|
| Valid | — | — |
| Invalid | The citizen revoked the consent, the mandate or the service ended, or BSNk revoked the key version of the source | `CONSENT_WITHDRAWN` |
| Suspended | The consumer or the integrator is suspended | `PARTY_NOT_ACTIVE` |

The list does not say why a proof is invalid or suspended. The register
holds the reason.

The register serves the status on its own listener. This listener serves
nothing else.
A fetch without an FSC peer gets 401. The register logs each fetch with the
calling peer ([REQ-76](../requirements/consent.md#req-76)). It does not see
which source uses which consent.

The list is only for the PDP of a source. Contract acceptance does not see
the service, so another connected peer can also reach this service
([F-100](../traceability/findings.md#f-100)). With one list, every PDP gets
the status of all positions. REQ-76 limits a status to a source that offers
the service of the consent. Whether REQ-76 must change for one list is open
([ADR-0051](../decisions/0051-client-proof-per-source-status-list.md)).

Each failure has its own reason code. For the table of codes, see
[Authorization](authorization.md#consent-verification-in-policy).

### Freshness is asymmetric on purpose

The legal basis travels as a proof, and the status comes from the status
list. Each part has its own freshness:

| What | Freshness | Why |
|---|---|---|
| Proof content: scopes, parties, end of the consent | Fixed at consent, verified locally | The register signed it. The PDP needs no call for it |
| Proof content: encrypted values and key versions | At most one proof lifetime old, with a starting value of 30 days | A refresh gives new values ([ADR-0047](../decisions/0047-consent-proof-lifetime.md)) |
| Verification keys | As old as the copy of the status list | Keys change rarely. An unknown `kid` causes a fetch at once |
| Status | As old as the last fetch of the status list, with a set maximum age | A revocation then denies within the propagation time ([ADR-0051](../decisions/0051-client-proof-per-source-status-list.md), [REQ-14](../requirements/consent.md#req-14)) |

If the register does not answer, the PDP continues with its copy of the
list until that copy is too old. After that, it denies
([REQ-75](../requirements/consent.md#req-75)). The
values for propagation time, availability, and latency are open
([Q-47](../traceability/open-questions.md#q-47)). The register is
authoritative for revocation and expiry
([Q-05](../traceability/answered-questions.md#q-05)). The Globaal Ontwerp
says that a revocation has direct effect. The wording for this delay is
open.

The status is not in the PDP input. As a result, the input and the policy
do not reproduce a decision. The ADL does not hold the status or the list
that the PDP used ([F-72](../traceability/findings.md#f-72)).

## Validity

A consent has a finite validity. After the validity ends, the PDP denies
([REQ-19](../requirements/consent.md#req-19)). Three rules set
the validity:

- The register sets `valid_until` at creation. This is the end of the
  consent.
- Each proof ends at `exp`. This is the earlier of the issue time plus the
  proof lifetime, and `valid_until`. The proof lifetime is a setting with a
  starting value of 30 days
  ([ADR-0047](../decisions/0047-consent-proof-lifetime.md)).
- The PDP checks both values. Within 30 seconds after `valid_until`, it
  denies with `CONSENT_EXPIRED`. More than 30 seconds after `exp`, the token
  check denies first, with `CONSENT_TOKEN_EXPIRED`.

If `exp` passes while the consent still runs, the consumer needs a refresh.
The consumer refreshes some days before `exp`, without the citizen
([Refresh](../runtime/dvtp-consent.md#refresh)). The deviation from the NL
GOV OAuth profile at a refresh is a point for Logius
([Q-102](../traceability/open-questions.md#q-102)).

Since November 2, 2026, the question of who sets the validity period is
open again ([Q-13](../traceability/open-questions.md#q-13)). Under FR-11,
the default can come from the service catalog, and the citizen can adjust
it within bounds. The registration of a service holds its maximum validity
period ([ADR-0051](../decisions/0051-client-proof-per-source-status-list.md)). It is a policy and UX choice whether the citizen must be
able to do this. It is also open whether the validity can differ per
source within one consent
([Q-76](../traceability/open-questions.md#q-76)). The working assumption
is one validity per consent.

## Revocation

The citizen views and revokes consents in the portal
([REQ-38](../requirements/consent.md#req-38)). Before it revokes a
consent, the portal backend derives the reference of the citizen. It then
checks that the consent belongs to that citizen
([REQ-40](../requirements/consent.md#req-40)). Viewing and revoking
need no BSNk call.

The register sets the status to `REVOKED` and keeps the record. It writes
the processing record in the same transaction.
The positions of the proofs of that consent become invalid in the status
list. The PDP of each source gets the change at its next fetch, and denies
with `CONSENT_WITHDRAWN`
([REQ-14](../requirements/consent.md#req-14)). The consumer learns of the
revocation at its next refresh. Another active consent of
the same citizen cannot take its place, because the PDP checks only the
position that the signed proof names.

Three points on revocation are open:

- Revocation of a valid consent only
  ([REQ-109](../requirements/consent.md#req-109)).
- Whether the register records the moment of revocation
  ([Q-48](../traceability/open-questions.md#q-48)).
- A pointer to the rights of the citizen at the consumer after revocation
  ([REQ-120](../requirements/consent.md#req-120)).

## Repeated use, not single use

Within its validity, a consumer can use a consent again
([REQ-19](../requirements/consent.md#req-19)). The design
removed single use ([Q-04](../traceability/answered-questions.md#q-04),
answered, after FR-11). A reuse check waits for the
"retrieved" status ([Q-42](../traceability/open-questions.md#q-42)).

The LVG pilot uses repeated use. The Installatie Register keeps the proof
and refreshes it before it ends.
It sends a new request at every installer access, under one consent.
Revocation stops this use.

## What a refresh renews {#the-proof-freezes-at-consent}

BSNk makes the values for the first proof of every source while the citizen
is logged in ([BSNK-04](../requirements/pseudonymization.md#bsnk-04)). A
refresh makes new values later, without the citizen
([ADR-0047](../decisions/0047-consent-proof-lifetime.md)). BSNk did not
confirm that it allows this
([Q-91](../traceability/open-questions.md#q-91)).

A refresh renews a part of the proof. The rest is fixed for the whole
consent ([F-78](../traceability/findings.md#f-78)):

| Part | Fixed for | Effect |
|---|---|---|
| Sources, consumer, service, scopes, `valid_until` | The consent | A source that joins later needs a new consent |
| Key version of the source | One proof lifetime | The source keeps its old keys while proofs for the old version are valid ([AV-09](../requirements/admission.md#av-09)) |
| BSN authorization of the source | One proof lifetime | A source that joins the BSN authorization list later gets an `identity` at the next refresh |
| Proof form | One proof lifetime | After a change of the form, an older proof fails with `CONSENT_CONTEXT_INVALID`. The proof has no version field |

If BSNk revokes a key version of a source, the proofs for that source become
invalid in the status list. A refresh then gives a proof with new values
([ADR-0051](../decisions/0051-client-proof-per-source-status-list.md)).

It is an open question what counts as a change of a consent
([Q-77](../traceability/open-questions.md#q-77)). At the consent and at a
refresh, the register must know the OIN, the key version, and the BSN
authorization of each source
([REQ-82](../requirements/pseudonymization.md#req-82)).

## Consent in other routes

DvTP consent is a registered, revocable legal basis. Approval in the
wallet (EUDI) and login at the ASI authorization server are a different
thing. They are the choice of the citizen for each presentation or each
request. Neither is a legal basis, and neither replaces the other
([F-83](../traceability/findings.md#f-83),
[Authorization](authorization.md#wallet-approval-is-not-a-legal-basis)).

## What travels where

Each tag names a kind of data that a hop carries. The runtime view uses
the same tags. The tags are in order of sensitivity:

| Tag | Meaning | Sensitivity | Where |
|---|---|---|---|
| query and variables | GraphQL query and variables. They select data sets and carry no identity data under consent | low | Every transport hop |
| OIN / Peer ID | Organization identifier of the consumer | low | FSC token, PDP input, decision logs |
| scope | Data-set code in the form `<source>:<data set>:<part>`, for example `bd:ib:2025` | low | Every DvTP and EUDI hop |
| FSC token | Certificate-bound JWT of the FSC Manager of the provider. It carries no grant properties | medium (transport authentication) | Outway, Inway, PDP. The source gateway reads only the caller, for its logbook |
| `consent_id` | Handle to the consent record | medium (linkable to the citizen through the register) | Inside the proof. Alone, only in the token response and the citizen UI |
| status list | Signed list with one status for each position. It names no citizen, no consumer, and no consent | low (a position has a meaning only with the proof) | Register → FSC → PDP, at a set interval |
| refresh token | Long-lived secret of one client for one consent | medium-high (gives new proofs until the consent ends) | Consent facility → consumer or its integrator, and back at a refresh. The register keeps only a hash |
| consent proof | Signed (ES256) JWT for one source, with `consent_id`, `encrypted_subject`, `authorization_details`, `dienstverlener_oin`, and `valid_until` | medium-high (carries the values for the source and the legal basis) | Consumer → FSC → PDP → source gateway, as `Authorization: Bearer`. Never in observer or history payloads |
| VI (encrypted identity) | Value that BSNk makes for one party and key version. That party decrypts it to the BSN. Only for a party on the BSN authorization list | high at the recipient, unreadable for others | Only inside the proof. The source gateway takes its own value after the allow |
| VP (encrypted pseudonym) | Value that BSNk makes for one party and key version. That party decrypts it to its own pseudonym of the citizen. Every party gets one | medium at the recipient, unreadable for others | Only inside the proof. A VP for the consumer is open ([Q-01](../traceability/open-questions.md#q-01)). Until a decision, the consumer gets none |
| placeholder | `consent:identity` or `consent:pseudonym` in the place of the subject | none (identifies nobody) | Consumer → FSC → PDP → source gateway, which replaces it |
| PI / PP | Polymorphic identity and pseudonym of BSNk. Only the requester can use them | medium (only BSNk can transform them) | Portal backend. Stored in the register under `subject_ref` (route D) |
| `subject_ref` | HMAC of the BSN with the secret key of the portal | medium (computable from a BSN with the key) | Portal backend, register |
| BSN | Plain citizen service number | high (personal data) | DvTP: the portal backend at login, and the source after the allow. EUDI and ASI: through the flow, and in both PDP decision logs ([ADR-0043](../decisions/0043-identifiers-out-of-pdp-input.md)) |

## Open points

These points on consent are open:

- Who owns a service with scopes of several sources. The working assumption
  is the management organization
  ([ADR-0051](../decisions/0051-client-proof-per-source-status-list.md)).
- Proof of what the citizen saw at consent ([Q-51](../traceability/open-questions.md#q-51),
  [REQ-107](../requirements/consent.md#req-107),
  [REQ-117](../requirements/consent.md#req-117)).
- Mandatory minimal data sets ([Q-45](../traceability/open-questions.md#q-45)).
- Consent by an authorized representative
  ([Q-73](../traceability/open-questions.md#q-73),
  [REQ-118](../requirements/consent.md#req-118)).
- Recording of a refusal ([Q-43](../traceability/open-questions.md#q-43)).
- An automatic return after a delay, which the citizen cannot stop
  ([F-102](../traceability/findings.md#f-102)).
- Recording of the first use of a consent, which the FR-22 usage status
  needs ([F-19](../traceability/findings.md#f-19)).
- A consent that no consumer holds, because the consumer never exchanged
  its code ([F-101](../traceability/findings.md#f-101)).
- Durability and recovery of the register storage
  ([Q-54](../traceability/open-questions.md#q-54)).
- What the management organization records or delivers for the consent
  process ([Q-62](../traceability/open-questions.md#q-62)).
- Security requirements for the portal UI inside MijnOverheid, and what
  MijnOverheid must deliver or allow ([Q-59](../traceability/open-questions.md#q-59),
  [Q-61](../traceability/open-questions.md#q-61)).

## Traceability

- Requirements: [REQ-10](../requirements/consent.md#req-10), [REQ-12](../requirements/consent.md#req-12), [REQ-14](../requirements/consent.md#req-14), [REQ-19](../requirements/consent.md#req-19), [REQ-20](../requirements/pseudonymization.md#req-20), [REQ-38](../requirements/consent.md#req-38), [REQ-40](../requirements/consent.md#req-40), [REQ-68](../requirements/consent.md#req-68), [REQ-75](../requirements/consent.md#req-75), [REQ-76](../requirements/consent.md#req-76), [REQ-79](../requirements/pseudonymization.md#req-79), [REQ-80](../requirements/pseudonymization.md#req-80), [REQ-82](../requirements/pseudonymization.md#req-82), [REQ-106](../requirements/consent.md#req-106), [REQ-107](../requirements/consent.md#req-107), [REQ-109](../requirements/consent.md#req-109), [REQ-117](../requirements/consent.md#req-117), [REQ-118](../requirements/consent.md#req-118), [REQ-120](../requirements/consent.md#req-120), [AV-05](../requirements/admission.md#av-05), [AV-09](../requirements/admission.md#av-09), [AV-18](../requirements/admission.md#av-18), [BSNK-04](../requirements/pseudonymization.md#bsnk-04)
- Findings: [F-11](../traceability/findings-closed.md#f-11) (closed), [F-19](../traceability/findings.md#f-19) (open), [F-72](../traceability/findings.md#f-72) (open), [F-76](../traceability/findings.md#f-76) (open), [F-78](../traceability/findings.md#f-78) (open), [F-83](../traceability/findings.md#f-83) (open), [F-97](../traceability/findings.md#f-97) (open), [F-100](../traceability/findings.md#f-100) (open), [F-101](../traceability/findings.md#f-101) (open), [F-102](../traceability/findings.md#f-102) (open), [F-109](../traceability/findings.md#f-109) (open)
- Open questions: [Q-04](../traceability/answered-questions.md#q-04) (answered), [Q-05](../traceability/answered-questions.md#q-05) (answered), [Q-13](../traceability/open-questions.md#q-13) (open), [Q-42](../traceability/open-questions.md#q-42) (open), [Q-43](../traceability/open-questions.md#q-43) (partly answered), [Q-44](../traceability/answered-questions.md#q-44) (answered), [Q-45](../traceability/open-questions.md#q-45) (open), [Q-46](../traceability/open-questions.md#q-46) (partly answered), [Q-47](../traceability/open-questions.md#q-47) (open), [Q-48](../traceability/open-questions.md#q-48) (open), [Q-49](../traceability/open-questions.md#q-49) (open), [Q-51](../traceability/open-questions.md#q-51) (open), [Q-54](../traceability/open-questions.md#q-54) (open), [Q-55](../traceability/open-questions.md#q-55) (open), [Q-59](../traceability/open-questions.md#q-59) (open), [Q-61](../traceability/open-questions.md#q-61) (open), [Q-62](../traceability/open-questions.md#q-62) (open), [Q-68](../traceability/open-questions.md#q-68) (open), [Q-69](../traceability/answered-questions.md#q-69) (answered), [Q-73](../traceability/open-questions.md#q-73) (open), [Q-76](../traceability/open-questions.md#q-76) (open), [Q-77](../traceability/open-questions.md#q-77) (open), [Q-91](../traceability/open-questions.md#q-91) (open), [Q-94](../traceability/open-questions.md#q-94) (open), [Q-95](../traceability/open-questions.md#q-95) (open), [Q-102](../traceability/open-questions.md#q-102) (open)
