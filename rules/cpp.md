---
paths:
  - "**/*.cpp"
  - "**/*.hpp"
  - "**/*.h"
  - "**/*.cc"
  - "**/*.cxx"
  - "**/CMakeLists.txt"
  - "**/*.cmake"
---

# C++ Coding Guidelines

Extends `general.md`. The C++ standard is the one set in `CMakeLists.txt`; use only the features it provides. Reference: C++ Core Guidelines.

## 1. Tooling
- CMake, target-based only: `target_link_libraries`, `target_include_directories`, `target_compile_features(... cxx_std_20)`. No global `include_directories`, `add_definitions`, or `CMAKE_CXX_FLAGS` hacks.
- Warnings GCC/Clang: `-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Wnon-virtual-dtor -Wold-style-cast -Woverloaded-virtual`. MSVC: `/W4 /permissive-`. Warnings are errors in CI.
- `clang-format`; `clang-tidy` (`bugprone-*`, `cppcoreguidelines-*`, `modernize-*`, `performance-*`, `readability-*`), project config if present.
- Debug/CI: `-fsanitize=address,undefined`; `thread` in a separate build for concurrent code.
- GoogleTest or Catch2 (whichever the project uses), registered in CTest.
- Dependencies: the project's manager (vcpkg/Conan manifest with a baseline, `FetchContent` pinned to a commit or `URL_HASH`, or a pinned submodule), consumed as imported targets via `find_package`. Vendored code only in a third-party folder that records origin, version, and license.

## 2. Physical Architecture
Apply `architecture.md`. Layout (unless the project has its own):
```
include/<project>/<module>/*.hpp   # public headers only
src/<module>/*.cpp, *_impl.hpp     # implementation, private headers
apps/<app>/main.cpp                # thin composition roots
tests/<module>/                    # mirrors src/
```
- Component = `.hpp`/`.cpp` pair with one responsibility; the `.cpp` includes its own header first.
- One CMake target per module, with a namespaced alias (`<project>::<module>`) that consumers link. Executables only parse args, configure, wire, and call libraries.
- Visibility: `PRIVATE` by default; `PUBLIC` only if the dependency's types appear in public headers; `INTERFACE` for header-only. Same for include dirs. Keep the `PUBLIC` set minimal.
- Link what you include: every module whose header you include is a direct `target_link_libraries` dependency, never reached through a transitive `PUBLIC`.
- No include cycles between headers; break library cycles by extraction or interface inversion.
- Public headers minimal: forward-declare; no heavy third-party or platform headers (`<windows.h>`, SDKs). Third-party types in public signatures only when they are a documented part of the contract.
- Private headers (`src/<module>/`) and `detail` namespaces stay inside their module and are never installed.
- PIMPL (`std::unique_ptr<Impl>`, destructor defined in the `.cpp`) for public classes with volatile internals, heavy deps, or stable-ABI needs.
- Runtime boundary: abstract interface (pure virtuals) owned by the consumer. Compile-time customization: concept-constrained templates. Don't use templates to avoid a real interface at an architectural boundary. A virtual interface needs a boundary role or a second implementation; template machinery needs a second use.
- OS APIs, hardware, third-party SDKs wrapped in an adapter library behind your own interface; `#ifdef` only there.
- Shared libraries: `-fvisibility=hidden`, export via `GenerateExportHeader`. No STL types, exceptions, or inline-changing classes across an ABI unless same toolchain and flags; otherwise C API (`extern "C"`, opaque handles). Any change to exported layout, vtable order, or inline functions is an ABI break: report it, and bump the target's `SOVERSION` (`VERSION` follows `project(VERSION)`).
- Language bindings (pybind11, SWIG, C++/CLI, MEX) are adapters: their own target, a thin layer over the public C++ API, no business logic, C++ exceptions translated to the target language.
- No non-trivial globals whose constructors depend on other globals (static init order). Use function-local statics or explicit init from the composition root.
- No exceptions crossing boundaries that don't use them (C APIs, C callbacks, threads, `noexcept`); translate them.

## 3. Resource Management
- RAII for every resource. Wrap C handles (`unique_ptr` + custom deleter).
- No raw `new`/`delete`: `std::make_unique` / `std::make_shared`.
- Rule of Zero; if you write one special member, declare all five (`= default` / `= delete`).
- `unique_ptr` = sole owner (default); `shared_ptr` only for genuinely shared ownership; `T*` non-owning, nullable; `T&` non-owning, non-null; `weak_ptr` for cycles and observers.
- Smart pointers as parameters only to transfer or share ownership; otherwise `T&`, `const T&`, `T*`.

## 4. Types and Values
- `const`, `constexpr`, `consteval` wherever possible.
- `auto` when the type is obvious or irrelevant; spell it otherwise.
- `enum class` only.
- Fixed-width integers for data with defined size; `std::size_t` for sizes and indices.
- No C-style casts. `static_cast`; `reinterpret_cast` / `const_cast` with a justifying comment. `std::bit_cast` for type punning.
- Brace initialization to catch narrowing.
- Vocabulary types: `std::optional`, `std::variant`, `std::span`, `std::string_view`, `std::expected` (when the standard provides it, else the project equivalent).
- Strong types (`UserId`, `Meters`) where mixing would be a bug.
- `nullptr` only.

