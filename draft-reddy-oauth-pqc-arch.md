---
title: "Architectural Considerations for Post-Quantum Authentication in OAuth, OpenID Connect, and Workload Identity"
abbrev: "PQ Authentication Architecture"
category: info
docname: draft-reddy-oauth-pqc-arch-latest
submissiontype: IETF
ipr: trust200902
v: 3
area: "Security"
workgroup: "Web Authorization Protocol"
keyword:
 - post-quantum cryptography
 - ML-DSA
 - OAuth
 - OpenID Connect
 - workload identity
 - key rollover
 - trust anchor

stand_alone: yes
pi: [toc, sortrefs, symrefs]

author:
 -
    fullname: Tirumaleswar Reddy
    organization: Nokia
    email: kondtir@gmail.com

normative:

informative:
  RFC6749:
  RFC7517:
  RFC7519:
  RFC7523:
  RFC7591:
  RFC7662:
  RFC8414:
  RFC8725:
  RFC9068:
  RFC9101:
  RFC9126:
  RFC9421:
  RFC9449:
  RFC9728:
  RFC9901:
  RFC9964:
  I-D.ietf-oauth-attestation-based-client-auth:
  I-D.ietf-oauth-identity-assertion-authz-grant:
  I-D.ietf-oauth-identity-chaining:
  I-D.ietf-oauth-transaction-tokens:
  I-D.ietf-oauth-sd-jwt-vc:
  I-D.ietf-wimse-arch:
  I-D.ietf-wimse-workload-creds:
  I-D.ietf-wimse-wpt:
  I-D.ietf-wimse-http-signature:
  I-D.ietf-wimse-mutual-tls:
  I-D.ietf-wimse-workload-identity-practices:
  I-D.ietf-wimse-aims:
  I-D.schwenkschuster-wimse-trust-domain-discovery:
  I-D.uppalapati-wimse-pq-agent-identity:
  I-D.reddy-wimse-workload-attestation:
  I-D.demedeiros-oidc-crypto-agility:
  FIPS204:
    title: "Module-Lattice-Based Digital Signature Standard"
    author:
      - org: National Institute of Standards and Technology
    date: 2024-08
    seriesinfo:
      NIST: FIPS 204
      DOI: 10.6028/NIST.FIPS.204
    target: https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf
  OpenID.Core:
    title: "OpenID Connect Core 1.0 incorporating errata set 2"
    author:
      - name: Nat Sakimura
      - name: John Bradley
      - name: Michael B. Jones
      - name: Breno de Medeiros
        ins: B. de Medeiros
      - name: Chuck Mortimore
    date: 2023-12-15
    target: https://openid.net/specs/openid-connect-core-1_0.html
  OpenID.Discovery:
    title: "OpenID Connect Discovery 1.0 incorporating errata set 2"
    author:
      - name: Nat Sakimura
      - name: John Bradley
      - name: Michael B. Jones
      - name: Edmund Jay
    date: 2023-12-15
    target: https://openid.net/specs/openid-connect-discovery-1_0.html
  OpenID.Registration:
    title: "OpenID Connect Dynamic Client Registration 1.0 incorporating errata set 2"
    author:
      - name: Nat Sakimura
      - name: John Bradley
      - name: Michael B. Jones
    date: 2023-12-15
    target: https://openid.net/specs/openid-connect-registration-1_0.html
  OpenID.Federation:
    title: "OpenID Federation 1.1"
    author:
      - name: Roland Hedberg
      - name: Michael B. Jones
      - name: Giuseppe De Marco
        ins: G. De Marco
      - name: Andreas Åkre Solberg
        ins: A. Å. Solberg
      - name: John Bradley
      - name: Vladimir Dzhuvinov
    date: 2026-05-05
    target: https://openid.net/specs/openid-federation-1_1.html
  OpenID.PQ:
    title: "Post-Quantum OpenID Connect"
    author:
      - name: Phil Schmieder
      - name: Ethan Heilman
    date: 2026-09-17
    refcontent: "OpenID Foundation blog"
    target: https://openid.net/post-quantum-openid-connect/
  OSKAN:
    title: "OpenID Signing Key and Algorithm Negotiation (OSKAN) 1.0 - draft 00"
    author:
      - name: Dick Hardt
    date: 2026-12-07
    refcontent: "Work in Progress"
    target: https://dickhardt.github.io/oskan/main.html
  IAB.PQWS:
    title: "IAB Workshop on Accelerating the Deployment of Post-Quantum Authentication: Workshop Materials"
    author:
      - org: Internet Architecture Board
    date: 2026-10
    target: https://datatracker.ietf.org/group/pqws/materials/
  PQWS.GDS:
    title: "Post-quantum authentication for GOV.UK One Login"
    author:
      - name: Francis Lewis
      - name: Jess Winterborne
    date: 2026-10-11
    refcontent: "IAB Workshop on Accelerating the Deployment of Post-Quantum Authentication"
    target: https://www.ietf.org/slides/slides-pqws-slideslewiswinterborneukgov-acceleratingpost-quantum-authentication-for-govuk-one-login-iab-pqws-workshop-slides-00.pdf
  PQWS.DTRUST:
    title: "Accelerating the Deployment of Post-Quantum Authentication"
    author:
      - name: Jan Klaußner
    date: 2026-10
    refcontent: "IAB Workshop on Accelerating the Deployment of Post-Quantum Authentication"
    target: https://www.ietf.org/slides/slides-pqws-11-0940-dtrust-00.pdf
  PQWS.GITHUB:
    title: "Package Signing with Post-Quantum Cryptography"
    author:
      - name: Zach Steindler
    date: 2026-10
    refcontent: "IAB Workshop on Accelerating the Deployment of Post-Quantum Authentication"
    target: https://www.ietf.org/slides/slides-pqws-11-1420-github-npm-00.pdf

--- abstract

Migrating OAuth, OpenID Connect, verifiable credential ecosystems, and
workload identity protocols to post-quantum digital signatures is often
described as replacing ECDSA or RSA with ML-DSA. That replacement makes
signed messages larger, but message size is not the main difficulty. A
token that is valid for minutes is signed and verified with keys, and
authenticated through trust relationships, that stay in place for years.

This document describes an architecture for reasoning about this
migration. It gives a model of signed objects, the keys that sign them,
the bindings between keys, the ways verification keys are distributed,
and the trust anchors on which all of this depends. It uses the model to
classify the signed objects of OAuth, OpenID Connect, OpenID Federation,
and the Workload Identity in Multi System Environments (WIMSE)
architecture, and to distinguish three migration patterns: rollover of an
issuer key, rollover of a bound proof key, and rollover of a trust
anchor. The document defines no protocol extensions. It is meant to help
working groups decide where existing mechanisms suffice, where a profile
is needed, and where a protocol facility is missing.

--- middle

# Introduction

