# Core Test Strategies

```mermaid
flowchart TD
    A[Change request] --> B[Risk level]
    B --> C[Smoke scope]
    B --> D[Regression scope]
    B --> E[Exploratory scope]
    C --> F[Fast confidence]
    D --> G[Release confidence]
    E --> H[Unknown risk discovery]
    F --> I[Release input]
    G --> I
    H --> I
```

## My core approach

- Start with risk, not random test count.
- Separate smoke, sanity, regression, and exploratory testing clearly.
- Convert stable repeated checks into automation.

## Interview line

My test strategy is risk-first: critical flows get fast smoke coverage, high-impact areas get regression depth, and uncertain areas get exploratory validation.
