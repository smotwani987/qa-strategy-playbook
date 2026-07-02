# Locator Strategy for Selenium and Playwright

```mermaid
flowchart TD
    A[Need element locator] --> B{Framework}
    B --> C[Playwright]
    C --> D[Role, text, label, test id]
    B --> E[Selenium]
    E --> F[ID, name, CSS, stable XPath]
    D --> G[Readable and stable locator]
    F --> G
```

## Strategy

- Prefer user-facing locators in Playwright.
- Prefer stable ID/CSS selectors in Selenium.
- Use XPath only when it is meaningful and stable.

## Watch-outs

- Avoid absolute XPath.
- Avoid DOM-position selectors.
- Ask developers for stable test IDs when needed.

## Interview line

My locator strategy is stability-first; I choose locators that survive UI changes and clearly express user intent.
