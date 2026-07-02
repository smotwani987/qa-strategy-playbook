# Playwright Framework Design Flow

```mermaid
flowchart TD
    A[Test requirement] --> B[Fixture setup]
    B --> C[Page object/component]
    C --> D[Test step]
    D --> E[Assertion]
    E --> F[Trace/screenshot/report]
    F --> G[CI artifact]
```

## Quick strategy

- Keep setup in fixtures, UI behavior in page objects, and assertions in specs.
- Use Playwright context isolation for parallel-safe tests.
- Use trace viewer to debug failures quickly.

## Interview line

My Playwright framework separates setup, page behavior, test intent, and failure evidence.
