# Architecture Guidelines

Rules for designing and editing code at the system level: where code goes, how modules depend on each other, and how to change an existing codebase without degrading its structure. Read this before any edit that adds a file, module, class, dependency, or public API, or that touches more than one module. Existing project architecture takes precedence over these guidelines; if it is inadequate for the task, raise it (see §9) rather than silently diverging.

## 1. Before Editing: Build an Architectural Map

Do not edit code you have not situated in the architecture. Before the first edit:

1. **Identify the structure.** Top-level layout, modules/packages/libraries, build targets, entry points (main, CLI, services, handlers), and the composition root (where objects are wired together).
2. **Identify the architectural style** in use: layered, hexagonal (ports & adapters), clean architecture, modular monolith, pipeline, plugin-based, MVC, event-driven, etc. Look for existing documentation (`ARCHITECTURE.md`, `docs/adr/`, README) first.
3. **Trace the data flow** for the feature you are changing: input → validation → domain logic → persistence/output. Note which module owns each piece of data.
4. **Map the dependency graph** of the modules involved: who depends on whom, which direction is allowed, and which boundaries exist (layers, libraries, processes, network).
5. **Find the existing patterns** for the same kind of change (how other endpoints, commands, parsers, or repositories are implemented) and replicate them.
6. **Run an impact analysis**: list every caller of the code you will change, every public API, serialized format, database schema, config key, CLI flag, or wire protocol affected, and every test covering the area.

For a non-trivial change, state in a few lines: the modules touched, where the new code will live and why, and the impact on public interfaces. Then implement.

## 2. Core Principles

- **Dependency rule.** Dependencies point toward stable, abstract, high-level policy (the domain). The domain depends on nothing infrastructural: no framework, database, network, filesystem, UI, or clock imports in domain code.
- **No cycles.** Module/package/library dependencies form a DAG. Never introduce a cycle; if one is needed, the design is wrong. Break it by extracting the shared concept or inverting the dependency through an interface.
- **High cohesion, low coupling.** Things that change together live together. Modules communicate through narrow, explicit interfaces.
- **Boundaries own their interfaces.** A module exposes a small public API and hides everything else. Other modules never reach into its internals (private files, internal classes, its database tables).
- **Single owner per piece of data.** Each entity or table has exactly one owning module that is allowed to mutate it. Others go through its API.
- **Side effects at the edges.** I/O, time, randomness, environment, and global state live in adapters at the boundary. The core is deterministic and testable without mocks.
- **Dependency inversion at boundaries.** The core defines the interfaces it needs (ports); infrastructure implements them (adapters). Wire concrete implementations only in the composition root.
- **Explicit dependencies.** Pass collaborators through constructors/parameters. No service locators, hidden singletons, or global registries for new code.
- **Stable abstractions.** The more modules depend on something, the more stable and abstract it must be. Volatile, concrete code sits at the leaves.
- **Organize by feature/domain first**, by technical layer second, unless the project already does otherwise. A feature's code should be findable in one place.

## 3. Deciding Where New Code Goes

Ask, in order:

1. **Does it already exist?** Search for an existing function, type, or module doing the same thing. Extend or reuse it.
2. **Which domain concept does it belong to?** Put it in that module. If it spans several, it probably belongs to the one that owns the data it mutates.
3. **Which layer?**
   - Business rules, invariants, calculations → domain/core.
   - Orchestration of a use case (load, call domain, save, emit) → application/service layer.
   - Talking to the outside world (DB, HTTP, files, hardware, third-party SDK) → infrastructure/adapter layer.
   - Parsing user input and formatting output → interface/presentation layer (CLI, API handler, UI).
   - Wiring and configuration → composition root / entry point.
4. **Does it introduce a new dependency direction?** If the new code makes module A depend on module B, check that A → B is allowed. If not, introduce an interface owned by A and implemented on B's side.
5. **Is a new module justified?** Create one only for a cohesive concept with its own public API and at least one clear consumer. Never create `utils`, `helpers`, `common`, or `misc` dumping grounds; name modules after what they do (`checksum`, `retry`, `time_format`).

## 4. Editing Existing Code

