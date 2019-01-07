### 8.3.1. Checking whether elements are visible

The WebElementFacade class convenient fluent API for dealing with web elements, providing some commonly-used extra features that are not provided out-of-the-box by the WebDriver API. WebElementFacades are largely interchangeable with WebElements: you just declare a variable of type WebElementFacade instead of type WebElement. For example, you can check that an element is visible as shown here:

```
public class FindAJobPage extends PageObject {
        WebElementFacade searchButton;

        public boolean searchButtonIsVisible() {
            return searchButton.isVisible();
        }
}
```

If the button is not present on the screen, the test will wait for a short period in case it appears due to some Ajax magic. If you don’t want the test to do this, you can use the faster version:

```
public boolean searchButtonIsVisibleNow() {
    return searchButton.isCurrentlyVisible()
}
```
You can turn this into an assert by using the shouldBeVisible() method instead:

```
public void checkThatSearchButtonIsVisible() {
    searchButton.shouldBeVisible();
}
```
This method will through an assertion error if the search button is not visible to the end user.

If you are happy to expose the fact that your page has a search button to your step methods, you can make things even simpler by adding an accessor method that returns a WebElementState, as shown here:

```
public WebElementState searchButton() {
    return element(searchButton);
}
```
Then your steps will contain code like the following:

```
searchPage.searchButton().shouldBeVisible();
```

### 8.3.2. Checking whether elements are enabled

You can also check whether an element is enabled or not:
```
searchButton.isEnabled();
searchButton.shouldBeEnabled();
```

There are also equivalent negative methods:
```
searchButton.shouldNotBeVisible();
searchButton.shouldNotBeCurrentlyVisible();
searchButton.shouldNotBeEnabled();
```

You can also check for elements that are present on the page but not visible, e.g:
```
searchButton.isPresent();
searchButton.isNotPresent();
searchButton.shouldBePresent();
searchButton.shouldNotBePresent();
```

### 8.3.3. Manipulating select lists

There are also helper methods available for drop-down lists. Suppose you have the following dropdown on your page:
```
<select id="color">
    <option value="red">Red</option>
    <option value="blue">Blue</option>
    <option value="green">Green</option>
</select>
```

You could write a page object to manipulate this dropdown as shown here:
```
public class FindAJobPage extends PageObject {

        @FindBy(id="color")
        WebElementFacade colorDropdown;

        public selectDropdownValues() {
            colorDropdown.selectByVisibleText("Blue");
            assertThat(colorDropdown.getSelectedVisibleTextValue(), is("Blue"));

            colorDropdown.selectByValue("blue");
            assertThat(colorDropdown.getSelectedValue(), is("blue"));

            colorDropdown.selectByIndex(2);
            assertThat(colorDropdown.getSelectedValue(), is("green"));

        }
        ...
}
```

### 8.3.4. Determining focus

You can determine whether a given field has the focus as follows:
`firstName.hasFocus();`

You can also wait for elements to appear, disappear, or become enabled or disabled:
```
button.waitUntilEnabled()
button.waitUntilDisabled()
```
or
```
field.waitUntilVisible()
button.waitUntilNotVisible()
```

### 8.3.5. Using direct XPath and CSS selectors

Another way to access a web element is to use an XPath or CSS expression. You can use the $() method with an XPath expression to do this more simply. For example, imagine your web application needs to click on a list item containing a given post code. One way would be as shown here:
```
WebElement selectedSuburb = getDriver().findElement(By.xpath("//li/a[contains(.,'" + postcode + "')]"));
selectedSuburb.click();
```

However, a simpler option would be to do this:
```
$("//li/a[contains(.,'" + postcode + "')]").click();
```

### 8.3.6 Waiting for elements

In some cases we will want to wait for an element to be present or visible before we interact with it.
Serenity has some built in methods to do exactly this.

**NOTE** - If you are experiencing elements throwing a StaleElementException or NoSuchElementExceptions whilst you are doing a wait, the element could potentially be either deleted or not attached to the DOM anymore. If this is the case you will have to re-find that element before interacting with it.

## Checking whether an element is visible
There is a distinction between when an element is present on the screen (i.e. in the HTML source code), and when it is rendered (i.e. visible to the user). You may also need to check whether an element is visible on the screen. You can do this in two ways. 

### isElementVisible  
Use this method, which takes a By selector, to return a boolean value based on whether the element is rendered (visible to the user) or not:

`isElementVisible(By.xpath("//h2[.='A visible title']"))`

### shouldBeVisible 
Use this method, which takes a By selector, if you want to actively assert that the element should be visible:

`shouldBeVisible(By.xpath("//h2[.='An invisible title']"));`

## Waiting for elements

### waitFor 
Use this method, which takes a css, xpath selector or a WebElementFacade, if you want to wait for the element if it does not appear immediately:

`waitFor("#popup");` // css selector

`waitFor("//h2[.='A title that is not immediately visible']");` // xpath selector

`waitFor(WebElementFacade webElement);` // passing in a WebElementFacade

### waitForPresenceOf 
Use this method, which takes a css or xpath selector, if you want to check if the element is present but not necessarily visible (ie. present in the DOM but could be hidden):

`waitForPresenceOf("#popup");` // css selector

`waitForPresenceOf("//h2[.='A title that is not immediately visible']");` // xpath selector

### waitForAbsenceOf 
Use this method, which takes a css or xpath selector, if you want to wait for an element to disappear:

`waitForAbsenceOf("#popup");` // css selector

`waitForAbsenceOf("//h2[.='A title that will soon disappear']");` // xpath selector

### waitForTextToAppear or waitForTextToDisappear
Use these methods, which take a string of text as an argument, if you want to wait for text to appear / disappear on the screen:

`waitForTextToAppear("A visible bit of text");`

`waitForTextToDisappear("A visible bit of text");`

### waitForAnyTextToAppear or waitForAllTextToAppear
Use these methods, which can take multiple strings, if several possible texts may appear:

`waitForAnyTextToAppear("this might appear","or this", "or even this");`

`waitForAllTextToAppear("this should appear","and this", "and even this");`

### waitForAnyRenderedElementOf 
Use this method, which can take multiple by selectors, if you need to wait for one of several possible elements to appear:

`waitForAnyRenderedElementOf(By.id("color"), By.id("taste"), By.id("sound"));`


### Further Resources
http://thucydides.info/docs/thucydides/_working_with_web_elements.html

