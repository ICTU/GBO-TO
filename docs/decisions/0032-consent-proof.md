# ADR-0032: The consent proof: signed, a value per source, a placeholder in the query, status online over FSC, verified in policy

- Status: accepted
- Date: 2026-11-02 (updated 2026-12-08: `exp` at most `valid_until`, and updated 2026-12-22: a proof for each source with a set lifetime, the service and the integrator in the proof, and the status from a status list, and updated 2026-12-29: the proof travels in the `Authorization` header)
- Satisfies: [S01](https://ictu.github.io/GBO-PSA/main/capabilities/#s01-toestemmingsregistratie), [S03](https://ictu.github.io/GBO-PSA/main/capabilities/#s03-burgeridentificatie-pseudonimisering), [S05](https://ictu.github.io/GBO-PSA/main/capabilities/#s05-autorisatie), [P-01](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/), [P-04](https://ictu.github.io/GBO-PSA/main/architectuurprincipes/)
- Supersedes: [ADR-0007](0007-consent-signed-token.md)
- Amended by: [ADR-0047](0047-consent-proof-lifetime.md) (the expiry of the proof) and [ADR-0051](0051-client-proof-per-source-status-list.md) (the claims, the audience, and the status check)
- Deliberation: [REQ-68](../requirements/consent.md#req-68), [REQ-79](../requirements/pseudonymization.md#req-79), [REQ-80](../requirements/pseudonymization.md#req-80), [F-44](../traceability/findings-closed.md#f-44), [F-61](../traceability/findings-closed.md#f-61)

## Context and problem statement

In DvTP, the consent of the citizen is the access basis. The PDP at the
source must establish three facts itself
([REQ-68](../requirements/consent.md#req-68)):

- The consent comes from the consent register (toestemmingsregister) and is unchanged.
- The consent is bound to this consumer, this data set, and this
  citizen.
- The consent is valid at the time of the request. A revocation must work
  within the propagation time
  ([REQ-75](../requirements/consent.md#req-75)).

The consumer must not hold a citizen identifier
([REQ-20](../requirements/pseudonymization.md#req-20)). The consumer
also must not choose the subject of its question
([REQ-79](../requirements/pseudonymization.md#req-79)). BSNk asks for an
authentication of the citizen before a transformation
([BSNK-04](../requirements/pseudonymization.md#bsnk-04)), and the citizen
is absent at query time. For this reason, a value that a source needs must
exist before the query. The value travels with the proof.

## Decision

Two later decisions replace parts of this decision. The text of this
section includes their changes:

- [ADR-0047](0047-consent-proof-lifetime.md) replaces the expiry. In the
  first form of this decision, a proof was valid until the consent ended.
- [ADR-0051](0051-client-proof-per-source-status-list.md) replaces the
  claims, the audience, and the status check. The first form had one proof
  for all sources, and a status call to the register at every request. The
  title of this ADR still names that call.

### The proof

When the citizen gives consent, the consent register signs a JWT for each
source. At each refresh, it signs a new JWT for one source
([ADR-0047](0047-consent-proof-lifetime.md)). The JWT has these properties:

- The algorithm is ES256. The header has `typ=gbo-consent+jwt` and
  `kid`. The public keys are in the JWKS of the register.
- The general claims are `consent_id`, `valid_until`, `iss`, `iat`, `nbf`,
  `exp`, and `jti`. The `aud` is the source, and no other source.
- The `exp` is the earlier of two moments: the issue time plus the proof
  lifetime, and `valid_until`. The starting value of the lifetime is
  30 days.
- The parties are in `client_id` and `azp` (the client),
  `dienstverlener_oin` (the consumer), and `act.sub` (the integrator, if
  there is one). The `dienstverlener_oin` is the represented party
  ([ADR-0034](0034-integrator-delegation.md)).
- The service and the scopes are in `authorization_details`, with only the
  part for that source. This claim replaces `scopes` and `scope_entries`.
- The proof refers to its position in the status list of the register.
- The `encrypted_subject` claim holds a `pseudonym` (VP) for that source.
  If the source is on the BSN authorization list, it also holds an
  `identity` (VI) for that source. Each value carries its
  `key_set_version`. Only that source can read the value
  ([REQ-80](../requirements/pseudonymization.md#req-80)).

The proof holds no PI and no BSN. If a proof has no pseudonym for its
source, the register refuses it.

### The consumer

The consumer sends the proof for that source unchanged as
`Authorization: Bearer`
([AV-05](../requirements/admission.md#av-05)). It is the only place where
the PDP and the source gateway read the proof. The FSC access token has its
own header, `Fsc-Authorization`, so the two do not collide.

The consent facility gives the proof as `access_token`
([ADR-0045](0045-pushed-consent-request.md)). For an access token, the NL
GOV OAuth profile v1.1.0 (section 4.2) says that a protected resource MUST
accept this header (RFC 6750, section 2.1). A standard OAuth client can
thus call a source.

In its query, the consumer names the citizen only with a placeholder:

- `consent:identity` for a BSN API.
- `consent:pseudonym` for a source-pseudonym API.

Each rule lists the placeholders that it accepts. If the query has a
literal value, or a placeholder without a verified proof, the PDP denies
(`CONSTRAINT_MISMATCH`).

### The PDP policy verifies the proof itself

The request mapper only maps ([ADR-0013](0013-pdp-request-mapper.md)).
`consent.rego` does these steps per evaluation:

1. It verifies the ES256 signature against the JWKS of the register. The
   policy keeps the JWKS as long as its copy of the status list. On an
   unknown `kid`, the policy fetches the JWKS again.
2. It verifies the claims in Rego, with 30 seconds of clock skew. It
   compares the consumer and the integrator in the proof with the parties
   of the FSC call.
3. Only after that, it reads the position of the proof in the copy of the
   status list at the PDP. This step makes no call to the register.

The PDP fetches the signed status list at a set interval. This call goes
over FSC, through the Outway of the PDP, to the Inway of the register (FSC
service `consent-status`). One list covers all sources, and it names nobody
([ADR-0051](0051-client-proof-per-source-status-list.md)).

The copy of the status list has a maximum age, and the keys have the same
maximum age. Every failure maps to its own reason code:

- `CONSENT_SIGNATURE_INVALID`
- `CONSENT_TOKEN_EXPIRED`
- `CONSENT_KEYS_UNAVAILABLE`
- `CONSENT_CONTEXT_INVALID`
- `CONSENT_ACTOR_MISMATCH`: the FSC call has another consumer or another
  integrator than the proof
- `CONSENT_STATUS_UNAVAILABLE`: there is no copy of the status list, or the
  copy is too old
- `CONSENT_WITHDRAWN`: the position in the status list is invalid
- `PARTY_NOT_ACTIVE`: the position in the status list is suspended

The code `CONSENT_NOT_FOUND` of the first form does not occur, because the
proof refers to a position in the list.

The policy ignores a `pip.consent` in the input.

### After an allow

After an allow, the source gateway takes its value from the proof.
The gateway decrypts the value with its own keys and replaces the
placeholder ([ADR-0033](0033-gateway-decrypts-after-allow.md)).

## Considered options

1. A signed proof (chosen). The first form of this decision asked the
   status online at every request.
   [ADR-0051](0051-client-proof-per-source-status-list.md) replaces that
   part with option 3.
2. Only a consent ID, and the PDP looks up the content at the register
   ([ADR-0006](0006-consent-register-as-pip.md)). The register becomes
   the only source of the evidence. The consumer presents nothing that
   the PDP can verify.
3. A status list that the PDP fetches periodically. A revocation takes
   effect only after the next fetch. The first form of this decision
   required a deny on the next request, so it did not choose this option.
   [ADR-0051](0051-client-proof-per-source-status-list.md) chooses it for
   the status, and accepts the delay.
4. A verifiable credential or presentation. This is a wallet format for
   a server-to-server proof. It adds a holder role that the consumer
   does not have.
5. A PI in the query, and a BSNk call at the PEP or the source
   ([ADR-0010](0010-pep-bsn-resolution.md),
   [ADR-0007](0007-consent-signed-token.md)). The PI belongs to the
   requester only ([BSNK-03](../requirements/pseudonymization.md#bsnk-03)).
   BSNk asks for an authentication of the citizen before a transformation
   ([BSNK-04](../requirements/pseudonymization.md#bsnk-04)), and the
   citizen is absent at query time.
6. Consent verification in the Go request mapper (an earlier prototype). FTV
   puts attribute retrieval inside the PDP. With verification in the
   mapper, the decision rests on facts that the policy did not establish
   ([REQ-18](../requirements/authorization.md#req-18)).

For the header, there were two alternatives:

- A header of GBO's own, `X-GBO-Consent-Token`. This was the first form of
  this decision. It deviates from the NL GOV OAuth profile, and every
  consumer must build it separately.
- Both headers. RFC 6750 (section 2) does not allow a client to send a
  token in two ways. The PDP and the source gateway then also need the same
  rule for which header goes first. If they differ, the gateway uses a proof
  that the PDP did not verify.

## Consequences

- The `Authorization` header of a request to a source is reserved for the
  consent proof. The PDP treats every Bearer token as a consent token
  ([ADR-0031](0031-regime-from-evidence.md)).
- Freshness is asymmetric on purpose
  ([F-61](../traceability/findings-closed.md#f-61)). The basis travels as a
  proof. The status comes from a list that the PDP fetches at a set
  interval. A revocation takes effect within the propagation time
  ([REQ-75](../requirements/consent.md#req-75)). The value of that time is
  open ([Q-47](../traceability/open-questions.md#q-47)).
- The register is not in the query path. If it does not answer, the PDP
  continues with its copy of the status list until that copy is too old.
- The register gives the list only to an FSC peer that its Inway
  authenticated. [REQ-76](../requirements/consent.md#req-76) limits a
  status to the PDP of a source of that service. It is open whether REQ-76
  must change for one list for all sources.
- The register does not see which source uses which consent. This removes
  information from the audit ([F-68](../traceability/findings.md#f-68)).
- A replay from (input, policy, data) is not possible. The records do not
  hold the copy of the status list that the PDP used. The engine copies the
  resolved consent into its response for the console log. The ADL
  carries only `{allow, reason}` ([F-72](../traceability/findings.md#f-72),
  [ADR-0036](0036-adl-decision-record.md)).
- The PDP verifies that the subject comes from the proof. The PDP does
  not verify who the subject is ([F-77](../traceability/findings.md#f-77)).
  One request names one subject. No policy can depend on the identity of
  the subject.
- The parties of a consent are fixed at consent
  ([F-78](../traceability/findings.md#f-78)). A source that joins later
  needs a new consent. The key version, the BSN authorization, and the form
  are fixed for one proof. A refresh gives a proof with the current ones
  ([ADR-0047](0047-consent-proof-lifetime.md)). A source with new keys keeps
  its old keys for one proof lifetime
  ([AV-09](../requirements/admission.md#av-09)). The proof has no version.
- The proof is a bearer token. The binding to the consumer and the
  integrator stops use by another party, but it does not stop replay by the
  same party. A leaked proof is usable for one proof lifetime at most. The
  refresh token becomes the long-lived secret
  ([ADR-0047](0047-consent-proof-lifetime.md)). Production needs a
  proof-of-possession binding to the FSC identity
  ([Risks and technical debt](../risks.md)).
- The consumer holds no citizen identifier
  ([F-76](../traceability/findings.md#f-76)). What the consumer records
  about "this person" hangs on the consent ID. A pseudonym for the
  consumer itself is open ([Q-01](../traceability/open-questions.md#q-01)).

These points are open:

- Where does the signing key live, and how does it rotate
  ([Q-55](../traceability/open-questions.md#q-55))?
- Which grant does a new integrator use for a running consent, and who
  writes the migration playbook
  ([Q-46](../traceability/open-questions.md#q-46))?
- Who sets the validity period
  ([Q-13](../traceability/open-questions.md#q-13))?
- Does BSNk confirm that it allows a new transformation to refresh a
  running consent, while the citizen is not logged in
  ([Q-91](../traceability/open-questions.md#q-91))?

Two earlier open points have an answer in
[ADR-0051](0051-client-proof-per-source-status-list.md):

- The proof binds the service, and with it the purpose
  ([Q-69](../traceability/answered-questions.md#q-69)).
- The proof names the integrator.

The design came in five steps:

1. A consent PIP through a PEP pre-fetch.
2. A signed, actor-bound proof.
3. An encrypted value per source and a placeholder.
4. A proof for each source with a set lifetime, and a status list.
5. The proof as a Bearer token in the `Authorization` header.

## Traceability

- Requirements: [REQ-68](../requirements/consent.md#req-68), [REQ-75](../requirements/consent.md#req-75), [REQ-76](../requirements/consent.md#req-76), [REQ-14](../requirements/consent.md#req-14), [REQ-18](../requirements/authorization.md#req-18), [REQ-19](../requirements/consent.md#req-19), [REQ-20](../requirements/pseudonymization.md#req-20), [REQ-21](../requirements/pseudonymization.md#req-21), [REQ-79](../requirements/pseudonymization.md#req-79), [REQ-80](../requirements/pseudonymization.md#req-80), [REQ-82](../requirements/pseudonymization.md#req-82), [AV-05](../requirements/admission.md#av-05), [BSNK-03](../requirements/pseudonymization.md#bsnk-03), [BSNK-04](../requirements/pseudonymization.md#bsnk-04)
- Findings: [F-44](../traceability/findings-closed.md#f-44) (closed), [F-61](../traceability/findings-closed.md#f-61) (closed), [F-68](../traceability/findings.md#f-68) (open), [F-72](../traceability/findings.md#f-72) (open), [F-76](../traceability/findings.md#f-76) (open), [F-77](../traceability/findings.md#f-77) (open), [F-78](../traceability/findings.md#f-78) (open)
- Open questions: [Q-05](../traceability/answered-questions.md#q-05) (answered), [Q-13](../traceability/open-questions.md#q-13) (open), [Q-46](../traceability/open-questions.md#q-46) (partly answered), [Q-47](../traceability/open-questions.md#q-47) (open), [Q-55](../traceability/open-questions.md#q-55) (open), [Q-69](../traceability/answered-questions.md#q-69) (answered), [Q-91](../traceability/open-questions.md#q-91) (open), [Q-102](../traceability/open-questions.md#q-102) (open)
