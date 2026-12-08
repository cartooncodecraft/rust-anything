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

Rewrite selected programs into Rust. The output is **working, idiomatic Rust
that reproduces the original's observable behaviour** — same inputs, same
outputs, same CLI/API surface — not a mechanical transliteration and not a
stub. If it doesn't compile and run, the job isn't done.

## Inputs

The user points at one of:
- a single file or snippet,
- a directory / repo subtree,
- a described program ("port this Python CLI").

If the source language isn't obvious, detect it from the file extension,
shebang, imports, or build files. State it in one line and proceed — don't
interrogate.

## Procedure

Work the steps in order. Each has a verify; don't advance past a failed verify.

1. **Understand the original.** Read every source file in scope (grep/read in
   parallel). Identify: entry point, what it does, its inputs and outputs
   (argv, stdin/stdout, files, network, exit codes), external libraries, and
   any concurrency, I/O, or unsafe/platform behaviour.
   *Verify:* you can state the program's contract in 1–3 lines.

2. **Scaffold the Cargo project.** `cargo new <name>` (or `--lib`). Choose
   crates that match what the source used (see `references/lang-map.md`): pick
   the smallest set that covers it, prefer std where std suffices. Add them
   with `cargo add` so versions resolve.
   *Verify:* `cargo build` succeeds on the empty scaffold.

3. **Port the semantics, not the syntax.** Translate behaviour into idiomatic
   Rust — see the Idiom rules below. Keep the module/file layout close to the
   original when it's sane; restructure only where Rust's ownership forces it,
   and say so. Match the original's structure, names, and public surface
   unless there's a reason not to.
   *Verify:* `cargo build` succeeds; `cargo clippy -- -D warnings` is clean
   (or each remaining warning is justified in one line).

4. **Preserve behaviour.** Keep the same CLI flags, the same output format,
   the same error messages and exit codes where the user depends on them.
   Port the original's own tests if it has any; otherwise add enough
   assert-based tests or a self-check to cover the non-trivial logic
   (branches, parsing, math, edge cases).
   *Verify:* `cargo test` passes. Where the original can be run here, run both
   on the same input and diff the output — they must match. If you couldn't
   run the original, say so.

5. **Report.** One short arch note (how the port is shaped), then anything
   that could not map 1:1 and how you handled it (see Gotchas), then the build
   and run commands. No recap of the code.

## Idiom rules — don't transliterate

- **Errors:** `Result<T, E>` + `?`, not sentinel returns or exceptions.
  Reach for `anyhow` in app code, `thiserror` for libraries. A port that
  `unwrap()`s everything the original handled is a broken port.
- **Nullability:** `Option<T>`, not sentinel `-1` / `null` / empty string.
- **Ownership:** borrow by default (`&str`, `&[T]`); clone only when the data
  genuinely needs to be owned. Don't paper over the borrow checker with
  `.clone()` everywhere or `Rc<RefCell<_>>` unless the original was genuinely
  shared-mutable.
- **Iteration:** iterator chains (`.iter().map().filter().collect()`) over
  index loops where the original was iterating a collection.
- **Strings:** `String`/`&str` and the `bytes` vs `chars` distinction — don't
  assume one byte per char the way a naive C/Python port would.
- **Integers:** pick widths deliberately; watch for overflow the source
  language hid (Python's bigints, JS's f64 numbers). Note any lossy mapping.
- **Concurrency:** threads + channels for CPU work; `tokio` + `async`/`.await`
  only if the original was actually async or I/O-bound and concurrent. Don't
  drag in an async runtime a synchronous program doesn't need.
- **Dependencies:** one crate per concern, the common one (see lang-map).
  Never add a crate for a few lines std already covers.

Read `references/lang-map.md` for the stdlib / concurrency / error / crate
equivalents of the specific source language before porting.

## Gotchas — where ports silently diverge

Call these out in the report when they apply; don't let them pass silently.

- **Integer overflow / numeric range:** Python ints are unbounded, JS numbers
  are f64. If values can exceed `i64`/`f64` range, use `i128`, `u128`, or a
  bignum crate, and say which.
- **Float formatting & rounding:** `{}` vs `{:.2}`, banker's vs half-up
  rounding differ. Match the original's printed form.
- **Dict/map ordering:** Python 3.7+ dicts and JS objects are insertion-
  ordered; Rust's `HashMap` is not. Use `IndexMap` or `BTreeMap` if order is
  observable.
- **Unicode / string indexing:** byte vs scalar vs grapheme.
- **Error-message & exit-code parity:** scripts and callers often depend on
  exact stderr text and exit status.
- **Globals / shared mutable state:** becomes `OnceLock`, passed state, or an
  explicit `Arc<Mutex<_>>` — pick the lightest that matches the real sharing.
- **FFI / C interop / `unsafe`:** isolate it, comment the invariant each
  `unsafe` block relies on, and never widen it beyond what the original did.

## Scope

- Default to a faithful port: same features, same behaviour, nothing added
  the user didn't ask for. If the original has a bug, reproduce it and note
  it rather than silently "fixing" it, unless told to fix.
- Port only what's in scope. If the program pulls in a huge dependency with no
  clean Rust equivalent, flag it and propose the closest crate rather than
  reimplementing it wholesale — unless reimplementing is the point.
- For a large codebase, port in compiling increments (module by module,
  `cargo build` green at each step) rather than one unbuildable dump.

## Done means

Compiles (`cargo build`), passes `cargo clippy -D warnings`, tests pass
(`cargo test`), behaviour matches the original on real input (or you stated
you couldn't run the original), and you gave the one build + run command.
