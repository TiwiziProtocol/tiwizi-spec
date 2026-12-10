# Volunteer contribution profile v0.1.1 — PROPOSED REVISION

> **DRAFT — NOT ADOPTED. NOT NORMATIVE UNTIL FOUNDER APPROVAL.**
> This file is a _proposal_ prepared for the founder's review. The frozen baseline [`spec/v0.1/specification.md`](../../v0.1/specification.md), the JSON Schema and the JSON-LD context are **unchanged** and remain the only specification of record. Nothing here changes a frozen identifier (`urn:volunteer-protocol:v0.1:*`, `VolunteerContributionCredential`, the context URN, `@volunteer-protocol/*` package names, the `DataIntegrityProof` / `eddsa-rdfc-2022` proof format), the data model or the proof format. Nothing here is a claim of conformance to any standard or of independent interoperability.
>
> Companion document with the change table and the decision papers: [`SPECIFICATION_REVISION_PROPOSAL.md`](../SPECIFICATION_REVISION_PROPOSAL.md).

## 0. How to read this draft

Three markers show what each part of the draft is:

| Marker                                             | Meaning                                                                                                                                                                                                       |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **[EDITORIAL]**                                    | Same obligation as the frozen text, restated for structure, identifiers or key-word hygiene. No conformant implementation of v0.1 has to change.                                                              |
| **[NORMATIVE CHANGE — requires founder approval]** | The statement adds, tightens or removes an obligation compared with the frozen text. Listed in the change table of the companion document. It is written here as a proposal and has no force unless approved. |
| **[OPEN — founder decision]**                      | The frozen text is unresolved. Options appear in square brackets and **none is selected**. A decision paper (DP-n) in the companion document gives alternatives, trade-offs and a recommendation.             |

"Implementation note" paragraphs are **non-normative**. They describe what the synthetic reference implementation does and why, so that a reader can tell a protocol rule from an implementation choice. They contain no BCP 14 key words.

When in doubt a change is marked normative.

## 1. Status and scope

The profile defines a verifiable credential recording one approved volunteer contribution, issued by an organisation about an issuer-scoped pseudonymous subject, secured with a Data Integrity proof and carrying one revocation status entry. It builds on [VC-DATA-MODEL-2.0], [VC-DATA-INTEGRITY], [VC-DI-EDDSA] and [VC-BITSTRING-STATUS-LIST]; where this profile and those Recommendations conflict, the Recommendations take precedence. [EDITORIAL]

The context identifier and vocabulary URNs are internal placeholders pending naming and namespace review; no production identifier is established. They are frozen for v0.1. [EDITORIAL]

This profile is provisional and not production-ready. This sentence replaces the frozen sentence "MUST and MUST NOT describe target behavior, not assertions of implementation", which is a status remark and could be read as weakening the key words (see section 2). [EDITORIAL]

### 1.1 Non-goals (TIW-SCOPE-001, informative)

This profile does not provide, and no implementation of it may be assumed to provide: selective disclosure, holder binding, replay protection, any guarantee that a claim is true, or compatibility with Open Badges. Domain control by an issuer establishes a relationship between a domain and a key, not organisational trust. [EDITORIAL — restates frozen SPEC-030 and the frozen sentence on domain control]

## 2. Conventions

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 [RFC2119] [RFC8174] when, and only when, they appear in all capitals, as shown here. **[EDITORIAL — the frozen draft lacks this sentence; its absence was finding 1 in SPECIFICATION_REVIEW.md]**

Requirement identifiers have the form `TIW-<AREA>-<NNN>`. Areas: `CONF` conformance, `CRED` credential document, `CTX` contexts, `PRIV` privacy, `ISS` issuer, `STAT` status, `VER` verifier, `NET` network resolution, `SCOPE` scope. An identifier is never reused. A requirement that is withdrawn keeps its identifier marked withdrawn. Each requirement is one sentence with one key word where possible, so a test can cite exactly one identifier.

Implementation notes are non-normative. Examples and notes use lower-case "must" freely.

## 3. Conformance

### 3.1 Classes

