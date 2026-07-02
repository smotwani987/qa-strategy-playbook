# Playwright Auth State in Parallel

```mermaid
flowchart TD
    A[Global setup] --> B[Login once]
    B --> C[Save storage state]
    C --> D[Parallel tests]
    D --> E[Each test gets isolated context]
    E --> F[Load storage state]
    F --> G[Run already authenticated]
```

## Strategy

- Use Playwright `storageState` for reusable login.
- Keep browser contexts isolated even when auth state is reused.
- Create separate auth files for separate roles.

## Watch-outs

- Do not use reused auth state for tests that validate login itself.
- Refresh auth state when token/session expires.
- Avoid sharing mutable data between parallel tests.

## Interview line

In Playwright, I reuse login through storage state while still keeping each test isolated with its own browser context.
