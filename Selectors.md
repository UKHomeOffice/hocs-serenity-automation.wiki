Many pages share identical or similar elements such as dropdowns, input boxes and buttons. When the selector is identical across multiple pages, it belongs in the `GenericInputPage` class. In other cases, elements may appear similar but may use a multitude of different properties to define them. Ideally, this repetition should be fed back to the developers to reduce the amount selectors unique to each page.

### Dropdowns:

`uniqueNameDropdown;`

e.g.

```
@FindBy(id = "dropdown")
private WebElementFacade uniqueNameDropdown;
```

### Input Boxes:

`uniqueNameBox;`

e.g.

```
@FindBy(id = "box")
private WebElementFacade uniqueNameBox;
```

### Buttons:
`uniqueNameButton;`

e.g.

```
@FindBy(id = "button")
private WebElementFacade uniqueNameButton;
```

### Get Dropdown Text:
If you need to get the text from a drop down, try using:
```
String dropdownOption = elementName.getAttribute("title");
```
Be careful though as sometimes the dropdowns dont have a title attribute and therefore this will not work.