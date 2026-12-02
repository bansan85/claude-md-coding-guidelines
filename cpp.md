# C++ Coding Guidelines

Extends `general.md`. Baseline: **C++20** (use C++23 features only if the project's toolchain supports them). Reference: C++ Core Guidelines. Existing project conventions take precedence.

## 1. Tooling

- Build with CMake, target-based only: `target_link_libraries`, `target_include_directories`, `target_compile_features(... cxx_std_20)`. No global `include_directories`/`add_definitions`, no `CMAKE_CXX_FLAGS` hacks.
- Warnings: `-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Wnon-virtual-dtor -Wold-style-cast -Woverloaded-virtual` (GCC/Clang), `/W4 /permissive-` (MSVC). Treat warnings as errors in CI.
- Format with `clang-format`, lint with `clang-tidy` (`bugprone-*`, `cppcoreguidelines-*`, `modernize-*`, `performance-*`, `readability-*`) using the project's config if present.
- Debug/CI builds run with sanitizers: `-fsanitize=address,undefined`; `thread` for concurrent code (separate build).
- Tests with GoogleTest or Catch2 (whichever the project uses), registered via CTest.

## 2. Architecture and Physical Design

C++ architecture is physical as much as logical: file, header, and library dependencies determine build times, coupling, and ABI. Apply `architecture.md` with these specifics.

- **Project layout** (unless the project has its own):
  ```
  include/<project>/<module>/*.hpp   # public headers only
  src/<module>/*.cpp, *_impl.hpp     # implementation and private headers
  apps/<app>/main.cpp                # executables: thin composition roots
  tests/<module>/                    # tests mirroring src/
  ```
- **Components.** A component is a `.hpp`/`.cpp` pair with one cohesive responsibility. Its `.cpp` includes its own header first (proves self-sufficiency).
- **One CMake target per module/library.** Executables only parse args, build configuration, wire dependencies, and call library code. All logic lives in libraries so it can be tested.
- **Visibility mirrors architecture.** `target_link_libraries(... PRIVATE ...)` by default; `PUBLIC` only if the dependency's types appear in your public headers; `INTERFACE` for header-only targets. Same for `target_include_directories`. A `PUBLIC` dependency is part of your API: keep that set minimal.
- **Levelization.** Libraries form an acyclic graph, from low-level (no internal deps) to high-level. Never let a lower-level library include a header from a higher-level one. Break cycles by extracting the shared part into a lower level or inverting via an interface.
- **Header hygiene is architecture.** Public headers expose the minimum: forward-declare, keep implementation types out, never include heavy third-party or platform headers (`<windows.h>`, SDKs) in public headers.
- **Compilation firewall.** Use PIMPL (`std::unique_ptr<Impl>`, destructor defined in the `.cpp`) for classes in public headers whose internals change often, depend on heavy or third-party headers, or must keep a stable ABI.
- **Boundaries and polymorphism.**
  - Runtime boundary (plugins, adapters swapped by config, test doubles at module edges): abstract interface class with pure virtual functions, owned by the consuming module.
  - Compile-time customization (algorithms, hot paths): templates constrained by concepts.
  - Do not use templates to avoid defining a real interface at an architectural boundary; template code leaks implementation into headers.
- **Platform and third-party isolation.** Wrap OS APIs, hardware access, and third-party SDKs in an adapter library behind your own interface. Platform `#ifdef`s live only in that adapter, never scattered across the codebase.
- **Shared libraries and ABI.** Build with `-fvisibility=hidden` and export only the public API via an export macro (CMake `GenerateExportHeader`). No STL types, exceptions, or inline-changing classes across a stable ABI boundary unless all sides share the same toolchain and flags; use a C API (`extern "C"`, opaque handles) for plugin/cross-compiler boundaries. Any change to exported class layout, virtual function order, or inline functions is an ABI break: report it.
- **Static initialization.** No non-trivial global objects whose constructors depend on other globals (static initialization order fiasco). Use function-local statics or explicit initialization from the composition root.
- **Error-handling boundary.** Do not let exceptions cross module boundaries that do not use exceptions (C APIs, callbacks from C libraries, threads, `noexcept` interfaces); translate them.

## 3. Resource Management

- **RAII for every resource** (memory, files, sockets, locks, handles). Wrap C APIs in RAII types (`std::unique_ptr` with custom deleter).
- **No raw `new`/`delete`.** Use `std::make_unique` / `std::make_shared`.
- **Rule of Zero** by default. If you must write one special member, follow the Rule of Five and declare all of them (`= default` / `= delete`).
- Ownership expressed in types:
  - `std::unique_ptr<T>`: sole owner (default choice).
  - `std::shared_ptr<T>`: genuinely shared ownership only; never by default.
  - `T*` / `T&`: non-owning, non-null for `T&`, nullable for `T*`.
  - `std::weak_ptr<T>`: break cycles / observe shared objects.
- Pass smart pointers as parameters only when transferring or sharing ownership; otherwise pass `T&` / `const T&` / `T*`.

## 4. Types and Values

- `const` everything that can be; `constexpr` for compile-time values and functions; `consteval` when it must be compile-time.
- `auto` when the type is obvious from the right-hand side or irrelevant (iterators, lambdas); spell the type when it aids readability.
- Use `enum class`, never plain `enum`.
- Use fixed-width integers (`std::int32_t`, `std::uint64_t`) for data with a defined size; `std::size_t` for sizes/indices.
- No C-style casts. Use `static_cast`; `reinterpret_cast`/`const_cast` only with a justifying comment. Use `std::bit_cast` for type punning.
- Avoid narrowing; use brace initialization `{}` to catch it.
- Vocabulary types: `std::optional` (maybe-value), `std::variant` (closed sum type), `std::span` (non-owning contiguous view), `std::string_view` (non-owning string), `std::expected` (C++23, or a project equivalent) for recoverable errors.
- Strong types for domain values (`UserId`, `Meters`) instead of raw `int`/`double` when mixing would be a bug.
- `nullptr`, never `NULL` or `0`.

## 5. Functions and Parameters

- Parameter passing:
  - Cheap-to-copy (≤ 2 words, trivially copyable): by value.
  - Read-only, expensive: `const T&`, or `std::string_view` / `std::span<const T>`.
  - Sink parameter (stored/moved): by value then `std::move`.
  - Output: return by value (RVO/NRVO); use a struct or `std::tuple` with structured bindings for multiple results. No out-parameters.
- Mark functions `noexcept` when they cannot throw, mandatory for move constructors, move assignment, `swap`, and destructors.
- `[[nodiscard]]` on functions whose return value must not be ignored (error results, factory functions, pure queries).
- Never return references/views/spans to locals or temporaries. Be explicit about the lifetime of anything returning a view.
- Lambdas: capture explicitly (`[this]`, `[&x]`, `[x = std::move(x)]`); avoid `[&]` / `[=]` when the lambda outlives the scope.

## 6. Classes

- `struct` for passive aggregates with no invariants; `class` when there are invariants.
- Establish invariants in constructors; use member initializer lists in declaration order. Default member initializers for defaults.
- Single-argument constructors and conversion operators are `explicit`.
- Polymorphic base classes: `public virtual` destructor, or `protected` non-virtual. Delete copy for polymorphic bases to prevent slicing.
- Use `override` (and `final` where appropriate) on every overriding function; never repeat `virtual` with `override`.
- Prefer non-member, non-friend functions when they do not need private access.
- Use `= default` comparisons (`operator<=>`, `operator==`) in C++20.
- Keep data members private for classes with invariants.

## 7. Error Handling

- Follow the project's strategy (exceptions vs error codes vs `std::expected`). If none exists:
  - Exceptions for exceptional, non-local failures (constructors that cannot establish invariants, I/O failures).
  - `std::expected` / `std::optional` for expected, locally handled failures (parsing, lookups).
- Throw by value, catch by `const&`. Derive custom exceptions from `std::exception` (or `std::runtime_error`).
- Destructors never throw.
- Provide at least the basic exception guarantee; the strong guarantee where cheap (copy-and-swap).
- `assert` / contracts for programmer errors and internal invariants, not for input validation.

## 8. Undefined Behavior

Never rely on UB. In particular watch for:
- Signed integer overflow, shifts by negative or ≥ width.
- Out-of-bounds access: prefer `.at()` in non-hot paths, range-based `for`, `std::span`, algorithms.
- Dangling references/iterators/views, iterator invalidation after container modification.
- Use after move (only assign to or destroy a moved-from object unless the type guarantees more).
- Uninitialized variables: always initialize.
- Data races.
- Strict aliasing violations, unaligned access.

## 9. Standard Library and Idioms

- Prefer standard algorithms and ranges (`std::ranges::sort`, `std::views::filter`) over hand-written loops when it improves clarity.
- Default container: `std::vector`. `std::array` for fixed size. `std::unordered_map` for lookup unless ordering is needed. Justify `std::list` / `std::deque`.
- `reserve()` when the final size is known.
- `emplace_back` only when constructing in place from arguments; `push_back` for existing objects.
- `std::string_view` for read-only string parameters; never store one without guaranteeing the owner outlives it.
- `std::format` (C++20) / `std::print` (C++23) or `fmt`, never `sprintf`. Avoid `std::endl` (use `'\n'`).
- `std::filesystem` for paths, `std::chrono` for time (with explicit units, never raw integers).
- No `using namespace std;`, and no `using namespace` at all in headers.

## 10. Headers and Project Structure

- `#pragma once` (or include guards if the project uses them).
- Include what you use; forward-declare in headers when it removes an include.
- Include order: corresponding header, project headers, third-party, standard library; each group sorted.
- Headers contain declarations, templates, `constexpr`/`inline` definitions only. No non-inline definitions of variables or functions in headers.
- Everything in a project namespace. Internal linkage (anonymous namespace) for translation-unit-local helpers; no `static` free functions in new code.
- No macros for constants or functions; use `constexpr`, `inline`, templates. Macros only for conditional compilation, uppercase with a project prefix.

## 11. Templates and Generic Code

- Constrain templates with C++20 concepts (`requires`, standard concepts like `std::integral`, `std::ranges::range`) instead of SFINAE.
- Prefer `if constexpr` over tag dispatch / overload tricks.
- Keep template code minimal in headers; move non-dependent logic to `.cpp` files.
- Use `static_assert` for compile-time invariants with a clear message.

## 12. Concurrency

- `std::jthread` (auto-join, stop tokens) over `std::thread`.
- `std::scoped_lock` (multiple mutexes, deadlock-free) / `std::lock_guard` / `std::unique_lock`; never manual `lock()`/`unlock()`.
- `std::atomic` for simple shared flags/counters; default `seq_cst` memory order unless a weaker order is justified and commented.
- Mark mutexes `mutable` when guarding state modified in `const` member functions.
- Never hold a lock while calling callbacks or doing I/O.
- Use `std::condition_variable` with a predicate (spurious wakeups).

## 13. Performance

- Move semantics over copies; do not `std::move` a return value of a local (it disables NRVO).
- Avoid `std::shared_ptr` copies in hot paths; pass by `const&` or raw pointer.
- Avoid virtual calls and heap allocations in tight loops when measured to matter.
- `std::string_view` / `std::span` to avoid copies at API boundaries.
- Benchmark with Google Benchmark before and after any optimization.

## 14. Naming (if the project has no convention)

- Types and concepts: `PascalCase`.
- Functions and variables: `snake_case` (or `camelCase` if the project uses it, consistently).
- Private members: trailing underscore `member_`.
- Constants: `kPascalCase` or `UPPER_CASE`, consistently.
- Namespaces: `lowercase`.
- Files: `snake_case.hpp` / `snake_case.cpp`.