The migration of OAuth {{RFC6749}} and the protocols built on it to
post-quantum digital signatures is usually framed as an algorithm
replacement: ECDSA or RSA signatures on JSON Web Tokens (JWTs)
{{RFC7519}} are replaced with ML-DSA {{FIPS204}}, for which JOSE and COSE
serializations are specified in {{RFC9964}}. In this framing, the
consequences are larger tokens and HTTP header fields and a change in
computational cost.

This framing leaves out the harder part. An observation made at the IAB
Workshop on Accelerating the Deployment of Post-Quantum Authentication
{{IAB.PQWS}} was that the lifetime of keys matters much more than the
lifetime of the data they protect. An OAuth access token
may be valid for minutes. The key that signs it is used for months, the
configuration that tells a resource server which issuer to trust lasts
for years, and the same is true for the registration of a client key or
the trust anchor of a federation. How long a token lives therefore says
little about how difficult the migration is.

This document takes an architectural view of the problem. It does not
define new metadata parameters, endpoints, or token formats. Instead it
provides:

* a model of the cryptographic dependencies behind a signed object
  ({{sec-model}}),
* an inventory of the signed objects in OAuth, OpenID Connect, OpenID
  Federation, and WIMSE, expressed in terms of that model
  ({{sec-inventory}}),
* a classification of the ways in which verification keys are
  distributed and authenticated ({{sec-distribution}}),
* a description of how signers and verifiers agree on an algorithm, and
  of the problems that arise when classical and post-quantum algorithms
  coexist ({{sec-agreement}}),
* three migration patterns with different properties
  ({{sec-patterns}}),
* considerations on message size ({{sec-size}}) and on long-lived
  credentials and retained evidence ({{sec-evidence}}), and
* a list of open questions and reference scenarios for evaluating them
  ({{sec-questions}}).

Work on individual parts of the problem has started. The OpenID
Foundation has published an analysis of post-quantum signatures for ID
Tokens {{OpenID.PQ}}, and proposals for signing key and algorithm
negotiation in OpenID Connect exist ({{OSKAN}},
{{I-D.demedeiros-oidc-crypto-agility}}). This document places such work
in a common architecture so that solutions for one signed object can be
compared with the needs of the others.

The intended result is a shared vocabulary and a gap analysis. A
standards-track extension is warranted only for a gap that existing
metadata, federation mechanisms, profiles, and implementation practice
cannot close.

# Scope and Assumptions {#sec-scope}

This document is concerned with digital signatures at the application
layer and with the authentication of the keys that verify them. The
migration target considered is ML-DSA as specified for JOSE and COSE in
{{RFC9964}}.

The following topics are out of scope:

* confidentiality, including post-quantum key establishment for JSON Web
  Encryption,
* the migration of TLS and of the Web PKI, and
* a general strategy for hybrid or composite signatures. Composite
  signatures raise the additional question of how two PKI hierarchies or
  two key-distribution paths are managed in parallel, which does not
  arise in the same way for hybrid key establishment. They may be
  relevant for some deployments and deserve separate treatment.

The analysis rests on three assumptions.

A1: Post-quantum secure transport.
: HTTP-based discovery and retrieval are protected by TLS with
  post-quantum secure key establishment and server authentication,
  including the certificate chain. This is stronger than enabling a
  hybrid key exchange. It is an analytical assumption that allows the
  document to concentrate on the application layer. It is not a claim
  about present deployments, and {{sec-security}} discusses what follows
  when it does not hold.

A2: Trusted initial configuration.
: Participants hold authenticated identifiers for the issuers,
  authorities, and trust domains they are meant to trust, or have a
  defined policy for establishing such trust. The existence of an HTTPS
  endpoint or of a JWK Set does not by itself authorize a new issuer.

A3: Explicit algorithm policy.
: A verifier never accepts an algorithm only because an object that it
  has not yet authenticated advertises it. Local policy controls the
  acceptable algorithms, key purposes, issuers, audiences, and cutover
  dates.

This document does not use the key words of BCP 14, since it does not
specify protocol behavior.

# Terminology {#sec-terminology}

This document uses the terms "authorization server" (AS), "resource
server" (RS), and "client" from {{RFC6749}}, "OpenID Provider" (OP),
"Relying Party" (RP), and "ID Token" from {{OpenID.Core}}, and "JWK" and
"JWK Set" from {{RFC7517}}.

The following terms are used for the roles in the architectural model.

Signed object:
: A JWT, proof, credential, statement, or HTTP message signature whose
  integrity and origin are protected by a digital signature.

Signer:
: The party that holds the private key and produces the signature on a
  signed object.

Verifier:
: The party that validates a signed object and relies on the result.

Issuer key:
: A signing key of a party that verifiers identify by an issuer
  identifier and whose verification key they obtain through a
  key-distribution mechanism ({{sec-distribution}}).

Proof key:
: A signing key held by a client, wallet, or workload and used to
  demonstrate possession. Its public key reaches the verifier inside, or
  by reference from, another signed object.

Key binding:
: A statement in a signed object that ties that object to a proof key,
  for example the `cnf` claim with a JWK thumbprint in a DPoP-bound
  access token {{RFC9449}}.

Trust anchor:
: A key, or an identifier with an associated procedure for obtaining
  keys, that a verifier accepts on the basis of configuration instead of
  on the basis of another signature.

The model distinguishes the following time intervals. Each can be
different for the same signed object.

Signed-object validity:
: How long a signed object is accepted for its primary protocol purpose.

Signing-key usage period:
: How long a signer uses one private key to generate new signatures.

Verification-key retention period:
: How long verifiers have to retain, or be able to retrieve, a public
  key in order to verify outstanding signed objects.

Binding lifetime:
: How long another object, such as a DPoP-bound token, a Workload
  Identity Token, or a client attestation, remains tied to a specific
  proof key.

Trust-relationship lifetime:
: How long an issuer, attester, federation authority, or trust domain is
  authorized to speak for a particular identity.

Historical evidence horizon:
: How long past signatures have to remain meaningfully verifiable after
  keys have been retired or cryptographic policy has changed.

# Architectural Model {#sec-model}

## Dependency Chains {#sec-chain}

A verifier that accepts a signed object relies on more than one
signature. The signed object is verified with a key. That key is either
an issuer key, obtained through a key-distribution mechanism, or a proof
key, bound by another signed object that has its own issuer key. The
key-distribution mechanism is in turn authenticated by a trust anchor.
The unit of analysis for a migration is therefore a chain of
dependencies, shown in {{fig-chain}}.

~~~ ascii-art
+----------+     +----------+     +----------+     +----------+
| Signed   |     | Proof    |     | Binding  |     | Issuer   |
| object   |---->| key      |---->| object   |---->| key      |
+----------+     +----------+     +----------+     +----------+
                                                         |
                                                         v
                                  +----------+     +----------+
                                  | Trust    |<----| Key dis- |
                                  | anchor   |     | tribution|
                                  +----------+     +----------+

 seconds to minutes  <-------------------------->  months to years
