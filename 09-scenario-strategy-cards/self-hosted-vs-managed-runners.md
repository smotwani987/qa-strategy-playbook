# Self-Hosted vs Managed Runners

```mermaid
flowchart TD
    A[Need pipeline runners] --> B{Need private network or custom tools?}
    B -->|Yes| C[Use self-hosted runners]
    B -->|No| D{Need quick setup and low maintenance?}
    D -->|Yes| E[Use managed runners]
    C --> F[Secure, patch, monitor runner]
    E --> G[Keep pipeline simple and portable]
```

## Strategy

- Self-hosted runners fit private environments, VPN-only apps, and custom browser/tool setup.
- Managed runners fit quick setup, public apps, and low-maintenance pipelines.
- Decide based on access need, maintenance effort, and security.

## Watch-outs

- Self-hosted runners add ops overhead.
- Managed runners may have environment limits.
- Never hardcode environment assumptions.

## Interview line

I choose self-hosted runners for network-restricted enterprise apps and managed runners when speed and simplicity matter more.
