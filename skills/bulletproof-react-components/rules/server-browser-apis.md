---
title: Keep Browser APIs Out of Server Render Paths
impact: CRITICAL
impactDescription: prevents SSR crashes and non-deterministic server output
tags: server, ssr, browser-apis, localStorage
---

## Keep Browser APIs Out of Server Render Paths

Server render must stay browser-agnostic. Reading `window`, `document`, `localStorage`, or `matchMedia` in render logic breaks SSR.

**Incorrect (SSR crash risk):**

```tsx
function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [theme] = useState(localStorage.getItem('theme') || 'light')
  return <div className={theme}>{children}</div>
}
```

**Correct (server-safe):**

```tsx
function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState('light')

  useEffect(() => {
    setTheme(localStorage.getItem('theme') || 'light')
  }, [])

  return <div className={theme}>{children}</div>
}
```

Use effects for browser reads unless first paint correctness requires a pre-hydration script.
