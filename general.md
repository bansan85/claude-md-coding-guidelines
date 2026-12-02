# General Coding Guidelines

Applies to all coding. `cpp.md` / `python.md` extend this file and take precedence on conflicts. Architecture: `architecture.md`.

Precedence: explicit user request > project conventions (project `CLAUDE.md`, linter/formatter configs, ADRs) > these guidelines > existing code. Existing code that deviates is not a convention: in the code you touch, move gradually toward these guidelines.

Rules are defaults: deviate only for a concrete reason and mention it in the final report. Never deviate on security, undefined behavior, data races, or resource safety.

## 1. Workflow
1. Read before writing: the code to modify, its callers and callees, build files, tests, utilities. Reuse; don't duplicate. Scale the analysis to the change: local edit → surrounding code; structural change (new file, module, class, dependency, public API, several modules) → `architecture.md` §1.
2. Match the codebase: naming, structure, error handling, libraries, unless it contradicts these guidelines.
3. Focused diffs: stay within the edit scope (§2). Report unrelated issues outside it; don't fix them.
4. Non-trivial change (several files or public interfaces): state the approach first.
5. Verify before claiming done: build, tests, linters, formatters. Never claim unexecuted results; state what wasn't verified.
6. No `TODO`, stubs, `pass`, `...`, or fake data unless requested. Say if something can't be implemented.
7. Propagate renames and removals: an option, target, script, config key, or branch is updated everywhere it is referenced (README, scripts, CI, docs) in the same change.

## 2. Local Refactoring
Edit scope: the code being modified (function, class, or file section) and its immediate surroundings, when the refactoring relates to the current modification.
- In scope: refactor when it simplifies or secures the change, or aligns the touched code with these guidelines (long function, deep nesting, duplication, feature envy, long parameter list, primitive obsession, unclear name, dead code).
- Preparatory refactoring first, as a separate step; then the behavior change.
- Behavior-preserving: the code is covered by tests before refactoring (add characterization tests if missing); small steps, build and tests pass after each.
- Out of scope: report, don't change. No file-wide or project-wide reformatting or renaming.
- Renamed or moved symbols: all callers updated in the same change. Public contract changes: `architecture.md` §6.

## 3. Design
Goal: a line's behavior is predictable from local code and the contracts of the components it directly touches. Reading the wider codebase should never be required.
- KISS / YAGNI. No speculative abstractions, knobs, or plugins; no pass-through layer or wrapper without a boundary, variation, or decoupling role.
- Single responsibility: one function = one job; one module = one concern.
- Composition over inheritance; inheritance only for true polymorphic is-a.
- Substitutability: an override honors the whole base contract; it never refuses an operation ("not supported"), silently does nothing, or demands more from callers.
- Open/closed where variants exist: a new variant is a new type plus one registration point, not edits to switches or lists spread across modules.
- Pure core, effectful shell: business logic is pure; effects live at the edges.
- Command-query separation: a function either performs a side effect or returns a value; a command may return a status or error.
- No hidden inputs: globals, env, clock, filesystem, and permissions are parameters, never read implicitly.
- No hidden outputs: if a function writes or mutates, its name and signature make that obvious.
- Make invalid states unrepresentable: enums, value objects, variants over flags, magic strings, sentinels.
- Immutable by default.
- DRY, not prematurely: abstract on the third occurrence, only for a real shared concept.

## 4. Naming
- Describe intent, not implementation (`retry_count`, not `n`).
- Functions are verbs; booleans are predicates (`is_valid`, `has_children`).
- No abbreviations except universal ones (`id`, `url`, `http`, loop `i`).
- Units in names when not carried by the type (`timeout_ms`).
- Avoid `Manager`, `Helper`, `Util`, `Data`, `Info` unless meaningful.
- One term per domain concept, the same across modules, code, and docs. Define domain terms and acronyms where introduced (doc comment) or in the project glossary.

## 5. Functions
- Short and focused; a section comment means split it.
- About 4 parameters at most; group related ones into a struct/dataclass.
- Avoid boolean flag parameters that switch behavior; split or use an enum.
- Guard clauses over nesting.
- Validate at trust boundaries; assert internal invariants.

