# ADR-0015: FSC contract acceptance by policy

- Status: accepted
- Date: 2026-08-24 (updated 2026-11-02: ordered refusal codes, delegated grants, and updated 2026-12-22: the client list for DvTP and the actor lists for EUDI and ASI)
- Satisfies: [S04](https://ictu.github.io/GBO-PSA/main/capabilities/#s04-organisatie-authenticatie-vertrouwensstelsel), [P-07](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/)
- Amended by: [ADR-0051](0051-client-proof-per-source-status-list.md) (the data for contract acceptance)
- Deliberation: [REQ-61](../requirements/admission.md#req-61), [F-55](../traceability/findings-closed.md#f-55), [F-56](../traceability/findings-closed.md#f-56)

## Context and problem statement

An FSC Manager can sign all incoming contracts automatically, or it can
require a manual review. Neither option scales to an admission model. DvTP
participation is a governed status, and a provider must accept contracts
only from admitted parties. Admission comes from a register and not from
decision policy ([REQ-61](../requirements/admission.md#req-61)).

## Decision

The Manager of each provider sends every submitted contract through the
PDP. The AuthZEN autosign call of the Manager evaluates a dedicated
contract-acceptance policy (package `doelbinding.auto_sign_contract`).

The admission data of the policy depends on the parties
([ADR-0051](0051-client-proof-per-source-status-list.md)):

- For a DvTP contract, the policy reads the client list. The consent
  facility (toestemmingsvoorziening) derives this signed list for each
  source from the admission register (toelatingsregister). The list holds the consumer, the
  integrator if there is one, and the scopes of each client. The PDP
  fetches it over FSC at a set interval, in the same way as the status
  list.
- For a contract of the issuance facility or the ASIP, the policy uses the
  actor lists of the EUDI rules (`designated_issuers` and `asip`). It
  checks these parties on a separate route.
- For a contract with the consent facility itself, the policy reads the
  admission register.

No party can be on an actor list and on the client list
([REQ-74](../requirements/authorization.md#req-74)). A source does not read
the admission register.

The policy accepts grant type 2 (service connection) and grant type 3
(delegated service connection, [ADR-0034](0034-integrator-delegation.md)).
It runs eight checks in a fixed order, and the first check that fails
names the refusal:

| # | Code | Refuses when |
|---|---|---|
| 1 | `NOT_AN_AUTOSIGN_REQUEST` | The input is not a well-formed autosign request |
| 2 | `GRANT_TYPE_NOT_ALLOWED` | The grants are not all type 2 or all type 3 |
| 3 | `NO_COUNTERPARTY` | The contract has no party other than the provider itself |
| 4 | `ADMISSION_REGISTER_UNAVAILABLE` | The policy has no client list, or no admission register at the consent facility |
| 5 | `PARTY_NOT_IN_REGISTRY` | No client names this party |
| 6 | `PARTY_NOT_ACTIVE` | The client is suspended |
| 7 | `SOURCE_NOT_ALLOWED` | The client has no scope at this source any more |
| 8 | `DELEGATION_NOT_REGISTERED` | No client combines this consumer and this integrator |

A missing list (check 4) differs from an empty list (check 5). An empty
list is available data that admits nobody.

After a refusal, the contract stays proposed, so it can be submitted again
([REQ-63](../requirements/admission.md#req-63)). The contract does not
become rejected.

## Consequences

- Admission is data. If an operator activates or deactivates a
  participant in the register, the contract outcomes change without a
  policy edit. The register deactivates participants and does not delete
  them.
- The contract question ("may these parties connect at all") stays
  separate from the request question ("may this field be read now") on
  purpose ([REQ-62](../requirements/admission.md#req-62)). The request
  policy reads neither the admission register nor the client list.
- The autosign input of the Manager carries only peer IDs and grant types.
  So the policy decides about the parties and not about the services.
  Admission per service is a known limitation
  ([F-56](../traceability/findings-closed.md#f-56)).
  [Risks and technical debt](../risks.md) tracks it.
- The Manager fixes the package name. If someone renames the package, the
  policy resolves to nothing and every contract stays pending.
- A suspended consumer keeps its existing contract. The status list stops
  its queries within the propagation time
  ([REQ-110](../requirements/admission.md#req-110),
  [Q-53](../traceability/open-questions.md#q-53)). Changes to admissions
  are not logged ([REQ-123](../requirements/admission.md#req-123)).

## Traceability

- Requirements: [REQ-61](../requirements/admission.md#req-61), [REQ-62](../requirements/admission.md#req-62), [REQ-63](../requirements/admission.md#req-63), [REQ-74](../requirements/authorization.md#req-74), [REQ-110](../requirements/admission.md#req-110), [REQ-123](../requirements/admission.md#req-123), [AV-06](../requirements/admission.md#av-06)
- Findings: [F-55](../traceability/findings-closed.md#f-55) (closed), [F-56](../traceability/findings-closed.md#f-56) (closed), [F-52](../traceability/findings.md#f-52) (open), [F-100](../traceability/findings.md#f-100) (open)
- Open questions: [Q-22](../traceability/answered-questions.md#q-22) (answered), [Q-53](../traceability/open-questions.md#q-53) (open), [Q-74](../traceability/open-questions.md#q-74) (open), [Q-96](../traceability/open-questions.md#q-96) (open)
