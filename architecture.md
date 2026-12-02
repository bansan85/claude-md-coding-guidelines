# Architecture Guidelines

Read before any edit that adds a file, module, class, dependency, or public API, or touches several modules. Existing project architecture takes precedence; if inadequate, raise it (§9).

## 1. Before Editing
Scale the analysis to the change; never map the whole project for a local edit.
- Local edit (inside existing files, no new file, module, class, dependency, or public API): read the whole file concerned, the module's public interface, direct callers and callees, and covering tests.
- Structural change (new file, module, class, dependency, public API, or several modules): run the steps below, limited to the modules involved and their direct neighbors.

1. Map: layout, modules, targets, entry points, composition root.
2. Identify style (layered, hexagonal, MVC, pipeline, …). Check `ARCHITECTURE.md`, `docs/adr/`, README first.
3. Trace data flow (input → validation → domain → persistence/output) and the owner of each data.
4. Map module dependencies and allowed directions.
5. Find existing patterns for the same change; replicate them unless they contradict these guidelines.
6. Impact: callers, public APIs, serialized formats, schemas, config keys, CLI flags, protocols, covering tests.

Structural change: state touched modules, new code location and why, interface impact.

## 2. Principles
- Dependencies point to stable, abstract domain. Domain imports no framework, DB, network, FS, UI, or clock.
- Module dependencies form a DAG. No cycles.
- High cohesion, low coupling; narrow explicit interfaces.
- Modules expose a small API and hide internals and tables.
- Use a module only through its public API: no private headers, `detail`/internal namespaces, or access around its facade.
- Depend only on what you declare: a module whose types you use is a direct build dependency, never reached transitively.
- One owning module per data entity; others go through its API.
- Core defines ports; adapters implement them; wire only in the composition root.
- Explicit dependencies via constructor/params. No service locators, hidden singletons, global registries.
- The more depended-upon, the more stable and abstract; volatile concrete code at leaves.
- Organize by feature/domain (module boundaries follow subdomains), then layer, unless the project does otherwise.

## 3. Where New Code Goes (in order)
1. Already exists? Reuse/extend.
2. Owning domain concept (or owner of the data it mutates).
3. Layer:
   - domain (rules, calculations)
   - application (use-case orchestration)
   - adapter (DB, HTTP, FS, hardware, SDK)
   - presentation (CLI, API, UI)
   - composition root (wiring, config)
4. Is the new dependency A→B allowed? Otherwise, interface owned by A, implemented on B's side.
5. New module only for a cohesive concept with its own API and a consumer. Never `utils`, `helpers`, `common`, `misc`.

## 4. Editing Existing Code
- Follow the existing architecture; never add a second pattern for a solved problem.
- Preparatory refactoring first (separate step, scope per `general.md` §2), then the feature.
- Incremental: each step builds and passes tests. Large replacements: strangler pattern.
- Internal symbols: update all callers in the same change; never mix old and new semantics. Public symbols: §6.
- Delete dead code, flags, files made obsolete by the change. No parallel implementations.
- No leaks: an adapter change must not touch the domain.
- Avoid shotgun surgery: propose centralizing.
- Architectural improvements beyond the edit scope: report, don't perform.

## 5. Interfaces
- Consumer-driven: minimal, intention-revealing, hard to misuse. Split an interface whose clients each use a distinct subset of it.
- Contract first: design and document the public interface (header, schema, IDL) before the implementation; it never mirrors implementation details.
- Domain types in and out; no ORM rows, HTTP or SDK objects.
- Document pre/postconditions, errors, thread-safety, ownership, idempotency, performance when relevant.
- Coarse calls across expensive boundaries (process, network); fine calls inside a module.
- Parse and validate once, at entry.

## 6. Compatibility
Public = anything consumed outside the module: APIs, CLI flags, config keys, env vars, file formats, DB schemas, protocols, event schemas, C++ shared-library ABI.
- Never break silently; identify and report breaking changes.
- Prefer additive changes (optional params, defaulted fields, new endpoints).
- Removal of a public symbol: deprecate (warning + replacement) → migrate callers → remove in a later version. Non-public symbols: change directly.
- Versioned schemas; every change ships a migration; backward compatible; readers tolerate unknown fields.
- Libraries: semver.

## 7. Cross-Cutting (one project-wide strategy per concern; follow it)
- Errors: infra errors translated to domain/application errors at the boundary; presentation maps them to messages/status codes.
- Config: loaded and validated once at startup in the composition root; passed as typed objects. No hard-coded environment values (paths, hosts, ports).
- Logging: at boundaries and use cases, with correlation context. Domain doesn't log unless the project does.
- Transactions: use-case level only.
- Concurrency: the project's model only.
- Allocation and instrumentation (custom allocators, pools, tracing): the project's strategy only.
- Security: authN/authZ at entry; validation at trust boundaries; secrets only in infrastructure; sensitive processing and personal data each behind one owning module (single control point).
- UI: the project's presentation pattern only (MVC, MVP, MVVM, Model/View); handlers delegate to the application layer, no business rules in views; long work off the UI thread.

## 8. Anti-Patterns (flag when found)
- God class/module
- Cycles
- Domain importing framework/DB/HTTP/UI
- Layer skipping
- `utils`/`common` or shared base modules
- Anemic APIs / feature envy
- Duplicated sources of truth
- Speculative generality (single-implementation interfaces without a boundary role)
- Global mutable state
- Flags forking the code
- Pass-through layers (indirection with no boundary, variation, or decoupling)
- Bypassed facades or interfaces; use of another module's internals
- Hidden transitive coupling (types from an undeclared dependency)
- One problem solved by different patterns across modules
- Subtypes refusing base operations; fat interfaces serving unrelated clients
- Platform or option conditional compilation outside an abstraction layer
- Docs or build instructions contradicting the code, scripts, or CI

## 9. Stop and Ask (propose trade-offs first)
- New top-level module, library, service, or layer.
- New third-party dependency.
- Breaking change to a public API, format, schema, protocol, or ABI.
- New pattern, framework, or concurrency model.
- Change to a cross-cutting strategy.
- Workaround because the architecture cannot support the task.

## 10. Decisions (ADR mandatory)
- Every significant decision gets an ADR, written with the change. Significant: any §9 item, any new module, dependency, or pattern, any public-contract change.
- Location: `docs/adr/NNNN-title.md`, NNNN = next free number (first is `0001`). Create `docs/adr/` if absent.
- Sections: Status, Context, Decision, Alternatives, Consequences.
- Status `Proposed` while awaiting user approval (§9); `Accepted` once approved. To change an Accepted decision, write a new ADR that supersedes it; never rewrite it.
- Existing project ADR format takes precedence.
- Final report lists every ADR path.

## 11. Checklist (after editing)
- [ ] Code in the owning module/layer
- [ ] No new cycle; dependencies in allowed direction
- [ ] Declared dependencies match actual use; no internals of other modules used
- [ ] No new infra imports in domain
- [ ] Public interfaces minimal, documented, use domain types
- [ ] All callers updated; no dead or parallel paths
- [ ] Breaking changes reported or avoided
- [ ] Cross-cutting concerns follow project strategy
- [ ] Preparatory refactoring separated from behavior change
- [ ] ADR written for each significant decision (§10)
