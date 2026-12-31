# EUDI issuance requirements

These requirements apply only to the issuance of attestations to the EUDI
wallet (the PuB-EAA route). The citizen discloses a PID from the wallet.
The nl-wallet issuance server verifies the disclosure and calls the GBO
EUDI adapter. The adapter queries the source over FSC through the generic
PEP-PDP chain. Then the issuance server issues the attestation under the
certificate set of the bronhouder.

This route exposed a generic basis. The generic pages hold that basis:

- the regime from evidence ([REQ-74](authorization.md#req-74))
- the thin channel adapter ([REQ-44](authorization.md#req-44))
- the source-owned description ([REQ-64](sources-identity.md#req-64))

The requirements on this page cover only what is specific to the wallet.
[ADR 0018](../decisions/0018-eudi-disclosure-issuance.md),
[ADR 0017](../decisions/0017-gbo-simple-v1.md), and
[ADR 0028](../decisions/0028-pubeaa-productization.md) record the design.
The runtime view is in [EUDI issuance](../runtime/eudi-issuance.md).

## REQ-45: The source is queried only about the citizen from a verified PID disclosure {#req-45}

> The GBO issuance facility MUST take the subject of a source query for an attestation only from a verified PID disclosure. A verified PID disclosure has a signature that was checked against a trust list of PID providers. The facility MUST be able to show that this disclosure belongs to this request. A request without such a disclosure MUST NOT reach the source. A request with a shared attestation that is not a PID MUST NOT reach the source. A request that does not provably come from the verifying party MUST NOT reach the source either.

> The trust list for that check MUST hold only the anchors of PID providers.

| # | Case | Outcome |
|---|---|---|
| 1 | Verified PID disclosure, provably for this request | source queried with the BSN from the PID (*proposal*) |
| 2 | Disclosure without a BSN | refused before the source with HTTP 400 |
| 3 | Shared attestation is not a PID | refused (*proposal, reason open*) |
| 4 | Request not provably from the verifying runtime | refused (*proposal*) |
| 5 | Signature invalid or provider not on the list | no request to the adapter |

- **Verification**: test
- **Status**: draft

??? note "Source and notes"

    - **Source**: design: ARF v3.0.0 Annex 2
        [OIA_12](https://eudi.dev/3.0.0/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/#OIA_12)
        (a relying party validates the PID signature with a trust anchor from
        the LoTE of PID providers) and
        [OIA_14](https://eudi.dev/3.0.0/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/#OIA_14)
        (LoTE per ETSI TS 119 602). The other source is
        [PSA S11](https://ictu.github.io/GBO-PSA/main/capabilities/#s11-attesteringsuitgifte)
        ("issuance, verification and retrieval use suitable authentication,
        authorization and logging", "agreements arrange binding to citizen and
        wallet").
    - **Addressee**: GBO-delivered component: the EUDI adapter and the
        issuance configuration that GBO generates. The issuance server is part
        of nl-wallet. What the issuance server verifies is a product property.
        This requirement does not cover it.
    - **Related**: [REQ-44](authorization.md#req-44), [REQ-57](#req-57),
        [REQ-60](logging-audit.md#req-60),
        [REQ-74](authorization.md#req-74),
        [F-70](../traceability/findings.md#f-70),
        [F-83](../traceability/findings.md#f-83),
        [Q-18](../traceability/open-questions.md#q-18),
        [ADR 0018](../decisions/0018-eudi-disclosure-issuance.md),
        [ADR 0031](../decisions/0031-regime-from-evidence.md),
        [ADR 0043](../decisions/0043-identifiers-out-of-pdp-input.md).
    - **Notes**:
        - The issuance server verifies the PID disclosure. The adapter does not
            verify it again.
        - The gap is in the callback. The signature check is in place. Any
            caller that reaches the adapter URL can post a body with any BSN. The
            adapter then calls the source over FSC as the designated issuer peer,
            so the PDP allows the request. The adapter returns the projected
            claims without any wallet involvement.
        - Two solutions meet the requirement: the adapter verifies the SD-JWT
            itself, or the verifying runtime delivers signed evidence and
            authenticates the callback. Both solutions also need the binding of
            the disclosure to the request.
        - With this requirement, the PID becomes positive evidence for the PID
            regime. Without it, that regime is "no consent token" plus a list
            of designated issuers
            ([F-70](../traceability/findings.md#f-70)).
        - A PID verification must trust only PID providers. The trust list must
            not hold other CAs, such as the issuer CAs of the sources.
            How fresh the list must be is open
            ([Q-18](../traceability/open-questions.md#q-18), sub-question 4).
            Which list anchors PuB-EAA providers is open as well
            ([Q-30](../traceability/open-questions.md#q-30)).
        - Checking the revocation status of the PID is a SHOULD
            ([VCR_13](https://eudi.dev/3.0.0/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/#VCR_13)).
        - The reference QTSP authenticates its callback with a secret path over
            CA-pinned HTTPS.
            The source route does not.
        - The BSN from the PID stays in the PDP input and is in both decision
            logs. [REQ-60](logging-audit.md#req-60) is not met for EUDI
            ([ADR 0043](../decisions/0043-identifiers-out-of-pdp-input.md)).

## REQ-57: An attestation about someone other than the requester follows an agreed relation from the verified requester {#req-57}

> An attestation can hold data about someone other than the requester. For such an attestation, the chain that GBO delivers MUST query the source only along a relation that the source recorded in its service description. The starting point MUST be the subject from the verified PID ([REQ-45](#req-45)). The starting point MUST NOT be a value that the caller chooses. The reference policy MUST deny a query that takes another entry point or asks for fields outside that relation. The service description MUST mark such a relation, with the kind of relation.

| # | Case | Outcome |
|---|---|---|
| 1 | Requester with a marriage that ended by the death of the partner | certificate with the data of that partner |
| 2 | Partner died on another date than the dissolution | no certificate. The source returns nothing, and the adapter answers HTTP 404. |
| 3 | Date incomplete (only year and month) | certificate |
| 4 | Entry point without the BSN of a citizen | denied: `PID_NOT_PRESENT` |
| 5 | Field outside the view | denied: `FIELD_NOT_PERMITTED` |
| 6 | Entry point with the BSN of someone other than the PID holder | the PDP cannot tell the difference, so this case depends on REQ-45 (*proposal*) |
| 7 | Relation not marked in the service description | *proposal, outcome open* |

- **Verification**: test
- **Status**: draft

??? note "Source and notes"

    - **Source**: derived. The requirement serves
        [PSA S11](https://ictu.github.io/GBO-PSA/main/capabilities/#s11-attesteringsuitgifte)
        ("agreements arrange binding to citizen and wallet") and
        [P-02](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/).
        Without a recorded relation from the requester, anyone with a valid PID
        can put data about any other person in an attestation. Compare
        Implementing Regulation (EU)
        [2025/1569](https://eur-lex.europa.eu/eli/reg_impl/2025/1569/oj),
        Annex II point 2(c) (only the minimum set of attributes).
    - **Addressee**: GBO-delivered component: the reference policy and the
        adapter. Interface agreement: the marking of the relation in the
        service description.
    - **Related**: [REQ-45](#req-45), [REQ-64](sources-identity.md#req-64),
        [REQ-72](logging-audit.md#req-72), [REQ-78](#req-78),
        [AV-10](admission.md#av-10),
        [AV-11](admission.md#av-11),
        [F-47](../traceability/findings.md#f-47),
        [Q-14](../traceability/open-questions.md#q-14),
        [Q-20](../traceability/answered-questions.md#q-20).
    - **Notes**:
        - Design choice: the relation runs through a view of
            the source. Filter arguments in the schema, which the policy requires
            with fixed values, also meet the requirement.
            In the view variant, the PDP does not see the relation and only limits
            the fields. The source carries the selection. The mechanism to check
            argument values exists.
        - Representation is outside this requirement. A person who asks on
            behalf of another falls under Annex II point 2(a) of Implementing
            Regulation 2025/1569 and a mechanism of its own (PSA
            [B-19](https://ictu.github.io/GBO-PSA/main/vraagstukken/#besluitregister)).
        - The deceased is not a data subject in the sense of the GDPR. The
            source logs the requester and the living parents
            ([AV-10](admission.md#av-10)).
        - More than one result from the source leads to a refusal
            ([REQ-116](#req-116)).

## REQ-58: Every bronhouder has its own certificate set for issuance, and missing material fails {#req-58}

> The GBO issuance facility MUST keep a certificate set of its own per bronhouder. The set holds a certificate that signs attestations, and an access certificate with which issuance shows itself to the wallet. The facility MUST NOT sign an attestation or a request to the wallet with the set of another bronhouder, in any case. If the set of a source is missing, incomplete, or differs from what is activated, issuance MUST refuse for that source. Issuance MUST NOT fall back to another set.

| # | Case | Outcome |
|---|---|---|
| 1 | Source with a complete set of its own | issuance under its own issuer and access certificate |
| 2 | Set missing | source blocked: `CERTIFICATE_SET_NOT_FOUND`. Other sources continue. |
| 3 | Set without OIN or organization name | source blocked: `CERTIFICATE_SET_INVALID` |
| 4 | Mounted material differs from the active release | no issuance configuration generated |
| 5 | Two sources behind one FSC peer | each its own set |

- **Verification**: test
- **Status**: ready for review

??? note "Source and notes"

    - **Source**: design: ARF v3.0.0 Annex 2
        [Reg_10a](https://eudi.dev/3.0.0/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/#Reg_10a)
        (at least one access certificate per registered service),
        [PuBPNot_04](https://eudi.dev/3.0.0/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/#PuBPNot_04)
        (every PuB-EAA can be authenticated with the trust anchors notified for
        that provider), and
        [ISSU_73](https://eudi.dev/3.0.0/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/#ISSU_73)
        (signing certificates per ETSI TS 119 412-6 clause 8). The other source
        is
        [PSA S11](https://ictu.github.io/GBO-PSA/main/capabilities/#s11-attesteringsuitgifte)
        ("the bronhouder stays legally and substantively responsible").
    - **Addressee**: GBO-delivered component: the reconciler and the
        generator of the issuance configuration.
    - **Related**: [REQ-64](sources-identity.md#req-64),
        [REQ-67](sources-identity.md#req-67), [REQ-77](#req-77),
        [F-50](../traceability/findings-closed.md#f-50),
        [F-81](../traceability/findings.md#f-81),
        [Q-07](../traceability/answered-questions.md#q-07),
        [Q-17](../traceability/open-questions.md#q-17),
        [ADR 0023](../decisions/0023-identity-convergence.md),
        [ADR 0028](../decisions/0028-pubeaa-productization.md).
    - **Notes**:
        - The set also holds a certificate for the status list.
            [Q-17](../traceability/open-questions.md#q-17) covers whether
            that certificate belongs to the source or to the facility, and who
            holds the keys. This requirement says which certificates exist. It
            does not say who keeps them.
        - No procedure exists to rotate and revoke certificates without a
            wallet update.
        - In production, a registered service also needs a registration
            certificate, and the seal key sits in a QSCD
            ([F-81](../traceability/findings.md#f-81)).
        - The reference QTSP gets a set of its own, and fails on an incomplete
            set.
            Missing QTSP material does not block source issuance.

## REQ-77: An attestation gets the validity and revocation policy of the bronhouder {#req-77}

> For each attestation type, the GBO issuance facility MUST apply the validity period that the bronhouder records. The facility MUST NOT apply a value from its own code. An attestation that is valid for more than 24 hours MUST carry a status reference with which it can be revoked. On instruction of the bronhouder, the facility MUST be able to revoke an issued attestation, without an action of the holder. The status list MUST NOT show which attestation a relying party checks.

| # | Case | Outcome |
|---|---|---|
| 1 | Validity recorded by the bronhouder | issued with that validity (*proposal*) |
| 2 | Validity longer than 24 hours | status reference in the attestation |
| 3 | Source data changed while the attestation is still valid for at least 24 hours | revoked (*proposal, who signals the change is open*) |
| 4 | Bronhouder revokes | status set to revoked (*proposal*) |
| 5 | Several attestations issued, also in one batch | each attestation gets its own random position in the status list |
| 6 | Few attestations on a status list | the list also holds unused positions, so its size does not show the number (*proposal*) |

- **Verification**: test
- **Status**: draft

??? note "Source and notes"

    - **Source**: design:
        - Implementing Regulation (EU)
            [2025/1569](https://eur-lex.europa.eu/eli/reg_impl/2025/1569/oj),
            article 4, as amended by
            [2026/1735](https://eur-lex.europa.eu/eli/reg_impl/2026/1735/oj),
            with these paragraphs:
            - paragraph 2: only the provider can revoke
            - paragraph 3: for a validity of more than 24 hours, revoke in at
                least the listed cases
            - paragraph 5: status information available with integrity and
                authenticity
        - ETSI TS 119 471 V1.1.1,
            [REQ-EAASP-6.1-02](https://www.etsi.org/deliver/etsi_ts/119400_119499/119471/01.01.01_60/ts_119471v010101p.pdf#page=17),
            as changed by Implementing Regulation (EU) 2026/1735 ("EAASP shall
            document the revocation mechanism in the EAAS practice statement")
        - ARF v3.0.0 Annex 2
            [VCR_05](https://eudi.dev/3.0.0/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/#VCR_05)
            (the provider "SHALL have a policy specifying under which
            conditions a PID, attestation, WIA, or KA it issued will be
            revoked"),
            [VCR_01b](https://eudi.dev/3.0.0/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/#VCR_01b)
            (SD-JWT VC: valid for at most 24 hours, or a status list),
            [VCR_11a](https://eudi.dev/3.0.0/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/#VCR_11a)
            (Token Status List),
            [VCR_17](https://eudi.dev/3.0.0/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/#VCR_17)
            (the provider "SHALL randomly assign the index for each PID or
            attestation, to prevent this index from becoming a correlator"),
            [VCR_18](https://eudi.dev/3.0.0/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/#VCR_18)
            (the provider "SHALL represent a sufficiently large number of PIDs,
            attestations, WIAs, or KAs on each Attestation Status List to ensure
            herd privacy", and "decoy entries can be added to the list"), and
            [VCR_09](https://eudi.dev/3.0.0/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/#VCR_09)
            (revoke when an attribute changes)
        - [PSA S11](https://ictu.github.io/GBO-PSA/main/capabilities/#s11-attesteringsuitgifte)
            ("agreements arrange … status, revocation and validity")
        - [GO](https://ictu.github.io/GBO-GO/main/) ("GBO is legally not a
            PuB-EAA provider")
    - **Addressee**: GBO-delivered component: the issuance facility.
    - **Related**: [REQ-58](#req-58), [REQ-64](sources-identity.md#req-64),
        [AV-12](admission.md#av-12),
        [AV-13](admission.md#av-13),
        [F-82](../traceability/findings.md#f-82),
        [Q-17](../traceability/open-questions.md#q-17),
        [Q-18](../traceability/open-questions.md#q-18),
        [ADR 0028](../decisions/0028-pubeaa-productization.md).
    - **Notes**:
        - The policy itself (VCR_05) belongs to the bronhouder as
            provider. That policy is a candidate connection condition
            ([AV-12](admission.md#av-12)) and no requirement on GBO.
            The facility revokes technically, on instruction of the bronhouder
            ([AV-13](admission.md#av-13)).
            [Q-17](../traceability/open-questions.md#q-17) covers who holds the
            key of the status list.
        - GBO only queries. It gets no signal when source data changes
            ([F-82](../traceability/findings.md#f-82)). For each type, the choice
            is short-lived (less than 24 hours) or long-lived with a change feed
            and revocation.
        - The size of a status list is a design choice. A bronhouder with few
            attestations needs relatively many unused positions.
        - The other points of the former security baseline are in
            [REQ-58](#req-58), [REQ-45](#req-45),
            [REQ-44](authorization.md#req-44),
            [REQ-64](sources-identity.md#req-64),
            [REQ-60](logging-audit.md#req-60),
            [REQ-72](logging-audit.md#req-72), and
            [REQ-11](authorization.md#req-11).

## REQ-78: Issuance issues nested claims, with selective disclosure per element as the schema prescribes {#req-78}

> The attestation schema of the source can define a claim as an object or a list. The GBO issuance facility MUST be able to issue such a claim in that form. It MUST apply the selective disclosure that the schema prescribes for each claim, also for each nested property and each list element. It MUST NOT refuse a schema, or flatten it, because it contains nested claims.

| # | Case | Outcome |
|---|---|---|
| 1 | Schema with only single-valued claims | issued, with `sd` per claim |
| 2 | Schema with an object or a list (for example the parents per person) | issued, with disclosure per element (*proposal*) |

- **Verification**: test
- **Status**: draft

??? note "Source and notes"

    - **Source**: design: ARF v3.0.0 Annex 2
        [ARB_30](https://eudi.dev/3.0.0/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/#ARB_30)
        (the rulebook records for all claims, also nested properties and list
        elements, whether they MUST, MAY, or MUST NOT be selectively
        disclosable),
        [PSA S11](https://ictu.github.io/GBO-PSA/main/capabilities/#s11-attesteringsuitgifte)
        ("attestations follow an established attestation rulebook and schema",
        and the bronhouder records mapping and attestation schema in its GBO
        configuration), and
        [P-02](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/).
    - **Addressee**: GBO-delivered component: the mapping profile and the
        generation of Type Metadata in the EUDI adapter.
    - **Related**: [REQ-57](#req-57), [REQ-64](sources-identity.md#req-64),
        [F-47](../traceability/findings.md#f-47),
        [Q-20](../traceability/answered-questions.md#q-20),
        [ADR 0017](../decisions/0017-gbo-simple-v1.md).
    - **Notes**:
        - The rulebook and the source choose whether a certificate models the
            parents per person. GBO does not make that choice.
        - Each claim in the source description has `sd` set to `always` (the
            default), `allowed`, or `never`. GBO carries this value into the
            generated Type Metadata.
        - Whether NL Wallet shows nested claims and lets the holder share them
            per element is wallet behavior. That behavior does not decide whether
            the requirement applies.

## REQ-116: An attestation contains only what the source answered, per its mapping, and an answer that does not fit gives no attestation {#req-116}

> The GBO issuance facility MUST take every claim of an attestation from the answer of the source. It MUST use the mapping that the bronhouder records in its service description ([REQ-64](sources-identity.md#req-64)). It MUST NOT round, convert, add, or derive a source value beyond what that mapping prescribes.

> An answer does not fit the mapping if a mandatory claim is missing or empty. It also does not fit if a value does not have the recorded type, or if the answer holds more than one result. If the answer does not fit the mapping, the facility MUST NOT issue an attestation. That includes an attestation with only the claims that do fit. An answer without a result MUST end as "not found", distinct from an error.

| # | Case | Outcome |
|---|---|---|
| 1 | Answer fits the mapping | attestation with exactly the mapped claims. Fields outside the mapping stay out. |
| 2 | Amount with cents, datatype `number` | value unchanged in the claim and without rounding |
| 3 | Mandatory claim missing | no attestation: HTTP 502, `GBO_SIMPLE_PATH_MISSING` in the log |
| 4 | Mandatory claim is `null`, or has another type | no attestation: HTTP 502, `GBO_SIMPLE_TYPE_MISMATCH` in the log |
| 5 | More than one result | no attestation: HTTP 502, `GBO_SIMPLE_RESULT_AMBIGUOUS` in the log |
| 6 | No result | not found: HTTP 404. The processing is still logged. |
| 7 | Optional claim missing or `null` | claim left out, the rest issued |

- **Verification**: test
- **Status**: draft

??? note "Source and notes"

    - **Source**: design: [PSA S11](https://ictu.github.io/GBO-PSA/main/capabilities/#s11-attesteringsuitgifte)
        ("the bronhouder stays legally and substantively responsible for the
        public attributes issued", "if attestation issuance needs a semantic
        mapping, the bronhouder records in its GBO configuration which mapping
        … applies"),
        [PSA S10](https://ictu.github.io/GBO-PSA/main/capabilities/#s10-semantiek-gegevenscatalogus)
        ("the set-up applies validation rules before delivery"), and
        [P-10](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/).
        This requirement is stricter than these sources: no partial attestation
        and no conversion by GBO.
    - **Addressee**: GBO-delivered component: the mapping profile and the
        issuance runtime of the EUDI adapter. Interface agreement: the mapping
        profile as part of the service description.
    - **Related**: [REQ-64](sources-identity.md#req-64), [REQ-78](#req-78),
        [REQ-101](asi.md#req-101), [REQ-124](#req-124),
        [Q-38](../traceability/open-questions.md#q-38),
        [ADR 0017](../decisions/0017-gbo-simple-v1.md).
    - **Notes**:
        - Design choice: `gbo-simple-v1` only copies, renames, and flattens.
            Selection, conversion, and conditions are not in it.
            A source that needs another form delivers it itself. Claims derived
            from source data are an open decision of PSA S11.
        - nl-wallet v0.5 cannot show a non-integer value. That is a product
            property.
        - If an error occurs, the consumer sees only 502. The error code is in
            the adapter log.
        - The ASIP does not use `gbo-simple-v1`. Its `asi` capability composes
            values with `pointer`, `join`, `const`, and `each`
            ([ADR 0039](../decisions/0039-asi-source-described-attributes.md)).
            The rule "no partial result" holds there too
            ([REQ-101](asi.md#req-101)).

## REQ-124: For every attestation, the versions of the mapping, the source schema, and the attestation schema are traceable {#req-124}

> For every issued attestation, the GBO issuance facility MUST make the applied versions traceable. These are the versions of the mapping of the bronhouder, of the source schema, and of the attestation schema. The facility MUST apply only the mapping that the bronhouder recorded for that data service in its GBO configuration ([REQ-116](#req-116)). If the bronhouder recorded no mapping, the facility MUST convert nothing.

| # | Case | Outcome |
|---|---|---|
| 1 | Mapping recorded and activated | converted. The mapping version, the source version, and the target version are traceable at issuance. |
| 2 | No mapping recorded | nothing converted, and no attestation |
| 3 | New mapping version activated | later issuances name the new version, and earlier ones name the old version |

- **Verification**: test
- **Status**: draft

??? note "Source and notes"

    - **Source**: design: [PSA S10](https://ictu.github.io/GBO-PSA/main/capabilities/#s10-semantiek-gegevenscatalogus)
        ("mappings to OOTS-EDM and attestation schemas are explicit. They can be
        traced to the source and target versions used"),
        [PSA S11](https://ictu.github.io/GBO-PSA/main/capabilities/#s11-attesteringsuitgifte)
        (the bronhouder records in its GBO configuration which mapping applies),
        and [D-14](https://ictu.github.io/GBO-PSA/main/ontwerpprincipes/).
    - **Addressee**: GBO-delivered component: issuance (the EUDI adapter).
    - **Related**: [REQ-59](logging-audit.md#req-59),
        [REQ-64](sources-identity.md#req-64),
        [REQ-66](sources-identity.md#req-66),
        [REQ-72](logging-audit.md#req-72), [REQ-116](#req-116),
        [Q-79](../traceability/open-questions.md#q-79).
    - **Notes**:
        - Traceability can come from the version of the activated source
            metadata ([REQ-66](sources-identity.md#req-66)) in the processing log
            record ([REQ-72](logging-audit.md#req-72)). The form is a design
            choice.
        - This requirement is the counterpart for the mapping of
            [REQ-59](logging-audit.md#req-59) (the policy version in the
            decision record).
        - S10 asks the same for the mapping to OOTS-EDM. That requirement
            follows after [Q-79](../traceability/open-questions.md#q-79).

## REQ-130: The issuance facility issues only to a verified wallet with a key storage that is not revoked {#req-130}

> Before the GBO issuance facility issues an attestation, it MUST verify the wallet instance attestation against the published list of wallet providers. If the attestation is bound to a key of the wallet, the facility MUST also verify the key attestation. It MUST then check that the key storage is not revoked. If one of these checks fails or is not possible, the facility MUST NOT issue the attestation.

| # | Case | Outcome |
|---|---|---|
| 1 | Wallet provider on the list, and key storage not revoked | issued |
| 2 | Wallet instance attestation missing, expired, or from a provider that is not on the list | refused |
| 3 | Key attestation missing, or its signature does not verify | refused |
| 4 | Key storage revoked | refused |
| 5 | Status of the key storage not available | no attestation, and the wallet can try again (*proposal*) |
| 6 | Key attestation without a status reference | refused (*proposal*) |

- **Verification**: test
- **Status**: draft

??? note "Source and notes"

    - **Source**: design:
        - ARF v3.0.0 Annex 2, [ISSU_30](https://eudi.dev/3.0.0/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/#ISSU_30)
            ("Before issuing a device-bound attestation, an Attestation
            Provider SHALL verify the Wallet Unit's key attestation using a
            trust anchor registered in the Wallet Provider LoTE. Moreover, it
            SHALL verify that the WSCD or keystore referenced in the KA has not
            been revoked.")
        - ARF v3.0.0 Annex 2, [ISSU_30a](https://eudi.dev/3.0.0/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/#ISSU_30a)
            ("Before issuing an attestation, an Attestation Provider SHALL: …
            authenticate and validate the WIA using the trust anchor(s)
            registered for the Wallet Provider in that LoTE.")
        - Implementing Regulation (EU)
            [2024/2979](https://eur-lex.europa.eu/eli/reg_impl/2024/2979/oj),
            Annex Ib, as added by
            [2026/1731](https://eur-lex.europa.eu/eli/reg_impl/2026/1731/oj),
            TR-WIA-4.1 ("The authorisation server shall also verify that this
            signing certificate can be verified with a trust anchor on the list
            of wallet providers"). TR_KA-5 asks the same of the credential
            issuer for the key attestation.
        - [PSA S11](https://ictu.github.io/GBO-PSA/main/capabilities/#s11-attesteringsuitgifte)
            ("agreements arrange binding to citizen and wallet")
    - **Addressee**: GBO-delivered component: the issuance facility.
    - **Related**: [REQ-45](#req-45), [REQ-77](#req-77),
        [ADR 0028](../decisions/0028-pubeaa-productization.md).
    - **Notes**:
        - The regulation has a wallet provider put the status of the key
            storage in every key attestation. Case 6 is therefore a wallet
            that does not follow the regulation.
        - The rules for a PID provider go further (LC_GEN-4: it checks the
            status "at least once every 24 hours", and "Where either is revoked,
            the provider shall revoke the person identification data"). GBO
            issues no PID, so these rules do not apply to the facility.

## REQ-131: An attestation refers to its seal certificate, and that certificate stays available {#req-131}

> Every attestation that the GBO issuance facility issues MUST refer to the certificate that supports its seal. The protected header MUST hold the location and the digest of that certificate. The facility MUST keep that certificate available at that location, without authentication, while an attestation under it is valid.

| # | Case | Outcome |
|---|---|---|
| 1 | Attestation issued | location and digest in the protected header. The certificate at the location matches the digest. |
| 2 | Anyone requests the location | the certificate, without authentication (*proposal*) |
| 3 | The bronhouder gets a different seal certificate | later attestations refer to the different certificate. The location in earlier attestations still gives the earlier certificate. (*proposal*) |

- **Verification**: test
- **Status**: draft

??? note "Source and notes"

    - **Source**: design:
        - [eIDAS](https://eur-lex.europa.eu/eli/reg/2014/910/2024-10-18),
            Annex VII (h) ("the location where the certificate supporting the
            qualified electronic signature or qualified electronic seal referred
            to in point (g) is available free of charge")
        - ETSI TS 119 472-1 V1.2.1,
            [PuB-EAA-5.6.3-02](https://www.etsi.org/deliver/etsi_ts/119400_119499/11947201/01.02.01_60/ts_11947201v010201p.pdf#page=35)
            ("The Protected Header of the digital signature signing a SD-JWT VC
            PuB-EAA shall contain the x5u and the x5t#S256 header parameters")
        - ETSI TS 119 472-1 V1.2.1,
            [PuB-EAA-6.6.3-02](https://www.etsi.org/deliver/etsi_ts/119400_119499/11947201/01.02.01_60/ts_11947201v010201p.pdf#page=43)
            ("The Protected Header of the CB-AdES digital signature signing an
            ISO/IEC-mdoc PuB-EAA shall contain the x5u and the x5t header
            parameters")
        - Implementing Regulation (EU)
            [2024/2979](https://eur-lex.europa.eu/eli/reg_impl/2024/2979/oj),
            Annex II, as replaced by
            [2026/1731](https://eur-lex.europa.eu/eli/reg_impl/2026/1731/oj)
            ("The technical specifications set out in clauses 2 to 6 of ETSI TS
            119 472-1 V1.2.1 (2026-02) apply.")
    - **Addressee**: GBO-delivered component: the issuance facility.
    - **Related**: [REQ-58](#req-58), [REQ-77](#req-77),
        [F-81](../traceability/findings.md#f-81),
        [Q-17](../traceability/open-questions.md#q-17),
        [ADR 0028](../decisions/0028-pubeaa-productization.md).
    - **Notes**:
        - No source says how long the certificate stays available. Without
            the certificate, a relying party cannot use the reference in a
            valid attestation. Case 3 follows from that reason.
        - Design choice: all attestations under one certificate have the same
            location. A location for each attestation makes a citizen
            traceable.
        - [Q-17](../traceability/open-questions.md#q-17) covers who holds the
            seal certificate.

## REQ-132: A re-issuance queries the source again, keeps no attribute values, and revokes the previous batch {#req-132}

> For a re-issuance with a refresh token, the GBO issuance facility MUST send the original source request to the source again. The facility MUST take every claim of the new batch from that answer ([REQ-116](#req-116)).

> After an issuance, the facility MUST NOT keep attribute values. It MUST keep the source request only sealed, and only while the refresh token is valid. The refresh token MUST be bound to the wallet unit.

> When the facility issues the new batch, it MUST revoke the previous batch of the same attestation type and format, if that batch is revocable. If the source answers that it has no data any more, the facility MUST revoke the previous batch and MUST NOT issue a new batch. In all other cases without a new batch, the re-issuance MUST NOT revoke the previous batch.

| # | Case | Outcome |
|---|---|---|
| 1 | The source answers with data | new batch with the claims from the new answer. The previous batch is revoked. |
| 2 | A source value changed since the last issuance | the new batch holds the new value. The previous batch is revoked. |
| 3 | Attestation about another person, chosen in a portal before the offer | the facility queries the source about the same person |
| 4 | Issuance based on a PID disclosure | the facility sends the same disclosed PID data. The citizen does not disclose again. |
| 5 | Source not available | deferred response. The previous batch stays valid. |
| 6 | Source answers that it has no data any more | the previous batch is revoked, and there is no new batch |
| 7 | Source or policy refuses | no new batch. The previous batch stays valid. |
| 8 | Refresh token without proof of the bound wallet unit | refused, and no source query |
| 9 | Refresh token expired | refused, and no source query. The facility no longer keeps the sealed request. |
| 10 | Storage after an issuance | the sealed request, and no attribute values |
| 11 | Previous batch valid for less than 24 hours, without a status reference | new batch. The previous batch expires. |
| 12 | Answer not usable: not complete, or the source does not know the person | deferred response. The previous batch stays valid. |
| 13 | The wallet also holds an attestation of another type, or the same type in another format | that attestation stays valid |
| 14 | The bronhouder revoked the attestation before the re-issuance | refused, and no source query (*proposal*) |

- **Verification**: test
- **Status**: draft

??? note "Source and notes"

    - **Source**: design:
        - [Q-93](https://github.com/ICTU/GBO-TO/issues/175), the answered
            part: keep the sealed source request, query the source again, and
            revoke the previous batch.
        - ETSI TS 119 471 V1.1.1,
            [REQ-EAASP-4.2.4.1-02](https://www.etsi.org/deliver/etsi_ts/119400_119499/119471/01.01.01_60/ts_119471v010101p.pdf#page=14)
            ("The EAASP shall check the validity of the EAA to be renewed and
            that the information used to verify the identity and attributes of
            the EAA Subject is still valid"). Implementing Regulation (EU)
            [2025/1569](https://eur-lex.europa.eu/eli/reg_impl/2025/1569/oj)
            applies this standard to PuB-EAA providers.
        - ETSI TS 119 471 V1.1.1,
            [REQ-EAASP-4.2.5.1-05](https://www.etsi.org/deliver/etsi_ts/119400_119499/119471/01.01.01_60/ts_119471v010101p.pdf#page=15)
            (revoke when "the EAASP is aware of changes which impact the
            validity of the EAA").
        - ARF v3.0.0 Annex 2,
            [ISSU_65](https://eudi.dev/3.0.0/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/#ISSU_65)
            (the provider "SHALL verify that a re-issued technical PID or
            device-bound attestation is issued to the same Wallet Unit as the
            existing PID or attestation").
        - ARF v3.0.0 Annex 2,
            [ISSU_35b](https://eudi.dev/3.0.0/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/#ISSU_35b)
            (discard unique values "as soon as they are no longer needed").
        - [OpenID4VCI 1.0, section 9](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#section-9)
            (deferred response).
        - [D-05](https://ictu.github.io/GBO-PSA/main/ontwerpprincipes/)
            (temporary storage only when necessary and lawful, with a recorded
            retention period).
    - **Addressee**: GBO-delivered component: the issuance facility.
    - **Related**: [REQ-11](authorization.md#req-11),
        [REQ-72](logging-audit.md#req-72), [REQ-77](#req-77),
        [REQ-116](#req-116), [REQ-130](#req-130),
        [AV-13](admission.md#av-13),
        [F-82](../traceability/findings.md#f-82),
        [Q-93](https://github.com/ICTU/GBO-TO/issues/175),
        [ADR 0028](../decisions/0028-pubeaa-productization.md).
    - **Notes**:
        - The refresh token is optional. Without it, a new batch is a new
            issuance with the citizen, and this requirement does not apply.
        - Design choice: the facility seals the source request as a whole, so
            it does not decide which parameter is personal data. The request
            holds the attestation type, the source, the subject identifier, and
            the offer parameters.
        - Design choice: the facility always revokes the previous batch, also
            if no value changed. A comparison needs the earlier values, or a
            value derived from them. The wallet unit compares the
            values
            ([ISSU_59](https://eudi.dev/3.0.0/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/#ISSU_59)).
            This choice deviates from OpenID4VCI 1.0, section 14.3.
            [Q-93](https://github.com/ICTU/GBO-TO/issues/175) gives the reason and the privacy disadvantage.
        - Design choice: a refusal does not revoke. A refusal can come from an
            error in the configuration, and a revoked attestation cannot become
            valid again
            ([eIDAS](https://eur-lex.europa.eu/eli/reg/2014/910/2024-10-18),
            article 45f(4)).
        - The longest lifetime of the refresh token waits for the legal
            assessment in [Q-93](https://github.com/ICTU/GBO-TO/issues/175). The working value is 30 days. The
            provider sets a shorter lifetime per attestation type.
        - [Q-93](https://github.com/ICTU/GBO-TO/issues/175) also covers the mandate of the facility to revoke at a
            re-issuance.
        - The wallet check of [REQ-130](#req-130) also applies to a
            re-issuance.
        - It is open who tells the citizen about a revocation
            ([issue #227](https://github.com/ICTU/GBO-TO/issues/227)).
        - A change between two re-issuances needs a signal from the source
            ([F-82](../traceability/findings.md#f-82)).

## Removed numbers

- REQ-51: removed. [REQ-44](authorization.md#req-44) (thin channel
    adapter) and [REQ-64](sources-identity.md#req-64) (source-owned
    description) cover "The adapter does not hard-code use-case
    parameters".

The list of all removed numbers is on the
[requirements overview](index.md#removed-numbers).