| Class                            | Short name      | What it is                                                                                                                                              |
| -------------------------------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Conforming credential            | **Credential**  | A JSON-LD document that satisfies every requirement in section 6 that applies to documents.                                                             |
| Conforming status list           | **Status List** | A Bitstring Status List credential that satisfies section 8 requirements that apply to documents.                                                       |
| Conforming issuer                | **Issuer**      | A system that creates, corrects and revokes credentials and satisfies sections 6 (as producer), 7 and 8 (as publisher of the status list it refers to). |
| Conforming status list publisher | **Publisher**   | The role that signs and publishes Status Lists. In v0.1 this is the issuer's own role; the class exists so a deployment may separate it from issuing.   |
| Conforming verifier              | **Verifier**    | A system that evaluates a credential and reports the outcomes in section 9 and satisfies sections 9 and 10.                                             |

**TIW-CONF-001** An implementation MUST NOT claim conformance to a class unless it satisfies every MUST and MUST NOT requirement assigned to that class. **[NORMATIVE CHANGE — requires founder approval]** (new meta-requirement; the frozen draft defines no classes)

**TIW-CONF-002** A claim of conformance MUST name the class, the profile revision and the evidence used. **[NORMATIVE CHANGE — requires founder approval]**

**TIW-CONF-003** [OPEN — founder decision: whether a conformance claim additionally requires passing a published test-vector suite owned by the specification, [required] / [recommended] / [not required in v0.1].] See DP-9.

