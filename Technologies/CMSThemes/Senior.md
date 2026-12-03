# CMS theme export — Senior

## Question 001

### Question
How would you isolate one platform's theme-format change from the other exporters?

### Answer
Keep versioned fixtures and integration tests per target adapter. Re-run shared visual cases and verify old themes can be regenerated where required.
