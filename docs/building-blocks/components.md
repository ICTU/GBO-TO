# Component catalog

This catalog is the lowest zoom level of the building block view. It lists
the components of the design with their responsibilities. External roles
are in the catalog where a GBO component depends on them.

To read the design from the top down, start at the
[overview](index.md). It shows GBO Basis and the channels that GBO Basis
feeds, and each block there zooms in to this catalog.

## All components in one view

```mermaid
graph TB
    subgraph CONSUMERS["Consumers"]
        CONS[Consumer application]
        INTG[Integrator]
    end

    subgraph CONSENT["Consent chain (DvTP)"]
        PORTAL["Consent portal<br/>frontend + backend"]
        CREG[Consent register]
    end

    subgraph AUTHZ["Authorization chain"]
        PDP["OpenFTV PDP<br/>FTV GraphQL mapper + OPA/Rego"]
        POL["Policy set<br/>engine, consent PIP, rules"]
        ADM[Admission register]
    end

    subgraph FSCG["FSC group (per organization)"]
        DIR[Directory]
        MGR[Manager]
        OUT[Outway]
        IN["Inway (PEP)"]
        TXLOG[Txlog API]
    end

    subgraph SRC["Bronhouder (per source)"]
        SIDE[Source gateway]
        DEC[Decryption component]
        GQL[GraphQL source API]
        META["Source metadata<br/>/.well-known/gbo"]
    end

    subgraph EUDI["EUDI chain"]
        ADP[EUDI adapter]
        ISS["Issuance server<br/>(nl-wallet)"]
        REC[Source reconciler]
    end

    REG[("Source registry")]

    subgraph ASI["ASI chain"]
        ASIP[ASIP]
        AZSP[ASI authorization server]
        WV[Wallet verifier]
    end

    subgraph AUDIT["Audit records"]
        ADL[("ADL<br/>decision records")]
        LDV[("LDV logbooks<br/>per controller")]
    end

    BSNK[BSNk PP]

    CONS --> OUT
    INTG -->|delegated grant| OUT
    PORTAL --> CREG
    PORTAL -->|at consent and refresh| BSNK
    PORTAL -.->|parties, mandates| ADM
    OUT --> IN
    IN -->|AuthZEN| PDP
    MGR -->|AuthZEN contract decision| PDP
    PDP --- POL
    PDP -->|JWKS| CREG
    PDP -.->|status list, at a set<br/>interval over FSC| CREG
    PDP -.->|client list| CONSENT
    PDP --> ADL
    IN --> SIDE
    SIDE --> DEC
    SIDE --> GQL
    ISS --> ADP
    ADP --> OUT
    REC -->|over FSC| META
    REC --> REG
    ADP --> REG
    ASIP -->|reader role| REG
    ASIP -->|own Outway| OUT
    ASIP -.->|keys via metadata| AZSP
    AZSP --> WV
    SIDE -.-> LDV
    CREG -.-> LDV

--8<-- "mermaid/classes.mmd"
    class CONS,INTG,BSNK ext
    class PORTAL,CREG dvtp
    class PDP,POL,DIR,MGR,OUT,IN,SIDE,DEC basis
    class ADM,REG,ADL,LDV,TXLOG store
    class GQL,META source
    class ADP,ISS,REC,ASIP,AZSP,WV eudi
```

Three routes are detailed: the DvTP query under consent, EUDI issuance,
and ASI verification for QTSPs. The SDG-OOTS adapter is an outline and is
not in this view ([ADR-0020](../decisions/0020-as4-bridge-for-oots.md)).
The QTSP and the Discover Interface are external roles. The
[context view](../context.md) shows them.

