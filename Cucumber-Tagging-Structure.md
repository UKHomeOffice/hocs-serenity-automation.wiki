Tags attached to Cucumber test scenarios should follow a specific pattern for legibility. In essence, the tags for each scenario should be ordered from 'smallest to largest', like so:


```
@UserStoryID @EpicID @Release @Priority
Scenario: I must select a type of correspondent
```

In practice, Cucumber test scenario tags within the test pack will look something like this:

```
@HOCS-341 @HOCS-491 @HOCS-236 @critical
Scenario: I must select a type of correspondent
```

More information can be found on the [Tags](https://github.com/cucumber/cucumber/wiki/Tags) page from the official Cucumber GitHub Wiki.