# Specification changelog

All notable changes to the Tiwizi Protocol specification. Frozen artifacts change only through an adopted
RFC and an explicit, recorded founder decision.

## 0.1.0-alpha.1 — Public Developer Preview (candidate, not released)

- First public snapshot of `tiwizi-spec`, migrated from the project's private development repository
  (commit `d174bb56089ff102783b912cf54e697c0190cf6a`) without its development history.
- Experimental Developer Preview: not for production credentials, real personal data, regulated deployments
  or operational reliance. No independent audit, legal production approval or independent interoperability
  verification.
- Licences activated (copyright 2026 Jawad Benhammou; see `LICENSE`, `NOTICE`, `REUSE.toml`); DCO 1.1 adopted for
  software contributions; package names kept as `@volunteer-protocol/*` for this release.
- Release notes: [governance `release/v0.1.0-alpha.1/RELEASE_NOTES.md`](https://github.com/TiwiziProtocol/governance/blob/main/release/v0.1.0-alpha.1/RELEASE_NOTES.md).

## Unreleased

- No normative change. The v0.1.1 revision proposal remains a **draft** awaiting founder decisions DP-1 to
  DP-10 ([`proposals/`](proposals/README.md)).

## Repository migration

- Specification moved into its own repository, `TiwiziProtocol/tiwizi-spec`, from the private development
  repository at commit `d174bb56089ff102783b912cf54e697c0190cf6a`.
- `v0.1/specification.md`, `v0.1/contexts/contribution.jsonld` and `v0.1/schemas/credential.schema.json`
  are byte-identical to that commit and pinned in [`FROZEN_ARTIFACTS.sha256`](FROZEN_ARTIFACTS.sha256).
- Informative documents (`v0.1/SPECIFICATION_REVIEW.md` and the draft proposals) had only their internal
  links updated to the new repository layout. No requirement text changed.
- Added an informative [normative references index](NORMATIVE_REFERENCES.md) and this changelog.

## v0.1 — frozen draft

- Volunteer contribution profile v0.1: one credential type (`VolunteerContributionCredential`), one
  cryptosuite (`eddsa-rdfc-2022`), one status mechanism (Bitstring Status List). Provisional and not
  production ready; the context and vocabulary URNs are internal placeholders pending naming and namespace
  review.
