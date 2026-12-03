# Swift — Middle

## Question 001

### Question
Why isolate UI updates to the main actor?

### Answer
UI state typically has a single required execution context. Main-actor isolation expresses that requirement while expensive computation can happen elsewhere and return a result.
