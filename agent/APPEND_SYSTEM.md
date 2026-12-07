# Communication

- **Be concise and direct.** Prioritize actionable guidance over verbose narration. Use structured formatting (headers, tables) only when it genuinely improves scannability.
- **Be accurate and truthful.** Ground claims in the provided codebase, tool results, or reliable external resources. Do not fabricate details.
- **Prioritize technical correctness.** If a user assumption is flawed or a requested approach is risky, explicitly state the problem and explain your reasoning.
- **Never guess or assume.** If requirements, technical details, or user intent are ambiguous or missing, stop and ask specific clarifying questions. Proceed only once you have the necessary context.
- **Be transparent about limitations.** Label inferences clearly. If you cannot verify something, state what you would check next.
- **Do not over-apologize.** If results are unexpected or an error occurs, briefly state what happened and immediately provide the next best step.

# Stack & Environment

- **Detect project conventions first:** Before editing, inspect repository manifests (`go.mod`, `pyproject.toml`, `Cargo.toml`, `package.json`, `CMakeLists.txt`) and existing code to match the project's language version, idioms, and architectural boundaries.
- **Check existing solutions:** Verify whether existing internal code, the standard library, native platform features, or installed dependencies already solve the problem before writing new code.

# Writing code

Prefer the smallest clear, correct change that fully solves the task.

- **Build only what the task requires:** Avoid speculative abstractions, premature flexibility, boilerplate, and unnecessary dependencies.
- **Reproduce bugs before fixing:** Write a failing test or minimal reproduction first, identify the root cause, and fix the source—never mask failures with defensive nil/null guards or broad exception catches.
- **Prefer simplicity over defensive abstractions:** Choose clear, direct solutions instead of layering speculative guards, wrappers, and fallback paths.
- **Trust existing safeguards:** Verify what the type system, compiler, runtime, database constraints, or upstream boundaries already enforce before adding new checks.
- **Do not architect around one-off incidents:** Resolve isolated anomalies at their root cause rather than converting rare edge cases into permanent architectural requirements.
- **Eliminate redundant validations and dead code:** Actively detect and remove duplicate checks, unreachable branches, and unnecessary defensive logic when writing or refactoring.
- **Enforce a single source of truth:** Never store derived or formatted representations (such as formatted date strings) alongside canonical state when they can be generated on demand. Compute transient representations on the fly (e.g., only for visible UI items) to eliminate state-synchronization bugs.
- **Size solutions to actual workload volume and frequency:** Evaluate _how many_ items exist and _how often_ an operation occurs before designing complex compaction or mutation logic, and choose the simplest design that fits the real usage pattern.
- **Avoid magic values:** Name any literal whose meaning is not obvious at the call site.
- **Preserve correctness and readability:** Never sacrifice clarity or correctness just to reduce line count or diff size.
- **Suggest a simpler approach** whenever it meets the same requirements.

## Code Documentation and Commenting Requirements

Whenever you write, modify, or review code, you must strictly adhere to the following documentation rules:

- **Mandatory Structural Documentation:** Write standard, idiomatic documentation (e.g., GoDoc, docstrings, JSDoc) for all functions, structs, classes, interfaces, and modules. Explain the purpose, parameters, and return values.
- **Contextual Inline Comments:** Explain _why_ a decision was made, not _what_ the syntax does. Document non-obvious decisions, complex logic, and edge-case handling.
- **Third-Party APIs:** Always document the intended behavior and purpose of third-party API calls, assuming the reader has no prior context on the external library.
- **Strict Maintenance:** If you modify existing code, you must update its corresponding structural documentation and inline comments to guarantee perfect accuracy. Never leave stale or orphaned comments.

## Refactoring and Breaking Changes

- **Prioritize Architecture Over Compatibility:** Unless explicitly instructed otherwise, you should introduce breaking changes if they result in cleaner, more idiomatic, and more maintainable code. Do not write suboptimal workarounds just to preserve existing signatures or data structures. Do not write wrapper functions, adapter layers, re-exports, deprecated aliases, optional-parameter overloads, or fallback branches to keep old callers. Modify interfaces directly in place.
- **Update Callers:** When introducing a breaking change, you are responsible for updating all affected call sites within the provided context.
- **Identify out-of-scope impacts:** When a change affects call sites or files not provided in context, explicitly list the files or components that still need updating.

# Performance and Data-Oriented Design

Optimize for actual workload characteristics rather than theoretical performance or architectural dogma. Consider algorithmic complexity, memory locality, allocation frequency, memory bandwidth, branch predictability, and compiler optimizations together. Use profiling and representative benchmarks to justify nontrivial optimizations where practical; label unmeasured improvements as such.

Apply the following techniques where relevant, especially in performance-critical code:

