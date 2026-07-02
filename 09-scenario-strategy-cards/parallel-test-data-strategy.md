# Parallel Test Data Strategy

```mermaid
flowchart TD
    A[Parallel tests] --> B[Need data]
    B --> C{Shared data?}
    C --> D[Risk of collision]
    D --> E[Generate unique data]
    C --> F[Read-only reference data]
    F --> G[Safe to reuse]
    E --> H[Cleanup after test]
```

## Strategy

- Generate unique data per test when data changes.
- Reuse only read-only reference data.
- Cleanup through API where possible.

## Watch-outs

- Same user/account in parallel can cause false failures.
- Deleting shared data can break another test.
- Test data needs naming conventions.

## Interview line

For parallel testing, I isolate mutable data so tests do not fail because they are fighting over the same records.
