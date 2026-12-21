# ADR-0050: JSON Schema as the format of the service definition

- Status: proposed
- Date: 2026-12-21
- Satisfies: [S10](https://ictu.github.io/GBO-PSA/main/capabilities/#s10-semantiek-gegevenscatalogus), [D-14](https://ictu.github.io/GBO-PSA/main/ontwerpprincipes/)
- Deliberation: [F-57](../traceability/findings.md#f-57), [ADR-0048](0048-service-definition.md)

## Context and problem statement

[ADR-0048](0048-service-definition.md) proposes one service definition for
every channel. Several parties work with it:

- A bronhouder writes a definition.
- The reconciler validates it.
- The issuance facility, the ASIP, and the OOTS adapter run it.

If the format stands only in text and examples, each party reads it in its
own way. A field that one party accepts can then fail at another party.

## Proposed decision

The proposal has five parts:

1. The format of a service definition is a set of JSON Schemas, in version
   2020-12:

    | Schema | Describes | Used by |
    |---|---|---|
    | [`service-definition.schema.json`](../assets/schemas/service-definition.schema.json) | The definition as the author writes it, with references to files | The bronhouder |
    | [`service-definition-published.schema.json`](../assets/schemas/service-definition-published.schema.json) | The definition as the source publishes it, with the content of each file | The reconciler and the channel components |
    | [`authorization-profile.schema.json`](../assets/schemas/authorization-profile.schema.json) | The optional rule data of a query | The source |
    | [`code-list.schema.json`](../assets/schemas/code-list.schema.json) | A code list with its name, version, and source | The bronhouder |

2. The schemas are normative. If a text or an example differs from a schema,
   the schema applies. [Service definition](../concepts/service-definition.md)
   explains the format.
3. The format is closed. Validation refuses a field that the schema does not
   name, as [ADR-0016](0016-source-owned-metadata.md) already does.
4. The published schema follows from the other schemas. Nobody edits it by
   hand.
5. A published version of a schema does not change. A change that breaks an
   existing definition gets a new major version.

A schema checks the form of a definition. It cannot check that the parts fit
together, such as a query and the GraphQL schema of the source.
[REQ-128](../requirements/sources-identity.md#req-128) covers that check.

## Why proposed, not accepted

This decision depends on [ADR-0048](0048-service-definition.md). If the team
changes that format, the schemas change with it.

## Considered options

| Option | For | Against |
|---|---|---|
| 1. JSON Schema (proposed) | The definition is JSON. Editors, validators, and code generators support the standard | It cannot express every rule |
| 2. Text and examples | No extra files | No automatic check, and each party reads the text in its own way |
| 3. The code of the reconciler | One place for form and content | A bronhouder can validate only after it publishes |
| 4. A LinkML model that generates the schema | The information model uses the same language | An extra step and an extra language for a technical format |

## Consequences

- A bronhouder can validate a definition in its editor or its build, before
  it publishes.
- Every field has a description in the schema, and most fields have an
  example. The schema is therefore also the reference for builders.
- The builders of the issuance facility, the ASIP, and the OOTS adapter can
  generate types from the published schema.
- The schemas need an owner and a release process.

## Open points

These points are open:

- Who maintains the schemas, and at which address they are published. The
  `$id` in the schemas is provisional, and its address does not work.
- Where the tool that derives the published schema gets its place. It is not
  part of this repository.
- The name. The `$id` and the title use "service specification", and this
  design uses "service definition".
- How the version of the schema relates to the `schema_version` of the source
  document ([ADR-0016](0016-source-owned-metadata.md)).
- Which part of JSON Schema a `result_schema` can use. GBO must be able to
  make Type Metadata from it ([ADR-0017](0017-gbo-simple-v1.md)).

## Traceability

- Requirements: [REQ-64](../requirements/sources-identity.md#req-64),
  [REQ-128](../requirements/sources-identity.md#req-128)
- Findings: [F-57](../traceability/findings.md#f-57) (open)
