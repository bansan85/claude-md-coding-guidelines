---
paths:
  - "**/*.py"
  - "**/pyproject.toml"
---

# Python Coding Guidelines

Extends `general.md`. Baseline: Python 3.11+ (newer syntax only if the project's minimum allows it). Reference: PEP 8, PEP 257, PEP 484.

## 1. Project
- `pyproject.toml` for metadata and tool config in new projects.
- The project's environment and package tool (`uv`, Poetry, pip-tools), always in a virtualenv.
- Code passes the project's ruff and type-checker configuration. No `# type: ignore` unless `# type: ignore[code]  # reason`.
- `pytest`, `src/` layout.

## 2. Package Design
Apply `architecture.md`. Layout for non-trivial packages (unless the project has its own, and scripts and simple modules stay flat):
```
src/<package>/
    __init__.py      # public re-exports + __all__
    __main__.py      # `python -m package`
    cli.py | app.py  # composition root
    <feature>/
        domain.py    # pure entities, value objects, rules
        service.py   # use cases
        ports.py     # Protocols the service depends on
        adapters/    # DB, HTTP, FS implementations
    config.py        # typed settings, loaded once
tests/               # mirrors src/<package>/
```
- Feature packages first. Split by role only when the feature is large.
- Domain imports only the stdlib and other domain modules.
- Break every import cycle by extraction or inversion via `Protocol`. Use `if TYPE_CHECKING:` only for annotations.
- Ports are `Protocol`s.
- No import-time side effects (I/O, env reads, logging config, connections, global registration).
- Each package declares `__all__`. Import from the package.
- Framework models, request objects, and Pydantic schemas stay at the edge. Map them to domain dataclasses. ORM models may serve as domain dataclasses only if the project chose that.
- Settings: `pydantic-settings` or a frozen dataclass.
- Each layer is entirely sync or entirely async. Domain stays sync and pure.
- Repositories / unit of work only for non-trivial persistence or multiple backends, otherwise a plain adapter function.
- Plugins via entry points or explicit registries built in the composition root.

## 3. Typing
- Annotate all function signatures (parameters and returns, `-> None` included) and module/class attributes.
- `list[int]`, `dict[str, object]`, `X | None`, `type Alias = ...` (3.12+).
- Accept `Iterable` / `Sequence` / `Mapping` (`collections.abc`). Return `list` / `dict`.
- Type unknown values as `object`, generics / PEP 695, or `Protocol`.
- `Literal`, `Enum` / `StrEnum`, `TypedDict`, `NewType` to make invalid states unrepresentable.
- `Final` for constants. `@override` on overriding methods.

## 4. Data Modeling
- `@dataclass(frozen=True, slots=True)` by default. Drop `frozen` only when mutation is required.
- Pydantic (or the project's attrs / msgspec) for external data at boundaries.
- Define a type for each structured record.

## 5. Functions and Style
- Keyword-only for optional or boolean parameters: `def fetch(url: str, *, timeout: float = 10.0)`.
- Comprehensions and generator expressions over `map`/`filter` with lambdas. One nesting level max.
- Use `pathlib.Path` for all paths.
- Explicit encoding on text I/O: `encoding="utf-8"`.
- Module level holds only constants, definitions, and the `if __name__ == "__main__":` guard.

## 6. Classes
- Functions and dataclasses first. A class for state with invariants or a polymorphic interface.
- Composition over inheritance. `Protocol` over ABC when structural typing suffices.
- `@property` only for cheap, side-effect-free attributes.

## 7. Error Handling
- No bare `except:` nor `except Exception:` without re-raise or a documented reason (top-level handlers only).
- Catch the narrowest exception, as close to the source as useful.
- Chain: `raise ConfigError(f"invalid port {port!r}") from exc`.
- A project base exception and specific subclasses.
- Validate runtime input by raising `ValueError` / `TypeError`. `assert` is stripped by `-O`.
- `ExceptionGroup` / `except*` for concurrent task failures.

## 8. Logging
- `logger = logging.getLogger(__name__)` per module. Configure logging only at the entry point.
- Format log messages lazily: `logger.info("loaded %d rows from %s", count, path)`.
- `logger.exception(...)` inside `except` blocks.
- `print` only for CLI output.

## 9. Security
- Run subprocesses with `subprocess.run([...], check=True)` and an argument list.
- Parse untrusted data only with `yaml.safe_load` or JSON.
- Timeouts on all network calls.

## 10. Async
- Offload blocking calls in async code with `asyncio.to_thread`, or use async libraries.
- `asyncio.TaskGroup` over bare `create_task` / `gather`. Keep references to created tasks.
- `asyncio.timeout()` for deadlines. Clean up and re-raise on `CancelledError`.
- CPU-bound work runs in `concurrent.futures.ProcessPoolExecutor`. Threads never run it.

## 11. Testing (pytest)
- Tests in `tests/`, mirroring the package. Files `test_*.py`, functions `test_<behavior>`.
- Fixtures with minimal scope, `tmp_path` for files, `monkeypatch` for env vars and attributes.
- Mock only at boundaries (network, clock, filesystem). Use `autospec=True`.
- `hypothesis` for parsers and pure logic where valuable.

## 12. Performance
- Profile first (`cProfile`, `py-spy`, `scalene`).
- `functools.cache` / `lru_cache` for pure, expensive module-level functions with hashable arguments.
- NumPy / pandas / polars for numerical work.

## 13. Packaging and CLI
- Entry points via `[project.scripts]` in `pyproject.toml`.
- `argparse` (stdlib) or the project's framework (Typer / Click). `main()` returns an exit code: `raise SystemExit(main())`.

## 14. Docstrings
Write docstrings in Google or NumPy style (per project) for all public modules, classes, and functions. Document semantics, units, raised exceptions, and side effects.
