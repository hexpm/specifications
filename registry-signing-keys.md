# Registry signing keys

A repository signs its [registry files](./registry-v2.md) so that clients can verify them when they come through a mirror or a proxy. This document specifies signing with root keys: the keys, the files and messages, what a repository does when it signs and publishes, and what a client does to verify a file.

A repository can instead sign with a single public key, as [Registry v2](./registry-v2.md#signing) describes. Replacing that key requires every client to be configured with the new one. With root keys a repository replaces the keys that sign its registry files by publishing a new key list, and a client can tell that a file it receives was served recently.

The document has these parts:

- [Keys](#keys) describes the tiers of keys.
- [Format](#format) defines the messages, the signed bytes, the key list files and the freshness header.
- [Repository rules](#repository-rules) say what a repository does when it signs and publishes.
- [Client verification](#client-verification) says what a client does with a file. [Changeling](https://github.com/hexpm/changeling) has test registries and the expected results for an implementation of it.
- [Limits](#limits) says what the scheme doesn't protect.
- [Replacing keys](#replacing-keys) gives the order of steps for each tier.
- [Hex.pm](#hexpm) gives the keys and periods of hex.pm.

## Keys

| Tier | Signs | Replaced by |
|---|---|---|
| Root keys | The intermediate key list, as many of them together as the root threshold | A client release, or new client configuration |
| Intermediate keys | The signing key list | The root keys |
| Signing keys | The registry files | An intermediate key |
| Freshness keys | The freshness header | An intermediate key |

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

**Root keys.** Clients are configured with the root keys of a repository, and the root keys of hex.pm are compiled into clients. Root keys sign only the intermediate key list. A list needs the signatures of as many different root keys as the **root threshold**, so with a threshold of two someone who has one root key can't sign a list.

**Intermediate keys.** An intermediate key signs only the signing key list. The root keys replace it by signing a new intermediate key list.

**Signing keys.** Signing keys sign the registry files. An intermediate key replaces a signing key by signing a new signing key list.

**Freshness keys.** A freshness key signs the freshness header on registry responses. The signing key list names the freshness keys, so an intermediate key replaces them too. A repository can leave them out.

Clients learn the intermediate, signing and freshness public keys from the two lists.

Each key names its algorithm:

| Algorithm | Family | Public key | Signature |
|---|---|---|---|
| `KEY_ALGORITHM_ECDSA_P256_SHA256` | ECDSA | P-256 | ECDSA with SHA-256, the DER-encoded Ecdsa-Sig-Value |
| `KEY_ALGORITHM_ECDSA_P384_SHA384` | ECDSA | P-384 | ECDSA with SHA-384, the DER-encoded Ecdsa-Sig-Value |

A public key is a DER-encoded SubjectPublicKeyInfo. For the ECDSA algorithms it names the curve by its object identifier and holds the uncompressed point, so a key of an algorithm has a fixed length and starts with fixed bytes. A client doesn't accept a key in another encoding, in a key list or as a configured root key. Keys are compared by the bytes of `public_key`, so each key has one `public_key` and one `key_id`.

Every algorithm belongs to a **family**, and the two algorithms above are in the ECDSA family. A later version of this specification can add algorithms of a stronger family, such as a post-quantum one. A repository then has keys of both families in one tier and signs with all of them. A client verifies with the keys of the strongest family that it implements, and requires a signature of that family once the tier has a key of it. A client skips the keys of an algorithm that it doesn't implement, so a client released before the new family keeps verifying with the ECDSA keys.

## Format

### Messages

The messages are defined in [`registry/signed.proto`](./registry/signed.proto).

A registry file is a `Signed` message. Its `signatures` field holds one `Signature` entry for each signing key that the repository signs with, and its `signature` field holds the signature for clients that are configured with a single public key. A repository can fill both.

A key list file is a `SignedKeys` message. Its `payload` is an encoded `IntermediateKeys` or `SigningKeys` message.

A `Signature` names its key by `key_id`, the SHA-256 of the key's DER-encoded SubjectPublicKeyInfo. [Keys](#keys) gives the encoding of its `signature` for each algorithm.

A file can carry several signatures, one for each key that the repository signs with.

The enums are `optional` because protoc-generated proto2 parsers drop an unknown enum value, and a dropped `required` field fails the whole message. Value 0 of each enum is unspecified. A parser that substitutes the default for an absent or unknown value then skips the key or treats it as revoked.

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

The files are gzipped like registry files and need no authentication. A file is at most 65,536 bytes uncompressed, and a client rejects a larger one, see [File size](#file-size). Organization repositories of hex.pm use the files of the `hexpm` repository. A client fetches them from the URL of the `hexpm` repository, without the `repos/ORG` prefix and without credentials.

A mirror or proxy must serve the key list files.

### Freshness header

A repository with freshness keys adds the response header `x-hex-freshness` to every `200` and `304` response for a registry file:

```
x-hex-freshness: expires=1796300000; key=0f84facb7397...9f6e61e9; sig=MEUCIAr...fyzV
```

The value is a list of entries separated by commas, one for each freshness key that signs. The repository sends it as one header field. An entry is a list of parameters separated by semicolons, each a name, `=` and a value. It has each of these three once, in any order:

| Parameter | Value |
|---|---|
| `expires` | Unix time in seconds after which clients reject the response: decimal digits only, from 0 to 2^63 - 1 |
| `key` | SHA-256 of the key's DER-encoded SubjectPublicKeyInfo, as 64 lowercase hex digits |
| `sig` | The signature, encoded as [Keys](#keys) gives for the algorithm of the key, in base64 with padding |

Spaces and tabs before and after a comma, a semicolon and the first `=` of a parameter are ignored, and there is no other whitespace. A client ignores a parameter with another name. It ignores an entry that it can't parse: one that lacks one of the three parameters or has one twice, or whose value isn't as the table says.

The signature is over the SHA-256 of the file's `Signed.payload`, which the header doesn't carry: a client computes it from the body of a `200` and has it stored for a `304`.

## Repository rules

### Registry files

A repository signs every registry file with every signing key that it holds, with the prefix of the resource. [Replacing keys](#replacing-keys) gives the order in which a key is added to the files and to the signing key list.

### Intermediate key list

The intermediate key list holds two sets of keys. `intermediate_keys` are the keys that sign the signing key list. `root_keys` are the repository's root keys with their status. The list has its name from the first set.

`version` increases with every new list, so no two lists with different content have the same version.

As many root keys as the root threshold sign the list, each one marked `KEY_ACTIVE` or `KEY_RETIRING` in it. During a root roll that many old root keys and that many new ones sign it, so clients released before and after the roll can verify it.

A root key that a list marks `KEY_REVOKED` stays in `root_keys` with that status in every later list, until no client in use is configured with the key. A client without stored lists would trust the key again if a later list left it out, and a client that is configured with the key and has stored a list with it revoked rejects a later list that doesn't have it revoked.

The `expires_at` of the list is at most 400 days ahead, which is the [limit that clients enforce](#terms).

`min_signing_keys_version` is the lowest `version` of the signing key list that clients accept. A list that revokes an intermediate key sets it to the version of the published signing key list, and no later list lowers it.

`KEY_RETIRING` on a root key tells users that a client update is coming. The repository publishes an intermediate key list that marks the old root keys as retiring with a `retires_at` date, while as many old root keys as the root threshold still sign it. A client released before the roll finds that none of its configured root keys is `KEY_ACTIVE`. After each key list update it prints a warning with the date and the update command. Clients don't enforce `retires_at`. An old client stops working after the old root keys stop signing lists. Without stored lists it fails at once. With stored lists it keeps them, and fails when its stored signing key list expires.

### Signing key list

The signing key list holds the signing keys and the freshness keys.

`version` increases with every new list, so no two lists with different content have the same version.

An intermediate key that is `KEY_ACTIVE` in the published intermediate key list signs the list. Its `expires_at` is at most 60 days ahead, which is the [limit that clients enforce](#terms).

### Expiry

An expired list makes every client fail on files that it has to fetch. A repository signs and publishes each list again before it expires. The new list has a higher `version` and a later `expires_at`, also when its keys are the same.

### Freshness header

A repository that signs freshness lists its freshness keys in the signing key list and sends the header on every `200` and `304` response for a registry file. The `expires` of an entry is the time until which the repository states that the payload is the current one. The entry is over the SHA-256 of the `Signed.payload` of the file that the response is for. On a `304` that is the file that the ETag in the request names.

A repository that doesn't sign freshness leaves `freshness_keys` empty, and clients then skip the check.

## Client verification

A repository is configured with either root keys or a single public key. The `hexpm` repository and hex.pm organization repositories use root keys. In Hex, a repository added with `mix hex.repo add --root-key PATH` uses the given root keys, and `--root-threshold N` sets its root threshold, which is 1 without it. A repository added with `mix hex.repo add --public-key` has a single key, and the client verifies the `signature` field as [Registry v2](./registry-v2.md#signing) describes.

The rest of this section applies to a repository with root keys. For such a repository a client doesn't read the `signature` field. A client that accepted `signature` when `signatures` is missing would accept files signed with the single key.

A client can have an option that turns verification off. In Hex that is `HEX_UNSAFE_REGISTRY=1` and in hex_core it's `repo_verify => false`. With such an option the client skips all of this section.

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
- The client implements the key's `algorithm`, and `public_key` is a key of that algorithm in the encoding that [Keys](#keys) gives.
- `signature` verifies over `prefix || payload` with that key and that algorithm.

An entry that isn't valid is ignored. It isn't an error, and the client continues with the next entry.

**Strongest keys of a set.** The strongest keys of a set of keys are the keys of one [family](#keys): the strongest family that the client implements and that the set has a key of. In a set with keys of ECDSA and of a stronger family they are the keys of the stronger family for a client that implements it, and the ECDSA keys for a client that doesn't. A set without a key that the client implements has none.

**Signed by a set of keys.** A message is signed by a set of keys if at least one of its `signatures` entries is valid for at least one of the strongest keys of the set. Nothing is signed by a set without strongest keys, which includes an empty set. A message with more than 16 `signatures` entries is signed by no set. [Signed bytes](#signed-bytes) gives the prefix and the payload of each message.

**Signed by a number of keys of a set.** A message is signed by N keys of a set if N different keys among the strongest keys of the set each have a valid `signatures` entry. Two entries by one key count once, and so does a key that is in the set twice.

**Usable key.** A root key is usable if its status is `KEY_ACTIVE` or `KEY_RETIRING`. An intermediate key, a signing key or a freshness key is usable if its status is `KEY_ACTIVE`. A key with any other status isn't usable. That includes an absent status and a status that the client doesn't know. `KEY_RETIRING` has a meaning for root keys only, so any other key with that status isn't usable.

**Valid freshness entry.** An entry of the freshness header is valid for a key and a payload hash if all of these are true:

- `key` equals the SHA-256 of the key's `public_key`.
- The client implements the key's `algorithm`, and `public_key` is a key of that algorithm in the encoding that [Keys](#keys) gives.
- `sig` verifies over `"hex-registry-freshness\n" || expires || payload hash` with that key and that algorithm, where `expires` is 8 bytes big-endian.
- `expires` is at most 60 days after the client's current time. A freshness key is named by a signing key list, and no such list is valid for longer.

An entry that isn't valid is ignored, like a signature entry.

**Expired.** A list is expired if its `expires_at` is lower than or equal to the client's current time, and an entry of the freshness header if its `expires` is.

**Too far ahead.** A signing key list is too far ahead if its `expires_at` is more than 60 days after the client's current time, and an intermediate key list if its `expires_at` is more than 400 days after it. It bounds how long a list stays valid from the time a client checks it. It doesn't bound the age of the list.

**Error.** A procedure that raises an error stops. The command fails with a message that names the error. The client doesn't use or cache the file that caused the error, and its stored state stays as it was. [Errors and warnings](#errors-and-warnings) lists every error and the one case where an error becomes a warning.

A file that the client can't decode raises the same error as a file without a valid signature.

### Client state

| State | Scope | Start value |
|---|---|---|
| Configured root keys | Per repository | Compiled in, or given with `--root-key` |
| Root threshold: how many trusted root keys have to sign the intermediate key list | Per repository | Compiled in, or given with `--root-threshold`, 1 without it |
| `min_version`: the lowest `version` of the intermediate key list that the client accepts | Per repository | Compiled in, or 0 for `--root-key` |
| Stored intermediate key list, in its signed form | Per set of configured root keys and root threshold | None |
| Stored signing key list, in its signed form | Per set of configured root keys and root threshold | None |
| Time of the last key list update | Per set of configured root keys and root threshold | None |
| Cached registry entries, with the ETag, the payload hash and the freshness expiry of each | Per repository | None |

`hexpm` and every `hexpm:ORG` repository have the same configured root keys and root threshold, so they share the stored lists. A client reads the version and the revoked root keys from its stored intermediate key list, so lists that were stored for a lower root threshold aren't the stored lists of a repository with a higher one. Hex keeps the state in its registry cache under `~/.hex`. hex_core takes the stored lists in its config and returns the lists it selected.

A client without stored state, such as a CI machine with an empty cache, starts every command with the start values.

A client release sets `min_version` to the version of the newest intermediate key list at the time of the release. If the stored intermediate key list has a `version` below `min_version`, the stored lists are **outdated**: the client doesn't verify with them, and a key list update doesn't compare versions with them. The client keeps them until that update. The root keys that the outdated intermediate key list has as not usable stay untrusted and have to stay not usable in the new list, and the update compares the keys of the outdated lists with the new lists to find revoked keys. This occurs after a client upgrade.

The **trusted root keys** are the strongest keys of the configured root keys, without the keys that the stored intermediate key list has with a status that isn't usable. An outdated list counts for this too. The family is the one of the configured root keys, so a list that revokes the root keys of the strongest family doesn't make the client verify with the root keys of another one. For an intermediate key list that the client checks, the keys that this list has with a status that isn't usable are left out too, so a root key that a list revokes doesn't count as its signer. A client with fewer trusted root keys than its root threshold accepts no intermediate key list and needs a release with new root keys.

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
        or the stored lists are outdated

signed_by_signing_key(resource, signed):
    list = stored signing key list, or none if it is outdated
    if there is no list or list is expired:
        return false
    return signed is signed by the usable keys in list.signing_keys
```

The second update covers a signing key that the repository added after the client's last update.

The 24 hours are a maximum age. A client that updates more often, for example in every command, is also correct. A client stores the lists for two reasons: it saves two requests per command, and the stored versions let it reject an older list.

After `verify_registry_file` returns, the client decodes the payload and checks its `repository` and `name` fields. The [freshness check](#freshness-check) follows.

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

    revoked = the keys that are usable in the stored lists, also in
              outdated ones, and aren't usable in intermediate and signing
    store intermediate, signing and the current time
    if revoked isn't empty:
        for every repository that uses these root keys:
            drop the cached entries and their ETags
    if no configured root key is KEY_ACTIVE in intermediate.root_keys:
        warn root_keys_retiring

newest_intermediate_list():
    list = fetch keys/intermediate, or raise key_list_unavailable
    if an entry of list.root_keys names an ECDSA algorithm
            and isn't a key of it in the encoding that Keys gives:
        raise untrusted_key_list
    if list isn't signed by root_threshold of the trusted root keys:
        raise untrusted_key_list
    stored = stored intermediate key list, or none if it is outdated
    known = stored.version, or min_version without stored
    if list.version < known:
        raise key_list_rollback
    if there is a stored list and list.version == stored.version
            and list.payload != stored.payload:
        raise key_list_conflict
    if the root_keys of the stored list, also of an outdated one, have a
            configured root key with a status that isn't usable
            and list.root_keys doesn't have it with such a status:
        raise untrusted_key_list
    if list is expired:
        raise key_list_expired
    if list is too far ahead:
        raise key_list_expiry_too_far
    return list

newest_signing_list(intermediate):
    list = fetch keys/signing, or raise key_list_unavailable
    keys = usable keys in intermediate.intermediate_keys
    if list isn't signed by keys:
        raise untrusted_key_list
    if list.version < intermediate.min_signing_keys_version:
        raise key_list_rollback
    stored = stored signing key list, or none if it is outdated
    if there is a stored list and it is signed by keys:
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

The signatures of the intermediate key list are checked before its version, so a list that the root keys didn't sign raises `untrusted_key_list` whatever its version is.

A stored signing key list that isn't signed by a usable intermediate key doesn't count for the rollback check. This is the case after a root key revokes the intermediate key that signed it. The `min_signing_keys_version` of the intermediate key list, which is 0 when absent, then keeps the client from accepting an older signing key list that another intermediate key signed.

A root key entry in another encoding wouldn't match the configured root key that its status is for, so the list is rejected. The client doesn't check the encoding of an entry with an absent or unknown algorithm. The status of such an entry still applies to a configured root key with the same `public_key`.

### Freshness check

The signatures prove that the repository published a file. The freshness header proves that the repository stated, at most as long ago as its freshness period, that this payload is the current one.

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
    store the latest expires in valid as the freshness expiry
        of the cached entry

valid_entries(entries, payload_hash):
    list = stored signing key list, or none if it is outdated
    if there is no list or list is expired:
        return none
    return the entries that are valid for payload_hash and one of
           the strongest keys of the usable keys in list.freshness_keys
```

The first update keeps the key lists current for a client whose responses are all `304`. If that update drops the cached entry, the client fetches the file again without an ETag.

The second update covers a freshness key that the repository added after the client's last update.

After `untrusted_freshness` on a `304`, the client fetches the file again without an ETag, one time.

A header with more than 16 entries has no valid entries.

The signing key list is signed, so only the repository can turn the check off by leaving `freshness_keys` empty. A response that the client accepts with the check off leaves its cached entry without a freshness expiry.

### Errors and warnings

| Name | Raised when | Result |
|---|---|---|
| `key_list_unavailable` | The client can't fetch a key list file. | See below |
| `untrusted_key_list` | A key list isn't signed by the keys that the client trusts for it. Or an entry of `root_keys` in the intermediate key list names an ECDSA algorithm and isn't in the encoding that [Keys](#keys) gives, or the list doesn't have a configured root key as not usable that the stored list has as not usable. Or a key list file is larger than 65,536 bytes uncompressed. | See below |
| `key_list_rollback` | A key list has a lower `version` than the stored one, or than `min_version`, or the signing key list has a lower `version` than `min_signing_keys_version`. | See below |
| `key_list_conflict` | A key list has the same `version` as the stored one and a different `payload`. | See below |
| `key_list_expired` | A fetched key list is expired. | See below |
| `key_list_expiry_too_far` | The signing key list has an `expires_at` more than 60 days ahead, or the intermediate key list more than 400 days ahead. | See below |
| `untrusted_signature` | A registry file isn't signed by a usable signing key, also after one key list update in this command. | The command fails. |
| `untrusted_freshness` | A response has no `x-hex-freshness` header, or the header has no [valid entry](#terms) for the hash of the payload and one of the strongest keys of the usable freshness keys. | The command fails. |
| `freshness_expired` | Every such valid entry of the freshness header is expired. | The command fails. |
| `cache_expired` | The client can't fetch a registry file, and the freshness expiry of its cached entry is lower than or equal to the client's current time. | The command fails. |
| `root_keys_retiring` | No configured root key is `KEY_ACTIVE` in the stored intermediate key list. | Warning. The command continues, and the client verifies with its trusted root keys as before. The message names `retires_at` and tells the user to install a newer release of the client. |

The stored lists are usable if both are stored, they aren't outdated, neither is expired, the root threshold of the trusted root keys signed the intermediate key list, one of its usable intermediate keys signed the signing key list, and the signing key list's `version` isn't below `min_signing_keys_version`. A client checks that each time it uses them, because its root keys and its root threshold can have changed since it stored them.

The six key list errors have one of two results. If the stored lists are usable, the client prints the error as a warning and continues with them. Otherwise the command fails, because the client has no list to verify a file with.

A message for `key_list_expired`, `key_list_expiry_too_far`, `freshness_expired` or `cache_expired` names the expiry time and the local time, because a wrong clock causes the same error.

### Cached entries

If the client can't fetch a registry file, Hex uses its cached entry, as long as its stored lists are usable and the freshness expiry of the entry is later than the client's current time. A response with a status other than `200` or `304` is a fetch that failed. After the freshness expiry the command fails with `cache_expired`: the repository no longer states that the entry is current, and a mirror that answers with errors would otherwise keep the client on the entry for longer than it can by replaying a response.

A cached entry without a freshness expiry is used after a failed fetch without that limit. Hex in offline mode sends no requests and uses its cached entries whatever their freshness expiry.

On a `304`, Hex keeps using the cached entry if the response passes `check_freshness`. Hex verified the signature of the entry when it fetched it and doesn't verify it again. A list that revokes the key that signed the entry drops it.

After one of the errors above, the client doesn't use a cached entry in the place of the rejected file.

A cached entry without a stored payload hash is fetched again without its ETag.

## Limits

### Revoked keys

The stored versions stop a client from accepting an older list in which a revoked key is still active. A client with stored state learns of a revocation within 24 hours if it can fetch the key lists. Someone who controls the connection or the mirror can fail those fetches, and the client then continues with its stored lists until the stored signing key list expires.

A client without stored state, such as a CI machine with an empty cache, fetches both lists on every run. Someone who controls the connection or the mirror can give it an older list until that list expires:

- A revoked signing key or freshness key stays usable against such a client until the last signing key list that has it active expires. If someone signed signing key lists of their own with an intermediate key, those stay usable until the intermediate key list that names the key expires.
- A revoked intermediate key stays usable against such a client until the last intermediate key list that has it active expires, or until the client is upgraded to a release with a higher `min_version`. After an intermediate key is compromised, the next release of each client raises that version.

### Compromised root key

Someone who holds as many root keys as a client's root threshold can sign an intermediate key list of their own for that client. Fewer root keys aren't enough. A root key that may be in other hands is marked `KEY_REVOKED` in a list that the root threshold of the other root keys signs. A repository with fewer other root keys than the root threshold can't sign that list, and its clients need new root keys.

### Algorithm families

A client requires a signature of a stronger family only at a tier where it has a usable key of that family, so the protection of the family starts at the lowest tier that has keys of it at every tier above. A repository with signing keys of a stronger family under ECDSA root keys is protected against a forged ECDSA signature of a registry file, and not against a forged ECDSA signature of a key list.

At a tier with keys of a stronger family, a client that implements the family doesn't check the ECDSA signatures. Someone who can forge a signature of that family can forge a message of that tier for such a client.

A client without stored state accepts an older signing key list that doesn't have the keys of the stronger family yet, until that list expires.

A client that doesn't implement a family verifies with the keys of the families that it implements.

### Freshness

- A mirror or proxy can replay a response until the `expires` of its freshness header.
- A client uses a cached entry when a fetch fails. Someone who controls the connection or the mirror can answer with errors and keep such a client on a cached entry until the freshness expiry of the entry, which is the same limit as for a replayed response. They can't give it a file that it hasn't verified before.
- Whoever holds a freshness key can make an old file pass as current until a list revokes the key. They can't change the content of a file, which the signing key covers.
- A client whose clock is ahead by more than the freshness period rejects every response. A client whose clock is behind by more than the validity of a new signing key list rejects that list.

### File size

The scheme sets no maximum size for a registry file. A client sets limits of its own.

A key list file is at most 65,536 bytes uncompressed. A client decodes the payload of a key list before it has verified the signatures, because the list names the root keys that it revokes.

A client counts the `signatures` entries of a message on the encoded bytes before it decodes them, so a message with more than 16 costs no more than reading it. An entry is a length-delimited field with the number of `signatures`. A message that the client can't read to its end when it counts has more than 16.

### Mirrors and proxies

A mirror or proxy must serve the key list files and pass the `x-hex-freshness` header through with the response that it belongs to. It must also fetch a file again before the header expires, which means that it honors `Cache-Control`. A standard HTTP cache does both. [RFC 9111 section 3.1](https://www.rfc-editor.org/rfc/rfc9111.html#section-3.1) requires a cache to store every response header field that it receives, including fields that it doesn't recognize.

A mirror that copies registry files into its own storage has no header to serve. Clients reject its files for a repository that has freshness keys.

## Replacing keys

A signing key is replaced with an intermediate key:

1. Create the new signing key. Sign and publish a signing key list that has both signing keys active.
2. Sign every registry file with both keys and publish the files. Wait until no cache serves a file that only the old key signed.
3. Sign with the new key only. Then sign and publish a signing key list that marks the old key `KEY_REVOKED`.

A key of a family that the tier has no key of yet is added in the other order, because a client that implements the family requires its signature from the moment the list has the key:

1. Create the key. Sign every registry file with it too and publish the files. Clients ignore the new signatures. Wait until no cache serves a file without one.
2. Sign and publish a signing key list that has the key active.

The same order applies at the other tiers. A freshness key of a new family signs an entry of every header before the signing key list has it. An intermediate key of a new family signs the signing key list before the intermediate key list has it. Root keys of a new family sign the intermediate key list before a client release has them.

The last usable key of a family is taken out in the order of a replaced key: the list marks it `KEY_REVOKED`, and the repository then stops signing with it.

A compromised key goes through the three steps of a replaced key. A list that revoked the old key before step 2 finished would make every client that had stored it reject the files not yet signed again or still cached.

An intermediate key is replaced the same way one tier up. The root keys sign an intermediate key list with both intermediate keys active, and the new intermediate key signs the signing key list. Then the root keys sign an intermediate key list that revokes the old intermediate key and sets `min_signing_keys_version` to the version of the published signing key list. Clients then drop every signing key list that only the old intermediate key signed. Neither step needs the registry files to be signed again.

A freshness key is replaced like a signing key, without signing the registry files again. An intermediate key signs a signing key list with both freshness keys active, the repository signs the header with the new key, and a later list revokes the old one.

No client needs a release for any of these. [Revoked keys](#revoked-keys) gives the limits for clients without stored state.

A root key is replaced with a client release:

1. Generate the new root keys. From then on, sign every intermediate key list with the root threshold of the old root keys and of the new ones, and list the new root keys as `KEY_ACTIVE`.
2. Release the clients with the new root keys.
3. Mark the old root keys `KEY_RETIRING` with a `retires_at` date. Clients released before the roll then print the warning.
4. At that date, stop signing with the old root keys. A client released before the roll then fails at once if it has no stored lists, and otherwise when its stored signing key list expires.

A root key can be added without a roll. It goes into a client release with the same root threshold, and the earlier root keys keep signing, which clients of both releases accept.

If fewer root keys are left than the root threshold, nothing can sign the next intermediate key list, and every client needs a release with new root keys before the last list expires.

## Hex.pm

The `hexpm` repository at `https://repo.hex.pm` and every organization repository of hex.pm are signed with root keys.

| Key | Number | Algorithm | Held in |
|---|---|---|---|
| Root keys | 3, with a root threshold of 2 | ECDSA P-384 | One YubiKey each, offline |
| Intermediate key | 1 | ECDSA P-384 | Cloud KMS HSM, in a Google Cloud project of its own |
| Signing key | 1 | ECDSA P-384 | Cloud KMS, in the project of hex.pm |
| Freshness key | 1 | ECDSA P-384 | The secret store of the CDN service that serves the repository |

The root public keys and their fingerprints are at https://hex.pm/docs/public-keys.

| Item | Period |
|---|---|
| Intermediate key list | Valid for 12 months, signed again every 6 months |
| Signing key list | Valid for 30 days, signed again every 7 days by a scheduled job |
| Freshness header | `expires` is 23 to 24 hours after the response |

The CDN signs the freshness header. hex.pm stores the SHA-256 of the payload with each registry file, and the CDN signs that hash without reading the file. A stale copy at the CDN or in its origin gets a current header.

Registry files also carry the `signature` field, an RSA signature by the key that clients were configured with before root keys. Clients that verify with root keys don't read it.
