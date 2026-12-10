# Tiwizi Protocol — Specification

Open standards and infrastructure for verifiable volunteering and human contributions. ⵜⵉⵡⵉⵣⵉ — Founded in Morocco. Built for the world.

> **Status: v0.1.0-alpha.1 — Public Developer Preview (experimental).** Not suitable for production
> credentials, real personal data, regulated deployments or operational reliance. No independent security
> audit, legal production approval or independent interoperability verification has been completed. Use
> synthetic data and keys only.
>
> **Licence:** CC BY 4.0; Apache-2.0 for software scripts and CI in scripts/ and .github/ (`LICENSE-CODE`). Copyright 2026 Jawad Benhammou. Path-level SPDX identifiers are in `REUSE.toml`;
> third-party material keeps its own licence (`THIRD_PARTY_NOTICES.md`). The licences grant no rights in
> the Tiwizi Protocol names or logos.

**Where this fits.** The language-independent source of truth. Every other repository pins its frozen context and schema by commit and SHA-256; nothing here depends on another repository. Repository directory: [TiwiziProtocol](https://github.com/TiwiziProtocol).

## What is here

| Path                                                                         | Status                                 | Notes                                                                                                    |
| ---------------------------------------------------------------------------- | -------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| [`v0.1/specification.md`](v0.1/specification.md)                             | **Frozen** (specification of record)   | Volunteer contribution profile v0.1. Byte-pinned in [`FROZEN_ARTIFACTS.sha256`](FROZEN_ARTIFACTS.sha256) |
| [`v0.1/contexts/contribution.jsonld`](v0.1/contexts/contribution.jsonld)     | **Frozen**                             | JSON-LD context `urn:volunteer-protocol:v0.1:context`                                                    |
| [`v0.1/schemas/credential.schema.json`](v0.1/schemas/credential.schema.json) | **Frozen**                             | JSON Schema 2020-12, `$id` `urn:volunteer-protocol:v0.1:schema:credential`                               |
| [`v0.1/SPECIFICATION_REVIEW.md`](v0.1/SPECIFICATION_REVIEW.md)               | Informative                            | Review of v0.1 against the reference implementation                                                      |
| [`NORMATIVE_REFERENCES.md`](NORMATIVE_REFERENCES.md)                         | Informative index                      | The external standards v0.1 names, with stable links                                                     |
| [`CHANGELOG.md`](CHANGELOG.md)                                               | Informative                            | Specification changes; v0.1 has had none since it was frozen                                             |
| [`proposals/`](proposals/README.md)                                          | **DRAFT — NOT ADOPTED, NOT NORMATIVE** | v0.1.1 revision proposal awaiting founder decisions DP-1 to DP-10                                        |

The specification is independent of any implementation language. Implementations live in separate
repositories (`tiwizi-sdk-js`, `tiwizi-cli`, `tiwizi-server`, `tiwizi-verifier`); test vectors and
standards-suite runners live in `tiwizi-conformance`.

## Frozen identifiers

The following are frozen for v0.1 and are not renamed for branding: credential type
`VolunteerContributionCredential`, context `urn:volunteer-protocol:v0.1:context`, vocabulary
`urn:volunteer-protocol:v0.1:*`, schema `$id` `urn:volunteer-protocol:v0.1:schema:credential`, the
`DataIntegrityProof` / `eddsa-rdfc-2022` proof format and the Bitstring Status List revocation mechanism.
Any change requires an RFC and an explicit founder decision.

## Checks

```bash
shasum -a 256 -c FROZEN_ARTIFACTS.sha256   # frozen files are byte-identical to the accepted v0.1
node scripts/check-markdown-links.mjs      # internal Markdown links resolve
```

CI runs both, validates that every JSON and JSON-LD file parses, and scans for secrets.

## Provenance

Migrated as a clean snapshot (no development history) from the private Tiwizi development repository at
the accepted commit `d174bb56089ff102783b912cf54e697c0190cf6a`. The frozen files above are byte-identical
to that commit. Documents that stayed in the private archive (for example `CAPABILITY_MATRIX.md`) are named
in plain text where older documents refer to them.

## Known limitations

- v0.1 is a draft profile: ten specification questions (DP-1 to DP-10) are open and documented as pending.
- No W3C conformance is claimed; the specification has not had independent review.
- Identifiers use the provisional `urn:volunteer-protocol:v0.1:*` namespace, frozen for v0.1.

The project-wide list is in [KNOWN_LIMITATIONS.md](https://github.com/TiwiziProtocol/governance/blob/main/KNOWN_LIMITATIONS.md).

## Contributing

Contributions to software are made under the Developer Certificate of Origin 1.1 (`git commit -s`). External
pull requests are not accepted yet, until a Code of Conduct contact is designated and the specification patent
commitment is approved; issues and discussions are welcome. See [`CONTRIBUTING.md`](CONTRIBUTING.md) and the [governance repository](https://github.com/TiwiziProtocol/governance).

## Security

Report vulnerabilities privately through GitHub private vulnerability reporting (the repository's
**Security** tab), never in a public issue. See [`SECURITY.md`](SECURITY.md).

## Licence

CC BY 4.0; Apache-2.0 for software scripts and CI in scripts/ and .github/ (`LICENSE-CODE`). Copyright 2026 Jawad Benhammou. See [`LICENSE`](LICENSE), [`LICENSE-CODE`](LICENSE-CODE), [`NOTICE`](NOTICE)
and [`REUSE.toml`](REUSE.toml) for path-level SPDX identifiers. Third-party material keeps its own licence:
[`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md). Names and logos are covered by the
[trademark policy](https://github.com/TiwiziProtocol/governance/blob/main/policies/TRADEMARK_POLICY.md), not by these licences.
