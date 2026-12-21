# Constraints

Four sources set the constraints for this design: the PSA, the law, the
GDI standards, and the functional requirements for DvTP. Each constraint
links to its normative text, and the TO does not restate that text. If a
design element conflicts with a constraint, one of these records the
conflict:

- an entry in [Risks and technical debt](risks.md),
- a [finding](traceability/findings.md),
- an [architecture decision](decisions/index.md).

## Architecture principles (PSA)

The 16 architecture principles of the PSA bind this design. The PSA page
has no anchor per principle. For this reason, each link opens the
[principles page](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/).
The following principles constrain the technical design most directly:

| ID | Principle | Bearing on the TO |
|---|---|---|
| [P-01](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/) | Legal basis before exchange | Before data flows, the PDP judges every request under a regime. The evidence in the request selects the regime ([ADR-0031](decisions/0031-regime-from-evidence.md)). |
| [P-02](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/) | Minimal data processing | The PDP decides on each field of the GraphQL query ([REQ-17](requirements/authorization.md#req-17)). |
| [P-04](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/) | BSN-free for private consumers | In DvTP, the consumer holds no citizen identifier. After the allow decision, the source decrypts its own value ([ADR-0033](decisions/0033-gateway-decrypts-after-allow.md)). See [Pseudonymization](concepts/pseudonymization.md). |
| [P-06](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/) | Support for the EUDI wallet | The PSA treats this principle as a hook outside version 1. The TO still designs EUDI issuance and ASI verification. |
| [P-07](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/) | Trust through recognized admission and trust anchors (until September 2026: "trust framework based on PKI") | Every FSC connection uses mTLS with PKI certificates. Admission comes from a register ([REQ-61](requirements/admission.md#req-61)). The legal identity comes from the certificate ([REQ-67](requirements/sources-identity.md#req-67)). See [Identity and trust](concepts/identity-trust.md). |
| [P-09](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/) | Open standards and vendor independence | The design uses FSC, AuthZEN, OpenID4VCI and OpenID4VP, GraphQL, OPA, LDV, W3C Trace Context, and OAuth 2.0. |
| [P-10](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/) | Data sovereignty: the bronhouder keeps control | Sources own their schema, service description, decryption keys, and policy. PAP and PDP are at the bronhouder ([ADR-0021](decisions/0021-central-pap-signed-bundles.md)). |
| [P-12](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/) | Logging and non-repudiation | The design has three authoritative records, one per Logius standard. The ADL holds the authorization decisions ([ADR-0036](decisions/0036-adl-decision-record.md)). The LDV logbook of each controller holds the processings ([ADR-0026](decisions/0026-ldv-integration.md)). FSC-Logging holds the transport. The W3C trace ID joins the three records, and the FSC transaction ID is recorded next to it ([ADR-0035](decisions/0035-w3c-trace-context.md)). See [Logging, audit and traceability](concepts/logging.md). |
| [P-13](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/) | Transparency and access for the citizen | The citizen views and revokes consents ([REQ-38](requirements/consent.md#req-38)). Each controller can answer an access request from its LDV logbook. |
| [P-14](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/) | Separation of generic and specific functions | GBO has one generic chain. Route-specific adapters are at the edge ([REQ-44](requirements/authorization.md#req-44)). |

## Design principles (PSA)

The 14 design principles govern how the GBO components are built. Each
link opens the
[design principles page](https://ictu.github.io/GBO-PSA/main/ontwerpprincipes/).
The following design principles constrain the TO most directly:

| ID | Principle | Bearing on the TO |
|---|---|---|
| [D-01](https://ictu.github.io/GBO-PSA/main/ontwerpprincipes/) | Decentral where possible, central where necessary | Each bronhouder has its own PDP and PAP. Each provider issues its own tokens. GBO has central components only where they are necessary: the consent facility (toestemmingsvoorziening) and the admission register. |
| [D-03](https://ictu.github.io/GBO-PSA/main/ontwerpprincipes/) | Use national generic facilities (GDI) unless | GBO reuses FSC, FTV, BSNk PP, DigiD, and PKIoverheid and does not rebuild them. |
| [D-07](https://ictu.github.io/GBO-PSA/main/ontwerpprincipes/) | Open source unless | All GBO components are open source (EUPL). |
| [D-08](https://ictu.github.io/GBO-PSA/main/ontwerpprincipes/) | Comply or explain: mandatory open standards | A deviation from a mandated standard is an explicit ADR or risk. |
| [D-09](https://ictu.github.io/GBO-PSA/main/ontwerpprincipes/) | API-first | All interfaces (koppelvlakken) are specified APIs. See [Context and scope](context.md). |
| [D-11](https://ictu.github.io/GBO-PSA/main/ontwerpprincipes/) | Least privilege | Authorization is closed-world: without a rule, there is no access. Only the FSC Inway reaches the source gateway ([REQ-81](requirements/pseudonymization.md#req-81)). |
| [D-13](https://ictu.github.io/GBO-PSA/main/ontwerpprincipes/) | Standardize where possible, make exceptions explicit | Exceptions to a standard are visible in the data and in the ADR log. An example is the `file` metadata transport ([AV-08](requirements/admission.md#av-08)). |
| [D-14](https://ictu.github.io/GBO-PSA/main/ontwerpprincipes/) | Semantic and technical interoperability | A transformation to the format of a channel is explicit, has a version, and can be tested. The proposal is a mapping in the [service definition](concepts/service-definition.md) of the source. |

## Requirements

The [requirements](requirements/index.md) state testable demands on what
GBO builds and on the interfaces between GBO and other parties. Each
requirement names its source. The source is a passage in the GO, the PSA,
or FR-DvTP, or a principle for which a finding showed the need. The
arc42 sections explain how the design meets the requirements. The status
of each requirement is one of these words: draft, ready for review,
approved, covered, or withdrawn.

The requirements page also lists the guidelines for bronhouders
([RL-01 to RL-05](requirements/authorization.md#policy-management)). A guideline is a
recommendation for bronhouders. It puts no demand on GBO.

## Connection conditions (candidates)

Some demands fall on the parties that connect to GBO, and GBO itself does
not carry them. The TO collects these demands as candidate connection
conditions ([AV-01 to AV-15](requirements/admission.md#connection-conditions)).
They are input for the management organization, which sets the real
connection conditions
([PSA S04](https://ictu.github.io/GBO-PSA/main/capabilities/#s04-organisatie-authenticatie-vertrouwensstelsel)).

The candidates apply to three types of party:

| Party | Candidates |
|---|---|
| Consumer | [AV-01](requirements/admission.md#av-01) trace context, [AV-02](requirements/admission.md#av-02) LDV, [AV-03](requirements/admission.md#av-03) consent facility and BSNk PP, [AV-04](requirements/admission.md#av-04) own FSC peer. [AV-05](requirements/admission.md#av-05) proof sent unchanged, [AV-14](requirements/admission.md#av-14) contact details for GDPR rights, [AV-15](requirements/admission.md#av-15) equivalent alternative. |
| Integrator | [AV-06](requirements/admission.md#av-06) admitted separately, acts as processor |
| Bronhouder | [AV-07](requirements/admission.md#av-07) to [AV-13](requirements/admission.md#av-13): service description, consent to a taken-over description, old decryption keys, LDV for relation attestations, and validity and revocation policy |

## BSNk preconditions

BSNk PP sets preconditions that the DvTP design must respect
([BSNK-01 to BSNK-11](requirements/pseudonymization.md#bsnk-preconditions)). These
preconditions are facts about an external facility. They are not
requirements on GBO. Three of them shape the design most:

- Transformation is possible only while the citizen is logged in
  ([BSNK-04](requirements/pseudonymization.md#bsnk-04)). As a result,
  the consent facility makes all values at consent time, and the proof
  freezes at consent ([F-78](traceability/findings.md#f-78)).
- Only a recognized party can activate and transform
  ([BSNK-01](requirements/pseudonymization.md#bsnk-01)). It is open
  whether the consent facility can be such a party
  ([Q-26](traceability/open-questions.md#q-26),
  [Q-49](traceability/open-questions.md#q-49)).
- The interfaces are SOAP with PKIoverheid
  ([BSNK-11](requirements/pseudonymization.md#bsnk-11)).

How the register finds a returning citizen is an open design choice. The
working assumption is
[route D](requirements/pseudonymization.md#route-d)
([ADR-0040](decisions/0040-route-d-citizen-recognition.md), proposed).

## Functional requirements DvTP (FR-DvTP v0.9)

FR-DvTP v0.9 contains the functional requirements FR-01 to FR-39 for the
DvTP route. The document is not public. For this reason, the TO
names a criterion without a link, for example "FR-34, criterion 1".

FR-DvTP v0.9 has known contradictions. If the text and a decision
conflict, the requirements follow the decision. The known contradictions
are:

- FR-22 to FR-24 name the same consent statuses with different words.
  The rationale of FR-23 contradicts its criteria
  ([F-97](traceability/findings.md#f-97)).
- FR-39 puts policy at a central authority, and FR-26 puts it at a
  central authorization component. FR-25 ties the GDPR pointer to
  "revocation no longer possible". FR-35 describes a register content
  that the design does not use ([F-98](traceability/findings.md#f-98)).

## Legal and regulatory constraints

The PSA groups its principles by legal framework. The following
frameworks constrain this design:

| Constraint | Source | Bearing on the TO |
|---|---|---|
| AVG (GDPR) | [PSA architecture principles](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/), framework 1 | Data minimization, purpose limitation (doelbinding), and legal basis (grondslag). Each controller (Verantwoordelijke) logs its own processing ([ADR-0026](decisions/0026-ldv-integration.md)). |
| Digital Government Act (Wdo) and PKIoverheid | PSA framework 3 | Organization identity through PKI certificates and the OIN. |
| eIDAS2 and ARF | PSA framework 4 | EUDI wallet support. Article 45e: the Authentic Source Interface ([ADR-0037](decisions/0037-asi-oauth-front-door.md)). |
| eIDAS implementing regulations of 2026 (ASI) | CIR (EU) 2025/1569 art. 9, CIR (EU) 2026/1735 Annex IV | Art. 9 applies from August 19, 2026. From January 1, 2027, the verify interface follows ETSI TS 119 478 clause 6.1.1, clause 6.2.3, or both. From that date, every result is sealed. The authorization part stays a national choice ([F-80](traceability/findings.md#f-80)). |
| eIDAS implementing regulations of 2026 (PuB-EAA) | CIR (EU) 2026/1735 (ETSI TS 119 471), CIR (EU) 2026/1731 (ETSI TS 119 412-6, TS 119 472-3), CIR (EU) 2026/1730, and CIR (EU) 2025/848 | PuB-EAA issuance falls under the same standard as QEAA issuance. The issuer needs designation and a registration with entitlement `PUB_EAA_Provider`. It also needs an access certificate, a registration certificate, and a qualified seal certificate with its own profile ([F-81](traceability/findings.md#f-81), [Q-28](traceability/open-questions.md#q-28)). |
| BSN legislation (Wabb) | PSA framework 6 | Private parties must not process the BSN. This rule drives pseudonymization and the BSN exception for the QTSP ([F-86](traceability/findings.md#f-86)). |
| Single Digital Gateway Regulation (EU 2018/1724) | [GO interaction patterns](https://ictu.github.io/GBO-GO/main/#3-interactiepatronen) | The OOTS connection over AS4 is an obligation under EU law, and GBO has no choice in it ([ADR-0020](decisions/0020-as4-bridge-for-oots.md)). |
| European message formats | [OOTS data models](https://ec.europa.eu/digital-building-blocks/sites/display/OOTS/), [PID rulebook](https://github.com/eu-digital-identity-wallet/eudi-doc-attestation-rulebooks-catalog/blob/main/rulebooks/pid/pid-rulebook.md), [Proof of Age](https://github.com/eu-digital-identity-wallet/av-doc-technical-specification/blob/main/docs/annexes/annex-A/annex-A-av-profile.md) | Names, codes, and structure of evidence and attestations are set outside GBO. Neither GBO nor a source can change them, and the formats differ from each other. Source data needs a conversion per format ([ADR-0049](decisions/0049-jsonata-mapping.md), proposed). |

## Standards

The capabilities chapter of the PSA lists the agreements, standards, and
facilities (voorzieningen) per capability, with their gaps. See
[capabilities S01 to S11](https://ictu.github.io/GBO-PSA/main/capabilities/).
The design builds directly on the following standards:

- Connectivity and authorization: OpenFSC, OpenFTV with OpenID AuthZEN
  1.0 and the FTV GraphQL profile, OPA/Rego, GraphQL, and PKIoverheid.
- Pseudonymization: BSNk PP.
- EUDI issuance: OpenID4VCI, OpenID4VP, and SD-JWT VC.
- ASI verification: ETSI TS 119 478, OAuth 2.0 with PKCE, DPoP
  (RFC 9449), and JWT access tokens (RFC 9068). ASI verification also
  uses dynamic client registration (RFC 7591), authorization server
  metadata (RFC 8414), resource indicators (RFC 8707), rich authorization
  requests (RFC 9396), and problem details (RFC 9457).
- Logging and traceability: LDV 1.0.0 (Logboek Dataverwerkingen),
  ADL (Authorization Decision Log), FSC-Logging (draft), W3C Trace
  Context, and OpenTelemetry.

The proposed service definition adds two standards: JSON Schema 2020-12
([ADR-0050](decisions/0050-service-definition-schema.md)) for
the format, and JSONata 2.0 for the mapping.

If the design deviates from a standard that the PSA names, a risk entry
records the deviation. For example, the design uses Rego instead of ODRL as
policy language ([R16](risks.md#r16)).

## Proposed changes to constraints {#proposed-changes}

The TO also sets constraints on itself, in decisions and requirements. The
proposed [service definition](concepts/service-definition.md) needs a
change to six of them. Until the team accepts
[ADR-0048](decisions/0048-service-definition.md) and
[ADR-0049](decisions/0049-jsonata-mapping.md), the constraints in force
apply:

| Constraint in force | Proposed change | Reason |
|---|---|---|
| A mapping only copies. A source that needs another form delivers it itself ([ADR-0017](decisions/0017-gbo-simple-v1.md)) | A mapping can convert, in JSONata and within fixed limits | OOTS and the EUDI wallet prescribe another form than the source has. OOTS uses its own code lists: `MALE` for `Man`, and `UK` for `GB`. A family name includes its prefix, and the BRP holds the two parts apart. The Proof of Age requires `age_over_18`, and the BRP holds a date of birth. [Mappings](concepts/service-definition.md#mappings) has more examples |
| Issuance must not add or convert a value ([REQ-64](requirements/sources-identity.md#req-64)) | Issuance must not add or convert a value beyond what the published mapping prescribes | [REQ-116](requirements/eudi-issuance.md#req-116) already has this wording. The bronhouder stays responsible, because it publishes the mapping |
| The ASIP compares only values that the source holds as fields ([ADR-0039](decisions/0039-asi-source-described-attributes.md)) | The ASIP can also compare a value that the mapping derives, under [five conditions](decisions/0049-jsonata-mapping.md#derived-values-for-asi) | Without derivation, a QTSP that attests "18 or older" can verify only a date of birth, so it must process that date. That is more than it needs ([P-02](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/)). With this change, it asks only whether `age_over_18` is correct. The eIDAS regulation names age as an attribute to verify at the source |
| An ASI request for several attributes gives one combined query ([REQ-92](requirements/asi.md#req-92)) | Each attribute has its own service with a fixed query. Three attributes give three queries | GBO can check a query before use only if the query is fixed. One fixed query for three attributes also asks the other two if the QTSP requests one. [ADR-0048](decisions/0048-service-definition.md#consequences) has an example |
| One attestation has one query on one source ([ADR-0016](decisions/0016-source-owned-metadata.md)) | A definition can have several queries and sources. ASI keeps one source | The answer to some questions is spread over registers, and all parts must have the same date. The message can also hold only the outcome, and not the data of each source. [Several sources](concepts/service-definition.md#several-sources) lists the reasons |
| Attestations have no nested claims ([accepted debt](risks.md#accepted-technical-debt)) | A mapping can return objects and lists, with selective disclosure for each part | European formats prescribe them: `address`, `place_of_birth`, and `nationalities` in the PID, and `legal_representative` in the EU Company Certificate. [REQ-78](requirements/eudi-issuance.md#req-78) asks for them. See [Nested claims](concepts/service-definition.md#nested-claims) |

## Traceability

- Requirements: [REQ-17](requirements/authorization.md#req-17),
  [REQ-38](requirements/consent.md#req-38),
  [REQ-44](requirements/authorization.md#req-44),
  [REQ-61](requirements/admission.md#req-61),
  [REQ-67](requirements/sources-identity.md#req-67),
  [REQ-64](requirements/sources-identity.md#req-64),
  [REQ-78](requirements/eudi-issuance.md#req-78),
  [REQ-81](requirements/pseudonymization.md#req-81),
  [REQ-92](requirements/asi.md#req-92),
  [REQ-116](requirements/eudi-issuance.md#req-116),
  [RL-01](requirements/authorization.md#rl-01) to
  [RL-05](requirements/authorization.md#rl-05),
  [AV-01](requirements/admission.md#av-01) to
  [AV-15](requirements/admission.md#av-15),
  [BSNK-01](requirements/pseudonymization.md#bsnk-01),
  [BSNK-04](requirements/pseudonymization.md#bsnk-04),
  [BSNK-11](requirements/pseudonymization.md#bsnk-11)
- Findings: [F-78](traceability/findings.md#f-78) (open),
  [F-80](traceability/findings.md#f-80) (open),
  [F-81](traceability/findings.md#f-81) (open),
  [F-86](traceability/findings.md#f-86) (open),
  [F-97](traceability/findings.md#f-97) (open),
  [F-98](traceability/findings.md#f-98) (open),
  [F-111](traceability/findings.md#f-111) (open),
  [F-112](traceability/findings.md#f-112) (open)
- Open questions: [Q-26](traceability/open-questions.md#q-26) (open),
  [Q-28](traceability/open-questions.md#q-28) (open),
  [Q-49](traceability/open-questions.md#q-49) (open)
