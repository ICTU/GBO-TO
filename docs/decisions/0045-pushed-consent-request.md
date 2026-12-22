# ADR-0045: A consent flow starts with a pushed request over FSC and ends with a code that the consumer exchanges over FSC

- Status: accepted
- Date: 2026-11-23 (updated 2026-12-22: `iss`, both lifetimes, `authorization_details`, and `resource`)
- Satisfies: [S02](https://ictu.github.io/GBO-PSA/main/capabilities/#s02-toestemmingsportaal), [S04](https://ictu.github.io/GBO-PSA/main/capabilities/#s04-organisatie-authenticatie-vertrouwensstelsel)
- Deliberation: [Q-60](../traceability/answered-questions.md#q-60), [Q-44](../traceability/answered-questions.md#q-44), [Q-61](../traceability/open-questions.md#q-61) sub-question 2, [REQ-37](../requirements/consent.md#req-37), [REQ-111](../requirements/consent.md#req-111), and [REQ-119](../requirements/consent.md#req-119)
## Context and problem statement

A consumer sends the citizen to the consent portal to give consent, and
the citizen returns to the consumer with the outcome
([REQ-37](../requirements/consent.md#req-37),
[REQ-119](../requirements/consent.md#req-119)). The name and purpose
that the citizen sees, and the return address, come from the
registration ([REQ-111](../requirements/consent.md#req-111)).

Two questions were open. Must the origin of the request be provable
([Q-60](../traceability/answered-questions.md#q-60))? How does the
consent proof reach the consumer, and which outcomes does the consumer
tell apart ([Q-44](../traceability/answered-questions.md#q-44))? The
earlier design carried the whole request in the URL, through the
browser and the login, and returned the proof in the URL.

## Decision

The flow follows the pattern of OAuth 2.0 with pushed authorization
requests (RFC 9126). The consent facility is the authorization server.

1. The consumer pushes its request over FSC to the consent facility:
   `authorization_details` with the service, return address, `state`, and a
   PKCE challenge with method S256. The FSC peer identity proves which consumer sent
   it.
2. The consent facility checks the request against the registration
   before any citizen sees it, and answers with a short-lived
   `request_uri`.
3. The browser carries only `client_id` and `request_uri` to the start
   page of the consent portal. Only this reference has to survive the
   login.
4. The portal resolves the reference for the logged-in citizen. The
   first citizen who resolves it is bound to it. One decision spends it.
5. The consent facility decides the return. On a given consent, the
   return address carries a one-time `code` and `state`. On a refusal,
   it carries `error=access_denied` and `state`. On an error, it carries
   `error=server_error` and `state`. Every return also carries `iss`, the
   issuer identifier of the consent facility (RFC 9207). The consumer
   refuses a return without `iss`, or with another issuer.
6. The consumer exchanges the code over FSC, with its PKCE verifier and
   one source in `resource` (RFC 8707). It gets the consent proof for that
   source as `access_token` in a token response, with a refresh token. The
   refresh token gives the proofs for the other sources
   ([ADR-0051](0051-client-proof-per-source-status-list.md)). A proof never
   passes through the browser.

The [FAPI 2.0 Security Profile](https://openid.net/specs/fapi-security-profile-2_0-final.html)
limits both lifetimes. The `request_uri` is valid for less than
600 seconds (section 5.3.2.2). The code is valid for at most 60 seconds
(section 5.3.2.1). Within these limits, the values are configuration. The
reference must outlive the login.

### The service in the request

The request names the service in `authorization_details` (RFC 9396). OAuth
has no parameter `service`, and a `scope` cannot hold a purpose or a
period. FAPI 2.0 recommends RFC 9396 if `scope` is not expressive enough.
The consent facility publishes one `type` for DvTP, with these fields:

| Field | Content | Mandatory |
|---|---|---|
| `type` | The identifier of the DvTP type, a URI | yes |
| `service` | One registered service | yes |
| `datatypes` | Scopes of that service. Without it, the request is for all of them | no |
| `valid_until` | An end date, within the maximum validity period of the service ([ADR-0051](0051-client-proof-per-source-status-list.md)) | no |

The facility refuses an unknown type or field with
`invalid_authorization_details`. The request has no `scope` parameter,
because RFC 9396 recommends one form. Version 1.1.0 of the NL GOV OAuth
profile does not mention RFC 9396.

## Considered options

1. A pushed request over FSC and a code exchange over FSC (chosen).
2. The request as parameters in the URL. Nothing proves its origin,
   and the whole request travels through the browser and the login.
3. A signed request object in the URL (RFC 9101). The origin is
   provable without an FSC call. But the long request still travels
   through the browser and the login. Every consumer also needs a
   registered signing key.
4. The portal of the consent facility as the OAuth party of another
   organization, which runs the protocol for consumers. The consent
   facility then depends on that organization for its interface.
5. No redirect: the consumer registers the request, and the citizen
   finds it in the portal. Nothing has to survive the login, but the
   citizen leaves the flow of the consumer.

For the proof, the alternative was the proof in the URL fragment of the
return. A URL has a limited length, and a consent has a proof for each
source.

## Consequences

- The design deviates from a plain OAuth setup in four points. The
  start page belongs to the consent portal, and not to a separate
  authorization endpoint. The consumer authenticates with mutual TLS
  (`tls_client_auth`, RFC 8705), but the Inway ends the TLS connection.
  The consent facility reads the peer from the `Fsc-Authorization` token.
  The token response carries the consent proof as `access_token`.
  The proof is not bound to a key of the consumer, while FAPI 2.0 asks for
  sender-constrained access tokens (section 5.3.2.1). Instead, the PDP
  compares the consumer and the integrator in the proof with the parties
  of the FSC call.
- If the login takes longer than the lifetime of the reference, the
  citizen sees an error page without a return
  ([REQ-126](../requirements/consent.md#req-126)). The consumer must then
  push a new request.
- A consumer that uses one authorization server is not open to a mix-up
  attack. The `iss` parameter protects the consumer that adds a second
  authorization server (RFC 9207).
- The consent facility publishes two FSC services for consumers: the
  pushed request and the token exchange. A consumer needs a server-side
  session to keep `state`, the verifier and the proof
  ([AV-16](../requirements/admission.md#av-16)).
- A code that is used twice is refused, but the consent it gave is not
  revoked. RFC 6749 section 4.1.2 says that the server SHOULD revoke
  the tokens of a reused code. Only the consumer can exchange a code,
  over FSC and with its verifier, so a second use points to an error of
  the consumer. A failed exchange leaves the code usable until it
  expires.
- The consent is recorded at the decision, before the consumer holds
  the proof. A consent can therefore exist that no consumer holds
  ([F-101](../traceability/findings.md#f-101)).
- The confirmation before the return is a time limit
  ([F-102](../traceability/findings.md#f-102)).
- Contract acceptance does not see the service. A party admitted to the
  peer of the consent register can therefore also connect to the consent
  status ([F-100](../traceability/findings.md#f-100)).
- An integrator starts the flow over an FSC delegated connection. The
  `Fsc-Authorization` token names the represented consumer (`sub`) and the
  integrator (`act.sub`), as [REQ-37](../requirements/consent.md#req-37)
  asks. The combination of the two is one OAuth client
  ([ADR-0051](0051-client-proof-per-source-status-list.md)).
- A consumer without an FSC Manager of its own can sign the grant through
  a Signing Service, an FSC extension. The token names it as the consumer
  in the same way.
- A consent can cover more than one source. The consumer gets a separate
  proof for each source
  ([ADR-0051](0051-client-proof-per-source-status-list.md)). A proof has a
  set lifetime, and the refresh token gives a new one
  ([ADR-0047](0047-consent-proof-lifetime.md)).
- The GO (figure 4) shows the earlier redirect with the request in the
  URL. This decision replaces that step.

## Traceability

- Requirements: [REQ-37](../requirements/consent.md#req-37), [REQ-111](../requirements/consent.md#req-111), [REQ-119](../requirements/consent.md#req-119), [REQ-126](../requirements/consent.md#req-126), [REQ-127](../requirements/consent.md#req-127), [AV-16](../requirements/admission.md#av-16)
- Findings: [F-100](../traceability/findings.md#f-100) (open), [F-101](../traceability/findings.md#f-101) (open), [F-102](../traceability/findings.md#f-102) (open)
- Open questions: [Q-44](../traceability/answered-questions.md#q-44) (answered), [Q-60](../traceability/answered-questions.md#q-60) (answered), [Q-61](../traceability/open-questions.md#q-61) (partly answered), [Q-102](../traceability/open-questions.md#q-102) (open)

