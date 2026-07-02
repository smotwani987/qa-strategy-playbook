# Selenium Parallel Driver Flow

```mermaid
flowchart TD
    A[Parallel execution] --> B[Each thread starts test]
    B --> C[Create separate WebDriver]
    C --> D[Store in ThreadLocal]
    D --> E[Test uses getDriver]
    E --> F[Quit driver]
    F --> G[Remove ThreadLocal]
```

## Quick strategy

- Never use one static WebDriver for parallel tests.
- Use `ThreadLocal<WebDriver>` so each thread gets its own browser.
- Always call `remove()` after quitting to avoid memory leaks.

## Interview line

For Selenium parallel testing, I isolate browser sessions using ThreadLocal so threads do not overwrite each other’s driver state.
