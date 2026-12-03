# jQuery and AJAX — Middle

## Question 001

### Question
How can an AJAX search avoid showing stale results?

### Answer
Track the active request or a sequence number and render only the latest matching response. Handle cancellation separately from genuine failures.
