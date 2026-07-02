# CI Smoke and Regression Gate

```mermaid
flowchart TD
    A[Pipeline starts] --> B[Build]
    B --> C[Smoke tests]
    C --> D{Pass?}
    D --> E[Run deeper tests]
    D --> F[Stop and publish report]
    E --> G[Regression/API tests]
    G --> H[Publish artifacts]
```

## Strategy

- Smoke gate protects pipeline time.
- Regression runs only after build health is proven.
- Failed runs must still publish evidence.

## Watch-outs

- Smoke suite should be small.
- Do not put unstable tests in smoke.
- Long regression should run by schedule or release branch.

## Interview line

I design pipelines to fail fast on broken builds and provide evidence for every failure.