- **Respect the existing architecture**, even if imperfect. Consistency beats local perfection. Do not introduce a second pattern for something the codebase already solves one way.
- **"Make the change easy, then make the easy change."** If the current structure makes the change awkward, first do a behavior-preserving preparatory refactoring (with tests passing), then implement the feature. Keep the two as separate, identifiable steps (separate commits when committing).
- **Incremental steps.** Each step compiles and passes tests. No big-bang rewrites. For large replacements, use the strangler pattern: introduce the new path alongside the old, migrate callers, then delete the old path.
- **Follow every caller.** When changing a signature or behavior, update all call sites in the same change. Never leave the codebase in a state where some callers use old semantics.
- **Delete dead code** created by your change (unused functions, flags, branches, files). Do not leave parallel implementations behind.
- **Do not leak abstractions.** A change in one adapter (e.g., switching DB driver) must not require changes in the domain. If it does, fix the boundary.
- **Avoid shotgun surgery.** If one conceptual change requires edits in many unrelated places, consider whether the concept should be centralized, and mention it.
- **Keep the scope.** Architectural improvements outside the task are proposed, not performed.

## 5. Interfaces and Contracts

- Design interfaces from the consumer's point of view: minimal, intention-revealing, hard to misuse.
- Interfaces take and return domain types, not infrastructure types (no ORM rows, HTTP requests, or SDK objects crossing into the core).
- Document contracts: preconditions, postconditions, error behavior, thread-safety, ownership/lifetime, idempotency, and performance characteristics when relevant.
- Prefer few coarse-grained calls across expensive boundaries (process, network) and fine-grained calls within a module.
- Validate and translate data exactly once, at the boundary where it enters the system (parse, don't validate repeatedly).

## 6. Compatibility and Evolution

Treat as public anything consumed outside the module: exported APIs, CLI flags, config keys, environment variables, file formats, database schemas, network protocols, message/event schemas, and (for C++) the ABI of shared libraries.

- **Never break a public contract silently.** Identify breaking changes explicitly and report them.
- Prefer additive changes: new optional parameters, new fields with defaults, new endpoints/functions.
- To remove or change behavior: deprecate (with warning and replacement), migrate callers, then remove in a later version.
- Data formats and schemas are versioned. Every schema change ships with a migration and is backward compatible with data already stored. Readers tolerate unknown fields where the format allows it.
- Follow semantic versioning for libraries.

## 7. Cross-Cutting Concerns

Each concern has one strategy for the whole project. Find and follow it; do not invent a new one locally.

- **Errors:** which layer raises, which translates, which reports. Infrastructure errors are translated into domain/application errors at the boundary; the presentation layer turns them into user-facing messages or status codes.
- **Configuration:** loaded and validated once at startup in the composition root, then passed down as typed objects. No configuration reads deep inside the code.
- **Logging/observability:** at boundaries and use-case level, with correlation context. The domain does not log unless the project does so.
- **Transactions and consistency:** defined at the use-case (application) level, not inside domain objects or deep in repositories.
- **Concurrency model:** threads, async, processes, actors. Identify which one the project uses and which code is allowed to run concurrently. Do not introduce a second model.
- **Security boundaries:** authentication and authorization at the entry layer; input validation at trust boundaries; secrets handled only by infrastructure.

## 8. Anti-Patterns to Avoid (and Flag When Found)

- God class/module accumulating unrelated responsibilities.
- Cyclic dependencies between modules or packages.
- Domain code importing framework, DB, HTTP, or UI code.
- Layer skipping (presentation calling the database directly) when layers exist.
- `utils`/`common` grab-bags; shared "base" modules everything depends on.
- Anemic APIs exposing internal state that others manipulate (feature envy).
- Duplicated sources of truth for the same data or configuration.
- Speculative generality: interfaces with a single implementation and no test or planned need, unless they mark an architectural boundary.
- Global mutable state and singletons used for dependency access.
- Boolean/config flags that fork the code into parallel implementations.

## 9. When to Stop and Ask

Pause and propose (with the trade-offs) instead of proceeding when the change requires:

- Creating a new top-level module, library, service, or layer.
- Adding a third-party dependency.
- Changing a public API, data format, schema, protocol, or ABI in a breaking way.
- Introducing a new pattern, framework, or concurrency model.
- Changing a cross-cutting strategy (error handling, configuration, logging, persistence).
- Working around the existing architecture because it does not support the task.

## 10. Recording Decisions

For any significant architectural decision taken during the task, write a short Architecture Decision Record if the project uses ADRs (`docs/adr/NNNN-title.md`): context, decision, alternatives considered, consequences. Otherwise, summarize the decision and its rationale in the final report.

## 11. Architecture Checklist (after editing)

- [ ] New code lives in the module/layer that owns the concept.
- [ ] No new dependency cycle; all new dependencies follow the allowed direction.
- [ ] Domain/core code has no new infrastructure imports.
- [ ] Public interfaces are minimal, documented, and use domain types.
- [ ] All callers updated; no dead or parallel code paths left behind.
- [ ] Breaking changes to public contracts identified and reported (or avoided).
- [ ] Cross-cutting concerns follow the project-wide strategy.
- [ ] Preparatory refactoring separated from the behavior change.
