# ADR-0049: JSONata as the mapping language for every channel

- Status: proposed
- Date: 2026-12-21
- Satisfies: [S10](https://ictu.github.io/GBO-PSA/main/capabilities/#s10-semantiek-gegevenscatalogus), [S08](https://ictu.github.io/GBO-PSA/main/capabilities/#s08-oots-adapter), [S11](https://ictu.github.io/GBO-PSA/main/capabilities/#s11-attesteringsuitgifte), [D-14](https://ictu.github.io/GBO-PSA/main/ontwerpprincipes/), [P-02](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/)
- Deliberation: [ADR-0024](0024-canonical-semantic-models.md) (is gbo-simple-v1 sufficient?), [REQ-116](../requirements/eudi-issuance.md#req-116)

## Context and problem statement

[ADR-0017](0017-gbo-simple-v1.md) copies source values to claims, without
conversion. A source that needs another form delivers that form itself.
[ADR-0039](0039-asi-source-described-attributes.md) adds four operations
for ASI. OOTS has no mapping rules.

The formats of OOTS and the EUDI wallet are set outside GBO, and they
require conversions. Two facts show that copying is not enough:

- The European Proof of Age attestation requires `age_over_18` and forbids
  the date of birth. The BRP holds only the date of birth.
- The formats contradict each other. Sex is `MALE` in OOTS and `1` in the
  PID. A source cannot deliver one form that fits both.

If each source solves this itself, every source needs an extra interface
per format. PSA S07 asks for one interface per source.

### Where GBO must run a mapping {#where-gbo-must-run-a-mapping}

The PSA already gives this task to GBO. If the bronhouder configures a
mapping for OOTS, the central mapping function translates the source data
([S08](https://ictu.github.io/GBO-PSA/main/capabilities/#s08-oots-adapter)).
The Globaal Ontwerp says the same about
[attestations](https://ictu.github.io/GBO-GO/main/#uitgifte-van-attestaties-voor-de-eudi-wallet-pubeaa-uitgifte).

In these cases, the source cannot take over the task with one interface for
every channel:

| Case | Channel | Why the source cannot do it |
|---|---|---|
| The proof of birth needs `MALE`, `UK`, and `de Boer` | OOTS | The same source data must become `1` and `GB` in an attestation |
| The proof of residence needs the name of the province | OOTS | The Certificate of Residence must leave the province out of a Dutch address |
| The Proof of Age needs `age_over_18` | EUDI | The register holds a fact. The answer depends on the day of the question |
| The EU Company Certificate needs an EUID and a NACE code | EUDI | The trade register has a national number and activity code, and other services need those |
| The financial passport needs a total per month | EUDI | Only the party that has all answers can add them |

Without these conversions, GBO passes OOTS evidence on unstructured
([GO F3](https://ictu.github.io/GBO-GO/main/#f3-gegevensvoorziening)). The
receiving authority then cannot process it automatically. GBO cannot issue
these attestations at all.

## Proposed decision

The proposal has four parts:

1. Every mapping in a service definition is a JSONata 2.0 expression. No
   other mapping language exists in the format.
2. The bronhouder publishes the mapping. GBO runs it and adds nothing
   ([REQ-116](../requirements/eudi-issuance.md#req-116)).
3. An expression runs without side effects and within fixed limits
   ([REQ-129](../requirements/sources-identity.md#req-129)). `$eval` and
   external functions are refused. The only access to time is `$now()`.
4. ASI can verify a derived value under five conditions, as an exception
   to [ADR-0039](0039-asi-source-described-attributes.md). See
   [Derived values for ASI](#derived-values-for-asi).

If the team accepts this ADR, it supersedes
[ADR-0017](0017-gbo-simple-v1.md) and parts 3 and 4 of
[ADR-0039](0039-asi-source-described-attributes.md). It also changes part 5
of [ADR-0018](0018-eudi-disclosure-issuance.md), because the adapter then
runs JSONata.

### The end of gbo-simple-v1 {#end-of-gbo-simple-v1}

JSONata replaces gbo-simple-v1 completely, so a source does not choose
between the two. Each part of the old profile gets a new place:

| gbo-simple-v1 | Service definition |
|---|---|
| `pointer` per claim | An expression in `mappings.values`, such as `queries.result.brp.voornamen` |
| `datatype` and `optional` per claim | The type and `required` in `result_schema` |
| More than one result is an error | `exactly_one` on the query |
| Hard limits in the profile | The limits of [REQ-129](../requirements/sources-identity.md#req-129) |
| `label`, `description`, and `sd` per claim | The same fields in the channel `eudi` |

[ADR-0017](0017-gbo-simple-v1.md) stays in the decision log as history. The
descriptions of the `eudi` capability and the adapter change only after
acceptance.

### Derived values for ASI {#derived-values-for-asi}

A QTSP uses ASI to verify a value at the source before it issues an
attestation. For an attestation "18 or older", the two designs differ:

| Step | [ADR-0039](0039-asi-source-described-attributes.md) | Proposed |
|---|---|---|
| The QTSP asks | Is this date of birth correct? | Is it correct that `age_over_18` is true? |
| The ASIP compares with | The date of birth in the BRP | The outcome of the mapping on that date |
| Who derives the age limit | The QTSP | The mapping of the bronhouder |
| The QTSP needs the date of birth | Yes | No |

The exception holds under five conditions:

| Condition | Reason |
|---|---|
| The derived attribute has its own identifier in the attribute catalog | The QTSP and the citizen see that the request is about the age limit, and not about the date of birth |
| The rule is in the service definition that the source publishes | The bronhouder answers for the rule. GBO only runs it |
| The rule uses only data of the one authentic source and the date of the request | The sealed response names exactly one authentic source ([REQ-94](../requirements/asi.md#req-94)) |
| If the data is too incomplete, the answer is `Unknown` ([REQ-84](../requirements/asi.md#req-84)) | If only the year of birth is known, `NoMatch` can be a false statement about the citizen |
| The comparison is exact and never gives `MatchWithVariation` | An age limit is true or false. A near match has no meaning |

## Why proposed, not accepted

GBO kept logic of the source out of its components on purpose
([ADR-0017](0017-gbo-simple-v1.md)). GBO already runs a mapping, but that
mapping can only copy. This proposal lets it convert, so the team must weigh
the risk ([R38](../risks.md#r38)).

## Considered options

| Option | For | Against |
|---|---|---|
| 1. JSONata for every channel (proposed) | One language, one validator, and one engine. It covers every conversion that the prescribed formats ask for | GBO runs expressions of a source |
| 2. gbo-simple-v1 for EUDI, four operations for ASI, and a third form for OOTS | No change for EUDI and ASI | Three sets of rules. The Proof of Age stays impossible |
| 3. More operations in gbo-simple-v1 | GBO controls each operation | Each new conversion needs a new profile version and a change in every adapter |
| 4. The source delivers each form itself | GBO runs no logic | An interface per format at every source, against PSA S07 |

A prototype converted the gbo-simple-v1 rules of existing attestations to
JSONata. The claims were equal, and an answer with more than one result
was refused in the same way.

## Consequences

- The issuance facility, the ASIP, and the OOTS adapter need the same
  JSONata engine and the same limits.
- Nested claims become possible
  ([REQ-78](../requirements/eudi-issuance.md#req-78)). A mapping can return
  an object or a list. The channel sets selective disclosure for each part
  ([Nested claims](../concepts/service-definition.md#nested-claims)).
- A mapping is code of the bronhouder. It needs example data with the
  expected outcome, as a conformance test.
- The version of a mapping follows from the release of the source document,
  as [REQ-124](../requirements/eudi-issuance.md#req-124) asks.
- The schema of an attestation no longer follows from the mapping rules.
  `result_schema` states it. Without that schema, GBO cannot see that a
  mandatory claim is missing.

## Open points

These points are open:

- Whether `eudi` requires a `result_schema`. The proposal makes it
  optional, and onboarding gives a warning.
- The limits for time, depth, and output size.
- Which organization can issue a Proof of Age attestation.

## Traceability

- Requirements: [REQ-78](../requirements/eudi-issuance.md#req-78),
  [REQ-84](../requirements/asi.md#req-84),
  [REQ-94](../requirements/asi.md#req-94),
  [REQ-116](../requirements/eudi-issuance.md#req-116),
  [REQ-124](../requirements/eudi-issuance.md#req-124),
  [REQ-129](../requirements/sources-identity.md#req-129)
- Open questions: [Q-79](../traceability/open-questions.md#q-79)
