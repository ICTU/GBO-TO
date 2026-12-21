# DvTP: the citizen gives consent

In DvTP, the consumer is a private service provider (dienstverlener). A
citizen at the consumer goes to the consent portal (toestemmingsportaal),
logs in, and gives consent for one or more data sets.
The result is a consent record in the consent register (toestemmingsregister) and a signed
consent proof. The proof goes back to the consumer. The consumer uses the
proof in [DvTP query](dvtp-query.md).

For the concepts, see [Consent](../concepts/consent.md) and
[Pseudonymization](../concepts/pseudonymization.md). For the components,
see [Level 2: consent chain](../building-blocks/components.md#level-2-consent-chain).
The main decisions are [ADR-0032](../decisions/0032-consent-proof.md) (the
consent proof) and
[ADR-0040](../decisions/0040-route-d-citizen-recognition.md) (route D,
proposed).

## Sequence

```mermaid
sequenceDiagram
    autonumber
    box rgb(221,235,247) Citizen
      actor B as Citizen browser
    end
    box rgb(241,239,232) Consumer
      participant DVF as Consumer frontend
    end
    box rgb(254,220,216) Consent facility
      participant PF as Portal frontend
      participant PB as Consent portal backend
      participant CR as Consent register
    end
    box rgb(241,239,232) External
      participant BSNK as BSNk
    end

    B->>DVF: Start a request, for example a mortgage
    DVF->>PF: Redirect with service, purpose, scope,<br/>client_oin, client_name, valid_until, return_url
    Note over PF: The return_url origin must be on the allowlist.<br/>A scope the portal cannot describe stops the request.
    B->>PF: Log in (DigiD through MijnOverheid)
    PF->>PB: Login result
    PB-->>PF: Portal session
    B->>PF: Choose data sets (one toggle per set) and give consent
    PF->>PB: POST /portal/consents<br/>dienstverlener_oin, scopes, validity_seconds, use_case
    PB->>PB: subject_ref = HMAC of the BSN (own versioned key)
    PB->>CR: GET /subjects/{subject_ref}/polymorphic
    alt First consent of this citizen
        CR-->>PB: 404 not found
        PB->>BSNK: Activate {BSN}
        BSNK-->>PB: PI and PP for the portal
        PB->>CR: PUT /subjects/{subject_ref}/polymorphic {PI, PP}
    else Later consent
        CR-->>PB: PI and PP
    end
    PB->>BSNK: BSN authorization list<br/>(copy kept up to a maximum age)
    BSNK-->>PB: OINs that can receive the BSN
    PB->>BSNK: Transform PP to VP<br/>every source, at most four per call
    BSNK-->>PB: VP per source
    PB->>BSNK: Transform PI to VI<br/>listed sources only
    BSNK-->>PB: VI per listed source
    PB->>CR: POST /consents<br/>encrypted_subject, subject_ref, dienstverlener_oin,<br/>scopes, use_case, validity_seconds
    Note over CR: Stores the record and its LDV record in one transaction.<br/>Signs the ES256 proof. Does not store VI or VP.
    CR-->>PB: 201 consent_id, consent_token
    PB-->>PF: consent_id, consent_token
    PF->>DVF: Redirect to return_url with status=ok and consent_id,<br/>consent_token in the URL fragment
    Note over DVF: Reads the fragment and removes it from the URL
```

## Data per hop

The tags in the last column are the data classes of
[What travels where](../concepts/consent.md#what-travels-where). Each hop
carries the following data:

| # | From → to | Endpoint | In | Out | Data and notes |
|---|---|---|---|---|---|
| 1 | Citizen → consumer frontend | (UI) | — | — | The consumer starts the request. No identity data travels at this hop |
| 2 | Consumer frontend → portal frontend | Redirect | `service`, `purpose`, `scope`, `client_oin`, `client_name`, `valid_until`, `return_url` | — | Low: OIN and scope. All values are unsigned and come from the URL. The portal checks only the return origin. [REQ-111](../requirements/consent.md#req-111) asks for the name, the purpose, and the return address from the registration. For more information, see [Q-60](../traceability/open-questions.md#q-60) |
| 3 | Citizen → portal frontend | (UI) | Login with DigiD through MijnOverheid | — | The identity comes from the MijnOverheid login ([REQ-24](../requirements/consent.md#req-24)) |
| 4 | Portal frontend → portal backend | Login result | — | — | The portal backend gets the **BSN** from the login. How the MijnOverheid login delivers it is open ([Q-50](../traceability/open-questions.md#q-50)) |
| 5 | Portal backend → portal frontend | — | — | Portal session | Later calls carry the session instead of a BSN |
| 6 | Citizen → portal frontend | (UI) | Data-set choice | — | One toggle per data set. The citizen cannot choose single fields ([REQ-10](../requirements/consent.md#req-10)). The portal shows only the requested sets |
| 7 | Portal frontend → portal backend | `POST /portal/consents` | Portal session, `dienstverlener_oin`, `scopes`, `validity_seconds`, `use_case` | — | The body holds no BSN. The backend takes the BSN from the session. `use_case` is the redirect `purpose`. The consumer sets the validity ([Q-13](../traceability/open-questions.md#q-13)) |
| 8 | Portal backend (internal) | — | BSN | `subject_ref` | The portal computes an HMAC of the BSN with its own secret, versioned key ([route D](../requirements/pseudonymization.md#route-d)). The portal does not call BSNk |
| 9 | Portal backend → register | `GET /subjects/{subject_ref}/polymorphic` | `subject_ref` | — | Medium: `subject_ref`. Only the portal asks for these values |
| 10 | Register → portal backend | — | — | 404 | The register has no values, because this is the first consent of this citizen |
| 11 | Portal backend → BSNk | Activate | BSN, requester OIN and key set version of the portal | — | The portal sends the **BSN** to BSNk, once per citizen. The BSNk interfaces are SOAP over mutual TLS ([BSNK-11](../requirements/pseudonymization.md#bsnk-11)) |
| 12 | BSNk → portal backend | — | — | PI and PP | Medium. Only the portal, as requester, can use them ([BSNK-03](../requirements/pseudonymization.md#bsnk-03)) |
| 13 | Portal backend → register | `PUT /subjects/{subject_ref}/polymorphic` | `subject_ref`, PI, PP | — | The register keeps PI and PP under the reference ([REQ-69](../requirements/pseudonymization.md#req-69)). The register gets no BSN and no per-party value |
| 14 | Register → portal backend | — | — | PI and PP | Later consent: the portal finds the values again and does not activate |
| 15 | Portal backend → BSNk | BSN authorization list | — | — | The portal reads the list only when its copy is older than a maximum age |
| 16 | BSNk → portal backend | — | — | OINs that can receive the BSN | The BSN authorization list ([BSNK-06](../requirements/pseudonymization.md#bsnk-06)). If the copy is too old and BSNk does not answer, the portal gives no consent |
| 17 | Portal backend → BSNk | Transform | PP, per source `EntityID` (OIN), `KeySetVersion`, `IdentifierType=Pseudonym` | — | The portal makes this call for every configured source. One call holds at most four parties. More sources give more calls ([BSNK-05](../requirements/pseudonymization.md#bsnk-05)) |
| 18 | BSNk → portal backend | — | — | VP per source | Only its own source can read a VP ([BSNK-08](../requirements/pseudonymization.md#bsnk-08)) |
| 19 | Portal backend → BSNk | Transform | PI, per listed source `EntityID`, `KeySetVersion`, `IdentifierType=Identity` | — | The portal makes this call only for sources on the list. If no source is on the list, this call does not occur. A party can occur only once per call, so each form takes its own call |
| 20 | BSNk → portal backend | — | — | VI per listed source | High at the recipient, and unreadable for others. This call and calls 17 and 18 work only while the citizen is logged in ([BSNK-04](../requirements/pseudonymization.md#bsnk-04)) |
| 21 | Portal backend → register | `POST /consents` | `encrypted_subject` (per OIN a `pseudonym` and, if listed, an `identity`, each with `key_set_version`), `subject_ref`, `dienstverlener_oin`, `scopes`, `use_case`, `validity_seconds` | — | The register never gets a BSN ([REQ-23](../requirements/consent.md#req-23)). Before this call, the portal writes its LDV record `dataverwerking.bsn-pseudonimisering` under `subject_ref` ([REQ-72](../requirements/logging-audit.md#req-72)) |
| 22 | Register → portal backend | — | — | `consent_id`, `consent_token` | The register signs the proof and stores the record with `dataverwerking.toestemming-verlenen` in one transaction. It does not store the per-party values ([REQ-80](../requirements/pseudonymization.md#req-80)). For the proof claims, see [The consent proof](../concepts/consent.md#the-consent-proof) |
| 23 | Portal backend → portal frontend | — | — | `consent_id`, `consent_token` | Medium-high: the proof. The payload holds no BSN |
| 24 | Portal frontend → consumer frontend | Redirect to `return_url` | `status=ok`, `consent_id` in the query, `consent_token` in the fragment | — | The fragment does not reach a server log. The consumer cannot read the citizen from the proof ([F-76](../traceability/findings.md#f-76)). The question of what the redirect gives back is partly answered ([Q-44](../traceability/open-questions.md#q-44)) |

## Error paths

The consent flow has no policy decision. Each failure stops the flow
before the register stores a consent. "No consent" means that the citizen
stays in the portal and the consumer gets no redirect. If a row states a
different result, the row applies. The consent flow has the following
error paths:

| Trigger | What the consumer sees |
|---|---|
| The `return_url` origin is not on the allowlist, or a required redirect parameter is missing | No redirect. The portal has no request context and cannot send the citizen back |
| A requested scope that the portal cannot describe | No redirect. The citizen sees an unknown request (shown as "Onbekend verzoek") and cannot consent ([REQ-119](../requirements/consent.md#req-119)) |
| The citizen cancels the login or refuses consent | A redirect with `status=denied` and no `consent_id`. The portal does not record the refusal ([Q-43](../traceability/open-questions.md#q-43)) |
| The portal session is missing or expired | No consent |
| No source configured | No consent. A consent that no source can read is not given |
| BSNk fails, or answers for another party, in another form, or without a value | No consent |
| The copy of the BSN authorization list is too old and BSNk does not answer | No consent |
| The portal cannot write its LDV record for the pseudonymization | No consent |
| The register gets no `encrypted_subject`, or a party without a pseudonym | No consent. The register accepts no plain BSN |
| The register cannot sign, store, or log the consent | No consent |

## Properties and open points

The consent flow has these properties and open points:

- **The BSN boundary.** The BSN occurs only in these places:
    - the login (hops 3 to 4),
    - the portal backend (hop 8),
    - BSNk, at the first consent (hop 11).

    The register and the consumer never see the BSN
    ([REQ-20](../requirements/pseudonymization.md#req-20),
    [REQ-23](../requirements/consent.md#req-23)).

- **One activation per citizen.** At every later consent, the portal finds
  PI and PP under its own reference. Then the portal only transforms.
  A new key gives every citizen a new reference. Migration to a new key
  is open ([Q-56](../traceability/open-questions.md#q-56)).
- **No consumer identifier in the proof.** The proof carries values that
  only the sources can read. The consumer does not recognize the citizen
  across consents ([F-76](../traceability/findings.md#f-76)). A VP for the
  consumer is open ([Q-01](../traceability/open-questions.md#q-01)). Until a
  decision, the consumer gets none.
- **The proof freezes at consent.** BSNk makes the values only while the
  citizen is present. As a result, the parties, the key versions, and the
  proof form are fixed for the whole validity
  ([F-78](../traceability/findings.md#f-78),
  [The proof freezes at consent](../concepts/consent.md#the-proof-freezes-at-consent)).
  The portal configuration names the sources. Which catalogue supplies
  them is open ([REQ-82](../requirements/pseudonymization.md#req-82)).
- **BSNk recognition is open.** Only a recognized party can activate and
  transform ([BSNK-01](../requirements/pseudonymization.md#bsnk-01)).
  It is open whether the consent facility (toestemmingsvoorziening) can be a recognized party. It is
  also open whether the register and the portal backend are one BSNk
  participant
  ([F-75](../traceability/findings.md#f-75),
  [Q-26](../traceability/open-questions.md#q-26),
  [Q-49](../traceability/open-questions.md#q-49)).
- **The initiation is not provable.** The consumer name, the purpose, and
  the return address come unsigned from the redirect URL
  ([REQ-37](../requirements/consent.md#req-37),
  [REQ-111](../requirements/consent.md#req-111)). The record holds
  the purpose as `use_case`. The proof does not hold the purpose
  ([REQ-12](../requirements/consent.md#req-12),
  [Q-69](../traceability/open-questions.md#q-69)).
- **Three portal duties are open.** The design does not cover these
  portal duties:
    - a step in which the citizen states that they saw the information
      ([REQ-107](../requirements/consent.md#req-107)),
    - a plain-language summary to the norm of
      [REQ-117](../requirements/consent.md#req-117),
    - a separate confirmation of the choice to the citizen
      ([REQ-122](../requirements/consent.md#req-122)).

    It is open whether the portal must prove what the citizen saw
    ([Q-51](../traceability/open-questions.md#q-51)).

## Traceability

- Requirements: [REQ-10](../requirements/consent.md#req-10), [REQ-12](../requirements/consent.md#req-12), [REQ-20](../requirements/pseudonymization.md#req-20), [REQ-23](../requirements/consent.md#req-23), [REQ-24](../requirements/consent.md#req-24), [REQ-37](../requirements/consent.md#req-37), [REQ-69](../requirements/pseudonymization.md#req-69), [REQ-72](../requirements/logging-audit.md#req-72), [REQ-80](../requirements/pseudonymization.md#req-80), [REQ-82](../requirements/pseudonymization.md#req-82), [REQ-107](../requirements/consent.md#req-107), [REQ-111](../requirements/consent.md#req-111), [REQ-117](../requirements/consent.md#req-117), [REQ-119](../requirements/consent.md#req-119), [REQ-122](../requirements/consent.md#req-122), [BSNK-01](../requirements/pseudonymization.md#bsnk-01), [BSNK-03](../requirements/pseudonymization.md#bsnk-03), [BSNK-04](../requirements/pseudonymization.md#bsnk-04), [BSNK-05](../requirements/pseudonymization.md#bsnk-05), [BSNK-06](../requirements/pseudonymization.md#bsnk-06), [BSNK-08](../requirements/pseudonymization.md#bsnk-08), [BSNK-11](../requirements/pseudonymization.md#bsnk-11)
- Findings: [F-75](../traceability/findings.md#f-75) (open), [F-76](../traceability/findings.md#f-76) (open), [F-78](../traceability/findings.md#f-78) (open), [F-110](../traceability/findings.md#f-110) (open)
- Open questions: [Q-01](../traceability/open-questions.md#q-01) (partly answered), [Q-13](../traceability/open-questions.md#q-13) (open), [Q-26](../traceability/open-questions.md#q-26) (open), [Q-43](../traceability/open-questions.md#q-43) (partly answered), [Q-44](../traceability/open-questions.md#q-44) (partly answered), [Q-49](../traceability/open-questions.md#q-49) (open), [Q-50](../traceability/open-questions.md#q-50) (open), [Q-51](../traceability/open-questions.md#q-51) (open), [Q-56](../traceability/open-questions.md#q-56) (open), [Q-60](../traceability/open-questions.md#q-60) (open), [Q-69](../traceability/open-questions.md#q-69) (open)
