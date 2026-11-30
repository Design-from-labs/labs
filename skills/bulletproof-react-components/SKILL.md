---
name: bulletproof-react-components
description: Hardens React and Next.js components against SSR, hydration, multiple instances, concurrent rendering, async composition, portals, transitions, hidden activity trees, data leaks, and future React behavior changes. Use when building or reviewing components, providers, hooks, UI primitives, and app-shell code in React/Next.js, especially when reliability or robustness is a priority.
---

# Building Bulletproof React Components

Apply these rules when building or reviewing reusable React and Next.js components.

## Server-Proof

See [server-browser-apis.md](./rules/server-browser-apis.md) for:
- Browser API safety in SSR paths
- Deferring client-only reads to effects
- Avoiding server crashes from `window` and `localStorage`

## Hydration-Proof

See [hydration-no-flicker.md](./rules/hydration-no-flicker.md) for:
- Preventing hydration mismatch and visual flash
- Pre-hydration DOM sync patterns
- Safety notes for inline scripts

## Instance-Proof

See [instance-useid.md](./rules/instance-useid.md) for:
- Why hardcoded IDs are brittle
- `useId()` patterns for reusable internals
- Multi-instance safety checks

## Concurrent-Proof

See [concurrent-react-cache.md](./rules/concurrent-react-cache.md) for:
- Request-scoped deduplication with `cache()`
- Avoiding duplicate server fetches
- Argument-shape pitfalls for cache hits

## Composition-Proof

See [composition-context-over-clone.md](./rules/composition-context-over-clone.md) for:
- Context over fragile `cloneElement` flows
- Composition patterns across async and server boundaries
- Safer data propagation choices

## Portal-Proof

See [portal-owner-document.md](./rules/portal-owner-document.md) for:
- Using `ownerDocument.defaultView`
- Binding listeners to the right window
- Portal, iframe, and pop-out compatibility

## Transition-Proof

See [transition-start-transition.md](./rules/transition-start-transition.md) for:
- When to use `startTransition`
- Transition-aware update patterns
- Responsiveness trade-offs

## Activity-Proof

See [activity-global-side-effects.md](./rules/activity-global-side-effects.md) for:
- Hidden tree side-effect risks
- Managing global `<style>` and document effects
- Cleanup patterns for preserved DOM

## Leak-Proof

See [leak-taint-sensitive-data.md](./rules/leak-taint-sensitive-data.md) for:
- Tainting sensitive server-only values
- Preventing accidental client serialization
- Boundary hardening guidance

## Future-Proof

See [future-state-over-memo-correctness.md](./rules/future-state-over-memo-correctness.md) for:
- Why memoization is not a correctness guarantee
- Using state for canonical persistent values
- Stability under future React behavior changes

## Full Guide

See [AGENTS.md](./AGENTS.md) for:
- Full consolidated reference
- 10-rule review checklist
