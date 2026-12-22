# DvTP: the citizen views and revokes consents

A logged-in citizen opens the page My consents (shown as "Mijn
toestemmingen") in the consent portal (toestemmingsportaal).
The portal shows the consents of the citizen with their status, and the
citizen revokes one consent. The portal finds the consents through its own
reference to the citizen, without a BSNk call. A revocation changes the
status list, and the deny starts within the propagation time.

For the concepts, see [Revocation](../concepts/consent.md#revocation) and
[Citizen recognition: route D](../concepts/pseudonymization.md#citizen-recognition-route-d).
For the components, see
[Level 2: consent chain](../building-blocks/components.md#level-2-consent-chain). For
the requirements, see [Citizen access](../requirements/consent.md#citizen-access).

## Sequence

```mermaid
sequenceDiagram
    autonumber
    box rgb(221,235,247) Citizen
      actor B as Citizen browser
    end
    box rgb(254,220,216) Consent facility
      participant PF as Portal frontend
      participant PB as Consent portal backend
      participant CR as Consent register
    end
    box rgb(237,233,254) Records
      participant LB as logboek-toestemming
    end
    box rgb(220,252,231) GBO Basis
      participant PDP as OpenFTV PDP
    end

    B->>PF: Log in (DigiD through MijnOverheid) and open My consents
    PF->>PB: GET /portal/consents (portal session)
    PB->>PB: subject_ref = HMAC of the BSN (own versioned key)
    PB->>LB: LDV record bsn-pseudonimisering,<br/>reason toestemmingen-inzien
    PB->>CR: GET /consents?subject_ref={subject_ref}
    CR-->>PB: Consents of this subject_ref
    PB-->>PF: List with effective_status per consent
    PF-->>B: Overview with active, expired, and revoked
    B->>PF: Revoke consent {id}
    PF->>PB: DELETE /portal/consents/{id} (portal session)
    PB->>PB: subject_ref = HMAC of the BSN
    PB->>LB: LDV record bsn-pseudonimisering,<br/>reason toestemming-intrekken
    PB->>CR: GET /consents/{id}
    CR-->>PB: Consent with its subject_ref
    PB->>PB: Ownership check, consent.subject_ref equals subject_ref
    PB->>CR: DELETE /consents/{id}
    Note over CR: Sets REVOKED and keeps the record.<br/>Writes the LDV record in the same transaction.
    CR-->>PB: Consent with status REVOKED
    PB-->>PF: status REVOKED
    PF-->>B: Revoked badge
    Note over CR: The positions of the proofs of this consent<br/>become invalid in the status list.
    Note over PDP: Next fetch at the set interval
    PDP->>CR: Get the status list over FSC
    CR-->>PDP: Signed status list for all sources
    PDP->>PDP: Next query on a proof of this consent:<br/>deny with CONSENT_WITHDRAWN
```

## Data per hop

The tags are the data classes of
[What travels where](../concepts/consent.md#what-travels-where). Each hop
carries the following data:

| # | From → to | Endpoint | In | Out | Data and notes |
|---|---|---|---|---|---|
| 1 | Citizen → portal frontend | (UI) | Login with DigiD through MijnOverheid | Portal session | The same as hops 7 to 9 of [DvTP consent](dvtp-consent.md) ([REQ-24](../requirements/consent.md#req-24), [Q-50](../traceability/open-questions.md#q-50)) |
| 2 | Portal frontend → portal backend | `GET /portal/consents` | Portal session | — | The backend takes the citizen from the session. The citizen sends no reference and no BSN as a parameter ([REQ-40](../requirements/consent.md#req-40)) |
| 3 | Portal backend (internal) | — | BSN | `subject_ref` | The portal computes an HMAC with its own secret, versioned key ([route D](../requirements/pseudonymization.md#route-d)). The portal does not call BSNk |
| 4 | Portal backend → logbook | LDV write | `dataverwerking.bsn-pseudonimisering` under `subject_ref`, with attribute `dpl.gbo.pseudonimiseringAanleiding` = `toestemmingen-inzien` | — | The derivation is a separate processing ([REQ-72](../requirements/logging-audit.md#req-72)). The record holds no BSN |
| 5 | Portal backend → register | `GET /consents?subject_ref={subject_ref}` | `subject_ref` | — | Medium. The register refuses a listing without `subject_ref`. Only the network keeps other callers out ([REQ-39](../requirements/consent.md#req-39), [Q-58](../traceability/open-questions.md#q-58)) |
| 6 | Register → portal backend | — | — | Records with `consent_id`, `subject_ref`, `dienstverlener_oin`, `scopes`, `use_case`, `status`, `valid_until` | The records hold no BSN, no PI or PP, and no proof values ([REQ-69](../requirements/pseudonymization.md#req-69)). The register logs `dataverwerking.toestemming-inzage` |
| 7 | Portal backend → portal frontend | — | — | Records plus `effective_status` | The backend derives Revoked from the register status, Expired from `valid_until`, and otherwise Active. The payload holds no BSN ([REQ-20](../requirements/pseudonymization.md#req-20)) |
| 8 | Portal frontend → citizen | (UI) | — | Overview | The overview shows the statuses active (shown as "Actief"), expired (shown as "Verlopen"), and revoked (shown as "Ingetrokken") ([REQ-38](../requirements/consent.md#req-38)). The status retrieved (shown as "Opgehaald") is open ([Q-42](../traceability/open-questions.md#q-42), [F-97](../traceability/findings.md#f-97)). The citizen can export the overview ([REQ-108](../requirements/consent.md#req-108)). The form of the export is open ([Q-52](../traceability/open-questions.md#q-52)) |
| 9 | Citizen → portal frontend | (UI) | Revoke on `consent_id` | — | The UI shows the button only for an active or retrieved consent ([REQ-109](../requirements/consent.md#req-109)) |
| 10 | Portal frontend → portal backend | `DELETE /portal/consents/{id}` | `consent_id`, portal session | — | Revocation changes the status of the record. The register keeps the record |
| 11 | Portal backend (internal) | — | BSN | `subject_ref` | As hop 3 |
| 12 | Portal backend → logbook | LDV write | As hop 4, with `dpl.gbo.pseudonimiseringAanleiding` = `toestemming-intrekken` | — | |
| 13 | Portal backend → register | `GET /consents/{id}` | `consent_id` | — | The backend reads the record to compare the owner. The register logs this read as `dataverwerking.toestemming-inzage` |
| 14 | Register → portal backend | — | — | Record with `subject_ref` | — |
| 15 | Portal backend (internal) | Ownership check | `consent.subject_ref`, `subject_ref` | Allow or not found | The check runs on the server side. The register cannot see who calls, so the portal backend does the check |
| 16 | Portal backend → register | `DELETE /consents/{id}` | `consent_id` | — | The register sets `REVOKED`, keeps the record, and stores `dataverwerking.toestemming-intrekken` in the same transaction. It stores no revocation time ([Q-48](../traceability/open-questions.md#q-48)) |
| 17 | Register → portal backend | — | — | Record with status `REVOKED` | — |
| 18 to 19 | Portal backend → portal frontend → citizen | — | — | `{"status": "REVOKED"}`, badge | After the revocation, the portal points the citizen to their rights at the consumer ([REQ-120](../requirements/consent.md#req-120)) |
| 20 | PDP → register | Status list over FSC | — | — | At a set interval, apart from any request ([Status list](dvtp-query.md#status-list)). The consumer gets no message at revocation. It learns of the revocation at its next refresh |
| 21 | Register → PDP | — | — | Signed status list for all sources | Low. The list names nobody. The revocation takes effect within the propagation time ([ADR-0051](../decisions/0051-client-proof-per-source-status-list.md), [REQ-14](../requirements/consent.md#req-14)) |
| 22 | PDP (internal) | Status check | Own copy of the list, position of the proof | Deny | Administrator code `CONSENT_WITHDRAWN`, consumer code `FIELD_NOT_PERMITTED`. Another active consent of the same citizen cannot replace the revoked one: the PDP checks only the position that the proof names |

## Error paths

The citizen-access flow has the following error paths:

| Trigger | What the citizen sees |
|---|---|
| No portal session, or an invalid one | The portal shows and changes nothing |
| The consent belongs to another citizen | Not found (`CONSENT_NOT_FOUND`), the same answer as for an unknown consent. The consent does not change ([REQ-40](../requirements/consent.md#req-40)) |
| The consent does not exist | Not found (`CONSENT_NOT_FOUND`) |
| A direct backend call revokes an expired or already revoked consent | Refused with `CONSENT_NOT_REVOCABLE`. The status does not change, and no new record is made ([REQ-109](../requirements/consent.md#req-109)) |
| The portal cannot write its LDV record for the derivation | The portal shows and changes nothing |
| The register cannot log the listing or the read | The portal shows nothing |
| The register is unreachable | The portal shows and changes nothing |
| The operator replaced the reference key | An empty overview, because older consents have the old reference. These consents stay valid for the consumer ([Q-56](../traceability/open-questions.md#q-56)) |

## Properties and open points

The citizen-access flow has these properties and open points:

- **The server derives the reference.** The portal derives `subject_ref`
  from the BSN of the authenticated session. As a result, a citizen cannot
  list or revoke the consents of another citizen
  ([REQ-40](../requirements/consent.md#req-40)).
- **Viewing and revoking need no BSNk.** The reference is an HMAC that the
  portal computes itself (route D,
  [ADR-0040](../decisions/0040-route-d-citizen-recognition.md), proposed).
  A new key gives every citizen a new reference. Migration to a new key is
  open ([Q-56](../traceability/open-questions.md#q-56)). It is open
  whether the register and the portal backend are one system
  ([Q-49](../traceability/open-questions.md#q-49)).
- **Revocation keeps the record.** The status becomes `REVOKED` and the
  record stays. The positions of its proofs in the status list become
  invalid. The PDP of a source denies from its next fetch of the list
  ([REQ-14](../requirements/consent.md#req-14),
  [DvTP query](dvtp-query.md#status-list)). The value of the propagation
  time is open ([REQ-75](../requirements/consent.md#req-75),
  [Q-47](../traceability/open-questions.md#q-47)). The Globaal Ontwerp
  says that a revocation has direct effect. The wording for this delay is
  open ([ADR-0051](../decisions/0051-client-proof-per-source-status-list.md)).
- **Every step is a logged processing.** The portal logs each derivation
  of the reference with its reason. The register logs each read and the
  revocation under `subject_ref`. No record holds a BSN
  ([Logging](../concepts/logging.md#processing-records-ldv)).
- **Three points are open.** The status retrieved
  ([Q-42](../traceability/open-questions.md#q-42)), the form of the export
  ([Q-52](../traceability/open-questions.md#q-52)), and whether the register
  records the revocation time
  ([Q-48](../traceability/open-questions.md#q-48)).
- **The register trusts its caller.** The register serves list, read, and
  revoke to every caller on its network. Only network placement limits this
  to the portal backend ([REQ-39](../requirements/consent.md#req-39),
  [Q-58](../traceability/open-questions.md#q-58)).

## Traceability

- Requirements: [REQ-14](../requirements/consent.md#req-14), [REQ-20](../requirements/pseudonymization.md#req-20), [REQ-24](../requirements/consent.md#req-24), [REQ-38](../requirements/consent.md#req-38), [REQ-39](../requirements/consent.md#req-39), [REQ-40](../requirements/consent.md#req-40), [REQ-69](../requirements/pseudonymization.md#req-69), [REQ-72](../requirements/logging-audit.md#req-72), [REQ-75](../requirements/consent.md#req-75), [REQ-108](../requirements/consent.md#req-108), [REQ-109](../requirements/consent.md#req-109), [REQ-120](../requirements/consent.md#req-120)
- Findings: [F-97](../traceability/findings.md#f-97) (open), [F-110](../traceability/findings.md#f-110) (open)
- Open questions: [Q-42](../traceability/open-questions.md#q-42) (open), [Q-47](../traceability/open-questions.md#q-47) (open), [Q-48](../traceability/open-questions.md#q-48) (open), [Q-49](../traceability/open-questions.md#q-49) (open), [Q-50](../traceability/open-questions.md#q-50) (open), [Q-52](../traceability/open-questions.md#q-52) (open), [Q-56](../traceability/open-questions.md#q-56) (open), [Q-58](../traceability/open-questions.md#q-58) (open)
