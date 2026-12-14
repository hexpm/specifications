# Package metadata

The metadata can be expressed in many media types: in the package tarball, it is as an "Erlang term file" that can be read with [`file:consult/1`][]. This specification describes the format used in the package tarball.

## Types

All types listed here are Erlang terms.

  + `string` - A UTF-8 encoded Erlang binary
  + `boolean` - A boolean (`true` or `false`)
  + `list(Inner)` - A list with an `Inner` type
  + `kvlist(Key => Value)` - A list with two element tuples where the first element is of type `Key` and the second `Value`

kvlists are normally generic in the sense that they can have any values for keys, but they can also allow only specific keys: `kvlist(...)` where the keys will be listed in relation to the type.

## Format

All keys are strings.

  + `name (string) (required)`

    Package name

  + `elixir (string) (optional)`

    [Version requirement][] on Elixir

  + `version (string) (required)`

    Release version, required to be in the [Semantic Version][] format

  + `app (string) (required)`

    OTP application name, usually the same name as the package but can differ

  + `description (string) (required)`

    Package description, recommended to be a single paragraph

  + `files (list(string)) (required)`

    Files in the package tarball contents

  + `licenses (list(string)) (required)`

    The package's licenses

  + `maintainers (list(string)) (optional)`

    This field is deprecated!

    The package's maintainers, can be a list of names and/or emails

  + `links (kvlist(string => string)) (optional)`

    Links related to the package where the key is the link name and the value is the URL

  + `requirements (kvlist(string => kvlist(...))) (required)`

    All dependencies of the package where the key is the dependent name.

    + `app (string) (required)`

      OTP application name, usually the same name as the package

    + `optional (boolean) (required)`

      If the package is required or not

    + `requirement (string) (required)`

      [Version requirement][] on the dependent

    + `repository (string) (optional)`

      Dependency repository

  + `build_tools (list(string)) (required)`

      Names of build tools that can build the package

  + `extra (kvlist(string => kvlist(...))) (optional)`

      Extra information about the package

  + `secret_scan (kvlist(...)) (optional)`

      Configuration for the repository's secret scanning of the package.

    + `ignore (list(string)) (optional)`

        File path globs whose findings are suppressed. `*` matches within a
        path segment, `**` spans separators, `?` matches one non-separator
        character. Intended for paths a package deliberately ships secret-like
        values in, such as test fixtures.

  + `source_url (string) (optional)`

      HTTPS URL of the source repository root. See [Source links](#source-links).

  + `source_ref (string) (optional)`

      Branch, tag or commit identifying the release in the repository.

  + `source_directory (string) (optional)`

      Project directory relative to the repository root.

  + `source_url_pattern (string) (optional)`

      URL for a file in the source repository at the release revision.
      See [Source links](#source-links).

  + `source_paths (list(list(string))) (optional)`

      Directory and file mappings for relative links and images in package
      documents. See [Source links](#source-links).

  + `build_env (kvlist(string => string)) (optional)`

      Names and versions of the tools that created the package tarball, for
      example `hex`, `rebar3_hex` or `gleam`. Clients don't use this field when
      fetching or building the package. See [Reproducible tarballs](package_tarball.md#reproducible-tarballs).

### Source links

Hex.pm uses these optional fields for relative links and images on public
[package pages](https://hex.pm/docs/package-pages). Links to package tabs,
published documentation and packaged files take precedence. Images in the
package also take precedence.

#### Repository and revision

`source_url` identifies the repository independently of the free-form `links`
map. Hex.pm displays it as the Source link. Use the repository root without
a trailing slash, revision or directory. The URL must use HTTPS and include a
host and path. The limit is 2,048 bytes. Omit credentials, query and fragment.
Apply the [path decoding rules](#source-paths) below. After the initial `/`,
the decoded path must have no empty, `.` or `..` segments.

Use `source_ref` for a branch, tag or commit. A publisher can infer the
commit from a matching checkout. If the revision is unknown, omit the field.
Hex.pm uses `HEAD` for GitHub and GitLab when no revision is supplied.
Bitbucket file links require a revision.

For a project in a subdirectory, set `source_directory` to its path within
the repository. Omit it for a project at the repository root. Both
`source_ref` and `source_directory` are decoded UTF-8 strings of at most
4,096 bytes each. Separate components with `/`. Omit empty, `.` and `..`
components, backslashes and ASCII control characters.

Hex.pm infers file URLs for the following repositories. `REF` and `DIR`
denote the revision and optional project directory. Percent-encode each
component while preserving `/` separators. Keep the two fields separate so
that a link such as `../LICENSE` can leave the project directory without
removing part of a branch name like `release/1`.

  * `https://github.com/OWNER/REPO/blob/REF/DIR/%{path}`
  * `https://gitlab.com/GROUP/REPO/-/blob/REF/DIR/%{path}`
  * `https://bitbucket.org/OWNER/REPO/src/REF/DIR/%{path}`

Owner, group and repository names use ASCII letters, digits, underscores,
hyphens and periods. GitLab groups can include subgroups. Omit `DIR/`
for projects at the repository root. Hex.pm skips repository file links
when the inferred pattern exceeds 2,048 bytes after percent-encoding,
including the literal `%{path}` placeholder.

#### Source URL pattern

`source_url_pattern` overrides the inferred file URL. Use it for a custom
host or layout. A client can omit it when the repository fields suffice.

`source_url_pattern` is an absolute HTTPS URL of at most 2,048 bytes with
a host and exactly one literal `%{path}` in the URL path. In the repository
URLs above, the placeholder must follow the revision.
Omit user information, the query string and the fragment. To validate the
pattern, replace `%{path}` with `file` and apply the [path decoding rules](#source-paths)
below. The decoded URL path must have no empty, `.` or `..` segments after
the initial `/`. In particular, a ref containing `/` can't be made into one
segment by encoding the slash as `%2F`.

To link to a file, substitute the package-relative file path, percent-encoding
each UTF-8 segment and keeping the `/` separators. For a project in a
subdirectory, include that directory before `%{path}` in the pattern.

#### Source paths

A nonempty `source_paths` list requires a supported repository and a known
boundary between the revision and directory. The separate fields above
provide this boundary, including when a branch contains slashes. If an
explicit pattern differs from the inferred one or stands alone, Hex.pm
accepts mappings for the listed routes with a single-segment revision
followed by `%{path}`. If a directory intervenes, the revision must be
a full commit ID (40 lowercase hex digits). Omit mappings when the
boundary is unknown.

Each entry is a list of four UTF-8 binaries in this order.

  1. The exact filename of the document selected for a package page from
     `files`, such as `README.md` or `CHANGELOG.md`.
  2. The normalized target in that document, without its query or fragment.
  3. The normalized destination relative to the repository root, including
     the project subdirectory when the destination is inside it.
  4. `file` or `directory`.

Hex.pm selects one file per tab from the package root. It matches
`README`, `CHANGELOG`, `LICENSE`, `SECURITY`, `THREAT_MODEL`, `SUPPORT` and
`ACKNOWLEDGMENTS` without regard to case. The Threat Model tab also accepts
`THREAT-MODEL` and `THREATMODEL`. The Acknowledgments tab also accepts
`ACKNOWLEDGEMENTS`.

Hex.pm prefers `.md`, then `.markdown`, then `.txt`, then no extension,
ignoring case. For ties it takes the first full filename in UTF-8 byte
order. Hex.pm rejects the release if an entry names a document it didn't
select. For example, when both `README.md` and `README.markdown` are in
`files`, use `README.md` in `source_paths`.

Match the document and target case-sensitively. For a match, use the
destination from the repository root at the selected revision. Don't prepend
the project subdirectory again.

Include an entry for each referenced directory so Hex.pm can link to its
listing. Include a file only when resolving the target relative to the
project directory would give the wrong path. Omit uncertain mappings. A missing
entry doesn't mean the file is absent.

Hex.pm ignores relative links whose encoded path exceeds 2,048 bytes.
Reject malformed escapes and encoded separators (`%2F` and `%5C`, ignoring
case) before percent-decoding once. Reject invalid UTF-8, backslashes and
ASCII control characters.

Store the target and destination as decoded, nonempty paths of at most
4,096 bytes each. Remove empty segments and `.`, then resolve `..` against
preceding segments. Only the target may retain leading `..` segments.
The destination must stay inside the repository.

Hex.pm accepts at most 256 entries and 16,384 bytes for the compact UTF-8
JSON encoding of the list, before removing duplicates. Entries for the
same document and target must agree on destination and type.

For example, the [GenStage README](https://github.com/elixir-lang/gen_stage/blob/v1.3.2/README.md)
links to the [examples directory](https://github.com/elixir-lang/gen_stage/tree/v1.3.2/examples).
A client can record this directory in `metadata.config`.

```erlang
{<<"source_url">>, <<"https://github.com/elixir-lang/gen_stage">>}.
{<<"source_ref">>, <<"v1.3.2">>}.
{<<"source_paths">>, [[<<"README.md">>, <<"examples">>, <<"examples">>, <<"directory">>]]}.
```

The [gRPC README](https://github.com/elixir-grpc/grpc/blob/v1.1.0/grpc/README.md)
already includes the project directory in its link to the
[resolver](https://github.com/elixir-grpc/grpc/blob/v1.1.0/grpc/lib/grpc/client/resolver.ex).
The mapping avoids adding `grpc/` twice.

```erlang
{<<"source_url">>, <<"https://github.com/elixir-grpc/grpc">>}.
{<<"source_ref">>, <<"v1.1.0">>}.
{<<"source_directory">>, <<"grpc">>}.
{<<"source_paths">>, [[<<"README.md">>, <<"grpc/lib/grpc/client/resolver.ex">>,
                       <<"grpc/lib/grpc/client/resolver.ex">>, <<"file">>]]}.
```

### Optional dependencies

An optional dependency will only be used if a package higher up the dependency chain also depends on it (only if that the dependency is not defined as optional as well).

#### Example

The ecto package has an optional dependency on postgrex. If a project X depends on ecto and postgrex, both dependencies will be used and ecto's version requirement on postgrex has to be satisfied. But if project X only depends on ecto without listing postgrex as a dependency, the package can be ignored.

[`file:consult/1`]: http://www.erlang.org/doc/man/file.html#consult-1
[Semantic Version]: http://semver.org/
[Version requirement]: http://elixir-lang.org/docs/stable/elixir/Version.html
