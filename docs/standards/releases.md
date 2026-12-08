# Release and versioning standard

A release is an accountable statement about a specific source revision, identified artifacts or deployment state, with declared support, compatibility, and security properties. An immutable source tag is not by itself a binary release, deployment or support assertion.

## Release authority

Repository release authority follows [`GOVERNANCE.md`](../../GOVERNANCE.md). The release owner confirms that required evidence exists for the exact revision and artifacts being published. Automation may perform publication but does not independently authorize the release.

## Versioning

Use Semantic Versioning for public libraries, APIs, CLIs, packages, and contracts unless the repository documents a better domain-specific scheme.

- **Major** — incompatible change to the declared supported contract.
- **Minor** — backward-compatible capability addition.
- **Patch** — backward-compatible correction or security fix.

Pre-1.0 versions may evolve quickly, but breaking changes must still be intentional and documented. A `0.x` version is not permission to conceal compatibility impact.

Applications, continuously delivered services, operating-system configurations, datasets, websites, or model artifacts may use date, build, channel, or revision-based identities. The scheme must remain monotonic or otherwise unambiguous and traceable to source.

## Release channels

Repositories may define:

- development or nightly;
- alpha;
- beta;
- release candidate;
- stable;
- maintenance or long-term support.

Each channel should state its stability, support, compatibility, and upgrade expectations. Promotion between channels should reuse or identify the same artifacts where practical rather than silently rebuilding different content.

## Required release record

A release should identify:

- version or immutable release identity;
- source commit and tag;
- release date and owner;
- supported platforms, configurations, and consumers;
- changes, fixes, security impact, and known limitations;
- compatibility, migration, upgrade, and rollback implications;
- artifacts and checksums;
- provenance, SBOM, and signatures when required;
- validation evidence and unresolved exceptions;
- deprecations and support window.

Release notes should describe externally meaningful outcomes rather than reproduce the commit log.

## Tags and branches

Apply the [branching and integration standard](branching-and-integration.md).

- `main` is the organization-default authoritative integration line, but reachability/presence on `main` does **not** by itself establish that an individual commit was accepted through a recorded admission event. Only a specifically admitted commit, identified by its exact accepted SHA and required pre-admission review/validation evidence, qualifies as golden integrated source; no golden state automatically becomes a stable release.
- Stable releases normally identify **explicitly admitted source commits** on the supported `main` line, with immutable admission identity and verified review/validation evidence; mere reachability, tree equivalence, or presence as intermediate integrated ancestry is insufficient. A documented maintenance branch may own a separate admitted supported release line.
- Protect or restrict release tags according to repository risk.
- Use annotated or signed tags when authenticity requirements justify them.
- Preserve all existing immutable tags; do not move, overwrite or delete them as part of publication cleanup.
- Feature/milestone tags are optional immutable checkpoints for materially useful integrated states; ordinary merged features do not require tags.
- A feature/milestone tag does not imply release, deployment, support, or maturity authority unless separately declared.
- Record hotfix and maintenance branch policy where supported versions diverge.
- Treat a tag as a reference, not proof that artifacts were correctly built or published.

## Artifacts

Release artifacts should be:

- built from the intended source revision;
- reproducible or at least provenance-linked;
- named with version, platform, architecture, and format where applicable;
- validated after packaging, not only before it;
- accompanied by checksums and stronger integrity evidence according to risk;
- free of secrets, credentials, development-only material, and unintended personal data;
- retained or mirrored according to support commitments.

For mobile, native, container, Nix, package-registry, and provider-adapter releases, validate installation or consumption through the supported channel.

When implementation source is intentionally private, apply the [source exposure and distribution standard](source-exposure-and-distribution.md). Do not publish new public executable binaries or export private implementation to support a public package. Preserve intentionally public source packages and historical artifact verification under that standard.

For command-line tools, apply the [CLI interoperability standard](cli-interoperability.md) and its [CLI design/UX guidance](cli-design-and-ux.md). The supported package or release artifact must contain the same executable contract and section-1 man page validated by CI. Release identity, packaging, SBOMs, provenance, signatures, and rollback remain governed by this release standard, not a separate CLI-specific release process.

