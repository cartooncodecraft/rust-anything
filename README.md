<p align="center">
  <img src="assets/banner.png" alt="rust-anything — rewrite any program into idiomatic Rust" width="100%">
</p>

<h1 align="center">rust-anything</h1>

<p align="center">
  A <b>cross-agent skill</b> that rewrites selected programs into <b>idiomatic, compiling, behaviour-equivalent Rust</b> — works with Claude Code, Cursor, Windsurf, Cline, Roo Code, Copilot, Gemini, Codex, Aider and more.
</p>

<p align="center">
  <img src="https://img.shields.io/github/v/release/cartooncodecraft/rust-anything?color=f74c00&label=release" alt="release">
  <img src="https://img.shields.io/badge/works%20with-any%20AI%20agent-f74c00" alt="works with any AI agent">
  <img src="https://img.shields.io/badge/output-Cargo%20project-dea584" alt="Cargo project">
  <img src="https://img.shields.io/github/license/cartooncodecraft/rust-anything?color=555" alt="license">
</p>

---

## What it is

Point your agent at a file, a directory, a snippet, or a whole repo subtree in
another language, and it produces a **real Cargo project that builds and runs** —
reproducing the original's observable behaviour (same inputs, same outputs,
same CLI/API surface).

It is **not** a line-by-line transliteration and **not** a pile of stubs. The
port uses `Result`/`Option`, ownership and borrowing, iterator chains, and the
right crates — the way a Rust engineer would actually write it. If it doesn't
compile and pass tests, the job isn't done.

## Works with

One skill, one source of truth ([`AGENTS.md`](AGENTS.md) +
[`references/lang-map.md`](references/lang-map.md)), exposed through the file
each agent reads:

| Agent | Picks it up from |
|-------|------------------|
| **Claude Code** | `.claude/skills/rustify/SKILL.md` — run `/rustify` |
| **Cursor** | `.cursor/rules/rustify.mdc` |
| **Windsurf** | `.windsurf/rules/rustify.md` |
| **Cline** | `.clinerules/rustify.md` |
| **Roo Code** | `.roo/rules/rustify.md` |
| **GitHub Copilot** | `.github/copilot-instructions.md` |
| **Gemini CLI** | `GEMINI.md` |
| **Aider** | `CONVENTIONS.md` |
| **Codex · Amp · OpenCode · Zed · Jules · …** | `AGENTS.md` (read natively) |

Every per-agent file is a thin pointer to `AGENTS.md`, so the behaviour is
identical no matter which agent you drive — and there's only one place to edit.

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
[`references/lang-map.md`](references/lang-map.md).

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
/ `unsafe` boundaries. Full detail in [`AGENTS.md`](AGENTS.md).

## Usage

Just ask your agent, in plain language:

```
rewrite scripts/report.py to Rust
port this Go service to Rust, keep the same HTTP routes
перепиши этот C-парсер на раст
```

In Claude Code you can also trigger it by name: `/rustify`.

The agent detects the source language, scaffolds a Cargo project, ports it,
builds and tests it, and tells you what (if anything) couldn't map 1:1.

### What you get

- a working `Cargo` project (`cargo build`, `cargo run`, `cargo test`)
- `cargo clippy -D warnings` clean, or each warning justified
- behaviour matched against the original on real input
- a short note on every non-trivial design decision and gotcha

## Install in your own project

Drop the shared source of truth plus the file(s) for the agent(s) you use:

```bash
git clone https://github.com/cartooncodecraft/rust-anything /tmp/rust-anything

# shared core — always copy these two
cp /tmp/rust-anything/AGENTS.md            your-project/
cp -r /tmp/rust-anything/references        your-project/

# then the adapter(s) for your agent, e.g.:
mkdir -p your-project/.claude/skills your-project/.cursor/rules
cp -r /tmp/rust-anything/.claude/skills/rustify your-project/.claude/skills/   # Claude Code
cp    /tmp/rust-anything/.cursor/rules/rustify.mdc your-project/.cursor/rules/  # Cursor
```

Agents that read `AGENTS.md` natively (Codex, Amp, OpenCode, Zed, Jules, …)
need nothing beyond the core copy.

## Layout

```
AGENTS.md                         # canonical skill — single source of truth
references/
└── lang-map.md                   # per-language stdlib / crate / idiom maps
.claude/skills/rustify/SKILL.md   # Claude Code adapter (/rustify)
.cursor/rules/rustify.mdc         # Cursor adapter
.windsurf/rules/rustify.md        # Windsurf adapter
.clinerules/rustify.md            # Cline adapter
.roo/rules/rustify.md             # Roo Code adapter
.github/copilot-instructions.md   # GitHub Copilot adapter
GEMINI.md                         # Gemini CLI adapter
CONVENTIONS.md                    # Aider adapter
assets/banner.png
```

## License

MIT — see [`LICENSE`](LICENSE).
