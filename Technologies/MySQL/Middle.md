# MySQL — Middle

## Question 001

### Question
How do you check whether an index helps a slow MySQL query?

### Answer
Inspect the access path and rows examined for representative parameters, then compare actual latency and write overhead with the proposed index.
