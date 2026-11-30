---
title: Use State, Not Memo, for Correctness Persistence
impact: HIGH
impactDescription: prevents correctness bugs when memo caches are discarded
tags: future-proof, useMemo, correctness, state
---

## Use State, Not Memo, for Correctness Persistence

`useMemo` is an optimization hint, not a semantic persistence guarantee.

**Incorrect (correctness depends on memo cache):**

```tsx
function ThemeProvider({ baseTheme, children }: Props) {
  const colors = useMemo(() => generateAccentColors(baseTheme), [baseTheme])
  return <div style={colors}>{children}</div>
}
```

**Correct (state for canonical value):**

```tsx
function ThemeProvider({ baseTheme, children }: Props) {
  const [colors, setColors] = useState(() => generateAccentColors(baseTheme))
  const [previousTheme, setPreviousTheme] = useState(baseTheme)

  if (baseTheme !== previousTheme) {
    setPreviousTheme(baseTheme)
    setColors(generateAccentColors(baseTheme))
  }

  return <div style={colors}>{children}</div>
}
```

If losing cached values can change behavior, move canonical data to state or a durable backing source.