Implementation note: the reference implementation is a synthetic engineering reference. Its conformance status against each class is in `CAPABILITY_MATRIX.md` (private archive) and [`OFFICIAL_CONFORMANCE_REPORT.md`](https://github.com/TiwiziProtocol/tiwizi-conformance/blob/main/reports/OFFICIAL_CONFORMANCE_REPORT.md); no class is claimed by this draft.

### 3.2 Independent implementations

Conformance classes allow independent implementations. A second implementation is **independent** for the purpose of any statement about interoperability only if it does not reuse the first implementation's RDF canonicalization and Data Integrity verification code. Independence of implementation is distinct from independent review by a third party. [EDITORIAL — definition added to support interoperability statements; no obligation]

## 4. References

### 4.1 Normative references

| Tag                        | Reference                                                                                                                                                                                                                                                                                                                                                                            |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [RFC2119]                  | S. Bradner. _Key words for use in RFCs to Indicate Requirement Levels_. BCP 14, RFC 2119, March 1997. <https://www.rfc-editor.org/rfc/rfc2119>                                                                                                                                                                                                                                       |
| [RFC8174]                  | B. Leiba. _Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words_. BCP 14, RFC 8174, May 2017. <https://www.rfc-editor.org/rfc/rfc8174>                                                                                                                                                                                                                                          |
| [RFC3339]                  | G. Klyne, C. Newman. _Date and Time on the Internet: Timestamps_. RFC 3339, July 2002. <https://www.rfc-editor.org/rfc/rfc3339>                                                                                                                                                                                                                                                      |
| [RFC3986]                  | T. Berners-Lee, R. Fielding, L. Masinter. _Uniform Resource Identifier (URI): Generic Syntax_. STD 66, RFC 3986, January 2005. <https://www.rfc-editor.org/rfc/rfc3986>                                                                                                                                                                                                              |
| [VC-DATA-MODEL-2.0]        | _Verifiable Credentials Data Model v2.0_. W3C Recommendation, 15 May 2025. <https://www.w3.org/TR/2025/REC-vc-data-model-2.0-20250515/>                                                                                                                                                                                                                                              |
| [VC-DATA-INTEGRITY]        | _Verifiable Credential Data Integrity 1.0_. W3C Recommendation, 15 May 2025. <https://www.w3.org/TR/2025/REC-vc-data-integrity-20250515/>                                                                                                                                                                                                                                            |
| [VC-DI-EDDSA]              | _Data Integrity EdDSA Cryptosuites v1.0_. W3C Recommendation, 15 May 2025 (defines `eddsa-rdfc-2022`). <https://www.w3.org/TR/2025/REC-vc-di-eddsa-20250515/>                                                                                                                                                                                                                        |
| [VC-BITSTRING-STATUS-LIST] | _Bitstring Status List v1.0_. W3C Recommendation, 15 May 2025. <https://www.w3.org/TR/2025/REC-vc-bitstring-status-list-20250515/>                                                                                                                                                                                                                                                   |
| [RDF-CANON]                | _RDF Dataset Canonicalization_ (RDFC-1.0). W3C Recommendation, 21 May 2024. <https://www.w3.org/TR/2024/REC-rdf-canon-20240521/>                                                                                                                                                                                                                                                     |
| [JSON-LD11]                | _JSON-LD 1.1_. W3C Recommendation, 16 July 2020. <https://www.w3.org/TR/2020/REC-json-ld11-20200716/>                                                                                                                                                                                                                                                                                |
| [CID]                      | _Controlled Identifiers v1.0_. W3C Recommendation, 15 May 2025 (defines the `Multikey` verification method type used for issuer keys). <https://www.w3.org/TR/2025/REC-cid-1.0-20250515/>                                                                                                                                                                                            |
| [JSON-SCHEMA-2020-12]      | _JSON Schema: A Media Type for Describing JSON Documents_, Internet-Draft draft-bhutton-json-schema-01 (the 2020-12 dialect), and _JSON Schema Validation_, draft-bhutton-json-schema-validation-01. These are Internet-Drafts, not RFCs, and have expired. <https://json-schema.org/draft/2020-12/json-schema-core>, <https://json-schema.org/draft/2020-12/json-schema-validation> |

Each entry was checked against its publisher's page on 2026-12-09 (title; the date or revision shown on the page). The CID Recommendation is listed because `Multikey` is defined there; whether the profile should cite it normatively is an editorial question for the editors (see DP-6).

### 4.2 Informative references

| Tag       | Reference                                                                                                                                             |
| --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| [RFC8032] | S. Josefsson, I. Liusvaara. _Edwards-Curve Digital Signature Algorithm (EdDSA)_. RFC 8032, January 2017. <https://www.rfc-editor.org/rfc/rfc8032>     |
| [RFC3161] | C. Adams et al. _Internet X.509 Public Key Infrastructure Time-Stamp Protocol (TSP)_. RFC 3161, August 2001. <https://www.rfc-editor.org/rfc/rfc3161> |

[RFC3161] is cited only because it is one alternative considered in DP-2 (historical key authorization). Citing it does not select it.

## 5. Terminology

**Issuer**: the organisation, identified by an HTTPS URL, that signs credentials. **Verification method**: a `Multikey` public key document referenced by the proof. **Pseudonym**: the issuer-scoped opaque identifier used as `credentialSubject.id`. **Status List**: the signed Bitstring Status List credential referenced by `credentialStatus.statusListCredential`. **Local issuer trust**: a verifier's own policy decision that an issuer is acceptable; it is never inferred from the credential. **Reservation**: an issuer-private record that holds a credential id and status index before the credential is signed and published. [EDITORIAL]

## 6. Credential requirements (class: Credential)

Requirements restate the frozen text and the frozen schema [`credential.schema.json`](../../v0.1/schemas/credential.schema.json). The schema is not changed.

| ID           | Requirement                                                                                                                                                                                                            | Frozen origin | Marker                                                                              |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- | ----------------------------------------------------------------------------------- |
| TIW-CRED-001 | A credential MUST have an `id` that is a URI [RFC3986] and is opaque.                                                                                                                                                  | SPEC-003      | [EDITORIAL]                                                                         |
| TIW-CRED-002 | A credential `id` MUST be unique among the credentials of its issuer.                                                                                                                                                  | SPEC-003      | [EDITORIAL] — frozen text says "unique"; scope stated as per issuer (see ISS-006)   |
| TIW-CRED-003 | A credential MUST have `@context` equal to the pair of the VC Data Model 2.0 context and the profile context, in that order, and `type` equal to `VerifiableCredential` followed by `VolunteerContributionCredential`. | schema        | [EDITORIAL] — restates the frozen schema                                            |
| TIW-CRED-004 | A credential MUST have a `validFrom` that is an RFC 3339 timestamp with a time-zone offset.                                                                                                                            | SPEC-004, 009 | [EDITORIAL]                                                                         |
| TIW-CRED-005 | A credential MAY have a `validUntil`; if present it MUST be an RFC 3339 timestamp with a time-zone offset and MUST be later than `validFrom`.                                                                          | SPEC-004, 014 | [EDITORIAL] — "optional" rewritten with MAY                                         |
| TIW-CRED-006 | A credential MUST have exactly one `credentialSubject`, whose `id` is one issuer-scoped opaque URI.                                                                                                                    | SPEC-005      | [EDITORIAL]                                                                         |
| TIW-CRED-007 | A credential subject MUST have exactly one `contribution`.                                                                                                                                                             | SPEC-006      | [EDITORIAL]                                                                         |
| TIW-CRED-008 | A credential MUST have exactly one `credentialStatus` entry, of type `BitstringStatusListEntry` and `statusPurpose` `revocation`.                                                                                      | SPEC-006      | [EDITORIAL] — purpose and type restate the schema                                   |
| TIW-CRED-009 | A credential MUST carry a `proof` of type `DataIntegrityProof`, cryptosuite `eddsa-rdfc-2022` and `proofPurpose` `assertionMethod`.                                                                                    | SPEC-007      | [EDITORIAL]                                                                         |
| TIW-CRED-010 | A contribution MUST have an `activityId` that is an opaque URI.                                                                                                                                                        | SPEC-008      | [EDITORIAL]                                                                         |
| TIW-CRED-011 | A contribution MUST have `start` and `end` as RFC 3339 timestamps with a time-zone offset.                                                                                                                             | SPEC-009      | [EDITORIAL]                                                                         |
| TIW-CRED-012 | A contribution `end` MUST be later than its `start`.                                                                                                                                                                   | SPEC-013      | [EDITORIAL]                                                                         |
| TIW-CRED-013 | A contribution `approvedMinutes` MUST be a positive integer and MUST NOT exceed the whole minutes between `start` and `end`.                                                                                           | SPEC-010      | [EDITORIAL] — "elapsed time" stated as the interval between `start` and `end`       |
| TIW-CRED-014 | A contribution `role` MUST be text of 1 to 120 characters.                                                                                                                                                             | SPEC-011      | [EDITORIAL] — the frozen text says "bounded"; 1 to 120 is the frozen schema's bound |
| TIW-CRED-015 | A contribution `approvalMethod` MUST be `manual_review` or `reviewed_attendance`.                                                                                                                                      | SPEC-012      | [EDITORIAL]                                                                         |

Implementation note: the reference implementation enforces TIW-CRED-003, -006, -007, -008, -009 and -010 to -015 in the JSON Schema (Ajv 2020-12, draft 2020-12) and the interval and minute rules in a separate semantic check, because the schema checks syntax only (see TIW-VER-008). The schema accepts any URI for `id`, `issuer` and `activityId`; whether `urn:uuid:` is required is open (DP-5).

## 7. Contexts and privacy (classes: Credential, Issuer, Verifier)

| ID           | Requirement                                                                                                           | Frozen origin | Marker      |
| ------------ | --------------------------------------------------------------------------------------------------------------------- | ------------- | ----------- |
| TIW-CTX-001  | An issuer MUST produce credentials whose JSON-LD contexts are limited to the pinned contexts of the profile revision. | SPEC-027      | [EDITORIAL] |
| TIW-CTX-002  | A verifier MUST pin the contexts it accepts and MUST reject a credential that uses any other context.                 | SPEC-027      | [EDITORIAL] |
| TIW-PRIV-001 | An issuer MUST NOT encode contact data, government identifiers or private evidence in a pseudonym or an `activityId`. | SPEC-015      | [EDITORIAL] |

Implementation note: reuse of one pseudonym across credentials lets anyone holding them correlate the credentials; per-credential pseudonyms reduce correlation but complicate the issuer's own records. This is a privacy trade-off, not a protocol rule, and no requirement is proposed here (DP-8). TIW-PRIV-001 is not machine-checkable; it is an operator and policy control. The reference implementation does not enforce it.

## 8. Issuer requirements (class: Issuer)

| ID          | Requirement                                                                                                                                                                                                                                                                                                       | Frozen origin | Marker                                                                                                                                                   |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| TIW-ISS-001 | An issuer MUST have an HTTPS identity.                                                                                                                                                                                                                                                                            | SPEC-001      | [EDITORIAL]                                                                                                                                              |
| TIW-ISS-002 | An issuer identifier MUST be an `https` URL without user information or fragment.                                                                                                                                                                                                                                 | (new)         | [NORMATIVE CHANGE — requires founder approval] — the reference rejects other forms (`key-history.mjs`, `validIssuer`); the frozen schema accepts any URI |
| TIW-ISS-003 | An issuer MUST have an explicitly authorised verification method for the `assertionMethod` purpose.                                                                                                                                                                                                               | SPEC-002      | [EDITORIAL]                                                                                                                                              |
| TIW-ISS-004 | An issuer MUST verify scoped organisational authorisation and approval before issuing a credential.                                                                                                                                                                                                               | SPEC-016      | [EDITORIAL]                                                                                                                                              |
| TIW-ISS-005 | An issuer MUST NOT issue a credential for a cancelled or unapproved activity.                                                                                                                                                                                                                                     | SPEC-016      | [EDITORIAL]                                                                                                                                              |
| TIW-ISS-006 | An issuer MUST enforce uniqueness of source and version transactionally. No uniqueness across issuers is implied.                                                                                                                                                                                                 | SPEC-017      | [EDITORIAL]                                                                                                                                              |
| TIW-ISS-007 | An issuer MUST handle overlapping contributions of one subject as follows: **[OPEN — founder decision:** (A) [reject the second request]; (B) [hold the second request for manual review and not issue it until a reviewer approves]; (C) [issue and mark for review]; (D) [no rule: left to issuer policy]**]**. | SPEC-018      | [OPEN — founder decision] see DP-1; the definition of "overlap" is part of the decision                                                                  |
| TIW-ISS-008 | An issuer MUST NOT edit a signed credential.                                                                                                                                                                                                                                                                      | SPEC-019      | [EDITORIAL]                                                                                                                                              |
| TIW-ISS-009 | An issuer MUST correct a credential by creating a new credential with a new status index, revoking the superseded credential, and retaining a private relation between the two.                                                                                                                                   | SPEC-020      | [EDITORIAL]                                                                                                                                              |
| TIW-ISS-010 | An issuer MUST NOT treat a replacement credential as current until revocation of the superseded credential is published.                                                                                                                                                                                          | SPEC-021      | [EDITORIAL]                                                                                                                                              |
| TIW-ISS-011 | An issuer MUST keep a correction pending, and MUST NOT report it as complete, when any step fails; a durable recovery process MUST be able to resume it.                                                                                                                                                          | SPEC-021      | [EDITORIAL] — frozen text: "failures MUST remain pending"                                                                                                |

Implementation note (non-normative). The reference implementation uses SQLite (`node:sqlite`) with one writer per issuer storage (a reference choice, REF-03). Its reservation check for TIW-ISS-007 is summarised in DP-1: it rejects with `CONTRIBUTION_OVERLAP` (HTTP 409) any request whose interval overlaps an existing non-revoked credential of the **same issuer and the same subject**, whatever the activity; it has no review workflow. This is the reference's behaviour, not a protocol rule.

### 8.1 Status requirements (classes: Status List, Publisher)

| ID           | Requirement                                                                                                                                                                                  | Frozen origin | Marker                                                                                                                                               |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| TIW-STAT-001 | A Status List MUST conform to [VC-BITSTRING-STATUS-LIST], with `statusPurpose` `revocation`, and MUST be secured by a Data Integrity proof.                                                  | SPEC-006, 025 | [EDITORIAL] — the proof requirement follows from the frozen "signature … of status lists … MUST be checked"                                          |
| TIW-STAT-002 | A Status List MUST be issued by the same issuer as the credentials that refer to it.                                                                                                         | (new)         | [NORMATIVE CHANGE — requires founder approval] — the reference verifies same-issuer authorisation of the list                                        |
| TIW-STAT-003 | A publisher MUST NOT clear a revocation bit once it is published. Revocation is irreversible in this profile.                                                                                | SPEC-024      | [NORMATIVE CHANGE — requires founder approval] — the frozen text states irreversibility as a fact without a key word; this gives it a key word       |
| TIW-STAT-004 | A Status List MUST carry `validFrom` and `validUntil`. The permitted interval, and any obligation to publish a replacement before `validUntil`, are **[OPEN — founder decision: see DP-4]**. | SPEC-025      | [NORMATIVE CHANGE — requires founder approval] for the presence of both fields (the reference requires them); [OPEN — founder decision] for the rest |
| TIW-STAT-005 | A `statusListIndex` MUST be an unsigned decimal integer string without leading zeros, as constrained by the schema.                                                                          | schema        | [EDITORIAL]                                                                                                                                          |

Implementation note: the reference HTTP server's issuer runtime sets `validUntil` to `validFrom` plus one hour (REF-01) and a verifier policy `maxStatusAgeMs` (no default; the caller must provide one). These numbers are reference choices and are deliberately absent from the requirements.

## 9. Verifier requirements (class: Verifier)

### 9.1 Verification outcomes

A verifier reports the following **separate** outcomes. A verifier MUST NOT collapse them into one value.

| Outcome               | Values                           | What it says                                                                                                     |
| --------------------- | -------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `proof`               | `valid` · `invalid` · `unknown`  | The Data Integrity proof verifies, or does not, or could not be evaluated.                                       |
| `issuerAuthorization` | `valid` · `invalid` · `unknown`  | The verification method was authorised for the issuer's `assertionMethod` (at the time required by TIW-VER-006). |
| `status`              | `active` · `revoked` · `unknown` | The credential's revocation status under TIW-STAT requirements. `unknown` is never `active`.                     |
| `issuerTrust`         | **[OPEN — see DP-10]**           | Whether the verifier's own policy accepts this issuer. Never inferred from the credential or from reachability.  |
| `presenterIdentity`   | `not_checked`                    | Always `not_checked` in this profile (no holder binding).                                                        |
| `claimAccuracy`       | `not_checked`                    | Always `not_checked`: a valid credential is not evidence that the claim is true.                                 |

Implementation note: the reference `core` type `Outcome` is `valid | invalid | unknown | not_checked`. The SDK wrapper reports `issuerTrust: not_checked`; the HTTP API replaces it with `trusted | untrusted` computed from a tenant's configured issuer list. The two vocabularies differ today (DP-10). There is no `verified` boolean anywhere in the reference.

### 9.2 Requirements

| ID          | Requirement                                                                                                                                                                                                                                                                                                                                                                                           | Frozen origin        | Marker                                                                                                                       |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| TIW-VER-001 | A verifier MUST distinguish proof validity, issuer key authorisation, current status, local issuer trust, presenter identity and claim accuracy.                                                                                                                                                                                                                                                      | SPEC-022             | [EDITORIAL]                                                                                                                  |
| TIW-VER-002 | A verifier MUST NOT report the outcomes in 9.1 as a single boolean or single status.                                                                                                                                                                                                                                                                                                                  | SPEC-022             | [NORMATIVE CHANGE — requires founder approval] — makes explicit what "distinguish" implies                                   |
| TIW-VER-003 | A verifier MUST NOT report `presenterIdentity` or `claimAccuracy` as anything other than `not_checked`.                                                                                                                                                                                                                                                                                               | SPEC-030             | [NORMATIVE CHANGE — requires founder approval] — follows from the non-goals; the frozen text states them as non-claims       |
| TIW-VER-004 | A verifier MUST report `proof` as `valid` only if the proof is a Data Integrity proof with cryptosuite `eddsa-rdfc-2022` and `proofPurpose` `assertionMethod` that verifies under TIW-CRED-009.                                                                                                                                                                                                       | SPEC-007             | [NORMATIVE CHANGE — requires founder approval] — the reference rejects an unsupported suite or purpose (`PROOF_UNSUPPORTED`) |
| TIW-VER-005 | A verifier MUST NOT treat an issuer as trusted because its HTTPS identity or key document is reachable.                                                                                                                                                                                                                                                                                               | frozen text          | [EDITORIAL] — "Domain control establishes a key relationship, not organizational trust"                                      |
| TIW-VER-006 | A verifier MUST determine issuer key authorisation as follows: **[OPEN — founder decision:** (A) [against current issuer key state only]; (B) [against issuer key history, with the authorisation time established by independently authenticated evidence]; (C) [against an issuer-published, append-only key history]; (D) [against a timestamp token from a trusted time-stamping authority]**]**. | SPEC-026             | [OPEN — founder decision] see DP-2                                                                                           |
| TIW-VER-007 | A verifier MUST NOT use `proof.created` or the credential's `validFrom` as the time at which the verification method was authorised.                                                                                                                                                                                                                                                                  | ADR 0002             | [NORMATIVE CHANGE — requires founder approval] — conditional on the DP-2 decision; the reference never uses them as evidence |
| TIW-VER-008 | A verifier MUST evaluate JSON Schema validation, semantic validation, proof, issuer authorisation, status and issuer trust as separate steps. Schema validation checks syntax only.                                                                                                                                                                                                                   | SPEC-029             | [EDITORIAL]                                                                                                                  |
| TIW-VER-009 | A verifier MUST NOT report `status` as `active` when status could not be established (list absent, unreachable, stale, unsigned, wrong purpose or rolled back).                                                                                                                                                                                                                                       | SPEC-023             | [EDITORIAL]                                                                                                                  |
| TIW-VER-010 | A verifier MUST check the freshness, signature and purpose of a Status List, and MUST apply an anti-rollback check, under a configured policy.                                                                                                                                                                                                                                                        | SPEC-025             | [EDITORIAL] — numeric freshness and rollback parameters: [OPEN — DP-4]                                                       |
| TIW-VER-011 | A verifier MUST treat a credential outside its validity period (`validFrom` in the future, `validUntil` in the past) as follows: **[OPEN — founder decision:** (A) [fail the whole verification]; (B) [report a separate `validity` outcome]; (C) [report as an `issues` entry and keep other outcomes]**]**.                                                                                         | (not in frozen text) | [OPEN — founder decision] see DP-3                                                                                           |

Implementation note: the reference verifier fails the whole verification (`CREDENTIAL_INVALID`) for a not-yet-valid or expired credential (option A), because `validateSemantics` runs before proof verification. This is a reference choice, not a requirement in the frozen text.

### 9.3 Network resolution (class: Verifier, when it resolves documents)

| ID          | Requirement                                                                                                                                                                             | Frozen origin | Marker                                                                                                                    |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------- |
| TIW-NET-001 | A verifier that resolves documents over a network MUST resist server-side request forgery, DNS rebinding, redirect abuse, decompression bombs, resource exhaustion and status rollback. | SPEC-028      | [EDITORIAL] — scoped to verifiers that resolve; a verifier that is given all documents and resolves nothing is unaffected |

Implementation note: the reference resolver is opt-in (offline by default) and enforces port 443, exact-URL allow-lists, bounded size, time and decompression, address filtering and redirect revalidation (REF-02). Those limits are not protocol numbers. No independent penetration test has been done (Gate F).

## 10. Mapping from the frozen requirement identifiers

Every requirement of the frozen review ([`SPECIFICATION_REVIEW.md`](../../v0.1/SPECIFICATION_REVIEW.md), SPEC-001 to SPEC-030 and REF-01 to REF-06) is accounted for.

| Frozen ID | New identifier(s)                                   | Disposition                                       |
| --------- | --------------------------------------------------- | ------------------------------------------------- |
| SPEC-001  | TIW-ISS-001 (+ TIW-ISS-002 proposed)                | retained; syntax tightening proposed (normative)  |
| SPEC-002  | TIW-ISS-003                                         | retained                                          |
| SPEC-003  | TIW-CRED-001, TIW-CRED-002                          | split                                             |
| SPEC-004  | TIW-CRED-004, TIW-CRED-005                          | split                                             |
| SPEC-005  | TIW-CRED-006                                        | retained                                          |
| SPEC-006  | TIW-CRED-007, TIW-CRED-008                          | split                                             |
| SPEC-007  | TIW-CRED-009, TIW-VER-004 (proposed)                | retained; verifier side proposed (normative)      |
| SPEC-008  | TIW-CRED-010                                        | retained                                          |
| SPEC-009  | TIW-CRED-004, TIW-CRED-011                          | split                                             |
| SPEC-010  | TIW-CRED-013                                        | retained                                          |
| SPEC-011  | TIW-CRED-014                                        | retained                                          |
| SPEC-012  | TIW-CRED-015                                        | retained                                          |
| SPEC-013  | TIW-CRED-012                                        | retained                                          |
| SPEC-014  | TIW-CRED-005                                        | merged                                            |
| SPEC-015  | TIW-PRIV-001                                        | retained                                          |
| SPEC-016  | TIW-ISS-004, TIW-ISS-005                            | split                                             |
| SPEC-017  | TIW-ISS-006                                         | retained                                          |
| SPEC-018  | TIW-ISS-007                                         | **OPEN** (DP-1)                                   |
| SPEC-019  | TIW-ISS-008                                         | retained                                          |
| SPEC-020  | TIW-ISS-009                                         | retained                                          |
| SPEC-021  | TIW-ISS-010, TIW-ISS-011                            | split                                             |
| SPEC-022  | TIW-VER-001 (+ TIW-VER-002, -003 proposed)          | retained; two clarifications proposed (normative) |
| SPEC-023  | TIW-VER-009                                         | retained                                          |
| SPEC-024  | TIW-STAT-003                                        | key word added (normative)                        |
| SPEC-025  | TIW-STAT-004, TIW-VER-010                           | split; numbers **OPEN** (DP-4)                    |
| SPEC-026  | TIW-VER-006 (+ TIW-VER-007 proposed)                | **OPEN** (DP-2)                                   |
| SPEC-027  | TIW-CTX-001, TIW-CTX-002                            | split                                             |
| SPEC-028  | TIW-NET-001                                         | retained                                          |
| SPEC-029  | TIW-VER-008                                         | retained                                          |
| SPEC-030  | TIW-SCOPE-001, TIW-VER-003 (proposed)               | retained as informative; one requirement proposed |
| REF-01    | informative note after TIW-STAT-005                 | stays outside normative text                      |
| REF-02    | informative note after TIW-NET-001                  | stays outside normative text                      |
| REF-03    | informative note after TIW-ISS-011                  | stays outside normative text                      |
| REF-04    | informative note in DP-2                            | stays outside normative text                      |
| REF-05    | not mentioned (HTTP API is outside the profile)     | stays outside normative text                      |
| REF-06    | not mentioned (web verifier is outside the profile) | stays outside normative text                      |

New identifiers with no frozen counterpart: TIW-CONF-001, -002, -003 (conformance), TIW-ISS-002, TIW-STAT-002, TIW-STAT-005 (schema restatement), TIW-VER-002, -003, -004, -005 (restates frozen prose), -007, TIW-VER-011.

## 11. Frozen text not carried forward

- The status notice paragraph and the sentence "MUST and MUST NOT describe target behavior, not assertions of implementation": moved to section 1 as status prose. [EDITORIAL]
- "These issuer lifecycle operations are not implemented", "this is not implemented" and "no network resolver exists in this draft": superseded for the synthetic reference implementation (see the frozen document's own status notice). A normative profile does not describe implementation status; that lives in `CAPABILITY_MATRIX.md`. [EDITORIAL]
- "An HTTPS issuer key document and its historical authorization semantics are unresolved; the proof of concept uses a preloaded synthetic controller document": replaced by the open item TIW-VER-006 and DP-2, and by DP-6 (key-document hosting). [EDITORIAL]
