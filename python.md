# Python Coding Guidelines

Extends `general.md`. Baseline: **Python 3.11+** (use newer syntax only if the project's minimum version allows it). Reference: PEP 8, PEP 257, PEP 484. Existing project conventions take precedence.

## 1. Tooling

- Project metadata and tool configuration in `pyproject.toml`. No `setup.py` for new projects.
- Dependency/environment management: `uv` (or the project's existing tool: Poetry, pip-tools). Always use a virtual environment; never install into the system interpreter.
- Lint and format with `ruff` (`ruff check --fix`, `ruff format`). Recommended rule sets: `E, F, W, I, N, UP, B, A, C4, SIM, RET, PTH, RUF, S, PL`.
- Type-check with `mypy --strict` or `pyright` in strict mode. New code must pass with no `# type: ignore` unless justified with an error code and comment (`# type: ignore[attr-defined]  # reason`).
- Tests with `pytest` (+ `pytest-cov`). Use `src/` layout for packages.

## 2. Architecture and Package Design

Apply `architecture.md` with these Python specifics.

- **Project layout** (unless the project has its own):
  ```
  src/<package>/
      __init__.py          # minimal: public API re-exports + __all__
      __main__.py          # `python -m package` entry point
      cli.py | app.py      # composition root: config, wiring, startup
      <feature_a>/         # feature/domain packages
          domain.py        # entities, value objects, rules (pure)
          service.py       # use cases / orchestration
          ports.py         # Protocols the service depends on
          adapters/        # DB, HTTP, filesystem implementations
      config.py            # typed settings, loaded once
  tests/                   # mirrors src/<package>/
  ```
  Feature packages first; inside a feature, split by role only when the feature is large enough to need it.
- **Dependency direction enforced.** Domain modules import only the standard library and other domain modules: no framework, ORM, HTTP client, or `os.environ`. Encode allowed directions with `import-linter` contracts (layers, independence, forbidden imports) when the project is non-trivial, and run it in CI.
- **No circular imports.** A cycle (even one "fixed" with a local import) signals a misplaced responsibility: extract the shared concept or invert with a `Protocol`. `if TYPE_CHECKING:` imports are allowed only for annotations, not to hide real cycles.
- **Ports as `Protocol`s** defined in the consuming module; adapters implement them structurally without importing the consumer's internals. Inject them via constructor parameters.
- **Composition root.** Object graph built in one place (`cli.py`, `app.py`, framework startup hook). No module instantiates its own DB clients, HTTP sessions, or settings at import time.
- **No import-time side effects.** Importing a module must not do I/O, read environment variables, configure logging, open connections, or register global state. Do it in functions called from the entry point.
- **Public API surface.** Each package declares `__all__`; consumers import from the package (`from package.feature import Service`), not from private submodules (`_impl.py`). Underscore-prefixed modules and names are internal.
- **Frameworks at the edge.** Django/FastAPI/Flask models, request objects, and Pydantic API schemas stay in the interface/adapter layer. Map them to domain dataclasses at the boundary. Do not let ORM models become the domain model unless the project deliberately chose that (e.g., a Django-centric app); then follow it consistently.
- **Settings.** One typed settings object (`pydantic-settings` or a frozen dataclass), validated at startup, passed down explicitly. Never read `os.environ` deep inside the code.
- **Sync/async boundary.** Decide per layer whether code is sync or async; do not mix within a layer. Async infects callers: keep the domain sync and pure, make adapters and services async only when the I/O model requires it.
- **Repositories / unit of work** only when the domain has non-trivial persistence logic or multiple storage backends; otherwise a plain adapter function is enough.
- **Plugins/extension points** via entry points (`[project.entry-points]`) or explicit registries built in the composition root, not via import-time self-registration.

## 3. Typing

- Type-annotate all function signatures (parameters and return values), including `-> None`, and all module/class-level attributes.
- Modern syntax: `list[int]`, `dict[str, Any]`, `X | None`, `type Alias = ...` (3.12+). No `typing.List`, `Optional`, `Union`.
- Accept abstract types, return concrete types: parameters as `Iterable`, `Sequence`, `Mapping` (from `collections.abc`); return `list`, `dict`.
- Avoid `Any`. Use `object` for "anything", generics/`TypeVar` (or PEP 695 syntax) for parametric code, `Protocol` for structural typing.
- Use `Literal`, `Enum`/`StrEnum`, `TypedDict`, `NewType` to make invalid values unrepresentable.
- `Final` for constants; `@override` (3.12+, or `typing_extensions`) on overriding methods.
- Use `if TYPE_CHECKING:` imports to avoid runtime import cycles.

## 4. Data Modeling

- `@dataclass(frozen=True, slots=True)` for internal value objects by default; drop `frozen` only when mutation is required.
- Pydantic (or attrs/msgspec, per project) for validating external data at boundaries (API payloads, config files).
- `Enum` instead of string constants for closed sets.
- Do not pass raw `dict`s around as ad-hoc structs; define a type.

## 5. Functions and Code Style

- Follow PEP 8 via the formatter; max line length per project config (default 88).
- **Never use mutable default arguments** (`def f(x=[])`). Use `None` and create inside, or `field(default_factory=list)`.
- Keyword-only arguments (`*`) for optional/boolean parameters: `def fetch(url: str, *, timeout: float = 10.0)`.
- Prefer comprehensions and generator expressions over `map`/`filter` with lambdas; keep them to one level of nesting.
- Use generators for large or streaming data.
- f-strings for formatting (except in logging calls, see §8).
- `pathlib.Path` for all filesystem paths; never manipulate paths as strings or with `os.path`.
- Explicit encoding for text I/O: `open(path, encoding="utf-8")`, `path.read_text(encoding="utf-8")`.
- `enumerate`, `zip(strict=True)`, unpacking, `any`/`all` instead of index juggling.
- `match` statements for structural dispatch on variants when clearer than `if/elif` chains.
- Compare to `None` with `is` / `is not`. Rely on truthiness only when empty and falsy mean the same thing.
- No wildcard imports. Absolute imports. Import order handled by ruff (`I`).
- No global mutable state. Module-level code limited to constants, definitions, and an `if __name__ == "__main__":` guard.

## 6. Classes

- Prefer functions and dataclasses; use a class when there is state with invariants or a polymorphic interface.
- Composition over inheritance; `Protocol` over ABCs when structural typing suffices.
- `@property` only for cheap, side-effect-free computed attributes.
- `@classmethod` alternate constructors (`from_dict`, `from_path`) instead of overloaded `__init__` logic.
- Implement `__repr__` for domain objects (dataclasses do this for you).
- Use `_leading_underscore` for internal attributes and functions; define `__all__` for public modules.

## 7. Error Handling

- Never use bare `except:` or `except Exception:` without re-raising or a documented reason (top-level handlers only).
- Catch the narrowest exception possible, as close to the source as useful.
- Chain exceptions: `raise ConfigError(f"invalid port {port!r}") from exc`.
- Define a project base exception (`class MyLibError(Exception)`) and specific subclasses.
- Use `try/except/else/finally` correctly; keep the `try` block minimal.
- Context managers (`with`) for every resource: files, locks, connections, temp dirs. Write your own with `contextlib.contextmanager` when needed.
- Do not use `assert` for runtime validation (stripped with `-O`); raise `ValueError`/`TypeError` instead.
- Use `ExceptionGroup` / `except*` when handling concurrent task failures.

## 8. Logging

- `logger = logging.getLogger(__name__)` per module. Configure logging only at the application entry point, never in libraries.
- Lazy formatting: `logger.info("loaded %d rows from %s", count, path)`, not f-strings.
- `logger.exception(...)` inside `except` blocks to capture the traceback.
- No `print` in library code; `print` only for actual CLI output.

## 9. Security

- `subprocess.run([...], check=True)` with an argument list; never `shell=True` with untrusted input.
- Never `eval`/`exec` untrusted data. Never `pickle.load` / `yaml.load` untrusted data (use `yaml.safe_load`, JSON).
- `secrets` module for tokens, never `random`.
- Parameterized SQL queries only.
- `tempfile` for temporary files; never predictable paths in `/tmp`.
- Set timeouts on all network calls.

## 10. Async

- Do not mix blocking calls into async code; offload with `asyncio.to_thread` or use async libraries.
- Use `asyncio.TaskGroup` (3.11+) for structured concurrency instead of bare `create_task` / `gather`.
- Keep references to created tasks; never fire-and-forget.
- Use `asyncio.timeout()` for deadlines. Handle `CancelledError` by cleaning up and re-raising, never swallowing.
- CPU-bound work: `concurrent.futures.ProcessPoolExecutor`, not threads.

## 11. Testing (pytest)

- Tests in `tests/`, mirroring the package structure; files `test_*.py`, functions `test_<behavior>`.
- Plain `assert` statements; `pytest.raises(Error, match=...)` for exceptions.
- Fixtures for setup (scoped minimally); `tmp_path` for files; `monkeypatch` for env vars and attributes.
- `@pytest.mark.parametrize` for input tables instead of loops in tests.
- Mock at boundaries (network, clock, filesystem) only; use `autospec=True` when mocking.
- Property-based tests with `hypothesis` for parsers and pure logic where valuable.

## 12. Performance

- Profile first (`cProfile`, `py-spy`, `scalene`).
- Use the right structure: `set`/`dict` for membership, `collections.deque` for queues, `collections.Counter`/`defaultdict`.
- `str.join` instead of repeated `+=` on strings in loops.
- `functools.cache` / `lru_cache` for pure, expensive functions with hashable arguments (beware of caching on methods: it retains `self`).
- Vectorize numerical work with NumPy/pandas/polars; avoid Python loops over arrays.

## 13. Packaging and CLI

- Entry points via `[project.scripts]` in `pyproject.toml`.
- CLI parsing with `argparse` (stdlib) or the project's framework (Typer/Click). `main()` returns an exit code: `raise SystemExit(main())`.
- Configuration from environment variables / config files, validated once at startup.

## 14. Docstrings

- Google or NumPy style (per project), on all public modules, classes, and functions.
- Do not repeat type information already in annotations; document semantics, units, raised exceptions, and side effects.

```python
def resample(signal: Sequence[float], *, rate_hz: float) -> list[float]:
    """Resample a signal to the given rate using linear interpolation.

    Args:
        signal: Samples, uniformly spaced at the original rate.
        rate_hz: Target sampling rate in hertz. Must be positive.

    Returns:
        The resampled signal.

    Raises:
        ValueError: If ``rate_hz`` is not positive or ``signal`` is empty.
    """
```
