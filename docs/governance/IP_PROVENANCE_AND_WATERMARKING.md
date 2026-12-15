# KOD3Y T3CH Intellectual Property Provenance and Watermarking Standard

**Applies to:** Existing and future KOD3Y T3CH projects, repositories, software, documentation, designs, datasets, media and distributable build artifacts.

**Purpose:** Preserve durable, verifiable evidence of origin and authorized ownership while allowing each product to retain its own independent brand and user experience.

**Important:** A watermark or repository marker is evidence of provenance, not by itself conclusive proof of legal ownership. Ownership depends on applicable law, contracts, contributor rights, licenses and documented chain of title. Apply KOD3Y T3CH attribution only to work for which the relevant rights are actually owned, assigned or licensed.

## 1. Core requirements
1. Every project must have a unique, stable project identifier and a provenance record.
2. Every repository must identify its relationship to the project and the rights-owning entity or person, subject to verified contracts and legal structure.
3. Product branding must remain independent unless an explicit branding decision says otherwise. KOD3Y T3CH attribution need not appear in ordinary user-facing screens.
4. Provenance markers must be non-destructive, documented, privacy-respecting and compatible with the product's purpose.
5. Do not use hidden backdoors, covert tracking, remote callbacks, undisclosed telemetry, kill switches or deceptive behavior as ownership markers.
6. Never embed private keys, passwords, tokens, personal data or other secrets in watermark data.
7. Third-party, open-source, customer-owned and contractor-created material must retain its actual attribution and license terms. Do not falsely mark third-party work as KOD3Y-owned.
8. If ownership is uncertain, mark the asset as disputed/unverified in the registry and do not assert ownership until resolved.

## 2. Layered provenance model
Use multiple independent evidence layers. No single layer is sufficient on its own.

### A. Repository and source provenance
- Maintain docs/governance/IP_PROVENANCE.md or the equivalent central project provenance record.
- Include project ID, repository identity, rights holder/owner status, creation date, source lineage, relevant contributor agreements and applicable third-party licenses.
- Add concise copyright/attribution notices to original source files or file headers where technically and legally appropriate.
- Use package metadata fields (author, organization, repository, homepage, license, copyright) where supported by the ecosystem.
- Preserve meaningful Git history; use signed commits and signed release tags when signing keys and account policy are properly configured.
- Never manufacture history or backdate ownership records.

### B. Asset and media provenance
- For original images, video, audio, design files and documents, retain source files and creation/export records.
- Embed standards-based metadata (for example, XMP or appropriate media metadata) where supported and safe.
- For suitable public-facing media, use a subtle, product-appropriate visible watermark when commercially appropriate.
- For suitable deliverables where invisible watermarking is technically reliable, use a documented, tested method and retain the original unwatermarked master.
- Do not assume metadata or invisible watermarks survive screenshots, transcoding, editing, compression or format conversion.
- Preserve licenses and attribution for stock, fonts, models, music, datasets and other third-party assets.

### C. Build and release provenance
- Generate a machine-readable provenance manifest for each release, including project ID, repository, commit, version, build workflow, build timestamp, artifact hashes and relevant dependency/SBOM references.
- Where supported, create signed build attestations and publish verification instructions.
- Hash released artifacts using a modern cryptographic hash such as SHA-256; store the manifest and signatures separately from the artifact.
- Sign release tags/artifacts using protected signing keys. Keep private signing keys outside repositories and restrict access.
- Preserve immutable release records and build logs according to a documented retention policy.

### D. Ownership registry
Maintain a controlled central registry mapping:
- Project ID and product name.
- All associated repositories (including the required two-repository structure).
- Domains and official distribution channels.
- Registered package/application identifiers.
- Rights holder and legal entity status.
- Contributors and relevant assignment/license records.
- Original assets and source repositories.
- Release artifact hashes and signature/attestation references.
- Known third-party components and obligations.
- Ownership disputes, exceptions and review dates.

Do not store sensitive contracts, personal data or secrets in a public repository. Store references and access-controlled records instead.

## 3. Project identifier convention
Assign a unique immutable identifier at project creation, for example K3T-PROJ-<unique-id>. Assign separate identifiers to repositories and release artifacts. IDs must not contain credentials, personal information or confidential business details.

Do not reuse identifiers, even after project retirement. Record renamed, merged, forked and transferred projects as lineage events.

## 4. Repository implementation
Each repository should receive:
- docs/governance/IP_PROVENANCE.md with project-specific ownership and source-lineage details.
- A reference to the universal KOD3Y T3CH provenance standard.
- Accurate copyright/license notices appropriate to the repository.
- Package metadata and source headers where appropriate.
- A release manifest and artifact hash workflow when the project produces distributable artifacts.
- Contribution and third-party asset rules that preserve chain of title.

The two repositories belonging to one project must cross-reference each other and declare their distinct roles. Do not copy private source or secrets into a public companion repository.

## 5. Future repository bootstrap
New repositories must not be considered fully adopted until:
1. A project and repository ID have been allocated.
2. Ownership and contributor rights have been checked.
3. The provenance document and accurate license/attribution records have been added.
4. Package and application identifiers have been recorded where applicable.
5. CI can generate release manifests and hashes where applicable.
6. Signing and attestation configuration has been reviewed.
7. The repository is entered in the central ownership registry.
8. An authorized owner verifies the configuration.

## 6. Verification and incident response
If suspected copying, theft or unauthorized redistribution occurs:
1. Preserve original repositories, commits, release artifacts, signed tags, build attestations, source files and timestamps.
2. Record URLs, dates, hashes and relevant communications without altering evidence.
3. Compare copied material against source history and artifact provenance.
4. Verify contributor assignments, licenses and ownership chain before making a legal claim.
5. Escalate through appropriate platform, contractual or legal channels.
6. Do not retaliate, access third-party systems without authorization, or publish unverified accusations.

## 7. Limitations and honest claims
- Invisible watermarks can be removed, damaged or forged.
- A project ID or copyright string can be copied.
- A hash proves that two byte sequences match; it does not independently prove who owns the work.
- A signed commit proves control of a signing key, not necessarily legal ownership of every file.
- A build attestation links a build to recorded source and process; it does not establish the legal chain of title.
- Strong attribution comes from corroborating source history, contracts, contributor records, signatures, timestamps, release records and artifact comparisons.

## 8. Security and privacy constraints
Watermarking must not introduce vulnerabilities, degrade performance, expose confidential architecture, identify end users, collect device fingerprints or transmit information without consent. Any metadata exposed in distributed artifacts must be reviewed for privacy and operational risk.

## 9. Required workflow
Apply Audit → Remediate → Release Verification:
- Audit current rights, licenses, repository history, assets and release process before inserting markers.
- Remediate with minimal, ecosystem-appropriate attribution and provenance records.
- Verify metadata, signatures, hashes and attestations using independent verification steps.
- Report PASSED, FAILED, BLOCKED or UNTESTED for each applicable control.
- Do not claim universal watermark coverage until every relevant file type and distribution path has been tested.

## 10. Exceptions and approval
Exceptions must identify the affected project/assets, reason, risk, compensating evidence, owner and review date. Legal ownership, licensing and customer confidentiality cannot be overridden by a generic watermark instruction. Obtain approval before modifying signed releases, customer deliverables or third-party materials.