## 5. Functions
- Parameter passing: cheap trivially-copyable (≤ 2 words) by value; read-only expensive `const T&` / `string_view` / `span<const T>`; sink by value then `std::move`.
- Return by value; struct or tuple with structured bindings for multiple results. No out-parameters.
- `noexcept` when it cannot throw; mandatory for move constructor/assignment, `swap`, destructors.
- `[[nodiscard]]` on results that must not be ignored (errors, factories, pure queries).
- Never return references, views, or spans to locals or temporaries; document view lifetimes.
- Lambdas: explicit captures; avoid `[&]` / `[=]` when the lambda outlives the scope.

## 6. Classes
- `struct` for aggregates without invariants; `class` with invariants (private data).
- Establish invariants in constructors; initializer lists in declaration order; default member initializers.
- Single-argument constructors and conversion operators: `explicit`.
- Polymorphic bases: `public virtual` destructor, or `protected` non-virtual; delete copy.
- `override` (and `final` where apt) on every override; never `virtual` with `override`.
- Non-member, non-friend functions when no private access is needed.
- `= default` comparisons (`<=>`, `==`).

## 7. Error Handling
- Follow the project's strategy. If none: exceptions for exceptional, non-local failures (constructor invariants, I/O); `std::expected` / `std::optional` for expected, locally handled failures (parsing, lookups).
- Throw by value, catch by `const&`; derive from `std::exception` / `std::runtime_error`.
- Destructors never throw.
- At least the basic exception guarantee; strong where cheap (copy-and-swap).
- `assert` / contracts for programmer errors and internal invariants, not input validation.

## 8. Undefined Behavior: never rely on it
- Signed overflow; shifts by negative or ≥ width
- Out-of-bounds access (`.at()` in non-hot paths, range-for, `span`, algorithms)
- Dangling references, iterators, views; invalidation after modification
- Use after move (only assign or destroy)
- Uninitialized variables
- Data races
- Strict aliasing violations, unaligned access

## 9. Standard Library and Idioms
- Standard algorithms and ranges over hand-written loops when clearer.
- Default container `std::vector`; `std::array` for fixed size; `std::unordered_map` for lookup unless ordering is needed; justify `std::list` / `std::deque`.
- `reserve()` when the final size is known.
- `emplace_back` for in-place construction; `push_back` for existing objects.
- `string_view` for read-only string parameters; never store one without guaranteeing the owner outlives it.
- `std::format` / `std::print` when the standard provides them, else `fmt`; never `sprintf`. `'\n'`, not `std::endl`.
- `std::filesystem` for paths; `std::chrono` with explicit units.
- No `using namespace`, none in headers.

## 10. Headers and Structure
- `#pragma once` (or the project's include guards).
- Include what you use; forward-declare to cut includes.
- Include order: own header, project, third-party, standard; each group sorted.
- Headers contain declarations, templates, `constexpr`/`inline` only.
- Everything in the project namespace, nested per module (`<project>::<module>`), internals in `detail`. Anonymous namespace for translation-unit-local helpers; no `static` free functions in new code.
- No macros for constants or functions. Macros only for conditional compilation, uppercase with project prefix.
- Public API documented in the header, Doxygen syntax (`///`, `@brief`, `@param`, `@return`, `@throws`, `@pre`) unless the project uses another.

## 11. Templates
- C++20 concepts, not SFINAE. `if constexpr` over tag dispatch.
- Minimal template code in headers; move non-dependent logic to `.cpp`.
- `static_assert` with a clear message for compile-time invariants.

## 12. Concurrency
- `std::jthread` over `std::thread`.
- `std::scoped_lock` / `std::lock_guard` / `std::unique_lock`; never manual `lock()`/`unlock()`.
- `std::atomic`; `seq_cst` by default, weaker order only if justified and commented.
- `mutable` mutexes when guarding state modified in `const` methods.
- Never hold a lock while calling callbacks or doing I/O.
- `std::condition_variable` waits use a predicate.
- GUI: widgets touched only on the GUI thread; cross-thread updates via queued signals or `QMetaObject::invokeMethod` (Qt), or the toolkit's equivalent.

## 13. Performance
- Move over copy; never `std::move` a local being returned (disables NRVO).
- No `shared_ptr` copies in hot paths.
- Avoid virtual calls and allocations in tight loops when measured to matter.
- `string_view` / `span` at API boundaries.
- Google Benchmark before and after any optimization.

## 14. Naming (if the project has no convention)
- Types and concepts: `PascalCase`
- Functions and variables: `snake_case` (or `camelCase` if the project uses it, consistently)
- Private members: `member_`
- Constants: `kPascalCase` or `UPPER_CASE`
- Namespaces: lowercase
- Files: `snake_case.hpp` / `snake_case.cpp`
