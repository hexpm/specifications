# Assets

This document identifies the assets protected by the Hex ecosystem.

For where these assets are stored and how they flow through the system, see [Architecture](architecture.md). For threats targeting these assets, see [Threats](threats.md).

## Critical Assets

### Package Artifacts

Package tarballs containing source code distributed to consumers.

| Attribute | Description |
|-----------|-------------|
| Location | S3 storage, served via CDN |
| Impact if compromised | Arbitrary code execution in downstream systems |
| Protection | Checksums, signed registry, immutable versions (after one hour, or 24 hours for newly created packages) |

### Registry Metadata

Signed protobuf files containing package versions, dependencies, and checksums.

| Attribute | Description |
|-----------|-------------|
| Location | S3 storage (protobuf files), served via CDN |
| Impact if compromised | Dependency confusion, version manipulation |
| Protection | Signatures by a signing key under the root keys, a signed freshness header, repository field verification. See [Signing](../supply-chain/signing.md) |

### Registry Signing Keys

The private keys that sign the registry files and the key lists. Each tier signs the tier below it, see [Signing](../supply-chain/signing.md).

| Key | Location | Impact if compromised | Protection |
|-----|----------|-----------------------|------------|
| Root keys | One YubiKey each, offline | Two root keys together can sign an intermediate key list, and with it a registry that every client accepts. One root key can't | A threshold of two of three keys. A client release replaces them |
| Intermediate key | Cloud KMS HSM, in a Google Cloud project of its own | Attacker could sign a signing key list, and with it a malicious registry | No export. The root keys revoke it without a client release |
| Signing key | Cloud KMS. Only the registry worker can sign with it | Attacker could sign a malicious registry while the key is in the signing key list | No export, and each use of the key is logged. The intermediate key revokes it without a client release |
| Freshness key | Secret store of the CDN service | Attacker could make an old registry file pass as current. The content of a file can't change | The intermediate key revokes it without a client release |
| Legacy RSA key | Secrets management of the registry worker | Attacker could sign a malicious registry for clients that verify with the single public key | Access control. Clients with root keys don't read its signature |

The legacy RSA key signs the registry files for clients without root key verification. It is removed after Rebar3 and Gleam have releases that verify with the root keys.

### Maintainer Accounts

User credentials and authentication state.

| Attribute | Description |
|-----------|-------------|
| Location | Database (hashed passwords, TOTP secrets) |
| Impact if compromised | Unauthorized package publishing |
| Protection | Strong passwords, 2FA, OAuth tokens |

### API Tokens

Bearer tokens for API access.

| Attribute | Description |
|-----------|-------------|
| Location | Database (hashed), client machines (plaintext/encrypted) |
| Impact if compromised | Unauthorized actions within token scope |
| Protection | Scoping, revocation, short-lived OAuth and workload identity tokens, `hex_` prefix for secret scanning, staged publishing |

### Workload Identity Configuration

The GitHub owner, repositories, workflow, and environment that a package or organization trusts to publish or fetch.

| Attribute | Description |
|-----------|-------------|
| Location | Database |
| Impact if compromised | An attacker-controlled workflow can publish the covered packages or fetch private packages |
| Protection | Full ownership or organization admin role with 2FA to change, pinned GitHub IDs, email notifications, audit log |

## High Value Assets

### Documentation Content

User-generated HTML documentation.

| Attribute | Description |
|-----------|-------------|
| Location | S3 storage, served via hexdocs.pm |
| Impact if compromised | XSS attacks, phishing |
| Protection | CSP headers, per-package origin isolation (`<package>.hexdocs.pm`, `<org>.hexorgs.pm/<package>`) |

### Package Ownership

Namespace mappings and collaborator permissions.

| Attribute | Description |
|-----------|-------------|
| Location | Database |
| Impact if compromised | Package takeover, typosquatting enablement |
| Protection | Ownership model, audit logs |

### Organization Data

Private repositories and billing information.

| Attribute | Description |
|-----------|-------------|
| Location | Database |
| Impact if compromised | Data breach, unauthorized access |
| Protection | Access control, authentication requirements |

## Supporting Assets

### Audit Logs

Records of security-relevant actions.

| Attribute | Description |
|-----------|-------------|
| Location | Database, log aggregation |
| Impact if compromised | Loss of forensic capability |
| Protection | Append-only, retention policies |

### Build Metadata

SBOM and provenance information.

| Attribute | Description |
|-----------|-------------|
| Location | Package metadata, external attestations |
| Impact if compromised | False provenance claims |
| Protection | Signed attestations (future) |

### Infrastructure Credentials

Service accounts, and the secrets of the application.

| Attribute | Description |
|-----------|-------------|
| Location | Cloud access is a short-lived identity of the workload or of the CI run. The secrets of the application are in secrets management |
| Impact if compromised | Full system compromise |
| Protection | No long-lived cloud access keys, rotation, least privilege, monitoring |

## Asset Classification Matrix

Impact ratings use [CVSS v4.0](https://www.first.org/cvss/v4.0/specification-document) semantics:
- **None** - No impact
- **Low** - Limited impact
- **High** - Serious impact

| Asset | Confidentiality | Integrity | Availability |
|-------|-----------------|-----------|--------------|
| Package Artifacts | None | High | High |
| Registry Metadata | None | High | High |
| Registry Signing Keys | High | High | High |
| Maintainer Accounts | High | High | Low |
| API Tokens | High | High | Low |
| Workload Identity Configuration | Low | High | Low |
| Documentation Content | None | Low | Low |
| Package Ownership | Low | High | Low |
| Organization Data | High | High | Low |
| Audit Logs | Low | High | Low |
| Build Metadata | None | High | None |
| Infrastructure Credentials | High | High | High |
