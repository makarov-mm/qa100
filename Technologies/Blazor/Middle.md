# Blazor — Middle

## Question 001

### Question
Why should a component cancel or ignore a stale data load?

### Answer
Parameters can change before an earlier request finishes. Associate results with the initiating state so an older response cannot replace newer data.
