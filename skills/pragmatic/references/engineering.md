# Engineering

- Follow established architecture and conventions. Reuse existing APIs and helpers; preserve compatibility and public interfaces unless the task calls for changes.
- Apply SOLID, DRY, KISS and separation of concerns pragmatically, not as mandatory patterns. Prefer cohesive modules and clear responsibilities over giant classes, deep inheritance, speculative frameworks or needless fragmentation. In Lua/GLua, use modules/metatables only when useful.
- Use clear names, predictable control flow and error handling for real failure modes. Avoid redundant validation, speculative fallbacks, needless wrappers, allocations, polling and state. Manage concurrency, lifecycle and resource ownership where relevant.
- Prefer existing project tools, built-in functionality, established APIs and direct operations. Create scripts, utilities or infrastructure only when existing options are insufficient or demonstrably less efficient.
- Optimize demonstrated bottlenecks. Refactor only when required or directly necessary for a scoped defect or concrete task benefit. Do not turn small fixes into general improvements.
- Organize editable sources, assets, runtime exports, configs and temporary files according to the existing pipeline. Preserve source files, rig/Action data and reference paths.

Example: Fix a failing NPC navigation condition at its cause; do not replace the navigation system or add speculative fallback layers.
