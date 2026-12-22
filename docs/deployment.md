# Deployment view

This chapter shows which party runs which unit, which network zones act as
a security control, and how the parties meet in FSC. It also lists the
certificate roles, the stores per component, and the availability
requirements. The design does not fix a platform or an environment.

## Deployment units and network zones

### Who runs what

Each party runs its own units. GBO runs the consent, issuance and ASI
facilities. The bronhouder runs its own authorization
([ADR-0004](decisions/0004-federated-authorization.md)):

| Party | Units |
|---|---|
| Bronhouder | FSC peer with Manager, Inway (PEP) and Outway. PDP (OpenFTV) with its policy set and its ADL store. Source gateway, decryption component, GraphQL source API, and source metadata endpoint. LDV logbook. |
| GBO consent facility (toestemmingsvoorziening) | Consent register with its own FSC peer. Consent portal backend. Whether it runs inside MijnOverheid or at the consent facility is open ([Q-61](traceability/open-questions.md#q-61)). Whether register and backend are one system is open ([Q-49](traceability/open-questions.md#q-49)). LDV logbook. |
| GBO issuance facility | EUDI adapter, issuance server, source reconciler, and source registry, with its own FSC peer. Certificate set per source. LDV logbook. |
| GBO, for the ASI provider | ASIP, ASI authorization server, and wallet verifier, with its own FSC peer. LDV logbook. |
| Management organization | Admission register. GBO builds it. Who builds the registration process on top of it is open ([Q-74](traceability/open-questions.md#q-74)). |
| MijnOverheid | Consent portal frontend and the DigiD login ([Q-50](traceability/open-questions.md#q-50)). |
| Consumer or integrator | FSC peer with Manager and Outway. Consumer application. LDV logbook. |
| External | BSNk, the register of relying parties, the Discover Interface, the FSC directory, and the QTSP. |

### Network zones

Network placement is a security control in this design. A deployment
enforces each zone with a network policy or an equivalent control
([F-79](traceability/findings.md#f-79)):

| Zone | Only reachable for | Reason |
|---|---|---|
| Source gateway | The Inway of the source ([REQ-81](requirements/pseudonymization.md#req-81)) | The gateway acts on the consent token after the PDP allows the request. It does not verify the token again ([ADR-0033](decisions/0033-gateway-decrypts-after-allow.md), [R25](risks.md#r25)). |
| Source API and decryption component | The source gateway, and the metadata path of the source | A path around the gateway skips the PDP. |
| Admission register | The consent facility | Admission data stays away from other components. A source gets only its client list ([ADR-0051](decisions/0051-client-proof-per-source-status-list.md)). |
| Portal API of the consent register | The portal backend ([REQ-39](requirements/consent.md#req-39)) | Whether the register must also authenticate the caller is open ([Q-58](traceability/open-questions.md#q-58)). |
| Status listener of the consent register | The Inway of the register | The listener gives only the status list, and only to the FSC peer that the Inway forwards ([REQ-76](requirements/consent.md#req-76), [R32](risks.md#r32)). |

The data path runs through these peers and zones:

```mermaid
graph LR
    subgraph CONSUMERS["Consumer peers"]
        COUT[Consumer Outway]
        INTOUT[Integrator Outway]
        EDIOUT[Issuance facility Outway]
        ASIPOUT[ASIP Outway]
    end
    subgraph BH["Bronhouder"]
        IN["Inway (PEP)"]
        PDP[PDP]
        ADLS[("ADL")]
        BHOUT[Outway]
        subgraph GATEWAYS["Source-gateway zone"]
            SIDE[Source gateway]
        end
        subgraph SOURCES["Source zone"]
            GQL[GraphQL source API]
            DEC[Decryption component]
            LOGS[("LDV logbook")]
        end
    end
    subgraph GBO["GBO consent facility"]
        CRIN[Register Inway]
        CR[Consent register]
    end
    ADM[("Admission register")]

    COUT -->|mTLS| IN
    INTOUT -->|mTLS, delegated| IN
    EDIOUT -->|mTLS| IN
    ASIPOUT -->|mTLS| IN
    IN -->|AuthZEN| PDP
    PDP --> ADLS
    CR -.->|admissions, mandates| ADM
    PDP --> BHOUT -->|mTLS: fetch the lists| CRIN --> CR
    IN --> SIDE --> GQL
    SIDE --> DEC
    SIDE -.-> LOGS

--8<-- "mermaid/classes.mmd"
    class COUT,INTOUT ext
    class EDIOUT,ASIPOUT eudi
    class IN,PDP,BHOUT,SIDE,DEC,CRIN basis
    class GQL source
    class LOGS,ADLS,ADM store
    class CR dvtp
    style CONSUMERS fill:#F4F5F7,stroke:#D1D5DB
    style BH fill:#FFFFFF,stroke:#D1D5DB
    style GATEWAYS fill:#F4F5F7,stroke:#16A34A
    style SOURCES fill:#FFFFFF,stroke:#6F94B8,stroke-dasharray:4 3
    style GBO fill:#F4F5F7,stroke:#D1D5DB
```

### FSC peers

The design uses OpenFSC v2.4.0. Each organization has one FSC peer with
its own OIN ([REQ-67](requirements/sources-identity.md#req-67)). A peer
has a Manager and a txlog API, plus the Inway or Outway that its role
needs. A peer can host more than one service of its own organization. It
never hosts a service of another organization. The group has these roles:

| Organization | Peer components | Role |
|---|---|---|
| FSC directory | Directory | Group registry. It signs service publications automatically. It signs nothing else. |
| Bronhouder | Manager, Inway, Outway | Provider of its data service and its metadata service. Its Manager decides contracts through its PDP. Its Inway is the PEP. Its PDP fetches the status list and the client list through its Outway. |
| GBO consent facility | Manager, Inway | Provider of `consent-status`. The Inway has no AuthZEN hook. The Manager decides contracts with the contract acceptance policy. |
| GBO issuance facility | Manager, Outway | Consumer of the data services for issuance and of the metadata services. The EUDI rules list it as a designated issuer. |
| GBO, for the ASI provider | Manager, Outway | Consumer of the BRP data service. The actor list `asip` of the EUDI rules names it. |
| Consumer | Manager, Outway | DvTP consumer of a data service |
| Integrator | Manager, Outway | Delegated consumer for a represented consumer ([ADR-0034](decisions/0034-integrator-delegation.md)) |

## Certificates and PKI

FSC traffic is mTLS under PKIoverheid
([REQ-46](requirements/sources-identity.md#req-46)). Each organization
gets a group certificate with its OIN in `serialNumber` and its name in
`O`. The legal identity of an organization comes from its certificate
([REQ-67](requirements/sources-identity.md#req-67)). A runtime component
gets leaf certificates and public CA certificates. It never holds a CA
private key. The design has the following certificate and key roles:

| Material | Held at runtime by | Profile |
|---|---|---|
| FSC group and internal certificates, per organization | The FSC components of that organization | PKIoverheid ([REQ-46](requirements/sources-identity.md#req-46)) |
| PDP AuthZEN TLS certificate | PDP. The Inway and the Manager trust it. | Platform TLS |
| Consent proof signing key | Consent register | Managed key. Key rotation is an open question ([Q-55](traceability/open-questions.md#q-55)). |
| Source decryption keys | Decryption component of the source | BSNk key delivery per source ([BSNK-09](requirements/pseudonymization.md#bsnk-09)). Old key versions stay available as long as consent proofs that use them are valid ([AV-09](requirements/admission.md#av-09)). |
| EUDI certificate set per source: issuer, reader, status list | Issuance server (private keys) and reconciler (public leaves only) | Qualified seal certificate in a QSCD, access and registration certificates, and a status-list certificate. Key custody is an open question ([Q-17](traceability/open-questions.md#q-17)). |
| ASIP seal certificate | ASIP | Qualified seal certificate. It is open who holds it ([Q-28](traceability/open-questions.md#q-28), [ADR-0041](decisions/0041-asi-seal-format.md)). |
| QTSP client certificate | QTSP | Wallet-relying-party access certificate ([Q-35](traceability/open-questions.md#q-35)) |
| Wallet verifier reader certificate | Wallet verifier | Access certificate |
| ASI authorization server signing key | Authorization server | Managed key |

Missing or incomplete EUDI material blocks only that source
([REQ-58](requirements/eudi-issuance.md#req-58)). The PID trust list of
the issuance server holds PID providers only
([REQ-45](requirements/eudi-issuance.md#req-45),
[ADR-0018](decisions/0018-eudi-disclosure-issuance.md)). The wallet
verifier of the ASI chain also trusts PID providers only.

For EUDI, each bronhouder needs its own certificate roles: access,
registration, qualified seal, and status list. It is open which trust
list anchors PuB-EAA providers
([Q-30](traceability/open-questions.md#q-30)). [Identity and
trust](concepts/identity-trust.md) and
[ADR-0023](decisions/0023-identity-convergence.md) explain the roles.

## Data stores

Each store belongs to one component. The design does not fix the
technology of a store:

| Store | Component | Content |
|---|---|---|
| Consent records | Consent register | Consent records, a hash of each refresh token ([ADR-0047](decisions/0047-consent-proof-lifetime.md)), and the portal's PI and PP per `subject_ref` ([REQ-69](requirements/pseudonymization.md#req-69)). No BSN, no VI, and no VP. As an exception, the consent facility holds the first proofs for some minutes at most ([ADR-0051](decisions/0051-client-proof-per-source-status-list.md)). |
| Status list and client list | PDP | Signed copies from the consent facility, fetched at a set interval ([ADR-0051](decisions/0051-client-proof-per-source-status-list.md)) |
| Admission data | Admission register | Participants and integrator mandates. Every change is recorded ([REQ-123](requirements/admission.md#req-123)). |
| Authorization Decision Log | PDP | One record per PDP evaluation ([REQ-71](requirements/logging-audit.md#req-71)). Readers get a read-only role. |
| Policy set | PDP | The policy set that the bronhouder distributes ([ADR-0021](decisions/0021-central-pap-signed-bundles.md)) |
| LDV logbook | Each controller | Processing records ([REQ-72](requirements/logging-audit.md#req-72)) |
| LDV outbox | Each writer | Records that wait for delivery to the logbook |
| FSC txlog | Each FSC peer | Transport records |
| Issuance session store | Issuance server | Wallet session state |
| Source registry | Source reconciler (writer). Adapter, issuance init step, and ASIP (readers). | Candidates, statuses, immutable releases, and the active-release pointer |
| Issuance configuration | Issuance server | The server configuration, written from the active release |
| Source documents (`file` transport) | Source reconciler, read-only | Operator-managed descriptions for sources without an endpoint |
| GBO attribute catalog | Source reconciler and ASIP | `value_schema` per ASI attribute identifier, until an EU catalog exists ([Q-31](traceability/open-questions.md#q-31)) |
| ASI state | ASI authorization server | Registrations, codes, and transactions |
| Observability | Operations | Debug traces and logs |

The stores fall into two groups with different duties
([logging](concepts/logging.md)). Audit stores hold the authoritative
records: the ADL for decisions, the LDV logbooks for processings, and the
FSC txlogs for transport
([REQ-32](requirements/logging-audit.md#req-32)). Observability stores are
for debugging. They are never the record of a decision.

One W3C trace ID per request joins the records. The FSC transaction ID is
recorded next to it ([ADR-0035](decisions/0035-w3c-trace-context.md)). The
retention, the access model, and the tamper evidence of the audit stores
are open ([Q-08](traceability/open-questions.md#q-08)).

## Availability model

The design has the following availability requirements.
[Risks and technical debt](risks.md) tracks the gaps.

Authorization and consent have these requirements:

- Each bronhouder runs its own PDP
  ([ADR-0004](decisions/0004-federated-authorization.md)). An outage of one
  PDP stops only that source. The PDP does not decide without its ADL
  store.
- The consent register is not in the query path. If it does not answer, each
  PDP continues with its copy of the status list. When that copy is too old,
  the PDP denies every DvTP request with `CONSENT_STATUS_UNAVAILABLE`. The
  register needs a replicated store and an availability target
  ([REQ-75](requirements/consent.md#req-75), [R10](risks.md#r10)).
- If the client list is missing, the PDP refuses DvTP contracts with
  `ADMISSION_REGISTER_UNAVAILABLE`.
- If the admission register is unavailable, the consent facility answers a
  pushed request with `503` and `ADMISSION_REGISTER_UNAVAILABLE`. Data
  requests do not depend on that register
  ([ADR-0034](decisions/0034-integrator-delegation.md)).
- The LDV logbooks are off the critical path. If a logbook is down, the
  outbox delays the record. The request still completes.

EUDI issuance has these requirements:

- The issuance server reads its configuration at start. After a change of
  the active release, the server needs a controlled restart (state
  `rollout_required`, [R14](risks.md#r14)).
- Each source fails closed on its own. A source outside its stale grace
  period must not stop issuance for other sources
  ([REQ-66](requirements/sources-identity.md#req-66)).
- The adapter callback must be reachable over public HTTPS. It must
  authenticate its caller ([REQ-45](requirements/eudi-issuance.md#req-45)).

The ASI chain has these requirements:

- The authorization server keeps its registrations and its signing key
  in a persistent store. A restart does not force a QTSP to register
  again, and issued tokens stay valid.
- The behavior when the register is unreachable at a re-check is open
  ([Q-34](traceability/open-questions.md#q-34)).
- If the current source description or the keys of the authorization
  server are missing, the ASIP fails closed (503).

External services have their own availability: BSNk, DigiD through
MijnOverheid, and the register of relying parties. BSNk is on the
consent path and on the refresh path of a proof
([ADR-0047](decisions/0047-consent-proof-lifetime.md)). It is not on the
query path.

## Traceability

- Requirements: [REQ-32](requirements/logging-audit.md#req-32),
  [REQ-45](requirements/eudi-issuance.md#req-45),
  [REQ-39](requirements/consent.md#req-39),
  [REQ-46](requirements/sources-identity.md#req-46),
  [REQ-58](requirements/eudi-issuance.md#req-58),
  [REQ-66](requirements/sources-identity.md#req-66),
  [REQ-67](requirements/sources-identity.md#req-67),
  [REQ-69](requirements/pseudonymization.md#req-69),
  [REQ-71](requirements/logging-audit.md#req-71),
  [REQ-72](requirements/logging-audit.md#req-72),
  [REQ-75](requirements/consent.md#req-75),
  [REQ-76](requirements/consent.md#req-76),
  [REQ-81](requirements/pseudonymization.md#req-81),
  [REQ-123](requirements/admission.md#req-123),
  [BSNK-09](requirements/pseudonymization.md#bsnk-09),
  [AV-09](requirements/admission.md#av-09)
- Risks: [R10](risks.md#r10), [R14](risks.md#r14), [R25](risks.md#r25),
  [R32](risks.md#r32)
- Findings: [F-42](traceability/findings-closed.md#f-42) (closed),
  [F-79](traceability/findings.md#f-79) (open),
  [F-107](traceability/findings.md#f-107) (open),
  [F-108](traceability/findings.md#f-108) (open)
- Open questions: [Q-08](traceability/open-questions.md#q-08),
  [Q-17](traceability/open-questions.md#q-17),
  [Q-28](traceability/open-questions.md#q-28),
  [Q-30](traceability/open-questions.md#q-30),
  [Q-31](traceability/open-questions.md#q-31),
  [Q-34](traceability/open-questions.md#q-34),
  [Q-35](traceability/open-questions.md#q-35),
  [Q-49](traceability/open-questions.md#q-49),
  [Q-50](traceability/open-questions.md#q-50),
  [Q-55](traceability/open-questions.md#q-55),
  [Q-58](traceability/open-questions.md#q-58),
  [Q-74](traceability/open-questions.md#q-74),
  [Q-96](traceability/open-questions.md#q-96),
  [Q-98](traceability/open-questions.md#q-98),
  [Q-100](traceability/open-questions.md#q-100)
