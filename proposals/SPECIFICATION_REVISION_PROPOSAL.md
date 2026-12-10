# Specification revision proposal — v0.1 to v0.1.1

> **PROPOSAL — FOR FOUNDER REVIEW. NOTHING HERE IS ADOPTED.** The frozen baseline `spec/v0.1/specification.md`, the JSON Schema, the JSON-LD context and every frozen identifier are unchanged. No normative change is applied silently: each is marked, listed in section 3, and waits for a decision. No gate changes: Gate B (specification consistency) stays **PARTIAL** and Gate D (independent interoperability) stays **BLOCKED**. Nothing here is a claim of conformance to any standard.

Draft text: [`proposals/v0.1.1-draft/specification.md`](v0.1.1-draft/specification.md). Inputs reviewed: `spec/v0.1/specification.md`, `spec/v0.1/SPECIFICATION_REVIEW.md` (SPEC-001 to SPEC-030, REF-01 to REF-06), `CAPABILITY_MATRIX.md`, `STANDARDS_CONFORMANCE_REPORT.md`, `RELEASE_GATES.md`, `DECISION_LOG.md`, `adr/0002-key-history-and-evidence.md`, and the issuer, verifier and core sources cited below. Date: 2026-12-09.

## 1. What the proposal does

| Item                        | What the draft does                                                                                                                                                                                                                                                                                                                                                                                                                         |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| BCP 14 terminology          | Adds the RFC 2119 / RFC 8174 sentence verbatim (finding 1 of `SPECIFICATION_REVIEW.md`), moves the "MUST … describe target behavior" remark to the status section (finding 2), gives optional behaviour MAY (finding 5).                                                                                                                                                                                                                    |
| Normative references        | 12 normative and 2 informative references with title, revision or date and URL, each checked against its publisher's page on 2026-12-09. The W3C items are the four 15 May 2025 Recommendations already cited by the frozen text, plus RDFC (21 May 2024), JSON-LD 1.1 (16 July 2020) and Controlled Identifiers 1.0 (15 May 2025, defines `Multikey`). JSON Schema 2020-12 is cited as the two expired Internet-Drafts it is published as. |
| Conformance classes         | Credential, Status List, Issuer, Publisher, Verifier (finding 6). Requires a claim to name the class, the revision and the evidence.                                                                                                                                                                                                                                                                                                        |
| Requirement identifiers     | `TIW-<AREA>-<NNN>`. Every frozen SPEC-xxx and REF-xx maps to a new identifier or to a non-normative note (section 10 of the draft). No requirement is lost.                                                                                                                                                                                                                                                                                 |
| Normative vs implementation | Section 8 and 9 carry the rules; "Implementation note" paragraphs hold reference choices (SQLite, HTTPS resolver limits, one-hour status validity, evidence authority) so they cannot be mistaken for protocol rules.                                                                                                                                                                                                                       |
| Responsibilities            | Issuer (section 8), Publisher (8.1) and Verifier (section 9) requirements are separated; the six verification outcomes are tabulated with their value sets and the reference's two vocabularies for `issuerTrust`.                                                                                                                                                                                                                          |
| SPEC-018 and SPEC-026       | Not resolved. Written as bracketed options in TIW-ISS-007 and TIW-VER-006, with decision papers DP-1 and DP-2 below.                                                                                                                                                                                                                                                                                                                        |
| What it does not do         | No change to the data model, schema, context, proof format or any frozen identifier. No new protocol capability. No claim of conformance, interoperability or production security.                                                                                                                                                                                                                                                          |

## 2. Counts

