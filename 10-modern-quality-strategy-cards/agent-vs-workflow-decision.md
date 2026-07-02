# Agent vs Workflow Decision

```mermaid
flowchart TD
    A[AI automation need] --> B{Is the path predictable?}
    B -->|Yes| C[Use workflow]
    B -->|No| D{Need decisions/tools?}
    D -->|Yes| E[Use agent]
    D -->|No| F[Use normal code]
    C --> G[Stable, easy to debug]
    E --> H[Flexible, needs guardrails]
```

## Strategy

- Use normal code for fixed rules.
- Use workflow when steps are known.
- Use agent only when reasoning, routing, or tool choice is needed.

## Watch-outs

- Agent should not replace clean framework design.
- More autonomy means more evaluation.
- Keep logs for every AI decision.

## Interview line

I do not use AI agents everywhere; I choose code, workflow, or agent based on how much decision-making is actually needed.
