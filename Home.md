**Selenium.AutomatedTests.Core** is a package to easily write maintainable end-to-end tests by writing scenarios in a fluent fashion

## Setup

Install the web driver: https://www.selenium.dev/documentation/webdriver/getting_started/install_drivers/

**Selenium.AutomatedTests.Core** has dependencies on [Selenium.WebDriver 4.1.0](https://www.nuget.org/packages/Selenium.WebDriver/4.1.0), [Selenium.Support 4.1.0](https://www.nuget.org/packages/Selenium.Support/4.1.0) and [DotNetSeleniumExtras.WaitHelpers 3.11.0](https://www.nuget.org/packages/DotNetSeleniumExtras.WaitHelpers/3.11.0). By installing this package it will be everything you need to run automation scenarios.

## Create an automated test

You will need to create a test using the testing framework of you preference, and make the test class inherit from `AutomatedTestBase`. 

> **WIP**: You will need to implement the `ProvideWebDriver()` method in order to set up web driver to interact with on the automation scenario. This way of setting up the web driver still in revision and it's likely to be changed in next releases.

```csharp
public class ExampleScenarios : AutomatedTestBase
{
    protected override IWebDriver ProvideWebDriver() => new ChromeDriver();

    // ...
}
```