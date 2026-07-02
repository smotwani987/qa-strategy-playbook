# Selenium Framework Design Flow

```mermaid
flowchart TD
    A[Test requirement] --> B[Base test]
    B --> C[ThreadLocal driver]
    C --> D[Page object]
    D --> E[TestNG test]
    E --> F[Assertion]
    F --> G[Report + screenshot]
```

## Quick strategy

- Keep driver setup centralized.
- Keep locators/actions inside page objects.
- Keep tests focused on business validation.

## Interview line

My Selenium framework is built around thread-safe execution, clean POM, explicit waits, and useful reports.