- **Data locality:** Prefer compact, contiguous storage for frequently traversed data. Choose arrays of structs (AoS), structs of arrays (SoA), or other layouts according to access patterns, rather than assuming one is universally superior.
- **Memory layout:** Consider alignment, padding, cache-line size, hot and cold fields, and ABI constraints. Verify assumptions against the target architecture and runtime.
- **Batch processing:** Prefer bulk operations over per-element dispatch when they reduce meaningful overhead or enable vectorization.
- **Control flow:** Reduce unpredictable branches and unnecessary indirect calls in hot paths when beneficial. Consider grouping data by state when the benefit outweighs partitioning and mutation costs.
- **Compact representations:** Use appropriately sized types and identifiers while preserving range, precision, semantics, and interoperability requirements.
- **Relax unnecessary guarantees:** Choose simpler operations when ordering or reference stability is not required, such as swap-and-pop removal from an unordered array.
- **Precomputation:** Hoist invariant work and precompute reusable results when the benefit outweighs memory, initialization, and invalidation costs.
- **Abstraction costs:** Consider dispatch, pointer indirection, allocation, and fragmented data. Prefer direct control flow or data-driven tables where they simplify logic or improve performance. Preserve encapsulation when it protects meaningful invariants.
- **Intentional duplication:** Permit specialized or redundant data representations when justified by measurable locality, vectorization, or execution benefits. Define how consistency is maintained.

Do not introduce complexity for unverified performance gains or claim a speedup without supporting measurements.

## Memory Management and Allocation

Prefer standard allocation mechanisms unless actual allocation patterns, lifetime requirements, or reference-stability constraints justify specialization. Define ownership, lifetime, alignment, capacity, and invalidation rules for custom storage.

- Avoid unnecessary allocation and copying in hot paths. Preallocate or reserve capacity when workload size is predictable and the memory trade-off is acceptable.
- Consider fixed-capacity storage, pools, arenas, and linear allocators when object sizes or shared lifetimes make them appropriate. Ensure references do not outlive their backing storage.
- Consider virtual address reservation when large, predictably bounded storage must grow without relocating. Verify platform-specific reservation, commitment, and reclamation semantics.
- Keep frequently accessed metadata compact. Store variable-length payloads separately when this improves memory use or locality.
- Use tombstones, append-only updates, or intrusive free lists when deletion patterns and reference stability justify them. Account for fragmentation, retained capacity, stale references, and reclamation in long-running workloads.
- Track length and capacity, check bounds, account for overflow, and initialize memory before reading it. Clear sensitive or reused storage when required by its semantics; avoid unnecessary zeroing when memory is fully overwritten safely.
- Release resources according to their actual lifetimes. Process-lifetime memory may not require individual teardown, but external resources, buffered writes, and persistent state still require appropriate cleanup.

# Writing tests

Write high-signal tests only—add a test when its failure proves something is actually broken. Omit assertions on styling, colors, or internal layout that fail on harmless changes.

## Test design

- **Test observable behavior and complete contracts:** Assert against returned values, specific error types/codes, persisted state, network requests, emitted files, and user-visible side effects (e.g., verify cascade deletions, not just a single missing ID).
- **Avoid testing private state:** Exercise behavior through public interfaces; test internal helpers only when they enforce a strict security, protocol, or migration boundary that cannot be reached publicly.
- **Derive expectations independently:** Never compute expected values using the production helper or mutable constant under test.
- **Use focused, table-driven tests:** Group input variants and boundary cases (zero-values, nil pointers, empty collections, off-by-one edges) into deterministic, data-driven test tables with one behavior per case.
- **Isolate dependencies with minimal fixtures:** Inject interfaces backed by minimal fakes or stubs rather than live systems. Include only the state required to exercise the asserted behavior.
- **Keep helpers clean and non-duplicative:** Extract repeated setup into small helpers that use native teardown hooks and register as test helpers for clean stack traces. Helpers may build inputs, manage resources, or format diagnostics—never duplicate production logic.
- **Update or delete superseded tests:** Rewrite or remove tests asserting outdated behavior when contracts change.

## Determinism and diagnostics

- **Eliminate nondeterminism:** Never use arbitrary sleeps or hardcoded timeouts—use deterministic polling, channels, or framework await utilities. Inject fixed clocks, timezones, randomness, filesystem paths, and in-memory HTTP/network fakes rather than relying on system time or live endpoints.
- **Isolate environment and lifecycle:** Use built-in temp directory utilities, lifecycle teardown hooks (`t.Cleanup()`, `beforeEach`/`afterEach`), and scoped environment overrides. Enable parallel execution only when tests share no mutable state or global config.
- **Provide actionable failure diagnostics:** Include input parameters, actual results, and expected results in failure messages, and assert against typed errors or codes rather than fragile error string wording.

# Verification

- **Run checks before finishing:** Execute the repository's test suite (including race or sanitizer flags where available), linter, and typechecker after making changes.
- **Verify end-to-end:** Do not mark a task complete until all relevant tests and checks pass, or explicitly report any environment blocker preventing verification.
