# Metal — Middle

## Question 001

### Question
Why might reading a result immediately after committing a command buffer give stale data?

### Answer
Commit schedules work. Establish GPU completion and follow the storage mode's visibility requirements before CPU access.
