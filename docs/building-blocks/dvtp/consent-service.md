# Consent facility

The consent facility (toestemmingsvoorziening) is where the citizen gives, views and revokes
consent. It also publishes a signed status list, so that every source can
check whether a consent still holds. It has three components: the consent portal (toestemmingsportaal) frontend
and backend (PSA capability
[S02](https://ictu.github.io/GBO-PSA/main/capabilities/#s02-toestemmingsportaal))
and the consent register (toestemmingsregister)
([S01](https://ictu.github.io/GBO-PSA/main/capabilities/#s01-toestemmingsregistratie)).
The [Consent](../../concepts/consent.md) concept page has the detail and
the links to the code.

[Overview](../index.md) › [DvTP channel](index.md) › Consent facility

## Components and interfaces

```mermaid
flowchart LR
  burger(["Citizen<br/>browser"])
  dv["Service provider"]
  subgraph tv["Consent facility"]
    direction TB
    pf("Portal frontend<br/>request, login, choice,<br/>overview, revoke")
    pb("Portal backend<br/>keeps the BSN away<br/>from the register")
    subgraph tr["Consent register"]
      direction TB
      api("Portal API<br/>create, list, revoke")
      st("Status listener<br/>signed status list")
      jw("JWKS<br/>public keys")
      db[("Consents,<br/>PI + PP per citizen")]
    end
  end
  digid["DigiD"]
  bsnk["BSNk PP"]
  inw("Register Inway<br/>FSC service consent-status")
  pdp("PDP of a source")
  adm[("Admission register")]
  log[("LDV logbook<br/>consent facility")]

  dv -- "pushed request over FSC" --> pb
  dv -- "redirect with request_uri" --> pf
  burger --> pf
  pf -- "login" --> digid
  pf --> pb
  pb -- "activate once, transform<br/>at consent and refresh" --> bsnk
  adm -. "parties, mandates,<br/>services" .-> pb
  pb -- "only the backend" --> api
  api --- db
  st --- db
  pf -- "return with a one-time code" --> dv
  dv -- "code or refresh token<br/>for a proof, over FSC" --> pb
  pdp -. "status list, at a set<br/>interval over FSC" .-> inw -.-> st
  pdp -. "keys, kept with the list" .-> jw
  api -.-> log
  st -.-> log
--8<-- "mermaid/classes.mmd"
  class burger source
  class dv,digid,bsnk ext
  class pf,pb,api,st,jw dvtp
  class db,log,adm store
  class inw,pdp basis
  class pdp,bsnk zoom
  style tv fill:#F4F5F7,stroke:#E28F80
  style tr fill:#FFFFFF,stroke:#E28F80
  click pdp "../../gbo-basis/authorization/" "Authorization"
  click bsnk "../../../concepts/pseudonymization/" "Pseudonymization"
```

*Figure 1: The components of the consent facility and their
interfaces.*
{: .caption }

Each component has one job:

| Component | Job | Never does |
|---|---|---|
| Portal frontend | Shows the request in plain language, one choice per data set. Shows the consents of the citizen and lets the citizen revoke one. | Picks fields inside a data set ([REQ-10](../../requirements/consent.md#req-10)) |
| Portal backend | Recognizes the citizen with a keyed hash of the BSN. Asks BSNk for the values per source, at the consent and at a refresh. Checks the consumer, the integrator, and the service against the admission register (toelatingsregister). Talks to the register. | Sends a BSN to the register ([REQ-23](../../requirements/consent.md#req-23)) |
| Register: portal API | Creates, lists and revokes consents. Signs a consent proof for each source. Only the portal backend can call it. | Serves the status to a source |
| Register: status listener | Serves one signed status list for all sources. It is reachable only over FSC, and it logs which source fetched the list. | Sees which source uses which consent |
| Register: JWKS | Publishes the public keys that the PDP uses to check a proof. | — |

The consent facility also signs a client list for each source. The source
uses it to accept FSC contracts
([Admission](../gbo-basis/authorization.md#admission-of-parties)).

## The consent proof

The register signs a consent proof for each source when the citizen gives
consent. The service provider (dienstverlener) sends the proof for a source
unchanged with every query to that source:

```mermaid
flowchart LR
  subgraph jwt["Consent proof: ES256 JWT, type gbo-consent+jwt"]
    direction TB
    h["Header<br/>algorithm, type, key ID"]
    subgraph claims["Claims"]
      direction TB
      id["consent_id · jti"]
      sc["authorization_details<br/>service, and its scopes<br/>at this source"]
      who["client_id · azp<br/>dienstverlener_oin: consumer<br/>act.sub: integrator"]
      t["aud: this source<br/>iss · iat · nbf<br/>exp · valid_until"]
      sl["status<br/>position in the status list"]
      subgraph es["encrypted_subject: values for this source"]
        direction LR
        vp["pseudonym (VP)<br/>always"]
        vi["identity (VI)<br/>only if the source<br/>can process the BSN"]
      end
    end
  end
  sig["Signature of<br/>the register"]
  jwt --- sig
--8<-- "mermaid/classes.mmd"
  class h,id,sc,who,t,sl dvtp
  class vp,vi store
  class sig ext
  style jwt fill:#FFFFFF,stroke:#E28F80
  style claims fill:#F4F5F7,stroke:#D1D5DB
  style es fill:#F5F3FF,stroke:#7C3AED
```

*Figure 2: The parts of the consent proof for one source.*
{: .caption }

The proof holds no BSN. The service provider can read which data sets it
can ask for. It cannot read who the citizen is: each value in
`encrypted_subject` can be decrypted only by the source it was made for
([REQ-80](../../requirements/pseudonymization.md#req-80)). A source sees
only its own part of the consent. The
decisions for this form are
[ADR-0032](../../decisions/0032-consent-proof.md) and
[ADR-0051](../../decisions/0051-client-proof-per-source-status-list.md).

A proof ends before a long consent ends. Its lifetime is a setting with a
starting value of 30 days. The service provider gets one refresh token for
the consent. With it, it gets the proofs for the other sources, and a new
proof before the old one ends
([ADR-0047](../../decisions/0047-consent-proof-lifetime.md)).

The proof works as a bearer token. The binding to the service provider and
its integrator stops use by another party. It does not stop replay by the
same party within the lifetime of the proof ([R4](../../risks.md#r4)).

## Life of a consent

```mermaid
stateDiagram-v2
  direction LR
  [*] --> Active: citizen gives consent,<br/>register signs a proof per source
  Active --> Active: service provider queries,<br/>or refreshes a proof
  Active --> Revoked: citizen revokes
  Active --> Expired: valid_until passes
  Revoked --> [*]
  Expired --> [*]
  classDef active fill:#DCFCE7,stroke:#16A34A,color:#0F172A
  classDef stop fill:#FEDCD8,stroke:#E28F80,color:#1E293B
  class Active active
  class Revoked,Expired stop
```

*Figure 3: The states of a consent.*
{: .caption }

The register stores `ACTIVE` or `REVOKED`. Expired follows from the
date in the proof. A consent can be used again within its validity: the
design does not require single use
([Q-04](../../traceability/answered-questions.md#q-04)). A revocation
takes effect within the propagation time of the status list
([REQ-14](../../requirements/consent.md#req-14)). If the service provider or
its integrator is suspended, its proofs are suspended in the status list.
The consent itself does not change.

## How a source learns the status

The proof carries the content of the consent, and the register keeps the
status. The register publishes one signed status list for all sources. The
PDP of a source fetches the list over FSC at a set interval, and checks
every request against its own copy
([ADR-0051](../../decisions/0051-client-proof-per-source-status-list.md)).
The list holds one status for each position, and it names nobody. Only the
proof tells which position belongs to it.

Each part has its own freshness:

| What | How fresh | Why |
|---|---|---|
| Content: data sets, parties, end of the consent | Fixed at consent, checked locally | The register signed it. The PDP needs no call for it. |
| Encrypted values | At most one proof lifetime old | A refresh gives new values. |
| Public keys | As old as the copy of the list | Keys change rarely. An unknown key ID triggers a fetch at once. |
| Status | As old as the last fetch of the list, with a set maximum age | The PDP needs no call to the register for each request. |

The status list has two effects:

- The register is not in the query path. If it does not answer, the PDP
  continues with its copy until that copy is too old. Then it denies every
  DvTP request ([REQ-75](../../requirements/consent.md#req-75)).
- A revocation has a delay. The PDP denies within the propagation time, and
  the value of that time is open
  ([Q-47](../../traceability/open-questions.md#q-47)).

The register does not see which source uses which consent. This helps
privacy, and it removes information from the audit
([F-68](../../traceability/findings.md#f-68)).

## Open points

The main open points in the consent facility are these:

- Whether the register and the portal backend are one system, and which
  one is the BSNk participant
  ([Q-49](../../traceability/open-questions.md#q-49)).
- Who sets the validity period, and whether the citizen can change it
  ([Q-13](../../traceability/open-questions.md#q-13)).
- When a consent counts as "retrieved", and how the register learns that
  ([Q-42](../../traceability/open-questions.md#q-42)).
- Where the signing key lives and how it rotates
  ([Q-55](../../traceability/open-questions.md#q-55)).
- Whether BSNk allows the transformation at a refresh, without the citizen
  ([Q-91](../../traceability/open-questions.md#q-91)).
- Whether [REQ-76](../../requirements/consent.md#req-76) must change for one
  status list for all sources.
- Whether the register must authenticate the portal backend, or whether
  network isolation is enough
  ([Q-58](../../traceability/open-questions.md#q-58)).

## Traceability

- Requirements: [REQ-10](../../requirements/consent.md#req-10),
  [REQ-14](../../requirements/consent.md#req-14),
  [REQ-23](../../requirements/consent.md#req-23),
  [REQ-68](../../requirements/consent.md#req-68),
  [REQ-75](../../requirements/consent.md#req-75),
  [REQ-76](../../requirements/consent.md#req-76),
  [REQ-80](../../requirements/pseudonymization.md#req-80)
- Findings: [F-68](../../traceability/findings.md#f-68) (open),
  [F-78](../../traceability/findings.md#f-78) (open)
- Open questions: [Q-04](../../traceability/answered-questions.md#q-04) (answered),
  [Q-13](../../traceability/open-questions.md#q-13) (open),
  [Q-42](../../traceability/open-questions.md#q-42) (open),
  [Q-47](../../traceability/open-questions.md#q-47) (open),
  [Q-49](../../traceability/open-questions.md#q-49) (open),
  [Q-55](../../traceability/open-questions.md#q-55) (open),
  [Q-58](../../traceability/open-questions.md#q-58) (open),
  [Q-91](../../traceability/open-questions.md#q-91) (open)
