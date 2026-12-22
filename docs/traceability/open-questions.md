# Open questions

An open question is a question that the design cannot settle on its own.
It needs a decision by the PSA, by a system forum (G5, Logius, the
standards bodies), a legal assessment, or a choice by the team. This TO
uses the working assumption until the forum decides the question. An
architecture decision that waits for a question has the status
*proposed* in the [decision log](../decisions/index.md).

Each open question is a
[GitHub issue](https://github.com/ICTU/GBO-TO/issues?q=is%3Aissue+label%3Aquestion)
with the label `question`. The issue holds the forum, the options, the
working assumption and the links, and the discussion until the decision.
This page keeps the number, the status and a short summary of each
question, so that links from other pages keep working. When the forum
decides a question, the answer goes into the TO (a requirement, a
decision or the [answered questions](answered-questions.md)), and the
issue closes.

A question has one of four status values: *open*, *partly answered*,
*answered*, or *closed*. The register never reuses a question number. A
renumbered question keeps a history line with its old number.

### Q-01: Which pseudonym form does the system use? {#q-01}

- **Status**: partly answered

PSA P-04 asks that a consumer without a statutory power gets a citizen
identity that nobody can link outside its context. It is a legal question whether a private
consumer without a public task can connect to BSNk as a recipient. It is
also open whether an encrypted identity that the consumer cannot decrypt
counts as a processing of the BSN. The answer decides how the consumer
logs the citizen, gives access, and recognizes one citizen across
consents. The working assumption is that the consumer gets no pseudonym.
Each source has its own consent proof, with an encrypted value that only
that source decrypts.

Forum, options, working assumption and links: [issue #21](https://github.com/ICTU/GBO-TO/issues/21).

### Q-08: What belongs in the LDV (processing log), and who holds the retention duty? {#q-08}

- **Status**: open

GBO builds and runs three components: the consent register
(toestemmingsregister), the EUDI adapter, and the issuance server. Each
component records its own processings in an LDV logbook, and the PDP
records every decision in the ADL. Nobody decided how long these records
stay, or who can read them. That is a legal and supervision decision,
and retention is harder because an ADL record needs its sources to stay
available. The working assumption keeps separate stores and a read-only
role for the ADL. Retention and tamper evidence have no working
assumption.

Forum, options, working assumption and links: [issue #22](https://github.com/ICTU/GBO-TO/issues/22).

### Q-13: Who sets the validity period of a consent? {#q-13}

- **Status**: open

The functional requirements give each service a default validity period
from the service catalog and let the citizen adjust it within bounds. It
is open whether the citizen really must be able to change the period,
and within which bounds. The registration of a service holds its maximum
period ([ADR-0051](../decisions/0051-client-proof-per-source-status-list.md)),
but nobody decided who sets it. The choice is a policy and UX question under
the GDPR, which a prototype can show but cannot decide.

Forum, options, working assumption and links: [issue #23](https://github.com/ICTU/GBO-TO/issues/23).

### Q-14: Query enforcement model: how does the PDP model fields, recursion, and arguments? {#q-14}

- **Status**: open

The PSA speaks of pre-registered, selective data requests, and the GO
says that the service catalog holds the permitted requests per
application. The question is whether queries are fixed per application,
or whether a consumer can write its own queries within a schema that the
source publishes. The answer decides how rich the catalog gets and how
close GBO stays to iWlz (the data exchange of the Dutch Long-term Care Act). The working assumption rejects fixed queries
for DvTP, so the consumer writes its own query and the PDP decides every
field against an allowlist. If the field list is uncertain, the PDP
denies the request.

Forum, options, working assumption and links: [issue #24](https://github.com/ICTU/GBO-TO/issues/24).

### Q-17: EUDI issuance architecture: who owns the issuance server and the adapter? {#q-17}

- **Status**: open

GBO offers a central, optional facility that issues attestations for the
EUDI Wallet, and each bronhouder stays responsible for its attestations.
Can the facility hold the seal key of a bronhouder, or must it call a
signing facility under control of the bronhouder? It is also open who
holds the qualified seal certificate, which names the authentic source,
and the status-list certificate. Key custody and certificate holding are
legal and governance decisions. The working assumption is one issuance
server with a certificate set per source. Key custody has no working
assumption.

Forum, options, working assumption and links: [issue #25](https://github.com/ICTU/GBO-TO/issues/25).

### Q-18: EUDI flow security: phishing, certificate management, data processing in the adapter, PID verification {#q-18}

- **Status**: open

Can a bronhouder identify a citizen with a BSN from a verified EUDI
Wallet PID, with the legal status of a BSN from DigiD? If so, the chain
must show how the verified disclosure binds to the source query. This is
a national legal question, because eIDAS does not name the BSN and the
member state decides on the number. In the working assumption, the
issuance server verifies the PID but passes only plain attributes to the
adapter, without an authenticated callback. So nothing in the chain
binds the BSN of the source query to a verified PID.

Forum, options, working assumption and links: [issue #26](https://github.com/ICTU/GBO-TO/issues/26).

### Q-25: How can a reader find the step from the decision at the source to the consent log? {#q-25}

- **Status**: open

The PDP of a source checks a consent status in its own copy of the status
list. So the consent register does not see that check
([ADR-0051](../decisions/0051-client-proof-per-source-status-list.md)). The
register logs its own processings, such as the grant and the revocation of
a consent. The PDP writes only an ADL decision record, and the ADL has no
field that points to another LDV logbook. A reader who follows the standard
links therefore cannot get from the decision to the consent log.

The question is how the ADL record can point there, and the answer needs
Logius or a design choice. The working assumption accepts the gap. A search
on the trace ID of a data request finds no record at the register.

Forum, options, working assumption and links: [issue #27](https://github.com/ICTU/GBO-TO/issues/27).

### Q-26: Can the consent facility become a recognized BSNk party, and in which role? {#q-26}

- **Status**: open

In the design, the consent facility fetches an encrypted identity or
pseudonym per party from BSNk. BSNk serves only recognized parties, such
as means issuers and authorization services, and a consent facility is
none of these. The minister of BZK decides on recognition and its role.
Several practical points are open too, such as how the service
recognizes a citizen at a later login and how it gets the
Autorisatielijst BSN. The working assumption is that MijnOverheid passes
the BSN, and the service derives its own pseudonym under which it stores
the encrypted values.

Forum, options, working assumption and links: [issue #28](https://github.com/ICTU/GBO-TO/issues/28).

### Q-27: Under what does a consumer without an identifier name the data subject in its processing log? {#q-27}

- **Status**: open

The consent proof carries the citizen only in values that sources can
read, so the consumer has no identifier for its LDV processing log. It
is open whether LDV accepts a reference to the legal basis as the data
subject. It is also open whether citizen access through the consents
meets the GDPR. In the working assumption, the consumer logs under the
consent ID. That ID is no pseudonym, so one citizen with two consents
shows as two data subjects.

Forum, options, working assumption and links: [issue #29](https://github.com/ICTU/GBO-TO/issues/29).

### Q-28: Who designates the PuB-EAA issuer and the ASI intermediary of the Netherlands, and who supervises? {#q-28}

- **Status**: open

A bronhouder can issue a PuB-EAA itself, or a public body that the
member state designates issues it on behalf of bronhouders. For
verification of attributes by QTSPs, the law also names a designated
intermediary. The question is whether the Netherlands designates GBO or
the management organization for one or both roles, and who supervises
PuB-EAA issuance. In the working assumption, the bronhouder is the
PuB-EAA provider and GBO runs the technical issuance facility. For
verification, the working assumption is the intermediary model, but
nobody designated GBO.

Forum, options, working assumption and links: [issue #30](https://github.com/ICTU/GBO-TO/issues/30).

### Q-29: Is there a legal basis to verify attributes for private QTSPs, and does the ASI return the value on a match? {#q-29}

- **Status**: open

eIDAS lets a QTSP verify attributes at a source in accordance with Union
or national law, so the regulation creates no legal basis itself. From
January 1, 2027, the ASI can return the stored value on a match with
variation, which is more than a yes or no. An ETSI requirement makes
that value mandatory for fuzzy matching, which contradicts the optional
rule. It is open which Dutch legal basis applies, and whether the GBO
ASI does fuzzy matching and returns the value. In the working
assumption, the ASI reports a match with variation but does not return
the stored value ([REQ-85](../requirements/asi.md#req-85)).

Forum, options, working assumption and links: [issue #31](https://github.com/ICTU/GBO-TO/issues/31).

### Q-30: On which trust list are PuB-EAA issuers: LoTE or the trusted lists? {#q-30}

- **Status**: open

Wallets and relying parties check the seal of a GBO attestation against
a trust list, and that list also goes into the attestation schema. The
Commission keeps and publishes the list of PuB-EAA providers. The ARF
and TS2 put PuB-EAA providers on a List of Trusted Entities. One
sentence in TS11 names the trusted lists. The working assumption is a
List of Trusted Entities, and the question stays open for the conflict
in TS11.

Forum, options, working assumption and links: [issue #32](https://github.com/ICTU/GBO-TO/issues/32).

### Q-31: Who registers the Dutch verification points in the catalogue of attributes? {#q-31}

- **Status**: open

The member state asks the EU to include its verification points in the
catalogue of attributes, which tells a QTSP how to use them. Each record
can carry a national code that tells Dutch sources apart if more than
one source delivers the same attribute. The question is who registers
the Dutch attributes and verification points, and who sets that national
coding scheme. Both are assignments that BZK makes. There is no working
assumption, and nothing is registered in the EU catalogue yet.

Forum, options, working assumption and links: [issue #33](https://github.com/ICTU/GBO-TO/issues/33).

### Q-32: In which format does an ASIP seal the verification result, so a QTSP can validate every ASIP the same way? {#q-32}

- **Status**: open

From January 1, 2027, every ASI verification result carries a seal, but
no rule fixes its format. A QTSP that verifies in several member states
must then implement the format of each ASIP separately. The question is
whether ETSI or an implementing act will fix a seal profile, or else
whether the Netherlands fixes one format for its ASIPs. In the working
assumption, the ASIP seals the response body with a detached JWS in a
header ([ADR-0041](../decisions/0041-asi-seal-format.md), proposed). A
QTSP must then implement that format.

Forum, options, working assumption and links: [issue #34](https://github.com/ICTU/GBO-TO/issues/34).

### Q-33: Does the Netherlands impose per-attribute authorization for ASI requests under art. 9(5)? {#q-33}

- **Status**: open

Under the ETSI standard, a QTSP gets a token per operation, and that
token is valid for every attribute while it lasts. The implementing
regulation lets a member state add controls, such as a binding of the
token to the attributes that the citizen came for. Such a binding limits
what a QTSP can request, but a QTSP that implements only ETSI fails on
it. The question is whether the Netherlands imposes this authorization
per attribute. In the working assumption, the binding is optional on
request of the QTSP ([REQ-103](../requirements/asi.md#req-103),
[ADR-0042](../decisions/0042-asi-attribute-token-binding.md), proposed).

Forum, options, working assumption and links: [issue #35](https://github.com/ICTU/GBO-TO/issues/35).

### Q-34: What happens to admitted QTSPs if the register is unreachable during a re-check, and how often is it checked? {#q-34}

- **Status**: open

The authorization server of the ASI checks the right of each registered
QTSP again at regular intervals in the register of relying parties. No
source says how often, or what happens when the register is unreachable.
With fail-open, a QTSP whose right was revoked during an outage stays
active, and with fail-closed, all QTSPs lose access. That trade-off
between availability and timely exclusion is a management and risk
choice. The working assumption is fail-open with a check every hour, and
the server refuses a new registration while the register is unreachable.

Forum, options, working assumption and links: [issue #36](https://github.com/ICTU/GBO-TO/issues/36).

### Q-35: Which identifier links a QTSP's access certificate to its register entry? {#q-35}

- **Status**: open

A QTSP registers at the ASI with a statement that it seals with its
certificate and that points to its entry in the register. The
authorization server must check that the entry belongs to the
certificate holder, so that no QTSP can present the entry of another.
Candidate identifiers are the EUID, the organization identifier with the
KvK number, and the OIN. The question is which identifier the
certificate and the entry share, and who sets it. In the working
assumption, the organization identifier of the certificate must equal
one of the identifiers of the entry.

Forum, options, working assumption and links: [issue #37](https://github.com/ICTU/GBO-TO/issues/37).

### Q-36: Which identification means does a Dutch ASI authorization server accept, and where does the identification data come from? {#q-36}

- **Status**: open

The ASI authorization server must identify the citizen, with the EUDI
Wallet or another procedure under the ETSI identity proofing standard.
It is open whether a Dutch server accepts the wallet, DigiD, or both.
DigiD gives only a BSN, so it is also open whether the server can fetch
the missing data from the BRP. In the working assumption, the server
accepts both, and the token carries more data after a wallet login than
after DigiD. An identification without a BSN gives no token
([REQ-86](../requirements/asi.md#req-86)), which excludes foreign PIDs.
It is also open whether a PID with an unknown or revoked status can
identify the citizen.

Forum, options, working assumption and links: [issue #38](https://github.com/ICTU/GBO-TO/issues/38).

### Q-37: What is GBO's role in the ASI: designated intermediary, technical supplier to bronhouders, or authentic source itself? {#q-37}

- **Status**: open

GBO builds one ASIP for several authentic sources, and the law allows an
ASIP to be the source itself or a designated intermediary. The question
is whether GBO becomes that designated intermediary, stays a technical
supplier to each bronhouder, or becomes an authentic source itself.
The role decides who seals the result and who answers for the
correctness of the data. The working assumption is the intermediary
model, which the GBO team saw as likely on October 14, 2026.

Forum, options, working assumption and links: [issue #39](https://github.com/ICTU/GBO-TO/issues/39).

### Q-38: How does an authentic source connect to the ASIP: by code, by configuration, or by a description it publishes itself? {#q-38}

- **Status**: partly answered

The ASIP must turn a verification request into a query on the source.
One part is answered: the bronhouder manages the link between an
attribute and its own schema, in the metadata that it publishes. The
ASIP derives one query per request from that description. Still open is
how many sources must connect and how fast, which is a management
choice. The GBO team estimates that code fits fewer than about ten
sources, and configuration or a published description fits tens of
sources.

Forum, options, working assumption and links: [issue #40](https://github.com/ICTU/GBO-TO/issues/40).

### Q-39: How does a data service contract name the authorization server, so a QTSP finds every ASIP the same way? {#q-39}

- **Status**: open

A QTSP finds a data service through the Discover Interface, and the
record points to an OpenAPI contract. The ETSI standard requires that
this contract names the OAuth authorization server, but OpenAPI has no
field for it. The question is whether ETSI will fix a way, or whether
the Netherlands sets one for its ASIPs. Without one shared way, a QTSP
cannot find every ASIP the same way. In the working assumption, the ASIP
uses its own extension `x-oauth-authorization-server` in the security
scheme ([REQ-100](../requirements/asi.md#req-100)), which a QTSP from
elsewhere does not know.

Forum, options, working assumption and links: [issue #41](https://github.com/ICTU/GBO-TO/issues/41).

### Q-40: Must the citizen logging in at the QTSP provably be the same as the one logging in at the source's authorization server, and who checks? {#q-40}

- **Status**: open

The QTSP and the authorization server of the source each identify the
citizen, and no specification links the two identifications. The
question is whether the Netherlands requires that both are the same
person. If so, the source side can check it in the verification request,
or the authorization server can check it at login. It is also open
whether the QTSP can rely on the identification by the authorization
server. In the working assumption, the QTSP identifies the citizen itself with
wallet data and no BSN.

Forum, options, working assumption and links: [issue #42](https://github.com/ICTU/GBO-TO/issues/42).

### Q-41: What happens to the tokens of a QTSP whose right is revoked? {#q-41}

- **Status**: open

The authorization server checks the right of each QTSP again at
intervals, but the ETSI standard says nothing about tokens that it
already issued. The ASIP validates a token itself and does not ask the
authorization server. The question is whether a QTSP can use its token
after revocation until it expires, or whether the ASIP must learn of the
revocation. How fast a revocation takes effect is a management and risk
choice. In the working assumption, the server deactivates the client,
and issued tokens stay valid until they expire, at most 10 minutes.

Forum, options, working assumption and links: [issue #43](https://github.com/ICTU/GBO-TO/issues/43).

### Q-42: When is a consent "retrieved", and how does the register learn that? {#q-42}

- **Status**: open

The functional requirements ask the consent register to record
whether and when a source first retrieved data under a consent. The
register sees no delivery. With the status list, it also sees no use of a
consent ([ADR-0051](../decisions/0051-client-proof-per-source-status-list.md)).
So the question is how it learns of one.

It is also open whether retrieved means a delivery or a use of the
consent. Each option changes what a source must build, from nothing to
an extra interface (koppelvlak) to the register. Until a decision, the
overview shows only Active, Expired, and Revoked
([REQ-38](../requirements/consent.md#req-38)).

Forum, options, working assumption and links: [issue #44](https://github.com/ICTU/GBO-TO/issues/44).

### Q-43: For what purpose is a citizen's refusal recorded, and in which form? {#q-43}

- **Status**: partly answered

The functional requirements say that a refusal is recorded, but not
where, what, or for whom. The purpose decides the form: a refusal in the
citizen overview, a count per consumer as an abuse signal, or only a log
line. A record under the citizen is personal data and needs a retention
period. One point is answered: closing the window is no refusal, and
nothing happens then. The return names the outcome refusal
([REQ-122](../requirements/consent.md#req-122)). Whether and where the
refusal is recorded has no working assumption.

Forum, options, working assumption and links: [issue #45](https://github.com/ICTU/GBO-TO/issues/45).

### Q-45: Does the consent facility enforce the minimal mandatory set, and who decides which sets are mandatory? {#q-45}

- **Status**: open

The functional requirements keep the minimal mandatory set always on,
but no source says whether the consent facility enforces it. It is also
open who decides which sets are mandatory, and what happens when a
consent lacks the mandatory set. The choice affects the service catalog
and the initiation request of the consumer. If the consent facility
enforces the set, both the UI and the backend enforce it. There is no
working assumption.

Forum, options, working assumption and links: [issue #47](https://github.com/ICTU/GBO-TO/issues/47).

### Q-46: Is the integrator in the consent proof, or only in the register? {#q-46}

- **Status**: partly answered

An integrator acts on behalf of a consumer, with a mandate in the
admission register. One part is answered: the consent proof names the
integrator
([ADR-0051](../decisions/0051-client-proof-per-source-status-list.md)). The
consent facility takes the consumer and the integrator from the FSC grant,
as delegator and delegatee. The PDP compares both with the parties of the
FSC call, so only that integrator can use the proof.

Still open is the migration to another integrator. A consent belongs to the
consumer, so it can move without the citizen. A proof and a refresh token
belong to the combination of consumer and integrator, so a new integrator
needs its own. It is open which grant the new integrator uses to get them,
and who writes the playbook for the migration.

Forum, options, working assumption and links: [issue #48](https://github.com/ICTU/GBO-TO/issues/48).

### Q-47: Which volumes must the chain handle, at start and later? {#q-47}

- **Status**: open

The chain needs volume figures for the consent register, the status
list, and the BSNk link, at start and after a few years. The figures
are citizens with a consent, new consents per day, refreshes per day, and
PDPs that fetch the status list. They matter because the status list grows
with the number of proofs
([ADR-0051](../decisions/0051-client-proof-per-source-status-list.md)).
Every consent and every refresh also costs a BSNk transformation per source
([ADR-0047](../decisions/0047-consent-proof-lifetime.md)). Who supplies the
estimate is open, and no figures exist.

The propagation time of the status list is open too. It is the longest time
between a revocation or a suspension and the first deny
([REQ-75](../requirements/consent.md#req-75)). It follows from the interval
at which a PDP fetches the list, and from the maximum age of its copy. An
earlier design asked the register at every request. One prototype
measurement of that query gave 14.5 ms at the median and 82 ms at most.

Forum, options, working assumption and links: [issue #49](https://github.com/ICTU/GBO-TO/issues/49).

### Q-48: Does the register record when a consent was revoked? {#q-48}

- **Status**: open

The functional requirements ask for status insight for the citizen and
for a revocation that takes effect immediately. The question is whether
the consent register keeps the moment of revocation with the
consent, or whether the LDV log is enough. With the moment in the
register, the overview can show it, and otherwise the portal must read the
log. The status list gives no moment. It is a choice about access and
evidence.
In the working assumption, the register keeps only active or revoked,
and the moment is in the LDV record of the change.

Forum, options, working assumption and links: [issue #50](https://github.com/ICTU/GBO-TO/issues/50).

### Q-49: Are the consent register and the consent portal backend one system, and who is the BSNk participant? {#q-49}

- **Status**: open

The PSA describes the consent register and the consent portal
as capabilities and leaves their setup open. The question is whether the
register and the portal backend become one system or two, and which
party is the BSNk participant. The answer matters because a polymorphic
value must not leave the party that requested it. With two systems at
different parties, the register cannot store those values, and citizen
recognition needs another route. In the working assumption
([route D](../requirements/pseudonymization.md#route-d)), the register
derives the reference and asks BSNk for the values. Whether register and
backend stay two systems is open.

Forum, options, working assumption and links: [issue #51](https://github.com/ICTU/GBO-TO/issues/51).

### Q-50: How does the consent portal backend inside MijnOverheid get the verified citizen identity? {#q-50}

- **Status**: open

The citizen logs in at MijnOverheid. Whether the backend of the consent
portal runs inside MijnOverheid is open ([Q-61](#q-61)). The question is which evidence of
that login MijnOverheid can give to the backend, and how the backend
checks it. This matters because the backend must take the citizen
identity from a validated login assertion and never from client input.
MijnOverheid can pass a signed token, pass the BSN over an authenticated
channel, or pass the BSN encrypted for BSNk. There is no working assumption.

Forum, options, working assumption and links: [issue #52](https://github.com/ICTU/GBO-TO/issues/52).

### Q-51: Must it be provable which information the citizen saw when giving consent? {#q-51}

- **Status**: open

When a citizen gives consent, the portal backend requires an
acknowledgment that the citizen saw the information. The question is
whether it must also be provable afterwards what that information was,
and where that evidence is kept. This matters because consent must be
informed and provable, and the GDPR requires that the controller can
show the consent. The existence of a consent proves the acknowledgment,
but it does not show the text. Without extra evidence, only a versioned
catalog can show what the citizen saw, and nobody has decided this.

Forum, options, working assumption and links: [issue #53](https://github.com/ICTU/GBO-TO/issues/53).

### Q-52: In which format does the citizen export the overview of consents? {#q-52}

- **Status**: open

The citizen can export the overview of consents. The question is which
format the export uses, and whether GBO follows what MijnOverheid uses
for export elsewhere. The requirement says "csv or pdf", which can mean
both formats or only one of them. The content is fixed: what the
overview shows, without the BSN or the name of the citizen. There is no
working assumption for the format.

Forum, options, working assumption and links: [issue #54](https://github.com/ICTU/GBO-TO/issues/54).

### Q-53: Within which time and by which mechanism does suspension of a consumer take effect? {#q-53}

- **Status**: open

When a consumer is suspended or terminated, it must lose its access in
time. For DvTP, the mechanism is the status list. The consent facility sets
the proofs of a suspended consumer to suspended, and the PDP denies with
`PARTY_NOT_ACTIVE`
([ADR-0051](../decisions/0051-client-proof-per-source-status-list.md)). A
suspended client also gets no new FSC contract and no refresh.

Still open is how fast this must work, because the propagation time has no
value ([Q-47](#q-47)). It is also open who revokes the FSC contract: the
source or the management organization. An expired or revoked consumer
certificate must block access immediately, but FSC checks revocation through
a cache. Another open point is whether the citizen overview must show a
consent at a suspended consumer as something other than Active.

Forum, options, working assumption and links: [issue #55](https://github.com/ICTU/GBO-TO/issues/55).

### Q-54: Which durability and recovery requirements apply to the register storage? {#q-54}

- **Status**: open

The consent register is the only place that holds the consents and
the polymorphic values of a citizen. The question is which storage RINIS
offers, and which requirements apply for durability, acceptable loss,
recovery time and consistency after recovery. This matters because the
consumer still holds valid proofs when a consent is lost. The register then
refuses every refresh, and cannot publish a correct status for those proofs.
If RINIS offers Postgres as a platform service, Postgres is the obvious
choice.

Forum, options, working assumption and links: [issue #56](https://github.com/ICTU/GBO-TO/issues/56).

### Q-55: Where is the signing key of the consent proof, and how is it rotated and retired? {#q-55}

- **Status**: open

The consent register signs every consent proof, and the PDPs of the
sources verify it with a public key. The question is where the signing
key is stored, how it rotates, and how it is revoked after a leak. It is
also open how the PDPs get the public keys. This matters because whoever
has the key can make proofs for every citizen and every consumer.

A proof is valid for one proof lifetime at most, with a starting value of
30 days ([ADR-0047](../decisions/0047-consent-proof-lifetime.md)). So after
a key replacement, the register publishes the old public key for that time,
and does not wait for the longest consent. The register also signs the
status list
([ADR-0051](../decisions/0051-client-proof-per-source-status-list.md)).

Forum, options, working assumption and links: [issue #57](https://github.com/ICTU/GBO-TO/issues/57).

### Q-56: How do citizen references follow a rotation of the portal HMAC key? {#q-56}

- **Status**: open

The consent portal recognizes a citizen by an HMAC of the BSN under a
secret key, and the register stores consents under that reference. With
a new key, the same BSN gives a different reference, so the portal no
longer finds the existing consents. The register cannot move them
itself, because it sees no BSN. The question is how often the key
rotates and how existing consents stay findable after a rotation. The
design uses one key and has no migration, so a new key hides older
consents.

Forum, options, working assumption and links: [issue #58](https://github.com/ICTU/GBO-TO/issues/58).

### Q-57: Which protection do the stored polymorphic values get? {#q-57}

- **Status**: open

For each citizen, the consent register keeps the polymorphic
identity and pseudonym of the first activation. From these values, BSNk
makes an encrypted identity or an encrypted pseudonym for every party.
As a result, a party that has the values and can call the portal can
have values made for every source. The question is which protection the
values get: encryption with a key outside the database, access control
only, or both.

Forum, options, working assumption and links: [issue #59](https://github.com/ICTU/GBO-TO/issues/59).

### Q-58: Must the register authenticate the consent portal backend, or is network isolation enough? {#q-58}

- **Status**: open

The consent portal backend is the only caller that creates, reads and
revokes consents in the consent register. The question is whether the
register must authenticate that backend, for example with mTLS or over
FSC, or whether network isolation is enough. This matters because a
party that reaches the register directly can create or revoke consents
for every citizen. Network isolation alone requires that the register
and the backend run at one participant, in one environment. The PDPs fetch
the status list from a separate listener, over FSC.

Forum, options, working assumption and links: [issue #60](https://github.com/ICTU/GBO-TO/issues/60).

### Q-59: Which security requirements apply to the portal UI inside MijnOverheid? {#q-59}

- **Status**: open

GBO builds the UI of the consent portal inside MijnOverheid. The
question is which security requirements apply to that UI, and which of
them MijnOverheid already imposes. Examples are a content security
policy, session management and protection against open redirects. The
return to the consumer is a redirect, so the portal must check the
return address.

Forum, options, working assumption and links: [issue #61](https://github.com/ICTU/GBO-TO/issues/61).

### Q-61: What must MijnOverheid deliver or allow for the portal UI and the link to the consent facility? {#q-61}

- **Status**: partly answered

GBO builds the UI of the consent portal as a contribution to the
MijnOverheid code base. Several requirements therefore depend on what
MijnOverheid delivers or allows. This question collects the points
without a question of their own, so that one meeting can discuss them
all. They include the interface to the portal backend, the redirect
protocol, the request context across the login, and ownership of the UI.
Others are accessibility, house style, the switch to the apps, and
delegation. The redirect protocol
(sub-question 2) is answered by
[ADR-0045](../decisions/0045-pushed-consent-request.md), and the request
context across the login is a short reference.

The proposal for the interface is a route in MijnOverheid. It passes the
calls of the portal UI to the consent facility, through an FSC Outway of
MijnOverheid. MijnOverheid adds the verified identity of the citizen
([Q-50](#q-50)). The portal backend is then a part of the consent facility,
outside MijnOverheid ([Q-49](#q-49)). MijnOverheid must confirm this.

Forum, options, working assumption and links: [issue #63](https://github.com/ICTU/GBO-TO/issues/63).

### Q-62: What must the management organization record or deliver for the consent process? {#q-62}

- **Status**: open

Several parts of the consent screen and the overview depend on data or
processes of the management organization. This question collects them in
one place. They are the validity limits per service, the privacy officer
per consumer, the voluntariness text, the owner of the texts, and the
support contact. The incident processes for a failure of BSNk,
MijnOverheid or the register, and for a compromised key, are also open.

Forum, options, working assumption and links: [issue #64](https://github.com/ICTU/GBO-TO/issues/64).

### Q-63: How long are consents, polymorphic values and citizen references kept? {#q-63}

- **Status**: open

The consent register keeps a record per consent, and the polymorphic
values per citizen under a reference. The question is how long it keeps
expired or revoked consents, the values of a citizen without a running
consent, and empty references. It is also open how long the citizen sees
old consents, and whether the citizen can ask to delete them. Retention
and deletion must follow legal and audit requirements, so this is a
legal decision.

Forum, options, working assumption and links: [issue #65](https://github.com/ICTU/GBO-TO/issues/65).

### Q-64: Must a Dutch ASIP also offer clause 6.2 (ISO 15000) besides clause 6.1, and with it deferred responses? {#q-64}

- **Status**: open

ETSI TS 119 478 lets an ASIP choose between clause 6.1 (HTTP and OAuth)
and clause 6.2 (ISO 15000). Only clause 6.2 has a deferred response, for
a source that cannot answer immediately. The question is whether a Dutch
ASIP must also offer clause 6.2, and whether such slow sources exist. If
so, it is open whether clause 6.2 can run over the eDelivery of the
Basisinrichting OOTS. The working assumption is clause 6.1 only, which
is synchronous.

Forum, options, working assumption and links: [issue #66](https://github.com/ICTU/GBO-TO/issues/66).

### Q-65: Must the ASI support requests on behalf of another person (representation)? {#q-65}

- **Status**: open

With a mandate request, a QTSP asks the ASI for attributes of a subject
while another person acts on behalf of that subject. ETSI makes support
optional and leaves the details out of the specification. The question
is whether the ASI must support such requests, and if so, whether the
authorization server or the ASIP checks the evidence of representation.
Support needs a legal basis, a source for the representation and an
agreement on who checks it. The working assumption is no support, and
the ASI answers such a request with status 501.

Forum, options, working assumption and links: [issue #67](https://github.com/ICTU/GBO-TO/issues/67).

### Q-66: Which security profile does the authorization server of a Dutch ASIP get? {#q-66}

- **Status**: open

ETSI lets the authorization server of an ASIP choose its client
authentication (mTLS, private_key_jwt or both) and its token binding
(mTLS or DPoP). It also leaves open whether the server fully follows
FAPI 2.0 with PAR. The question is which profile the Dutch ASIP picks. A
profile stricter than ETSI excludes QTSPs that implement only ETSI, and
a QTSP that serves several member states must support every variant.
The working assumption is `private_key_jwt`
([REQ-88](../requirements/asi.md#req-88)) and DPoP
([REQ-86](../requirements/asi.md#req-86)). Whether the server requires
PAR has no working assumption.

Forum, options, working assumption and links: [issue #68](https://github.com/ICTU/GBO-TO/issues/68).

### Q-67: How do Dutch data services get into the Discover Interface, and who registers them? {#q-67}

- **Status**: open

A QTSP uses the Discover Interface to find, per attribute, the data
service that verifies it. ETSI intends this interface for the OOTS
common services of the European Commission, such as the Data Service
Directory. No document describes how a Dutch ASIP registers its data
services there, or whether this goes through the Basisinrichting OOTS.
The question is where QTSPs find the Dutch data services, and who
registers them. In the working assumption, the ASIP publishes the
records itself ([REQ-99](../requirements/asi.md#req-99)), until a route
to the EU directory exists.

Forum, options, working assumption and links: [issue #69](https://github.com/ICTU/GBO-TO/issues/69).

### Q-68: Can policy read the FSC Peer ID as the OIN of the consumer, or must that link come from the register? {#q-68}

- **Status**: open

In FSC, the Peer ID of a party is the serial number of its certificate,
and with PKIoverheid that value is the OIN. The question is whether
policy can treat "Peer ID = OIN" as a system rule, or must get the link
between peer and organization from the admission register. The register
is necessary when one peer acts for several organizations, as with
hosting or an integrator, or when an organization changes certificate.
For a DvTP data request, the PDP does not read that register
([ADR-0051](../decisions/0051-client-proof-per-source-status-list.md)).
The working assumption is the system rule: the DvTP policy compares the
Peer IDs directly with the consumer and the integrator in the proof.

Forum, options, working assumption and links: [issue #70](https://github.com/ICTU/GBO-TO/issues/70).

### Q-70: Which normalization applies in fuzzy matching per kind of value, and who sets it? {#q-70}

- **Status**: open

The ASI allows fuzzy matching only for free text, to accept spelling
variations, and excludes dates, codes and numbers. Normalization of
white space, case, hyphens and diacritics does not fit every kind of
value. The question is whether the rules differ per kind of value, and
who sets that kind: the ASIP, the source or the EU catalogue. If every
string without a format gets the full normalization, a postal code and a
country code get it too, because they have no format. That conflicts
with the requirement.

Forum, options, working assumption and links: [issue #72](https://github.com/ICTU/GBO-TO/issues/72).

### Q-71: Which form do address and name get as attributes, until the EU catalogue of attributes fixes it? {#q-71}

- **Status**: open

The ASIP compares an attribute in the form of a schema from the EU
catalogue of attributes. Until that catalogue has schemas, GBO sets the
schema per attribute, and each source maps its own fields to it. The BRP
splits house number and surname into parts, while the amended PID puts
the house number into the street. The question is which form address and
name get, and who registers the Dutch attributes in the catalogue. The
working assumption keeps a separate house number with letter and
addition, and puts the surname prefix (`voorvoegsel`) in the family name.

Forum, options, working assumption and links: [issue #73](https://github.com/ICTU/GBO-TO/issues/73).

### Q-72: Do GBO components write attributes outside the LDV core, and if so under which extension? {#q-72}

- **Status**: open

LDV allows attributes outside its core only within an approved
extension. Several GBO components write local GBO attributes, such as
the consent ID and attestation claims, and that extension has no
approval. As a result, those components do not log according to LDV. The
question is whether the core is enough, or whether GBO must submit an
extension to Logius for the consent ID that citizen access needs. The
starting point is core only.

Forum, options, working assumption and links: [issue #74](https://github.com/ICTU/GBO-TO/issues/74).

### Q-73: Whose consent is a consent given by an authorized representative, and what does the register record? {#q-73}

- **Status**: open

If a service allows delegation, an authorized representative can give
consent for another person. The requirements assume one person, who logs
in, sees only their own consents, and gets polymorphic values while
logged in. The question is in whose name the consent is, whether the
register records the representative, and who can see and revoke the
consent. It is also open whether BSNk can make a value for the
represented person during the login of the representative. There is no
working assumption.

Forum, options, working assumption and links: [issue #75](https://github.com/ICTU/GBO-TO/issues/75).

### Q-74: Does GBO build the registration and onboarding facility for service providers, or the management organization? {#q-74}

- **Status**: open

Three requirements describe a facility where a service provider logs in
with eHerkenning, applies with supporting documents, and gets its
certificate checked. GBO builds the admission register, but that
register knows only FSC Peer IDs and has no accounts or certificates. In
this design, the registration and review process is with the management
organization. The question is whether that organization builds or buys
the facility, or GBO builds a self-service flow on top of the register.
There is no working assumption.

Forum, options, working assumption and links: [issue #76](https://github.com/ICTU/GBO-TO/issues/76).

### Q-75: Does every source response get one seal, regardless of channel (DvTP, EUDI, ASI)? {#q-75}

- **Status**: open

The functional requirements ask the bronhouder to seal all outgoing data
sets with a qualified electronic seal, without naming the standard. In
the ASI, the ASIP already seals every result, and in issuance the
attestation carries the seal of the issuer. A DvTP source response has
no seal, and FSC mTLS protects only the transport. The question is
whether every response gets one seal, which level and format apply, who
holds the key, and what happens when sealing fails. The starting point
is one seal for every channel.

Forum, options, working assumption and links: [issue #77](https://github.com/ICTU/GBO-TO/issues/77).

### Q-76: Does the validity period apply per consent or per source within the consent? {#q-76}

- **Status**: open

The functional requirements give each consent rule its own validity
period per source, while the register and the proof know one valid-until
per consent. The question is which of the two levels applies. A validity
per source changes the screen, gives the proof for each source its own
valid-until, and lets a consent expire for one source only. The working
assumption is one validity per consent. Every proof expires at that moment at
the latest.

Forum, options, working assumption and links: [issue #78](https://github.com/ICTU/GBO-TO/issues/78).

### Q-77: What is a change of a consent: a new consent or an amendment of the existing one? {#q-77}

- **Status**: open

The PSA asks the consent register to support granting, change,
revocation and expiry of a consent, but no requirement covers change.
The consent proof binds the data sets and the validity, so a change also
affects the proof that the consumer holds. The question is which changes
the citizen can make, who starts them, and whether the consumer then
gets a new proof. The options range from no change, through restrictions
only, to a new consent that replaces the old one. The working assumption
is no change: the citizen revokes, and the consumer starts a new
request.

Forum, options, working assumption and links: [issue #79](https://github.com/ICTU/GBO-TO/issues/79).

### Q-78: How does the reference policy show that it is not tied to one policy language or engine? {#q-78}

- **Status**: open

The PSA requires that policy is product-independent and not tied to one
policy language or engine. The reference policy of GBO uses one language
for one engine. A source with another PDP cannot take it over or show
equal decisions. The question is how GBO shows independence: rules as
data, a shared decision test set, or one open language with an exit
path. There is no decision.

Forum, options, working assumption and links: [issue #80](https://github.com/ICTU/GBO-TO/issues/80).

### Q-79: Does GBO build the OOTS adapter, or does the OOTS-V operator extend its facility with the GBO interface? {#q-79}

- **Status**: open

The PSA lets an OOTS adapter connect to the national interface of
OOTS-V, and OOTS requests use the same authorization and logging as
other requests. The question is whether GBO builds that adapter, or the
OOTS-V operator extends its facility with the GBO interface. The choice
decides the route to the source, the regime and evidence for OOTS, and
the versioned mapping to OOTS-EDM. The PDP knows only the consent and
PID regimes, so it denies an OOTS request without its own evidence.
There is no working assumption.

Forum, options, working assumption and links: [issue #81](https://github.com/ICTU/GBO-TO/issues/81).

### Q-82: May the authorization server offer wallet login on another device, where it has no session binding? {#q-82}

- **Status**: open

When the authorization server identifies the citizen with the EUDI
wallet on the same device, the wallet returns the browser with a code.
The server then checks that the presentation belongs to the session that
asked for it ([REQ-102](../requirements/asi.md#req-102)). With a wallet
on another device, the browser of the wallet does not have that session,
so the check is not possible. HAIP 1.0 therefore recommends the
same-device flow only, unless the verifier does not rely on session
binding for phishing resistance. The question is whether GBO accepts the
other-device flow, for every route that logs in at the authorization
server.

Forum, options, working assumption and links: [issue #84](https://github.com/ICTU/GBO-TO/issues/84).

### Q-91: May the consent facility transform again for a running consent while the citizen is not logged in? {#q-91}

- **Status**: open

The consent proof can end before its consent, so it needs a refresh while
the consent runs, without the citizen. The register keeps the polymorphic
identity and pseudonym, but no encrypted value for each party ([REQ-69](../requirements/pseudonymization.md#req-69)).
So a refresh needs a new transformation at BSNk, or it signs again the
values of the previous proof.

The specification says that the requester must authenticate the user
before it requests a transformation. It does not say how long before, but
in its use cases a transformation is always a step of a login. In a strict
reading, [BSNK-04](../requirements/pseudonymization.md#bsnk-04) means "only
while the citizen is logged in". BSNk logs every transformation, so
refreshes at short intervals give a volume of transformations without a
login.

The question is whether BSNk allows a transformation that refreshes a
consent that the citizen gave while logged in, and at which volume. If
BSNk allows it only sparingly, a longer proof lifetime lowers the volume.
The design assumes yes ([ADR-0047](../decisions/0047-consent-proof-lifetime.md)),
and BSNk did not confirm it. If the answer is no, the register signs the
values of the previous proof again. The rest of the design stays the same.

Forum, options, working assumption and links: [issue #158](https://github.com/ICTU/GBO-TO/issues/158).

### Q-93: What may the issuance facility keep after an issuance to re-issue without the citizen? {#q-93}

- **Status**: partly answered

A wallet asks for a new batch of an attestation without the citizen
([ARF v3.0.0 Annex 2, ISSU_42](https://eudi.dev/3.0.0/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/#ISSU_42)).
It does so with a refresh token
([OpenID4VCI 1.0, section 14.5](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#section-14.5)).
At a renewal, the provider checks that the attributes are still valid
([ETSI TS 119 471, REQ-EAASP-4.2.4.1-02](https://www.etsi.org/deliver/etsi_ts/119400_119499/119471/01.01.01_60/ts_119471v010101p.pdf#page=14)).

[REQ-11](../requirements/authorization.md#req-11) forbids that a GBO
component stores source data. It is open what the issuance facility
keeps until the last re-issuance. The options are the attribute values,
only a sealed subject identifier to query the source again, or nothing.

One part is answered: the facility keeps only the original source
request, sealed, while the refresh token is valid. Each re-issuance sends
that request to the source again, and the facility revokes the previous
batch. Still open is a legal assessment of the kept identifier and its
longest retention period. In the working assumption, that period is at
most 30 days.

Forum, options, working assumption and links: [issue #175](https://github.com/ICTU/GBO-TO/issues/175).

### Q-94: What is the scope of an integrator's mandate: the service provider, a service, or a use case? {#q-94}

- **Status**: open

An integrator acts for a service provider with a mandate in the admission
register ([REQ-106](../requirements/consent.md#req-106),
[AV-06](../requirements/admission.md#av-06)). PSA S05 asks for the scope
of that authority. A policy rule ID belongs to one source, so different
sources cannot use it to identify the same service. The options are a
mandate for the service provider only, for one or more of its services, or
for a use case.

The working assumption is a mandate for one or more services of the
service provider. A service is a use case, with its purpose and its data
sets, at one or more sources. The combination of service provider and
integrator is one OAuth client, with the services in its registration
([ADR-0051](../decisions/0051-client-proof-per-source-status-list.md)). The
management organization and the PSA did not confirm this scope.

Forum, options, working assumption and links: [issue #178](https://github.com/ICTU/GBO-TO/issues/178).

### Q-95: What happens to a running consent when its data set is no longer registered for the service? {#q-95}

- **Status**: open

If the registration names the data sets of a service, the consent facility
checks a request against it at the start
([REQ-111](../requirements/consent.md#req-111)). A registration can change
later, while consents that name the data set are still valid. For a
suspended consumer, [REQ-110](../requirements/admission.md#req-110) stops
the data and leaves the consent unchanged. If a whole service ends for a
client, its proofs for that service become invalid
([ADR-0051](../decisions/0051-client-proof-per-source-status-list.md)).

Nothing says the same for one data set that leaves the registration of a
service. The working assumption is that the consent facility no longer
renews the proof of such a consent.

Forum, options, working assumption and links: [issue #179](https://github.com/ICTU/GBO-TO/issues/179).

### Q-96: Who accepts connection contracts for a source that another organization hosts? {#q-96}

- **Status**: open

An organization can host the service of a bronhouder under a delegated
publication in FSC. The hosting peer, the Directory, and the bronhouder
sign that publication. For a connection contract, FSC Core then requires
only the signatures of the consumer and the hosting peer. The bronhouder
can sign, but it does not have to.
[ADR-0015](../decisions/0015-contract-acceptance-by-policy.md) lets policy
decide contract acceptance, so the question is where the policy of the
bronhouder applies. There is no working assumption.

Forum, options, working assumption and links: [issue #193](https://github.com/ICTU/GBO-TO/issues/193).

### Q-98: Which organization operates each GBO facility, under which governance model? {#q-98}

- **Status**: open

GBO designs and delivers the consent facility, the issuance facility,
the ASI facilities, and the admission register. It does not operate them.
The programme looks for an organization to operate each facility, and the
governance models are not decided. The operator decides the controller of
the LDV logbooks, the `EEAIssuer` in the notification, and the FSC peer
of each facility. The working assumption is that one designated
organization operates each facility.

Forum, options, working assumption and links: [issue #194](https://github.com/ICTU/GBO-TO/issues/194).

### Q-99: Does automatic promotion of source metadata stay in the design? {#q-99}

- **Status**: open

[REQ-65](../requirements/sources-identity.md#req-65) says that a
component must not discover and activate a source by itself. The design
keeps automatic promotion as an option, off by default. When it is on,
the reconciler activates new content of a source without an operator. The
question is whether that option stays, and with which limits. The working
assumption is that no deployment turns it on until the team decides.

Forum, options, working assumption and links: [issue #195](https://github.com/ICTU/GBO-TO/issues/195).

### Q-100: How do calls between organizations that do not use FSC fit ADR-0003? {#q-100}

- **Status**: open

[ADR-0003](../decisions/0003-fsc-connectivity.md) says that FSC carries
all domestic traffic. The design has three calls between
organizations outside FSC. The consent facility pulls from the admission
register over a network zone, and the PDP fetches the JWKS of the consent
register directly. The portal backend calls the portal API of the register.
That is a call between organizations only if the backend runs in MijnOverheid
([Q-61](#q-61)). The working assumption is that all three calls go over FSC, because
Digikoppeling makes FSC mandatory ("pas toe of leg uit").

The open question is how private consumers join. They can use the FSC
Group and Directory of the government, or a separate Group. A third option
is a Regulated Area, a part of the Group with its own members and
Directory.

Forum, options, working assumption and links: [issue #196](https://github.com/ICTU/GBO-TO/issues/196).

### Q-102: How does a consumer renew its consent proof without the citizen, and how does it register as an OAuth client? {#q-102}

- **Status**: open

Two parts are decided. The consumer renews a proof with a refresh token that
belongs to one consent and is valid until the consent ends
([ADR-0047](../decisions/0047-consent-proof-lifetime.md)). Each combination
of a consumer and an integrator is one client, with its services
([ADR-0051](../decisions/0051-client-proof-per-source-status-list.md)).

Two parts are open. The first is how a client registers at the consent
facility. The working assumption is a registration with a statement that the
admission register signs.

The second part is a set of points for Logius. The design follows FAPI 2.0:
mutual TLS over FSC without a `client_assertion`, and a refresh token that
lives as long as the consent. The NL GOV OAuth profile asks for a signed
`client_assertion` at a refresh, and recommends a lifetime of at most
24 hours.

Forum, options, working assumption and links: [issue #200](https://github.com/ICTU/GBO-TO/issues/200).

### Q-103: Which limits does BSNk set on encrypted values that live for months and are replaced after a key change? {#q-103}

- **Status**: open

The consent proof for a source holds an encrypted identity or pseudonym,
and a consent can run for months. The BSNk specification gives
these values no end date, but the keys behind them can change. A source
gets a new key version with a new certificate, and BSNk can change the
keys of the whole scheme. BSNk has a limited capacity, and guarantees its
availability only on working days from 8:00 to 17:00.

The question is which limits BSNk sets on the age of the values, the
overlap of keys, and the volume after a key change. The register
keeps no encrypted values ([REQ-69](../requirements/pseudonymization.md#req-69)).
So the design has a new transformation at every refresh
([ADR-0047](../decisions/0047-consent-proof-lifetime.md)). With a
proof lifetime of 30 days, the source keeps an old key for 30 days
([AV-09](../requirements/admission.md#av-09)). If BSNk revokes a key version,
the proofs with that version become invalid, and a refresh gives new values
([ADR-0051](../decisions/0051-client-proof-per-source-status-list.md)). That
BSNk allows a transformation without the citizen is an assumption
([Q-91](#q-91)).

Forum, options, working assumption and links: [issue #203](https://github.com/ICTU/GBO-TO/issues/203).
