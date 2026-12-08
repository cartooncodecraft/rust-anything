# Conventions (Aider)

Load this file in Aider with `/read CONVENTIONS.md` or add `read: CONVENTIONS.md`
to `.aider.conf.yml`.

**When the user asks to rewrite, port, translate, or convert code to Rust**,
follow the full procedure in the repo-root `AGENTS.md` and the per-language maps
in `references/lang-map.md`: produce working, idiomatic Rust that reproduces the
original's observable behaviour (same inputs, outputs, CLI/API surface) — not a
line-by-line transliteration, not stubs — and verify with `cargo build`,
`cargo clippy -D warnings`, and `cargo test`.
