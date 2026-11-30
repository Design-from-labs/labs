---
title: Deduplicate Request-Scoped Server Work with cache()
impact: HIGH
impactDescription: removes duplicate async work during concurrent server rendering
tags: concurrent, server-components, cache, deduplication
---

## Deduplicate Request-Scoped Server Work with cache()

If the same server lookup can be called from multiple branches in one request, wrap it with `cache()`.

**Incorrect (duplicate query in same request):**

```tsx
async function getPrefs(userId: string) {
  return db.preferences.get(userId)
}
```

**Correct (request-scoped dedup):**

```tsx
import { cache } from 'react'

const getPrefs = cache(async (userId: string) => {
  return db.preferences.get(userId)
})
```

Use primitive arguments when possible. Inline object args can defeat cache hits due to reference inequality.
