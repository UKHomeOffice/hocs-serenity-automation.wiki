In some cases you will need to use the driver inside stepDefs or pages and this guide should help you do so.

To use the driver within stepDefs you need to initialise the driver and give it the **@Managed** attribute inside the stepDef class, example:

```
public class SomethingStepDefs {

    @Managed
    WebDriver driver;

    @When("I find an element with the driver$")
    public void findElementWithDriver() {
        WebElementFacade test = driver.findElement(By.Id("test"));
    }
}
```
To use the driver inside a Page class you need to pass in the @Managed driver defined in the stepDef into the page method being called, example:
```
public class SomethingStepDefs {

    @Managed
    WebDriver driver;

    SomethingPage somethingPage;

    @Then("The driver is closed$")
    public void closeTheDriver() {
        somethingPage.closeDriver(driver);
    }

}

------------------------------------------------

public class SomethingPage {

    public void closeDriver(WebDriver driver) {
        driver.close();
    }

}
```