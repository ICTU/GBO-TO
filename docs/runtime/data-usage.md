# Data usage: a source registers a delivery, and the citizen sees the uses

A source that delivers data under a consent registers the delivery at the
data usage index. It also records the delivery in its own LDV logbook. When
the citizen opens a consent in the consent portal (toestemmingsportaal),
the consent register (toestemmingsregister) looks up the registrations of
that consent. Then it reads each delivery back from the logbook of the
source.

The first two scenarios follow
[ADR-0046](../decisions/0046-data-usage-index.md). The last two scenarios
are options without a decision. They show what a general overview per
citizen needs, and where BSNk PP stops it.

For the decision, see [ADR-0046](../decisions/0046-data-usage-index.md).
For the logbooks, see [ADR-0026](../decisions/0026-ldv-integration.md) and
[Logging](../concepts/logging.md). For the pseudonyms, see
[Pseudonymization](../concepts/pseudonymization.md).

## The reference component

GBO offers the source a reference component for deliveries under a legal
basis. A source can use the component, and it can also build the same
behavior itself ([AV-17](../requirements/admission.md#av-17)). The
component takes the work off the source, so that each delivery reaches the
index and the citizen sees it. The citizen sees the uses in the consent
portal (toestemmingsportaal). In production, the portal runs inside
MijnOverheid ([Q-59](../traceability/open-questions.md#q-59)).

The component has four parts:

- The source gateway. It already has the decryption component read the
  subject after the allow decision
  ([ADR-0033](../decisions/0033-gateway-decrypts-after-allow.md)). In this
  component, it also registers each delivery and writes the delivery
  record.
- A delivery logbook, with the LDV write interface and the LDV read
  extension. The source does not have to connect its own logbook to the
  gateway.
- A reference rule for the PDP of the source. Only the consent register
  can read the delivery logbook, with exactly one trace ID.
- A definition of the processing activity for a delivery, for the register
  of processing activities of the source.

The source keeps four tasks:

- It runs and owns the component as its own controller (P-10).
- It makes two FSC contracts: one to register at the index, and one for
  the consent register to read the delivery logbook.
- It adds the processing activity to its own register.
- It sets the retention period ([Q-08](../traceability/open-questions.md#q-08)).

The component has one limit. The citizen sees only the deliveries that
pass through the source gateway, with the records of the delivery logbook.
The other processings of the source stay in its own logbook, and the index
does not point to them. An overview of all processings per citizen needs a
person key. For the options, see scenarios 3 and 4.

The delivery logbook is an exception to the rule that GBO ships only the
LDV client ([ADR-0046](../decisions/0046-data-usage-index.md), part 6,
[Logging](../concepts/logging.md#processing-records-ldv)).

## Scenario 1: the source registers and records a delivery

The query part is the same as [DvTP query](dvtp-query.md). The diagram
shows that part in short form.

```mermaid
sequenceDiagram
    autonumber
    box rgb(241,239,232) Consumer
      participant DV as Consumer backend
    end
    box rgb(220,252,231) GBO Basis
      participant BDI as Source Inway (PEP)
      participant PDP as PDP of the source
    end
    box rgb(220,252,231) GBO Basis at the source
      participant SC as Source gateway
      participant DEC as Decryption component
      participant BDO as Source Outway
    end
    box rgb(221,235,247) Source
      participant SRC as Source API
    end
    box rgb(254,220,216) DvTP
      participant IDX as Data usage index
    end
    box rgb(237,233,254) Records
      participant LB as Delivery logbook<br/>(reference component)
    end

    DV->>BDI: GraphQL query, consent proof, traceparent T (over FSC)
    BDI->>PDP: AuthZEN evaluation, with the status lookup at the register
    PDP-->>BDI: Allow with the granted fields
    BDI->>SC: Query and consent proof
    SC->>DEC: VI for its own OIN
    DEC-->>SC: BSN
    SC->>SRC: Query with the BSN
    SRC-->>SC: Data
    SC->>SC: Local pseudonym of the subject (HMAC, key of the source)
    SC->>BDO: Register the delivery
    BDO->>IDX: Logbook ID, trace ID T, type of legal basis,<br/>consent ID (FSC)
    IDX->>IDX: Calling peer equals the peer in the logbook ID
    IDX-->>SC: Accepted
    SC->>LB: LDV delivery record, trace T,<br/>subject = local pseudonym (synchronous)
    LB-->>SC: Acknowledged
    SC-->>BDI: Data
    BDI-->>DV: Data
    Note over SC: If step 10 or step 14 fails,<br/>the source gateway withholds the data (Q-86)
```

### Data per hop

The registration and the record carry the following data:

| # | From → to | Endpoint | Data and notes |
|---|---|---|---|
| 1 to 8 | Consumer → source | As [DvTP query](dvtp-query.md) | The consumer holds no identifier of the citizen. The **BSN** exists only inside the source boundary |
| 9 | Source gateway (internal) | — | The pseudonym is the one of the forward record. The logbook of each controller has its own pseudonym space ([ADR-0026](../decisions/0026-ldv-integration.md)) |
| 10 to 11 | Source gateway → index | Registration over FSC | A logbook ID (peer ID and logbook name), the trace ID, the type of legal basis, and the consent ID. No data subject and nothing that the source delivered |
| 12 | Index (internal) | — | The index refuses a registration under a logbook ID of another peer. It does not check the consent |
| 14 | Source gateway → logbook | LDV write | A core record under trace `T`. The record names the subject in the pseudonym space of the source. It holds no consent ID ([Q-72](../traceability/open-questions.md#q-72)) |

The source gateway registers first and records second. As a result, a record
exists only for a delivery that the index accepted. The write has no
outbox. This deviates from part 4 of
[ADR-0026](../decisions/0026-ldv-integration.md)
([Q-86](../traceability/open-questions.md#q-86)).

## Scenario 2: the citizen sees the uses of a consent

The login and the ownership check are the same as
[DvTP citizen access](dvtp-citizen-access.md).

```mermaid
sequenceDiagram
    autonumber
    box rgb(221,235,247) Citizen
      actor B as Citizen browser
    end
    box rgb(254,220,216) Consent facility
      participant PF as Portal UI<br/>(inside MijnOverheid)
      participant PB as Consent portal backend
      participant CR as Consent register
      participant IDX as Data usage index
    end
    box rgb(220,252,231) GBO Basis
      participant CRO as Register Outway
      participant BDI as Source Inway (PEP)
      participant PDP as PDP of the source
    end
    box rgb(237,233,254) Records
      participant LB as Delivery logbook of the source
      participant LT as Logbook of the consent register
    end

    B->>PF: Open consent {id}
    PF->>PB: Uses of consent {id} (portal token)
    PB->>PB: Ownership check through subject_ref
    PB->>CR: Uses of consent {id}
    CR->>CRO: Look up the registrations of consent {id}
    CRO->>IDX: Lookup over FSC
    IDX-->>CR: Registrations: logbook ID and trace ID
    loop Each registration
        CR->>CRO: POST /data-processing-operations, traceId T
        CRO->>BDI: LDV read extension over FSC
        BDI->>PDP: AuthZEN evaluation
        PDP->>PDP: Rule: caller is the consent register,<br/>exactly one traceId
        PDP-->>BDI: Allow
        BDI->>LB: Read by traceId
        LB-->>CR: Records without subject and resource
    end
    CR->>CR: A registration with a record is a use.<br/>Time of use is start_time.
    CR->>LT: LDV record of its own read activity
    CR-->>PB: Uses, newest first, and notices
    PB-->>PF: Uses and notices
    PF-->>B: List of uses, or a notice that the list is incomplete
```

The rule in step 11 checks the peer of the register and a single trace
ID. It does not check that the trace belongs to the consent that the
citizen opened ([Q-97](../traceability/open-questions.md#q-97)).

### Error paths

The register tells the citizen when it cannot give the full list:

| Trigger | What the citizen sees |
|---|---|
| The index cannot be reached | A notice, and no empty list |
| The logbook of one source cannot be read | The uses at the other sources, and a notice for that source |
| The logbook answer is incomplete, because the read extension has no paging ([F-103](../traceability/findings.md#f-103)) | The uses that came back, and a notice for that source |
| A registration has no record in the logbook | Nothing for that registration |

## What stays generic

The index and the read path have no dependency on consent. The design keeps
six properties generic:

- The index holds pointers only: a logbook ID, a trace ID, a type of legal
  basis, and a reference. It holds nothing that the source delivered.
- The type of legal basis is open. ADR-0046 covers only consent. An EUDI
  issuance or an OOTS request can register under its own
  type.
- Each source carries the obligation
  ([AV-17](../requirements/admission.md#av-17)). GBO offers the reference
  component, and a source can build the same behavior itself.
- The record is a core LDV record, and the read is the LDV read
  extension. The link to the legal basis is in the index, outside the
  record ([Q-72](../traceability/open-questions.md#q-72)).
- The PDP of the source decides who reads its logbook. No central party
  issues read rights.
- A person key is an extra field in the registration. It does not need a
  different index ([Q-88](../traceability/open-questions.md#q-88)).

The index differs from the TraceIndex of the TransparantieApp in these
aspects:

| Aspect | Data usage index (ADR-0046) | TraceIndex (TransparantieApp) |
|---|---|---|
| Lookup key | Type of legal basis and its reference, for example the consent ID | Person pseudonym, one per logbook: `H(logbook ID ‖ Z)` |
| Who registers | The source, after a delivery under a legal basis | Every controller, after a processing |
| Who looks up | The consent register only | The app of the citizen |
| Read right at the logbook | A rule in the PDP of the source, over FSC | A short-lived JWT that the index issues per trace |
| Person key | None | OPRF through a key service |
| Standard | None. GBO design | None. Recommendation 3 of the report |

## Scenario 3: a general overview with a dedicated key service (design-level)

This scenario is an option without a decision. It applies the OPRF model of the
TransparantieApp to the GBO roles. The source becomes the controller that
registers. The consent portal becomes the app of the citizen. A key service
holds the OPRF secret `k`.

The diagram uses these symbols:

| Symbol | Meaning | Who knows it |
|---|---|---|
| `P` | The BSN, mapped to a point on an elliptic curve: `Hash(BSN)` | The party that holds the BSN |
| `r` | A random blinding factor, new for each request | The party that blinds, and then the index |
| `P'` | The blinded point `r·P`. It reveals nothing about the BSN | The key service |
| `k` | The secret of the key service | The key service only |
| `Z` | The stable person pseudonym `k·P`. It is the same for every source and every lookup | The index only |
| `H(L ‖ Z)` | The pseudonym of the person for logbook `L`, which the index stores | The index only |

```mermaid
sequenceDiagram
    autonumber
    box rgb(221,235,247) Citizen
      actor B as Citizen app
    end
    box rgb(254,220,216) Overview service
      participant PB as Portal backend
    end
    box rgb(241,239,232) Shared facility
      participant PRS as Key service (OPRF)
      participant IDX as Data usage index
    end
    box rgb(220,252,231) Source
      participant SC as Source gateway
    end
    box rgb(237,233,254) Records
      participant LB as Logbook of the source
    end

    rect rgb(248,248,248)
    Note over SC,LB: Registration, at each processing
    SC->>LB: LDV record, trace T
    SC->>SC: P = Hash(BSN), P' = r·P
    SC->>PRS: P', destination = index
    PRS-->>SC: JWE(k·P'), readable for the index only
    SC->>IDX: logbook_id, T, legal basis, JWE, r
    IDX->>IDX: Z = k·P, store H(logbook_id ‖ Z)
    end

    rect rgb(248,248,248)
    Note over B,LB: Lookup, when the citizen logs in
    B->>PB: Log in (DigiD), BSN in the session
    PB->>PB: P' = r·Hash(BSN)
    PB->>PRS: P', destination = index
    PRS-->>PB: JWE(k·P')
    PB-->>B: JWE and r
    B->>IDX: Lookup with JWE and r
    IDX->>IDX: Z, then H(L ‖ Z) for each logbook L that it knows
    IDX-->>B: Hits: logbook, trace, time, access token per trace
    B->>LB: Read trace T with the token
    LB-->>B: Records of trace T
    end
```

The model works without BSNk and without a login at registration. It has
these consequences:

- The key service never sees a BSN. The source and the portal never hold
  the pseudonym `Z`, so they cannot compare citizens with each other.
- At each lookup, the index computes the pseudonym for every logbook that
  it knows. The index is then the one point that can link all
  registrations of one person ([Q-88](../traceability/open-questions.md#q-88)).
- The index issues the read right. This differs from step 11 of
  scenario 2, where the PDP of the source decides.
- How a citizen app reaches a logbook that publishes its read API only
  over FSC is open.

## Scenario 4: a general overview with BSNk PP (design-level)

This scenario is an option without a decision. The index is a relying party of BSNk with
its own OIN and keys. The lookup fits BSNk. The registration does not fit
BSNk.

At the login, MijnOverheid already gets a value for a second fixed
recipient: the Inzageregister
([route B](../requirements/pseudonymization.md#route-b)). In this
scenario, the index is one more fixed recipient at the same login.

```mermaid
sequenceDiagram
    autonumber
    box rgb(221,235,247) Citizen
      actor C as Citizen
      participant MO as MijnOverheid
    end
    box rgb(241,239,232) BSNk and authentication
      participant AD as Authentication Service (DigiD)
      participant BSNK as BSNk PP
    end
    box rgb(241,239,232) Shared facility
      participant IDX as Data usage index (its own OIN)
    end
    box rgb(220,252,231) Source
      participant SC as Source gateway
    end

    rect rgb(248,248,248)
    Note over C,IDX: Lookup: fits BSNk
    C->>MO: Log in
    MO->>AD: Authenticate
    AD->>BSNK: Transform for MijnOverheid, the Inzageregister,<br/>and the index (at most 4 parties)
    BSNK-->>AD: A VP per party
    AD-->>MO: VPs, among them the VP for the index
    MO->>IDX: Lookup with the VP
    IDX->>IDX: Decrypt to the own pseudonym PS,<br/>then H(L ‖ PS) per logbook
    IDX-->>MO: Hits
    MO-->>C: Overview of the uses
    end

    rect rgb(255,240,240)
    Note over SC,IDX: Registration: no BSNk route
    SC->>SC: Holds the BSN, after the decryption
    SC--xBSNK: Ask a VP or DEP for the OIN of the index
    Note over SC,BSNK: Refused: the source is no BSNk participant (BSNK-01).<br/>No logged-in citizen (BSNK-04).
    end

    rect rgb(240,248,255)
    Note over SC,IDX: Variant for consent only
    Note over BSNK: At consent, the portal also transforms<br/>for the index, while the citizen is logged in
    SC->>IDX: Registration with the VP for the index,<br/>taken from the consent proof
    IDX->>IDX: Decrypt to PS, store H(logbook_id ‖ PS)
    end
```

The variant for consent puts a VP for the index in the consent proof,
next to the values for the sources. The source passes the value on and
cannot read it. This variant has these limits:

- It covers only deliveries under a consent. A Gov-to-Gov request, an OOTS
  request, and an EUDI issuance have no BSNk transformation that includes
  the index.
- The index takes one of the four places per transformation request
  ([BSNK-05](../requirements/pseudonymization.md#bsnk-05)).
- The proof freezes at consent. A new key version of the index needs a new
  transformation.
- Whether the consent facility is a recognized party is open
  ([Q-26](../traceability/open-questions.md#q-26)).

## What BSNk PP lacks for a person key at the index

The registration needs a pseudonym for the index when the source
processes the data. The BSNk specification ("BSNk PP technische
specificaties", v11.2) sets these limits:

| Need | What BSNk offers | Effect |
|---|---|---|
| The controller that processes asks for the key | Activation and transformation only by a Means Issuer, an Authentication Service, an Authorization Service, or the eIDAS message service ([BSNK-01](../requirements/pseudonymization.md#bsnk-01)) | A source cannot ask BSNk |
| A key without a logged-in citizen | Transformation only after authentication of the user ([BSNK-04](../requirements/pseudonymization.md#bsnk-04)). A DEP also needs authentication first (§7.4.1.3.1.1) | No key for a processing that the citizen did not start |
| A key from the BSN alone | Activation and DEP check the BSN with name and date of birth at the BRP ([BSNK-02](../requirements/pseudonymization.md#bsnk-02), AUC8) | A source needs check data that it does not always hold |
| A key at every processing | A DEP is for "specific, agreed upon, use cases", and the key material is not automated (AUC8, §7.4.1.3.1.1). The only listed use case is separate administrations of a Means Issuer, an Authentication Service, or an Authorization Service | The DEP does not fit a registration per processing |
| A pseudonym per logbook | One pseudonym per OIN (p. 135) | No gap: the index derives the pseudonym per logbook itself |
| Clients that cannot compare pseudonyms | A VP is random per request, and only the recipient decrypts it | No gap: the same property as the JWE in scenario 3 |
| A clear inspection duty | Each activation goes into the Inzageregister, and the party that activated keeps it up to date ([BSNK-10](../requirements/pseudonymization.md#bsnk-10)) | Open: who carries the duty for activations that the index needs |
| A private consumer as participant | The specification is written for a public task (p. 26) | A private consumer cannot take part |

## Comparison of the person-key routes

The three known routes for a person key differ as follows
([Q-88](../traceability/open-questions.md#q-88)):

| Property | Dedicated key service (scenario 3) | BSNk PP (scenario 4) | No person key |
|---|---|---|---|
| Key at registration without login | yes | no, consent variant only | not applicable |
| Key at lookup | yes | yes, through the login | not applicable |
| New central facility | key service and index | index only | none |
| Central key holder | the key service holds `k`. Only the key service and the index together link a BSN to registrations | the key management of BSNk holds the master keys. The transformation is blind | none |
| Point that links all registrations of one person | the index | the index | none |
| Overview for the citizen | all legal bases | consent only | per consent (ADR-0046) |
| Status | possible with the VWS proof of concept | needs a new use case at BSNk | decided (ADR-0046) |

## Traceability

- Requirements: [AV-17](../requirements/admission.md#av-17), [BSNK-01](../requirements/pseudonymization.md#bsnk-01), [BSNK-02](../requirements/pseudonymization.md#bsnk-02), [BSNK-04](../requirements/pseudonymization.md#bsnk-04), [BSNK-05](../requirements/pseudonymization.md#bsnk-05), [BSNK-10](../requirements/pseudonymization.md#bsnk-10), [REQ-40](../requirements/consent.md#req-40), [REQ-72](../requirements/logging-audit.md#req-72)
- Findings: [F-103](../traceability/findings.md#f-103) (open)
- Open questions: [Q-26](../traceability/open-questions.md#q-26) (open), [Q-72](../traceability/open-questions.md#q-72) (open), [Q-86](../traceability/open-questions.md#q-86) (open), [Q-88](../traceability/open-questions.md#q-88) (open), [Q-97](../traceability/open-questions.md#q-97) (open)
- Decisions: [ADR-0026](../decisions/0026-ldv-integration.md), [ADR-0046](../decisions/0046-data-usage-index.md)
