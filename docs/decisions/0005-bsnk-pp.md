# ADR-0005: BSNk PP polymorphic pseudonyms for private-sector access

- Status: accepted
- Date: 2026-08-24 (updated 2026-11-02: BSNk only at consent time, and updated 2026-12-22: also at each refresh of a proof)
- Satisfies: [P-04](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/), [S03](https://ictu.github.io/GBO-PSA/main/capabilities/#s03-burgeridentificatie-pseudonimisering), [PSA open decisions: choice of BSNk PP](https://ictu.github.io/GBO-PSA/main/vraagstukken/#besluitregister)
- Amended by: [ADR-0047](0047-consent-proof-lifetime.md) (BSNk calls at a refresh)
- Deliberation: Reference architecture v0.6.2, decision 4 (archived and unpublished), [BSNk preconditions](../requirements/pseudonymization.md#bsnk-preconditions), [F-75](../traceability/findings.md#f-75)

## Context and problem statement

Private parties are not allowed to process the BSN. But DvTP lets them
request data from government sources about a specific citizen. Plain
encryption of the BSN still gives them a universal correlation key.

## Decision

GBO uses the BSNk PP polymorphic pseudonym infrastructure. It calls BSNk
at consent time and at each refresh of a consent proof. The decision has
these parts:

- The consent facility (toestemmingsvoorziening) activates the BSN of the citizen once, into a PI
  and a PP. These belong to the consent facility only
  ([BSNK-03](../requirements/pseudonymization.md#bsnk-03)).
  [ADR-0040](0040-route-d-citizen-recognition.md) (proposed) describes how
  the consent facility recognizes the citizen later.
- At each consent, while the citizen is logged in
  ([BSNK-04](../requirements/pseudonymization.md#bsnk-04)), the consent facility asks BSNk to transform the PI and the PP. BSNk returns values
  for each recipient OIN:
    - an encrypted pseudonym (VP) for every source
    - an encrypted identity (VI) only for a source on the BSN
      authorization list
      ([BSNK-06](../requirements/pseudonymization.md#bsnk-06))
- The consent facility splits the call into requests of four parties at
  most ([BSNK-05](../requirements/pseudonymization.md#bsnk-05)).
- At each refresh of a proof, the consent facility asks BSNk to transform
  the stored PI and PP again, for one source
  ([ADR-0047](0047-consent-proof-lifetime.md)). The citizen is then not
  logged in. This rests on an assumption that BSNk did not confirm
  ([Q-91](../traceability/open-questions.md#q-91)).
- Each consent proof carries the values for one source
  ([ADR-0032](0032-consent-proof.md)). After the allow, each recipient
  decrypts its own value locally, with its own keys
  ([ADR-0033](0033-gateway-decrypts-after-allow.md)).
- BSNk is not in the query path. The consumer gets no identifier.

## Consequences

- The values of different parties cannot be linked. No party outside
  government can derive the BSN.
- The consent facility must be a recognized BSNk participant
  ([BSNK-01](../requirements/pseudonymization.md#bsnk-01),
  [F-75](../traceability/findings.md#f-75),
  [Q-26](../traceability/open-questions.md#q-26)).
- The parties become fixed at consent, for the whole consent
  ([F-78](../traceability/findings.md#f-78)). The key version and the form
  are fixed for one proof. A refresh uses the current ones.
- Every recipient needs its keys in advance, as a step of admission
  ([BSNK-09](../requirements/pseudonymization.md#bsnk-09)).
- A pseudonym for the consumer itself is optional ([Q-01](../traceability/open-questions.md#q-01)).
- For the identifier flow at each boundary, see
  [Pseudonymization](../concepts/pseudonymization.md).

## Traceability

- Requirements: [REQ-20](../requirements/pseudonymization.md#req-20), [REQ-21](../requirements/pseudonymization.md#req-21), [REQ-80](../requirements/pseudonymization.md#req-80), [REQ-82](../requirements/pseudonymization.md#req-82), [BSNK-01](../requirements/pseudonymization.md#bsnk-01), [BSNK-03](../requirements/pseudonymization.md#bsnk-03), [BSNK-04](../requirements/pseudonymization.md#bsnk-04), [BSNK-05](../requirements/pseudonymization.md#bsnk-05), [BSNK-06](../requirements/pseudonymization.md#bsnk-06), [BSNK-09](../requirements/pseudonymization.md#bsnk-09), [BSNK-11](../requirements/pseudonymization.md#bsnk-11)
- Findings: [F-15](../traceability/findings-closed.md#f-15) (closed), [F-75](../traceability/findings.md#f-75) (open), [F-78](../traceability/findings.md#f-78) (open)
- Open questions: [Q-01](../traceability/open-questions.md#q-01) (partly answered), [Q-26](../traceability/open-questions.md#q-26) (open), [Q-91](../traceability/open-questions.md#q-91) (open)
