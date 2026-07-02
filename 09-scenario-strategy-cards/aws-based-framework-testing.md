# When to Use AWS-Based Framework Testing

```mermaid
flowchart TD
    A[Test platform decision] --> B{Application or infra on AWS?}
    B -->|Yes| C{Need scalable on-demand execution?}
    C -->|Yes| D[Choose AWS-based test execution]
    D --> E[Run tests on EC2, containers, or device/browser service]
    E --> F[Store logs, reports, videos in S3]
    F --> G[Use CloudWatch or pipeline alerts]
    B -->|No| H[Choose simpler CI host]
```

## Strategy

- Use AWS when app, environments, or delivery pipelines already sit on AWS.
- Best for elastic scaling, ephemeral environments, and cloud-native execution.
- Useful when tests must run close to deployed services for speed and realism.

## Watch-outs

- Do not choose AWS only because it sounds advanced.
- Cost control and cleanup are important.
- Infra automation must be simple enough for QA team to maintain.

## Interview line

I use AWS-based framework testing when I need scalable cloud execution aligned with AWS-hosted apps and environments.
