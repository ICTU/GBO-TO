# ASI verification: a QTSP verifies or retrieves an attribute

A qualified trust service provider (QTSP) asks the Authentic Source
Interface Provider (ASIP) to verify or retrieve attributes of a citizen at
the authentic source. This exchange follows eIDAS Article 45e and ETSI TS
119 478, clause 6.1 ([ADR-0037](../decisions/0037-asi-oauth-front-door.md),
[GO: ASI provider](https://ictu.github.io/GBO-GO/main/#verificatie-en-retrievedienst-voor-qtsps-asi-provider)).
The citizen approves each request by logging in at the authorization
server of the ASIP.

The ASI route has three runs:

1. [Discovery and registration](#discovery-and-registration)
2. [Authorization and login](#authorization-and-login)
3. [Verify through the chain](#verify-through-the-chain)

For the concepts, see these pages:

- The components and the trust boundary:
  [Level 2: ASI chain](../building-blocks/components.md#level-2-asi-chain).
- The profile per ETSI clause: [ASI requirements](../requirements/asi.md#asi-profile).
- The trust roles: [ASI trust roles](../concepts/identity-trust.md#asi-trust-roles).
- The source description: [The `asi` capability](../concepts/source-onboarding.md#the-asi-capability-schema-11).

The examples use one data service, `brp`, for the authentic source `rvig`
(BRP). Its base URL is `/brp/authsrc-api`
([ADR-0038](../decisions/0038-asi-data-service-per-source.md)).

## Discovery and registration

A QTSP finds the data service for an attribute without addresses in its
configuration ([REQ-99](../requirements/asi.md#req-99),
[REQ-100](../requirements/asi.md#req-100)). The QTSP registers once per
authorization server ([REQ-88](../requirements/asi.md#req-88)).

```mermaid
sequenceDiagram
    autonumber
    box rgb(241,239,232) External roles
      participant Q as QTSP
      participant DIP as Discover Interface
    end
    box rgb(255,237,213) ASI provider
      participant ASIP as ASIP
      participant AS as Authorization server
    end
    box rgb(237,233,254) Register
      participant REG as Register of relying parties
    end

    Q->>DIP: GET /retrieve, queryType dataServices,<br/>attributeIdentifier, conformsTo
    DIP->>ASIP: GET /brp/dataservices
    ASIP-->>DIP: dataService records of the active description
    DIP-->>Q: Records: endpointURI, endpointDescription,<br/>provider, country
    Q->>Q: One data service for all attributes?
    Q->>ASIP: GET /brp/openapi.json
    ASIP-->>Q: Contract: servers, x-oauth-authorization-server
    Q->>AS: GET /.well-known/oauth-authorization-server
    AS-->>Q: Metadata: issuer, endpoints, jwks_uri
    Q->>Q: Metadata URL belongs to the issuer?
    Q->>AS: POST /register: redirect_uris, scope,<br/>software_statement with x5c and registryURI
    AS->>AS: Chain to a trust anchor, certificate valid,<br/>organizationIdentifier, iss, iat, exp
    AS->>REG: Look up registryURI
    REG-->>AS: Identifiers, entitlements, legal name
    AS-->>Q: 201: client_id, jwks with the certificate key
    Note over AS,REG: Every hour, for each registered client
    AS->>REG: Look up registryURI again
    AS->>AS: No QEAA_Provider: deactivate.<br/>Register unreachable: open (Q-34).
```

Each hop of discovery and registration carries the following data:

| # | From → To | Data | Notes |
|---|---|---|---|
| 1 to 4 | QTSP → Discover Interface → ASIP | In: an attribute identifier. Out: one record per attribute and data service | No personal data travels. How the data services get into the Discover Interface is open ([Q-31](../traceability/open-questions.md#q-31), [Q-67](../traceability/open-questions.md#q-67)). The ASIP lists the attributes of the active source description. If no description is active, the ASIP answers 503. |
| 5 | QTSP (internal) | The records | A token is for one data service. If no data service provides all attributes, the QTSP stops before the authorization server ([F-89](../traceability/findings.md#f-89)). |
| 6 to 7 | QTSP → ASIP | The contract (ETSI Annex B OpenAPI) | `servers` must equal the `endpointURI`. `x-oauth-authorization-server` is a GBO extension: ETSI requires the reference but gives no field ([F-91](../traceability/findings.md#f-91), [Q-39](../traceability/open-questions.md#q-39), [E1](../traceability/standards-feedback.md#e1)). |
| 8 to 10 | QTSP → authorization server | RFC 8414 metadata | The QTSP checks that the metadata URL is the RFC 8414 location for the issuer. |
| 11 to 12 | QTSP → authorization server | RFC 7591 request with a software statement, sealed with the QTSP certificate (`x5c`, `registryURI`) | No personal data travels. The certificate must chain to a trust anchor and carry an `organizationIdentifier`. Access certificates per ETSI TS 119 411-8 are open ([F-85](../traceability/findings.md#f-85)). |
| 13 to 15 | Authorization server ↔ register | `registryURI`. Out: identifiers, entitlements, legal name | The entry must carry `QEAA_Provider` and the `organizationIdentifier` of the certificate. It is open which identifier links the two ([Q-35](../traceability/open-questions.md#q-35)). The client key is the certificate key. |
| 16 to 17 | Authorization server ↔ register | The same lookup | The re-check runs every hour ([REQ-89](../requirements/asi.md#req-89)). Whether a client stays active while the register is unreachable is open ([Q-34](../traceability/open-questions.md#q-34)). Tokens already issued stay valid ([Q-41](../traceability/open-questions.md#q-41)). |

## Authorization and login

The citizen starts at the QTSP and logs in there first. The QTSP then
sends the browser to the authorization server. One request page shows who
asks what at which source ([REQ-91](../requirements/asi.md#req-91)). The
citizen approves by logging in, or refuses
([REQ-90](../requirements/asi.md#req-90)). The diagram shows three
alternatives: the cross-device wallet login, DigiD, and a refusal.

```mermaid
sequenceDiagram
    autonumber
    box rgb(221,235,247) Citizen
      actor C as Citizen<br/>(browser)
    end
    box rgb(241,239,232) QTSP
      participant Q as QTSP
    end
    box rgb(255,237,213) ASI provider
      participant AS as Authorization server
      participant V as Wallet verifier<br/>(nl-wallet)
    end
    box rgb(241,239,232) Wallet
      participant W as NL Wallet<br/>(phone)
    end

    C->>Q: Log in at the QTSP (own means, no BSN)
    C->>Q: POST /start: product and values
    Q-->>C: 302 to /authorize: code, PKCE S256, state,<br/>scope, resource, authorization_details
    C->>AS: GET /authorize
    AS-->>C: Request page and transaction cookie
    C->>AS: POST /authorize/decision
    alt NL Wallet, cross-device
        AS->>V: POST /disclosure/sessions: asi-login,<br/>PID with five claims
        V-->>AS: session_token, kept with the transaction
        AS-->>C: Wallet page with QR code, refreshes itself
        W->>V: Fetch the request, signed with the<br/>reader certificate of asi-login
        W->>V: Presentation: PID as SD-JWT VC
        V->>V: Issuer signature, trusted issuer,<br/>wallet binding
        C->>AS: GET /authorize/wallet: status DONE
        AS->>V: GET disclosed attributes, API key
        V-->>AS: bsn, family_name, given_name,<br/>birthdate, nationalities
    else DigiD
        AS-->>C: DigiD login
        C->>AS: DigiD result: BSN
    else Refuse
        AS-->>C: 302 to redirect_uri: error access_denied
    end
    AS-->>C: 302 to redirect_uri: code and state
    C->>Q: GET /callback: code, state
    Q->>AS: POST /token: code, code_verifier,<br/>client_assertion, DPoP proof
    AS-->>Q: Access token, at+jwt, 10 min
```

Each hop of authorization and login carries the following data:

| # | From → To | Data | Notes |
|---|---|---|---|
| 1 | Citizen → QTSP | **name, birth date, nationalities** (no BSN) | The QTSP logs the citizen in with its own means. That login is outside GBO. |
| 2 to 3 | Citizen → QTSP → browser | The product and the values to check (**address**) | The redirect carries PKCE S256, `state`, the operation as `scope`, `resource` = the `endpointURI`, and `authorization_details` with the attribute identifiers ([REQ-103](../requirements/asi.md#req-103), [ADR-0042](../decisions/0042-asi-attribute-token-binding.md)). The values stay at the QTSP. |
| 4 to 5 | Browser → authorization server | The authorization request. Out: the request page | If `resource` does not name exactly one data service, the answer is `invalid_target` ([REQ-95](../requirements/asi.md#req-95)). The page names the QTSP by its legal name from the register, the operation, the source, and the attributes. The transaction lives 5 minutes and is used once. A cookie binds the transaction to the browser. |
| 6 | Browser → authorization server | The choice: `wallet`, `digid`, or `deny` | The choice of a means starts the approval. The code comes only after a successful login. |
| 7 to 9 | Authorization server → verifier → browser | DCQL: `urn:eudi:pid:nl:1` with `bsn`, `family_name`, `given_name`, `birthdate`, `nationalities` | The authorization server keeps the session with the transaction and never takes one from the browser. |
| 10 to 12 | Wallet ↔ verifier | **PID** with the **BSN** | The reader certificate names the authorization server. It does not name the QTSP. Any phone can scan the QR code ([F-93](../traceability/findings.md#f-93)). The verifier verifies the issuer signature, the trusted issuer, and the wallet binding. The trusted issuers come from a fixed list. They do not come from a trusted list ([REQ-102](../requirements/asi.md#req-102), [Q-36](../traceability/open-questions.md#q-36)). |
| 13 to 15 | Authorization server ↔ verifier | **BSN**, names, birth date, nationalities | Only a PID of the right type with a BSN identifies the citizen. The NL PID has no place of birth ([F-94](../traceability/findings.md#f-94)). |
| 16 to 17 | Browser → DigiD | **BSN** | DigiD gives only the BSN ([F-88](../traceability/findings.md#f-88)). |
| 18 | Authorization server → browser | `error=access_denied` | No login takes place, and the source gets no request. |
| 19 to 20 | Browser → QTSP | `code`, `state` | The code is single use and valid for 60 s. Before the QTSP asks for a token, it checks its session and `state`. |
| 21 | QTSP → authorization server | `POST /token`: code, `code_verifier`, `private_key_jwt` client assertion, DPoP proof | From each pair of mechanisms that ETSI offers, the [profile](../requirements/asi.md#asi-profile) uses one: `private_key_jwt` and DPoP. mTLS and PAR are open ([F-84](../traceability/findings.md#f-84), [Q-66](../traceability/open-questions.md#q-66)). |
| 22 | Authorization server → QTSP | RFC 9068 access token, ES256: `aud` = data service, `scope`, `authorization_details`, `cnf.jkt`, opaque `sub`, **BSN** claim, `acr`/`amr`, **PID claims** (wallet only) | The QTSP can read the BSN in the token ([F-86](../traceability/findings.md#f-86), [E7](../traceability/standards-feedback.md#e7)). The token carries the means used ([REQ-86](../requirements/asi.md#req-86)). |

### Same-device wallet login

If the browser and the wallet are on one phone, a button opens the
wallet. The wallet returns the browser with a nonce. This flow needs an
HTTPS issuer, because nl-wallet accepts only an HTTPS return URL.

```mermaid
sequenceDiagram
    autonumber
    box rgb(221,235,247) Citizen
      actor C as Citizen<br/>(browser on the phone)
    end
    box rgb(255,237,213) ASI provider
      participant AS as Authorization server
      participant V as Wallet verifier
    end
    box rgb(241,239,232) Wallet
      participant W as NL Wallet<br/>(same phone)
    end

    C->>AS: POST /authorize/decision: wallet
    AS->>V: POST /disclosure/sessions with a return<br/>template to /authorize/wallet/return
    V-->>AS: session_token, kept with the transaction
    AS-->>C: Button Open NL Wallet and QR code
    C->>W: Universal link opens the wallet
    W->>V: Fetch the request, presentation
    W-->>C: Back to the website: return URL with nonce
    C->>AS: GET /authorize/wallet/return:<br/>transaction, session_token, nonce
    AS->>AS: Session of this transaction<br/>in this browser?
    AS->>V: GET disclosed attributes with the nonce
    V-->>AS: PID, only for the right nonce
    AS-->>C: 302 to redirect_uri: code and state
```

These hops carry the data that is specific to the same-device login:

| # | From → To | Data | Notes |
|---|---|---|---|
| 2 | Authorization server → verifier | The return template | The verifier returns only after a same-device session (`session_type_return_url = "same_device"`, only for `asi-login`). |
| 7 to 9 | Wallet → browser → authorization server | `transaction`, `session_token`, `nonce` | The authorization server refuses another browser or another session before it calls the verifier. The browser also comes back after a refusal in the wallet. |
| 10 to 11 | Authorization server ↔ verifier | `nonce`. Out: **PID** with the **BSN** | The nonce binds the disclosure to the browser that the wallet returned. Another phone cannot finish this session ([F-93](../traceability/findings.md#f-93)). |

## Verify through the chain

The QTSP calls the ASIP with the token. The ASIP verifies the token, takes
the BSN from it, and calls the source once, through its own FSC Outway.
The generic GBO chain starts behind the ASIP
([F-87](../traceability/findings.md#f-87)).

```mermaid
sequenceDiagram
    autonumber
    box rgb(241,239,232) QTSP
      participant Q as QTSP
    end
    box rgb(255,237,213) ASI provider
      participant ASIP as ASIP<br/>(data service brp)
      participant AS as Authorization server
    end
    box rgb(220,252,231) GBO Basis
      participant OW as Outway<br/>(ASIP)
      participant IW as BRP Inway<br/>(PEP)
      participant PDP as OpenFTV PDP<br/>(ASI0001)
      participant GW as Source gateway
    end
    box rgb(221,235,247) Source
      participant SRC as BRP
    end

    Q->>ASIP: POST /brp/authsrc-api/verify: DPoP token,<br/>DPoP proof, traceparent, attributes
    ASIP->>AS: Metadata and JWKS, once, cached
    AS-->>ASIP: Signing keys
    ASIP->>ASIP: Token, proof and scope.<br/>BSN from the token.
    ASIP->>ASIP: Contract schema, approved attributes,<br/>mandate, attributes described
    ASIP->>ASIP: One query from the active<br/>description, only the needed fields
    ASIP->>OW: POST /brp/graphql: query, BSN as variable,<br/>Fsc-Transaction-Id, traceparent
    OW->>IW: mTLS, Fsc-Authorization, same body
    IW->>PDP: POST /authzen/v1/evaluation with the body
    PDP-->>IW: Allow per field, ADL record
    IW->>GW: Query
    GW->>SRC: Query unchanged, no consent token
    SRC-->>ASIP: Fields of the person, or no person
    ASIP->>ASIP: Build the attributes and compare
    ASIP-->>Q: 200: attributeVerificationResults,<br/>X-JWS-Signature
    Q->>Q: Seal valid? Else not accepted.
```

Each hop of the verification carries the following data:

| # | From → To | Data | Notes |
|---|---|---|---|
| 1 | QTSP → ASIP | `Authorization: DPoP <token>`, DPoP proof with `ath`, **attribute values** to check | The values are personal data that the QTSP already has. `insufficient_scope` and every other token error give 401, as ETSI lists. |
| 2 to 3 | ASIP → authorization server | `jwks_uri` from the metadata | If the `kid` is unknown, the ASIP fetches the keys again. If the keys are not available, the ASIP answers 503 ([REQ-87](../requirements/asi.md#req-87)). |
| 4 | ASIP (internal) | Token, proof. Out: the **BSN** | The ASIP first verifies the token: signature, issuer, `aud`, expiry, DPoP binding and replay, and scope. The BSN comes only from the token. No log line holds the BSN. |
| 5 | ASIP (internal) | The request | Schema against the contract: 400. Attributes outside `authorization_details`: 401. `mandate`: 501. An attribute the source does not describe: 404. |
| 6 | ASIP (internal) | The `asi` description from the active release | The ASIP reads the active release every 5 s with the reader role. It derives one query with only the fields of the requested attributes ([REQ-92](../requirements/asi.md#req-92), [ADR-0039](../decisions/0039-asi-source-described-attributes.md)). |
| 7 | ASIP → Outway | `POST /brp/graphql` (grant link `/brp`): `{query, variables: {bsn}}` with the **BSN**, `Fsc-Transaction-Id`, `traceparent` | One FSC transaction per request. The span names the source, the transaction ID and the attribute identifiers, never the BSN or a value ([REQ-55](../requirements/logging-audit.md#req-55)). |
| 8 | Outway → BRP Inway | FSC, mTLS, with the body and the **BSN** | The hop uses the contract of the ASIP for service `brp`. |
| 9 to 10 | BRP Inway ↔ PDP | AuthZEN: actor the ASIP peer, service `brp`, the query with the **BSN** | ASI0001 grants the ASIP peer the BRP fields behind the attributes, on `brp` only. It does not check the token or the QTSP ([REQ-97](../requirements/authorization.md#req-97)). The PDP never sees the QTSP or the citizen. The BSN is in the PDP input, so the ADL holds it. How to keep it out is open ([REQ-60](../requirements/logging-audit.md#req-60), [ADR-0043](../decisions/0043-identifiers-out-of-pdp-input.md)). |
| 11 to 12 | BRP Inway → gateway → BRP | The judged query | If the query has no consent token, the gateway passes it through. The BRP logs its own processing. LDV records by the ASIP are open ([REQ-72](../requirements/logging-audit.md#req-72)). |
| 13 | BRP → ASIP | **fields of the person**, or `null` | The answer goes back through the same FSC chain. |
| 14 | ASIP (internal) | Fields. Out: a result per attribute | `pointer`, `join`, `const`, and `each` build the attribute from the fields. The result is `Match`, `MatchWithVariation`, `NoMatch`, or `Unknown`. `Unknown` means only that the source holds no value ([REQ-84](../requirements/asi.md#req-84)). Fuzzy matching applies only to strings without a `format` ([REQ-113](../requirements/asi.md#req-113)). |
| 15 | ASIP → QTSP | results, `provider`, `authenticSource` (legal name from the description), header `X-JWS-Signature` | A verify response holds no source value ([REQ-85](../requirements/asi.md#req-85)). One authentic source per response ([REQ-94](../requirements/asi.md#req-94)). The seal is a detached JWS, ES256, with `x5c`, over the exact body. The ASIP does not seal errors ([REQ-83](../requirements/asi.md#req-83), [ADR-0041](../decisions/0041-asi-seal-format.md)). |
| 16 | QTSP (internal) | The seal | The chain must lead to a trust anchor of the QTSP. If it does not, the QTSP does not accept the result. |

The retrieve operation runs the same way at `POST /brp/authsrc-api/retrieve`
with scope `retrieve`. The request names attribute identifiers, without
values. The sealed 200 carries the values of every requested attribute. If
the source holds no value for one of them, the answer is 404. Retrieve
gives no partial result ([REQ-101](../requirements/asi.md#req-101)).

## Error paths

The ASI route has the following error paths:

| Trigger | Outcome |
|---|---|
| No data service provides all requested attributes | The QTSP stops before the authorization server. |
| No active source description | Records, verify, and retrieve answer 503. The contract stays published. |
| Software statement invalid: signature, chain, expiry, or no `organizationIdentifier` | `invalid_software_statement` |
| No `QEAA_Provider`, or the identifier is not in the register entry | `unapproved_software_statement` ([REQ-88](../requirements/asi.md#req-88)) |
| Register unreachable at registration | 503 `temporarily_unavailable` |
| Entitlement withdrawn in the register | The next re-check deactivates the client: `invalid_client`. Issued tokens stay valid for up to 10 min ([Q-41](../traceability/open-questions.md#q-41)). |
| Register unreachable at re-check | Open ([Q-34](../traceability/open-questions.md#q-34)) |
| Unknown client or `redirect_uri` | Error page, no redirect |
| `resource` missing or not exactly one data service | `invalid_target` ([REQ-95](../requirements/asi.md#req-95)) |
| The citizen refuses | `access_denied`, without login |
| Wallet declines or the session expires | Back to the request page. The transaction stays. |
| Verifier unreachable, also after DONE | 503 page. The transaction stays for DigiD. |
| Same-device return in another browser or for another session | Refused before the authorization server calls the verifier |
| Same-device return without the right nonce | Back to the request page with a message |
| Wrong `code_verifier`, or a code that is used twice, expired, or of another client | `invalid_grant` |
| Client assertion missing, wrong, or replayed | `invalid_client` |
| No valid DPoP proof at the token endpoint | `invalid_dpop_proof` |
| No token, an invalid token, or a DPoP proof that is missing, invalid, or replayed | 401 with `WWW-Authenticate: DPoP` |
| Scope does not cover the operation | 401 `insufficient_scope` |
| Attribute outside the approved `authorization_details` | 401 `insufficient_scope` ([REQ-103](../requirements/asi.md#req-103)) |
| Token for another data service | 401 ([REQ-95](../requirements/asi.md#req-95)) |
| Keys of the authorization server not available | 503 |
| Body not valid against the contract | 400, after the token check and before other checks |
| `mandate` present | 501 ([REQ-114](../requirements/asi.md#req-114)) |
| Attribute the source does not describe, also one of another data service | 404. The ASIP does not call the source. |
| Source holds no value, or the BSN is unknown to the source | `Unknown` ([REQ-84](../requirements/asi.md#req-84)) |
| Retrieve, and the source holds no value for one attribute | 404, no partial result ([REQ-101](../requirements/asi.md#req-101)) |
| Chain unreachable, or the Outway answers 5xx | 503, never `Unknown` ([REQ-93](../requirements/asi.md#req-93)) |
| PDP deny (the Inway answers 401), GraphQL errors, or an answer of another shape | 500, never `Unknown` |
| PDP: the caller is not the ASIP peer | `ACTOR_NOT_ALLOWED` |
| PDP: a consent token, or no BSN in the root argument | `PID_NOT_PRESENT` |
| PDP: another service than `brp`, or another BRP field | Rule not bound, or the field falls to the closed world |
| Seal from an unknown anchor | The QTSP does not accept the result |

## Properties and open points

The ASI route has these properties and open points:

- **The QTSP is outside FSC.** Its admission is a certificate and a
  register entitlement at the authorization server. The source and the PDP
  see only the ASIP peer. The ASIP passes nothing about the QTSP
  into the chain ([F-87](../traceability/findings.md#f-87),
  [Trust boundary](../building-blocks/components.md#trust-boundary)).
- **Two logins, no link.** The citizen logs in at the QTSP and at the
  authorization server. Nothing proves that it is the same person. In the
  cross-device route, another phone can scan the QR code
  ([F-93](../traceability/findings.md#f-93),
  [Q-40](../traceability/open-questions.md#q-40),
  [E6](../traceability/standards-feedback.md#e6)). Whether the
  authorization server offers the cross-device route at all is open
  ([Q-82](../traceability/open-questions.md#q-82)).
- **The BSN travels in two places where it is not needed.** The QTSP can
  read the BSN in the token. Protection of the BSN in the token is open
  ([F-86](../traceability/findings.md#f-86)). The PDP input and the ADL
  also hold the BSN
  ([REQ-60](../requirements/logging-audit.md#req-60),
  [ADR-0043](../decisions/0043-identifiers-out-of-pdp-input.md)).
- **The wallet may not show why.** The wallet shows the authorization
  server as relying party. Until wallets must validate the registration
  certificate, the request page alone tells the citizen who asks what
  and why ([F-99](../traceability/findings.md#f-99)).
- **Approval is a login, not a consent.** The citizen approves one request.
  No approval is stored, so the citizen has nothing to revoke
  ([REQ-90](../requirements/asi.md#req-90),
  [Wallet approval is not a legal basis](../concepts/authorization.md#wallet-approval-is-not-a-legal-basis)).
- **One token per source.** A QTSP that needs attributes of two sources
  authorizes twice. The citizen sees each source by name
  ([ADR-0038](../decisions/0038-asi-data-service-per-source.md),
  [F-89](../traceability/findings.md#f-89),
  [E3](../traceability/standards-feedback.md#e3)).
- **The data services come from the source descriptions.** The
  authorization server takes its list of data services from the source
  descriptions ([REQ-64](../requirements/sources-identity.md#req-64),
  [Q-38](../traceability/open-questions.md#q-38)).
- **Per-attribute binding is optional.** If the request has no
  `authorization_details`, the token binds only per operation, as in ETSI.
  A configuration option makes the detail required ([ADR-0042](../decisions/0042-asi-attribute-token-binding.md),
  [F-95](../traceability/findings.md#f-95),
  [Q-33](../traceability/open-questions.md#q-33)).
- **No value with a variation.** `MatchWithVariation` returns no value.
  Whether the ASIP must return the stored value on a fuzzy match is open
  ([F-92](../traceability/findings.md#f-92),
  [Q-29](../traceability/open-questions.md#q-29),
  [E2](../traceability/standards-feedback.md#e2)).
- **The seal format is a GBO choice.** ETSI defines no seal format
  ([Q-32](../traceability/open-questions.md#q-32),
  [E4](../traceability/standards-feedback.md#e4)).
- **Identification data is incomplete.** The NL PID has no place of birth.
  DigiD gives only the BSN
  ([F-88](../traceability/findings.md#f-88),
  [F-94](../traceability/findings.md#f-94),
  [Q-36](../traceability/open-questions.md#q-36)).
- **Open in the authorization server.** `iss` in the authorization
  response, RFC 9207 ([F-96](../traceability/findings.md#f-96),
  [E9](../traceability/standards-feedback.md#e9)), and the effect of a
  withdrawn entitlement on issued tokens
  ([Q-41](../traceability/open-questions.md#q-41),
  [E10](../traceability/standards-feedback.md#e10)).
- **LDV records by the ASIP and the authorization server are open**
  ([REQ-72](../requirements/logging-audit.md#req-72)).
- **Clause 6.2 is open.** Clause 6.2 (ISO 15000) and deferred answers
  ([REQ-112](../requirements/asi.md#req-112),
  [Q-64](../traceability/open-questions.md#q-64)), and requests on behalf
  of another person ([Q-65](../traceability/open-questions.md#q-65)).
- **The trust infrastructure is open.** A register of relying parties,
  access certificates per ETSI TS 119 411-8, and a qualified seal
  certificate ([F-80](../traceability/findings.md#f-80),
  [F-85](../traceability/findings.md#f-85),
  [Q-28](../traceability/open-questions.md#q-28),
  [Q-37](../traceability/open-questions.md#q-37)).
- **Registration in the Discover Interface is open**
  ([Q-31](../traceability/open-questions.md#q-31),
  [Q-67](../traceability/open-questions.md#q-67)).

## Traceability

- Requirements: [REQ-55](../requirements/logging-audit.md#req-55),
  [REQ-64](../requirements/sources-identity.md#req-64),
  [REQ-60](../requirements/logging-audit.md#req-60),
  [REQ-72](../requirements/logging-audit.md#req-72),
  [REQ-83](../requirements/asi.md#req-83),
  [REQ-84](../requirements/asi.md#req-84),
  [REQ-85](../requirements/asi.md#req-85),
  [REQ-86](../requirements/asi.md#req-86),
  [REQ-87](../requirements/asi.md#req-87),
  [REQ-88](../requirements/asi.md#req-88),
  [REQ-89](../requirements/asi.md#req-89),
  [REQ-90](../requirements/asi.md#req-90),
  [REQ-91](../requirements/asi.md#req-91),
  [REQ-92](../requirements/asi.md#req-92),
  [REQ-93](../requirements/asi.md#req-93),
  [REQ-94](../requirements/asi.md#req-94),
  [REQ-95](../requirements/asi.md#req-95),
  [REQ-97](../requirements/authorization.md#req-97),
  [REQ-99](../requirements/asi.md#req-99),
  [REQ-100](../requirements/asi.md#req-100),
  [REQ-101](../requirements/asi.md#req-101),
  [REQ-102](../requirements/asi.md#req-102),
  [REQ-103](../requirements/asi.md#req-103),
  [REQ-112](../requirements/asi.md#req-112),
  [REQ-113](../requirements/asi.md#req-113),
  [REQ-114](../requirements/asi.md#req-114)
- Findings: [F-80](../traceability/findings.md#f-80) (open),
  [F-84](../traceability/findings.md#f-84) (open),
  [F-85](../traceability/findings.md#f-85) (open),
  [F-86](../traceability/findings.md#f-86) (open),
  [F-87](../traceability/findings.md#f-87) (open),
  [F-88](../traceability/findings.md#f-88) (open),
  [F-89](../traceability/findings.md#f-89) (open),
  [F-91](../traceability/findings.md#f-91) (open),
  [F-92](../traceability/findings.md#f-92) (open),
  [F-93](../traceability/findings.md#f-93) (open),
  [F-94](../traceability/findings.md#f-94) (open),
  [F-95](../traceability/findings.md#f-95) (open),
  [F-96](../traceability/findings.md#f-96) (open),
  [F-99](../traceability/findings.md#f-99) (open)
- Open questions: [Q-28](../traceability/open-questions.md#q-28),
  [Q-29](../traceability/open-questions.md#q-29),
  [Q-31](../traceability/open-questions.md#q-31),
  [Q-32](../traceability/open-questions.md#q-32),
  [Q-33](../traceability/open-questions.md#q-33),
  [Q-34](../traceability/open-questions.md#q-34),
  [Q-35](../traceability/open-questions.md#q-35),
  [Q-36](../traceability/open-questions.md#q-36),
  [Q-37](../traceability/open-questions.md#q-37),
  [Q-38](../traceability/open-questions.md#q-38) (partly answered),
  [Q-39](../traceability/open-questions.md#q-39),
  [Q-40](../traceability/open-questions.md#q-40),
  [Q-41](../traceability/open-questions.md#q-41),
  [Q-64](../traceability/open-questions.md#q-64),
  [Q-65](../traceability/open-questions.md#q-65),
  [Q-66](../traceability/open-questions.md#q-66),
  [Q-67](../traceability/open-questions.md#q-67),
  [Q-82](../traceability/open-questions.md#q-82)
- Standards feedback: [E1](../traceability/standards-feedback.md#e1),
  [E2](../traceability/standards-feedback.md#e2),
  [E3](../traceability/standards-feedback.md#e3),
  [E4](../traceability/standards-feedback.md#e4),
  [E6](../traceability/standards-feedback.md#e6),
  [E7](../traceability/standards-feedback.md#e7),
  [E9](../traceability/standards-feedback.md#e9),
  [E10](../traceability/standards-feedback.md#e10)
