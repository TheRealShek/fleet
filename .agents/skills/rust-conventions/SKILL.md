---
name: rust-conventions
description: Use when writing or changing Rust code.
---

# Rust conventions

Write idiomatic Rust that fits the codebase and is easy to understand.

Follow repository instructions when they conflict with these conventions.

## Error handling

- Use typed errors, often with `thiserror`, in libraries and reusable modules.
- Use `anyhow` at application boundaries when callers do not need to inspect specific error variants.
- Represent expected failures with `Result` and propagate them with `?` or handle them explicitly. Do not turn expected failures into panics with `unwrap()` or `expect()`.
- Prefer pattern matching (`match`, `if let`, or `let ... else`) over checking a variant and then calling `unwrap()`. Bind the value in the pattern so correctness does not depend on a separate runtime check.
- For a documented invariant whose violation indicates a bug, `expect()` is acceptable when the invariant cannot be expressed in the type system. Explain why success is expected in its message. Both `unwrap()` and `expect()` are fine in tests when failure should fail the test.

## Ownership and borrowing

- When ownership is unnecessary, prefer `&T` for shared access and `&mut T` for exclusive access. Pass small, cheaply copied values such as `bool` or `usize` by value when clearer. Do not assume every `Copy` type is cheap to copy.
- For borrowed, immutable inputs, accept the data itself rather than its container: prefer `&T` over `&Box<T>`, `&[T]` over `&Vec<T>`, `&str` over `&String`, and `Option<&T>` over `&Option<T>`. This lets callers borrow from different storage types without copying. Keep a specific type when its representation matters, such as non-linear text in a Rope or Cord.
- Do not add `.clone()` only to satisfy the borrow checker. Understand the ownership issue and fix the design when possible.

## Abstractions

- Prefer a simple, concrete implementation. Add traits, generics, or other abstractions when they solve a current problem or simplify the code. Do not add them for hypothetical flexibility.
- Prefer `#[derive(...)]` when the generated behavior and trait bounds are appropriate. Implement the trait manually when deriving would add unnecessary generic bounds or produce unsuitable behavior.
- In library function parameters, prefer generics (`T: Trait` or `impl Trait`) over `dyn Trait`. Static dispatch allows more compiler optimizations. Use dynamic dispatch when needed, including when code size matters, and check that the trait is dyn compatible.
- Define a trait to support generic bounds, accept or return `impl Trait` or `dyn Trait`, or extend another type through an extension trait. Use inherent implementations for other functionality. Do not define traits merely to organize code.

## Naming

- Follow standard-library method naming and receiver conventions. Use `as_foo` for a cheap borrowed view, `to_foo` for a conversion that preserves the source, and `into_foo` for a conversion that consumes it. A `to_foo` method usually borrows its source but may take a `Copy` value by value.
- Give lifetimes descriptive names, especially on types. Anonymous lifetimes (`'_`) are fine where they work. Single-letter names are fine for very generic abstractions such as `Cow`, simple input/output relationships, and local higher-ranked bounds such as `for<'a>`. Use descriptive names when more than two local lifetimes are needed.
- Give generic parameters short names related to what they represent, ideally reflecting their main trait bound. Single letters are fine when meaningful. Use `T` or `U` for broadly applicable, relatively unbounded types such as `Vec<T>`.
- Give extension traits an `Ext` suffix, such as `ForeignTypeExt`.
- Prefer `new()` for the primary constructor and descriptive names such as `with_capacity()` for alternatives. A constructor named `new()` may return a `Result`. Use `try_new()` when distinguishing a fallible constructor from an infallible counterpart. Follow established repository naming.
- Implement `From` when a conversion is infallible, lossless, value-preserving, and obvious. Use `TryFrom` for fallible conversions when the source and destination types identify the intended conversion. Use descriptive constructors such as `from_le_bytes()` when the conversion requires an explicit policy choice, even if it cannot fail.
- Avoid abbreviations unless they are established and clear in context.

## Getters and setters

- Use `foo()` for a getter returning `&T`, or `T` by value when `T: Copy`.
- Use `foo_mut()` for a getter returning `&mut T`.
- Use `take_foo()` to return the old value and leave `None` or another documented default state.
- Use `set_foo()` for a setter that takes `T` by value.
- Use `replace_foo()` for a setter that returns the old value.
- Use `with_foo()` or `with_mut_foo()` for an accessor that passes a shared or mutable borrow to a closure and returns the closure's result. For example, call it as `object.with_foo(|foo| use_foo(foo))`. This can keep an interior-mutability guard, such as one from `Mutex` or `RefCell`, scoped to the closure.

## Readability

