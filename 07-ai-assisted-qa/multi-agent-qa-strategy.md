# Multi-Agent QA Flow

```mermaid
flowchart LR
    A[Planner] --> B[Executor]
    B --> C[Analyzer]
    C --> D[Memory]
    D --> E[Reporter]
```

## Quick strategy

- Planner decides what should happen.
- Executor runs or reads test evidence.
- Analyzer explains failure and Reporter creates stakeholder output.

## Interview line

A multi-agent QA system separates planning, execution, analysis, memory, and reporting responsibilities.