The fetch of the status list is one edge in the diagram. It runs from the
PDP's own Outway to the register's Inway, as the FSC service
`consent-status`, apart from any request
([ADR-0051](../decisions/0051-client-proof-per-source-status-list.md)). The
dotted LDV edges stand for every component that writes processing records
([Level 2: logging and audit](#level-2-logging-and-audit)).

## Level 2: authorization chain

The authorization chain has the following components:

| Component | Responsibility |
|---|---|
| OpenFTV PDP | Decides every data request and every FSC contract submission. The design uses OpenFTV with the GBO FTV GraphQL mapper ([ADR-0013](../decisions/0013-pdp-request-mapper.md)). The mapper is not part of OpenFTV ([R13](../risks.md#r13)). The PDP offers AuthZEN 1.0 evaluation over HTTPS. It writes one ADL record per evaluation. It does not decide without its ADL store. |
| FTV GraphQL mapper | Implements the mapping function of the FTV GraphQL profile (`ftv-graphql/0.1`). It parses the raw body and resolves parent types from the bundled schema of the FSC service in the access token. It returns the field list with arguments as the source executes them, or `COVERAGE_UNVERIFIABLE` with a subcode. It accepts only queries. For any other operation it returns `OPERATION_NOT_SUPPORTED`. It applies fixed limits to body size, depth, and the number of field records. It verifies no token, reads no flow, and calls no external service. |
| Bundled schemas and pins | One directive-free schema per FSC service. The policy bundle pins the digest of each schema. The policy denies an evaluation against another schema (`SCHEMA_MISMATCH`). A drift check compares the bundled schemas with the source schemas. |
| Policy entrypoint | Allows the source-metadata fetch for known peers, on the metadata services only. It sends every other request to the rule engine. It passes only `allow` and the consumer's reason code to OpenFTV. |
| Rule engine | Selects the regime from the evidence. If the request carries a consent token, the regime is consent. Without a token, the regime is PID. The engine binds a field to the rules of that regime that serve the FSC service and name the field key. It denies a field that no rule covers (`NO_APPLICABLE_RULE`). The first bound rule without a reason grants the field. In the consent regime, the engine compares the consumer and the integrator in the proof with the parties of the FSC call. It returns a coarse reason code to the consumer and keeps the per-field codes for the operator. |
| Request reader | Reads the field list, the arguments, the caller, the represented party, and the time from the input. It does no checks. |
| Consent PIP | Verifies the consent token in policy: ES256 signature, issuer, audience, type, validity with a bounded clock skew, and required claims. It fetches the JWKS directly from the register and caches it for a bounded time. It checks the status in the PDP's own copy of the status list. The PDP fetches that list over FSC at a set interval, through its own Outway. If the copy is too old, the PDP denies. Every failure has its own reason code. The engine copies the resolved consent into its response. |
| Authorization rules | Plain-Rego rules, listed in the next table. Each rule names its regime, its FSC services, and its fields. It also states its own reasons to deny. |
| Contract acceptance policy | Decides whether a provider's FSC Manager signs a submitted contract. It accepts grant types service connection and delegated service connection. It applies eight ordered refusal codes, from `NOT_AN_AUTOSIGN_REQUEST` to `DELEGATION_NOT_REGISTERED`. For DvTP, it uses the client list that the consent facility signs for the source. For EUDI and ASI, it uses the actor lists. It keeps a missing list (`ADMISSION_REGISTER_UNAVAILABLE`) apart from a missing entry (`PARTY_NOT_IN_REGISTRY`). |
| Admission register (toelatingsregister) | Holds the admitted participants: bronhouders, GBO system participants (EDI issuer, PDP, ASIP), and consumers. Each entry has `active` and the registered services. The register also holds the integrator mandates. Only the consent facility reads it. The facility derives the status of a proof and the client list of each source from it. The register deactivates an entry and never deletes it. It records every change of an entry ([REQ-123](../requirements/admission.md#req-123)). |

The PID regime has no positive evidence of its own. A request without a
consent token enters it ([F-70](../traceability/findings.md#f-70)). For this
reason, the PID rules admit only named actors. These actor lists must stay
apart from the consent consumers. The examples in this TO use five rules:

| Rule | Regime | Services | What it grants | Own deny reasons |
|---|---|---|---|---|
| DVT0001 | consent | `bri` | Income declaration fields under consent | consent codes, `SCOPE_NOT_ALLOWED`, `CONSTRAINT_MISMATCH`, `YEAR_NOT_COVERED` |
| LVG0001 | consent | `lvg` | Ownership check at LVG, scope `lvg:vbo:eigendom` | consent codes, `SCOPE_NOT_ALLOWED`, `CONSTRAINT_MISMATCH` |
| EUD0001 | pid | `bri` | Income statement (inkomensverklaring) to the wallet, per tax year | `PID_NOT_PRESENT`, `ACTOR_NOT_ALLOWED`, `YEAR_NOT_ALLOWED` |
| EUD0002 | pid | `brp` | Death certificate ("akte van overlijden") to the wallet | `PID_NOT_PRESENT`, `ACTOR_NOT_ALLOWED` |
| ASI0001 | pid | `brp` | Fields of the Personal Records Database (BRP) behind the ASI attributes, for the ASIP only | `PID_NOT_PRESENT`, `ACTOR_NOT_ALLOWED` |

The EUDI rules share one actor list, `designated_issuers`. The consent
rules share one set of consent checks.

### Rule shape

A rule is plain Rego. It declares what it covers and states its reasons to
deny. If a rule has no deny reason for a field, it grants that field.
`box2Inkomen` and `box3Inkomen` are not in `covers_fields`, so the engine
denies them under consent. This excerpt from DVT0001 shows the shape of a
rule:

```rego
rule_id := "DVT0001"
regime := "consent"
services := {"bri"}

covers_types := {"Bedrag"}
covers_fields := {
	"Query.ingeschrevenPersoon",
	"IngeschrevenPersoon.heeftBelastingjaarAangifte",
	"AangifteIH.verzamelinkomen",
	"AangifteIH.box1Inkomen",
	# ... scalar fields of the declaration
}

deny contains helper.consent_invalid_reason if not helper.consent_verified
deny contains "CONSENT_WITHDRAWN" if not helper.consent_active
deny contains "CONSENT_ACTOR_MISMATCH" if not helper.consent_given_to_caller
deny contains "SCOPE_NOT_ALLOWED" if not income_scope_granted

# The subject must be the identity placeholder, not a literal BSN.
deny_field[i] contains "CONSTRAINT_MISMATCH" if {
	some i, f in lib.fields
	lib.key(f) == "Query.ingeschrevenPersoon"
	not helper.names_consent_citizen(f, "bsn", {lib.identity_placeholder})
}
```

[Authorization](../concepts/authorization.md) explains regime selection, rule
binding, and the two layers of reason codes. The decisions are in
[ADR-0002](../decisions/0002-opa-rego-authzen.md),
[ADR-0009](../decisions/0009-closed-world-rules.md),
[ADR-0013](../decisions/0013-pdp-request-mapper.md),
[ADR-0015](../decisions/0015-contract-acceptance-by-policy.md), and
[ADR-0031](../decisions/0031-regime-from-evidence.md).

## Level 2: consent chain

The consent chain has the following components:

| Component | Responsibility |
|---|---|
| Consent portal (toestemmingsportaal) frontend | The citizen UI. The citizen logs in with DigiD through MijnOverheid ([Q-50](../traceability/open-questions.md#q-50)). The UI has one toggle per data set, a consent overview, and revocation. It starts from a reference (`client_id`, `request_uri`), shows what the backend resolves, and follows the return that the backend decides ([ADR-0045](../decisions/0045-pushed-consent-request.md)). |
| Consent portal backend | Answers the pushed request and the token requests of a consumer. It checks the consumer, the integrator, and the service against the admission register. It keeps the BSN away from the register and the consumer. It never sends a BSN to the register. It derives `subject_ref` as a keyed HMAC of the BSN, with a key version. It activates a citizen at BSNk once and stores PI and PP in the register. At each consent and at each refresh, it reads the BSN authorization list and has BSNk transform the values ([ADR-0047](../decisions/0047-consent-proof-lifetime.md)). Every configured source gets a VP. Only a source on the list also gets a VI. |
| Consent register (toestemmingsregister) | Stores consent records: `subject_ref`, client, consumer, service, scopes per source, purpose (`use_case`), validity, and status. It also stores the portal's PI and PP per `subject_ref` (route D, [ADR-0040](../decisions/0040-route-d-citizen-recognition.md)). It stores no BSN, no VI, and no VP. Of a refresh token, it keeps only a hash. It signs a consent proof for each source and serves the JWKS. A separate listener serves only the signed status list, published as the FSC service `consent-status`. The register keeps its records and its signing key in a persistent store. |
| Consent proof | ES256 JWT for one source, type `gbo-consent+jwt`. Claims: `consent_id`, `encrypted_subject`, `authorization_details` (the service and its scopes at this source), `client_id`, `azp`, `dienstverlener_oin`, `act.sub` (the integrator), `valid_until`, `exp`, `status` (the position in the status list), `iss`, `aud` (the source), `iat`, `nbf`, `jti`. `exp` is the earlier of the issue time plus the proof lifetime, and `valid_until`. `encrypted_subject` holds a `pseudonym` for the source. For a source on the BSN authorization list, it also holds an `identity`. Each value has a `key_set_version`. `dienstverlener_oin` holds the consumer's FSC Peer ID ([Q-68](../traceability/open-questions.md#q-68)). |

The consumer holds no citizen identifier. Its query names the subject with
the placeholder `consent:identity` or `consent:pseudonym`. The source
gateway replaces the placeholder after the allow decision (see the next
section).
[Consent](../concepts/consent.md) explains the record and its lifecycle.
[Pseudonymization](../concepts/pseudonymization.md) explains the values. The
decisions are [ADR-0032](../decisions/0032-consent-proof.md),
[ADR-0047](../decisions/0047-consent-proof-lifetime.md), and
[ADR-0051](../decisions/0051-client-proof-per-source-status-list.md).

## Level 2: bronhouder {#level-2-bronhouder}

The bronhouder runs the following components:

| Component | Responsibility |
|---|---|
| GraphQL source API | The query endpoint of the source. Sources identify a citizen by BSN. The examples in this TO use three sources. Service `bri` is a Belastingdienst profile with income declarations per year. Service `brp` is a BRP profile with the personal record (persoonslijst) and the death certificate view. Service `lvg` is an LVG profile for the LVG pilot (`vbo(bsn, vboId) { vboId }`). |
| Source gateway | Source-owned gateway between the Inway and the API, one instance per source. Its behavior depends on the presence of a consent token. With a token, it takes the value for its own OIN from `encrypted_subject` and has the decryption component read it. It checks that the value names its own OIN. Then it replaces the placeholder. It refuses a literal subject under a token. Without a token, it passes the request through. It accepts only the transport shape the PDP judged: `POST`, one path, no query string. |
| Decryption component | Reads a VI or VP with the source's own keys. It calls no other service, so there is no BSNk call at query time. Each source has its own decryption component and its own OIN. |
| Source metadata endpoint | Serves the source-owned description at `/.well-known/gbo` over a separate FSC metadata service. |

Only the source Inways can reach the source gateway
([REQ-81](../requirements/pseudonymization.md#req-81)). Because of this
network isolation, every request at the gateway comes after a PDP
decision. For this reason, the gateway does not verify the token again
([ADR-0033](../decisions/0033-gateway-decrypts-after-allow.md),
[F-79](../traceability/findings.md#f-79)). The
[deployment view](../deployment.md#deployment-units-and-network-zones) shows the
network zones.

### Source metadata document

A source describes its own products in one JSON document. It serves the
document at `/.well-known/gbo`. For a source without an endpoint, an
operator supplies it through the `file` transport. GBO validates the
document against the schema `urn:gov:nl:gbo:schema:gbo-source-metadata:1`.

GBO holds no catalog of sources, years, or schemas. This document is the
catalog, and the source owns it ([ADR-0016](../decisions/0016-source-owned-metadata.md)). The document
format is a proposal for the open PSA decision on S10.

The document has the following fields:

| Field | Content |
|---|---|
| `schema_version` | `1.0` or `1.1`. Version 1.1 adds `capabilities.asi`. |
| `source_oin`, `version`, `issued_at`, `expires_at` | Envelope. `source_oin` must match the OIN in the certificate set. `version` must increase. GBO refuses a validity of less than one hour. |
| `capabilities.eudi` | `version` and `attestations[]`, one entry per attestation type. |
| `type_id`, `type_version` | Identity of the attestation type. With the source ID they form the VCT path `/types/{source-id}/{type-id}/v{n}`. |
| `offers[]` | Products a wallet can request: `id`, `label`, `description` and fixed `parameters` (for example `{"jaar": 2025}`). |
| `graphql` | The source-owned query plan: `service_reference` (the FSC data service), `endpoint`, `document` (exactly one read operation), `subject_variable`, typed `parameters`, and `result_pointer` (RFC 6901). |
| `mapping_profile` | `gbo-simple-v1` ([ADR-0017](../decisions/0017-gbo-simple-v1.md)). It applies to the `eudi` capability only. |
| `display` | Per language: `name`, `description`, a `summary` with `{{claim}}` placeholders, and `rendering`. |
| `claims` | Per claim: `source` (one gbo-simple-v1 rule: `pointer`, `datatype`, optional `optional`), `label`, optional `description`, and `sd` (`always` by default, `allowed` or `never`). The claim order is the display order in the wallet. |
| `capabilities.asi` | `version`, `authentic_source` (`legal_name`, `country`), a `graphql` block with one `...Selected` fragment, and `attributes[]`. Each attribute has an `identifier`, an optional type condition `on`, and `fields` built with `pointer`, `join`, `const` or `each` ([ADR-0039](../decisions/0039-asi-source-described-attributes.md)). |

GBO generates the SD-JWT VC Type Metadata from `display` and `claims`. It
publishes the Type Metadata immutably per version, with `vct#integrity`.
A change to `claims` or `display` therefore needs a new `type_version`. The
schema has no `unit`. The reconciler refuses reserved claim names (`vct`,
`iss`, `status`, `cnf`) and nested objects
([REQ-78](../requirements/eudi-issuance.md#req-78)).

The adapter puts the BSN from the PID into `$bsn` and the year of the offer
into `$jaar`. It reads the result at `result_pointer` and copies each
`source.pointer` into its claim. This shortened example of an income
statement shows how the query plan and the claims relate:

```json
{
  "type_id": "inkomensverklaring",
  "type_version": "2.4",
  "offers": [
    {"id": "inkomensverklaring_2025", "label": "Inkomensverklaring 2025",
     "description": "Inkomensverklaring over belastingjaar 2025",
     "parameters": {"jaar": 2025}}
  ],
  "graphql": {
    "service_reference": "bri",
    "endpoint": "/graphql",
    "document": "query Inkomensverklaring($bsn: BSN!, $jaar: Int!) { ... }",
    "subject_variable": "bsn",
    "parameters": {"jaar": {"type": "integer", "required": true}},
    "result_pointer": "/data/ingeschrevenPersoon/heeftBelastingjaarAangifte"
  },
  "mapping_profile": "gbo-simple-v1",
  "display": {
    "nl-NL": {"name": "Inkomensverklaring",
              "summary": "€{{verzamelinkomen}} ({{belastingjaar}})"}
  },
  "claims": {
    "belastingjaar": {"source": {"pointer": "/belastingjaar", "datatype": "gYear"},
                      "label": {"nl-NL": "Belastingjaar"}},
    "verzamelinkomen": {"source": {"pointer": "/verzamelinkomen/waarde", "datatype": "integer"},
                        "label": {"nl-NL": "Verzamelinkomen"}}
  }
}
```

A BRP document with schema 1.1 also publishes the `asi` capability. This
example shows two of its attributes:

```json
{
  "version": "1.0",
  "authentic_source": {"legal_name": "Basisregistratie Personen", "country": "NL"},
  "graphql": {
    "service_reference": "brp",
    "endpoint": "/graphql",
    "document": "query Asi($bsn: BSN!) { ingeschrevenPersoon(bsn: $bsn) { ...Selected } }",
    "subject_variable": "bsn",
    "result_pointer": "/data/ingeschrevenPersoon"
  },
  "attributes": [
    {"identifier": "https://gbo.example/attributes/family_name/1",
     "fields": {"family_name": {"join": ["/voorvoegsel", "/geslachtsnaam"], "separator": " "}}},
    {"identifier": "https://gbo.example/attributes/nationality/1",
     "fields": {"nationalities": {"each": "/heeftNationaliteit", "pointer": "/nationaliteit"}}}
  ]
}
```

By design, the document leaves out three things:

- The GraphQL schema. The PDP keeps its own bundled copy. It authorizes
  the source's query plan field by field, like any other query.
- Access decisions. The EUD and ASI rules decide which fields a channel
  can receive. The mapping of the source has no part in that decision.
- The `value_schema` of an ASI attribute. GBO keeps it per attribute
  identifier in a GBO attribute catalog until an EU catalog of attributes
  exists ([Q-31](../traceability/open-questions.md#q-31)).

Provenance rests on the authenticated FSC transport and the OIN in the
certificate set. The source does not sign the document. The document also
has no reference to an LDV read API or a DCAT-AP-NL entry
([F-57](../traceability/findings.md#f-57), [AV-07](../requirements/admission.md#av-07)).

### Source configuration on the GBO side

The GBO configuration per source is small. It names where the
description comes from and how GBO reaches the data:

```yaml
metadata_endpoint:
  transport: fsc
  provider_peer_id: "<FSC Peer ID of the bronhouder>"
  service_reference: gbo-metadata-bd
```

An optional `data_access` block (`transport`, `provider_peer_id`) gives the
data leg a different transport than the metadata leg. The `file` transport
is an exception for a source without its own endpoint. In that case, the
operator takes over the description. GBO does not record the agreement of
the bronhouder
([F-71](../traceability/findings.md#f-71), [AV-08](../requirements/admission.md#av-08)).

The legal identity of the source comes from the certificate set with the
same `source_id`. The OIN comes from the certificate's `serialNumber`, and
the name comes from its `O`. GBO refuses a configured value that differs
([REQ-67](../requirements/sources-identity.md#req-67)). The configuration holds
the FSC Peer ID apart from the OIN. The data service and the grant hash
come from the source document and the FSC contracts in force. They never
come from the configuration.

A valid FSC contract activates nothing. A source becomes active only after
three steps: it is configured, its candidate is valid, and an operator
promotes a release ([REQ-65](../requirements/sources-identity.md#req-65)). If
a precondition is missing, the reconciler reports
`METADATA_CONTRACT_NOT_FOUND`, `DATA_CONTRACT_NOT_FOUND`, or
`FSC_MANAGER_UNAVAILABLE`. [Source onboarding](../concepts/source-onboarding.md)
and [admission and activation](../runtime/admission.md) explain the lifecycle.

### Source schema and the PDP copy

The source owns its schema. The PDP holds a directive-free copy per FSC
service to resolve parent types. The year selector is in the query, so the
PDP can enforce consent per year. This excerpt from the PDP copy for the
income source shows the DvTP part:

```graphql
type IngeschrevenPersoon {
  bsn: BSN!
  heeftBelastingjaarAangifte(belastingjaren: [Int!]): [BelastingjaarAangifte!]
}

type Query {
  ingeschrevenPersoon(bsn: BSN!): IngeschrevenPersoon
}
```

The BRP source adds a flat view for the death certificate. The selection
of the deceased partner from the marriage history is a security-sensitive
invariant. The source holds this selection and its tests. The policy does
not contain it
([REQ-57](../requirements/eudi-issuance.md#req-57),
[F-47](../traceability/findings.md#f-47)). The PDP copy for BRP and rule
EUD0002 use this view:

```graphql
type Query {
  ingeschrevenPersoon(bsn: BSN!): IngeschrevenPersoon
  akteVanOverlijden(bsn: BSN!): [AkteVanOverlijden!]!
}
```

## Level 2: FSC group

The design uses OpenFSC v2.4.0. Each organization runs its own FSC peer.
The [deployment view](../deployment.md#fsc-peers) lists the peers. The
group has the following components:

| Component | Responsibility |
|---|---|
| Directory | The registry of the group. It signs service publications automatically. It signs nothing else. |
| Manager (per organization) | Issues access tokens for contracted connections. The token carries the signed `service_name`, which binds the PDP rules to a service. The provider Managers of the bronhouders and of the consent register decide contract acceptance through the PDP (AuthZEN autosign). |
| Inway (per provider) | The Inway of a source is the PEP. Its AuthZEN plugin sends every request with its body to the PDP before the request reaches the source gateway. The Inway of the consent register has no AuthZEN hook. There, the contract authorizes `consent-status`, and the register reads the calling peer from the `Fsc-Authorization` token. |
| Outway (per consumer) | Opens mTLS connections to Inways under a grant hash. Grant links give each contracted service a path, for example `/bri` or `/consent-status`. |
| Grants | Service-connection grants carry no properties. The regime follows from the evidence on the request ([ADR-0031](../decisions/0031-regime-from-evidence.md)). |
| Delegated grants | An integrator connects under a `DelegatedServiceConnectionGrant`. The integrator, the represented consumer and the provider sign it. The provider's Manager admits it only if a client combines the consumer and the integrator ([ADR-0034](../decisions/0034-integrator-delegation.md)). |
| Consent-status service | The register's peer publishes `consent-status`. It serves the signed status list. The PDP's peer connects to it. The register's Manager signs the connection only for peers in the admission register. |
| ASIP peer | The ASIP has its own peer with an Outway only. It holds a contract for the BRP data service. |
| Txlog API (per peer) | Records each transport transaction (FSC-Logging). It is the authoritative transport record. The ADL records the decisions, and the LDV logbooks record the processings. |

## Level 2: EUDI chain

The EUDI chain has the following components:

| Component | Responsibility |
|---|---|
| EUDI adapter | The bridge between the issuance server and the FSC chain. The issuance server calls `POST /attestations/{sourceID}/{typeID}`. The adapter takes the BSN from the disclosed PID and builds the query from the source's published `graphql` block. It calls the source through its own Outway with `Fsc-Grant-Hash` and `traceparent`. It projects the answer into claims through gbo-simple-v1. It writes two LDV records per issuance: one for the BSN read and one for the assembly of the attestation. It fetches source data per request and stores none ([REQ-11](../requirements/authorization.md#req-11)). |
| Adapter callback and public endpoints | The callback must authenticate its caller and bind the call to the verified disclosure ([REQ-45](../requirements/eudi-issuance.md#req-45), [R5](../risks.md#r5)). A separate public listener serves the offer catalog and the Type Metadata (`GET /types/...`). |
| Issuance error contract | The adapter returns 400 for offer parameters outside the offer, or for a PID without a BSN. It returns 404 if there is no result. If a result does not fit the claims, it returns 502 with `GBO_SIMPLE_PATH_MISSING`, `GBO_SIMPLE_TYPE_MISMATCH`, `GBO_SIMPLE_RESULT_TYPE`, or `GBO_SIMPLE_RESULT_AMBIGUOUS`. It never issues a partial attestation ([REQ-116](../requirements/eudi-issuance.md#req-116)). |
| Issuance server | The nl-wallet issuance server. It does OpenID4VP disclosure and OpenID4VCI issuance (`dc+sd-jwt`). It verifies the PID disclosure against a trust list that holds PID providers only ([ADR-0018](../decisions/0018-eudi-disclosure-issuance.md)). The bronhouder sets the validity per attestation type ([REQ-77](../requirements/eudi-issuance.md#req-77)). Each type has one status list. An init step writes the server configuration from the active release. |
| Source reconciler | Reconciles the configured sources to a desired state. It discovers the FSC contracts. It fetches the source document over FSC, or reads the file for the `file` transport. It validates the document, and it validates the `asi` capability against the attribute catalog. Then it writes candidates and statuses. Promotion creates an immutable release and activates it. An operator promotes explicitly. Automatic promotion is off by default. |
| Source registry | A store of candidates, statuses, immutable releases (content-addressed by SHA-256), and one active-release pointer. It has a writer role and a read-only role. The readers are the adapter, the issuance init step, and the ASIP. The states are `pending`, `active`, `stale`, `blocked`, and `rollout_required`. A source stays fresh for a set period and then has a set stale grace period ([REQ-66](../requirements/sources-identity.md#req-66)). |
| Release runtime | Polls the active-release pointer in the adapter. If the release changes, it rebuilds the attestation bindings. If an error occurs, it keeps the previous snapshot. |
| gbo-simple-v1 profile | A minimal mapping profile that fails closed. It maps one source object to flat claims through RFC 6901 pointers. It allows only scalar data types, with no conversions or expressions. |
| Certificate set (per source) | Issuer, reader, and status-list leaf certificates per source. Sources never share them. The leaves are issued under pre-provisioned CAs. Missing or incomplete material blocks only that source (`CERTIFICATE_SET_NOT_FOUND`, `CERTIFICATE_SET_INVALID`) ([REQ-58](../requirements/eudi-issuance.md#req-58)). |

The issuance route runs under the PID regime: it carries no consent token.
The BSN from the PID is in the PDP input and in both decision logs
([REQ-60](../requirements/logging-audit.md#req-60)). How to keep it out is
open ([ADR-0043](../decisions/0043-identifiers-out-of-pdp-input.md)). The
decision is [ADR-0018](../decisions/0018-eudi-disclosure-issuance.md).

## Level 2: ASI chain

The ASI chain implements the Authentic Source Interface of ETSI TS 119 478,
clause 6.1 ([ADR-0037](../decisions/0037-asi-oauth-front-door.md)). It has
the following components:

| Component | Responsibility |
|---|---|
| ASIP | Offers clause 6.1.1 verify and 6.1.2 retrieve per data service at `/<ds>/authsrc-api`. It first verifies the DPoP-bound token. It takes the BSN only from the token ([REQ-87](../requirements/asi.md#req-87)). It derives one GraphQL query per request from the source's `asi` description and sends it through its own Outway ([REQ-92](../requirements/asi.md#req-92)). For each attribute, it answers `Match`, `NoMatch`, `MatchWithVariation`, or `Unknown`. It never returns a source value ([REQ-85](../requirements/asi.md#req-85)). It seals every 200 response with a detached JWS in `X-JWS-Signature` ([REQ-83](../requirements/asi.md#req-83)). |
| Data services | One per authentic source, each with its own base URL, contract, discovery records and token audience ([ADR-0038](../decisions/0038-asi-data-service-per-source.md)). The examples in this TO use one: `brp`. |
| Source description (`asi` capability) | The source maps its fields onto GBO attribute identifiers. The ASIP reads the active release with the reader role. If no current description is available, the data service answers 503. |
| Authorization server | Clause 6.1.3. It registers a QTSP with RFC 7591 and a software statement sealed by the QTSP certificate. It verifies the chain and the entitlement `QEAA_Provider` in the register ([REQ-88](../requirements/asi.md#req-88)). It checks the entitlement again periodically ([REQ-89](../requirements/asi.md#req-89), [Q-34](../traceability/open-questions.md#q-34)). It runs the code flow with PKCE S256 and `private_key_jwt`. It issues short-lived DPoP-bound RFC 9068 tokens for exactly one `resource` ([REQ-95](../requirements/asi.md#req-95)). The request page shows who asks for which data at which source ([REQ-91](../requirements/asi.md#req-91)). The login is the approval ([REQ-90](../requirements/asi.md#req-90)). The token carries the BSN and `acr`/`amr` ([REQ-86](../requirements/asi.md#req-86)). |
| Register of relying parties | External role. The national register that holds the entitlements of QTSPs. It does not exist yet ([F-85](../traceability/findings.md#f-85)). The authorization server reads it at every lookup. |
| Wallet verifier | The nl-wallet verification server. It runs the OpenID4VP PID disclosure for the authorization server, with the BSN required ([REQ-102](../requirements/asi.md#req-102)). |
| DigiD | External means of identification for the authorization server. It gives only the BSN ([F-88](../traceability/findings.md#f-88)). |
| Rule ASI0001 | Grants the ASIP peer the BRP fields behind the attributes, on `brp` only. It does not verify the token or the QTSP. |
| Discover Interface | External role. It answers `retrieve` from the ASIP's `dataService` records ([REQ-99](../requirements/asi.md#req-99)). |

### Trust boundary

The QTSP is not an FSC participant
([F-87](../traceability/findings.md#f-87)). It is an OAuth client of the
authorization server. Its certificate and its register entitlement admit
it. It has no FSC contract.

The ASIP is an FSC consumer peer of its own. For the PDP, the actor is the
ASIP, never the QTSP or the citizen. The ASIP passes nothing about the
QTSP into the chain. LDV records by the ASIP are open
([REQ-72](../requirements/logging-audit.md#req-72)).

[ASI verification](../runtime/asi-verification.md) shows the flow. The
[ASI requirements](../requirements/asi.md#asi-profile) give the profile per
ETSI clause.

## Level 2: logging and audit

GBO keeps three authoritative records, one per Logius standard
([ADR-0036](../decisions/0036-adl-decision-record.md),
[ADR-0026](../decisions/0026-ldv-integration.md)). One W3C trace ID joins
them. The records store the FSC transaction ID next to it
([ADR-0035](../decisions/0035-w3c-trace-context.md)).
[Logging](../concepts/logging.md) explains the model. The logging and audit
chain has the following components:

| Component | Responsibility |
|---|---|
| Authorization Decision Log (ADL) | The authoritative record of each PDP decision, contract decisions included. OpenFTV writes it to its own store. Readers get a read-only role. It holds the request and `{allow, reason}`. It has no policy version ([REQ-59](../requirements/logging-audit.md#req-59)) and no consent status ([F-72](../traceability/findings.md#f-72)). For decisions behind the Inway, it has no trace ID and no transaction ID ([R23](../risks.md#r23)). |
| LDV logbook | The logbook of each controller (Verantwoordelijke). It accepts one record per processing and serves the read extension. It refuses any record with a run of nine digits that passes the BSN check digit test (elfproef). Write and read take separate tokens. The register of processing activities is open ([Q-08](../traceability/open-questions.md#q-08)). |
| LDV client | A shared client library that GBO ships to chain participants. GBO does not ship the logbook. The client takes the trace from `traceparent`. It writes records and waits for the logbook to acknowledge them. It derives the subject in the controller's own pseudonym space. It sets `nextLogbookId` on outbound calls. A local durable outbox stores each record before delivery. As a result, a logbook outage delays records but does not fail requests. |
| FSC txlog | Authoritative transport record per peer (see FSC group). |
| Observability | Traces and logs for operations. These stores are for debugging only. They have no audit function. |

Each controller logs its own processings in its own logbook
([REQ-72](../requirements/logging-audit.md#req-72)):

| Controller | Writers |
|---|---|
| Bronhouder | The source gateway and the source |
| GBO consent facility (toestemmingsvoorziening) | The consent register and the portal backend |
| GBO issuance facility | The EUDI adapter |
| GBO, for the ASI provider | The ASIP |
| Consumer | The consumer application |

GBO does not build these logbooks. Each controller runs its own logbook,
and GBO ships the client. The register logs each fetch of the status list
with the verified FSC peer of the PDP
([REQ-76](../requirements/consent.md#req-76)). That record names no consent.
The consumer logbooks
follow candidate condition [AV-02](../requirements/admission.md#av-02).

## Level 2: external services

GBO components depend on the following external services:

| Service | Role |
|---|---|
| BSNk PP | Activates a citizen, transforms values for the sources, and serves the BSN authorization list. The interface is SOAP. A PI or PP belongs to its requester. A transformation has at most four parties. Only a party on the BSN authorization list gets an identity. Only the portal backend calls BSNk, at the consent and at a refresh. |
| DigiD through MijnOverheid | Authenticates the citizen for the consent portal ([Q-50](../traceability/open-questions.md#q-50)). The ASI authorization server uses DigiD as a means of identification (see the ASI chain). |
| Register of relying parties | Holds the entitlements of QTSPs (see the ASI chain). |
| Discover Interface | Finds the data services of the ASIP (see the ASI chain). |
| QTSP | Client of the ASI chain. It is not an FSC participant. |
| Consumers and integrators | Start the consent flow, receive the proofs and a refresh token, and send the DvTP query with the placeholder. An integrator calls for a consumer under a delegated grant. Each consumer logs its own processings. |

Admission runs through the admission register, the lists that the consent
facility derives from it, and the contract decision.
The sector PIP has no role in the design. The decision in
[ADR-0022](../decisions/0022-sector-grants.md) is deferred.

## Traceability

- Requirements: [REQ-04](../requirements/authorization.md#req-04),
  [REQ-11](../requirements/authorization.md#req-11),
  [REQ-17](../requirements/authorization.md#req-17),
  [REQ-21](../requirements/pseudonymization.md#req-21),
  [REQ-42](../requirements/authorization.md#req-42),
  [REQ-45](../requirements/eudi-issuance.md#req-45),
  [REQ-48](../requirements/authorization.md#req-48),
  [REQ-58](../requirements/eudi-issuance.md#req-58),
  [REQ-61](../requirements/admission.md#req-61),
  [REQ-62](../requirements/admission.md#req-62),
  [REQ-64](../requirements/sources-identity.md#req-64),
  [REQ-65](../requirements/sources-identity.md#req-65),
  [REQ-66](../requirements/sources-identity.md#req-66),
  [REQ-67](../requirements/sources-identity.md#req-67),
  [REQ-68](../requirements/consent.md#req-68),
  [REQ-69](../requirements/pseudonymization.md#req-69),
  [REQ-71](../requirements/logging-audit.md#req-71),
  [REQ-72](../requirements/logging-audit.md#req-72),
  [REQ-74](../requirements/authorization.md#req-74),
  [REQ-79](../requirements/pseudonymization.md#req-79),
  [REQ-80](../requirements/pseudonymization.md#req-80),
  [REQ-81](../requirements/pseudonymization.md#req-81),
  [REQ-83](../requirements/asi.md#req-83),
  [REQ-86](../requirements/asi.md#req-86) to [REQ-92](../requirements/asi.md#req-92),
  [REQ-97](../requirements/authorization.md#req-97),
  [REQ-106](../requirements/consent.md#req-106),
  [REQ-116](../requirements/eudi-issuance.md#req-116),
  [REQ-123](../requirements/admission.md#req-123)
- Risks: [R5](../risks.md#r5), [R13](../risks.md#r13),
  [R23](../risks.md#r23)
- Findings: [F-47](../traceability/findings.md#f-47) (open),
  [F-57](../traceability/findings.md#f-57) (open),
  [F-70](../traceability/findings.md#f-70) (open),
  [F-71](../traceability/findings.md#f-71) (open),
  [F-72](../traceability/findings.md#f-72) (open),
  [F-79](../traceability/findings.md#f-79) (open),
  [F-85](../traceability/findings.md#f-85) (open),
  [F-87](../traceability/findings.md#f-87) (open),
  [F-88](../traceability/findings.md#f-88) (open),
  [F-90](../traceability/findings-closed.md#f-90) (closed)
- Open questions: [Q-08](../traceability/open-questions.md#q-08),
  [Q-31](../traceability/open-questions.md#q-31),
  [Q-34](../traceability/open-questions.md#q-34),
  [Q-38](../traceability/open-questions.md#q-38),
  [Q-50](../traceability/open-questions.md#q-50),
  [Q-68](../traceability/open-questions.md#q-68)
