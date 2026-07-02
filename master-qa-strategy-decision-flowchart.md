# Master QA Strategy Decision Flowchart

Use this as the single master map for deciding test strategy, automation framework, execution platform, CI/CD gates, and modern QA intelligence.

```mermaid
flowchart TD

    A["New requirement / feature / change / release"] --> B{"What is the main quality question?"}

    B --> C["What can break?"]
    B --> D["How should we test it?"]
    B --> E["Where should tests run?"]
    B --> F["What evidence is needed?"]
    B --> G["Is there a repeated QA bottleneck?"]

    %% Risk and coverage
    C --> C1{"Business risk level?"}
    C1 -->|Critical user journey / money / security / compliance| C2["High-risk coverage"]
    C1 -->|Normal feature behavior| C3["Standard functional coverage"]
    C1 -->|Low impact / cosmetic| C4["Light validation"]

    C2 --> C5["Positive + negative + edge + API + UI + regression"]
    C3 --> C6["Functional + API/UI checks + selected regression"]
    C4 --> C7["Smoke / sanity validation"]

    %% Test type decision
    D --> D1{"Best validation layer?"}
    D1 -->|Business rule / contract / data| D2["API-first testing"]
    D1 -->|User journey / visual behavior| D3["UI automation"]
    D1 -->|Database / backend state| D4["DB validation"]
    D1 -->|End-to-end release confidence| D5["E2E critical flow"]
    D1 -->|Environment / config / middleware| D6["Environment validation"]

    D2 --> D7["REST Assured / Playwright API / Postman collection"]
    D3 --> H{"Framework choice?"}
    D4 --> D8["SQL checks + controlled test data"]
    D5 --> D9["Small stable E2E suite only"]
    D6 --> D10["Infra checks + smoke validation"]

    %% Framework decision
    H -->|Modern web app / fast execution / trace / isolated contexts| H1["Prefer Playwright"]
    H -->|Java stack / existing Selenium / Grid / legacy browser coverage| H2["Prefer Selenium"]
    H -->|Migration phase| H3["Run Selenium + Playwright with clear boundaries"]

    H1 --> H4["Playwright strategy"]
    H4 --> H5["Fixtures"]
    H5 --> H6{"Scope needed?"}
    H6 -->|Per test isolation| H7["Test-scoped page/context"]
    H6 -->|Expensive shared setup| H8["Worker-scoped setup carefully"]
    H4 --> H9["Auth state reuse"]
    H4 --> H10["API + UI hybrid setup"]
    H4 --> H11["Trace / video / screenshot evidence"]

    H2 --> H12["Selenium strategy"]
    H12 --> H13["ThreadLocal WebDriver"]
    H13 --> H14["Parallel-safe sessions"]
    H12 --> H15["POM / page components"]
    H12 --> H16["Explicit waits / fluent waits"]
    H12 --> H17["Grid / cloud browser execution"]

    H3 --> H18["Keep old Selenium regression stable"]
    H18 --> H19["Build new critical flows in Playwright"]
    H19 --> H20["Retire duplicated scripts gradually"]

    %% Session/auth decision
    H9 --> I{"Login strategy?"}
    H14 --> I
    I -->|Login is slow but stable| I1["Create seed session"]
    I1 --> I2["Store cookies / storage state"]
    I2 --> I3["Inject per isolated context/thread"]
    I -->|Login flow itself under test| I4["Run real login test"]
    I -->|Security / role testing| I5["Create separate role-based sessions"]

    %% Locator and stability
    D3 --> J{"Stability concern?"}
    J -->|Dynamic DOM| J1["Prefer test ids / role locators / stable attributes"]
    J -->|Timing issue| J2["Use smart waits, not sleep"]
    J -->|Flaky environment| J3["Separate app issue from test issue"]
    J -->|Data collision| J4["Use isolated test data"]

    %% Test data
    J4 --> K{"Test data bottleneck?"}
    D8 --> K
    K -->|Parallel tests need unique data| K1["Test data factory"]
    K -->|Data must already exist| K2["Data reservation"]
    K -->|Data becomes dirty| K3["Cleanup / reset strategy"]
    K -->|Sensitive data involved| K4["Mask / synthetic data only"]

    %% Pipeline/platform decision
    E --> L{"Execution platform?"}
    L -->|ADO ecosystem / test plans / traceability / release governance| L1["Azure-based testing"]
    L -->|Custom enterprise CI / existing Jenkins agents / flexible jobs| L2["Jenkins pipeline testing"]
    L -->|AWS-hosted app / cloud-native infra / elastic execution| L3["AWS-based execution"]
    L -->|Simple repo-native CI| L4["GitHub Actions"]
    L -->|Need same runtime everywhere| L5["Containerized test execution"]

    L1 --> L6["ADO pipeline + test results + work item mapping"]
    L2 --> L7["Jenkins stages: build → smoke → regression → report"]
    L3 --> L8["EC2 / containers / S3 reports / CloudWatch alerts"]
    L4 --> L9["PR checks + artifacts"]
    L5 --> L10["Docker image with browser + dependencies"]

    %% Runner decision
    L6 --> M{"Runner type?"}
    L7 --> M
    L8 --> M
    L9 --> M
    L10 --> M

    M -->|Private network / VPN / custom tools| M1["Self-hosted runner"]
    M -->|Low maintenance / public app / quick setup| M2["Managed runner"]
    M -->|Cross-browser/device coverage| M3{"Cloud or internal browser grid?"}

    M3 -->|Fast broad coverage| M4["BrowserStack / cloud grid"]
    M3 -->|Infra control / privacy / long-term ownership| M5["Selenium Grid"]

    %% Pipeline gates
    F --> N{"Pipeline gate needed?"}
    L6 --> N
    L7 --> N
    L8 --> N
    L9 --> N

    N -->|Every PR| N1["Fast smoke + impacted tests"]
    N -->|Nightly| N2["Full regression + API + integration"]
    N -->|Release branch| N3["Critical E2E + defect review + risk summary"]
    N -->|Hotfix| N4["Targeted risk-based validation"]

    N1 --> N5["Fail fast"]
    N2 --> N6["Trend failures"]
    N3 --> N7["Go / No-Go evidence"]
    N4 --> N8["Validate fix + impacted area"]

    %% Evidence and reporting
    F --> O{"What evidence proves quality?"}
    O -->|UI failure| O1["Screenshot + video + trace"]
    O -->|API failure| O2["Request + response + status + contract"]
    O -->|Regression failure| O3["Suite result + defect link + impacted module"]
    O -->|Release decision| O4["Risk summary + blockers + confidence"]
    O -->|Stakeholder reporting| O5["HTML report / dashboard"]

    O1 --> O6["Attach to pipeline artifact"]
    O2 --> O6
    O3 --> O6
    O4 --> O7["Release readiness note"]
    O5 --> O7

    %% Defect and triage
    O6 --> P{"Failure type?"}
    P -->|Product bug| P1["Raise defect with evidence"]
    P -->|Automation bug| P2["Fix framework/test"]
    P -->|Environment issue| P3["Route to infra / config owner"]
    P -->|Flaky test| P4["Classify, quarantine if needed, assign owner"]
    P -->|Data issue| P5["Fix data setup / cleanup"]

    P1 --> P6["Retest and close with proof"]
    P2 --> P6
    P3 --> P6
    P4 --> P6
    P5 --> P6

    %% Test management and traceability
    F --> Q{"Traceability needed?"}
    Q -->|ADO / enterprise / UAT / regulated release| Q1["Map requirement → test case → automation → defect"]
    Q -->|Small agile team / low governance| Q2["Keep lightweight repo-based traceability"]
    Q1 --> Q3["Update coverage only for meaningful tests"]
    Q2 --> Q4["Use tags, README, and pipeline reports"]

    %% Modern QA intelligence / assistant investment
    G --> R{"What is the repeated QA bottleneck?"}
    R -->|Scenarios missed during requirement review| R1["Scenario generation assistant"]
    R -->|Automation backlog / repetitive boilerplate| R2["Test scripting assistant"]
    R -->|PR impact unclear| R3["PR quality assistant"]
    R -->|Failures take long to analyze| R4["Failure analysis assistant"]
    R -->|Same failures repeat| R5["Failure memory + RAG"]
    R -->|Release confidence unclear| R6["Release risk assistant"]
    R -->|Flaky failures reduce trust| R7["Flaky test assistant"]
    R -->|Test data blocks execution| R8["Test data assistant"]
    R -->|Traceability gaps appear| R9["Traceability assistant"]

    R1 --> S1["AI drafts scenarios"]
    S1 --> S2["QA reviews risk + removes duplicates"]
    S2 --> S3["Approved scenarios become manual/automated tests"]

    R2 --> T1["AI drafts test skeleton / POM method / API assertion"]
    T1 --> T2["Engineer reviews locator, wait, assertion, standards"]
    T2 --> T3["Commit only after test passes"]

    R3 --> U1["Read changed files"]
    U1 --> U2["Suggest impacted tests and risky gaps"]
    U2 --> U3["Advisory PR comment"]

    R4 --> V1["Collect error + logs + screenshot + trace"]
    V1 --> V2["Classify root cause"]
    V2 --> V3["Generate report with confidence"]

    R5 --> W1["Store known failures and fixes"]
    W1 --> W2["Retrieve similar failures"]
    W2 --> W3["Suggest known fix with source"]

    R6 --> X1["Combine automation, defects, flaky trend, risk areas"]
    X1 --> X2["Create release confidence signal"]

    R7 --> Y1["Compare failure history"]
    Y1 --> Y2["Classify timing / locator / data / environment pattern"]
    Y2 --> Y3["Fix or quarantine with owner"]

    R8 --> Z1["Create / reserve / clean test data"]
    Z1 --> Z2["Support stable parallel execution"]

    R9 --> AA1["Suggest requirement-test mapping"]
    AA1 --> AA2["QA approves before ADO update"]

    %% AI architecture decision
    R1 --> AB{"AI architecture choice?"}
    R2 --> AB
    R3 --> AB
    R4 --> AB
    R5 --> AB
    R6 --> AB
    R7 --> AB
    R8 --> AB
    R9 --> AB

    AB -->|Fixed rules are enough| AB1["Normal code"]
    AB -->|Known multi-step process| AB2["Workflow"]
    AB -->|Needs project knowledge| AB3["RAG"]
    AB -->|Needs controlled agent nodes/state| AB4["LangGraph"]
    AB -->|Needs tool choice/reasoning| AB5["Agent with guardrails"]

    AB3 --> AC1["Retrieve project docs, bugs, logs, past fixes"]
    AC1 --> AC2["Ground answer with source and confidence"]

    AB4 --> AD1["Planner node"]
    AD1 --> AD2["Tool nodes"]
    AD2 --> AD3["Memory/RAG node"]
    AD3 --> AD4["Report node"]
    AD4 --> AD5["Human review node"]

    AB5 --> AE1["Allow limited tools only"]
    AE1 --> AE2["Log every decision"]
    AE2 --> AE3["Require human approval for risky actions"]

    %% Scale-tested quality patterns
    N --> AF{"Scale concern?"}
    AF -->|Large suite slow| AF1["Impacted test selection"]
    AF -->|High release risk| AF2["Staged rollout / canary thinking"]
    AF -->|Too many E2E tests| AF3["Move checks lower in test pyramid"]
    AF -->|Pipeline noise| AF4["Stabilize signal before increasing coverage"]

    AF1 --> AG["Fast feedback"]
    AF2 --> AG
    AF3 --> AG
    AF4 --> AG

    %% Final decision
    P6 --> AH["Quality signal"]
    Q3 --> AH
    Q4 --> AH
    N7 --> AH
    X2 --> AH
    AG --> AH

    AH --> AI{"Release decision"}
    AI -->|Critical risk open| AI1["No-Go"]
    AI -->|Known risk accepted| AI2["Conditional Go"]
    AI -->|Evidence healthy| AI3["Go"]

    AI1 --> AJ["Share blocker evidence and owner"]
    AI2 --> AK["Share accepted risk and monitoring plan"]
    AI3 --> AL["Release with confidence"]

```

## Interview line

I do not choose tools first. I start with risk, project stage, team ecosystem, evidence needs, and repeated bottlenecks — then choose the smallest strategy or assistant that improves quality confidence.
