# Selenium POM Flow

```mermaid
flowchart TD
    A[Test case] --> B[Page method]
    B --> C[Locator]
    B --> D[Action]
    D --> E[Return next page or result]
    E --> F[Assertion in test]
```

## Quick strategy

- Page objects should represent user actions.
- Tests should not directly manage locators.
- Common methods belong in BasePage.

## Interview line

POM helps me keep Selenium tests readable, reusable, and easier to update when UI changes.