- Prefer direct, idiomatic code over clever shortcuts. Use an explicit implementation when it is easier to follow.
- Add enough explicit types for a reader familiar with the codebase to understand inferred types. Prefer annotations on variable declarations over turbofish syntax, especially for generic return types such as `.into()` or `.parse()` and results of complex iterator chains. When turbofish syntax is required, use `_` for type arguments that can remain inferred.
- When matching a `#[non_exhaustive]` enum outside its defining crate, include the required wildcard arm for future variants. List known variants explicitly when their handling matters. Inside the defining crate, prefer exhaustive matching when adding a variant should require reviewing each match. Use `if let` or `let ... else` when only specific variants matter.
- Avoid needless type complexity and indirection.
- Separate logical steps with blank lines so each block carries one idea. Keep related statements together, and put setup, the main step, and cleanup apart from each other.
- Split a function when it mixes distinct jobs or when a reader needs the signature to recall what the body does. Prefer a few focused functions over one long one.

## Iterators and loops

- Use a loop or named intermediate values when they make an iterator or combinator chain easier to understand. Avoid long, complex chains, especially those that mix conditionals with mutations of external state.
- Move long or complex combinator chains out of `for` loop headers into meaningfully named variables. Keep simple expressions such as `for item in items.iter().rev()` inline when their purpose is clear.
- Prefer a `for` loop over `Iterator::for_each` unless there is a clear reason to use the combinator.
- Prefer short combinator chains when they express the logic clearly. Use operations such as `.any()` when they already capture the intended behavior instead of recreating that logic in a loop.

## Comments

- Write for a reader new to the file. Explain the local purpose, flow, and non-obvious relationships. Link to broader design documentation when needed instead of repeating it.
- Add a short `//!` module doc when the module's purpose or boundaries are not obvious from its contents. State what the module owns and does not own, and explain how its main pieces fit together when needed.
- Write `///` doc comments for public APIs and private items whose behavior is not obvious from the signature. State purpose, important behavior, relevant errors, panics, invariants, and usage constraints. Explain connections to surrounding code when they help the reader.
- Use inline comments for what the code cannot explain: reasons for non-obvious choices, invariants across functions, lifetime assumptions, surprising failures or fallbacks, and blocking or async flow. Introduce dense sections with a brief comment explaining their purpose.
- Explain meaningful tradeoffs and why the chosen approach fits better than the alternative.
- Keep comments short by default: one to three lines for a doc comment, one to two inline, up to four for a module doc. Go longer only when an invariant or flow needs the explanation.
- Remove comments that repeat the code without helping the reader understand it.

## Modules and crate layout

- Follow the repository's import style and `rustfmt` configuration. Otherwise, group items from the same module, such as `use foo::bar::{Bar, Baz};`, and import `foo::Foo` separately instead of nesting a path inside braces as in `use foo::{Foo, bar::Bar};`. Avoid unrelated import reformatting.
- Organize modules around a clear responsibility, not one file per function. Keep related types and functions together. Split a file when it contains distinct responsibilities or when moving a cohesive part into its own module makes the code easier to navigate.
- Prefer `foo.rs` with `foo/bar.rs` for child modules instead of `foo/mod.rs` in new code. Follow the repository's existing layout.
- Keep implementation modules private when callers do not need them. Use `pub use` when it gives callers a clearer public path.
- Use the narrowest visibility callers need: keep items private by default, use `pub(super)` or `pub(in path)` for access within a containing module, and use `pub(crate)` when access across the crate is needed. Use `pub` for the intended public API.
- Put reusable code in the library crate when binaries or integration tests need it. Keep `src/lib.rs` focused on declaring modules and exposing the API, and `src/main.rs` on starting the application.

## Dependencies

- Use the standard library or existing dependencies for small, straightforward tasks. Do not add a dependency for trivial functionality.
- Use established, maintained crates for substantial or error-prone functionality instead of reimplementing it.

## Performance and allocations

- Watch for unnecessary allocations, clones, copies, intermediate collections, and conversions. Remove them when the simpler alternative remains clear and idiomatic.
- Optimize when performance matters or the code is on a clear hot path. Do not complicate code for speculative gains.

## Build configuration

- Preserve the existing Cargo compiler-wrapper and build-cache configuration.

## Unsafe Rust

- Prefer a safe design when practical. Use `unsafe` only when the task requires it.
- Document unsafe functions and traits with a `# Safety` section stating the obligations callers or implementers must uphold.
- Explain why each unsafe block and unsafe implementation satisfies its safety obligations in a `SAFETY:` comment. Refer to an existing contract or proof when appropriate. Even a single unsafe operation needs justification; keep the explanation proportional to its obligations.

## Tests

- Add or update relevant tests when behavior changes.
- Test observable behavior rather than implementation details.
- Add tests when they cover meaningful behavior, not just to increase coverage or test count.

## Final check

After writing or changing Rust code:

- Run `cargo fmt --check` and `cargo clippy --all-targets`. If `cargo fmt --check` reports only files you changed, run `cargo fmt`. If it reports files you did not change, leave them alone and mention it in the handoff. Fix clippy issues introduced by the change and report any checks that could not run.
- Review the final diff against the applicable rules in this skill. Fix violations and explain any rule that could not be followed.
