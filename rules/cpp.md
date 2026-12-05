---
paths:
  - "**/*.cpp"
  - "**/*.hpp"
  - "**/*.h"
  - "**/*.cc"
  - "**/*.cxx"
---

# C++ Coding Guidelines

Extends `general.md`. Build files: `cmake.md`. The C++ standard is the one set in `CMakeLists.txt`. Use only the features it provides. Code builds without warnings under the project's warning settings, and it follows the `clang-format` and `clang-tidy` configurations. Reference: C++ Core Guidelines.

## 1. Physical Architecture
Apply `architecture.md`. Layout for non-trivial projects (unless the project has its own, and small ones stay flat):
```
include/<project>/<module>/*.hpp   # public headers only
src/<module>/*.cpp, *_impl.hpp     # implementation, private headers
apps/<app>/main.cpp                # thin composition roots
tests/<module>/                    # mirrors src/
```
- Component = `.hpp`/`.cpp` pair with one responsibility. The `.cpp` includes its own header first.
- One CMake target per module (`cmake.md`). Executables only parse args, configure, wire, and call libraries.
- No include cycles between headers. Break library cycles by extraction or interface inversion.
- Public headers minimal: forward-declare, and include only lightweight headers. Third-party types in public signatures only when they are a documented part of the contract.
- Private headers (`src/<module>/`) and `detail` namespaces stay inside their module.
- PIMPL (`std::unique_ptr<Impl>`, destructor defined in the `.cpp`) for public classes with internals that change often, heavy dependencies, or stable-ABI needs.
- Runtime boundary: abstract interface (pure virtuals) owned by the consumer. Compile-time customization: concept-constrained templates, only when a second use exists.
- OS APIs, hardware, third-party SDKs wrapped in an adapter library behind your own interface. `#ifdef` only there.
- Shared libraries: cross the ABI with a C API (`extern "C"`, opaque handles). Use STL types, exceptions, or inline-changing classes across it only with the same toolchain and flags. Any change to exported layout, vtable order, or inline functions is an ABI break: report it, and bump the target's `SOVERSION` (`cmake.md`).
- Language bindings (pybind11, SWIG, C++/CLI, MEX) are adapters: their own target, a thin layer over the public C++ API, with C++ exceptions translated to the target language.
- Initialize non-trivial globals whose constructors depend on other globals (static init order) with function-local statics or explicit init from the composition root.
- Translate exceptions at each boundary that cannot propagate them (C APIs, C callbacks, threads, `noexcept`).

## 2. Resource Management
- RAII for every resource. Wrap C handles (`unique_ptr` + custom deleter).
- Rule of Zero. If you write one special member, declare all five (`= default` / `= delete`).
- Ownership: `unique_ptr` by default. `shared_ptr` only for genuinely shared ownership. `T*` non-owning, nullable. `T&` non-owning, non-null. Smart pointers as parameters only to transfer or share ownership.

## 3. Types and Values
- `enum class` only.
- Fixed-width integers for data with defined size. `std::size_t` for sizes and indices.
- Use C++ casts: `reinterpret_cast` / `const_cast` with a justifying comment. `std::bit_cast` for type punning.
- Vocabulary types: `std::optional`, `std::variant`, `std::span`, `std::string_view`, `std::expected` (when the standard provides it, else the project equivalent).
- Strong types (`UserId`, `Meters`) where mixing would be a bug.

## 4. Functions
- Parameter passing: cheap trivially-copyable (≤ 2 words) by value. Read-only expensive `const T&` / `string_view` / `span<const T>`. Sink by value then `std::move`.
- Return by value. Struct or tuple with structured bindings for multiple results. Prefer return values over out-parameters.
- `noexcept` when it cannot throw. Mandatory for move constructor/assignment, `swap`, destructors.
- `[[nodiscard]]` on results that must not be ignored (errors, factories, pure queries).
- Never return references, views, or spans to locals or temporaries. Document view lifetimes.
- Lambdas: explicit captures when the lambda outlives the scope.

## 5. Classes
- Establish invariants in constructors. `class` with private data when there are invariants, `struct` otherwise.
- Single-argument constructors and conversion operators: `explicit`.
- Polymorphic bases: `public virtual` destructor, or `protected` non-virtual. Delete copy.
- `override` (and `final` where appropriate) on every override.
- Non-member, non-friend functions when no private access is needed.

## 6. Error Handling
- Follow the project's strategy. If the project has none: exceptions for exceptional, non-local failures (constructor invariants, I/O). `std::expected` / `std::optional` for expected, locally handled failures (parsing, lookups).
- Destructors never throw. At least the basic exception guarantee. Strong where cheap.
- `assert` / contracts for programmer errors and internal invariants.

## 7. Undefined Behavior
Never rely on it: signed overflow, shifts by negative or ≥ width, out-of-bounds access, dangling references/iterators/views, use after move, uninitialized variables, data races, strict aliasing violations, unaligned access.

## 8. Standard Library
- Standard algorithms and ranges over hand-written loops when clearer.
- Default container `std::vector`. `std::unordered_map` for lookup unless ordering is needed. Justify `std::list` / `std::deque`.
- `string_view` for read-only string parameters. Never store one without guaranteeing the owner outlives it.
- `std::format` / `std::print` when the standard provides them, else `fmt`.
- `std::filesystem` for paths. `std::chrono` with explicit units.
- No `using namespace`.

## 9. Headers and Structure
- Include what you use. Forward-declare to cut includes.
- Headers contain declarations, templates, `constexpr`/`inline` only.
- Everything in the project namespace, nested per module (`<project>::<module>`), internals in `detail`. Anonymous namespace for translation-unit-local helpers.
- Macros only for conditional compilation, uppercase with project prefix.
- Public API documented in the header, Doxygen syntax (`///`, `@brief`, `@param`, `@return`, `@throws`, `@pre`) unless the project uses another.

## 10. Templates
- Constrain templates with concepts. `if constexpr` over tag dispatch.
- Minimal template code in headers. Move non-dependent logic to `.cpp`.

## 11. Concurrency
- `std::jthread` over `std::thread`.
- `std::scoped_lock` / `std::lock_guard` / `std::unique_lock`.
- `std::atomic`. `seq_cst` by default, weaker order only if justified and commented.
- Never hold a lock while calling callbacks or doing I/O.
- GUI: widgets touched only on the GUI thread. Cross-thread updates via queued signals or `QMetaObject::invokeMethod` (Qt), or the toolkit's equivalent.

## 12. Performance
- Never `std::move` a local being returned (disables NRVO).
- No `shared_ptr` copies in hot paths.
- Google Benchmark before and after any optimization.

## 13. Naming (if the project has no convention)
- Types and concepts: `PascalCase`
- Functions and variables: `snake_case` (or `camelCase` if the project uses it, consistently)
- Private members: `member_`
- Constants: `kPascalCase` or `UPPER_CASE`
- Namespaces: lowercase
- Files: `snake_case.hpp` / `snake_case.cpp`
