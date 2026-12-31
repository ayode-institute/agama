<!--
© 2024–2026 ĀYŌDÈ: Organization for the Advancement of Youth through Opportunities in Digital Education.
SPDX-License-Identifier: MIT

Licensed under the MIT License. See LICENSE in the repository root.
https://ayode.institute
-->

# topi

Generic tools an agent host uses — one command (`jcshash`) and three libraries —
nothing about any particular client's process, roles, repositories or schemas.

`topi` is not an MCP server: it exposes no MCP transport, protocol
implementation, tool registry, tool definitions, or executable tool surface.
`mcpargs` only helps a caller's own MCP handler decode and validate tool-call
arguments; `activityregistry` only defines a generic record-envelope contract.

![A male topi in Queen Elizabeth National Park, Uganda](https://upload.wikimedia.org/wikipedia/commons/thumb/2/28/Topi_%28Damaliscus_lunatus_jimela%29_male.jpg/960px-Topi_%28Damaliscus_lunatus_jimela%29_male.jpg)

*A male topi (Damaliscus lunatus jimela) in Queen Elizabeth National Park, Uganda; the topi is an East African savanna antelope of the Serengeti–Mara plains and Uganda's grasslands. Photograph: Charles J. Sharp, CC BY-SA 4.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Topi_%28Damaliscus_lunatus_jimela%29_male.jpg).*

`topi` exists so that tools used by more than one agent host live in one place,
with one version and one test suite, instead of being copied into (or hidden
inside) the host that happened to need them first.

| Tool | Package / binary | What it provides |
| --- | --- | --- |
| `mcpargs` | `mcpargs` (package `mcpargs`; library, no binary) | Strict decoding of MCP tool-call arguments: unknown fields refused with the sorted accepted field names; opt-in refusal of arguments sent to zero-argument tools |
| `jcshash` | `cmd/jcshash` | RFC 8785 canonical JSON and its SHA-256, for one JSON or YAML file |
| `githubrate` | `githubrate` (package `githubrate`) | GitHub rate-limit accounting and back-off decisions, GraphQL budget observation, rate-limit header parsing, and classification of `gh` CLI argv into request kinds |
| `activityregistry` | `activityregistry` | One generic activity-record envelope (identity, kind, producer, subject, lifecycle, references, opaque payload, digest) and its content-integrity verification. It carries no domain vocabulary and no store. |

`mcpargs.Decode` rejects unknown fields and lists the accepted JSON-tagged field
names (including promoted fields from embedded structs). It errors on absent or
empty arguments, treats JSON `null` as a successful no-op, and does not itself
enforce zero-argument descriptors or reject trailing JSON tokens.
`DeclaresNoArguments(inputSchema)` is a boolean predicate: it is true when
`properties` is absent or is an empty object. `RejectArgumentsForZeroArgumentTool`
is the separate opt-in refusal helper: it is a no-op for argument-taking schemas
and, for a zero-argument schema, accepts absent/empty/whitespace, `null`, and
`{}` while refusing non-empty objects (naming the sorted offending keys) and
non-object non-null payloads. Callers install it at their dispatch seam.

## Contents

- [Install](#install)
- [Commands](#commands)
- [The record envelope](#the-record-envelope)
- [Libraries](#libraries)
- [Build and validate](#build-and-validate)
- [The genericity rule](#the-genericity-rule)
- [Configuration files](#configuration-files)
- [Status](#status)
- [Documentation](#documentation)
- [License](#license)
- [About ĀYŌDÈ](#about-āyōdè)

## Install

Go 1.27.4 or newer, on any platform Go supports. The tools and tests need no
network access or credentials at runtime; a first build or install downloads the
two module dependencies (`jcs` and `yaml.v3`) from a Go module proxy unless they
are already cached. The Go code is platform-neutral; the `Makefile` validation
commands assume a POSIX shell and standard Unix utilities. CI runs the tests on
Linux.

```sh
go install github.com/ayode-institute/topi/cmd/jcshash@latest
```

The libraries are imported rather than installed:

```sh
go get github.com/ayode-institute/topi/activityregistry \
       github.com/ayode-institute/topi/githubrate \
       github.com/ayode-institute/topi/mcpargs
```

## Commands

### jcshash

```sh
jcshash -file event.json            # -format auto selects YAML only for .yaml/.yml
jcshash -file event.yaml            # a JSON-compatible YAML document canonicalizes to the same bytes
jcshash -file event.json -format json
```

`-file` is required. `-format` is `auto` (the default), `json`, or `yaml`;
`auto` selects YAML only for the exact case-sensitive suffixes `.yaml` and
`.yml`, and for every other extension tries JSON first, then YAML. If both
attempts fail in `auto` mode, the reported error is the JSON error. `-h` and
`-help` print the standard `flag` usage; extra positional arguments are ignored.
YAML input must be JSON-compatible (object keys must be strings, not arbitrary
YAML keys).

One JSON object is written on standard output:

```json
{"canonical":"{\"a\":\"x\",\"b\":1}","sha256":"…","sizeBytes":15}
```

`canonical` is the RFC 8785 canonical form, `sha256` is lowercase hex SHA-256 of
the canonical bytes, and `sizeBytes` is the byte length of the canonical output
(not the input file). A missing `-file`, unreadable file, unsupported format, or
input that will not canonicalize prints an error on standard error and exits
with status `2`.

## The record envelope

The public contract is the envelope, not the payload:

```json
{ "version": 2, "id": "…", "kind": "client.declared.kind",
  "producer": "opaque identity", "subject": {"ref": "opaque"},
  "lifecycle": {"state": "…", "startedAt": "…", "finishedAt": "…"},
  "references": [{"name": "…", "ref": "…"}],
  "payload": {"client": "opaque"},
  "digest": "…" }
```

`references`, `startedAt`, `finishedAt`, and `digest` are optional and omitted
when empty or unset; `digest` is filled when the envelope is sealed. The JSON
fields are `version`, `id`, `kind`, `producer`, `subject` (`ref`), `lifecycle`
(`state`, optional `startedAt` and `finishedAt`), optional `references`
(`name`, `ref`), `payload`, and optional `digest`.

`kind` names the payload schema a client registered; this project enforces the
envelope's invariants and its content digest, and nothing about what the payload
means. A client may therefore change what it records without a release here.

The invariants are detailed in
[activityregistry/README.md](activityregistry/README.md). In short: `version`
must be `2`; `id` must match `^[A-Za-z0-9][A-Za-z0-9_-]{0,127}$`; `kind` must be
present and at most 128 bytes; `producer`, `subject.ref`, and
`lifecycle.state` must be non-empty; `payload` must be a non-empty JSON object;
each reference must have a non-empty `name` and `ref` with unique names; and
`digest` must be 64 lowercase hex characters over the canonical bytes. The
digest is SHA-256 over the domain prefix `topi-activity-envelope/v1\n` followed
by the canonical envelope bytes with `digest` cleared. Canonical form sorts
object keys, preserves integers via `json.Number`, and disables HTML escaping.

`Seal` validates the envelope, sets the digest and returns the sealed envelope
and the exact canonical bytes it covers; sealing twice is idempotent. `Verify`
recomputes and compares the digest. `DecodeEnvelope` strictly decodes one
envelope (unknown fields and trailing content are refused) and verifies its
digest. All validation refusals wrap the `ErrEnvelope` sentinel.

The envelope is all that remains here. The `Record` type that used to sit beside
it — a union of one client's kinds, with a producer list — is gone, and so are the
bounded store, the replay/join index, the snapshot/query surface and the
conformance corpus that served it. Those schemas now live with the clients that
give their kinds meaning. A public package whose meaning is supplied by a single
consumer is that consumer's private schema published by mistake.

## Libraries

- **`activityregistry`** exports `Envelope`, `EnvelopeSubject`,
  `EnvelopeLifecycle`, `EnvelopeRef`, `EnvelopeVersion` (`2`), `ErrEnvelope`,
  `Seal`, `DecodeEnvelope`, and the method `Envelope.Verify() error`.
- **`mcpargs`** exports `Decode`, `DeclaresNoArguments`, and
  `RejectArgumentsForZeroArgumentTool`; see the decoding semantics above.
- **`githubrate`** supplies rate-limit accounting and back-off decisions for a
  caller that owns the HTTP client or CLI. It never executes `gh` and never makes
  an HTTP request itself: callers inject a `StatusSource` or observe response
  headers with `Controller.ObserveHeaders`. It exports resource constants
  (`ResourceCore`, `ResourceGraphQL`, `ResourceSearch`), `DefaultSettings`
  (primary reserve 100, read minimum interval 250ms, mutative minimum interval
  1s, secondary retry delay 1m, reset padding 2s, status refresh interval 50,
  status stale after 30s), `Controller` methods (`New`, `BeforeRequest`,
  `AfterRequest`, `WaitForRetryAfterRateLimit`, `PreparePhase`, `ObserveHeaders`,
  `Decisions`, `GraphQLUsage`), `ParseRateLimitHeaders`,
  `ClassifyGitHubCLIRequest`, and `WithGraphQLObservationOnly`. A missing
  default GraphQL status fails with `ErrRateBudgetRefusal` unless
  observation-only mode is enabled; `ParseRateLimitHeaders` returns nil pointers
  for missing or unparseable headers, and `Decisions` keeps a bounded 256-entry
  ring. `ClassifyGitHubCLIRequest` classifies a `gh` CLI argv into a
  `RequestKind`; callers with their own `*http.Request` classify from method and
  path themselves. The package itself imports only the standard library.

## Build and validate

| Target | Runs |
|---|---|
| `make check` (default via `make` / `make all`) | gofmt check, `go vet ./...`, `go test -count=1 ./...` |
| `make build` | `go build -trimpath ./...` (compiles every package; writes no executable — use `go install` for `jcshash`) |
| `make fmt` | `gofmt -l -w cmd mcpargs githubrate activityregistry` (rewrites files) |
| `make vet` | `go vet ./...` |
| `make test` | `go test -count=1 ./...` |

Each library package carries its own tests; `cmd/jcshash` has no test file.
`mcpargs` and `githubrate` carry runnable examples. Tests use no network and no
credentials at runtime.

## The genericity rule

Nothing in a package's exported identifiers or user-facing messages may name a
client. No role keys, no repository slugs, no stack, schema, issue or project
identifiers, no client vocabulary in exported names or messages. A tool that
needs a client fact takes it as a parameter or a configuration file; a tool
whose interface would differ per client belongs to that client, not here.
Provenance notes in documentation comments are not part of the API contract and
should not become interface requirements.

This is why the record vocabulary left. An envelope that says "identity, kind,
producer, subject, lifecycle, references, opaque payload, digest" names nobody; a
union record type that lists `review`, `segment`, `checkpoint`, `findings` and
`posting` names one client twice — once in the kinds and once in the producer
column. The envelope stayed because it is the reusable part, and the domain
schemas went to the clients that produce them.

## Configuration files

Topi itself has no user-level configuration file: no command or library reads a
user config file or environment variable; a tool that needs a client fact takes
it as a parameter or a data file. Repository-level configuration files in this
checkout are `.puku.json` (curated paths for puku) and the workflow declarations
under `.agents/` (`.agents/agents.json`, `.agents/machine.json`, and
`.agents/board/*.json`). If a Topi tool ever adds user-level configuration, it
belongs under `$XDG_CONFIG_HOME/topi/` (default `~/.config/topi/`), with
`config.json` as the primary file; this is a future convention, not implemented
today.

## Status

`v0.x`, pre-release. The packages are in use and the record envelope is versioned
(`version: 2`), but no compatibility promise is published yet: a breaking change
may land in a minor release, and its commit message says so. The envelope's
surface is the four envelope types (`Envelope`, `EnvelopeSubject`,
`EnvelopeLifecycle`, `EnvelopeRef`), `EnvelopeVersion`, the `ErrEnvelope`
refusal sentinel, `Seal`, `DecodeEnvelope`, and the method `Envelope.Verify()`;
that is the whole contract this repository offers for records.

## Documentation

Full API documentation is published on pkg.go.dev:

- [activityregistry](https://pkg.go.dev/github.com/ayode-institute/topi/activityregistry)
- [githubrate](https://pkg.go.dev/github.com/ayode-institute/topi/githubrate)
- [mcpargs](https://pkg.go.dev/github.com/ayode-institute/topi/mcpargs)

Each library package documents every exported package, type, function, and
method; `mcpargs` and `githubrate` carry runnable examples, and
`activityregistry`'s seal/decode round trip is covered by tests. The detailed
envelope contract is also in
[activityregistry/README.md](activityregistry/README.md).

Repository workflow and development setup are documented in
[AGENTS.md](AGENTS.md), [.agents/workflow.md](.agents/workflow.md) and
[.agents/repository.md](.agents/repository.md).

## License

MIT; see [LICENSE](LICENSE). Third-party notices are preserved in
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt). See
[CONTRIBUTING.md](CONTRIBUTING.md) for contributions and
[SECURITY.md](SECURITY.md) for private security reporting.

## About ĀYŌDÈ

ĀYŌDÈ is a public benefit corporation dedicated to advancing youth through
opportunities in digital education. As part of that public mission, we develop our
internal tooling in the open and release it under the [MIT License](LICENSE), so
that what we build for our own programs can be inspected, reused and improved by
anyone.

This project is one of the components we have chosen to release; our educational
platform and client applications are proprietary. Learn more at
[ayode.institute](https://ayode.institute).
