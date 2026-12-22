# ADR-0047: Consent proof with a set lifetime and a refresh token per consent

- Status: accepted (assumption: BSNk allows a transformation without the citizen, [Q-91](../traceability/open-questions.md#q-91))
- Date: 2026-12-08 (updated 2026-12-22: accepted, and the client, the proof for each source, and the status list moved to [ADR-0051](0051-client-proof-per-source-status-list.md))
- Satisfies: [S01](https://ictu.github.io/GBO-PSA/main/capabilities/#s01-toestemmingsregistratie), [S03](https://ictu.github.io/GBO-PSA/main/capabilities/#s03-burgeridentificatie-pseudonimisering)
- Amends: [ADR-0032](0032-consent-proof.md) (the expiry of the proof) and [ADR-0005](0005-bsnk-pp.md) (BSNk calls outside the consent moment)
- Deliberation: [ADR-0032](0032-consent-proof.md) (consequence "bearer token"), [R4](../risks.md#r4), [Q-55](../traceability/open-questions.md#q-55), [Q-91](../traceability/open-questions.md#q-91)

## Context and problem statement

In [ADR-0032](0032-consent-proof.md), a consent proof can stay valid until
the consent ends, because `exp` is at most `valid_until`. A consent can run
for months. This has two effects:

- The register must publish the public key of a proof for as long as
  the proof is valid. So a new signing key replaces the old key only when
  the longest consent ends ([Q-55](../traceability/open-questions.md#q-55)).
- The proof is a bearer token. A leaked proof stays usable by its
  consumer until the consent ends ([R4](../risks.md#r4)).

A proof that ends before the consent needs a refresh while the consent
runs, without the citizen. The register keeps the polymorphic identity and
pseudonym, but no encrypted value for each party
([REQ-69](../requirements/pseudonymization.md#req-69)). So every refresh
needs a new transformation, except if the first proof for that source is
still held.

## Decision

### Assumption about BSNk

This decision assumes that BSNk allows a new transformation for a running
consent while the citizen is not logged in. The citizen logged in when they
gave the consent. The BSNk specification asks for an authentication before
a transformation, and does not say how long before
([BSNK-04](../requirements/pseudonymization.md#bsnk-04)). BSNk has not
confirmed the assumption yet ([Q-91](../traceability/open-questions.md#q-91)).

If BSNk does not allow it, only the origin of the encrypted values changes.
The register then signs the values of the previous proof again (option 2).
The lifetime, the refresh token, and
[ADR-0051](0051-client-proof-per-source-status-list.md) stay. After a
revoked key of a source, a new consent is then necessary for that source.

### Lifetime of the proof

- The expiry `exp` is the earlier of two moments: the issue time plus
  the proof lifetime, and `valid_until`.
- `valid_until` stays the end of the consent
  ([REQ-19](../requirements/consent.md#req-19)).
- The proof lifetime is a setting of the register. The starting value is
  30 days.
- The consumer refreshes some days before `exp`. An outage of BSNk or the
  register then does not stop its access.

The lifetime balances load against exposure:

| Subject | Longer lifetime | Shorter lifetime |
|---|---|---|
| Load on the register and BSNk | lower | higher |
| Overlap after a change of the signing key ([Q-55](../traceability/open-questions.md#q-55)) | longer | shorter |
| Overlap after a new key version of a source ([AV-09](../requirements/admission.md#av-09)) | longer | shorter |
| Age of the encrypted values ([Q-103](../traceability/open-questions.md#q-103)) | higher | lower |
| Use of a leaked proof ([R4](../risks.md#r4)) | longer | shorter |

The NL GOV OAuth profile v1.1.0 recommends at most one hour for an access
token, and lets a specific application differ (section 3.4). The FAPI 2.0
Security Profile advises short access tokens (section 6.1). This design
differs because of the load. A revocation works through the status list
([ADR-0051](0051-client-proof-per-source-status-list.md)), so it does not
wait for `exp`.

### Refresh token

- At the code exchange, the consumer gets a refresh token with the first
  proof. The token belongs to one consent.
- The token belongs to the client that exchanged the code: the combination
  of the consumer and its integrator, if there is one. The facility takes
  both from the FSC grant.
- The register keeps only a hash of the token and the client. The token
  does not rotate. It is valid until the consent ends or is revoked.
- The [FAPI 2.0 Security Profile](https://openid.net/specs/fapi-security-profile-2_0-final.html)
  excludes routine rotation (section 5.3.2.1). The NL GOV OAuth profile
  v1.1.0 recommends a lifetime of at most 24 hours, and lets a specific
  application differ (section 3.4). This design differs, because a consent
  can run for months.

### Refresh

The consumer sends the refresh token over FSC to the token endpoint, with
the grant type `refresh_token` (RFC 6749, section 6). The request also has
its `client_id`, and the source in `resource` (RFC 8707). It authenticates
with mutual TLS (`tls_client_auth`, RFC 8705) and sends no
`client_assertion`. Mutual TLS already authenticates the client, and binds
the refresh token to it (RFC 8705, section 7.1). The NL GOV OAuth profile
v1.1.0 asks for a signed `client_assertion` (section 3.1.9). This
deviation is a point for Logius
([Q-102](../traceability/open-questions.md#q-102)).

The consent facility then does three steps:

1. The register checks the token, the client, the status of the consent,
   and `valid_until`. The facility checks that the consumer and the
   integrator are active, and that the mandate and the service are in
   force. The register answers with the consent, without an encrypted value.
   If the facility still holds the first proof for the source, it returns
   that proof and skips the other steps.
2. The facility has BSNk transform the stored polymorphic identity and
   pseudonym for the source in `resource`
   ([BSNK-04](../requirements/pseudonymization.md#bsnk-04),
   [BSNK-12](../requirements/pseudonymization.md#bsnk-12)). It records
   the transformation in the processing log
   ([REQ-72](../requirements/logging-audit.md#req-72)).
3. The register checks the token and the consent again. It signs a new
   proof for that source over the new values, and records the
   signing in the processing log. Without a record, it signs no proof.

A refresh gives a proof for one source. For a consent with three sources,
the consumer sends three refreshes with the same refresh token. The
facility refuses a refresh as follows:

| Situation | Error code |
|---|---|
| Unknown token, another client, or a consent that is revoked or ended | `invalid_grant` |
| The mandate or the service ended | `invalid_grant` |
| The consumer or the integrator is suspended | `unauthorized_client`. The refresh token works again after the suspension |
| The consent does not cover the source | `invalid_target` (RFC 8707) |

If BSNk or the register does not answer, the answer is HTTP 503. The
consumer then keeps its proof until `exp` and tries again.

## Considered options

1. A proof with a set lifetime, and a refresh with a new transformation
   (chosen).
2. A proof with a set lifetime, and a refresh that signs the values of the previous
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
7. A proof that lives for minutes, with a refresh and without a status
   list. The lifetime then limits the delay of a revocation. Every consent
   in use needs a refresh and a transformation every few minutes.

Options 2 and 3 need the previous proof from the consumer, because the
register keeps no encrypted values. Option 2 is the fallback if the
assumption about BSNk is wrong. If BSNk allows a transformation only
sparingly, a longer proof lifetime lowers the volume.

## Consequences

- After a key replacement, no proof with the old key is valid longer than
  one proof lifetime ([Q-55](../traceability/open-questions.md#q-55)).
- A leaked proof is usable for one proof lifetime at most. The refresh
  token becomes the long-lived secret. The consumer or its integrator keeps
  it secret, and refreshes only with its own FSC identity
  ([AV-18](../requirements/admission.md#av-18), [R4](../risks.md#r4)).
- A refresh uses the current BSN Authorization List and the current key
  version of each source
  ([BSNK-06](../requirements/pseudonymization.md#bsnk-06),
  [BSNK-08](../requirements/pseudonymization.md#bsnk-08)). The parties
  stay those of the consent. A source that joins later still needs a new
  consent ([F-78](../traceability/findings.md#f-78)).
- BSNk is in the refresh path, but not in the query path. If BSNk does not
  answer until `exp`, the consumer loses access until BSNk is back.
- The consumer learns of a revocation or of the end of a consent at its
  next refresh.
- The token endpoint gets the refresh grant. This changes the interface
  for the consumer.

These points are open:

- Does BSNk confirm the assumption, and at which volume
  ([Q-91](../traceability/open-questions.md#q-91))?
- Which limits does BSNk set on the age of the values, the overlap of
  keys, and the volume after a key change
  ([Q-103](../traceability/open-questions.md#q-103))?
- Where is the signing key, and how is it retired
  ([Q-55](../traceability/open-questions.md#q-55))?

## Traceability

- Requirements: [REQ-19](../requirements/consent.md#req-19), [REQ-23](../requirements/consent.md#req-23), [REQ-69](../requirements/pseudonymization.md#req-69), [REQ-72](../requirements/logging-audit.md#req-72), [AV-09](../requirements/admission.md#av-09), [AV-18](../requirements/admission.md#av-18), [BSNK-04](../requirements/pseudonymization.md#bsnk-04), [BSNK-06](../requirements/pseudonymization.md#bsnk-06), [BSNK-08](../requirements/pseudonymization.md#bsnk-08), [BSNK-12](../requirements/pseudonymization.md#bsnk-12)
- Findings: [F-78](../traceability/findings.md#f-78) (open)
- Open questions: [Q-55](../traceability/open-questions.md#q-55) (open), [Q-91](../traceability/open-questions.md#q-91) (open), [Q-102](../traceability/open-questions.md#q-102) (open), [Q-103](../traceability/open-questions.md#q-103) (open)
