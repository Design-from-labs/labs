---
title: Taint Sensitive Server Values Before Crossing Unknown Boundaries
impact: HIGH
impactDescription: blocks accidental serialization of sensitive server data to clients
tags: security, server-components, taint, serialization
---

## Taint Sensitive Server Values Before Crossing Unknown Boundaries

If a sensitive value may flow through components you do not control, taint it so React throws if it reaches client boundaries.

**Example:**

```tsx
import { experimental_taintUniqueValue } from 'react'

async function Dashboard() {
  const user = await getUser()

  experimental_taintUniqueValue(
    'Do not pass token to the client.',
    user,
    user.token
  )

  return <UserThemeConfig user={user} />
}
```

Use value tainting for specific secrets and object tainting for broader deny-lists when needed.
