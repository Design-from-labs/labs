---
title: Use startTransition for Transition-Aware Updates
impact: HIGH
impactDescription: keeps transition UX smooth and preserves input responsiveness
tags: transitions, startTransition, view-transition, responsiveness
---

## Use startTransition for Transition-Aware Updates

When updates are non-urgent and tied to transition UX, schedule them with `startTransition`.

**Incorrect (urgent update path):**

```tsx
function SettingsView() {
  const [advanced, setAdvanced] = useState(false)
  return <button onClick={() => setAdvanced((v) => !v)}>Toggle</button>
}
```

**Correct (transition-aware):**

```tsx
import { startTransition } from 'react'

function SettingsView() {
  const [advanced, setAdvanced] = useState(false)
  return (
    <button onClick={() => startTransition(() => setAdvanced((v) => !v))}>
      Toggle
    </button>
  )
}
```

Use immediate updates for truly urgent feedback; use transitions for non-urgent visual state shifts.