## Supply-chain evidence

Use the level appropriate to the artifact and maturity:

- checksums for downloadable assets;
- SBOMs for distributable software and container images;
- provenance or build attestations for higher-risk release pipelines;
- signing for artifacts, tags, packages, or metadata where identity and tamper resistance are material;
- immutable digests for deployed images and generated release evidence.

Document the verification procedure. Evidence users cannot verify is incomplete.

## Compatibility and migration

Before release, identify:

- public API, schema, command, configuration, data, file-format, policy, and deployment changes;
- backward and forward compatibility;
- mixed-version behavior;
- required data or configuration migration;
- deprecation period and successor;
- rollback limits and irreversible changes.

Breaking changes require an accepted decision or explicit release authority appropriate to their scope. Update consumers, community surfaces, and integration testbeds in dependency order.

For stable operations exposed through more than one transport, compatibility review must confirm that CLI, orchestrator, RPC/service, CI, and library adapters reuse the same canonical versioned domain semantics. Divergent transport-specific domain models require an explicit compatibility decision.

## Security releases

Security fixes should minimize disclosure risk while preserving enough information for users to assess urgency and affected versions.

- Coordinate patch, credential rotation, publication, and disclosure.
- Avoid publishing exploit details before users have a reasonable remediation path.
- Identify affected and fixed versions accurately.
- Do not misclassify an unverified mitigation as a complete fix.
- Backport according to the declared support policy and risk.

## Release readiness

Use an evidence-based release-readiness gate for material releases. At minimum confirm:

- version identity is correct;
- required checks ran on the release revision;
- artifacts were packaged and consumed successfully;
- security and dependency findings are dispositioned;
- compatibility, migration, rollback, and known limitations are documented;
- public documentation matches the released capability;
- publication credentials and targets are scoped correctly;
- declared source-exposure posture matches repository visibility, artifact contents, and package-manager/Nix behavior;
- command-line tools satisfy applicable Unix process, machine-output, non-interactive safety, man-page, and conformance requirements from the CLI interoperability standard;
- multi-transport operations preserve one canonical domain contract rather than parallel CLI-versus-orchestrator semantics.

Missing applicable CLI interoperability or cross-transport contract evidence is a release blocker for a surface claimed as supported or stable. A public source-building package that contradicts an intentional private-implementation boundary is likewise a release blocker until the package or declared posture is corrected. Experimental channels may explicitly disclose unavailable pre-release behavior instead of claiming support.

## Publication authority across repositories

The authoritative implementation repository owns product or contract release identity. Community, website, adapter, and distribution repositories publish their own packaging or integration releases without redefining upstream component maturity.

For a private-canonical/public-community topology, published contracts and source packages must remain independently usable without private-repository credentials where applicable. Private executables may be delivered only through authorized access-controlled distribution. Historical public binary artifacts retain their original traceability and verification evidence.

Separate tag creation and read-only qualification from binary publication. Retire obsolete public binary publishers and dispatch dependencies without discarding applicable build, package, security, provenance or compatibility checks. Source cleanup alone does not revoke historical-ref execution, reruns, or publication authority; verify the operational controls separately. Do not test denial by performing a real public executable upload.

When GitHub and GitLab both participate, document which repository or registry is authoritative for source, tags, packages, release notes, and mirrors. Mirrors must not create conflicting release histories.

## Rollback, yanking, and revocation

Define how to:

- stop or pause publication;
- yank or deprecate a package without erasing history;
- revoke a signing identity or compromised artifact;
- roll back a deployment or configuration;
- communicate a broken or unsafe release;
- preserve evidence for incident review.

Do not delete published evidence merely to make a failed release disappear.

## Deprecation and end of support

Deprecation should identify the affected surface, replacement, migration path, warning period, final supported version, and end-of-support date where applicable.

A repository moving to Superseded, Maintenance, or Archived must update release channels and public documentation according to the [repository lifecycle](../governance/repository-lifecycle.md).
