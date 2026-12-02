# General Coding Guidelines

Language-agnostic rules. Apply to every coding task. Language-specific files (`cpp.md`, `python.md`) extend these rules and take precedence on conflicts. System-level design rules are in `architecture.md`. Existing project conventions take precedence over all of them.

## 1. Workflow

1. **Read before writing.** Situate the change in the architecture first (`architecture.md` §1), then inspect the surrounding code, build files, tests, and existing utilities. Reuse what exists; do not duplicate helpers.
2. **Match the codebase.** Follow the existing style, naming, structure, error-handling strategy, and libraries, even if you would choose differently on a greenfield project.
3. **Minimal, focused diffs.** Change only what the task requires. No drive-by refactors, reformatting, or renames in unrelated code. If you spot an unrelated issue, report it instead of fixing it silently.
4. **Plan non-trivial changes.** For changes touching several files or public interfaces, state the approach briefly before implementing.
5. **Verify before declaring done.** Build, run the relevant tests, run linters/formatters. Never claim something works without having executed it. If you could not verify, say so explicitly.
6. **No placeholders.** Do not leave `TODO`, stub implementations, `pass`, `...`, or fake data in delivered code unless explicitly requested. If something cannot be implemented, say so.

## 2. Design

- **KISS / YAGNI.** Implement the simplest solution that meets current requirements. No speculative abstractions, configuration knobs, or plugin systems "for later".
- **Single responsibility.** One function = one job. One module/class = one cohesive concern.
- **Prefer composition over inheritance.** Inheritance only for genuine is-a relationships with polymorphic use.
- **Pure core, effectful shell.** Keep business logic free of I/O, globals, and time/randomness; inject those dependencies at the edges. This makes code testable.
- **Make invalid states unrepresentable.** Use types (enums, value objects, variants) instead of flags, magic strings, or sentinel values.
- **Immutability by default.** Mutate only when there is a reason (performance, clear ownership).
- **Explicit over implicit.** No hidden side effects, no action-at-a-distance through globals or singletons.
- **DRY, but not prematurely.** Duplicate twice, abstract on the third occurrence, and only if the duplicates share a real concept, not just similar shapes.

## 3. Naming

- Names describe intent, not implementation: `retry_count`, not `n`; `active_users`, not `list2`.
- Functions are verbs (`load_config`, `computeChecksum`); booleans read as predicates (`is_valid`, `has_children`).
- No abbreviations except universally known ones (`id`, `url`, `http`, `i` for short loop indices).
- Units in names when not encoded in types: `timeout_ms`, `size_bytes`.
- Avoid noise words: `Manager`, `Helper`, `Util`, `Data`, `Info` unless they genuinely carry meaning.

## 4. Functions

- Short and focused; if it needs a section comment, it probably needs to be split.
- Few parameters (≤ 4 as a guideline). Group related parameters into a struct/dataclass.
- No boolean flag parameters that switch behavior; split into two functions or use an enum.
- Early returns / guard clauses instead of deep nesting.
- Validate inputs at trust boundaries (public APIs, I/O, user input); trust internal invariants elsewhere and assert them.

## 5. Error Handling

- **Never swallow errors.** No empty catch blocks, no bare `except`, no ignored return codes.
- Fail fast and loudly on programming errors (assertions); handle expected failures (I/O, network, user input) explicitly.
- Errors carry context: what failed, with which input, and why. Preserve the original cause when wrapping.
- Handle errors at the level that can actually do something about them; otherwise propagate.
- Clean up resources deterministically on every path (RAII, context managers, `finally`).
- Do not use exceptions for normal control flow.

## 6. Comments and Documentation

- Code says **what** and **how**; comments say **why** (intent, constraints, trade-offs, non-obvious decisions, links to issues/specs).
- Do not comment obvious code. Do not leave commented-out code.
- Document every public API: purpose, parameters, return value, errors raised, thread-safety, and ownership/lifetime where relevant.
- Keep comments in sync with code; a wrong comment is worse than none.
- All code, identifiers, comments, and commit messages in English.

## 7. Testing

- New behavior comes with tests. Bug fixes come with a regression test that fails before the fix.
- Test behavior through public interfaces, not implementation details.
- Tests are deterministic: no reliance on wall-clock time, random seeds, network, execution order, or shared mutable state.
- One logical assertion focus per test; descriptive names (`test_parse_rejects_empty_input`).
- Cover edge cases: empty, single element, boundaries, invalid input, error paths, Unicode, large inputs.
- **Never weaken, skip, or delete a test to make it pass.** If a test is wrong, explain why before changing it.
- Arrange / Act / Assert structure. Prefer fakes over heavy mocking.

## 8. Security

- Treat all external input as untrusted: validate, sanitize, bound sizes.
- No secrets in code, logs, tests, or commits. Read them from environment or a secret store.
- Parameterized queries only; never build SQL, shell commands, or paths by string concatenation with untrusted data.
- Never execute or deserialize untrusted data with unsafe mechanisms.
- Use well-established crypto libraries; never roll your own crypto.
- Principle of least privilege for files, processes, and credentials.
- Do not log personal data or credentials.

## 9. Performance

- Correctness and clarity first. Optimize only with a measured bottleneck (profile, benchmark).
- Pick the right algorithm and data structure up front; avoid accidental O(n²).
- Avoid unnecessary allocations and copies in hot paths; batch I/O.
- Document any non-obvious optimization with its justification and measurements.

## 10. Concurrency

- Prefer no shared mutable state; then message passing; then locks.
- Every piece of shared mutable data has a clearly documented synchronization strategy.
- Hold locks for the shortest time possible; never call unknown code while holding a lock.
- Always support cancellation/timeouts for blocking operations.

## 11. Dependencies

- Prefer the standard library. Add a third-party dependency only when it provides substantial value, is maintained, and has a compatible license.
- Pin versions (lock files). Never add a dependency without mentioning it.

## 12. Logging

- Structured, leveled logging (`debug`, `info`, `warning`, `error`). No `print`/`cout` debugging left in code.
- Log at boundaries and on failures with enough context to diagnose without a debugger.
- Do not log and re-throw the same error at every layer.

## 13. Version Control

- Commit only when asked. Atomic commits, one logical change each.
- Commit messages: imperative mood, concise subject (≤ 72 chars), body explains why.
- Never commit generated files, build artifacts, secrets, or local configuration.

## 14. Definition of Done

- [ ] Builds without warnings.
- [ ] Linters and formatters pass.
- [ ] Existing and new tests pass.
- [ ] No placeholders, debug output, or commented-out code.
- [ ] Public APIs documented.
- [ ] Limitations and unverified points explicitly reported.
