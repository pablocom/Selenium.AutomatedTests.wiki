**Selenium.AutomatedTests.Core** is a package to easily write maintainable end-to-end tests by writing scenarios in a fluent fashion

## Setup

Install the web driver: https://www.selenium.dev/documentation/webdriver/getting_started/install_drivers/

**Selenium.AutomatedTests.Core** has dependencies on [Selenium.WebDriver 4.1.0](https://www.nuget.org/packages/Selenium.WebDriver/4.1.0), [Selenium.Support 4.1.0](https://www.nuget.org/packages/Selenium.Support/4.1.0) and [DotNetSeleniumExtras.WaitHelpers 3.11.0](https://www.nuget.org/packages/DotNetSeleniumExtras.WaitHelpers/3.11.0). By installing this package it will be everything you need to run automation scenarios.

## Create an automated test

You will need to create a test using the testing framework of you preference, and make the test class inherit from `AutomatedTestBase`. 

> **WIP**: You will need to implement the `ProvideWebDriver()` method in order to set up web driver to interact with on the automation scenario. This way of setting up the web driver still in revision and it's likely to be changed in next releases.

> Note that the following examples are using xUnit, but it is similar to any other testing framework.

```csharp
public class ExampleScenarios : AutomatedTestBase
{
    protected override IWebDriver ProvideWebDriver() => new ChromeDriver();

    // ...
}
```

Then to create an automation scenario, you will need to create a test method inside your test class, and use the method `RunAutomatedTest` to setup the steps in the scenario. 

The `RunAutomatedTest` method will create an instance of the AutomationScenarioBuilder and then invoke the setup function passing the builder to enqueue the steps into it. Then the automation scenario will be executed and a test report will be logged in the console.

```csharp
[Fact]
public void SearchForATextInGoogle()
{
    RunAutomatedTest(builder =>
    {
        builder
            .NavigateTo("https://google.com")
            .WaitUntilVisible(By.Id("webElementId"))
            .WithStep(
                description: $"Some step description",
                selectionPredicate: webDriver => webDriver.FindElement(By.Id("elementId")),
                action: webElement => { webElement.SendKeys("Some input"); }
            )
            .WithStep(
                description: $"Some other step description",
                selectionPredicate: webDriver => webDriver.FindElements(By.ClassName("elementClassName")),
                action: webElements => 
                { 
                    Assert.NotEmpty(webElements);
                    // ...
                }
            );
        });
    }
}
```