The majority of methods will be used to perform simple interactions. When this is the case, consistent naming conventions should be used:

### Dropdowns:

`selectOption (String option) {`

e.g.

```
public void selectOption(String option) {
    optionDropdown.selectByVisibleText(option);
}
```

`selectFirstOption () {`

e.g.

```
#Index(0) is [Please Select]
public void selectOption(String option) {
    optionDropdown.selectByIndex(1);
}
```

### Input Boxes:

`enterData (String data) {`

e.g.

```
public void enterUsername(String username) {
    usernameBox.clear();
    usernameBox.sendKeys(username);
    setSessionVariable("username").to(username);
}
```

### Buttons:
`clickButton() {`

e.g.

```
public void clickButton() {
    button.click();
}
```