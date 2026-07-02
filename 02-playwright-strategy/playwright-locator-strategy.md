# Playwright Locator Strategy Flow

```mermaid
flowchart TD
    A[Need locator] --> B[Role/text/test id]
    B --> C{Stable and user-facing?}
    C --> D[Use it]
    C --> E[Ask for test id or improve DOM hook]
    E --> F[Avoid brittle XPath]
```

## Quick strategy

- Prefer role-based and user-facing locators.
- Use test IDs for stable automation hooks.
- Avoid brittle DOM-position locators.

## Interview line

My Playwright locator strategy focuses on user intent and stability, not fragile DOM paths.