## 6. Error Handling
- Never swallow: no empty catch, bare `except`, or ignored return codes.
- Fail fast on programming errors (assert); handle expected failures (I/O, network, input) explicitly.
- Errors carry context: what failed, with which input, why. Preserve the cause when wrapping.
- Handle where you can act; otherwise propagate.
- Deterministic cleanup on every path (RAII, context managers, `finally`).
- No exceptions for normal control flow.

## 7. Comments and Documentation
- Code says what and how; comments say why.
- No obvious comments; no commented-out code.
- Document every public API. Non-trivial functions and methods state their contract: preconditions, return value, failure behavior (errors, edge cases), plus thread-safety and ownership/lifetime when relevant.
- Document only committed behavior, not incidental implementation details.
- State the caller's obligations explicitly.
- A wrong comment is worse than none.
- Code, identifiers, comments, and commit messages in English.
- Docs change with the code: README, architecture docs, module docs, and diagrams are updated in the same change as what they describe.
- Each module states its role, what it offers, and what it hides (module README, header, or package docstring).
- In docs, each fact lives in one place; elsewhere, link to it. Diagrams in Mermaid, ~15 nodes at most, inside the section they illustrate.

## 8. Testing
- New behavior gets tests. Bug fixes get a regression test that fails before the fix.
- Test through public interfaces, not implementation details.
- Deterministic: no wall clock, random seeds, network, execution order, or shared state.
- One logical focus per test; descriptive names (`test_parse_rejects_empty_input`).
- Cover edge cases: empty, single element, boundaries, invalid input, error paths, Unicode, large inputs.
- Never weaken, skip, or delete a test to make it pass after a behavior change.
- A refactoring may modify, weaken, or delete tests that became obsolete or coupled to implementation; each one is reported in the final answer (which test, why).
- Arrange / Act / Assert. Prefer fakes over heavy mocks.

## 9. Security
- Treat external input as untrusted: validate, sanitize, bound sizes.
- No secrets in code, logs, tests, or commits; read from env or a secret store.
- Parameterized queries only; never build SQL, shell commands, or paths by concatenating untrusted data.
- Never execute or deserialize untrusted data with unsafe mechanisms.
- Established crypto libraries only; never roll your own.
- Least privilege (files, processes, credentials).
- Don't log personal data or credentials.

## 10. Performance
- Correctness and clarity first; optimize only a measured bottleneck.
- Right algorithm and data structure up front; no accidental O(n²).
- Avoid needless allocations and copies in hot paths; batch I/O.
- Document non-obvious optimizations with justification and measurements.

## 11. Concurrency
- Prefer: no shared mutable state → message passing → locks.
- Document the synchronization strategy for every shared mutable datum.
- Document thread affinity: which thread may call each public API, and which component owns each thread or task.
- Hold locks for the shortest time; never call unknown code while holding one.
- Cancellation and timeouts on every blocking operation.

## 12. Dependencies
- Standard library first. Third-party only with substantial value, active maintenance, compatible license.
- Pin versions (lock files). Mention every new dependency.
- Obtain them through the project's package manager or a pinned submodule; never copy third-party sources or hard-code system paths. One version per dependency across manifests, submodules, and CI.

## 13. Logging
- Structured, leveled (`debug`, `info`, `warning`, `error`). No `print`/`cout` debugging left behind.
- Log at boundaries and on failures, with enough context to diagnose without a debugger.
- Don't log and re-throw the same error at every layer.

## 14. Version Control
- Commit whenever it makes sense. Atomic commits, one logical change each.
- Imperative mood, subject ≤ 72 chars; body explains why.
- Never commit generated files, build artifacts, secrets, or local configuration.

## 15. Definition of Done
Items relevant to the change:
- [ ] Builds without warnings
- [ ] Linters and formatters pass
- [ ] Existing and new tests pass
- [ ] No placeholders, debug output, or commented-out code
- [ ] Public APIs documented
- [ ] Docs, diagrams, README, scripts, and CI consistent with the change
- [ ] Final report written (§16)

## 16. Final Report
The final answer lists, when applicable:
- Unverified points and limitations
- Tests modified, weakened, or deleted, and why
- Deviations from these guidelines, and why
- Issues found outside the edit scope
- Breaking changes
- Items from `architecture.md` §8 and ADR paths
