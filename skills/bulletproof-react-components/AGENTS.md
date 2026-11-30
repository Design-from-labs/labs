# Building Bulletproof React Components

**Version 1.1.0**\
Andrew Ulloa\
February 2026

> **Note:**\
> This guide is optimized for agent workflows that generate, refactor, and review
> React and Next.js component code in hostile runtime conditions.

---

## Abstract

Most component bugs appear outside the happy path: SSR, hydration, portals, concurrent rendering, hidden trees, and server-to-client boundaries. This guide defines 10 hardening rules that prioritize correctness and survivability over local success.

---

## Table of Contents

1. [Server and Hydration Safety](#1-server-and-hydration-safety) — **CRITICAL**
   - 1.1 [Keep Browser APIs Out of Server Render Paths](#11-keep-browser-apis-out-of-server-render-paths)
   - 1.2 [Prevent Hydration Mismatch and Flicker](#12-prevent-hydration-mismatch-and-flicker)
2. [Reuse and Composition Safety](#2-reuse-and-composition-safety) — **HIGH**
   - 2.1 [Avoid Hardcoded IDs in Reusable Internals](#21-avoid-hardcoded-ids-in-reusable-internals)
   - 2.2 [Prefer Context/Slots Over Fragile Child Cloning](#22-prefer-contextslots-over-fragile-child-cloning)
   - 2.3 [Bind to the Correct Window in Portal Contexts](#23-bind-to-the-correct-window-in-portal-contexts)
3. [Runtime and Transition Safety](#3-runtime-and-transition-safety) — **HIGH**
   - 3.1 [Deduplicate Request-Scoped Server Work with cache()](#31-deduplicate-request-scoped-server-work-with-cache)
   - 3.2 [Use startTransition for Transition-Aware Updates](#32-use-starttransition-for-transition-aware-updates)
   - 3.3 [Clean Up Global Side Effects in Hidden Activity Trees](#33-clean-up-global-side-effects-in-hidden-activity-trees)
4. [Security and Future Safety](#4-security-and-future-safety) — **HIGH**
   - 4.1 [Taint Sensitive Server Values Before Crossing Unknown Boundaries](#41-taint-sensitive-server-values-before-crossing-unknown-boundaries)
   - 4.2 [Use State, Not Memo, for Correctness Persistence](#42-use-state-not-memo-for-correctness-persistence)

---

## 1. Server and Hydration Safety

### 1.1 Keep Browser APIs Out of Server Render Paths

Do not read `window`, `document`, `localStorage`, or `matchMedia` during server render. Move browser-only reads into effects or pre-hydration scripts.

Reference: `rules/server-browser-apis.md`

### 1.2 Prevent Hydration Mismatch and Flicker

Ensure server markup matches hydrated markup. For client-derived initial state (theme, locale, preference), set DOM synchronously before paint when needed.

Reference: `rules/hydration-no-flicker.md`

## 2. Reuse and Composition Safety

### 2.1 Avoid Hardcoded IDs in Reusable Internals

Never rely on a global hardcoded ID in a reusable component. Use `useId()` or scoped refs to support multiple instances safely.

Reference: `rules/instance-useid.md`

### 2.2 Prefer Context/Slots Over Fragile Child Cloning

Avoid `cloneElement` as the primary data propagation strategy. Prefer context or explicit composition APIs that survive server/async boundaries.

Reference: `rules/composition-context-over-clone.md`

### 2.3 Bind to the Correct Window in Portal Contexts

Use `ownerDocument` and `defaultView` from a rendered node instead of assuming the global `window`.

Reference: `rules/portal-owner-document.md`

## 3. Runtime and Transition Safety

### 3.1 Deduplicate Request-Scoped Server Work with cache()

When repeated server reads occur in the same request, wrap expensive functions in `cache()` to avoid duplicate work.

Reference: `rules/concurrent-react-cache.md`

### 3.2 Use startTransition for Transition-Aware Updates

When transition animation behavior depends on update priority, run non-urgent updates inside `startTransition`.

Reference: `rules/transition-start-transition.md`

### 3.3 Clean Up Global Side Effects in Hidden Activity Trees

Hidden preserved trees still keep DOM side effects alive unless you disable them. Explicitly clean up style tags, listeners, and global mutations.

Reference: `rules/activity-global-side-effects.md`

## 4. Security and Future Safety

### 4.1 Taint Sensitive Server Values Before Crossing Unknown Boundaries

If sensitive values may pass through components you do not control, taint them so React throws when they leak to client boundaries.

Reference: `rules/leak-taint-sensitive-data.md`

### 4.2 Use State, Not Memo, for Correctness Persistence

`useMemo` is an optimization hint. If correctness depends on persistence, store canonical values in state or a durable source.

Reference: `rules/future-state-over-memo-correctness.md`

---

## Review Checklist

- [ ] Server render path contains no browser API reads
- [ ] Hydration path has no mismatch or visual flash
- [ ] Multiple component instances do not conflict
- [ ] Portal/iframe behavior binds to the correct document/window
- [ ] Request-scoped server reads are deduplicated when repeated
- [ ] Transition-sensitive updates are wrapped in `startTransition` when needed
- [ ] Hidden trees do not leave global side effects active
- [ ] Sensitive values are tainted before crossing unknown boundaries
- [ ] Correctness does not rely on `useMemo` cache persistence
- [ ] Regression tests exist for each failure mode found