- Frozen requirements reconciled: 30 (SPEC-001 to SPEC-030) and 6 implementation choices (REF-01 to REF-06).
- Draft requirement identifiers: 15 CRED, 2 CTX, 1 PRIV, 11 ISS, 5 STAT, 11 VER, 1 NET, 3 CONF, 1 SCOPE (informative) = 50 (counted from the draft).
- By marker (counted from the draft's 50 identifiers): 36 editorial (including the informative TIW-SCOPE-001), 10 normative changes (TIW-CONF-001, -002; TIW-ISS-002; TIW-STAT-002, -003, -004 for the presence of `validFrom` and `validUntil`; TIW-VER-002, -003, -004, -007), 4 open (TIW-CONF-003, TIW-ISS-007, TIW-VER-006, TIW-VER-011). Two further open items have no identifier of their own: the TIW-STAT-004 interval and the `issuerTrust` value set. That is 6 open items in ten decision papers.

## 3. Change table

Marker meanings: **E** editorial (no obligation changes); **N** normative change, requires founder approval; **O** open, founder decision.

| ID                                      | Kind  | Change                                                                                                                                                                | Reference behaviour today                                         | Paper |
| --------------------------------------- | ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- | ----- |
| BCP 14 sentence                         | E     | Added verbatim.                                                                                                                                                       | n/a                                                               |       |
| Status remarks                          | E     | "MUST … target behavior" sentence moved to status; "not implemented" sentences removed (superseded).                                                                  | n/a                                                               |       |
| TIW-CRED-001 to -015                    | E     | One-sentence-per-requirement restatement of SPEC-003 to -014 and the schema; scope of "unique" stated per issuer; `role` bound 1 to 120 taken from the frozen schema. | Enforced by schema and `validateSemantics`.                       |       |
| TIW-CTX-001, -002                       | E     | Split of SPEC-027 into issuer and verifier sides.                                                                                                                     | `CONTEXT_NOT_PINNED` in `resolver.test.mjs`.                      |       |
| TIW-PRIV-001                            | E     | SPEC-015.                                                                                                                                                             | Not enforceable.                                                  | DP-8  |
| TIW-ISS-001, -003 to -006, -008 to -011 | E     | Restatement of SPEC-001, -002, -016, -017, -019 to -021.                                                                                                              | See `SPECIFICATION_REVIEW.md` section 2.                          |       |
| TIW-NET-001                             | E     | SPEC-028 scoped to verifiers that resolve.                                                                                                                            | Opt-in HTTPS resolver.                                            |       |
| TIW-VER-001, -005, -008, -009, -010     | E     | SPEC-022, frozen domain-control sentence, SPEC-029, SPEC-023, SPEC-025.                                                                                               | `verify.mjs`, `status.mjs`.                                       | DP-4  |
| TIW-CONF-001                            | **N** | A claim of conformance to a class requires every MUST of that class.                                                                                                  | n/a (no classes defined)                                          | DP-9  |
| TIW-CONF-002                            | **N** | A claim names class, revision and evidence.                                                                                                                           | n/a                                                               | DP-9  |
| TIW-ISS-002                             | **N** | Issuer identifier is an `https` URL without user information or fragment.                                                                                             | `validIssuer` in `key-history.mjs`; schema accepts any URI.       | DP-6  |
| TIW-STAT-002                            | **N** | Status List issued by the same issuer as the credentials that reference it.                                                                                           | Same-issuer authorisation checked in `status.mjs`.                |       |
| TIW-STAT-003                            | **N** | "Revocation is irreversible" becomes "a publisher MUST NOT clear a revocation bit".                                                                                   | Publication refuses bit clearing (checkpoints).                   |       |
| TIW-STAT-004 (presence)                 | **N** | Status List carries `validFrom` and `validUntil`.                                                                                                                     | Required (`validUntil` parsed and compared).                      | DP-4  |
| TIW-VER-002                             | **N** | Outcomes MUST NOT be collapsed into one boolean or status.                                                                                                            | No `verified` boolean exists; tests guard it.                     |       |
| TIW-VER-003                             | **N** | `presenterIdentity` and `claimAccuracy` are only ever `not_checked`.                                                                                                  | Always `not_checked`.                                             | DP-8  |
| TIW-VER-004                             | **N** | `proof` is `valid` only for `DataIntegrityProof` / `eddsa-rdfc-2022` / `assertionMethod`.                                                                             | Other suites throw `PROOF_UNSUPPORTED`.                           |       |
| TIW-VER-007                             | **N** | `proof.created` and `validFrom` are not evidence of authorisation time.                                                                                               | Never used as evidence (ADR 0002). Conditional on DP-2.           | DP-2  |
| TIW-CONF-003                            | **O** | Whether a conformance claim needs spec-owned vectors.                                                                                                                 | Vector directories are empty or minimal.                          | DP-9  |
| TIW-ISS-007                             | **O** | Overlapping contributions (SPEC-018).                                                                                                                                 | Reject (`OVERLAP`, HTTP 409); no review workflow.                 | DP-1  |
| TIW-VER-006                             | **O** | Historical key authorisation (SPEC-026).                                                                                                                              | `current` and `historical` modes; synthetic evidence authority.   | DP-2  |
| TIW-VER-011                             | **O** | Credential validity period handling.                                                                                                                                  | Expired or not-yet-valid credential fails the whole verification. | DP-3  |
| TIW-STAT-004 (interval)                 | **O** | Permitted interval and renewal; verifier max age; anti-rollback limits.                                                                                               | One hour (REF-01); `maxStatusAgeMs` required, no default.         | DP-4  |
| `issuerTrust` values                    | **O** | One vocabulary for `issuerTrust`.                                                                                                                                     | SDK `not_checked`; API `trusted` / `untrusted`.                   | DP-10 |

Other open items without a requirement in the draft: identifier form (DP-5), key-document hosting (DP-6), error codes (DP-7), holder binding and privacy extension points (DP-8).

## 4. Decision papers

Every paper uses: problem, evidence, alternatives with trade-offs, recommendation and the founder decision field. "Recommended" means the engineering recommendation only. **Every founder decision field below is PENDING.**

---

### DP-1 — SPEC-018: overlapping contributions

**Frozen text.** "It MUST enforce source/version uniqueness transactionally and handle local overlaps by review. No cross-organization uniqueness is implied."

**Problem.** "Handle … by review" is not testable: it names no definition of overlap, no outcome, and no review mechanism. Two issuers could both conform and behave oppositely. The credential data model has nowhere to record a review result.

**Evidence from the reference implementation.**

- `packages/issuer/src/sqlite.ts` `reserve()` (lines 189 to 194) rejects with `OVERLAP` when a row exists with the same `issuer` **and the same `subject`**, `state != 'revoked'`, and `start_ms < new end` and `end_ms > new start`. States are `reserved`, `active`, `correction_pending`, `revoked`, so a reserved or pending credential also blocks.
- The activity is **not** compared. Two different `activityId` values for one subject at overlapping times are rejected the same as a duplicate activity. The interval test is strict, so back-to-back contributions that touch at an instant do not overlap. Times are compared as parsed instants (`Date.parse`), so time-zone offsets do not matter.
- The correction path (lines 276 to 281) excludes the credential being superseded (`id != oldId`) and then applies the same rule to the replacement.
- A repeated request with the same `sourceVersion` and identical digest returns `duplicate` before the overlap check; a different digest returns `IDEMPOTENCY_CONFLICT`.
- The HTTP API maps it to `CONTRIBUTION_OVERLAP` (409) (`packages/api/src/lifecycle.ts`, line 75). `conformance/issuance.test.mjs` ("reservations persist, reject conflicts and overlapping contributions") asserts `OVERLAP` for the same subject and interval with a different `sourceVersion`.
- There is **no manual-review workflow**: no held state, no reviewer role, no override. In the reference, "review" means the operator looks at the rejection and submits a corrected request.
- The subject is an issuer-scoped pseudonym, so the check is necessarily issuer-local. The reference cannot and does not detect overlap across issuers.

**What "overlap" could mean** (a definition is part of any decision):

| Def | Rule                                                                         | Note                                                                                                                                                                       |
| --- | ---------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| O1  | Same issuer, same subject, intersecting intervals, any activity (reference). | Prevents double-counting a person's hours; blocks legitimate parallel roles.                                                                                               |
| O2  | Same issuer, same subject, same `activityId`, intersecting intervals.        | Allows parallel roles in different activities; allows an issuer to count the same hour twice across activities.                                                            |
| O3  | O1 unless the activities are declared compatible by issuer policy.           | Needs a policy input the protocol does not define.                                                                                                                         |
| O4  | Across issuers.                                                              | Needs a shared subject identifier across issuers, which is a correlation mechanism the frozen text deliberately excludes. Not viable without reversing the privacy design. |

**Alternatives for the outcome.**

| Option                                                            | Security / integrity                                                       | Privacy                                                           | Interoperability                                                             | Cost                                                     | Migration                                     |
| ----------------------------------------------------------------- | -------------------------------------------------------------------------- | ----------------------------------------------------------------- | ---------------------------------------------------------------------------- | -------------------------------------------------------- | --------------------------------------------- |
| **A. Reject** (MUST NOT issue; reference behaviour)               | Strongest against hour inflation; deterministic.                           | No extra data kept.                                               | Testable: two issuers behave the same for O1.                                | None (already implemented and tested).                   | None.                                         |
| **B. Hold for manual review**, issue only after explicit approval | Equal to A once approved; adds an audit trail.                             | A review queue holds subject and role data; needs access control. | Only "MUST NOT issue before approval" is testable; the review itself is not. | High: held state, reviewer identity, API and CLI, tests. | Additive new state; existing data unaffected. |
| **C. Issue and flag**                                             | Weak: double-counted hours are already signed; revocation is the only fix. | A private flag only (the data model cannot show it).              | Verifiers cannot see the flag.                                               | Medium.                                                  | Unclear.                                      |
| **D. No rule** (issuer policy)                                    | Weakest: nothing prevents inflation.                                       | Neutral.                                                          | Frozen MUST removed; nothing to test.                                        | None.                                                    | A weakening of the frozen text.               |

**Recommendation.** Option A with definition O1, scoped to one issuer and one subject, stated as a MUST NOT (reject), and with review described as a non-normative practice: an authorised reviewer who accepts an overlap resolves it by submitting a corrected request (or a correction) that no longer overlaps. This matches the reference and its tests, needs no data-model change, and makes the rule testable by independent implementations. Option B is the natural extension if real deployments need parallel roles; it should be a separate, later proposal. State explicitly that no cross-issuer detection is provided or implied.

**Founder decision: PENDING.** Choose outcome (A/B/C/D) and definition (O1/O2/O3).

---

### DP-2 — SPEC-026: historical key authorisation

**Frozen text.** "An HTTPS issuer key document and its historical authorization semantics are unresolved; the proof of concept uses a preloaded synthetic controller document. It is not evidence of operational authorization or organizational identity."

**Problem.** A credential outlives key rotation. A verifier has to decide whether the signing key was authorised **when the credential was signed**, not only now. The credential's own times (`proof.created`, `validFrom`) are self-asserted and a holder of a stolen key can choose them.

**Evidence from the reference implementation (not a standard).**

- `packages/verifier/src/key-policy.mjs`: a key is authorised for an observation time `when` iff `authorizedFrom <= when < authorizedUntil` and `when < compromisedFrom`. In `historical` mode `when` is `independentlyObservedAt` from authenticated evidence; in `current` mode it is the verification time. Missing or unauthenticated evidence returns `unknown`, never `valid`.
- `packages/verifier/src/verify.mjs`: modes `historical` and `current` (`HistoricalVerificationPolicy`, `CurrentVerificationPolicy` in the SDK). The verifier rejects evidence whose binding fields (issuer, tenant, verification method, key digest, **exact JSON serialisation digest of the credential**, purpose, `authorizedFrom`) do not match (`EVIDENCE_BINDING_MISMATCH`), reports `COMPROMISE_TIME_UNKNOWN` as `invalid` for every historical observation when the compromise time is unknown, and returns `unknown` with `HISTORY_CHANGED` if the key history changed during verification.
- `packages/verifier/src/key-history.mjs`: scoped, append-only, hash-chained key events (`register`, `activate`, `rotate`, `retire`, `revoke`, `compromise`). Only one key is active per tenant and issuer.
- `packages/verifier/src/historical-evidence.mjs`, ADR 0002: a synthetic **local evidence authority** signs a compact EdDSA JWS after verifying the credential proof and holding the active-history lease. The authority's key must differ from every issuer key. Evidence expires (`maxAgeMs`, default 24 h) and the reference does not renew expired evidence after retirement. A first observation, a stale checkpoint, or a joint rollback of history and checkpoint cannot prove earlier state. The operator, authority key and clock are trusted. `LocalEvidenceAuthority` is not a public timestamp service.
- Tests: `conformance/key-policy.test.mjs` (rotation requires independently authenticated historical time; compromise and unauthenticated evidence fail closed; scoped idempotent rotation survives restart).

**What the specification must say vs what the reference chose.**

| Normative candidates (protocol-level)                                                                                                  | Reference choices (keep out of normative text)                                                                |
| -------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `issuerAuthorization` is `valid` only if authorisation at the time of signing is established by evidence the verifier trusts.          | Evidence format (JWS with the listed claims) and its serialisation-digest binding.                            |
| `proof.created` and `validFrom` are never that evidence.                                                                               | 24-hour evidence lifetime and no renewal; `maxAgeMs`.                                                         |
| Missing, stale or unauthenticated evidence yields `unknown`, not `valid` (fail closed).                                                | The authority's independence rules (distinct key) and the local clock.                                        |
| Interval semantics: start inclusive, end exclusive, compromise time closes authorisation; unknown compromise time rejects all history. | Single active key per tenant and issuer; hash-chained SQLite history; external checkpoint rollback detection. |
| A verifier states which basis it used (`current` or `historical`) so a consumer cannot mistake one for the other.                      | `current` / `historical` as policy names.                                                                     |

**Alternatives.**

| Option                                                                                          | Security                                                                                                                                                                                                         | Privacy                                                                             | Interoperability                                                                                                       | Cost                                                                                                                                                                          | Migration                                                                                   |
| ----------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| **A. Current key state only**                                                                   | Simple, but a rotated or revoked key invalidates every credential it signed; a key that is still listed validates everything, including backdated credentials made with a stolen key.                            | Nothing extra leaves the verifier.                                                  | Easy: one key document.                                                                                                | Lowest.                                                                                                                                                                       | Forces issuers never to retire keys or to reissue everything.                               |
| **B. Key history + independently authenticated evidence per credential** (reference)            | Strong against backdating if the authority and clock are honest; compromise windows work; fails closed.                                                                                                          | The authority sees credential digests; evidence travels with or beside credentials. | Low today: evidence format and authority are reference-defined; needs a published profile and a second implementation. | High: authority operation, evidence expiry and renewal (the reference does not renew), availability.                                                                          | Evidence must be issued at or soon after signing; old credentials without it are `unknown`. |
| **C. Issuer-published append-only key history** (transparency log style)                        | Protects the key intervals; the issuer can still backdate a credential inside an interval that was authorised at the claimed time unless the time is anchored. Rollback needs witnesses or external checkpoints. | History is public.                                                                  | Good if the log format is standardised.                                                                                | Medium to high.                                                                                                                                                               | Issuers publish the log from now on; earlier history may be unprovable.                     |
| **D. Trusted time-stamp token on the credential digest** (for example RFC 3161 style [RFC3161]) | Strong and standard-based: a third party attests that the digest existed at a time; compromise windows reduce to comparing that time with the key history.                                                       | The authority learns digests.                                                       | Best of the options: existing standards and independent authorities.                                                   | Medium; token must travel with the credential or be retrievable, which the frozen data model does not provide (it would be a companion artefact, not a new credential field). | Tokens must be obtained at signing; earlier credentials are `unknown`.                      |

**Recommendation.** Make the **outcome semantics** normative and the **evidence mechanism** pluggable. Concretely: adopt the five normative candidates above (this is TIW-VER-006 with a bracketed mechanism list and TIW-VER-007); describe B as the reference's one conforming mechanism (an informative profile), keep A as an explicitly labelled `current` evaluation that must say so in the result, and register C and D as candidate future mechanisms. Do not claim that B is interoperable until a second independent implementation consumes its evidence. This avoids freezing a reference-specific JWS format into the specification while still making a verifier unable to report `valid` on self-asserted time.

**Founder decision: PENDING.** Choose normative mechanism set (A/B/C/D or "outcome semantics only"), and whether TIW-VER-007 is adopted.

---

### DP-3 — Credential validity period (not in the frozen text)

**Problem.** The frozen text says credential expiration MUST follow issuance start but does not say what a verifier does with an expired or not-yet-valid credential. The six outcomes have no place for it.

**Evidence.** `validateSemantics(credential, now)` in `packages/core/src/index.ts` (lines 99 to 105) produces `NOT_YET_VALID` and `EXPIRED` issues; `packages/verifier/src/verify.mjs` (lines 58 to 62) throws `CREDENTIAL_INVALID` if any issue exists, **before** proof verification. So the caller of the reference gets an error, not an outcome object.

| Option                                                                      | Trade-off                                                                                                                                                                                 |
| --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **A. Fail the whole verification** (reference)                              | Simplest; consumer learns nothing about proof or status of an expired credential; a history viewer cannot show "valid signature, expired".                                                |
| **B. A seventh outcome `validity`** (`valid` / `not_yet_valid` / `expired`) | Consistent with the "separate dimensions" principle; no information loss. Changes the outcome vocabulary and API schema (additive); reference verifier, API and web verifier must change. |
| **C. An `issues` entry, other outcomes unchanged**                          | Small change, but a consumer that only reads outcomes can treat an expired credential as acceptable.                                                                                      |

**Recommendation.** B, because the profile's core rule is that independent questions get independent answers. If the founder prefers no vocabulary change in v0.1.1, A is acceptable and should then be written down explicitly as the rule.

**Founder decision: PENDING.**

---

### DP-4 — Status list freshness, signature purpose and anti-rollback numbers (SPEC-025)

**Problem.** The frozen text requires freshness, signature, purpose and anti-rollback checks "under configured policy" but gives no range, so two verifiers can accept very different lists, and a verifier with no persistent state cannot detect rollback.

**Evidence.** `packages/verifier/src/status.mjs`: `maxAgeMs` is required and must be positive (no default); list `validUntil` is parsed and compared, and cache expiry is `min(validUntil, validFrom + maxAgeMs)`. The HTTP issuer runtime sets `validUntil = validFrom + 3 600 000 ms` (`packages/api/src/issuer-runtime.ts`, line 267), REF-01. `packages/verifier/src/status-store.mjs` persists the latest verified list hash and time and treats same-time different content as equivocation (conservative rejection). Known limits (from `DECISION_LOG.md` and `INTERNAL_SECURITY_ASSESSMENT.md`): first observation cannot detect rollback; restoring all state is undetectable.

| Option                                                                                                | Trade-off                                                                                                                            |
| ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| **A. No numbers; policy only** (frozen text)                                                          | Maximum flexibility; no interoperability on "stale".                                                                                 |
| **B. Normative ceiling** on list validity and on verifier max age                                     | Testable; a poor fit for deployments that cannot publish hourly; any number is arbitrary without operator data.                      |
| **C. Recommended values (SHOULD), explicit verifier configuration (MUST), disclosed rollback limits** | Gives guidance (for example one hour validity), still testable ("MUST have a configured max age; MUST fail to `unknown` beyond it"). |
| **D. Named policy profiles** (low, standard, high assurance)                                          | Clear for operators; more text and more to test.                                                                                     |

**Recommendation.** C. Require a configured maximum status age with no silent default, require `unknown` beyond it, require anti-rollback checks where the verifier retains state, and require a stateless verifier to disclose that rollback is not checked. Use one hour as a **recommended** list validity only (REF-01), not a requirement.

**Founder decision: PENDING.**

---

### DP-5 — Identifier form

**Problem.** `id`, `credentialSubject.id`, `activityId` and `issuer` use `format: uri` only; opacity (SPEC-003, -005, -008) is not machine-checkable and `urn:uuid:` is not required.

**Evidence.** `spec/v0.1/schemas/credential.schema.json`. The reference generates `urn:uuid:` credential ids; its tests use `urn:uuid:` and `urn:synthetic:` values.

| Option                                                            | Trade-off                                                                                    |
| ----------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| **A. Any URI** (frozen)                                           | No change; opacity is a promise.                                                             |
| **B. SHOULD `urn:uuid:` (random) for credential and subject ids** | Non-breaking, discourages embedding data (supports TIW-PRIV-001); not enforceable by schema. |
| **C. MUST `urn:uuid:`** via a new schema                          | Enforceable; breaks any existing credential and the frozen schema.                           |

**Recommendation.** B. Any MUST needs a new schema version and a v0.2 decision.

**Additional evidence from the official-suite run (informative).** The schema's `format: uri` and `format: date-time` are enforced by `ajv-formats`. Against the pinned JSON Schema Test Suite that checker accepts some invalid URIs (non-numeric port, leading-zero IPv4, brackets in a path segment, unbracketed IPv6) and some invalid `date-time` values (numeric offset without minutes, hour 24 with leap second, invalid minute with offset) and rejects a fifteen-digit fraction (`OFFICIAL_CONFORMANCE_REPORT.md` §3.1). Timestamps are additionally checked by Tiwizi's own RFC 3339 validator; URIs are not. The specification should state which syntax a verifier MUST accept (RFC 3986 / RFC 3339 as written) rather than rely on a library's `format` behaviour. This is a normative-clarity question for the editors; no change is adopted here. _Update (conformance remediation, informative):_ the reference implementation now applies RFC 3986 and RFC 3339 syntax checks on every issuance and verification path, as already required by SPEC-003, SPEC-008 and SPEC-009; the leading-zero IPv4 case in the list above is a valid RFC 3986 `reg-name` and is accepted. No normative text was added or adopted, and the decision below is unchanged.

**Founder decision: PENDING.**

---

### DP-6 — HTTPS identity location and key-document hosting

**Problem.** HTTPS (SPEC-001) is enforced outside the schema (`validIssuer` in `key-history.mjs`: `https:`, no user information, no fragment, at most 2048 characters); how a verifier obtains the issuer's `Multikey` document is not specified (the frozen text and `DECISION_LOG.md`: "synthetic preloaded controller document", "exact interoperable HTTPS controller format, delegation, time-scoped authorization … remain open").

| Option                                                                        | Trade-off                                                                                                                                 |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **A. Key acquisition out of scope for v0.1.1**                                | Honest and cheap; independent implementers need deployment-specific key delivery; vectors can ship public key documents.                  |
| **B. Controlled Identifiers [CID] document at a URL derived from the issuer** | Standards-based and interoperable; needs a URL derivation rule, hosting, caching and rotation rules, and more network-resolution surface. |
| **C. `did:web`-style identifiers**                                            | Familiar, but adds a DID layer the profile does not otherwise use; the decision log lists DIDs as "considered".                           |

**Recommendation.** A for v0.1.1, plus adopting TIW-ISS-002 (issuer identifier syntax) as the only normative change; record B as the likely direction for a later revision. **Founder decision: PENDING.**

---

### DP-7 — Error codes

**Evidence.** `packages/core/src/index.ts` defines a nine-value `ErrorCode` (`SCHEMA_INVALID`, `INTERVAL_INVALID`, `MINUTES_INVALID`, `EXPIRED`, `NOT_YET_VALID`, `PROOF_INVALID`, `KEY_UNAUTHORIZED`, `STATUS_UNKNOWN`, `DOCUMENT_TOO_LARGE`); `SPECIFICATION_REVIEW.md` says eight, which should be corrected in the next review. Runtime also uses other strings (`CREDENTIAL_INVALID`, `PROOF_UNSUPPORTED`, `COMPROMISE_TIME_UNKNOWN`, `EVIDENCE_BINDING_MISMATCH`, `STATUS_RESOLUTION_FAILED`, and others) not in the type.

| Option                                       | Trade-off                                                                           |
| -------------------------------------------- | ----------------------------------------------------------------------------------- |
| **A. Runtime strings, no catalogue** (today) | Free; independent tests cannot name an expected code.                               |
| **B. Informative catalogue**                 | Helps implementers; conformance asserts the six outcomes, not strings.              |
| **C. Normative registry**                    | Strong test portability; ties every implementation to the strings and slows change. |

**Recommendation.** B. **Founder decision: PENDING.**

---

### DP-8 — Holder binding, presentation and privacy extension points

**Problem.** The frozen text disclaims selective disclosure, holder binding, replay protection and truth guarantees but defines no extension point and gives only a warning about correlation: reused pseudonyms, sequential status indexes (the reference allocates `counters.next_index` sequentially), status-list fetch metadata and small cohorts.

| Option                                                                   | Trade-off                                                                                                    |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| **A. Non-goals statement only** (frozen, kept as TIW-SCOPE-001)          | No commitment; credentials are bearer files and remain replayable.                                           |
| **B. A SHOULD on random index allocation and per-credential pseudonyms** | Reduces correlation; the reference's sequential allocation would have to change; complicates issuer records. |
| **C. Reserve an extension point for presentations**                      | Smooths a later holder-binding design; reserves design space that has had no review.                         |

**Recommendation.** A now (with TIW-VER-003 making `presenterIdentity: not_checked` explicit), B and C as inputs to v0.2 after a privacy review. **Founder decision: PENDING.**

---

### DP-9 — Conformance claims and vectors

**Problem.** `conformance/positive` and `conformance/negative` are empty; `conformance/vectors/vectors.json` is a manifest of pinned revisions. A conformance claim today cannot be checked by a third party.

| Option                                            | Trade-off                                                                                                            |
| ------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **A. No vector requirement**                      | Cheapest; claims are unfalsifiable.                                                                                  |
| **B. Spec-owned vectors RECOMMENDED**             | Encourages portable vectors without blocking; once two independent implementations pass them it can become REQUIRED. |
| **C. Passing the vectors REQUIRED for any claim** | Strongest; premature before a second implementation exists.                                                          |

**Recommendation.** B in v0.1.1, upgrade to C once two independent implementations (see section 3.2 of the draft) pass the same vectors. Coordinate with the portable-vector and interoperability work in `INTEROPERABILITY_EVALUATION.md` where that exists. **Founder decision: PENDING.**

---

### DP-10 — `issuerTrust` vocabulary

**Evidence.** Core `Outcome` is `valid | invalid | unknown | not_checked`; the SDK reports `issuerTrust: not_checked`; the HTTP API reports `trusted | untrusted` from a tenant's issuer list (`API_REFERENCE.md`, line 138). Trust is a verifier policy decision, not a validity judgement.

| Option                                                        | Trade-off                                                                    |
| ------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| **A. Keep both** (today)                                      | No code change; independent verifiers cannot know which values to emit.      |
| **B. Use `Outcome` everywhere**                               | One type; "valid" for trust reads as if the issuer were verified true.       |
| **C. One vocabulary `trusted` / `untrusted` / `not_checked`** | Clear semantics; a small change to the core type and SDK for this one field. |

**Recommendation.** C. **Founder decision: PENDING.**

---

## 5. What the founder is asked to decide

1. Approve or reject each of the ten **N** changes in section 3 (they are small and mostly make existing reference behaviour explicit).
2. Decide DP-1 (outcome and overlap definition) and DP-2 (key authorisation mechanism and TIW-VER-007).
3. Decide DP-3 to DP-10 or delegate them to the editors with the recommendations as defaults.
4. Decide whether the next step is an adopted v0.1.1 (editorial plus approved changes) or only a v0.1 errata note.

## 6. Not decided here, and why this does not close any gate

Adopting this draft would not close Gate B by itself: B also needs the reference and every document to agree with the adopted text. Gates C and D need official-suite results and a second independent implementation. Gates F, G, H and I are unaffected. See `RELEASE_GATES.md`.
