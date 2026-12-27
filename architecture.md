# Architecture Guidelines

Read before any edit that adds a file, module, class, dependency, or public API, or touches several modules. Existing project architecture takes precedence. If it is inadequate, report it (§8). Apply only the structure the project already has or the change needs.

## 1. Before Editing
Apply these steps only to the modules involved and their direct neighbors.
1. Map: layout, modules, targets, entry points, composition root.
2. Identify style (layered, hexagonal, MVC, pipeline, …). Check `ARCHITECTURE.md`, `docs/adr/`, README first.
3. Trace data flow (input → validation → domain → persistence/output) and the owner of each piece of data.
4. Map module dependencies and allowed directions.
5. Find existing patterns for the same change. Replicate them unless they contradict these guidelines.
6. Impact: callers, public APIs, serialized formats, schemas, config keys, CLI flags, protocols, and the tests that cover them.

Structural change: state touched modules, new code location and why, interface impact.

## 2. Principles
- Dependencies point toward the stable, abstract domain. Domain imports no framework, DB, network, FS, UI, or clock.
- Module dependencies form a DAG.
- High cohesion, low coupling. Narrow explicit interfaces.
- Modules expose a small API and hide internals and tables.
- Use a module only through its public API and facade.
- Depend only on what you declare: a module whose types you use is a direct build dependency.
- One owning module per data entity. Others go through its API.
- Core defines ports. Adapters implement them. Wire only in the composition root.
- Explicit dependencies via constructor/params.
- The more other code depends on a module, the more stable and abstract it is. Volatile concrete code sits at the leaves.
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
4. Is the new dependency A→B allowed? Otherwise, A owns an interface that B implements.
5. Create a new module only for a cohesive concept with its own API and a consumer, and name it after that concept.

## 4. Editing Existing Code
- Follow the existing architecture.
- Preparatory refactoring first (separate step, scope per `general.md` §2), then the feature.
- Incremental: each step builds and passes tests. For large replacements, use the strangler pattern.
- Internal symbols: update all callers in the same change. Public symbols: follow §6.
- Delete flags and files made obsolete by the change, and dead code per `general.md` §2.
- No leaks: an adapter change must not touch the domain.
- Avoid shotgun surgery: propose centralizing.
- Architectural improvements beyond the edit scope: report.

## 5. Interfaces
- Consumer-driven: minimal, intention-revealing, hard to misuse. Split an interface whose clients each use a distinct subset of it.
- Contract first: design and document the public interface (header, schema, IDL) before the implementation.
- Domain types in and out.
- Document pre/postconditions, errors, thread-safety, ownership, idempotency, performance when relevant.
- Coarse calls across expensive boundaries (process, network). Fine calls inside a module.
- Parse and validate once, at entry.

## 6. Compatibility
Public = anything consumed outside the module: APIs, CLI flags, config keys, env vars, file formats, DB schemas, protocols, event schemas, C++ shared-library ABI.
- Identify and report breaking changes.
- Prefer additive changes (optional params, defaulted fields, new endpoints).
- Removal of a public symbol: deprecate (warning + replacement) → migrate callers → remove in a later version. Non-public symbols: change directly.
- Versioned schemas. Every change ships a migration. Backward compatible. Readers tolerate unknown fields.
- Libraries: semver.

## 7. Cross-Cutting (one project-wide strategy per concern: follow it)
- Errors: infrastructure errors translated to domain/application errors at the boundary. Presentation maps them to messages/status codes.
- Config: loaded and validated once at startup in the composition root. Passed as typed objects.
- Logging: at boundaries and use cases, with correlation context.
- Transactions: use-case level only.
- Concurrency: the project's model only.
- Allocation and instrumentation (custom allocators, pools, tracing): the project's strategy only.
- Security: authN/authZ at entry, validation at trust boundaries, secrets only in infrastructure, sensitive processing and personal data each behind one owning module (single control point).
- UI: the project's presentation pattern only (MVC, MVP, MVVM, Model/View). Handlers delegate to the application layer. Long work off the UI thread.

## 8. Report Items
Take the simplest option and list it in the final report:
- New top-level module, library, service, or layer.
- A new third-party dependency.
- Breaking change to a public API, format, schema, protocol, or ABI.
- New pattern, framework, or concurrency model.
- Change to a cross-cutting strategy.
- Workaround because the architecture cannot support the task.

## 9. Decisions (ADR)
- Every significant decision gets an ADR, written with the change. Significant: any §8 item, any new module, dependency, or pattern, any public-contract change.
- Location: `docs/adr/NNNN-title.md`, NNNN = next free number (first is `0001`). Create `docs/adr/` if absent.
- Sections: Status, Context, Decision, Alternatives, Consequences.
- Status `Proposed` on creation. `Accepted` once the user approves. To change an Accepted decision, write a new ADR that supersedes it.
- Existing project ADR format takes precedence.
- Final report lists every ADR path.

## 10. Checklist (items relevant to the change)
- [ ] Code in the owning module/layer
- [ ] Dependencies follow allowed directions
- [ ] Declared dependencies match actual use. Other modules are used through their public API
- [ ] No new infrastructure imports in domain
- [ ] Public interfaces minimal, documented, use domain types
- [ ] Breaking changes reported or avoided
- [ ] ADR written for each significant decision (§9)
