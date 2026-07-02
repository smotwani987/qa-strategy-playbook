# Quality Bar

This repo is not a universal “best practices” encyclopedia. It is my practical decision playbook.

## Principle

```mermaid
flowchart LR
    A[Context] --> B[Risk]
    B --> C[Strategy]
    C --> D[Trade-off]
    D --> E[Evidence]
```

## What this means

- I do not choose Selenium, Playwright, API tests, or UI tests blindly.
- I choose based on project stack, risk, speed, stability, maintainability, and reporting needs.
- I avoid claiming one strategy is always best because senior QA decisions depend on context.

## Interview line

A strong QA strategy is not “more tests”; it is the right coverage, at the right layer, with reliable evidence.
