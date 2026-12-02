---
paths:
  - "**/*.py"
  - "**/pyproject.toml"
---

# Python Coding Guidelines

Extends `general.md`. Baseline: Python 3.11+ (newer syntax only if the project's minimum allows it). Reference: PEP 8, PEP 257, PEP 484.

## 1. Project
- `pyproject.toml` for metadata and tool config; no `setup.py` in new projects.
- The project's environment and package tool (`uv`, Poetry, pip-tools), always in a virtualenv.
- Code passes the project's ruff and type-checker configuration. No `# type: ignore` unless `# type: ignore[code]  # reason`.
- `pytest`, `src/` layout.

## 2. Package Design
Apply `architecture.md`. Layout for non-trivial packages (unless the project has its own; scripts and simple modules stay flat):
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
- Feature packages first; split by role only when the feature is large.
- Domain imports only the stdlib and other domain modules.
- No circular imports. Fix by extraction or inversion via `Protocol`. `if TYPE_CHECKING:` only for annotations, never to hide a cycle.
- Ports are `Protocol`s.
- No import-time side effects (I/O, env reads, logging config, connections, global registration).
- Each package declares `__all__`; import from the package, not from `_private` modules.
- Framework models, request objects, and Pydantic schemas stay at the edge; map them to domain dataclasses. ORM models as domain only if the project chose that.
- Settings: `pydantic-settings` or a frozen dataclass.
- Sync or async per layer, never mixed within a layer. Domain stays sync and pure.
- Repositories / unit of work only for non-trivial persistence or multiple backends; otherwise a plain adapter function.
- Plugins via entry points or explicit registries built in the composition root, not import-time self-registration.

## 3. Typing
- Annotate all function signatures (parameters and returns, `-> None` included) and module/class attributes.
- `list[int]`, `dict[str, object]`, `X | None`, `type Alias = ...` (3.12+). No `typing.List`, `Optional`, `Union`.
- Accept `Iterable` / `Sequence` / `Mapping` (`collections.abc`); return `list` / `dict`.
- No `Any`: use `object`, generics / PEP 695, `Protocol`.
- `Literal`, `Enum` / `StrEnum`, `TypedDict`, `NewType` to make invalid states unrepresentable.
- `Final` for constants; `@override` on overriding methods.

## 4. Data Modeling
- `@dataclass(frozen=True, slots=True)` by default; drop `frozen` only when mutation is required.
- Pydantic (or the project's attrs / msgspec) for external data at boundaries.
- No raw `dict` as an ad-hoc struct; define a type.

## 5. Functions and Style
- Keyword-only for optional or boolean parameters: `def fetch(url: str, *, timeout: float = 10.0)`.
- Comprehensions and generator expressions over `map`/`filter` with lambdas; one nesting level max.
- `pathlib.Path` for all paths; never `os.path` or string paths.
- Explicit encoding on text I/O: `encoding="utf-8"`.
- No global mutable state. Module level: constants, definitions, `if __name__ == "__main__":`.

## 6. Classes
- Functions and dataclasses first; a class for state with invariants or a polymorphic interface.
- Composition over inheritance; `Protocol` over ABC when structural typing suffices.
- `@property` only for cheap, side-effect-free attributes.

## 7. Error Handling
- No bare `except:` nor `except Exception:` without re-raise or a documented reason (top-level handlers only).
- Catch the narrowest exception, as close to the source as useful.
- Chain: `raise ConfigError(f"invalid port {port!r}") from exc`.
- A project base exception and specific subclasses.
- No `assert` for runtime validation (stripped by `-O`); raise `ValueError` / `TypeError`.
- `ExceptionGroup` / `except*` for concurrent task failures.

## 8. Logging
- `logger = logging.getLogger(__name__)` per module. Configure logging only at the entry point.
- Lazy formatting, not f-strings: `logger.info("loaded %d rows from %s", count, path)`.
- `logger.exception(...)` inside `except` blocks.
- No `print` in libraries; `print` only for CLI output.

## 9. Security
- `subprocess.run([...], check=True)` with an argument list; never `shell=True` with untrusted input.
- Never `eval` / `exec` / `pickle.load` / `yaml.load` untrusted data; use `yaml.safe_load` or JSON.
- Timeouts on all network calls.

## 10. Async
- No blocking calls in async code; offload with `asyncio.to_thread` or use async libraries.
- `asyncio.TaskGroup` over bare `create_task` / `gather`. Keep references to created tasks; no fire-and-forget.
- `asyncio.timeout()` for deadlines. On `CancelledError`: clean up and re-raise, never swallow.
- CPU-bound work: `concurrent.futures.ProcessPoolExecutor`, not threads.

## 11. Testing (pytest)
- Tests in `tests/`, mirroring the package; files `test_*.py`, functions `test_<behavior>`.
- Fixtures with minimal scope; `tmp_path` for files; `monkeypatch` for env vars and attributes.
- Mock only at boundaries (network, clock, filesystem); use `autospec=True`.
- `hypothesis` for parsers and pure logic where valuable.

## 12. Performance
- Profile first (`cProfile`, `py-spy`, `scalene`).
- `functools.cache` / `lru_cache` for pure, expensive functions with hashable arguments (not on methods: retains `self`).
- NumPy / pandas / polars for numerical work; no Python loops over arrays.

## 13. Packaging and CLI
- Entry points via `[project.scripts]` in `pyproject.toml`.
- `argparse` (stdlib) or the project's framework (Typer / Click). `main()` returns an exit code: `raise SystemExit(main())`.

## 14. Docstrings
Google or NumPy style (per project) on all public modules, classes, and functions. Don't repeat type information from annotations; document semantics, units, raised exceptions, and side effects.
