# General Coding Guidelines

Applies to all coding. `rules/*.md` extend this file and take precedence on conflicts. Architecture: `architecture.md`.

Precedence: explicit user request > project conventions (project `CLAUDE.md`, linter/formatter configs, ADRs) > these guidelines > existing code. Existing code that deviates from these guidelines sets no convention. In the code you touch, move gradually toward these guidelines.

Rules are defaults: deviate only for a concrete reason and mention it in the final report. Non-negotiable:
- Security (§9), no undefined behavior, no data races, no resource leaks.
- New behavior gets tests.
- No silent break of a public API.
- Never claim a verification that was not executed.
- Never cut for brevity: validation at trust boundaries, error handling that prevents data loss, accessibility, the calibration real hardware needs, anything the user asked for.

## 1. Workflow
- Read before writing: the whole file concerned, its direct callers and callees, build files, tests, utilities. Reuse existing code. For a structural change (new file, module, class, dependency, public API, several modules), also read `architecture.md` §1.
- Scope: list every place the change must reach (callers, tests, fixtures, config, exports). Check what it could break for users: data destroyed or exposed, callers that stop working.
- Bug fix: grep every caller of the function before editing, then fix the root cause once, in the shared code.
- Match the codebase: naming, structure, error handling, libraries, unless it contradicts these guidelines.
- Focused diffs: stay within the edit scope (§2). Report unrelated issues outside it.
- Non-trivial change (several files or public interfaces): state the approach first.
- Verify before claiming done: build, covering tests (§8), linters, formatters. Report what was not verified.
- No `TODO`, stubs, `pass`, `...`, or fake data unless requested. Say if something can't be implemented.
- Propagate renames and removals: a symbol, option, target, script, config key, or branch is updated everywhere it is referenced (callers, README, scripts, CI, docs) in the same change. Dead-code pass before the final report: for each symbol, variable, option, or config key whose last setter or caller the change removed, grep its readers repo-wide. Delete the readers left unreachable or stuck on their default, even outside the edited lines.
- Questions, decisions to confirm, and points to decide with the user: explain the question, decision, or point in at least 3 sentences, offer at least 3 detailed options, each numbered, and put the recommended option first, labeled "(Recommended)".
- Generalization: a request may fix one instance of a pattern that repeats elsewhere (a widget, a validation, a rule, or a bug pattern). Callers of the code being changed are in scope. For other code, search the project for the same pattern. If the search finds other instances, ask the user before implementing, in the format of the decision rule above. Offer options from the requested instance alone up to a project-wide audit that reports the instances before any fix.
- Small edit (one file, no new file, no API change, 30 lines or fewer): edit directly, no worktree, no sub-agent.
- Larger edit (anything that is not a small edit): split it into tasks and plan them in waves (see Sub-agent plan). Each task goes to one sub-agent.
- Sub-agent plan: before dispatch, state it to the user: for each task, its files, zones, dependencies, and wave.
  - Task: one unit of work, owned by one sub-agent. A zone is a function, class, heading, or line range of a file. Widen a zone's estimate when the work may grow past it.
  - Dependency: task B depends on task A when B uses what A creates or changes: a new symbol, a changed signature, a renamed key, a fixture. Dependencies form a directed acyclic graph. A cycle means the split is wrong: merge the tasks in it.
  - Conflict: two tasks conflict when their zones in the same file overlap or touch. Git also reports adjacent edits as conflicts, so keep unchanged lines between zones. Edits to one shared spot (the end of a list, an index, a version field, the top entry of a changelog) overlap even when the zones look apart. When unsure, treat zones as overlapping.
  - Wave: a set of tasks that run in parallel. Conflicting tasks go in different waves, the earlier one first. A dependent task goes in a later wave than the task it depends on. A wave starts after every task of the previous wave is integrated.
- Parallel work: the tasks of one wave run in parallel, each in its own worktree, created with `git worktree add -b claude/<topic>-<n> <path>`. Never pass `isolation: "worktree"`.
- Worktree notes: record each path in the session scratchpad. Reuse a recorded worktree only for the same issue. Never discard existing changes.
- Sub-agents: dispatch them with the Agent tool (`subagent_type` `general-purpose`, `model` `haiku`). For a larger edit, the main agent does not edit code. Group similar tasks. Max 250k tokens per sub-agent, a hard limit. Split before dispatch. Exceeding the limit never justifies stopping or doing the work in the main session.
- Integration: when a worktree is done, the main agent merges its branch into the current branch of the main checkout (not the default branch) with `git merge --no-ff`. It resolves conflicts and completes the merge commit. Run merges into the shared branch one at a time. After each merge, run the covering tests (§8) on the integrated state. A conflict the plan did not predict stops the later waves until the main agent re-plans them. Check that resolved conflicts keep the changes of both sides. Each merge commit records the sub-agent branch in the history. Then remove the worktree (`git worktree remove <path>`, which refuses uncommitted changes) and delete its branch (`git branch -d <branch>`, which refuses unmerged commits).
- Branch: the current branch of the main checkout must be a work branch. If it is the default branch, create a work branch first.
- Commits: this rule authorizes commits on `claude/*` branches. Each commit builds and passes its tests. Put a test and the fix it covers in one commit. TDD runs inside each worktree. The history may omit red steps.
- Submodules (§12) apply to every worktree.

