---
title: Bind Listeners to the Component's Actual Document
impact: HIGH
impactDescription: prevents broken shortcuts/events in portals, iframes, and pop-out windows
tags: portals, ownerDocument, window, event-listeners
---

## Bind Listeners to the Component's Actual Document

Global `window` assumptions fail when rendering in different browsing contexts.

**Incorrect (wrong window):**

```tsx
useEffect(() => {
  const onKeyDown = (e: KeyboardEvent) => {}
  window.addEventListener('keydown', onKeyDown)
  return () => window.removeEventListener('keydown', onKeyDown)
}, [])
```

**Correct (context-aware window):**

```tsx
const hostRef = useRef<HTMLDivElement>(null)

useEffect(() => {
  const win = hostRef.current?.ownerDocument.defaultView ?? window
  const onKeyDown = (e: KeyboardEvent) => {}
  win.addEventListener('keydown', onKeyDown)
  return () => win.removeEventListener('keydown', onKeyDown)
}, [])
```

Resolve document/window from a rendered node when event behavior should follow portal context.
