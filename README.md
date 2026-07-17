# net-gateway

`net-gateway` is a modular, asynchronous Linux desktop gateway. It accepts
local proxy traffic and forwards it to a remote companion over a persistent,
encrypted transport.

## Current status

The repository is at implementation milestone 1: repository structure. No
build system, configuration loader, runtime modules, scripts, or tests have
been implemented yet. Those artifacts are intentionally deferred to their
respective milestones.

## Architecture

[`architecture.txt`](architecture.txt) is the canonical architecture source
for this repository. [`docs/architecture.md`](docs/architecture.md) provides
the documentation entry point without duplicating the source of truth.

## Layout

- `config/` — configuration files, introduced with configuration support.
- `docs/` — architecture, protocol, and deployment documentation.
- `proto/` — protocol-specific documentation.
- `scripts/` — development and benchmark scripts.
- `src/bin/` — application entry point and source tree.
- `tests/` — unit, integration, and fuzz test areas.
- `benches/` — benchmark sources.

## Explicit implementation assumptions

- Rust is the implementation language. The architecture recommends Rust and
  specifies a Cargo-oriented repository layout.
- The current workspace is the logical `/net-gateway` repository root named
  in the architecture; no nested project directory is created.
- The user-specified implementation order controls when end-state files are
  introduced. In particular, `Cargo.toml`, `config/default.toml`, Rust module
  files, and executable scripts are deferred until their assigned milestones.
- `.gitkeep` files preserve otherwise-empty architecture directories and will
  be removed as those directories receive their specified contents.
