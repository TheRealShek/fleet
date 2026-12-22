---
name: rust-conventions
description: Trigger when writing, changing, or reviewing Rust code.
---

# Rust conventions

Follow repository instructions first when they conflict with this skill.

## Crate layout and build

- Use `foo.rs` with `foo/bar.rs` for child modules in new code instead of `foo/mod.rs`, unless the repository already uses `mod.rs`.
- Use the narrowest visibility callers need: private by default, then `pub(super)`, `pub(crate)`, and `pub` only for the intended API. Keep implementation modules private and re-export with `pub use` when helpful.
- Put shared domain and processing logic in `src/lib.rs` so binaries and integration tests can import it.
- Keep `src/main.rs` thin (startup wiring, `run()`, and exit status only); move argument parsing, command handlers, reporting, and helpers into binary modules such as `src/cli.rs` or `src/report.rs`.
- Organize code into focused modules by concept or responsibility instead of piling unrelated types and functions into `src/lib.rs` or `src/main.rs`.
- Follow the repository's import style and `rustfmt` settings. Otherwise group items from the same module (`use foo::bar::{Bar, Baz};`) without nesting paths inside braces, and do not reformat unrelated imports.
- Preserve existing `.cargo/config.toml` compiler-wrapper and build-cache settings.

## Types, traits, and API naming

- Start with concrete types and functions; do not define new custom traits or generic wrappers for a single concrete type unless testing or a public boundary requires polymorphism (standard library trait bounds like `impl Write` or `AsRef<Path>` are fine).
- Use `#[derive(...)]` when the generated bounds and behavior fit. Implement the trait manually when deriving adds unwanted generic bounds.
- Prefer static dispatch (`T: Trait` or `impl Trait`) over `dyn Trait` in library parameters unless you need heterogeneous collections or smaller code size.
- Define traits for generic bounds, `impl Trait` / `dyn Trait`, or extension traits. Use inherent `impl` blocks for regular methods instead of creating single-implementation traits just to group code.
- Follow std receiver conventions: `as_foo` for a cheap borrowed view, `to_foo` for a conversion that keeps the source, and `into_foo` for one that consumes it.
- Give extension traits an `Ext` suffix (for example, `ForeignTypeExt`).
- Use `new()` for the primary constructor (it may return `Result`), `try_new()` when an infallible `new()` also exists, and descriptive names like `with_capacity()` for variants.
- Implement `From` only for infallible, lossless, obvious conversions, and `TryFrom` when the types alone make the fallible conversion clear. Use named constructors like `from_le_bytes()` whenever a conversion makes a policy choice.
- Name getters `foo()` (returning `&T`, or `T` when `T: Copy`) and mutable getters `foo_mut()` (returning `&mut T`).
- Use `set_foo()` to overwrite a value, `replace_foo()` when returning the old value, and `take_foo()` to return the old value while leaving `None` or a documented default.
- For scoped guard accessors (distinct from `with_foo(mut self, value: T) -> Self` builders), use `with_foo()` or `with_mut_foo()` with a closure so interior-mutability guards (`Mutex`, `RefCell`) stay scoped to the closure.

## Ownership and performance

- Borrow (`&T` or `&mut T`) when ownership is not needed. Pass small, cheap `Copy` values like `bool` or `usize` by value, and do not assume every `Copy` type is cheap to copy.
- For immutable borrowed inputs, accept borrowed views instead of borrowed containers: `&T` over `&Box<T>`, `&[T]` over `&Vec<T>`, `&str` over `&String`, and `Option<&T>` over `&Option<T>`. Keep a concrete type when its representation matters (like a `Rope`) or when mutating buffer length (`&mut Vec<T>`, `&mut String`).
- Never add `.clone()` on owned data just to satisfy the borrow checker; fix the ownership flow instead. Cloning cheap handles like `Arc`, `Bytes`, or channel senders to satisfy `'static` bounds in spawned tasks or closures is fine.
- Avoid gratuitous intermediate allocations (like `.collect::<Vec<_>>().into_iter()`), clones, and conversions when a direct iterator or borrow is just as clear.
- Pre-size collections with `with_capacity()` when the size is known, and reuse loop-local `Vec`, `String`, or `HashMap` buffers with `.clear()` instead of reallocating on every iteration.
- Use `.unwrap_or_else()`, `.ok_or_else()`, and `.or_insert_with()` whenever the fallback allocates, formats, or calls a function, instead of eager `.unwrap_or()`, `.ok_or()`, or `.or_insert()`.
- Append to existing buffers with `push_str` or `std::fmt::Write` (`write!` / `writeln!`) instead of allocating with `format!()`, and use `Cow<'_, str>` when a transform usually returns the input unchanged.
- Wrap repeated small reads or writes on `File` and sockets in `BufReader` or `BufWriter`, and store values directly (`Vec<T>`) instead of adding heap indirection (`Vec<Box<T>>`) unless trait objects or large variants require it.

## Dependency exceptions

Prefer these crates for the uses below (only when the project actually needs them). These are exceptions to the global standard-library-first and dependency approval rules. You may add them without asking. Follow stricter repository rules and enable only the features you need.

- **`thiserror`** is required when you need to define a custom error type.
- **`anyhow`** for reporting errors with context at application boundaries.
- **`serde`** for structured data, with `serde_json` for JSON or `toml` for TOML.
- **`clap`** for CLIs with subcommands, multiple flags, or argument validation.
- **`tracing`** for structured diagnostics, with `tracing-subscriber` to configure output in binaries.
- **`tokio`** when the application needs an async runtime.

