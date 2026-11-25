---
name: rust-conventions
description: Use when writing or changing Rust code.
---

# Rust conventions

Follow repository instructions first when they conflict with this skill.

## Error handling

- Match the error crates already in `Cargo.toml` (such as `thiserror`, `anyhow`, `eyre`, or `miette`) or manual `Error` implementations before adding a new dependency.
- Use typed errors in libraries and reusable modules.
- Use boundary error types (such as `anyhow` or `eyre`, when already used) at application boundaries where callers do not need to match on specific variants.
- Return `Result` for expected failures and propagate with `?` or handle them explicitly. Never turn expected failures into panics with `unwrap()` or `expect()`.
- Use `match`, `if let`, or `let ... else` instead of checking `is_some()` or `is_ok()` and calling `unwrap()`.
- Only use `expect()` in production code for an invariant that cannot be expressed in the type system, and explain why it holds in the message. Both `unwrap()` and `expect()` are fine in tests.

## Ownership and borrowing

- Borrow (`&T` or `&mut T`) when ownership is not needed. Pass small, cheap `Copy` values like `bool` or `usize` by value, and do not assume every `Copy` type is cheap to copy.
- For immutable borrowed inputs, accept borrowed views instead of borrowed containers: `&T` over `&Box<T>`, `&[T]` over `&Vec<T>`, `&str` over `&String`, and `Option<&T>` over `&Option<T>`. Keep a concrete type when its representation matters (like a `Rope`) or when mutating buffer length (`&mut Vec<T>`, `&mut String`).
- Never add `.clone()` on owned data just to satisfy the borrow checker; fix the ownership flow instead. Cloning cheap handles like `Arc`, `Bytes`, or channel senders to satisfy `'static` bounds in spawned tasks or closures is fine.

## Async

- Never block an async executor thread with synchronous I/O (`std::fs`), `std::thread::sleep`, or heavy CPU work. Move blocking work to `tokio::task::spawn_blocking` or an equivalent pool.
- Never hold any synchronous lock guard (`std::sync::Mutex`, `std::sync::RwLock`, `parking_lot`, or `RefCell`) across an `.await` point. Drop the guard before awaiting, or use an async-aware lock only when you actually need to hold it across `.await`.

## Abstractions

- Start with concrete types and functions. Add traits or generics only when they solve a current problem.
- Use `#[derive(...)]` when the generated bounds and behavior fit. Implement the trait manually when deriving adds unwanted generic bounds.
- Prefer static dispatch (`T: Trait` or `impl Trait`) over `dyn Trait` in library parameters unless you need heterogeneous collections or smaller code size.
- Define traits for generic bounds, `impl Trait` / `dyn Trait`, or extension traits. Use inherent `impl` blocks for regular methods instead of creating single-implementation traits just to group code.

## Naming and conversions

- Follow std receiver conventions: `as_foo` for a cheap borrowed view, `to_foo` for a conversion that keeps the source, and `into_foo` for one that consumes it.
- Give extension traits an `Ext` suffix (for example, `ForeignTypeExt`).
- Use `new()` for the primary constructor (it may return `Result`), `try_new()` when an infallible `new()` also exists, and descriptive names like `with_capacity()` for variants.
- Implement `From` only for infallible, lossless, obvious conversions, and `TryFrom` when the types alone make the fallible conversion clear. Use named constructors like `from_le_bytes()` whenever a conversion makes a policy choice.

## Getters and setters

- Name getters `foo()` (returning `&T`, or `T` when `T: Copy`) and mutable getters `foo_mut()` (returning `&mut T`).
- Use `set_foo()` to overwrite a value, `replace_foo()` when returning the old value, and `take_foo()` to return the old value while leaving `None` or a documented default.
- For scoped guard accessors (distinct from `with_foo(mut self, value: T) -> Self` builders), use `with_foo()` or `with_mut_foo()` with a closure so interior-mutability guards (`Mutex`, `RefCell`) stay scoped to the closure.

## Readability and spacing

- Put blank lines between logical steps (setup, main work, cleanup) so the code breathes and each block holds one idea.
- Split a function when it mixes distinct jobs or gets hard to follow without scrolling back to its signature.
- Prefer variable type annotations (`let x: T = s.parse()?`) over turbofish (`s.parse::<T>()?`) when inferred types are not obvious. If turbofish is required, use `_` for inferable arguments.
- Inside the defining crate, prefer exhaustive `match` arms without a wildcard `_ =>` so adding a variant forces reviewing every match. Use `if let` or `let ... else` when only one variant matters.

## Iterators and loops

- Prefer a `for` loop over `Iterator::for_each` unless there is a clear reason to use the combinator.
- Keep short, clear combinator chains like `.any()` or `.rev()` inline. When a chain grows long or mixes conditionals with external state mutation, extract intermediate steps into named variables or use a loop.

## Modules and crate layout

- Use `foo.rs` with `foo/bar.rs` for child modules in new code instead of `foo/mod.rs`, unless the repository already uses `mod.rs`.
- Use the narrowest visibility callers need: private by default, then `pub(super)`, `pub(crate)`, and `pub` only for the intended API. Keep implementation modules private and re-export with `pub use` when helpful.
- Put shared code in `src/lib.rs` so binaries and integration tests can import it, and keep `src/main.rs` focused on startup.
- Follow the repository's import style and `rustfmt` settings. Otherwise group items from the same module (`use foo::bar::{Bar, Baz};`) without nesting paths inside braces, and do not reformat unrelated imports.

## Documentation and comments

- Add `///` doc comments on new `pub` APIs, including `# Errors` and `# Panics` sections when callers need them.
- Keep inline comments for non-obvious invariants, tradeoffs, or why a workaround exists. Do not add boilerplate docs or remove existing comments in untouched code.

## Performance and build configuration

- Avoid gratuitous intermediate allocations (like `.collect::<Vec<_>>().into_iter()`), clones, and conversions when a direct iterator or borrow is just as clear.
- Preserve existing `.cargo/config.toml` compiler-wrapper and build-cache settings.

## Unsafe Rust

- Avoid `unsafe` unless the task requires it.
- Document every `unsafe` function or trait with a `# Safety` section listing caller or implementer obligations.
- Add a `// SAFETY:` comment above every `unsafe` block and `unsafe impl` explaining why those obligations hold.

## Final check

- Run `cargo fmt --check`, `cargo clippy --all-targets`, and `cargo test`. In workspaces, scope `clippy` and `test` to the affected package (`-p <crate>`) first, then run broader checks if needed.
- If `cargo fmt --check` flags only files you edited, run `cargo fmt`. If it flags untouched files, format only your changed files with `rustfmt --edition <year> <file.rs>` (matching `Cargo.toml`) and mention the untouched files.
- Fix any clippy warnings or test failures introduced by your change, and report any check that could not run (such as missing feature flags or live services).
