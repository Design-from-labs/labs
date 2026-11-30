---
title: Avoid Hardcoded IDs in Reusable Internals
impact: HIGH
impactDescription: prevents multi-instance collisions and cross-instance interference
tags: instances, useId, reusable-components, ids
---

## Avoid Hardcoded IDs in Reusable Internals

Reusable components must not rely on global IDs like `id="theme"` internally.

**Incorrect (collision prone):**

```tsx
function ThemeProvider({ children }: { children: React.ReactNode }) {
  return <div id="theme-root">{children}</div>
}
```

**Correct (instance-safe):**

```tsx
function ThemeProvider({ children }: { children: React.ReactNode }) {
  const id = useId()
  return <div id={id}>{children}</div>
}
```

When component internals require DOM lookup, use `useId()` or refs so multiple instances remain isolated.
