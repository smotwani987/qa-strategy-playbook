# QA Strategy Playbook

A quick visual portfolio of how I approach QA strategy, automation, CI/CD quality gates, Selenium, Playwright, test management, and AI-assisted QA.

This repo is designed to be skimmed quickly. Every strategy is shown as a small flowchart first, then a few practical bullets.

## 90-second view

```mermaid
flowchart LR
    A[Requirement or change] --> B[Risk check]
    B --> C[Test strategy]
    C --> D[Automation choice]
    D --> E[CI/CD quality gate]
    E --> F[Evidence: report, trace, logs]
    F --> G[Release decision]
```

## What I bring

```mermaid
flowchart TD
    A[Senior QA / Automation ownership] --> B[Risk-based test planning]
    A --> C[Playwright TypeScript framework thinking]
    A --> D[Selenium Java TestNG framework thinking]
    A --> E[API + UI validation strategy]
    A --> F[CI/CD quality gates]
    A --> G[ADO test management + traceability]
    A --> H[AI-assisted failure analysis]
```

## Playwright vs Selenium position

```mermaid
flowchart TD
    A[Automation need] --> B{Project context}
    B --> C[Modern web app, fast execution, traces, isolated contexts]
    C --> D[Prefer Playwright]
    B --> E[Existing Java stack, Selenium Grid, legacy browser coverage]
    E --> F[Prefer Selenium]
    B --> G[Enterprise transition phase]
    G --> H[Run both with clear ownership boundaries]
```

## How to read this repo

```mermaid
flowchart LR
    A[Recruiter] --> B[Read this README]
    C[Hiring manager] --> D[Open section README files]
    E[Interviewer] --> F[Open scenario strategy cards]
    G[Me in interview] --> H[Use 30-second pitch + diagrams]
```

## Best files to open first

- `00-start-here/strategy-map.md`
- `02-playwright-strategy/README.md`
- `03-selenium-strategy/README.md`
- `09-scenario-strategy-cards/README.md`
- `08-interview-ready/30-second-pitch.md`

## Interview line

I use automation as part of a broader QA strategy: understand risk, choose the right framework, create stable tests, run them through CI/CD gates, and produce evidence that helps teams make release decisions.
