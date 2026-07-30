<h1 align="center">EvoZeus Infra</h1>

<p align="center"><strong>The opt-in local runtime for scanning, Factors, evidence ledgers, and reports.</strong></p>

<p align="center">
  <a href="https://github.com/MetaInFLow/EvoZeus-infra/actions/workflows/ci.yml"><img src="https://github.com/MetaInFLow/EvoZeus-infra/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/MetaInFLow/EvoZeus-infra/releases/latest"><img src="https://img.shields.io/github/v/release/MetaInFLow/EvoZeus-infra" alt="Release"></a>
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white" alt="Python 3.11+">
</p>

<p align="center">
  Part of <a href="https://github.com/MetaInFLow/EvoZeus"><strong>EvoZeus</strong></a> ·
  <a href="#quick-start">Quick Start</a> · <a href="docs/README.md">Documentation</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

EvoZeus Infra executes approved local analysis. It discovers supported session sources, normalizes them into a shared envelope, runs selected Factors, stores evidence references in a local ledger, and renders Markdown, JSON, or HTML reports. Normal users reach it through the EvoZeus product CLI; direct commands are available for runtime development and controlled local operation.

```mermaid
flowchart LR
    S["Local session source"] --> A["Scanner adapter"]
    A --> E["Session envelope"]
    E --> F["Selected Factor tools"]
    F --> L["Local evidence ledger"]
    L --> R["Markdown / JSON / HTML reports"]
```

## Table of contents

- [Quick start](#quick-start)
- [Runtime capabilities](#runtime-capabilities)
- [Command surface](#command-surface)
- [Component integrations](#component-integrations)
- [State and safety](#state-and-safety)
- [Repository layout](#repository-layout)
- [Development](#development)
- [License](#license)

## Quick start

Create an isolated environment and install the runtime:

```console
$ python3 -m venv .venv
$ . .venv/bin/activate
$ python3 -m pip install -e ".[dev]"
```

Verify the local runtime:

```console
$ evozeus-runtime status
evozeus-runtime 0.2.0: scanner-runner-runtime
```

Inspect available commands before granting access to local session sources:

```console
$ evozeus-runtime --help
$ evozeus-runtime scan --help
$ evozeus-runtime session-insights --help
```

## Runtime capabilities

| Area | Responsibility |
| --- | --- |
| Scanner registry | Discovers provider-specific sources and normalizes session events |
| Permission gate | Checks approved paths and capabilities before local reads or writes |
| Factor runner | Executes explicitly selected Factor implementations |
| Evidence ledger | Stores session/message identifiers, results, and evidence references |
| Reports | Renders Markdown, JSON, HTML, project insights, and usage profiles |
| Release verifier | Checks component metadata, checksum, attestation, and compatibility |
| CoEvolve runtime | Installs and verifies sidecar contracts and local target attachments |

The built-in P0 scanner supports Codex. Additional providers enter through adapters under `src/evozeus_runtime/scanners/providers/`.

## Command surface

```console
$ evozeus-runtime status
$ evozeus-runtime scan --provider codex --workspace /path/to/workspace
$ evozeus-runtime run --session-id SESSION --factor FACTOR --pack-root PACK
$ evozeus-runtime report --session-id SESSION --format markdown --format json
$ evozeus-runtime session-insights --official-repo-root /path/to/session-signal
$ evozeus-runtime usage-profile-report --format json --format html
$ evozeus-runtime migrate-ledger --workspace /path/to/workspace
$ evozeus-runtime graph-browser --workspace /path/to/workspace
```

Collaborative Evolution uses a separate command group from the same package:

```console
$ evozeus-coevolve contracts verify --pack /path/to/coevolve/contracts/v1
$ evozeus-coevolve skill plan --target /path/to/skill --repo OWNER/REPO
$ evozeus-coevolve skill list
```

## Component integrations

| Component | Infra relationship |
| --- | --- |
| [EvoZeus](https://github.com/MetaInFLow/EvoZeus) | Owns the user CLI, approval flow, version channels, and pinned product manifest |
| [EvoZeus-CoEvolve](https://github.com/MetaInFLow/EvoZeus-CoEvolve) | Supplies versioned attachment contracts and target Harness policy |
| [EvoZeus-session-signal-skill](https://github.com/MetaInFLow/EvoZeus-session-signal-skill) | Supplies the Session Signal method, Factor implementations, and report assets |

Generate a local AI usage profile from source checkouts:

```console
$ python3 -m pip install -e ../EvoZeus-session-signal-skill[nlp]
$ evozeus-runtime session-insights \
    --workspace "$HOME" \
    --official-repo-root ../EvoZeus-session-signal-skill
```

## State and safety

- Local-first: raw session content stays on the user's machine.
- Upload, network, and external-command capabilities are disabled until explicitly enabled.
- Scanning records identifiers and source metadata; Factors load content only when analysis runs.
- Stable and UAT state roots are supplied by EvoZeus and remain isolated.
- Official component assets require pinned metadata and verification before execution.

Without an explicit state root, runtime state is written under `.evozeus/runtime/` in the selected workspace. See [SKILL.md](SKILL.md) before operating on real session sources.

## Repository layout

```text
src/evozeus_runtime/scanners/   # Provider adapters and registry
src/evozeus_runtime/factors/    # Factor contracts and pack loading
src/evozeus_runtime/runner/     # Serial Factor pipeline
src/evozeus_runtime/ledger/     # Evidence repositories and migrations
src/evozeus_runtime/reports/    # Markdown, JSON, and HTML renderers
src/evozeus_runtime/policy/     # Permission gate
src/evozeus_runtime/registry/   # Release metadata verification
src/evozeus_runtime/coevolve/   # Sidecar contracts and attachments
tests/                          # Runtime and integration tests
```

## Development

```console
$ python3 -m pip install -e ".[dev]"
$ PYTHONPATH=src python3 -m pytest -q
$ git diff --check
```

Changes that add scanning, upload, networking, or external commands must include an explicit permission design and regression tests. See [AGENTS.md](AGENTS.md).

## License

This repository does not currently declare a standalone software license. Contact the maintainers before external redistribution or reuse.