~~~
{: #fig-chain title="Dependency Chain Behind a Signed Object. Each Arrow Reads 'Depends On'."}

Not every chain has all elements. A JWT access token {{RFC9068}} is
verified directly with an issuer key, so the proof key and the binding
object are absent. A DPoP proof has the full chain, as {{sec-dpop}}
shows. Chains can also be longer: in OpenID Federation, several signed
statements lie between a protocol key and the trust anchor.

Two properties of the chain matter for migration:

* The lifetimes increase from left to right. The elements on the left
  are replaced continuously by normal protocol operation. The elements
  on the right change rarely and often require coordination between
  organizations.
* The chain is as strong as its weakest element. A post-quantum
  signature on a proof does not help if the binding object, the issuer
  key, or the trust anchor can be forged with a classical algorithm.

## Four Questions About a Verification Key {#sec-four}

For every verification key in a chain, a verifier has to answer four
separate questions:

Key discovery:
: Where is the key found? Examples are the `jwks_uri` of an issuer, the
  `jwk` header parameter of a proof, or the `cnf` claim of a credential.

Key authentication:
: Why is this the right key for the claimed signer? Examples are
  retrieval over TLS from a URL bound to the issuer identifier, or a
  signature by a key that is already trusted.

Issuer authorization:
: Is this signer allowed to make this statement to this verifier?
  Authorization is a matter of configuration and policy. It does not
  follow from the fact that a key could be discovered and authenticated.

Key rotation:
: How does the verifier learn that a key it has already accepted is
  being replaced, and when does it stop accepting the old key?

A key identifier (`kid`) helps select a key. It does not make the key
trustworthy. A public key embedded in a signed credential is
authenticated only to the extent that the signature of the credential
issuer and the authorization of that issuer are trusted.

Existing mechanisms answer these questions to different degrees.
Metadata and `jwks_uri` answer discovery and rotation, and under
assumption A1 they answer key authentication relative to an issuer
identifier. They do not answer issuer authorization. Much of the
difficulty in the post-quantum migration comes from cases where a
mechanism that answers one question is expected to answer another.

## Example: The Dependency Chain of DPoP {#sec-dpop}

DPoP {{RFC9449}} shows the full chain. A client signs a DPoP proof for
each request. The proof carries the public key in its `jwk` header
parameter ({{Section 4.2 of RFC9449}}). The access token is bound to
that key through the JWK thumbprint in the `cnf` claim
({{Section 6.1 of RFC9449}}). The access token, if it is a JWT, is
signed by the AS, whose key is published at its `jwks_uri` {{RFC8414}}.
The RS trusts that key because it is configured with the issuer
identifier of the AS.

~~~ ascii-art
+---------+   +---------+   +---------+   +---------+   +---------+
| DPoP    |   | DPoP    |   | Access  |   | AS      |   | Issuer  |
| proof   |-->| key     |-->| token   |-->| signing |-->| trust   |
|         |   |         |   |         |   | key     |   |         |
+---------+   +---------+   +---------+   +---------+   +---------+
 for each      in the jwk    bound by      published     configured
 request       header        cnf.jkt       at jwks_uri   at the RS
~~~
{: #fig-dpop title="Dependency Chain for a DPoP-Protected Request"}

A move to ML-DSA affects each element differently:

* The DPoP header field of every request carries a signature and a
  public key. {{sec-size}} gives the sizes.
* A new DPoP key has a new thumbprint. Access tokens bound to the old
  key cannot be used with a proof from the new key, and the same holds
  for DPoP-bound refresh tokens of public clients ({{Section 5 of
  RFC9449}}). Replacing the proof key is therefore a token reissuance
  event.
* The access token and the AS signing key are migrated separately, by
  the AS, with the pattern of {{sec-pattern-issuer}}.
* Algorithm support is announced in two places: by the AS in the
  `dpop_signing_alg_values_supported` metadata parameter
  ({{Section 5.1 of RFC9449}}) and by the RS in the `algs` parameter of
  the DPoP challenge ({{Section 7.1 of RFC9449}}).

Four parties (client, AS, RS, and whoever configures the RS) each own a
part of this chain, and each part can be migrated at a different time.

# Inventory of Signed Objects {#sec-inventory}

The tables in this section list signed objects in typical deployments,
the signer, the verifier, and the way the verification key is
distributed. They describe typical use and do not imply that every
deployment uses every mechanism. That a key is distributed dynamically
does not mean that it is trusted automatically.

The signed objects fall into three groups, which correspond to the three
migration patterns of {{sec-patterns}}.

## Objects Signed with an Issuer Key {#sec-inv-issuer}

The objects in {{tab-inv-issuer}} are verified with a key that the
verifier obtains for an issuer identifier through metadata or
registration. They are JWT access tokens {{RFC9068}}; ID Tokens and
signed UserInfo responses {{OpenID.Core}}; client assertions
for `private_key_jwt` client authentication and JWT authorization grants
{{RFC7523}}, including identity assertions used across domains
{{I-D.ietf-oauth-identity-assertion-authz-grant}}; request objects
{{RFC9101}}; Client Attestation JWTs
{{I-D.ietf-oauth-attestation-based-client-auth}}; Transaction Tokens
{{I-D.ietf-oauth-transaction-tokens}}; issuer-signed SD-JWTs {{RFC9901}}
and SD-JWT VCs {{I-D.ietf-oauth-sd-jwt-vc}}; and Workload Identity
Tokens (WITs) {{I-D.ietf-wimse-workload-creds}}.

| Signed object | Signer | Verifier | Key distribution and migration observation |
|---|---|---|---|
| JWT access token | AS | RS | AS metadata {{RFC8414}} and `jwks_uri`. The policy and caching behavior of the RS determine readiness. |
| ID Token, signed UserInfo response | OP | RP | Provider discovery {{OpenID.Discovery}} and an issuer-bound JWK Set. The algorithm is registered for each client. |
| Client assertion (`private_key_jwt`) | Client | AS | Registered client `jwks` or `jwks_uri` {{RFC7591}}. A short-lived assertion is signed with a long-lived registered key. |
| Request object (JAR) | Client | AS | Registered client keys. Pushed authorization requests {{RFC9126}} move the object out of the URL but do not remove the signature. |
| Client Attestation JWT | Client Attester | AS, possibly RS | Attester keys are distributed and trusted independently of the client. One attestation covers many proofs of possession. |
| JWT authorization grant, identity assertion | Assertion issuer | AS in another domain | Issuer metadata and JWK Set can automate retrieval. Acceptance of the issuer across domains is a policy decision. |
| Transaction Token | Transaction Token Service | Downstream workload | Keys and audiences follow the trust boundaries of the call chain. |
| SD-JWT, SD-JWT VC | Credential issuer | Holder and verifier | Issuer metadata, a trust registry, or federation. Historic issuer keys matter for long-lived credentials. |
| WIT | Workload Identity Server | Peer workloads | Carries the workload public key in `cnf.jwk`. Issuer keys and trust-domain anchors are provisioned separately. |
{: #tab-inv-issuer title="Objects Signed with an Issuer Key"}

Several of these objects are at the same time binding objects for a
proof key: the DPoP-bound access token, the Client Attestation JWT, the
SD-JWT with a holder key, and the WIT.

## Objects Signed with a Bound Proof Key {#sec-inv-proof}

The objects in {{tab-inv-proof}} are verified with a key that another
signed object binds. They are DPoP proofs {{RFC9449}}, Client
Attestation PoP JWTs {{I-D.ietf-oauth-attestation-based-client-auth}},
Key Binding JWTs {{RFC9901}}, Workload Proof Tokens (WPTs)
{{I-D.ietf-wimse-wpt}}, and WIMSE HTTP message signatures
{{I-D.ietf-wimse-http-signature}}.

| Signed object | Signer | Verifier | Key distribution and migration observation |
|---|---|---|---|
| DPoP proof | Client | AS or RS | Public key in the proof. The token is bound to it with `cnf.jkt`. A new key requires new bound tokens. |
| Client Attestation PoP JWT | Client instance | AS, possibly RS | The instance key is bound in the attestation. Replacing it requires a new attestation. |
| Key Binding JWT | Holder | Verifier | The holder key is bound by the credential. The holder cannot substitute another key. |
| WPT | Workload | Peer workload | Verified with the key bound by the WIT. A new key requires a new WIT. |
| WIMSE HTTP message signature | Workload | Peer workload | Signed according to {{RFC9421}} with the key bound by the WIT. Needs algorithm support for HTTP Message Signatures in addition to JOSE. |
{: #tab-inv-proof title="Objects Signed with a Bound Proof Key"}

## Objects That Authenticate Other Keys {#sec-inv-anchor}

The objects in {{tab-inv-anchor}} exist to authenticate keys. They are
Entity Statements, Trust Marks, and signed JWK Sets
{{OpenID.Federation}}, and Workload Identity Certificates
{{I-D.ietf-wimse-mutual-tls}} with the trust bundles that anchor them.

| Signed object | Signer | Verifier | Key distribution and migration observation |
|---|---|---|---|
| Entity Statement, Trust Mark | Federation entity, Trust Mark issuer | Federation participants | Chained to a previously configured federation Trust Anchor. |
| Signed JWK Set | Federation entity | Federation-aware verifier | Protocol keys are signed with a distinct Federation Entity Key. |
| Workload Identity Certificate | Issuing authority | Peer workload | X.509 trust anchors are associated with a trust domain. |
{: #tab-inv-anchor title="Objects That Authenticate Other Keys"}

# Key Distribution Models {#sec-distribution}

The ecosystem uses several models for getting a verification key to a
verifier. They differ in what protects the key and, therefore, in what a
post-quantum migration has to change.

## Keys Retrieved over TLS

An issuer publishes a JWK Set at a URL that is named in its metadata:
`jwks_uri` in AS metadata {{RFC8414}}, in OpenID Provider metadata
{{OpenID.Discovery}}, or in client registration metadata {{RFC7591}}
{{OpenID.Registration}}. The JWK Set is plain JSON ({{Section 5 of
RFC7517}}) and carries no signature of its own. Its authenticity follows
from TLS server authentication for a URL that the verifier associates
with the issuer identifier.

Protected resource metadata {{RFC9728}} belongs to the same family. It
tells a client which authorization servers a protected resource accepts.
It is not a mechanism for distributing trust anchors to resource
servers.

Under assumption A1 this is a sound model, and it is the one that most
OAuth and OpenID Connect deployments depend on. It implies that the
security of every application-layer signature verified with such a key
is bounded by the security of TLS server authentication and of the PKI
behind it.

Adding a signature to a JWK Set does not by itself improve on this. A
signature on a key set adds security only if the verifier already holds
an independently authenticated key with which to check it. Signing a
key set with a key that is learned from that same key set moves the
bootstrap problem to another place.

## Signed Metadata

AS metadata can contain a `signed_metadata` parameter, a JWT whose
claims are metadata values ({{Section 2.1 of RFC8414}}). Signed values
take precedence over the plain ones. The signature covers the value of
`jwks_uri` and not the keys retrieved from it, and {{RFC8414}} does not
define how the consumer obtains the key that verifies the signed
metadata. The model is useful when such a key is established through
another path, for example a software statement issuer.

## Signed Key Sets Chained to a Trust Anchor

OpenID Federation {{OpenID.Federation}} authenticates keys with
signatures instead of with TLS. Entities publish signed Entity
Configurations, superiors publish Subordinate Statements, and a verifier
builds a Trust Chain that ends at a configured Trust Anchor. Protocol
keys can be published at a `signed_jwks_uri`, where the JWK Set is the
payload of a JWT signed with a Federation Entity Key that is distinct
from the keys in the set, or passed by value in the `jwks` metadata
parameter of the signed Entity Configuration. The specification
addresses the rollover of Federation Entity Keys, the rollover of Trust
Anchor keys, and the retrieval of historical keys.

This model authenticates subordinate keys cryptographically and can
propagate metadata policy across organizations. It does not remove the
need to provision the Trust Anchor through an independent path, and a
valid Trust Chain does not by itself grant authorization for a
particular application.

## Keys Carried by Value in a Signed Object

Proof keys are usually not retrieved at all. The public key travels
with the request, and a second object signed by an issuer binds it:

* the `jwk` header parameter of a DPoP proof, bound by `cnf.jkt` in the
  access token,
* the `cnf` claim of a Client Attestation JWT, an SD-JWT, or a WIT.

The key needs no discovery mechanism, which is an operational advantage.
The cost is that the public key, and with ML-DSA a large one, is carried
in each binding object and sometimes in each request, and that the
lifetime of the key is coupled to the lifetime of the binding object.

## Static and Out-of-Band Configuration

At the end of every chain there is configuration: the issuer identifier
of the AS at an RS, the set of accepted attesters at an AS, the Trust
Anchors of a federation, or the trust bundle of a workload trust domain.
{{I-D.ietf-wimse-workload-creds}} leaves the discovery of trust anchors
out of scope at the time of writing, and consumers associate a trust
domain with its issuers and anchors by other means. Platforms that
issue and deliver workload credentials
{{I-D.ietf-wimse-workload-identity-practices}} can rotate the credentials
of a workload without manual steps. The trust bundles of the verifiers
are a separate matter.

## Summary

| Model | What protects the key | What a verifier must already have |
|---|---|---|
| `jwks_uri` | TLS server authentication | Issuer identifier, TLS trust anchors |
| `signed_metadata` | JWS over the metadata, including the `jwks_uri` value | Key of the metadata signer, obtained by unspecified means |
| Signed key set, Trust Chain | JWS by a Federation Entity Key, chained to a Trust Anchor | Federation Trust Anchor |
| Key by value in a signed object | Signature of the issuer of the binding object | Issuer key of the binding object |
| Static configuration | Administrative process | Not applicable |
{: #tab-distribution title="Key Distribution Models"}

# Algorithm Agreement and Coexistence {#sec-agreement}

During the migration, classical and post-quantum algorithms are in use
at the same time. A signer has to choose an algorithm that the verifier
can process, and a verifier has to decide which algorithms it accepts.

## Capability Advertisement

OAuth and OpenID Connect advertise algorithm support through metadata
and not through in-band negotiation. Examples are
`id_token_signing_alg_values_supported` in provider metadata,
`token_endpoint_auth_signing_alg_values_supported` in AS metadata,
`dpop_signing_alg_values_supported` for DPoP, and the corresponding
parameters for client attestation. On the client side, registration
metadata such as `id_token_signed_response_alg` records one algorithm
for each client.

Two structural limits of this approach have become visible in work on
post-quantum ID Tokens ({{OpenID.PQ}}, {{OSKAN}}):

* The lists of supported algorithms are unordered, so a signer cannot
  express which algorithm it prefers.
* The registered algorithm applies to a client identifier. One client
  identifier often stands for many deployed instances, for example the
  installations of a mobile application. The algorithm can then change
  only when the last instance has been upgraded, unless the choice can be
  made at a finer granularity. Proposals to do so include selecting the
  algorithm for each redirect URI or signaling it in the token request.

## Coexistence of Keys in a Key Set {#sec-coexist}

The pattern in {{sec-pattern-issuer}} starts with publishing a new key
next to the old one. {{Section 5 of RFC7517}} says that implementations
should ignore keys in a JWK Set that they do not understand. This is a
recommendation and not a requirement, and {{OpenID.PQ}} reports that
some deployed JWT libraries instead fail to parse the whole JWK Set when
it contains a key with an unknown key type, such as the "AKP" key type
that {{RFC9964}} uses for ML-DSA. For a verifier with such a library,
the publication of an ML-DSA key breaks the verification of signatures
made with the classical key, even though that verifier is not asked to
verify an ML-DSA signature. The problem is not specific to post-quantum
algorithms, but ML-DSA is the first widely deployed case.

Architecturally there are two responses, and both are being pursued:

* Fix and test verifiers. Conformance tests can check that a verifier
  ignores unknown keys, as {{OpenID.PQ}} reports for the OpenID
  conformance suites. Signers can also publish entries that no verifier
  is expected to understand, so that intolerant parsers are detected
  early. {{OSKAN}} proposes this under the name GREASE.
* Separate the key sets. {{OSKAN}} proposes that an OP publish a second
  key set with mandatory processing rules, including a rule to ignore
  unknown keys. Clients that implement the proposal use the new key
  set, and the existing `jwks_uri` stays as it is for all other clients.
  The OP signs an ID Token with a key that appears only in the new key
  set if the client has signaled support.
  {{I-D.demedeiros-oidc-crypto-agility}} also addresses cryptographic
  agility for OpenID Connect.

These proposals address ID Tokens. The same two questions, namely how a
verifier tolerates a key it does not understand and at which granularity
an algorithm is selected, arise for every object in {{tab-inv-issuer}} that
is verified with a published key set, including JWT access tokens,
client assertions, and Client Attestation JWTs. An architecture-level answer
would avoid solving them separately for each signed object.

## Verifier Policy

Agreement mechanisms select an algorithm. They are not a security
control. The security control is the policy of the verifier
(assumption A3): the set of algorithms it accepts for a given issuer and
purpose, checked against the `alg` value of the object and the algorithm
associated with the selected key {{RFC8725}}. A deployment that intends
to stop accepting classical signatures needs a way to express this for
each issuer and each key purpose, and a date from which it applies.
Adding ML-DSA to an implementation, or to a registry, does not create
such a policy.

Protocols that make a classical algorithm mandatory to implement need a
defined relationship between that requirement and a local policy that
rejects classical algorithms. At the time of writing this applies, for
example, to the WIT, for which general-purpose implementations are
required to support ES256.

# Migration Patterns {#sec-patterns}

The three groups of signed objects in {{sec-inventory}} correspond to
three migration patterns. They differ in who has to act, in what order, and
in whether existing mechanisms automate the change. Requirements should
not treat them as one problem.

## Pattern 1: Rollover of an Issuer Key {#sec-pattern-issuer}

An issuer that verifiers already trust replaces its signing key. For
example, an AS moves the signing key for its access tokens from ES256 to
ML-DSA. Trust in the AS does not change, only its key.

The sequence is:

1. Publish. The issuer adds the ML-DSA key to its published key set.
   The classical key stays.
2. Update. Verifiers gain ML-DSA support and adjust their algorithm
   policy.
3. Issue. The issuer begins to sign with the ML-DSA key.
4. Drain. Signed objects made with the classical key expire.
5. Retire. The issuer removes the classical key, and verifiers stop
   accepting the classical algorithm for this issuer.

Under assumption A1, the mechanisms of {{sec-distribution}} automate
steps 1 and 5 from the point of view of key distribution. The remaining
work is operational:

* Step 2 has to be complete before step 3. Preparing verifiers before
  anything is issued that depends on the new algorithm is the lesson
  reported from the migration of an electronic identity PKI
  {{PQWS.DTRUST}}, and {{OpenID.PQ}} recommends the same for ID Tokens.
  The issuer usually has no protocol means to learn whether all
  verifiers are ready. Per-verifier selection of the
  algorithm ({{sec-agreement}}) replaces a single cutover date with a
  gradual transition where the protocol allows it.
* Step 1 can break verifiers that do not tolerate unknown keys
  ({{sec-coexist}}).
* Verifiers cache key sets, some operate offline, and some pin keys
  instead of issuers. Their refresh behavior determines the minimum
  duration of each step.
* Between steps 3 and 5, the classical key remains a valid verification
  key. Until verifiers reject the classical algorithm, a forged
  classical signature is accepted regardless of what the issuer signs
  with. Shortening the usage period of classical keys in the interim
  limits exposure but does not remove it.

This pattern applies equally to OP keys for ID Tokens, client keys for
`private_key_jwt` published at a client `jwks_uri`, attester keys, and
credential issuer keys.

## Pattern 2: Rollover of a Bound Proof Key {#sec-pattern-proof}

A client, wallet, or workload replaces a proof key. The proofs made
with that key are valid for seconds or minutes, but the key itself is
bound by a more durable object:

* DPoP: a new key has a different thumbprint. Bound access tokens, and
  bound refresh tokens of public clients, have to be obtained again.
* Client attestation: the Client Attestation JWT and the Client
  Attestation PoP JWT are separate signatures with separate keys. A new
  instance key requires a new attestation from the attester. This is
  independent of the rollover of the key of the attester, which follows
  pattern 1.
* SD-JWT: the holder key is bound in the credential. A new holder key
  requires reissuance of the credential.
* WIMSE: a WPT or an HTTP message signature is verified with the key in
  the WIT. A new workload key has to appear in a newly issued WIT.

In this pattern the migration of the proof key is an issuance event at
the party that signs the binding object. Three consequences follow:

* The verifier of the proof has to support the new algorithm for
  proofs, and the issuer of the binding object has to be willing to bind
  a key of that type. These are two capabilities, advertised in
  different places.
* The proof key and the issuer key of the binding object can be
  migrated independently. The chain is post-quantum secure only when
  both have been migrated.
* Where binding objects are short-lived and issued automatically, as for
  access tokens or WITs, this pattern is inexpensive. Where they are
  long-lived or issued through a process that involves a user or a
  device, as for credentials in a wallet or hardware-bound attestation
  keys, the binding lifetime dominates the migration timeline.

## Pattern 3: Rollover of a Trust Anchor {#sec-pattern-anchor}

The authority through which other keys are authenticated changes its
key. Examples are the Trust Anchor of an OpenID Federation, the trust
bundle of a workload trust domain, or a root certification authority.
These keys decide which issuers a verifier trusts at all.

Retrieving a new anchor from a URL is not sufficient. TLS shows that a
key was received unchanged from a given server. It does not show that
this server may define the new root of trust for a federation, a trust
domain, or a credential ecosystem. This holds under assumption A1 as
well. A new anchor has to be introduced through one of the following
paths:

* a statement signed with the prior anchor, while that anchor is still
  trustworthy,
* authenticated administrative provisioning at each verifier, or
* a separate trust channel that is already established.

The post-quantum transition puts a deadline on the first path. A
classical anchor can vouch for its ML-DSA successor only as long as
signatures of the classical anchor cannot be forged. Continuity through
the prior anchor therefore has to be established, and verifiers have to
have processed it, before a cryptographically relevant quantum computer
exists. After that point only the second and third paths remain, and
both scale poorly across organizations.

Discovery mechanisms for trust anchors are being proposed, for example
a trust bundle with well-known HTTPS retrieval for WIMSE trust domains
{{I-D.schwenkschuster-wimse-trust-domain-discovery}}. Such mechanisms
automate distribution. The relying party still has to decide whether to
trust the discovered domain, since discovery is not a grant of
authority.

Automating pattern 1 through discovery does not solve pattern 3.

## Ordering Across Patterns

The patterns interact. Ideally a dependency chain is migrated from the
trust anchor toward the signed object, so that each new ML-DSA key is
authenticated by a key that is already post-quantum secure. In practice
the order is often the reverse, because the elements near the signed
object are the easiest to change. Either order works as long as
verifiers are updated before signers. A deployment should record which
elements of each chain have been migrated, since the security of the
chain is that of its weakest element.

# Message Size {#sec-size}

{{tab-sizes}} gives the sizes of public keys and signatures for the
ML-DSA parameter sets {{FIPS204}} and, for comparison, for ECDSA with
P-256 (ES256). Base64url encoding, which JOSE uses, increases sizes by
one third.

| Algorithm | Public key (bytes) | Signature (bytes) | Public key (base64url) | Signature (base64url) |
|---|---:|---:|---:|---:|
| ES256 | 64 | 64 | 86 | 86 |
| ML-DSA-44 | 1,312 | 2,420 | 1,750 | 3,227 |
| ML-DSA-65 | 1,952 | 3,309 | 2,603 | 4,412 |
| ML-DSA-87 | 2,592 | 4,627 | 3,456 | 6,170 |
{: #tab-sizes title="Public Key and Signature Sizes"}

For a single JWT verified with an issuer key, the increase is one
signature. The dependency chain makes the effect larger where proofs
and binding objects travel together:

* A DPoP proof carries a public key in its JOSE header and a signature.
  The header is base64url-encoded as a whole, so the already encoded
  public key is encoded a second time. A DPoP proof with typical claims
  is about 0.5 kilobytes with ES256 and grows to roughly 5.9 kilobytes
  with ML-DSA-44, 8.2 kilobytes with ML-DSA-65, and 11.1 kilobytes with
  ML-DSA-87. These figures are estimates for an example proof and vary
  with the claims.
* A request with a DPoP proof also carries the access token. If the
  access token is a JWT signed with ML-DSA-44, another 3.2 kilobytes are
  added.
* With the application-layer bindings of WIMSE, each request carries a
  WIT, which contains an issuer signature and the workload public key,
  and in addition a WPT or an HTTP message signature. Three ML-DSA
  values are thus sent with every request.

These objects are carried in HTTP header fields. Many HTTP servers,
proxies, and gateways limit the size of a header field or of the header
section to values of around 8 kilobytes by default, a limit that the
examples above reach or exceed. Sizes of this order are thus a
functional problem and not only a performance concern.

Measurements from a large deployment point the same way. For a
scenario that combines signatures and encryption, {{PQWS.GDS}} reports a
cumulative network egress of 6,748 bytes with ES256 and RSA-2048, and of
44,549 bytes with ML-DSA-65 and ML-KEM-768. These figures include encryption,
which is outside the scope of this document, and they are specific to
that deployment. They should not be read as a general overhead figure
for OAuth.

The architecture offers several ways to reduce what is sent with each
request. None of them is new:

* Pushed authorization requests {{RFC9126}} move the authorization
  request, including a signed request object, from the URL of a redirect
  to a direct request to the AS.
* Reference tokens with token introspection {{RFC7662}} replace a signed
  access token with an identifier, at the cost of an online request
  whose protection then rests on TLS.
* Binding by thumbprint, as in `cnf.jkt`, avoids repeating the public
  key in the binding object. The key still has to reach the verifier
  once.
* Proof keys can be carried at a different layer. With mutual TLS, a
  workload certificate is presented once in a handshake instead of with
  each request {{I-D.ietf-wimse-mutual-tls}}.

Whether further mechanisms are needed, for example to convey a proof key
once per connection or session instead of once per request, is an open
question ({{sec-questions}}).

# Long-Lived Credentials and Retained Evidence {#sec-evidence}

The patterns in {{sec-patterns}} concern live validation: a verifier
checks a signed object shortly after it was made, with keys that are
currently published. Verifiable credentials and retained records of
authorization or delegation add a different requirement. A signature of
an issuer may have to be evaluated years after issuance, after the
issuer key has been rolled over, or after a classical algorithm has been
withdrawn.

Key distribution mechanisms are designed for current validation. A
`jwks_uri` advertises the keys in use now and is not an archive of
historical trust evidence. OpenID Federation {{OpenID.Federation}}
defines a Federation Historical Keys endpoint that publishes earlier
federation keys and their revocation status. This is relevant prior
art. It does not by itself provide long-term evidence for every
signature of a credential issuer.

A recorded classical signature does not become quantum-resistant because
the verifier knows which key was once trusted. Once classical
signatures can be forged, a verifier cannot distinguish a signature made
before that time from a forgery made after it, unless independent
evidence shows when the signature existed. Evidence that remains
meaningful therefore needs, in addition to the signed object:

* evidence of the time of signing that does not itself depend on a
  classical signature, such as a timestamp or a transparency log entry
  protected with post-quantum algorithms,
* the validated chain of keys and statements as it stood at that time,
* the revocation status at that time, and
* the algorithm policy under which the object was accepted.

Package provenance systems, which combine workload identity tokens,
certificates, transparency logs, and trust roots, face the same
requirement {{PQWS.GITHUB}}. So do records of delegation for software
agents that are retained for audit
{{I-D.uppalapati-wimse-pq-agent-identity}}.

For long-lived credentials the alternative to archival validation is
reissuance: the issuer signs the credential again with a post-quantum
key before classical signatures stop being acceptable. Reissuance for
credentials with a holder key follows pattern 2
({{sec-pattern-proof}}).

Short signed-object validity reduces the overlap window during a
rollout. Long-lived key bindings and trust relationships determine how
much coordination a migration needs. Long-lived evidence determines
what has to be archived. These are three different problems.

# Workload Identity as a Case Study {#sec-wimse}

The WIMSE architecture {{I-D.ietf-wimse-arch}} applies the same building
blocks to workloads, service meshes, and calls between software agents
and tools. It is a useful test of the model because it separates the
workload credential from the proof made for each request, and because
no user or browser is involved that would hide the cost of each request.

Workload Identity Token:
: The WIT {{I-D.ietf-wimse-workload-creds}} is a JWT signed by a
  Workload Identity Server. It carries the workload identifier and the
  workload public key in `cnf.jwk`. In the terms of {{sec-model}} it is
  a binding object, its signer key is an issuer key, and the mapping
  from a trust domain to that issuer key is a trust anchor provisioned
  by other means. A WIT that is valid for a few hours can thus depend
  on a trust-domain root that is stable for years.

Workload Proof Token:
: The WPT {{I-D.ietf-wimse-wpt}} is a JWT signed with the WIT-bound key
  for each request. A rollover of the workload key follows pattern 2
  and is an issuance event at the Workload Identity Server. A rollover
  of the key of the Workload Identity Server follows pattern 1. A
  change of the trust-domain anchor follows pattern 3.

HTTP message signatures:
: {{I-D.ietf-wimse-http-signature}} profiles {{RFC9421}} and takes the
  key and the algorithm from the WIT instead of from signature
  parameters. This simplifies key distribution and couples the
  validation of the signature to the WIT. {{RFC9964}} defines ML-DSA
  for JOSE and COSE. Whether an interoperable ML-DSA algorithm for HTTP
  Message Signatures is available has to be checked separately and
  cannot be inferred from JOSE support.

Workload Identity Certificates:
: With mutual TLS {{I-D.ietf-wimse-mutual-tls}}, the proof is part of
  the TLS handshake and is covered by assumption A1. Which trust-domain
  anchors authorize a workload identity remains an application-layer
  question.

Related work in the WIMSE working group and around it covers adjacent
parts of the problem: metadata and discovery for agent environments
{{I-D.ietf-wimse-aims}}, discovery of trust-domain anchors
{{I-D.schwenkschuster-wimse-trust-domain-discovery}}, post-quantum
requirements for agent identity
{{I-D.uppalapati-wimse-pq-agent-identity}}, and preservation of workload
attestation evidence across intermediaries
{{I-D.reddy-wimse-workload-attestation}}. Chains of calls that cross
trust domains {{I-D.ietf-oauth-identity-chaining}}
{{I-D.ietf-oauth-transaction-tokens}} add one dependency chain for each
hop.

# Deployment Observations {#sec-observations}

The model in this document was informed by deployment reports at the IAB
Workshop on Accelerating the Deployment of Post-Quantum Authentication
{{IAB.PQWS}}. The following points are the reading of those reports
taken in this document and are not statements by the presenters.

* A national identity service based on OAuth, OpenID Connect, and
  verifiable credentials reported that coordinating a rollout across
  many external relying parties, and the limits of existing
  infrastructure on message sizes, are first-order engineering problems
  even when suitable algorithms exist {{PQWS.GDS}}.
* A migration of an electronic identity PKI was ordered such that reader
  infrastructure and backends were prepared before credentials were
  issued {{PQWS.DTRUST}}. For OAuth and WIMSE, the corresponding
  principle is to prepare and authenticate verifiers and trust material
  before issuing anything that depends on the new algorithms.
* Package provenance depends on workload identity tokens, certificates,
  logs, and trust roots together, and on time-based policies for
  cryptographic material {{PQWS.GITHUB}}. A signature is one edge in a
  larger graph of dependencies.

Independently, {{OpenID.PQ}} reports on the state of JWT libraries,
finds the key set parsing problem described in {{sec-coexist}}, and
recommends that relying parties be able to verify post-quantum
signatures before such tokens are issued and that post-quantum TLS be
given priority.

# Open Questions and Evaluation {#sec-questions}

## Candidate Gaps

The questions in {{tab-gaps}} are hypotheses to be validated. They are
not claims that the cited specifications are deficient. For each, the
first step is to determine whether the remaining problem is a missing
protocol facility, a missing profile or interoperability convention, or
an operational requirement on deployments.

| Area | Existing mechanisms | Question |
|---|---|---|
| Issuer key rollover | AS and OP metadata, `jwks_uri` | Are published keys, caching behavior, and verifier algorithm policy sufficient for a reliable cutover to ML-DSA? How does an issuer learn that verifiers are ready? |
| Algorithm selection | `*_alg_values_supported`, client registration | Can a common approach to preference and per-verifier selection serve ID Tokens, access tokens, and assertions, instead of one mechanism for each? |
| Client keys | Client `jwks` and `jwks_uri` | Can clients move between algorithm families without manual updates of their registration? |
| Attestation-based client authentication | Attester JWT, PoP JWT, algorithm metadata | What are the separate lifecycle and trust requirements for attester keys and instance keys? |
| Cross-domain assertions | JWT grants, issuer discovery | Which decisions about issuer trust remain bilateral, and which can be automated securely? |
| OpenID Federation | Trust Chains, signed key sets, historical keys, key rollover | How is a migration of a Trust Anchor from a classical algorithm to ML-DSA staged, and how is historic proof preserved? |
| Long-lived credentials | Issuer metadata, issuer and holder signatures, status | What do archival validation and reissuance require once classical signatures are no longer acceptable? |
| Workload trust anchors | Provisioned issuers and trust-domain anchors | Can trust-bundle discovery reduce static provisioning without weakening issuer authorization? |
| Workload proof keys | `cnf.jwk`, WPT, HTTP message signatures | How do new proof keys propagate without disrupting valid workload identities? Is an interoperable ML-DSA algorithm for HTTP Message Signatures available? |
| Per-request size | Thumbprints, PAR, introspection, mutual TLS | Is a way needed to convey a proof key once for many requests? |
| Policy | Local configuration | How is a policy that accepts only post-quantum algorithms expressed while classical algorithms remain mandatory to implement? |
| Delegation evidence | Transaction Tokens, agent identity work | Which signed hops, key histories, policies, and timestamps have to be preserved for later verification? |
| Common model | This document | Can one rollover model cover workload trust bundles and federation Trust Anchors, or do their authorization semantics differ too much? |
{: #tab-gaps title="Candidate Gaps"}

## Reference Scenarios

A small set of reference deployments would make the discussion testable.

S1: Single-domain OAuth.
: One AS, several RSs, an issuer-bound JWK Set, and post-quantum TLS.
  Measure the time from publishing an ML-DSA key until every verifier is
  ready, the overlap window, and the behavior of caching and offline
  verifiers. This is the baseline in which existing discovery is
  expected to perform well.

S2: Cross-domain OAuth and attestation.
: An AS accepts an identity assertion or a client attestation from
  another authority. Rotate the key of the assertion issuer or attester
  and the proof key of the client independently. Record which updates
  are automated and which need a policy decision.

S3: Federation with a long-lived credential.
: Rotate a subordinate key, then a Federation Entity Key, then the Trust
  Anchor. Verify a historical credential or an archived signed
  statement across each change. Record which historical material is
  necessary.

S4: Workload call across systems.
: Issue a WIT with a workload public key and authenticate repeated
  requests with a WPT or an HTTP message signature. Migrate the
  workload proof key, the WIT issuer key, and the trust-domain anchor
  separately. Measure bytes transferred, latency, signing and
  verification time, key-distribution delay, and recovery from failures
  across trust domains and proxies.

For each scenario, the following should be collected at a minimum: the
six intervals of {{sec-terminology}} for every element of the chain, the
source of the initial trust relationship, the algorithm policy
configuration, cache durations and refresh triggers, and recovery after
a rollover that was timed incorrectly.

# Summary {#sec-summary}

1. Token lifetime is a weak predictor of migration complexity. The
   lifecycle of the signing key, the bindings to that key, and the
   authority that authenticates it matter more.
2. Discovery is not trust establishment. Metadata and `jwks_uri`
   automate the rollover of keys below an issuer that is already
   trusted. Issuer authorization and the distribution of trust anchors
   remain matters of policy and configuration.
3. Three migration patterns have different properties: rollover of an
   issuer key, rollover of a bound proof key, and rollover of a trust
   anchor. The third has an additional deadline: a classical anchor can
   introduce its successor only while its own signatures cannot be
   forged.
4. Coexistence of classical and post-quantum keys needs attention before
   the first post-quantum key is published, because of verifier
   behavior for unknown keys and because of the granularity at which
   algorithms are selected.
5. OpenID Federation is important prior art for signed key sets, key
   rollover, and historical keys, and should be examined before new
   mechanisms for signing or distributing keys are proposed.
6. Workload identity shows the per-request cost most clearly, since
   every request carries a signed credential and a second signature.
7. Long-lived credentials and retained evidence differ from live
   validation. They require a statement of what has to remain
   verifiable, for how long, and under which policies.

# Security Considerations {#sec-security}

This document is about security throughout. This section collects the
points that are easy to miss.

Weakest element of a chain:
: Migrating one signature in a dependency chain ({{sec-chain}}) does not
  make the chain post-quantum secure. An attacker who can forge
  classical signatures attacks the element that still relies on them:
  the binding object, the issuer key, the trust anchor, or the TLS
  server authentication that protects key retrieval.

Dependence on TLS:
: Keys retrieved from a `jwks_uri` are as authentic as the TLS server
  authentication of that URL. Assumption A1 is therefore a precondition
  for the post-quantum security of most OAuth and OpenID Connect
  signatures and not a side issue. An ML-DSA key that is fetched over a
  connection authenticated with a classical certificate chain can be
  substituted by an attacker who can forge that chain. Deployments that
  cannot rely on A1 need key authentication that does not depend on
  TLS, such as a signed key set chained to a post-quantum trust anchor.

Downgrade:
: During coexistence, an attacker benefits if a verifier accepts a
  classical signature where a post-quantum signature was intended.
  Algorithm agreement mechanisms do not prevent this. Only the policy
  of the verifier does (assumption A3). An issuer that has moved to
  ML-DSA but still publishes a classical key, to verifiers that still
  accept the classical algorithm, has not removed the classical attack
  surface. Verifiers should bind the accepted algorithm to the issuer
  and the purpose, and follow {{RFC8725}}.

Timing of forgery:
: Unlike confidentiality, signatures are not subject to recording for
  later decryption. A classical signature that is verified and acted
  upon before a cryptographically relevant quantum computer exists is
  not affected afterwards. The exposure concerns signatures that are
  verified after that point: long-lived credentials, retained evidence
  ({{sec-evidence}}), long-lived key bindings, and statements with which
  a classical trust anchor introduces its successor
  ({{sec-pattern-anchor}}).

Trust anchor substitution:
: A mechanism that distributes trust anchors automatically is a target.
  If the acceptance of a new anchor depends only on retrieval from a
  URL, control over that URL, or over its TLS authentication, is control
  over the trust domain. Discovery of an anchor is to be kept separate
  from the decision to trust it.

Availability:
: Larger keys and signatures ({{sec-size}}) can exceed limits in servers
  and intermediaries, which turns a cryptographic upgrade into an
  outage. Publishing a new key type can break verifiers that reject key
  sets with unknown entries ({{sec-coexist}}). Larger objects also raise
  the cost of verification work that an unauthenticated party can
  trigger. Rollouts should be staged and should have a way back.

# IANA Considerations

This document has no IANA actions.

--- back

# Acknowledgments
{:numbered="false"}

This document builds on discussions at and after the IAB Workshop on
Accelerating the Deployment of Post-Quantum Authentication, held
in Prague in October 2026.

Thanks to Francis Lewis, Jess Winterborne, Zach Steindler,
Jan Klaußner, Mike Ounsworth, and Yaroslav Rosomakho, whose
presentations and remarks at that workshop informed this document.
