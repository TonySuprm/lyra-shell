# Lyra — Cross-Device Aetheria Extension

**Lyra** (`lyra-extension` v1.0.0) is a portable WebAssembly (`.lyra`) streaming source extension for **Aetheria** on **Windows** and **Android**.

## Installation

1. Download `Lyra.lyra` from the [Releases](../../releases) page.
2. Open **Aetheria** (Windows or Android) and go to **Settings → Extensions & Addons**.
3. Click **Import .lyra** (or paste the release download URL into **Install URL**) and select `Lyra.lyra`.

## Repository Structure

- `Cargo.toml` / `Cargo.lock` — Rust crate configuration (`cdylib` + `rlib`, `wasm32-unknown-unknown` target)
- `src/` — Extension source modules (`lib.rs`, `host.rs`, `stream_meta.rs`, `source_kmmovies.rs`, `source_multishows.rs`, `sources_extra.rs`)
- `examples/` — Helper utilities (`emit_manifest.rs`)
- `icon.png` — Extension icon

## Building from Source

```bash
rustup target add wasm32-unknown-unknown
cargo build --release --target wasm32-unknown-unknown
```

## License

Copyright © 2026 TonySupreme
