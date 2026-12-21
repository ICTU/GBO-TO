# Authentic Source Interface requirements

In the Authentic Source Interface (ASI) route, a qualified trust service
provider (QTSP) verifies or retrieves attributes of a citizen at an
authentic source. The QTSP does this at the request of that citizen. eIDAS
[article 45e](https://eur-lex.europa.eu/eli/reg/2014/910/oj) gives the QTSP this right. The Authentic Source
Interface Provider (ASIP) offers the interface. Its authorization server
admits QTSPs and lets the citizen approve each request.

The interface follows [ETSI TS 119 478](https://www.etsi.org/deliver/etsi_ts/119400_119499/119478/01.01.01_60/ts_119478v010101p.pdf) V1.1.1, clause 6.1.
Article 9 of Implementing Regulation (EU) [2025/1569](https://eur-lex.europa.eu/eli/reg_impl/2025/1569/oj) and Annex IV
of Implementing Regulation (EU) [2026/1735](https://eur-lex.europa.eu/eli/reg_impl/2026/1735/oj) make clause 6.1.1 the
legal interface for verification. Annex IV and the seal obligation of
article 9(4) apply from January 1, 2027.

The requirements on the ASIP and its authorization server cover these
topics:

- the verify and retrieve interface
- the seal
- the authorization server
- the admission of QTSPs
- the request page with citizen identification
- the chain behind the ASIP, with one data service per source
- discovery

[F-80](../traceability/findings.md#f-80) describes the legal frame. [F-84](../traceability/findings.md#f-84) to [F-89](../traceability/findings.md#f-89)
describe the open design choices.

## GBO profile on ETSI TS 119 478 {#asi-profile}

The specification for a Dutch ASIP is ETSI TS 119 478 V1.1.1, as Annex IV
of Implementing Regulation (EU) 2026/1735 adapts it (Implementing
Regulation 2025/1569, article 9(2a)). The profile does not repeat that
text. For each clause, the profile records two things:

- what GBO chooses, adds, or interprets on top of ETSI
- where that choice is recorded: in a requirement on this page, an open
  question, or a finding

A requirement that the profile does not name follows ETSI unchanged.

The profile is for the build of the ASIP and its authorization server.
If nobody decided on a choice, the profile records it as an open
question and does not make it a requirement.

- **Source**: design. The source is the line on ETSI TS 119 478 in the
  section on agreements and standards ("Afspraken en standaarden") of [PSA S11](https://ictu.github.io/GBO-PSA/main/capabilities/#s11-attesteringsuitgifte). The profile fills the open
  point on PuB-EAA and ASI profiles ("PubEAA-/ASI-profielen") from the summary of S11. Matters about the
  ASI provider and its conditions belong to PSA open decision
  [B-14](https://ictu.github.io/GBO-PSA/main/vraagstukken/).

### Categories

The profile puts each GBO choice in one of eight categories:

| Code | Meaning |
|---|---|
| **K** | a choice where ETSI leaves room |
| **N** | not applicable because of a GBO choice |
| **R** | requirements on a role outside the ASIP and its authorization server (DIP, TSP) |
| **A** | an addition: GBO requires something that ETSI does not specify |
| **I** | an interpretation, or a conflict in the text |
| **X** | applies, but depends on an external facility |
| **O** | applies to the operator and not to the software |
| **open** | no decision |

### Per clause

For each ETSI clause, the profile gives the ETSI requirements, the
category, the GBO choice, and where the choice is recorded:

| Clause | ETSI requirements | Cat. | GBO choice | Recorded in |
|---|---|---|---|---|
| 4.3 | REQ-ASIP-4.3-04 | **K** | only the interface of clause 6.1 (HTTP, OAuth) | [REQ-112](#req-112), [Q-64](../traceability/open-questions.md#q-64) |
| 4.4, 6.2, Annex C | REQ-AZP-4.4-02, REQ-ASIP-6.2.\*, REQ-ASIP-C-01 | **N** | follows from REQ-112 | [REQ-112](#req-112) |
| 4.3 | REQ-ASIP-4.3-03 | **X** | a legitimate user and an entitled QTSP depend on the identification means and the register of relying parties | [REQ-88](#req-88), [REQ-102](#req-102), [Q-36](../traceability/open-questions.md#q-36) |
| 4.2 | — | **A** | the ASIP queries the source through the chain, with one query per request, and the source judges that query | [REQ-92](#req-92), [Q-38](../traceability/open-questions.md#q-38) |
| 5 | REQ-DIP-\*, REQ-TSP-5.4-\* | **R** | these requirements are for the common OOTS services of the Commission. How Dutch data services get there is open. | [Q-67](../traceability/open-questions.md#q-67) |
| 5.3 | — | **A** | the ASIP publishes a `dataService` record for each attribute and data service | [REQ-99](#req-99) |
| 5.3 | — | **I** | the contract names the metadata of the authorization server. ETSI gives no field for it. | [REQ-100](#req-100), [Q-39](../traceability/open-questions.md#q-39), [F-91](../traceability/findings.md#f-91) |
| 6.1.1.1 | REQ-ASIP-6.1.1.1-06-01, -06-02-01 | **X** | attribute IDs and value schemas come from the EU catalogue of attributes. Until that catalogue exists, the source describes them. | [Q-38](../traceability/open-questions.md#q-38) |
| 6.1.1.1 | REQ-ASIP-6.1.1.1-09 | **K** | the ASIP supports attribute fragments | [REQ-115](#req-115) |
| 6.1.1.1 | REQ-ASIP-6.1.1.1-10 | **K** | fuzzy matching only on text values, with published rules | [REQ-113](#req-113), [Q-70](../traceability/open-questions.md#q-70) |
| 6.1.1.1 | REQ-ASIP-6.1.1.1-10-01 | **I** | conflicts with Annex IV, which makes the value optional | [REQ-85](#req-85), [Q-29](../traceability/open-questions.md#q-29), [E2](../traceability/standards-feedback.md#e2) |
| 6.1.1, 6.1.2 | REQ-ASIP-6.1.1.1-11 to -13, -6.1.1.2-10, -11, -6.1.2.1-04, -6.1.2.2-05, -05-01 | **K** | a request on behalf of another person (`mandate`) gets 501 | [REQ-114](#req-114), [Q-65](../traceability/open-questions.md#q-65) |
| 6.1.1.2 | REQ-ASIP-6.1.1.2-04 | **I** | `Unknown` means that the source has no value, or no complete value. ETSI takes precedence over the ARF. | [REQ-84](#req-84) |
| 6.1.1.2 | REQ-ASIP-6.1.1.2-04-01 to -03, -06-03, -06-04-\* | **K** | no value in the response | [REQ-85](#req-85), [Q-29](../traceability/open-questions.md#q-29) |
| 6.1.1.2 | REQ-ASIP-6.1.1.2-08, -6.1.2.2-04 | **I** | one authentic source per response, so one data service per source | [REQ-94](#req-94), [F-89](../traceability/findings.md#f-89) |
| 6.1.2.2 | REQ-ASIP-6.1.2.2-02-01 | **I** | a retrieve without a value in the source gets 404 and no partial result | [REQ-101](#req-101) |
| 6.1 | — | **open** | synchronous processing only. ETSI has deferred responses only in clause 6.2. | [Q-64](../traceability/open-questions.md#q-64) |
| 6.1 | — | **A** | a chain that does not answer gives 500 or 503 and never `Unknown` | [REQ-93](#req-93) |
| 6.1 | — | **A + X** | the ASIP seals every successful response (Implementing Regulation 2025/1569, article 9(4)). The format is open. The qualified seal certificate is external. | [REQ-83](#req-83), [Q-32](../traceability/open-questions.md#q-32), [Q-17](../traceability/open-questions.md#q-17) |
| 6.1.3.1 | REQ-AZSP-6.1.3.1-02, -03 | **X** | identification with the EUDI wallet. Other means are open. | [REQ-90](#req-90), [REQ-102](#req-102), [Q-36](../traceability/open-questions.md#q-36) |
| 6.1.3.1 | REQ-AZSP-6.1.3.1-05, -06 | **open** | client authentication (mTLS, or `private_key_jwt`, or both) and token binding (mTLS or DPoP) | [Q-66](../traceability/open-questions.md#q-66), [F-84](../traceability/findings.md#f-84) |
| 6.1.3.1 | REQ-AZSP-6.1.3.1-08 | **I** | the identification data in the token. The NL PID has no place of birth. | [REQ-86](#req-86), [F-86](../traceability/findings.md#f-86), [F-94](../traceability/findings.md#f-94) |
| 6.1.3.1 | — | **A** | `resource` is mandatory, with one token for one data service | [REQ-95](#req-95) |
| 6.1.3.1 | — | **A** | optional binding of the token to the attributes (`authorization_details`) | [REQ-103](#req-103) |
| 6.1.3.1 | — | **A** | the citizen sees the QTSP, the source, and the operation before he logs in | [REQ-90](#req-90), [REQ-91](#req-91) (absorbs the former REQ-96) |
| 6.1.3.2 | REQ-AZSP-6.1.3.2-01, -02 | **A + X** | registration with a software statement of the QTSP. The entitlement is in the register. Access certificates are external. | [REQ-88](#req-88), [F-85](../traceability/findings.md#f-85) |
| 6.1.3.2 | — | **A + open** | a periodic re-check of the entitlement. The behavior when the register is unreachable is open. | [REQ-89](#req-89), [Q-34](../traceability/open-questions.md#q-34) |
| 6.1.3.4 | REQ-AZSP-6.1.3.4-01 | **I + open** | GBO weighs each security consideration. The security profile, `iss`, and tokens after withdrawal are open. | [Q-66](../traceability/open-questions.md#q-66), [F-96](../traceability/findings.md#f-96), [Q-41](../traceability/open-questions.md#q-41) |
| 6.1.3.4 | REQ-AZSP-6.1.3.4-02 | **O** | follows ETSI (an ISMS) and applies to the operator. Who the operator is stays open. | [Q-37](../traceability/open-questions.md#q-37) |
| 6.1.3 | REQ-TSP-6.1.3.\* | **R** | requirements on the QTSP | — |
| — | — | **R** | the QTSP identifies the citizen itself, and issues only to that citizen. This is a duty of the QTSP under ETSI and eIDAS. GBO only checks that the QTSP is on the trusted list as qualified. | [REQ-88](#req-88) |

### External dependencies

Some parts are a facility that must come from outside. They are not requirements on the
ASIP. The profile needs these external facilities to apply in full:

- the register of relying parties, and the API to look up the entitlement
  of a QTSP ([F-85](../traceability/findings.md#f-85))
- access certificates for QTSPs according to ETSI TS 119 411-8
  ([Q-35](../traceability/open-questions.md#q-35))
- a qualified seal certificate for the ASIP ([Q-17](../traceability/open-questions.md#q-17))
- DigiD or another identification means next to the EUDI wallet
  ([Q-36](../traceability/open-questions.md#q-36))
- the EU catalogue of attributes, with IDs and value schemas
  ([Q-38](../traceability/open-questions.md#q-38))
## REQ-83: Every ASIP verification result is sealed {#req-83}

> The ASIP MUST seal every successful response to verify and to retrieve. With
> only the received response and the trusted lists, the QTSP can then
> establish that the response comes unchanged from this ASIP. The seal MUST
> cover the response exactly and carry the certificate chain. The seal MUST
> be at least an advanced electronic seal. This seal MUST be based on a
> qualified seal certificate of the responsible public sector body or of
> the designated intermediary.

| # | Case | Outcome |
|---|---|---|
| 1 | verify, 200 | sealed |
| 2 | retrieve, 200 | sealed |
| 3 | error response (400, 401, 404, 500, 501, 503) | not sealed (design choice) |

- **Verification**: test
- **Status**: ready for review

??? note "Source and notes"

    - **Source**: design for verify, and derived for retrieve. The
      requirement has these sources:
        - Article 9(4) of Implementing Regulation (EU)
          [2025/1569](https://eur-lex.europa.eu/eli/reg_impl/2025/1569/oj). Article 1(3)(b) of Implementing Regulation (EU)
          [2026/1735](https://eur-lex.europa.eu/eli/reg_impl/2026/1735/oj) replaces it from January 1, 2027 ("the
          verification result shall be signed or sealed … using at least … an
          advanced electronic seal based on a qualified certificate").
        - [PSA S11](https://ictu.github.io/GBO-PSA/main/capabilities/#s11-attesteringsuitgifte), on ETSI profiles for qualified seals
          ("ETSI-profielen voor gekwalificeerde zegels").
        - For retrieve, the requirement serves
          [PSA S11](https://ictu.github.io/GBO-PSA/main/capabilities/#s11-attesteringsuitgifte). A QTSP can put a retrieved value in a
          qualified attestation. It must then show in the same way that the
          value comes from the source.
    - **Addressee**: GBO-delivered component: the ASIP. Interface agreement:
      the form of the seal, for every ASIP.
    - **Related**: [REQ-94](#req-94), [REQ-112](#req-112), [F-80](../traceability/findings.md#f-80),
      [Q-17](../traceability/open-questions.md#q-17), [Q-28](../traceability/open-questions.md#q-28), [Q-32](../traceability/open-questions.md#q-32),
      [ADR 0041](../decisions/0041-asi-seal-format.md).
    - **Notes**:
        - The seal format is a design choice. It is a detached JWS (RFC 7515,
          Annex F) over the exact body, in the header `X-JWS-Signature`. It
          uses ES256 and carries the chain in `x5c`.
        - The body stays plain JSON, as the ETSI OpenAPI prescribes.
        - ETSI TS 119 478 defines no seal on the response. The format must be
          the same for all ASIPs ([Q-32](../traceability/open-questions.md#q-32), [E4](../traceability/standards-feedback.md#e4)).
        - An error response is not a verification result, so it gets no seal.
        - Who holds the
          qualified seal certificate is [Q-17](../traceability/open-questions.md#q-17). Who the intermediary
          is, is [Q-28](../traceability/open-questions.md#q-28).

## REQ-84: `Unknown` only means the source has no (complete) value {#req-84}

> If the source has no value, or no complete value, for this citizen, the
> ASIP MUST answer an attribute or fragment with `Unknown`. It MUST NOT
> give `NoMatch` in that case. An attribute that the data service does not
> deliver MUST get 404 ([REQ-94](#req-94)) and MUST NOT get `Unknown`. A
> source that does not answer MUST NOT get `Unknown` either ([REQ-93](#req-93)).

| # | Case | Outcome |
|---|---|---|
| 1 | The source has an equal value | `Match` |
| 2 | The source has a different value | `NoMatch` |
| 3 | The source does not know the BSN | `Unknown` |
| 4 | The source has no value for this citizen, for example no residential address because he is not a resident | `Unknown` |
| 5 | The source has an incomplete value: an address without street, house number, postal code, or town | `Unknown` |
| 6 | An attribute that this data service does not deliver | 404, and the ASIP does not ask the source |
| 7 | The source is unreachable, or the chain refuses | 503 or 500, see [REQ-93](#req-93) |

- **Verification**: test
- **Status**: ready for review

??? note "Source and notes"

    - **Source**: design:
        - [ETSI TS 119 478](https://www.etsi.org/deliver/etsi_ts/119400_119499/119478/01.01.01_60/ts_119478v010101p.pdf) REQ-ASIP-6.1.1.2-04, item 4 ("no authentic
          source data was available to determine a match for the attribute
          for the user").
        - Annex IV of Implementing Regulation (EU)
          [2026/1735](https://eur-lex.europa.eu/eli/reg_impl/2026/1735/oj), which designates clause 6.1.1.

        The ARF (QTSPAS_02) calls this case `no match`. GBO follows ETSI,
        because the regulation designates ETSI and the ARF does not bind. GBO
        interprets an incomplete value as no value.

    - **Addressee**: interface agreement: every ASIP. GBO-delivered component:
      the ASIP and its source connection.

    - **Related**: [REQ-93](#req-93), [REQ-94](#req-94), [REQ-101](#req-101),
      [REQ-113](#req-113), [F-80](../traceability/findings.md#f-80), [Q-38](../traceability/open-questions.md#q-38).
    - **Notes**: the value schema of the attribute defines what a complete
      value is. Until the EU catalogue of attributes exists, the source
      describes it ([Q-38](../traceability/open-questions.md#q-38)). `Unknown`
      also tells something about the person, for example that he has no Dutch
      residential address. The citizen approved the request himself
      ([REQ-90](#req-90)).

## REQ-85: The verify response contains no value from the source {#req-85}

> On `Match` and `MatchWithVariation`, the ASIP MUST NOT return an
> `attributeValue`, and for fragments no `fragmentValue`. The QTSP only
> learns whether its value is correct.

| # | Case | Outcome |
|---|---|---|
| 1 | Verify with the result `Match` | no `attributeValue` |
| 2 | Verify with the result `MatchWithVariation` | no `attributeValue` |
| 3 | Verify of a fragment with `Match` or `MatchWithVariation` | no `fragmentValue` |

- **Verification**: test
- **Status**: draft

??? note "Source and notes"

    - **Source**: derived. The requirement serves
      [P-02](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/)
      (minimal data processing). If the response carries the value on
      `MatchWithVariation`, the QTSP learns the value from the source. The
      QTSP does not need that value for the verification. The legal frame is
      as follows:
        - Annex IV of Implementing Regulation (EU) [2026/1735](https://eur-lex.europa.eu/eli/reg_impl/2026/1735/oj) makes the
          value optional (REQ-ASIP-6.1.1.2-04-01 and -06-04-01).
        - Unchanged [ETSI TS 119 478](https://www.etsi.org/deliver/etsi_ts/119400_119499/119478/01.01.01_60/ts_119478v010101p.pdf) requires the value.
    - **Addressee**: interface agreement: every ASIP. GBO-delivered component:
      the ASIP.
    - **Related**: [REQ-113](#req-113), [F-80](../traceability/findings.md#f-80), [F-92](../traceability/findings.md#f-92),
      [Q-29](../traceability/open-questions.md#q-29).
    - **Notes**: sub-questions 2 and 3 of [Q-29](../traceability/open-questions.md#q-29) are open.
        - REQ-ASIP-6.1.1.1-10-01 still requires the source value from an ASIP
          that supports fuzzy matching. Annex IV does not adapt that
          requirement.
        - Read literally, the ASIP does not meet REQ-ASIP-6.1.1.1-10-01
          ([E2](../traceability/standards-feedback.md#e2)). The conformance matrix marks the row `failing`.
        - On `Match`, the value is equal to the value of the QTSP. Only on
          `MatchWithVariation` does the omission of the value share less data.
          For that reason, on `MatchWithVariation` the QTSP records its own
          value.

## REQ-86: The access token carries the citizen's identification data and the means used to identify him {#req-86}

> The authorization server MUST issue access tokens as a JWT according to
> RFC 9068. Each token MUST be bound to a key of the QTSP and MUST carry
> the scope for each operation (`verify`, `retrieve`). The token MUST
> carry the identification data of the citizen as the identification means
> delivers them. It MUST always carry the BSN. Of the mandatory PID
> attributes, it MUST carry only those that the means delivers.
>
> The token MUST name the means in `acr` and `amr`. The authorization
> server MUST establish that means itself, and MUST NOT copy what the
> means declares. An identification without a BSN MUST NOT lead to a
> token. The BSN in the token MUST be readable only for the ASIP. A QTSP
> without BSN authority that holds the token MUST NOT be able to read it.

| # | Case | Outcome |
|---|---|---|
| 5 | Logged in with DigiD | the BSN, with `acr` and `amr` naming DigiD, and no PID attributes |
| 2 | A QTSP without BSN authority reads the token | no readable BSN *(proposal)* |
| 6 | Logged in with the NL Wallet | the BSN, `family_name`, `given_name`, `birthdate`, and `nationalities`, with `acr` and `amr` naming the NL Wallet. No place of birth ([F-94](../traceability/findings.md#f-94)). |
| 4 | The means delivers no BSN | no authorization code. The citizen sees the request page again, and the transaction stays. |

- **Verification**: test
- **Status**: ready for review

??? note "Source and notes"

    - **Source**: design:
        - [ETSI TS 119 478](https://www.etsi.org/deliver/etsi_ts/119400_119499/119478/01.01.01_60/ts_119478v010101p.pdf) REQ-AZSP-6.1.3.1-06 (token binding), -08 (JWT
          according to RFC 9068 "which shall contain the required
          identification data of the user"), and clause 6.1.3.2 (the scopes).
        - Article 9(3) of Implementing Regulation (EU) [2025/1569](https://eur-lex.europa.eu/eli/reg_impl/2025/1569/oj) ("the
          verification request shall set out the attributes and the
          identification data of the subject"). NOTE 6 of -08 refers to this
          article.
        - [PSA S11](https://ictu.github.io/GBO-PSA/main/capabilities/#s11-attesteringsuitgifte). Implementing Regulation 2026/1735 does not
          designate clause 6.1.3. S11 names TS 119 478 as a whole.
        - For a BSN that only the ASIP can read:
          [PSA S03](https://ictu.github.io/GBO-PSA/main/capabilities/#s03-burgeridentificatie-pseudonimisering)
          and [P-04](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/).
          Under S03, a private consumer without a statutory BSN authority
          gets a party-specific identity or pseudonym ("een private afnemer zonder wettelijke BSN-bevoegdheid ontvangt een
          partijspecifieke identiteit of pseudoniem").
        - For the means in the token, the requirement is derived. It serves
          [P-05](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/):
          the ASIP and the audit must see with which means, and so at which
          level, the citizen was identified.
    - **Addressee**: GBO-delivered component: the authorization server.
      Interface agreement: the content of the token between the authorization
      server and the ASIP.
    - **Related**: [REQ-87](#req-87), [REQ-95](#req-95), [REQ-102](#req-102),
      [REQ-103](#req-103), [F-84](../traceability/findings.md#f-84), [F-86](../traceability/findings.md#f-86), [F-88](../traceability/findings.md#f-88),
      [F-94](../traceability/findings.md#f-94), [Q-33](../traceability/open-questions.md#q-33), [Q-36](../traceability/open-questions.md#q-36), [Q-66](../traceability/open-questions.md#q-66).
    - **Notes**: design choices:
        - The binding is DPoP (RFC 9449) and not mTLS ([Q-66](../traceability/open-questions.md#q-66)).
        - The token has a lifetime of ten minutes.
        - The `sub` differs for each token.
        - The PID attributes use the names of the IANA JWT Claims Registry.
          The SD-JWT VC encoding of the PID also uses these names.
        - The BSN has a provisional claim name.

        GBO interprets -08 so that the token with DigiD carries only the BSN
        ([F-88](../traceability/findings.md#f-88), [Q-36](../traceability/open-questions.md#q-36)). How the claims become readable only for
        the ASIP is a design choice, for example encryption for the ASIP
        (RFC 9068 §6). See [F-86](../traceability/findings.md#f-86). With the NL
        Wallet, the token leaves out `place_of_birth`.

## REQ-87: The ASIP takes the citizen only from a valid token bound to the QTSP that covers the operation {#req-87}

> On every verify and retrieve request, before any other check, the ASIP
> MUST validate the access token according to RFC 9068 §4 (signature with
> a key of the authorization server, issuer, audience, validity). It MUST
> validate the binding to the key of the QTSP with a valid DPoP proof for
> this request according to RFC 9449. It MUST check that the scope covers
> the operation. The identification data of the citizen MUST come from
> that token, never from the request. Every authentication or
> authorization error MUST be 401, with a `WWW-Authenticate` challenge. If
> the keys of the authorization server are not available, the ASIP MUST
> give 503.

| # | Case | Outcome |
|---|---|---|
| 1 | No token | 401, challenge without an error code |
| 2 | Signature, issuer, audience, expiry, or `typ` is wrong, or the token has no `cnf` or no BSN | 401 `invalid_token` |
| 3 | No proof | 401 `invalid_request` |
| 4 | Proof invalid, reused, or with another key than `cnf.jkt` | 401 `invalid_dpop_proof` |
| 5 | The scope does not cover the operation | 401 `insufficient_scope`, with the scope in the challenge |
| 6 | The token names attributes and the request asks another attribute | 401 `insufficient_scope` ([REQ-103](#req-103)) |
| 7 | An invalid token and an invalid request | 401: the token comes first |
| 8 | Keys of the authorization server not available | 503 |

- **Verification**: test
- **Status**: ready for review

??? note "Source and notes"

    - **Source**: design:
        - [ETSI TS 119 478](https://www.etsi.org/deliver/etsi_ts/119400_119499/119478/01.01.01_60/ts_119478v010101p.pdf) REQ-ASIP-6.1.1.2-12 (401 "due to an
          authentication or authorization error"). Implementing Regulation
          (EU) [2026/1735](https://eur-lex.europa.eu/eli/reg_impl/2026/1735/oj) designates clause 6.1.1.
        - ETSI REQ-ASIP-4.3-03 ("access controls … to determine that the
          requester is a trust service provider and is acting at the request
          of a legitimate user").
        - [RFC 9068](https://www.rfc-editor.org/rfc/rfc9068) §4, and
          [RFC 9449](https://www.rfc-editor.org/rfc/rfc9449) §4.3 and §7.
        - [PSA S11](https://ictu.github.io/GBO-PSA/main/capabilities/#s11-attesteringsuitgifte). Under S11, issuance, verification, and
          retrieval use appropriate authentication, authorization, and logging
          ("uitgifte, verificatie en retrieval gebruiken passende
          authenticatie, autorisatie en logging").
        - For the 503, the requirement is derived. It serves
          [PSA S11](https://ictu.github.io/GBO-PSA/main/capabilities/#s11-attesteringsuitgifte): a 401 blames the QTSP for a failure on
          the side of the ASIP.
    - **Addressee**: GBO-delivered component: the ASIP. Interface agreement:
      every ASIP.
    - **Related**: [REQ-86](#req-86), [REQ-95](#req-95), [REQ-103](#req-103),
      [F-84](../traceability/findings.md#f-84), [Q-41](../traceability/open-questions.md#q-41), [Q-66](../traceability/open-questions.md#q-66).
    - **Notes**: GBO interprets ETSI so that `insufficient_scope` is also 401.
      RFC 6750 §3.1 gives 403 for this case. The ASIP accepts RS256, because
      RFC 9068 §2.1 requires it. The authorization server signs with ES256.
      The ASIP gets the keys from the metadata of the authorization server.
      If the entitlement of a QTSP is withdrawn, its token stays valid until
      it expires ([Q-41](../traceability/open-questions.md#q-41)).

## REQ-88: Only a QTSP with the `QEAA_Provider` right in the register becomes a client {#req-88}

> The authorization server MUST register a client only with a software
> statement that the QTSP signed or sealed with the key of its
> certificate. That certificate MUST have a chain to a trusted anchor. The
> statement refers to an entry in the register of relying parties
> (`registryURI`). That entry MUST carry the entitlement `QEAA_Provider`
> and MUST name the organization of the certificate.
>
> After registration, the client MUST be able to authenticate only with
> the key of that certificate. If the register cannot be consulted, the
> authorization server MUST refuse the registration. It MUST register only
> a QTSP that is on the trusted list as a qualified provider, and MUST NOT
> know clients outside this registration.

| # | Case | Outcome |
|---|---|---|
| 1 | Valid statement, and an entry with `QEAA_Provider` and the organization of the certificate | client registered, `private_key_jwt` with the certificate key |
| 2 | No statement, `alg none`, signed with another key, or no `x5c` | `invalid_software_statement` |
| 3 | The chain reaches no trusted anchor, or the certificate is expired, has no `organizationIdentifier`, or has no digitalSignature | `invalid_software_statement` |
| 4 | The statement is expired, has `iat` in the future, or has no `iss`, `iat`, `exp` or `registryURI` | `invalid_software_statement` |
| 5 | `registryURI` unknown in the register | `unapproved_software_statement` |
| 6 | Entry without `QEAA_Provider` | `unapproved_software_statement` |
| 7 | The organization of the certificate is not in the entry | `unapproved_software_statement` |
| 8 | The registration names `jwks` or `jwks_uri` | `invalid_client_metadata` |
| 9 | The register cannot be consulted | 503 `temporarily_unavailable` |

- **Verification**: test
- **Status**: ready for review

??? note "Source and notes"

    - **Source**: design:
        - Article 9(5) of Implementing Regulation (EU)
          [2025/1569](https://eur-lex.europa.eu/eli/reg_impl/2025/1569/oj). The member state can impose access controls "to
          determine that the requester is a qualified trust service provider".
        - eIDAS [article 45e](https://eur-lex.europa.eu/eli/reg/2014/910/oj). The verification is for QTSPs that issue
          qualified electronic attestations of attributes.
        - [Annex I item 12 of Implementing Regulation (EU) 2025/848](https://eur-lex.europa.eu/eli/reg_impl/2025/848/oj),
          which defines the entitlement `QEAA_Provider`.
        - [ETSI TS 119 478](https://www.etsi.org/deliver/etsi_ts/119400_119499/119478/01.01.01_60/ts_119478v010101p.pdf) REQ-AZSP-6.1.3.2-01, -02, and figure 2
          (informative).
        - [P-07](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/).
    - **Addressee**: GBO-delivered component: the authorization server.
    - **Related**: [REQ-89](#req-89), [REQ-91](#req-91), [F-85](../traceability/findings.md#f-85),
      [Q-07](../traceability/answered-questions.md#q-07), [Q-35](../traceability/open-questions.md#q-35).
    - **Notes**:
        - The register with its API does not exist. The access certificates
          according to ETSI TS 119 411-8 do not exist either
          ([F-85](../traceability/findings.md#f-85)).
        - Which identifier links the certificate and the entry is
          [Q-35](../traceability/open-questions.md#q-35).
        - What the QTSP must deliver (REQ-TSP-6.1.3.2-01 to -03) is a
          requirement on the QTSP. It belongs in a candidate connection
          condition.

## REQ-89: The right of a registered client is re-checked periodically {#req-89}

> The authorization server MUST periodically re-check the entitlement of
> every registered client in the register. A client can lose the
> entitlement: its entry no longer carries `QEAA_Provider`, or no longer
> names the organization of the certificate. The authorization server MUST
> then deactivate the client. A deactivated client gets no more
> authorizations and no more tokens.

| # | Case | Outcome |
|---|---|---|
| 1 | Entitlement unchanged | the client stays active, and the authorization server takes over the name from the entry ([REQ-91](#req-91)) |
| 2 | Entitlement withdrawn | client deactivated. A token request gets `invalid_client`. An authorization request gets an error page without redirect. |
| 3 | The register cannot be consulted | the client stays active until the next check ([Q-34](../traceability/open-questions.md#q-34)) |

- **Verification**: test
- **Status**: ready for review

??? note "Source and notes"

    - **Source**: design:
        - [ETSI TS 119 478](https://www.etsi.org/deliver/etsi_ts/119400_119499/119478/01.01.01_60/ts_119478v010101p.pdf) clause 6.1.3.2, figure 2, step 2 ("verified
          again in regular intervals determined by the applicable policy").
          This figure is informative.
        - Article 9(5) of Implementing Regulation (EU) [2025/1569](https://eur-lex.europa.eu/eli/reg_impl/2025/1569/oj).
        - The requirement is also derived. It serves
          [P-07](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/):
          a QTSP whose entitlement is withdrawn must not continue to verify
          because it registered earlier.
    - **Addressee**: GBO-delivered component: the authorization server.
    - **Related**: [REQ-88](#req-88), [REQ-91](#req-91), [F-85](../traceability/findings.md#f-85),
      [Q-34](../traceability/open-questions.md#q-34), [Q-41](../traceability/open-questions.md#q-41).
    - **Notes**: the interval is policy. The operator can configure it with
      `AZSP_ENTITLEMENT_RECHECK_INTERVAL`, and the default is one hour. What
      happens when the register is unreachable, and how often to check, is
      [Q-34](../traceability/open-questions.md#q-34). Tokens issued before the deactivation stay valid until
      they expire, at most ten minutes ([Q-41](../traceability/open-questions.md#q-41)). A withdrawal works without a restart.

## REQ-90: The citizen approves the request by logging in, or refuses {#req-90}

> The authorization server MUST show every valid authorization request to
> the citizen before it issues an authorization code. The citizen MUST be
> able to refuse, or to log in with an identification means. The approval
> MUST become fixed only after the means identifies the citizen. A refusal
> MUST give `access_denied` and MAY happen without a login.
>
> The pending request MUST be single-use, short-lived, and bound to the
> browser in which it started. A session with a means MUST be bound to
> that request. If a decision does not belong to a valid pending request
> of that browser, the authorization server MUST NOT send it back to the
> client. If the login fails or the means is unreachable, the request MUST
> stay open for a new attempt or another means.

| # | Case | Outcome |
|---|---|---|
| 1 | The citizen refuses, before or instead of a login | `access_denied` to the QTSP, without a login |
| 2 | The citizen logs in and the means identifies him | authorization code to the QTSP |
| 3 | The means does not identify him: DigiD delivers no valid BSN, or the wallet gives no usable PID | the page again, with the reason. The transaction stays. |
| 4 | Refused in the wallet, or the session expired | the request page again, with the reason. The transaction stays. |
| 5 | The means is unreachable. This includes the case where the shared attributes cannot be fetched after a completed session. | error page (503). The transaction stays for another means. |
| 6 | A decision without a transaction cookie, with the cookie of another transaction, or for an unknown, used, or expired transaction | error page (400), no redirect |
| 7 | A wallet session of another transaction, or a session token from the browser | no identification |

- **Verification**: test
- **Status**: ready for review

??? note "Source and notes"

    - **Source**: design:
        - eIDAS [article 45e(1)](https://eur-lex.europa.eu/eli/reg/2014/910/oj) ("at the request of the user").
        - Article 9(5) of Implementing Regulation (EU)
          [2025/1569](https://eur-lex.europa.eu/eli/reg_impl/2025/1569/oj) ("acting at the request of a legitimate user").
        - [ETSI TS 119 478](https://www.etsi.org/deliver/etsi_ts/119400_119499/119478/01.01.01_60/ts_119478v010101p.pdf) REQ-AZSP-6.1.3.1-02 ("shall identify the
          user"), and clause 6.1.3.3, steps 7 to 11. These steps are
          informative ("the authorization of the later resource request by the
          user").
        - [RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) §3.1, and
          [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) §2.1.1 and §4.11.
          ETSI refers to RFC 9700.
    - **Addressee**: GBO-delivered component: the authorization server.
    - **Related**: [REQ-86](#req-86), [REQ-91](#req-91), [REQ-102](#req-102),
      [Q-36](../traceability/open-questions.md#q-36), [Q-40](../traceability/open-questions.md#q-40).
    - **Notes**: design choices:
        - The transaction is valid for five minutes.
        - The cookie is HttpOnly and SameSite=Strict, with path `/authorize`.
        - The pages are not cached and not shown in a frame.

        The choice of a means starts the approval. Approval and identification
        are one step, as in ETSI figure 3 step 9. Which means a Dutch ASI accepts is
        [Q-36](../traceability/open-questions.md#q-36). [Q-40](../traceability/open-questions.md#q-40) asks whether the citizen who logs in here is the
        same as the citizen who logged in at the QTSP.

## REQ-91: The citizen sees who asks what at which source before logging in {#req-91}

> For every authorization, the authorization server MUST show the citizen
> these facts before he logs in:
>
> - The QTSP that makes the request. The page MUST use the name from the
>   entry of the QTSP in the register of relying parties. A technical
>   client identifier alone is not enough.
> - The requested operation. This is verify, retrieve, or both.
> - The authentic source. The page MUST name the source for which the
>   token is valid.
>
> If the request names attributes ([REQ-103](#req-103)), the page MUST
> show them too. If the request names no attributes, the page MUST NOT
> name any.

| # | Case | Outcome |
|---|---|---|
| 1 | Registered QTSP | the legal name from the entry. A changed name shows after the next re-check. |
| 3 | Data service without a source name in the configuration | the authorization server does not start |
| 4 | Request with `authorization_details` | the attributes, and what the QTSP gets to see |
| 5 | Request without `authorization_details` | no attributes and no promise about them |

- **Verification**: test
- **Status**: ready for review

??? note "Source and notes"

    - **Source**: design:
        - eIDAS [article 45e(1)](https://eur-lex.europa.eu/eli/reg/2014/910/oj) ("at the request of the user"), with
          [ETSI TS 119 478](https://www.etsi.org/deliver/etsi_ts/119400_119499/119478/01.01.01_60/ts_119478v010101p.pdf) clause 6.1.3.3, step 7 (informative).
        - The
          [FAPI 2.0 Security Profile](https://openid.net/specs/fapi-security-profile-2_0-final.html),
          to which ETSI clause 6.1.3.1 NOTE 3 refers. The profile asks for an
          informed decision of the end user. Its recommendation is to "provide
          end-users with all necessary information …, including the identity
          of the client and the scope of the authorization".
        - The requirement is also derived. It serves
          [P-13](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/):
          without the name of the QTSP and of the source, the citizen does not
          know what he approves. If he does not see the source, a token for one
          source ([REQ-95](#req-95)) does not help him.
    - **Addressee**: GBO-delivered component: the authorization server.
    - **Related**: [REQ-88](#req-88), [REQ-89](#req-89), [REQ-90](#req-90),
      [REQ-95](#req-95), [REQ-102](#req-102), [REQ-103](#req-103),
      [Q-36](../traceability/open-questions.md#q-36),
      [F-99](../traceability/findings.md#f-99).
    - **Notes**:
        - The page has other texts: why, what the QTSP learns, only this
          request, and where the citizen logs in. These texts are not a
          requirement.
        - The NL Wallet shows the authorization server and not the QTSP,
          because a fixed reader certificate cannot carry a name for each
          QTSP. The page and the purpose in that certificate explain the
          relation ([REQ-102](#req-102)). Wallets validate the registration
          certificate only from August 11, 2028. Until then, the citizen does
          not always see that purpose, and the page explains the relation on
          its own ([F-99](../traceability/findings.md#f-99)).
        - The chosen safeguard is that the server does not start without a
          source name. The data services and source names come from the
          source descriptions.
        - This requirement absorbs the former REQ-96.

## REQ-92: The ASIP asks the source only for the fields of the requested attributes {#req-92}

> An ASIP that queries a source through the chain MUST ask the source
> only for the fields that the requested attributes need. This applies to
> each verify or retrieve request, for the citizen from the access token. The
> ASIP MUST refuse a request with an attribute that the data service does
> not deliver, before it asks the source anything.

| # | Case | Outcome |
|---|---|---|
| 1 | Verify with three attributes and a fragment | one query to the source, with the fields of each attribute once |
| 2 | An attribute outside the catalogue next to a valid attribute | 404, and the ASIP does not ask the source |
| 3 | An attribute for which the ASIP knows no fields | error, and the ASIP does not ask the source |

- **Verification**: test
- **Status**: ready for review

??? note "Source and notes"

    - **Source**: derived. The requirement serves
      [P-02](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/)
      and [D-09](https://ictu.github.io/GBO-PSA/main/ontwerpprincipes/)
      (selective data request). The ASIP is a consumer of the source. If it
      asks more fields than the QTSP needs, it processes data without a
      purpose. [ETSI TS 119 478](https://www.etsi.org/deliver/etsi_ts/119400_119499/119478/01.01.01_60/ts_119478v010101p.pdf) clause 4.3 leaves open how an ASIP
      that is "an intermediary acting on its behalf" queries its source.
    - **Addressee**: GBO-delivered component: the ASIP.

    - **Related**: [REQ-08](authorization.md#req-08),
      [REQ-55](logging-audit.md#req-55), [REQ-60](logging-audit.md#req-60),
      [REQ-64](sources-identity.md#req-64), [REQ-94](#req-94), [Q-38](../traceability/open-questions.md#q-38),
      [ADR 0039](../decisions/0039-asi-source-described-attributes.md).
    - **Notes**:
        - The design uses one query per request. As a result, there is one
          FSC transaction and one decision of the PDP. The BSN is a variable
          and is not in the query text. The source enforces the limit itself
          with its own rule.
        - The source describes which fields belong to an attribute. It does
          this in the `asi` capability of its source metadata. GBO validates
          the description against its attribute catalogue. The open points of
          that direction are in [Q-38](../traceability/open-questions.md#q-38).

## REQ-93: A chain that does not answer is an error, not `Unknown` {#req-93}

> If the ASIP cannot reach the source, or the chain gives a server error,
> the ASIP MUST return 503. If the chain refuses the query, the ASIP MUST
> return 500. An example is a refusal by the PDP of the source. If the ASIP
> cannot read the answer of the source, it MUST also return 500. In all
> these cases, the ASIP MUST NOT return a verification result. This also
> excludes `Unknown`.

| # | Case | Outcome |
|---|---|---|
| 1 | Outway not reachable | 503 |
| 2 | Outway answers with a 5xx (for example 502, source unreachable) | 503 |
| 3 | The PDP of the source refuses (the Inway gives 401) | 500 |
| 4 | The source answers with GraphQL errors, or with something other than JSON | 500 |

- **Verification**: test
- **Status**: ready for review

??? note "Source and notes"

    - **Source**: derived. For verify, the requirement serves
      [PSA S11](https://ictu.github.io/GBO-PSA/main/capabilities/#s11-attesteringsuitgifte). `Unknown` says that the source has no data
      ([ETSI TS 119 478](https://www.etsi.org/deliver/etsi_ts/119400_119499/119478/01.01.01_60/ts_119478v010101p.pdf) REQ-ASIP-6.1.1.2-04). If the ASIP reports a
      failure as `Unknown`, the QTSP gets a wrong verification result. The
      QTSP can then refuse the citizen, or let him fill in the value himself.
      Annex B has no 500 and no 503, so these codes are an addition.
    - **Addressee**: interface agreement: every ASIP. GBO-delivered component:
      the ASIP.

    - **Related**: [REQ-60](logging-audit.md#req-60), [REQ-84](#req-84),
      [REQ-101](#req-101).
    - **Notes**: a refusal by the chain is a fault in the setup
      and not a property of the citizen. Error messages name the
      `Fsc-Transaction-Id` and not the BSN ([REQ-60](logging-audit.md#req-60)).
      If the source has no up-to-date `asi` description, the ASIP also
      gives 503.

## REQ-94: Every ASI response names the one authentic source responsible for it {#req-94}

> Every verify and retrieve response of the ASIP MUST name the ASIP
> (`provider`). If the ASIP is not itself the authentic source, the
> response MUST also name the responsible authentic source
> (`authenticSource`). It MUST name exactly one source. For that reason, an ASIP
> that serves several sources MUST limit each request to one source. An
> attribute of another source MUST give 404, and the ASIP MUST NOT ask
> any source anything.

| # | Case | Outcome |
|---|---|---|
| 1 | Data service with an authentic source behind the ASIP | `provider` and `authenticSource` in every response |
| 2 | Data service of which the ASIP is itself the source | `provider`, no `authenticSource` |
| 3 | Attribute of another data service | 404, and the ASIP asks no source |

- **Verification**: test
- **Status**: ready for review

??? note "Source and notes"

    - **Source**: design:
        - Article 9(4) of Implementing Regulation (EU)
          [2025/1569](https://eur-lex.europa.eu/eli/reg_impl/2025/1569/oj), as Implementing Regulation (EU)
          [2026/1735](https://eur-lex.europa.eu/eli/reg_impl/2026/1735/oj) replaces it. The result "shall … specify the public
          sector body responsible for the authentic source". Where applicable,
          the result specifies instead "the public sector body designated to
          act on behalf of the authentic source".
        - [ETSI TS 119 478](https://www.etsi.org/deliver/etsi_ts/119400_119499/119478/01.01.01_60/ts_119478v010101p.pdf) REQ-ASIP-6.1.1.2-07, -08, and
          REQ-ASIP-6.1.2.2-04 (one `authenticSource`).
        - [PSA S11](https://ictu.github.io/GBO-PSA/main/capabilities/#s11-attesteringsuitgifte). Under S11, the bronhouder stays responsible
          for the law and for the content ("de bronhouder blijft juridisch en
          inhoudelijk verantwoordelijk").
        - [P-10](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/).
    - **Addressee**: interface agreement: every ASIP. GBO-delivered component:
      the ASIP.

    - **Related**: [REQ-83](#req-83), [REQ-84](#req-84), [REQ-95](#req-95),
      [REQ-99](#req-99), [F-89](../traceability/findings.md#f-89), [Q-37](../traceability/open-questions.md#q-37), [Q-38](../traceability/open-questions.md#q-38), [E3](../traceability/standards-feedback.md#e3),
      [ADR 0038](../decisions/0038-asi-data-service-per-source.md).
    - **Notes**: the design has one data service per source
      ([ADR 0038](../decisions/0038-asi-data-service-per-source.md)). Each data service has its own base URL, contract,
      catalogue, and token audience. Whether
      an ASIP for several sources makes GBO an intermediary is [Q-37](../traceability/open-questions.md#q-37).

## REQ-95: An access token is valid only for the source the citizen saw {#req-95}

> An access token MUST be valid only for the authentic source that the
> citizen saw at the authorization ([REQ-91](#req-91)). An authorization
> request or a token request can name no data service, more than one, or an
> unknown one. The authorization server MUST then refuse it with
> `invalid_target`. The ASIP MUST refuse a token for another data service.

| # | Case | Outcome |
|---|---|---|
| 1 | One known `resource` | token with its base URL as `aud` |
| 2 | No `resource`, two, or an unknown one | `invalid_target` |
| 3 | Token request with another `resource` than the one of the code | `invalid_target` |
| 4 | Token for data service A at data service B | 401 `invalid_token` |

- **Verification**: test
- **Status**: ready for review

??? note "Source and notes"

    - **Source**: derived. The requirement serves eIDAS
      [article 45e(1)](https://eur-lex.europa.eu/eli/reg/2014/910/oj) ("at the request of the user") and
      [P-13](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/).
      If a token is also valid for another source, the QTSP verifies data at a
      source that the citizen did not see. [ETSI TS 119 478](https://www.etsi.org/deliver/etsi_ts/119400_119499/119478/01.01.01_60/ts_119478v010101p.pdf) does not
      specify the reach of a token for each data service.
    - **Addressee**: GBO-delivered component: the authorization server and
      the ASIP.
    - **Related**: [REQ-86](#req-86), [REQ-87](#req-87), [REQ-91](#req-91),
      [REQ-94](#req-94), [REQ-99](#req-99), [REQ-103](#req-103), [F-89](../traceability/findings.md#f-89),
      [ADR 0038](../decisions/0038-asi-data-service-per-source.md).
    - **Notes**: the design allows exactly one `resource` for each
      authorization ([ADR 0038](../decisions/0038-asi-data-service-per-source.md)). As a result, a QTSP that needs
      attributes of two sources authorizes twice, with two interactions of the
      citizen. RFC 8707 §2.2 allows more resources in one authorization, with
      a token for each resource.

## REQ-99: The ASIP provides a discovery record for each attribute and data service, with a path to endpoint, contract, and authorization server {#req-99}

> For every data service, the ASIP MUST provide a `dataService` record
> according to ETSI TS 119 478 clause 5.3.3. It MUST provide one record for
> each attribute that the data service delivers. The record holds these
> items: the identifier of the attribute (`attributeIdentifier`), the
> endpoint of the data service (`endpointURI`), its contract
> (`endpointDescription`), and the provider (`provider`). The contract MUST
> name the same endpoint as server. The contract MUST also name the
> metadata of the authorization server ([REQ-100](#req-100)). From the record, a
> QTSP can then verify or retrieve without prior knowledge of the
> addresses of the ASIP.

| # | Case | Outcome |
|---|---|---|
| 1 | Data service `brp` with three attributes | three records, each with endpoint, contract, provider, and country. The records conform to the ETSI schema. |
| 2 | Record → contract | `servers` is the endpoint of the record. The contract names the metadata of the authorization server. |
| 3 | Unknown data service | no records, 404 |

- **Verification**: test
- **Status**: draft

??? note "Source and notes"

    - **Source**: design:
        - [ETSI TS 119 478](https://www.etsi.org/deliver/etsi_ts/119400_119499/119478/01.01.01_60/ts_119478v010101p.pdf) clause 5.3.3, REQ-DIP-5.3.3-03 (the content
          of the record). ETSI puts this requirement on the DIP.
        - ETSI figure 3, steps 2 to 5. In these steps, the QTSP finds the data
          service through the Discover Interface.
        - The requirement is also derived. It serves
          [PSA S11](https://ictu.github.io/GBO-PSA/main/capabilities/#s11-attesteringsuitgifte) and
          [P-11](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/):
          without a record, a QTSP finds no Dutch data service for an
          attribute. S11 asks for the connection to relevant trusted lists
          and catalogues ("aansluiting op relevante vertrouwenslijsten
          en catalogi").
    - **Addressee**: GBO-delivered component: the ASIP. Interface agreement:
      the record and the contract.
    - **Related**: [REQ-94](#req-94), [REQ-95](#req-95), [REQ-100](#req-100),
      [F-89](../traceability/findings.md#f-89), [Q-67](../traceability/open-questions.md#q-67).
    - **Notes**:
        - How the records get into the Data Service Directory of OOTS, and who
          registers them, is open ([Q-67](../traceability/open-questions.md#q-67)).
        - The provider carries no `identifiers`.
          REQ-DIP-5.3.3-03-04-04 is only a recommendation, and there is no EU
          identifier type for an OIN.
        - The search of a QTSP through the Discover Interface is behavior of
          the QTSP itself (clause 5) and is no requirement on GBO.
        - The reference QTSP refuses a request with attributes of two data
          services before it contacts the authorization server. The reason is
          that a token is valid for one data service ([REQ-95](#req-95)).

## REQ-100: A data service contract names its authorization-server metadata at the location RFC 8414 prescribes {#req-100}

> The contract of a data service MUST name the URL of the metadata of its
> authorization server. That URL MUST be the location that RFC 8414 §3.1
> prescribes for the issuer: the suffix
> `/.well-known/oauth-authorization-server` between host and path of the
> issuer.

| # | Case | Outcome |
|---|---|---|
| 1 | Issuer `https://host` | `https://host/.well-known/oauth-authorization-server` |
| 2 | Issuer with path `https://host/issuer1` | `https://host/.well-known/oauth-authorization-server/issuer1` |

- **Verification**: test
- **Status**: draft

??? note "Source and notes"

    - **Source**: design:
        - [ETSI TS 119 478](https://www.etsi.org/deliver/etsi_ts/119400_119499/119478/01.01.01_60/ts_119478v010101p.pdf) REQ-DIP-5.3.3-03-02-01. The contract "shall
          specify the corresponding metadata of the OAuth 2.0 based
          authorization server".
        - [RFC 8414](https://www.rfc-editor.org/rfc/rfc8414) §3.1 and §3.3.
        - [PSA S11](https://ictu.github.io/GBO-PSA/main/capabilities/#s11-attesteringsuitgifte), which names ETSI TS 119 478 V1.1.1 for the
          setup of the ASI provider ("ETSI TS 119 478 V1.1.1 voor de inrichting van
          de ASI-provider").
    - **Addressee**: interface agreement: the contract of every ASIP.
      GBO-delivered component: the ASIP.
    - **Related**: [REQ-99](#req-99), [F-91](../traceability/findings.md#f-91), [Q-39](../traceability/open-questions.md#q-39),
      [Q-67](../traceability/open-questions.md#q-67), [E1](../traceability/standards-feedback.md#e1).
    - **Notes**: the extension `x-oauth-authorization-server` in the `oauth2`
      security scheme is a design choice. GBO chose this name itself, because
      ETSI gives no field ([E1](../traceability/standards-feedback.md#e1)). Until [Q-39](../traceability/open-questions.md#q-39) has a decision,
      each ASIP chooses for itself. RFC 8414 §3.3 already requires the client
      to check the `issuer` in the metadata against the URL. The reference
      QTSP does exactly this.

## REQ-101: A retrieve for which the source lacks a requested attribute is not found and gives no partial result {#req-101}

> If the source has no value for a requested attribute, the ASIP MUST
> answer a retrieve request with 404, with the attribute in the reason. A
> retrieve MUST NOT give a partial result: a 200 MUST contain every
> requested attribute. Verify still gives `Unknown` ([REQ-84](#req-84)).

| # | Case | Outcome |
|---|---|---|
| 1 | The source has a value for every requested attribute | 200 with every attribute, sealed |
| 2 | The source has no value for one attribute, also next to an attribute with a value | 404 without a seal. The reason names the attribute. |
| 3 | Attribute not in the catalogue of the data service | 404 ([REQ-94](#req-94)) |
| 4 | Verify, the source has no value | `Unknown` ([REQ-84](#req-84)) |

- **Verification**: test
- **Status**: ready for review

??? note "Source and notes"

    - **Source**: design. The source is [ETSI TS 119 478](https://www.etsi.org/deliver/etsi_ts/119400_119499/119478/01.01.01_60/ts_119478v010101p.pdf)
      REQ-ASIP-6.1.2.2-06 ("404 … at least one of the requested attributes …
      was not found") and -02-01 ("one or more attribute objects"). GBO reads
      these requirements so that no value in the source also counts as not
      found.
    - **Addressee**: interface agreement: every ASIP. GBO-delivered component:
      the ASIP.
    - **Related**: [REQ-84](#req-84), [REQ-90](#req-90), [REQ-93](#req-93),
      [REQ-94](#req-94).
    - **Notes**: a missing value also tells something about the person, for
      example that he has no Dutch address. The citizen authorized the
      request himself ([REQ-90](#req-90)).

## REQ-102: The authorization server identifies the citizen with the EUDI wallet through OpenID4VP and asks only the PID attributes in its registration {#req-102}

> The authorization server of the ASI MUST be able to identify the citizen
> with the EUDI wallet through OpenID4VP. It MUST act as a registered
> wallet relying party of its own, and ask only the PID attributes that
> are in its registration. The PID MUST come from a trusted PID issuer and
> contain a BSN. A presentation of another type, or without a BSN, MUST
> NOT lead to an identification.

| # | Case | Outcome |
|---|---|---|
| 1 | PID `urn:eudi:pid:nl:1` with BSN, from a trusted issuer | identified. The BSN and the PID attributes go into the token ([REQ-86](#req-86)). |
| 2 | PID without BSN, another type, another query ID, or no presentation | not identified |
| 3 | Return on the same device with the session of another browser, or without a valid nonce | not identified |
| 4 | Verifier not reachable | means not available. The transaction stays ([REQ-90](#req-90)). |

- **Verification**: test
- **Status**: ready for review

??? note "Source and notes"

    - **Source**: design:
        - [ETSI TS 119 478](https://www.etsi.org/deliver/etsi_ts/119400_119499/119478/01.01.01_60/ts_119478v010101p.pdf) REQ-AZSP-6.1.3.1-02 and -03 ("with the
          EUDI-Wallet using the OpenID4VP protocol"), and clause 6.1.3.3,
          steps 8 to 10.
        - [eIDAS](https://eur-lex.europa.eu/eli/reg/2014/910/oj) article 5b(1) to (3). The relying party is registered
          and asks no other data than the registered data.
        - Implementing Regulation (EU) [2025/848](https://eur-lex.europa.eu/eli/reg_impl/2025/848/oj) article 8.
        - [PSA S11](https://ictu.github.io/GBO-PSA/main/capabilities/#s11-attesteringsuitgifte), which names OpenID4VP for presentation or
          verification where relevant ("OpenID4VP voor presentatie of verificatie
          waar relevant").
    - **Addressee**: GBO-delivered component: the authorization server of the
      ASI.
    - **Related**: [REQ-86](#req-86), [REQ-90](#req-90), [REQ-91](#req-91),
      [F-93](../traceability/findings.md#f-93), [F-94](../traceability/findings.md#f-94), [Q-36](../traceability/open-questions.md#q-36).
    - **Notes**:
        - The verifier checks the signature of the issuer and the binding to
          the wallet. The choice of verifier is free.
        - The reader certificate of the NL Wallet carries the registration
          (purpose and allowed attributes).
        - The NL PID has no place of birth ([F-94](../traceability/findings.md#f-94)).
        - The wallet shows the authorization server and not the QTSP. The
          purpose in the registration explains the relation
          ([REQ-91](#req-91)).
        - Which means come next to the wallet is [Q-36](../traceability/open-questions.md#q-36).
        - Whether a PID with an unknown revocation status, or a revoked PID,
          can lead to an identification is open
          ([Q-36](../traceability/open-questions.md#q-36)).

## REQ-103: An authorization can be bound to the requested attributes, and the ASIP then processes only those attributes {#req-103}

> An authorization request can name the attributes that the QTSP wants to
> verify or retrieve. The authorization server of the ASI MUST then check
> that these attributes belong to exactly the data service and the
> operations of the request. It MUST refuse an invalid list, show the
> attributes to the citizen, and put them unchanged in the access token.
> If the token carries such a list, the ASIP MUST refuse a request that
> names an attribute outside the list.
>
> A policy under article 9(5) of Implementing Regulation 2025/1569 can
> make the list mandatory
> ([Q-33](../traceability/open-questions.md#q-33)). Without such a policy,
> the authorization server MUST treat a request without a list as an
> authorization per operation according to ETSI TS 119 478. The catalogue
> of the data service is then the limit.

| # | Case | Outcome |
|---|---|---|
| 1 | No list | authorization per operation, a page without attributes, and a token without a list. The ASIP allows every attribute from the catalogue. |
| 2 | No list, list made mandatory | `invalid_request` |
| 3 | The list is empty, of an unknown type, or for another data service. Or the list has other operations than the scope, no attributes, or invalid or duplicate attributes. | `invalid_request` |
| 4 | Valid list | attributes on the page and unchanged in the token |
| 5 | Token with a list, and the request names another attribute | 401 `insufficient_scope`. The reason names the attribute. |

- **Verification**: test
- **Status**: draft

??? note "Source and notes"

    - **Source**: design:
        - Implementing Regulation (EU) [2025/1569](https://eur-lex.europa.eu/eli/reg_impl/2025/1569/oj) article 9(5). A member
          state can impose access control.
        - [ETSI TS 119 478](https://www.etsi.org/deliver/etsi_ts/119400_119499/119478/01.01.01_60/ts_119478v010101p.pdf) clause 6.1.3.2 binds only for each operation
          ([F-95](../traceability/findings.md#f-95)).
        - The requirement is also derived. It serves
          [PSA S11](https://ictu.github.io/GBO-PSA/main/capabilities/#s11-attesteringsuitgifte) and
          [P-02](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/).
          Under S11, issuance, verification, and retrieval use appropriate
          authentication, authorization, and logging ("uitgifte, verificatie
          en retrieval gebruiken passende authenticatie, autorisatie en
          logging").
          Without a binding, the QTSP can ask every attribute from the
          catalogue with the same token, also when the citizen approved
          something else.
    - **Addressee**: GBO-delivered component: the authorization server and
      the ASIP. Interface agreement: with the QTSP.
    - **Related**: [REQ-86](#req-86), [REQ-87](#req-87), [REQ-91](#req-91),
      [F-95](../traceability/findings.md#f-95), [Q-33](../traceability/open-questions.md#q-33), [E5](../traceability/standards-feedback.md#e5),
      [ADR 0042](../decisions/0042-asi-attribute-token-binding.md).
    - **Notes**: the list is a design choice. It is one RFC 9396
      `authorization_details` of the provisional type
      `https://gbo.example/authorization-details/authentic-source-attributes`.
      It has these fields:
        - `locations`, equal to `resource`
        - `actions`, equal to the scope
        - `attribute_identifiers`, with 1 to 50 unique https URIs

        Only parties that know that type can use the binding. A QTSP that
        implements only ETSI connects without a list. Whether the Netherlands imposes the binding is [Q-33](../traceability/open-questions.md#q-33). ETSI does
        not provide the binding ([E5](../traceability/standards-feedback.md#e5)).

## REQ-112: The ASIP offers the clause 6.1 interface {#req-112}

> The ASIP MUST offer the interface of ETSI TS 119 478 clause 6.1: verify
> and retrieve over HTTP, with authorization according to OAuth 2.0. Until
> [Q-64](../traceability/open-questions.md#q-64) decides otherwise, the ASIP does not offer the interface of
> clause 6.2 (ISO 15000).

| # | Case | Outcome |
|---|---|---|
| 1 | Verify over HTTP with a valid OAuth 2.0 token | answered as clause 6.1 prescribes |
| 2 | Retrieve over HTTP with a valid OAuth 2.0 token | answered as clause 6.1 prescribes |
| 3 | A request without a valid OAuth 2.0 token | refused |
| 4 | A request on the ISO 15000 interface of clause 6.2 | not offered |

- **Verification**: test
- **Status**: draft

??? note "Source and notes"

    - **Source**: design:
        - [ETSI TS 119 478](https://www.etsi.org/deliver/etsi_ts/119400_119499/119478/01.01.01_60/ts_119478v010101p.pdf) REQ-ASIP-4.3-04. The ASIP chooses clause 6.1,
          clause 6.2, or both.
        - Annex IV of Implementing Regulation (EU) [2026/1735](https://eur-lex.europa.eu/eli/reg_impl/2026/1735/oj). For verify,
          it designates clause 6.1.1, or 6.2.3, or both.
        - The section on agreements and standards ("Afspraken en
          standaarden") of [PSA S11](https://ictu.github.io/GBO-PSA/main/capabilities/#s11-attesteringsuitgifte). It names ETSI TS 119 478 V1.1.1
          for the setup of the ASI provider ("ETSI TS 119 478
          V1.1.1 voor de inrichting van de ASI-provider").
    - **Addressee**: GBO-delivered component: the ASIP. Interface agreement.
    - **Related**: [F-80](../traceability/findings.md#f-80), [Q-64](../traceability/open-questions.md#q-64),
      [ADR 0037](../decisions/0037-asi-oauth-front-door.md).
    - **Notes**: this requirement is a choice within REQ-ASIP-4.3-04. The
      [profile](#asi-profile) records it. [Q-64](../traceability/open-questions.md#q-64) asks whether clause 6.2
      becomes necessary later, also for deferred responses.

## REQ-113: Fuzzy matching only on free text, with documented rules {#req-113}

> An ASIP that supports fuzzy matching (REQ-ASIP-6.1.1.1-10) MUST apply it
> only to free text, such as names and address lines. It MUST NOT apply it
> to dates, codes, and numbers. It MUST publish the rules that it applies. A
> QTSP then knows when it can get `MatchWithVariation`.

| # | Case | Outcome |
|---|---|---|
| 1 | A name that differs only in case, diacritics, hyphens, or white space | `MatchWithVariation` |
| 2 | A date or code that differs only in this way, for example `1990-01-01` and `1990 01 01` | `NoMatch`. For codes, see the notes. |

- **Verification**: test
- **Status**: draft

??? note "Source and notes"

    - **Source**: design. The source is [ETSI TS 119 478](https://www.etsi.org/deliver/etsi_ts/119400_119499/119478/01.01.01_60/ts_119478v010101p.pdf)
      REQ-ASIP-6.1.1.1-10. It leaves fuzzy matching free. It names
      differences in transliteration, spaces, hyphens, and compounding "and
      similar orthographic variations". These differences fit text and do not
      fit a date or a code. ETSI prescribes no rules, and this requirement
      makes that stricter.
    - **Addressee**: interface agreement: every ASIP that offers fuzzy
      matching.
    - **Related**: [REQ-84](#req-84), [REQ-85](#req-85), [Q-38](../traceability/open-questions.md#q-38),
      [Q-70](../traceability/open-questions.md#q-70) (normalization for each kind of value),
      [ADR 0039](../decisions/0039-asi-source-described-attributes.md).
    - **Notes**:
        - The source metadata give each attribute a value schema
          (`value_schema`). The JSON Schema `format` in it marks a value that
          is not free text, such as a date.
        - A code has no `format`. How the ASIP tells a code apart from free
          text is open
          ([Q-70](../traceability/open-questions.md#q-70)).
        - Normalization rules (ICAO Doc 9303, diacritics, hyphens, white
          space, case) are not a requirement.

## REQ-114: A request on behalf of another person gets 501 {#req-114}

> Until [Q-65](../traceability/open-questions.md#q-65) decides otherwise, the ASIP MUST NOT support verify and
> retrieve requests on behalf of another subject (`mandate`). It MUST
> answer them with 501, without asking the source anything.

| # | Case | Outcome |
|---|---|---|
| 1 | Verify with `mandate` | 501, and the ASIP does not ask the source |
| 2 | Retrieve with `mandate` | 501, and the ASIP does not ask the source |
| 3 | Malformed request with `mandate` | 400 comes first |

- **Verification**: test
- **Status**: draft

??? note "Source and notes"

    - **Source**: design. The source is [ETSI TS 119 478](https://www.etsi.org/deliver/etsi_ts/119400_119499/119478/01.01.01_60/ts_119478v010101p.pdf)
      REQ-ASIP-6.1.1.1-12, which leaves support of `mandate` free. The 501
      then follows from REQ-ASIP-6.1.1.1-13. ETSI leaves the content of
      `mandate` outside the specification (NOTE 3).
    - **Addressee**: GBO-delivered component: the ASIP. Interface agreement.
    - **Related**: [REQ-112](#req-112),
      [PSA S04](https://ictu.github.io/GBO-PSA/main/capabilities/#s04-organisatie-authenticatie-vertrouwensstelsel)
      (representation), [Q-65](../traceability/open-questions.md#q-65).
    - **Notes**: this requirement is a choice within REQ-ASIP-6.1.1.1-12. The
      [profile](#asi-profile) records it. [Q-65](../traceability/open-questions.md#q-65) asks whether representation
      becomes necessary later, and where the evidence then comes from.

## REQ-115: The ASIP verifies attribute fragments {#req-115}

> The ASIP MUST support the verification of attribute fragments
> (REQ-ASIP-6.1.1.1-07, -08). The contract of every data service MUST
> describe which JSONPath expressions (RFC 9535) the ASIP accepts for a
> fragment.

| # | Case | Outcome |
|---|---|---|
| 1 | Fragment with an expression from the supported subset | `Match`, `MatchWithVariation`, or `NoMatch` |
| 2 | Expression that selects nothing in the source value | `Unknown` |
| 3 | Expression outside the subset | 400. There is no decision whether this must be 400 or 501. |

- **Verification**: test
- **Status**: draft

??? note "Source and notes"

    - **Source**: design. [ETSI TS 119 478](https://www.etsi.org/deliver/etsi_ts/119400_119499/119478/01.01.01_60/ts_119478v010101p.pdf) leaves fragments free
      (REQ-ASIP-6.1.1.1-08-01). If the ASIP does not support fragments, it
      gives 501 (REQ-ASIP-6.1.1.1-09). With fragments, a QTSP can have one
      part of an attribute verified without sending the rest. An example is
      the town of an address.
    - **Addressee**: GBO-delivered component: the ASIP. Interface agreement.
    - **Related**: [REQ-112](#req-112), [REQ-113](#req-113).
    - **Notes**:
        - The choice of subset is a choice for the contract and is no
          requirement.
        - There is no decision whether an expression that the ASIP does not
          support gives 400 or 501.

## Removed numbers

These requirement numbers are no longer in use:

- REQ-96: merged into [REQ-91](#req-91) (the request page names the source).
- REQ-98: removed. The content of rule ASI0001 follows from
  [REQ-48](authorization.md#req-48), [REQ-74](authorization.md#req-74),
  [REQ-97](authorization.md#req-97), [REQ-79](pseudonymization.md#req-79),
  and [REQ-17](authorization.md#req-17).
- REQ-104: removed. The QTSP identifies the citizen itself, as a duty of
  the QTSP under ETSI and eIDAS ([REQ-88](#req-88)). See also
  [F-93](../traceability/findings.md#f-93) and [Q-40](../traceability/open-questions.md#q-40).
- REQ-105: removed. The QTSP issues an attestation only to the citizen
  that it identified, as a duty of the QTSP under ETSI and eIDAS
  ([REQ-88](#req-88)).

