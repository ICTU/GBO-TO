# ADR-0047: Short-lived consent proof with a refresh per consent

- Status: proposed (waits for [Q-91](../traceability/open-questions.md#q-91))
- Date: 2026-12-08
- Satisfies: [S01](https://ictu.github.io/GBO-PSA/main/capabilities/#s01-toestemmingsregistratie), [S03](https://ictu.github.io/GBO-PSA/main/capabilities/#s03-burgeridentificatie-pseudonimisering), [S05](https://ictu.github.io/GBO-PSA/main/capabilities/#s05-autorisatie)
- Amends: [ADR-0032](0032-consent-proof.md) (the expiry of the proof)
- Deliberation: [ADR-0032](0032-consent-proof.md) (consequence "bearer token"), [R4](../risks.md#r4), [Q-55](../traceability/open-questions.md#q-55), [Q-91](../traceability/open-questions.md#q-91)

## Context and problem statement

In [ADR-0032](0032-consent-proof.md), the expiry `exp` of the consent
proof is equal to `valid_until`. A consent can run for months. This has
two effects:

- The register must publish the public key of a proof for as long as
  the proof is valid. So a new signing key replaces the old key only when
  the longest consent ends ([Q-55](../traceability/open-questions.md#q-55)).
- The proof is a bearer token. A leaked proof stays usable by its
  consumer until the consent ends ([R4](../risks.md#r4)).

Revocation is not the problem. The PDP asks the status of the consent at
every request ([REQ-14](../requirements/consent.md#req-14)).

A shorter proof needs a refresh while the consent runs, without the
citizen. The register keeps the polymorphic identity and pseudonym, but
no encrypted value for each party
([REQ-69](../requirements/pseudonymization.md#req-69)). So a refresh
needs new values.

## Proposed decision

### Lifetime of the proof

- The expiry `exp` is the earlier of two moments: the issue time plus
  the proof lifetime, and `valid_until`.
- `valid_until` stays the end of the consent
  ([REQ-19](../requirements/consent.md#req-19)).
- The proof lifetime is a setting of the register. Its value is open
  ([Q-47](../traceability/open-questions.md#q-47),
  [Q-91](../traceability/open-questions.md#q-91)).

### Refresh token

- At the code exchange, the consumer gets a refresh token with the first
  proof. The token belongs to one consent.
- The token belongs to the FSC peer that exchanged the code. The binding
  uses the peer that the Inway authenticated.
- The register keeps only a hash of the token and the peer. The token
  does not rotate. It is valid until the consent ends or is revoked.
- The [FAPI 2.0 Security Profile](https://openid.net/specs/fapi-security-profile-2_0-final.html)
  excludes routine rotation (section 5.3.2.1). The NL GOV OAuth profile
  v1.1.0 recommends a lifetime of at most 24 hours, and lets a specific
  application differ (section 3.4). This design differs, because a consent
  can run for months.

### Refresh

The consumer sends the refresh token over FSC to the token endpoint, with
the grant type `refresh_token` (RFC 6749, section 6). It authenticates
with mutual TLS (`tls_client_auth`, RFC 8705) and sends no
`client_assertion`. Mutual TLS already authenticates the client, and binds
the refresh token to it (RFC 8705, section 7.1). The NL GOV OAuth profile
v1.1.0 asks for a signed `client_assertion` (section 3.1.9). This
deviation is a point for Logius
([Q-102](../traceability/open-questions.md#q-102)).

The consent facility then does three steps:

1. The register checks the token, the peer, the status of the consent,
   and `valid_until`. It answers with the consent, without an encrypted
   value.
2. The facility has BSNk transform the stored polymorphic identity and
   pseudonym for the sources of the consent
   ([BSNK-04](../requirements/pseudonymization.md#bsnk-04),
   [BSNK-12](../requirements/pseudonymization.md#bsnk-12)). It records
   the transformation in the processing log
   ([REQ-72](../requirements/logging-audit.md#req-72)).
3. The register checks the token and the consent again. It signs a new
   proof of the same consent over the new values, and records the
   signing in the processing log. Without a record, it signs no proof.

A refresh covers the whole consent. The facility refuses a refresh with
`invalid_grant` for an unknown token, another peer, or a consent that is
revoked or ended. If BSNk or the register does not answer, the answer is
`server_error`. The consumer then keeps its proof until `exp` and tries
again.

## Considered options

1. A short proof, and a refresh with a new transformation (proposed).
2. A short proof, and a refresh that signs the values of the previous
   proof again. The consumer sends its previous proof, and there is no
   BSNk call. The register must keep its old public keys until the
   longest consent ends. The values stay fixed for the whole consent
   ([F-78](../traceability/findings.md#f-78)).
3. A combination of options 1 and 2. The register signs the previous
   values again, and transforms only when the key version of a source or
   the BSN Authorization List changed. This option has the conditions of
   option 2.
4. A proof that is valid until the consent ends, as in ADR-0032. A new
   signing key takes months, and a leaked proof stays usable.
5. A proof bound to the FSC identity of the consumer with proof of
   possession, without a short lifetime. This stops use of a leaked proof
   by another party. It does not make a key replacement faster.
6. The register keeps the encrypted values for each party and signs them
   again. This conflicts with
   [REQ-69](../requirements/pseudonymization.md#req-69).

Options 2 and 3 are the answers to Q-91 if BSNk does not allow a
transformation without the citizen, or allows it only sparingly.

## Consequences

- After a key replacement, no proof with the old key is valid longer than
  one proof lifetime ([Q-55](../traceability/open-questions.md#q-55)).
- A leaked proof is usable for one proof lifetime at most. The refresh
  token becomes the long-lived secret. The consumer keeps it secret and
  refreshes only with its own FSC identity
  ([AV-18](../requirements/admission.md#av-18), [R4](../risks.md#r4)).
- A refresh uses the current BSN Authorization List and the current key
  version of each source
  ([BSNK-06](../requirements/pseudonymization.md#bsnk-06),
  [BSNK-08](../requirements/pseudonymization.md#bsnk-08)). The parties
  stay those of the consent. A source that joins later still needs a new
  consent ([F-78](../traceability/findings.md#f-78)).
- BSNk is in the refresh path, but not in the query path.
  [ADR-0005](0005-bsnk-pp.md) calls BSNk only at consent time. If BSNk
  does not answer, a consumer loses access one proof lifetime later,
  until BSNk is back.
- The consumer learns of a revocation or of the end of a consent at its
  next refresh. The PDP still denies at the first request after a
  revocation ([REQ-14](../requirements/consent.md#req-14)).
- The token endpoint gets the refresh grant. This changes the interface
  for the consumer.
- The refresh token belongs to the FSC peer, also when an integrator acts
  for a provider. How that relates to a change of integrator is open
  ([Q-46](../traceability/open-questions.md#q-46)).

These points are open:

- Does BSNk allow a transformation without the citizen, and at which
  volume ([Q-91](../traceability/open-questions.md#q-91))?
- Which limits does BSNk set on the age of the values, the overlap of
  keys, and the volume after a key change
  ([Q-103](../traceability/open-questions.md#q-103))?
- What is the proof lifetime
  ([Q-47](../traceability/open-questions.md#q-47))?
- Where is the signing key, and how is it retired
  ([Q-55](../traceability/open-questions.md#q-55))?

When Q-91 has an answer, this ADR becomes accepted with option 1 or
option 3, or option 2 replaces it.

## Traceability

- Requirements: [REQ-14](../requirements/consent.md#req-14), [REQ-19](../requirements/consent.md#req-19), [REQ-23](../requirements/consent.md#req-23), [REQ-69](../requirements/pseudonymization.md#req-69), [REQ-72](../requirements/logging-audit.md#req-72), [AV-18](../requirements/admission.md#av-18), [BSNK-04](../requirements/pseudonymization.md#bsnk-04), [BSNK-06](../requirements/pseudonymization.md#bsnk-06), [BSNK-08](../requirements/pseudonymization.md#bsnk-08), [BSNK-12](../requirements/pseudonymization.md#bsnk-12)
- Findings: [F-78](../traceability/findings.md#f-78) (open)
- Open questions: [Q-46](../traceability/open-questions.md#q-46) (open), [Q-47](../traceability/open-questions.md#q-47) (open), [Q-55](../traceability/open-questions.md#q-55) (open), [Q-91](../traceability/open-questions.md#q-91) (open), [Q-102](../traceability/open-questions.md#q-102) (open), [Q-103](../traceability/open-questions.md#q-103) (open)
