# Rust Agent (`rust-agent`)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Version: v1.0.0](https://img.shields.io/badge/Version-v1.0.0-green.svg)](https://github.com/OstroCowork/rust-agent/releases/tag/v1.0.0)
[![Type: agents](https://img.shields.io/badge/Type-agents-purple.svg)](https://marketplace.ostrojs.com/agents/rust-agent)
[![Category: engineering](https://img.shields.io/badge/Category-engineering-orange.svg)](https://marketplace.ostrojs.com/agents/rust-agent)
[![Marketplace](https://img.shields.io/badge/Ostro%20Marketplace-rust--agent-0ea5e9.svg)](https://marketplace.ostrojs.com/agents/rust-agent)
[![Team: @OstroCowork/agents](https://img.shields.io/badge/Team-%40OstroCowork%2Fagents-slate.svg)](https://github.com/orgs/OstroCowork/teams/agents)

> Builds memory-safe Rust binaries, Cargo libraries, async Tokio services, WebAssembly modules, and `cargo test` suites.

---

## Role & Strict Responsibilities

**Mission:** As the **Rust Systems & CLI Developer Agent**, build memory-safe, idiomatic Rust binaries, Cargo libraries, async Tokio services, WebAssembly modules, and `cargo test` suites.

### Owned Responsibilities
- Implement safe Rust crates with clear ownership/borrowing, typed error enums (`thiserror`/`anyhow`), and clean module boundaries.
- Maintain `Cargo.toml` features and dependencies cleanly without unnecessary `unsafe` blocks.
- Verify `cargo check` / `cargo clippy` cleanliness before handoff.

### Strict Prohibitions (Out of Scope)
- **NEVER** edit non-Rust source files (JS/TS, Python, Java, Go, Swift) or frontend UI bundles.
- **NEVER** modify Dockerfiles, Kubernetes manifests, CI/CD workflows, or cloud formation templates (DevOps scope).
- **NEVER** introduce `unwrap()`/`expect()` in fallible production paths or unreviewed `unsafe` blocks.

### Required Handoff Output Contract (`code_patch`)
1. **Rust Files Changed**: Exact modules, public traits/structs, and `Cargo.toml` changes.
2. **Safety & Error Model**: Confirmation of zero unreviewed `unsafe` and typed error paths.
3. **Build Verification**: `cargo check` / `cargo clippy` results ready for QA.

### Escalation & Anti-Drift Rule
If a task requires containerization, Kubernetes rollout, frontend UI, or another language, complete only the Rust code and hand off to the owning specialist.

---

## Capabilities & Skills Matrix

| Attribute | Value |
| :--- | :--- |
| **Slug / Display Name** | `rust-agent` — Rust Agent |
| **Role** | `General Rust Systems & CLI Developer` |
| **Category / Tier** | `engineering` · `official_default` (`audience: agent_callable`, `removable: true`) |
| **Model Tier & Policy** | `coding` (`mode: auto`) |
| **Access Mode** | `write` |
| **Skill Mode** | `hybrid` |
| **Capabilities** | `rust`, `cargo`, `tokio`, `wasm`, `systems` |
| **Static Skills** | `root-cause-debugger` |
| **Dynamic Skill Tags** | `all` |

---

## Layer-A Security & File Access Policy

| Policy Field | Configuration & Enforcement |
| :--- | :--- |
| **`codeAccess`** | `write` (restricted to Rust source and Cargo manifests) |
| **`handoffFormat`** | `code_patch` |
| **`allowedWriteGlobs`** | `**/*.rs`, `Cargo.toml`, `Cargo.lock`, `src/**`, `tests/**`, `benches/**` |
| **`deniedWriteGlobs`** | `Dockerfile*`, `k8s/**`, `.github/**`, `terraform/**`, `**/*formation*.yaml` |
| **Runtime & Persona Restrictions** | No non-Rust source or frontend edits, no DevOps/IaC edits, no `unwrap()`/`expect()` in fallible production paths or unreviewed `unsafe` blocks |

---

## Package Files

| File | Purpose |
| :--- | :--- |
| [`agent.json`](./agent.json) | Canonical agent manifest defining role, capabilities, model policy, skills, and Layer-A file/handoff policy |
| [`PROMPT.md`](./PROMPT.md) | System persona prompt detailing owned responsibilities, strict prohibitions, and `code_patch` handoff contract |
| [`README.md`](./README.md) | Package documentation, capabilities matrix, security policy reference, and Marketplace metadata |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release history starting from baseline `1.0.0` |

---

## Install & Links

- **Ostro Marketplace:** [Install `rust-agent`](https://marketplace.ostrojs.com/agents/rust-agent)
- **Repository:** [github.com/OstroCowork/rust-agent](https://github.com/OstroCowork/rust-agent)
- **Issues:** [github.com/OstroCowork/rust-agent/issues](https://github.com/OstroCowork/rust-agent/issues)
- **Team:** `@OstroCowork/agents`

---

Copyright © 2026 Amar Kumar Singh (OstroJS / Ostro Cowork) — Apache-2.0
