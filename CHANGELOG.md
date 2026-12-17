# Changelog

All notable changes to `rust-agent` (**Rust Agent**) are documented in this file.

## 1.0.0

- Initial baseline release of **Rust Agent** (`rust-agent`).
- Configured **General Rust Systems & CLI Developer** persona (`PROMPT.md`) for memory-safe Rust binaries, Cargo libraries, async Tokio services, WebAssembly modules, and `cargo test` suites.
- Set execution profile to `write` mode (`coding` model tier, `auto` policy) with `code_patch` handoff contract and static skill `root-cause-debugger`.
- Enforced Layer-A file access policy restricting writes to `**/*.rs`, `Cargo.toml`, `Cargo.lock`, `src/**`, `tests/**`, and `benches/**` while blocking DevOps/IaC paths.
