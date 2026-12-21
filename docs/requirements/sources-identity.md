# Source and identity requirements

These requirements cover how a source describes its own services and how GBO activates that description. They also cover how the legal identity of a party follows from its certificate. For the design, see [Source onboarding](../concepts/source-onboarding.md) and [Identity and trust](../concepts/identity-trust.md).

This page has the following parts:

- [Source metadata and activation requirements](#source-metadata)
- [Identity, trust and transport requirements](#identity-trust)

## Source metadata and activation requirements {#source-metadata}

These requirements cover how a source publishes its service description,
and how GBO validates and activates that description. [REQ-64](#req-64)
applies to every GBO-delivered component that must know something per
source or per service, in every data flow: EUDI issuance, the ASIP, and
the consent facility (toestemmingsvoorziening) of DvTP. [REQ-65](#req-65) and [REQ-66](#req-66)
describe activation as the issuance route and the shared Source Registry
implement it.

The description has a capability for each channel. EUDI issuance reads the
`eudi` capability. The ASIP reads the `asi` capability (schema version 1.1)
from the same Source Registry. The description has no capability for the
offer of a source in DvTP.

[F-57](../traceability/findings.md#f-57)
and [F-58](../traceability/findings-closed.md#f-58) give the background.
[ADR 0016](../decisions/0016-source-owned-metadata.md) records the
mechanism.

### REQ-64: A GBO component works only with the service description the source publishes itself, after validation {#req-64}

> A GBO-delivered component MUST take the service description of a source only from what the source publishes itself. The description covers the data service, the query with declared parameters, the mapping, the attestation schema, the validity per attestation type, and the offer. The component MUST NOT keep that description itself, add to it, or carry it per source in code. This applies to every GBO-delivered component that must know something per source or per service, in every data flow. These data flows are issuance, the ASIP, and the consent facility (the offer of the source per data set). A new service or data set of a source MUST be usable without a code change in such a component.

> Before use, the component MUST validate the description on schema, origin (the publishing party is the bronhouder of the certificate set), version, validity window, and binding to the contract for the data service. The runtime MUST work only from a validated, activated version ([REQ-66](#req-66)). Every request that follows from it goes through the PDP of the source ([REQ-44](authorization.md#req-44)). The description MUST name the read API of the logbook of the source, and the chain MUST fill `dpl.read.nextLogbookId` from it.

> If the answer of the source does not fit the published mapping exactly, or holds more than one result, issuance MUST refuse. It MUST NOT pick a result, and it MUST NOT add or convert a value.

| # | Case | Outcome |
|---|---|---|
| 1 | Valid description, OIN equal to the certificate set, contracts present | candidate activated |
| 2 | OIN in the description differs from the certificate set | not activated: `METADATA_INVALID` |
| 3 | No contract for the data service the description names | not activated: `DATA_CONTRACT_NOT_FOUND` |
| 4 | Query is not exactly one read operation, or unknown mapping profile | not activated: `METADATA_INVALID` |
| 5 | Valid for less than one hour, or `expires_at` not after `issued_at` | not activated: `METADATA_INVALID` |
| 6 | Issuance request with parameters outside the published offer | refused (HTTP 400) |
| 7 | Answer does not fit the mapping (path missing, other datatype, result not a list) | no attestation (HTTP 502): `GBO_SIMPLE_PATH_MISSING`, `GBO_SIMPLE_TYPE_MISMATCH`, `GBO_SIMPLE_RESULT_TYPE` |
| 8 | Answer with more than one result | no attestation (HTTP 502): `GBO_SIMPLE_RESULT_AMBIGUOUS` |
| 9 | Answer without a result | no attestation (HTTP 404) |
| 10 | Source without its own endpoint, where the operator maintains the document | admitted as an exception, visible as unauthenticated transport, lapses after `expires_at` |
| 11 | Read API of the logbook in the description | *(proposal)* |

- **Verification**: test
- **Status**: ready for review

??? note "Source and notes"

    - **Source**: design:
        - [PSA S07](https://ictu.github.io/GBO-PSA/main/capabilities/#s07-gegevensontsluiting)
            ("the bronhouder can in principle add new services through the
            source-specific GBO configuration")
        - [PSA S10](https://ictu.github.io/GBO-PSA/main/capabilities/#s10-semantiek-gegevenscatalogus)
            ("the bronhouder manages a source-specific GBO configuration that
            records which data services are available for which data flows, and
            which schemas, mappings and other processing instructions apply",
            "central GBO facilities can consult the configuration relevant to them
            in machine readable form", "the configuration can be validated,
            versioned and traced")
        - [PSA S11](https://ictu.github.io/GBO-PSA/main/capabilities/#s11-attesteringsuitgifte)
            (the bronhouder records mapping and attestation schema in its GBO
            configuration)
        - [GO](https://ictu.github.io/GBO-GO/main/) ("the mapping happens
            centrally with the settings from the decentral configuration
            component")
        - Implementing Regulation (EU)
            [2025/1569](https://eur-lex.europa.eu/eli/reg_impl/2025/1569/oj),
            Annex II point 2(b) (verify the identity of the authentic source)
        - [P-10](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/)
        - for the exception:
            [D-13](https://ictu.github.io/GBO-PSA/main/ontwerpprincipes/)
    - **Addressee**: GBO-delivered component: the reconciler and the runtime
        of the EUDI adapter, the ASIP, and the consent facility. Interface
        agreement: the form of the publication and the validation rules. What
        the bronhouder must publish is in
        [AV-07](admission.md#av-07) and
        [AV-08](admission.md#av-08).
    - **Related**: [REQ-44](authorization.md#req-44),
        [REQ-57](eudi-issuance.md#req-57), [REQ-65](#req-65),
        [REQ-66](#req-66), [REQ-67](sources-identity.md#req-67),
        [REQ-72](logging-audit.md#req-72),
        [REQ-77](eudi-issuance.md#req-77), [REQ-78](eudi-issuance.md#req-78),
        [REQ-116](eudi-issuance.md#req-116), [REQ-121](consent.md#req-121),
        [REQ-124](eudi-issuance.md#req-124),
        [F-57](../traceability/findings.md#f-57),
        [F-68](../traceability/findings.md#f-68),
        [F-71](../traceability/findings.md#f-71),
        [F-74](../traceability/findings.md#f-74),
        [Q-14](../traceability/open-questions.md#q-14),
        [Q-19](../traceability/answered-questions.md#q-19),
        [Q-38](../traceability/open-questions.md#q-38),
        [ADR 0016](../decisions/0016-source-owned-metadata.md),
        [ADR 0017](../decisions/0017-gbo-simple-v1.md),
        [ADR 0039](../decisions/0039-asi-source-described-attributes.md).
    - **Notes**:
        - The requirement applies to EUDI issuance and to the ASIP.
        - The `eudi` capability describes each attestation with `type_id`,
            `type_version`, `offers`, `graphql`, `mapping_profile`, `display`,
            and `claims`. Each claim has one `gbo-simple-v1` rule in `source`, a
            label, and an `sd` value. GBO derives the mapping and generates the
            Type Metadata from it. The schema has no separate `mapping`,
            `attribute_schema`, and `type_metadata` blocks.
        - The `asi` capability maps source fields onto GBO-catalogued attribute
            value schemas with `pointer`, `join`, `const`, and `each`.
            `gbo-simple-v1` applies to the `eudi` capability only
            ([ADR 0039](../decisions/0039-asi-source-described-attributes.md)).
        - For DvTP, the source does not publish its offer.
            For DvTP, the requirement covers the
            supply side. The legal ceiling per service, and whether a data set is
            mandatory or optional, come from the catalogue (FR-32,
            [F-74](../traceability/findings.md#f-74),
            [REQ-121](consent.md#req-121),
            [Q-45](../traceability/open-questions.md#q-45)).
        - Authenticated transport (FSC) and the OIN from the certificate set
            show the origin. This requirement does not demand a signature on
            the document itself.
        - The exception for a source without an endpoint follows D-13. The
            exception is visible (`data_transport_authenticated`) and temporary
            (`expires_at`). The agreement of the bronhouder is a connection
            condition
            ([AV-08](admission.md#av-08),
            [F-71](../traceability/findings.md#f-71)).
        - The content and the interface of the source configuration are an
            open decision of PSA S10. `gbo-source-metadata-v1` is a proposal. It
            holds no logbook read API
            ([F-68](../traceability/findings.md#f-68)), and no reference to the
            DCAT-AP-NL description of the data service (S10: "refers to managed
            objects where possible").
        - The issuance runtime of nl-wallet reads its configuration only at
            start. That is a product property.

### REQ-65: Only an explicit management action takes a source into use, and a valid contract is not enough {#req-65}

> A valid FSC contract MUST NOT be enough to take a source into use or to
> publish its offer in the wallet. Taking a source into use MUST be an
> explicit management action, recorded in configuration apart from the
> contract. A validated service description MUST apply only after a
> separate promotion. A component MUST NOT discover and activate a source
> by itself.

| # | Case | Outcome |
|---|---|---|
| 1 | Valid metadata contract, no source configuration | nothing activated |
| 2 | Source configuration, no metadata contract | source blocked: `METADATA_CONTRACT_NOT_FOUND` |
| 3 | Source configuration, no contract for the data service | source blocked: `DATA_CONTRACT_NOT_FOUND` |
| 4 | Validated candidate without promotion | not active |

- **Verification**: test
- **Status**: ready for review

??? note "Source and notes"

    - **Source**: design:
        [PSA S04](https://ictu.github.io/GBO-PSA/main/capabilities/#s04-organisatie-authenticatie-vertrouwensstelsel)
        ("participation needs a prior admission decision", "the set-up treats
        technical identity and admission status apart from the role and
        authority in a specific interaction") and
        [P-07](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/).
    - **Addressee**: GBO-delivered component: the reconciler of the issuance
        facility.
    - **Related**: [REQ-61](admission.md#req-61), [REQ-64](#req-64),
        [REQ-66](#req-66), [REQ-123](admission.md#req-123),
        [F-58](../traceability/findings-closed.md#f-58),
        [ADR 0016](../decisions/0016-source-owned-metadata.md).
    - **Notes**: design choice: automatic promotion is off by default.
        If it is on, adding the configuration file is the management action.
        Who is allowed to do that action, and how the admission decision is
        recorded, is open (PSA
        [B-09](https://ictu.github.io/GBO-PSA/main/vraagstukken/#besluitregister)).

### REQ-66: Source metadata fails closed per source, ages within bounds, and can be rolled back {#req-66}

> Source metadata can fail to validate, fall outside its validity, or fail to refresh within a grace period set in advance. In each of these cases, the metadata MUST fail closed for that source: no issuance follows on that metadata. The failure of one source MUST NOT stop issuance for other sources.

> An activated version MUST be immutable, MUST be activated as a whole, and MUST be possible to roll back to an earlier valid version. A version number MUST identify one content. A candidate with the same version but other content MUST NOT be activated. A candidate with a lower version than the last validated candidate of that source MUST NOT be activated either. Only the explicit management action of [REQ-65](#req-65) can go back to an earlier version.

| # | Case | Outcome |
|---|---|---|
| 1 | Refresh fails, previous version within grace | source `stale`, and issuance on the previous version |
| 2 | Refresh fails, no previous version or grace over | source `blocked` |
| 3 | Active version of a source past grace | issuance for that source refused (HTTP 503) |
| 4 | Certificate set of one source missing | that source blocked, the others activated |
| 11 | One configured source fails to refresh | a new release for the other sources. That source stays `stale` on its last valid version while that version is within grace. Without one, it is `blocked` and left out |
| 12 | One source past grace | offer list without that source. The other sources stay in the list |
| 13 | One configured source `blocked` (contract or certificate set withdrawn, or metadata invalid), its last version still within grace | a new release without that source. The other sources stay in it |
| 14 | No configured source has a usable version | no new release. The active release stays |
| 7 | Roll back to a stored release | active. Automatic promotion does not undo that. |
| 8 | Roll back to a release the adapter cannot load | refused |
| 9 | Source publishes the same version with other content | not activated |
| 10 | Source publishes a lower version than the last validated one | not activated |

- **Verification**: test
- **Status**: ready for review

??? note "Source and notes"

    - **Source**: design:
        [PSA S10](https://ictu.github.io/GBO-PSA/main/capabilities/#s10-semantiek-gegevenscatalogus)
        ("the configuration can be validated, versioned and traced"). For the
        isolation, the requirement is derived. It serves
        [P-15](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/) and
        [D-04](https://ictu.github.io/GBO-PSA/main/ontwerpprincipes/). If the
        configuration of one source fails, issuance for other bronhouders must
        not fail with it.
    - **Addressee**: GBO-delivered component: the reconciler, the release
        register, and the runtime of the issuance facility.
    - **Related**: [REQ-64](#req-64), [REQ-65](#req-65),
        [REQ-124](eudi-issuance.md#req-124),
        [F-52](../traceability/findings.md#f-52),
        [F-59](../traceability/findings-closed.md#f-59),
        [ADR 0016](../decisions/0016-source-owned-metadata.md),
        [ADR 0021](../decisions/0021-central-pap-signed-bundles.md).
    - **Notes**:
        - Design choice: fresh for at most 15 minutes, one hour of grace, and
            at least one hour of validity.
            The source states are `pending`, `active`, `stale`, `blocked`, and
            `rollout_required`.
        - Design choice: promotion works per source. A source without a valid
            version does not hold back the new metadata of other sources. Its
            state shows that it dropped out, so it does not drop out without
            notice.
        - Design choice: the grace is for a source that cannot be reached. A
            `blocked` source no longer validates, so it leaves the next
            release, also when its last version is still within grace.
        - The offer list `/eudi-offers.json` leaves out a source past grace.
            The other sources stay in the list.
        - Policy bundles do not have this lifecycle
            ([F-52](../traceability/findings.md#f-52),
            [F-59](../traceability/findings-closed.md#f-59)). PSA S06 asks the same for
            them ("on failure they fall back in a controlled way", "rollback
            procedure").

### REQ-128: GBO validates a service definition as a whole before activation {#req-128}

> Before GBO activates a description of a service, the reconciler MUST validate that its parts fit together. These parts are the queries, the mapping, the offers, and the values per channel. Each query MUST be valid against the GraphQL schema of its source. If a part does not fit, the reconciler MUST refuse the description and MUST name the part.

> A description MUST NOT let a private consumer receive a BSN. A description for the ASIP MUST use one source.

| # | Case | Outcome |
|---|---|---|
| 1 | All parts fit | candidate |
| 2 | Query selects a field that the schema of the source does not have | refused, with the query and the field |
| 3 | Channel names a value that the mapping does not deliver | refused, with the channel and the value |
| 4 | Offer has a parameter value outside the allowed values | refused, with the offer |
| 5 | DvTP query selects a BSN | refused |
| 6 | Service for the ASIP uses two sources | refused |
| 7 | No schema for the outcome of the mapping | candidate, with a warning |

- **Verification**: test
- **Status**: draft

??? note "Source and notes"

    - **Source**: derived. The requirement serves
        [PSA S10](https://ictu.github.io/GBO-PSA/main/capabilities/#s10-semantiek-gegevenscatalogus)
        ("the configuration can be validated, versioned and traced"),
        [D-14](https://ictu.github.io/GBO-PSA/main/ontwerpprincipes/), and
        [P-04](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/).
        Without it, a difference between the parts shows at the first request
        of a citizen.
    - **Addressee**: GBO-delivered component: the reconciler.
    - **Related**: [REQ-64](#req-64), [REQ-94](asi.md#req-94),
        [REQ-116](eudi-issuance.md#req-116),
        [ADR 0048](../decisions/0048-service-definition.md) (proposed),
        [ADR 0050](../decisions/0050-service-definition-schema.md) (proposed).
    - **Notes**:
        - The source document does not hold the GraphQL schema. The proposed
            canonical schema per source
            ([ADR 0024](../decisions/0024-canonical-semantic-models.md)) is the
            schema to validate against.

### REQ-129: A mapping of a source runs without side effects and within limits {#req-129}

> A GBO-delivered component that runs a mapping MUST give it only the parameters, the answers, and the code lists of that service. The mapping MUST NOT reach a network, a file, or the data of another request. The component MUST stop a mapping that exceeds its limit for time, depth, or output size. It MUST then deliver nothing.

| # | Case | Outcome |
|---|---|---|
| 1 | Mapping within its limits | the outcome of the mapping |
| 2 | Mapping calls a function outside the allowed set | refused at onboarding |
| 3 | Mapping exceeds a limit | stopped, nothing delivered, and the reason is in the log |
| 4 | Mapping refuses with a reason | nothing delivered, and the reason is in the log |

- **Verification**: test
- **Status**: draft

??? note "Source and notes"

    - **Source**: derived. The requirement serves
        [D-10](https://ictu.github.io/GBO-PSA/main/ontwerpprincipes/) (privacy
        and security by design). A mapping comes from a source, and a shared
        facility runs it. Without this requirement, one source can affect the
        data or the availability of another source.
    - **Addressee**: GBO-delivered component: the issuance facility, the ASIP,
        and the OOTS adapter.
    - **Related**: [REQ-64](#req-64), [REQ-66](#req-66),
        [REQ-116](eudi-issuance.md#req-116), [R38](../risks.md#r38),
        [ADR 0049](../decisions/0049-jsonata-mapping.md) (proposed).
    - **Notes**:
        - The values of the limits are open.

### Removed numbers

No numbers of this page were removed. The list of all removed numbers is
on the [requirements overview](index.md#removed-numbers).

## Identity, trust and transport requirements {#identity-trust}

These requirements cover how GBO establishes who an organization is, and
how channels reach a source. FSC establishes the identity of the calling
organization on every channel. The legal identity of a bronhouder (OIN
and name) comes from its certificate. It does not come from configuration
that an operator can fill in. Authorization for each request stays a
separate layer: see [Authorization](authorization.md).

[ADR 0003](../decisions/0003-fsc-connectivity.md) records FSC as the
transport. [ADR 0023](../decisions/0023-identity-convergence.md) records
the certificate roles.

### REQ-46: Every channel that calls a source on behalf of an external party does so through FSC, with a valid certificate {#req-46}

> Every channel that calls a service of a bronhouder on behalf of an
> external party MUST do so through FSC. A channel MUST NOT enter the
> service of the bronhouder, or the authorization for it, directly. FSC
> establishes the identity of the calling organization. The authorization
> for each request (consent, PID binding, legal basis) stays a separate
> layer of the channel. If the certificate of the calling party is expired
> or revoked, the connection MUST be refused. The revocation check MUST
> NOT be disabled.

| # | Case | Outcome |
|---|---|---|
| 1 | Certificate of the calling party expired | connection refused |
| 2 | Certificate of the calling party revoked | connection refused, after the revocation propagates. Time limit: [Q-53](../traceability/open-questions.md#q-53) |
| 3 | Revocation check disabled in an Inway, Outway or Manager | not allowed *(proposal: not checked)* |

- **Verification**: test
- **Status**: ready for review

??? note "Source and notes"

    - **Source**: design:
        - [GO](https://ictu.github.io/GBO-GO/main/) (FSC as the connectivity
            standard).
        - [PSA S04](https://ictu.github.io/GBO-PSA/main/capabilities/#s04-organisatie-authenticatie-vertrouwensstelsel).
        - FR-34 criterion 3 ("on expiry or revocation of the organization identification means, access to the consent process and the data traffic is blocked immediately").
        - FR-33 criterion 2.
    - **Addressee**: interface agreement for every channel: DvTP, EUDI
        issuance (PuB-EAA), and the Authentic Source Interface.

        Nobody checked the revocation behavior.

    - **Related**: [REQ-61](admission.md#req-61),
        [REQ-74](authorization.md#req-74),
        [REQ-111](consent.md#req-111),
        [Q-53](../traceability/open-questions.md#q-53),
        [Q-60](../traceability/open-questions.md#q-60),
        [ADR 0003](../decisions/0003-fsc-connectivity.md).
    - **Notes**:
        - FSC establishes the organization. That says nothing about what the
            organization is allowed to do in each request. The regime for each
            request follows from the evidence that the request carries
            ([REQ-74](authorization.md#req-74)).
        - open-fsc checks revocation with a CRL cache. An operator can switch
            the check off for each Inway, Outway, and Manager. Without this
            requirement, that switch is a silent configuration choice.
        - The time within which a revocation must take effect is
            [Q-53](../traceability/open-questions.md#q-53).
        - The consent process blocks through the status in the register
            ([REQ-111](consent.md#req-111)), as long as the initiation
            is not bound to the certificate
            ([Q-60](../traceability/open-questions.md#q-60)).

### REQ-67: The legal identity of a bronhouder comes from its certificate and not from configuration {#req-67}

> A GBO component can put the legal identity of a bronhouder (OIN and
> organization name) in an attestation or a decision record. The component
> MUST then take it from verified certificate material of that
> bronhouder. A value that an
> operator can fill in freely MUST NOT be the source for it.

| # | Case | Outcome |
|---|---|---|
| 1 | Certificate with the OIN in `serialNumber` and exactly one organization name | OIN and name come from the certificate |
| 2 | Configured OIN or name differs from the certificate | refused: the certificate set is not loaded |
| 3 | Certificate without a 20-digit OIN, or without exactly one organization name | refused |

- **Verification**: test
- **Status**: draft

??? note "Source and notes"

    - **Source**: design:
        - [PSA S04](https://ictu.github.io/GBO-PSA/main/capabilities/#s04-organisatie-authenticatie-vertrouwensstelsel)
            ("organizations and systems use recognized identifiers and certificates",
            "the set-up links the technical identity to the admitted legal organization and role").
        - [PSA F1](https://ictu.github.io/GBO-PSA/main/generieke-functies/#f1-identiteit-vertrouwen).
        - FR-33 and FR-34.
        - [P-07](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/).
    - **Addressee**: GBO-delivered component: the source registration of
        the EUDI adapter.
    - **Related**: [REQ-58](eudi-issuance.md#req-58),
        [REQ-64](sources-identity.md#req-64),
        [F-60](../traceability/findings-closed.md#f-60),
        [Q-06](../traceability/answered-questions.md#q-06),
        [Q-07](../traceability/answered-questions.md#q-07),
        [Q-68](../traceability/open-questions.md#q-68),
        [ADR 0023](../decisions/0023-identity-convergence.md).
    - **Notes**:
        - It is open whether policy can read the Peer ID of a consumer as its
            OIN: [Q-68](../traceability/open-questions.md#q-68).
        - In FSC the Peer ID is the `subject.serialNumber` of the FSC
            certificate. If the peer is the bronhouder itself, the Peer ID is the
            OIN. One peer can offer services of more than one bronhouder. So the
            source configuration keeps `provider_peer_id` apart from
            the OIN in the certificate.
        - The runtime gets leaf material and public CA certificates. It gets no
            CA private keys.
        - Consents are bound to the identity of the consumer. A change of that
            identity makes them unusable.

### Removed numbers

- REQ-01: removed. Organization attributes from a register described FSC
    and OpenFTV behavior that no longer exists.
- REQ-02: merged into [REQ-61](admission.md#req-61) (admission comes from
    a register).
- REQ-03: removed. A verified token before each query described code that
    no longer exists.

The list of all removed numbers is on the
[requirements overview](index.md#removed-numbers).

