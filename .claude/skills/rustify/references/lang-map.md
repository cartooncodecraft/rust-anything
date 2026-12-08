# Language → Rust mapping

Per-language equivalents for the common concerns. Pick the crate named here
unless the project already uses another. Prefer std when the std column covers
it. These are starting points, not a mandate — match the original's actual use.

## Cross-cutting crates (any source language)

| Concern | Crate |
|---|---|
| App-level errors | `anyhow` |
| Library errors | `thiserror` |
| CLI args | `clap` (derive) |
| Serialization | `serde` + `serde_json` / `serde_yaml` / `toml` |
| HTTP client | `reqwest` (blocking or async) |
| HTTP server | `axum` |
| Async runtime | `tokio` |
| Regex | `regex` |
| Logging | `tracing` (or `log` + `env_logger`) |
| Date/time | `chrono` or `time` |
| Random | `rand` |
| Insertion-ordered map | `indexmap` |
| Bignum | `num-bigint`, `num-traits` |
| Parallel iterators | `rayon` |

---

## Python → Rust

| Python | Rust |
|---|---|
| `list` | `Vec<T>` |
| `dict` | `HashMap` (ordered? `IndexMap`) |
| `set` | `HashSet` |
| `tuple` | tuple / struct |
| `str` (unicode) | `String` / `&str` |
| `bytes` | `Vec<u8>` / `&[u8]` |
| `int` (unbounded) | `i64`/`i128`, else `num-bigint` |
| `None` | `Option::None` |
| exceptions | `Result` + `?` |
| `with open()` | `std::fs::File` (RAII, no `with`) |
| f-strings | `format!` / `{}` |
| list comprehension | iterator chain |
| `argparse` | `clap` |
| `requests` | `reqwest` |
| `json` | `serde_json` |
| `asyncio` | `tokio` |
| `dataclass` | `struct` + `#[derive(...)]` |
| `@decorator` | wrapper fn / macro / trait |
| duck typing | traits + generics |

Watch: int range, dict ordering, 1-byte-per-char assumptions, truthiness
(`if x:` → explicit `is_empty()` / `!= 0` / `is_some()`).

## JavaScript / TypeScript → Rust

| JS/TS | Rust |
|---|---|
| `Array` | `Vec<T>` |
| object / `Map` | `HashMap` / `IndexMap` / struct |
| `number` (f64) | `f64`; integer? `i64` and note range |
| `null` / `undefined` | `Option<T>` |
| `string` | `String` / `&str` |
| `Promise` / `async` | `tokio` + `async`/`.await` |
| `try/catch` | `Result` + `?` |
| `JSON.parse` | `serde_json` |
| `fetch` / `axios` | `reqwest` |
| union types | `enum` |
| interface | `trait` |
| `?.` / `??` | `Option` combinators (`and_then`, `unwrap_or`) |
| closures | closures / `Fn`/`FnMut`/`FnOnce` |

Watch: every `number` is f64 — integer math can lose precision past 2^53;
object key order; `NaN`/`undefined` semantics.

## Go → Rust

| Go | Rust |
|---|---|
| `slice` | `Vec<T>` / `&[T]` |
| `map` | `HashMap` |
| `struct` | `struct` |
| `interface` | `trait` (dyn or generic) |
| `error` return | `Result<T, E>` + `?` |
| `nil` | `Option` / `Result` |
| goroutine | `std::thread` or `tokio::spawn` |
| channel | `std::sync::mpsc` / `crossbeam` / `tokio::mpsc` |
| `defer` | `Drop` / scope guard (`scopeguard`) |
| `sync.Mutex` | `std::sync::Mutex` |
| `context.Context` | cancellation token / `tokio_util` |
| embedding | composition + `Deref` (sparingly) |

Watch: Go's zero values vs Rust's no-default; goroutine fan-out → thread pool
or `rayon`/`tokio`; panic vs error conventions.

## C / C++ → Rust

| C/C++ | Rust |
|---|---|
| raw pointer | `&`/`&mut`, `Box`, `Rc`/`Arc` |
| manual `malloc`/`free` | ownership + `Drop` (RAII) |
| `char*` | `&str` / `String` / `CStr`/`CString` for FFI |
| array + length | `&[T]` / `Vec<T>` |
| `struct` | `struct` |
| `union` | `enum` (tagged) or `union` (unsafe) |
| macros | `const` / generics / `macro_rules!` |
| `pthread` / `std::thread` | `std::thread`, `rayon` |
| templates | generics |
| exceptions (C++) | `Result` + `?` |
| `#ifdef` | `cfg!` / `#[cfg(...)]` |

Watch: pointer aliasing → borrow rules; integer overflow is UB in C but
panics (debug) / wraps (release) in Rust — pick `wrapping_*`/`checked_*`
deliberately; keep `unsafe` isolated with the invariant commented; use
`std::ffi` + `bindgen`/`cc` only when actually calling into C.

## Java / C# → Rust

| Java/C# | Rust |
|---|---|
| class | `struct` + `impl` |
| interface | `trait` |
| inheritance | composition + traits (no class inheritance) |
| `null` | `Option<T>` |
| checked/unchecked exceptions | `Result` + `?` (panic for truly unrecoverable) |
| `ArrayList` / `List` | `Vec<T>` |
| `HashMap` | `HashMap` |
| generics `<T>` | generics `<T>` |
| `Stream` / LINQ | iterator chains |
| GC | ownership + `Drop` |
| `synchronized` / `lock` | `Mutex` / `RwLock` |
| `Optional<T>` / nullable `T?` | `Option<T>` |

Watch: no inheritance — model with traits + composition; nullability made
explicit; thread model and shared state become `Arc<Mutex<_>>`.

## Ruby → Rust

| Ruby | Rust |
|---|---|
| `Array` | `Vec<T>` |
| `Hash` | `HashMap` / `IndexMap` |
| `Symbol` | `&str` / enum |
| `nil` | `Option` |
| blocks / procs | closures |
| `attr_accessor` | struct fields + methods |
| mixins / modules | traits |
| exceptions | `Result` + `?` |
| metaprogramming | traits / generics / macros (rethink the design) |

Watch: dynamic dispatch and monkey-patching have no direct equivalent —
redesign around traits; Ruby's implicit returns and truthiness become
explicit.
