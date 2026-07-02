# When to Use Jenkins Pipeline-Based Framework Testing

```mermaid
flowchart TD
    A[Framework execution need] --> B{Need flexible CI control?}
    B -->|Yes| C{Multiple jobs, custom nodes, enterprise setup?}
    C -->|Yes| D[Choose Jenkins pipeline]
    D --> E[Build reusable stages]
    E --> F[Run smoke, regression, reports]
    F --> G[Archive artifacts and notify teams]
    B -->|No| H[Use lighter managed CI option]
```

## Strategy

- Use Jenkins when organization already has mature Jenkins pipelines and agents.
- Best for custom workflow control, scheduled jobs, and multi-environment execution.
- Good for Selenium, Playwright, API, and mixed enterprise jobs in one CI hub.

## Watch-outs

- Avoid over-engineered Jenkinsfiles.
- Keep pipeline reusable; do not copy stages job by job.
- Agent health and plugin sprawl must be controlled.

## Interview line

I use Jenkins-based framework testing when I need flexible enterprise CI orchestration across environments and test layers.
