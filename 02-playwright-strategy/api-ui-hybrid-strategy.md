# Playwright API + UI Hybrid Flow

```mermaid
flowchart TD
    A[Test setup needed] --> B{Can API create state faster?}
    B --> C[Use API for setup]
    B --> D[Use UI setup only if UI behavior is under test]
    C --> E[Open UI]
    E --> F[Validate user journey]
```

## Quick strategy

- Use API for setup, cleanup, and backend validation.
- Use UI for business journey validation.
- Avoid slow UI steps when API can safely prepare data.

## Interview line

I combine API and UI testing so tests stay fast while still validating real user behavior.
