# Selenium Session Persistence in Parallel

## Question

How do you stay logged in across multiple Selenium test cases while running tests in parallel?

```mermaid
flowchart TD
    A[BeforeSuite] --> B[Create one seed browser]
    B --> C[Login once]
    C --> D[Store cookies/session token]
    D --> E[Parallel tests start]
    E --> F[Each thread creates own WebDriver]
    F --> G[Open target domain]
    G --> H[Inject stored cookies]
    H --> I[Refresh or open dashboard]
    I --> J[Run test already logged in]
```

## Strategy

- Use one seed login before parallel execution.
- Store cookies or tokens after login.
- Inject them into each isolated `ThreadLocal<WebDriver>` browser session.

## Watch-outs

- Cookies can be added only after opening the target domain.
- Token expiry must be longer than suite execution time.
- Do not share one static driver across threads.

<details>
<summary>Small Java skeleton</summary>

```java
public class DriverFactory {
    private static final ThreadLocal<WebDriver> driver = new ThreadLocal<>();

    public static void setDriver(WebDriver webDriver) {
        driver.set(webDriver);
    }

    public static WebDriver getDriver() {
        return driver.get();
    }

    public static void quitDriver() {
        if (driver.get() != null) {
            driver.get().quit();
            driver.remove();
        }
    }
}
```

```java
@BeforeSuite
public void createMasterSession() {
    WebDriver seedDriver = new ChromeDriver();
    seedDriver.get(APP_URL + "/login");
    // login steps
    SessionManager.storeCookies(seedDriver.manage().getCookies());
    seedDriver.quit();
}

@BeforeMethod
public void setup() {
    DriverFactory.setDriver(new ChromeDriver());
    WebDriver driver = DriverFactory.getDriver();
    driver.get(APP_URL);
    SessionManager.loadCookies().forEach(driver.manage()::addCookie);
    driver.navigate().refresh();
}
```
</details>

## Interview line

I use a seed authenticated session plus cookie injection into separate ThreadLocal drivers, so login is reused without breaking parallel isolation.
