# Registry signing keys

The registry is signed with one RSA key whose public half is compiled into Hex, rebar3 and Gleam. Replacing it requires a release of every client.

This design replaces that key with three tiers of keys:

- Root keys, which clients trust. Two root keys together sign a list of intermediate keys.
- An intermediate key, which signs a list of signing keys.
- Signing keys, which sign the registry files.

The repository serves both lists as files next to the registry files. Once clients trust the root keys, hex.pm replaces a signing key or an intermediate key by publishing a new list. The Fastly edge also signs a freshness header on every registry response, so a client can tell that the file it receives is one that Fastly served in the last 24 hours.

The names `SignedKeys`, `IntermediateKeys`, `SigningKeys` and "key list", the paths `keys/intermediate` and `keys/signing` and the `x-hex-freshness` header are proposals.

The document has these parts:

- [How it works today](#how-it-works-today) and [Keys](#keys) give the context and the design.
- [Format](#format) defines the messages, the signed bytes and the files.
- [Repository rules](#repository-rules) say what a repository does when it signs and publishes.
- [Client verification](#client-verification) says what a client does with a file.
- [Limits](#limits) says what the design doesn't protect.
- [Comparison with TUF](#comparison-with-tuf) says where the design follows The Update Framework and where it doesn't.
- [Replacing keys later](#replacing-keys-later), [Changes per repository](#changes-per-repository) and [This rotation](#this-rotation) cover operation and rollout.

## How it works today

- `Signed` in `registry/signed.proto` has `payload` (1) and `signature` (2). The signature is RSA PKCS#1 v1.5 with SHA-512 over `payload`.
- hexpm signs in `Hexpm.Repository.Storage.sign_and_gzip/1` with `HEXPM_SIGNING_KEY`, for `names`, `versions`, `packages/NAME` and `policies/NAME` of the `hexpm` repository and of every organization repository.
- hex_core verifies in `hex_registry:decode_and_verify_signed/2` with `repo_public_key`, which defaults to the key compiled into `hex_core.erl`. Hex compiles in its own copy in `Hex.Repo`. rebar3 vendors hex_core 0.20.1 with the key. Gleam compiles the key into `compiler-core/src/hex.rs` and verifies in the `hexpm` crate of the `gleam-lang/gleam` repository.
- hexpm's `diff`, `preview` and `hexdocs` services depend on hex_core `~> 0.18.0` and use its default key.
- The Fastly edge decodes `Signed` in `fastly/hex-shared/src/policy.rs` to read a policy's visibility. It doesn't verify the signature.
- No registry payload says when it was built, and nothing ties a file to the current state of the registry. A mirror or proxy can serve an old, validly signed `packages/NAME` that lacks a release, a retirement or an advisory.

## Keys

| Tier | Signs | Held in | Replaced by |
|---|---|---|---|
| Root keys, two, later three | The intermediate key list, two of them together | One YubiKey 5 each, offline | A client release |
| Intermediate key | The signing key list | Cloud KMS HSM, in a Google Cloud project of its own | A root key |
| Signing keys | The registry files | Cloud KMS, in the hexpm project | The intermediate key |
| Freshness key | The freshness header | The secret store of the Fastly `repo` service | The intermediate key |

```mermaid
flowchart TD
    R["Root keys<br/>configured in the client"]
    IL["keys/intermediate<br/>intermediate key list"]
    IK["Intermediate keys"]
    SL["keys/signing<br/>signing key list"]
    SK["Signing keys"]
    FK["Freshness key"]
    F["names, versions,<br/>packages/NAME, policies/NAME"]
    H["x-hex-freshness header"]

    R -->|sign| IL
    IL -->|lists| IK
    IK -->|sign| SL
    SL -->|lists| SK
    SL -->|lists| FK
    SK -->|sign| F
    FK -->|signs| H
```

A client accepts a registry file only if it can follow these signatures from a root key that it trusts to the file.

**Root keys.** The root keys are compiled into clients and sign only the intermediate key list. There are two root keys. Each one is generated on its own YubiKey 5 in a PIV slot and never leaves it. PIV attestation proves that the key was generated on the device. Each YubiKey has firmware 5.7.0 or later. With earlier firmware, someone who has the device and laboratory equipment can extract an ECDSA private key (EUCLEAK, Yubico advisory YSA-2024-03). The firmware of a YubiKey can't be updated, so a device with earlier firmware can't be used. Each YubiKey is kept in a different place, and the YubiKeys are offline and apart except when a list is signed.

A list needs the signatures of two different root keys, the **root threshold**, so someone who steals one YubiKey can't sign a list. hex.pm starts with two root keys and adds a third in a later client release. A list signed by the first two satisfies clients of both releases, so nothing changes for a client when the third key arrives. With three keys, losing one YubiKey leaves two that can sign. Until then losing one leaves none: the published list stays valid until it expires, and every client needs a release with new root keys before that.

**Intermediate key.** The intermediate key signs only the signing key list. It's a Cloud KMS HSM key in a Google Cloud project of its own, which no service account of the hexpm projects can access. A root key can replace it without a client release.

**Signing keys.** Signing keys sign registry files. A signing key is a Cloud KMS key in the hexpm project, and hexpm signs through the KMS API. The hexpm service account can sign with the key and can't export it. Someone who takes over hexpm can sign files only while they have access, and the KMS audit log records each signature. The intermediate key can replace a signing key without a YubiKey.

**Freshness key.** The freshness key signs the freshness header on registry responses. The Fastly `repo` service holds it in its secret store. The signing key list names it, so the intermediate key can replace it without a YubiKey.

The private keys of the root keys, the intermediate key and the signing keys can't be exported. The Fastly service reads the freshness key, so whoever can deploy that service can read it too. Clients learn the intermediate, signing and freshness public keys from the two lists.

The root keys are ECDSA P-384 with SHA-384, and the intermediate, signing and freshness keys are ECDSA P-256 with SHA-256. OTP's `public_key`, ring (which Gleam uses), Cloud KMS and YubiKey PIV support both. A P-256 signature is about 70 bytes and a P-384 signature about 100, where RSA 2048 needs 256. The root keys are the only keys compiled into clients and the ones that take a client release to replace, so they get the larger curve. A client verifies two P-384 signatures for each key list update, and P-256 signatures for everything else.

Each key names its algorithm, so a later key can use a different one. A move to post-quantum signatures is a root roll with an overlap: for a period every list is signed by the old and the new root keys, registry files by both kinds of signing key, and the freshness header by both kinds of freshness key.

## Format

### Messages

`registry/signed.proto`:

```proto
syntax = "proto2";

message Signed {
  // Signed contents
  required bytes payload = 1;
  // RSA-SHA512 signature of the payload, for clients configured with a
  // single repository public key
  optional bytes signature = 2;
  // Signatures of the payload by signing keys listed in the signing
  // key list
  repeated Signature signatures = 3;
}

message Signature {
  // SHA-256 of the key's DER-encoded SubjectPublicKeyInfo
  required bytes key_id = 1;
  // For the ECDSA algorithms, the DER-encoded Ecdsa-Sig-Value
  required bytes signature = 2;
}

// Content of the files keys/intermediate and keys/signing
message SignedKeys {
  // Encoded SigningKeys or IntermediateKeys message
  required bytes payload = 1;
  repeated Signature signatures = 2;
}

message SigningKeys {
  // Increases with every new list
  required uint64 version = 1;
  // Unix time in seconds after which clients reject the list
  required int64 expires_at = 2;
  repeated Key signing_keys = 3;
  // Keys that sign the freshness header. Clients skip the freshness
  // check for a repository without any.
  repeated Key freshness_keys = 4;
}

message IntermediateKeys {
  // Increases with every new list
  required uint64 version = 1;
  // Unix time in seconds after which clients reject the list
  required int64 expires_at = 2;
  repeated Key intermediate_keys = 3;
  // The repository's root keys and their status
  repeated Key root_keys = 4;
}

message Key {
  // Clients skip a key whose algorithm is absent or unknown
  optional KeyAlgorithm algorithm = 1;
  // DER-encoded SubjectPublicKeyInfo
  required bytes public_key = 2;
  // Clients treat an absent or unknown status as KEY_REVOKED
  optional KeyStatus status = 3;
  // Unix time in seconds when a KEY_RETIRING root key stops signing
  // lists. Shown in the client's warning, not enforced by clients.
  optional int64 retires_at = 4;
}

enum KeyAlgorithm {
  // Clients skip the key
  KEY_ALGORITHM_UNSPECIFIED = 0;
  KEY_ALGORITHM_ECDSA_P256_SHA256 = 1;
  KEY_ALGORITHM_ECDSA_P384_SHA384 = 2;
}

enum KeyStatus {
  // Clients treat the key as KEY_REVOKED
  KEY_STATUS_UNSPECIFIED = 0;
  // Signatures by the key are accepted
  KEY_ACTIVE = 1;
  // Root keys only. Signatures by the key are accepted. A client with
  // no KEY_ACTIVE root key tells the user to update.
  KEY_RETIRING = 2;
  // Signatures by the key are rejected
  KEY_REVOKED = 3;
}
```

A file can carry several signatures, one per signing key hexpm holds. This is how an algorithm change works: hexpm signs with a key of each algorithm and a client verifies the one it implements.

The enums are `optional` because protoc-generated proto2 parsers drop an unknown enum value, and a dropped `required` field fails the whole message. Value 0 of each enum is unspecified. A parser that substitutes the default for an absent or unknown value then skips the key or treats it as revoked.

Each signature adds about 110 bytes to a registry file before gzip: a 32-byte key ID, a signature of about 70 bytes and the field headers. A file has one signature, or two while a signing key is replaced. The freshness header is about 190 characters for each key that signs it.

### Signed bytes

Every signature is over `prefix || payload`. Each tier has its own prefix, so a signature made for one purpose can't verify for another.

| Signer | Message | Prefix | Payload |
|---|---|---|---|
| Root key | Intermediate key list | `"hex-registry-intermediate-keys\n"` | `SignedKeys.payload` |
| Intermediate key | Signing key list | `"hex-registry-signing-keys\n"` | `SignedKeys.payload` |
| Signing key | `names` | `"hex-registry-names\n"` | `Signed.payload`, a `Names` message |
| Signing key | `versions` | `"hex-registry-versions\n"` | `Signed.payload`, a `Versions` message |
| Signing key | `packages/NAME` | `"hex-registry-package\n"` | `Signed.payload`, a `Package` message |
| Signing key | `policies/NAME` | `"hex-registry-policy\n"` | `Signed.payload`, a `Policy` message |
| Freshness key | Freshness header | `"hex-registry-freshness\n"` | `expires` as 8 bytes big-endian, then the SHA-256 of `Signed.payload` |

A signing key uses one prefix per kind of resource, and a client verifies a file with the prefix of the resource that it requested. Protobuf decodes the bytes of one message as another message without an error, and `Names` and `Versions` have nearly the same fields. The prefix stops a repository or mirror from serving the signed file of one resource in the place of another.

### Key list files

A repository serves the two lists as files, relative to the repository URL:

| Path | Content |
|---|---|
| `keys/intermediate` | The newest intermediate key list, a `SignedKeys` message |
| `keys/signing` | The newest signing key list, a `SignedKeys` message |

The files are gzipped like registry files and need no authentication. Organization repositories of hex.pm use the files of the `hexpm` repository. A client fetches them from the URL of the `hexpm` repository, without the `repos/ORG` prefix and without credentials.

Registry files don't carry the lists. This has three effects:

- A re-signed list needs no rebuild of the registry files. That makes a short validity cheap.
- A client without stored state stops accepting a revoked signing key after 30 days at most, without a client release.
- A mirror or proxy must serve the key list files.

## Repository rules

This section says what hex.pm does. Another repository that uses root keys follows the same rules, with periods of its own. Its periods can't be longer than the [limits that clients enforce](#terms).

### Periods

| Item | Period |
|---|---|
| Intermediate key list | Valid for 12 months, re-signed every 6 months with two YubiKeys |
| Signing key list | Valid for 30 days, re-signed every 7 days by a scheduled job |
| Freshness header | Valid for 24 hours from its signature, which a response gets at most an hour old |
| Alert for the intermediate key list | Less than 90 days left |
| Alert for the signing key list | Less than 14 days left |

An expired list makes every upgraded client fail on files it has to fetch.

### Registry files

hexpm signs every registry file with every signing key that it holds, with the prefix of the resource.

### Intermediate key list

The intermediate key list holds two sets of keys. `intermediate_keys` are the keys that sign the signing key list. `root_keys` are the repository's root keys with their status. The list has its name from the first set.

`version` increases with every new list, so no two lists with different content have the same version.

As many root keys as the root threshold sign the list, each one marked `KEY_ACTIVE` or `KEY_RETIRING` in it. During a root roll that many old root keys and that many new ones sign it, so clients released before and after the roll can verify it.

A root key that a list marks `KEY_REVOKED` stays in `root_keys` with that status in every later list. A client would trust the key again if a later list left it out.

`KEY_RETIRING` on a root key tells users that a client update is coming. hex.pm publishes an intermediate key list that marks the old root keys as retiring with a `retires_at` date, while an old root key still signs it. A client released before the roll finds that none of its configured root keys is `KEY_ACTIVE`. After each key list update it prints a warning with the date and the update command. Clients don't enforce `retires_at`. An old client stops working after the old root keys stop signing lists. Without stored lists it fails at once. With stored lists it keeps them, and fails when its stored signing key list expires, 30 days later at most.

### Signing key list

The signing key list holds the signing keys and the freshness keys.

`version` increases with every new list, so no two lists with different content have the same version.

A scheduled job in the Google Cloud project of the intermediate key re-signs the signing key list every 7 days. It keeps the keys, increases `version` and sets a new `expires_at`. A change to the keys in the list is a manual step. The job and the script for the manual step both write `keys/signing` only if the object hasn't changed since they read it. The one that loses reads the list again and starts over.

The job makes the intermediate key an online key. Someone who takes over the job can sign a signing key list with a key of their own, until a root key revokes the intermediate key.

### Freshness header

The Fastly `repo` service adds the response header `x-hex-freshness` to every `200` and `304` response for a registry file:

```
x-hex-freshness: expires=1796300000; key=0f84facb7397...9f6e61e9; sig=MEUCIAr...fyzV
```

The value is a list of entries separated by commas, one for each freshness key that signs. The repository sends it as one header field. An entry is a list of parameters separated by semicolons, each a name, `=` and a value. It has each of these three once, in any order:

| Parameter | Value |
|---|---|
| `expires` | Unix time in seconds after which clients reject the response: decimal digits only, from 0 to 2^63 - 1 |
| `key` | SHA-256 of the key's DER-encoded SubjectPublicKeyInfo, as 64 lowercase hex digits |
| `sig` | For the ECDSA algorithms, the DER-encoded Ecdsa-Sig-Value, in base64 with padding |

Spaces and tabs before and after a comma, a semicolon and the first `=` of a parameter are ignored, and there is no other whitespace. A client ignores a parameter with another name. It ignores an entry that it can't parse: one that lacks one of the three parameters or has one twice, or whose value isn't as the table says.

The signature is over the SHA-256 of the file's `Signed.payload`, which the header doesn't carry: a client computes it from the body of a `200` and has it stored for a `304`.

hexpm stores the SHA-256 of the payload as metadata on each registry object in the bucket. The service reads the hash from the bucket's response headers and keeps it with its cached copy. It signs the hash with an `expires` 24 hours ahead and reuses that entry for up to an hour, so a response has an entry with 23 to 24 hours left. It streams the body to the client and doesn't read or decode it. A wrong hash in the metadata makes clients reject the file and can't make them accept one. The files in the bucket and their ETags don't change.

A repository that doesn't sign freshness leaves `freshness_keys` empty, and clients then skip the check.

## Client verification

A repository is configured with either root keys or a single public key. The built-in `hexpm` repository and hex.pm organization repositories use root keys. Repositories added with `mix hex.repo add --root-key PATH` use the given root keys, and `--root-threshold N` sets their root threshold, which is 1 without it. Repositories added with `mix hex.repo add --public-key` keep the single key and today's check of field 2.

The rest of this section applies to a repository with root keys. For such a repository a client doesn't read field 2 and doesn't keep hex.pm's old RSA key. A client that accepted field 2 when field 3 is missing would accept files forged with the old key.

A client can have an option that turns verification off. In Hex that is `HEX_UNSAFE_REGISTRY=1` and in hex_core it's `repo_verify => false`, as today. With such an option the client skips all of this section.

A client does these checks:

| Check | Applies to | Procedure |
|---|---|---|
| The file is signed by a usable signing key. | Every registry file | [`verify_registry_file`](#verifying-a-registry-file) |
| The key lists are current and signed. | `keys/intermediate`, `keys/signing` | [`update_key_lists`](#key-list-update) |
| The file is current. | Every response for a registry file | [`check_freshness`](#freshness-check) |

### Terms

The procedures below use these terms with one meaning each.

**Valid signature entry.** A `Signature` entry is valid for a key, a prefix and a payload if all of these are true:

- `key_id` equals the SHA-256 of the key's `public_key`.
- The client implements the key's `algorithm`, and the key is on the curve of that algorithm.
- `signature` verifies over `prefix || payload` with that key and that algorithm.

An entry that isn't valid is ignored. It isn't an error, and the client continues with the next entry.

**Signed by a set of keys.** A message is signed by a set of keys if at least one of its `signatures` entries is valid for at least one key of the set. Nothing is signed by an empty set. [Signed bytes](#signed-bytes) gives the prefix and the payload of each message.

**Signed by a number of keys of a set.** A message is signed by N keys of a set if N different keys of the set each have a valid `signatures` entry. Two entries by one key count once, and so does a key that is in the set twice.

**Usable key.** A root key is usable if its status is `KEY_ACTIVE` or `KEY_RETIRING`. An intermediate key, a signing key or a freshness key is usable if its status is `KEY_ACTIVE`. A key with any other status isn't usable. That includes an absent status and a status that the client doesn't know. `KEY_RETIRING` has a meaning for root keys only, so any other key with that status isn't usable.

**Valid freshness entry.** An entry of the freshness header is valid for a key and a payload hash if all of these are true:

- `key` equals the SHA-256 of the key's `public_key`.
- The client implements the key's `algorithm`, and the key is on the curve of that algorithm.
- `sig` verifies over `"hex-registry-freshness\n" || expires || payload hash` with that key and that algorithm, where `expires` is 8 bytes big-endian.

An entry that isn't valid is ignored, like a signature entry.

**Expired.** A list is expired if its `expires_at` is lower than or equal to the client's current time, and an entry of the freshness header if its `expires` is.

**Too far ahead.** A signing key list is too far ahead if its `expires_at` is more than 60 days after the client's current time. The limit is higher than the period that hex.pm uses, so a client clock that is behind by some days causes no error. It bounds how long a list stays valid from the time a client checks it. It doesn't bound the age of the list. The intermediate key list has no such limit, because only a root key can sign it.

**Error.** A procedure that raises an error stops. The command fails with a message that names the error. The client doesn't use or cache the file that caused the error, and its stored state stays as it was. [Errors and warnings](#errors-and-warnings) lists every error and the one case where an error becomes a warning.

A file that the client can't decode raises the same error as a file without a valid signature.

### Client state

| State | Scope | Start value |
|---|---|---|
| Configured root keys | Per repository | Compiled in, or given with `--root-key` |
| Root threshold: how many trusted root keys have to sign the intermediate key list | Per repository | Compiled in, 2 for hex.pm, or given with `--root-threshold`, 1 without it |
| `min_version`: the lowest `version` of the intermediate key list that the client accepts | Per repository | Compiled in, or 0 for `--root-key` |
| Stored intermediate key list, in its signed form | Per set of configured root keys and root threshold | None |
| Stored signing key list, in its signed form | Per set of configured root keys and root threshold | None |
| Time of the last key list update | Per set of configured root keys and root threshold | None |
| Cached registry entries, with the ETag and the payload hash of each | Per repository | None |

`hexpm` and every `hexpm:ORG` repository have the same configured root keys and root threshold, so they share the stored lists. A client reads the version and the revoked root keys from its stored intermediate key list, so lists that were stored for a lower root threshold aren't the stored lists of a repository with a higher one. Hex keeps the state in its registry cache under `~/.hex`. hex_core takes the stored lists in its config and returns the lists it selected.

A client without stored state, such as a CI machine with an empty cache, starts every command with the start values.

A client release sets `min_version` to the version of the newest intermediate key list at the time of the release. If the stored intermediate key list has a `version` below `min_version`, the client deletes both stored lists before it does anything else. This occurs after a client upgrade.

The **trusted root keys** are the configured root keys, without the keys that the stored intermediate key list marks `KEY_REVOKED`. For an intermediate key list that the client checks, the keys that this list marks `KEY_REVOKED` are left out too, so a root key that a list revokes doesn't count as its signer. A client with fewer trusted root keys than its root threshold accepts no intermediate key list and needs a release with new root keys.

### Verifying a registry file

```mermaid
flowchart TD
    A["Registry file fetched"] --> B{"Both lists stored, updated in the<br/>last 24 hours and not expired?"}
    B -- yes --> C
    B -- no --> U["Key list update"]
    U --> C{"File signed by the usable keys<br/>of the stored signing key list?"}
    C -- yes --> OK["Accept the payload"]
    C -- no --> D{"Key list update already run<br/>in this command?"}
    D -- no --> U
    D -- yes --> E["Error: untrusted_signature"]
```

```
verify_registry_file(resource, signed):
    if lists_need_update() and not updated_in_this_command:
        update_key_lists()
    if signed_by_signing_key(resource, signed):
        return signed.payload
    if not updated_in_this_command:
        update_key_lists()
        if signed_by_signing_key(resource, signed):
            return signed.payload
    raise untrusted_signature

lists_need_update():
    return there is no stored intermediate key list
        or there is no stored signing key list
        or the last key list update is more than 24 hours ago
        or a stored list is expired

signed_by_signing_key(resource, signed):
    list = stored signing key list
    if there is no list or list is expired:
        return false
    return signed is signed by the usable keys in list.signing_keys
```

The second update covers a signing key that hex.pm added after the client's last update.

The 24 hours are a maximum age. A client that updates more often, for example in every command, is also correct. A client stores the lists for two reasons: it saves two requests per command, and the stored versions let it reject an older list.

After `verify_registry_file` returns, the client decodes the payload and checks its `repository` and `name` fields, as today. The [freshness check](#freshness-check) follows.

### Key list update

The update fetches both lists and replaces the stored ones only if both pass every check.

```
update_key_lists():
    updated_in_this_command = true
    try:
        intermediate = newest_intermediate_list()
        signing = newest_signing_list(intermediate)
    on error:
        if the stored lists are usable:
            warn with the error, and return
        raise the error

    revoked = the keys that are usable in the stored lists
              and aren't usable in intermediate and signing
    store intermediate, signing and the current time
    if revoked isn't empty:
        for every repository that uses these root keys:
            drop the cached entries and their ETags
    if no configured root key is KEY_ACTIVE in intermediate.root_keys:
        warn root_keys_retiring

newest_intermediate_list():
    list = fetch keys/intermediate, or raise key_list_unavailable
    known = version of the stored intermediate key list, or min_version
    if list.version < known:
        raise key_list_rollback
    stored = stored intermediate key list
    if there is a stored list and list.version == stored.version
            and list.payload != stored.payload:
        raise key_list_conflict
    if list isn't signed by root_threshold of the trusted root keys:
        raise untrusted_key_list
    if list is expired:
        raise key_list_expired
    return list

newest_signing_list(intermediate):
    list = fetch keys/signing, or raise key_list_unavailable
    keys = usable keys in intermediate.intermediate_keys
    if list isn't signed by keys:
        raise untrusted_key_list
    stored = stored signing key list
    if stored is signed by keys:
        if list.version < stored.version:
            raise key_list_rollback
        if list.version == stored.version and list.payload != stored.payload:
            raise key_list_conflict
    if list is expired:
        raise key_list_expired
    if list is too far ahead:
        raise key_list_expiry_too_far
    return list
```

The client sends the ETag of a stored list with the fetch. A `304` means that the fetched list is the stored one, and the checks run on it as on any other list.

A stored signing key list that isn't signed by a usable intermediate key doesn't count for the rollback check. This is the case after a root key revokes the intermediate key that signed it.

### Freshness check

The signatures prove that hex.pm published a file. The freshness header proves that Fastly served this payload in the last 24 hours.

A client runs `check_freshness` on every `200` and `304` response for a registry file. On a `200` it runs after `verify_registry_file`, and the payload hash is the SHA-256 of the `Signed.payload` that it received. On a `304` the payload hash is the one stored with the cached entry.

```
check_freshness(response, payload_hash):
    if lists_need_update() and not updated_in_this_command:
        update_key_lists()
    if freshness_keys of the stored signing key list is empty:
        return
    entries = the entries of the x-hex-freshness header,
              or none without the header
    if valid_entries(entries, payload_hash) is empty
            and not updated_in_this_command:
        update_key_lists()
    valid = valid_entries(entries, payload_hash)
    if valid is empty:
        raise untrusted_freshness
    if every entry in valid is expired:
        raise freshness_expired

valid_entries(entries, payload_hash):
    list = stored signing key list
    if there is no list or list is expired:
        return none
    return the entries that are valid for payload_hash
           and a usable key in list.freshness_keys
```

The first update keeps the key lists current for a client whose responses are all `304`. If that update drops the cached entry, the client fetches the file again without an ETag.

The second update covers a freshness key that hex.pm added after the client's last update.

After `untrusted_freshness` on a `304`, the client drops the cached entry and fetches the file again without an ETag, one time.

The signing key list is signed, so only the repository can turn the check off by leaving `freshness_keys` empty.

### Errors and warnings

| Name | Raised when | Result |
|---|---|---|
| `key_list_unavailable` | The client can't fetch a key list file. | See below |
| `untrusted_key_list` | A key list isn't signed by the keys that the client trusts for it. | See below |
| `key_list_rollback` | A key list has a lower `version` than the stored one, or than `min_version`. | See below |
| `key_list_conflict` | A key list has the same `version` as the stored one and a different `payload`. | See below |
| `key_list_expired` | A fetched key list is expired. | See below |
| `key_list_expiry_too_far` | The signing key list has an `expires_at` more than 60 days ahead. | See below |
| `untrusted_signature` | A registry file isn't signed by a usable signing key, also after one key list update in this command. | The command fails. |
| `untrusted_freshness` | A response has no `x-hex-freshness` header, or the header has no entry that a usable freshness key signed for the hash of the payload. | The command fails. |
| `freshness_expired` | Every entry of the freshness header that a usable freshness key signed for the payload is expired. | The command fails. |
| `root_keys_retiring` | No configured root key is `KEY_ACTIVE` in the stored intermediate key list. | Warning. The command continues, and the client verifies with its trusted root keys as before. The message names `retires_at` and tells the user to install a newer release of the client. |

The stored lists are usable if both are stored, neither is expired, the root threshold of the trusted root keys signed the intermediate key list, and one of its usable intermediate keys signed the signing key list. A client checks that each time it uses them, because its root keys and its root threshold can have changed since it stored them.

The six key list errors have one of two results. If the stored lists are usable, the client prints the error as a warning and continues with them. Otherwise the command fails, because the client has no list to verify a file with.

A message for `key_list_expired`, `key_list_expiry_too_far` or `freshness_expired` names the expiry time and the local time, because a wrong clock causes the same error.

### Cached entries

An unreachable repository isn't one of the errors above. If the client can't fetch a registry file, Hex uses its cached entry, as today.

On a `304`, Hex keeps using the cached entry if the response passes `check_freshness`. Hex verified the signature of the entry when it fetched it and doesn't verify it again. A list that revokes the key that signed the entry drops it.

After one of the errors above, the client doesn't use a cached entry in the place of the rejected file.

On upgrade, Hex drops the cached entries that an earlier release verified with the RSA key.

## Limits

### Revoked keys

The stored versions stop a client from accepting an older list in which a revoked key is still active. A client with stored state learns of a revocation within 24 hours.

A client without stored state, such as a CI machine with an empty cache, fetches both lists on every run. Someone who controls the connection or the mirror can give it an older list until that list expires:

- A revoked signing key stays usable against such a client for 30 days at most. If someone signed signing key lists of their own with the intermediate key, those stay usable until the intermediate key list that names the key expires.
- A revoked freshness key stays usable against such a client for the same time as a revoked signing key.
- A revoked intermediate key stays usable against such a client for 12 months at most, or until the client is upgraded to a release with a higher `min_version`. After an intermediate key is compromised, the next release of each client raises that version.

### Compromised root key

Someone who holds as many root keys as a client's root threshold can sign an intermediate key list of their own for that client, which for hex.pm is two YubiKeys from two places. One root key isn't enough. A root key that may be in other hands is marked `KEY_REVOKED` in a list that the root threshold of the other root keys signs, which hex.pm can do once it has three. With two, such a key means a release of every client with new root keys.

### Freshness

- A mirror or proxy can replay a response for 24 hours at most.
- A client uses its cached entries when a fetch fails. Someone who controls the connection can answer with errors and keep such a client on its cached entries without a time limit. They can't give it a file that it hasn't verified before.
- Fastly signs the header. A stale copy inside Fastly or in the bucket gets a current header. Someone who takes over the Fastly service, or who has the freshness key, can make an old file pass as current until a list revokes the key. They can't change the content of a file, which the signing key covers.
- A client whose clock is more than 24 hours ahead rejects every response. A client whose clock is more than 30 days behind rejects a new signing key list.

### Mirrors and proxies

A mirror or proxy must serve the key list files and pass the `x-hex-freshness` header through with the response that it belongs to. It must also fetch a file again before the header expires, which means that it honors `Cache-Control`. A standard HTTP cache does both. [RFC 9111 section 3.1](https://www.rfc-editor.org/rfc/rfc9111.html#section-3.1) requires a cache to store every response header field that it receives, including fields that it doesn't recognize.

A mirror that copies registry files into its own storage has no header to serve. Clients reject its files for a repository that has freshness keys.

The two mirrors that hex.pm documents don't meet these rules today. On 2026-11-26 jsDelivr served a `versions` file that was 9.7 days old, without the response headers of repo.hex.pm. UPYUN served a `names` file that was 16.6 days old. Nobody has checked whether Artifactory and Cloudsmith pass paths and headers that they don't know.

### Not measured

- The cost of the freshness signature on Fastly. A signature took 1.4 ms in a WebAssembly build of the service on a laptop, which is why the service reuses a signed entry for an hour.
- A publish signs three files and a full rebuild signs every file. The latency per publish and the KMS quota for a rebuild haven't been measured.

## Comparison with TUF

[The Update Framework](https://theupdateframework.io/) (TUF) defines four roles: root, targets, snapshot and timestamp. This design takes some of its ideas and isn't an implementation of it.

| TUF | This design |
|---|---|
| Root metadata, which names the keys of the other roles | The intermediate key list, signed by root keys that are compiled into the client |
| An offline targets role that delegates to online keys | The intermediate key, which signs the signing key list |
| Targets metadata, which lists the hash and the length of every target file | `packages/NAME`, which lists the checksums of every release tarball |
| Timestamp metadata with a short expiry, signed by an online key | The freshness header, signed at the Fastly edge |
| The client rejects metadata with a lower version than the one it trusts | The rollback checks on the key lists |
| Every root version is kept, and a client follows them to new root keys | Not present. A root roll is a client release. |
| Snapshot metadata, which ties every file to one state of the repository | Not present. Each response proves its own freshness. |
| A threshold of signatures per role | The root threshold, for the root keys only. One signature is enough for the other lists and for registry files. |
| A maximum length for every download | Not present |

### What TUF protects and this design doesn't

- **Freshness signed at the source.** Fastly signs the freshness header, so a stale copy inside Fastly gets a current header. In TUF the repository signs the timestamp.
- **Root rolls without a client release.** A client trusts only the root keys of its release. In TUF a client follows the root versions to new root keys.
- **Separate online roles.** One set of signing keys signs every registry file. Someone who can sign with a signing key can forge every registry file. TUF can give the timestamp, snapshot and targets roles different keys.
- **Length limits.** This design sets no maximum size for a file, so a mirror can send a client a file without end. A client can set limits of its own.

### Why this design doesn't use TUF

- **Clients.** hex_core has no dependencies, because rebar3 and Hex vendor it. We know of no maintained TUF client in Erlang or Elixir, so hex_core would need a new implementation of the TUF client workflow.
- **Format.** The registry has signed protobuf files that every client and mirror reads. The existing TUF tools read and write JSON metadata. TUF would add a second set of metadata files next to the registry files, or replace the registry format.
- **Size.** Targets metadata lists every target file. For the number of packages on hex.pm that needs delegations to many smaller metadata files, which hexpm would have to build and sign on every publish.
- **Time.** The old RSA key must stop being trusted soon, and that needs a release of every client. This design changes the files and the code paths that exist.

The design keeps the way to TUF open. The key lists are separate files with versions, and the signatures name their keys, so thresholds, length limits and a chain of root key lists can each be added later without a new root of trust.

## Replacing keys later

A signing key is replaced with the intermediate key:

1. Create the new signing key in KMS. Sign and publish a signing key list that has both signing keys active.
2. Deploy hexpm so it signs with both keys. Rebuild every registry file and policy and purge the CDN.
3. Deploy hexpm so it signs with the new key only. Then sign and publish a signing key list that marks the old key `KEY_REVOKED`.

A compromised key goes through the same three steps. A list that revoked the old key before step 2 finished would make every client that had stored it reject the files not yet rebuilt or still cached at the CDN.

The intermediate key is replaced the same way one tier up. The root keys sign an intermediate key list with both intermediate keys active, and the new intermediate key signs the signing key list. Then the root keys sign an intermediate key list that revokes the old intermediate key. Clients then drop every signing key list that only the old intermediate key signed. Neither step needs a rebuild.

The freshness key is replaced like a signing key, without a rebuild. The intermediate key signs a signing key list with both freshness keys active, the Fastly service switches to the new key, and a later list revokes the old one.

No client needs a release for any of these. [Revoked keys](#revoked-keys) gives the limits for clients without stored state.

A root key is replaced with a client release:

1. Generate the new root keys. From then on, sign every intermediate key list with the root threshold of the old root keys and of the new ones, and list the new root keys as `KEY_ACTIVE`.
2. Release the clients with the new root keys.
3. Mark the old root keys `KEY_RETIRING` with a `retires_at` date. Clients released before the roll then print the warning.
4. At that date, stop signing with the old root keys. A client released before the roll then fails at once if it has no stored lists, and otherwise when its stored signing key list expires, 30 days later at most.

A third root key is added without a roll. It goes into a client release with the same root threshold of two, and the first two root keys keep signing, which clients of both releases accept.

With three root keys, a lost YubiKey leaves two that sign, and a replacement key goes into the next client release. If fewer root keys are left than the root threshold, nothing can sign the next intermediate key list, and every client needs a release with new root keys before the last list expires. That is the case after one loss while there are two root keys, and after two losses once there are three.

## Changes per repository

### specifications

`registry/signed.proto` changes as above. `registry-v2.md` gets the key list files, the freshness header, the verification steps and the freshness check. In `security/supply-chain/signing.md` the "Key Management" section is rewritten and the chain of trust comes off "Planned Improvements". The repository gets test vectors that every client implementation runs: a valid file, an expired list, a revoked key, a list with a lower version, a list with the same version and a different payload, a signature with the prefix of another tier, a signature with the prefix of another resource, a signing key list with an `expires_at` that is too far ahead, and a freshness header that is missing, expired, signed by an unknown key or made for another payload.

### hex_core

`hex_pb_signed` is regenerated. `hex_registry` signs with a list of signing keys, where a key is a private key or a function that signs. Its functions that sign and verify take the kind of resource. It builds and signs both lists and verifies as above. `hex_repo` fetches the key list files. `hex_core:default_config/0` replaces `repo_public_key` for hex.pm with the root public keys and `min_version`. Custom repositories are configured with root public keys or with `repo_public_key`. `hex_repo` passes the `x-hex-freshness` header to `hex_registry`, which parses it and gets the freshness check.

### hex

Hex vendors the new hex_core, and `Hex.Repo` replaces `@hexpm_public_key` with the root keys. `Hex.Registry.Server` stores the lists, runs the key list update, drops cached entries as described under client verification, and prints the retiring warning. It runs the freshness check on every registry response and stores the payload hash of each cached entry. It also gets error messages for an expired list, a revoked key, a list with an expiry that is too far ahead, and a freshness header that is missing, expired or not valid. `mix hex.repo add` and `mix hex.repo set` get `--root-key PATH`, which configures the repository with a root public key and can be given more than once, and `--root-threshold N`. `mix hex.registry build` doesn't change.

### hexpm

`Storage.sign_and_gzip/1` signs through KMS with the configured signing keys, and fills field 2 from the old RSA key while one is configured. It stores the SHA-256 of the payload as metadata on each registry object. `HEXPM_SIGNING_KEY` becomes optional in `config/runtime.exs`. Development and test environments sign with a local key. A publish signs three files and a full rebuild signs every file. The latency per publish and the KMS quota for a rebuild haven't been measured.

At boot hexpm fetches both lists and checks that the signing key list verifies against the configured root public keys and lists every configured signing key as active. It refuses to start otherwise.

A job rebuilds every registry file and policy of every repository and purges the CDN. The public keys page lists the root keys and the revoked RSA key. `diff`, `preview` and `hexdocs` get the new hex_core and keep the lists in memory.

### hexpm-ops

Terraform creates the signing key in KMS, with permission to sign for the hexpm service account and with data access audit logs. Terraform also creates the Google Cloud project and the KMS key for the intermediate key, and the scheduled job in that project that re-signs the signing key list. That job can write only the `keys/signing` object of the repository bucket. One script signs a changed signing key list with the KMS key, another signs an intermediate key list with two YubiKeys, one after the other. Both verify the result, upload it and purge the CDN. The Fastly `repo` service gets the freshness key in its secret store. It reads the payload hash from the object metadata and adds the header to `200` and `304` responses. An alert fires when the signing key list has less than 14 days left, when the intermediate key list has less than 90 days left, or when a check finds a registry response without a valid freshness header. Staging gets its own root keys, intermediate key, signing key and freshness key, and every step runs there first.

### Outside the hexpm organization

rebar3 vendors the new hex_core. Gleam needs everything under [Format](#format) and [Client verification](#client-verification) in the `hexpm` crate of the `gleam-lang/gleam` repository, and the root keys in the compiler. Mirrors and proxies must serve `keys/intermediate` and `keys/signing`, pass the `x-hex-freshness` header through and honor `Cache-Control`. Proxies that verify hex.pm's signature with the old key need the new format before the cutoff. Artifactory and Cloudsmith may be among them. Nobody has checked that, or whether they pass paths and headers that they don't know.

## This rotation

1. Check that each YubiKey has firmware 5.7.0 or later, and generate a root key on each one. Create the intermediate key and the new signing key in KMS, and the freshness key in the Fastly secret store. Sign intermediate key list version 1 with both root keys and signing key list version 1 with the intermediate key.
2. Merge the specification and release hex_core with the new format and the new verification. `default_config/0` keeps the RSA key in this release.
3. Publish the key list files. Deploy hexpm so every file carries field 3, with field 2 still signed by the old RSA key. Deploy the Fastly `repo` service so registry responses carry the freshness header. Run the rebuild job and confirm the CDN serves the new files, the key list files and the header. Released clients keep working because they read only field 2.
4. Tell the operators of the mirrors in the hex.pm documentation what [Mirrors and proxies](#mirrors-and-proxies) requires. Remove a mirror from the documentation if it doesn't meet that before step 5.
5. Release hex_core with the root keys in `default_config/0`. Release Hex, rebar3 and Gleam with the new verification and the root keys, and bump hex_core in `diff`, `preview` and `hexdocs`. These require field 3, the key list files and the freshness header, so none of them ships before step 3 is confirmed. A release with the root keys and without the new verification isn't possible, because a root key doesn't sign registry files. From their release on, upgraded clients reject files signed only with the old key.
6. Announce a cutoff date in the incident blog post and the user email. The announcement says that an upgraded client needs a mirror that meets the rules for mirrors.
7. At the cutoff, deploy hexpm without the old key and run the rebuild job. After no SecretSync resource, Pod or Job template references `hexpm-signing-key` version 1, destroy that version. Field 2 is then 256 zero bytes, which released clients reject through their ordinary bad-signature path. An absent field 2 would crash released hex_core on a failed map match in `decode_and_verify_signed/2`.

At the cutoff a released client fails on files it has to fetch. Hex prints its existing signature error, which points at https://hex.pm/docs/public_keys. Released Hex with a cached entry for a package prints "Failed to fetch record" and continues on the cached data (`Hex.Registry.Server.write_result/4`), so a project with a lock file and a warm cache keeps building until it needs a package or version it hasn't cached.

Clients that are never upgraded keep accepting signatures from the old key for as long as they run. Users on Elixir versions older than Hex main supports (`~> 1.12`) can only continue with `HEX_UNSAFE_REGISTRY=1`.
