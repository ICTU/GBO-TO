# ADR-0048: One service definition for every channel

- Status: proposed
- Date: 2026-12-21
- Satisfies: [S10](https://ictu.github.io/GBO-PSA/main/capabilities/#s10-semantiek-gegevenscatalogus), [S07](https://ictu.github.io/GBO-PSA/main/capabilities/#s07-gegevensontsluiting), [S08](https://ictu.github.io/GBO-PSA/main/capabilities/#s08-oots-adapter), [P-10](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/), [D-14](https://ictu.github.io/GBO-PSA/main/ontwerpprincipes/)
- Deliberation: [F-57](../traceability/findings.md#f-57), [F-74](../traceability/findings.md#f-74), [Q-79](../traceability/open-questions.md#q-79)

## Context and problem statement

The source document describes services per channel, in `capabilities`
([ADR-0016](0016-source-owned-metadata.md)). That structure has three gaps:

- OOTS has no capability. The Globaal Ontwerp expects the mapping
  configuration from the bronhouder.
- DvTP does not use the document. The GBO rules hold the DvTP offer
  ([F-74](../traceability/findings.md#f-74)).
- `eudi` and `asi` describe the same source data twice, with different
  mapping rules. What a source issues can differ from what it verifies.

One attestation also has exactly one query. Some services need more than
one query or more than one source
([reasons and examples](../concepts/service-definition.md#several-sources)).

## Proposed decision

The proposal has four parts:

1. A source describes a service once, for every channel. The definition has
   three blocks: `queries`, `mappings`, and `channels`.
2. The channels are `eudi`, `asi`, `oots`, and `dvtp`. They share the
   queries. They share the mapping too, unless a channel prescribes its own
   form.
3. A definition can have several queries, also at several sources. Each
   source decides on its own query.
4. Source document schema 2.0 replaces `capabilities` with `services`. The
   envelope, activation, releases, and certificate sets of
   [ADR-0016](0016-source-owned-metadata.md) do not change.

[Service definition](../concepts/service-definition.md) describes the
format. [ADR-0049](0049-jsonata-mapping.md) covers the mapping language, and
[ADR-0050](0050-service-definition-schema.md) covers the JSON Schemas.

## Why proposed, not accepted

Three points need agreement first:

- The change breaks the closed format of the source document. Every reader
  needs a new version.
- PSA B-12 and [Q-79](../traceability/open-questions.md#q-79) decide who
  runs the mapping for OOTS.
- PSA S10 leaves the content of the source configuration open.

## Considered options

1. One definition per service, for every channel (proposed).
2. Add the capabilities `oots` and `dvtp` to the current document. This is
   the smallest change. The same query and mapping then stand in up to four
   places.
3. Generate the document from an information model. A trial put the
   queries, the mapping, and the channels in annotations of the model. The
   content was the same, in a language that was not made for it.

## Consequences

- An `eudi` capability converts to a definition without loss. An `asi`
  capability converts per attribute.
- The reconciler can check a definition as a whole
  ([REQ-128](../requirements/sources-identity.md#req-128)). A difference
  between query, mapping, and channel then shows at onboarding. Under
  [ADR-0039](0039-asi-source-described-attributes.md), it shows at the first
  request.
- The reconciler needs the GraphQL schema of each source for that check.
  The source document does not hold it.
- A definition has fixed queries, because the reconciler checks them before
  use. For ASI, each attribute therefore becomes a service of its own
  ([REQ-92](../requirements/asi.md#req-92)). For example, a QTSP verifies a
  family name, a date of birth, and an address:
    - Under [ADR-0039](0039-asi-source-described-attributes.md), the ASIP
      builds one query with the fields of these three attributes.
    - With this proposal, the ASIP runs three services and sends three
      queries. The source and the logs get more requests.
    - One service with all three attributes is no alternative. If a QTSP
      asks only the family name, that service also asks the date of birth and
      the address.
- A query serves every channel of a service. If one channel needs more
  fields, GBO also asks them for the other channels. If the difference is
  large, two services are better.
- For DvTP, the query is the maximum of the scope. The legal ceiling stays
  with the catalog ([R15](../risks.md#r15)).

## Open points

These points are open:

- Which organization publishes a definition with several sources, and in
  which source document. The seal of a PuB-EAA names one authentic source
  ([ADR-0023](0023-identity-convergence.md)).
- The legal basis for joining the data of several sources
  ([PSA F7](https://ictu.github.io/GBO-PSA/main/generieke-functies/#f7-orkestratie-integratie)).
- The evidence for an OOTS request
  ([F-70](../traceability/findings.md#f-70)).
- Whether the ASIP can merge the queries of several attributes into one
  request. They go to the same source, so the source then still gets one
  query.

## Traceability

- Requirements: [REQ-58](../requirements/eudi-issuance.md#req-58),
  [REQ-64](../requirements/sources-identity.md#req-64),
  [REQ-92](../requirements/asi.md#req-92),
  [REQ-94](../requirements/asi.md#req-94),
  [REQ-128](../requirements/sources-identity.md#req-128)
- Findings: [F-57](../traceability/findings.md#f-57) (open),
  [F-70](../traceability/findings.md#f-70) (open),
  [F-74](../traceability/findings.md#f-74) (open)
- Open questions: [Q-38](../traceability/open-questions.md#q-38),
  [Q-79](../traceability/open-questions.md#q-79)
