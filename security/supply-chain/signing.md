# Signing

This document describes cryptographic signing in the Hex ecosystem.

## Registry Signing

### What is Signed

All registry files are signed:

| File | Description |
|------|-------------|
| `/names` | List of package names |
| `/versions` | All package versions |
| `/packages/{name}` | Per-package metadata |
| `/repos/{repo}/policies/{name}` | Dependency policy of an organization |

### Signature Format

Registry files use a [`Signed` protobuf wrapper](../../registry/signed.proto).
See [Registry v2](../../registry-v2.md) and
[Registry signing keys](../../registry-signing-keys.md) for the full
specification.

### Keys

| Key | Signs | Algorithm |
|-----|-------|-----------|
| Root keys | The intermediate key list, two of them together | ECDSA P-384 with SHA-384 |
| Intermediate key | The signing key list | ECDSA P-256 with SHA-256 |
| Signing key | The registry files | ECDSA P-256 with SHA-256 |
| Freshness key | The `x-hex-freshness` response header | ECDSA P-256 with SHA-256 |

The format also has ML-DSA-65 keys ([FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)), which a
repository can add next to the ECDSA keys of a tier. Hex.pm has none.

Registry files also carry an RSA-PKCS1-SHA512 signature by a 2048-bit key, for
clients that are configured with a single public key.

### Public Key Distribution

The hex.pm root public keys are:

- Hardcoded in official client libraries
- Available at https://hex.pm/docs/public-keys
- Should be verified out-of-band

Clients fetch the intermediate, signing and freshness public keys in the key
lists `/keys/intermediate` and `/keys/signing`.

### Verification Process

```mermaid
sequenceDiagram
    participant Client
    participant CDN as repo.hex.pm

    Client->>CDN: Fetch key lists (at most every 24 hours)
    CDN-->>Client: keys/intermediate, keys/signing
    Client->>Client: Verify intermediate key list with root keys
    Client->>Client: Verify signing key list with intermediate key
    Client->>CDN: Fetch registry file (gzip)
    CDN-->>Client: Compressed data, x-hex-freshness header
    Client->>Client: Decompress
    Client->>Client: Parse Signed protobuf
    Client->>Client: Verify signature with signing key
    Client->>Client: Verify freshness header with freshness key
    alt Signature and freshness valid
        Client->>Client: Parse inner payload
        Client->>Client: Verify repository field
    else Signature or freshness invalid
        Client->>Client: ABORT - possible tampering
    end
```

See [Client Flows](../threat-model/client-flows.md#registry-verification) for
detailed verification steps.

## Package Checksums

### Outer Checksum

| Attribute | Value |
|-----------|-------|
| Algorithm | SHA-256 |
| Input | Entire tarball file |
| Storage | In signed registry metadata |
| Verification | Before trusting tarball contents |

### Inner Checksum (Legacy)

| Attribute | Value |
|-----------|-------|
| Algorithm | SHA-256 |
| Input | Concatenation of VERSION, metadata.config, contents.tar.gz |
| Storage | CHECKSUM file inside tarball |
| Status | Legacy - outer checksum is authoritative |

See [Package Tarball](../../package_tarball.md) for format details.

### Verification Process

```mermaid
sequenceDiagram
    participant Client
    participant CDN as repo.hex.pm
    participant Registry as Signed Registry

    Client->>Registry: Get outer_checksum
    Client->>CDN: Download tarball
    CDN-->>Client: Tarball bytes
    Client->>Client: Compute SHA-256
    alt Checksum matches
        Client->>Client: Extract contents
    else Checksum mismatch
        Client->>Client: ABORT - possible tampering
    end
```

## Trust Model

### What Signing Provides

| Property | Description |
|----------|-------------|
| Integrity | Detect tampering with registry/artifacts |
| Authenticity | Confirm data came from hex.pm |
| Freshness | The file was served in the last 24 hours |

### What Signing Does NOT Provide

| Property | Reason |
|----------|--------|
| Provenance | No proof of who built the package |
| Safety | No guarantee package is safe to use |
| Source verification | No link to source code |

> [!CAUTION]
> A valid signature only proves the artifact came from hex.pm. It does NOT prove
> the package is safe, trustworthy, or built from the claimed source.

## Key Management

| Key | Protection | Replaced by |
|-----|------------|-------------|
| Root keys | One YubiKey each, offline; two sign together | A client release |
| Intermediate key | Cloud KMS HSM, in a Google Cloud project of its own | The root keys, without a client release |
| Signing key | Cloud KMS; the registry service can sign and can't export the key | The intermediate key, without a client release |
| Freshness key | Secret store of the CDN service | The intermediate key, without a client release |

Clients learn of a replaced or revoked key from the key lists, which they fetch
at most 24 hours apart. See
[Registry signing keys](../../registry-signing-keys.md#replacing-keys).

## Future: Attestation Signing

Beyond registry signing, future attestations (SLSA provenance, VEX, etc.) will use:

| Technology | Purpose |
|------------|---------|
| Sigstore/Fulcio | Keyless signing with OIDC identity |
| Sigstore/Rekor | Transparency log for attestations |
| SCITT | Enterprise transparency receipts |
| DSSE | Multi-signature envelope format |

See [Provenance](./provenance.md) for details on planned attestation support.

## Related Documentation

- [Verification](./verification.md) - Client-side verification
- [Registry v2](../../registry-v2.md) - Registry format specification
- [Client Flows](../threat-model/client-flows.md) - Detailed verification flows
