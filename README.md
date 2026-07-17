# net-gateway

`net-gateway` is a modular, asynchronous Linux desktop gateway. It accepts
local proxy traffic and forwards it to a remote companion over a persistent,
encrypted transport.

## Current status

The repository is at implementation milestone 2: build system. Cargo defines
one compilable `net-gateway` executable target, but it deliberately has no
runtime behavior, configuration loader, dependencies, scripts, or tests yet.
Those artifacts are deferred to their respective milestones.

## Build

Use a stable Rust toolchain with Cargo to build or validate the executable:

```sh
cargo build
cargo test
```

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
  introduced. `Cargo.toml` and the binary entry point belong to the build
  system; `config/default.toml`, runtime module files, and executable scripts
  remain deferred until their assigned milestones.
- The build uses Rust edition 2021. The architecture specifies Rust and Cargo
  but does not prescribe an edition, so this broadly supported edition is the
  explicit compatibility baseline.
- The `net-gateway` executable is explicitly mapped to the architecture's
  `src/bin/net_gateway.rs` filename, rather than relying on Cargo's inferred
  underscore-based binary name.
- `.gitkeep` files preserve otherwise-empty architecture directories and will
  be removed as those directories receive their specified contents.
