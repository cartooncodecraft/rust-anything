---
name: rustify
description: >-
  Port or rewrite a program, file, or whole codebase from another language
  (Python, JavaScript/TypeScript, Go, C/C++, Java, C#, Ruby, ...) into
  idiomatic, compiling, behaviour-equivalent Rust. Use whenever the user asks
  to rewrite/port/translate/convert code "to Rust", "in Rust", "как раст",
  "перепиши на раст", or hands over source in another language and wants the
  Rust version. Produces a real Cargo project that builds and runs, not stubs
  or a line-by-line transliteration.
---

# rustify

Follow the full procedure in the repo-root **`AGENTS.md`**, using the
per-language maps in **`references/lang-map.md`**. That file is the single
source of truth for this skill; read it before porting.

In short: produce working, idiomatic Rust that reproduces the original's
observable behaviour (same inputs, outputs, CLI/API surface) — `Result`/
`Option` + `?`, borrowing, iterator chains, the right crates. Not a
transliteration, not stubs. Verify with `cargo build`, `cargo clippy -D
warnings`, and `cargo test`, diff against the original on real input, and
report anything that couldn't map 1:1.
