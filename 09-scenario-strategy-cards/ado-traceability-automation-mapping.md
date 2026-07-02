# ADO Traceability and Automation Mapping

```mermaid
flowchart LR
    A[User story] --> B[Test case in ADO]
    B --> C[Automation script]
    C --> D[Pipeline result]
    D --> E[ADO execution evidence]
    E --> F[Defect or closure]
```

## Strategy

- Create test cases against requirements or user stories.
- Map automation tests to test case IDs using naming/tags.
- Use pipeline results as execution evidence.

## Watch-outs

- Automation coverage is not useful if nobody can map it to requirements.
- Keep test case IDs stable.
- Do not duplicate manual and automated ownership confusingly.

## Interview line

I map ADO test cases to automation so stakeholders can see requirement coverage and execution evidence.
