You can change the browser used when running automated tests locally by modifying the `webdriver.driver=` property within `serenity.properties`. Currently, the following options are supported by Serenity:

* `firefox`
* `phantomjs`
* `chrome`
* `safari`
* `iexplorer`
* `edge`

If no browser is specified within the `webdriver.driver=` property, then `firefox` will be used by default.

The drivers are updated to the latest version at runtime with the [webdrivermanager](https://github.com/bonigarcia/webdrivermanager) Maven dependency. **Note**: At this time chrome, phantomjs, chrome, safari and edge require the file path for the executable to be specified within properties. For now, these browsers are not automatically updated and are committed to Git.