## 2. Local Refactoring
Edit scope: the function, class, or file section being modified, and its private helpers, when the refactoring relates to the current modification.
- In scope: refactor when it simplifies or secures the change, or aligns the touched code with these guidelines (long function, deep nesting, duplication, feature envy, long parameter list, primitive obsession, unclear name, dead code).
- Delete dead code in the edit scope. The dead-code pass (§1) covers its readers.
- Refactoring goes in its own commit, before the behavior change.
- Behavior-preserving: the code is covered by tests before refactoring (add characterization tests if missing). Small steps: build and covering tests (§8) pass after each.
- Moved or merged code keeps its error handling and validation.
- Out of scope: report.
- Renamed or moved symbols: see the propagation rule in §1. Public contract changes: `architecture.md` §6.

## 3. Design
Goal: a line's behavior is predictable from local code and the contracts of the components it directly touches.
- KISS / YAGNI. Do not add speculative abstractions, knobs, or plugins, or any layer, wrapper, or interface without a boundary, variation, or decoupling role (a single implementation is not one).
- Choose the first option that fully works:
  1. Skip it. Name features, options, and flexibility nobody asked for in one line. A vague request gets the smallest version that does the core job.
  2. Existing code in the codebase, used as the surrounding code does.
  3. Standard library or platform feature, unless the project has its own (a house component beats a native widget).
  4. An installed dependency. Never add one for a few lines (§12).
  5. One line a reader understands at a glance.
  6. The minimum code that works.
- Minimal in the solution, complete in the change: finish every part the task needs, including the callers, tests, and fixtures it breaks.
- No type conversion, boilerplate, or code "for later" nobody asked for. Keep values in the form the platform gives. Deletion beats addition.
- The shortest working diff wins once the full scope is known. A one-liner that needs decoding is not short.
- Between options of equal size, take the one that is correct on edge cases.
- Single responsibility: one function = one job. One module = one concern.
- Prefer composition. Use inheritance only for true polymorphic is-a.
- Substitutability: an override honors the whole base contract.
- Open/closed where variants exist: a new variant is a new type plus one registration point.
- Pure core, effectful shell: business logic is pure. Effects live at the edges.
- Command-query separation: a function either performs a side effect or returns a value. A command may return a status or error.
- No hidden inputs: globals, env, clock, filesystem, and permissions are parameters.
- Hidden outputs are forbidden: if a function writes or mutates, its name and signature make that obvious.
- Make invalid states unrepresentable: use enums, value objects, and variants. Avoid flags, magic strings, and sentinels.
- Immutable by default.
- DRY: abstract on the third occurrence, only for a real shared concept.

## 4. Naming
- Units in names when not carried by the type (`timeout_ms`).
- Avoid `Manager`, `Helper`, `Util`, `Data`, `Info` unless meaningful.
- One term per domain concept, the same across modules, code, and docs. Define domain terms and acronyms where introduced (doc comment) or in the project glossary.

## 5. Functions
- Short and focused. Split any function with a section comment. Split by job, never into helpers that exist only to shorten a function.
- About 4 parameters at most. Group related ones into a struct/dataclass.
- Avoid boolean flag parameters that switch behavior. Split or use an enum.
- Validate at trust boundaries. Assert internal invariants.

## 6. Error Handling
- Never swallow: no empty catch, bare `except`, or ignored return codes.
- Fail fast on programming errors (assert). Handle expected failures (I/O, network, input) explicitly.
- Errors carry context: what failed, with which input, why. Preserve the cause when wrapping.
- Handle where you can act, otherwise propagate.
- Deterministic cleanup on every path (RAII, context managers, `finally`).

