<p align="center">
  <img src="assets/banner.png" alt="rust-anything — rewrite any program into idiomatic Rust" width="100%">
</p>

<h1 align="center">rust-anything</h1>

<p align="center">
  A <a href="https://docs.claude.com/en/docs/claude-code">Claude Code</a> skill that rewrites selected programs into <b>idiomatic, compiling, behaviour-equivalent Rust</b>.
</p>

<p align="center">
  <img src="https://img.shields.io/github/v/release/cartooncodecraft/rust-anything?color=f74c00&label=release" alt="release">
  <img src="https://img.shields.io/badge/type-Claude%20Code%20skill-f74c00" alt="Claude Code skill">
  <img src="https://img.shields.io/badge/output-Cargo%20project-dea584" alt="Cargo project">
  <img src="https://img.shields.io/github/license/cartooncodecraft/rust-anything?color=555" alt="license">
</p>

---

## What it is

Point it at a file, a directory, a snippet, or a whole repo subtree in another
language, and it produces a **real Cargo project that builds and runs** —
reproducing the original's observable behaviour (same inputs, same outputs,
same CLI/API surface).

It is **not** a line-by-line transliteration and **not** a pile of stubs. The
port uses `Result`/`Option`, ownership and borrowing, iterator chains, and the
right crates — the way a Rust engineer would actually write it. If it doesn't
compile and pass tests, the job isn't done.

## Supported source languages

| From | Mapped with |
|------|-------------|
| **Python** | std, `serde`, `clap`, `reqwest`, `tokio`, `num-bigint`, `indexmap` |
| **JavaScript / TypeScript** | std, `serde_json`, `tokio`, `reqwest`, `axum` |
| **Go** | std, `std::thread` / `tokio`, `crossbeam`, `rayon` |
| **C / C++** | ownership + RAII, `std::ffi`, `bindgen` / `cc` for real FFI |
| **Java / C#** | traits + composition, `Option`, `Arc<Mutex<_>>` |
| **Ruby** | traits, closures, `Option`, `serde` |

Full stdlib / concurrency / error / crate equivalents per language live in
[`references/lang-map.md`](.claude/skills/rustify/references/lang-map.md).

## How it works

The skill drives a fixed procedure, with a verify gate at every step:

1. **Understand the original** — entry point, I/O contract (argv, stdin/stdout,
   files, network, exit codes), libraries, concurrency, unsafe/platform bits.
2. **Scaffold** — `cargo new`, add the crates that match what the source used
   (smallest set, std where std suffices). `cargo build` green on the scaffold.
3. **Port the semantics, not the syntax** — idiomatic Rust, structure kept
   close to the original where sane. `cargo build` + `cargo clippy -D warnings`.
4. **Preserve behaviour** — same flags, same output format, same error
   messages and exit codes. Port the original tests or add new ones; where the
   original can be run, diff both on the same input. `cargo test` passes.
5. **Report** — short arch note, anything that couldn't map 1:1 and how it was
   handled, then the one build + run command.

It actively watches the places ports silently diverge: integer overflow and
numeric range (Python bigints, JS f64), float formatting, map ordering,
Unicode string indexing, error-message/exit-code parity, global state, and FFI
/ `unsafe` boundaries.

## Usage

Inside Claude Code, in a session that has this skill available:

```
/rustify
```

or just ask in plain language:

```
rewrite scripts/report.py to Rust
port this Go service to Rust, keep the same HTTP routes
перепиши этот C-парсер на раст
```

Claude detects the source language, scaffolds a Cargo project, ports it,
builds and tests it, and tells you what (if anything) couldn't map 1:1.

### What you get

- a working `Cargo` project (`cargo build`, `cargo run`, `cargo test`)
- `cargo clippy -D warnings` clean, or each warning justified
- behaviour matched against the original on real input
- a short note on every non-trivial design decision and gotcha

## Install the skill in your own project

Copy the skill folder into any repo you use with Claude Code:

```bash
mkdir -p your-repo/.claude/skills
cp -r rust-anything/.claude/skills/rustify your-repo/.claude/skills/
```

Claude Code picks it up automatically — trigger it with `/rustify` or by asking
to rewrite something to Rust.

## Layout

```
.claude/skills/rustify/
├── SKILL.md                 # procedure, idiom rules, gotchas, done criteria
└── references/
    └── lang-map.md          # per-language stdlib / crate / idiom maps
assets/
└── banner.png
```

## License

MIT — see [`LICENSE`](LICENSE).
