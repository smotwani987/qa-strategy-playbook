# When to Use Azure-Based Testing

```mermaid
flowchart TD
    A[Test execution need] --> B{Using Azure DevOps?}
    B -->|Yes| C{Need traceability, test plans, pipeline visibility?}
    C -->|Yes| D[Choose Azure-based testing]
    D --> E[Map tests to ADO work items]
    E --> F[Run in Azure pipeline]
    F --> G[Publish results, artifacts, traceability]
    B -->|No| H[Consider Jenkins or GitHub Actions instead]
```

## Strategy

- Use Azure when project delivery already lives in ADO.
- Best for pipeline + test plan + traceability in one place.
- Good choice for enterprise teams needing approval flow and reporting.

## Watch-outs

- Do not force Azure if team does not use ADO daily.
- Keep automation source in Git; ADO should not become a document dump.
- Trace only stable, meaningful tests to avoid noise.

## Interview line

I prefer Azure-based testing when the project needs strong ADO traceability, release governance, and one-place reporting.
