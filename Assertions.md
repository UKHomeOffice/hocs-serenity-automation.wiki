### Page Title:

```
page.assertTitle(title);
```

e.g.

```
public void assertTitle(String title) {
        assertThat(getTitle(), is(title));
    }
```

| OLD ASSERT METHOD | EQUIVALENT WITH ASSERTTHAT | STATIC IMPORTS | NOTES |
|--------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| assertEquals(“expected”, “actual”); | assertThat(“actual”, is(“expected”)); | org.hamcrest.core.Is.is | “is” is short hand for is(equalTo())  |
| assertArrayEquals(new String[] {“test1”, “test2”}, new String[] {“test3”, “test4”}); | {“test1”, “test2”}, new String[] {“test3”, “test4”}); assertThat(new String[] {“test3”, “test4”}, is(new String[] {“test1”, “test2”}));  | org.hamcrest.core.Is.is | The error message looks like this: java.lang.AssertionError:  Expected: is [“test1”, “test2”]  got: [“test3”, “test4”] |
| assertTrue(value); or assertFalse(value); | assertThat(actual, is(true));  assertThat(actual, is(false)); | org.hamcrest.core.Is.is | The error message looks like this (depending on the values): java.lang.AssertionError: Expected: is true got: false  |
| assertNull(value); or assertNotNull(value); | assertThat(actual, nullValue());  assertThat(actual, notNullValue()); | org.hamcrest.core.IsNull.  notNullValue  org.hamcrest.core.IsNull.  nullValue; | The error message looks like this (depending on the values):  java.lang.AssertionError:  Expected: not null  got: null  Also both matchers can be typed as such:  assertThat(actual, nullValue(String.class)); which means the actual argument must be a string. |
| assertSame(expected, actual); or assertNotSame(expected, actual); | assertThat(actual, sameInstance(expected));  assertThat(actual, not(sameInstance(expected))); | org.hamcrest.core.IsNot.not  org.hamcrest.core.IsSame.  sameInstance | The error message looks like this (depending on the values): java.lang.AssertionError:  Expected: sameInstance(“test”)  got: “test”  using: String actual = new String(“test”);  String expected = new String(“test”); |
| assertTrue(1 > 3); | assertThat(1, greaterThan(3));  | org.hamcrest.number. OrderingComparison. greaterThan  | The error message is similar to the pattern above rather than “java.lang.AssertionError” OrderingComparison also contains: “comparesEqualTo”, “greaterThanOrEqualTo”, “lessThan” and “lessThanOrEqualTo” |
| assertTrue(“abc”.contains(“d”)) | assertThat(“abc”, containsString(“d”));  | org.hamcrest.core. StringContains.containsString | The error message is similar to the pattern above. |
| assertTrue(“abc”.contains(“d”)); | assertThat(“abc”, containsString(“d”));  | org.hamcrest.core. StringContains.containsString | The error message is similar to the pattern above. See also in the same package: StringStartsWith, StringEndsWith |

***

## Xpaths - Selecting Elements

When writing an xpaths, we should be as consistent as possible.

**Start with the root**

This is always `//` 

**Then add the node**

Example nodes: div, span, a, section, h1.

`//div`

**Add a unique identifier** 

The format is `[@<attribute name>="<attribute value>"]`

Examples of some attributes:  id, class, value, role, name, type, title

`//div[@id="searchDetails"]`

**Contains text**

To search inside a node which contains text use: 
`[contains(text(), '<text to search>')]`

`//div[contains(text(), 'Search Details')]`

## Test your Xpaths in the DOM
**Open the DOM**

Press **F12** open dev tools and click the **elements tab** or **right click and click inspect on the element** on the website.

**Open Xpath searcher**

Click anywhere inside the DOM and press **Ctrl + F**. 
Write your Xpath here to see any matches with text highlighting in the DOM so that only 1 result is found.

Example Xpaths using the following html:
```
<html> 
  <head></head> 
  <body class="body-class"> 
    <section class="section-class"> 
      <div value="div-value-1"> 
        <span class="span-class-1">First Name:</span>   //span[@class='span-class-1']
        <div id="firstName">Bob</div>                   //div[@id='firstName']
      </div>
      <div class="div-class-2"> 
        <span value="lastname">Last Name:</span>   //span[@value='lastname'][contains(text(), 'Last Name:')]
        <div>Smith</div>                           //div[contains(text(), 'Smith')]
      </div>
    </section>
  </body>
</html>
```