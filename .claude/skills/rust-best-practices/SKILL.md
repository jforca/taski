---
name: rust-best-practices
description: >
  Rust rules for Taski: Taski's own project rules (Slint, idle-when-hidden, no unwrap,
  lazy-loaded models, personal-data safety) plus idiomatic Rust guidance. Use whenever
  writing, reviewing, refactoring or debugging Rust code or Cargo.toml in this repo,
  including borrow-checker errors, error handling, async/threads, performance and memory.
license: MIT
---

# Rust best practices for Taski

Merged from two MIT-licensed sources, plus Taski's own rules:
- Apollo GraphQL's Rust best practices skill (apollographql/skills, commit 7bb6475)
- rust-skills by Leonardo Maldonado (leonardomso/rust-skills, commit 0e94a9e)
Licenses are in `licenses/`.

**Priority when rules conflict:** Taski rules (below) > the Apollo quick reference >
rust-skills rules (higher-impact category wins: CRITICAL > HIGH > MEDIUM > LOW).

## 1. Taski rules (always apply)

**Slint**
- Use the exact Slint version pinned in `Cargo.toml`. Before writing `.slint` code or
  Slint Rust APIs, check that version's docs (docs.slint.dev). Slint syntax changes
  between versions; never write from memory. If docs for the pinned version are kept in
  the repo, read those first.
- Never block the UI thread. Do slow work (file I/O, network, database, models) on a
  worker thread or async task, and send results back with `slint::invoke_from_event_loop`
  or a weak component handle.

**Idle when hidden (hard requirement)**
- The app must use ~0% CPU while the panel is hidden. No polling loops, no busy waits,
  no timers that tick while hidden. Be event-driven: sleep until an OS event, hotkey,
  mouse-at-edge event or scheduled fetch wakes you.
- Stop animations and repeating Slint `Timer`s when the panel hides; restart on show.
- Scheduled background fetches (GitHub, email) run a few times a day, not constantly.

**Heavy resources load lazily**
- Never load the Whisper model or call Ollama at startup. Load on demand (e.g. while the
  hold-to-talk hotkey is held) and unload after a short idle timeout, freeing VRAM.
- Keep the resident footprint small: avoid caching large data in memory "just in case".

**Errors**
- No `unwrap()` outside tests. `expect("why this can't fail")` only for true invariants
  whose failure would be a bug, never for I/O, network, parsing, user input or database.
- Use `anyhow` (with `.context(...)`) at the application layer and `thiserror` for module
  error types. Propagate with `?`. Show the user a friendly message; log the full chain.

**Personal data**
- Taski stores finances, gym data and emails. Never log raw financial amounts tied to
  merchants, email bodies, addresses, tokens or credentials (see
  `references/rust-skills/rules/obs-no-sensitive-data.md`). Data stays local in SQLite.
- Secrets (API tokens, OAuth) never go in code, logs or git. Use the OS credential store
  or a gitignored file.

**Windows-first**
- Target Windows. When Win32 APIs are needed, use the `windows` crate, keep `unsafe`
  blocks minimal, and put a `// SAFETY:` comment above each one.

**Before every commit** (see the Git workflow in `AGENTS.md`)
- `cargo fmt`, then `cargo clippy --all-targets -- -D warnings`, then `cargo build`
  (and `cargo test` once tests exist). Don't commit if any fail.

**Release profile** (`Cargo.toml`): `lto = true`, `codegen-units = 1`, `strip = true`,
`panic = "abort"` unless unwinding is needed. Measure before deeper optimization.

## 2. Quick reference (Apollo GraphQL)

**Borrowing & ownership**
- Prefer `&T` over `.clone()` unless ownership transfer is required.
- Take `&str` over `String`, `&[T]` over `Vec<T>` in parameters.
- Small `Copy` types (≤24 bytes) can be passed by value. Use `Cow<'_, T>` when ownership is conditional.

**Performance**
- Benchmark with `--release`. Run `cargo clippy -- -D clippy::perf` for hints.
- Avoid cloning in loops; prefer iterators; avoid intermediate `.collect()` calls.

**Linting**
- `cargo clippy --all-targets --all-features --locked -- -D warnings`
- Watch `redundant_clone`, `large_enum_variant`, `needless_collect`.
- Use `#[expect(clippy::lint, reason = "...")]` instead of `#[allow(...)]`.

**Testing**
- Descriptive names: `process_should_return_error_when_input_empty()`.
- One assertion per test when possible. Doc tests for public examples. `insta` for snapshots.

**Generics & dispatch**
- Generics (static dispatch) by default; `dyn Trait` only for mixed collections or plug-ins.

**Type state** — encode valid states in types so invalid operations don't compile.

**Documentation**
- `//` explains *why*; `///` explains *what/how* for public items.
- Every `TODO` links an issue: `// TODO(#42): ...`.

## 3. Deeper references (read only what the task needs)

**Apollo handbook chapters** (`references/apollo/`)
- `chapter_01.md` idioms: borrowing vs cloning, Option/Result, iterators, comments
- `chapter_02.md` Clippy and lint setup
- `chapter_03.md` performance mindset: profiling, clones, stack vs heap
- `chapter_04.md` error handling: Result vs panic, thiserror vs anyhow
- `chapter_05.md` testing
- `chapter_06.md` generics and dispatch
- `chapter_07.md` type state pattern
- `chapter_08.md` comments vs documentation
- `chapter_09.md` pointers, Send/Sync, thread safety

**rust-skills rules** (`references/rust-skills/`)
- `INDEX.md` lists all 268 rules by category, with a task → category table.
  Each rule is `rules/<id>.md`. Open the index, then only the rules relevant to the code.
- Most relevant to Taski:
  - Memory and idle footprint: `mem-` and `perf-` categories, `perf-profile-first`,
    `perf-release-profile`, `opt-lto-release`, `opt-codegen-units`
  - UI thread vs background work: `async-spawn-blocking`, `async-cancellation-token`,
    `async-bounded-channel`, `conc-scoped-threads`
  - Errors: `err-` category, especially `err-no-unwrap-prod`, `err-expect-bugs-only`, `err-context-chain`
  - Data safety: `obs-no-sensitive-data`, `obs-error-chain`
  - Unsafe/Win32: `unsafe-safety-comment`, `unsafe-minimize-scope`
  - Structure: `proj-lib-main-split`, `proj-mod-by-feature`, `anti-over-abstraction`
