# Azure DevOps Test Plan Flow

```mermaid
flowchart TD
    A[User story] --> B[Test suite]
    B --> C[Test case]
    C --> D[Test steps]
    D --> E[Automation link]
    E --> F[Test run result]
    F --> G[Defect or closure]
```

## Quick strategy

- Use ADO Test Plans when formal test tracking is needed.
- Map manual and automated coverage to requirements.
- Keep execution evidence linked to work items.

## Interview line

ADO helps me show requirement coverage, execution status, defects, and automation mapping in one place.
