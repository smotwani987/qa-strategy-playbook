# Test Management Strategy

```mermaid
flowchart TD
    A[Requirement] --> B[Test scenario]
    B --> C[Test case]
    C --> D[Automation mapping]
    D --> E[Execution result]
    E --> F[Defect / evidence]
    F --> G[Traceability view]
```

## My test management approach

- Keep requirements, test cases, automation, and defects traceable.
- Use ADO Test Plans where formal test governance is expected.
- Link automation results back to release confidence, not just execution count.

## Interview line

Traceability helps me prove what was tested, what failed, what was automated, and what risk remains before release.
