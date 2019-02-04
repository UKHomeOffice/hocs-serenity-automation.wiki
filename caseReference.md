# Using the caseReference number.

### Prerequisites

`import static net.serenitybdd.core.Serenity.setSessionVariable;`

`import static net.serenitybdd.core.Serenity.sessionVariableCalled;`

### Implementation

Serenity's `setSessionVariable` mechanic allows us to capture information which we can utilise in a later Cucumber step by calling `sessionVariableCalled`

At the moment of case creation we are given a new screen which states 'Success, Created a new case: MIN/0000000/00'
In order to capture the caseReference number of this case so we can refer to it later we cut 'Created a new case' out of the string and then set the remainder to a session variable called `"caseReference"`.

```
    public String getCaseReference() {
        String wholeString = createdCaseMessage.getText();
        String to_remove="Created a new case: ";

        String caseReference = wholeString.replace(to_remove, "");
        setSessionVariable("caseReference").to(caseReference);

        return caseReference;
    }
```

Then later when we are on the workstack pages either for a team or for the current user's workstack we can find the case we created using the `caseReference` as text to guide selenium to the link by inputting `caseReference` into a premade xpath.  

```
    public void selectCaseReferenceNumberViaXpath() {
        WebElement thisReference = getDriver().findElement(
              By.xpath("//a[text()='" + sessionVariableCalled("caseReference")
                      + "']"));
        waitFor(thisReference);
        System.out.println(thisReference);
        thisReference.click();
    }
```

Be aware that as this is not a `WebElementFacade` object from Serenity, and instead a `WebElement` object from Selenium, as such some of the features of Serenity are not possible with this object type. 



Alternatively if you need the caseReference for another reason eg an assertion you can assign it to a string variable

```
   public String activeCaseReference() {
      String thisReference =
           sessionVariableCalled("caseReference").toString; 
      
      return thisReference;
   }
```


