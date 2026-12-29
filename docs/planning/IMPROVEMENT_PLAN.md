# typed-function: Phase 3 Improvement Plan

> **Status 2026-12-28**: Sprints 1-3 delivered except two open items — task 1.5
> (JS-vs-WASM benchmark) and task 3.7 (JSDoc `@example` coverage). Task lists:
> `PHASE_3_SPRINT_1_TODO.json` and `PHASE_3_SPRINT_3_TODO.json` (both in progress);
> sprint 2 archived at `docs/archive/PHASE_3_SPRINT_2_TODO.json`.

> **Mission**: Build upon the v5.0 TypeScript rewrite to complete WASM integration, extend type system support, and improve developer experience.

## Executive Summary

Following the successful v5.0 alpha release with TypeScript rewrite and fast-path optimization, Phase 3 focuses on:

1. ~~**WASM Integration Completion** - Fully utilize the compiled WebAssembly dispatch module~~ (done, e6147d7, dd6585f)
2. ~~**Modern Type System** - Add support for BigInt, Symbol, Map/Set, and modern JS primitives~~ (done, 318e34f)
3. ~~**Extended Fast Path** - Increase fast-path capacity from 6 to 10 signatures~~ (done, 87ac3ce)
4. **Developer Experience** - Enhanced debugging, better error messages, and tooling — error classes, error codes, debug events, signature inspector and performance utilities shipped (done, 4b1e424, e6147d7); the JSDoc `@example` sweep (task 3.7) is still open.

---

## Current State Assessment (updated 2026-12-28)

### Strengths
| Area | Status |
|------|--------|
| TypeScript Core | Complete - Full type safety |
| Fast-path Dispatch | 10 signature slots, 3 params (was 6 / 2) |
| Test Coverage | 98% statements, ~2000 test cases (see `TEST_PLAN.md`) |
| Documentation | API, migration, integration and architecture docs |
| v4.x Compatibility | Backward compatible (see `MIGRATION_GUIDE.md`) |

### Gaps Identified (all closed)
| Area | Issue | Priority |
|------|-------|----------|
| ~~WASM Integration~~ | ~~Bindings exist but not used in production dispatch~~ (done, e6147d7 — `dispatcher.ts` routes to WASM when `useWasm && isWasmAvailable()`) | ~~High~~ |
| ~~Test Coverage~~ | ~~WASM files excluded from coverage~~ (done — only `src/wasm/assembly/**` AssemblyScript sources stay excluded in `vitest.config.ts`) | ~~Medium~~ |
| ~~Fast-path Limits~~ | ~~Only 6 signatures, 2 params~~ (done, 87ac3ce) | ~~Medium~~ |
| ~~Modern Types~~ | ~~Missing BigInt, Symbol, Map/Set~~ (done, 318e34f — `src/core/type-registry.ts`) | ~~Medium~~ |
| ~~Error Consistency~~ | ~~Mixed error throwing approaches~~ (done, 4b1e424 — `src/core/errors.ts` + error factory) | ~~Low~~ |

---

