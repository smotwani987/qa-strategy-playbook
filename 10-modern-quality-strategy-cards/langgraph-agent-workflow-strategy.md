# LangGraph Strategy for QA Agents

```mermaid
flowchart TD
    A[Test failure or QA task] --> B[Planner node]
    B --> C[Report reader node]
    C --> D[Failure classifier node]
    D --> E[Evidence collector node]
    E --> F[Fix suggestion node]
    F --> G[HTML report node]
    G --> H[Human review]
```

## Strategy

- Use LangGraph when AI work has multiple repeatable steps.
- Each node gets one job: plan, read, classify, retrieve, report.
- State moves through the graph so the workflow stays controlled.

## Watch-outs

- Do not use agents for simple if-else logic.
- Keep each node small and testable.
- Add human review before auto-fix or Jira update.

## Interview line

I would use LangGraph to convert AI failure analysis into a controlled workflow instead of one large unpredictable prompt.
