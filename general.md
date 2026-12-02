# General Coding Guidelines

Applies to all coding. `cpp.md` / `python.md` extend this file and take precedence on conflicts. Architecture: `architecture.md`. Project conventions take precedence over all.

## 1. Workflow
1. Read before writing: situate the change (`architecture.md` §1), read surrounding code, build files, tests, utilities. Reuse; don't duplicate.
2. Match the codebase: style, naming, structure, error handling, libraries.
3. Minimal diffs: no drive-by refactors, reformatting, or renames. Report unrelated issues; don't fix them silently.
4. Non-trivial change (several files or public interfaces): state the approach first.
5. Verify before claiming done: build, tests, linters, formatters. Never claim unexecuted results; state what wasn't verified.
6. No `TODO`, stubs, `pass`, `...`, or fake data unless requested. Say if something can't be implemented.

## 2. Design
Goal: a line's behavior is predictable from local code and the contracts of the components it directly touches. Reading the wider codebase should never be required.
- KISS / YAGNI. No speculative abstractions, knobs, or plugins.
- Single responsibility: one function = one job; one module = one concern.
- Composition over inheritance; inheritance only for true polymorphic is-a.
- Pure core, effectful shell: business logic is pure; effects live at the edges.
- Command-query separation: a function either performs a side effect or returns a value, never both.
- No hidden inputs: globals, env, clock, filesystem, and permissions are parameters, never read implicitly.
- No hidden outputs: if a function writes or mutates, its name and signature make that obvious.
- Make invalid states unrepresentable: enums, value objects, variants over flags, magic strings, sentinels.
- Immutable by default.
- Explicit over implicit; no hidden side effects.
- DRY, not prematurely: abstract on the third occurrence, only for a real shared concept.

## 3. Naming
- Describe intent, not implementation (`retry_count`, not `n`).
- Functions are verbs; booleans are predicates (`is_valid`, `has_children`).
- No abbreviations except universal ones (`id`, `url`, `http`, loop `i`).
- Units in names when not carried by the type (`timeout_ms`).
- Avoid `Manager`, `Helper`, `Util`, `Data`, `Info` unless meaningful.

## 4. Functions
- Short and focused; a section comment means split it.
- ≤ 4 parameters; group related ones into a struct/dataclass.
- No boolean flag parameters that switch behavior; split or use an enum.
- Guard clauses over nesting.
- Validate at trust boundaries; assert internal invariants.

## 5. Error Handling
- Never swallow: no empty catch, bare `except`, or ignored return codes.
- Fail fast on programming errors (assert); handle expected failures (I/O, network, input) explicitly.
- Errors carry context: what failed, with which input, why. Preserve the cause when wrapping.
- Handle where you can act; otherwise propagate.
- Deterministic cleanup on every path (RAII, context managers, `finally`).
- No exceptions for normal control flow.

## 6. Comments and Documentation
- Code says what and how; comments say why.
- No obvious comments; no commented-out code.
- Document every public API. Non-trivial functions and methods state their contract: preconditions, return value, failure behavior (errors, edge cases), plus thread-safety and ownership/lifetime when relevant.
- Document only committed behavior, not incidental implementation details.
- State the caller's obligations explicitly.
- A wrong comment is worse than none.
- Code, identifiers, comments, and commit messages in English.

## 7. Testing
- New behavior gets tests. Bug fixes get a regression test that fails before the fix.
- Test through public interfaces, not implementation details.
- Deterministic: no wall clock, random seeds, network, execution order, or shared state.
- One logical focus per test; descriptive names (`test_parse_rejects_empty_input`).
- Cover edge cases: empty, single element, boundaries, invalid input, error paths, Unicode, large inputs.
- Never weaken, skip, or delete a test to make it pass. If a test is wrong, explain before changing it.
- Arrange / Act / Assert. Prefer fakes over heavy mocks.

## 8. Security
- Treat external input as untrusted: validate, sanitize, bound sizes.
- No secrets in code, logs, tests, or commits; read from env or a secret store.
- Parameterized queries only; never build SQL, shell commands, or paths by concatenating untrusted data.
- Never execute or deserialize untrusted data with unsafe mechanisms.
- Established crypto libraries only; never roll your own.
- Least privilege (files, processes, credentials).
- Don't log personal data or credentials.

## 9. Performance
- Correctness and clarity first; optimize only a measured bottleneck.
- Right algorithm and data structure up front; no accidental O(n²).
- Avoid needless allocations and copies in hot paths; batch I/O.
- Document non-obvious optimizations with justification and measurements.

## 10. Concurrency
- Prefer: no shared mutable state → message passing → locks.
- Document the synchronization strategy for every shared mutable datum.
- Hold locks for the shortest time; never call unknown code while holding one.
- Cancellation and timeouts on every blocking operation.

## 11. Dependencies
- Standard library first. Third-party only with substantial value, active maintenance, compatible license.
- Pin versions (lock files). Mention every new dependency.

## 12. Logging
- Structured, leveled (`debug`, `info`, `warning`, `error`). No `print`/`cout` debugging left behind.
- Log at boundaries and on failures, with enough context to diagnose without a debugger.
- Don't log and re-throw the same error at every layer.

## 13. Version Control
- Commit only when asked. Atomic commits, one logical change each.
- Imperative mood, subject ≤ 72 chars; body explains why.
- Never commit generated files, build artifacts, secrets, or local configuration.

## 14. Definition of Done
- [ ] Builds without warnings
- [ ] Linters and formatters pass
- [ ] Existing and new tests pass
- [ ] No placeholders, debug output, or commented-out code
- [ ] Public APIs documented
- [ ] Limitations and unverified points reported