## Phase 3 Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                    typed-function v5.1 (Phase 3)                      │
├──────────────────────────────────────────────────────────────────────┤
│  ENHANCED TYPE SYSTEM                                                 │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │ Built-in: number, string, boolean, Function, Array, Date,      │  │
│  │           RegExp, Object, null, undefined, any                 │  │
│  │ NEW:      BigInt, Symbol, Map, Set, WeakMap, WeakSet,         │  │
│  │           Promise, ArrayBuffer, TypedArray                     │  │
│  └────────────────────────────────────────────────────────────────┘  │
├──────────────────────────────────────────────────────────────────────┤
│  DISPATCH ENGINE                                                      │
│  ┌─────────────────────────┐  ┌─────────────────────────────────┐   │
│  │   Extended Fast Path    │  │   WASM Dispatch (Optional)      │   │
│  │   ────────────────────  │  │   ─────────────────────────────  │   │
│  │   • 10 signature slots  │  │   • Type mask comparison        │   │
│  │   • 3 param support     │  │   • Cache-based lookup          │   │
│  │   • Inlined type tests  │  │   • Fallback integration        │   │
│  └─────────────────────────┘  └─────────────────────────────────┘   │
├──────────────────────────────────────────────────────────────────────┤
│  DEVELOPER EXPERIENCE                                                 │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │ • Structured error classes with codes                          │  │
│  │ • Enhanced debug mode with event streaming                     │  │
│  │ • Signature introspection helpers                              │  │
│  │ • Performance profiling utilities                              │  │
│  └────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────┘
```

Note: `Promise` type support (bit 16) and `ArrayBuffer`/`TypedArray` beyond the
existing `BigInt64Array`/typed-array tests are not implemented; the shipped bit
assignments stop at `WeakSet` (bit 15) in `src/wasm/type-masks.ts`.

---

## Sprint Breakdown

### PHASE_3_SPRINT_1: WASM Integration Completion (High Priority)

**Goal**: Complete the WASM dispatch integration that was prepared but not utilized

| Task | Description | Estimated Hours |
|------|-------------|-----------------|
| 1.1 | ~~Create unified dispatcher that routes to WASM when available~~ (done, e6147d7 — `src/dispatch/dispatcher.ts`) | 2 |
| 1.2 | ~~Add WASM initialization hook to factory.ts~~ (done, dd6585f — `typed.init()` in `src/factory.ts`) | 1.5 |
| 1.3 | ~~Implement type mask synchronization between JS and WASM~~ (done, 16af967 — `registerCustomType` in `src/wasm/type-masks.ts`) | 2 |
| 1.4 | ~~Add WASM tests to coverage (remove exclusions)~~ (done — `test/wasm.test.ts`, `wasm-unified`, `wasm-bindings-loader`, `wasm-utils-coverage`; only `src/wasm/assembly/**` remains excluded) | 2 |
| 1.5 | **OPEN**: Create WASM performance benchmarks — only a WASM-fallback cost test exists (`test/performance.test.ts`, `describe('Performance: WASM Dispatch')`); no JS-vs-WASM dispatch comparison, and `benchmark/benchmark.mjs` has no WASM scenario | 1.5 |
| 1.6 | ~~Document WASM opt-in usage in README~~ (done, e6147d7 — README section "WASM Acceleration (Experimental)") | 1 |

**Expected Outcome**: ~~WASM dispatch working end-to-end with JS fallback~~ (done, e6147d7); benchmark comparison open (task 1.5)

---

### PHASE_3_SPRINT_2: Modern Types & Extended Fast Path (Medium Priority)

**Goal**: Expand type system and increase fast-path capacity

| Task | Description | Estimated Hours |
|------|-------------|-----------------|
| 2.1 | ~~Add BigInt type with proper bit mask~~ (done, 318e34f) | 1.5 |
| 2.2 | ~~Add Symbol type support~~ (done, 318e34f) | 1 |
| 2.3 | ~~Add Map and Set types~~ (done, 318e34f) | 1.5 |
| 2.4 | ~~Add WeakMap and WeakSet types~~ (done, 318e34f) | 1 |
| 2.5 | ~~Extend fast-path from 6 to 10 signature slots~~ (done, 87ac3ce) | 2 |
| 2.6 | ~~Support 3 parameters in fast-path~~ (done, 87ac3ce) | 2 |
| 2.7 | ~~Add tests for all new types~~ (done — `test/modern-types.test.ts`) | 2 |
| 2.8 | ~~Update type-masks.ts with new type bits~~ (done — bits 10-15 in `src/wasm/type-masks.ts`) | 1 |

**Expected Outcome**: ~~Full modern JavaScript type support~~ (done, 318e34f, 87ac3ce)

---

### PHASE_3_SPRINT_3: Developer Experience (Medium Priority)

**Goal**: Improve debugging, error handling, and tooling

| Task | Description | Estimated Hours |
|------|-------------|-----------------|
| 3.1 | ~~Create TypedFunctionError base class with error codes~~ (done, 4b1e424 — `src/core/errors.ts`) | 1.5 |
| 3.2 | ~~Standardize all error throwing to use error factory~~ (done, 4b1e424) | 2 |
| 3.3 | ~~Add error codes enum for programmatic handling~~ (done, 4b1e424 — `ErrorCode`, 23 codes TF101-TF999) | 1 |
| 3.4 | ~~Enhance debug mode with structured event emitter~~ (done, 4b1e424, e6147d7 — `DebugEventType` in `src/debug.ts`) | 2 |
| 3.5 | ~~Create signature introspection helper (formatted output)~~ (done, e6147d7 — `src/core/signature-inspector.ts`) | 1.5 |
| 3.6 | ~~Add performance timing utilities~~ (done, e6147d7 — `src/utils/performance.ts`) | 1.5 |
| 3.7 | **OPEN**: Update JSDoc with `@example` tags throughout — 40 tags exist in 9 files (`factory.ts`, `types.ts`, `bundler-compat.ts`, `debug.ts`, `performance.ts`, `signature-inspector.ts`, `errors.ts`, `minimal.ts`, `type-masks.ts`); none yet in the dispatch, parser, comparator, compiler, registry and conversion modules | 2 |

**Expected Outcome**: Professional-grade debugging and error handling — shipped (done, 4b1e424, e6147d7); JSDoc sweep open (task 3.7)

---

## Implementation Guidelines

### Code Standards

1. **Type Safety**: All new code must be fully typed TypeScript
2. **Test Coverage**: Maintain 70%+ coverage thresholds
3. **Documentation**: JSDoc for all public APIs
4. **Backward Compatibility**: No breaking changes to v5.0 API

### Testing Requirements

- Unit tests for each new type
- Integration tests for WASM dispatch
- Performance regression tests
- Edge case coverage

### File Naming Convention (actual layout, 2026-12-28)

```
src/core/type-registry.ts     # Built-in type constants and definitions (incl. BigInt, Symbol, Map, Set, WeakMap, WeakSet)
src/wasm/type-masks.ts        # Type bit assignments (bits 10-15 for the modern types)
src/dispatch/fast-path.ts     # 10-slot, 3-param fast-path dispatcher (extended in place)
src/core/errors.ts            # Error classes and ErrorCode enum (TF101-TF999)
```

The planned files `src/core/builtin-types.ts`, `src/core/modern-types.ts`,
`src/dispatch/extended-fast-path.ts` and `src/errors/index.ts` were not created;
the functionality lives in the files above.

---

## Success Criteria

| Metric | At plan start | Target | Actual (2026-12-28) |
|--------|---------|--------|----------------|
| Test Coverage (statements) | 89% | 85%+ (with WASM) | 98% (see `TEST_PLAN.md`) |
| Fast-path Signatures | 6 | 10 | 10 (done, 87ac3ce) |
| Fast-path Parameters | 2 | 3 | 3 (done, 87ac3ce) |
| Built-in Types | 11 | 17+ | 17 (done, 318e34f) |
| Error Codes | 0 | 10+ | 23 (done, 4b1e424) |
| WASM Dispatch | Unused | Production-ready | Opt-in production path with JS fallback (done, e6147d7) |

---

## Risk Assessment

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| WASM slower than JS for small cases | Medium | Low | Hybrid approach with threshold |
| New types break existing code | Low | High | Extensive compatibility tests |
| Extended fast-path code bloat | Medium | Low | Code generation, lazy loading |
| Browser compatibility issues | Low | Medium | Feature detection, graceful fallback |

---

## Timeline

| Sprint | Focus | Dependencies |
|--------|-------|--------------|
| Phase 3 Sprint 1 | WASM Integration | None |
| Phase 3 Sprint 2 | Modern Types + Fast Path | Sprint 1 |
| Phase 3 Sprint 3 | Developer Experience | Sprint 2 |

**Total Estimated Effort**: 30-35 hours across 3 sprints

---

## Appendix: New Type Bit Assignments

```
Existing (bits 0-9):
  number    = 0b0000000001  (bit 0)
  string    = 0b0000000010  (bit 1)
  boolean   = 0b0000000100  (bit 2)
  Function  = 0b0000001000  (bit 3)
  Array     = 0b0000010000  (bit 4)
  Date      = 0b0000100000  (bit 5)
  RegExp    = 0b0001000000  (bit 6)
  Object    = 0b0010000000  (bit 7)
  null      = 0b0100000000  (bit 8)
  undefined = 0b1000000000  (bit 9)

Shipped (bits 10-15, src/wasm/type-masks.ts):
  BigInt    = bit 10
  Symbol    = bit 11
  Map       = bit 12
  Set       = bit 13
  WeakMap   = bit 14
  WeakSet   = bit 15

Not implemented:
  Promise   = bit 16 (planned, never assigned)
```

---

*Phase 3 Improvement Plan - typed-function v5*
