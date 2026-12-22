# DvTP: the citizen gives consent

In DvTP, the consumer is a private service provider (dienstverlener). A
citizen at the consumer goes to the consent portal (toestemmingsportaal),
logs in, and gives consent for one or more data sets. The consumer pushes
its request over FSC first, and gets the proof back over FSC for a code.
The result is a consent record in the consent register (toestemmingsregister) and a signed
consent proof. The proof goes back to the consumer. The consumer uses the
proof in [DvTP query](dvtp-query.md).

For the concepts, see [Consent](../concepts/consent.md) and
[Pseudonymization](../concepts/pseudonymization.md). For the components,
see [Level 2: consent chain](../building-blocks/components.md#level-2-consent-chain).
The main decisions are [ADR-0032](../decisions/0032-consent-proof.md) (the
consent proof),
[ADR-0040](../decisions/0040-route-d-citizen-recognition.md) (route D,
proposed), and [ADR-0045](../decisions/0045-pushed-consent-request.md)
(the pushed request and the code exchange).

## Sequence

```mermaid
sequenceDiagram
    autonumber
    box rgb(221,235,247) Citizen
      actor B as Citizen browser
    end
    box rgb(241,239,232) Consumer
      participant DVF as Consumer frontend
      participant DVB as Consumer backend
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
    DVF->>DVB: POST /api/consent/start {service, scopes, valid_until}
    DVB->>PB: POST /par over FSC<br/>authorization_details, redirect_uri, state, code_challenge
    Note over PB: Checks the request against the registration.<br/>Keeps it under a request_uri.
    PB-->>DVB: 201 request_uri, expires_in
    DVB-->>DVF: redirect_to
    DVF->>PF: Redirect to the start page with client_id and request_uri
    B->>PF: Log in (DigiD through MijnOverheid)
    PF->>PB: Login result
    PB-->>PF: Portal session
    PF->>PB: GET /portal/requests/{request_uri}?client_id
    PB-->>PF: Name, service, purpose, data sets, valid_until
    B->>PF: Choose data sets (one toggle per set) and give consent
    PF->>PB: POST /portal/requests/{request_uri}/decision<br/>{decision, scopes}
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
    PB-->>PF: outcome, redirect_to (return URL with code, state and iss)
    PF->>DVF: Redirect to the return URL with code, state and iss
    DVF->>DVB: POST /api/consent/complete {code, state, iss}
    DVB->>PB: POST /token over FSC<br/>client_id, code, redirect_uri, code_verifier
    PB-->>DVB: access_token (the proof), token_type,<br/>authorization_details, consent_id
    Note over DVB: Keeps the proof in its server-side session.
```

## Data per hop

The tags in the last column are the data classes of
[What travels where](../concepts/consent.md#what-travels-where). Each hop
carries the following data:

| # | From → to | Endpoint | In | Out | Data and notes |
|---|---|---|---|---|---|
| 1 | Citizen → consumer frontend | (UI) | — | — | The consumer starts the request. No identity data travels at this hop |
| 2 | Consumer frontend → consumer backend | `POST /api/consent/start` | `service`, `scopes`, `valid_until` | — | Low. The consumer backend makes `state` and a PKCE verifier and keeps them in a server-side session |
| 3 | Consumer backend → portal backend | `POST /par`, over FSC | `response_type=code`, `client_id`, `authorization_details` (service, optionally `datatypes` and `valid_until`), `redirect_uri`, `state`, `code_challenge` (S256) | — | Low: OIN and scope. The FSC peer identity proves the consumer. The backend checks the request against the registration before anything else ([REQ-111](../requirements/consent.md#req-111)) |
| 4 | Portal backend → consumer backend | — | — | `request_uri`, `expires_in` | The reference is valid for less than 600 seconds and must outlive the login ([REQ-126](../requirements/consent.md#req-126)) |
| 5 | Consumer backend → consumer frontend | — | — | `redirect_to` | The address of the start page with `client_id` and `request_uri` |
| 6 | Consumer frontend → portal frontend | Redirect to `/toestemming/start` | `client_id`, `request_uri` | — | Low. Nothing else in the URL is read |
| 7 | Citizen → portal frontend | (UI) | Login with DigiD through MijnOverheid | — | The identity comes from the MijnOverheid login ([REQ-24](../requirements/consent.md#req-24)) |
| 8 | Portal frontend → portal backend | Login result | — | — | The portal backend gets the **BSN** from the login. How the MijnOverheid login delivers it is open ([Q-50](../traceability/open-questions.md#q-50)) |
| 9 | Portal backend → portal frontend | — | — | Portal session | Later calls carry the session instead of a BSN |
| 10 | Portal frontend → portal backend | `GET /portal/requests/{request_uri}?client_id=…` | Portal session, `request_uri`, `client_id` | — | The first citizen who resolves the reference is bound to it ([REQ-126](../requirements/consent.md#req-126)) |
| 11 | Portal backend → portal frontend | — | — | Name, service, purpose, data sets, `valid_until` | Name and purpose come from the registration. The return address and `state` stay at the backend |
| 12 | Citizen → portal frontend | (UI) | Data-set choice | — | One toggle per data set. The citizen cannot choose single fields ([REQ-10](../requirements/consent.md#req-10)). The portal shows only the requested sets |
| 13 | Portal frontend → portal backend | `POST /portal/requests/{request_uri}/decision` | Portal session, `decision`, `scopes` | — | The body holds no BSN. The backend takes the BSN from the session. One decision spends the reference. `use_case` is the purpose from the registration. The consumer sets the validity ([Q-13](../traceability/open-questions.md#q-13)) |
| 14 | Portal backend (internal) | — | BSN | `subject_ref` | The portal computes an HMAC of the BSN with its own secret, versioned key ([route D](../requirements/pseudonymization.md#route-d)). The portal does not call BSNk |
| 15 | Portal backend → register | `GET /subjects/{subject_ref}/polymorphic` | `subject_ref` | — | Medium: `subject_ref`. Only the portal asks for these values |
| 16 | Register → portal backend | — | — | 404 | The register has no values, because this is the first consent of this citizen |
| 17 | Portal backend → BSNk | Activate | BSN, requester OIN and key set version of the portal | — | The portal sends the **BSN** to BSNk, once per citizen. The BSNk interfaces are SOAP over mutual TLS ([BSNK-11](../requirements/pseudonymization.md#bsnk-11)) |
| 18 | BSNk → portal backend | — | — | PI and PP | Medium. Only the portal, as requester, can use them ([BSNK-03](../requirements/pseudonymization.md#bsnk-03)) |
| 19 | Portal backend → register | `PUT /subjects/{subject_ref}/polymorphic` | `subject_ref`, PI, PP | — | The register keeps PI and PP under the reference ([REQ-69](../requirements/pseudonymization.md#req-69)). The register gets no BSN and no per-party value |
| 20 | Register → portal backend | — | — | PI and PP | Later consent: the portal finds the values again and does not activate |
| 21 | Portal backend → BSNk | BSN authorization list | — | — | The portal reads the list only when its copy is older than a maximum age |
| 22 | BSNk → portal backend | — | — | OINs that can receive the BSN | The BSN authorization list ([BSNK-06](../requirements/pseudonymization.md#bsnk-06)). If the copy is too old and BSNk does not answer, the portal gives no consent |
| 23 | Portal backend → BSNk | Transform | PP, per source `EntityID` (OIN), `KeySetVersion`, `IdentifierType=Pseudonym` | — | The portal makes this call for every configured source. One call holds at most four parties. More sources give more calls ([BSNK-05](../requirements/pseudonymization.md#bsnk-05)) |
| 24 | BSNk → portal backend | — | — | VP per source | Only its own source can read a VP ([BSNK-08](../requirements/pseudonymization.md#bsnk-08)) |
| 25 | Portal backend → BSNk | Transform | PI, per listed source `EntityID`, `KeySetVersion`, `IdentifierType=Identity` | — | The portal makes this call only for sources on the list. If no source is on the list, this call does not occur. A party can occur only once per call, so each form takes its own call |
| 26 | BSNk → portal backend | — | — | VI per listed source | High at the recipient, and unreadable for others. This call and calls 23 and 24 work only while the citizen is logged in ([BSNK-04](../requirements/pseudonymization.md#bsnk-04)) |
| 27 | Portal backend → register | `POST /consents` | `encrypted_subject` (per OIN a `pseudonym` and, if listed, an `identity`, each with `key_set_version`), `subject_ref`, `dienstverlener_oin`, `scopes`, `use_case`, `validity_seconds` | — | The register never gets a BSN ([REQ-23](../requirements/consent.md#req-23)). Before this call, the portal writes its LDV record `dataverwerking.bsn-pseudonimisering` under `subject_ref` ([REQ-72](../requirements/logging-audit.md#req-72)) |
| 28 | Register → portal backend | — | — | `consent_id`, `consent_token` | The register signs the proof and stores the record with `dataverwerking.toestemming-verlenen` in one transaction. It does not store the per-party values ([REQ-80](../requirements/pseudonymization.md#req-80)). For the proof claims, see [The consent proof](../concepts/consent.md#the-consent-proof) |
| 29 | Portal backend → portal frontend | — | — | `outcome`, `redirect_to` | The return URL with a one-time `code`, `state`, and `iss`. The code is valid for at most 60 seconds. The answer holds no proof ([REQ-127](../requirements/consent.md#req-127)) |
| 30 | Portal frontend → consumer frontend | Redirect to the return URL | `code`, `state`, `iss` | — | Low. The consumer frontend removes the code from the address bar and sends no referrer ([AV-16](../requirements/admission.md#av-16)) |
| 31 | Consumer frontend → consumer backend | `POST /api/consent/complete` | `code`, `state`, `iss` | — | The consumer backend checks `state` against its session, and `iss` against the issuer of the consent facility |
| 32 | Consumer backend → portal backend | `POST /token`, over FSC | `grant_type=authorization_code`, `client_id`, `code`, `redirect_uri`, `code_verifier` | — | The code works once, for a short time, only for the consumer that pushed the request ([REQ-127](../requirements/consent.md#req-127)) |
| 33 | Portal backend → consumer backend | — | — | `access_token` (the consent proof), `token_type`, `authorization_details` (what the citizen granted), `consent_id` | Medium-high: the proof. It stays in the server-side session of the consumer. The consumer cannot read the citizen from the proof ([F-76](../traceability/findings.md#f-76)) |

## Error paths

The consent flow has no policy decision. Each failure stops the flow
before the register stores a consent. A refused pushed request never
reaches the citizen. A refused reference shows the citizen an error page,
without a return. A failure after the decision returns the citizen with
`error=server_error`. The consent flow has the following error paths:

| Trigger | What the consumer sees |
|---|---|
| The pushed request is incomplete or does not match the registration. Or it comes from an inactive consumer, or has an unregistered return address. Or it names a data set that is unknown or not registered for the service | The consumer backend gets an OAuth error with the reason: `INITIATION_INCOMPLETE`, `PARTY_NOT_ACTIVE`, `INITIATION_MISMATCH`, `UNKNOWN_SCOPE`, `SCOPE_NOT_REGISTERED`, or `RETURN_URL_NOT_REGISTERED`. An unknown type or field in `authorization_details` gives `invalid_authorization_details`. The citizen is not sent to the portal |
| The admission register cannot be read | The consumer backend gets `503 temporarily_unavailable` (`ADMISSION_REGISTER_UNAVAILABLE`) |
| The reference is unknown, expired, spent, used with another `client_id`, or bound to another citizen | The citizen sees an error page, without a return: `REQUEST_URI_UNKNOWN`, `REQUEST_URI_EXPIRED`, `REQUEST_URI_SPENT`, `CLIENT_ID_MISMATCH`, or `REQUEST_URI_OTHER_CITIZEN` |
| The citizen refuses consent | A return with `error=access_denied`, `state`, and `iss`. The portal does not record the refusal ([Q-43](../traceability/open-questions.md#q-43)) |
| The code is used twice, has expired, comes from another consumer, or the verifier does not match | The consumer backend gets `invalid_grant` and no proof |
| The portal session is missing or expired | No consent |
| No source configured | No consent. The citizen returns with `error=server_error` |
| BSNk fails, or answers for another party, in another form, or without a value | No consent. The citizen returns with `error=server_error` |
| The copy of the BSN authorization list is too old and BSNk does not answer | No consent. The citizen returns with `error=server_error` |
| The portal cannot write its LDV record for the pseudonymization | No consent. The citizen returns with `error=server_error` |
| The register gets no `encrypted_subject`, or a party without a pseudonym | No consent. The register accepts no plain BSN |
| The register cannot sign, store, or log the consent | No consent |

## Properties and open points

The consent flow has these properties and open points:

- One proof covers all sources of the consent.
  [ADR-0047](../decisions/0047-consent-proof-lifetime.md) proposes a
  separate proof for each source, with a set lifetime and a refresh.
- **The BSN boundary.** The BSN occurs only in these places:
    - the login (hops 7 to 8),
    - the portal backend (hop 14),
    - BSNk, at the first consent (hop 17).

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
- **The initiation is provable, and the proof stays off the browser.** The
  consumer pushes its request over FSC. The name, the purpose and the
  return address come from the registration
  ([REQ-111](../requirements/consent.md#req-111),
  [ADR-0045](../decisions/0045-pushed-consent-request.md)). The consumer
  gets the proof over FSC for a one-time code. The consent is recorded at
  the decision, before the consumer holds the proof. The record holds
  the purpose as `use_case`. The proof does not hold the purpose
  ([REQ-12](../requirements/consent.md#req-12),
  [Q-69](../traceability/open-questions.md#q-69)).
- **Two portal duties are open.** The design does not cover these
  portal duties:
    - a step in which the citizen states that they saw the information
      ([REQ-107](../requirements/consent.md#req-107)),
    - a plain-language summary to the norm of
      [REQ-117](../requirements/consent.md#req-117).

    The portal shows a short confirmation before the return
    ([REQ-122](../requirements/consent.md#req-122)).

    It is open whether the portal must prove what the citizen saw
    ([Q-51](../traceability/open-questions.md#q-51)).

## Traceability

- Requirements: [REQ-10](../requirements/consent.md#req-10), [REQ-12](../requirements/consent.md#req-12), [REQ-20](../requirements/pseudonymization.md#req-20), [REQ-23](../requirements/consent.md#req-23), [REQ-24](../requirements/consent.md#req-24), [REQ-37](../requirements/consent.md#req-37), [REQ-69](../requirements/pseudonymization.md#req-69), [REQ-72](../requirements/logging-audit.md#req-72), [REQ-80](../requirements/pseudonymization.md#req-80), [REQ-82](../requirements/pseudonymization.md#req-82), [REQ-107](../requirements/consent.md#req-107), [REQ-111](../requirements/consent.md#req-111), [REQ-117](../requirements/consent.md#req-117), [REQ-119](../requirements/consent.md#req-119), [REQ-122](../requirements/consent.md#req-122), [REQ-126](../requirements/consent.md#req-126), [REQ-127](../requirements/consent.md#req-127), [AV-16](../requirements/admission.md#av-16), [BSNK-01](../requirements/pseudonymization.md#bsnk-01), [BSNK-03](../requirements/pseudonymization.md#bsnk-03), [BSNK-04](../requirements/pseudonymization.md#bsnk-04), [BSNK-05](../requirements/pseudonymization.md#bsnk-05), [BSNK-06](../requirements/pseudonymization.md#bsnk-06), [BSNK-08](../requirements/pseudonymization.md#bsnk-08), [BSNK-11](../requirements/pseudonymization.md#bsnk-11)
- Findings: [F-75](../traceability/findings.md#f-75) (open), [F-76](../traceability/findings.md#f-76) (open), [F-78](../traceability/findings.md#f-78) (open), [F-110](../traceability/findings.md#f-110) (open)
- Open questions: [Q-01](../traceability/open-questions.md#q-01) (partly answered), [Q-13](../traceability/open-questions.md#q-13) (open), [Q-26](../traceability/open-questions.md#q-26) (open), [Q-43](../traceability/open-questions.md#q-43) (partly answered), [Q-44](../traceability/answered-questions.md#q-44) (answered), [Q-49](../traceability/open-questions.md#q-49) (open), [Q-50](../traceability/open-questions.md#q-50) (open), [Q-51](../traceability/open-questions.md#q-51) (open), [Q-56](../traceability/open-questions.md#q-56) (open), [Q-60](../traceability/answered-questions.md#q-60) (answered), [Q-69](../traceability/open-questions.md#q-69) (open)
