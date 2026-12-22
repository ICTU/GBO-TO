# ADR-0047: Consent proof with a set lifetime, a refresh token per consent, and a status list

- Status: proposed (waits for [Q-91](../traceability/open-questions.md#q-91))
- Date: 2026-12-08
- Satisfies: [S01](https://ictu.github.io/GBO-PSA/main/capabilities/#s01-toestemmingsregistratie), [S03](https://ictu.github.io/GBO-PSA/main/capabilities/#s03-burgeridentificatie-pseudonimisering), [S05](https://ictu.github.io/GBO-PSA/main/capabilities/#s05-autorisatie)
- Amends: [ADR-0032](0032-consent-proof.md) (the claims, the audience, and the expiry of the proof, and the status check), [ADR-0034](0034-integrator-delegation.md) (the mandate check at each request), [ADR-0015](0015-contract-acceptance-by-policy.md) (the data for contract acceptance), and [ADR-0005](0005-bsnk-pp.md) (BSNk calls outside the consent moment)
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

The PDP asks the register for the status of the consent at every request.
So the register is a dependency of every DvTP decision
([R10](../risks.md#r10)). A proof that lives for minutes does not remove
that load. Every consent in use then needs a refresh every few minutes, at
the register and at BSNk.

A proof that ends before the consent needs a refresh while the consent
runs, without the citizen. The register keeps the polymorphic identity and
pseudonym, but no encrypted value for each party
([REQ-69](../requirements/pseudonymization.md#req-69)). So every refresh
needs a new transformation, except if the first proof for that source is
still held.

## Proposed decision

### Client and parties

- An OAuth client is one combination of a consumer and an integrator, if
  there is one. The `client_id` stays the same if services change. It is a
  UUID version 7 (RFC 9562) without a meaning, because the browser of the
  citizen shows it.
- The registration links the client to one or more services. A service is a
  use case with its purpose, for example the purchase of a house. Each
  service resolves into data sets, and these are the OAuth scopes.
- A scope names a data set at a source, in the form
  `<source>:<data set>:<part>` ([glossary](../glossary.md)). Examples are
  `bd:ib:2025` and `duo:studieschuld`, which has no part. One service can
  hold scopes of more than one source, as FR-38 asks. The citizen gives one
  consent for them.
- The source publishes its scopes
  ([ADR-0016](0016-source-owned-metadata.md)). A scope for a year is
  published as the pattern `bd:ib:<year>` with the allowed years.
- Who owns a service with scopes of several sources is not decided yet. The
  working assumption is that the management organization registers the
  services.
- The registration of a service holds its maximum validity period
  ([Q-13](../traceability/open-questions.md#q-13)).
- A request names one service, in `authorization_details`
  ([ADR-0045](0045-pushed-consent-request.md)). The consent facility
  refuses a service or a data set that is not registered for the client.
- The consent facility takes the parties from the FSC grant. The delegator
  is the consumer, and the delegatee is the integrator. Without a
  delegation, the calling peer is the consumer.
- The proof names the client (`client_id`, and `azp` for the NL GOV
  profile), the consumer (`dienstverlener_oin`), the integrator
  (`act.sub`), and the service. The service and the scopes are in
  `authorization_details`, with only the part for that source (RFC 9396,
  section 9.1). The claim `sub` of an access token stands for the citizen
  (RFC 9068), so it does not hold the consumer.
- The PDP compares the consumer and the integrator with the parties of the
  FSC call. If they differ, the PDP denies.

Thus the PDP can tell the purpose from the proof
([Q-69](../traceability/open-questions.md#q-69)).

### One proof for each source

- A consent can cover more than one source. The citizen gives one consent,
  and the consumer gets one refresh token for it.
- The consumer gets a separate proof for each source. It names the source
  in the `resource` parameter of a token request (RFC 8707). The code gives
  the proof for one source, and the refresh token gives the others.
- The proof has that source as `aud`. It holds the scopes and the encrypted
  values of that source only. So a source does not see which other sources
  the consent covers.
- The consent facility makes the first proof for every source at the
  decision, while the citizen is logged in. It holds these proofs until the
  consumer fetches them, for a set maximum of some minutes. After that, the
  consumer gets the proof with a refresh. This is a limited exception to
  [REQ-69](../requirements/pseudonymization.md#req-69).
- The value of `resource` is a URI with the OIN of the source. Its form is
  open.

RFC 9700 recommends an access token for one resource server (section 2.3).
[ADR-0038](0038-asi-data-service-per-source.md) makes the same choice for
the ASI. FR-38 speaks of one proof for all sources. This design has one
consent and one refresh token, and differs on the proof.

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
differs because of the load. A revocation works through the status list,
so it does not wait for `exp`.

### Status list

- The register publishes one signed status list for all sources (Token
  Status List, `draft-ietf-oauth-status-list`). The proof refers to its
  place in the list.
- The list names nobody. It holds one status for each position, and no
  citizen, consumer, or consent. The register chooses the positions at
  random. Apart from the register, only a party that has seen the proof
  knows its position.
- Only the PDP of a source can fetch the list.
  [REQ-76](../requirements/consent.md#req-76) limits a status to a source
  that offers the service of the consent. With one list, every PDP gets the
  status of all positions. Whether REQ-76 must change for this is not
  decided yet.
- The PDP fetches the list over FSC at a set interval, and checks every
  request against its own copy. If the copy is too old, the PDP denies.
- A change takes effect within the propagation time of
  [REQ-75](../requirements/consent.md#req-75). Its value is open
  ([Q-47](../traceability/open-questions.md#q-47)).

The list gives the status of the proof. The consent facility derives that
status from everything that the proof depends on:

| Event | Status of the proof | Refresh |
|---|---|---|
| The citizen revokes the consent | invalid | refused |
| The consumer or the integrator is suspended | suspended | refused until the suspension ends |
| The mandate of the integrator ends | invalid | refused |
| A service ends for the client | invalid, only for that service | refused |
| BSNk revokes a key version of a source | invalid, only for that source | gives a new proof with new values |

A suspension changes the status of the proof. The consent does not change,
as [REQ-110](../requirements/admission.md#req-110) asks.

For a data request, the PDP then does not read the admission register. Only
the consent facility reads it. This works because the proof names the
integrator.

### Contract acceptance

A source accepts an FSC contract before the first proof exists, so the
status list does not cover it. The consent facility publishes a second
signed list for each source, the client list. It holds the active clients
with a scope at that source: the consumer, the integrator if there is one,
and the scopes. The PDP fetches it in the same way as the status list.

The FSC Manager gives the contract policy the peer IDs and the grant types
([ADR-0015](0015-contract-acceptance-by-policy.md)). The policy accepts the
contract if the list holds a client with the same parties. The reason codes
stay the same:

| Reason code | Refuses when |
|---|---|
| `PARTY_NOT_IN_REGISTRY` | No client names this party |
| `PARTY_NOT_ACTIVE` | The client is suspended |
| `SOURCE_NOT_ALLOWED` | The client has no scope at this source |
| `DELEGATION_NOT_REGISTERED` | No client combines this consumer and this integrator |

A contract belongs to the parties and one FSC service of a source. So a
client needs one contract for each source that its services use.

The client list covers DvTP only. The issuance facility and the ASIP have
an agreement with the source outside FSC, and the FSC contract follows
from that agreement. The contract policy checks these parties on a
separate route, against the actor lists of the EUDI rules
(`designated_issuers` and `asip`). Their data requests already use these
lists ([ADR-0031](0031-regime-from-evidence.md)). No party can be on an
actor list and on the client list
([REQ-74](../requirements/authorization.md#req-74)). The source holds both
lists, so its policy can check this.

### Change of integrator

A consent belongs to the consumer, so it survives a change of integrator.
A proof and a refresh token belong to the client, so the new integrator
needs its own. The citizen does not consent again. A migration has these
steps:

1. The consumer registers the new integrator for the same services, with the
   end date of the old one. This creates a new client.
2. The consumer, the new integrator, and each source sign new FSC
   contracts. The consent facility does the same.
3. The consumer gives the new integrator the `consent_id` of each running
   consent.
4. The new integrator requests a refresh token and a proof for each
   consent. The consent facility checks the consumer, the service, and the
   status of the consent. It then has BSNk transform the values.
5. Until the end date, both clients work. After it, the proofs of the old
   client are invalid, and the facility refuses its refresh tokens.

The consent facility records the migration
([REQ-123](../requirements/admission.md#req-123)). The consumer must keep
each `consent_id` itself, so that it does not depend on the old integrator.
If the old integrator is suspended, there is no overlap. The access then
stops until step 4 is complete.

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

1. A proof with a set lifetime, a refresh with a new transformation, and a
   status list (proposed).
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
8. One proof for all sources of the consent. Each source then sees the
   scopes of the others, and a revoked key at one source stops the proof
   at every source.
9. A status list for each source. This fits
   [REQ-76](../requirements/consent.md#req-76) as it is, but the register
   must publish and sign many lists.

Options 2 and 3 need the previous proof from the consumer, because the
register keeps no encrypted values. This design does not choose them. If
BSNk allows a transformation only sparingly, a longer proof lifetime
lowers the volume.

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
- BSNk is in the refresh path, but not in the query path.
  [ADR-0005](0005-bsnk-pp.md) calls BSNk only at consent time. If BSNk
  does not answer until `exp`, the consumer loses access until BSNk is
  back.
- The consent register is not in the query path. If the register does not answer,
  the PDP continues with its copy of the status list until that copy is
  too old.
- The register does not see which source uses which consent. This helps
  privacy, and it removes information from the audit
  ([F-68](../traceability/findings.md#f-68)).
- The consumer learns of a revocation or of the end of a consent at its
  next refresh. The PDP denies within the propagation time
  ([REQ-14](../requirements/consent.md#req-14)).
- The status list has a delay. The GO says that a revocation has direct
  effect, and FR-17 criterion 4 asks the same. PSA S01 asks for the
  current status at the time of the request. This is a deviation.
- The token endpoint gets the refresh grant. This changes the interface
  for the consumer.
- The refresh token belongs to one client, and the consent belongs to the
  consumer. A change of integrator needs a migration
  ([Q-46](../traceability/open-questions.md#q-46)).

These points are open:

- Does BSNk allow a transformation without the citizen, and at which
  volume ([Q-91](../traceability/open-questions.md#q-91))?
- Which limits does BSNk set on the age of the values, the overlap of
  keys, and the volume after a key change
  ([Q-103](../traceability/open-questions.md#q-103))?
- Do the owners of the GO, the PSA, and FR-DvTP accept a set propagation
  time as "direct effect"?
- Which grant does the new integrator use in a migration, and who writes
  the migration playbook ([Q-46](../traceability/open-questions.md#q-46))?
- What is the propagation time of the status list
  ([Q-47](../traceability/open-questions.md#q-47))?
- Where is the signing key, and how is it retired
  ([Q-55](../traceability/open-questions.md#q-55))?

If BSNk allows the transformation, this ADR can become accepted. If BSNk
does not allow it, option 4 remains.

## Traceability

- Requirements: [REQ-14](../requirements/consent.md#req-14), [REQ-19](../requirements/consent.md#req-19), [REQ-23](../requirements/consent.md#req-23), [REQ-69](../requirements/pseudonymization.md#req-69), [REQ-72](../requirements/logging-audit.md#req-72), [REQ-74](../requirements/authorization.md#req-74), [REQ-75](../requirements/consent.md#req-75), [REQ-76](../requirements/consent.md#req-76), [REQ-110](../requirements/admission.md#req-110), [REQ-123](../requirements/admission.md#req-123), [AV-09](../requirements/admission.md#av-09), [AV-18](../requirements/admission.md#av-18), [BSNK-04](../requirements/pseudonymization.md#bsnk-04), [BSNK-06](../requirements/pseudonymization.md#bsnk-06), [BSNK-08](../requirements/pseudonymization.md#bsnk-08), [BSNK-12](../requirements/pseudonymization.md#bsnk-12)
- Findings: [F-68](../traceability/findings.md#f-68) (open), [F-78](../traceability/findings.md#f-78) (open)
- Open questions: [Q-13](../traceability/open-questions.md#q-13) (open), [Q-46](../traceability/open-questions.md#q-46) (open), [Q-47](../traceability/open-questions.md#q-47) (open), [Q-55](../traceability/open-questions.md#q-55) (open), [Q-69](../traceability/open-questions.md#q-69) (open), [Q-91](../traceability/open-questions.md#q-91) (open), [Q-95](../traceability/open-questions.md#q-95) (open), [Q-102](../traceability/open-questions.md#q-102) (open), [Q-103](../traceability/open-questions.md#q-103) (open)
