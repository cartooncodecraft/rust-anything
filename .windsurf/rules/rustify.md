---
trigger: model_decision
description: Rewrite / port a program from another language into idiomatic, compiling, behaviour-equivalent Rust
---

When the user asks to rewrite, port, translate, or convert code **to Rust**,
follow the full procedure in the repo-root `AGENTS.md` and the per-language
maps in `references/lang-map.md`.

Produce working, idiomatic Rust that reproduces the original's observable
behaviour (same inputs, outputs, CLI/API surface) — not a line-by-line
transliteration, not stubs. Verify with `cargo build`, `cargo clippy -D
warnings`, `cargo test`.
