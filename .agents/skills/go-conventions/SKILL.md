---
name: go-conventions
description: Apply these Go conventions when writing, reviewing, or changing Go code.
---

# Go conventions

Write clear, idiomatic Go. Repository instructions take precedence.

## Structure and dependencies

- Give each package one job and a specific name, never `util`, `common`, or `helpers`. Group related types and functions; split files by concept, not line count.
- Keep `main` limited to signals and exit status; put setup, execution, and cleanup in `run(ctx context.Context) error`.
- Prefer concrete types. Define small interfaces (one or two methods) in the consuming package only for current needs.
- Prefer duplication across callers over a vague helper; extract shared abstractions only on the fourth truly identical occurrence.
- Prefer the standard library (including `net/http`) and existing dependencies; add new dependencies only when their value justifies the cost.

## Modern Go and performance

- Respect the Go version in `go.mod` and prefer its standard library APIs over manual loops or helpers (`slices.Backward`, `slices.Contains`, `slices.Clone`, `maps.Keys`, `strings.SplitSeq`, `cmp.Or`, `min`/`max`, `for i := range n`).
- Consume stdlib iterators when ranging, but keep returning plain slices from your own functions unless lazy streaming or avoiding large allocations is a real requirement.
- Pre-size slices and maps (`make(..., 0, n)` / `make(..., n)`) when size is known, and use `strings.Builder` instead of `+` in loops.

## Concurrency, ownership, and errors

- Put `context.Context` first, never in a struct. Keep context creation, lifetime, and cancellation ownership explicit across callers and helpers.
- Every goroutine needs an owner that stops it and waits for it to exit. Keep error handling and resource ownership visible in the caller.
- Bound goroutine fan-out with a worker pool, buffered semaphore channel, or `errgroup.SetLimit` instead of spawning one goroutine per item on unbounded inputs.
- Keep `defer` out of loops by extracting the iteration body into a helper so files, locks, and other resources release every iteration.
- Give errors operation and resource context, wrap causes with `%w`, and inspect with `errors.Is` or `errors.As` (never string matching). Keep secrets out of errors and logs.
- Use sentinel errors when callers only need to recognize a failure, and typed errors when they need structured details. Repeated wording alone does not justify a type.
- Use `log/slog`. Log an error once at the handling boundary; never both log and return it. Best-effort cleanup and non-fatal background work may log and continue when safe.

## HTTP and configuration

- Reuse a configured `*http.Client` with explicit timeouts instead of `http.DefaultClient` or per-request clients, pass `ctx` via `http.NewRequestWithContext`, always close `resp.Body`, and cap untrusted body reads with `io.LimitReader` or `http.MaxBytesReader`.
- Use named handlers and keep route setup focused on mapping paths to handlers. Version endpoints (including health, metrics, and admin routes) with prefixes like `/v1`, unless the repo or platform expects root probes such as `/healthz` or `/metrics`.
- Load and validate config once at startup (prefer env vars) and pass typed values. Keep `os.Getenv` and raw config lookups out of application logic.
- Configure deployment-specific addresses, ports, timeouts, limits, upstream URLs, and feature flags. Hardcode only true program constants.

## Readability

- Write direct code, shallow control flow, and concise names that read clearly at the call site.
- Keep related names consistent, make real differences visible, and state naming objections in one line so the user can decide.
- Put blank lines between logical stages (setup, validation, main work, cleanup) so each block holds one idea.
- Return values explicitly instead of using naked returns in multi-line functions, and break dense conditions or nested calls into named intermediate variables.
- Extract cohesive details from a long function into a helper only when they obscure the flow.
- Aim for ~100 columns without fighting `gofmt` or clarity.
- Use a named options struct with named fields when related arguments make signatures long or positional calls unclear; keep `ctx` separate and first, and never add a struct solely for line length.

## Comments

- Give exported identifiers concise doc comments starting with their names.
- Give private functions a brief comment unless their name and signature make what they do immediately obvious.
- In multi-step functions (>40 lines), add one brief phase comment per logical stage to show the flow.
- Keep inline comments for non-obvious why, invariants, and failure behavior; never narrate individual statements.
- On request wrappers and forwarding (`http.HandlerFunc`, `ReverseProxy`, clones, flushers), comment where the request enters, what changes, and which target receives it next.

## Verification

- Match each unit test file to one primary source file (`abc.go` to `abc_test.go`), covering success, failure, boundary, and concurrency cases. Never split into scenario files like `abc_errors_test.go` or `abc_limits_test.go`; dependencies or test doubles do not change ownership.
- Put multi-component tests in `<flow>_integration_test.go`, one file per complete flow (e.g., `auth_integration_test.go`), grouped by verified behavior. A real DB or HTTP server alone does not make a single-file test an integration flow.
- Keep fixtures and helpers with their owning tests. Share helpers within the same package, but do not create per-scenario or per-dependency helper files. Keep splits required by build tags or package boundaries, and explain any other exception.
- Before finishing test changes, check the affected package for scattered unit tests; when reorganizing, preserve coverage and behavior, avoid unrelated edits, and run affected tests.
- Write tests only for high-damage paths (data loss, corruption, security, auth, irreversible state, silent failures) and genuinely tricky logic (concurrency, subtle invariants, complex parsing or state machines, non-obvious edge cases). For concurrency, cover cancellation, shutdown, and bounded resource use. Start narrow.
- Skip unit tests for straightforward logic, simple conditionals, obvious error propagation, glue or CRUD code, and behavior already covered by integration tests or clear by inspection. Never test just to cover changed files, lines, or branches.
- Name test cases and subtests clearly. Add a brief description above a test function when the name alone is not enough, and keep comments out of test bodies and table cases unless non-obvious setup or assertions need them.
- Run `gofmt -w` on changed Go files and `golangci-lint` on affected packages when available (using repo versions and settings), fix in-scope findings, inspect auto fixes, and repeat checks if code changed.
- Confirm `gofmt -l` lists no changed files before finishing, and never apply fixes in read-only reviews.
- If CI exists, check whether it runs `gofmt`, `go vet ./...`, `staticcheck ./...`, and `go test -race ./...`. Never edit CI unless asked, and report failed or unavailable checks; reading code is not verification.

Review your final diff against these rules. Fix violations before finishing, and explain any rule you could not follow.