## Error handling

- Use typed errors in libraries and reusable modules.
- Keep `Err` types small on the stack; box large, rare error payloads so happy-path `Result` returns stay cheap.
- Use `anyhow` or the project's existing boundary error type at application boundaries where callers do not need to match on specific variants.
- Return `Result` for expected failures and propagate with `?` or handle them explicitly. Never turn expected failures into panics with `unwrap()` or `expect()`.
- Use `match`, `if let`, or `let ... else` instead of checking `is_some()` or `is_ok()` and calling `unwrap()`.
- Only use `expect()` in production code for an invariant that cannot be expressed in the type system, and explain why it holds in the message. Both `unwrap()` and `expect()` are fine in tests.

## Async

- Never block an async executor thread with synchronous I/O (`std::fs`), `std::thread::sleep`, or heavy CPU work. Move blocking work to `tokio::task::spawn_blocking` or an equivalent pool.
- Never hold any synchronous lock guard (`std::sync::Mutex`, `std::sync::RwLock`, `parking_lot`, or `RefCell`) across an `.await` point. Drop the guard before awaiting, or use an async-aware lock only when you actually need it across `.await`.
- Track spawned tasks (`JoinHandle` or `JoinSet`) so errors and panics are surfaced and tasks shut down cleanly instead of detaching fire-and-forget tasks.
- Use bounded channels (`mpsc::channel(capacity)`) for backpressure, and cap concurrent work (`Semaphore` or `buffer_unordered(limit)`) instead of unbounded `spawn` loops or `join_all`.
- Put timeouts around external network or IPC `.await` calls, and keep `tokio::select!` arms cancel-safe (pinning reused timers or futures outside loops).

## Readability, naming, and loops

- Spell out variable, parameter, field, and closure names (`config`, `request`, `response`, `buffer`, `sender`, `receiver`, `entry`) instead of cryptic short forms (`cfg`, `req`, `res`, `buf`, `tx`, `rx`, `el`, `cur`, `acc`). Keep short names only for universal acronyms (`id`, `url`, `ok`) or trivial loop counters (`i`, `j`) in a few-line scope.
- Name closure parameters after what they hold (for example, `|user|`, `|line|`, `|record|`) instead of single letters like `|x|`, `|v|`, or `|s|` unless the closure is a tiny, obvious predicate or transform.
- Keep related names consistent across structs, helpers, and callers, and make real differences (such as raw versus validated values) explicit in the name.
- Put blank lines between logical steps (setup, main work, cleanup) so the code breathes and each block holds one idea.
- Keep control flow shallow with early returns (`return`, `continue`, `let ... else`, `?`) instead of deeply nested `if`, `if let`, or `match` blocks.
- Break complex conditions or nested calls into named `let` bindings when a line gets hard to scan, keeping borrows and iterators lazy so you never allocate or clone just to name a step.
- Keep signatures and return types light: do not invent single-use parameter or result structs for internal helpers. Use a named struct instead of a tuple only when returning three or more fields (or an ambiguous pair) or grouping a genuinely large, reused set of options, and keep fields borrowed (`&T`, `&str`, `&[T]`) whenever ownership is not required.
- Split a function when it mixes distinct responsibilities (such as parsing, I/O, and formatting) or grows past roughly 40 to 50 lines of nested logic; keep sequential multi-step pipelines in one function only when each stage is flat and clearly separated.
- Prefer variable type annotations (`let port: u16 = raw_port.parse()?`) over turbofish (`raw_port.parse::<u16>()?`) when inferred types are not obvious. If turbofish is required, use `_` for inferable arguments.
- Inside the defining crate, prefer exhaustive `match` arms without a wildcard `_ =>` so adding a variant forces reviewing every match. Use `if let` or `let ... else` when only one variant matters.
- Prefer a `for` loop over `Iterator::for_each` unless there is a clear reason to use the combinator.
- Keep short, clear combinator chains like `.any()` or `.rev()` inline. When a chain grows long or mixes conditionals with external state mutation, extract intermediate steps into named variables or use a loop.

## Documentation and comments

- Add `///` doc comments on new `pub` APIs, including `# Errors` and `# Panics` sections when callers need them.
- Give `pub(crate)`, `pub(super)`, and private functions or types a brief `///` comment whenever they enforce non-obvious limits, side effects, fallback rules, or invariants not visible from the name and signature.
- In multi-step functions (around 40+ lines), add one brief `//` phase comment at the top of each logical stage to show the overall flow instead of leaving a wall of code.
- Keep inline comments focused on non-obvious invariants, ownership or lifetime constraints, tradeoffs, failure behavior, or why a workaround exists; never narrate what a single line of syntax already says, and do not add boilerplate docs or remove existing comments in untouched code.

## Unsafe Rust

- Avoid `unsafe` unless the task requires it.
- Document every `unsafe` function or trait with a `# Safety` section listing caller or implementer obligations.
- Add a `// SAFETY:` comment above every `unsafe` block and `unsafe impl` explaining why those obligations hold.

## Final check

- Run `cargo fmt --check`, `cargo clippy --all-targets`, and `cargo test`. In workspaces, scope `clippy` and `test` to the affected package (`-p <crate>`) first, then run broader checks if needed.
- If `cargo fmt --check` flags only files you edited, run `cargo fmt`. If it flags untouched files, format only your changed files with `rustfmt --edition <year> <file.rs>` (matching `Cargo.toml`) and mention the untouched files.
- Fix any clippy warnings or test failures introduced by your change, and report any check that could not run (such as missing feature flags or live services).
