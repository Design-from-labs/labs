---
title: Clean Up Global Side Effects in Hidden Activity Trees
impact: HIGH
impactDescription: prevents hidden UI trees from leaking global visual or behavioral effects
tags: activity, side-effects, style-tag, cleanup
---

## Clean Up Global Side Effects in Hidden Activity Trees

Hidden preserved trees can keep global effects active unless explicitly disabled.

**Incorrect (global style remains active):**

```tsx
function DarkTheme({ children }: { children: React.ReactNode }) {
  return (
    <>
      <style>{`:root { --bg: #000; --fg: #fff; }`}</style>
      {children}
    </>
  )
}
```

**Correct (explicitly toggled):**

```tsx
function DarkTheme({ children }: { children: React.ReactNode }) {
  const styleRef = useRef<HTMLStyleElement>(null)

  useLayoutEffect(() => {
    const node = styleRef.current
    if (!node) return
    node.media = 'all'
    return () => {
      node.media = 'not all'
    }
  }, [])

  return (
    <>
      <style ref={styleRef} media="not all">{`:root { --bg: #000; --fg: #fff; }`}</style>
      {children}
    </>
  )
}
```

Any global mutation (classes, style tags, listeners) needs explicit lifecycle cleanup.
