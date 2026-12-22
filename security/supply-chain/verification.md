# Verification

This document describes client-side verification in the Hex ecosystem.

## Overview

Clients MUST verify integrity before trusting registry data or package contents.

See [Client Flows](../threat-model/client-flows.md#verification-summary) for the authoritative specification.

## Registry Verification

[Registry signing keys](../../registry-signing-keys.md#client-verification) specifies these steps, with the name of each error.

### Verification Steps

| Step | Action | Failure Behavior |
|------|--------|------------------|
| 1. Update key lists | At most 24 hours apart, fetch `/keys/intermediate` and `/keys/signing`. Verify the first with the root keys and the second with an intermediate key. Reject an expired list and a list with a lower version than the stored one | Warning if the stored lists are still usable, otherwise **ABORT** |
| 2. Decompress | Decompress gzip-compressed registry file | **ABORT** |
| 3. Decode | Parse outer `Signed` protobuf | **ABORT** |
| 4. Verify signature | A signature of the payload by a usable signing key of the signing key list | **ABORT** |
| 5. Verify repository | Check `repository` field matches expected | **ABORT** |
| 6. Verify freshness | A valid entry of the `x-hex-freshness` header for the payload, by a usable freshness key, that isn't expired | **ABORT** |
| 7. Parse payload | Parse inner protobuf (Names, Versions, Package, Policy) | Error |

> [!IMPORTANT]
> Steps 1, 4, 5 and 6 are security-critical. A failure at these steps indicates possible tampering, a replayed file or a cross-repository attack.

A client that isn't configured with root keys verifies the RSA-PKCS1-SHA512 signature of the payload with the single public key, in the place of steps 1, 4 and 6. See [Client Implementations](#client-implementations).

### Signature Verification Detail

```mermaid
flowchart TD
    A[Fetch registry file] --> B[Decompress gzip]
    B --> C[Parse Signed protobuf]
    C --> D{Signature by a usable<br/>signing key?}
    D -->|Yes| E[Parse inner payload]
    D -->|No| K[Update key lists once<br/>and check again]
    K -->|Valid| E
    K -->|Invalid| F[ABORT - tampering detected]
    E --> G{Repository field<br/>matches?}
    G -->|No| I[ABORT - cross-repo attack]
    G -->|Yes| J{Freshness header<br/>valid and not expired?}
    J -->|Yes| H[Trust data]
    J -->|No| L[ABORT - replayed or stale file]
```

## Tarball Verification

### Verification Steps

| Step | Action | Failure Behavior |
|------|--------|------------------|
| 1. Download | Fetch from `/tarballs/{name}-{version}.tar` | Retry/error |
| 2. Compute checksum | SHA-256 of entire tarball | Error |
| 3. Compare | Check against `outer_checksum` from signed registry | **ABORT** |
| 4. Extract | Extract: VERSION, metadata.config, contents.tar.gz, CHECKSUM | Error |
| 5. Inner checksum | Verify CHECKSUM file (optional, legacy) | Warning |

### Checksum Verification Detail

```mermaid
flowchart TD
    A[Download tarball] --> B[Compute SHA-256]
    B --> C{Matches outer_checksum<br/>from registry?}
    C -->|Yes| D[Extract contents]
    C -->|No| E[ABORT - tampering detected]
    D --> F{Check inner<br/>CHECKSUM?}
    F -->|Yes| G{Inner checksum<br/>valid?}
    F -->|No| H[Continue - outer is authoritative]
    G -->|Yes| H
    G -->|No| I[Warn - possible issue]
```

## Client Implementations

| Client | Library | Language | Registry verification |
|--------|---------|----------|-----------------------|
| Mix (Elixir) | hex_core | Erlang | Root keys, from Hex 2.8.0 |
| Rebar3 (Erlang) | hex_core | Erlang | Single RSA public key, until a release with hex_core 0.22.0 or later |
| Gleam | hexpm-rust | Rust | Single RSA public key, until a release with root key verification |

### Verification Code Locations

| Client | Verification Module | Notes |
|--------|---------------------|-------|
| hex_core | `hex_repo` | Shared by Mix and Rebar3 |
| hexpm-rust | `hexpm::repo` | Uses `ring` crate for crypto |

### Conformance Cases

[Changeling](https://github.com/hexpm/changeling) is a server of test registries for Hex clients. Each registry has a known defect, such as an expired key list, a signature by a revoked key or a freshness header for another payload. Each case names the result that a client must get, with the error names of [Registry signing keys](../../registry-signing-keys.md#errors-and-warnings).

A client implementation runs the cases against its own verification. hex_core runs them in CI.

## Error Handling

### Signature Failure

| Response | Action |
|----------|--------|
| Abort | Stop immediately |
| Message | Security error - possible tampering |
| Fallback | **NEVER** fall back to unverified data |

### Checksum Mismatch

| Response | Action |
|----------|--------|
| Abort | Stop immediately |
| Message | Integrity error - possible tampering |
| Fallback | **NEVER** use mismatched artifact |

### Network Failure

| Response | Action |
|----------|--------|
| Retry | Attempt retry with backoff |
| Cache | May fall back to cached data (with warning), until the freshness expiry of the cached entry |
| Reason | Cached data was verified when fetched. After the freshness expiry the repository no longer states that it is current |

## Mirror Security

### Trusted vs Untrusted Mirrors

| Mirror Type | Credentials | Use Case |
|-------------|-------------|----------|
| Trusted | Can receive credentials | Organization-controlled mirrors |
| Untrusted | **NEVER** send credentials | Community mirrors, public caches |

### Untrusted Mirror Security

> [!CAUTION]
> When using untrusted mirrors:
> - **NEVER** send credentials (API keys, tokens)
> - **ALWAYS** verify signatures and the freshness header (both are from hex.pm, not from the mirror)
> - Private packages MUST use trusted endpoints only

```mermaid
flowchart TD
    A[Client] --> B{Mirror type?}
    B -->|Trusted| C[Send credentials OK]
    B -->|Untrusted| D[NO credentials]
    C --> E[Fetch data]
    D --> E
    E --> F[Verify signature and freshness<br/>against the hex.pm keys]
    F -->|Valid| G[Use data]
    F -->|Invalid| H[Reject]
```

## Public Keys

### Root Keys

| Attribute | Value |
|-----------|-------|
| Algorithm | ECDSA P-384 with SHA-384 |
| Number | 3, of which 2 have to sign the intermediate key list |
| Usage | Signatures of the intermediate key list |
| Distribution | Hardcoded in clients |
| Availability | https://hex.pm/docs/public-keys |

Clients fetch the intermediate, signing and freshness public keys in the key lists. See [Signing](./signing.md#keys).

### Legacy Key

| Attribute | Value |
|-----------|-------|
| Algorithm | RSA |
| Key size | 2048 bits |
| Usage | RSA-PKCS1-SHA512 signatures, for clients without root key verification |
| Distribution | Hardcoded in those clients |

### Key Pinning

> [!TIP]
> For high-security environments, verify the root public keys out-of-band before first use. Compare the keys in your client library against the keys published at hex.pm.

## Future: Attestation Verification

Planned verification capabilities for SLSA provenance and other attestations:

| Feature | Description | Status |
|---------|-------------|--------|
| SLSA provenance | Verify build attestations | Planned |
| VEX verification | Verify vulnerability statements | Planned |
| Transparency proofs | Verify inclusion in transparency log | Planned |
| Policy enforcement | Require minimum provenance level | Planned |

## Related Documentation

- [Signing](./signing.md) - How signing works
- [Client Flows](../threat-model/client-flows.md) - Detailed client flows
- [Provenance](./provenance.md) - Build provenance and attestations
