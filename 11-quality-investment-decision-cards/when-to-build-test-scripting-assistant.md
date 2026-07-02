# When to Build a Test Scripting Assistant

```mermaid
flowchart TD
    A[Automation backlog] --> B{Are scenarios stable?}
    B -->|No| C[Do not script yet]
    B -->|Yes| D{Is scripting repetitive?}
    D -->|Yes| E[Test scripting assistant]
    E --> F[Generate page object method or test skeleton]
    F --> G[Engineer reviews locator, wait, assertion]
    G --> H[Commit only after execution passes]
```

## Strategy

- Use after scenarios are stable.
- Best for repetitive POM methods, test skeletons, API assertions, and boilerplate.
- Human review protects framework quality.

## Watch-outs

- Do not generate brittle locators blindly.
- Do not let AI bypass coding standards.
- Do not script unstable business flows.

## Interview line

I would use a scripting assistant to reduce boilerplate, not to replace framework design or reviewer ownership.
