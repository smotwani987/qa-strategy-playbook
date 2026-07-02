# Playwright Auth State Flow

```mermaid
flowchart TD
    A[Login needed] --> B{Is login being tested?}
    B --> C[Yes: perform login in test]
    B --> D[No: reuse storage state]
    D --> E[Create auth state once]
    E --> F[Load per project/context]
    F --> G[Run tests already authenticated]
```

## Quick strategy

- Do not log in repeatedly when login is not under test.
- Use storage state to speed up authenticated tests.
- Keep role-based auth states separate.

## Interview line

In Playwright, I avoid repeated login by using storage state while keeping tests isolated through browser contexts.
