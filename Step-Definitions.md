Commonly referred to as `StepDefs`, these classes can be found within the `glue` package. `StepDefs` are used by Cucumber to relate Gherkin steps (stored in `feature` files) to executable code. Further details can be found in the official [Cucumber Documentation](https://docs.cucumber.io/cucumber/step-definitions/).

For legibility, we follow a specific convention for calling executing methods inside our StepDefs. There shouldn't be any actual logic inside the `StepDef` outside of a call to an existing method. E.g.

**Call to an existing method:**
````
@Given("^I have an example step definition$")
public void iHaveAnExampleStepDefinition() {
    pageName.methodName();
}
````
**Call to an existing method that accepts dynamic data:**
````
@Given("^I have an example step definition$")
public void iHaveAnExampleStepDefinition() {
    pageName.methodName("Data to be passed to the method");
}
````

Keeping the actual logic itself outside of `StepDefs` encourages highly reusable executable methods, rather than StepDefs that are only used for a single step.