---
title: Prefer Context or Slots Over Fragile Child Cloning
impact: HIGH
impactDescription: improves compatibility with async/server/client composition boundaries
tags: composition, context, cloneElement, children
---

## Prefer Context or Slots Over Fragile Child Cloning

`cloneElement` can fail or become brittle when children are opaque, async, or server-referenced.

**Incorrect (fragile):**

```tsx
function ThemeProvider({ children }: { children: React.ReactNode }) {
  return React.Children.map(children, (child) =>
    React.isValidElement(child) ? React.cloneElement(child, { theme: 'dark' }) : child
  )
}
```

**Correct (boundary-safe):**

```tsx
const ThemeContext = createContext('light')

function ThemeProvider({ children }: { children: React.ReactNode }) {
  return <ThemeContext.Provider value="dark">{children}</ThemeContext.Provider>
}
```

Prefer context, render props, or explicit slot APIs for cross-tree data flow.
