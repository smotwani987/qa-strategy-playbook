# Selenium Thread-Safe Driver Strategy

```mermaid
flowchart TD
    A[Parallel test starts] --> B[Thread A]
    A --> C[Thread B]
    B --> D[Driver A in ThreadLocal]
    C --> E[Driver B in ThreadLocal]
    D --> F[Test A actions]
    E --> G[Test B actions]
    F --> H[Quit + remove]
    G --> I[Quit + remove]
```

## Strategy

- Use `ThreadLocal<WebDriver>` for parallel TestNG execution.
- Never store WebDriver as one shared static instance.
- Clean up driver after every test method.

## Watch-outs

- Static page objects can still break parallel safety.
- Shared test data can create false failures.
- Always call `remove()` after `quit()`.

## Interview line

ThreadLocal gives each parallel test thread its own browser, preventing driver state collision.
