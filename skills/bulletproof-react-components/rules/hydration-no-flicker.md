---
title: Prevent Hydration Mismatch and Flicker
impact: CRITICAL
impactDescription: avoids hydration warnings and flash of incorrect UI state
tags: hydration, ssr, flicker, theme
---

## Prevent Hydration Mismatch and Flicker

Effects run after hydration. If client-only state controls initial visuals, you may get a flash and mismatch.

**Incorrect (flicker after hydration):**

```tsx
function ThemeShell({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState('light')
  useEffect(() => {
    setTheme(localStorage.getItem('theme') || 'light')
  }, [])
  return <div className={theme}>{children}</div>
}
```

**Correct (pre-hydration DOM sync):**

```tsx
function ThemeShell({ children }: { children: React.ReactNode }) {
  const id = useId()
  return (
    <>
      <div id={id}>{children}</div>
      <script
        dangerouslySetInnerHTML={{
          __html: `
            (function(){
              try {
                var t = localStorage.getItem('theme') || 'light';
                var el = document.getElementById('${id}');
                if (el) el.className = t;
              } catch (e) {}
            })();
          `,
        }}
      />
    </>
  )
}
```

If you inject scripts, ensure IDs are instance-safe and values are sanitized.
