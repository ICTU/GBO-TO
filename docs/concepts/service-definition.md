# Service definition

A service definition (dienstspecificatie) describes one service of a source
for every channel. It states which data GBO asks, what the data becomes,
and through which channel it leaves.

This page is a proposal. Three proposed decisions record it:
[ADR-0048](../decisions/0048-service-definition.md) for the definition,
[ADR-0049](../decisions/0049-jsonata-mapping.md) for the mapping language, and
[ADR-0050](../decisions/0050-service-definition-schema.md) for the JSON
Schemas.
Until the team accepts them, the source document of
[Source onboarding](source-onboarding.md#the-source-document) stays in
force.

## Three blocks

A definition has a header and three blocks, in the order of use:

```mermaid
flowchart LR
  p[("parameters<br/>from the request<br/>or the proof")]
  q("queries<br/>GraphQL,<br/>one or more sources")
  m("mappings<br/>JSONata")
  subgraph c["channels"]
    direction TB
    e("eudi<br/>attestation")
    a("asi<br/>check for a QTSP")
    o("oots<br/>evidence")
    d("dvtp<br/>data set")
  end
  p --> q -- "queries.result" --> m -- "mappings.result" --> c
--8<-- "mermaid/classes.mmd"
  class p store
  class q basis
  class m source
  class e,a,o eudi
  class d dvtp
  style c fill:#F4F5F7,stroke:#D1D5DB
```

*Figure 1: The blocks of a service definition. Each block uses the result
of the block before it.*
{: .caption }

Each block answers one question and leaves its result under a fixed
address:

| Block | Question | Address of the result |
|---|---|---|
| `queries` | Which data does GBO ask, from which source? | `queries.result.<query>` |
| `mappings` | What does the data become? | `mappings.result.<name>` |
| `channels` | Through which channel does it leave, and in which form? | `channels.<channel>.result.<name>` |

A later block refers to an earlier result with the full address. A reader
and a validator can then see where each value comes from.

### A simple example: income through DvTP

The smallest definition has one query and one channel. A mortgage lender
asks the income of a citizen, with consent. DvTP prescribes no format, so
this service needs no mapping. This is the definition,
`verzamelinkomen.services.json`:

```json
{
  "service_id": "bd:verzamelinkomen",
  "version": "1.0",
  "source_id": "belastingdienst",
  "parameters": {
    "bsn":  { "type": "BSN", "from": "proof", "required": true },
    "jaar": { "type": "integer", "required": true, "allowed": [2025] }
  },
  "queries": [{
    "name": "bri",
    "service_reference": "bri",
    "endpoint": "/graphql",
    "variables": { "bsn": "parameters.bsn", "jaar": "parameters.jaar" },
    "result_pointer": "/data/verzamelinkomenOverJaar",
    "exactly_one": true,
    "document": "verzamelinkomen.bri.graphql"
  }],
  "channels": {
    "dvtp": {
      "scope_id": "bd:inkomen:2025",
      "display": { "nl-NL": { "name": "Inkomen 2025" } },
      "values": {
        "belastingjaar": {
          "value": "queries.result.bri.belastingjaar",
          "label": { "nl-NL": "Belastingjaar" }
        },
        "inkomenBedrag": {
          "value": "queries.result.bri.inkomenBedrag.waarde",
          "label": { "nl-NL": "Verzamelinkomen" }
        }
      }
    }
  }
}
```

The definition refers to the query, `verzamelinkomen.bri.graphql`:

```graphql
query Verzamelinkomen($bsn: BSN!, $jaar: Int!) {
  verzamelinkomenOverJaar(bsn: $bsn, jaar: [$jaar]) {
    belastingjaar
    inkomenBedrag { waarde }
  }
}
```

The service provider gets the result of this query unchanged. `values` tells
the citizen which data that is.

### An example with a mapping: proof of birth through OOTS

OOTS prescribes its own names and codes, so this service uses all three
blocks. This is the definition, `proof-of-birth.services.json`:

```json
{
  "service_id": "brp:proof-of-birth",
  "version": "1.0",
  "source_id": "rvig",
  "parameters": {
    "bsn": { "type": "BSN", "from": "proof", "required": true }
  },
  "queries": [{
    "name": "brp",
    "service_reference": "brp",
    "endpoint": "/graphql",
    "variables": { "bsn": "parameters.bsn" },
    "result_pointer": "/data/ingeschrevenPersoon",
    "document": "proof-of-birth.brp.graphql",
    "authorization": "proof-of-birth.brp.authorization.json"
  }],
  "mappings": {
    "file": "proof-of-birth.mapping.jsonata",
    "result_schema": "proof-of-birth.schema.json",
    "code_lists": {
      "geslacht-human-sex": "code-lists/geslacht-human-sex.json",
      "landen": "code-lists/landen.json"
    }
  },
  "channels": {
    "oots": {
      "type_id": "https://sr.oots.tech.ec.europa.eu/evidencetypeclassifications/NL/<uuid>",
      "format": "application/xml",
      "handler": "evidence-of-birth",
      "issuing_authority": "rvig",
      "display": { "en-GB": { "name": "Proof of birth" } },
      "values": {
        "foaf:familyName": {
          "value": "mappings.result.geslachtsnaam",
          "label": { "en-GB": "Family name" }
        },
        "foaf:givenName": {
          "value": "mappings.result.voornamen",
          "label": { "en-GB": "Given names" }
        },
        "m8g:birthDate": {
          "value": "mappings.result.geboortedatum",
          "label": { "en-GB": "Date of birth" }
        },
        "m8g:sex": {
          "value": "mappings.result.geslacht",
          "label": { "en-GB": "Sex" }
        },
        "person:countryOfBirth": {
          "value": "mappings.result.geboorteland",
          "label": { "en-GB": "Country of birth" }
        },
        "person:placeOfBirth": {
          "value": "mappings.result.geboorteplaats",
          "label": { "en-GB": "Place of birth" }
        }
      }
    }
  }
}
```

The definition refers to the mapping, `proof-of-birth.mapping.jsonata`. The
mapping reads the result of the query and makes `mappings.result`:

```js
(
  $p := queries.result.brp;

  /* unknown parts of a date are zeros in the BRP: 1980-09-00 becomes 1980-09 */
  $date := $replace($p.geboortedatum, /(-00)+$/, "");

  /* OOTS uses UK and EL for GB and GR. A country outside the list keeps its code */
  $country := $lookup(code_lists.landen, $p.geboorteland);

  {
    "geslachtsnaam":  $join([$p.voorvoegsel, $p.geslachtsnaam], " "),
    "voornamen":      $p.voornamen,
    "geboortedatum":  $date,
    "geslacht":       "http://publications.europa.eu/resource/authority/human-sex/"
                      & $lookup(code_lists."geslacht-human-sex", $p.geslacht),
    "geboorteland":   $p.geboorteland ? {
                        "code": $country ? $country.oots : $p.geboorteland,
                        "name": $country.nl
                      },
    "geboorteplaats": $p.geboorteplaats
  }
)
```

### An example with a derived value: 18 or older {#example-age}

This service tells whether a citizen is 18 or older, without the date of
birth. The attribute `age_over_18` is mandatory in the European attestation,
and eIDAS requires that a QTSP can verify an age:

| What is mandatory | Where it comes from | Channel |
|---|---|---|
| Every Proof of Age attestation contains `age_over_18`. The only other attribute that it can contain is another age limit | [Proof of Age profile](https://github.com/eu-digital-identity-wallet/av-doc-technical-specification/blob/main/docs/annexes/annex-A/annex-A-av-profile.md#a42-attribute-set) of the European Commission, section A.4.2 | `eudi` |
| A QTSP must be able to verify the age of a citizen at the public source | [eIDAS](https://eur-lex.europa.eu/eli/reg/2014/910/oj), article 45e(1) and point 2 of the list of attributes in its annex | `asi` |

The profile is a technical specification. It binds a party that issues this
attestation, but it does not oblige a bronhouder to issue it. The eIDAS
article does bind the member states.

The BRP holds only a date of birth, so the mapping derives the value. This
is the definition, `leeftijd.services.json`:

```json
{
  "service_id": "brp:leeftijd",
  "version": "1.0",
  "source_id": "rvig",
  "parameters": {
    "bsn": { "type": "BSN", "from": "proof", "required": true }
  },
  "queries": [{
    "name": "brp",
    "service_reference": "brp",
    "endpoint": "/graphql",
    "variables": { "bsn": "parameters.bsn" },
    "result_pointer": "/data/ingeschrevenPersoon",
    "document": "leeftijd.brp.graphql",
    "authorization": "leeftijd.brp.authorization.json"
  }],
  "mappings": {
    "values": {
      "achttien_of_ouder": "($born := queries.result.brp.geboortedatum; $limit := $number($now('[Y0001]')) - 18 & $now('-[M01]-[D01]'); $born > $limit ? false : $born > '1' and $substring($replace($born, '-00', '-99') & '-99-99', 0, 10) <= $limit ? true)"
    },
    "result_schema": "leeftijd.schema.json"
  },
  "channels": {
    "eudi": {
      "type_id": "eu.europa.ec.av.1",
      "format": "mso_mdoc",
      "attestation_legal_category": "EAA",
      "display": { "nl-NL": { "name": "18 jaar of ouder" } },
      "offers": [{ "id": "leeftijd", "label": "18 jaar of ouder", "parameters": {} }],
      "values": {
        "age_over_18": {
          "value": "mappings.result.achttien_of_ouder",
          "label": { "nl-NL": "18 jaar of ouder" }
        }
      },
      "result_schema": "leeftijd.eudi.schema.json"
    },
    "asi": {
      "authentic_source": { "legal_name": "Basisregistratie Personen", "country": "NL" },
      "operations": ["verify"],
      "values": {
        "age_over_18": {
          "attribute": "https://gbo.example/attributes/age_over_18/1",
          "offered": "request.values.age_over_18",
          "value": "mappings.result.achttien_of_ouder",
          "label": { "nl-NL": "18 jaar of ouder" }
        }
      }
    }
  }
}
```

This is the same expression on separate lines, with comments:

```js
(
  $born  := queries.result.brp.geboortedatum;

  /* the date 18 years ago */
  $limit := $number($now('[Y0001]')) - 18 & $now('-[M01]-[D01]');

  /* an unknown month or day is 00 in the BRP, and 99 stands for the latest possible date */
  $born > $limit
    ? false
    : $born > '1' and $substring($replace($born, '-00', '-99') & '-99-99', 0, 10) <= $limit
      ? true

  /* in all other cases: no value, because the age is not certain */
)
```

The `result_schema` of the channel `eudi`, `leeftijd.eudi.schema.json`,
records what the profile makes mandatory:

```json
{
  "type": "object",
  "properties": { "age_over_18": { "type": "boolean" } },
  "required": ["age_over_18"],
  "additionalProperties": false
}
```

If the mapping gives no value, the wallet gets no attestation. A QTSP then
gets the answer `Unknown`.

### The complete format

The JSON Schemas define the complete format
([ADR-0050](../decisions/0050-service-definition-schema.md)). There is a
schema for the
[service definition](../assets/schemas/service-definition.schema.json), its
[published form](../assets/schemas/service-definition-published.schema.json),
the [code list](../assets/schemas/code-list.schema.json), and the optional
[authorization profile](../assets/schemas/authorization-profile.schema.json).

## Why one definition

The source document has a separate description per channel. This causes
three problems:

- OOTS has no source configuration, and DvTP does not use the source
  document ([F-74](../traceability/findings.md#f-74)).
- The `eudi` and `asi` capabilities describe the same data twice, each
  with its own mapping rules. As a result, what a source issues can differ
  from what it verifies.
- OOTS and the EUDI wallet prescribe formats that the mapping rules cannot
  fill. See [Mappings](#mappings).

## Header and parameters

The header holds `service_id`, `version`, `source_id`, a description, and
`parameters`. A parameter has a type, a flag `required`, and an origin:

| `from` | Origin of the value | Who sets it |
|---|---|---|
| absent | The request, or the offer that the citizen chose | The consumer. `allowed` lists the allowed values |
| `proof` | The proof in the request | The channel. The consumer cannot set it |
| `proof.<attribute>` | An eIDAS attribute in the proof, for example `proof.familyName` | The channel |

A service about a person starts from the BSN with `from: proof`. The
channel supplies the value: from the PID for EUDI, from the access token
for ASI, and as a placeholder for DvTP
([REQ-79](../requirements/pseudonymization.md#req-79)). In OOTS, the
citizen authenticates again before GBO asks the source.

If no BSN is available, a service can find the person itself. Its first
query then searches with eIDAS attributes and must return exactly one
person.

A type is a base type or a datatype of the GraphQL schema of the source,
such as `BSN` or `Kenteken`. The format has no list of its own.

## Queries

`queries` is an ordered list. Each query goes to one source, and the PDP of
that source decides on it:

| Field | Required | Meaning |
|---|---|---|
| `name` | yes | The name of the query in this service |
| `service_reference`, `endpoint` | yes | The FSC service and the path |
| `document` | yes | The GraphQL document, one read operation |
| `variables` | yes | One binding per variable: a parameter, or a value from an earlier query |
| `result_pointer` | yes | A JSON Pointer to the result in the response |
| `exactly_one` | no | The query must return one result, or the service fails |
| `optional` | no | The service continues if the source denies or has no data |
| `source_profile` | no | The GraphQL schema, if its name differs from `name` |
| `authorization` | no | The rule data of the source for this query |

The definition holds no access decision. GBO does not use `authorization`.
The field lets a source check that its policy and its query name the same
fields. The rules of the source decide
([ADR-0009](../decisions/0009-closed-world-rules.md)).

### Several sources

Queries can run side by side, or a query can use a value from an earlier
result. There are six reasons to join sources in one message:

- **No register has the whole answer.** The right to a benefit depends on
  income, on allowances, on other benefits, and on student finance.
- **All parts must have the same date.** Schemes depend on each other. If
  the parts come at different moments, the outcome is wrong.
- **One register holds the key to another.** The BRP gives the identifier
  of an address. The query on the address register (BAG) needs it.
- **The receiver asks one message.** An OOTS request names one type of
  evidence. The requester cannot assemble it from parts.
- **Less data leaves.** The mapping can deliver only the outcome, such as a
  total per month. With separate messages, the receiver gets the data of
  each source.
- **The citizen acts once.** One attestation replaces an attestation per
  source.

These services are examples:

| Service | Sources | Why one message |
|---|---|---|
| Financial passport: which benefits can a citizen get? | Tax administration, allowances, UWV, DUO | Schemes depend on each other, so all data must have the same date |
| Mortgage application | Tax administration, UWV, DUO, land register | The lender decides on one complete file |
| Building passport | Buildings, land register, valuation, energy label | A sale or a subsidy needs them together |
| Proof of residence for OOTS | BRP, optionally the BAG | The BRP holds the person. The BAG holds the official town and its municipality |

A definition that joins sources satisfies four conditions:

- One organization publishes the definition and is responsible for it.
- Each source decides on its own query, and each request has its own
  trace.
- The adapter joins only what the definition states.
- A definition with the channel `asi` uses one source, because a response
  names exactly one authentic source
  ([REQ-94](../requirements/asi.md#req-94)).

A missing answer is different from an empty one. An empty list stays an
empty list in `queries.result`. If the source denies an `optional` query,
no result exists. The mapping can then refuse, so a message does not hide
that a source is missing.

## Mappings

A source holds data in the form of its own task. OOTS and the EUDI wallet
prescribe the form of the message, and a source cannot change that form.

The clearest case is the [Proof of Age](#example-age). It requires
`age_over_18`, and the BRP holds only a date of birth. By copying alone, a
source cannot issue this attestation.

Other prescribed formats need a conversion too. For OOTS evidence:

| Evidence | The source has | OOTS prescribes | Conversion |
|---|---|---|---|
| Birth | Sex `Man` | `MALE`, from the EU code list human-sex | Translate a code |
| Birth | Country `GB` or `GR` | `UK` or `EL` | Translate a code |
| Birth | Prefix `de` and name `Boer` | Family name `de Boer` | Join |
| Birth | `1980-09-00`, because the day is unknown | `1980-09` | Reformat |
| Residence | Number `40`, letter `B`, addition `2` | `40B-2` | Join |
| Residence | Municipality code `0599` | Province `Zuid-Holland` | Look up |
| Residence | No country | `NL` | Add a constant |
| Nationality | Every nationality, with start and end dates | Only the current ones, by name | Select, look up |
| Roadworthiness | A vehicle, possibly without an inspection date | A proof with an end date | Refuse if the date is missing |

For EUDI attestations:

| Attestation | The source has | The format prescribes | Conversion |
|---|---|---|---|
| Proof of Age | Date of birth | `age_over_18` | Derive |
| [PID](https://github.com/eu-digital-identity-wallet/eudi-doc-attestation-rulebooks-catalog/blob/main/rulebooks/pid/pid-rulebook.md) | Sex `Man` | `1` | Translate a code |
| PID | Street, number, and postal code `2312JD` apart | `address`, with `2312 JD` | Join, reformat |
| [Certificate of Residence](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/tree/main/rulebooks/rb-residence) | Date of birth, possibly with an unknown day | A complete date | Refuse if the day is unknown |
| [EU Company Certificate](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/tree/main/rulebooks/rb-eucc) | Trade register number | EUID: country, register, and number in one value | Join, add a constant |
| EU Company Certificate | Dutch activity code (SBI) | European activity code (NACE) | Translate a code |
| [Student ID](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/tree/main/rulebooks/rb-student) | Enrollment with start and end dates | `student` | Select |
| Income statement | Amounts with decimals | Whole euros | Round |

GBO does not issue the PID, but other attestations reuse its claims.

The formats contradict each other. The same sex is `MALE` in OOTS and `1`
in the PID, and the same country is `UK` in OOTS and `GB` in the PID. The
conversion therefore belongs to the service and not to the source data.
[ADR-0049](../decisions/0049-jsonata-mapping.md#where-gbo-must-run-a-mapping)
shows where GBO must run it.

The language of a mapping is JSONata 2.0 in every channel
([ADR-0049](../decisions/0049-jsonata-mapping.md)). It
[replaces gbo-simple-v1](../decisions/0049-jsonata-mapping.md#end-of-gbo-simple-v1)
completely. A mapping has one of three forms, and GBO runs all three as one
expression:

| Form | Use |
|---|---|
| `values` | One expression per value, for a flat message |
| `expression` | One expression for the whole message, as text |
| `file` | One expression for the whole message, in a separate file |

The [examples](#three-blocks) show the forms `values` and `file`.

A mapping can refuse with `$error` or `$assert` and a reason, for example
if a permit is not active. GBO then delivers nothing.

A mapping is optional. Without one, the message is the result of the only
query. Code lists are separate files with a name, a version, and a source.
`result_schema` is an optional JSON Schema of the outcome. If the outcome
does not fit that schema, GBO delivers nothing.

### Nested claims

The source document allows only single values. European formats prescribe
objects and lists, so a mapping can return them:

| Attestation | Claim | Form |
|---|---|---|
| [PID](https://github.com/eu-digital-identity-wallet/eudi-doc-attestation-rulebooks-catalog/blob/main/rulebooks/pid/pid-rulebook.md) | `address` | Object: street, postal code, town, region, country |
| PID | `place_of_birth` | Object: country, region, town |
| PID | `nationalities` | List of country codes |
| Certificate of Residence | `resident_address` | Object, in which the citizen can disclose each part separately |
| EU Company Certificate | `registered_address`, `legal_person_activity` | Object |
| EU Company Certificate | `legal_representative` | List of persons, each an object |
| Student ID | `eduPersonAffiliation` | List of texts |

The channel sets selective disclosure (`sd`) for each part, as
[REQ-78](../requirements/eudi-issuance.md#req-78) asks. `parts` describes
the parts of an object, and `items` describes every element of a list. This
example shows two parts of an address:

```json
"values": {
  "nationalities": {
    "value": "mappings.result.nationalities",
    "label": { "nl-NL": "Nationaliteit" },
    "items": { "sd": "always" }
  },
  "resident_address": {
    "value": "mappings.result.resident_address",
    "label": { "nl-NL": "Woonadres" },
    "parts": {
      "resident_street": { "label": { "nl-NL": "Straat" }, "sd": "always" },
      "resident_city": { "label": { "nl-NL": "Woonplaats" }, "sd": "always" }
    }
  }
}
```

The citizen can then show the town without the street. With `never`, a part
is visible if the claim around it is visible. This prevents a list of
benefits with one benefit left out.

Each part becomes one claim path in the Type Metadata, such as
`["resident_address", "resident_city"]`. An mdoc discloses a claim as a
whole, so `parts` and `items` apply only to `dc+sd-jwt`.

## Channels

Each channel has the same structure. `values` names what leaves, and where
each value comes from:

| | `eudi` | `asi` | `oots` | `dvtp` |
|---|---|---|---|---|
| Message | Attestation | Answer to a QTSP | Evidence | Data set |
| Identified by | `type_id` | `attribute` per value | `type_id` | `scope_id` |
| Also required | `format`, `attestation_legal_category`, `display`, `offers` | `authentic_source`, `operations` | `format`, `handler`, `issuing_authority`, `display` | `display` |
| Final form made by | Issuance facility | ASIP | `handler` in the OOTS adapter | The source: its answer is the message |

A channel names a value, labels it, and sets its selective disclosure
(`sd`). A channel converts nothing.

If a channel prescribes its own form, it can have its own `mappings` block.
That block replaces the central one. The proof of residence is an example:
OOTS accepts `1985-03` as a date of birth, and the attestation in the
wallet needs the complete date.

Each channel has a rule of its own:

- `eudi`: `offers` lists the variants that the citizen can choose, such as
  the income statement of 2024. An offer sets the parameters of that
  variant.
- `oots`: the definition ends at the content of the evidence. `handler`
  names the part of the OOTS adapter that writes the XML.
- `asi`: `offered` names the value that the QTSP offers. The queries and the
  mapping do not see it, so the claim of the QTSP cannot change the answer.
  Each attribute that a QTSP can request separately is a service of its
  own. GBO then never asks a field that the QTSP did not request.
- `dvtp`: without a mapping, `values` names every field of the query, so
  the citizen sees everything that is shared. A query that selects a BSN is
  refused ([P-04](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/)).

## Validation at onboarding

The three blocks stand in one definition, so the reconciler can check that
they fit ([REQ-128](../requirements/sources-identity.md#req-128)). It
refuses a definition in these cases:

- A query is not valid against the GraphQL schema of the source.
- A variable has no value, or a value of another type.
- A channel names a value that the mapping does not deliver.
- An offer has a parameter outside the allowed values.
- The outcome names do not match `result_schema`.
- `parts` does not name exactly the parts of the object in `result_schema`.
- A `dvtp` definition selects a BSN, or an `asi` definition uses more than
  one source.

A definition without `result_schema` gets a warning. The same applies to an
object without `parts` and a list without `items`.

## Place in the source document

The source document keeps its envelope and its place at `/.well-known/gbo`.
Schema version 2.0 replaces `capabilities` with a list `services` of
service definitions. Validation, promotion, releases, and freshness do not
change ([REQ-65](../requirements/sources-identity.md#req-65),
[REQ-66](../requirements/sources-identity.md#req-66)).

The author of a definition keeps queries, mappings, schemas, and code lists
in separate files. The source publishes one document, in which each
reference is replaced by the content of the file. The
[published form](../assets/schemas/service-definition-published.schema.json)
has its own schema.

## Compared with the Globaal Ontwerp and the PSA

The proposal follows the main line: the bronhouder configures, and the
central facilities read and run that configuration. It has four points of
difference:

| Topic | GO and PSA | Proposal |
|---|---|---|
| Several sources | Only an explicit function with a valid legal basis joins results ([F7](https://ictu.github.io/GBO-PSA/main/generieke-functies/#f7-orkestratie-integratie)) | The published definition is that function. The legal basis is open |
| Validation | Messages are validated against the schema before delivery ([F5](https://ictu.github.io/GBO-PSA/main/generieke-functies/#f5-gegevenskwaliteit-validatie)) | `result_schema` is optional |
| Unstructured evidence | Without a mapping, OOTS passes the source data on unstructured ([S08](https://ictu.github.io/GBO-GO/main/#f3-gegevensvoorziening)) | `oots` always names a `handler`. An existing document cannot pass |
| Service catalog (dienstencatalogus) | Described with DCAT-AP-NL ([F4](https://ictu.github.io/GBO-GO/main/#f4-semantiek-eenheid-van-taal)) | No reference to DCAT-AP-NL ([F-57](../traceability/findings.md#f-57)) |

## Open points

These points are open:

- Whether OOTS-V passes the BSN to GBO after the citizen authenticates
  ([Q-79](../traceability/open-questions.md#q-79)).
- The regime and the evidence for an OOTS request
  ([F-70](../traceability/findings.md#f-70)).
- Which organization publishes a definition with several sources, and who
  issues its attestation. The certificate set belongs to one source
  ([REQ-58](../requirements/eudi-issuance.md#req-58)).
- Whether an attestation needs a `result_schema`. Without one, GBO cannot
  see that a mandatory claim is missing
  ([REQ-116](../requirements/eudi-issuance.md#req-116)).
- Which party can issue a Proof of Age.
- The validity per attestation type. The format has no field for it
  ([REQ-77](../requirements/eudi-issuance.md#req-77)).
- Who maintains the OOTS handlers.

## Traceability

- Requirements: [REQ-58](../requirements/eudi-issuance.md#req-58),
  [REQ-64](../requirements/sources-identity.md#req-64),
  [REQ-65](../requirements/sources-identity.md#req-65),
  [REQ-66](../requirements/sources-identity.md#req-66),
  [REQ-77](../requirements/eudi-issuance.md#req-77),
  [REQ-78](../requirements/eudi-issuance.md#req-78),
  [REQ-79](../requirements/pseudonymization.md#req-79),
  [REQ-94](../requirements/asi.md#req-94),
  [REQ-116](../requirements/eudi-issuance.md#req-116),
  [REQ-128](../requirements/sources-identity.md#req-128),
  [REQ-129](../requirements/sources-identity.md#req-129)
- Findings: [F-57](../traceability/findings.md#f-57) (open),
  [F-70](../traceability/findings.md#f-70) (open),
  [F-74](../traceability/findings.md#f-74) (open)
- Open questions: [Q-79](../traceability/open-questions.md#q-79) (open)
