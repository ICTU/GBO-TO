# Policy distribution

Policy distribution is a management-plane scenario. Policy travels in
this scenario, and no citizen data travels. The management plane decides
who changes the rules. The decision plane decides who gets which data. The
two planes are separate ([F-51](../traceability/findings.md#f-51)).

The scenario takes place at the bronhouder. The PDP is behind the FSC
Inway of the bronhouder, and the OpenFTV Manager serves exactly that
PDP. Policy management stays with each bronhouder
([Q-21](../traceability/answered-questions.md#q-21),
[ADR-0021](../decisions/0021-central-pap-signed-bundles.md)).

For the concept, see [Policy lifecycle](../concepts/policy-lifecycle.md).

Two components have the name Manager. The OpenFTV Manager manages policy
(PAP). The FSC Manager manages contracts and issues access tokens. This
page covers only the OpenFTV Manager.

## Scenario: publish and pull a bundle {#bundle-mode}

The bronhouder delivers policy to its PDP as a versioned bundle
([RL-01](../requirements/authorization.md#rl-01)). The check runs before
publication:

```mermaid
sequenceDiagram
    autonumber
    box rgb(237,233,254) Version control
      participant GIT as policies/ in version control
    end
    box rgb(241,239,232) Deployment
      participant CHK as Check and test
      participant SEED as Publication<br/>(deployment identity)
      participant IDP as Identity provider
    end
    box rgb(220,252,231) GBO Basis
      participant MGR as OpenFTV Manager<br/>(PAP)
      participant PDP as OpenFTV PDP
    end
    box rgb(237,233,254) Records
      participant PG as Policy store and ADL
    end

    CHK->>GIT: Refuse non-Rego files and duplicate file names
    CHK->>CHK: opa check, opa fmt --diff, opa test
    SEED->>IDP: Token request (deployment identity)
    IDP-->>SEED: Short-lived access token
    SEED->>GIT: Read policies/**/*.rego (not *_test.rego)
    SEED->>MGR: POST or PUT /v1/policy/{id}<br/>tag gbo-authz, Bearer token
    MGR->>MGR: Cedar: may this principal write?
    MGR->>PG: Store the policy and the audit trail
    SEED->>MGR: GET /v1/policies: which policy left version control?
    SEED->>MGR: PUT /v1/policy/{id}, tag gbo-retired
    Note over SEED,PDP: the PDP restarts
    PDP->>MGR: GET /v1/bundle/gbo-pdp (internal port)
    MGR->>MGR: Cedar: pdp-bundle.cedar permits GET on this path
    MGR-->>PDP: Bundle {version, policies with tag gbo-authz, data}
    PDP->>PDP: Compile the whole set and activate it
    PDP->>PG: Decision records to the ADL
```

### Data per hop

Each hop carries the following data:

| # | From → to | Interface | Data | Notes |
|---|---|---|---|---|
| 1 to 2 | Check → version control | File system | File list, compile and test result | A failed check stops the publication. A test passes even when two files have the same name, so the file-name check comes first ([F-52](../traceability/findings.md#f-52)) |
| 3 to 4 | Publication → identity provider | Token request | Non-personal deployment identity | Short-lived publishing token, and no long-lived API key ([RL-03](../requirements/authorization.md#rl-03)) |
| 5 | Publication → version control | File system | `policies/**/*.rego` without tests, repo-relative path | Version control is canonical for the content. The Manager is the distribution mechanism ([RL-01](../requirements/authorization.md#rl-01)) |
| 6 to 8 | Publication → Manager → policy store | `POST /v1/policy/{id}`, on conflict `PUT` | Rego source, title, tag `gbo-authz` | The ID is stable per repo-relative path, so a new publication updates the policy instead of adding a duplicate. Policy enters the Manager only through the API, the same path as the management interface |
| 9 to 10 | Publication → Manager | `GET /v1/policies`, then `PUT /v1/policy/{id}` | Policies with `gbo-authz` that are not in version control get tag `gbo-retired` | Reconciliation ([RL-04](../requirements/authorization.md#rl-04)). A delete fails upstream on a foreign key to the audit trail, so publication retires policies and never deletes them |
| 11 to 13 | PDP → Manager | `GET /v1/bundle/gbo-pdp` on the internal port | Bundle: `version`, the policies with tag `gbo-authz`, design-time data | The PDP pulls the bundle. The Manager has no push targets. The PDP presents no identity. `pdp-bundle.cedar` permits only a read on this one path ([RL-02](../requirements/authorization.md#rl-02)) |
| 14 | PDP | — | The active policy set | The PDP compiles the set as a whole. If one package is duplicated, every request fails ([F-52](../traceability/findings.md#f-52), [RL-05](../requirements/authorization.md#rl-05)) |
| 15 | PDP → ADL | ADL | Decision records for data requests and contract proposals | The ADL is the authoritative record ([ADR-0036](../decisions/0036-adl-decision-record.md)). The decision record must name the policy version ([REQ-59](../requirements/logging-audit.md#req-59)). The ADL can hold OINs. In the EUDI and ASI routes, it can also hold the BSN ([REQ-60](../requirements/logging-audit.md#req-60)) |

### Components

Policy distribution uses the following components:

| Component | Role |
|---|---|
| OpenFTV Manager | PAP. The Manager stores policy and builds bundles. Cedar policies authorize its own API. OpenFTV v0.1.0 switches authorization off while its Cedar store is empty. RL-02 asks for a deny ([RL-02](../requirements/authorization.md#rl-02)) |
| Management interface | Policies, deployments, and the ADL |
| Identity provider | Management-plane identities with the roles `admin`, `author`, and `auditor` |
| Policy store | Policy and audit trail |
| ADL | Decision log, in a store of its own |
| OpenFTV PDP | Decides. The PDP gets its policy set as a bundle |

The PDP, the Manager, and the management interface run the same OpenFTV
release. The bundle format and the API differ between releases.

## Failures

Each fault in the following table has an effect and a guard:

| Fault | Effect | Guard |
|---|---|---|
| A non-Rego file under `policies/` | The loader reads every file as Rego. A file that does not parse drops every policy after it in walk order. The paths of those policies answer HTTP 500 | The check before publication |
| The same file name twice | The loader keys policies by file name, so the second file replaces the first. Every decision fails, while `opa test` passes | The check before publication |
| A module that does not compile reaches the PDP | The PDP reports the module as loaded. The previous rules keep deciding | `opa check` before publication. A visible fallback at activation is open ([RL-05](../requirements/authorization.md#rl-05)) |
| A policy renamed or removed in version control | The store is cumulative: the old policy stays in the bundle. A duplicate package breaks the whole set, and every request gets HTTP 500 instead of a deny | Reconciliation at every publication. A failed retirement fails the publication |
| Delete a policy | The delete fails upstream on a foreign key to the audit trail | Retire (tag `gbo-retired`) |
| Push a bundle from the Manager | The PDP authorizes its own management endpoints with the decision policy. That policy denies every request that is not a data request, with HTTP 403 ([F-51](../traceability/findings.md#f-51)) | No push targets. The PDP pulls at start, so a new publication needs a PDP restart |
| Bundle pull without a Cedar permit | Since OpenFTV v0.1.0, the bundle endpoint uses the same authorizer as the API. Cedar denies by default. Every pull gets HTTP 403, and the PDP gets no bundle | `pdp-bundle.cedar` |
| A changed Cedar file on an existing store | The Manager seeds its Cedar policies only into an empty store, then treats the store as the truth. The change does not arrive | Change Cedar policies through the API |
| The Manager evaluates its own API with Rego | The GBO decision policy then governs the Manager API. From the next restart, the API answers HTTP 403 | The Manager API keeps its own Cedar set ([RL-02](../requirements/authorization.md#rl-02)) |
| The PDP policy language is set to `OPA` | OpenFTV v0.1.0 skips every policy file without a signal | Set the language to `rego` |
| The publication gets no token | Publication stops. The Manager does not change | — |
| PDP, Manager, and interface on different OpenFTV releases | The bundle format and the API differ | One release for all three |
| The contract policy package is renamed | The FSC Manager finds no policy. Every contract stays pending, without a signal | None |
| The ADL store is missing | The PDP exits at start | The ADL store is a precondition of the PDP |

## Properties and open points

Policy distribution has these properties and open points:

- **Two planes, two policy sets.** Cedar policies authorize the Manager
  API. These policies are separate from the Rego decision policy. On the
  PDP side, this separation is missing. The PDP guards its own management
  endpoints with the decision policy. As a result, push works only if that
  policy opens up. The PDP pulls instead
  ([F-51](../traceability/findings.md#f-51),
  [RL-02](../requirements/authorization.md#rl-02)).
- **Writing and publishing are separate only with their own permits.**
  The Manager authorizes per Cedar policy. A role such as `author` can do
  nothing until a Cedar policy grants it an action
  ([RL-03](../requirements/authorization.md#rl-03)).
- **Version control is canonical.** The PAP distributes the policy.
  Manual API changes are possible. As a result, reconciliation at every
  publication is the only guard against drift
  ([RL-04](../requirements/authorization.md#rl-04)).
- **The policy set fails as a whole.** The policy set is one availability
  object. If one rule is faulty, the whole set fails, and every request
  gets HTTP 500 instead of a deny. The same set also holds
  the contract policy (`policies/fsc/`). As a result, one broken module
  stops the data exchange and also the admission of new participants
  ([F-52](../traceability/findings.md#f-52),
  [REQ-62](../requirements/admission.md#req-62)).
- **No signing, by decision.** The bundle has an ID and a version, but no
  signature. A bundle gets a signature only when it crosses an
  organization boundary. Inside one organization, signing is not planned
  ([F-09](../traceability/findings-closed.md#f-09),
  [ADR-0021](../decisions/0021-central-pap-signed-bundles.md)).
- **Validation before activation is open for policy.** Source releases
  get validation before activation, atomic promotion of immutable
  releases, and rollback ([REQ-66](../requirements/sources-identity.md#req-66),
  [Source activation](admission.md#source-activation)). For policy, this
  lifecycle is open ([F-52](../traceability/findings.md#f-52),
  [RL-05](../requirements/authorization.md#rl-05)).
- **Read access to the ADL is open.** The ADL can hold OINs, and in the
  EUDI and ASI routes also the BSN. It is open who can read the ADL
  ([Q-08](../traceability/open-questions.md#q-08),
  [F-53](../traceability/findings-closed.md#f-53)).

## Traceability

- Requirements: [RL-01](../requirements/authorization.md#rl-01), [RL-02](../requirements/authorization.md#rl-02), [RL-03](../requirements/authorization.md#rl-03), [RL-04](../requirements/authorization.md#rl-04), [RL-05](../requirements/authorization.md#rl-05), [REQ-59](../requirements/logging-audit.md#req-59), [REQ-60](../requirements/logging-audit.md#req-60), [REQ-62](../requirements/admission.md#req-62), [REQ-66](../requirements/sources-identity.md#req-66)
- Findings: [F-09](../traceability/findings-closed.md#f-09) (closed), [F-51](../traceability/findings.md#f-51) (open), [F-52](../traceability/findings.md#f-52) (open), [F-53](../traceability/findings-closed.md#f-53) (closed), [F-59](../traceability/findings-closed.md#f-59) (closed)
- Open questions: [Q-21](../traceability/answered-questions.md#q-21) (answered), [Q-02](../traceability/answered-questions.md#q-02) (answered), [Q-08](../traceability/open-questions.md#q-08) (open)