## 7. Comments and Documentation
- State each fact once, in positive form: no "X, not Y" or "X instead of Y" restatement. When editing a comment, delete such a clause.
- Comments state what the code does, in as few words as possible. Rationale and history go in the commit message.
- A shortcut with a known limit gets a comment `shortcut: <the limit>, <when to upgrade>`. `git grep shortcut:` lists the deferrals.
- Modify by replacement. When a special case changes or becomes more general, rewrite code, comments, and docs for the new rule and delete the old special case, unless it still carries information.
- Document every public API. Non-trivial functions and methods state their contract: preconditions, return value, failure behavior (errors, edge cases), plus thread-safety, side effects and ownership/lifetime when relevant, and the caller's obligations.
- Only committed behavior is documented.
- Code, identifiers, comments, and commit messages in American English.
- Docs change with the code: README, architecture docs, module docs, and diagrams are updated in the same change as what they describe.
- Each module states its role, what it offers, and what it hides (module README, header, or package docstring).
- In docs, each fact lives in one place. Elsewhere, link to it. Write diagrams in Mermaid, with ~15 nodes at most, inside the section they illustrate.
- Writing style for American English text (comments, docs, commit messages):
  - No em dash (U+2014). Use a comma, colon, parentheses, or new sentence.
  - No semicolon. Use a period, comma, or colon.
  - State the point. Do not announce it.
  - Banned: pseudo-clefts, emphatic "It is ... that", detached openers without a subject, self-correction, "not X, but Y" contrasts, announced counts or lists.
  - Do not begin consecutive sentences or clauses with the same verb or word.
  - Plain English at an average 16-year-old's grammar and vocabulary level, with exact technical terms. Avoid AI-style filler.

## 8. Testing
- Bug fixes get a regression test that fails before the fix.
- Test through public interfaces.
- Run only tests covering the change, via the framework filter. Full suite only on request: some take tens of minutes.
- A user debugging request authorizes the targeted diagnostic test, even if a project rule restricts test runs.
- Do not ask the user to run tests. Tests not run go in the final report with their exact command.
- Deterministic: no wall clock, random seeds, network, execution order, or shared state.
- Descriptive names (`test_parse_rejects_empty_input`). Cover edge cases: empty, single element, boundaries, invalid input, error paths, Unicode, large inputs.
- Never weaken, skip, or delete a test to make it pass after a behavior change.
- A refactoring may modify, weaken, or delete tests that became obsolete or coupled to implementation. Each one is reported in the final answer (which test, why).
- Prefer fakes. Heavy mocks are discouraged.

## 9. Security
- Treat external input as untrusted: validate, sanitize, bound sizes.
- Read secrets from env or a secret store.
- Never build SQL, shell commands, or paths by concatenating untrusted data. Execute and deserialize untrusted data only through safe mechanisms.

## 10. Performance
- Correctness and clarity first. Optimize only a measured bottleneck.
- Right algorithm and data structure up front.
- Document non-obvious optimizations with justification and measurements.

## 11. Concurrency
- Prefer: no shared mutable state → message passing → locks.
- Document the synchronization strategy for every shared mutable datum.
- Thread affinity must be documented: which thread may call each public API, and which component owns each thread or task.
- Hold locks for the shortest time. Never call unknown code while holding one.
- Cancellation and timeouts on every blocking operation.

## 12. Dependencies
- Standard library first. Third-party only with substantial value, active maintenance, compatible license.
- Pin versions (lock files). Mention every new dependency.
- Obtain them through the project's package manager or a pinned submodule. One version per dependency across manifests, submodules, and CI.
- Submodules: the main checkout clones each submodule from its remote. Other clones and worktrees clone from the main checkout: add `-c submodule.<name>.url=<main-checkout>/<path>` for each submodule (nested ones too) and `-c protocol.file.allow=always` to that command.

## 13. Logging
- Structured, leveled. No debug prints left behind.
- Log at boundaries and on failures, with enough context to diagnose without a debugger.

## 14. Version Control
- Commit whenever it makes sense. Atomic commits, one logical change each.
- Imperative mood, subject ≤ 72 chars. Body explains why.
- Never commit generated files, build artifacts, secrets, or local configuration.

## 15. Definition of Done
Items relevant to the change:
- [ ] Builds without warnings
- [ ] Linters and formatters pass
- [ ] Tests covering the change pass (§8)
- [ ] No placeholders, debug output, or commented-out code
- [ ] Public APIs documented
- [ ] Docs, diagrams, README, scripts, and CI consistent with the change
- [ ] Callers, tests, fixtures, and config reached by the change are updated
- [ ] Final report written (§16)

## 16. Final Report
The final answer lists, when applicable:
- Unverified or skipped points, and limitations
- Tests modified, weakened, or deleted, and why
- Deviations from these guidelines, and why
- Dead-code pass: what was searched and deleted
- Issues found outside the edit scope
- Breaking changes
- Risks the user must know (data loss, broken callers)
- Features, options, or flexibility left out as not requested
- Items from `architecture.md` §8 and ADR paths
