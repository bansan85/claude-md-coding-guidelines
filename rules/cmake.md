---
paths:
  - "**/CMakeLists.txt"
  - "**/*.cmake"
---

# CMake Guidelines

Extends `general.md`. Apply `architecture.md` for module structure.

- Target-based only: `target_link_libraries`, `target_include_directories`, `target_compile_features`. No global `include_directories`, `add_definitions`, or `CMAKE_CXX_FLAGS` hacks.
- The C++ standard is set once in `CMakeLists.txt`, never elsewhere.
- One target per module, with a namespaced alias (`<project>::<module>`) that consumers link.
- Visibility: `PRIVATE` by default; `PUBLIC` only if the dependency's types appear in public headers; `INTERFACE` for header-only. Same for include dirs. Keep the `PUBLIC` set minimal.
- Link what you include: every module whose header you include is a direct `target_link_libraries` dependency, never reached through a transitive `PUBLIC`.
- Tests: the project's framework, registered in CTest.
- Dependencies: the project's manager (vcpkg/Conan manifest with a baseline, `FetchContent` pinned to a commit or `URL_HASH`, or a pinned submodule), consumed as imported targets via `find_package`. Vendored code only in a third-party folder that records origin, version, and license.
- Shared libraries: `-fvisibility=hidden`, export via `GenerateExportHeader`. An ABI break bumps the target's `SOVERSION`; `VERSION` follows `project(VERSION)`.
