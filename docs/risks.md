# Risks and technical debt

The design has known risks and technical debt. The risk list carries
forward the gap analysis of the archived reference architecture v0.6.2,
with updates from the findings. Every entry names its follow-up: a
decision, a hardening action, or an open question. A withdrawn entry keeps
its ID, so links to it stay valid. Each entry links the findings (F), open
questions (Q), requirements (REQ), and decisions (ADR) that it rests on.

## Overview

Each risk belongs to one group:

| ID | Risk | Group |
|---|---|---|
| [R1](#r1) | The ASI obligation applies before its dependencies exist | Routes |
| [R2](#r2) | The SDG-OOTS bridge is an outline only | Routes |
| [R3](#r3) | No Gov-to-Gov regime and no positive evidence for it | Routes |
| [R4](#r4) | The consent proof is a bearer token | Security |
| [R5](#r5) | The issuance callback is not bound to the verified disclosure | Security |
| [R6](#r6) | No rate limiting or quota | Security |
| [R7](#r7) | Data-chain responses are not sealed | Security |
| [R8](#r8) | Contract acceptance sees the parties but not the service | Security |
| [R9](#r9) | Withdrawn | Production readiness |
| [R10](#r10) | A long outage of the consent register (toestemmingsregister) stops all DvTP traffic | Production readiness |
| [R11](#r11) | Withdrawn | Production readiness |
| [R12](#r12) | Policy distribution has no integrity chain and no visible fallback | Production readiness |
| [R13](#r13) | The PDP mapper is not part of OpenFTV | Production readiness |
| [R14](#r14) | New sources need a restart of the issuance server | Production readiness |
| [R15](#r15) | The legal ceiling of the service catalog (dienstencatalogus) has no technical counterpart | Governance |
| [R16](#r16) | Rego instead of ODRL | Governance |
| [R17](#r17) | GraphQL is not a recognized data service (datadienst) type of the Federatief Datastelsel (FDS) | Governance |
| [R18](#r18) | Integrator admission has no governance | Governance |
| [R19](#r19) | LDV gaps: citizen view, activity register, ASIP | Governance |
| [R20](#r20) | Onboarding cost for small bronhouders | Governance |
| [R21](#r21) | The absence of a consent proof selects the PID regime | Security |
| [R22](#r22) | BSN in the decision logs of the EUDI and ASI routes | Privacy |
| [R23](#r23) | The ADL record is incomplete behind the FSC Inway | Audit |
| [R24](#r24) | The parties are fixed at consent, and the proof has no version | DvTP |
| [R25](#r25) | Source isolation depends on the network | Security |
| [R26](#r26) | The QTSP can read the BSN in the ASI token | Privacy |
| [R27](#r27) | No national register for QTSP admission | ASI |
| [R28](#r28) | No link between the QTSP login and the source login | ASI |
| [R29](#r29) | The NL PID has no place of birth | ASI |
| [R30](#r30) | Fuzzy matching without returning a value | ASI |
| [R31](#r31) | Withdrawn | DvTP |
| [R32](#r32) | Only the network protects the register listener | Security |
| [R33](#r33) | A suspended consumer keeps access until the status list changes | DvTP |
| [R34](#r34) | Any connected peer can fetch the status list | Security |
| [R35](#r35) | The consumer sets the consent validity | DvTP |
| [R36](#r36) | Attestations have no change feed | EUDI |
| [R37](#r37) | BSNk recognition of the consent facility (toestemmingsvoorziening) is not settled | DvTP |

## Routes {#trajectories}

### R1: The ASI obligation applies before its dependencies exist {#r1}

- **Risk**: From January 1, 2027, the interface of CIR 2026/1735 Annex IV
  and the seal obligation apply
  ([F-80](traceability/findings.md#f-80)). The design of the Authentic
  Source Interface ([ADR-0037](decisions/0037-asi-oauth-front-door.md))
  depends on parts that do not exist.
- **Impact**: Production needs these parts:
    - a qualified seal certificate and its holder
      ([Q-17](traceability/open-questions.md#q-17),
      [Q-28](traceability/open-questions.md#q-28),
      [Q-32](traceability/open-questions.md#q-32))
    - the national register of relying parties and access certificates
      ([R27](#r27))
    - identification means with a trusted list for the wallet verifier
      ([Q-36](traceability/open-questions.md#q-36))
    - a decision on the role of GBO
      ([Q-37](traceability/open-questions.md#q-37)) and on catalog
      registration ([Q-31](traceability/open-questions.md#q-31),
      [Q-67](traceability/open-questions.md#q-67))
- **Follow-up**: Three items track this risk:
    - the proposed ADRs [0041](decisions/0041-asi-seal-format.md) and
      [0042](decisions/0042-asi-attribute-token-binding.md)
    - the ASI risks [R26](#r26) to [R30](#r30)
    - the standards feedback
      [E1 to E10](traceability/standards-feedback.md), which is not sent.
- **Related**: [F-80](traceability/findings.md#f-80),
  [F-84](traceability/findings.md#f-84),
  [F-87](traceability/findings.md#f-87),
  [REQ-112](requirements/asi.md#req-112).

### R2: The SDG-OOTS bridge is an outline only {#r2}

- **Risk**: The AS4 bridge for SDG-OOTS has no implementation.
- **Impact**: Until the bridge is built, the EU obligation is not met.
- **Follow-up**: [ADR-0020](decisions/0020-as4-bridge-for-oots.md),
  [ADR-0024](decisions/0024-canonical-semantic-models.md). It is open who
  builds the adapter ([Q-79](traceability/open-questions.md#q-79)).
- **Related**: [SDG-OOTS scenario](runtime/design-level.md#sdg-oots).

### R3: No Gov-to-Gov regime and no positive evidence for it {#r3}

- **Risk**: The PDP knows two regimes: consent and PID. No legal-basis
  regime, rule set, or legal basis (grondslag) data exists. A request without a consent
  proof falls in the PID regime
  ([ADR-0031](decisions/0031-regime-from-evidence.md)).
- **Impact**: The two-path access-basis model of
  [ADR-0004](decisions/0004-federated-authorization.md) is only half
  proven. A Gov-to-Gov regime cannot reuse "absence of a token" as its
  evidence, because the PID regime already uses it ([R21](#r21)).
- **Follow-up**: Define the positive evidence for a legal basis. Then add
  a regime and a rule set.
- **Related**: [REQ-74](requirements/authorization.md#req-74),
  [Gov-to-Gov scenario](runtime/design-level.md#gov-to-gov).

## Security hardening

### R4: The consent proof is a bearer token {#r4}

- **Risk**: The proof names the consumer and the integrator, so another
  party cannot use it. This does not stop replay by the same parties within
  the lifetime of the proof. The refresh token is the long-lived secret,
  because it is valid until the consent ends.
- **Impact**: A stolen proof gives access to the data of one source, for one
  proof lifetime at most
  ([ADR-0047](decisions/0047-consent-proof-lifetime.md)). The starting value
  is 30 days. Use of a stolen proof or refresh token also needs the FSC
  identity of the consumer or its integrator.
- **Follow-up**: The consumer or its integrator keeps the refresh token
  secret ([AV-18](requirements/admission.md#av-18)). Bind the proof to the
  FSC identity with proof of possession
  ([ADR-0032](decisions/0032-consent-proof.md)).
- **Related**: [REQ-68](requirements/consent.md#req-68),
  [Bearer token](concepts/consent.md#bearer-token).

### R5: The issuance callback is not bound to the verified disclosure {#r5}

- **Risk**: The issuance server verifies the PID disclosure. The adapter
  callback that carries the BSN must be authenticated, and the disclosure
  must be bound to the source query
  ([REQ-45](requirements/eudi-issuance.md#req-45)). The choice between
  the two fixes that REQ-45 names is open.
- **Impact**: Without that binding, the source query rests on a BSN that
  no one in the chain verified. The PDP checks only that the caller is a
  designated issuer ([F-70](traceability/findings.md#f-70)).
- **Follow-up**: Authenticate the callback (mTLS or a signed request from
  the issuance server), or let the adapter verify the SD-JWT itself. Bind
  the disclosure to the request. The PID trust list holds PID providers
  only ([ADR-0018](decisions/0018-eudi-disclosure-issuance.md)).
- **Related**: [F-70](traceability/findings.md#f-70),
  [Q-18](traceability/open-questions.md#q-18),
  [the callback gap](runtime/eudi-issuance.md#the-callback-gap).

### R6: No rate limiting or quota {#r6}

- **Risk**: Authorization concern ⑤ exists only as structural checks:
  parse, depth, size, and coverage. Rate limiting and quota are open.
- **Impact**: Only the FSC contracts limit enumeration and abuse.
- **Follow-up**: Define limits per grant. Enforce them at the Inway or
  the PDP ([ADR-0004](decisions/0004-federated-authorization.md)).
- **Related**: [REQ-17](requirements/authorization.md#req-17).

### R7: Data-chain responses are not sealed {#r7}

- **Risk**: DvTP and EUDI source responses carry no qualified electronic
  seal. ASI verification results carry a seal: a detached JWS (ES256,
  `x5c`) over the exact body. A qualified seal certificate for the ASIP is
  open ([REQ-83](requirements/asi.md#req-83),
  [Q-28](traceability/open-questions.md#q-28)).
- **Impact**: Non-repudiation of a data-chain response rests on the FSC
  transaction log and the ADL. No seal supports it.
- **Follow-up**: Decide whether every source response gets one seal,
  whatever the channel ([Q-75](traceability/open-questions.md#q-75)). The
  ASI seal format waits for [Q-32](traceability/open-questions.md#q-32)
  ([ADR-0041](decisions/0041-asi-seal-format.md)). The BSN in the
  decision logs is a separate risk ([R22](#r22)).
- **Related**: [F-80](traceability/findings.md#f-80),
  [E4](traceability/standards-feedback.md#e4).

### R8: Contract acceptance sees the parties but not the service {#r8}

- **Risk**: The autosign input carries peer IDs and grant types only.
- **Impact**: At contract time, the policy cannot enforce admission per
  service.
- **Follow-up**: An upstream FSC change. Until that change, request-time
  rules compensate
  ([ADR-0015](decisions/0015-contract-acceptance-by-policy.md)).
- **Related**: [F-56](traceability/findings-closed.md#f-56) (closed),
  [REQ-62](requirements/admission.md#req-62).

### R21: The absence of a consent proof selects the PID regime {#r21}

- **Risk**: A request without a consent proof is in the PID regime.
  The only control is the list of designated issuers per EUDI rule. A
  consumer on that list can skip consent: it leaves out the consent
  proof.
- **Impact**: The PID regime rests on an identifier whose origin no one
  in the chain checks. The issuer list must stay disjoint from the DvTP
  consumers in every environment.
- **Follow-up**: Make positive PID evidence at the point where the wallet
  presentation is verified. Bind this evidence to the subject of the
  query ([REQ-45](requirements/eudi-issuance.md#req-45)). Until then, test
  the disjointness per environment. The source holds the actor lists and the
  client list, so its contract policy can check this
  ([ADR-0051](decisions/0051-client-proof-per-source-status-list.md)).
- **Related**: [F-70](traceability/findings.md#f-70),
  [REQ-74](requirements/authorization.md#req-74),
  [Q-18](traceability/open-questions.md#q-18),
  [Q-22](traceability/answered-questions.md#q-22),
  [ADR-0031](decisions/0031-regime-from-evidence.md).

### R25: Source isolation depends on the network {#r25}

- **Risk**: The rule "Decrypt only after the allow" depends on one
  condition: only the FSC Inway reaches the source gateway
  ([REQ-81](requirements/pseudonymization.md#req-81)). A source API that
  other parties can reach is also outside the Inway, the PDP, and the
  gateway.
- **Impact**: Network placement is the only control. The decrypted value
  is not bound to one consent (no nonce).
- **Follow-up**: Limit a source API to its gateway and its metadata path.
  In Kubernetes, add a NetworkPolicy or an equal control. Add the nonce as
  a second safeguard
  ([BSNk preconditions](requirements/pseudonymization.md#spec-extras)).
- **Related**: [F-79](traceability/findings.md#f-79),
  [REQ-21](requirements/pseudonymization.md#req-21),
  [ADR-0033](decisions/0033-gateway-decrypts-after-allow.md),
  [network isolation](concepts/pseudonymization.md#network-isolation-is-the-control).

### R32: Only the network protects the register listener {#r32}

- **Risk**: The register listener for create, list, read, and revoke has
  no caller authentication. The consent portal (toestemmingsportaal) backend is its only
  intended caller ([REQ-39](requirements/consent.md#req-39)).
- **Impact**: Any party that reaches the register directly can create or
  revoke consents for every citizen.
- **Follow-up**: Decide between authentication of the backend and network
  isolation ([Q-58](traceability/open-questions.md#q-58)). Isolation alone
  works only under one condition: the register and the backend run at one
  participant ([Q-49](traceability/open-questions.md#q-49)).
- **Related**: [REQ-76](requirements/consent.md#req-76) (the PDP fetches
  the status list over FSC).

### R34: Any connected peer can fetch the status list {#r34}

- **Risk**: The status list is only for the PDPs of the sources
  ([ADR-0051](decisions/0051-client-proof-per-source-status-list.md)). But
  contract acceptance does not see the service, so a peer with another role
  can also get a contract for `consent-status`
  ([F-100](traceability/findings.md#f-100)).
- **Impact**: The list names nobody, and it holds the status of all
  positions. A party that has seen a proof knows its position. With the
  list, that party can follow the status of the proof.
- **Follow-up**: Let the register check that the caller is the PDP of a
  source. It is open whether
  [REQ-76](requirements/consent.md#req-76) must change, because it limits a
  status to a source of the service.
- **Related**: [ADR-0051](decisions/0051-client-proof-per-source-status-list.md).

## Privacy and audit

### R22: BSN in the decision logs of the EUDI and ASI routes {#r22}

- **Risk**: In the EUDI and ASI routes, the query names the citizen with
  the plain BSN. The PDP input, the ADL, and the console decision log hold
  it.
- **Impact**: [REQ-60](requirements/logging-audit.md#req-60) is not met
  for these routes. Masking alone also does not meet the requirement.
- **Follow-up**: Keep identifiers out of the PDP input
  ([ADR-0043](decisions/0043-identifiers-out-of-pdp-input.md), proposed).
- **Related**: [F-54](traceability/findings.md#f-54),
  [the BSN exception](concepts/pseudonymization.md#exception-the-bsn-in-the-eudi-and-asi-routes).

### R23: The ADL record is incomplete behind the FSC Inway {#r23}

- **Risk**: The ADL is the authoritative decision record
  ([ADR-0036](decisions/0036-adl-decision-record.md)). Three parts are
  missing:
    - Behind the FSC Inway, the record has its own random trace and no
      transaction ID. The Inway passes neither to the PDP.
    - The record does not name the policy version
      ([REQ-59](requirements/logging-audit.md#req-59)).
    - The record holds only the allow and the reason. It does not hold the
      consent status that the PDP used
      ([F-72](traceability/findings.md#f-72)).
- **Impact**: An auditor finds the record only through the stored request
  header. The auditor cannot replay the decision against a known policy.
- **Follow-up**: Fix the trace headers upstream in open-fsc
  ([ADR-0035](decisions/0035-w3c-trace-context.md)). Record the bundle
  revision in the ADL.
- **Related**: [F-41](traceability/findings-closed.md#f-41),
  [REQ-71](requirements/logging-audit.md#req-71),
  [Q-25](traceability/open-questions.md#q-25).

### R26: The QTSP can read the BSN in the ASI token {#r26}

- **Risk**: ETSI requires the identification data in the access token.
  A token claim holds the BSN in readable form.
- **Impact**: The QTSP holds the token. It can read a BSN that it is not
  allowed to process
  ([P-04](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/)).
- **Follow-up**: Encrypt the identification data for the ASIP. Send the gap to
  ETSI ([E7](traceability/standards-feedback.md#e7)).
- **Related**: [F-86](traceability/findings.md#f-86),
  [REQ-86](requirements/asi.md#req-86),
  [Q-36](traceability/open-questions.md#q-36).

## ASI production gaps

### R27: No national register for QTSP admission {#r27}

- **Risk**: The authorization server admits a QTSP on the entitlement
  `QEAA_Provider` in the national register of relying parties. That
  register and its API do not exist. It is not fixed which identifier
  links the QTSP certificate to its entry.
- **Impact**: QTSPs cannot be admitted in production. The behavior when
  the register is unreachable during a re-check is open. Issued tokens
  stay valid up to 10 minutes after a withdrawal.
- **Follow-up**: [Q-34](traceability/open-questions.md#q-34) (outage
  behavior), [Q-35](traceability/open-questions.md#q-35) (identifier),
  [Q-41](traceability/open-questions.md#q-41) (tokens after withdrawal).
- **Related**: [F-85](traceability/findings.md#f-85),
  [REQ-88](requirements/asi.md#req-88),
  [REQ-89](requirements/asi.md#req-89),
  [E10](traceability/standards-feedback.md#e10).

### R28: No link between the QTSP login and the source login {#r28}

- **Risk**: The QTSP identifies the citizen, and the ASI authorization
  server identifies the citizen again. Nothing links the two. The QR
  route can be completed on another phone.
- **Impact**: A QTSP can attest the data of person B to person A.
- **Follow-up**: Add a check under CIR 2025/1569 art. 9(5). In this
  check, the QTSP sends its identification data for verification. As an
  alternative, the QTSP gives this data to the authorization server as a
  hint ([Q-40](traceability/open-questions.md#q-40)). Send the gap to
  ETSI ([E6](traceability/standards-feedback.md#e6)).
- **Related**: [F-93](traceability/findings.md#f-93),
  [REQ-90](requirements/asi.md#req-90),
  [REQ-102](requirements/asi.md#req-102).

### R29: The NL PID has no place of birth {#r29}

- **Risk**: CIR 2024/2977 makes the place of birth a mandatory PID
  attribute. The NL PID type metadata has no place of birth. As a result,
  the authorization server asks for four of the five mandatory
  attributes.
- **Impact**: If the Netherlands reads "identification data" as the
  mandatory PID attributes, a token from the NL Wallet cannot meet that
  reading. DigiD gives a BSN only
  ([F-88](traceability/findings.md#f-88)).
- **Follow-up**: Ask the NL Wallet team. Fix the minimum identification
  data in the PSA ([Q-36](traceability/open-questions.md#q-36)).
- **Related**: [F-94](traceability/findings.md#f-94),
  [REQ-86](requirements/asi.md#req-86).

### R30: Fuzzy matching without returning a value {#r30}

- **Risk**: The ASIP gives `MatchWithVariation` and never returns the
  stored value. Annex IV of CIR 2026/1735 makes the value optional but
  keeps the fuzzy-matching requirement.
- **Impact**: In a literal reading of the annex, the ASIP does not
  conform.
- **Follow-up**: Decide whether the ASIP returns the value on a match
  ([Q-29](traceability/open-questions.md#q-29)). Send the gap to ETSI
  ([E2](traceability/standards-feedback.md#e2)).
- **Related**: [F-92](traceability/findings.md#f-92),
  [REQ-85](requirements/asi.md#req-85),
  [REQ-113](requirements/asi.md#req-113).

## DvTP consent

### R24: The parties are fixed at consent, and the proof has no version {#r24}

- **Risk**: The parties of a consent are fixed at consent. A refresh gives a
  proof with the current key version, BSN authorization, and proof form
  ([ADR-0047](decisions/0047-consent-proof-lifetime.md)). This rests on an
  assumption: BSNk allows a transformation without the citizen. BSNk did not
  answer this question ([Q-91](traceability/open-questions.md#q-91),
  [BSNK-04](requirements/pseudonymization.md#bsnk-04)). The proof has no
  version.
- **Impact**: A new source needs a new consent. A re-keyed source must
  keep its old keys for one proof lifetime
  ([AV-09](requirements/admission.md#av-09)). A new proof form makes a proof
  fail with `CONSENT_CONTEXT_INVALID` until the consumer refreshes it. If
  the assumption is wrong, the encrypted values stay fixed for the whole
  consent.
- **Follow-up**: Get the answer of BSNk. Give the proof a version. Extend
  the service catalog with OIN, key version, and BSN authorization per party
  ([REQ-82](requirements/pseudonymization.md#req-82),
  [Q-77](traceability/open-questions.md#q-77)).
- **Related**: [F-78](traceability/findings.md#f-78),
  [Q-103](traceability/open-questions.md#q-103),
  [ADR-0032](decisions/0032-consent-proof.md),
  [what a refresh renews](concepts/consent.md#the-proof-freezes-at-consent).

### R31: Withdrawn {#r31}

This entry described a prototype that accepted a second revocation.
REQ-109 requires a refusal with `CONSENT_NOT_REVOCABLE`
([REQ-109](requirements/consent.md#req-109),
[F-97](traceability/findings.md#f-97)).

### R33: A suspended consumer keeps access until the status list changes {#r33}

- **Risk**: A suspension of the consumer or the integrator reaches the source
  through the status list
  ([ADR-0051](decisions/0051-client-proof-per-source-status-list.md)). Until
  the PDP has the new list, the suspended party can still send queries under
  a valid consent. Its FSC contract also stays in force.
- **Impact**: A suspension takes effect only within the propagation time.
  The value of that time is open
  ([Q-47](traceability/open-questions.md#q-47)).
- **Follow-up**: Set the period of
  [REQ-110](requirements/admission.md#req-110).
  [Q-53](traceability/open-questions.md#q-53) covers that period, and who
  revokes the contract.
- **Related**: [REQ-75](requirements/consent.md#req-75),
  [ADR-0015](decisions/0015-contract-acceptance-by-policy.md).

### R35: The consumer sets the consent validity {#r35}

- **Risk**: The consumer sends the validity period. The registration of the
  service holds a maximum
  ([ADR-0051](decisions/0051-client-proof-per-source-status-list.md)). It is
  open who sets that maximum. The citizen cannot change the period.
- **Impact**: If the maximum is too high, a consent runs longer than the
  purpose needs. The refresh token is valid for the same period, and this
  makes [R4](#r4) and [R24](#r24) worse.
- **Follow-up**: Set the maximum period for each service. Decide
  who sets the validity period
  ([Q-13](traceability/open-questions.md#q-13),
  [Q-76](traceability/open-questions.md#q-76)).
- **Related**: [F-11](traceability/findings-closed.md#f-11),
  [REQ-19](requirements/consent.md#req-19).

### R37: BSNk recognition of the consent facility is not settled {#r37}

- **Risk**: Only a recognized party can activate and transform
  ([BSNK-01](requirements/pseudonymization.md#bsnk-01)). It is open
  whether the consent facility can be that party, and in which role. The
  working assumption is route D: the backend derives and activates, and
  the register stores PI and PP.
- **Impact**: Route D works only under one condition: the backend and the
  register are one BSNk participant. The rotation of the reference key
  ([Q-56](traceability/open-questions.md#q-56)) and the protection of
  stored PI and PP ([Q-57](traceability/open-questions.md#q-57)) are open.
- **Follow-up**: [Q-26](traceability/open-questions.md#q-26),
  [Q-49](traceability/open-questions.md#q-49), and
  [ADR-0040](decisions/0040-route-d-citizen-recognition.md) (proposed).
- **Related**: [F-75](traceability/findings.md#f-75),
  [REQ-69](requirements/pseudonymization.md#req-69).

## EUDI issuance

### R36: Attestations have no change feed {#r36}

- **Risk**: GBO only queries sources and has no change feed. Validity and
  revocation per type are open
  ([REQ-77](requirements/eudi-issuance.md#req-77)).
- **Impact**: If the source data changes, an issuer must revoke an
  attestation that is valid for 24 hours or more. Without a change feed,
  GBO cannot do that.
- **Follow-up**: Per type, choose short-lived attestations or a change
  feed with revocation
  ([REQ-77](requirements/eudi-issuance.md#req-77)).
- **Related**: [F-82](traceability/findings.md#f-82),
  [AV-12](requirements/admission.md#av-12),
  [AV-13](requirements/admission.md#av-13),
  [ADR-0028](decisions/0028-pubeaa-productization.md).

## Production readiness

### R9: Withdrawn {#r9}

This entry described the shared services of a prototype. The production
dependencies are BSNk ([ADR-0005](decisions/0005-bsnk-pp.md)), DigiD, and
PKIoverheid ([ADR-0023](decisions/0023-identity-convergence.md)). For the
properties of BSNk, see
[BSNk properties](concepts/pseudonymization.md#bsnk-properties).

### R10: A long outage of the consent register stops all DvTP traffic {#r10}

- **Risk**: The register is not in the query path. Each PDP checks a request
  against its own copy of the status list, and that copy has a maximum age
  ([ADR-0051](decisions/0051-client-proof-per-source-status-list.md)). A
  refresh of a proof needs the register and BSNk.
- **Impact**: If an outage lasts longer than the maximum age, every PDP
  denies all consent-based traffic (fail closed). A consumer whose proof
  ends during an outage of the register or BSNk loses its access.
- **Follow-up**: Set the availability target, the propagation time, and the
  maximum age of the copy ([REQ-75](requirements/consent.md#req-75),
  [Q-47](traceability/open-questions.md#q-47)). A higher maximum age bridges
  a longer outage, but a revocation can then take longer. Replicate the
  register. The consumer refreshes some days before the proof ends
  ([ADR-0047](decisions/0047-consent-proof-lifetime.md)).
- **Related**: [F-61](traceability/findings-closed.md#f-61),
  [ADR-0032](decisions/0032-consent-proof.md).

### R11: Withdrawn {#r11}

This entry described a prototype with one PDP. The design has a PAP and a
PDP at each bronhouder
([ADR-0021](decisions/0021-central-pap-signed-bundles.md),
[Q-21](traceability/answered-questions.md#q-21)).

### R12: Policy distribution has no integrity chain and no visible fallback {#r12}

- **Risk**: Bundles are not signed. Signing is not planned while bundles
  stay inside one organization. The policy store is cumulative, and one
  broken module stops every decision.
- **Impact**: There is no integrity chain from author to runtime. There
  is no visible fallback to the last valid policy set.
- **Follow-up**: Guidelines [RL-01](requirements/authorization.md#rl-01)
  and [RL-05](requirements/authorization.md#rl-05). If a bundle
  crosses an organization boundary, signing becomes a requirement.
- **Related**: [F-09](traceability/findings-closed.md#f-09),
  [F-51](traceability/findings.md#f-51),
  [F-52](traceability/findings.md#f-52),
  [Q-21](traceability/answered-questions.md#q-21).

### R13: The PDP mapper is not part of OpenFTV {#r13}

- **Risk**: The design needs the FTV GraphQL mapper in the PDP. OpenFTV
  v0.1.0 has no extension point for it, so the mapper is a patch on an
  OpenFTV release.
- **Impact**: Upstream changes can break the build, and the maintenance
  cost stays.
- **Follow-up**: Contribute the mapper extension point to OpenFTV
  upstream ([ADR-0013](decisions/0013-pdp-request-mapper.md)).
- **Related**: [REQ-42](requirements/authorization.md#req-42).

### R14: New sources need a restart of the issuance server {#r14}

- **Risk**: The issuance server reads its configuration at startup.
- **Impact**: Source activation needs a controlled restart.
- **Follow-up**: Accepted
  ([ADR-0016](decisions/0016-source-owned-metadata.md)). If the issuance
  server supports reload, revisit this decision.
- **Related**: [REQ-64](requirements/sources-identity.md#req-64).

## Governance and standards

### R15: The legal ceiling of the service catalog has no technical counterpart {#r15}

- **Risk**: Rule coverage replaced the catalog artifact. The legally
  anchored ceiling and its governance (the Bureau DvTP process) are not
  defined.
- **Impact**: The legal ceiling of what a consumer can ask for is not
  inspectable on its own.
- **Follow-up**: A legal anchoring decision
  ([ADR-0008](decisions/0008-dienstencatalogus-ceiling.md),
  [ADR-0009](decisions/0009-closed-world-rules.md)). The data-set
  description is one input ([REQ-121](requirements/consent.md#req-121)).
- **Related**: [F-74](traceability/findings.md#f-74).

### R16: Rego instead of ODRL {#r16}

- **Risk**: The PSA lists ODRL for S06. The design uses Rego, and Cedar
  inside the OpenFTV Manager.
- **Impact**: The comply-or-explain duty is open.
- **Follow-up**: Bring the deviation to the standards bodies, in line
  with [D-13](https://ictu.github.io/GBO-PSA/main/ontwerpprincipes/). For
  more information, see [Policy lifecycle](concepts/policy-lifecycle.md)
  and [Q-78](traceability/open-questions.md#q-78).

### R17: GraphQL is not a recognized FDS data service type {#r17}

- **Risk**: The data access pillar rests on a deviation that no standard
  covers.
- **Follow-up**: [ADR-0025](decisions/0025-graphql-fds-datadienst.md).

### R18: Integrator admission has no governance {#r18}

- **Risk**: The integrator route has three parts
  ([ADR-0034](decisions/0034-integrator-delegation.md)):
    - an FSC delegated grant
    - a mandate per integrator, provider, and service in the admission
      register, with a validity
      ([REQ-106](requirements/consent.md#req-106))
    - a consent that binds the represented party.

    The proof names the integrator, so a running consent needs a migration
    before another integrator can use it
    ([ADR-0051](decisions/0051-client-proof-per-source-status-list.md)). Two
    points of that migration are open
    ([Q-46](traceability/open-questions.md#q-46)): the grant that the new
    integrator uses, and who writes the playbook.
- **Impact**: It is not set who admits integrators and on which terms
  ([AV-06](requirements/admission.md#av-06)).
  Under the working assumption in [Q-94](traceability/open-questions.md#q-94),
  the mandate covers the service provider and its services. An integrator hired
  for one service cannot request the data sets of another service.
- **Follow-up**: Mandate scope ([Q-94](traceability/open-questions.md#q-94)),
  admission governance ([Q-74](traceability/open-questions.md#q-74)),
  and a change log for admissions
  ([REQ-123](requirements/admission.md#req-123)) remain open.
- **Related**: [F-73](traceability/findings-closed.md#f-73) (closed),
  [REQ-106](requirements/consent.md#req-106),
  [Q-12](traceability/answered-questions.md#q-12).

### R19: LDV gaps: citizen view, activity register, ASIP {#r19}

- **Risk**: Each controller logs its own processings in its own logbook
  ([ADR-0026](decisions/0026-ldv-integration.md)). These gaps remain:
    - the citizen view of processings per consent is open
      ([P-13](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/))
    - the register of processing activities is open
      ([Q-08](traceability/open-questions.md#q-08))
    - the local `dpl.gbo.*` extension is not agreed
      ([Q-72](traceability/open-questions.md#q-72))
    - LDV records by the ASIP are open
    - no pointer leads from the ADL to the consent logbook
      ([Q-25](traceability/open-questions.md#q-25))
    - the consent register does not see which source uses which consent,
      because the PDP checks a status list
      ([ADR-0051](decisions/0051-client-proof-per-source-status-list.md))
    - no retention, access model, or tamper evidence exists for the ADL
      the logbooks, and the FSC transaction logs
      ([REQ-32](requirements/logging-audit.md#req-32)).
- **Impact**: A citizen cannot see QTSP verifications. A chain read
  stops at a party that does not log under LDV
  ([F-68](traceability/findings.md#f-68)).
- **Follow-up**: The open points of
  [ADR-0026](decisions/0026-ldv-integration.md), and the consumer
  obligation ([AV-02](requirements/admission.md#av-02)).
- **Related**: [REQ-72](requirements/logging-audit.md#req-72),
  [F-64](traceability/findings-closed.md#f-64).

### R20: Onboarding cost for small bronhouders {#r20}

- **Risk**: The cost to connect a source stays high for small
  organizations.
- **Impact**: There is an adoption risk for municipalities and small sources.
- **Follow-up**: [ADR-0027](decisions/0027-onboarding-toolkit.md).

## Accepted technical debt

The design accepts the following technical debt on purpose:

- Monetary amounts in attestations are integers, because the pinned
  wallet stack cannot represent non-integral values
  ([ADR-0017](decisions/0017-gbo-simple-v1.md)).
- Attestations have no nested claims
  ([REQ-78](requirements/eudi-issuance.md#req-78)).
- The design works around three behaviors of OpenFTV v0.1.0: the policy
  language flag, the missing policy-data APIs, and the policy DELETE. A
  DELETE fails on a foreign key to the audit trail, so publication retires
  a policy instead.

## Traceability

- Requirements: [REQ-39](requirements/consent.md#req-39),
  [REQ-45](requirements/eudi-issuance.md#req-45),
  [REQ-59](requirements/logging-audit.md#req-59),
  [REQ-60](requirements/logging-audit.md#req-60),
  [REQ-71](requirements/logging-audit.md#req-71),
  [REQ-74](requirements/authorization.md#req-74),
  [REQ-75](requirements/consent.md#req-75),
  [REQ-76](requirements/consent.md#req-76),
  [REQ-77](requirements/eudi-issuance.md#req-77),
  [REQ-81](requirements/pseudonymization.md#req-81),
  [REQ-83](requirements/asi.md#req-83),
  [REQ-86](requirements/asi.md#req-86),
  [REQ-88](requirements/asi.md#req-88),
  [REQ-106](requirements/consent.md#req-106),
  [REQ-109](requirements/consent.md#req-109),
  [REQ-110](requirements/admission.md#req-110)
- Findings: [F-52](traceability/findings.md#f-52) (open),
  [F-54](traceability/findings.md#f-54) (open),
  [F-70](traceability/findings.md#f-70) (open),
  [F-72](traceability/findings.md#f-72) (open),
  [F-78](traceability/findings.md#f-78) (open),
  [F-79](traceability/findings.md#f-79) (open),
  [F-80](traceability/findings.md#f-80) (open),
  [F-85](traceability/findings.md#f-85) (open),
  [F-86](traceability/findings.md#f-86) (open),
  [F-92](traceability/findings.md#f-92) (open),
  [F-93](traceability/findings.md#f-93) (open),
  [F-94](traceability/findings.md#f-94) (open),
  [F-100](traceability/findings.md#f-100) (open)
- Open questions: [Q-08](traceability/open-questions.md#q-08),
  [Q-13](traceability/open-questions.md#q-13),
  [Q-21](traceability/answered-questions.md#q-21) (answered),
  [Q-29](traceability/open-questions.md#q-29),
  [Q-34](traceability/open-questions.md#q-34),
  [Q-36](traceability/open-questions.md#q-36),
  [Q-40](traceability/open-questions.md#q-40),
  [Q-46](traceability/open-questions.md#q-46),
  [Q-47](traceability/open-questions.md#q-47),
  [Q-49](traceability/open-questions.md#q-49),
  [Q-53](traceability/open-questions.md#q-53),
  [Q-58](traceability/open-questions.md#q-58),
  [Q-75](traceability/open-questions.md#q-75),
  [Q-91](traceability/open-questions.md#q-91),
  [Q-103](traceability/open-questions.md#q-103) (all open unless marked)
